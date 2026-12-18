---
title: "Audit trails, history tables, temporal/bitemporal data"
phase: 02-data
section: modeling-patterns
status: learning
updated: 2026-12-17
---

## What it is

A table normally holds the current state, and an `UPDATE` overwrites it. Keeping
history means keeping the versions it replaced, each with the period it was
current. Two different times can be recorded:

- **Transaction time** ("system time"): when the database held a version. The
  database sets it at the write; nobody edits it. It answers "what did our records
  say at time *t*, and who changed them?"
- **Valid time** ("application time"): when a fact is true in the world, such as a
  price from 1 January. The application sets it, it can lie in the future, and it
  gets corrected. It answers "what was the price on 15 January?" The period is
  part of the key: two prices for one product must not overlap.
- **Bitemporal** data records both: "on 1 December, what did we believe the price
  for 15 January would be?" A correction closes the old row in transaction time
  instead of overwriting it.

A **history table** has the tracked table's columns plus a period, one row per
replaced version, written by a **trigger** or by the **application** in the same
transaction as each change. An **as-of query** reads the version whose period
contains *t*: from the current table if it was current then, else from history.

Neighbours: [Soft deletes](soft-deletes.md) keep a row's last version only.
Security audit logs (who accessed what, tamper resistance, retention) are
[Phase 3 — Audit logging](../../03-security/data-protection-and-operations/audit-logging.md).
An event log as the source of truth is [Phase 6 — Event sourcing](../../06-async-and-distributed/event-sourcing.md);
here, history sits beside a current state that remains the source of truth.

## Why it exists (what came before)

