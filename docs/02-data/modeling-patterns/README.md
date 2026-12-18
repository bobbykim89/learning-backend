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

> `soft-deletes.md` covers the modeling tradeoff of hiding rows; `compliance-basics.md` covers when the law
> requires the data actually gone. See [Phase 3 — Compliance
> orientation](../../03-security/data-protection-and-operations/compliance-basics.md).

> `audit-trails-and-temporal-data.md` covers history tables and temporal data as part of the model;
> `audit-logging.md` covers security audit logs (what to record, tamper resistance, retention). See [Phase 3
> — Audit logging](../../03-security/data-protection-and-operations/audit-logging.md).

> `audit-trails-and-temporal-data.md` covers keeping history beside current state; `event-sourcing.md`
> covers the event log as the source of truth. See [Phase 6 — Event
> sourcing](../../06-async-and-distributed/event-sourcing.md).

> `multi-tenancy.md` covers where tenant data lives and row-level security;
> `tenant-isolation-and-fairness.md` covers noisy neighbours and fair resource sharing. See [Phase 10 —
> Noisy neighbors, per-tenant isolation, fairness](../../10-scaling/tenant-isolation-and-fairness.md).

> `idempotency-keys.md` covers storing keys and results for client requests; `idempotent-consumers.md`
> covers deduplicating message deliveries. See [Phase 6 — Idempotent consumers and
> deduplication](../../06-async-and-distributed/idempotent-consumers.md).

> `idempotency-keys.md` covers the request-deduplication design built on upserts;
> `upserts-and-bulk-operations.md` covers `ON CONFLICT` mechanics. See [Upserts, `RETURNING`, bulk
> operations](../relational-fundamentals/upserts-and-bulk-operations.md).

> `hierarchies-and-recursive-queries.md` covers trees and graphs in SQL; `datastore-families.md` covers when
> a graph database is the better fit. See [Key-value, wide-column, time-series, graph
> databases](../beyond-relational/datastore-families.md).

> `multi-tenancy.md` covers where tenant data lives and row-level security as the mechanism that scopes rows; `enforcement-points.md`
> covers choosing where authorization is enforced (middleware, service layer or database). See [Phase 3 — Enforcement
> points](../../03-security/authorization/enforcement-points.md).

> `jsonb-vs-normalized-columns.md` covers a document stored inside PostgreSQL; `document-stores.md` covers a
> separate document database and access-pattern-first modeling. See [Document stores
> (MongoDB/DynamoDB)](../beyond-relational/document-stores.md).

## Section build

**Build:** Extend the content service: two or more tenants, articles that can be deleted and restored, article history, threaded comments, a create endpoint that clients retry, and article metadata whose fields vary by article type.

**Exercises:** [Soft deletes](soft-deletes.md), [Audit trails and temporal data](audit-trails-and-temporal-data.md), [Multi-tenancy](multi-tenancy.md), [Idempotency keys](idempotency-keys.md), [Hierarchies and recursive queries](hierarchies-and-recursive-queries.md), [JSONB vs normalized columns](jsonb-vs-normalized-columns.md)

**Done when:** A test removes the tenant condition from one application query and gets zero rows belonging to another tenant. A deleted article's slug can be reused by a new article, and restoring the deleted one reports the conflict. One query returns an article as it was at a given past time. A thread of at least 1,000 comments, with its depth, is fetched in one query, and the time is recorded. Twenty concurrent identical create requests with one idempotency key produce one article and twenty identical responses. A note records which metadata fields became columns and which stayed in JSONB, with the plan of one query that filters on a JSONB field.

**Result:** _Not built yet._
