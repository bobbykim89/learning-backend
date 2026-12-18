---
title: "Backfill strategies: batched, resumable, throttled"
phase: 02-data
section: schema-evolution
status: learning
updated: 2026-12-17
---

## What it is

A backfill writes a value into the existing rows of a live table: filling a new
column, copying one column into another, repairing data. It is the "migrate" step
of [expand → migrate → contract](zero-downtime-migrations.md): the new column
exists, every new write sets it, and the backfill brings the old rows level.

One `UPDATE` of every row is the problem on a live table. Every row it touches
stays locked until it commits, so a write to any of them waits for the whole
statement. It is a [long transaction](../transactions-and-concurrency/long-transactions.md),
it leaves a dead tuple for every row at once
([MVCC and `VACUUM`](../transactions-and-concurrency/mvcc-and-vacuum.md)), and a
failure near the end rolls all of it back. A backfill strategy replaces it with a
loop of short transactions:

- **Batched by key range.** Each transaction updates the rows whose ids fall in
  `(lo, hi]`, found through the primary key index, and commits. A write to a row
  waits for at most one batch.
- **Resumable.** Progress is recorded in each batch's own transaction, so after a
  crash the job restarts at the first batch that did not commit. Each batch is
  idempotent: it computes the value from the row and skips rows that already hold
  it, so a rerun changes nothing.
- **Throttled.** It pauses between batches for the load, and waits while a
  replica is too far behind. In the runs below, pausing did not control bloat:
  only a `VACUUM` inside the loop let later batches reuse the space freed.

**Rows the application writes meanwhile.** The job fixes its upper bound when it
starts and leaves every later write to others, so before it starts, every write,
by any running version or by a sync trigger, must set the new column, on insert
and on update.

**Where it runs.** As a job of its own, started after the deploy that writes the
new column, or right after the expand when a sync trigger keeps it written, and
finished before the contract ([Running migrations in CI/CD](migrations-in-cicd.md)).
Not as a loop in a migration file: Alembic (outside `autocommit_block()`) and
Drizzle Kit run a migration run in one transaction
([Migration tooling](migration-tooling.md)), so no batch would commit until the end.

## Why it exists (what came before)

On small tables, or in a maintenance window, one `UPDATE` is fine. Chunked copying
throttled on replica lag also appears in MySQL's online schema-change tools
(`pt-online-schema-change`, `gh-ost`). Where these techniques first came from, I
don't know.

## Smallest example

PostgreSQL 18.7, default settings, with one streaming replica on the same machine.
`customers` has 1,000,000 rows (65 MB of heap; sizes and lag here are binary, as
`pg_size_pretty` prints them, so MB means MiB). The backfill fills `phone_digits`,
the digits of each phone number. The progress table holds one row per job.

```sql
CREATE TABLE customers (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  phone        text NOT NULL,
  phone_digits text,
  created_at   timestamptz NOT NULL DEFAULT now()
);
INSERT INTO customers (phone)
SELECT '+1 (555) ' || lpad((g % 10000000)::text, 7, '0') FROM generate_series(1, 1000000) g;
VACUUM ANALYZE customers;

CREATE TABLE backfill_progress (
  job     text PRIMARY KEY,
  last_id bigint NOT NULL,
  max_id  bigint NOT NULL
);
INSERT INTO backfill_progress SELECT 'phone_digits', 0, max(id) FROM customers;

-- One batch is one transaction; the runners below repeat it until last_id = max_id.
BEGIN;
SELECT last_id, max_id FROM backfill_progress WHERE job = 'phone_digits' FOR UPDATE;  -- 0 | 1000000
UPDATE customers SET phone_digits = regexp_replace(phone, '[^0-9]', '', 'g')
WHERE id > 0 AND id <= 10000
  AND phone_digits IS DISTINCT FROM regexp_replace(phone, '[^0-9]', '', 'g');        -- UPDATE 10000
UPDATE backfill_progress SET last_id = 10000 WHERE job = 'phone_digits';
COMMIT;
```

The `FOR UPDATE` on the progress row makes a second runner, started by mistake,
wait for the first one's batch and then take the next: a Python and a TypeScript
runner started together updated each row once, in 100 batches between them.

The runner in Python (psycopg 3). It opens its connection in autocommit mode, so
nothing stays open between batches:

