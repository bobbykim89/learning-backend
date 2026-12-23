---
title: "The full cache hierarchy: browser → CDN → reverse proxy → app → DB buffer pool"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-21
---

## What it is

A request for an article can be answered at several places between the reader and the disk, and each
answers only what the places in front of it let through. One term, used with this meaning throughout
Phase 4:

- **Cache layer:** one store on a request's path that can answer the request without asking the store
  behind it. Each layer has its own position, hit cost, audience, way of being emptied, and lag behind
  the data. A request crosses the layers in order and stops at the first one that holds an answer; only
  that layer's misses reach the next.

The layers in front of the reference service, front to back, with the topic that owns each:

| Layer | Holds | Topic |
|---|---|---|
| Browser HTTP cache | responses, for one client | [HTTP caching](http-caching.md) |
| CDN edge | responses, for everyone near one location | [CDN caching](cdn-caching.md) |
| Reverse proxy (Varnish here) | responses, for everyone, in front of the origin | [CDN caching](cdn-caching.md) |
| In-process cache | rendered bodies, one copy per instance | [In-process caching](in-process-caching.md) |
| Shared app cache (Redis here) | rendered bodies, one copy for all instances | [Redis](redis-fundamentals.md) |
| Precomputed tables | query results kept as rows | [Precomputation](precomputation.md) |
| PostgreSQL shared buffers | 8 KiB pages of tables and indexes | [Phase 11 — Database internals](../11-advanced/database-internals.md) |
| OS page cache | file pages, for every process on the host | not covered here |

This topic compares the layers; each one's mechanics stay in its own topic, and how the buffer pool
works (replacement, dirty pages, checkpoints) is Phase 11. Where an application reads and writes
between itself and a store is [Caching patterns](caching-patterns.md); what each layer looks a request
up by is [Cache key design](cache-key-design.md).

## Why it exists (what came before)

Each layer was added where a cost showed up. Disks were slow next to memory, so databases kept pages in
a buffer pool and operating systems kept file pages. Rendering per request cost CPU, so applications
kept results in their own memory, then, once a service ran as many instances, in a shared store
(memcached, then Redis). Origins far from readers cost round trips and bandwidth, so HTTP gave browsers
and shared caches (proxies, then CDNs) rules for reusing responses.

Different people configure the layers, and each runs on its own clock. Only HTTP's layers share one,
through `Age`, which RFC 9111 defines as "the sum of the time that the response has been resident in
each of the caches along the path from the origin server, plus the time it has been in transit along
network paths."

## Smallest example

**Setup.** The [reference workload](load-testing.md#the-reference-workload) on an AMD Ryzen 7 5800X (16
logical CPUs). One instance of each service on host CPUs 0,1,8,9: CPython 3.14.8 with FastAPI 0.168.3,
Node 24.24.0 with Express 5.3.0. PostgreSQL 18.7 (`postgres:18.7`, `shared_buffers` 128MB), Redis
8.12.2 (`redis:8.12.2`) and Varnish 9.1.1 (`varnish:9.1.1`) run in the Docker Desktop VM; k6 v2.4.0 on
CPUs 4–7,12–15. Each layer is built from its topic's recipe and put in front of the same service, one at
a time; what it stores is the rendered article JSON:

| Layer | Configuration |
|---|---|
| In-process | cachetools 8.0.5 `TTLCache` and lru-cache 11.6.4 `LRUCache`; 100,000 entries, TTL 60 s |
| Redis | redis-py 8.2.1 and node-redis 6.4.0; checked before the database and filled after a miss, as in [Redis](redis-fundamentals.md); `maxmemory` 256 MB, `allkeys-lru`, TTL 60 s |
| Varnish | built-in VCL, 1 GB `malloc`; its origin is [HTTP caching](http-caching.md)'s version of the service, sending `public, max-age=60` |
| None | the plain service, as a baseline |

