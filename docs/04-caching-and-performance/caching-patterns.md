---
title: "Caching patterns: cache-aside, read-through, write-through, write-behind, refresh-ahead"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-22
---

## What it is

A caching pattern says where reads and writes go when a cache sits in front of the system of record:
who loads a missing value, who writes the cache, and what a request does when the cache fails. Five
terms, used with these meanings throughout Phase 4:

- **Cache-aside:** the application looks in the cache; on a miss it reads the store and fills the cache
  itself. The cache knows nothing about the store, and writes go to the store only. The Redis read path
  in [Redis fundamentals](redis-fundamentals.md) is cache-aside.
- **Read-through:** the cache owns a loader. Callers ask only the cache; on a miss the cache calls the
  loader, stores the result and returns it.
- **Write-through:** a write commits to the store and then sets the new value in the cache, in the same
  request, so the cache holds it when the write returns.
- **Write-behind** (or write-back): a write sets the new value in the cache and queues the write; the
  request returns, and a worker applies queued writes to the store later.
- **Refresh-ahead:** a read that hits an entry in the last fraction of its TTL starts a reload in the
  background, so an entry that keeps being read is replaced before it expires.

| Pattern | Loads a miss | Writes the cache | A write goes to | Redis stopped (observed) |
|---|---|---|---|---|
| Cache-aside | the handler | the handler, after a miss | the store | reads from the database; writes unaffected |
| Read-through | the cache object | the cache object, after a miss | the store | as cache-aside |
| Write-through | the handler | after a miss, and after each write | the store, then the cache | reads as above; writes commit, the cache is not set |
| Write-behind | the handler | each write | the cache and a queue; a worker writes the store | reads as above; writes refused with `503` |
| Refresh-ahead | the handler | after a miss, and a background reload | the store | as cache-aside |

How far behind the store each is belongs to [Consistency implications](cache-consistency.md); removing
entries on change, to [Invalidation strategies](cache-invalidation.md).

## Why it exists (what came before)

The write terms come from processor caches, where a store goes to memory at once or marks the line
dirty until it leaves. Products that sit between an application and a database took the other names for
a cache that talks to the database itself (Open questions). Web applications that put memcached beside a
database kept the cache passive: Facebook's memcache paper describes "a *demand-filled look-aside*
cache", where the web server fills it on a miss and, on a write, "sends a delete request to memcache",
"because deletes are idempotent" (Nishtala et al. 2013, §2).

## Smallest example

**Setup.** The [reference workload](load-testing.md#the-reference-workload) on an AMD Ryzen 7 5800X (16
logical CPUs). One instance of each service on host CPUs 0,1,8,9: CPython 3.14.8 with FastAPI 0.168.3,
Node 24.24.0 with Express 5.3.0. PostgreSQL 18.7 and Redis 8.12.2 (`redis:8.12.2`, persistence off, 256
MB, `allkeys-lru`, TTL 60 s unless stated) run in the Docker Desktop VM, reached with [Redis
fundamentals](redis-fundamentals.md)' clients (redis-py 8.2.1, node-redis 6.4.0); k6 v2.4.0 on CPUs
4–7,12–15. Both services gained `PUT /articles/{id}` with `{"title": "..."}`: one statement sets `title`
and `updated_at = now()`, then `204`; a bad ID `404`, a bad title (1–200 code points) `422`. Writes
replay a second Zipf stream (seed 17, article 26568 at 8.41%). `PATTERN` selects the pattern; keys come
from [`article_key`](cache-key-design.md).

**Load.** Open model at half the saturation values (Python 440 req/s, Node 3,000 req/s: clean-run
thresholds from one session, not ceilings). Each run: 10 s warm-up, then a 30 s measured window, from an
empty cache; three runs per arm, interleaved, in one session per comparison. A Python read-only run
measures 6,600–6,601 requests and a Node one 45,000–45,001; with writes, 6,000–6,001 `GET`s and 600–601
`PUT`s (Python) or 40,498–40,501 and 4,050–4,051 (Node). Percentiles are nearest-rank over the window;
tables give median [min–max].

**Read-through.** The handler calls `articles.get(aid)`; only this object touches the database:

```python
    async def get(self, article_id: int) -> tuple[bytes | str | None, str]:
        key = article_key(article_id)
        try:
            cached = await self.client.get(key)
        except RedisError:
            return await self.loader(article_id), "SKIP"
        if cached is not None:
            return cached, "HIT"
        body = await self.loader(article_id)
        # ... if body is not None: SET it with ex=self.ttl, ignoring RedisError
        return body, "MISS"
```

