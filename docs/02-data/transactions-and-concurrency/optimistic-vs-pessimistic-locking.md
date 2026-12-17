---
title: Optimistic vs pessimistic concurrency control; version columns
phase: 02-data
section: transactions-and-concurrency
status: learning
updated: 2026-12-17
---

## What it is

Two ways to stop a read-decide-write from overwriting a change it never saw (the
lost update in [Isolation levels](isolation-levels.md)):

**Pessimistic: lock it before reading.** `SELECT … FOR UPDATE` locks the row; the
code decides and writes; `COMMIT` releases the lock. Anyone else who wants the row
waits, then reads the result. A conflict is prevented, at the cost of waiting.
Lock modes, waits and deadlocks are [Locking and deadlocks](locking-and-deadlocks.md).

**Optimistic: check it when writing.** Read without locking and remember a
version. Write with a compare-and-set:

```
UPDATE … SET …, version = version + 1 WHERE id = $1 AND version = $2
```

If someone else wrote first, the version no longer matches and the statement
updates **zero rows**. The code must check the row count; zero means a conflict
(or a deleted row, which a second query can tell apart). Then it either retries,
re-reading and recomputing, or reports the conflict to whoever made the decision.
A conflict is detected, at the cost of redoing work.

The version can be an integer column bumped by every write (exact, but every
writer must bump it, scripts and migrations included), an `updated_at` timestamp
(two writes within the clock's resolution, or from skewed clocks, look identical),
or the values themselves: `WHERE status = 'pending'` is a compare-and-set on the
one column the decision depended on.

Under read committed the compare-and-set is safe against a concurrent writer: the
second `UPDATE` waits for the first to commit, re-checks `version = $2` against the
new row, and updates nothing. Under repeatable read the same race fails with
`40001` instead of zero rows, so code there must treat both as a conflict.

A change that can be written as one statement on the current value needs neither
strategy: `SET stock = stock - 1 WHERE id = $1 AND stock >= 1` reads and writes in
one step. A new row has no version to compare; insert conflicts are settled by a
unique constraint and `ON CONFLICT`
([Upserts and bulk operations](../relational-fundamentals/upserts-and-bulk-operations.md)).

**Across requests, database locks cannot help.** A lock belongs to an open transaction
on one connection, so it cannot be held while a user edits a form between two HTTP
requests. The version travels with the representation instead: the client sends it
back, and a mismatch becomes `409 Conflict`, or `412 Precondition Failed` when it is
carried as an `ETag` in `If-Match`
([Phase 4 — HTTP caching](../../04-caching-and-performance/http-caching.md)).

## Why it exists (what came before)

Lock-based databases made pessimism the default. Kung and Robinson's 1981 paper
"On Optimistic Methods for Concurrency Control" argued that when conflicts are
rare, locking is mostly overhead: run transactions without locks, validate them at
commit, and restart the ones that conflicted.

Web applications brought the choice back at a larger scale. Editing a record
across several screens spans many database transactions and minutes of a person's
time. Fowler's *Patterns of Enterprise Application Architecture* (2002) named the
two answers Optimistic Offline Lock (a version checked at save) and Pessimistic
Offline Lock (a lock recorded by the application, which must then expire it). ORMs
adopted the version column, and HTTP's conditional requests carry it over the wire.

## Smallest example

PostgreSQL 18.7. The compare-and-set, in one session:

```sql
CREATE TABLE articles (
  id      bigint PRIMARY KEY,
  title   text   NOT NULL,
  tags    text[] NOT NULL DEFAULT '{}',
  version int    NOT NULL DEFAULT 1
);
INSERT INTO articles (id, title) VALUES (1, 'first title');

SELECT title, version FROM articles WHERE id = 1;           -- first title | 1
UPDATE articles SET title = 'MVCC explained', version = version + 1
WHERE id = 1 AND version = 1;                               -- UPDATE 1
UPDATE articles SET title = 'Vacuum explained', version = version + 1
WHERE id = 1 AND version = 1;                               -- UPDATE 0: stale
```

Two editors who both read version 2, sessions A and B in this order, read
committed:

```sql
BEGIN;                                                      -- A
UPDATE articles SET title = 'edit by A', version = version + 1
WHERE id = 1 AND version = 2;                               -- A: UPDATE 1
UPDATE articles SET title = 'edit by B', version = version + 1
WHERE id = 1 AND version = 2;                               -- B: waits
COMMIT;                                                     -- A; B: UPDATE 0
```

Under repeatable read, B waited, then failed with `40001`. The pessimistic version:

```sql
BEGIN;                                                      -- A
SELECT title, version FROM articles WHERE id = 1 FOR UPDATE;  -- A: edit by A | 3
BEGIN;                                                      -- B
SELECT title, version FROM articles WHERE id = 1 FOR UPDATE;  -- B: waits
UPDATE articles SET title = 'A again', version = version + 1 WHERE id = 1;  -- A
COMMIT;                                                     -- A; B: A again | 4
COMMIT;                                                     -- B
```

B never saw the old title, so it cannot overwrite A without knowing.

Saving an edit made against a known version, telling a stale version from a
missing row. Python, psycopg 3, on an autocommit connection:

```python
import psycopg


class NotFound(Exception):
    pass


class StaleVersion(Exception):
    pass


def rename(conn: psycopg.Connection, article_id: int, expected_version: int, title: str) -> int:
    row = conn.execute(
        "UPDATE articles SET title = %s, version = version + 1"
        " WHERE id = %s AND version = %s RETURNING version",
        (title, article_id, expected_version),
    ).fetchone()
    if row is not None:
        return int(row[0])
    if conn.execute("SELECT 1 FROM articles WHERE id = %s", (article_id,)).fetchone() is None:
        raise NotFound(article_id)
    raise StaleVersion(article_id)
```

TypeScript, node-postgres:

```typescript
import pg from "pg";

export class NotFound extends Error {}
export class StaleVersion extends Error {}

export async function rename(pool: pg.Pool, articleId: number, expectedVersion: number, title: string): Promise<number> {
  const { rows } = await pool.query<{ version: number }>(
    "UPDATE articles SET title = $1, version = version + 1 WHERE id = $2 AND version = $3 RETURNING version",
    [title, articleId, expectedVersion],
  );
  if (rows.length === 1) return rows[0].version;
  const exists = await pool.query("SELECT 1 FROM articles WHERE id = $1", [articleId]);
  if (exists.rowCount === 0) throw new NotFound(`article ${articleId}`);
  throw new StaleVersion(`article ${articleId}`);
}
```

An HTTP handler maps `StaleVersion` to `409` or `412` and `NotFound` to `404`.

### Find the bug

Background jobs edit articles too: a tagger adds tags, a spell-checker fixes
titles. They share a helper that applies a change and retries when another writer
got there first. Python, psycopg 3, autocommit connection, `NotFound` as above:

```python
from collections.abc import Callable
from dataclasses import dataclass, replace


@dataclass(frozen=True)
class Article:
    id: int
    title: str
    tags: list[str]
    version: int


class Conflict(Exception):
    pass


def load(conn: psycopg.Connection, article_id: int) -> Article:
    row = conn.execute(
        "SELECT id, title, tags, version FROM articles WHERE id = %s", (article_id,)
    ).fetchone()
    if row is None:
        raise NotFound(article_id)
    return Article(*row)


def update_article(
    conn: psycopg.Connection, article_id: int, change: Callable[[Article], Article], attempts: int = 3
) -> Article:
    current = load(conn, article_id)
    updated = change(current)
    for _ in range(attempts):
        cur = conn.execute(
            "UPDATE articles SET title = %s, tags = %s, version = version + 1"
            " WHERE id = %s AND version = %s",
            (updated.title, updated.tags, article_id, current.version),
        )
        if cur.rowcount == 1:
            return replace(updated, version=current.version + 1)
        current = load(conn, article_id)
    raise Conflict(article_id)


def add_tag(conn: psycopg.Connection, article_id: int, tag: str) -> Article:
    return update_article(conn, article_id, lambda a: replace(a, tags=[*a.tags, tag]))
```

<details><summary>Answer</summary>

The retry refreshes the version but not the change. After a conflict, `current`
is re-read, yet `updated` is still the value computed from the stale read, so the
second attempt writes the old state with a fresh version number. The version check
passes, and the other writer's change is overwritten: the lost update the version
column was there to prevent, now with a successful return.

Reproduced on PostgreSQL 18.7 with psycopg 3.3.10: an article with no tags,
`add_tag(…, "postgres")` and `add_tag(…, "mvcc")` on two connections, both loads
forced before either update. Whichever updated first wrote its tag at version 2.
The other updated zero rows, re-read version 2, and wrote only its own tag at
version 3: `{mvcc}` in one run, `{postgres}` in another. One tag was gone each time.

Fix: re-read and recompute on every attempt.

```python
    for _ in range(attempts):
        current = load(conn, article_id)
        updated = change(current)
        cur = conn.execute(
            "UPDATE articles SET title = %s, tags = %s, version = version + 1"
            " WHERE id = %s AND version = %s",
            (updated.title, updated.tags, article_id, current.version),
        )
        if cur.rowcount == 1:
            return replace(updated, version=current.version + 1)
    raise Conflict(article_id)
```

The same race then ended with both tags at version 3. This retry is right
for a mechanical change that can be recomputed. Retrying at once, with three
attempts, suits background jobs that rarely touch the same article; where writers
contend, add the jittered backoff from Failure modes below. When a person made the
change against what they saw, recomputing silently would discard their judgement;
report the conflict instead.

</details>

## Tradeoffs & when it's wrong

**The case for pessimistic.** Work is done once: whoever holds the lock reads
current data, and everyone else waits instead of failing. Under contention this
is the efficient choice. Measured here (setup below): eight threads each made 50
read-then-write increments of one row, with 2 ms of work between read and write.
Both strategies took about 0.92 s, because a single row serializes either way. The
optimistic threads failed about 2,100 times, so the work between read and write ran
about six times per success, and the unluckiest increment failed 215 and 325 times
in two runs. The locking threads failed none.

**The case for optimistic.** No lock is held while the application thinks, so
nothing waits on that work and no pooled connection is parked on a lock during it.
The version-checked `UPDATE` itself still locks its row: it can wait behind
another writer, and a transaction that updates several rows in different orders
can still deadlock, so lock ordering and deadlock handling still apply
([Locking and deadlocks](locking-and-deadlocks.md)). It works across requests and user think time, where locks cannot. With each
thread on its own row, both strategies took 0.12–0.14 s with no conflicts: when
writers rarely meet, the version check cost nothing measurable.

Setup for both measurements: PostgreSQL 18.7 on a 16-core machine, psycopg 3.3.10,
one autocommit connection per thread (the locking version in an explicit
transaction). The numbers depend on the
workload and say nothing universal; the shape is the point.

Recommendation, given those cases: use a version column for anything edited by
people or across requests, with conflicts reported to the user. Inside one
request, prefer a single conditional statement where the change allows it, then
optimistic with a bounded retry for rows that rarely collide, and `FOR UPDATE`
for rows that many writers hit at once.

### What would change the answer

- **Does the decision span a person's think time or several requests** (an edit
  form, a checkout over several pages)? Then optimistic, with the version carried
  to the client; no database lock can stay open that long.
