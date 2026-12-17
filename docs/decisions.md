# Decision index

Start here when you are facing a decision rather than studying a topic. Each entry is a question as it tends to arrive, followed by the topics that inform it; topics that bear on a decision end their Tradeoffs section with a "What would change the answer" subsection naming the facts about your system that decide it. A link may point at a topic that has not been written yet; the slug is the naming contract, not a broken link.

## Data stores and modeling

- **N+1 queries, or one big JSONB document?** — [JSONB vs normalized columns](02-data/modeling-patterns/jsonb-vs-normalized-columns.md), [The N+1 problem](02-data/orms-and-access-layers/n-plus-one.md), [Denormalized read models](04-caching-and-performance/precomputation.md), [GraphQL and DataLoader](05-api-design/graphql-basics.md), [Joins and LATERAL](02-data/relational-fundamentals/sql-beyond-crud.md)
- **Relational database, or something else, for this data?** — [What a relational database does for you](02-data/relational-fundamentals/what-a-database-does.md), [When a relational DB is the wrong tool](02-data/beyond-relational/when-not-relational.md), [Document stores](02-data/beyond-relational/document-stores.md), [Polyglot persistence](02-data/beyond-relational/polyglot-persistence.md)
- **Auto-increment integer or UUIDv7 for this table's primary key?** — [Identifiers](00-mental-models/identifier-strategies.md), [B-tree indexes](02-data/performance/btree-indexes.md)
- **Store this timestamp as UTC, or as a local time plus a zone?** — [Time and timezones](00-mental-models/time-and-timezones.md), [Data types that matter](02-data/relational-fundamentals/data-types.md)
- **Should this user-supplied text be Unicode-normalized before comparing, and is its length limit in characters or bytes?** — [Text encoding and Unicode](00-mental-models/text-encoding-and-unicode.md), [Keys and constraints](02-data/relational-fundamentals/keys-and-constraints.md)
- **Self-hosted Postgres, RDS, or Aurora?** — [Managed relational databases](08-infrastructure-and-delivery/managed-databases.md), [Distributed SQL](10-scaling/distributed-sql.md), [Backups](07-reliability-and-operations/backups.md)
- **Repository, or call the ORM straight from the service?** — [The repository pattern](02-data/orms-and-access-layers/repository-pattern.md), [Layered architecture](01-architecture/layered-architecture.md), [Ports and adapters](01-architecture/ports-and-adapters.md)
- **How much should the database do, and how much the application?** — [What a relational database does for you](02-data/relational-fundamentals/what-a-database-does.md), [Keys and constraints](02-data/relational-fundamentals/keys-and-constraints.md), [Joins, window functions, CTEs](02-data/relational-fundamentals/sql-beyond-crud.md)
- **Normalize this, or denormalize it on purpose?** — [Relational modeling and normalization](02-data/relational-fundamentals/relational-modeling.md), [JSONB vs normalized columns](02-data/modeling-patterns/jsonb-vs-normalized-columns.md), [Precomputation](04-caching-and-performance/precomputation.md)
- **Which invariants does the database enforce, and which does the application?** — [Keys and constraints](02-data/relational-fundamentals/keys-and-constraints.md), [Validation at the boundary](01-architecture/boundary-validation.md), [Domain modeling](01-architecture/domain-modeling.md)
- **numeric, integer cents, or float for this amount?** — [Data types that matter](02-data/relational-fundamentals/data-types.md)
- **Postgres enum, check constraint, or lookup table for this set of values?** — [Data types that matter](02-data/relational-fundamentals/data-types.md), [Keys and constraints](02-data/relational-fundamentals/keys-and-constraints.md)
- **One query with joins, windows or CTEs, or several queries stitched in code?** — [Joins, window functions, CTEs](02-data/relational-fundamentals/sql-beyond-crud.md), [The N+1 problem](02-data/orms-and-access-layers/n-plus-one.md)
- **Read-then-write, upsert, or insert and catch the conflict?** — [Upserts and bulk operations](02-data/relational-fundamentals/upserts-and-bulk-operations.md), [Idempotency keys](02-data/modeling-patterns/idempotency-keys.md), [Optimistic vs pessimistic locking](02-data/transactions-and-concurrency/optimistic-vs-pessimistic-locking.md)
- **Row-by-row inserts, batched inserts, or COPY?** — [Upserts and bulk operations](02-data/relational-fundamentals/upserts-and-bulk-operations.md)
- **Add an index for this query, and which columns in which order?** — [B-tree indexes](02-data/performance/btree-indexes.md), [Composite and partial indexes](02-data/performance/composite-and-partial-indexes.md), [Reading EXPLAIN ANALYZE](02-data/performance/explain-analyze.md)
- **B-tree, or GIN, GiST, BRIN or hash?** — [Other index types](02-data/performance/index-types.md), [B-tree indexes](02-data/performance/btree-indexes.md)
- **Why is this query slow: the plan, the statistics, or something outside the query?** — [Reading EXPLAIN ANALYZE](02-data/performance/explain-analyze.md), [Query planner statistics](02-data/performance/query-planner-statistics.md), [Finding slow queries](02-data/performance/finding-slow-queries.md)
- **How big should the connection pool be, and is an external pooler needed?** — [Connection pooling](02-data/performance/connection-pooling.md), [WSGI vs ASGI and Node clustering](00-mental-models/wsgi-asgi-and-clustering.md)
- **ORM, query builder, or raw SQL?** — [The ORM landscape](02-data/orms-and-access-layers/orm-landscape.md), [What an ORM does](02-data/orms-and-access-layers/what-an-orm-does.md), [Raw SQL safely](02-data/orms-and-access-layers/raw-sql-safely.md)
- **Lazy loading, a join, or a second batched query for related rows?** — [The N+1 problem](02-data/orms-and-access-layers/n-plus-one.md), [What an ORM does](02-data/orms-and-access-layers/what-an-orm-does.md), [GraphQL and DataLoader](05-api-design/graphql-basics.md), [Joins, window functions, CTEs](02-data/relational-fundamentals/sql-beyond-crud.md)
- **Load whole entities, or select only the columns this caller needs?** — [Query result mapping](02-data/orms-and-access-layers/result-mapping-and-overfetching.md), [DTOs vs domain models vs DB rows](01-architecture/dtos-vs-domain-models.md), [Filtering and field selection](05-api-design/filtering-and-field-selection.md)

