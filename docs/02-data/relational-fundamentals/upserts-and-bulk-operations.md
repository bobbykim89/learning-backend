---
title: Upserts, RETURNING, and bulk operations
phase: 02-data
section: relational-fundamentals
status: learning
updated: 2026-12-17
---

## What it is

**`INSERT … ON CONFLICT`** inserts a row, and says what to do instead when the row
would violate a unique index or constraint, the *arbiter*:

- **`ON CONFLICT (cols) DO NOTHING`** skips the row. `RETURNING` returns only
  rows that were inserted or updated, so a skipped row returns nothing and the
  command tag reads `INSERT 0 0`.
- **`ON CONFLICT (cols) DO UPDATE SET …`** updates the existing row instead. In
  `SET`, the table's name refers to the existing row and `EXCLUDED` to the row
  that was proposed. A `WHERE` on the update makes it conditional; a row it
  filters out is locked but not updated, and not returned.
- The conflict target must match a unique index or constraint, or the statement
  fails with "there is no unique or exclusion constraint matching the ON CONFLICT
  specification". A deferrable constraint cannot be the arbiter; see
  [Keys and constraints](keys-and-constraints.md).
- One `DO UPDATE` statement may not propose the same conflict key twice; a
  second proposal of a key, new or existing, raises a cardinality violation. The
  docs call the statement "deterministic".

The guarantee is the point. The docs: "ON CONFLICT DO UPDATE guarantees an atomic
INSERT or UPDATE outcome; provided there is no independent error, one of those two
outcomes is guaranteed, even under high concurrency."

**`RETURNING`** sends back columns of the rows an `INSERT`, `UPDATE`, `DELETE` or
`MERGE` wrote, so generated ids and defaults need no second query. On PostgreSQL
18, `RETURNING` can name `old` and `new`: in an upsert, `old.id IS NULL` means the
row was inserted.

**`MERGE`** joins a source to a target table and, per row, runs the first
matching `WHEN MATCHED`, `WHEN NOT MATCHED` or `WHEN NOT MATCHED BY SOURCE`
action: insert, update, delete or nothing. It is the one statement that can also
delete target rows missing from the source. Its concurrency promise is weaker:
under read committed it "does not guarantee that either INSERT or UPDATE will
occur", and if a duplicate is inserted concurrently, "a uniqueness violation error
is raised".

**Bulk writes** come in three forms:

- **One `INSERT` per row**: a round trip and a statement per row.
- **Batched `INSERT`**: many rows per statement, either as multi-row `VALUES`
  (one bind parameter per value) or as arrays expanded with `unnest` (one
  parameter per column, whatever the row count). `ON CONFLICT` and `RETURNING`
  still work.
- **`COPY … FROM STDIN`**: rows streamed in a bulk format, with no per-row
  statement. It has no `ON CONFLICT` and no `RETURNING`, and by default one bad
  row aborts the whole load.

The request-deduplication design built on `ON CONFLICT` (storing a client's key
and the response it got) is
[Idempotency keys](../modeling-patterns/idempotency-keys.md).

## Why it exists (what came before)

Without an upsert statement, applications wrote "insert or update" as two steps:
read, then insert or update; or insert, catch the duplicate-key error, then
update. Both race with a concurrent writer, and the usual workaround was a retry
loop in a stored procedure. MySQL offered `INSERT … ON DUPLICATE KEY UPDATE`, and
the SQL standard offered `MERGE`. PostgreSQL added `ON CONFLICT` first and `MERGE`
later, and its `MERGE` page still suggests `ON CONFLICT` as the statement "which
offers the ability to run an UPDATE if a concurrent INSERT occurs".

`COPY` is how PostgreSQL moves data in bulk: `pg_dump` writes table data as `COPY
… FROM stdin` blocks. It skips per-statement parsing, planning and round trips.

## Smallest example

Run on PostgreSQL 18.7. Get-or-create a tag:

```sql
CREATE TABLE tags (
  id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text   NOT NULL UNIQUE
);
INSERT INTO tags (name) VALUES ('postgres') ON CONFLICT (name) DO NOTHING RETURNING id;
--  1        INSERT 0 1
INSERT INTO tags (name) VALUES ('postgres') ON CONFLICT (name) DO NOTHING RETURNING id;
--  (0 rows) INSERT 0 0
INSERT INTO tags (name) VALUES ('modeling') ON CONFLICT (name) DO NOTHING RETURNING id;
--  3        INSERT 0 1
```

The second call returned no id, and the skipped insert still consumed one from
the identity sequence, so `modeling` got 3.

A counter, where a conflict is the normal case:

```sql
CREATE TABLE page_views (
  article_id bigint NOT NULL,
  day        date   NOT NULL,
  views      bigint NOT NULL,
  PRIMARY KEY (article_id, day)
);
INSERT INTO page_views VALUES (1, '2026-12-16', 1)
ON CONFLICT (article_id, day) DO UPDATE SET views = page_views.views + EXCLUDED.views
RETURNING views, old.views AS old_views, old.article_id IS NULL AS inserted;
--  1 |   | t
-- the same statement again:
--  2 | 1 | f
```

In application code, a batch of tag names in and every tag's id out, existing or
new. Two statements: the insert skips names that exist, and the select finds them
all. Python, with psycopg 3:

```python
import psycopg

def ensure_tags(conn: psycopg.Connection, names: list[str]) -> dict[str, int]:
    with conn.transaction():
        conn.execute(
            "INSERT INTO tags (name) SELECT unnest(%s::text[]) ON CONFLICT (name) DO NOTHING",
            (names,),
        )
        rows = conn.execute("SELECT name, id FROM tags WHERE name = ANY(%s)", (names,)).fetchall()
    return {name: tag_id for name, tag_id in rows}
```

TypeScript, with node-postgres:

```typescript
import pg from "pg";

export async function ensureTags(pool: pg.Pool, names: string[]): Promise<Map<string, string>> {
  await pool.query(
    "INSERT INTO tags (name) SELECT unnest($1::text[]) ON CONFLICT (name) DO NOTHING",
    [names],
  );
  const { rows } = await pool.query<{ name: string; id: string }>(
    "SELECT name, id FROM tags WHERE name = ANY($1)",
    [names],
  );
  return new Map(rows.map((r) => [r.name, r.id]));
}
```

Both return an id for every distinct name, repeated names included; ids are an
`int` in Python and a string in TypeScript. Python runs both statements in one
transaction and the pool runs each on its own; either works because, under read
committed, the `SELECT` takes a fresh snapshot. Folding them into one statement (a
CTE that inserts, `UNION` a `SELECT` of existing rows) fails under concurrency. On
PostgreSQL 18.7, while another session's insert of the same name was in flight,
that statement waited, skipped the row when the other committed, and returned
nothing: its snapshot predated the other commit.

### Find the bug

The API counts views per article per day. One worker buffers views in memory and
writes them once a second in one statement; losing up to a second of views in a
crash is acceptable.

```typescript
import pg from "pg";

export interface PageView {
  articleId: number;
  day: string; // YYYY-MM-DD
}

export async function flushViews(pool: pg.Pool, views: PageView[]): Promise<void> {
  if (views.length === 0) return;
  await pool.query(
    `INSERT INTO page_views (article_id, day, views)
     SELECT article_id, day, 1 FROM unnest($1::bigint[], $2::date[]) AS v(article_id, day)
     ON CONFLICT (article_id, day) DO UPDATE SET views = page_views.views + EXCLUDED.views`,
    [views.map((v) => v.articleId), views.map((v) => v.day)],
  );
}
```

<details><summary>Answer</summary>

Any second of traffic in which one article is viewed twice puts the same
`(article_id, day)` in the batch twice, and one `ON CONFLICT DO UPDATE` statement
may not affect a row twice. The whole statement fails, so all of that second's
views are lost, not only the duplicate. On PostgreSQL 18.7, with node-postgres 8.23.1,
a flush of `[{1, 2026-12-16}, {1, 2026-12-16}]` failed with "ON CONFLICT DO UPDATE
command cannot affect row a second time". A test that sends distinct articles,
or one view at a time, passes. It also fails when the key is new: the second
proposed row conflicts with the first.