- **Do many writers hit the same row at the same moment** (a bestseller's stock, a
  shared counter)? Then optimistic burns repeated attempts and can starve some;
  lock the row, or make the change a single atomic statement.
- **Can the change be expressed as one statement on current values**
  (`stock = stock - 1 WHERE stock >= 1`)? Then use that and neither strategy.
- **Is the work between read and write expensive or impossible to repeat** (a
  payment call)? Then optimistic retries repeat it; take the lock, and keep the call
  out of the transaction ([Transaction scope](transaction-scope.md)).
- **Who resolves a conflict?** If a person decided, return `409`/`412` with the
  current state. If code can recompute the change, retry a bounded number of
  times, re-reading each time.

## Failure modes & operational cost

- **Ignoring the row count.** An `UPDATE … WHERE version = $2` that matched nothing
  raises no error; code that does not check `rowcount` reports success for a write
  that never happened.
- **Retrying with stale data.** The Find the bug: refreshing the version without
  recomputing the change defeats the check.
- **A writer that does not bump the version.** A backfill or admin script that
  updates rows without `version = version + 1` leaves the version unchanged, so an
  editor who read the row earlier saves over the script's change with no conflict.
  A trigger can enforce the bump.
- **Unbounded retries.** Under contention some callers lose repeatedly (325 failures
  for one increment above). Cap attempts, add jittered backoff
  ([Phase 6 — Retries and backoff](../../06-async-and-distributed/retries-and-backoff.md)),
  and treat persistent conflict as a signal to lock instead.
