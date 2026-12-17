# Relational fundamentals

Files are created when the topic is studied — see [CLAUDE.md](../../../CLAUDE.md).

- [What a relational database does for you: the relational model, declarative SQL, and the DBMS's job](what-a-database-does.md)
- [Relational modeling: normalization to 3NF, and deliberate denormalization](relational-modeling.md)
- [Keys and constraints: primary, foreign, unique, check, NOT NULL — pushing invariants to the DB](keys-and-constraints.md)
- [Data types that matter: numeric vs float for money, `timestamptz`, JSONB, arrays, enums](data-types.md)
- [SQL beyond CRUD: joins, aggregates, `GROUP BY`, window functions, CTEs, `LATERAL`](sql-beyond-crud.md)
- [Upserts, `RETURNING`, bulk operations, `COPY`/batch insert](upserts-and-bulk-operations.md)

> `data-types.md` covers what JSONB is and how it behaves as a column type (operators, GIN indexing); when to
> store a document instead of normalized tables, and what that costs, lives in `jsonb-vs-normalized-columns.md`.
> See [Documents in a relational database](../modeling-patterns/jsonb-vs-normalized-columns.md).

> `relational-modeling.md` covers normalization and denormalization in general; the specific denormalization of
> nesting a document inside a row lives in `jsonb-vs-normalized-columns.md`. See
> [Documents in a relational database](../modeling-patterns/jsonb-vs-normalized-columns.md).

> `what-a-database-does.md` covers what the relational model and a DBMS give you (declarative queries, a planner,
> transactions, constraints, concurrent access); when those guarantees are not worth their cost is
> `when-not-relational.md`, see [When a relational DB is the wrong tool](../beyond-relational/when-not-relational.md).
> How storage, WAL and the buffer pool deliver them is `database-internals.md`, see
> [Phase 11 — Database internals](../../11-advanced/database-internals.md).

> `keys-and-constraints.md` covers the invariants the database enforces whatever the application does; rejecting bad input at the edge is
> [Phase 1 — Validation at the boundary](../../01-architecture/boundary-validation.md).

> `data-types.md` covers which Postgres type holds a timestamp and how `timestamptz` behaves;
> `time-and-timezones.md` covers UTC discipline and what a stored timestamp must capture. See [Phase 0 —
> Time and timezones](../../00-mental-models/time-and-timezones.md).

> `relational-modeling.md` covers denormalization as a schema design choice; `precomputation.md` covers
> precomputed read models (materialized views, rollups) as a performance technique. See [Phase 4 —
> Precomputation](../../04-caching-and-performance/precomputation.md).

> `upserts-and-bulk-operations.md` covers `ON CONFLICT` mechanics; `idempotency-keys.md` covers the
> request-deduplication design built on them. See [Idempotency keys and exactly-once request
> handling](../modeling-patterns/idempotency-keys.md).

## Section build

**Build:** A schema and a few queries for a small content service: articles, authors, tags, and revisions of an article's body. Keep the code outside this repository. The schema must reject invalid data on its own, whatever the application does, so decide which rules the database holds and which it leaves to the application. The service needs three things: one report that is naturally a window function or a CTE (for example, each author's latest revision), one idempotent write, and one bulk load of 1,000,000 rows. Choose the types for every column on purpose, and be ready to say why.

**Exercises:** [Relational modeling](relational-modeling.md), [Keys and constraints](keys-and-constraints.md), [Data types that matter](data-types.md), [SQL beyond CRUD](sql-beyond-crud.md), [Upserts and bulk operations](upserts-and-bulk-operations.md), [What a relational database does for you](what-a-database-does.md).

**Done when:** A script of deliberately invalid writes fails every one of them, and each error names its constraint. The report runs as a single query. Running the idempotent write twice leaves the same state. Loading the same 1,000,000 rows row by row, in batches, and with `COPY` gives three recorded timings, with the setup written next to them.

**Result:** _Not built yet._
