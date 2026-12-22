# Phase 6 — Asynchronous and Distributed Systems

Queues, delivery semantics, and consistency.

Files are created when the topic is studied — see [CLAUDE.md](../../CLAUDE.md).

- [Why async processing exists: latency decoupling, load smoothing, failure isolation](why-async-processing.md)
- [Queues vs streams vs pub/sub — different primitives, different guarantees](queues-streams-pubsub.md)
- [Broker landscape: Redis Streams, RabbitMQ, SQS/SNS, Kafka, NATS — selection criteria](broker-landscape.md)
- [Task queues in practice: Celery, RQ, arq, Dramatiq; BullMQ, Graphile Worker](task-queue-libraries.md)
- [Durable execution engines: Temporal, Inngest, Restate — what problem they actually solve](durable-execution.md)
- [Delivery semantics: at-most-once, at-least-once, "exactly-once" and why it's a half-truth](delivery-semantics.md)
- [Idempotent consumers and deduplication strategies](idempotent-consumers.md)
- [Ordering guarantees, partitioning keys, consumer groups, rebalancing](ordering-and-partitioning.md)
- [Retries: exponential backoff with jitter, retry budgets, avoiding retry storms](retries-and-backoff.md)
- [Dead letter queues, poison messages, replay tooling](dead-letter-queues.md)
- [Scheduled and recurring work: cron correctness, missed runs, timezone traps](scheduled-jobs.md)
- [Distributed locks: Redlock, why it's contested, fencing tokens, lease-based approaches](distributed-locks.md)
- [Leader election and singleton workers](leader-election.md)
- [The dual-write problem and the transactional outbox pattern](transactional-outbox.md)
- [Change Data Capture (Debezium) as an integration primitive](change-data-capture.md)
- [Event-driven architecture: event notification vs event-carried state transfer](event-driven-architecture.md)
- [Event schema design, versioning, and the schema registry](event-schema-versioning.md)
- [CQRS: separating read and write models; when the complexity is justified](cqrs.md)
- [Event sourcing: append-only logs, projections, replay, snapshots — and the real costs](event-sourcing.md)
- [Sagas and compensating transactions; orchestration vs choreography](sagas-and-compensation.md)
- [Two-phase commit and why distributed transactions are usually avoided](two-phase-commit.md)
- [Consistency models: strong, eventual, causal, read-your-writes, monotonic reads](consistency-models.md)
- [CAP and PACELC — stated precisely, not as a slogan](cap-and-pacelc.md)
- [Time in distributed systems: clock skew, NTP, logical clocks, vector clocks](clocks-in-distributed-systems.md)
- [Consensus intuition: Raft, quorums, split brain](consensus-and-quorums.md)
- [Service communication: sync vs async, and the latency/coupling tradeoff](sync-vs-async-communication.md)

> `consistency-models.md` covers what readers see across replicas and services; `isolation-levels.md` covers
> anomalies inside one database's transactions. See [Phase 2 — Isolation levels and their
> anomalies](../02-data/transactions-and-concurrency/isolation-levels.md).

> `distributed-locks.md` covers locks coordinated across processes with no shared transaction;
> `locking-and-deadlocks.md` covers locks the database grants inside a transaction. See [Phase 2 —
> Locking](../02-data/transactions-and-concurrency/locking-and-deadlocks.md).

> `event-sourcing.md` covers the event log as the source of truth; `audit-trails-and-temporal-data.md`
> covers keeping history beside current state. See [Phase 2 — Audit trails, history tables,
> temporal/bitemporal data](../02-data/modeling-patterns/audit-trails-and-temporal-data.md).

> `idempotent-consumers.md` covers deduplicating message deliveries; `idempotency-keys.md` covers storing
> keys and results for client requests. See [Phase 2 — Idempotency keys and exactly-once request
> handling](../02-data/modeling-patterns/idempotency-keys.md).

> `transactional-outbox.md` covers keeping two stores consistent with an outbox; `polyglot-persistence.md`
> covers the cost of each added datastore. See [Phase 2 — Polyglot
> persistence](../02-data/beyond-relational/polyglot-persistence.md).

> `transactional-outbox.md` covers the outbox pattern for publishing reliably from a transaction; `transaction-scope.md` covers
> keeping network calls out of it and where it begins and commits. See [Phase 2 — Transaction
> scope](../02-data/transactions-and-concurrency/transaction-scope.md).

> `consistency-models.md` covers the consistency models themselves; `document-stores.md` covers what a document
> store's read and write settings give a reader in practice. See [Phase 2 — Document stores
> (MongoDB/DynamoDB)](../02-data/beyond-relational/document-stores.md).

> `transactional-outbox.md` covers the dual-write problem and the outbox pattern; `policy-engines.md` covers
> keeping a relationship store in step with the application database for authorization. See [Phase 3 —
> Policy engines](../03-security/authorization/policy-engines.md).

> `broker-landscape.md` covers choosing a broker; Redis Streams as a data structure and its commands are [Phase 4 — Redis beyond caching](../04-caching-and-performance/redis-beyond-caching.md).

> `distributed-locks.md` covers locks whose loss breaks correctness, and fencing tokens; a lock that lets one request recompute a value, where losing it costs a duplicate recompute, is [Phase 4 — Cache stampede](../04-caching-and-performance/cache-stampede.md).

> `consistency-models.md` covers the consistency models themselves; staleness budgets for a cache in front of a store are [Phase 4 — Cache consistency](../04-caching-and-performance/cache-consistency.md).

> `cqrs.md` covers separate read and write models as architecture; precomputed read models as a performance technique are [Phase 4 — Precomputation](../04-caching-and-performance/precomputation.md).

> `transactional-outbox.md` and `change-data-capture.md` cover delivering the event that a write happened, reliably, from the transaction or from the database's log; removing cache entries when it arrives is [Phase 4 — Invalidation strategies](../04-caching-and-performance/cache-invalidation.md).
