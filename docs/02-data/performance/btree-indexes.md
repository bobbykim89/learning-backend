---
title: B-tree indexes
phase: 02-data
section: performance
status: learning
updated: 2026-12-17
---

## What it is

An index is a second copy of some of a table's data, kept sorted and stored
separately, where each entry points at the row's location in the table. A
PostgreSQL table is a heap: rows sit in no particular order, so every index,
the primary key's included, is a separate structure beside it.

A B-tree is the default kind (`CREATE INDEX` with no `USING`). Its 8 kB pages
form a balanced tree:

- **Leaf pages** hold the entries, `(key, row pointer)`, in key order, and each
  leaf links to its left and right neighbours.
- **Internal pages** hold separator keys and pointers to the pages below.
- **The root** is where every search starts. Every leaf is the same distance from
  it, so a lookup reads one page per level.

The tree is shallow. On PostgreSQL 18.7, `bt_metap` reported level 2 for the
21 MB primary key of a 1,000,000-row table: a root, one internal level and the
leaves, three page reads to find any key.

Because the entries are sorted, one index answers several kinds of question:
equality, ranges (`<`, `>=`, `BETWEEN`), `IN`, `IS NULL`, `min`/`max`, and
`ORDER BY` in either direction, since the leaves can be walked backwards. With a
non-C collation (`en_US.UTF-8` here), `LIKE 'prefix%'` could not use a plain text
index on 18.7; an
index declared with `text_pattern_ops` served it. An expression index sorts by a
computed value, such as `lower(email)` in [Keys and
constraints](../relational-fundamentals/keys-and-constraints.md). Indexes over
several columns, partial indexes and index-only scans are [Composite and partial
indexes](composite-and-partial-indexes.md); other structures are [Other index
types](index-types.md).

**The cost of a sorted copy.** The copy has to stay true on every write:

- Every `INSERT` adds an entry to every index on the table (a partial index only
  when the row matches its predicate).
- An `UPDATE` writes a new row version. If no indexed column changed and the new
  version fits on the same page, it is a **HOT** (heap-only tuple) update and no
  index is touched. Otherwise each B-tree index on the table gets a new entry,
  including those on columns that did not change.
- A `DELETE` leaves index entries behind for vacuum to remove ([MVCC and
  `VACUUM`](../transactions-and-concurrency/mvcc-and-vacuum.md)).
- Each index takes disk space and competes with table pages for memory.

**Deduplication.** Equal keys are stored once with a list of row pointers. On
18.7, an index on `author_id` (10,000 distinct values over 1,000,000 rows) took
6.7 MB; the same index with `deduplicate_items = off` took 21 MB.

## Why it exists (what came before)

Without an index, every query reads the whole table. Early systems kept files
sorted on one key, or built static multi-level indexes (ISAM) that degraded as
inserts piled into overflow areas and had to be rebuilt offline.

Bayer and McCreight's B-tree (1972) removed the rebuild. Nodes are sized to a disk
block, a full node splits in two and pushes a separator up, and the tree grows at
the root, so it stays balanced under any insert order. Comer's 1979 survey already
called it "ubiquitous". PostgreSQL's implementation follows Lehman and Yao's 1981
variant, which adds right-links between siblings so that searches proceed while a
page is splitting.

## Smallest example

Setup for everything below: PostgreSQL 18.7, default settings (`shared_buffers`
128 MB), `TimeZone` set to UTC. One article every 90 seconds from 2024-01-01, so
about 960 a day; 10,000 authors interleaved; one article in ten a draft.

```sql
CREATE TABLE articles (
  id           bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  author_id    bigint      NOT NULL,
  status       text        NOT NULL,
  published_at timestamptz NOT NULL,
  title        text        NOT NULL
);
INSERT INTO articles (author_id, status, published_at, title)
SELECT (g::bigint * 7919) % 10000 + 1,
       CASE WHEN g % 10 = 0 THEN 'draft' ELSE 'published' END,
       timestamptz '2024-01-01' + g * interval '90 seconds',
       'article ' || g
FROM generate_series(1, 1000000) g;
VACUUM ANALYZE articles;
-- table 80 MB; articles_pkey 21 MB, bt_metap level 2
```