```python
import time

import psycopg

BATCH_SIZE = 10_000
MAX_LAG_BYTES = 64 * 1024 * 1024
BATCH = """
    UPDATE customers SET phone_digits = regexp_replace(phone, '[^0-9]', '', 'g')
    WHERE id > %s AND id <= %s
      AND phone_digits IS DISTINCT FROM regexp_replace(phone, '[^0-9]', '', 'g')
"""
LAG = """
    SELECT coalesce(max(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)), 0)
    FROM pg_stat_replication
"""


def replica_lag(conn: psycopg.Connection) -> int:
    row = conn.execute(LAG).fetchone()
    return int(row[0]) if row else 0


def backfill(dsn: str, pause: float = 0.05) -> None:
    with psycopg.connect(dsn, autocommit=True) as conn:
        while True:
            with conn.transaction():
                row = conn.execute(
                    "SELECT last_id, max_id FROM backfill_progress WHERE job = 'phone_digits' FOR UPDATE"
                ).fetchone()
                assert row is not None
                last_id, max_id = row
                if last_id >= max_id:
                    return
                hi = min(last_id + BATCH_SIZE, max_id)
                conn.execute(BATCH, (last_id, hi))
                conn.execute("UPDATE backfill_progress SET last_id = %s WHERE job = 'phone_digits'", (hi,))
            time.sleep(pause)
            while replica_lag(conn) > MAX_LAG_BYTES:
                time.sleep(1)
```

The same in TypeScript (node-postgres). If a batch fails, closing the connection
rolls its transaction back:

```typescript
import pg from "pg";

const BATCH_SIZE = 10_000;
const MAX_LAG_BYTES = 64 * 1024 * 1024;
const BATCH = `
  UPDATE customers SET phone_digits = regexp_replace(phone, '[^0-9]', '', 'g')
  WHERE id > $1 AND id <= $2
    AND phone_digits IS DISTINCT FROM regexp_replace(phone, '[^0-9]', '', 'g')`;
const LAG = `
  SELECT coalesce(max(pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn)), 0) AS lag
  FROM pg_stat_replication`;

const sleep = (ms: number) => new Promise((resolve) => setTimeout(resolve, ms));

export async function backfill(connectionString: string, pauseMs = 50): Promise<void> {
  const client = new pg.Client({ connectionString });
  await client.connect();
  try {
    for (;;) {
      await client.query("BEGIN");
      const { rows } = await client.query<{ last_id: string; max_id: string }>(
        "SELECT last_id, max_id FROM backfill_progress WHERE job = 'phone_digits' FOR UPDATE",
      );
      const lastId = Number(rows[0].last_id);
      const maxId = Number(rows[0].max_id);
      if (lastId >= maxId) {
        await client.query("COMMIT");
        return;
      }
      const hi = Math.min(lastId + BATCH_SIZE, maxId);
      await client.query(BATCH, [lastId, hi]);
      await client.query("UPDATE backfill_progress SET last_id = $1 WHERE job = 'phone_digits'", [hi]);
      await client.query("COMMIT");
      await sleep(pauseMs);
      while (Number((await client.query<{ lag: string }>(LAG)).rows[0].lag) > MAX_LAG_BYTES) await sleep(1000);
    }
  } finally {
    await client.end();
  }
}
```

Each variant below ran on a fresh copy of the table. During each one, one session
updated a random customer every 5 ms (setting `phone_digits` too, as the new
release does), and another read one:

| Variant | Total time | Longest write | Table after | Peak replica lag |
|---|---|---|---|---|
| One `UPDATE` of every row | 4.6 s | 4.2 s | 138 MB | 14.6 MB (0.21 s) |
| Python runner, `pause=0` | 6.7 s | 0.06 s | 111–138 MB | 1.5 MB |
| Python runner, `pause=0.05` | 11.8 s | 0.04 s | 138 MB | 1.5 MB |
| The same SQL loop, without the lag check, plus `VACUUM customers` after every tenth batch | 12.4 s | 0.02 s | 80 MB | 0.4 MB |

The single statement blocked writes for almost its whole length; batching cut that
to one batch, for a longer total. The single statement and the SQL loop wrote about
the same WAL (250 to 318 MB across runs): batching spreads it out. With or without
a pause, a loop without `VACUUM` mostly ended at 138 MB, like the single
statement; autovacuum did not run in the runs where its count was recorded. Only
the `VACUUM` in the loop kept the table at 80 MB, and with a repeatable-read
transaction open elsewhere even that removed nothing (138 MB).

Other checks on the same table:

- **Batches without a key range** (`… WHERE id IN (SELECT id FROM customers WHERE
  phone_digits IS NULL LIMIT 10000)`) read the whole table every batch (two
  sequential scans): 0.12 s a batch, 12.3 s in all, without load.
- **Throttling.** With replay paused (`pg_wal_replay_pause()`), each runner stopped
  at 220,000 rows and 65 MiB of lag, and went on when replay resumed.
- **Resuming.** Killed with `SIGKILL` after 2 s, each runner left every row up to
  `last_id` done and none above it; restarted, it finished correctly.
