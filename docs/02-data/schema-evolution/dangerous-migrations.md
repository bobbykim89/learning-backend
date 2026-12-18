---
title: "Dangerous migrations: locking DDL, adding NOT NULL, changing types, big backfills"
phase: 02-data
section: schema-evolution
status: learning
updated: 2026-12-17
---

## What it is

A migration is dangerous when it holds a lock that live traffic needs for longer
than that traffic can wait. Lock modes and their conflicts are
[Locking and deadlocks](../transactions-and-concurrency/locking-and-deadlocks.md);
this topic is which DDL takes which lock, and for how long. How long is set by the
work done under the lock:

- **Catalog only.** The change is recorded in the system catalogs and no row is
  touched: adding a nullable column or one with a constant default, dropping or
  renaming a column, widening a `varchar`. Milliseconds at any table size.
- **Scan.** Every row is read to check something: `SET NOT NULL`, adding a
  `CHECK` or a foreign key, building an index. Time grows with the table.
- **Rewrite.** A new copy of the table is written and every index rebuilt; the
  table gets a new `relfilenode`. A type change that alters the stored format does
  this, and so does a column added with a volatile default.

Most `ALTER TABLE` forms take `ACCESS EXCLUSIVE`, which blocks plain reads too,
so a scan or rewrite under it is an outage of the table. Adding a foreign key takes
`SHARE ROW EXCLUSIVE` on both tables (blocks writes, not reads), `CREATE INDEX`
takes `SHARE` (blocks writes), and `VALIDATE CONSTRAINT` takes `SHARE UPDATE
EXCLUSIVE` (blocks neither).

**The queue.** A migration does not have to be slow to cause an outage. Any open
transaction that has touched the table, even with a plain `SELECT`, holds `ACCESS
SHARE` until it ends. An `ALTER TABLE` waits for it, and every later query on the
table waits behind the `ALTER`, because its request conflicts with the waiting
`ACCESS EXCLUSIVE` request. A catalog-only change blocks the table for as long as
the oldest transaction on it stays open.

**`lock_timeout` with retry.** A `lock_timeout` on the migration bounds that
wait: the `ALTER` fails with `55P03` and the queue behind it drains, so the
timeout is the longest stall one attempt can cause. Then retry after a pause, in a
loop in the runner or by running the deploy step again.

**The safer forms** move the scan or the build out from under the heavy lock:

| Change | Plain form | Safer form |
|---|---|---|
| Add an index | `CREATE INDEX`: `SHARE`, writes wait for the build | `CREATE INDEX CONCURRENTLY` |
| Add a unique constraint | `ADD UNIQUE`: `ACCESS EXCLUSIVE` for the build | `CREATE UNIQUE INDEX CONCURRENTLY`, then `ADD CONSTRAINT … UNIQUE USING INDEX` |
| Add a `CHECK` or foreign key | the scan runs under the lock | `ADD … NOT VALID`, commit, then `VALIDATE CONSTRAINT` |
| Add `NOT NULL` | `SET NOT NULL`: a scan under `ACCESS EXCLUSIVE` | `ADD CONSTRAINT … NOT NULL col NOT VALID`, commit, `VALIDATE`; or a validated `CHECK (col IS NOT NULL)`, which lets `SET NOT NULL` skip its scan |
| Change a type that rewrites | `ALTER COLUMN … TYPE` | a new column, filled and switched to ([Zero-downtime schema changes](zero-downtime-migrations.md)) |
| Fill a column for every row | one `UPDATE` | batches ([Backfill strategies](backfill-strategies.md)) |

`NOT VALID` skips only the initial scan. From the moment it is added, a `CHECK`
or `NOT NULL` constraint rejects any write that leaves a row violating it: an
`UPDATE` of an unrelated column on an old violating row failed (`23514`,
`23502`). A foreign key is checked only when the key changes. So fix violating
rows before adding the constraint, or the application's updates to them fail.
`VALIDATE` then scans under `SHARE UPDATE EXCLUSIVE`; reads and writes continue.

`CONCURRENTLY` builds an index without blocking writes, at a price. It waits for
every transaction that is writing to the table, and for every transaction holding a
snapshot, whatever table it reads. It cannot run inside a transaction block
(`25001`). If it fails, it leaves an invalid index behind that must be dropped.

**Big backfills.** Changes that reshape existing data need an `UPDATE` of every row. As one
statement it locks every row until it commits, so a write to any of them waits for
the whole statement, and it is a
[long transaction](../transactions-and-concurrency/long-transactions.md). Batching
it is [Backfill strategies](backfill-strategies.md).

