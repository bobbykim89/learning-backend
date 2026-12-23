---
title: "Precomputation: materialized views, rollup tables, denormalized read models"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-21
---

## What it is

Precomputation moves work from the read to the write, or to a schedule, and stores the result in the
database, where a read takes it as it is. Three terms, used with these meanings throughout Phase 4:

- **Read model:** a table shaped for one read, filled from the tables of record and written by nothing
  else. Here `article_page` holds one row per article, with `html` already rendered and the author's
  name copied in.
- **Materialized view:** a view whose result PostgreSQL stores. It is computed again only by `REFRESH
  MATERIALIZED VIEW`, and until then it returns the result of the last refresh.
- **Rollup:** a stored aggregate over many rows, here each author's article count and latest articles.
  It can be kept as a materialized view, as a table a trigger updates, or as a table a scheduled job
  recomputes.

Unlike a cache, a read model is complete (no misses), shared by every instance, untouched by restarts,
and can change in the same transaction as its source. Denormalization as a schema decision is [Phase 2 —
Relational modeling](../02-data/relational-fundamentals/relational-modeling.md); separate read and write
models as architecture are [Phase 6 — CQRS](../06-async-and-distributed/cqrs.md); views kept current from
an event stream are [Phase 11 — Streaming data processing and materialized
views](../11-advanced/stream-processing.md).

## Why it exists (what came before)

Reporting systems have long kept summary tables, recomputed overnight, so that a dashboard reads a few
rows instead of scanning the facts behind them. Databases then offered the stored query as a feature, the
materialized view, with a command to recompute it. Web applications use the same idea wherever a page is
read thousands of times for each change: render or aggregate once on write, and serve the stored result.

## Smallest example

Setup: the [reference workload](load-testing.md#the-reference-workload) on an AMD Ryzen 7 5800X (16
logical CPUs); PostgreSQL 18.7 with its default settings (`shared_buffers` 128MB, `synchronous_commit`
on, READ COMMITTED, read with `SHOW`), on Docker Desktop VM vCPUs 2,3,10,11. Services and scripts:
CPython 3.14.8 (psycopg 3.3.10, markdown-it-py 4.4.0) and Node 24.24.0 (pg 8.23.1, markdown-it 15.1.1) on
host CPUs 0,1,8,9.

**The read model.** One row per article, rendered once:

```sql
CREATE TABLE article_page (
  id         bigint PRIMARY KEY REFERENCES articles ON DELETE CASCADE,
  author_id  bigint NOT NULL REFERENCES authors,
  slug       text NOT NULL,
  title      text NOT NULL,
  author     text NOT NULL,  -- copied from authors.display_name
  html       text NOT NULL,
  updated_at timestamptz NOT NULL  -- the source row's updated_at this row was rendered from
);
```

A script filled it from the 100,000 articles (read, render, `COPY`) in 154.6 and 154.0 s, 136.8 and
137.2 s of it rendering on one core; a third run (173.9 s) is discarded, as another workload raised the
load average to 8.65 during it. The table takes 255 MB with TOAST and index, against 259 MB for `articles`
(`pg_total_relation_size`, as `pg_size_pretty` prints it): mean HTML 5,862 bytes, mean Markdown 5,278.

**Written with its source.** Every edit changes the article and its row in one transaction:

```python
UPSERT = """INSERT INTO article_page (id, author_id, slug, title, author, html, updated_at)
SELECT a.id, a.author_id, a.slug, a.title, au.display_name, %(html)s, a.updated_at
FROM articles a JOIN authors au ON au.id = a.author_id
WHERE a.id = %(id)s
ON CONFLICT (id) DO UPDATE
SET author_id = EXCLUDED.author_id, slug = EXCLUDED.slug, title = EXCLUDED.title,
    author = EXCLUDED.author, html = EXCLUDED.html, updated_at = EXCLUDED.updated_at"""
LOCK_AUTHOR = "SELECT 1 FROM authors WHERE id = (SELECT author_id FROM articles WHERE id = %s) FOR SHARE"


async def save_body(conn: AsyncConnection, article_id: int, body_md: str) -> bool:
    """Store new Markdown for an article and its rendered page; False if there is no such article."""
    html = md.render(body_md)  # render before the transaction: no row lock held meanwhile
    async with conn.transaction():
        cur = await conn.execute(
            "UPDATE articles SET body_md = %s, updated_at = now() WHERE id = %s::bigint",
            (body_md, article_id))
        if cur.rowcount == 0:
            return False
        await conn.execute(LOCK_AUTHOR, (article_id,))  # waits out a rename in progress
        await conn.execute(UPSERT, {"id": article_id, "html": html})
    return True
```

