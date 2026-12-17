# Decision index

Start here when you are facing a decision rather than studying a topic. Each entry is a question as it tends to arrive, followed by the topics that inform it; topics that bear on a decision end their Tradeoffs section with a "What would change the answer" subsection naming the facts about your system that decide it. A link may point at a topic that has not been written yet; the slug is the naming contract, not a broken link.

## Data stores and modeling

- **N+1 queries, or one big JSONB document?** — [JSONB vs normalized columns](02-data/modeling-patterns/jsonb-vs-normalized-columns.md), [The N+1 problem](02-data/orms-and-access-layers/n-plus-one.md), [Denormalized read models](04-caching-and-performance/precomputation.md), [GraphQL and DataLoader](05-api-design/graphql-basics.md), [Joins and LATERAL](02-data/relational-fundamentals/sql-beyond-crud.md)
- **Relational database, or something else, for this data?** — [What a relational database does for you](02-data/relational-fundamentals/what-a-database-does.md), [When a relational DB is the wrong tool](02-data/beyond-relational/when-not-relational.md), [Document stores](02-data/beyond-relational/document-stores.md), [Polyglot persistence](02-data/beyond-relational/polyglot-persistence.md)
- **Auto-increment integer or UUIDv7 for this table's primary key?** — [Identifiers](00-mental-models/identifier-strategies.md), [B-tree indexes](02-data/performance/btree-indexes.md)
- **Store this timestamp as UTC, or as a local time plus a zone?** — [Time and timezones](00-mental-models/time-and-timezones.md), [Data types that matter](02-data/relational-fundamentals/data-types.md)
- **Should this user-supplied text be Unicode-normalized before comparing, and is its length limit in characters or bytes?** — [Text encoding and Unicode](00-mental-models/text-encoding-and-unicode.md), [Keys and constraints](02-data/relational-fundamentals/keys-and-constraints.md)
- **Self-hosted Postgres, RDS, or Aurora?** — [Managed relational databases](08-infrastructure-and-delivery/managed-databases.md), [Distributed SQL](10-scaling/distributed-sql.md), [Backups](07-reliability-and-operations/backups.md)

## Concurrency and runtimes

- **Async or threaded for this service?** — [Process vs thread vs coroutine](00-mental-models/process-thread-coroutine.md), [Python's execution model](00-mental-models/python-execution-model.md), [WSGI vs ASGI](00-mental-models/wsgi-asgi-and-clustering.md)
- **Is this handler I/O-bound or CPU-bound, and does that change how I scale it?** — [CPU-bound vs I/O-bound work](00-mental-models/cpu-bound-vs-io-bound.md), [Vertical vs horizontal scaling](10-scaling/vertical-vs-horizontal-scaling.md)
- **Is Node's single-threaded loop the right fit for this workload?** — [Node's execution model](00-mental-models/node-execution-model.md), [CPU-bound vs I/O-bound work](00-mental-models/cpu-bound-vs-io-bound.md)
- **How many workers, and threads or processes per worker?** — [WSGI vs ASGI](00-mental-models/wsgi-asgi-and-clustering.md), [Connection pooling](02-data/performance/connection-pooling.md)
- **This request does heavy work. Chunk it, offload it, or queue it?** — [Blocking the event loop](00-mental-models/blocking-the-event-loop.md), [Why async processing exists](06-async-and-distributed/why-async-processing.md), [Task queues in practice](06-async-and-distributed/task-queue-libraries.md)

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

## Observability

- **Is `print` enough, or do I need structured logs from the start?** — [Structured logging from day one](00-mental-models/structured-logging-basics.md), [Logging in production](07-reliability-and-operations/logging-in-production.md)
- **Should this be a log line or a metric?** — [Structured logging from day one](00-mental-models/structured-logging-basics.md), [Metrics](07-reliability-and-operations/metrics.md), [Observability pillars](07-reliability-and-operations/observability-pillars.md)
