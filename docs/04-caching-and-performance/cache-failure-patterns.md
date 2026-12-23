---
title: "Negative caching, hot keys, cache penetration, sharding a cache"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-23
---

## What it is

Four ways a cache in front of a database fails at the edges of its key space:

- **Negative caching:** storing "this does not exist" (a `404`) with its own TTL, so a repeated request
  for an absent ID stops reaching the database: "the storage of knowledge that something does not exist"
  (RFC 2308, §1).
- **Cache penetration:** requests for keys the cache can never hold, because the data does not exist,
  each going through to the database. Negative caching stops repeats, not a stream of distinct absent IDs
  (a scan, an attack); a **Bloom filter** of the IDs that exist, checked first, stops most of those. It
  answers "possibly present" or "certainly absent", with a configured false-positive rate.
- **Hot key:** one key read so often that the server holding it does a disproportionate share of the
  work. The fixes keep it off that server: an in-process copy for a short time, or copies under suffixed
  keys spread across servers.
- **Sharding a cache:** the client spreads keys across several Redis servers, by `hash(key) mod n` or by
  **consistent hashing**, where each shard owns points on a ring and a key goes to the next point. Adding
  a shard moves most keys under modulo, about 1/n of them on a ring. A lost shard turns its keys into
  misses; the data is still in the database.

Many requests recomputing one expiring key is [Cache stampede](cache-stampede.md); eviction is in [Redis
fundamentals](redis-fundamentals.md), and drift between in-process copies in [In-process
caching](in-process-caching.md). Sharding the system of record, where a lost shard is lost data, is
[Phase 10 — Sharding](../10-scaling/sharding.md).

## Why it exists (what came before)

DNS cached negative answers first: a resolver keeps one for a TTL "taken from the minimum of the
SOA.MINIMUM field and SOA's TTL" (RFC 2308, §5). Bloom (1970) traded a small, bounded error rate for
space in a membership test. Karger et al. (1997) introduced consistent hashing to relieve hot spots in
web caches: "a consistent hash function is one which changes minimally as the range of the function
changes". Facebook's memcache distributes items "through consistent hashing" (Nishtala et al. 2013,
§3.1), replicates a category of keys within a pool when "the request rate is much higher than what a
single server can manage" (§3.2.3), and sends requests for a failed server to a small Gutter pool rather
than rehashing, because "a single key can account for 20% of a server's requests" (§3.3).

## Smallest example

