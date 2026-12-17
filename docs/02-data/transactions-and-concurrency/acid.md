---
title: ACID, concretely
phase: 02-data
section: transactions-and-concurrency
status: learning
updated: 2026-12-17
---

## What it is

ACID names four properties of a database transaction. Which guarantees a DBMS
gives, and what you would build without it, is
[What a relational database does for you](../relational-fundamentals/what-a-database-does.md).
This topic takes each letter in turn: what it buys, the failure you get without
it, and where it can be weakened on purpose.

**Atomicity: all of it or none of it.** The writes in one transaction take effect
together or not at all. Without it, a crash or an error between two writes leaves
the first one in place. In PostgreSQL, any error inside a transaction aborts the
whole transaction. Every later statement fails with `current transaction is
aborted` (SQLSTATE `25P02`) until the client ends the transaction, and `COMMIT`
then reports `ROLLBACK`. A `SAVEPOINT` marks a point you can roll back to without
abandoning the rest. Atomicity says nothing about what concurrent transactions
see in the meantime; that is isolation.

**Consistency: declared rules hold at every commit.** A transaction moves the
database from one state that satisfies its constraints to another. This is the
database enforcing what was declared to it (`NOT NULL`, `CHECK`, keys, foreign
keys), and nothing more; the kinds are
[Keys and constraints](../relational-fundamentals/keys-and-constraints.md). An
invariant nobody declared, such as "transfers do not create money", is the
application's job, and the database will commit a transaction that breaks it.
Consistency in ACID is unrelated to the C in CAP, which is about replicas agreeing
([Phase 6 — CAP and PACELC](../../06-async-and-distributed/cap-and-pacelc.md)).

**Isolation: concurrent transactions do not see each other's partial work.** In
the strongest form, the result is as if the transactions had run one at a time.
PostgreSQL does not run that form by default. It defaults to read committed,
where each statement sees data committed before it started, and a transaction
that reads, decides and writes can be overtaken between its read and its write.
What each level permits, and what the application must do about it, is
[Isolation levels](isolation-levels.md).

**Durability: an acknowledged commit survives a crash.** Once `COMMIT` returns,
the change is on stable storage and survives a crash of the database process or
the machine. How the write-ahead log and `fsync` deliver it is
[Phase 11 — Database internals](../../11-advanced/database-internals.md).
Durability can be weakened on purpose, per table or per transaction:

- **`synchronous_commit = off`.** `COMMIT` returns before its WAL is flushed. The
  PostgreSQL 18 docs: "The risk that is taken by using asynchronous commit is of
  data loss, not data corruption", the window is at most "three times
  `wal_writer_delay`" (200 ms by default in the scratch cluster), and it can be set
  per transaction.
- **`UNLOGGED` tables.** Writes skip the WAL. After a crash or unclean shutdown
  the table is emptied. On a standby it exists but cannot be read, and it is
  empty after a failover.
- **`fsync = off`.** Not a trade: on an operating-system or hardware crash it
  risks "arbitrarily bad corruption" of the whole cluster, per the same docs.
- **Asynchronous replication.** A commit acknowledged by the primary can be lost
  if a replica that had not received it is promoted; see
  [Phase 10 — Failover and replication](../../10-scaling/replication-and-failover.md).

## Why it exists (what came before)

Before transactions, a program that updated several records also wrote the code
to undo them: a log of its own, a restart procedure, and rules about who may touch
a record while it is being changed. Every program did it differently, and the
undo code ran only after failures, so it was the least tested code in the system.

Where the transaction and the acronym came from is in
[What a relational database does for you](../relational-fundamentals/what-a-database-does.md).
Of the four letters, C is the odd one out: it is a property of the application's
transactions that the database can only partly enforce, through declared
constraints.

Later stores gave up multi-row transactions to scale writes across machines, and
later still some systems brought them back at a latency cost
([Phase 10 — Distributed SQL](../../10-scaling/distributed-sql.md)). The letters
stayed the vocabulary for saying what was given up.

## Smallest example

What atomicity buys, shown by its absence. The same transfer as in
[What a relational database does for you](../relational-fundamentals/what-a-database-does.md),
sent without `BEGIN`, so each statement commits on its own:

