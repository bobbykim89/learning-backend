---
title: "Cache stampede / thundering herd: locks, singleflight, probabilistic early expiry, jittered TTL"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-22
---

## What it is

A **cache stampede** (also called a thundering herd) is many requests missing one key at once and each
recomputing it: when a popular entry expires, every request for it that arrives before the first
recompute has stored the new value misses too. The count per expiry is set by three inputs: the arrival
rate for the key, the recompute time, and how many instances share the cache. Vattani et al. put it
simply: "if the cache item is accessed 10 times per second, and the recomputation of the item takes 3
seconds, then 30 requests will recompute the item" (2015, §1). Each duplicate is a full query on the
database, at the moment the cache stopped protecting it.

The fixes differ in who recomputes and what everyone else gets meanwhile:

| Fix | Recomputes per expiry | The others, meanwhile |
|---|---|---|
| none | about 1 + rate × recompute time | recompute too |
| **singleflight**: one recompute per key per process, shared by its callers | one per instance | wait for that recompute |
| a lock in Redis (`SET NX PX`): one holder recomputes | one, while the lock holds | wait (re-read the key), or serve the old value |
| **probabilistic early expiry** (XFetch): a read recomputes before expiry with a probability that rises as expiry nears | about one | read the current entry |
| jittered TTLs: each TTL drawn from a range | spreads keys filled together | — |

The lock here only saves work: if two requests both hold it, the cost is a second recompute. Locks whose
loss breaks correctness, and fencing tokens, are [Phase 6 — Distributed
locks](../06-async-and-distributed/distributed-locks.md). Keys that do not exist, keys too hot for one
server, and sharding are [Cache failure patterns](cache-failure-patterns.md). Reloading entries before
they expire on a schedule is refresh-ahead, in [Caching patterns](caching-patterns.md).

## Why it exists (what came before)

Cache-aside fills on a miss, and a miss is assumed to be rare and independent. Neither holds for a hot
key at its expiry. Facebook's memcache paper rate-limits lease tokens per key: servers "return a token
only once every 10 seconds per key", and other requesters get "a special notification telling the client
to wait a short amount of time"; on keys "particularly susceptible to thundering herds" the peak database
query rate fell from 17K/s to 1.3K/s (Nishtala et al. 2013, §3.2.1; the paper uses the term for a key
under heavy reads and writes). Perl's CHI drew each request's early-expiry gap from a uniform
distribution; Vattani, Chierichetti and Lowenstein (2015) showed an exponential gap does better, and
called the result XFetch.

## Smallest example

**Setup.** The [reference workload](load-testing.md#the-reference-workload) on an AMD Ryzen 7 5800X (16
logical CPUs). Two instances of each service share host CPUs 0,1,8,9: CPython 3.14.8 with FastAPI
0.168.3, Node 24.24.0 with Express 5.3.0, each with a pool of 10 database connections (psycopg 3.3.10,
pg 8.23.1). PostgreSQL 18.7 (`postgres:18.7`, with `pg_stat_statements`) and Redis 8.12.2
(`redis:8.12.2`, persistence off, 256 MB, `allkeys-lru`) run in the Docker Desktop VM on CPUs 2,3,10,11,
reached with redis-py 8.2.1 and node-redis 6.4.0. k6 v2.4.0 on CPUs 4–7,12–15 sends the read stream
alternately to the two instances: 220 req/s for Python and 1,500 for Node, half the saturation values
(Python 440 req/s, Node 3,000 req/s: clean-run thresholds from one session, not ceilings). Article 26568
is 8.24% of the stream: 18.1 req/s in Python, 123.7 in Node. Cache-aside with keys from
[`article_key`](cache-key-design.md) and `ARTICLE_TTL=5` s for every key, so 26568 expires about six
times in a 30 s window.

**The injected recompute.** Loading 26568 takes 3.8 ms in Python and 1.0 ms in Node, too fast to
stampede. To show the scaling, its query alone gains a database wait: `CROSS JOIN pg_sleep(0.2)` in
`SQL_HOT`, used only for that ID, so each recompute holds a pool connection for 200 ms, as an expensive
query would. Rows marked "no injection" ran the same statement with `pg_sleep(0)`.

