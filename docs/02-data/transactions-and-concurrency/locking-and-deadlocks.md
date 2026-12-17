---
title: "Locking: row vs table, SELECT FOR UPDATE, lock ordering, deadlock detection"
phase: 02-data
section: transactions-and-concurrency
status: learning
updated: 2026-12-17
---

## What it is

PostgreSQL uses locks to keep writers apart. Readers do not need them: a plain
`SELECT` reads a snapshot and takes no row lock ([MVCC and `VACUUM`](mvcc-and-vacuum.md)).
Every lock a statement takes is held until its transaction ends, or until a
rollback to a savepoint taken before it; none is released at the end of the
statement.

**Row locks** come in four modes. Each writing statement takes one, and
`SELECT … FOR <mode>` takes one explicitly:

| Mode | Taken by | Waits for a holder of |
|---|---|---|
| `FOR KEY SHARE` | a foreign-key check on the referenced row (inserting a child) | `FOR UPDATE` |
| `FOR SHARE` | `SELECT … FOR SHARE` | `FOR NO KEY UPDATE`, `FOR UPDATE` |
| `FOR NO KEY UPDATE` | an `UPDATE` that changes no key column | `FOR SHARE`, `FOR NO KEY UPDATE`, `FOR UPDATE` |
| `FOR UPDATE` | `DELETE`, an `UPDATE` of a key column, `SELECT … FOR UPDATE` | every mode |

The split exists for foreign keys. Updating an account's balance does not stop
anyone inserting a transfer that references it; deleting the account, or locking
it `FOR UPDATE`, does. A row lock is recorded in the row itself (its `xmax`), not
in memory, so there is no limit on how many rows one transaction locks. A waiter
therefore waits for the holder's *transaction* to end: `pg_stat_activity` shows
`wait_event = transactionid`.

**What read committed does after a wait.** When an `UPDATE`, `DELETE` or `SELECT
… FOR UPDATE` meets a row that an open transaction has changed, it waits. If that
transaction commits, the statement re-evaluates its `WHERE` against the new version
of *that row* and proceeds or skips it. It does not run again. Rows that did not
match in the statement's original snapshot are never reconsidered, and every
other table and subquery in the statement is still read from the original
snapshot. The docs: an updating command "can see the effects of concurrent
updating commands on the same rows it is trying to update, but it does not see
effects of those commands on other rows in the database." So appending `FOR
UPDATE` to a query that counts other rows does not make the count current; the
seat-count case is in [Isolation levels](isolation-levels.md). Under repeatable
read and serializable there is no re-check: the statement fails with `40001`.

**Table locks.** Every statement also takes a table-level lock. `SELECT` takes
`ACCESS SHARE`, which conflicts only with `ACCESS EXCLUSIVE`. `INSERT`, `UPDATE`
and `DELETE` take `ROW EXCLUSIVE`, so writers never block each other at table
level, only through row locks. `CREATE INDEX` takes `SHARE`, which blocks writes
but not reads. Most `ALTER TABLE`, `DROP`, `TRUNCATE` and `VACUUM FULL` take
`ACCESS EXCLUSIVE`, which blocks everything, plain reads included. Lock requests
queue, so a waiting `ALTER TABLE` makes every later `SELECT` on the table wait
too. Which DDL takes which lock is
[Dangerous migrations](../schema-evolution/dangerous-migrations.md).

**Deadlock.** Two transactions each hold a lock the other wants. Neither can
proceed, so PostgreSQL checks for a cycle once a lock wait has lasted
`deadlock_timeout` (1 s by default) and aborts one of the transactions with SQLSTATE
`40P01`, "deadlock detected". The other proceeds. The docs warn that which one is
aborted is "difficult to predict". The prevention is to acquire locks in the same
order everywhere, usually by primary key; the backstop is to retry the aborted
transaction, as for a serialization failure
([Isolation levels](isolation-levels.md)).

**Not waiting.** `FOR UPDATE NOWAIT` fails at once with `55P03` if the row is
locked. `FOR UPDATE SKIP LOCKED` leaves locked rows out of the result, which is how
a table becomes a work queue; those are
[Phase 6 — Task queues in practice](../../06-async-and-distributed/task-queue-libraries.md).
`SET lock_timeout` makes any lock wait fail with `55P03` after a limit.

**Diagnosing a wait.** `pg_blocking_pids(pid)` names the sessions a waiting session
is stuck behind; `pg_locks` lists every lock, with `granted = false` for waits.
Advisory locks lock an application-chosen number instead of a row; locking across
processes is [Phase 6 — Distributed locks](../../06-async-and-distributed/distributed-locks.md).

## Why it exists (what came before)

Lock-based databases took a shared lock for every read and an exclusive lock for
every write, held to the end of the transaction (two-phase locking), so readers and
writers blocked each other. Gray and colleagues worked out lock granularity in the
1970s: whole tables cheaply or rows precisely, with intention modes so both levels
coexist; PostgreSQL's table modes follow that scheme. MVCC removed the read locks,
so row locks exist only for writers and for readers who ask. Detecting deadlocks
after a timeout, rather than on every wait, bets that most waits are short: a
cycle check is expensive, and a wait that ends within `deadlock_timeout` never pays
for one.

## Smallest example

PostgreSQL 18.7. Sessions A, B and C run these steps in this order; B and C are in
autocommit mode:

```sql
CREATE TABLE accounts (id bigint PRIMARY KEY, owner text NOT NULL, balance_cents bigint NOT NULL);
CREATE TABLE transfers (account_id bigint NOT NULL REFERENCES accounts, cents bigint NOT NULL);
INSERT INTO accounts VALUES (1, 'ana', 5000), (2, 'ben', 5000);