```typescript
  async get(id: bigint): Promise<[string | null, string]> {
    const key = articleKey(id);
    let cached: string | null;
    try {
      cached = await this.client.get(key);
    } catch {
      return [await this.loader(id), "SKIP"];
    }
    if (cached !== null) return [cached, "HIT"];
    const body = await this.loader(id);
    // ... if body !== null: SET it with EX this.ttl, ignoring errors
    return [body, "MISS"];
  }
```

**Write-through.** `SQL_WRITE_RETURNING` updates the row and returns it joined to its author in one
statement; the body is rendered and set after the commit:

```python
async def put_through(key: str, aid: int, title: str) -> Response:
    async with pool.connection() as conn:  # commits when the block exits
        cur = await conn.execute(SQL_WRITE_RETURNING, (title, aid))
        row = await cur.fetchone()
    if row is None:
        return not_found()
    try:
        await cache.set(key, render(row), ex=TTL)
        state = "SET"
    except RedisError:
        state = "SKIP"
    return Response(status_code=204, headers={"X-Cache": state})
```

```typescript
async function putThrough(key: string, id: bigint, title: string, res: express.Response): Promise<void> {
  const { rows } = await pool.query<Row>(SQL_WRITE_RETURNING, [title, id.toString()]); // autocommit
  const row = rows[0];
  if (row === undefined) return notFound(res);
  let state = "SET";
  try {
    await cache.set(key, render(row), { expiration: { type: "EX", value: TTL } });
  } catch {
    state = "SKIP";
  }
  res.status(204).set("X-Cache", state).end();
}
```

