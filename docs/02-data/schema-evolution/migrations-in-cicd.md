---
title: "Running migrations in CI/CD: ordering vs deploys, rollback strategy"
phase: 02-data
section: schema-evolution
status: learning
updated: 2026-12-17
---

## What it is

A deploy changes two things that cannot change at the same instant: the schema,
and the code running against it. This topic covers four questions: when the
migration runs relative to the code, what gates the deploy on it, what happens when
two runners apply it at once, and what "rolling back" means once it has run. The
pipeline that runs these steps is
[Phase 8 — CI/CD pipelines](../../08-infrastructure-and-delivery/cicd-pipelines.md).
How the new code replaces the old is
[Phase 8 — Deployment strategies](../../08-infrastructure-and-delivery/deployment-strategies.md).

**Ordering.** A migration goes on the side of the deploy where the code then
running survives it. One that runs before the rollout must work with the code
still serving; one that runs after must work with the new code
([Zero-downtime schema changes](zero-downtime-migrations.md)):

| Migration | When it runs | Why there |
|---|---|---|
| Expand: a new table, a nullable column, an index, a sync trigger | before the rollout that needs it | the old code ignores the addition |
| Backfill | as its own job, after the rollout that writes the new shape, or right after the expand when a sync trigger keeps the new column written | rows written meanwhile are already right ([Backfill strategies](backfill-strategies.md)) |
| Contract: drop a column, add `NOT NULL`, drop the trigger | after a later rollout, once no running version, and none you would roll back to, uses the old shape | old code fails: `42703` for a dropped column, `23502` for a null it still writes |

A change that works with neither version, such as a rename in one step, has no
safe side. It has to be split into an expand and a contract first.

**Where the runner lives.**

- **A pipeline step before the rollout.** One job runs the migration tool, and the
  rollout starts only if it succeeds. One runner per deploy, with its own database
  role.
- **At application startup.** Each instance migrates before it serves. Nothing
  outside the application touches the database, but every instance is a runner,
  and the application's role needs the right to change the schema.
- **A separate step** in its own pipeline, or run by hand. It suits contract
  migrations and anything slow.

**Gating.** The rollout waits for the migration step to succeed. A migration that
retries on `lock_timeout` ([Dangerous migrations](dangerous-migrations.md)) also
needs a time budget that the pipeline allows.

**Concurrent runners.** Two pipelines deploying at once, or several instances
migrating at startup, can each read the record of what ran
([Migration tooling](migration-tooling.md)) before the other has finished, see the
same migration as pending, and both apply it. The cure is a lock around the whole
run, so the second runner waits, then reads the record and finds nothing to do.

**Rollback.** Code rolls back in minutes; a schema does not, because data written
since the migration lives in the new shape. There are two ways back:

- **A down migration** reverses the change. It is clean for an addition nothing
  has written to yet. Otherwise it discards what was written, and a generated one
  can fail outright ([Migration tooling](migration-tooling.md)).
- **A forward fix** is a new migration that repairs the problem, shipped through the
  same pipeline as every other change.

With expand-only migrations ahead of the code, rolling back the code needs no
schema change: the old code ignores the addition. So the usual strategy is to keep
the schema compatible with the previous release, roll back code only, and fix the
schema forward. A contract cannot be undone that way. Once data is dropped, only a
restore brings it back, and it loses every write since
([Phase 7 — Backups](../../07-reliability-and-operations/backups.md)).

## Why it exists (what came before)

When deploys stopped the application, a person ran the migration scripts in a
maintenance window and started the new version. One version ran at a time, and
rollback meant restoring a backup. As deploys became frequent and rolling,
migrations moved into the deploy itself: into frameworks' deploy tasks, platform
"release" phases, and pipeline steps. The overlap of versions that this created is
why the ordering above matters. The history is from memory.

## Smallest example

PostgreSQL 18.7. Two runners apply the same pending migration, with no lock.
Sessions A and B, in this order:

```sql
CREATE TABLE orders (id bigint PRIMARY KEY, amount int NOT NULL);

BEGIN;                                       -- A
ALTER TABLE orders ADD COLUMN coupon text;   -- A
BEGIN;                                       -- B
ALTER TABLE orders ADD COLUMN coupon text;   -- B: waits for AccessExclusiveLock
COMMIT;                                      -- A
-- B: ERROR 42701 column "coupon" of relation "orders" already exists
ROLLBACK;                                    -- B
```

Without a lock of their own, the tools did the same. Each migration below added
`coupon` and then ran `pg_sleep(2)`, to keep the window open, and the second runner
started 0.3 s after the first:

- **Alembic 1.20.1, `alembic upgrade head` twice.** The second waited on the
  table lock, then failed with `42701` and exit status 1.
- **Drizzle (drizzle-orm 0.45.4), `migrate()` twice.** The second call threw
  `42701`.
- **Prisma 7.10.1, `prisma migrate deploy` twice.** The first held advisory lock
  72707369 and the second waited for it (`pg_advisory_lock(72707369)`, not
  granted). Then it reported "No pending migrations to apply" and exited 0. Against
  a 15 s migration, the second gave up after 10 s: "Timed out trying to acquire a
  postgres advisory lock", exit status 1.

A failed second deploy is the mild outcome. With a data fix that can run twice
without failing (`UPDATE counters SET n = n + 1`), both Drizzle `migrate()` calls
succeeded: the counter reached 2 and the migration was recorded twice. Alembic's
second run made the update too, then found `alembic_version` already moved on
("expected to match one row … 0 found"), exited with status 255 and rolled back.

A runner that takes its own lock, for tools that take none. In Python, around
Alembic:

```python
import psycopg
from alembic import command
from alembic.config import Config

MIGRATION_LOCK = 4_242_001


def run_migrations(dsn: str, cfg: Config) -> None:
    with psycopg.connect(dsn, autocommit=True) as lock:
        lock.execute("SELECT pg_advisory_lock(%s)", (MIGRATION_LOCK,))
        command.upgrade(cfg, "head")
```

In TypeScript, around Drizzle:

```typescript
import { drizzle } from "drizzle-orm/node-postgres";
import { migrate } from "drizzle-orm/node-postgres/migrator";
import pg from "pg";

const MIGRATION_LOCK = 4_242_001;

export async function runMigrations(connectionString: string): Promise<void> {
  const lock = new pg.Client({ connectionString });
  await lock.connect();
  try {
    await lock.query("SELECT pg_advisory_lock($1)", [MIGRATION_LOCK]);
    const pool = new pg.Pool({ connectionString });
    try {
      await migrate(drizzle(pool), { migrationsFolder: "./drizzle" });
    } finally {
      await pool.end();
    }
  } finally {
    await lock.end();
  }
}
```

The lock is a session-level advisory lock on a connection of its own. The tool's
transactions commit on other connections, and the lock is released when its
connection closes. Each runner was started twice, 0.3 s apart. The second copy
waited (`advisory`, not granted), then found nothing pending and returned without
error; the migration ran once.

**A runner killed mid-migration.** A pipeline timeout or a restarted instance kills
the client, not the statement. The Python runner was killed with `SIGKILL` during a
migration that added `coupon` and then ran `pg_sleep(6)`. Its lock connection
closed and the advisory lock was free at once. But the migration's server process
kept running the statement for the rest of its 6 s, holding `AccessExclusiveLock`
on `orders`. It then logged "connection to client lost" and rolled back:
`alembic_version` still read `0001`, and no `coupon` column existed. With
`client_connection_check_interval = '1s'` set for the database, the server process
ended 0.4 s after the kill.

### Find the bug

The deploy step of a service's pipeline. One pipeline deploys the service, one run
at a time, and every migration it ships is an expand that the running release
ignores. `rollOut` starts the rolling deploy of the new release.

