# Phase 4 — Caching and Performance

The cache hierarchy, invalidation, and measuring before optimising.

Files are created when the topic is studied — see [CLAUDE.md](../../CLAUDE.md).

- [Cache theory: temporal/spatial locality, working set, hit ratio economics](cache-theory.md)
- [The full cache hierarchy: browser → CDN → reverse proxy → app → DB buffer pool](cache-hierarchy.md)
- [HTTP caching: `Cache-Control` directives, `ETag`, conditional requests, `Vary`](http-caching.md)
- [`stale-while-revalidate` / `stale-if-error`; CDN cache keys and purging](cdn-caching.md)
- [Redis fundamentals: data structures, TTLs, expiration, eviction policies (LRU/LFU/allkeys)](redis-fundamentals.md)
- [Redis beyond caching: sorted sets, HyperLogLog, streams, Lua scripting, pipelines](redis-beyond-caching.md)
- [Caching patterns: cache-aside, read-through, write-through, write-behind, refresh-ahead](caching-patterns.md)
- [Cache key design, namespacing, and versioned keys for bulk invalidation](cache-key-design.md)
- [Invalidation strategies: TTL, event-driven, write-invalidate — and why this is genuinely hard](cache-invalidation.md)
- [Cache stampede / thundering herd: locks, singleflight, probabilistic early expiry, jittered TTL](cache-stampede.md)
- [Negative caching, hot keys, cache penetration, sharding a cache](cache-failure-patterns.md)
- [Consistency implications: stale reads, read-your-own-writes, acceptable staleness budgets](cache-consistency.md)
- [In-process caching and its multi-instance pitfalls](in-process-caching.md)
- [Precomputation: materialized views, rollup tables, denormalized read models](precomputation.md)
- [Measuring first: profiling Python (`py-spy`, `cProfile`) and Node (`--prof`, clinic.js, flame graphs)](profiling.md)
- [Load testing with k6 / Locust: open vs closed models, realistic workloads](load-testing.md)
- [Latency statistics: why averages lie, p50/p95/p99, tail latency amplification](latency-statistics.md)
- [Little's Law, queueing theory intuition, utilization vs latency curves](queueing-theory.md)
- [Common wins: connection reuse, batching, N+1 elimination, payload size, compression](common-performance-wins.md)
- [Knowing when _not_ to cache](when-not-to-cache.md)

> `load-testing.md` covers modeling workloads and reading results; running them in the pipeline is
> [Phase 9 — Load, soak, spike, and stress tests as part of the pipeline](../09-testing-and-quality/performance-tests-in-ci.md).

> `common-performance-wins.md` lists N+1 elimination as one item on a checklist; the problem and ORM-level fixes are
> [Phase 2 — The N+1 problem](../02-data/orms-and-access-layers/n-plus-one.md), and resolver-level causes and DataLoader are
> [Phase 5 — GraphQL](../05-api-design/graphql-basics.md).

> `precomputation.md` covers precomputed read models (materialized views, rollups) as a performance
> technique; `relational-modeling.md` covers denormalization as a schema design choice. See [Phase 2 —
> Relational modeling](../02-data/relational-fundamentals/relational-modeling.md).

> `profiling.md` covers profiling the application process; `finding-slow-queries.md` covers finding the slow
> query from the database's side. See [Phase 2 — Slow query logs and
> `pg_stat_statements`](../02-data/performance/finding-slow-queries.md).

> `http-caching.md` covers `ETag` and conditional requests carrying the version over HTTP;
> `optimistic-vs-pessimistic-locking.md` covers version columns and compare-and-set in the database. See
> [Phase 2 — Optimistic vs pessimistic concurrency
> control](../02-data/transactions-and-concurrency/optimistic-vs-pessimistic-locking.md).

> `redis-fundamentals.md` covers Redis itself; `datastore-families.md` covers where key-value stores fit
> among datastore families. See [Phase 2 — Key-value, wide-column, time-series, graph
> databases](../02-data/beyond-relational/datastore-families.md).