## Concurrency and runtimes

- **Async or threaded for this service?** — [Process vs thread vs coroutine](00-mental-models/process-thread-coroutine.md), [Python's execution model](00-mental-models/python-execution-model.md), [WSGI vs ASGI](00-mental-models/wsgi-asgi-and-clustering.md)
- **Is this handler I/O-bound or CPU-bound, and does that change how I scale it?** — [CPU-bound vs I/O-bound work](00-mental-models/cpu-bound-vs-io-bound.md), [Vertical vs horizontal scaling](10-scaling/vertical-vs-horizontal-scaling.md)
- **Is Node's single-threaded loop the right fit for this workload?** — [Node's execution model](00-mental-models/node-execution-model.md), [CPU-bound vs I/O-bound work](00-mental-models/cpu-bound-vs-io-bound.md)
- **How many workers, and threads or processes per worker?** — [WSGI vs ASGI](00-mental-models/wsgi-asgi-and-clustering.md), [Connection pooling](02-data/performance/connection-pooling.md)
- **This request does heavy work. Chunk it, offload it, or queue it?** — [Blocking the event loop](00-mental-models/blocking-the-event-loop.md), [Why async processing exists](06-async-and-distributed/why-async-processing.md), [Task queues in practice](06-async-and-distributed/task-queue-libraries.md)
- **Does this operation need a transaction, and where does it begin and commit?** — [Transaction scope](02-data/transactions-and-concurrency/transaction-scope.md), [ACID, concretely](02-data/transactions-and-concurrency/acid.md), [Layered architecture](01-architecture/layered-architecture.md)
- **Which isolation level does this transaction need, and who retries when it fails?** — [Isolation levels](02-data/transactions-and-concurrency/isolation-levels.md), [ACID, concretely](02-data/transactions-and-concurrency/acid.md), [Retries and backoff](06-async-and-distributed/retries-and-backoff.md)
- **Version column or SELECT FOR UPDATE for this concurrent update?** — [Optimistic vs pessimistic locking](02-data/transactions-and-concurrency/optimistic-vs-pessimistic-locking.md), [Locking and deadlocks](02-data/transactions-and-concurrency/locking-and-deadlocks.md), [HTTP caching](04-caching-and-performance/http-caching.md)
- **Can this transaction wait on a network call or a user?** — [Long transactions](02-data/transactions-and-concurrency/long-transactions.md), [Transaction scope](02-data/transactions-and-concurrency/transaction-scope.md), [The transactional outbox](06-async-and-distributed/transactional-outbox.md)
- **Is autovacuum keeping up with this table, or does it need its own settings?** — [MVCC and vacuum](02-data/transactions-and-concurrency/mvcc-and-vacuum.md), [Long transactions](02-data/transactions-and-concurrency/long-transactions.md)