## Why it exists (what came before)

PostgreSQL's DDL is transactional: every query sees either the old definition of
a table or the new one, never a mix, and the heavy lock is how it guarantees that.
On a small table the cost is invisible, which is why tutorials and generated
migrations use the plain forms. The safer forms arrived release by release as
tables grew while staying online: concurrent index builds, `NOT VALID`
constraints, constant defaults kept in the catalog instead of written to every
row, and `NOT NULL` constraints added `NOT VALID`. The release history is
in Open questions; what is stated here was checked on 18.7.

## Smallest example

PostgreSQL 18.7, default settings. `orders` holds 5,000,000 rows (364 MB of heap,
472 MB with its primary key) and `customers` 10,000. While each numbered statement
ran, one session read and one updated a random order by primary key every 5 ms; for
the foreign key, a third updated a random customer. Each statement ran in its own
transaction, and its locks were read from `pg_locks` before `COMMIT`.

```sql
CREATE TABLE customers (id bigint PRIMARY KEY, name text NOT NULL);
INSERT INTO customers SELECT g, 'customer ' || g FROM generate_series(1, 10000) g;
CREATE TABLE orders (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id bigint,
  amount      int NOT NULL,
  note        varchar(40),
  created_at  timestamptz NOT NULL DEFAULT now()
);
INSERT INTO orders (customer_id, amount, note)
SELECT 1 + g % 10000, g % 1000, 'order ' || g FROM generate_series(1, 5000000) g;
VACUUM ANALYZE orders;
VACUUM ANALYZE customers;

ALTER TABLE orders ADD COLUMN coupon text;                                                    -- 1
ALTER TABLE orders ADD COLUMN priority int NOT NULL DEFAULT 0;                                -- 2
ALTER TABLE orders ADD COLUMN token uuid NOT NULL DEFAULT gen_random_uuid();                  -- 3
ALTER TABLE orders ALTER COLUMN amount TYPE bigint;                                           -- 4
ALTER TABLE orders ALTER COLUMN note TYPE varchar(80);                                        -- 5
ALTER TABLE orders ALTER COLUMN customer_id SET NOT NULL;                                     -- 6
ALTER TABLE orders ALTER COLUMN customer_id DROP NOT NULL;                                    -- undo 6
ALTER TABLE orders ADD CONSTRAINT orders_customer_id_not_null NOT NULL customer_id NOT VALID; -- 7
ALTER TABLE orders VALIDATE CONSTRAINT orders_customer_id_not_null;                           -- 8
ALTER TABLE orders ADD CONSTRAINT orders_note_not_null CHECK (note IS NOT NULL) NOT VALID;    -- 9
ALTER TABLE orders VALIDATE CONSTRAINT orders_note_not_null;                                  -- 10
ALTER TABLE orders ALTER COLUMN note SET NOT NULL;                                            -- 11
ALTER TABLE orders DROP CONSTRAINT orders_note_not_null;
ALTER TABLE orders ADD CONSTRAINT orders_customer_fk
  FOREIGN KEY (customer_id) REFERENCES customers;                                             -- 12
ALTER TABLE orders DROP CONSTRAINT orders_customer_fk;                                        -- undo 12
ALTER TABLE orders ADD CONSTRAINT orders_customer_fk
  FOREIGN KEY (customer_id) REFERENCES customers NOT VALID;                                   -- 13
ALTER TABLE orders VALIDATE CONSTRAINT orders_customer_fk;                                    -- 14
UPDATE orders SET coupon = 'none' WHERE coupon IS NULL;                                       -- 15
CREATE INDEX orders_created_at_idx ON orders (created_at);                                    -- 16
CREATE INDEX CONCURRENTLY orders_amount_idx ON orders (amount);                               -- 17
ALTER TABLE orders ADD CONSTRAINT orders_note_key UNIQUE (note);                              -- 18
ALTER TABLE orders DROP CONSTRAINT orders_note_key;                                           -- undo 18
CREATE UNIQUE INDEX CONCURRENTLY orders_note_key ON orders (note);                            -- 19
ALTER TABLE orders ADD CONSTRAINT orders_note_key UNIQUE USING INDEX orders_note_key;         -- 20
ALTER TABLE orders RENAME COLUMN coupon TO coupon_code;                                       -- 21
ALTER TABLE orders DROP COLUMN coupon_code;                                                   -- 22
```

