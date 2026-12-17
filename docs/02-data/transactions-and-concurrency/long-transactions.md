---
title: Long transactions and why they're a production hazard
phase: 02-data
section: transactions-and-concurrency
status: learning
updated: 2026-12-17
---

## What it is

A long transaction is one that stays open much longer than its work needs: a slow
statement, a batch job that commits once at the end, or, most often, a session
**idle in transaction**, which began a transaction, ran something, and is now
waiting on the application. Whatever the cause, the database pays for it in three
ways while it stays open.

**It holds its locks.** Every row it updated stays locked, so every writer of
those rows waits. Every table it touched, even with a plain `SELECT`, stays locked
in `ACCESS SHARE` mode. That blocks nothing in normal operation, and then a
migration arrives: `ALTER TABLE` queues for `ACCESS EXCLUSIVE` behind the open
transaction, and every later query on the table queues behind the `ALTER`. One
forgotten read-only transaction becomes an outage of that table. The lock modes
are [Locking and deadlocks](locking-and-deadlocks.md); running DDL safely is
[Dangerous migrations](../schema-evolution/dangerous-migrations.md).

**It can hold back cleanup.** Vacuum cannot remove row versions that died after
the oldest transaction some session still needs (the xmin horizon, explained in
[MVCC and `VACUUM`](mvcc-and-vacuum.md)). Not every open transaction holds it. In
PostgreSQL 18, a session holds the horizon when it:

- has written anything, which gives it a transaction id (`backend_xid` in
  `pg_stat_activity`);
- holds a snapshot (`backend_xmin`): any statement while it runs, and a repeatable
  read or serializable transaction from its first statement until it ends.

A read committed session idle after nothing but a `SELECT` has neither, so it
holds back no cleanup, though it still holds its table locks. While any session
does hold the horizon, dead tuples pile up in every table of the database, and
tables and indexes grow.

**It holds a connection.** A pooled connection inside a transaction cannot serve
anyone else ([Connection pooling](../performance/connection-pooling.md)).

**Database-side timeouts** bound each of these:

| Setting | What it bounds | When it fires, the client gets |
|---|---|---|
| `statement_timeout` | one statement's run time | `57014`; the statement is cancelled, and an enclosing transaction is aborted |
| `lock_timeout` | one wait for a lock | `55P03`; the statement is cancelled, and an enclosing transaction is aborted |
| `idle_in_transaction_session_timeout` | time idle inside a transaction | `25P03` at its next statement; the session was terminated and its transaction rolled back |
| `transaction_timeout` | a whole transaction, single statements included | `25P04`; the session is terminated |

All four default to 0, meaning no limit. They can be set per role or database
(`ALTER ROLE … SET`), per connection, or per transaction (`SET LOCAL`). Deadlines
for a request across services, of which these are the database's share, are
[Phase 7 — Timeouts everywhere](../../07-reliability-and-operations/timeouts-and-deadlines.md).

## Why it exists (what came before)

Interactive terminals made long transactions natural: an operator opened one,
looked at records, thought, and committed. Lock-based databases made the cost
visible at once, as other users blocked. Under MVCC, readers no longer block
writers, so a long transaction mostly costs nothing anyone notices, until a
migration queues behind it or the tables have grown for days because vacuum could
not clean them.

The common modern cause is a driver or framework that begins transactions
implicitly. The Python database API specification (PEP 249) requires auto-commit
to be off initially, so its drivers open a transaction at the first statement and
keep it open until the program commits or rolls back, and pools keep connections
alive for hours. `idle_in_transaction_session_timeout` bounds this from the
database side.

## Smallest example

PostgreSQL 18.7. A read-only transaction left open, and the migration that arrives
afterwards. Sessions A to D, in this order:

```sql
CREATE TABLE jobs (id bigint PRIMARY KEY, status text NOT NULL, payload text NOT NULL);
INSERT INTO jobs SELECT g, 'done', 'job ' || g FROM generate_series(1, 1000) g;

BEGIN;                                                       -- A
SELECT count(*) FROM jobs WHERE status = 'queued';           -- A: 0, then idle
ALTER TABLE jobs ADD COLUMN attempts int NOT NULL DEFAULT 0; -- B: waits
SELECT count(*) FROM jobs;                                   -- C: waits
SELECT pid, state, pg_blocking_pids(pid) AS blocked_by, now() - xact_start AS xact_age,
       backend_xid, backend_xmin, left(query, 40) AS last_query
FROM pg_stat_activity
WHERE datname = current_database() AND xact_start IS NOT NULL AND pid <> pg_backend_pid()
ORDER BY xact_start;                                         -- D
COMMIT;                                                      -- A; B, then C, complete
```

D's query is the one to keep. It listed A as `idle in transaction`, blocked by
nobody, with no `backend_xid` and no `backend_xmin`, last query its `SELECT`; B
blocked by A; and C blocked by B, not by A. Read from the top: the oldest
transaction is the root. Ending A ends the outage.

Which open transactions hold back vacuum, seen in the same columns. Sessions A, B
and C each leave a transaction open:

```sql
BEGIN;                                                       -- A
SELECT count(*) FROM jobs;                                   -- A
BEGIN;                                                       -- B
UPDATE jobs SET status = 'queued' WHERE id = 1;              -- B
BEGIN ISOLATION LEVEL REPEATABLE READ;                       -- C
SELECT count(*) FROM jobs;                                   -- C
SELECT pid, state, backend_xid, backend_xmin
FROM pg_stat_activity
WHERE datname = current_database() AND xact_start IS NOT NULL AND pid <> pg_backend_pid()
ORDER BY xact_start;                                         -- D
COMMIT;                                                      -- A
COMMIT;                                                      -- B
COMMIT;                                                      -- C
```

A showed neither column, B a `backend_xid`, C a `backend_xmin`. With A alone open,
vacuum of an unrelated table removed every dead tuple. With B or C open, it removed
none: "dead but not yet removable".

Ending a session from outside: `pg_terminate_backend(pid)` ends it, rolling back
its transaction; its client got `57P01` at the next statement.
`pg_cancel_backend(pid)` cancels only a running statement, and did nothing to a
session idle in transaction.

Bounding sessions from the application. node-postgres sets the timeouts when each
connection opens:

```typescript
import pg from "pg";

export const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  statement_timeout: 5_000,
  lock_timeout: 2_000,
  idle_in_transaction_session_timeout: 10_000,
});
```

psycopg passes them as server options through libpq:

```python
import os

from psycopg_pool import ConnectionPool

pool = ConnectionPool(
    os.environ["DATABASE_URL"],
    kwargs={"options": "-c statement_timeout=5s -c lock_timeout=2s -c idle_in_transaction_session_timeout=10s"},
)
```

Or once, for every connection of a role:

```sql
CREATE ROLE app LOGIN;
ALTER ROLE app SET idle_in_transaction_session_timeout = '60s';
ALTER ROLE app SET statement_timeout = '30s';
```

### Find the bug

A worker process drains the `jobs` table. It is the only consumer, so it takes no
row locks. `handle` does the work for one job.

```python
import time
from collections.abc import Callable

import psycopg


def run_worker(dsn: str, handle: Callable[[str], None]) -> None:
    conn = psycopg.connect(dsn)
    while True:
        job = conn.execute(
            "SELECT id, payload FROM jobs WHERE status = 'queued' ORDER BY id LIMIT 1"
        ).fetchone()
        if job is None:
            time.sleep(5)
            continue
        job_id, payload = job
        handle(payload)
        conn.execute("UPDATE jobs SET status = 'done' WHERE id = %s", (job_id,))
        conn.commit()
```

<details><summary>Answer</summary>