## Network and protocols

- **Which HTTP version should I terminate, and where?** — [HTTP/1.1 vs HTTP/2 vs HTTP/3](00-mental-models/http-versions.md), [Load balancers and proxies](08-infrastructure-and-delivery/load-balancers-and-proxies.md)
- **Do I raise the open-files limit, or is something leaking descriptors?** — [Sockets and file descriptors](00-mental-models/sockets-and-file-descriptors.md)
- **Keep connections alive and pooled, or open one per request?** — [TCP fundamentals](00-mental-models/tcp-fundamentals.md), [Request lifecycle](00-mental-models/request-lifecycle.md), [Connection pooling](02-data/performance/connection-pooling.md)
- **Terminate TLS at the edge, or encrypt the internal hops too?** — [TLS fundamentals](00-mental-models/tls-fundamentals.md), [Service-to-service auth](03-security/authorization/service-to-service-auth.md)
- **Should I hand-roll this protocol, or use an existing one?** — [The lifecycle of a request](00-mental-models/request-lifecycle.md), [Designing a protocol](11-advanced/protocol-design.md)

## API shape

- **Which status code do I return, and should a forbidden resource be a 403 or a 404?** — [HTTP semantics](00-mental-models/http-semantics.md), [Error taxonomy for APIs](01-architecture/api-error-taxonomy.md)
- **PUT or PATCH for this update, given clients will retry?** — [HTTP semantics](00-mental-models/http-semantics.md), [Idempotency for unsafe methods](05-api-design/api-idempotency.md)
- **JSON, Protobuf, or something else on the wire?** — [Serialization formats](00-mental-models/serialization-formats.md), [gRPC and Protobuf](05-api-design/grpc-and-protobuf.md), [Event schema design](06-async-and-distributed/event-schema-versioning.md)
- **Where does input validation happen?** — [Validation at the boundary](01-architecture/boundary-validation.md), [Mass assignment](03-security/application-vulnerabilities/mass-assignment.md), [Keys and constraints](02-data/relational-fundamentals/keys-and-constraints.md)
- **What error body, and should the client retry?** — [Error taxonomy for APIs](01-architecture/api-error-taxonomy.md), [HTTP semantics](00-mental-models/http-semantics.md), [Error design](01-architecture/error-design.md), [Idempotency for unsafe methods](05-api-design/api-idempotency.md)

## Observability