**Write-behind.** The request takes the cached body (or the database's, `404` if neither), changes it,
and stores it and appends the write to a stream in one `MULTI`/`EXEC`: no other client's command runs
between them, and a connection lost before `EXEC` runs neither, though Redis does not roll back the
`SET` if the `XADD` fails inside `EXEC` (Redis, Transactions). `at` is the write's time in milliseconds;
a Redis error answers `503`:

```python
        async with cache.pipeline(transaction=True) as p:  # MULTI/EXEC: the entry and the queued write
            p.set(key, dumps(doc), ex=TTL)
            p.xadd(WB_STREAM, {"id": str(aid), "title": title, "at": str(at)})
            await p.execute()
```

```typescript
    await cache // MULTI/EXEC: the entry and the queued write
      .multi()
      .set(key, JSON.stringify(doc), { expiration: { type: "EX", value: TTL } })
      .xAdd(WB_STREAM, "*", { id: id.toString(), title, at: String(at) })
      .execTyped();
```

A worker in a consumer group reads up to 1,000 entries, keeps the last write per article, applies them
in one transaction, then `XACK`s and `XDEL`s them in one `MULTI` and sleeps 1 s. It starts with its own
unacknowledged entries (ID `0`, then `>`), the fix in [Redis beyond caching](redis-beyond-caching.md).

**Refresh-ahead.** A hit reads the value and its `PTTL` in one `MULTI`. When `0 < pttl <=
REFRESH_FRACTION * TTL * 1000` and this instance has no reload of the key in flight, it starts one in the
background (`load`, `SET ... EX`, errors swallowed) and answers the hit at once.

**Same behaviour in both runtimes.** 428 requests (reads, 35 writes and the reads after them, `404`s, 18
malformed bodies, alias spellings) gave identical status, body and `X-Cache` in Python and Node for every
pattern, with Redis up and stopped. Stopped, only write-behind refused writes (`503` to all 35, and to
one for an unknown ID). Up, 12 of the 36 reads that follow a write returned the old title under
cache-aside, read-through and refresh-ahead; none did under write-through or write-behind, or with no
cache.

**Read-through against cache-aside.** Reads only, at the rates above; no run dropped or failed a
request. Milliseconds; hit ratio by the client, equal to Redis's counts:

```text
                      p50               p99               mean              hit ratio  service CPU (s/s)
Python 220/s  aside   0.91 [0.91–0.92]  5.59 [5.57–5.60]  2.21 [2.21–2.22]  0.5951     0.278 [0.278–0.279]
       read-through   0.92 [0.91–0.92]  5.69 [5.61–5.72]  2.24 [2.22–2.25]  0.5951     0.281 [0.280–0.281]
Node 1,500/s  aside   0.61 [0.61–0.62]  2.67 [2.60–2.73]  0.94 [0.93–0.94]  0.7511     0.303 [0.290–0.306]
       read-through   0.62 [0.61–0.62]  2.59 [2.57–2.59]  0.93 [0.93–0.93]  0.7511     0.282 [0.281–0.285]
```

Same requests, same Redis commands: p50, mean and hit ratio did not differ. p99 differed by 2–3% in
opposite directions (Python's higher under read-through, Node's lower), and so did service CPU (Python
0.278 against 0.281, Node 0.303 against 0.282); the cause was not established.

**Write latency.** Reads at 10 times the write rate, each from its stream; restore, flush and checksum
before each run; the worker on the service's CPUs. Writes had their own 10 virtual users (sharing the
readers' 100, 4–8 Python `PUT`s per run failed with a reset). One round per runtime dropped iterations
and was replaced by a fourth. Milliseconds:

```text
                         PUT p50           PUT p99            PUT mean          GET p99           hit ratio  service CPU
Python 200+20/s  plain   2.78 [2.50–3.53]  5.69 [5.51–6.33]   3.27 [2.93–3.58]  5.72 [5.56–7.10]  0.5877     0.268 [0.265–0.295]
         write-through   5.52 [4.97–5.60]  9.25 [8.74–10.39]  5.63 [5.15–5.79]  7.16 [6.99–7.54]  0.5972     0.312 [0.308–0.318]
          write-behind   1.88 [1.76–2.19]  8.89 [7.38–10.11]  3.13 [2.84–3.28]  6.89 [6.43–7.88]  0.5973     0.291 [0.279–0.314]
Node 1,350+135/s plain   1.27 [1.24–1.29]  2.86 [2.38–2.93]   1.36 [1.30–1.37]  2.99 [2.66–3.16]  0.7429     0.293 [0.290–0.294]
         write-through   2.26 [2.16–2.36]  4.56 [3.79–4.74]   2.37 [2.24–2.47]  3.22 [2.70–3.41]  0.7501     0.338 [0.326–0.358]
          write-behind   1.38 [1.35–1.40]  3.68 [3.66–4.01]   1.58 [1.54–1.61]  3.27 [2.86–3.28]  0.7502     0.322 [0.321–0.337]
```

Write-through made the median write 1.8 to 2 times slower and raised the hit ratio by under a point: only
rewritten entries gain. Write-behind had the lowest Python median, not the lowest p99. One candidate is a
write whose entry is missing, which loads it before the `MULTI`; every write answered `X-Cache: QUEUED`,
so hit and miss writes were not split and this is not established. Its worker (0.003 and 0.013 CPU s/s)
applied 802 queued writes as 741–742 updates (Python) and 5,400 as 4,262–4,270 (Node): more writes per
interval, more repeats to merge.

**Write-behind loses what is queued.** 50 writes/s for 30 s; at 15 s the worker (`kill -9`) or the
Redis container (`SIGKILL`, persistence off) was killed and replaced 5 s later. A write is lost when its
client got `204` and neither it nor a later write to that article reached the database. Three trials
each, restore and checksum before each:

```text
                         acknowledged   refused (503)   lost          queue at most
worker killed   Python   1,500 each     0               0, 0, 0       293 entries while it was down
                Node     1,500 each     0               0, 0, 0       282–285
Redis killed    Python   1,246–1,249    251–254         34, 25, 28
                Node     1,250 each     250 each        27, 17, 24
```

The worker's death cost nothing: the queue waited in Redis. Redis's death cost every acknowledged write
not yet applied, about the last half-second; the refused ones were not lost, since their clients knew.

**Refresh-ahead against expiry.** Reads only, TTL 10 s so that entries expire inside a run,
`REFRESH_FRACTION` 0.2 (a hit with 2 s or less left reloads), at the rates and protocol under **Load**.
In Node the first run after the services started dropped 4 warm-up iterations, and 6 in a whole rerun;
the Node rows are a third session in which each service first took one discarded pre-warm run:

```text
                       hit ratio  p50 ms            p99 ms            service CPU (s/s)    misses + reloads, whole run
Python 220/s  expiry   0.4769     3.14 [3.13–3.14]  6.53 [5.61–6.58]  0.332 [0.325–0.333]  4,666 + 0
       refresh-ahead   0.5036     2.92 [2.73–2.94]  7.27 [6.48–7.29]  0.371 [0.361–0.374]  4,490 + 320
Node 1,500/s  expiry   0.6345     0.72 [0.70–0.73]  3.16 [2.89–3.23]  0.334 [0.334–0.339]  22,341 + 0
       refresh-ahead   0.6609     0.71 [0.71–0.83]  3.12 [3.02–3.89]  0.372 [0.361–0.402]  21,155 + 2,180
```

The miss ratio fell by 2.7 and 2.6 points. A 40 s Python run reads 3,885 articles for the first time, so
only 781 of its 4,666 misses were re-reads after expiry; refresh-ahead removed 176 of them (Node: 1,186
of 5,248), those read in their last 2 s. Reloads outnumbered the misses saved, so the database did 3.1%
and 4.4% more reads. Redis counted twice the client's hits and misses, as `PTTL` is a lookup too.
Python's median fell (3.14 → 2.92 ms) and Node's latency stayed within the spread; CPU rose 11–12% in
both.

### Find the bug

The write-behind worker, run as two replicas in one group (`WORKER_NAME` `w-a`, `w-b`) to apply faster:

```python
APPLY = """UPDATE articles SET title = %(title)s, updated_at = to_timestamp(%(at)s / 1000.0)
WHERE id = %(id)s"""


async def apply_forever(cache: Redis, db: psycopg.AsyncConnection) -> None:
    start = "0"  # this consumer's unacknowledged entries first, then new ones
    while True:
        reply = cast(Batches, await cache.xreadgroup(GROUP, CONSUMER, {STREAM: start}, count=1000,
                                                     block=1000))
        entries = reply[0][1] if reply else []
        # ... when the "0" read comes back empty, start = ">" and the loop continues
        if entries:
            latest = {int(f["id"]): (f["title"], int(f["at"])) for _eid, f in entries if f}
            async with db.transaction():
                async with db.cursor() as cur:
                    await cur.executemany(APPLY, [{"title": t, "at": at, "id": i}
                                                  for i, (t, at) in latest.items()])
            ids = [eid for eid, _f in entries]
            async with cache.pipeline(transaction=True) as p:  # MULTI/EXEC
                p.xack(STREAM, GROUP, *ids)
                p.xdel(STREAM, *ids)
                await p.execute()
        if start == ">":
            await asyncio.sleep(1.0)  # WB_INTERVAL
```

<details><summary>Answer</summary>

Two consumers in one group split the stream, so two writes to one article can go to different workers,
and the database keeps whichever transaction commits last, not whichever write came last. Forced with 2 s
injected into worker A between its `XREADGROUP` and its transaction: A alone ran while `race-old` was
written to article 26568; once A had read it, B started and `race-new` was written; B applied it, then A
applied the older one. 10 of 10 trials ended with `race-old` in the database while the cache served
`race-new`, which readers lose when the entry expires; the Node worker, 10 of 10. Fix: apply a write only
if its stream entry ID (`<ms>-<seq>`, assigned by Redis in the `MULTI` that set the cache) is above the
last one applied, kept in two `bigint` columns (default 0); pass each article's last entry ID with its
write as `ms` and `seq`, and use this as `APPLY`:

```python
APPLY_ORDERED = """UPDATE articles SET title = %(title)s, updated_at = to_timestamp(%(at)s / 1000.0),
wb_ms = %(ms)s, wb_seq = %(seq)s WHERE id = %(id)s AND (wb_ms, wb_seq) < (%(ms)s, %(seq)s)"""
```

Same forcing in one later session, on a busy host: 0 of 10 in each runtime (unguarded, 10 of 10).
Guarding on the timestamp (`updated_at < to_timestamp(at / 1000.0)`) also gave 0 of 10, but two entries
`XADD`ed with one `at`, the second once the first was applied, kept the older title 10 of 10 under it, 0
of 10 under the entry ID, each runtime. One consumer per partition of articles also keeps order.

</details>

## Tradeoffs & when it's wrong

**Cache-aside or read-through.** For cache-aside: each call site sees the cache and decides key, TTL and
what to do when Redis fails, with nothing to learn beyond the client. Against: those lines repeat at
every call site, each copy a place to get the key or failure path wrong ([Redis
fundamentals](redis-fundamentals.md)' Find the bug was one). For read-through: one object owns all of it,
callers cannot mis-key, and a [stampede](cache-stampede.md) guard goes in once. Against: every read
depends on that object and its one-key-one-value loader. Median latency did not differ; p99 and CPU
differed by a few percent, in opposite directions per runtime.

**Plain write, write-through or write-behind.** A plain write costs only the database; readers get the
old version until the entry expires. Write-through renders and sets in the request (median write 2.78 →
5.52 ms in Python, 1.27 → 2.26 in Node) and readers get the new version from the response on; a failed
`SET` leaves the old one for a TTL, and concurrent writes can set the cache out of commit order
([Invalidation strategies](cache-invalidation.md)). Write-behind skips the database when the entry is
cached (1.88 against 2.78 ms in Python; 1.38 against 1.27 in Node, why not established), merges repeated
writes (5,400 into about 4,266 in Node) and absorbs bursts the database could not. Against: the database
lags by an interval, a lost Redis loses acknowledged writes (17–34 here), writes are refused while it is
down, and ordering needs the Find the bug's guard. Making a write durable before acknowledging it and
publishing it from the transaction is the opposite design: [Phase 6 — The transactional
outbox](../06-async-and-distributed/transactional-outbox.md).

**Refresh-ahead or plain expiry.** For refresh-ahead: entries read often stop expiring under their
readers (22–23% of expiry misses removed here). Against: it reloads entries nobody reads again (2,180
reloads saved 1,186 misses in Node), costs CPU and database reads, and cannot help first reads, which
were most misses. A longer TTL with invalidation on write may buy more.

### What would change the answer

- **How many call sites read the same entity?** One or two: cache-aside keeps the cache visible where it
  is used. Many: read-through puts key, TTL and failure handling in one place.
- **What is the write rate against the read rate?** Low (10% here): write-through's extra work is small
  in total. High, or in bursts past the database: write-behind absorbs it, if its losses are acceptable.
- **Can an acknowledged write be lost?** No: commit to the store first (plain or write-through). Yes,
  up to the last interval's writes: write-behind, with Redis persistence measured for that loss.
- **Must readers see a write at once?** If so, every fill and the writer's own store must refuse an older
  version (versioned values, the writer storing the new body, or leases: 0 of 20 in [Invalidation
  strategies](cache-invalidation.md)). Without that, a fill that loaded the row before the commit can land
  after the writer: forced against delete-after-commit there, it kept the old title a whole TTL, 20 of 20;
  write-through was not forced here. Write-behind is at once only through the cache: its database was up
  to 0.95 s behind ([Consistency implications](cache-consistency.md)). If a TTL of the old version is
  acceptable, a plain write with expiry.
- **Are expiries of hot entries a large share of misses?** If so, refresh-ahead removes them for extra
  reloads; if first reads dominate, as here, it buys a few points.
- **Can more than one worker apply writes?** If so, the apply must be conditional on a version, or the
  stream partitioned by article (not run here); one worker needs neither.

## Failure modes & operational cost

- **Write-behind loses what Redis held** (17–34 acknowledged writes per kill) and refuses writes while
  Redis is down.
- **Write-behind reorders writes across consumers:** the Find the bug, 10 of 10 when forced; a guard on
  `at` instead drops a write in the same millisecond as the last applied (10 of 10) and trusts clocks.
- **Write-through's `SET` can fail after the commit:** the response is `204`, the old version stays.
- **Refresh-ahead's reloads run outside any request,** holding pool connections and CPU.
- **Read-through hides the cache:** a slow Redis shows up in every caller at once.
- **Cost to run:** write-behind adds a worker, a stream to watch (length, pending) and Redis persistence;
  the others add only code.

## Open questions / to verify

Checked here: every snippet and number above (mypy 2.5.0, TypeScript 7.1.2, strict). Not checked:

- Redis persistence under write-behind: what `appendfsync everysec` or `always` loses on a crash and
  costs per write. Every run here had persistence off.
- Where the names come from: data grids such as Oracle Coherence document read-through, write-behind
  and refresh-ahead; not read here.
- Ordering across a stream recreated after Redis is lost, or across several streams; not tried.
- Refresh-ahead at other fractions and TTLs (only 0.2 of 10 s ran); `XACKDEL` (on the `XREADGROUP`
  page) in place of `XACK` plus `XDEL`; pub/sub or `CLIENT TRACKING` to tell a cache about writes.

## Sources

- Nishtala et al., ["Scaling Memcache at Facebook"](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf), NSDI 2013, §2 (read 2026-12-22)
- Redis, ["Transactions"](https://redis.io/docs/latest/develop/using-commands/transactions/): serialized execution, no rollback (read 2026-12-22)
- Redis, ["XADD"](https://redis.io/docs/latest/commands/xadd/): entry ID format `<ms>-<seq>` (read 2026-12-23)
- Redis, ["XREADGROUP"](https://redis.io/docs/latest/commands/xreadgroup/): consumer groups split a stream; ID `0` re-reads pending entries (read 2026-12-22)
