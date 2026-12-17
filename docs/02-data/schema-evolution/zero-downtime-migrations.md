---
title: "Zero-downtime schema changes: expand → migrate → contract"
phase: 02-data
section: schema-evolution
status: learning
updated: 2026-12-17
---

## What it is

A zero-downtime schema change is one that no running version of the application
notices. The difficulty is that more than one version runs at once. A rolling
deploy replaces instances one by one, blue/green keeps both fleets up until the
switch, and a canary runs old and new side by side for hours
([Phase 8 — Deployment strategies](../../08-infrastructure-and-delivery/deployment-strategies.md)).
A rollback brings old code back against whatever the schema has become. So every
state the schema passes through must work with every version of the code that can
be running against it.

**Expand → migrate → contract** is the sequence that guarantees it:

1. **Expand.** Make additive changes the running code does not notice: a new
   nullable column, a new table, an index built concurrently, a trigger that keeps
   old and new shapes in step. Loosen any constraint the next version will not
   satisfy, such as `NOT NULL` on a column it will stop writing.
2. **Migrate.** Move code and data across, one deploy at a time: code that writes
   both shapes, a backfill of existing rows
   ([Backfill strategies](backfill-strategies.md)), then code that reads the new
   shape.
3. **Contract.** Once no running version, and no version you might roll back to,
   uses the old shape: drop the old column and the trigger, and add the
   constraints the new shape needs.

Each step must be finished everywhere before the next begins. Which lock each step
takes, and its safe form, is [Dangerous migrations](dangerous-migrations.md); when
each migration runs relative to each deploy is
[Running migrations in CI/CD](migrations-in-cicd.md).

**What breaks without it.** Checked on PostgreSQL 18.7:

- **A rename in one step.** Old code's `SELECT name …` and `INSERT INTO users
  (name) …` failed with `42703`, undefined column.
- **A drop while old code maps the column.** SQLAlchemy's `select(User)` and
  Drizzle's `select()` name every mapped column, so both failed with `42703` even
  in code that never reads the dropped one.
- **A type change in place.** Besides rewriting the table, it broke prepared
  statements. psycopg 3 prepares a query after five executions; once the column
  changed from `int` to `bigint`, that connection's `SELECT amount …` failed with
  `0A000`, "cached plan must not change result type", ten times out of ten, until a
  new connection was opened.

**The common sequences.**

- **Rename a column:** add the new column, keep both in step (in the
  application or with a trigger), backfill, switch reads, stop writing the old
  one, drop it. The example below.
- **Change a type** (`amount int` to `bigint`): add `amount_v2 bigint`, keep it in
  step with `amount`, backfill, switch reads and writes, drop `amount`. The new
  column keeps its new name, or a later rename goes round the same cycle.
- **Split a column** (`full_name` into `given_name` and `family_name`): the same
  shape, but keeping the two in step means deriving one from the other in each
  direction. Splitting a name is a guess for some rows, so the backfill needs
  review, and old code writing `full_name` keeps producing rows that need the guess.

## Why it exists (what came before)

When deploys meant stopping the application, migrating, and starting the new
version, one version ran at a time and a migration could rename anything. Downtime
windows became unacceptable as services ran around the clock, and deploys became
rolling and frequent, so the overlap of versions became the normal state. The
pattern was named "parallel change" by Danilo Sato and has been described as
expand/contract in refactoring-databases work by Ambler and Sadalage; the attribution
is from memory.

## Smallest example

PostgreSQL 18.7. Renaming `users.name` to `full_name`, with a trigger keeping the
two columns in step, so one application deploy is enough. Release 0 reads and
writes `name`; release 1 reads and writes `full_name`.

```sql
CREATE TABLE users (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text NOT NULL);
INSERT INTO users (name) VALUES ('Ana Lima'), ('Ben Okafor');

-- Expand, while release 0 runs.
ALTER TABLE users ADD COLUMN full_name text;
ALTER TABLE users ALTER COLUMN name DROP NOT NULL;
CREATE FUNCTION users_sync_name() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
    NEW.full_name := coalesce(NEW.full_name, NEW.name);
    NEW.name := coalesce(NEW.name, NEW.full_name);
  ELSIF NEW.name IS DISTINCT FROM OLD.name THEN
    NEW.full_name := NEW.name;
  ELSIF NEW.full_name IS DISTINCT FROM OLD.full_name THEN
    NEW.name := NEW.full_name;
  END IF;
  RETURN NEW;
END $$;
CREATE TRIGGER users_sync_name BEFORE INSERT OR UPDATE ON users
  FOR EACH ROW EXECUTE FUNCTION users_sync_name();

-- Migrate: backfill (in batches on a real table), then deploy release 1.
UPDATE users SET full_name = name WHERE full_name IS NULL;    -- UPDATE 2

-- During the rollout both releases write.
INSERT INTO users (name) VALUES ('Cy Park');                  -- release 0
UPDATE users SET name = 'Ana Souza' WHERE id = 1;             -- release 0
INSERT INTO users (full_name) VALUES ('Dee Ito');             -- release 1
UPDATE users SET full_name = 'Ben Okafor-Hale' WHERE id = 2;  -- release 1
SELECT id, name, full_name FROM users ORDER BY id;