"What was it last March?" meant restoring a backup or reading logs. Finance and
insurance asked it routinely; temporal-database research gave the vocabulary
(Snodgrass's book), and SQL:2011 standardised period tables. This account is from
memory; what PostgreSQL 18.7 supports is shown below.

## Smallest example

PostgreSQL 18.7, one fresh database, run as a superuser that owns the tables; the
service connects as `app`. The trigger runs as its owner (`SECURITY DEFINER`), so
`app` can read history but not write it. Its `search_path` ends with `pg_temp`, as
an unlisted temporary schema is searched first: without it, an `app` login's
`CREATE TEMP TABLE prices_history (…)` took the trigger's next two rows, the real
table none ([`CREATE FUNCTION` — writing `SECURITY DEFINER` functions
safely](https://www.postgresql.org/docs/18/sql-createfunction.html#SQL-CREATEFUNCTION-SECURITY)):

```sql
CREATE ROLE app LOGIN;
CREATE TABLE prices (
  product_id   bigint PRIMARY KEY,
  amount_cents integer NOT NULL,
  changed_by   text NOT NULL,
  sys_from     timestamptz NOT NULL
);
CREATE TABLE prices_history (
  product_id   bigint NOT NULL,
  amount_cents integer NOT NULL,
  changed_by   text NOT NULL,
  sys_period   tstzrange NOT NULL
);
CREATE INDEX prices_history_product_id_idx ON prices_history (product_id);
CREATE FUNCTION prices_versioning() RETURNS trigger
LANGUAGE plpgsql SECURITY DEFINER SET search_path = pg_catalog, public, pg_temp AS $$
DECLARE
  ts timestamptz := clock_timestamp();
BEGIN
  IF TG_OP <> 'INSERT' THEN
    INSERT INTO prices_history VALUES (OLD.product_id, OLD.amount_cents, OLD.changed_by, tstzrange(OLD.sys_from, ts));
  END IF;
  IF TG_OP = 'DELETE' THEN RETURN OLD; END IF;
  NEW.sys_from := ts;
  NEW.changed_by := coalesce(nullif(current_setting('app.user_id', true), ''), session_user);
  RETURN NEW;
END $$;
CREATE TRIGGER prices_versioning BEFORE INSERT OR UPDATE OR DELETE ON prices
  FOR EACH ROW EXECUTE FUNCTION prices_versioning();
GRANT SELECT, INSERT, UPDATE, DELETE ON prices TO app;
GRANT SELECT ON prices_history TO app;
REVOKE EXECUTE ON FUNCTION prices_versioning() FROM PUBLIC;  -- else app can attach it to a temp table of its own and forge rows
```

As `app` (`SET SESSION AUTHORIZATION` stands in for logging in). The service names
the acting user per transaction, as the tenant is set in
[Multi-tenancy](multi-tenancy.md):

```sql
SET SESSION AUTHORIZATION app;
INSERT INTO prices (product_id, amount_cents) VALUES (1, 1000);
BEGIN;
SELECT set_config('app.user_id', 'alice', true);
UPDATE prices SET amount_cents = 1200 WHERE product_id = 1;
COMMIT;
BEGIN;
SELECT set_config('app.user_id', 'bob', true);
UPDATE prices SET amount_cents = 9999 WHERE product_id = 1;
ROLLBACK;
UPDATE prices SET amount_cents = 1100 WHERE product_id = 1;
INSERT INTO prices_history VALUES (1, 1, 'mallory', '[2026-01-01,2026-01-02)');
-- ERROR:  permission denied for table prices_history
SELECT amount_cents, changed_by FROM prices_history ORDER BY lower(sys_period);
-- 1000 app, 1200 alice
SELECT amount_cents, changed_by FROM prices;   -- 1100 app
RESET SESSION AUTHORIZATION;
```

What the runs showed:

- **A rolled-back change leaves no history.** Bob's 9999 is in neither table: the
  trigger's insert is part of his transaction. A record of attempts has to live
  outside it (Phase 3).
- **The acting user is whatever the transaction says.** Without `app.user_id`,
  the row records `app`, the role the whole service logs in as. Inside the
  `SECURITY DEFINER` function, `current_user` was its owner (`postgres`), and
  `session_user` was `app`.
- **`now()` breaks the history under concurrency.** `now()` is the transaction's
  start time. With it instead of `clock_timestamp()`, a transaction that started
  first but updated a price after another had updated it and committed failed with
  `range lower bound must be less than or equal to range upper bound`. Two sessions.
- **`clock_timestamp()` has costs of its own.** Rows in one transaction get
  different times. One transaction updated product 11 (100 to 101), then 50 ms
  later product 12 (200 to 201 to 202); the as-of query for a moment between
  returned 101 and 200, a state no reader saw. The 201 version, never visible,
  sat in history with a period of about 0.2 ms; under `now()` it would be empty.
- **Transaction time is not commit time.** Session 1 updated a price and stayed
  open a second; session 2 read the old price at *t2* in between. After the
  commit, the as-of query for *t2* returned the new price, which nobody read then.

Valid time, with PostgreSQL 18's temporal keys: `WITHOUT OVERLAPS` in a key, and a
`PERIOD` foreign key, which requires the child's period to be covered by its
parents'. On a `bigint` column the key failed (`data type bigint has no default
operator class for access method "gist"`) until `btree_gist` was installed:

```sql
CREATE EXTENSION btree_gist;
CREATE TABLE price_schedule (
  product_id   bigint NOT NULL,
  valid_during daterange NOT NULL,
  amount_cents integer NOT NULL,
  PRIMARY KEY (product_id, valid_during WITHOUT OVERLAPS)
);
CREATE TABLE promotions (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, product_id bigint NOT NULL, valid_during daterange NOT NULL,
  FOREIGN KEY (product_id, PERIOD valid_during) REFERENCES price_schedule (product_id, PERIOD valid_during)
);
INSERT INTO price_schedule VALUES (1, '[2027-01-01,2027-02-01)', 1000), (1, '[2027-02-01,)', 1200);
INSERT INTO price_schedule VALUES (1, '[2027-01-15,2027-01-20)', 900);
-- ERROR:  conflicting key value violates exclusion constraint "price_schedule_pkey"
SELECT amount_cents FROM price_schedule WHERE product_id = 1 AND valid_during @> date '2027-01-15';  -- 1000
INSERT INTO promotions (product_id, valid_during) VALUES (1, '[2027-01-25,2027-02-05)');  -- spans two rows: ok
INSERT INTO price_schedule VALUES (3, '[2027-01-01,2027-01-10)', 500);
INSERT INTO promotions (product_id, valid_during) VALUES (3, '[2027-01-05,2027-01-15)');
-- ERROR:  insert or update on table "promotions" violates foreign key constraint …
DELETE FROM price_schedule WHERE product_id = 1 AND valid_during = '[2027-02-01,)';
-- ERROR:  update or delete on table "price_schedule" violates foreign key constraint …
```

The key refused an empty range. On 18.7, `UPDATE … FOR PORTION OF` (which splits
a row's period) and SQL:2011's `PERIOD FOR` and `WITH SYSTEM VERSIONING` were
syntax errors: splitting periods and transaction time are built by hand.

The service reads history with an as-of query. Python, with psycopg 3:

```python
from datetime import datetime

import psycopg

AS_OF = """
SELECT amount_cents, changed_by FROM prices WHERE product_id = %(id)s AND sys_from <= %(at)s
UNION ALL
SELECT amount_cents, changed_by FROM prices_history WHERE product_id = %(id)s AND sys_period @> %(at)s::timestamptz
"""


def price_as_of(conn: psycopg.Connection, product_id: int, at: datetime) -> tuple[int, str] | None:
    row = conn.execute(AS_OF, {"id": product_id, "at": at}).fetchone()
    return None if row is None else (row[0], row[1])
```

TypeScript, with node-postgres:

```typescript
import pg from "pg";

const AS_OF = `
SELECT amount_cents, changed_by FROM prices WHERE product_id = $1 AND sys_from <= $2
UNION ALL
SELECT amount_cents, changed_by FROM prices_history WHERE product_id = $1 AND sys_period @> $2::timestamptz`;

export async function priceAsOf(pool: pg.Pool, productId: string, at: Date): Promise<[number, string] | null> {
  const { rows } = await pool.query<{ amount_cents: number; changed_by: string }>(AS_OF, [productId, at]);
  return rows.length === 0 ? null : [rows[0].amount_cents, rows[0].changed_by];
}
```

Both returned 1000 by `app` inside the first period, 1200 by `alice` inside the
second, 1100 after, and nothing before the insert. A half-open period (`[from,
to)`) gives each instant exactly one version.

### Find the bug

Shipping rates change rarely, and their service writes history from application
code instead of a trigger, in the same transaction as each change:

```sql
CREATE TABLE shipping_rates (region text PRIMARY KEY, amount_cents integer NOT NULL, changed_by text NOT NULL);
CREATE TABLE shipping_rates_history (
  region text NOT NULL, amount_cents integer NOT NULL, changed_by text NOT NULL,
  replaced_at timestamptz NOT NULL DEFAULT clock_timestamp()
);
```

```typescript
import pg from "pg";

export async function setShippingRate(pool: pg.Pool, region: string, cents: number, userId: string): Promise<void> {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    await client.query(
      `INSERT INTO shipping_rates_history (region, amount_cents, changed_by)
       SELECT region, amount_cents, changed_by FROM shipping_rates WHERE region = $1`,
      [region],
    );
    const { rowCount } = await client.query(
      "UPDATE shipping_rates SET amount_cents = $2, changed_by = $3 WHERE region = $1",
      [region, cents, userId],
    );
    if (rowCount !== 1) throw new Error(`no shipping rate for ${region}`);
    await client.query("COMMIT");
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
}
```

<details><summary>Answer</summary>

The history row is copied before the row is locked. At read committed, the
`INSERT … SELECT` reads the last committed version; if another call has already
updated the rate but not committed, this call copies the version before that one,
then its `UPDATE` waits for the other transaction and overwrites its version. The
other call's version is never written to history, and the older one is written
twice. One request at a time never shows it.

Reproduced with node-postgres 8.23.1 at read committed, from a seed row `('eu',
500, 'seed')` and a `pg.Pool` of `max: 21`: session A ran the same two statements,
setting 700 for `alice`, and stayed open; the function, called with 800 for `bob`,
waited (`transactionid`) at its `UPDATE`. After A committed, history read `500
seed, 500 seed`. With 20 concurrent calls on one region, twelve runs kept between 1
and 10 distinct versions of 20; 20 sequential calls kept 20.

Fix: lock the row before copying it, so the copy sees any earlier change: right
after `BEGIN`, run `SELECT 1 FROM shipping_rates WHERE region = $1 FOR UPDATE`.
Or, on PostgreSQL 18, copy the old version from the `UPDATE` itself, replacing
the `INSERT … SELECT` and the `UPDATE` inside the transaction:

```typescript
    const { rowCount } = await client.query(
      `WITH changed AS (
         UPDATE shipping_rates SET amount_cents = $2, changed_by = $3 WHERE region = $1
         RETURNING old.region, old.amount_cents, old.changed_by
       )
       INSERT INTO shipping_rates_history (region, amount_cents, changed_by) SELECT * FROM changed`,
      [region, cents, userId],
    );
    if (rowCount !== 1) throw new Error(`no shipping rate for ${region}`);
```

Both fixes recorded `500 seed, 700 alice` in the interleaving, and 20 of 20
versions in three concurrent runs each. The trigger has no such gap: `OLD` is the
version the `UPDATE` replaced, and 20 concurrent `UPDATE`s (three runs) left 20.

</details>

## Tradeoffs & when it's wrong

**Trigger-written history, for.** Every write is captured, from any client;
`OLD` is exactly the replaced version; the application role can be denied write
access to history. **Against.** Logic hidden in the database that each migration
must keep in step (a new column goes into both tables and the trigger), an extra
insert per update, and it knows only what the transaction tells it, so user and
reason must be passed in. Its timestamp is a choice between two failures: `now()`
fails updates under concurrency; `clock_timestamp()` tears as-of reads.

**Application-written history, for.** Visible, tested code, free to record intent
("matched a competitor") and to write elsewhere. **Against.** Every write path must
remember it, outside writes are missed, and concurrency needs the exercise's care.

**Valid time and bitemporal, for and against.** Valid time keeps past and future
facts in one table, with keys enforcing the shape on PostgreSQL 18; but every query
and key carries a period, partial changes split rows by hand, and the keys are new.
Bitemporal data alone answers "what did we know then about then" (audits, billing
disputes), at double the periods and query complexity.

Recommendation, given those cases: transaction-time history by trigger for tables
whose past matters (prices, permissions, balances), with the acting user passed
per transaction and `clock_timestamp()`, accepting torn as-of reads over failed
updates. Add valid time only where the domain has effective dates, and bitemporal
data only where corrections must not erase what was believed before.

### What would change the answer

- **Does anything besides the application write the table** (scripts, other
  services, admins)? Then a trigger, which captures those writes too. If one
  service owns every write, application-written history is an option.
- **Do facts have effective dates that differ from when they are entered**
  (scheduled prices, backdated corrections)? Then valid time. If a change takes
  effect when it is saved, transaction time is enough.
- **Must you answer what was known at a past date, after corrections?** Then
  bitemporal; if only the corrected truth matters, valid time alone.
- **Must failed or rolled-back attempts be on record?** Then a log written outside
  the transaction (Phase 3), since no history row survives a rollback. If only
  committed changes matter, a history table is enough.

## Failure modes & operational cost

- **`now()` in a history trigger**: updates fail when an older transaction
  changes a row a newer one already changed.
- **As-of results no reader saw**: transaction time is not commit time, and with
  `clock_timestamp()` one transaction's rows are split across instants, and
  intermediate versions appear. It reads the wall clock, so a backward clock step
  could raise the `now()` error too (not reproduced).
- **Schema drift**: a column added to the table but not to the history table and
  the trigger is not recorded.
- **Unbounded growth**: a row per update; hot rows need retention or partitioning.
- **Deletes**: the last history row shows who made the deleted version, not who
  deleted it (checked), unless the trigger records the deleting user.

Running cost: an insert per update, history storage, a trigger kept in step with
each migration, and periods in every as-of query.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings):

- Every SQL block in order; empty ranges refused; `FOR PORTION OF`, `PERIOD FOR` and `WITH SYSTEM VERSIONING` syntax errors. Logged in as `app`: `current_user` and `session_user` in the trigger; no history from rollbacks; a delete's history row; the temp-table shadowing, and none with `pg_temp` last; with EXECUTE left to PUBLIC, `app` forged a history row through a temp table's trigger, refused once revoked.
- Two sessions: the `now()` range error and its absence with `clock_timestamp()`; the as-of result no reader saw; the torn as-of read and the intermediate version; 20 concurrent `UPDATE`s through the trigger, three runs.
- `price_as_of` with psycopg 3.3.10 (`mypy --strict`, aware and naive `datetime`) and `priceAsOf` with node-postgres 8.23.1 (TypeScript 7.0.2 `--strict`, Node 24); the Find the bug, both fixes inside its transaction, the interleaving and the concurrent runs.

Not checked:

- `WITHOUT OVERLAPS`, `PERIOD` foreign keys and `RETURNING old` are new in PostgreSQL 18, per its release notes; no earlier version was run, and their planner and locking costs were not measured.
- Extensions that implement system versioning, and how they handle the `now()` problem; a backward wall-clock step under `clock_timestamp()`.
- Storage growth and as-of query speed on a large history table.
- The history of temporal databases and SQL:2011 is from memory.

Candidate for `practiced`: trigger-written price history and an as-of endpoint
under concurrent updates, checked against snapshots taken at known times.

## Sources

- [PostgreSQL 18 — `CREATE TABLE` (`WITHOUT OVERLAPS`, `PERIOD`)](https://www.postgresql.org/docs/18/sql-createtable.html)
- [PostgreSQL 18 — Range types](https://www.postgresql.org/docs/18/rangetypes.html)
- [PostgreSQL 18 — Current date/time (`now`, `clock_timestamp`)](https://www.postgresql.org/docs/18/functions-datetime.html#FUNCTIONS-DATETIME-CURRENT)
- [PostgreSQL 18 — PL/pgSQL trigger functions](https://www.postgresql.org/docs/18/plpgsql-trigger.html)
- [PostgreSQL 18 — `btree_gist`](https://www.postgresql.org/docs/18/btree-gist.html)
- [PostgreSQL 18 — Release notes](https://www.postgresql.org/docs/18/release-18.html)
- [Richard T. Snodgrass — Developing Time-Oriented Database Applications in SQL (1999)](https://www2.cs.arizona.edu/~rts/tdbbook.pdf)
- [Martin Fowler — Bitemporal History](https://martinfowler.com/articles/bitemporal-history.html)