Fix: count the views per key inside the statement, so each key is proposed once.

```typescript
  await pool.query(
    `INSERT INTO page_views (article_id, day, views)
     SELECT article_id, day, count(*) FROM unnest($1::bigint[], $2::date[]) AS v(article_id, day)
     GROUP BY article_id, day
     ON CONFLICT (article_id, day) DO UPDATE SET views = page_views.views + EXCLUDED.views`,
    [views.map((v) => v.articleId), views.map((v) => v.day)],
  );
```

With it, the same flush stored `views = 2`, and a second flush raised it to 4.
If several workers flushed at once, they could also lock the same rows in
different orders; see [Locking and deadlocks](../transactions-and-concurrency/locking-and-deadlocks.md).

</details>

## Tradeoffs & when it's wrong

**Read, then write.** The case for it: it is the natural flow of ORM code, any
logic can run between the read and the write, and it works on any database. The
case against: two writers both read "absent". On PostgreSQL 18.7 the second
writer's insert failed with a unique violation after it had read nothing; without
a unique constraint it would have inserted a duplicate. For updates, two readers
overwrite each other; see
[Optimistic vs pessimistic concurrency](../transactions-and-concurrency/optimistic-vs-pessimistic-locking.md).

**Upsert with `ON CONFLICT`.** The case for it: one statement, one round trip, and
a defined outcome under concurrency. A session whose insert met another
session's uncommitted row waited, then updated it to `n = 2` once the other
committed. The case against: it needs a unique index on exactly the conflict
target; `DO UPDATE` writes a new row version even when nothing changed, firing
update triggers; it consumes sequence values; and ORMs expose it unevenly.

**Insert, and catch the conflict.** The case for it: when a duplicate is an error
the user must see (a slug taken, an email in use), the database's unique
violation is the answer, translated by constraint name as in
[Keys and constraints](keys-and-constraints.md). The case against: inside a
transaction the error aborts it ("current transaction is aborted") unless a
savepoint wraps the insert, and each conflict is an `ERROR` line in the server
log.

**`MERGE`.** The case for it: one statement that inserts, updates and deletes to
make the target match a source, such as replacing an article's tag set. The case
against: run against a concurrent insert of the same key, it failed with a
unique violation where `ON CONFLICT DO UPDATE` updated.

Recommendation, given those cases: `ON CONFLICT` when a conflict is a normal
outcome (counters, get-or-create, imports); insert and catch when it is an error
for the user; `MERGE` for syncing a set where concurrent inserts of the same key
are ruled out or retried; read-then-write only under a lock or a version check.

**Loading many rows.** One `INSERT` per row is the simplest and gives a result or
an error per row. Batching keeps `ON CONFLICT` and `RETURNING` and removes most
round trips; `unnest` avoids the bind-parameter limit, which libpq enforced at
65,535 when a multi-row `VALUES` asked for 65,536. `COPY` is fastest but returns
only a count, and by default one bad row aborts it. As one data point, on
PostgreSQL 18.7 over a Unix socket (100,000 two-column rows, one transaction,
psycopg 3.3.10), `COPY` took about a fiftieth of the time of one `INSERT` per
row. A network adds latency to every round trip, so the gap grows with distance.

### What would change the answer

- **Is a conflict an error the user must see, or a normal outcome?** An error
  (slug taken) points to insert-and-catch by constraint name; a normal outcome
  (counter, get-or-create, re-run import) points to `ON CONFLICT`.
- **Does the write depend on the existing row?** If the condition is on that row
  alone (only if newer), `DO UPDATE … WHERE`. If it needs other rows or
  application logic, read under a lock or with a version column.
- **Must rows missing from the source be deleted in the same statement?** Then
  `MERGE` with `WHEN NOT MATCHED BY SOURCE`, with a retry on unique violation if
  another writer can insert the same keys.
