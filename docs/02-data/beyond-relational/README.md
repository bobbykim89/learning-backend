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

> `full-text-search.md` covers text search semantics; `index-types.md` covers how a GIN or GiST index works
> and what it costs. Search semantics are parsing, stemming, ranking, and PostgreSQL against a search engine.
> See [Other index types: GIN, GiST, BRIN, hash](../performance/index-types.md).

> `vector-search.md` covers embeddings, distance, approximate search and recall; `index-types.md` covers index
> access methods in general. Vector search also compares pgvector against the alternatives. See [Other index
> types: GIN, GiST, BRIN, hash](../performance/index-types.md).

> `document-stores.md` covers a separate document database; `jsonb-vs-normalized-columns.md` covers a document
> stored inside PostgreSQL. Document stores also covers access-pattern-first modeling. See [Documents in a
> relational database: JSONB vs normalized columns](../modeling-patterns/jsonb-vs-normalized-columns.md).

> `document-stores.md` covers what read and write settings give a reader; `consistency-models.md` covers the
> consistency models themselves. The first is the practical view of a document store's settings. See [Phase 6 — Consistency
> models](../../06-async-and-distributed/consistency-models.md).

## Section build

**Build:** Extend the content service with search over articles with ranking, a "related articles" feature built from embeddings, article images in S3-compatible object storage, and one read path served from a document store and modeled for that store. Run every added store locally, and keep PostgreSQL as the source of truth. Keep the code outside this repository.

**Exercises:** [Full-text search](full-text-search.md), [Vector search and embeddings storage](vector-search.md), [Object storage](object-storage.md), [Document stores](document-stores.md), [Polyglot persistence](polyglot-persistence.md), [When a relational DB is the wrong tool](when-not-relational.md).

**Done when:** The same fixed set of 20 queries runs against at least 100,000 articles in both PostgreSQL full-text search and a search engine, and the note records latency, index size, how many of each query's top 10 the two share, and how long a new article takes to become searchable in each. Related articles come from an approximate vector index over at least 100,000 embeddings, with recall@10 against exact search and query latency recorded at two index settings, and the note says where the embeddings came from. Deleting an article leaves no orphaned image objects once the cleanup has run, and the note records how a failure between the database delete and the object delete is detected. The document-store read path lists its access patterns before its keys, and the note names one query it can't serve without adding an index. The search sync process is killed partway through, the index is then brought back in line with PostgreSQL, and the note records how the drift was detected. A note lists every datastore the service now runs and, for each one, what it costs to operate (backups, monitoring, upgrades), what keeps it in step with PostgreSQL, what PostgreSQL alone would have done instead, and which store would be removed first.

**Result:** _Not built yet._