"None" below means no read or write took longer than 4 ms.

| # | Lock taken on `orders` | Time | Longest wait: reads / writes | Rewrite |
|---|---|---|---|---|
| 1, 2 | `ACCESS EXCLUSIVE` | 0.002 s | none | no |
| 3 | `ACCESS EXCLUSIVE` | 8.0 s | 8.0 s / 8.0 s | yes |
| 4 | `ACCESS EXCLUSIVE` | 3.6 s | 3.6 s / 3.6 s | yes |
| 5 | `ACCESS EXCLUSIVE` | 0.001 s | none | no |
| 6 | `ACCESS EXCLUSIVE` | 0.77 s | 0.78 s / 0.78 s | no |
| 7, 9, 11 | `ACCESS EXCLUSIVE` | 0.001 s | none | no |
| 8 | `SHARE UPDATE EXCLUSIVE` | 0.38 s | none | no |
| 10 | `SHARE UPDATE EXCLUSIVE` | 0.22 s | none | no |
| 12 | `SHARE ROW EXCLUSIVE`, on `customers` too | 0.44 s | none / 0.44 s on both tables | no |
| 13 | `SHARE ROW EXCLUSIVE`, on `customers` too | 0.001 s | none | no |
| 14 | `SHARE UPDATE EXCLUSIVE`; `ROW SHARE` on `customers` | 0.47 s | none | no |
| 15 | `ROW EXCLUSIVE`, and a row lock on every row | 15.4 s | none / 14.7 s | no |
| 16 | `SHARE` | 1.4 s | none / 1.4 s | no |
| 17 | `SHARE UPDATE EXCLUSIVE` | 2.1 s | none | no |
| 18 | `ACCESS EXCLUSIVE` | 6.6 s | 6.6 s / 6.6 s | no |
| 19 | `SHARE UPDATE EXCLUSIVE` | 6.0 s | none | no |
| 20, 21, 22 | `ACCESS EXCLUSIVE` | 0.001 s | none | no |

With `client_min_messages = debug1`, statement 6 reported `verifying table
"orders"`; statement 11 reported instead that "existing constraints on column
"orders.note" are sufficient to prove that it does not contain nulls". During 4,
the reading session also broke: its driver had prepared the `SELECT`, and the
changed column type made it fail with `0A000` (see
[Zero-downtime schema changes](zero-downtime-migrations.md)). Statement 15 took no
heavy table lock, yet a write to one row waited 14.7 s: that is the row lock.
`DROP COLUMN` gave no space back: in a separate run the heap kept its size.

The queue, in a fresh copy of the same table. Session A leaves a transaction open
for 3.5 s; B is the migration; C is the reading session (random ids; one shown):

```sql
BEGIN;                                                       -- A
SELECT count(*) FROM orders WHERE id = 1;                    -- A, then idle
ALTER TABLE orders ADD COLUMN gift_note text;                -- B: waits, ungranted AccessExclusiveLock
SELECT amount FROM orders WHERE id = 42;                     -- C: waits; pg_blocking_pids names B, not A
COMMIT;                                                      -- A, at 3.5 s; B, then C, complete
```

Readers and writers waited 3.5 s for a statement that takes 2 ms. With `SET
lock_timeout = '1s'` in B, the `ALTER` failed with `55P03` after 1.0 s, and
nothing waited longer than that. A runner that sets the timeout and retries,
in Python (psycopg 3):

```python
import time
from typing import LiteralString

import psycopg
from psycopg import errors


def run_ddl(conn: psycopg.Connection, ddl: LiteralString, attempts: int = 10) -> None:
    for attempt in range(1, attempts + 1):
        try:
            with conn.transaction():
                conn.execute("SET LOCAL lock_timeout = '1s'")
                conn.execute(ddl)
            return
        except errors.LockNotAvailable:
            if attempt == attempts:
                raise
            time.sleep(attempt)
```

The same in TypeScript (node-postgres):

```typescript
import pg from "pg";

export async function runDdl(client: pg.Client, ddl: string, attempts = 10): Promise<void> {
  for (let attempt = 1; ; attempt++) {
    try {
      await client.query("BEGIN");
      await client.query("SET LOCAL lock_timeout = '1s'");
      await client.query(ddl);
      await client.query("COMMIT");
      return;
    } catch (err) {
      await client.query("ROLLBACK");
      if ((err as { code?: string }).code !== "55P03" || attempt === attempts) throw err;
      await new Promise((resolve) => setTimeout(resolve, attempt * 1000));
    }
  }
}
```