BEGIN;                                                                 -- A
UPDATE accounts SET balance_cents = balance_cents - 100 WHERE id = 1;  -- A
SELECT balance_cents FROM accounts WHERE id = 1;                       -- B: 5000, no wait
INSERT INTO transfers (account_id, cents) VALUES (1, -100);            -- B: no wait
SELECT id FROM accounts WHERE id = 1 FOR UPDATE NOWAIT;                -- B: 55P03 could not obtain lock on row
SELECT id FROM accounts WHERE id = 1 FOR UPDATE;                       -- B: waits
SELECT pid, pg_blocking_pids(pid), wait_event
FROM pg_stat_activity WHERE wait_event_type = 'Lock';                  -- C: B's pid | {A's pid} | transactionid
COMMIT;                                                                -- A; B's SELECT returns 1
```

The insert did not wait because `UPDATE` of a non-key column takes `FOR NO KEY
UPDATE`. With A holding `SELECT … FOR UPDATE` on account 1 instead, the same
insert waited until A committed.

The re-check rule, with the example from the docs:

```sql
CREATE TABLE counters (id int PRIMARY KEY, hits int NOT NULL);
INSERT INTO counters VALUES (1, 9), (2, 10);

BEGIN;                                                  -- A
UPDATE counters SET hits = hits + 1;                    -- A
DELETE FROM counters WHERE hits = 10;                   -- B: waits
COMMIT;                                                 -- A; B: DELETE 0
SELECT id, hits FROM counters ORDER BY id;              -- B: (1, 10), (2, 11)
```

B's snapshot matched only row 2. After the wait, row 2 held 11 and was skipped.
Row 1 now holds 10, but B never looked at it again. Under repeatable read, B's
`DELETE` failed with `40001` instead.

A deadlock:

```sql
BEGIN;                                                                 -- A
BEGIN;                                                                 -- B
UPDATE accounts SET balance_cents = balance_cents - 100 WHERE id = 1;  -- A
UPDATE accounts SET balance_cents = balance_cents - 100 WHERE id = 2;  -- B
UPDATE accounts SET balance_cents = balance_cents + 100 WHERE id = 2;  -- A: waits
UPDATE accounts SET balance_cents = balance_cents + 100 WHERE id = 1;  -- B: 40P01 deadlock detected, after 1.0 s
COMMIT;                                                                -- A: its UPDATE had completed
COMMIT;                                                                -- B: ROLLBACK
```

Each waiting session runs the check once, `deadlock_timeout` after it began
waiting. Here A had waited 1.5 s, past its own check, before B began to wait, so
B's check found the cycle and B was aborted. In a run where B began waiting 0.3 s
after A, A's check came first and A was aborted. The server log names both
processes and both statements.

Skipping instead of waiting:

```sql
CREATE TABLE jobs (id int PRIMARY KEY, status text NOT NULL);
INSERT INTO jobs SELECT g, 'queued' FROM generate_series(1, 3) g;

BEGIN;                                                                           -- A
SELECT id FROM jobs WHERE status = 'queued' ORDER BY id LIMIT 1 FOR UPDATE;      -- A: 1
BEGIN;                                                                           -- B
SELECT id FROM jobs WHERE status = 'queued' ORDER BY id LIMIT 1
FOR UPDATE SKIP LOCKED;                                                          -- B: 2
SET lock_timeout = '500ms';                                                      -- C
SELECT id FROM jobs WHERE id = 1 FOR UPDATE;                                     -- C: 55P03 canceling statement due to lock timeout
COMMIT;                                                                          -- A
COMMIT;                                                                          -- B
```

### Find the bug

A shop's checkout decrements stock for each line of the cart and records the
order, all in one transaction. The schema:

```sql
CREATE TABLE products (id bigint PRIMARY KEY, stock int NOT NULL);
CREATE TABLE orders (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, customer_id bigint NOT NULL);
CREATE TABLE order_lines (order_id bigint NOT NULL REFERENCES orders,
  product_id bigint NOT NULL REFERENCES products, quantity int NOT NULL);
