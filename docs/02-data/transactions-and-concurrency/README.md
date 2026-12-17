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

> `mvcc-and-vacuum.md` covers MVCC as it affects application behaviour (bloat, `VACUUM`, long transactions);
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
