---
title: "Soft deletes: the case for and against"
phase: 02-data
section: modeling-patterns
status: learning
updated: 2026-12-17
---

## What it is

A soft delete marks a row as deleted instead of removing it: usually a nullable
`deleted_at timestamptz`, where null means live, or an `is_deleted boolean`. The
row stays in the table, and every reader has to treat it as gone. Keeping it has
consequences that a `DELETE` would not:

- **Uniqueness among live rows.** A plain `UNIQUE (slug)` also counts deleted
  rows, so a deleted article's slug can never be used again. Uniqueness has to
  cover live rows only: a partial unique index, `… WHERE deleted_at IS NULL`
  ([Keys and constraints](../relational-fundamentals/keys-and-constraints.md)).
- **Foreign keys do not know.** A foreign key checks that the referenced row
  exists, and a soft-deleted row exists. New children can point at a deleted
  parent, and `ON DELETE CASCADE` or `RESTRICT` never fire, because nothing was
  deleted. Children are soft-deleted by the application, or not at all. A foreign
  key cannot be limited to live rows: PostgreSQL refuses one that targets a column
  unique only through a partial index.
- **Every query needs the filter.** Each read adds `deleted_at IS NULL`: joins,
  counts, exports, reports, other services, someone in `psql`. A view of live rows,
  one repository, or an ORM-wide filter puts it in one place; how one method can
  still skip it is the exercise in
  [The repository pattern](../orms-and-access-layers/repository-pattern.md).
- **Restore** sets `deleted_at` back to null, and can collide with a live row
  created since.

**The alternative is an archive.** Delete the row for real, and copy it somewhere
first: a table per archived table, or one `deleted_records` table holding each
row as JSON. The live table then holds only live rows, so constraints, foreign
keys and cascades work unchanged and no query needs a filter. Restore becomes an
`INSERT`.

Two neighbours: keeping every past version of a row, not only its last one, is
[Audit trails and temporal data](audit-trails-and-temporal-data.md). When the law
requires the data actually gone is
[Phase 3 — Compliance orientation](../../03-security/data-protection-and-operations/compliance-basics.md).

## Why it exists (what came before)

Before it, a delete was a `DELETE`, and undoing one meant restoring a backup.
Soft deletes answered three needs: an undo for users and support, rows that other
records still reference (an order line pointing at a discontinued product), and
the fear of losing data by mistake. ORMs and frameworks made it a one-line
opt-in, which is how it became a default rather than a decision. This history is
from memory.

## Smallest example

PostgreSQL 18.7, one fresh database:

```sql
CREATE TABLE articles (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  slug       text NOT NULL,
  title      text NOT NULL,
  deleted_at timestamptz
);
CREATE UNIQUE INDEX articles_live_slug_key ON articles (slug) WHERE deleted_at IS NULL;
CREATE TABLE comments (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  article_id bigint NOT NULL REFERENCES articles ON DELETE CASCADE,
  body       text NOT NULL,
  deleted_at timestamptz
);
CREATE INDEX comments_article_id_idx ON comments (article_id);
INSERT INTO articles (slug, title) VALUES ('why-3nf', 'Why 3NF'), ('mvcc', 'MVCC in practice');
INSERT INTO comments (article_id, body) VALUES (1, 'Clear, thanks'), (1, 'What about 4NF?'), (2, 'Nice');
```

Delete article 1 softly, then see what the database still allows:

```sql
UPDATE articles SET deleted_at = now() WHERE id = 1;
INSERT INTO articles (slug, title) VALUES ('why-3nf', 'Why 3NF, rewritten');  -- allowed: slug free among live rows
INSERT INTO comments (article_id, body) VALUES (1, 'Late reply');           -- allowed: the parent exists
SELECT count(*) FROM comments WHERE article_id = 1 AND deleted_at IS NULL;  -- 3: nothing cascaded
UPDATE articles SET deleted_at = NULL WHERE id = 1;
-- ERROR:  duplicate key value violates unique constraint "articles_live_slug_key"
-- DETAIL:  Key (slug)=(why-3nf) already exists.
CREATE VIEW live_articles AS SELECT id, slug, title FROM articles WHERE deleted_at IS NULL;
SELECT * FROM live_articles ORDER BY id;   -- 2 mvcc, 3 why-3nf
```

The view is simple enough to be updatable: `UPDATE live_articles SET title = …`
changed the underlying row.

The partial index holds under concurrency. Checked with two sessions at read
committed: session 1 inserted slug `a` and left its transaction open; session 2's
insert of `a` waited (`wait_event` `transactionid`) and failed with `23505` when
session 1 committed, or succeeded when it rolled back. A restore (`UPDATE … SET
deleted_at = NULL`) racing an insert of the same slug behaved the same way.

The archive alternative, on the same tables. A trigger on each table copies a
deleted row into `deleted_records`, so rows removed by a cascade are archived too:

```sql
CREATE TABLE deleted_records (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  table_name text NOT NULL,
  record_id  bigint NOT NULL,
  data       jsonb NOT NULL,
  deleted_at timestamptz NOT NULL DEFAULT now()
);
CREATE FUNCTION archive_deleted() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  INSERT INTO deleted_records (table_name, record_id, data) VALUES (TG_TABLE_NAME, OLD.id, to_jsonb(OLD));
  RETURN OLD;
END $$;
CREATE TRIGGER articles_archive AFTER DELETE ON articles FOR EACH ROW EXECUTE FUNCTION archive_deleted();
CREATE TRIGGER comments_archive AFTER DELETE ON comments FOR EACH ROW EXECUTE FUNCTION archive_deleted();
DELETE FROM articles WHERE id = 2;
SELECT table_name, record_id FROM deleted_records ORDER BY id;   -- articles 2, comments 3
INSERT INTO articles OVERRIDING SYSTEM VALUE
SELECT * FROM jsonb_populate_record(null::articles,
  (SELECT data FROM deleted_records WHERE table_name = 'articles' AND record_id = 2));
```

The restore put article 2 back with its id; its comment needs the same step.
That works only while the table still has the archived shape. After `ALTER TABLE
articles ADD COLUMN status text NOT NULL DEFAULT 'draft'`, the same restore of a
row archived before the change failed with `null value in column "status"`:
`jsonb_populate_record` fills a missing key with null, not the default.

With soft deletes, the application does the cascade: deleting an article hides
its comments in the same transaction. Python, with psycopg 3:

```python
import psycopg


class ArticleNotFound(Exception):
    pass


def delete_article(conn: psycopg.Connection, article_id: int) -> None:
    with conn.transaction():
        cur = conn.execute(
            "UPDATE articles SET deleted_at = now() WHERE id = %s AND deleted_at IS NULL", (article_id,)
        )
        if cur.rowcount != 1:
            raise ArticleNotFound(article_id)
        conn.execute(
            "UPDATE comments SET deleted_at = now() WHERE article_id = %s AND deleted_at IS NULL", (article_id,)
        )
```

TypeScript, with node-postgres:

```typescript
import pg from "pg";

export class ArticleNotFound extends Error {}

export async function deleteArticle(pool: pg.Pool, articleId: string): Promise<void> {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    const { rowCount } = await client.query(
      "UPDATE articles SET deleted_at = now() WHERE id = $1 AND deleted_at IS NULL", [articleId],
    );
    if (rowCount !== 1) throw new ArticleNotFound(articleId);
    await client.query(
      "UPDATE comments SET deleted_at = now() WHERE article_id = $1 AND deleted_at IS NULL", [articleId],
    );
    await client.query("COMMIT");
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
}
```

In both, the article and its live comments ended up deleted, and a second delete
of the same article raised `ArticleNotFound`.

### Find the bug

Support can undo an article's deletion. The API maps a `UniqueViolation` on
`articles_live_slug_key` to a 409, "slug in use".

```python
def restore_article(conn: psycopg.Connection, article_id: int) -> None:
    with conn.transaction():
        cur = conn.execute(
            "UPDATE articles SET deleted_at = NULL WHERE id = %s AND deleted_at IS NOT NULL", (article_id,)
        )
        if cur.rowcount != 1:
            raise ArticleNotFound(article_id)
        conn.execute("UPDATE comments SET deleted_at = NULL WHERE article_id = %s", (article_id,))
```

<details><summary>Answer</summary>

It restores every deleted comment on the article, including ones deleted on their
own before the article was: a comment a moderator removed comes back when support
undoes the article's deletion. The restore has no record of which comments the
article's delete hid. A test that deletes and restores an article whose comments
were all live passes.

With psycopg 3.3.10: comment 2 soft-deleted on its own, then `delete_article(1)`,
then `restore_article(1)` left both comments 1 and 2 live.

