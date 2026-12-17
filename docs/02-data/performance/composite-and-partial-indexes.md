---
title: Composite and partial indexes
phase: 02-data
section: performance
status: learning
updated: 2026-12-17
---

## What it is

Four refinements of the B-tree in [B-tree indexes](btree-indexes.md), each
deciding what goes into the sorted copy.

**Composite (multicolumn) index.** Entries are sorted by the first column, then by
the second among equal firsts, and so on, like a phone book by surname and then
first name. A query reads one contiguous slice of the index when it fixes a
leading prefix of the columns:

- Equality on the leading columns, then a range or an `ORDER BY` on the next one,
  is a single slice in order.
- A range on an early column leaves the later columns as checks applied to every
  entry in that range. They narrow nothing.
- With no condition on the first column, PostgreSQL 18 can **skip scan**: at
  least one descent per distinct value of the leading column. On 18.7, an index on
  `(status, published_at)` served a query on `published_at` alone with five index
  searches for two values; with `author_id` (10,000 values) leading, the planner
  chose a sequential scan instead.

The working rule: equality columns first, then at most one range or sort column.
Among the equality columns, order decides which other queries can use a prefix.
A B-tree scans either way, so `(a, b)` also serves `ORDER BY b DESC` for a fixed
`a`. Declaring `DESC` matters only for mixed directions: `ORDER BY published_at
DESC, title ASC` needed an extra sort step on `(author_id, published_at)` and none
on `(author_id, published_at DESC, title ASC)`.

**Partial index.** `CREATE INDEX … WHERE predicate` holds only the rows that match.
It is smaller, and writes to rows outside the predicate do not touch it. The
planner uses it only when it can prove at planning time that the query's `WHERE`
implies the predicate. As a constraint (one primary email per author), it is
[Keys and constraints](../relational-fundamentals/keys-and-constraints.md).

**Covering index (`INCLUDE`).** `CREATE INDEX … (keys) INCLUDE (cols)` stores extra
columns in the leaf entries without making them part of the key. They are not
sorted, cannot narrow a scan, and do not take part in uniqueness. They are there so
that a query needing them can be answered from the index alone.

**Index-only scan.** When every column a query needs is in the index, PostgreSQL
can skip the table, but only for pages the visibility map marks all-visible. For
any other page it fetches the row to check visibility, reported as `Heap Fetches`.
Vacuum maintains that map; see [MVCC and
`VACUUM`](../transactions-and-concurrency/mvcc-and-vacuum.md).

## Why it exists (what came before)

A single-column index answers one condition. With one index per column, a query
on two columns can combine them (a bitmap `AND` of two index scans) or use one and
filter the rest, but it reads more than an index built for the pair. Composite
indexes are as old as B-tree use in databases, because a sorted key may be any
tuple of values.

Partial indexes come from Stonebraker's "The case for partial indexes" (1989): the
rows a hot query wants are often a small, fixed subset, such as unprocessed jobs
or open orders, and indexing the rest only costs writes. Covering indexes answer
the other half of a lookup's cost: after the index finds a row, reading the table
page is often the larger part of the work.

## Smallest example

