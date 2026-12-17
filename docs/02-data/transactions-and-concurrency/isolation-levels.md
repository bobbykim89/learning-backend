---
title: Isolation levels and their anomalies
phase: 02-data
section: transactions-and-concurrency
status: learning
updated: 2026-12-17
---

## What it is

An isolation level says which effects of concurrent transactions one transaction
may observe. Each anomaly is a result no one-at-a-time order would produce:

- **Dirty read.** Reading another transaction's uncommitted write.
- **Non-repeatable read.** The same row, read twice, has changed in between.
- **Phantom.** The same query, run twice, returns a different set of rows.
- **Lost update.** Two transactions read a value and write back a new one; the
  second write silently overwrites the first.
- **Write skew.** Two transactions read overlapping data, each writes a different
  row based on it, and together they break a rule each one checked.

The SQL standard defines four levels by which of the first three they forbid, and
requires `SERIALIZABLE` to match some serial order. PostgreSQL accepts all four
names but implements three behaviours, each at least as strict as the standard's
table:

| Anomaly | The SQL standard forbids it at | PostgreSQL 18 prevents it at |
|---|---|---|
| Dirty read | read committed and above | every level, read uncommitted included |
| Non-repeatable read | repeatable read and above | repeatable read and above |
| Phantom | serializable only | repeatable read and above |
| Lost update | serializable (not one of its named phenomena) | repeatable read and above, by failing one transaction |
| Write skew | serializable (not one of its named phenomena) | serializable only, by failing one transaction |

In PostgreSQL:

- **Read uncommitted**: "PostgreSQL's Read Uncommitted mode behaves like Read
  Committed," per the docs.
- **Read committed** (the default) takes a new snapshot per statement. An `UPDATE`
  that meets a row changed by an open transaction waits for it; if that one
  commits, the update re-checks its `WHERE` against the new version and applies to
  it, or skips the row if it no longer matches ([Locking and deadlocks](locking-and-deadlocks.md)).
  So `SET x = x + 1` loses nothing; a value read earlier and written back does.
- **Repeatable read** reads from one snapshot, taken at the first statement (not
  at `BEGIN`): snapshot isolation. Updating a row another transaction changed
  since then fails with SQLSTATE `40001`, "could not serialize access due to
  concurrent update". If that transaction is still open, the update waits, and
  fails only if it commits. Write skew passes: the two write different rows.
- **Serializable** adds Serializable Snapshot Isolation (SSI). PostgreSQL records
  what each transaction read as *predicate locks* (`SIReadLock` in `pg_locks`),
  which block no one. When reads and writes among concurrent transactions form a
  pattern that could make the result non-serializable, one fails with `40001`,
  "could not serialize access due to read/write dependencies among transactions",
  at any statement or at `COMMIT`.

**What a serialization failure means for the application.** The transaction has
been rolled back. The docs: "It is important to retry the complete transaction,
including all logic that decides which SQL to issue and/or which values to use."
So something must own the retry: one function that wraps the whole unit of work,
catches `40001` (and deadlock, `40P01`), and runs it again. The unit of work must
have no effects outside the database (an email, an HTTP call), or each attempt
repeats them. How many attempts, with what backoff, is
[Phase 6 — Retries and backoff](../../06-async-and-distributed/retries-and-backoff.md).

Across replicas and services, see [Phase 6 — Consistency models](../../06-async-and-distributed/consistency-models.md);
snapshots' cost to the database is [MVCC and `VACUUM`](mvcc-and-vacuum.md).

## Why it exists (what came before)

Running transactions one at a time is correct and slow, so databases let them
overlap and named the ways overlap goes wrong. SQL-92 defined its levels by three
phenomena, with lock-based implementations in mind. Berenson, Bernstein, Gray and
others showed in 1995 that the definitions were ambiguous and incomplete, added
lost updates and write skew, and described snapshot isolation: free of all three
phenomena, and still not serializable. Several multiversion databases shipped it
as `SERIALIZABLE`. PostgreSQL did until 9.1, when it adopted SSI, from Cahill's
2008 research (Ports and Grittner, 2012). Reads take no blocking locks; the price
is that some transactions fail and must be retried.

## Smallest example

Two editors are on call, and at least one must stay on duty. Each checks the count
before going off duty. Sessions A and B run these steps in this order:

```sql
CREATE TABLE on_call (editor text PRIMARY KEY, on_duty boolean NOT NULL);
INSERT INTO on_call VALUES ('ana', true), ('ben', true);

BEGIN ISOLATION LEVEL REPEATABLE READ;                     -- A
SELECT count(*) FROM on_call WHERE on_duty;                -- A: 2
BEGIN ISOLATION LEVEL REPEATABLE READ;                     -- B
SELECT count(*) FROM on_call WHERE on_duty;                -- B: 2
UPDATE on_call SET on_duty = false WHERE editor = 'ana';   -- A
UPDATE on_call SET on_duty = false WHERE editor = 'ben';   -- B
COMMIT;                                                    -- A
COMMIT;                                                    -- B: nobody on duty
```

Write skew; read committed gave the same result. With `SERIALIZABLE` in both
`BEGIN`s, A committed and B's `COMMIT` failed with `40001` (read/write
dependencies), and Ben stayed on duty.

A lost update: each session reads a balance, adds to it in code, writes it back.

```sql
CREATE TABLE accounts (id bigint PRIMARY KEY, balance_cents bigint NOT NULL);
INSERT INTO accounts VALUES (1, 5000);

BEGIN;                                                     -- A
SELECT balance_cents FROM accounts WHERE id = 1;           -- A: 5000
BEGIN;                                                     -- B
SELECT balance_cents FROM accounts WHERE id = 1;           -- B: 5000
UPDATE accounts SET balance_cents = 6000 WHERE id = 1;     -- A: 5000 + 1000
UPDATE accounts SET balance_cents = 5500 WHERE id = 1;     -- B: 5000 + 500, waits
COMMIT;                                                    -- A; B's UPDATE completes
COMMIT;                                                    -- B: balance is 5500
```

Under read committed, A's 1000 is gone. Under repeatable read, B's `UPDATE` waited
the same way, then failed with `40001` (concurrent update), leaving 6000. Written
as `SET balance_cents = balance_cents + 500`, it gave 6500 under read committed,
and still failed under repeatable read: there, even an increment needs a retry.

The retry owner: one function that every serializable unit of work goes through.
Python, psycopg 3, on a connection opened with `autocommit=True` so that
`conn.transaction()` sends a real `BEGIN`:

```python
from collections.abc import Callable

import psycopg
from psycopg import errors

RETRYABLE = (errors.SerializationFailure, errors.DeadlockDetected)


def run_serializable[T](
    conn: psycopg.Connection, work: Callable[[psycopg.Connection], T], attempts: int = 5
) -> T:
    for attempt in range(1, attempts + 1):
        try:
            with conn.transaction():
                conn.execute("SET TRANSACTION ISOLATION LEVEL SERIALIZABLE")
                return work(conn)
        except RETRYABLE:
            if attempt == attempts:
                raise
    raise AssertionError("unreachable")


class LastOnDuty(Exception):
    pass


def go_off_duty(conn: psycopg.Connection, editor: str) -> None:
    def work(c: psycopg.Connection) -> None:
        row = c.execute("SELECT count(*) FROM on_call WHERE on_duty").fetchone()
        assert row is not None
        if row[0] < 2:
            raise LastOnDuty(editor)
        c.execute("UPDATE on_call SET on_duty = false WHERE editor = %s", (editor,))

    run_serializable(conn, work)
```

TypeScript, with node-postgres:

```typescript
import pg from "pg";

const RETRYABLE = new Set(["40001", "40P01"]);

export async function runSerializable<T>(
  pool: pg.Pool,
  work: (client: pg.PoolClient) => Promise<T>,
  attempts = 5,
): Promise<T> {
  for (let attempt = 1; ; attempt++) {
    const client = await pool.connect();
    try {
      await client.query("BEGIN ISOLATION LEVEL SERIALIZABLE");
      const result = await work(client);
      await client.query("COMMIT");
      return result;
    } catch (err) {
      await client.query("ROLLBACK");
      const retryable = err instanceof pg.DatabaseError && RETRYABLE.has(err.code ?? "");
      if (!retryable || attempt === attempts) throw err;
    } finally {
      client.release();
    }
  }
}

export class LastOnDuty extends Error {}

export async function goOffDuty(pool: pg.Pool, editor: string): Promise<void> {
  await runSerializable(pool, async (client) => {
    const { rows } = await client.query<{ n: string }>("SELECT count(*) AS n FROM on_call WHERE on_duty");
    if (Number(rows[0].n) < 2) throw new LastOnDuty(editor);
    await client.query("UPDATE on_call SET on_duty = false WHERE editor = $1", [editor]);
  });
}
```