When the queue is empty, the worker never ends its transaction. A psycopg
connection opened without `autocommit` begins a transaction at the first statement,
and only `commit()` or `rollback()` ends it. The empty-queue path sleeps and polls
again inside the same transaction, so between jobs the worker sits `idle in
transaction` indefinitely, holding `ACCESS SHARE` on `jobs`. The next migration
that alters `jobs` queues behind it, and every query on `jobs` queues behind the
migration. Under read committed, with only `SELECT`s run, it holds back no vacuum,
which is why nothing else gave it away.

Reproduced on PostgreSQL 18.7 with psycopg 3.3.10, the sleep shortened to 0.5 s
and the queue empty. `pg_stat_activity` showed the worker `idle in transaction`
with `xact_start` fixed at its first poll. `ALTER TABLE jobs ADD COLUMN …` from
another session waited until the worker was stopped, and a `SELECT` on `jobs`
waited behind the `ALTER`.

Fix: open the connection in autocommit mode, so each statement is its own
transaction and nothing stays open between polls or while `handle` runs:

```python
    conn = psycopg.connect(dsn, autocommit=True)
```

and drop the `conn.commit()`, which does nothing in that mode. With it, the
worker showed as `idle`, not in a transaction, and the same `ALTER TABLE` and
`SELECT` completed at once. Both versions processed queued jobs the same way. Where a job's statements must be
atomic, wrap just those in `with conn.transaction():`. An
`idle_in_transaction_session_timeout` would have bounded the damage, by
terminating the worker's session with `25P03`.

</details>

## Tradeoffs & when it's wrong

**The case for long transactions.** Some work wants one: a report that must see one
consistent state, a data migration that must apply entirely or not at all, an
export that reads many tables. Splitting them costs real things: consistency
across the pieces, a resumable job design, and code to handle a half-finished
state.

**The case against.** The costs fall on everyone else: blocked writers, DDL queues,
dead tuples in every table, a pool slot gone. And the transaction itself gets
worse with age: under repeatable read or serializable, the longer a transaction
that writes runs, the more likely it fails with `40001` and must redo all its work.

**The case for strict timeouts, and against.** A low
`idle_in_transaction_session_timeout` and `statement_timeout` turn a forgotten
transaction or a runaway query into an error within seconds, before it harms
anyone else. But they apply to everything under that role: the nightly report and
the one-off backfill hit the same limit as web requests, and must be given their
own role or `SET` their own values. A timeout that kills a session also surprises
the application, whose pool must notice and replace the dead connection.

Recommendation, given those cases: keep transactions as short as the unit of work
that must be atomic. Give the application role an
`idle_in_transaction_session_timeout` and a `statement_timeout` sized to its
slowest legitimate request, give batch and reporting work separate roles with
their own limits, and run migrations with a `lock_timeout`.

### What would change the answer

- **Does the job only read, and need one consistent view?** Then a repeatable-read
  transaction is right, but it holds the horizon throughout: keep it short enough
  that the bloat does not matter, or move it off the primary
  ([Phase 10 — Read replicas](../../10-scaling/read-replicas.md)).
- **Is it a bulk write over many rows?** Then commit in batches of a bounded size
  and make the job resumable, rather than one transaction that locks everything it
  touched until the end.
- **Do some sessions legitimately run for minutes** (reports, backfills)? Then give
  them their own role with their own timeouts instead of raising the
  application's.
- **Does anything run DDL against busy tables** (deploys, migrations)? Then every
  idle-in-transaction session is a potential outage: set
  `idle_in_transaction_session_timeout` on the application role, and a
  `lock_timeout` on the migration.
- **Does the driver begin transactions implicitly** (psycopg without `autocommit`,
  most DB-API drivers)? Then every code path, reads included, must commit or roll
  back, or the connection must be in autocommit mode.

## Failure modes & operational cost