**Load and session.** Open model at Python 220 req/s and Node 1,500 req/s, half the saturation values
(Python 440 req/s, Node 3,000 req/s: clean-run thresholds from one session, not ceilings). One session,
2026-12-21 18:51–19:17, three rounds; each round ran the probes, then Python's five runs (no cache,
in-process, Redis, Varnish, a Varnish no-op), then Node's, in an order rotated each round. A run is a 10
s warm-up then 30 s measured (6,600 Python and 45,000 Node requests); every run had 0 dropped iterations
and 0 failures. Figures are the median [min–max] of the three rounds; percentiles use integer nearest
rank. Load average 0.47–4.0. Another process's test run overlapped round 1's Node runs
(18:55:20–18:57:59, from the load monitor); round 1's Node figures fell outside the range of rounds 2–3 by at most
0.01 ms at p50 and mean and 0.08 ms at p99 (distances from that range, not round-against-round differences), in both directions, so no effect was measured. An earlier
session that another process disturbed was discarded.

**Cache state.** Every cached run started empty (a new process, a Redis `FLUSHALL`, a new Varnish
container), and the warm-up replays the stream positions just before the measured window, so the window
meets a cache the warm-up partly filled. Nothing was evicted or expired within 40 s (Redis: 0 evicted, 0
expired; Varnish: 0 grace hits, passes or hit-for-misses), so each hit ratio is the share of requests
whose ID appeared earlier in the stream: 0.5950 at 220 req/s, 0.7511 at 1,500 req/s. Measured over the
window, client against the cache's own counters: in-process 0.5952 / 0.5948 (Python) and 0.7511 / 0.7500
(Node), Redis 0.5951 / 0.5935 and 0.7511 / 0.7500, Varnish 0.5952 / 0.5950 and 0.7511 / 0.7513. Over the
whole run each cache's totals equal the client's: Python's Varnish counted 4,917 hits and 3,885 misses,
3,885 being the run's distinct IDs. Varnish's misses equalled the distinct IDs at both rates while the
app caches' ran up to 6 above them, consistent with concurrent misses on a new key fetched once by
Varnish and more than once by the app ([Cache stampede](cache-stampede.md)).

**What a hit costs, and where its bytes come from.** Latency in ms, measured by the client for that
class of request:

| Layer | Python hit p50 | Python hit p99 | Node hit p50 | Node hit p99 | Where a hit's bytes come from |
|---|---|---|---|---|---|
| In-process | 0.26 [0.26–0.27] | 0.36 [0.35–0.52] | 0.11 [0.11–0.11] | 0.33 [0.32–0.33] | the service's own heap |
| Varnish | 0.55 [0.55–0.56] | 0.74 [0.73–0.76] | 0.50 [0.50–0.50] | 0.95 [0.95–1.00] | Varnish's memory, one hop from the client |
| Redis | 0.80 [0.80–0.80] | 1.13 [1.11–1.15] | 0.55 [0.55–0.55] | 1.38 [1.36–1.38] | Redis's memory, one hop from the service |
| No cache (full miss) | 3.16 [3.16–3.19] | 4.50 [4.41–4.57] | 0.93 [0.92–0.94] | 1.97 [1.89–2.04] | PostgreSQL's pages, then rendering |

The layer topics measured the same quantities in other sessions, and in-process caching and
precomputation did so with two instances sharing CPUs. This table is the one-session comparison:
differences of up to 0.3 ms between topics come from session and setup, not from the layer.

A full miss costs 12.2× an in-process hit in Python and 8.5× in Node; the Python service spent 2.139 ms
of CPU per request on it, PostgreSQL 0.206 ms.

**How much of a hit is the hop.** A Varnish rule answering `/_noop` without a lookup took 0.49
[0.49–0.49] ms p50 at 220 req/s and 0.44 [0.43–0.44] ms at 1,500 req/s: 0.89 and 0.88 of a Varnish hit.
From the services' own clients, 5,000 sequential requests each, a Redis `PING` took 0.303 ms p50
(Python) and 0.268 ms (Node), a `GET` of the 7,092-byte body 0.385 and 0.342 ms, and a PostgreSQL
`SELECT 1` 0.306 ms. The `GET` alone is 0.71 (Python) and 0.78 (Node) of the gap between a Redis hit and
an in-process hit. On this machine most of an out-of-process hit is the trip through Docker Desktop's
port forward, not the store; on a real network it is the distance.