Run for Ana and Ben at once, both reads forced before either write, each version
behaved the same: one call succeeded; the other failed with `40001`, ran again,
read a count of 1, and raised `LastOnDuty`. Real code adds jittered backoff
between attempts.

### Find the bug

Workshops have a fixed number of seats. Registration uses the `run_serializable`
helper above, on the same kind of connection.

```python
SEATS = (
    "SELECT capacity, (SELECT count(*) FROM registrations r WHERE r.workshop_id = w.id)"
    " FROM workshops w WHERE w.id = %s"
)
REGISTER = "INSERT INTO registrations (workshop_id, user_id) VALUES (%s, %s)"


class WorkshopFull(Exception):
    pass


def register(conn: psycopg.Connection, workshop_id: int, user_id: int) -> None:
    row = conn.execute(SEATS, (workshop_id,)).fetchone()
    assert row is not None
    capacity, taken = row
    if taken >= capacity:
        raise WorkshopFull(workshop_id)

    def insert(c: psycopg.Connection) -> None:
        c.execute(REGISTER, (workshop_id, user_id))

    run_serializable(conn, insert)
```

<details><summary>Answer</summary>

The capacity check runs outside the serializable transaction. On an autocommit
connection the `SELECT` is a transaction of its own, finished before the insert's
transaction begins. SSI detects conflicts only among reads and writes made inside
serializable transactions, and the inserting transaction read nothing. Two
registrations for the last seat both see it free, both insert, and neither fails.

Reproduced on PostgreSQL 18.7, psycopg 3.3.10: capacity 20, 19 registered, two
concurrent calls, both reads forced first. Both returned normally: 21 registered.

Fix: the read the decision depends on goes inside the unit of work, so a retry
re-reads it.

```python
def register(conn: psycopg.Connection, workshop_id: int, user_id: int) -> None:
    def work(c: psycopg.Connection) -> None:
        row = c.execute(SEATS, (workshop_id,)).fetchone()
        assert row is not None
        capacity, taken = row
        if taken >= capacity:
            raise WorkshopFull(workshop_id)
        c.execute(REGISTER, (workshop_id, user_id))

    run_serializable(conn, work)
```

The same race then ended with one registration, one `40001`, a retry that read
20 of 20, and `WorkshopFull`. Under read committed, locking the workshop row
(`SELECT … FROM workshops WHERE id = %s FOR UPDATE`) and counting in a later
statement also stopped at 20. Appending `FOR UPDATE` to `SEATS` did not: the
waiting session's count kept its old snapshot, and 21 registered. See
[Locking and deadlocks](locking-and-deadlocks.md).

</details>

## Tradeoffs & when it's wrong

The decision is which level a transaction runs at, and what the code does about
what that level allows.

**The case for read committed, the default.** The level does not ask for retries:
in this session's runs, no read committed transaction failed with `40001` where
the same interleaving did under repeatable read. Most transactions are one
statement, or write without reading first, and meet no anomaly. Where one reads,
decides and writes, the race can be closed locally: an atomic `SET x = x + 1`, a
constraint, a conditional `UPDATE … WHERE version = $1`, or `SELECT … FOR UPDATE`
([Optimistic vs pessimistic concurrency](optimistic-vs-pessimistic-locking.md)).
Each fix is visible in the code, and with locks, contention waits in line rather
than failing.

**The case for serializable.** Each transaction is written as if it ran alone, and
the database fails whichever one breaks that illusion; read committed fixes depend
on someone spotting every race. Write skew over a set of rows, or over rows not yet
inserted (a seat count, "no overlapping bookings"), has no existing row to lock
unless you lock a parent row. The costs: every write path needs the retry owner,
transactions must stay short so retries stay cheap, and some failures are false
positives. On PostgreSQL 18.7, two transactions that read and updated different
desks' rows failed with `40001` when the reads used a sequential scan (a
relation-level predicate lock), failed again with an index whose matching entries
shared a page, and passed only when the rows sat on different pages.

