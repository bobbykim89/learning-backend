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