```sql
CREATE TABLE accounts (
  id            bigint PRIMARY KEY,
  owner         text   NOT NULL,
  balance_cents bigint NOT NULL CHECK (balance_cents >= 0)
);
INSERT INTO accounts VALUES (1, 'ana', 5000), (2, 'ben', 0);

UPDATE accounts SET balance_cents = balance_cents + 8000 WHERE id = 2;
UPDATE accounts SET balance_cents = balance_cents - 8000 WHERE id = 1;
-- ERROR:  new row for relation "accounts" violates check constraint "accounts_balance_cents_check"
SELECT id, owner, balance_cents FROM accounts ORDER BY id;
--  1 | ana   |  5000
--  2 | ben   |  8000
```

Ben has been paid with money Ana never had. Inside a transaction, the error
aborts everything, and a savepoint keeps the work before it:

```sql
UPDATE accounts SET balance_cents = 0 WHERE id = 2;   -- undo the stray credit

BEGIN;
UPDATE accounts SET balance_cents = balance_cents - 8000 WHERE id = 1;
-- ERROR:  new row for relation "accounts" violates check constraint ...
SELECT balance_cents FROM accounts WHERE id = 2;
-- ERROR:  current transaction is aborted, commands ignored until end of transaction block
COMMIT;
-- ROLLBACK

BEGIN;
INSERT INTO accounts VALUES (3, 'cy', 0);
SAVEPOINT before_bonus;
UPDATE accounts SET balance_cents = balance_cents - 9000 WHERE id = 1;
-- ERROR:  new row for relation "accounts" violates check constraint ...
ROLLBACK TO SAVEPOINT before_bonus;
COMMIT;                                               -- cy's account is kept
```

Consistency covers only what was declared. This creates a million cents from
nothing, and commits:

```sql
UPDATE accounts SET balance_cents = balance_cents + 1000000 WHERE id = 2;
-- UPDATE 1
```

Durability weakened on purpose, both ways. The crash is `pg_ctl stop -m
immediate`, sent right after the last `COMMIT` returned; the docs treat an
immediate shutdown as equivalent to a server crash:

```sql
CREATE UNLOGGED TABLE page_views (
  article_id bigint      NOT NULL,
  viewed_at  timestamptz NOT NULL DEFAULT now()
);
INSERT INTO page_views (article_id) SELECT g % 100 FROM generate_series(1, 10000) g;

BEGIN;
SET LOCAL synchronous_commit = off;     -- this transaction only
INSERT INTO accounts VALUES (4, 'dee', 0);
COMMIT;
-- (immediate shutdown, restart)
SELECT count(*) FROM page_views;           -- 0
SELECT owner FROM accounts WHERE id = 4;   -- (0 rows)
```

The client was told `dee`'s account existed, and it does not. Committed with
`synchronous_commit = off` and crashed at once, the row was lost in three runs out
of three. It survived both runs with `synchronous_commit = on`, and both runs with
`off` where the crash came a second later, after the WAL writer had flushed it.

### Find the bug

A payments service moves money between accounts with node-postgres and a shared
pool. A transfer must happen entirely or not at all.

```typescript
import pg from "pg";

export class InsufficientFunds extends Error {}
export class UnknownAccount extends Error {}

export async function transfer(pool: pg.Pool, fromId: number, toId: number, cents: number): Promise<void> {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    const debit = await client.query(
      "UPDATE accounts SET balance_cents = balance_cents - $1 WHERE id = $2 AND balance_cents >= $1",
      [cents, fromId],
    );
    if (debit.rowCount !== 1) throw new InsufficientFunds(`account ${fromId}`);
    const credit = await client.query(
      "UPDATE accounts SET balance_cents = balance_cents + $1 WHERE id = $2",
      [cents, toId],
    );
    if (credit.rowCount !== 1) throw new UnknownAccount(`account ${toId}`);
    await client.query("COMMIT");
  } finally {
    client.release();
  }
}
```

<details><summary>Answer</summary>