Recommendation, given those cases: stay at read committed and close each
read-decide-write race explicitly while such races are few and easy to find. Move
those transactions, or the whole application, to serializable once invariants
span sets of rows or the races are too many to audit, and build the retry owner
first. Repeatable read is for multi-statement read-only work (below); it does not
stop write skew.

### What would change the answer

- **Does a transaction read rows, decide, and write based on them** (balances, seat
  counts, on-call rules)? Then read committed alone is not enough: lock what was
  read, make the write conditional, or run it at serializable with a retry.
- **Is the invariant about a set of rows or about absence** (at most N seats, no
  overlapping bookings)? Then row locks cannot cover rows not yet inserted: use
  serializable, a constraint (`UNIQUE`, `EXCLUDE`), or lock one parent row.
- **Can the unit of work be retried from the top** (no emails, payments or HTTP
  calls inside)? If not, keep it at read committed with explicit locks, or move
  the side effects out first.
- **Do many transactions contend for the same few rows?** Then serializable turns
  contention into failures and retries; explicit locks make them wait instead.
- **Is the work read-only and multi-statement** (a report, an export)? Then
  repeatable read: one snapshot, and per the docs read-only transactions there
  never fail. `SERIALIZABLE READ ONLY DEFERRABLE` is stricter, and waited for a
  concurrent serializable writer to commit before its first query returned.

## Failure modes & operational cost

- **A check outside the transaction.** The Find the bug: serializable protects only
  reads made inside serializable transactions.
- **No retry owner.** Under repeatable read or serializable, `40001` reaches the
  user as a 500, though it is an expected outcome there.
- **Catching `40001` and carrying on.** Every later statement in that transaction
  failed with `25P02`; only a rollback and a fresh attempt work.
- **Failures on unrelated rows.** The false positives above; indexes narrow them.

Running cost: every retry repeats the transaction's work. Predicate locks live in
shared memory (`max_pred_locks_per_transaction`, 64 here); when it runs short,
PostgreSQL merges them into coarser locks and failures rise, per the docs.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings), with two psycopg 3.3.10 connections stepped in a fixed order:

- No dirty read under read uncommitted; non-repeatable read and phantom under read committed, neither under repeatable read; its snapshot taken at the first statement.
- The lost update (B's `UPDATE` waited for A's `COMMIT`); `40001` under repeatable read for the written-back value and the increment, but when A rolled back instead, B's waiting update succeeded; the increment correct under read committed.
- Write skew under read committed and repeatable read; `40001` under serializable at B's `COMMIT`, or at B's `UPDATE` once A had committed; `25P02` after it.
- False positives (sequential scan, shared index page), none with rows on separate pages; `SIReadLock` in `pg_locks`; the deferrable read-only wait, after which it read the state from before the writer's commit.
- Both retry helpers and `go_off_duty` (`mypy --strict`; node-postgres 8.23.1, TypeScript 7.0.2 `--strict`, Node 24); the Find the bug, its fix, and both `FOR UPDATE` variants under read committed.
- The PostgreSQL 18 docs passages quoted (transaction isolation).

Not checked:

- The history (SQL-92, Berenson et al. 1995, snapshot isolation shipped as serializable, PostgreSQL 9.1 adopting SSI) is from memory; the papers were not read in this session.
- The throughput cost of serializable against read committed under contention.
- Whether read committed can ever raise `40001` in PostgreSQL 18.

Candidate for `practiced`: run a seat-booking service under concurrent load at
read committed and at serializable, and count overbookings and retries.

## Sources

- [PostgreSQL 18 — Transaction isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
- [PostgreSQL 18 — Serialization failure handling](https://www.postgresql.org/docs/18/mvcc-serialization-failure-handling.html)
- [Berenson et al., "A Critique of ANSI SQL Isolation Levels", SIGMOD 1995](https://arxiv.org/abs/cs/0701157)
- [Ports and Grittner, "Serializable Snapshot Isolation in PostgreSQL", VLDB 2012](https://arxiv.org/abs/1208.4179)
- Michael J. Cahill, Uwe Röhm, Alan D. Fekete, "Serializable Isolation for Snapshot Databases", SIGMOD 2008
- [psycopg 3 — Transactions management](https://www.psycopg.org/psycopg3/docs/basic/transactions.html)
- [node-postgres — Transactions](https://node-postgres.com/features/transactions)