One day's articles, before and after an index on `published_at`:

```sql
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF)
SELECT id, title FROM articles
WHERE published_at >= '2025-03-01' AND published_at < '2025-03-02';
--  Parallel Seq Scan on articles ... Buffers: shared hit=10205      (~22 ms)

CREATE INDEX articles_published_at_idx ON articles (published_at);   -- 21 MB
--  Index Scan using articles_published_at_idx ... Buffers: shared hit=11 read=6
--                                                                    (~0.2 ms)
```

Both return 960 rows (times from psql's `\timing`). The scan read every page of
the table; the index scan read 17. What each plan line means is [Reading `EXPLAIN
ANALYZE`](explain-analyze.md). An index can exist and still not be used: with an
index on `status`, `WHERE status = 'published'` (90% of rows) stayed a sequential
scan, and `WHERE status = 'draft'` (10%) used the index. Why the planner chooses
as it does is [Query planner statistics](query-planner-statistics.md).

**What the copies cost on writes.** The same 1,000,000 rows loaded with
`INSERT … SELECT` into an empty table with only its primary key, then into one with
four more B-tree indexes (`author_id`, `status`, `published_at`, `title`):

```sql
-- primary key only:    1.3 s, 173 MB of WAL   (two runs: 1.34 s, 1.30 s)
-- primary key + four:  7.4 s, 464 MB of WAL   (two runs: 7.40 s, 7.41 s)
-- the four added 21 + 9.1 + 6.2 + 52 MB of index to an 80 MB table
```

And the lost HOT update, on a table whose pages have room for new versions:

```sql
CREATE TABLE h (id bigint PRIMARY KEY, view_count bigint NOT NULL, title text NOT NULL)
  WITH (fillfactor = 90);
INSERT INTO h SELECT g, 0, 'article ' || g FROM generate_series(1, 100000) g;
VACUUM ANALYZE h;
UPDATE h SET view_count = view_count + 1 WHERE id % 100 = 0;
-- n_tup_upd 1000, n_tup_hot_upd 1000
CREATE INDEX h_view_count_idx ON h (view_count);
UPDATE h SET view_count = view_count + 1 WHERE id % 100 = 1;
-- n_tup_upd 2000, n_tup_hot_upd 1000: none of the second thousand was HOT
```

At the default fillfactor of 100, on a freshly loaded table, none of the first
thousand was HOT either: the pages were full.

**Random versus ordered keys.** Which ID scheme to choose is [Phase 0 —
Identifiers](../../00-mental-models/identifier-strategies.md). What the choice does
to the primary key's B-tree, measured with `pgstatindex` after inserting 1,000,000
rows into each of three tables:

```sql
CREATE TABLE k_bigint (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, n int);
CREATE TABLE k_v4     (id uuid DEFAULT gen_random_uuid() PRIMARY KEY, n int);
CREATE TABLE k_v7     (id uuid DEFAULT uuidv7()          PRIMARY KEY, n int);
-- INSERT INTO k_… (n) SELECT g FROM generate_series(1, 1000000) g;
--            index size   leaf density   insert time
-- bigint        21 MB         90%           1.2 s
-- UUIDv4        38 MB         71%           2.9 s
-- UUIDv7        30 MB         90%           2.1 s
```

Generating a million UUIDs alone took about 1.0 s for either kind, so most of the
gap between v4 and v7 is the index. Ordered keys land on or near the rightmost leaf,
which PostgreSQL fills to the B-tree fillfactor (90) before starting a new page.
Random keys land on any leaf, split it in half when it is full, and leave pages
about 70% full on average; `REINDEX` brought the v4 index back to 30 MB and 90%.

The larger cost appears once an index has been written before. After a
`CHECKPOINT`, the first change to each page writes a full copy of that page to the
WAL. Inserting 100,000 more rows into each table, after a checkpoint:

```sql
--            full-page images   WAL     (two runs each)
-- UUIDv4        5,335 / 5,960   46 / 49 MB
-- UUIDv7            4 / 4       14 / 14 MB
-- bigint            4 / 4       13 / 13 MB
```

Here all three indexes fit in `shared_buffers`, so no index page had to be read
from disk. On an index larger than memory, random keys also turn inserts into
reads; this test did not measure that.

### Find the bug

The API's `articlesOn(date:)` field lists one day's published articles, oldest
first. It runs against the table above, with `articles_published_at_idx`, in a UTC
session; `$1` is a `date`. Each call takes about 37 ms.

```sql
SELECT id, title, published_at
FROM articles
WHERE status = 'published'
  AND published_at::date = $1
ORDER BY published_at;
```

<details><summary>Answer</summary>

The condition is on `published_at::date`, not on `published_at`. The index is
sorted by the timestamp; PostgreSQL does not rewrite a cast of the column into a
range over it, so the index cannot narrow anything. On 18.7 the plan was a
parallel sequential scan of all 10,205 pages, filtering a million rows and sorting
the survivors. The result is correct, so tests pass; the cost grows with the table.

An expression index is not a way out here.
`CREATE INDEX ON articles ((published_at::date))` failed with `functions in index
expression must be marked IMMUTABLE`: turning a `timestamptz` into a date depends
on the session's `TimeZone`, so the same row could give different keys.

Fix: put the bare column on one side and a half-open range on the other.

```sql
SELECT id, title, published_at
FROM articles
WHERE status = 'published'
  AND published_at >= $1::date
  AND published_at <  $1::date + 1
ORDER BY published_at;
```

The `date` is converted to a timestamp at midnight in the session's time zone,
the same rule the cast applied, so both forms returned the same 864 rows for
2025-03-01, in a UTC session and in an `America/Phoenix` one. The fixed query used
`Index Scan using articles_published_at_idx`, read 20 pages and took about 0.4 ms;
it kept the index scan under `plan_cache_mode = force_generic_plan`, which is how
it runs once a driver's prepared statement switches to a generic plan.

</details>

## Tradeoffs & when it's wrong

The decision is whether to add a B-tree for a query, and on what.

**The case for the index.** A selective lookup goes from reading the table to
reading a handful of pages: 10,205 to 17 above, and the gap grows with the table.
It also hands rows back already sorted, so `ORDER BY … LIMIT` stops after the
first rows instead of sorting everything. Without it, the query's cost grows with
the table and is paid on every call. A foreign key that
parents are deleted by needs one anyway ([Keys and
constraints](../relational-fundamentals/keys-and-constraints.md)).

**The case against.** Every index is paid for on every write, by every writer,
whether or not the query that wanted it runs. Four indexes made the load above
5.7 times slower and wrote 2.7 times the WAL, which replicas and backups also
carry. An index on a frequently updated column turns HOT updates into updates of
every index. Indexes take disk, memory and vacuum time, and one the planner never
picks, as with `status` at 90%, is pure cost. Queries that return a large share
of a table read it all anyway.

Recommendation, given both: index for measured queries that return a small share
of a large table, or that need rows in order with a `LIMIT`, and for foreign keys
that parents are deleted by. Do not index on speculation. Check the plan after
adding an index and remove indexes that are not used.

### What would change the answer

- **Does the query return a small share of the rows, or the first few in order
  (`ORDER BY … LIMIT`)?** Then a B-tree pays off. If it returns a large share,
  like `status = 'published'` at 90%, the table is read anyway; don't add it.
- **Is the table written far more often than this query runs** (an event log, an
  ingest table)? Then each extra index is a write cost on every row for a rare
  read; leave it out, or accept a slow report.
- **Is the column updated often** (a view counter, `last_seen_at`)? Then indexing
  it ends HOT updates for that change and makes each such update write every index;
  avoid indexing it unless a hot query needs it.
- **Do the values arrive in random order** (UUIDv4 keys, hashes, titles)? Then
  expect a larger index and several times the WAL per insert after each
  checkpoint (full-page images); for a primary key, prefer an ordered scheme
  ([Phase 0 — Identifiers](../../00-mental-models/identifier-strategies.md)).
- **Does the query compare a function or cast of the column** (`lower(email)`,
  `published_at::date`)? Then an index on the bare column does not help. Rewrite
  the condition as a range on the column, or index that exact immutable
  expression.

## Failure modes & operational cost

- **Unused indexes.** They cost writes and catch nothing. `pg_stat_user_indexes.idx_scan`
  counts scans per index on the server where they ran.
- **Blocked writes while building.** On 18.7, `CREATE INDEX` held a `ShareLock` on
  the table: reads continue, inserts, updates and deletes wait until it finishes.
  `CREATE INDEX CONCURRENTLY` avoids that at a price; see [Dangerous
  migrations](../schema-evolution/dangerous-migrations.md).
- **Bloat.** Pages left part-empty by splits or deletes stay part-empty until
  keys land there again. The random-key index above was 38 MB where a rebuilt one
  was 30 MB. `REINDEX` restores it; doing that on a live table is a migration.
- **Overlapping indexes.** An index on `(a)` beside one on `(a, b)` is often
  redundant; see [Composite and partial indexes](composite-and-partial-indexes.md).
- **A cast or function on the column**, as in the Find the bug, leaves a correct
  query on a sequential scan that only shows at production size. A type mismatch
  does the same: `WHERE id = 42::numeric` on the `bigint` key cast the column and
  scanned the table on 18.7.

Running cost: every index adds work, WAL and space to every write on its table,
and memory pressure to every read. Adding one is a single statement; it is paid
for on every write until it is dropped.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings, UTC):

