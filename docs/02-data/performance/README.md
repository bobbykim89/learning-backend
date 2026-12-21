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

> `index-types.md` covers how a GIN or GiST index works and what it costs; `full-text-search.md` covers text
> search semantics (parsing, stemming, ranking, and PostgreSQL against a search engine). See [Full-text
> search: Postgres `tsvector` vs Elasticsearch/OpenSearch
> tradeoffs](../beyond-relational/full-text-search.md).

> `index-types.md` covers index access methods in general; `vector-search.md` covers embeddings, distance,
> approximate search and recall, and pgvector against the alternatives. See [Vector search and embeddings
> storage (pgvector and alternatives)](../beyond-relational/vector-search.md).

> `connection-pooling.md` covers pool sizing and exhaustion; connection reuse as one item on a performance checklist is [Phase 4 — Common wins](../../04-caching-and-performance/common-performance-wins.md).

## Section build

**Build:** Load a table of at least 1,000,000 rows with a realistic skew: a few values that most rows share and a long tail of rare ones. Keep the code outside this repository. Drive a mixed workload of a dozen or more query shapes against it, and identify the three worst from the database's own record of what ran, not from your application code. Make each of the three fast. Put the application behind a connection pool of your own choosing and settings, and put it under concurrent load.

**Exercises:** [B-tree indexes](btree-indexes.md), [Composite and partial indexes](composite-and-partial-indexes.md), [Reading `EXPLAIN ANALYZE`](explain-analyze.md), [Query planner statistics](query-planner-statistics.md), [Finding slow queries](finding-slow-queries.md), [Connection pooling](connection-pooling.md).

**Done when:** The three queries were identified from the database's own record, and the evidence is kept. `EXPLAIN (ANALYZE, BUFFERS)` before and after is recorded for each of the three queries. At least one planner misestimate is reproduced and then corrected. Pool exhaustion is caused on purpose under your own load and pool settings, and the symptom is recorded as your client saw it, with the numbers that produced it.

**Result:** _Not built yet._