- **Locks held across slow work.** The pessimistic failure: a lock held during a
  slow call makes every writer of that row wait for it.

Running cost: optimistic costs one extra column, one extra predicate, and the
repeated work of every failed attempt; pessimistic costs waiting connections and
the deadlock handling in [Locking and deadlocks](locking-and-deadlocks.md).

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings), with psycopg 3.3.10 sessions stepped in a fixed order:

- Every SQL block above, in order, with the outputs shown; the repeatable-read variant failing with `40001`; a `BEFORE UPDATE` trigger bumping the version for an update that did not.
- `rename` in both runtimes (`mypy --strict`; node-postgres 8.23.1, TypeScript 7.0.2 `--strict`): new version, `StaleVersion`, `NotFound`; the Find the bug and its fix, raced as described; the contention measurement, run twice.
- Two transactions each running version-checked `UPDATE`s on rows 1 and 2 in opposite orders: one failed with `deadlock detected` and rolled back, the other committed.

Not checked:

- How each ORM implements version columns (SQLAlchemy's `version_id_col`, TypeORM's `@VersionColumn`, and others) and whether they check the row count; see the ORMs section.
- Using the system column `xmin` as a version, which some libraries do; its behaviour across `VACUUM FULL`, dump and restore was not tested.
- The history (Kung and Robinson 1981; Fowler's offline locks) is from memory.

Candidate for `practiced`: build an edit form with an `ETag`/`If-Match` round trip,
and show two browser tabs getting `412` instead of overwriting each other.

## Sources

- [PostgreSQL 18 — Transaction isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
- [PostgreSQL 18 — Explicit locking](https://www.postgresql.org/docs/18/explicit-locking.html)
- [PostgreSQL 18 — UPDATE (`RETURNING`, command tag)](https://www.postgresql.org/docs/18/sql-update.html)
- [Martin Fowler — Optimistic Offline Lock (PoEAA catalog)](https://martinfowler.com/eaaCatalog/optimisticOfflineLock.html)
- [Martin Fowler — Pessimistic Offline Lock (PoEAA catalog)](https://martinfowler.com/eaaCatalog/pessimisticOfflineLock.html)
- [RFC 9110 — `If-Match` and `412 Precondition Failed`](https://www.rfc-editor.org/rfc/rfc9110#name-if-match)
- H. T. Kung and John T. Robinson, "On Optimistic Methods for Concurrency Control", ACM TODS 6(2), 1981
- [psycopg 3 — `Cursor.rowcount`](https://www.psycopg.org/psycopg3/docs/api/cursors.html)
