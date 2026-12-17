# Performance

Files are created when the topic is studied — see [CLAUDE.md](../../../CLAUDE.md).

- [How B-tree indexes work; why an index is a sorted copy with a cost](btree-indexes.md)
- [Composite index column order, partial indexes, covering indexes, index-only scans](composite-and-partial-indexes.md)
- [Other index types: GIN, GiST, BRIN, hash — and when each applies](index-types.md)
- [Reading `EXPLAIN ANALYZE`: seq scan vs index scan, nested loop vs hash vs merge join](explain-analyze.md)
- [Query planner statistics, cardinality estimation, when the planner gets it wrong](query-planner-statistics.md)
- [Slow query logs, `pg_stat_statements`, finding the real bottleneck](finding-slow-queries.md)
- [Connection pooling: pool sizing math, PgBouncer, pool exhaustion symptoms](connection-pooling.md)

> `btree-indexes.md` covers what random versus ordered keys do to a B-tree; `identifier-strategies.md`
> covers choosing an ID scheme. See [Phase 0 —
> Identifiers](../../00-mental-models/identifier-strategies.md).

> `connection-pooling.md` covers how many database connections that implies, and pooling them;
> `wsgi-asgi-and-clustering.md` covers workers, threads and processes per host. See [Phase 0 — WSGI vs ASGI
> and Node clustering](../../00-mental-models/wsgi-asgi-and-clustering.md).

> `finding-slow-queries.md` covers finding the slow query from the database's side; `profiling.md` covers
> profiling the application process. See [Phase 4 — Measuring first:
> profiling](../../04-caching-and-performance/profiling.md).