-- Contract, once release 0 is gone and will not be rolled back to.
DROP TRIGGER users_sync_name ON users;
DROP FUNCTION users_sync_name();
ALTER TABLE users DROP COLUMN name;
ALTER TABLE users ADD CONSTRAINT users_full_name_not_null NOT NULL full_name NOT VALID;
-- In a later migration run, after the line above has committed:
ALTER TABLE users VALIDATE CONSTRAINT users_full_name_not_null;
```

The `SELECT` returned both columns equal on all four rows: `Ana Souza`,
`Ben Okafor-Hale`, `Cy Park`, `Dee Ito`. Whichever release wrote a row, the other
release read the current value. After the contract, `full_name` was `NOT NULL` and
`name` was gone. On a large table, every statement in the expand and contract
steps is catalog-only except `VALIDATE`, which, run in its own transaction after
the `NOT VALID` step has committed, scans without blocking reads or
writes. On a 5,000,000-row table, `CREATE TRIGGER` held `SHARE ROW EXCLUSIVE` and
`DROP TRIGGER` held `ACCESS EXCLUSIVE`, each for 1 ms; like any DDL they queue, so
they need a `lock_timeout` too ([Dangerous migrations](dangerous-migrations.md)).

Without the trigger, the application keeps the columns in step itself.

### Find the bug

The same rename, done in the application. The expand migration has run:
`full_name` exists and is nullable, and `name` no longer has `NOT NULL`. This is
release 1, built with Drizzle. It is rolling out while release 0 instances, which
read and write only `name`, are still serving.

```typescript
import { eq } from "drizzle-orm";
import type { NodePgDatabase } from "drizzle-orm/node-postgres";
import { bigint, pgTable, text } from "drizzle-orm/pg-core";

export const users = pgTable("users", {
  id: bigint("id", { mode: "number" }).primaryKey().generatedAlwaysAsIdentity(),
  name: text("name"),
  fullName: text("full_name"),
});

export async function createUser(db: NodePgDatabase, fullName: string): Promise<number> {
  const [row] = await db.insert(users).values({ name: fullName, fullName }).returning({ id: users.id });
  return row.id;
}

export async function renameUser(db: NodePgDatabase, id: number, fullName: string): Promise<void> {
  await db.update(users).set({ name: fullName, fullName }).where(eq(users.id, id));
}