**Counting.** Each instance logs the start and duration of every recompute of 26568. Starts more than 1 s
apart begin a new expiry (for XFetch, a burst of early recomputes counts as one). `pg_stat_statements`,
reset before each run and sampled every 0.1 s, counted `SQL_HOT` calls independently; in every run the
two agreed for each expiry and in total. Each run: fresh services, a 5 s discarded pre-warm, `FLUSHALL`,
10 s warm-up, a 30 s window (6,600–6,601 requests in Python, 45,000–45,006 in Node); three runs per arm,
interleaved, one session per runtime. "Near expiry" is every request that started from 50 ms before an
expiry's first recompute to 1 s after it, about a fifth of the window.

**Singleflight.** The map holds the fill in flight for each key; later callers in the process await it:

```python
async def load_once(key: str, fill: Callable[[], Coroutine[None, None, bytes | None]]) -> bytes | None:
    """Singleflight: concurrent misses of one key in this process share one fill."""
    task = inflight.get(key)
    if task is None:
        task = asyncio.create_task(fill())
        inflight[key] = task
        task.add_done_callback(lambda _t: inflight.pop(key, None))
    return await asyncio.shield(task)
```

```typescript
/** Singleflight: concurrent misses of one key in this process share one fill. */
function loadOnce(key: string, fill: () => Promise<string | null>): Promise<string | null> {
  let flight = inflight.get(key);
  if (flight === undefined) {
    flight = fill().finally(() => inflight.delete(key));
    inflight.set(key, flight);
  }
  return flight;
}
```

`asyncio.shield` keeps a caller's cancellation from cancelling the shared fill. **The lock.** On a miss,
`take_lock` sends `SET lock:<key> <token> NX PX 2000`; the holder fills and releases with `DELEX lock:<key>
IFEQ <token>`, which deletes only its own token, in one command. A loser waits or serves the old value,
set explicitly by `LOCK_LOSER`. Waiting (`wait`):

```python
async def fill_locked(client: Redis, key: str, aid: int) -> tuple[bytes | str | None, str]:
    lock, token = f"lock:{key}", secrets.token_hex(8)
    holder = await take_lock(client, lock, token)
    if not holder:
        waited = await wait_for(lambda: client.get(key))
        if waited is not None:
            return waited
    body = await recompute(aid)
    await store(client, key, body)
    if holder:
        await release(client, lock, token)
    return body, "MISS"
```

```typescript
async function fillLocked(client: Client, key: string, id: bigint): Promise<Read> {
  const lock = `lock:${key}`;
  const token = randomBytes(8).toString("hex");
  const holder = await takeLock(client, lock, token);
  if (!holder) {
    const waited = await waitFor(() => client.get(key));
    if (waited !== null) return waited;
  }
  const body = await recompute(id);
  await store(client, key, body);
  if (holder) await release(client, lock, token);
  return [body, "MISS"];
}
```

`wait_for` re-reads the key every 10 ms for up to 1 s, then gives up and the loser recomputes. Serving
the old value (`old`): each entry is a hash `{b: body, x: fresh-until}`, written with `HSET` and `PEXPIRE`
in one `MULTI` and kept 60 s past `x`; a read past `x` tries the lock, the holder recomputes in its own
request, and every loser answers the old `b` at once. **XFetch** stores the recompute time `d` (ms) with
the body and reads both and `PTTL` in one `MULTI`; a hit recomputes early when `-d × β × ln(u) ≥` the
remaining TTL, `u` uniform in (0, 1], with β = 1, the paper's default (Figure 3).

**Results.** Recomputes per expiry: the median of each run's expiries, then median [min–max] over the
three runs, and the mean and maximum over all expiries:

```text
                          per expiry     mean, max     recompute  p99 ms near expiry       GET p50  Redis cmds
                          (run medians)  (expiries)    ms         all / 26568 / elsewhere  ms       per request
Python 220/s, two instances
  none, no injection      1 [1–1]        1.00, 1       3.8        7.0 / 5.4 / 5.74         3.38     1.61
  none                    4 [4–4]        4.33, 8       205.8      207.0 / 209.0 / 5.77     3.40     1.61
  singleflight            2 [2–2]        1.83, 2       205.5      189.5 / 208.0 / 6.07     3.43     1.61
  lock, losers wait       1 [1–1]        1.00, 1       205.8      158.7 / 209.0 / 7.42     4.13     2.80
  lock, losers old        1 [1–1]        1.00, 1       205.7      10.5 / 208.6 / 6.89      4.23     4.49
  XFetch, β = 1           3 [2–5]        3.18, 6       205.7      206.8 / 208.5 / 5.78     3.56     6.35
Node 1,500/s, two instances
  none, no injection      1 [1–1]        1.06, 2       1.0        3.4 / 2.5 / 3.76         0.76     1.41
  none                    27 [27–27]     27.50, 37     202.3      203.6 / 315.1 / 3.87     0.74     1.41
  singleflight            2 [2–2]        2.00, 2       202.3      96.6 / 203.2 / 3.85      0.79     1.43
  lock, losers wait       1 [1–1]        1.06, 2       202.4      84.9 / 204.4 / 5.10      0.83     2.31
  lock, losers old        1 [1–1]        1.00, 1       202.4      6.0 / 4.1 / 6.14         0.89     3.49
  XFetch, β = 1           2 [1–3]        2.05, 6       202.2      4.7 / 203.5 / 4.15       0.83     5.61
```

Every run sent its full rate with no dropped iterations. Node's session used 1,000 pre-allocated k6 VUs;
an earlier Node session with 100 dropped iterations in three arms and is not used. With no guard,
recomputes per expiry follow rate × recompute time: Python's mean of 4.33 against 1 + 18.1 × 0.206 ≈ 4.7,
Node's 27.50 against 1 + 123.7 × 0.202 ≈ 26. Singleflight held them to one per instance, two. The lock
held them to one; waiting losers paid the recompute in latency, while losers serving the old value
answered at once and only the holder waited (in Python 26568's own p99 stays about 208 ms: the holder's).
Once in 18 Node expiries the lock let a second recompute through, starting 203 ms after the first, as it
finished; one candidate is a request that read the key just before the store and took the lock just after
the release, which re-reading the key after taking the lock would close. XFetch at β = 1 lowered them
(mean 3.18 in Python, 2.05 in Node, from 4.33 and 27.50): the request that decides early recomputes for
the whole 200 ms, and requests in that time can decide early too. Without the injected wait there was
little to prevent: a mean of 1.00 per expiry in Python and 1.06 in Node.

**Part B's duplicates.** [In-process caching](in-process-caching.md) counted the same race in an
in-process cache, in its own session (Phase 4 Part B): no duplicate loads in Python at 110 req/s per
instance, and 1–4 per Node instance per run at 750 req/s, over all keys. They are not comparable with
the rows above, which come from another session, with Redis and an injected recompute.

**Jittered TTLs.** Keys filled together expire together. One instance, no injection, `ARTICLE_TTL=12`.
At the start of each run a bulk load wrote the 1,000 most-requested articles (62% of the stream) in one
pipeline, in about 0.1 s, with TTLs fixed at 12 s or drawn from 9.6–14.4 s (`TTL_JITTER=0.2`); the
service filled every other key itself under the same rule. Database queries per second over sliding
1 s windows, medians of three runs:

```text
                     median   peak near 12 s   near 24 s   near 36 s   queries in the window
Python, fixed        114      169              135         129         3,392
Python, jitter 0.2   113      138              126         124         3,379
Node, fixed          519      771              626         579         15,863
Node, jitter 0.2     525      607              562         553         15,848
```

Fixed, the bulk-loaded keys missed together at 12 s, 1.48 times the median in Python and 1.49 in Node,
and echoed at 24 and 36 s; jittered, the peak was 1.22 and 1.16 times the median, and the window's
total did not change: jitter moves refills, it does not remove them. Filled by traffic from an empty
cache instead, the peaks with fixed TTLs were already low (1.16 times the median in Python, 1.15 in
Node): those fills were spread out, and so were their expiries.

### Find the bug

XFetch in the TypeScript service. `storeHash` writes `{b, d}` and its TTL in one `MULTI` (`HSET`,
`PEXPIRE` with `ARTICLE_TTL` = 5 s in ms), and `XFETCH_BETA` is 1:

```typescript
/** {b: body, d: its recompute time in ms}. A hit recomputes early when -d * beta * ln(u) reaches the
 * remaining TTL, u uniform in (0, 1] (Vattani, Chierichetti and Lowenstein 2015). */
async function readXfetch(client: Client, key: string, id: bigint): Promise<Read> {
  let body: string | null;
  let delta: string | null;
  let remaining: number;
  try {
    [[body, delta], remaining] = await client.multi().hmGet(key, ["b", "d"]).ttl(key).execTyped(); // MULTI/EXEC: the entry and its remaining TTL
  } catch {
    return [await recompute(id), "SKIP"];
  }
  if (body !== null) {
    if (-Number(delta) * XFETCH_BETA * Math.log(1 - Math.random()) < remaining) return cachedAnswer(body, "HIT");
    stats.early++;
  }
  const start = performance.now();
  const fresh = await recompute(id);
  const deltaMs = Math.round(performance.now() - start);
  if (fresh !== null) await storeHash(client, key, fresh, "d", deltaMs, ttlMs());
  else if (NEG_TTL > 0) await storeHash(client, key, "", "d", deltaMs, NEG_TTL * 1000);
  return [fresh, body === null ? "MISS" : "EARLY"];
}
```

<details><summary>Answer</summary>

`TTL` answers the remaining time in whole seconds; `d` is in milliseconds. Compared as milliseconds, an
entry with 4.2 s left looks about 4 ms from expiry, and near its end 1 ms or 0 ms, so reads recompute
early far more often than β = 1 intends, on every key. Nothing fails, and `tsc --strict` passes it: both
replies are numbers. Two instances at 1,500 req/s, no injected wait, three runs each: 26568 was
recomputed 47 [43–49] times in the 30 s window, against 6 [6–7] with the fix; early recomputes over all
keys were 3,368 [3,276–3,433] per run (pre-warm and warm-up included) against 12 [10–16]; article queries
reached the database 20,139 [20,129–20,157] times in the window against 18,904 [18,896–18,904]. Fix: read
the remaining TTL in the same unit as `d`:

```typescript
    [[body, delta], remaining] = await client.multi().hmGet(key, ["b", "d"]).pTTL(key).execTyped(); // MULTI/EXEC: the entry and its remaining TTL
```

The snippet is `server_ftb.ts`, which ran; the fix is `server.ts`, the service every XFetch number
above comes from.

</details>

## Tradeoffs & when it's wrong

**Nothing, or a guard.** For nothing: no code, no extra commands, and a miss costs one recompute when
rate × recompute time is well under one (1 per expiry at 3.8 ms here). Against: the count grows with
both, and the duplicates arrive together on the database at the moment it lost its cache (27 recomputes
of a 200 ms query per Node expiry). A guard pays for keys whose rate × recompute time nears one.

**Singleflight or a lock in Redis.** For singleflight: a few lines, no network round trip, no state
outside the process, nothing to expire or release; per-instance, it caps recomputes at the number of
instances (2 here), which is enough while that number is small. Against: it does nothing across
instances, so 50 instances still send 50 recomputes per expiry, and every caller shares the leader's
failure. For the lock: one recompute per expiry however many instances. Against: two more commands on
every miss of every key, `SET NX PX` and `DELEX` (Redis commands per request 1.61 → 2.80 in Python, p50
3.40 → 4.13 ms), a lock lifetime to choose (longer than the slowest recompute, shorter than the time
anyone may wait), and a holder that dies leaves the others waiting for it.

**Losers wait, or losers serve the old value.** For waiting: every response is current, and an entry
needs no extra lifetime. Against: the waiters pay the recompute time, polling Redis meanwhile
(near-expiry p99 158.7 ms in Python, 84.9 ms in Node). For serving the old value: only the lock holder
waits (near-expiry p99 10.5 ms over all requests), and if the recompute fails readers still get an
answer. Against: readers get the pre-expiry version until the refresh lands, entries stay in memory for
`GRACE_S` past their freshness, an entry holds its freshness time (so instance clocks must agree), and
each fill is `HSET` and `PEXPIRE` in a `MULTI` (4.49 commands per request).

**XFetch or a lock.** For XFetch: no lock, no waiting, no extra key; the entry is refreshed before it
expires, so a request rarely misses. Against: several requests can decide early within one recompute time
(3.18 per expiry in Python, 2.05 in Node, against 4.33 and 27.50 with no guard), every read is a `MULTI`
with `PTTL` (6.35 commands per request), it must know the recompute time, and it does nothing for a key
that is not yet cached. Use it where an early recompute is cheap and a lock round trip on every miss is
not.

