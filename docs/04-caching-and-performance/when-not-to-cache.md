---
title: "Knowing when _not_ to cache"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-22
---

## What it is

The decision to leave a read uncached, or to take a cache out, because it costs more than it saves or
because serving a copy is wrong. A cache-aside read costs a lookup on every request and a lookup plus a
fill on every miss, as well as memory and the code that keeps copies correct
([invalidation](cache-invalidation.md), [consistency](cache-consistency.md),
[stampedes](cache-stampede.md)). The economics, the break-even
h > L / O and why locality makes a small cache work, are [Cache theory](cache-theory.md)'s. This topic
applies them to the cases where the answer is often no:

- **a low hit ratio**, where most reads pay the cache's cost on top of the work;
- **cheap work**, where the hop to the cache costs about as much as the work it saves;
- **write-heavy data**, where invalidation empties entries before they are read again;
- **personalised or permission-checked data**;
- **reads that tolerate no staleness**, such as a balance or the stock left, read to decide;
- **a slow query or a bloated payload**, which should be fixed before anything is cached in front of it.

## Why it exists (what came before)

A cache is often the first fix reached for, because it can be added beside a slow read without changing
the query, the schema or the callers. Each earlier Phase 4 topic measured something that comes with it:
a miss through Redis that costs more than no cache ([The full cache hierarchy](cache-hierarchy.md)),
copies left behind by races ([Invalidation strategies](cache-invalidation.md)), recomputes at expiry
([Cache stampede](cache-stampede.md)), keys that disagree with the data ([Cache key
design](cache-key-design.md)). HTTP has "do not cache" in the protocol: `no-store` ("a cache
MUST NOT store any part of either the immediate request or the response", RFC 9111 §5.2.2.5) and
`private` ("a shared cache MUST NOT store the response", §5.2.2.7). Application caches have no such
directive; the application decides.

## Smallest example

**Setup.** The [reference workload](load-testing.md#the-reference-workload) on an AMD Ryzen 7 5800X (16
logical CPUs, Docker Desktop VM). One instance per arm on host CPUs 0,1,8,9: CPython 3.14.8 with FastAPI
0.168.3, Node 24.24.0 with Express 5.3.0. PostgreSQL 18.7 (`postgres:18.7`) and Redis 8.12.2
(`redis:8.12.2`, persistence off, 256 MB, `allkeys-lru`, TTL 60 s) run in the VM on CPUs 2,3,10,11,
reached with psycopg 3.3.10, pg 8.23.1, redis-py 8.2.1 and node-redis 6.4.0; k6 v2.4.0, open model, on
4–7,12–15. Cache-aside as in [Caching patterns](caching-patterns.md), keys from
[`article_key`](cache-key-design.md). Reads at Python 220 req/s and Node 1,500 req/s, half the
saturation values (Python 440 req/s, Node 3,000 req/s: clean-run thresholds from one session, not
ceilings). Each run: an empty cache (`FLUSHALL`), 10 s warm-up, 30 s measured (6,600–6,601 Python
`GET`s, 45,000–45,002 Node); three runs per arm, interleaved with the order rotated each round, one
session per runtime per comparison. Every measured window below had 0 dropped iterations and 0 failed
requests, and each service took one discarded pre-warm run first; exceptions are named where they
occur. Figures are median [min–max]; percentiles by integer nearest rank. Hit ratios are the client's
count of `X-Cache` over the window, then Redis's `keyspace_hits` / (hits + misses) over the same window
from 0.5 s samples; over each whole run the two counts were equal in every run.

**A low hit ratio.** The reference stream is Zipf (s = 1.0). A second stream of the same length,
1,000,000 IDs drawn uniformly from 1–100,000 by Python's `Random(23).randint`, has far less reuse
inside a 40 s run: 5.35% of the window's reads at 220 req/s and 30.80% at 1,500 req/s repeat an earlier
ID, against 59.50% and 75.11% for the Zipf stream. Reads only; milliseconds:

```text
                   hit ratio          p50               p99               mean              service CPU (s/s)
Python 220/s, 2026-12-22 20:35–20:44 (load average 1.3–3.2)
  uniform  none    -                3.24 [3.21–3.53]  5.89 [5.27–8.91]  3.31 [3.26–3.82]  0.495 [0.484–0.549]
           aside   0.0535 / 0.0533  4.13 [4.11–4.21]  8.45 [8.00–9.47]  4.18 [4.14–4.38]  0.545 [0.544–0.570]
  Zipf     none    -                3.35 [3.33–3.40]  6.00 [5.98–7.19]  3.35 [3.33–3.48]  0.503 [0.501–0.522]
           aside   0.5951 / 0.5944  0.88 [0.86–0.89]  6.72 [6.16–7.31]  2.27 [2.21–2.38]  0.289 [0.282–0.306]
Node 1,500/s, 2026-12-22 19:30–19:39 (load average 2.3–5.3)
  uniform  none    -                1.01 [0.99–1.01]  2.33 [2.09–2.35]  1.05 [1.03–1.05]  0.447 [0.430–0.447]
           aside   0.3004 / 0.3007  1.85 [1.73–1.87]  4.41 [3.90–4.58]  1.73 [1.59–1.73]  0.508 [0.493–0.512]
  Zipf     none    -                1.01 [1.01–1.01]  2.45 [2.43–2.56]  1.06 [1.06–1.07]  0.453 [0.448–0.454]
           aside   0.7511 / 0.7508  0.63 [0.63–0.63]  2.96 [2.87–2.99]  0.97 [0.97–0.97]  0.314 [0.312–0.314]
```

Hit ratio is client / Redis. Split by `X-Cache`, Node's hits took 0.58–0.64 ms p50 and its
misses 1.88–2.04 ms, against 0.99–1.01 ms with no cache. With a 30% hit ratio the median read was a
miss: the cache made p50 1.8 times worse and the mean 1.6 times worse, and cost the service 14% more
CPU. With 75% hits it cut p50 to 0.63 ms and CPU by 31%, yet the mean fell only from 1.06 to 0.97 ms
and p99 rose from 2.45 to 2.96 ms: each miss paid about 0.9 ms more than an uncached read, and each hit
saved about 0.4. In Python a hit cost about a quarter of an uncached read (per-run class p50s: hits
0.75–0.81 ms, misses 4.17–4.40; the uncached arms' medians 3.24 and 3.35 ms). At a 5% hit ratio its
p50 was 1.3 times worse and its CPU 10% higher; at 60% p50 fell to 0.88 ms, the mean by a third and CPU
by 43%, and p99 did not differ (the spreads overlap). The first Python session (19:21–19:30) was replaced whole by this
one: one of its runs dropped 34 iterations as its in-flight requests climbed, cause not established.
During this one a process from another workload used about one CPU throughout; every run passed the
generator checks.

**Measuring it.** Redis counts every key lookup on the server: "Number of successful lookup of keys in
the main dictionary" for `keyspace_hits` (Redis, `INFO`). Two readings of its counters, a window apart:

```python
async def hit_ratio_over(client: Redis, seconds: float) -> tuple[int, int, float]:
    """Keyspace hits and misses Redis counted over the next `seconds`, and hits / (hits + misses)."""
    before = await client.info("stats")
    await asyncio.sleep(seconds)
    after = await client.info("stats")
    hits = int(after["keyspace_hits"]) - int(before["keyspace_hits"])
    misses = int(after["keyspace_misses"]) - int(before["keyspace_misses"])
    return hits, misses, hits / (hits + misses) if hits + misses else math.nan
```

```typescript
function counter(info: string, name: string): number {
  const m = new RegExp(`^${name}:(\\d+)\\r?$`, "m").exec(info);
  if (m === null) throw new Error(`INFO has no ${name}`);
  return Number(m[1]);
}

/** Keyspace hits and misses Redis counted over the next `seconds`, and hits / (hits + misses). */
async function hitRatioOver(client: Client, seconds: number): Promise<[number, number, number]> {
  const before = await client.info("stats");
  await sleep(seconds * 1000);
  const after = await client.info("stats");
  const hits = counter(after, "keyspace_hits") - counter(before, "keyspace_hits");
  const misses = counter(after, "keyspace_misses") - counter(before, "keyspace_misses");
  return [hits, misses, hits + misses > 0 ? hits / (hits + misses) : NaN];
}
```

`Client` is `typeof client` for the `createClient(...)` that calls it; a missing counter raises in both.
Each ran beside one more uniform cache-aside run (20:54–20:56), started with k6: Python's gave 0.0509
and Node's 0.2928, against the client's 0.0535 and 0.3013, over 6,607 and 45,038 lookups against the
window's 6,601 and 45,001. Their 30 s began before k6's first request: the 30 s span of Redis's own 0.5 s
samples closest to their counts starts 0.9 s before the measured window, while the cache was emptier. A
window must start with the traffic it describes. The counters cover every client and every command
that looks a key up: in [Caching patterns](caching-patterns.md) refresh-ahead's `PTTL` doubled them.
Compare them with the service's own count before trusting either.

**Cheap work.** In [The full cache hierarchy](cache-hierarchy.md)'s session (Phase 4 Part B, 2026-12-21),
a Node read with no cache took 0.93 ms p50 and a Redis hit 0.55 ms, while a Redis `GET` of the body alone
took 0.342 ms from the service's client: the hop was more than a third of the read it replaced. The
Node rows above are that case. Python's uncached read cost 3.16 ms there and a hit 0.80 ms, so the same
hop replaced more work.

**Write-heavy data.** Write-invalidate as in [Invalidation strategies](cache-invalidation.md): `PUT
/articles/{id}` commits, then deletes the key, before answering. Reads replay the Zipf stream at the
rates above; writes replay the write stream (Zipf, seed 17, article 26568 at 8.41%) at 0, 5%, 20% and
50% of the read rate, with 10 write VUs in Python and 50 in Node; at 50%, reads and writes together
reach 75% of the saturation values, and a write costs more than a read. After every run the database
was restored from its snapshot, Redis flushed and both checksums re-verified. Milliseconds:

```text
                          hit ratio          GET p50           GET p99             PUT p50           service CPU
Python 220/s, 2026-12-22 19:39–19:49 (load average 1.6–5.0)
  reads only              0.5951 / 0.5945    0.88 [0.87–0.88]  5.50 [5.30–5.55]    -                 0.273 [0.272–0.274]
  + 11 writes/s (5%)      0.5673 / 0.5665    0.91 [0.91–0.91]  6.30 [6.18–6.31]    5.16 [5.05–5.28]  0.313 [0.312–0.313]
  + 44 writes/s (20%)     0.5081 / 0.5072    2.85 [2.72–2.88]  7.32 [7.14–7.74]    5.16 [5.09–5.23]  0.426 [0.422–0.433]
  + 110 writes/s (50%)    0.4197 / 0.4194    4.06 [4.05–4.08]  8.81 [8.47–10.49]   5.40 [5.21–5.46]  0.625 [0.623–0.639]
Node 1,500/s, 2026-12-22 20:44–20:54 (load average 2.7–8.6)
  reads only              0.7511 / 0.7509    0.65 [0.62–0.65]  3.90 [3.89–3.98]    -                 0.341 [0.329–0.341]
  + 75 writes/s (5%)      0.7185 / 0.7184    0.68 [0.67–0.70]  4.66 [4.64–5.32]    3.15 [2.98–3.17]  0.408 [0.398–0.426]
  + 300 writes/s (20%)    0.6345 / 0.6344    0.92 [0.89–0.94]  6.73 [6.18–6.82]    3.10 [3.06–3.91]  0.607 [0.576–0.612]
  + 750 writes/s (50%)    0.5136 / 0.5136    2.27 [2.20–2.32]  12.90 [12.66–13.38]  4.16 [4.16–6.56]  0.929 [0.922–0.932]
```

In Python the window's misses rose from 2,673 with no writes to 2,856, 3,247 and 3,830: 0.55, 0.43 and
0.35 extra misses per write. Replaying the same two streams at their scheduled times through an ideal
cache (no expiry or eviction, fill at once, delete on write) gave 2,856, 3,246 and 3,832 window misses;
in that replay, 125, 661 and 1,908 of the 330, 1,320 and 3,300 writes found no entry, and 36, 198 and
636 deleted one that was written again before its next read; only the other 169, 461 and 756 deleted
an entry that was read again. The service's own deletes were not counted. The median moved first: at 20% writes 51% of reads
still hit, so the median fell where the slowest hits meet the fastest misses (98% of hits and 2–19
misses at or below it), not at a hit's 0.82 ms; at 50% it was a miss. A miss also cost more as writes
were added (4.04–4.10 ms p50 with none, 5.34–5.47 at 50%), cause not established. Runs measured
330–331, 1,320–1,321 and 3,300–3,301 `PUT`s (Python) and 2,250–2,251, 9,000–9,001 and 22,501 (Node).

Node lost 3.3, 11.7 and 23.8 points of hit ratio (0.65, 0.58 and 0.48 extra misses per write; the same
replay gave window misses within 1.1% of the measured ones). Its median was a hit up to 20% writes; at
50% it sat where the classes meet (87–88% of hits and 2,013–2,394 misses at or below it). Its service
CPU rose 2.7 times, the writes' own share not separated. These Node rows are a second session: the first
(19:49–19:59) overlapped another workload's test runs (seen from 19:55; when they began was not
established), and three of its runs dropped iterations, one only in its warm-up. That workload was
still running in this session: its log counts one to two of the workload's processes at each run's
start, two during three of the twelve runs (20% and 50% writes, and reads only, in the second round),
and the load average reached 8.6, against 2.3–5.3 in the Node read-only session above. Every measured
window had 0 dropped iterations, but the first 50% run dropped 48 in its warm-up (its window counts lie
between the other two runs'), and the pre-warm dropped 17. The hit ratios are counts that the replay
reproduces; the Node latencies, every p99 and the medians above included, were measured beside that
workload, and nothing below rests on them.

### Find the bug

An article can be a draft, readable only by its author until it is published; drafts are rows in
`article_drafts`, and the signed-in author's ID arrives in `X-Author-Id` (standing in for a session
here). The route is cache-aside on Redis, TTL 60 s; `parseId`, `articleKey`, `render`, `send` and
`notFound` are the reference service's, and `AUTHOR` is `/^[0-9]{1,9}$/`. Taken from the server that
ran, without its helpers:

```typescript
const SQL_VISIBLE = `SELECT a.id, a.slug, a.title, au.display_name AS author, a.body_md,
       to_char(a.updated_at AT TIME ZONE 'UTC', 'YYYY-MM-DD"T"HH24:MI:SS"Z"') AS updated_at,
       d.article_id IS NOT NULL AS draft
FROM articles a JOIN authors au ON au.id = a.author_id
LEFT JOIN article_drafts d ON d.article_id = a.id
WHERE a.id = $1 AND (d.article_id IS NULL OR a.author_id = $2)`;

app.get("/articles/:id", async (req, res) => {
  const id = parseId(req.params.id);
  if (id === null) return notFound(res);
  const author = req.get("X-Author-Id") ?? "";
  const viewer = AUTHOR.test(author) ? author : null; // the signed-in author, or nobody
  const key = articleKey(id);
  const cached = await cache.get(key);
  if (cached !== null) return send(res, cached, "HIT");
  const { rows } = await pool.query<Row>(SQL_VISIBLE, [id.toString(), viewer]);
  const row = rows[0];
  if (row === undefined) return notFound(res);
  const body = render(row);
  await cache.set(key, body, { expiration: { type: "EX", value: TTL } });
  send(res, body, "MISS");
});
```

<details><summary>Answer</summary>

The permission check lives in the query, and the query runs only on a miss. When the author reads a
draft, the draft is stored under the article's key, which every viewer shares; until it expires, anyone
who asks gets it as a hit. Twenty drafts, each read first by its author and then by nobody and by another
author, sequential requests against the running service (no injected delay): 20 of 20 leaked to both. Fix:
store only what every viewer may see, changing the `SET` line into

```typescript
  if (!row.draft) await cache.set(key, body, { expiration: { type: "EX", value: TTL } });
```

Same trials: 0 of 20, both later readers got `404`, and 20 of 20 published articles still hit on their
second read. (A first attempt at both is void: the bug's server was still running when the fix's trials
ran.) A draft is then read from the database every time. Keying by viewer instead would also be
correct, at one entry per author per draft. An article that becomes a draft while cached stays visible
until its entry is deleted ([Invalidation strategies](cache-invalidation.md)).

</details>

## Tradeoffs & when it's wrong

**Caching or not caching.** For caching: under skewed popularity a small cache serves most reads, and a
hit can cost a fraction of the work (Node 0.58 against 1.01 ms above, 31% less service CPU at a 75% hit
ratio); it also takes load the origin could not, which matters near saturation. For not caching: every
read is the latest commit, there is one store to size, run and reason about, and no invalidation,
stampede guard or key scheme to get wrong. Each case below is a condition under which the second case
wins; with none of them, cache.

**A low hit ratio.** A cache-aside miss pays the lookup and the fill on top of the work. Where most reads
miss, the median read is a miss and gets slower (Node, 30% hits: 1.85 against 1.01 ms), and the mean
falls only once hits outweigh that overhead: at 75% hits Node's mean fell by 0.09 ms while its p99 rose.
Popularity flatter than you assumed, keys that include something unique per request, and a TTL shorter
than the gap between reads all end here; measure the hit ratio before keeping the cache.

**Cheap work.** If the work a hit saves costs about what the hop costs, a hit saves little and a miss
costs nearly twice the work. An in-process layer has no hop ([In-process
caching](in-process-caching.md)), so the same work can be worth caching in the process and not in Redis.

**Write-heavy data.** Write-invalidate keeps entries current by deleting them; as writes approach reads
each entry is deleted about as often as it is read, so the hit ratio falls and every write adds a `DEL`
(Python: 0.5951 to 0.4197 at writes 50% of reads). TTL alone keeps the hit ratio but serves the old
version for up to a TTL, and write-through refills on each write at the cost of a slower write
([Caching patterns](caching-patterns.md)); neither ran at these write rates here.

**Personalised or permission-checked data.** A shared entry is correct for one audience. Either the key
carries the viewer, which divides the hit ratio by the number of viewers ([Cache key
design](cache-key-design.md)), or only responses that are the same for everyone are cached and the check
runs on every read, as in the Find the bug's fix. HTTP applies the same rule to shared caches (`private`,
and §3.5 on requests with `Authorization`); [HTTP caching](http-caching.md) owns those directives.