**The model.** [Cache theory](cache-theory.md) predicts a run's mean as `h × hit cost + (1 − h) × miss
cost`. With the uncached mean as the miss cost (ms):

| | Python predicted | Python measured | Node predicted | Node measured |
|---|---|---|---|---|
| In-process | 1.43 | 1.42 | 0.33 | 0.34 |
| Redis | 1.74 | 2.08 | 0.68 | 0.90 |
| Varnish | 1.60 | 1.92 | 0.63 | 0.84 |

The in-process cache fits, because its misses cost what an uncached request does (−0.014 and +0.018
ms). A miss through Redis or Varnish costs 0.81–0.85 ms more: through Redis it pays the failed lookup
and the `SET`, through Varnish a second hop to an origin that also builds the caching headers. With each
layer's measured miss mean as the miss cost, the model gives 2.08, 1.92, 0.90 and 0.84, the measured
values.

**The buffer pool.** A Python probe on one connection ran the service's query for the stream's first
200 distinct IDs, once with the pages in shared buffers and once after evicting every relation the
query touches, with `EXPLAIN` for the server's side:

```sql
SET track_io_timing = on;  -- this session only; the server's default is off
EXPLAIN (ANALYZE, BUFFERS, SERIALIZE TEXT, FORMAT JSON)
SELECT a.id, a.slug, a.title, au.display_name, a.body_md,
       to_char(a.updated_at AT TIME ZONE 'UTC', 'YYYY-MM-DD"T"HH24:MI:SS"Z"')
FROM articles a JOIN authors au ON au.id = a.author_id
WHERE a.id = %s;  -- bound by the probe
-- before the second run: empty shared buffers of every relation the query reads (superuser only)
SELECT pg_buffercache_evict_relation('articles'), pg_buffercache_evict_relation('articles_pkey'),
       pg_buffercache_evict_relation('authors'), pg_buffercache_evict_relation('authors_pkey'),
       pg_buffercache_evict_relation('pg_toast.pg_toast_16394'),
       pg_buffercache_evict_relation('pg_toast.pg_toast_16394_index');
```

```text
                      blocks hit / read   I/O read ms   server exec+serialize ms   client ms p50
in shared buffers     9 / 0               0             0.069 [0.067–0.072]        0.427 [0.418–0.437]
evicted               2 / 7               0.034         0.124 [0.121–0.125]        0.485 [0.469–0.488]
```

Seven blocks in 0.034 ms is about 4.9 µs a block, consistent with the OS page cache answering rather
than the device; the two were not separated. Reading from outside shared buffers added 0.05 ms to an
article, and a `SELECT 1` round trip is 0.72 of a warm query.

The service's runs show the same layer through `pg_statio_user_tables` over each window. Node with no
cache: a buffer hit ratio of 0.9871 [0.9846–0.9881], from about 625,000 hits and 7,550–9,787 reads.
Node behind any of the three caches: 0.9386–0.9596, from 147,000–153,000 hits and 6,427–9,990 reads;
the front layer removed three quarters of the hits, not the reads. Python: 1.0000, except the first
Python run of each round (0.8211–0.9276), which re-read the 3,766–3,795 pages the probe had evicted.
After it, `pg_buffercache` showed 6,583 of 16,384 buffers in use, holding 33.0% of the `articles` heap,
11.4% of its TOAST table and all of both indexes.

**The browser.** Headless Chrome 159.0.8154.58, with a new profile on tmpfs, behind Varnish, fetched the
200 IDs from a page twice: once to fill its cache, once to hit it. VCL made the page cross-origin
isolated, so its timer resolves 5 µs rather than 100 µs. Hit: Resource Timing `duration` p50 0.285
[0.280–0.285] ms, slowest 0.42–0.53 ms; all 200 had `transferSize` 0 and came `fromDiskCache`, nothing on
the wire. Measured by script around `fetch()` plus `text()`, the same hit took 0.43–0.44 ms. Miss: 4.445
[4.385–4.505] ms, through Varnish to the origin. These requests were sequential and unloaded, on the
browser's clock rather than k6's: compare them with the table as an order of magnitude only.

**How far behind each layer serves.**

*HTTP layers share one clock.* The origin sent `public, max-age=6`; Varnish was filled at 0 s and Chrome
fetched through it at 4, 5 and 7 s, in three trials:

- **4 s:** a Varnish hit with `Age: 3`.
- **5 s:** trials 1 and 2 served from Chrome's own cache; trial 3 went to the wire for a `304`, `Age: 4`.
- **7 s:** every trial revalidated; Varnish answered `304`, `Age: 6`, `X-Cache: STALE` (its grace,
  [stale serving](cdn-caching.md)).

Chrome's copy did not get a fresh 6 s of its own, consistent with Chrome counting the age Varnish
reported (its use of `Age` against `Date` was not separated). Across HTTP layers the time a copy stays
behind is bounded by one freshness lifetime (`s-maxage` in a shared cache that has one) plus the shared
cache's grace.

*App layers do not.* Two instances stacked an in-process layer in front of one Redis, both TTLs 10 s.
At 0 s instance A read an article, filling Redis and its own layer; at 0.5 s a committed `UPDATE`
changed it; at 9.0 s instance B read it for the first time, a Redis hit with 1 s of TTL left. The
lifetime B gave its in-process copy decided how long it stayed behind:

```python
    if far is not None:  # far, pttl: GET and PTTL of the key in one MULTI/EXEC
        if pttl > 0:  # -1: no TTL, -2: expired meanwhile; serve it, keep no copy
            ttl = LOCAL_TTL if STACK_FILL == "full" else min(LOCAL_TTL, pttl / 1000)
            near[aid] = (far, ttl)  # near: TLRUCache, ttu=lambda _k, v, now: now + v[1]
        return Response(far, media_type="application/json", headers={"X-Cache": "REDIS"})