export async function displayName(db: NodePgDatabase, id: number): Promise<string | null> {
  const [row] = await db
    .select({ name: users.name, fullName: users.fullName })
    .from(users)
    .where(eq(users.id, id));
  return row ? (row.fullName ?? row.name) : null;
}
```

<details><summary>Answer</summary>

Release 1 reads the new column in the same release that starts writing it. Release
0 instances are still updating `name` alone, so any row that release 1 wrote and
release 0 then changed holds a stale `full_name`, and `displayName` prefers it.
The fallback to `name` covers only rows where `full_name` is null.

Reproduced on PostgreSQL 18.7 with drizzle-orm 0.45.4: `createUser(db, "Ana
Lima")`, then release 0's `UPDATE users SET name = 'Ana Souza'`. Release 0 showed
"Ana Souza"; release 1's `displayName` returned "Ana Lima".

Fix: in release 1, write both columns but keep reading `name`. Switch reads to
`full_name` in release 2, after release 1 is on every instance and the backfill has
run; stop writing `name` in release 3; then contract. In release 1:

```typescript
export async function displayName(db: NodePgDatabase, id: number): Promise<string | null> {
  const [row] = await db.select({ name: users.name }).from(users).where(eq(users.id, id));
  return row ? row.name : null;
}
```

With it, release 1 returned "Ana Souza". The stale rows also change the backfill:
`WHERE full_name IS NULL` updated only Ben's row and left Ana's `full_name` as
"Ana Lima"; `WHERE full_name IS DISTINCT FROM name` repaired both. Release 1 in
Python, SQLAlchemy 2.1, fixed:

```python
from sqlalchemy import BigInteger, Connection, Identity, Text, insert, select, update
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(BigInteger, Identity(always=True), primary_key=True)
    name: Mapped[str | None] = mapped_column(Text)
    full_name: Mapped[str | None] = mapped_column(Text)


def create_user(conn: Connection, full_name: str) -> int:
    stmt = insert(User).values(name=full_name, full_name=full_name).returning(User.id)
    return conn.execute(stmt).scalar_one()


def rename_user(conn: Connection, user_id: int, full_name: str) -> None:
    conn.execute(update(User).where(User.id == user_id).values(name=full_name, full_name=full_name))


def display_name(conn: Connection, user_id: int) -> str | None:
    return conn.execute(select(User.name).where(User.id == user_id)).scalar_one_or_none()
```

</details>

## Tradeoffs & when it's wrong

**The case for expand → migrate → contract.** No request fails during the change,
and every step can be rolled back: until the contract, the old code still finds
everything it needs. Each step is small and reviewable, and a problem shows up while
the old shape still exists.

**The case for a one-step change with downtime.** A rename becomes one statement
and one deploy, instead of two migrations and up to three deploys, a backfill, and
weeks of a half-finished state that someone must remember to complete. For an
internal tool, a service with a maintenance window, or a deploy that stops every
instance before starting the new ones, the overlap the pattern protects against
does not exist, except on rollback.

**The case for not renaming at all.** Most ORMs map a property name to a different
column name: Drizzle's `fullName: text("full_name")` above is that mapping. If the
goal is a better name in the code, mapping costs nothing and changes no schema.

**Trigger or application dual-write.** A trigger keeps the columns in step for
every writer, including ones you forgot (scripts, other services), and collapses
the code changes into one deploy. It costs work on every write, logic that is
invisible from the application, and a rule for which column wins when one write
changes both.
Writing both columns from the application keeps the logic visible but needs the
three-release ordering shown in the Find the bug, and misses writers outside the
application.

Recommendation, given those cases: use expand → migrate → contract for any change
to a table the running application uses, when versions overlap. Prefer an ORM
mapping to a rename made only for naming. Use a trigger when writers exist outside
the application, or when cutting deploys matters more than the trigger's
write cost.

### What would change the answer

- **Do two versions ever run against the database at once** (rolling, blue/green,
  canary, or a rollback)? If never, and downtime is accepted, change the schema in
  one step. If they do, expand and contract.
- **Is the change only a better name?** Then map the name in the ORM and leave the
  schema alone; if other consumers need the new name too, do the full sequence.
- **Do other systems read or write the table** (reports, ETL, other services,
  change data capture)? Then they count as old code: the contract waits for all of
  them, and a trigger is the safer way to keep both shapes in step.
- **Can you afford several deploys for one change?** If not, a trigger collapses
  the code steps into one; if deploys are cheap and frequent, application
  dual-writes keep the logic visible.
- **Must you be able to roll back past the contract?** Then delay the contract
  until that release is out of reach: a dropped column's data cannot come back.

## Failure modes & operational cost

- **Stale reads from early switching.** Reading a new column before every writer
  writes it; the Find the bug.
- **A contract run too early.** A straggling instance, a cron job, or a rollback
  still names the old column and fails with `42703`.
- **A backfill that misses rows.** `WHERE new IS NULL` skips rows whose new value
  was written and then went stale; compare against the old value instead.
- **The forgotten contract.** Old columns and sync triggers stay for years, every
  write pays for the trigger, and nobody remembers which column is current.
- **Prepared statements across a type change.** With a driver that prepares
  automatically (psycopg 3 here), pooled connections kept failing with `0A000`
  until they were replaced.

Running cost: two migrations and one to three deploys per change, double writes
while the change is in flight, and a checklist of remaining steps that someone owns
until the contract is done.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster):

- The SQL block, in order, with the outputs described; `CREATE TRIGGER` and `DROP TRIGGER` locks on 5,000,000 rows under a read and write load.
- The `42703` failures after a one-step rename, and after dropping a column still mapped by SQLAlchemy 2.1.10 (`select(User)`) and drizzle-orm 0.45.4 (`select()`).
- `0A000` on ten successive retries of a prepared `SELECT` after `ALTER COLUMN … TYPE bigint`, with psycopg 3.3.10 (`prepare_threshold` 5), and success on a new connection.
- The Find the bug and its fix with drizzle-orm 0.45.4, node-postgres 8.23.1, TypeScript 7.0.2 `--strict`; the Python version with SQLAlchemy 2.1.10, psycopg 3.3.10, `mypy --strict`; both backfill predicates.

Not checked:

- `NOT NULL … NOT VALID` is new in PostgreSQL 18 per its release notes; no earlier version was run. Before 18, the equivalent is `CHECK (full_name IS NOT NULL) NOT VALID`, `VALIDATE`, then `SET NOT NULL`, which skips its scan (checked on 18.7 in Dangerous migrations).
- The type-change and column-split sequences were not run; they follow the same pattern as the rename.
- Other drivers' prepared-statement behaviour after a type change: node-postgres (documented to prepare only named queries), Prisma, and server-side poolers were not tried.
- The history and attribution of the pattern are from memory.

Candidate for `practiced`: rename a column on a service running two instances
under a load script, with a rolling deploy for each step, and count failed requests
against a one-step rename.

## Sources

- [PostgreSQL 18 — `ALTER TABLE`](https://www.postgresql.org/docs/18/sql-altertable.html)
- [PostgreSQL 18 — `CREATE TRIGGER`](https://www.postgresql.org/docs/18/sql-createtrigger.html)
- [PostgreSQL 18 — PL/pgSQL trigger functions](https://www.postgresql.org/docs/18/plpgsql-trigger.html)
- [psycopg 3 — Prepared statements](https://www.psycopg.org/psycopg3/docs/advanced/prepare.html)
- [Martin Fowler — Parallel Change (Danilo Sato)](https://martinfowler.com/bliki/ParallelChange.html)
- [Scott Ambler and Pramod Sadalage — Refactoring Databases](https://databaserefactoring.com/)