**Reads that tolerate no staleness.** A balance or the stock left is read to make a decision. A copy can
be behind by a whole TTL once a fill races a write (5.20 s in Python and 5.21 s in Node in [Invalidation
strategies](cache-invalidation.md)' forced race, TTL 5 s, from Part C's invalidation session on
2026-12-22, readers polling every 10 ms), and no budget above 0 makes that safe. Read
the store in the transaction that decides, with a version check or a row lock ([Phase 2 — Optimistic vs
pessimistic concurrency
control](../02-data/transactions-and-concurrency/optimistic-vs-pessimistic-locking.md)); a page that only
shows the balance can still be cached inside its budget ([Consistency implications](cache-consistency.md)).

**Fix the query or the payload first.** A cache in front of a slow query hides it until the cache is
empty: after a flush, a deploy or an eviction, the slow query returns at full load. In [Common
wins](common-performance-wins.md)' session (Phase 4 Part A, 2026-12-20), one query in place of ten took
2.00 against 4.84 ms p50 in Python and 0.93 against 4.41 ms in Node, and dropping an unused rendered field
cut Python's CPU per request from 15.77 to 0.77 ms. Those fixes speed up every read, hit or miss, and
leave nothing to invalidate; N+1 itself is [Phase 2 — The N+1
problem](../02-data/orms-and-access-layers/n-plus-one.md).