Each ran B's `ALTER` against the same 3.5 s holder: attempts at 0 s and 2 s timed
out, the third, at 5 s, succeeded. Readers waited at most 1.0 s at a time.

### Find the bug

A Drizzle Kit migration for the same 5,000,000-row `orders` table, applied at
deploy time by `drizzle-kit migrate`. It uses the PostgreSQL 18 form from the
table above:

```sql
SET lock_timeout = '1s';--> statement-breakpoint
ALTER TABLE "orders" ADD CONSTRAINT "orders_customer_id_not_null" NOT NULL "customer_id" NOT VALID;--> statement-breakpoint
ALTER TABLE "orders" VALIDATE CONSTRAINT "orders_customer_id_not_null";
```

<details><summary>Answer</summary>

The two steps run in one transaction, so the second gains nothing. Drizzle Kit
0.31.11 applies all pending migrations inside a single transaction (the server
log showed one `begin` and one `commit` around them). The `ACCESS EXCLUSIVE` lock
taken by the `ADD CONSTRAINT` is held until that `commit`, which means `VALIDATE`
scans the whole table while every read and write waits.

Reproduced under the same load: reads and writes each waited 0.23 s, the length
of the scan. Two migration files applied by one `migrate` run did the same.

Fix: ship the validation in a later deploy, so each step runs in its own `migrate`
run and therefore its own transaction. Each file is created with `drizzle-kit
generate --custom`, which adds it to `meta/_journal.json` (a file missing from the
journal is never applied). Deploy 1 ships `0000_customer_id_not_null.sql`:

```sql
SET lock_timeout = '1s';--> statement-breakpoint
ALTER TABLE "orders" ADD CONSTRAINT "orders_customer_id_not_null" NOT NULL "customer_id" NOT VALID;
```

Deploy 2 ships `0001_validate.sql`:

```sql
SET lock_timeout = '1s';--> statement-breakpoint
ALTER TABLE "orders" VALIDATE CONSTRAINT "orders_customer_id_not_null";
```

Deploy 1 made nothing wait. Deploy 2 took only `SHARE UPDATE EXCLUSIVE`, and no
read or write waited; afterwards `customer_id` was `NOT NULL`. How other tools
wrap migrations in transactions is [Migration tooling](migration-tooling.md).

</details>

## Tradeoffs & when it's wrong

**The case for the plain form.** One statement, atomic, easy to review, and what
the tools generate. On a small or new table, or in a maintenance window, its lock
harms no one. The safer forms are several steps and not atomic: between `NOT
VALID` and `VALIDATE` old rows are unproven, a failed `CONCURRENTLY` leaves an
invalid index, a batched backfill leaves a column half-filled for hours. Each step
needs its own transaction, which fights tools that wrap a whole run in one, and
each is another place to stop half-way.

**The case for the safer forms.** The plain form's lock time grows with the table:
the 8 s outage above was one `ADD COLUMN` with a volatile default on 5,000,000 rows. Migrations run during
deploys, often at busy hours, and one that takes the table down takes every
request that touches it down too.

**The case for `lock_timeout`, and its cost.** Without one, the queue turns any
long transaction into an outage of unbounded length. With one, a busy table can
make every attempt fail, and each attempt still stalls traffic for up to the
timeout.

Recommendation, given those cases: on any table that serves traffic, run every
migration with a `lock_timeout` and a retry, and use the safer form for anything
that scans or rewrites. Keep the plain forms for tables created in the same
release, and for small tables whose scan you have measured.

### What would change the answer

- **How long can the table's readers wait?** If a stall of the scan's length is
  acceptable, the plain form is simpler; if not, the safer form, and a
  `lock_timeout` below what they can bear.
- **Is the table new, or empty, in this release?** Then the plain forms: there is
  no traffic to block, and the atomic version is easier to reason about.
- **Does your tool run a whole migration run in one transaction?** Then two-step
  forms must be split across deploys or run outside that transaction. If each
  statement commits on its own, one migration can hold both steps.
- **Are there long transactions on the table** (reports, sessions idle in a
  transaction)? Then find and end them before migrating, or every retry times out;
  with none, the timeout-and-retry succeeds within a few attempts.
- **Is downtime scheduled anyway?** Then the plain forms inside the window:
  atomic and fewer steps; outside one, the safer forms.

## Failure modes & operational cost

- **The queue outage.** Catalog-only DDL plus one idle transaction blocks the
  table. `pg_blocking_pids` on the waiting queries names the migration; the root
  is the oldest transaction on the table.