Nothing rolls back on the error path. When the code throws after `BEGIN`, the
`finally` hands the connection back to the pool with its transaction still open,
and the node-postgres pool does not reset it. The next request to borrow that
connection sends `BEGIN`, which only raises a notice (`there is already a
transaction in progress`), and its `COMMIT` commits the earlier request's work
along with its own.

Reproduced with node-postgres 8.23.1, a pool of one connection, Ana at 5000 and
Ben at 0. `transfer(pool, 1, 99, 1000)` debited Ana, found no account 99, and
threw `UnknownAccount`. The connection sat `idle in transaction` holding Ana's row
lock: an update of Ana from another session waited until its 1 s `lock_timeout`
(`55P03`). Then `transfer(pool, 1, 2, 500)` succeeded, and the balances were 3500
and 500. A thousand cents vanished. When the throw comes from the database
instead (a check violation), the connection is left aborted, and the next two
transfers on it failed with `25P02`.

Fix: roll back before releasing.

```typescript
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
```

With it, the same sequence left the connection `idle`, the other session's update
went through, and the balances were 4500 and 500. The fix still locks the two
rows in argument order, so opposite transfers between the same two accounts can
deadlock ([Locking and deadlocks](locking-and-deadlocks.md)). In Python, psycopg 3's
`conn.transaction()` block rolls back on any exception, and psycopg_pool 3.3.4
rolled back a connection returned mid-transaction, logging a warning. The same
function, with the same two exception classes:

```python
def transfer(conn: psycopg.Connection, from_id: int, to_id: int, cents: int) -> None:
    with conn.transaction():
        debit = conn.execute(
            "UPDATE accounts SET balance_cents = balance_cents - %s"
            " WHERE id = %s AND balance_cents >= %s",
            (cents, from_id, cents),
        )
        if debit.rowcount != 1:
            raise InsufficientFunds(f"account {from_id}")
        credit = conn.execute(
            "UPDATE accounts SET balance_cents = balance_cents + %s WHERE id = %s",
            (cents, to_id),
        )
        if credit.rowcount != 1:
            raise UnknownAccount(f"account {to_id}")
```

</details>

## Tradeoffs & when it's wrong

The decision is which of the four guarantees a given write can do without.

**The case for full ACID on every write.** The guarantees compose: an atomic,
isolated, durable transaction that respects the constraints needs no further
reasoning about crashes or interleavings. Every relaxation adds a failure mode
that appears only under a crash or under load, the two conditions tests rarely
reproduce.

**The case for relaxing them.** Durability costs a flush on every commit, and a
workload of many tiny commits (events, counters, telemetry) can be limited by it.
Some data is cheaper to lose than to protect: a cache table, a derived counter
that can be recomputed, page views. One giant atomic transaction over millions
of rows holds its row locks, and keeps vacuum from cleaning up, for its whole duration
([Long transactions](long-transactions.md)); splitting it into batches gives up
atomicity for the batch in exchange for a healthy database. And a business
operation that spans services cannot be one database transaction at all
([Phase 6 — Sagas](../../06-async-and-distributed/sagas-and-compensation.md)).

Recommendation, given those cases: keep atomicity, consistency and durability for
anything a user or another system has been told is done. Weaken durability per
table (`UNLOGGED`) or per transaction (`synchronous_commit = off`) only for data
you can rebuild or afford to lose, and never with `fsync = off`. Choose the
isolation level by the anomalies the code can tolerate, which is its own decision.

### What would change the answer

- **Can the data be rebuilt from elsewhere** (a cache, a projection, counters
  recomputable from events)? Then an `UNLOGGED` table is acceptable: writes skip
  the WAL, the table is emptied after any crash, and a standby cannot read it.
- **Has anyone been told the write is done** (a payment, an order confirmation)?
  Then keep `synchronous_commit` on, and if the system fails over to replicas,
  look at synchronous replication too: an asynchronous replica can lose
  acknowledged commits.
- **Is losing the last fraction of a second of these writes acceptable** (page
  views, analytics events)? Then `SET LOCAL synchronous_commit = off` on those
  transactions only; the rest of the system keeps full durability.
- **Must several writes happen together or not at all, inside one database?**
  Then they share one transaction on one connection. If they span services, no
  database transaction covers them; use a saga or an outbox.