```

```typescript
  if (far !== null) { // [far, pttl] = await cache.multi().get(key).pTTL(key).execTyped()
    if (pttl > 0) { // -1: no TTL, -2: expired meanwhile; serve it, keep no copy
      const ttl = STACK_FILL === "full" ? LOCAL_TTL * 1000 : Math.min(LOCAL_TTL * 1000, pttl);
      near.set(id, far, { ttl }); // near: LRUCache, ttl per entry
    }
    res.set("X-Cache", "REDIS").type("json").end(far);
    return;
  }
```

The two reads go in one `MULTI`/`EXEC`, not a plain pipeline, so the TTL belongs to the body read with
it. In a pipeline another instance's refill could run between them, and an old body would take the new
entry's full TTL ([Redis beyond caching](redis-beyond-caching.md)).

With Redis's remaining TTL, both instances served the old version until 9.5 s after the write. With a
full TTL, B served it until 18.5 s after: two TTLs stacked, less the half second before the write. All
12 trials (3 per runtime and fill mode) gave these times. The stacked path returned the same status,
`X-Cache` and body in both runtimes, and the uncached path's bodies, for 3,043 of 3,043 requests, and
for 300 of 300 with Redis paused.

*The buffer pool is the data.* Session A read an article, whose heap page (414) sat clean in shared
buffers; A's committed `UPDATE` left it dirty, and session B read the new title at once (one trial). The
buffer pool is the database's own memory, not a copy of it, so it adds no lag.

## Tradeoffs & when it's wrong

| Layer | Sits | Hit here, p50 (Python / Node) | Who can see what it holds | Emptied by | Behind its source by |
|---|---|---|---|---|---|
| Browser | the reader's device | 0.285 ms (in-page) | one user | expiry, or the user; the server cannot purge it per object or on demand | up to one `max-age`, counted from the origin |
| CDN edge | near readers, many locations | not measured | everyone whose request maps to the same key | [purge](cdn-caching.md), expiry | one freshness lifetime (`s-maxage` where set), plus its [stale serving](cdn-caching.md) window |
| Reverse proxy | in front of the origin | 0.55 / 0.50 ms | as the CDN | purge, ban, restart | one freshness lifetime (`s-maxage` where set), plus grace |
| In-process | inside each instance | 0.26 / 0.11 ms | every request to that instance | TTL, eviction, restart, one instance at a time | its TTL, on each instance's own clock |
| Redis | beside the instances | 0.80 / 0.55 ms | every instance | `DEL`, TTL, eviction | its TTL, plus any layer filled from it |
| Precomputed table | in the database | not measured here | queries, under the database's grants | refresh, or the write itself | up to the refresh interval for a view or job; nothing if kept in the write's transaction ([Precomputation](precomputation.md)) |
| Shared buffers | in the database | 0.05 ms saved per article | queries, under the database's grants | its own replacement | never |

**Cache near the client.** A hit there skips every hop behind it: the browser hit (0.285 ms) and the
in-process hit (0.11–0.26 ms) were the cheapest here, and a CDN hit also skips the network distance.
Front layers shrink everything behind them: behind Varnish the origin's CPU per client request fell from
2.139 to 0.867 ms (Python), so every back layer, the database included, needs less capacity.

**Cache near the data.** One copy, one owner, emptied by code you run. It serves every client, including
those that ignore cache headers; it can hold personal data behind the application's checks; its lag is
one TTL you chose, not a lifetime a browser keeps after you change your mind. Front layers multiply
copies and owners, and a browser cannot be purged per object or on demand: at best it is emptied when it
next gets a response carrying `Clear-Site-Data` (not run here).

**One layer or several.** For several: each catches what the one in front missed, and a popular key
answered at the front costs that layer's price. Against: every miss pays every lookup (+0.81–0.85 ms
above), each layer behind sees a colder stream, app layers' TTLs add (18.5 s, not 9.5 s), and each layer
is one more place to empty and one more place a request may have been answered. The case for a second
layer is strongest when the front one is per-instance and the back one is shared.

**Placing a response.** A request crosses browser, CDN, reverse proxy, the service's in-process cache
and Redis, then the database's precomputed tables, shared buffers and OS page cache. Which may hold a
personalised response:

- **The browser:** yes, with `private`. Chrome stored a `private, max-age=60` response and served the
  second fetch `fromDiskCache`.
- **App layers:** yes, if the user is part of the [cache key](cache-key-design.md).
- **The database layers:** yes; they hold everyone's rows but serve them only through queries the
  application authorises.
- **The CDN and the reverse proxy:** not by default, and not safely. RFC 9111 §5.2.2.7: `private`
  "indicates that a shared cache MUST NOT store the response", and §3.5 keeps a shared cache from
  reusing a response to a request with `Authorization` unless `public`, `s-maxage` or `must-revalidate`
  allows it. Varnish's built-in VCL answered `MISS` twice for a `private` response (`cache_hitmiss` 1),
  and passed both requests carrying a `Cookie` (`s_pass` 2), while the same URL without one was a `MISS`
  then a `HIT`; its handling of `Authorization` is in [HTTP caching](http-caching.md). That protection
  is configuration: a VCL that strips cookies, or a CDN told to ignore them, removes it. A per-user key
  (`Vary: Cookie`, or the user in the [cache key](cache-key-design.md)) is permitted, but splits the
  cache into one copy per user, so its hit ratio is a private cache's at a shared cache's risk. Pass
  personalised responses through these layers.

Put each response in the frontmost layer whose audience matches the response's, and whose reach for
emptying matches how fast a change must show.

### What would change the answer

- **Is the response the same for every reader allowed to see it?** If yes, every layer may hold it, the
  CDN and reverse proxy included, and the front ones save the most. If it depends on who asks, the
  browser (`private`) and app layers keyed by user hold it; the shared HTTP layers should pass it, since
  a per-user key there is permitted but keeps one copy per user.
- **How soon after a write must every reader see it?** Within seconds: cache in one layer you can empty,
  near the data or a shared layer you purge on write, because stacking adds TTLs and the browser cannot
  be purged on demand. Within minutes or more: browser and CDN layers with a freshness lifetime of that
  length (`max-age`, and `s-maxage` in a shared cache that has one) are safe, and they remove the most
  load.
- **Is a miss's cost in the work or in reading the data?** In the work, as here, where rendering made a
  full miss 3.16 ms against a 0.43 ms query: cache the finished body in an HTTP or app layer, because a
  bigger buffer pool would save 0.05 ms. In reading the data: a larger buffer pool or a precomputed
  table answers it, with no extra copy to keep current.
- **How many instances serve the endpoint?** One: an in-process layer alone gives the cheapest hit and
  one copy to keep current. Several: each instance adds a copy on its own clock ([In-process
  caching](in-process-caching.md)), and a shared layer gives one copy at a hop per hit.
- **Does the working set fit in the layer's memory?** If it fits, as Python's 3,885 articles per run
  did in shared buffers, that layer sees only first reads. If not, its misses fall through: Node's
  17,093 per run read 6,427–9,990 blocks from outside in every run, even the third of a round. Then
  grow that layer, which keeps one copy, or add one in front, which adds another lag.

## Failure modes & operational cost

- **Every miss pays every lookup.** A miss through Redis or Varnish cost 0.81–0.85 ms more than an
  uncached request, putting the mean 0.21–0.34 ms above the simple model's; at a low hit ratio the
  penalty can outweigh the hits ([Cache theory](cache-theory.md) gives the break-even). A layer that
  fails slowly makes every miss wait for its timeout: 102–104 ms per request with Redis paused, against
  an uncached request's 3 ms.
- **Back layers see a colder stream.** Behind any of the caches the database's buffer hit ratio (Node)
  fell from 0.987 to 0.94–0.96 while its reads stayed the same, so a back layer's dashboard read after a
  front layer goes in looks like a regression, and alarms set on its old ratio fire. The other way, a
  front layer that empties or fails sends the whole stream back at once ([Cache
  stampede](cache-stampede.md), [Cache failure patterns](cache-failure-patterns.md)).
- **Lag adds up across app layers.** A copy filled from Redis with a full TTL served the old version for
  18.5 s, not 9.5 s; app caches have no `Age` header, so the copy must carry the remaining TTL itself.
  Emptying several layers after a write, and in what order, is [Invalidation](cache-invalidation.md);
  how much lag a reader may see is [Cache consistency](cache-consistency.md).
- **A personal response in a shared layer.** Varnish's built-in VCL refused `private` and passed `Cookie`
  requests; a changed VCL or a CDN's own defaults may not ([HTTP caching](http-caching.md)).
- **A layer nobody configured.** A response without `Cache-Control` is still cached, for a lifetime the
  browser picks ([HTTP caching](http-caching.md)); the buffer pool and the OS page cache are always on.
  A diagram that leaves a layer out explains nothing about a request that layer answered.
- **Not knowing which layer answered.** Each layer here marked its responses (`X-Cache`, `Age`), and its
  counters reconciled with the client's. Without both, a fast or out-of-date response cannot be placed.
- **Cost.** Every layer is memory, CPU, a way to empty it, a dashboard and an on-call page. Varnish had
  1 GB of storage and used 0.262 ms of CPU per Python request; Redis had 256 MB and used 0.090 ms; an
  in-process layer's memory is multiplied by the number of instances; a CDN adds a bill and a vendor API
  ([CDN caching](cdn-caching.md)).

## Open questions / to verify

- Pages outside shared buffers came from the OS page cache or the disk; the two were not separated,
  because dropping the page cache was not allowed. `io_method` was `worker`, the default here; `sync`
  and `io_uring` were not tried.
- Every hop went through Docker Desktop's port forward on one host. A CDN edge against a distant origin,
  and a reverse proxy across a real network, were not measured; no CDN was used, so its row comes from
  [CDN caching](cdn-caching.md) and vendor documentation.
- Chrome's profile was on tmpfs, so its "disk" cache sat in memory; other browsers were not tried.
  Whether Chrome ages a copy from `Age`, `Date` or both was not separated, nor why trial 3 revalidated
  at 5 s. Emptying a browser's cache from the server (`Clear-Site-Data`) was not run.
- Varnish 9.1.1's built-in VCL departs from RFC 9111: it treats `no-cache` and `private` as
  uncacheable, gives `must-revalidate` and `s-maxage` responses grace, and ignores `stale-if-error`
  ([CDN caching](cdn-caching.md)). Vendor CDNs were not checked.
- The stacked in-process and Redis path was checked for parity and lag, not measured under load;
  precomputed tables were not measured in this session.
- One run's last third (Python in-process, round 2) had a p99 of 5.7 ms against 4.1–4.3 ms elsewhere,
  with no queue growth; the cause was not found.

## Sources

- [RFC 9111, HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111), §4.2.3 (calculating `Age`)
- [PostgreSQL 18: pg_buffercache](https://www.postgresql.org/docs/18/pgbuffercache.html): eviction is
  "intended for developer testing only" and "restricted to superusers"
- [PostgreSQL 18: EXPLAIN](https://www.postgresql.org/docs/18/sql-explain.html) (`BUFFERS`, `SERIALIZE`)
- [PostgreSQL 18: Resource Consumption](https://www.postgresql.org/docs/18/runtime-config-resource.html)
  (`shared_buffers`, `io_method`)
- [W3C Resource Timing](https://www.w3.org/TR/resource-timing/) (`transferSize`, `duration`)
- [W3C High Resolution Time](https://www.w3.org/TR/hr-time-3/) (5 µs when cross-origin isolated)
- The layer topics: [HTTP caching](http-caching.md), [CDN caching](cdn-caching.md),
  [Redis](redis-fundamentals.md), [In-process caching](in-process-caching.md),
  [Precomputation](precomputation.md)