The 1,000,000-row `articles` table from [B-tree
indexes](btree-indexes.md#smallest-example), freshly loaded, with only its primary
key; PostgreSQL 18.7, default settings, UTC, `VACUUM ANALYZE` after each index
change. Each block below drops its indexes at the end, so the next starts from the
primary key alone. Author 42 has 100 articles spread evenly from January 2024 to November
2026.

**Column order.** One author's articles in a quarter:

```sql
CREATE INDEX articles_published_author_idx ON articles (published_at, author_id);
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF)
SELECT id, title FROM articles
WHERE author_id = 42 AND published_at >= '2025-01-01' AND published_at < '2025-04-01';
--  Index Scan using articles_published_author_idx   (9 rows)
--    Index Cond: ((published_at >= …) AND (published_at < …) AND (author_id = 42))
--    Buffers: shared hit=21 read=334

DROP INDEX articles_published_author_idx;
CREATE INDEX articles_author_published_idx ON articles (author_id, published_at);
--  Bitmap Index Scan on articles_author_published_idx   (9 rows)
--    Buffers: shared hit=9 read=3
DROP INDEX articles_author_published_idx;
```

Both list `author_id = 42` under `Index Cond`; only the second reads less for it.
Range first, the scan walks every entry of the quarter, about 86,000, and checks
the author in each. Equality first, it jumps to author 42 and reads nine entries.

**Partial index.** Editors list their drafts, one row in ten:

```sql
CREATE INDEX articles_drafts_idx ON articles (author_id) WHERE status = 'draft';
-- 688 kB; a full index on (author_id, status): 7.3 MB

SELECT id, title FROM articles WHERE author_id = 42 AND status = 'draft';
--  Bitmap Index Scan on articles_drafts_idx
SELECT id, title FROM articles WHERE author_id = 42;
--  Parallel Seq Scan: the query does not imply the predicate

PREPARE drafts(bigint, text) AS
  SELECT id, title FROM articles WHERE author_id = $1 AND status = $2;
SET plan_cache_mode = force_generic_plan;
EXPLAIN (COSTS OFF) EXECUTE drafts(42, 'draft');
--  Parallel Seq Scan … Filter: ((author_id = $1) AND (status = $2))
RESET plan_cache_mode;
DROP INDEX articles_drafts_idx;
```

Inserting 50,000 published rows left the partial index's size unchanged. Under the
default `plan_cache_mode = auto`, eight executions of `drafts` all got custom plans
(`pg_prepared_statements`: 0 generic, 8 custom), which used the partial index. The
risk is a generic plan: PostgreSQL switches to one after five executions when its
estimated cost is close to the custom plans' average, or always under
`force_generic_plan`, and a generic plan cannot use the index. With `status =
'draft'` written into the statement and only `author_id` as a parameter, even the
forced generic plan used it.

**Covering index and index-only scans.** The same quarter query, asking only for
columns in the index:

```sql
ALTER TABLE articles SET (autovacuum_enabled = false);   -- so the middle plan shows
CREATE INDEX articles_author_published_idx ON articles (author_id, published_at)
  INCLUDE (title);                        -- 47 MB; without INCLUDE, 30 MB
VACUUM articles;
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF)
SELECT published_at, title FROM articles
WHERE author_id = 42 AND published_at >= '2025-01-01' AND published_at < '2025-04-01';
--  Index Only Scan using articles_author_published_idx   Heap Fetches: 0

UPDATE articles SET status = status WHERE id % 50 = 0;   -- 2% of rows, ~every page
--  same query: Heap Fetches: 9  (every row checked in the table)
VACUUM articles;
--  same query: Heap Fetches: 0
```

A condition on `title` alone appeared as a `Filter` on the index-only
scan, not as an `Index Cond`: included columns are read, not searched. Updating an
included column ended HOT updates on a test table, exactly as a key column does.

### Find the bug

An author's page shows their 20 newest published articles. The table is the same,
freshly loaded, plus author 20001 with five articles from January 2024. It has only
its primary key and this index, added for the page:

```sql
CREATE INDEX articles_author_feed_idx
  ON articles (published_at DESC, author_id, status);

SELECT id, title, published_at
FROM articles
WHERE author_id = $1 AND status = 'published'
ORDER BY published_at DESC
LIMIT 20;
```

The plan uses the index, with both conditions under `Index Cond`, also as a
generic plan. For author 42 it takes about 3 ms; for author 20001, about 16 ms.

<details><summary>Answer</summary>

The sort column leads the index, ahead of the equality columns. Entries are in
date order across all 10,000 authors, so one author's entries are scattered through
the whole index. The scan starts at the newest entry and checks `author_id` and
`status` in each, walking back until it has 20 matches. For author 42 that read
1,180 pages; for author 20001 it read 5,921, the whole index. Both
numbers grow with the table, not with the author. It looks fine in development,
where a few authors share a small table.

Fix: equality columns first, then the sort column.

```sql
CREATE INDEX articles_author_feed_idx
  ON articles (author_id, status, published_at DESC);
```

With the same query on 18.7, the plan was `Index Scan using
articles_author_feed_idx` under the `Limit`, also as a generic plan, reading 23
pages for author 42 and 4 for author 20001, under 0.1 ms each. `DESC` is not
needed; the scan could run backwards. A partial index, `(author_id, published_at
DESC) WHERE status = 'published'`, read the same 23 pages at 27 MB instead of
47 MB, and serves only queries that say `status = 'published'` literally.

</details>

## Tradeoffs & when it's wrong

The decisions: one composite index or several single-column ones; whether to make
an index partial; whether to cover.

**Composite, for.** It serves its query shape in one slice: 12 pages for the
quarter query, against 106 when the planner had separate `author_id` and
`published_at` indexes and used one of them plus a filter. It returns rows in
order, so `LIMIT` stops early. Its prefix serves other queries too.

**Single-column indexes, for.** When filters combine freely (a GraphQL `articles`
field with optional `author`, `status`, `tag` and date arguments), there are too
many shapes for one composite each. Single-column indexes serve every combination
reasonably: for a one-week range the planner combined the two with a `BitmapAnd`
and read 25 pages. Each composite added for one shape is another write cost.

**Partial, for and against.** For a fixed, selective condition, a partial index is
a fraction of the size and costs nothing on writes outside the predicate. Against:
it serves only queries whose SQL implies the predicate. A code path that omits the
condition falls back to a table scan without error, and one that sends it as a
parameter does so whenever its statement runs a generic plan. Changing the predicate means building a new index.

**Covering, for and against.** An index-only scan skips table pages, which is most
of the work for a lookup that returns many scattered rows. Against: included
columns widen every entry (47 MB against 30 MB here), any update to them ends HOT
updates, and the gain depends on vacuum keeping pages all-visible.

Recommendation, given those cases: build a composite index, equality columns first,
for each hot query shape that is measured as slow. Keep single-column indexes where
filters combine freely. Make an index partial when the query always carries the
same selective condition in its SQL text, and add `INCLUDE` only for a hot query
whose plan shows the table reads dominating, on columns that rarely change.

### What would change the answer

- **Do the hot queries share leading equality columns** (`author_id`, a tenant ID)?
  Then one composite index on those columns, with the sort or range column last,
  serves them all. If filters combine arbitrarily, prefer single-column indexes and
  accept bitmap combinations.
- **Does the query always carry the same selective condition** (`status =
  'draft'`, `processed_at IS NULL`)? Then make the index partial on it. If that
  value arrives as a bind parameter, the index is at risk: any execution on a
  generic plan (forced, or chosen because it costs about the same) skips it, so
  write the condition into the SQL.
- **Is the table updated faster than vacuum keeps up?** Then index-only scans turn
  into heap fetches and `INCLUDE` buys little; don't cover. On an insert-mostly
  table that vacuum keeps all-visible, covering pays.
- **Are the columns you would include updated often?** Then including them ends
  HOT updates for those changes; leave them out and read the table.

## Failure modes & operational cost

- **Wrong column order.** The index is used and the plan looks right, yet it reads
  most of the index, as in the Find the bug. It shows only as buffers per row
  returned.
- **A partial index that stops being chosen.** An ORM or driver sends the predicate's
  value as a parameter, and the plan becomes a table scan whenever the statement
  runs a generic plan.
- **Redundant indexes.** `(a)` beside `(a, b)` is usually covered by the latter's
  prefix, at the cost of a bigger index per lookup. Check `idx_scan` before
  dropping either.
- **Heap fetches on index-only scans.** A write-heavy table, or a long transaction
  holding vacuum back, keeps pages from becoming all-visible. Read `Heap Fetches`
  in the plan ([Reading `EXPLAIN ANALYZE`](explain-analyze.md)).
- **Wide covering indexes.** Every included column is copied into the index on
  every write; an `INCLUDE` list that grows with each new field becomes a second
  table.

Running cost: as for any B-tree, every index costs every write. Composite indexes
multiply when each query shape gets its own, so audit them against
`pg_stat_user_indexes` as part of reviewing slow queries.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings, UTC):