### What would change the answer

- **What hit ratio does the cache reach on your traffic?** If most reads miss (30% hits in Node here),
  the median read is a miss and slower than no cache: take the cache out or make the lookup cheaper
  (in-process). If most hit (75%), the median and the service's CPU fall, though the mean moved little.
- **How does the hop compare with the work?** Where a hit costs half the uncached read or more (Node:
  0.58 against 1.01 ms), each hit saves little latency: 75% hits moved the mean by 0.09 ms and p99 rose.
  Keep the shared app cache for what it takes off the service's CPU (31% here) and the database
  ([Cache failure patterns](cache-failure-patterns.md)), or move hot entries in process. Where a hit
  costs a quarter of the uncached read (Python, Zipf: 0.81 against 3.35 ms in one session), 60% hits cut
  the mean by a third: a shared app cache pays once the hit ratio is high.
- **What is the write rate against the read rate?** If writes are a few percent of reads, write-invalidate
  costs little: at 5%, Python lost 2.8 points of hit ratio and 0.03 ms at the median, Node 3.3 points.
  If writes approach half the reads, most of the cache's gain goes (Python: hit ratio 0.5951 to 0.4197,
  median 0.88 to 4.06 ms): measure it against no cache at that write rate before keeping it, or weigh
  TTL alone, which keeps entries but serves the old version for a TTL.