- **Is the operation a bulk job over millions of rows?** Then all-or-nothing is
  usually the wrong goal: commit in batches and make the job resumable, rather
  than holding one long transaction.

## Failure modes & operational cost

- **A transaction left open on a pooled connection.** The Find the bug: the next
  borrower commits it, or every borrower fails with `25P02`. Watch
  `pg_stat_activity` for `idle in transaction`.
- **Statements that were never in one transaction.** Autocommit drivers
  (node-postgres sends each `pool.query` as its own transaction) make two calls
  two transactions; see [Transaction scope](transaction-scope.md).
- **A commit whose outcome is unknown.** If the connection drops after `COMMIT` is
  sent, the client cannot tell whether it committed. Retrying a non-idempotent
  write then risks doing it twice; see
  [Idempotency keys](../modeling-patterns/idempotency-keys.md).
- **Unlogged data gone after a restart.** A crash, a failover or an unclean
  shutdown empties every unlogged table, and code reading them must expect that.
- **Undeclared invariants.** The database committed the million-cent credit. Rules
  not expressed as constraints hold only as long as every writer remembers them.

Running cost: durable commits cost a WAL flush each, which is cheap on fast
storage and expensive on slow network disks. Not measured here: the scratch
cluster ran on a RAM-backed `tmpfs`, where a flush costs almost nothing.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings):

- Every SQL block above, in order: the half-done transfer, `25P02`, `COMMIT` reporting `ROLLBACK`, the savepoint, the million-cent credit.
- `page_views` emptied after `pg_ctl stop -m immediate` and restart; the asynchronously committed row lost when the crash followed at once (3 of 3 runs), kept with `synchronous_commit = on` (2 of 2) and with a 1 s pause before the crash (2 of 2).
- Defaults: `synchronous_commit = on`, `fsync = on`, `wal_writer_delay = 200ms`.
- The Find the bug and its fix (node-postgres 8.23.1, TypeScript 7.0.2 `--strict`, Node 24), including the notice, the `55P03` wait and the `25P02` failures.
- The Python version (psycopg 3.3.10, `mypy --strict`) and psycopg_pool 3.3.4 rolling back a returned connection.
- The PostgreSQL 18 docs passages quoted (asynchronous commit, `CREATE TABLE … UNLOGGED`).
- An unlogged table on a streaming standby: listed in `pg_class`, unreadable ("cannot access temporary or unlogged relations during recovery"), and empty after promotion, while a logged table kept its rows.
- Opposite transfers with the fixed statements, two sessions interleaved (debit 1, debit 2, credit 2 waits, credit 1): `40P01` for one.

Not checked:

- Loss at an operating-system or power failure, rather than a database crash, was not simulated.
- The throughput gained by `synchronous_commit = off` on real storage.
- That a promoted asynchronous replica can lose acknowledged commits was not reproduced; see Phase 10.
- The history (C as the odd one out among the letters, the NoSQL era) is from memory.

Candidate for `practiced`: crash a scratch database under write load with
`synchronous_commit = off` and count the acknowledged rows that are missing.

## Sources

- [PostgreSQL 18 — Transactions (tutorial)](https://www.postgresql.org/docs/18/tutorial-transactions.html)
- [PostgreSQL 18 — Asynchronous commit](https://www.postgresql.org/docs/18/wal-async-commit.html)
- [PostgreSQL 18 — Reliability and the write-ahead log](https://www.postgresql.org/docs/18/wal.html)
- [PostgreSQL 18 — CREATE TABLE (`UNLOGGED`)](https://www.postgresql.org/docs/18/sql-createtable.html)
- [PostgreSQL 18 — SAVEPOINT](https://www.postgresql.org/docs/18/sql-savepoint.html)
- [node-postgres — Transactions](https://node-postgres.com/features/transactions)
- [psycopg 3 — Transactions management](https://www.psycopg.org/psycopg3/docs/basic/transactions.html)
- Theo Haerder and Andreas Reuter, "Principles of Transaction-Oriented Database Recovery", ACM Computing Surveys 15(4), 1983
- Jim Gray, "The Transaction Concept: Virtues and Limitations", VLDB 1981