- Each plan, buffer count and size above, on the freshly loaded table.
- Skip scan: `(status, published_at)` used for a `published_at`-only query, five
  index searches; seq scan chosen with `author_id` leading. The release notes
  list skip scan as new in 18.
- Backward scan for `DESC`; the mixed-direction sort; `BitmapAnd` for a week, one
  index plus filter for a quarter.
- Partial index: forced generic plan with a parameter refused, with a literal
  predicate used; under `auto`, 8 of 8 executions custom and using it (also with
  an extra `author_id` index); size unchanged by writes outside it. Docs: the
  five-custom-plans rule (`PREPARE`) and "parameterized query clauses do not work
  with a partial index".
- `INCLUDE`: size, index-only scan, `Heap Fetches` before and after `VACUUM`,
  filter on an included column, HOT ended by updating one.
- The Find the bug, its fix and the partial alternative.

Not checked:

- Which versions introduced `INCLUDE` and index-only scans.
- How the planner costs a skip scan, beyond the two cases tried.
- An automatic switch (under `auto`) to a generic plan that skips a partial index;
  not reproduced here.
- How large `Heap Fetches` gets under real autovacuum settings, rather than with
  autovacuum disabled.
- The history in "Why it exists" and the Stonebraker DOI are from memory.

Candidate for `practiced`: the section build, where at least one fix is a composite
or partial index with before and after plans.

## Sources

- [PostgreSQL 18 — Multicolumn indexes](https://www.postgresql.org/docs/18/indexes-multicolumn.html)
- [PostgreSQL 18 — Indexes and `ORDER BY`](https://www.postgresql.org/docs/18/indexes-ordering.html)
- [PostgreSQL 18 — Combining multiple indexes](https://www.postgresql.org/docs/18/indexes-bitmap-scans.html)
- [PostgreSQL 18 — Partial indexes](https://www.postgresql.org/docs/18/indexes-partial.html)
- [PostgreSQL 18 — Index-only scans and covering indexes](https://www.postgresql.org/docs/18/indexes-index-only-scans.html)
- [PostgreSQL 18 — Release notes (skip scan)](https://www.postgresql.org/docs/18/release-18.html)
- [Stonebraker, "The case for partial indexes", SIGMOD Record, 1989](https://doi.org/10.1145/74120.74121)