- **Does the response depend on who asks?** If so, cache only what is identical for every viewer and run
  the check on every read, or key by viewer and accept a hit ratio divided by the viewers; if not, one
  shared entry is correct.
- **Is the read used to decide (charge, reserve, decrement)?** Then read the store in the deciding
  transaction whatever the page showed; if it only displays, cache within a staleness budget.
- **Would a query or payload fix get the read under its target?** Then do that first and cache only if
  it is still too slow; if the work is irreducible (rendering, a remote call), the cache is the fix.

## Failure modes & operational cost

- **A cache kept because nobody measured it.** A low hit ratio raises latency without an error. Compare
  p50 with the cache bypassed for a sample, and read the hit ratio from both Redis and the service: the
  server's counters include every client and command.
- **A permission check that runs only on a miss** serves one viewer's response to the next, as the Find
  the bug did, 20 times in 20; nothing fails, so only a test that reads as two viewers finds it.
- **Removing a cache under load.** The origin then gets every read; size it first (here the uncached
  Python service runs at half its saturation value). Taking a cache out one key class at a time, or
  behind a flag that can be turned back, limits the damage ([Cache stampede](cache-stampede.md) covers
  the same surge after a flush).
- **A cache hiding a slow query** returns the slow query at full load after every flush or eviction.
- **Not caching costs** origin capacity: Python's uncached Zipf reads used 0.503 s/s of service CPU
  against 0.289 with the cache (medians), and the database takes every read.