- **A concurrent write in a batch's range.** A batch waited for a row's uncommitted
  update (`transactionid`), then computed `phone_digits` from the new number.

### Find the bug

A later change adds `phone_e164`, whose rule (country codes, trunk prefixes) lives
in the application's `to_e164`, so this batch computes values in Python. Every
running instance already writes `phone_e164` whenever it writes `phone`. A copy of
the runner above, for the job `phone_e164`, calls `fill_e164(conn, last_id, hi,
to_e164)` inside its batch transaction, in place of `conn.execute(BATCH, …)`.

```python
from collections.abc import Callable

import psycopg


def fill_e164(conn: psycopg.Connection, lo: int, hi: int, to_e164: Callable[[str], str]) -> None:
    rows = conn.execute(
        "SELECT id, phone, phone_e164 FROM customers WHERE id > %s AND id <= %s", (lo, hi)
    ).fetchall()
    changes = [(new, id_) for id_, phone, old in rows if (new := to_e164(phone)) != old]
    with conn.cursor() as cur:
        cur.executemany("UPDATE customers SET phone_e164 = %s WHERE id = %s", changes)
```

<details><summary>Answer</summary>

The batch overwrites writes the application made after its `SELECT`, which takes
no row locks. If a request changes a customer's `phone` and `phone_e164` in between
and commits, the `UPDATE … WHERE id = %s` finds the new row version and writes the
value computed from the old number over it. Nothing reports it.

Reproduced on PostgreSQL 18.7 with psycopg 3.3.10. Run stepwise, with the
application's update of customer 5 committed after the batch's `SELECT`, customer
5 kept the new `phone` and the old `phone_e164`. On 1,000,000 rows, with two
sessions changing random customers' phone numbers every 5 ms, 22 rows ended wrong.

Fix: write only if the source column still holds the value the batch read. A row
the application changed meanwhile is skipped, since the application wrote both
columns itself:

```python
    changes = [(new, id_, phone) for id_, phone, old in rows if (new := to_e164(phone)) != old]
    with conn.cursor() as cur:
        cur.executemany("UPDATE customers SET phone_e164 = %s WHERE id = %s AND phone = %s", changes)
```

With it, both runs ended with 0 wrong rows. Adding `FOR UPDATE` to the `SELECT`
instead also gave 0, but holds the batch's row locks while `to_e164` runs: the
longest application write took 0.10 to 0.13 s over two runs, against 0.08 s with
the guard. The guard is optimistic, `FOR UPDATE` pessimistic
([Optimistic vs pessimistic locking](../transactions-and-concurrency/optimistic-vs-pessimistic-locking.md)).

</details>

## Tradeoffs & when it's wrong

**The case for one `UPDATE`.** It is the fastest way through (4.6 s against 6.7 s
above) and atomic: no half-filled column, no job to watch, no progress table. On a
table nothing writes to during the change (new in this release, small, or in a
maintenance window), its locks harm no one.

**The case for batches.** A write waits for one batch, not for the whole table. A
failure loses one batch, and a restart resumes. A `VACUUM` between batches lets
later ones reuse the space, and a throttle holds the job back when replicas fall
behind. The cost: a
progress table, a job to deploy and watch, more total time, and a column
half-filled for as long as the job runs.

**In SQL, or in the application.** A batch written as one `UPDATE` computes the
value from the row version it locks, so the database handles concurrent writes.
Computing in the application allows any logic, but every write needs a guard or a
lock (the Find the bug), and each batch's rows travel to the application and back.

**Throttle hard, or finish soon.** Pauses and lag checks protect the load and the
replicas, but every pause stretches the time the column is half-filled. That
delays the contract and every release waiting on it.

Recommendation, given those cases: on any table that takes writes during the
change, backfill with a key-range batch loop that records its progress in the same
transaction, computes in SQL where it can, pauses between batches, and runs
`VACUUM` every few batches. Size a batch
so that it takes well under the longest wait a write may have. Throttle on
replication lag when replicas serve reads. Use one `UPDATE` for tables nothing
writes to.

### What would change the answer

- **Does anything write to the table while the backfill runs?** If not (a new
  table, a maintenance window), one `UPDATE`. If it does, batches, sized so one
  batch takes less than a write can wait.
- **Do replicas serve reads, or does anything consume the WAL** (change data
  capture, logical replication)? Then throttle on their lag. With no replicas,
  pause for load only, and run `VACUUM` in the loop for bloat.
- **Can the new value be computed in SQL?** Then compute it in the batch's
  `UPDATE`. If it needs application code, guard each write against the source
  having changed, or lock the batch's rows.