**Setup.** The machine, services, versions and k6 of [Cache stampede](cache-stampede.md#smallest-example),
with one instance per runtime: 220 req/s for Python and 1,500 for Node, half the saturation values (Python
440 req/s, Node 3,000 req/s: clean-run thresholds from one session, not ceilings). `ARTICLE_TTL=60`, no
injected wait. Sharded runs use three more Redis containers, a, b and c, with the same settings. Each
run: a fresh service, a 5 s discarded pre-warm, `FLUSHALL`, 10 s warm-up, a 30 s window; three runs per
arm, interleaved. Database queries are `pg_stat_statements` calls over the window.

**Negative caching.** `store` keeps a `404` as an empty value for `NEG_TTL` seconds, and a read that finds
one answers `404` with `X-Cache: NEG`:

```python
async def store(client: Redis, key: str, body: bytes | None) -> None:
    """A body with its TTL; a 404 as an empty value for NEG_TTL seconds; errors ignored."""
    try:
        if body is not None:
            await client.set(key, body, px=ttl_ms())
        elif NEG_TTL > 0:
            await client.set(key, b"", ex=NEG_TTL)
    except RedisError:
        pass
```

```typescript
/** A body with its TTL; a 404 as an empty value for NEG_TTL seconds; errors ignored. */
async function store(client: Client, key: string, body: string | null): Promise<void> {
  try {
    if (body !== null) await client.set(key, body, { expiration: { type: "PX", value: ttlMs() } });
    else if (NEG_TTL > 0) await client.set(key, "", { expiration: { type: "EX", value: NEG_TTL } });
  } catch {
    // serve the body either way
  }
}
```

Two streams of absent IDs only. *Repeated*: the reference stream with every ID moved past the table
(100,001–200,000), so the popular absent IDs repeat as popular articles do (80,808 distinct). *Distinct*:
each ID once, from 1,000,001. Database queries per second over the window, and Redis keys at the end:

```text
                                    queries/s                Redis keys at the end
Python, repeated, 404 not cached    220.2 [219.4–220.2]      0 [0–0]
Python, repeated, NEG_TTL=60        89.1 [88.9–89.2]         3,885 [3,885–3,885]
Python, distinct, NEG_TTL=60        220.1 [219.4–220.2]      8,801 [8,800–8,801]
Python, distinct, Bloom filter      1.0 [1.0–1.0]            1 [1–1] (the filter)
Node, repeated, 404 not cached      1,500.7 [1,500.3–1,501.0] 0 [0–0]
Node, repeated, NEG_TTL=60          373.6 [373.6–373.8]      17,093 [17,093–17,093]
Node, distinct, NEG_TTL=60          1,501.1 [1,501.0–1,501.1] 60,001 [60,000–60,001]
Node, distinct, Bloom filter        7.8 [7.8–7.8]            1 [1–1] (the filter)
```

The Node rows are one session, run again whole after a first session dropped iterations in several runs.
In Python one repeated-ID, `NEG_TTL=60` run had a p99 of 261 ms, with Redis CPU 4.8 s in the window and
196 requests answered after a Redis error (`SKIP`; cause not established); it was rerun later.

Negative caching cut the repeated stream to its first requests per ID (89 of 220 per second in Python)
and did nothing for distinct IDs but store a key for each.

**A row created while its `404` is cached.** Per trial: a new ID gets one `GET` (with `NEG_TTL` above 0
it caches the `404`), a wait uniform in 0–4 s, then the row is inserted; a reader polls every 10 ms on
one connection until it gets a `200`. The largest gap between polls was 29.8 ms in Python and 12.1 ms in
Node, which is the resolution. Seconds a reader still got `404` after the insert returned, 20 trials, one
unloaded instance:

```text
                                     still 404 after the insert returned, s: median / p99 / max
                                     Python                     Node
no negative caching                  below resolution (1st poll 200, all 20, both runtimes)
NEG_TTL=5                            3.21 / 4.89 / 4.89         3.21 / 4.89 / 4.89
                                     (largest gap 26.9 ms)      (largest gap 11.9 ms)
NEG_TTL=5, the creator deletes key   below resolution (1st poll 200, all 20, both runtimes)
Bloom filter, not added on create    all 20 still 404 at the 3 s timeout, both runtimes
Bloom filter, added on create        below resolution (1st poll 200, all 20, both runtimes)
```

**Cache penetration and a Bloom filter.** `BF.RESERVE blog:ids:next 0.01 100000`, read every ID, `BF.MADD`
them, `RENAME` to `blog:ids`: a read finds none or a whole one. A create sends `BF.INSERT <key> NOCREATE
ITEMS <id>` to both keys in one `MULTI`, so a row committed after the read reaches the new filter and a
lost one stays lost; `BF.ADD` would create one holding only that ID (Redis, BF.ADD, BF.INSERT).
`BF.EXISTS` answers `0` for a missing key too (Redis, BF.EXISTS), so a read sends `EXISTS` with it:

```python
    if BLOOM == "on":
        try:
            async with cache.pipeline(transaction=True) as p:  # MULTI/EXEC: filter there? aid in it?
                p.exists(BLOOM_KEY)
                p.execute_command("BF.EXISTS", BLOOM_KEY, aid)
                filter_there, maybe_present = await p.execute()
            if filter_there and not maybe_present:
                return answer(None, "BLOOM", "-")
        except RedisError:
            pass  # fail open: the cache and the database answer as without the filter
```

Node sends `cache.multi().exists(BLOOM_KEY).bf.exists(BLOOM_KEY, id.toString()).execTyped()` and answers
`404` only when the first reply is `1` and the second `false`, inside the same fail-open `catch`. With
the filter, 31 of 6,601 Python requests and 235 of about 45,000 Node requests in the window passed it and
reached the database (0.47% and 0.52%, the same IDs in every run), against every request with negative
caching alone, since every ID is new. Over 100,000 IDs known to be absent the measured false-positive
rate was 0.52% against the configured 1%, and 0.06% against 0.1%; no present ID was reported absent.
`BF.INFO` gives 137,944 bytes for capacity 100,000 at 1%, 197,856 at 0.1%. The load runs read with
`BF.EXISTS` alone and the create checks used `BF.ADD`, the same while the filter is whole. Forced on one
unloaded instance, 20 IDs per check, each runtime: key deleted (a restart without persistence, or an
eviction), all 20 existing IDs answered `404`, none with `EXISTS`; then one `BF.ADD`, all 20 even with
`EXISTS`, none with the `MULTI`. Created between a rebuild's read and its `RENAME`, all 20 new IDs
answered `404` after it with `BF.ADD`, none with the `MULTI`, which left the create rows unchanged.

**A hot key.** On three shards by consistent hashing, 26568 (8.24% of requests) lands on b. Two fixes,
for that key only: an in-process copy for 1 s (`HOT_FIX=near`), or three copies, its key with `#0`–`#2`
appended, read in turn, which hash to a, b and c (`HOT_FIX=copies`). Commands each shard served in the
window:

```text
                 a                     b                     c                     b's share
Python, no fix   2,980 [2,978–2,980]   3,666 [3,663–3,669]   3,181 [3,181–3,181]   0.373 [0.373–0.373]
Python, near     2,980 [2,977–2,980]   3,128 [3,128–3,131]   3,181 [3,181–3,181]   0.337 [0.337–0.337]
Python, copies   3,167 [3,166–3,167]   3,289 [3,287–3,290]   3,369 [3,369–3,370]   0.335 [0.335–0.335]
Node, no fix     17,110 [17,107–17,228] 21,151 [21,145–21,322] 18,064 [18,061–18,074] 0.375 [0.375–0.377]
Node, near       17,235 [17,118–17,250] 17,603 [17,462–17,610] 18,224 [18,075–18,229] 0.332 [0.332–0.332]
Node, copies     18,482 [18,361–18,499] 18,820 [18,680–18,829] 19,471 [19,341–19,477] 0.331 [0.331–0.331]
```

One Node copies run dropped 56 measured iterations, with p99 70 ms and every shard's CPU near 1.6 s
(cause not established); it is left out, and the arm's third run is a rerun in a later sitting.

With no fix, 26568's reads were 15.4% of b's commands in Python and 17.7% in Node, and b used the most
CPU (Python 0.264 s against 0.224 and 0.236; Node 1.048 s against 0.899 and 0.943). The 1 s copy sent
26568 to b about once a second (29 of 564 reads in Python, 30 of 3,751 in Node) and left b with a third
of the commands; so did the three copies, by spreading it over all three. No shard is near its limit here
(about one CPU-second in 30 s); the fixes change b's share, which decides which one saturates first.

**Sharding.** Both services pick a shard from the first four bytes of the key's MD5, by modulo or on a
ring with 100 points per shard:

```typescript
/** The first 4 bytes of MD5 as an unsigned integer: the same in every process and runtime. */
function md5u32(text: string): number {
  return createHash("md5").update(text).digest().readUInt32BE(0);
}

/** Consistent hashing: each shard owns VNODES points on a circle of 2**32. */
class Ring {
  private readonly hashes: number[];
  private readonly names: string[];

  constructor(names: string[], vnodes: number) {
    const points = names.flatMap((name) =>
      Array.from({ length: vnodes }, (_, i): [number, string] => [md5u32(`${name}#${i}`), name]));
    points.sort((p, q) => p[0] - q[0] || (p[1] < q[1] ? -1 : p[1] > q[1] ? 1 : 0));
    this.hashes = points.map((p) => p[0]);
    this.names = points.map((p) => p[1]);
  }

  node(key: string): string {
    const h = md5u32(key);
    let lo = 0;
    let hi = this.hashes.length;
    while (lo < hi) { // the first point above h, as Python's bisect_right
      const mid = (lo + hi) >> 1;
      if (this.hashes[mid] <= h) lo = mid + 1;
      else hi = mid;
    }
    return this.names[lo % this.hashes.length];
  }
}
```

Over the 100,000 article keys, the two runtimes gave identical counts:

```text
                     keys moved        all to the    reads moved   keys per shard after
                     of 100,000        new shard?