## Open questions / to verify

Checked here: every number and snippet above (mypy 2.5.0 and TypeScript 7.1.2, strict; snippets against
the code that ran), Redis's `INFO` page for the counters, and RFC 9111 §3.5, §5.2.2.5 and §5.2.2.7. Not
checked:

- A real network between service and Redis: here the hop is Docker Desktop's port forward on one host, so
  the hit and miss costs above are this machine's; a longer hop raises both.
- Popularity between uniform and Zipf s = 1, and traffic whose popularity drifts; only the two streams
  ran.
- Whether the cache still beats no cache at writes of 20–50% of reads: S2 had no uncached arm. A `none`
  arm at each write rate, in the same session, would settle it.
- Write rates as bursts rather than a steady fraction, and TTL alone or write-through under the same write
  rates; only write-invalidate ran.
- Redis's counters on a replica, in a cluster, or with `CLIENT TRACKING`; one standalone server ran.
- Caching the public part of a personalised page and assembling the rest per request (edge includes,
  fragment caches); not built.

## Sources

- Redis, ["INFO"](https://redis.io/docs/latest/commands/info/): `keyspace_hits` and `keyspace_misses` (read 2026-12-22)
- [RFC 9111, HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111), §3.5 (authenticated requests), §5.2.2.5 (`no-store`), §5.2.2.7 (`private`) (read 2026-12-22)
