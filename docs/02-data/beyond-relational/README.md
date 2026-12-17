# Beyond relational

Files are created when the topic is studied — see [CLAUDE.md](../../../CLAUDE.md).

- [When a relational DB is the wrong tool (and how rarely that's true)](when-not-relational.md)
- [Document stores (MongoDB/DynamoDB): access-pattern-first modeling, single-table design](document-stores.md)
- [Key-value, wide-column, time-series, graph databases — the fit for each](datastore-families.md)
- [Full-text search: Postgres `tsvector` vs Elasticsearch/OpenSearch tradeoffs](full-text-search.md)
- [Vector search and embeddings storage (pgvector and alternatives)](vector-search.md)
- [Object storage: S3 semantics, consistency, lifecycle, storage classes](object-storage.md)
- [Polyglot persistence and the cost of every additional datastore you adopt](polyglot-persistence.md)

> `when-not-relational.md` covers when the guarantees of a relational DBMS are not worth their cost;
> `what-a-database-does.md` covers what those guarantees are (declarative queries, a planner, transactions,
> constraints, concurrent access). See
> [What a relational database does for you](../relational-fundamentals/what-a-database-does.md).

> `object-storage.md` covers S3 semantics, consistency, lifecycle and storage classes;
> `file-uploads-and-downloads.md` covers the upload and download API (presigned URLs, multipart). See [Phase
> 5 — File handling](../../05-api-design/file-uploads-and-downloads.md).

> `vector-search.md` covers storing and querying embeddings; `retrieval-infrastructure.md` covers the
> retrieval pipeline built on them. See [Phase 11 — Retrieval
> infrastructure](../../11-advanced/retrieval-infrastructure.md).

> `document-stores.md` covers modeling for a document store; `managed-databases.md` covers buying a database
> as a managed service. See [Phase 8 — Managed relational
> databases](../../08-infrastructure-and-delivery/managed-databases.md).

> `datastore-families.md` covers where key-value stores fit among datastore families;
> `redis-fundamentals.md` covers Redis itself. See [Phase 4 — Redis
> fundamentals](../../04-caching-and-performance/redis-fundamentals.md).

> `polyglot-persistence.md` covers the cost of each added datastore; `transactional-outbox.md` covers
> keeping two stores consistent with an outbox. See [Phase 6 — The dual-write problem and the transactional
> outbox](../../06-async-and-distributed/transactional-outbox.md).

> `datastore-families.md` covers when a graph database is the better fit;
> `hierarchies-and-recursive-queries.md` covers trees and graphs in SQL. See [Hierarchies, graphs, and
> recursive queries in SQL](../modeling-patterns/hierarchies-and-recursive-queries.md).