- **How many rows, and do conflicts need handling?** Hundreds to thousands per
  request point to a batched `INSERT … ON CONFLICT`. A load of millions points to
  `COPY` into a staging table, then one `INSERT … SELECT … ON CONFLICT`; if no
  conflicts are possible (an empty table, fresh keys), `COPY` straight into it.
- **Do you need each new row's id back?** Then a batched `INSERT … RETURNING`,
  matched to the input by a key, not by position; `COPY` returns only a count.

## Failure modes & operational cost

- **A batch that repeats a key.** The Find the bug: a `DO UPDATE` batch must
  propose each key once.
- **Updates that change nothing still write.** `DO UPDATE SET name =
  EXCLUDED.name`, used only so `RETURNING` returns a row, moved the row to a new
  `ctid` and fired an `AFTER UPDATE` trigger: a dead tuple for
  [`VACUUM`](../transactions-and-concurrency/mvcc-and-vacuum.md) on every call.
- **Sequence gaps.** Ids 1 and 3 above. A hot upsert path burns identity values
  on every conflict, which matters for an `integer` key.
- **All-or-nothing `COPY`.** A duplicate key on any line failed the whole `COPY`.
  `ON_ERROR ignore` skipped a value that would not parse ("1 row was skipped due
  to data type incompatibility") but not a constraint violation. Load into a
  staging table, then upsert from it.

Running cost: each upsert path needs its unique index, which every write
maintains. A load of millions of rows in one transaction is a long transaction;
see [Long transactions](../transactions-and-concurrency/long-transactions.md).

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings):

- Every statement and output above; the conditional `DO UPDATE … WHERE` returning no row; the missing-arbiter error; the cardinality violation; `DO NOTHING` with a repeated key.
- Two-session races (psycopg 3.3.10): read-then-write, `DO NOTHING`, the one-statement get-or-create, `DO UPDATE`, and `MERGE` (unique violation).
- `MERGE` with `WHEN NOT MATCHED BY SOURCE` and `RETURNING merge_action()`.
- A no-op `DO UPDATE` changing the row's `ctid` and firing an update trigger.
- The aborted transaction, the savepoint, the server-log `ERROR` lines; libpq refusing 65,536 parameters; `COPY` failing on a duplicate; `ON_ERROR ignore`; the staging-table upsert; `pg_dump` writing `COPY`.
- The timing ratio: about 50 in each of three runs; the other timings are left for the section build to record.
- `ensure_tags` and `ensureTags` (mypy `--strict`; TypeScript `--strict`, Node 24) and `flushViews` before and after the fix, run against the scratch cluster.
- The PostgreSQL 18 docs passages quoted (`INSERT`, transaction isolation).

Not checked:

- Which versions introduced `ON CONFLICT`, `MERGE`, `MERGE … RETURNING`, `WHEN NOT MATCHED BY SOURCE`, `RETURNING old`/`new`, and `COPY … ON_ERROR`.
- Whether `RETURNING` rows from a multi-row insert are guaranteed to come back in input order.
- That concurrent flushes in different key orders deadlock was not reproduced.
- COPY in node-postgres needs a separate package (`pg-copy-streams`); not tried.
- The history in "Why it exists" (the retry-loop workaround, MySQL's syntax) is from memory.

Candidate for `practiced`: the section build's idempotent write and its bulk
load, with the three timings recorded.

## Sources

- [PostgreSQL 18 — `INSERT` (`ON CONFLICT`, `RETURNING`)](https://www.postgresql.org/docs/18/sql-insert.html)
- [PostgreSQL 18 — `MERGE`](https://www.postgresql.org/docs/18/sql-merge.html)
- [PostgreSQL 18 — Transaction isolation (`ON CONFLICT` and `MERGE` under read committed)](https://www.postgresql.org/docs/18/transaction-iso.html)
- [PostgreSQL 18 — `COPY`](https://www.postgresql.org/docs/18/sql-copy.html)
- [PostgreSQL 18 — Populating a database](https://www.postgresql.org/docs/18/populate.html)
- [psycopg 3 — Using COPY](https://www.psycopg.org/psycopg3/docs/basic/copy.html)
- [node-postgres — Queries](https://node-postgres.com/features/queries)