> `profiling.md` covers finding where time goes in general, and choosing a profiler; causing, detecting and fixing a blocked loop is [Phase 0 — Blocking the event loop](../00-mental-models/blocking-the-event-loop.md).

> `profiling.md` covers CPU and wall-clock time; memory, garbage collection and leak hunting is [Phase 11 — Python memory](../11-advanced/python-memory.md).

> `profiling.md` covers CPU and wall-clock time; the heap, garbage collection and leaks is [Phase 11 — Node memory](../11-advanced/node-memory.md).

> `common-performance-wins.md` covers measuring the win from reusing connections; how keep-alive and connection reuse work is [Phase 0 — TCP fundamentals](../00-mental-models/tcp-fundamentals.md).

> `common-performance-wins.md` covers payload size and compression as a measured win; choosing a format is [Phase 0 — Serialization formats](../00-mental-models/serialization-formats.md).

> `common-performance-wins.md` lists connection reuse as one item on the checklist; pool sizing and exhaustion is [Phase 2 — Connection pooling](../02-data/performance/connection-pooling.md).

> `latency-statistics.md` covers what percentiles mean and why averages lie; recording histograms and their cardinality is [Phase 7 — Metrics](../07-reliability-and-operations/metrics.md).

> `latency-statistics.md` covers the statistics a latency SLI rests on; choosing targets and spending the budget is [Phase 7 — SLIs, SLOs, error budgets](../07-reliability-and-operations/slos-and-error-budgets.md).

> `queueing-theory.md` covers why queues grow without bound past saturation; propagating backpressure instead of buffering is [Phase 7 — Backpressure](../07-reliability-and-operations/backpressure.md).

> `queueing-theory.md` covers why latency climbs with utilization; load shedding and admission control, which cap it, are [Phase 7 — Circuit breakers, bulkheads, load shedding, admission control](../07-reliability-and-operations/resilience-patterns.md).

> `queueing-theory.md` covers the utilization-latency curve; forecasting demand and provisioning headroom is [Phase 7 — Capacity planning and forecasting](../07-reliability-and-operations/capacity-planning.md).

> `cache-hierarchy.md` covers the buffer pool as one layer of the hierarchy; how the buffer pool works is [Phase 11 — Database internals](../11-advanced/database-internals.md).

> `http-caching.md` covers HTTP caching semantics for `GET` resources, and why a `POST` query falls outside them; GraphQL's caching difficulties in full are [Phase 5 — GraphQL in production](../05-api-design/graphql-in-production.md).

> `cdn-caching.md` covers what a CDN can cache of a GraphQL API (persisted queries over `GET`); persisted queries as a GraphQL feature are [Phase 5 — GraphQL in production](../05-api-design/graphql-in-production.md).

> `cdn-caching.md` covers caching responses at the CDN (keys, purging, stale serving); running logic at the edge is [Phase 10 — Edge compute and CDN-level logic](../10-scaling/edge-compute.md).

> `redis-beyond-caching.md` covers Redis Streams as a data structure and its commands; choosing a broker is [Phase 6 — Broker landscape](../06-async-and-distributed/broker-landscape.md).

> `cache-stampede.md` covers a lock that lets one request recompute a value, where losing it costs a duplicate recompute; locks whose loss breaks correctness, and fencing tokens, are [Phase 6 — Distributed locks](../06-async-and-distributed/distributed-locks.md).

> `cache-consistency.md` covers staleness budgets for a cache in front of a store; the consistency models themselves are [Phase 6 — Consistency models](../06-async-and-distributed/consistency-models.md).

> `cache-consistency.md` covers read-your-own-writes through a cache; read-your-own-writes through replica lag is [Phase 10 — Read replicas](../10-scaling/read-replicas.md).

> `precomputation.md` covers precomputed read models as a performance technique; separate read and write models as architecture is [Phase 6 — CQRS](../06-async-and-distributed/cqrs.md).

> `precomputation.md` covers views and rollups refreshed in the database or on a schedule; views maintained incrementally from event streams are [Phase 11 — Streaming data processing and materialized views](../11-advanced/stream-processing.md).