- Every statement, size, plan and timing above; `bt_metap` level; deduplication sizes.
- The 1.3 s / 7.4 s load and WAL; the HOT counts with fillfactor 90 and 100.
- The bigint / v4 / v7 table; `uuidv7()` and `gen_random_uuid()` both exist; full-page images.
- `LIKE 'prefix%'` with and without `text_pattern_ops` (database collation `en_US.UTF-8`).
- `ShareLock` during `CREATE INDEX`; the Find the bug, its fix in UTC and
  `America/Phoenix`, the generic plan, and the refused expression index.
- PostgreSQL 18 docs: deduplication on by default, B-tree fillfactor 90 and its use
  at the right edge, `CREATE INDEX` blocking writes; the release notes list `uuidv7()` as new in 18.

Not checked:

- Which version introduced B-tree deduplication.
- The read cost of random keys on an index larger than memory (Phase 0's practice
  run measures it).
- That the implementation follows Lehman and Yao: from the nbtree README, which
  could not be fetched this session.
- The history in "Why it exists", and the paper DOIs in Sources, are from memory
  and were not opened.
- Whether `idx_scan` on a primary is affected by scans on its replicas.

Candidate for `practiced`: the section build, where a slow query becomes fast and
the write cost of the new index is measured too.

## Sources

- [PostgreSQL 18 — B-Tree indexes (structure, deduplication)](https://www.postgresql.org/docs/18/btree.html)
- [PostgreSQL 18 — Indexes](https://www.postgresql.org/docs/18/indexes.html)
- [PostgreSQL 18 — CREATE INDEX (fillfactor, locking)](https://www.postgresql.org/docs/18/sql-createindex.html)
- [PostgreSQL 18 — Heap-only tuples (HOT)](https://www.postgresql.org/docs/18/storage-hot.html)
- [PostgreSQL 18 — pgstattuple](https://www.postgresql.org/docs/18/pgstattuple.html) and [pageinspect](https://www.postgresql.org/docs/18/pageinspect.html)
- [PostgreSQL 18 — Release notes (`uuidv7()`)](https://www.postgresql.org/docs/18/release-18.html)
- [Bayer and McCreight, "Organization and maintenance of large ordered indexes", Acta Informatica, 1972](https://doi.org/10.1007/BF00288683)
- [Comer, "The Ubiquitous B-Tree", ACM Computing Surveys, 1979](https://doi.org/10.1145/356770.356776)
- [Lehman and Yao, "Efficient locking for concurrent operations on B-trees", ACM TODS, 1981](https://doi.org/10.1145/319628.319663)
