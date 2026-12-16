# Modeling patterns

Files are created when the topic is studied — see [CLAUDE.md](../../../CLAUDE.md).

- [Soft deletes: the case for and against](soft-deletes.md)
- [Audit trails, history tables, temporal/bitemporal data](audit-trails-and-temporal-data.md)
- [Multi-tenancy: shared schema vs schema-per-tenant vs DB-per-tenant, and row-level security](multi-tenancy.md)
- [Idempotency keys and exactly-once request handling](idempotency-keys.md)
- [Hierarchies, graphs, and recursive queries in SQL](hierarchies-and-recursive-queries.md)
- [Documents in a relational database: JSONB vs normalized columns](jsonb-vs-normalized-columns.md)

> `idempotency-keys.md` covers the storage-side treatment; the request-handling
> contract lives in [Phase 5 — Idempotency for unsafe methods](../../05-api-design/api-idempotency.md).

> `jsonb-vs-normalized-columns.md` covers when to store a document instead of normalized tables, and what that
> costs (whole-value rewrites on update, large values stored out of line, no per-field planner statistics,
> constraints that cannot be expressed). `data-types.md` covers what JSONB is and how it behaves as a column
> type (operators, GIN indexing); see [Data types that matter](../relational-fundamentals/data-types.md).

> `jsonb-vs-normalized-columns.md` covers the specific denormalization of nesting a document inside a row;
> `relational-modeling.md` covers normalization and denormalization in general. See
> [Relational modeling](../relational-fundamentals/relational-modeling.md).

> `jsonb-vs-normalized-columns.md` covers the modeling alternative to N+1: nest the data so there is nothing
> to join, and when that beats batching. `n-plus-one.md` covers detecting N+1 and fixing it with eager loading;
> see [The N+1 problem](../orms-and-access-layers/n-plus-one.md).

> `jsonb-vs-normalized-columns.md` covers the storage shape that GraphQL resolvers read from. `graphql-basics.md`
> covers resolver-level N+1 and DataLoader; see [Phase 5 — GraphQL](../../05-api-design/graphql-basics.md).
