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