- **The migration outage.** One idle read-only transaction, one `ALTER TABLE`, and
  every query on the table waits. `pg_blocking_pids` on the waiting queries points
  at the migration; the root is the oldest transaction in `pg_stat_activity`.
- **Silent bloat.** A session idle after a write, or a long repeatable-read
  transaction, keeps vacuum from cleaning any table, for as long as it stays open.
- **Timeouts seen as crashes.** `25P03` and `25P04` terminate the session; code and
  pools that do not expect a dead connection report confusing errors on the next
  use.
- **Terminating the wrong thing.** `pg_terminate_backend` on a long batch job rolls
  back all of its work.
- **Lock pile-ups behind a slow request.** A transaction that waits on something
  outside the database holds its row locks the whole time
  ([Transaction scope](transaction-scope.md)).

Running cost: someone has to watch for long transactions. Alert on the age of the
oldest transaction (`now() - xact_start`) and on sessions `idle in transaction`
longer than a few seconds, and keep the finder query at hand.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings), with psycopg 3.3.10 sessions stepped in a fixed order:

- Every SQL block above, in order, with the outputs described; the `ALTER` and the `SELECT` behind it waited until A committed.
- Horizon: no `backend_xid`/`backend_xmin` and nothing held for a read committed session idle after a `SELECT`; held by one idle after an `UPDATE` (`backend_xid`), by an open repeatable-read or serializable transaction and by a running read committed statement (`backend_xmin`); checked with `VACUUM (VERBOSE)` on an unrelated table.
- Timeouts: `57014` then `25P02` inside a transaction; `55P03` (reviewer's Run 2: under `SET LOCAL lock_timeout = '300ms'` against a held row update, the next statement got `current transaction is aborted` and `COMMIT` reported `ROLLBACK`); `25P03` at the next statement, with the update rolled back; `25P04` for an explicit transaction and for a single autocommit statement; all four defaults 0; settings applied per role and through libpq `options`.
- `pg_terminate_backend` (`57P01` at the client's next statement); `pg_cancel_backend` left an idle-in-transaction session as it was.
- The pool configs: node-postgres 8.23.1 (TypeScript 7.0.2 `--strict`) and psycopg_pool 3.3.4 (`mypy --strict`); `SHOW` on a pooled connection returned the configured values.
- The Find the bug and its fix, as described.

Not checked:

- The PostgreSQL version that added `transaction_timeout`; it exists in 18.7.
- Other horizon holders: replication slots, orphaned prepared transactions, and standbys with `hot_standby_feedback`; not reproduced.
- What a long read-only transaction costs on a replica (replication conflicts, `hot_standby_feedback`); see Phase 10.
- The history of interactive and implicit transactions is from memory.

Candidate for `practiced`: leave a worker idle in a transaction, run a migration
against its table under load, measure the outage, then repeat with
`idle_in_transaction_session_timeout` and a migration `lock_timeout`.

## Sources

- [PostgreSQL 18 — Client connection defaults (`statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout`, `transaction_timeout`)](https://www.postgresql.org/docs/18/runtime-config-client.html)
- [PostgreSQL 18 — The cumulative statistics system (`pg_stat_activity`)](https://www.postgresql.org/docs/18/monitoring-stats.html)
- [PostgreSQL 18 — Server signaling functions (`pg_terminate_backend`, `pg_cancel_backend`)](https://www.postgresql.org/docs/18/functions-admin.html)
- [PostgreSQL 18 — Routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html)
- [PostgreSQL 18 — Explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html)
- [PostgreSQL 18 — Appendix A: error codes](https://www.postgresql.org/docs/18/errcodes-appendix.html)
- [PEP 249 — Python Database API Specification v2.0](https://peps.python.org/pep-0249/)
- [psycopg 3 — Transactions management](https://www.psycopg.org/psycopg3/docs/basic/transactions.html)
- [node-postgres — Client config](https://node-postgres.com/apis/client)