> `cache-failure-patterns.md` covers sharding a cache, where a lost shard is a miss; sharding the system of record, where a lost shard is lost data, is [Phase 10 — Sharding](../10-scaling/sharding.md).

> `in-process-caching.md` covers per-instance caches and how instances drift apart; why instances should hold no state that matters is [Phase 10 — Statelessness](../10-scaling/statelessness.md).

> `cache-theory.md` covers locality, working sets and hit-ratio economics; the decision and the cases against caching are in [Knowing when not to cache](when-not-to-cache.md).

> `http-caching.md` covers the directives, validators and `Vary`; shared-cache keys, purging and stale serving are in [CDN caching](cdn-caching.md).

> `redis-fundamentals.md` covers structures, TTLs and eviction for a cache; other uses of the same server are in [Redis beyond caching](redis-beyond-caching.md).

> `cache-key-design.md` covers namespacing and versioned keys as a mechanism; choosing when and how entries die is in [Invalidation strategies](cache-invalidation.md).

> `cache-stampede.md` covers many requests recomputing one expiring key; absent keys, hot keys and sharding are in [Negative caching, hot keys, cache penetration, sharding a cache](cache-failure-patterns.md).

> `caching-patterns.md` covers where reads and writes go; the staleness each pattern produces, and the budget for it, is in [Consistency implications](cache-consistency.md).

> `latency-statistics.md` covers percentile maths and tail amplification; generating load and the measuring errors it can introduce are in [Load testing](load-testing.md).

> `cache-invalidation.md` covers when and how cache entries are removed, including invalidation sent after a commit; publishing that message reliably is [Phase 6 — The dual-write problem and the transactional outbox pattern](../06-async-and-distributed/transactional-outbox.md), or [Phase 6 — Change Data Capture](../06-async-and-distributed/change-data-capture.md) from the database's log.

## Chapter build

**Build:** One article-read service over PostgreSQL, in the runtime of your choice: 100,000 articles with
Markdown bodies rendered to HTML on every read, and an edit endpoint that changes a title. Measure it before
changing anything: an open-model load test at a fixed arrival rate below saturation, reporting p50, p95 and
p99 over three runs, and a profile that names the hot path. Then add caching one layer at a time, measuring
after each: HTTP caching headers behind a local reverse proxy (Varnish or nginx), then a Redis cache-aside
layer in the service. Make the most-read article expire under load until the database shows a stampede, fix
it, and measure again. Last, write down how far behind an edited article may be served, and measure how far
behind it actually is, through every layer.

**Exercises:** Measuring first draws on [Latency statistics](latency-statistics.md),
[Load testing](load-testing.md), [Queueing theory](queueing-theory.md) for choosing a rate below
saturation, and [Profiling](profiling.md). Deciding what to cache, and where, uses
[Cache theory](cache-theory.md), [The cache hierarchy](cache-hierarchy.md),
[HTTP caching](http-caching.md), [CDN caching](cdn-caching.md),
[Redis fundamentals](redis-fundamentals.md) and [Caching patterns](caching-patterns.md). The edit endpoint
forces [Cache key design](cache-key-design.md) and [Invalidation strategies](cache-invalidation.md). The
expiring article is [Cache stampede](cache-stampede.md), and the budget is
[Consistency implications](cache-consistency.md). A layer that does not pay for itself is
[Knowing when not to cache](when-not-to-cache.md).

**Done when:** A table gives p50, p95, p99 and hit ratio for no cache, the proxy alone, and the proxy with
Redis, each the median of three runs at the same arrival rate with its min–max spread, and each hit ratio
from the cache's own counters agrees with the client's count. The stampede is reproduced: at one expiry of
the most-read article, the database runs the article query more than once, counted from
`pg_stat_statements` or the service's own counter, and after the fix it runs it once per expiry on each
instance. A staleness budget in seconds is written down before measuring, then the time from each edit's
response to the last read that returned the old title, through every layer, over at least 20 edits, has a
maximum within the budget.

**Result:** _Not built yet._