```typescript
// UPSERT and LOCK_AUTHOR: the same statements, with $1 for the id and $2 for the html
export async function saveBody(pool: pg.Pool, articleId: bigint, bodyMd: string): Promise<boolean> {
  const html = md.render(bodyMd); // render before the transaction: no row lock held meanwhile
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    const res = await client.query(
      "UPDATE articles SET body_md = $1, updated_at = now() WHERE id = $2::bigint", [bodyMd, articleId.toString()]);
    if (res.rowCount === 0) {
      await client.query("ROLLBACK");
      return false;
    }
    await client.query(LOCK_AUTHOR, [articleId.toString()]); // waits out a rename in progress
    await client.query(UPSERT, [articleId.toString(), html]);
    await client.query("COMMIT");
    return true;
  } catch (err) {
    await client.query("ROLLBACK").catch(() => {});
    throw err;
  } finally {
    client.release();
  }
}
```

Both saved the same Markdown for article 4,242 in turn, the row restored in between, and left identical
`article_page` rows; both returned false for an unknown ID and raised PostgreSQL's out-of-range error for
an ID past `bigint`. The copied `author` has a second writer: a rename updates `authors` and every
`article_page` row of that author in one transaction, 11.4–13.8 ms for an author of 97 articles. With a
rename held open, `save_body` without the `FOR SHARE` line read the old name from its statement's
snapshot, waited on the rename's row lock and wrote the old name over the new one, in 5 of 5 trials per
runtime; with the line it waited at the lock first and kept the new name in 5 of 5.

**Read.** The service reads one row by primary key from `article_page` and renders nothing. For Part A's
3,043 parity requests both runtimes returned bodies identical to the render path's. Under the load of
[In-process caching](in-process-caching.md) (two instances round-robin, 50% of each runtime's saturation
reference value, three interleaved runs in one session, none dropping an iteration or failing a
request), milliseconds, median [min–max]; CPU per request:

```text
               p50               p99               mean              service CPU          PostgreSQL CPU
Python 220/s
  render       3.45 [3.22–3.47]  5.41 [4.46–5.62]  3.43 [3.17–3.46]  2.36 [2.17–2.38]     0.244 [0.219–0.249]
  read model   1.64 [1.64–1.74]  2.06 [1.99–2.34]  1.66 [1.65–1.77]  0.656 [0.652–0.708]  0.210 [0.209–0.237]
Node 1,500/s
  render       0.89 [0.89–0.89]  1.69 [1.61–3.06]  0.91 [0.91–0.96]  0.338 [0.338–0.374]  0.207 [0.207–0.209]
  read model   0.62 [0.62–0.62]  1.17 [1.11–1.18]  0.64 [0.64–0.64]  0.165 [0.164–0.167]  0.137 [0.137–0.137]
```

Python's service CPU per request fell by 72%. Against the in-process cache in the same session (mean 1.85
ms and p99 5.03 in Python, 0.54 and 1.33 in Node), the read model had the lower p99 in both runtimes, and
its p50, mean and p99 sit close together, consistent with having no misses. A cache hit is still cheaper
(0.30 and 0.12 ms at the median); stacking the two was not run.

**Rollups, three ways.** Per author (1,000 of them): the article count and the latest `updated_at`. As a
materialized view, which also keeps the three latest IDs:

```sql
CREATE MATERIALIZED VIEW author_stats AS
SELECT au.id AS author_id, count(a.id) AS article_count, max(a.updated_at) AS latest_at,
       (array_agg(a.id ORDER BY a.updated_at DESC, a.id DESC))[1:3] AS latest_ids
FROM authors au LEFT JOIN articles a ON a.author_id = au.id
GROUP BY au.id;
```