Fix: restore only the comments hidden by the same delete. `now()` is the
transaction's start time, so `delete_article` stamped the article and its comments
with one value (equal in both drivers' runs), and that value identifies them.
PostgreSQL 18 can return a row's value from before the update with `RETURNING
old.…`:

```python
def restore_article(conn: psycopg.Connection, article_id: int) -> None:
    with conn.transaction():
        row = conn.execute(
            "UPDATE articles SET deleted_at = NULL WHERE id = %s AND deleted_at IS NOT NULL"
            " RETURNING old.deleted_at",
            (article_id,),
        ).fetchone()
        if row is None:
            raise ArticleNotFound(article_id)
        conn.execute(
            "UPDATE comments SET deleted_at = NULL WHERE article_id = %s AND deleted_at = %s", (article_id, row[0])
        )
```

The same sequence then left comment 1 live and comment 2 deleted. In
node-postgres, return it as `old.deleted_at::text`: a `Date` drops microseconds
([Idempotency keys](idempotency-keys.md)). With the slug taken by a live article,
both versions raised `UniqueViolation` on `articles_live_slug_key` and restored
nothing. Matching on a timestamp relies on every cascading delete running in one
transaction; a `deletion_id` column, set on the parent and its children by the
same delete, does not.

</details>

## Tradeoffs & when it's wrong

**The case for soft deletes.** Undo is one `UPDATE`. Rows that other rows
reference stay valid, so an invoice keeps its customer. The row can record when it
was deleted and by whom. Nothing about the schema changes except a column and the
indexes that need to be partial.

**The case against.** The filter is a rule every query must follow forever, and a
query that forgets it returns deleted data with no error. Constraints and foreign
keys stop meaning what they say: uniqueness needs partial indexes, and nothing
stops a child of a deleted parent. The application reimplements cascades and
restores, as above. Deleted rows stay in the table and in every index that is not
partial. Data a user was told is deleted is still there, which is a legal
question as well as a modeling one.

**The case for an archive.** The live table stays honest: constraints, foreign
keys and cascades work, and readers need no filter. Deleted data sits in one place
and can be purged by age. Against: a restore re-inserts the row and its
dependents by hand, archived JSON drifts from the current schema (as shown), and
rows that reference the deleted one must be removed or detached first.

**Often "deleted" is a business state.** "Archived", "cancelled", "unpublished"
and "closed" have rules of their own: who may see the row, whether it can come
back, what happens to its children. A `status` column with those rules is clearer
than a generic `deleted_at` that every query must know about.

Recommendation, given those cases: hard-delete by default, with an archive table
where undo or investigation needs the old row. Model states users can see and
reverse as a status. Use soft deletes where other rows must keep referencing the
deleted one, and then with partial unique indexes, a view or a single access path
for reads, and a scheduled purge.

### What would change the answer

- **Must users or support undo a delete for days or weeks?** Then keep the row,
  in place or in an archive. If an undo window of seconds in the interface is
  enough, a hard delete loses nothing.
- **Must other rows keep pointing at the deleted one** (orders at a product,
  invoices at a customer)? Then a soft delete or a status keeps those references
  valid. If nothing references it, an archive keeps the live table clean.
- **Do many readers query the table outside your code** (BI, other services,
  exports)? Then each needs the filter; prefer an archive, or give them a view.
  If one repository is the only reader, the filter has one home.
- **Must deleted data be gone on request or after a retention period?** Then
  prefer a hard delete, or an archive purged by age: a soft-deleted row stays
  readable until a purge finds it. If nothing requires erasure, keeping the row
  costs only storage. The obligation itself is Phase 3.
- **Is "deleted" something users see and reverse** (archive a project, cancel an
  order)? Then model it as a status with its own rules, not a soft delete. If it
  is only an undo for mistakes, a soft delete or an archive covers it.

## Failure modes & operational cost

- **A read path without the filter.** Deleted rows reappear in a count, an
  export, a search index or a join.
- **A plain unique constraint** makes an invisible deleted row hold a slug or
  email forever; a partial unique index is the fix.
- **Children of deleted parents** stay visible, or new ones are added, because the
  foreign key sees the parent.
- **A restore that brings back too much**, as in the Find the bug, or collides
  with a live row.
- **Retention.** Deleted personal data kept indefinitely, past what users were
  told.
- **Growth.** Deleted rows stay in the table and in non-partial indexes; how much
  that costs depends on the deleted share, not measured here.

Running cost: a `deleted_at` column and partial indexes per table, a filter or
view on every read path, application code for cascades and restores, and a purge
job.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings):

- Every SQL block in order, with the results shown; the updatable view; the restore failing after `ADD COLUMN … NOT NULL DEFAULT`.
- Two sessions at read committed: insert/insert (wait on `transactionid`, then `23505` on commit, success on rollback) and restore/insert (`23505`).
- `delete_article` and `deleteArticle` with psycopg 3.3.10 (`mypy --strict`) and node-postgres 8.23.1 (TypeScript 7.0.2 `--strict`, Node 24); the Find the bug, its fix, and the slug conflict; the fix ported to node-postgres restored 0 comments matching on the returned `Date` (`…52.605Z` for `…52.605103`), 1 with `::text`.

Not checked:

- `RETURNING old.…` is new in PostgreSQL 18, per its release notes; before 18, read the old value first with `SELECT … FOR UPDATE` in the same transaction (not run).
- What ORM soft-delete plugins do with by-id lookups, joins and cascades.
- Table and index growth from deleted rows, and its effect on query time.
- The history in "Why it exists" is from memory.

Candidate for `practiced`: one table built both ways (soft delete with partial
indexes, and an archive), with delete, restore, and slug reuse tested on each.

## Sources

- [PostgreSQL 18 — Partial indexes](https://www.postgresql.org/docs/18/indexes-partial.html)
- [PostgreSQL 18 — Returning data from modified rows (`RETURNING old`)](https://www.postgresql.org/docs/18/dml-returning.html)
- [PostgreSQL 18 — `CREATE VIEW` (updatable views)](https://www.postgresql.org/docs/18/sql-createview.html)
- [PostgreSQL 18 — PL/pgSQL trigger functions](https://www.postgresql.org/docs/18/plpgsql-trigger.html)
- [PostgreSQL 18 — JSON functions (`jsonb_populate_record`)](https://www.postgresql.org/docs/18/functions-json.html)
- [PostgreSQL 18 — Release notes](https://www.postgresql.org/docs/18/release-18.html)
- [Brandur Leach — Soft deletion probably isn't worth it](https://brandur.org/soft-deletion)