- **An unexpected rewrite.** A volatile default, or a type change that alters the
  stored format, rewrites under `ACCESS EXCLUSIVE`. Compare `relfilenode` on a copy.
- **An invalid index.** A unique `CREATE INDEX CONCURRENTLY` over duplicate values
  failed with `23505` and left the index behind with `indisvalid = false`. Find
  these with `SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid`,
  drop them, and build again.
- **`CONCURRENTLY` inside a tool's transaction.** It fails with `25001`; with
  Drizzle Kit 0.31.11's CLI the process exited with status 1 and printed no error.
- **Retries that never succeed.** On a table with constant long transactions,
  `lock_timeout` fails every time; the deploy needs a limit and an alert, not an
  endless loop.
- **Old code against the new schema.** Renames, drops and type changes break the
  application; see [Zero-downtime schema changes](zero-downtime-migrations.md).

Running cost: one statement becomes several steps, often across deploys, and
someone watches `pg_stat_activity` and the error rate while they run.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings), with load sessions in psycopg 3.3.10:

- Every statement in the first block, in order, on 5,000,000 rows, with locks from `pg_locks`, durations, the longest read and write waits, and `relfilenode` before and after, as tabled; the debug messages of 6 and 11.
- Before `VALIDATE`, on old violating rows: an `UPDATE` of another column failed under `NOT NULL … NOT VALID` (`23502`) and `CHECK … NOT VALID` (`23514`), succeeded under a `NOT VALID` foreign key, which failed only when the key changed to a missing parent; new nulls failed with `23502`. After `VALIDATE`, `customer_id` showed as not null. The `0A000` on the reading session. A rewrite gave the primary-key index a new `relfilenode`; `DROP COLUMN` left the heap at 444 MB.
- The queue block and both runners (psycopg 3.3.10 with `mypy --strict`; node-postgres 8.23.1 with TypeScript 7.0.2 `--strict`, Node 24), with a 3.5 s holder.
- On 2,000,000 rows: `CREATE INDEX CONCURRENTLY` waited (`wait_event` `virtualxid`) for a repeatable-read transaction that had read only `customers`, and for an open transaction that had updated a row of `orders`; it did not wait for a read committed transaction idle after a `SELECT`, or for one that had written to `customers`. The invalid index after `23505`; `25001` inside a transaction block.
- The Find the bug and its fix, with Drizzle Kit 0.31.11, drizzle-orm 0.45.4 and node-postgres 8.23.1, under load on 5,000,000 rows; the one-transaction run from `log_statement = all`; the fix re-run on 100,000 rows with both files made by `generate --custom` (a hand-added file absent from the journal was not applied).

Not checked:

- Which release introduced each safer form. The PostgreSQL 18 release notes list `NOT VALID` for `NOT NULL` constraints as new; the releases of constant-default `ADD COLUMN` without a rewrite and of `SET NOT NULL` skipping its scan are from memory. Nothing here was run on a version before 18.
- Peak disk use and WAL volume of a rewrite, and the replica lag it causes.
- Other volatile defaults (`clock_timestamp()`), other type changes (`timestamp` to `timestamptz`, `text` to `varchar(n)`), `ADD PRIMARY KEY USING INDEX`, `REINDEX CONCURRENTLY`, and partitioned tables.
- How a `statement_timeout` on the migration role interacts with a long `VALIDATE` or concurrent build.

Candidate for `practiced`: run a migration suite against a production-sized copy
under a load script, record each step's lock and longest stall, then rewrite the
worst offenders in their safer form and measure again.

## Sources

- [PostgreSQL 18 — `ALTER TABLE`](https://www.postgresql.org/docs/18/sql-altertable.html)
- [PostgreSQL 18 — Explicit locking (table-level lock modes)](https://www.postgresql.org/docs/18/explicit-locking.html)
- [PostgreSQL 18 — `CREATE INDEX` (building indexes concurrently)](https://www.postgresql.org/docs/18/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY)
- [PostgreSQL 18 — Client connection defaults (`lock_timeout`)](https://www.postgresql.org/docs/18/runtime-config-client.html)
- [PostgreSQL 18 — `pg_locks`](https://www.postgresql.org/docs/18/view-pg-locks.html)
- [PostgreSQL 18 — Release notes](https://www.postgresql.org/docs/18/release-18.html)
- [Drizzle — Migrations](https://orm.drizzle.team/docs/migrations)