2 -> 3, modulo       66,782 (0.668)    no (33,391)   0.647         33,147 / 33,462 / 33,391
2 -> 3, ring         33,360 (0.334)    yes           0.317         32,884 / 33,756 / 33,360
3 -> 4, modulo       75,052 (0.751)    no (24,972)   0.747         24,816 / 24,829 / 25,383 / 24,972
3 -> 4, ring         21,871 (0.219)    yes           0.189         21,932 / 28,619 / 27,578 / 21,871
```

**A lost shard.** One instance on the three-shard ring. About 9 s into the window shard b, which holds
26568, was stopped; requests for its keys got a connection error and went to the database (`X-Cache:
SKIP`). Before the stop, and from 1 s after it to the end of the window, medians of three runs:

```text
                 to the database        SKIP share               GET p50 / p99 ms
Python before    96.2/s [96.1–97.0]     0 [0–0]                  0.96 [0.96–0.96] / 5.89 [5.79–5.92]
Python after     140.7/s [140.4–141.0]  0.382 [0.382–0.383]      3.18 [3.16–3.21] / 5.55 [5.54–5.60]
Node before      434.0/s [431.8–444.7]  0.001 [0–0.016]          0.69 [0.68–0.70] / 3.75 [3.32–3.94]
Node after       808.0/s [807.0–809.5]  0.387 [0.387–0.387]      0.88 [0.87–0.90] / 2.73 [2.71–3.83]
```

In two Node runs some requests answered `SKIP` before the recorded stop; in one, the stop was recorded as
ending 225 ms before it was issued (cause not established). The "after" figures agree in all three runs.

The share matches the requests whose key maps to b in that stretch, computed from the ring and the
stream (0.382 Python, 0.387 Node): b held a third of the keys, but 26568 added 8% of the requests. The
database took 1.5 times its load in Python and 1.9 times in Node, at once, with no error anywhere.

### Find the bug

The Python service's ring: two instances (CPython 3.14.8, default settings) behind round robin, three
shards, 100 points each:

```python
class Ring:
    """Consistent hashing: each shard owns VNODES points on a circle of 2**32."""

    def __init__(self, names: list[str], vnodes: int) -> None:
        points = sorted((hash(f"{name}#{i}") % 2**32, name) for name in names for i in range(vnodes))
        self.hashes = [h for h, _ in points]
        self.names = [n for _, n in points]

    def node(self, key: str) -> str:
        i = bisect.bisect_right(self.hashes, hash(key) % 2**32) % len(self.hashes)
        return self.names[i]