**Jitter.** For: one line, and synchronized expiry of keys filled together turns into a spread. Against:
an entry can now live 20% past the TTL, so the bound on how far behind a copy can be grows by as much
(the mean TTL is unchanged, and the hit ratio did not fall: 0.4848 fixed, 0.4874 jittered in Python); it
does nothing for one hot key, nor for keys whose fills traffic already spreads.

### What would change the answer

- **Is rate × recompute time for the hottest key near one or above?** If so, guard it: here 18 req/s ×
  206 ms gave 4 recomputes per expiry, 124 req/s × 202 ms gave 27. Well below one, a guard buys nothing.
- **How many instances share the cache?** A few: singleflight caps recomputes at their number for no
  network cost. Many, or a recompute the database cannot take that many times at once: a lock in Redis.
- **Can a reader be given the version from before expiry?** If so, serve the old value and let one
  request refresh: nobody but the holder waits. If every read must be current, losers wait, and pay up to
  a recompute time in latency.
- **Are many keys filled at the same moment (a deploy, a flush, a bulk load)?** Then jitter their TTLs;
  if entries are filled one at a time by traffic, their expiries are already spread.
- **Is a miss of every key expensive, or only some?** Only some: guard those keys alone, since a lock or
  XFetch adds Redis commands to every miss or read it covers. Every key: guard the whole read path.

## Failure modes & operational cost

- **A dead lock holder.** The others wait `LOCK_WAIT_MS` (1 s here) and then recompute anyway; the lock
  expires after `LOCK_MS` (2 s). A lock lifetime shorter than a slow recompute lets a second holder in:
  a duplicate recompute, which is the whole cost here, unlike a lock that guards data.
- **Releasing someone else's lock.** A plain `DEL` after an expired lock removes the next holder's lock.
  `DELEX lock IFEQ token` deletes only while the value is still this holder's token, in one command.
- **Waiting is load too.** Each waiting loser re-reads Redis every 10 ms; about 25 losers per Node
  expiry make about 2,500 reads a second of one key for 200 ms (estimated from the rate, not counted).
- **Serving old forever.** If every refresh fails, lock-old serves the old body until `GRACE_S` ends.
  Count `OLD` answers and alert on their age.
- **XFetch with the TTL and the recompute time in different units** recomputes early all the time,
  silently (the Find the bug). **Singleflight shares failures:** one error fails every waiting caller.
- **Cost:** two commands per miss (lock), `MULTI` fills (lock-old), a `MULTI` with `PTTL` on every read
  (XFetch); the near-expiry latency of whoever recomputes.

## Open questions / to verify

Checked here: every number and snippet above. Not checked:

- Facebook's lease protocol as deployed (tokens once every 10 s per key, clients told to wait): quoted
  from the paper, not run.
- XFetch with β other than 1, or with the recompute moved to the background; the paper says β "can be
  increased for even better guarantees against stampedes, if earlier expirations are not a concern".
- The lock-old refresh in the background instead of in the holder's request.
- `DELEX` is documented since Redis 8.4.0; `redis:8.12.2` answered it here; managed Redis services were
  not checked, and redis-py marks its `delex` experimental.
- Singleflight in a threaded runtime, where the map itself needs a lock.

## Sources

- Vattani, Chierichetti and Lowenstein, ["Optimal Probabilistic Cache Stampede Prevention"](https://www.vldb.org/pvldb/vol8/p886-vattani.pdf), PVLDB 8(8), 2015: §1, Theorem 7, §5 and Figure 3 (read 2026-12-22)
- Nishtala et al., ["Scaling Memcache at Facebook"](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf), NSDI 2013, §3.2.1 (leases, thundering herds) (read 2026-12-22)
- Redis, ["SET"](https://redis.io/docs/latest/commands/set/): `NX`, `PX`; ["DELEX"](https://redis.io/docs/latest/commands/delex/): `IFEQ`, since 8.4.0 (read 2026-12-22)
- Redis, ["Transactions"](https://redis.io/docs/latest/develop/using-commands/transactions/) (read 2026-12-22)
- PostgreSQL 18, ["pg_stat_statements"](https://www.postgresql.org/docs/18/pgstatstatements.html) (read 2026-12-22)
