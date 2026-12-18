# Transactions and concurrency

Files are created when the topic is studied — see [CLAUDE.md](../../../CLAUDE.md).

- [ACID, concretely — what each letter buys you](acid.md)
- [Isolation levels and their anomalies: dirty read, non-repeatable read, phantom, write skew](isolation-levels.md)
- [MVCC in Postgres; bloat and `VACUUM`](mvcc-and-vacuum.md)
- [Locking: row vs table, `SELECT FOR UPDATE`, lock ordering, deadlock detection](locking-and-deadlocks.md)
- [Optimistic vs pessimistic concurrency control; version columns](optimistic-vs-pessimistic-locking.md)
- [Transaction scope: where to begin/commit relative to your service layer](transaction-scope.md)
- [Long transactions and why they're a production hazard](long-transactions.md)

> `transaction-scope.md` covers where the transaction begins and commits within a use case; which layer owns the use case is
> [Phase 1 — Layered architecture](../../01-architecture/layered-architecture.md).

> `isolation-levels.md` covers anomalies inside one database's transactions; `consistency-models.md` covers
> what readers see across replicas and services. See [Phase 6 — Consistency
> models](../../06-async-and-distributed/consistency-models.md).

> `locking-and-deadlocks.md` covers locks the database grants inside a transaction; `distributed-locks.md`
> covers locks coordinated across processes with no shared transaction. See [Phase 6 — Distributed
> locks](../../06-async-and-distributed/distributed-locks.md).

> `optimistic-vs-pessimistic-locking.md` covers version columns and compare-and-set in the database;
> `http-caching.md` covers `ETag` and conditional requests carrying the version over HTTP. See [Phase 4 —
> HTTP caching](../../04-caching-and-performance/http-caching.md).

> `mvcc-and-vacuum.md` covers MVCC as it affects application behaviour (bloat, `VACUUM`, the xmin horizon);
> `database-internals.md` covers storage, WAL and buffer-pool internals. See [Phase 11 — Database
> internals](../../11-advanced/database-internals.md).

> `locking-and-deadlocks.md` covers lock modes, ordering and deadlocks; `optimistic-vs-pessimistic-locking.md` covers
> choosing the strategy. See [Optimistic vs pessimistic concurrency control](optimistic-vs-pessimistic-locking.md).

> `transaction-scope.md` covers keeping network calls out of the transaction; `transactional-outbox.md` covers publishing
> reliably from it. See [Phase 6 — The dual-write problem and the transactional
> outbox pattern](../../06-async-and-distributed/transactional-outbox.md).

> `long-transactions.md` covers database-side timeouts and why a long transaction hurts the database; `timeouts-and-deadlines.md`
> covers request deadlines and budgets across calls. See [Phase 7 — Timeouts everywhere; deadline propagation and
> request budgets](../../07-reliability-and-operations/timeouts-and-deadlines.md).

> `locking-and-deadlocks.md` covers lock modes, waits and lock ordering in general; `dangerous-migrations.md` covers which DDL takes
> which lock and the safer forms of each change. See [Dangerous migrations: locking DDL, adding NOT NULL, changing types, big
> backfills](../schema-evolution/dangerous-migrations.md).

> `long-transactions.md` covers why one long transaction hurts the database; `backfill-strategies.md` covers batching, resuming
> and throttling a large data change. See [Backfill strategies: batched, resumable,
> throttled](../schema-evolution/backfill-strategies.md).

## Section build

**Build:** A small ticketing service, kept outside this repository: events with a fixed number of seats, and an endpoint that books one and writes an audit row for it. Alongside it, enforce one rule that spans rows, such as "every shift keeps at least one person on call". Write a load script with at least 50 concurrent clients, and show correctness under concurrency by what the script counts, not by argument. Keep a naive version to measure against, and write the fixed versions only after the naive one has failed. Run everything against a real Postgres, at its default isolation level unless a step says otherwise.

**Exercises:** [ACID, concretely](acid.md), [Isolation levels and their anomalies](isolation-levels.md), [MVCC in Postgres; bloat and VACUUM](mvcc-and-vacuum.md), [Locking: row vs table, SELECT FOR UPDATE, lock ordering, deadlock detection](locking-and-deadlocks.md), [Optimistic vs pessimistic concurrency control; version columns](optimistic-vs-pessimistic-locking.md), [Transaction scope: where to begin/commit relative to your service layer](transaction-scope.md), [Long transactions and why they're a production hazard](long-transactions.md).

**Done when:** The load script oversells the naive version, and the oversold count is recorded. The same script oversells nothing against two fixed versions, one using a version column and one using a row lock, and the throughput and the number of conflicts or retries are recorded for both. Two concurrent transactions break the cross-row rule at the default isolation level; the rule is then protected, and the note records which fix was chosen and the error the losing transaction saw. A deadlock is caused on purpose, its server log entry is recorded, and it is then removed without changing the isolation level. A session left idle in a transaction is shown holding back cleanup of a busy table, with dead-row counts recorded before and after it ends. A failure injected between a booking and its audit row leaves neither in the database. The note records where each booking's transaction begins and commits, and why.

**Result:** _Not built yet._