```

<details><summary>Answer</summary>

`hash()` of a `str` is salted per process: unless `PYTHONHASHSEED` is set, every interpreter draws its
own seed, so each instance builds a different ring and sends the same key to a different shard. Nothing
fails: each instance misses where the other filled, and the key is stored twice. Two instances at 220
req/s, three runs each: at the end, 321 [317–335] of 3,885 keys were on two shards; the hit ratio was
0.5586 [0.5554–0.5593] against 0.5951 [0.5951–0.5951] with the fix, and article queries in the window
2,914 [2,911–2,936] against 2,673 [2,672–2,674]. In one process, and in any test that runs one, the ring
is consistent. Fix: a hash that is the same in every process and runtime, in both places:

```python
def md5_32(text: str) -> int:
    """The first 4 bytes of MD5 as an unsigned integer: the same in every process and runtime."""
    return int.from_bytes(hashlib.md5(text.encode()).digest()[:4], "big")

        points = sorted((md5_32(f"{name}#{i}"), name) for name in names for i in range(vnodes))
        i = bisect.bisect_right(self.hashes, md5_32(key)) % len(self.hashes)
```

The snippet is `ring_ftb.py`, which ran (`RING_HASH=builtin`); the fix is the service's own `Ring`
(`RING_HASH=md5`), which every other sharded number here comes from.

</details>

## Tradeoffs & when it's wrong

**Negative caching, or not caching misses.** For negative caching: a repeated absent ID costs a Redis
read instead of a query (database queries 220 → 89 per second in Python, 1,501 → 374 in Node), and one
line in the fill. Against: an ID created while its `404` is cached stays invisible for up to the negative
TTL unless the creator deletes the key (up to 4.89 s here with a 5 s TTL); every distinct absent ID takes
a key (60,000 keys from one Node run of distinct IDs); and it does nothing for IDs requested once. For
not caching misses: a new ID is visible at once with no write-path work, and no memory goes to absences.
Against: every request for an absent ID is a query, which an attacker or a broken client can send at any
rate.

**A Bloom filter, or negative caching alone.** For the filter: it stops distinct absent IDs, which
negative caching cannot (31 of 6,601 Python requests reached the database), in 138 KB for 100,000 IDs.
Against: one more Redis round trip on every request, present or absent; every create must add to it (or
a new ID answers `404` until the filter is rebuilt: all 20 here); it cannot delete, so removed IDs pass
forever; once Redis loses or evicts it, every request reaches the database until it is rebuilt.

**Near-cache, or copies, for a hot key.** For an in-process copy: nearly all the hot key's reads leave
Redis (b's share of commands 0.375 → 0.332 in Node); no write path changes if a second of lag is
acceptable. Against: each instance holds its own copy, which drifts ([In-process
caching](in-process-caching.md)), and a write must reach every instance or wait out the copy's TTL. For
copies under suffixed keys: still one shared app cache, and the load spreads across shards (0.375 →
0.331). Against: k times the memory and k misses to fill, and a write must delete all k copies, on k
shards.

**A sharded cache, or one larger instance.** For sharding: memory and CPU add up across servers, and a
lost server loses only its share of keys (0.387 of requests here, at 1.9 times the database load).
Against: the client must route every key the same way in every process (the Find the bug), adding a shard
moves keys (a third under a ring, two thirds under modulo, going from 2 to 3), one hot key still lands on
one shard, and multi-key commands need all their keys on one shard. For one instance: no routing, every
command available, one thing to run. Against: its memory and its one CPU are the limit, and losing it
sends every request to the database.

### What would change the answer

- **Can an ID that is absent now be created later?** If so, the creator must delete the negative entry
  (and add to any Bloom filter) or accept a negative TTL of invisibility; if IDs never come back (deleted
  for good, or out of range), a long negative TTL is safe.
- **Are absent IDs repeated, or each new?** Repeated (a broken link, a popular deleted page): negative
  caching. Each new (scans, guessing, an attack): a Bloom filter, or reject malformed or out-of-range IDs
  before any lookup.
- **Does one key take a large share of its server's work?** If so (8.24% of all requests on one of three
  shards here), give it an in-process copy if a second of lag is acceptable, or copies across shards if
  it must stay in a shared app cache; if load is even, neither.
- **Will shards be added or removed while serving?** Then use consistent hashing, which moved a third of
  the keys going from 2 to 3 shards where modulo moved two thirds; with a fixed shard count, modulo is
  as good and simpler.
- **Can the database take a shard's share of the load at once?** If not, size for the loss of a shard
  or send a lost shard's keys to a small spare pool rather than the database (Facebook's Gutter, from
  Nishtala et al. §3.3; not built here); if it can, a lost shard is a miss storm it absorbs.

## Failure modes & operational cost

- **Invisible creates.** A cached `404` hides a new row until its TTL ends; nothing reports it.
- **Keys for nothing.** Negative entries for distinct absent IDs fill memory and, under `allkeys-lru`,
  can evict entries that hold data (not measured here).
- **A Bloom filter out of step.** IDs not added on create, or not to a rebuild's key, answer `404` until
  the next rebuild; every ID does once the filter is lost (read without `EXISTS`) or `BF.ADD` revives it.
- **A hot shard.** CPU and commands concentrate where the hot key lives; a per-shard dashboard shows it,
  a cluster-wide one hides it.
- **Routing that differs between processes**, by hash seed (the Find the bug), configured shard order or
  hashing-code version: each instance fills its own copy, and the hit ratio falls with no error.
- **A lost shard** sends its keys to the database until it is back, then refills from empty.
- **Cost:** one Redis server per shard to run and watch; the filter's memory and its rebuild job.

## Open questions / to verify

Checked here: every number and snippet above, and that `redis:8.12.2` answers `BF.RESERVE`, `BF.ADD`,
`BF.INSERT … NOCREATE`, `BF.EXISTS` and `RENAME` of a filter (its module list includes `bf`). Not checked:

- Redis Cluster: 16,384 hash slots, multi-key commands only within one slot, hash tags `{...}` to put
  keys in one slot, and resharding while serving: from the docs, nothing here ran on a cluster.
- Ejecting a dead shard from the ring (its keys move to the next shard and refill); not built.
- `redis-cli --hotkeys` and `OBJECT FREQ` under an LFU policy to find hot keys; not run.
- Scalable Bloom filters past their capacity (`EXPANSION`), and Cuckoo filters (which can delete).
- Managed Redis services' module and command support.

## Sources

- Andrews, [RFC 2308: Negative Caching of DNS Queries (DNS NCACHE)](https://www.rfc-editor.org/rfc/rfc2308), 1998, §1, §5 (read 2026-12-22)
- Bloom, ["Space/Time Trade-offs in Hash Coding with Allowable Errors"](https://doi.org/10.1145/362686.362692), CACM 13(7), 1970 (not read here; cited for the idea)
- Karger et al., ["Consistent Hashing and Random Trees"](https://www.cs.princeton.edu/courses/archive/fall09/cos518/papers/chash.pdf), STOC 1997, abstract (read 2026-12-22)
- Nishtala et al., ["Scaling Memcache at Facebook"](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf), NSDI 2013, §3.1, §3.2.3, §3.3 (read 2026-12-22)
- Redis, ["BF.ADD"](https://redis.io/docs/latest/commands/bf.add/) and ["BF.INSERT"](https://redis.io/docs/latest/commands/bf.insert/): a missing key, `NOCREATE` (read 2026-12-23)
- Redis, ["BF.EXISTS"](https://redis.io/docs/latest/commands/bf.exists/): return information (read 2026-12-23)
- Redis, ["BF.RESERVE"](https://redis.io/docs/latest/commands/bf.reserve/): error rate, capacity, scaling (read 2026-12-22)
- Redis, ["Scale with Redis Cluster"](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/): hash slots, hash tags (read 2026-12-22; not run)