INSERT INTO products VALUES (1, 100), (2, 100);
```

```typescript
import pg from "pg";

export type CartLine = { productId: number; quantity: number };
export class OutOfStock extends Error {}

export async function checkout(pool: pg.Pool, customerId: number, lines: CartLine[]): Promise<number> {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    const order = await client.query<{ id: string }>("INSERT INTO orders (customer_id) VALUES ($1) RETURNING id", [customerId]);
    const orderId = Number(order.rows[0].id);
    for (const line of lines) {
      const res = await client.query(
        "UPDATE products SET stock = stock - $1 WHERE id = $2 AND stock >= $1",
        [line.quantity, line.productId],
      );
      if (res.rowCount !== 1) throw new OutOfStock(`product ${line.productId}`);
      await client.query("INSERT INTO order_lines (order_id, product_id, quantity) VALUES ($1, $2, $3)", [
        orderId, line.productId, line.quantity,
      ]);
    }
    await client.query("COMMIT");
    return orderId;
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
}
```

<details><summary>Answer</summary>

Rows are locked in the order the customer filled the cart. Each `UPDATE` holds its
product's row lock until `COMMIT`, so two checkouts with the same products in
opposite orders each hold a row the other needs. PostgreSQL aborts one with
`40P01`, and that customer gets an error with stock to spare.

Reproduced with node-postgres 8.23.1 on PostgreSQL 18.7: two concurrent
checkouts, carts `[1, 2]` and `[2, 1]`, each held after its first `UPDATE` until
both had made it. One failed with `40P01` after about a second; the other
committed. Stock ended at 99 and 99, and only one order existed.

Fix: lock in one global order. Sort the lines by product id before the loop:

```typescript
    for (const line of [...lines].sort((a, b) => a.productId - b.productId)) {
```

With it, the same race made the second checkout wait for the first, and both
committed: stock 98 and 98, two orders. A retry on `40P01` is still worth having
for deadlocks nobody foresaw, but it costs the detection delay plus a second run.
The Python version (psycopg 3), fixed, with a `CartLine` dataclass of
`product_id` and `quantity`:

```python
def checkout(conn: psycopg.Connection, customer_id: int, lines: list[CartLine]) -> int:
    with conn.transaction():
        row = conn.execute("INSERT INTO orders (customer_id) VALUES (%s) RETURNING id", (customer_id,)).fetchone()
        assert row is not None
        order_id: int = row[0]
        for line in sorted(lines, key=lambda line: line.product_id):
            cur = conn.execute(
                "UPDATE products SET stock = stock - %s WHERE id = %s AND stock >= %s",
                (line.quantity, line.product_id, line.quantity),
            )
            if cur.rowcount != 1:
                raise OutOfStock(f"product {line.product_id}")
            conn.execute(
                "INSERT INTO order_lines (order_id, product_id, quantity) VALUES (%s, %s, %s)",
                (order_id, line.product_id, line.quantity),
            )
    return order_id
```

</details>

## Tradeoffs & when it's wrong

Whether to lock explicitly at all, or detect conflicts with a version column, is
[Optimistic vs pessimistic concurrency control](optimistic-vs-pessimistic-locking.md).
Once a transaction does lock, the decisions are how long it may wait and how
deadlocks are handled.

**The case for waiting.** A plain lock wait is the simplest correct behaviour:
transactions queue in order, each sees the previous one's result, and no
application code handles a busy row. Under light contention the waits are
milliseconds.

**The case for failing fast.** A wait has no upper bound by default
(`lock_timeout` is 0). One stuck holder makes every request for that row hang, each
on a pooled connection. `NOWAIT` or a `lock_timeout` turns that into an error the
caller can report or retry, at the cost of errors under ordinary contention too.
`SKIP LOCKED` is right only where any unlocked row will do, as for queue workers.

**Ordering versus retrying deadlocks.** Locking in a fixed order prevents the
deadlocks you thought of, at no runtime cost, but every code path that touches the
same rows must follow it, and foreign-key checks and triggers take locks the code
does not show. Retrying on `40P01` covers every deadlock, including unforeseen
ones, but each one costs `deadlock_timeout` of waiting, a rollback and a second
run, and retrying is only safe if the transaction has no outside effects.

Recommendation, given those cases: let ordinary writes wait, set a `lock_timeout`
on transactions that serve interactive requests, lock rows in primary-key order,
and keep a `40P01` retry as the backstop. Take the weakest row lock that does the
job.

### What would change the answer

- **Does the transaction only change non-key columns of the row it locks?** Then
  lock it `FOR NO KEY UPDATE`, not `FOR UPDATE`: inserts of child rows that
  reference it proceed instead of waiting.
- **Is any unlocked row as good as the locked one** (queue workers taking the next
  job)? Then `SKIP LOCKED`. If this particular row must be handled now, wait, or
  fail with `NOWAIT` and tell the caller.
- **Does a request have a latency budget?** Then set `lock_timeout` (with `SET
  LOCAL`, per transaction) below it, so a stuck holder produces `55P03` rather than
  a hung request.
- **Do several code paths lock overlapping sets of rows?** Then choose one order,
  usually ascending primary key, and lock the whole set up front (`… WHERE id =
  ANY($1) ORDER BY id FOR UPDATE`); retry `40P01` for the cases it misses.
- **Does the rule depend on rows that do not exist yet** (a count, "no overlap")?
  Then row locks cannot cover it: lock a parent row and count in a later statement,
  or use a constraint or serializable ([Isolation levels](isolation-levels.md)).

## Failure modes & operational cost

- **A pile-up behind one holder.** A slow or idle transaction holding a hot row
  makes every writer of that row wait, each on its own pooled connection; see
  [Long transactions](long-transactions.md).
- **Deadlocks that appear only under load.** Opposite lock orders pass every test
  that runs one request at a time. Watch the `deadlocks` counter in
  `pg_stat_database` and the "deadlock detected" lines in the server log.
- **The DDL queue.** Readers stuck behind a waiting migration show the migration in
  `pg_blocking_pids`, not the open transaction it waits for.
- **`SKIP LOCKED` hiding work.** A row locked by a stuck worker is invisible to the
  others until that worker's transaction ends.

Running cost: a row lock writes the row (its `xmax`), so locking rows dirties their
pages and generates WAL even for `SELECT … FOR UPDATE`. A lock wait costs a
connection and a backend for its duration; a deadlock costs at least
`deadlock_timeout` before anyone learns of it.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings), with psycopg 3.3.10 sessions stepped in a fixed order:

- Every SQL block above, in order, with the outputs shown; the deadlock also with B waiting 0.3 s after A, when A was aborted.
- The row-lock conflict table: all 16 pairs of explicit modes; non-key `UPDATE` vs `FOR KEY SHARE` (no wait), key `UPDATE` and `DELETE` vs `FOR KEY SHARE` (wait); a child insert waited behind `FOR UPDATE`, not behind `FOR NO KEY UPDATE`.
- Table locks: writers of different rows did not wait; an open `CREATE INDEX` let a `SELECT` through and made an `INSERT` wait; a `SELECT` queued behind a waiting `ALTER TABLE`, and `pg_blocking_pids` named the `ALTER`.
- A waiter showed `wait_event = transactionid` and an ungranted `ShareLock` on the holder's xid, which was the row's `xmax`, and the lock itself wrote WAL; `… WHERE id = ANY('{2,1}') ORDER BY id FOR UPDATE` locked row 1 before waiting on row 2; defaults `deadlock_timeout` 1 s, `lock_timeout` 0.
- `ROLLBACK TO SAVEPOINT` released a row lock taken after the savepoint (a waiting `UPDATE` completed) and kept one taken before it until `COMMIT`.
- The Find the bug, its fix (node-postgres 8.23.1, TypeScript 7.0.2 `--strict`, Node 24) and the Python version (psycopg 3.3.10, `mypy --strict`), both raced as described.

Not checked:

- Which transaction the detector aborts beyond the two timings run here (0.3 s and 1.5 s between the two waits).
- Advisory lock behaviour was not exercised.
- The history (two-phase locking, Gray's granularity work) is from memory.

Candidate for `practiced`: run concurrent checkouts with random cart orders, count
`40P01`, then sort the lines and count again.

## Sources

- [PostgreSQL 18 — Explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html)
- [PostgreSQL 18 — Transaction isolation (read committed re-check)](https://www.postgresql.org/docs/18/transaction-iso.html)
- [PostgreSQL 18 — SELECT: the locking clause](https://www.postgresql.org/docs/18/sql-select.html#SQL-FOR-UPDATE-SHARE)
- [PostgreSQL 18 — Lock management settings (`deadlock_timeout`)](https://www.postgresql.org/docs/18/runtime-config-locks.html)
- [PostgreSQL 18 — `pg_locks`](https://www.postgresql.org/docs/18/view-pg-locks.html)
- [PostgreSQL 18 — System information functions (`pg_blocking_pids`)](https://www.postgresql.org/docs/18/functions-info.html)
- Jim Gray, Raymond Lorie, Gianfranco Putzolu, Irving Traiger, "Granularity of Locks and Degrees of Consistency in a Shared Data Base", 1976