`REFRESH MATERIALIZED VIEW author_stats` runs the query again over all 100,000 articles: 65–73 ms with
nothing changed, 69–75 ms after 1,000 articles changed (five runs each). `CONCURRENTLY` failed until the
view had a unique index ("cannot refresh materialized view "public.author_stats" concurrently"), then
took 72–80 ms. The PostgreSQL documentation: without it, "a refresh which affects a lot of rows will tend
to use fewer resources and complete more quickly, but could block other connections which are trying to
read from the materialized view" (REFRESH MATERIALIZED VIEW, "Parameters"). Held open in a transaction, a
plain refresh held `AccessExclusiveLock` on the view (`pg_locks`), and another session's `SELECT` hit its
500 ms `lock_timeout`; a concurrent one held `AccessShareLock`, `ExclusiveLock` and `RowExclusiveLock`,
and the `SELECT` answered in 1 ms. A second refresh of the same kind timed out in both cases. With a
reader querying the view in a loop (three runs each), a plain refresh of 75–80 ms made it wait on its
`AccessShareLock` for up to 74–79 ms; during a concurrent one of 88–89 ms it completed 252–266 reads, the
slowest 0.5–0.6 ms (median 0.32 ms before it).

As a table a trigger keeps, on every insert, delete or change of an article's author or `updated_at`,
with an index on `articles (author_id, updated_at DESC)` (3104 kB) for its two subqueries:

```sql
CREATE FUNCTION author_rollup_sync() RETURNS trigger LANGUAGE plpgsql AS $$
DECLARE
  ids bigint[] := CASE TG_OP WHEN 'INSERT' THEN ARRAY[NEW.author_id]
                             WHEN 'DELETE' THEN ARRAY[OLD.author_id]
                             ELSE ARRAY[OLD.author_id, NEW.author_id] END;
BEGIN
  PERFORM 1 FROM author_rollup WHERE author_id = ANY (ids) ORDER BY author_id FOR UPDATE;
  UPDATE author_rollup r
  SET article_count = (SELECT count(*) FROM articles WHERE author_id = r.author_id),
      latest_at = (SELECT max(updated_at) FROM articles WHERE author_id = r.author_id)
  WHERE r.author_id = ANY (ids);
  RETURN NULL;
END $$;
```

The `PERFORM … FOR UPDATE` line matters. Session A inserted an article for author 7 and held its
transaction 200 ms; session B inserted another 50 ms later. With the line the count was right in 10 of 10
trials, without it wrong in 10 of 10 (98 for 99); B waited 155–156 ms either way. This is consistent with
READ COMMITTED, where an updating command "can see the effects of concurrent updating commands on the same
rows it is trying to update, but it does not see effects of those commands on other rows in the database"
(Transaction Isolation, 13.2.1). Locking first, in its own statement, lets the `UPDATE` start after the
wait with a new snapshot. Every writer for one author now queues on that author's row.

As a table a scheduled job keeps: one `INSERT … SELECT … GROUP BY … ON CONFLICT (author_id) DO UPDATE …
WHERE … IS DISTINCT FROM …` that recomputes every author and writes only the rows whose values changed.
It took 45 ms to fill and 36–38 ms per run after, changed rows or not.

**How far behind each form is.** For 30 s a writer changed a random article of author 1 every 100 ms with
`save_body` as shown, the trigger attached. The concurrent refresh and the job each ran every 5 s, at
random offsets. A poller read the truth (`max(updated_at)` from `articles`) and all four forms in one
statement, with a 20 ms pause between polls. Three runs, in a later session; a form is behind in a poll
when its value differs from the truth's:

```text
                     polls behind       lag of a write, median    max
read model           0%                 0 ms                      0 ms
trigger rollup       0%                 0 ms                      0 ms
job rollup           99.6–100%          2,331–2,463 ms            4,997–5,026 ms
materialized view    99.7–99.9%         2,325–2,424 ms            5,030–5,086 ms
```

**What each costs a write.** 1,000 edits of random articles, one at a time, each its own transaction,
under four configurations; PostgreSQL CPU from its container's cgroup. Three interleaved rounds in that
later session, a `CHECKPOINT` before each configuration, no checkpoint or autovacuum in any run:

```text
                                                    PostgreSQL CPU per edit, ms
UPDATE alone                                        0.263 [0.258–0.264]
UPDATE and the read-model row (save_body)           0.629 [0.625–0.631]
UPDATE, with an index on (author_id, updated_at)    0.267 [0.265–0.269]
UPDATE, with that index and the rollup trigger      0.472 [0.454–0.486]
```

Before the `FOR SHARE` line, an earlier session gave `save_body` 0.570–0.795 ms (no difference measured),
the other rows within 0.04 ms of these. The read model or the trigger rollup roughly doubled the
database's work per edit. `save_body` also renders in the client, about 1.4 ms per article (the build's
137 s for 100,000), and its mean time per edit exceeded the bare `UPDATE`'s (1.05–1.09 ms) in the same
round by 3.1–3.2 ms.