```typescript
import { spawnSync } from "node:child_process";

export async function deploy(release: string, rollOut: (release: string) => Promise<void>): Promise<void> {
  const migration = spawnSync("npx", ["drizzle-kit", "migrate"], { stdio: "inherit" });
  if (migration.error) throw migration.error;
  await rollOut(release);
}
```

<details><summary>Answer</summary>

A failed migration does not stop the rollout. `spawnSync` reports the exit code of
a process that ran in `status`. Its `error` (in the Node docs, "the error object if
the child process failed or timed out") stays undefined when the process ran and
exited 1, which is what `drizzle-kit migrate` does on failure. So the check passes,
and the new release rolls out against the old schema.

Reproduced with Node 24, Drizzle Kit 0.31.11 and PostgreSQL 18.7. A session held a
transaction open on `orders`, so the migration's `ALTER TABLE` hit its `SET
lock_timeout = '1s'`. `drizzle-kit migrate` stopped after "applying migrations…",
printed no error and exited with status 1, and `migration.error` was undefined.
`rollOut` ran, and the new release's first query failed with `42703`, column
"coupon" does not exist.

Fix: treat any non-zero status, or a signal, as failure:

```typescript
  if (migration.error) throw migration.error;
  if (migration.status !== 0) throw new Error(`migration failed: ${migration.status ?? migration.signal}`);
```

With it, the same run threw "migration failed: 1" and `rollOut` was not called.
The same fault in Python is `subprocess.run(["alembic", "upgrade", "head"])`
without `check=True`. Alembic printed its traceback and exited 1, and the deploy
went on; with `check=True`, `subprocess.run` raised `CalledProcessError`.

</details>

## Tradeoffs & when it's wrong

**The case for migrating at startup.** Nothing extra to build: the code and the
migrations it needs ship and run together, no pipeline needs database credentials,
and a single-instance service has no race. The costs grow with the fleet. Every
instance is a runner, so the run needs a lock. A slow migration delays every
instance's readiness, and an orchestrator that restarts instances failing a health
check can kill the runner mid-statement. The statement then runs on and rolls back,
and the restart tries again. The application's role must be allowed to change the
schema.

**The case for a pipeline step.** One runner per deploy, one place for logs, a gate
the rollout waits for, and a separate migration role, so the application's role can
be denied DDL. The costs: the pipeline needs network access and credentials for
the production database
([Phase 8 — Secrets in CI](../../08-infrastructure-and-delivery/ci-secrets-and-oidc.md)),
and two overlapping pipelines are still two runners.

**The case for a separate step.** Contract migrations and long jobs leave the
deploy's critical path, and no deploy timeout cuts them off. The cost is
coordination: someone or something must run them at the right point in the release
sequence, and not forget.

**Down migrations, for and against.** A down migration is a scripted, reviewed way
back, quick for a bad addition nothing has written to yet. Against it: it discards
data written since, it is rarely exercised in production before the day it is
needed, and running it under pressure is a second risky change. A forward fix uses
the path every change already uses, but writing it takes time during an incident.

Recommendation, given those cases: run migrations as a pipeline step before the
rollout, gated on the tool's exit status, under a lock unless the tool takes one.
Ship only expand migrations with a release; contract in a later release; run long
data changes as separate jobs. Roll back code, not schema, and fix the schema
forward.

### What would change the answer

- **Can two runners start at once** (startup migrations on several instances,
  overlapping pipelines)? Then take a lock around the run, or use a tool that takes
  one. With one serialized pipeline step, no lock is needed.
- **Does every migration in the release work with the code now serving?** Then run
  it before the rollout. If it removes something that code uses, it goes after,
  in a later release.
- **How long does the migration take, against the deploy's timeouts and health
  checks?** Seconds: a step or startup. Minutes or more: a separate job, which no
  deploy timeout will kill mid-statement.
- **May the application's database role change the schema?** If not, migrations
  run from a pipeline step under a migration role. If it may, startup migrations
  are an option.
- **Has anything been written to the new shape yet?** If not, a down migration is
  a clean reverse. Once it has, fix forward.

## Failure modes & operational cost

- **A gate that does not gate.** The Find the bug: an exit status nobody read,
  and a tool that failed without an error message. Every failure run here exited
  non-zero; Alembic printed a traceback, Prisma an error, Drizzle Kit no error.
- **Two runners, one migration.** Without a lock, the second fails, or, with
  Drizzle above, applies a data change a second time.
- **Prisma's lock timeout.** A deploy that waits more than 10 s for another's
  migration fails instead of waiting longer; its docs call the timeout not
  configurable.
- **A killed runner.** The statement holds its locks until it ends, then rolls
  back; a retry queues behind it. Set `client_connection_check_interval` (here,
  per database), or give long work its own job.
- **A contract in the pre-deploy step.** Old instances fail with `42703` until
  they are replaced; a rollback then fails the same way.
- **A down migration in a hurry.** It discards data written since the migration ran.

Running cost: a migration step and its credentials in every pipeline, a lock or a
serialized pipeline, and a release sequence someone tracks until each contract has
shipped.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster), with Alembic 1.20.1 (SQLAlchemy 2.1.10, psycopg 3.3.10, `mypy --strict`), Prisma 7.10.1, Drizzle Kit 0.31.11 and drizzle-orm 0.45.4 (node-postgres 8.23.1, TypeScript 7.0.2 `--strict`, Node 24):

- The SQL block, two psycopg sessions in the order shown: B's ungranted `AccessExclusiveLock`, then `42701` after A's commit at 1.0 s.
- Two concurrent runs of each tool as described, with `pg_locks` sampled; Prisma's 10 s timeout against a 15 s migration.
- Both lock runners started twice, 0.3 s apart; the `SIGKILL` run, with and without `client_connection_check_interval`.
- Exit status on failure: Alembic 1 (`42701`, `55P03`) and 255 (version-table conflict); Prisma 1 (lock timeout); `drizzle-kit migrate` 1 (`55P03`, empty stderr).
- The counter migration raced in Drizzle `migrate()` (applied and recorded twice) and in Alembic (applied once).
- The Find the bug, its fix, and the Python `subprocess.run` version, with and without `check=True`.

Not checked:

- The `drizzle-kit migrate` CLI run twice concurrently (only `migrate()` was); Prisma's `PRISMA_SCHEMA_DISABLE_ADVISORY_LOCK`, named in its docs; its docs calling the 10 s lock timeout not configurable (only the 10 s was observed).
- `spawnSync` setting `error` on a timeout (Node docs); not run.
- The version that added `client_connection_check_interval`; per the PostgreSQL 18 docs it works on Linux, macOS, illumos and the BSDs only. Checked on Linux.
- Kubernetes init containers and jobs, Helm hooks, and platform release phases as places to run the step.
- The history above is from memory.

Candidate for `practiced`: add a gated, locked migration step to a real pipeline;
deploy twice at once and kill one run mid-migration; then ship a rename as expand,
backfill and contract across three releases, rolling back code once.

## Sources

- [PostgreSQL 18 — Explicit locking (advisory locks)](https://www.postgresql.org/docs/18/explicit-locking.html#ADVISORY-LOCKS)
- [PostgreSQL 18 — Advisory lock functions](https://www.postgresql.org/docs/18/functions-admin.html#FUNCTIONS-ADVISORY-LOCKS)
- [PostgreSQL 18 — Connections and authentication (`client_connection_check_interval`)](https://www.postgresql.org/docs/18/runtime-config-connection.html)
- [Prisma — Advisory locking in Prisma Migrate](https://pris.ly/d/migrate-advisory-locking)
- [Alembic — `command` API](https://alembic.sqlalchemy.org/en/latest/api/commands.html)
- [Drizzle — Migrations](https://orm.drizzle.team/docs/migrations)
- [Node.js — `child_process.spawnSync`](https://nodejs.org/api/child_process.html#child_processspawnsynccommand-args-options)
- [Python — `subprocess.run`](https://docs.python.org/3/library/subprocess.html#subprocess.run)