- **Does every write set the new column**, from every running version or a sync
  trigger? If not, wait: the rows written meanwhile stay wrong. Once they do, a
  bound fixed at the start is enough.
- **Is there a deadline** (a contract or a release waiting)? Then larger batches
  and shorter pauses, watching lag. Without one, throttle conservatively.

## Failure modes & operational cost

- **Lost updates from values computed outside the database.** The Find the bug.
  The wrong rows look valid, so only a comparison against the source finds them.
- **A backfill started too early.** On the 1,000,000-row table, during the Python
  runner, one session played old code: every 5 ms one `UPDATE` of a random row's
  `phone` and one `INSERT`, neither setting `phone_digits`. 1,067 rows ended stale
  and 2,191 new rows null.
- **A throttle that never engages.** A role without `pg_monitor` saw `replay_lsn`
  as null in `pg_stat_replication`, so the lag query returned 0 and the backfill
  would not have waited; granted `pg_monitor`, the same role saw the lag. With the
  replica stopped, the view had no rows, and the query returned 0 as well. Check
  that the job's role can see lag, and alert when no replica is connected.
- **Vacuum held back.** An open transaction that holds the xmin horizon, in any
  table of the database, stops vacuum from reclaiming the backfill's dead tuples,
  so the table doubles anyway; which transactions hold it is
  [Long transactions](../transactions-and-concurrency/long-transactions.md).
- **Row-level security.** On a 30-row table under `FORCE ROW LEVEL SECURITY`,
  both runners, logged in as the table owner with no tenant set, advanced
  `last_id` to `max_id`, updated no rows and reported no error; a check as the
  same role found no wrong rows ([Multi-tenancy](../modeling-patterns/multi-tenancy.md)).
  Run the job as a `BYPASSRLS` role, or per tenant.

Running cost: a job to run and watch for minutes or days, a progress table, a table
up to twice its size, and a final check that every row is right.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch primary and streaming replica on one machine, default settings), with psycopg 3.3.10 (`mypy --strict`) and node-postgres 8.23.1 (TypeScript 7.0.2 `--strict`, Node 24):

- The SQL block, in order; both runners under the load described (0 wrong rows); every check listed after the table; old code during the run.
- Each row of the table, on fresh copies of 1,000,000 rows: peak lag sampled every 50 ms from `pg_stat_replication`, WAL from `pg_current_wal_lsn()`, `autovacuum_count` from `pg_stat_user_tables` (0 where recorded); the `VACUUM` row from the SQL loop without the lag check, also with a repeatable-read transaction open.
- `replay_lsn` null for a role without `pg_monitor`, visible with it; no rows with the replica stopped.
- The Find the bug, stepwise and under load, its fix, and the `FOR UPDATE` alternative. On another cluster, without a replica, 30 rows under `FORCE`, as the owner: the Python runner (`BATCH_SIZE` set to 10), the TypeScript one, and a psql batch (`UPDATE 0`); all 30 rows still null; seeding the progress row as the owner failed (`max_id` null); a `BYPASSRLS` role filled all 30.

Not checked:

- Replication lag over a network, on a slower or busier replica, or with logical replication consumers. On one machine the replica stayed within 15 MB even for the single statement.
- Two runs without vacuum in the loop ended at 111 and 120 MB instead of 138 MB; the cause (autovacuum during the run) was not confirmed. Whether pauses give autovacuum time to keep up on a job of hours was not checked; in these runs of about 12 s it did not.
- Scaling beyond 1,000,000 rows; batch sizes other than 10,000; partitioned tables; keys that are not dense integers (UUIDs need ranges over the key's order).
- The online schema-change tools named above were not run; what they do is from memory.

Candidate for `practiced`: backfill a copy of a production table with a replica
and a load script; record the longest write, lag and size, with and without `VACUUM`.

## Sources

- [PostgreSQL 18 — `UPDATE`](https://www.postgresql.org/docs/18/sql-update.html)
- [PostgreSQL 18 — Transaction isolation (read committed)](https://www.postgresql.org/docs/18/transaction-iso.html)
- [PostgreSQL 18 — Routine vacuuming](https://www.postgresql.org/docs/18/routine-vacuuming.html)
- [PostgreSQL 18 — The cumulative statistics system (`pg_stat_replication`)](https://www.postgresql.org/docs/18/monitoring-stats.html)
- [PostgreSQL 18 — System administration functions (`pg_wal_lsn_diff`, `pg_wal_replay_pause`)](https://www.postgresql.org/docs/18/functions-admin.html)
- [PostgreSQL 18 — Predefined roles (`pg_monitor`, `pg_read_all_stats`)](https://www.postgresql.org/docs/18/predefined-roles.html)
