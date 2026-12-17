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