### Find the bug

Suppose the read model is filled by a job instead of in each write's transaction. Writers run `UPDATE
articles SET body_md = …, updated_at = now() WHERE id = …` inside transactions that also do other work, for
up to 300 ms, before they commit. Isolation is READ COMMITTED. The job runs once a second on its own
connection, in autocommit mode, one run at a time; like `save_body`, it renders before it opens a
transaction. Author renames update `article_page` themselves, as above; `md` is the renderer, and
`UPSERT_ROW` inserts or replaces one `article_page` row from the seven values.

```python
CHANGED = """SELECT id, author_id, slug, title, body_md, updated_at FROM articles
WHERE updated_at > (SELECT coalesce(max(updated_at), '-infinity') FROM article_page)"""
AUTHORS = "SELECT id, display_name FROM authors WHERE id = ANY (%s) ORDER BY id FOR SHARE"


async def refresh_pages(conn: AsyncConnection) -> int:
    """Re-render every article changed since the newest page in the read model."""
    rows = await (await conn.execute(CHANGED)).fetchall()
    pages = [(i, a, s, t, md.render(body), u) for i, a, s, t, body, u in rows]
    async with conn.transaction():
        names: dict[int, str] = dict(await (await conn.execute(AUTHORS, (list({p[1] for p in pages}),))).fetchall())
        for i, a, s, t, html, u in pages:
            await conn.execute(UPSERT_ROW, (i, a, s, t, names[a], html, u))
    return len(pages)
```

<details><summary>Answer</summary>

`now()` is not the commit time. PostgreSQL's current-time functions "return the start time of the current
transaction, their values do not change during the transaction" (Date/Time Functions, 9.9.5). A writer
that begins before another and commits after it stores the older `updated_at`. If the job runs between
the two commits, it copies the newer row, its watermark moves past the older one, and when the older one
commits it is below the watermark and is never selected again. READ COMMITTED keeps it hidden until then.
On a freshly built read model, four writers ran for 30 s, the job every second, and three more job runs
followed after the writers stopped. 38, 34 and 31 of the 770, 777 and 774 edited articles (4.0–4.9%) were
left with an old page, and would stay so, consistent with this. `clock_timestamp()` would narrow the gap
without closing it, since the commit still follows the stamp (not run).

The fix records which rows changed instead of when. A trigger queues the ID in the writer's transaction,
so it becomes visible when the write does. The job renders what is queued, then in one transaction writes
the pages and deletes, by `seq`, only the entries it read; one queued meanwhile waits for the next run:

```sql
CREATE TABLE page_dirty (seq bigserial PRIMARY KEY, id bigint NOT NULL);
CREATE FUNCTION mark_page_dirty() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  INSERT INTO page_dirty (id) VALUES (NEW.id);
  RETURN NULL;
END $$;
CREATE TRIGGER articles_page_dirty AFTER INSERT OR UPDATE ON articles
  FOR EACH ROW EXECUTE FUNCTION mark_page_dirty();
```

```python
async def refresh_dirty(conn: AsyncConnection) -> int:
    """Re-render every article a committed write has marked in page_dirty."""
    marked = await (await conn.execute("SELECT seq, id FROM page_dirty")).fetchall()
    rows = await (await conn.execute(DIRTY, (list({i for _, i in marked}),))).fetchall()  # CHANGED, by id
    pages = [(i, a, s, t, md.render(body), u) for i, a, s, t, body, u in rows]
    async with conn.transaction():
        names: dict[int, str] = dict(await (await conn.execute(AUTHORS, (list({p[1] for p in pages}),))).fetchall())
        for i, a, s, t, html, u in pages:
            await conn.execute(UPSERT_ROW, (i, a, s, t, names[a], html, u))
        await conn.execute("DELETE FROM page_dirty WHERE seq = ANY (%s)", ([s for s, _ in marked],))
    return len(pages)
