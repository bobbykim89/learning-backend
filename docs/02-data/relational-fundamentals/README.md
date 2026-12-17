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