- **Is `print` enough, or do I need structured logs from the start?** — [Structured logging from day one](00-mental-models/structured-logging-basics.md), [Logging in production](07-reliability-and-operations/logging-in-production.md)
- **Should this be a log line or a metric?** — [Structured logging from day one](00-mental-models/structured-logging-basics.md), [Metrics](07-reliability-and-operations/metrics.md), [Observability pillars](07-reliability-and-operations/observability-pillars.md)

## Code structure and design

- **Does this service need layers, or can the handler call the database?** — [Layered architecture](01-architecture/layered-architecture.md), [Why the layers exist](01-architecture/why-layers-exist.md), [Transaction scope](02-data/transactions-and-concurrency/transaction-scope.md)
- **Plain layers, or ports and adapters?** — [Ports and adapters](01-architecture/ports-and-adapters.md), [Layered architecture](01-architecture/layered-architecture.md)
- **DI container, or wire it by hand?** — [Manual constructor DI](01-architecture/manual-di.md), [DI in practice](01-architecture/di-frameworks.md), [DI tradeoffs](01-architecture/di-tradeoffs.md), [Inversion of Control and DI](01-architecture/inversion-of-control-and-di.md)
- **Singleton, per-request, or new each time — for this dependency?** — [Service lifetimes](01-architecture/service-lifetimes.md), [Manual constructor DI](01-architecture/manual-di.md), [DI in practice](01-architecture/di-frameworks.md)
- **An interface here, or just the concrete class?** — [SOLID, pragmatically](01-architecture/solid-pragmatically.md), [Inversion of Control and DI](01-architecture/inversion-of-control-and-di.md), [Composition over inheritance](01-architecture/composition-and-protocols.md), [Ports and adapters](01-architecture/ports-and-adapters.md)
- **Inheritance or composition?** — [Composition over inheritance](01-architecture/composition-and-protocols.md), [SOLID, pragmatically](01-architecture/solid-pragmatically.md)
- **Where does the business logic live: service functions or domain objects?** — [Transaction script vs domain model](01-architecture/transaction-script-vs-domain-model.md), [Domain modeling](01-architecture/domain-modeling.md), [Layered architecture](01-architecture/layered-architecture.md)
- **One model end to end, or separate DTO, domain model and DB row?** — [DTOs vs domain models vs DB rows](01-architecture/dtos-vs-domain-models.md), [Query result mapping](02-data/orms-and-access-layers/result-mapping-and-overfetching.md)
- **Entity or value object, and where does this invariant live?** — [Domain modeling](01-architecture/domain-modeling.md), [Transaction script vs domain model](01-architecture/transaction-script-vs-domain-model.md), [Keys and constraints](02-data/relational-fundamentals/keys-and-constraints.md)
- **Exception or result type for this failure?** — [Error design](01-architecture/error-design.md), [Error taxonomy for APIs](01-architecture/api-error-taxonomy.md)
- **Fail at startup or at first use, and where does config come from?** — [Configuration and the 12-factor app](01-architecture/configuration-and-12-factor.md), [Secrets management](03-security/data-protection-and-operations/secrets-management.md)
- **Feature flag, or a branch and a deploy?** — [Feature flags](01-architecture/feature-flags.md), [Deployment strategies](08-infrastructure-and-delivery/deployment-strategies.md)
- **Organize the code by layer or by feature?** — [Project structure](01-architecture/project-structure.md), [Layered architecture](01-architecture/layered-architecture.md), [When to split a service](01-architecture/when-to-split-a-service.md)
- **Split this into its own service now?** — [When to split a service](01-architecture/when-to-split-a-service.md), [The monolith → services decision](10-scaling/monolith-to-services.md), [Project structure](01-architecture/project-structure.md)
- **Middleware, decorator, or an explicit call in the handler?** — [Middleware pipelines](01-architecture/middleware-pipelines.md), [Enforcement points](03-security/authorization/enforcement-points.md)
- **Does this decision deserve an ADR?** — [Architecture Decision Records](01-architecture/architecture-decision-records.md), [RFCs and design docs](11-advanced/rfcs-and-design-docs.md)