```

Same runs with the fix: 0 pages behind of 769, 777 and 773, and the queue empty at the end. Updating the
page in the write's transaction, as `save_body` does, also avoids it.

</details>

## Tradeoffs & when it's wrong

**Precompute or cache.** For a read model: no misses, so every read costs about the same and the p99 fell
with the mean; one copy that every instance shares and no restart empties; and kept in the write's
transaction it is never behind. Against: it holds every row, read or not (255 MB, where a cache of 1,000
entries served half the requests); each copied field needs a writer for each of its sources, and a lock
to keep them apart (the rename above); every write pays for it; and a change to the renderer means
rebuilding all of it (2.5 minutes of one core here). For a cache ([In-process
caching](in-process-caching.md), [Redis](redis-fundamentals.md)): it holds only what is read, writes are
untouched, and new code fills it as entries expire. Against: misses, and an old version served for up to
the TTL ([Consistency implications](cache-consistency.md)).

**In the write, by trigger, or on a schedule.** Kept in the write's transaction (the read model, the
trigger rollup), the form is never behind, and the write pays: about twice the database CPU per edit
here, plus the render. A trigger catches every writer, even one that bypasses the application, but hides
its cost inside each `INSERT`, needs its locking right, and queues writers to one author. A job or a
refresh leaves the write alone and is behind by up to its interval. A materialized view needs no code but
recomputes everything each time; a job can recompute only what changed, if it can tell what changed.

### What would change the answer

- **How many reads per write?** Many, as for a published article: precompute, and pay once per write. Few,
  or reads spread over rows nobody reads twice: compute on read, or cache what is read.
- **Must a reader see a write as soon as it commits?** Then update the precomputed form in the write's
  transaction. If an interval behind is acceptable (5 s at worst here), a view or job spares the write.
- **Is the aggregate's source large, or the refresh frequent?** A materialized view recomputes from the
  whole source every time (65–75 ms for 100,000 rows, whether 0 or 1,000 changed). A large source favours
  a trigger, or a job that recomputes only what changed (not run here); a small source, or rare
  refreshes, favour the view, which needs no code.
- **Can readers wait out a refresh?** If not, `REFRESH … CONCURRENTLY` with a unique index, or a table
  kept by a trigger or job: a plain refresh blocked reads for its whole 75–80 ms. If they can, a plain
  refresh will do.
- **Do many writers update the same aggregate row?** A trigger serialises them on that row (B waited
  155–156 ms behind A here): contended rollups belong in a job. Rarely contended, a trigger keeps it exact.
- **Does the stored result depend on code that changes often?** Then each change of the renderer means
  a rebuild of every row, where a cache refills as its entries expire. Stable code makes rebuilds rare.

## Failure modes & operational cost

- **The precomputed form drifts from its source.** A copied field not rewritten when its source changes,
  or written from an old read (a rename without `FOR SHARE`); a job that misses writes (the Find the
  bug). Nothing reports it; only a query comparing the two, such as on `updated_at`, finds it.
- **A trigger rollup without its lock, or with it.** Without, concurrent writers leave a wrong count until
  the next write for that author; with it, every writer for one author waits for the one before.
- **A plain refresh blocks readers.** Every read of the view waits for the whole refresh. `CONCURRENTLY`
  does not, but needs a unique index, and two refreshes of one view still queue.
- **Rebuilds and cost.** A renderer change, or a bug like the one above, means rebuilding every row (2.5
  minutes here). Running cost: a second copy of the data (255 MB), CPU on every write, a job or trigger.

## Open questions / to verify

Checked in the sessions behind this topic: every snippet and number above (mypy 2.5.0 and TypeScript 7.1.2, strict), the
locks in `pg_locks`, and the quotes against the PostgreSQL 18 documentation. Not checked:

- Incremental view maintenance in any PostgreSQL release or extension (not checked); rebuilding a read
  model beside the live one and swapping it in, and the trigger rollup under REPEATABLE READ or
  SERIALIZABLE (not run).
- `CONCURRENTLY` on a view where most rows change: only 1,000 authors were refreshed here. The
  documentation says it "may be faster in cases where a small number of rows are affected" (Parameters).
- Write cost under concurrent writers: the edits above ran one at a time.

## Sources

- [PostgreSQL 18: REFRESH MATERIALIZED VIEW](https://www.postgresql.org/docs/18/sql-refreshmaterializedview.html), section "Parameters" (read 2026-12-21)
- [PostgreSQL 18: Explicit Locking](https://www.postgresql.org/docs/18/explicit-locking.html), section 13.3.1 "Table-Level Locks" (read 2026-12-21)
- [PostgreSQL 18: Date/Time Functions and Operators](https://www.postgresql.org/docs/18/functions-datetime.html), section 9.9.5 "Current Date/Time" (read 2026-12-21)
- [PostgreSQL 18: Transaction Isolation](https://www.postgresql.org/docs/18/transaction-iso.html), section 13.2.1 "Read Committed Isolation Level" (read 2026-12-21)
