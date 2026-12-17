---
title: Reading EXPLAIN ANALYZE
phase: 02-data
section: performance
status: learning
updated: 2026-12-17
---

## What it is

`EXPLAIN` prints the plan the planner chose for a statement, with its estimates.
`EXPLAIN ANALYZE` also **runs the statement** and prints what actually happened
beside each estimate.

A plan is a tree. Each node produces rows for the node above it, so read it from
the most indented lines outwards. A node's time includes its children's.

Each node line carries two sets of numbers:

- **Estimates:** `cost=startup..total` in the planner's arbitrary units (one
  sequential page read is 1.0 by default), `rows` it expects the node to emit, and
  `width` in bytes per row.
- **Actuals (with `ANALYZE`):** `actual time=first..last` in milliseconds, `rows`
  emitted, and `loops`, the number of times the node ran. Time and rows are
  **averages per loop**: multiply by `loops` for the node's total. PostgreSQL 18
  prints actual rows with two decimals, so `rows=0.10 loops=30000` means about
  3,000 rows in all.

**Node types worth knowing on sight.** Scans: `Seq Scan` reads every page;
`Index Scan` walks an index and fetches each row; `Index Only Scan` answers from
the index ([Composite and partial indexes](composite-and-partial-indexes.md));
`Bitmap Index Scan` collects row locations, then `Bitmap Heap Scan` reads those
pages in physical order. Above the scans: `Sort`, `Aggregate` variants, `Limit`,
`Memoize` (a cache in front of a repeated inner scan), and `Gather` for parallel
workers; nodes below a `Gather` report averages over the leader and its workers
(`loops=3` for two workers).

**The three join algorithms.**

- **Nested loop:** for each row of the outer (upper) input, run the inner input
  once. Cheap when the outer side is small and the inner side is an index lookup;
  its cost grows with outer rows times inner cost. It is the only one that handles
  any join condition, not just equality.
- **Hash join:** read one input, usually the smaller, into a hash table (the
  `Hash` child), then stream the other input past it. Good for large unsorted
  inputs joined on equality. The table must fit in `work_mem` times
  `hash_mem_multiplier`, or it splits into batches on disk.
- **Merge join:** walk two inputs already sorted on the join key in step. Good
  when both arrive sorted, from an index or a sort the query needed anyway.

**Estimated against actual rows** is where most diagnosis happens. Find the
lowest node whose estimate is off by an order of magnitude or more: every node
above it was chosen on a wrong number. This topic shows where a misestimate sits;
why it arises and how to fix it is [Query planner
statistics](query-planner-statistics.md).

**`BUFFERS`** counts 8 kB pages per node: `shared hit` (found in PostgreSQL's
`shared_buffers`), `shared read` (asked of the operating system, which may still
serve it from its own cache), `dirtied` and `written`, and `temp read/written`,
which means a sort or hash spilled to disk. On PostgreSQL 18 `EXPLAIN ANALYZE`
includes buffers without asking; `BUFFERS OFF` removes them.

## Why it exists (what came before)

SQL says what to return, not how. Before a planner, the access path was the
program: a CODASYL or IMS application navigated records itself, so its cost was
visible in its code. Since System R's optimizer (Selinger et al., 1979), a
cost-based planner picks access paths and join orders from statistics and a cost
model, a decision the programmer cannot see in the query text. `EXPLAIN` gives
that visibility back, and `ANALYZE` adds what the plan actually did.

## Smallest example

Setup: PostgreSQL 18.7, default settings (`work_mem` 4 MB, `shared_buffers`
128 MB, two parallel workers per gather), `TimeZone` UTC, a fresh cluster. Start
with the 1,000,000-row `articles` table from [B-tree
indexes](btree-indexes.md#smallest-example), first block only (no extra indexes),
then add authors and an index on `author_id`. Estimates move by a percent or two
each time `ANALYZE` samples again:

```sql
CREATE TABLE authors (
  id      bigint PRIMARY KEY,
  name    text   NOT NULL,
  country text   NOT NULL
);
INSERT INTO authors
SELECT g, 'author ' || g, (ARRAY['US','GB','DE','FR','IN','BR','JP','CA','AU','NZ'])[g % 10 + 1]
FROM generate_series(1, 10000) g;
CREATE INDEX articles_author_id_idx ON articles (author_id);
VACUUM ANALYZE articles; VACUUM ANALYZE authors;
```

Each author has 100 articles. One property of this data matters later: the
generator gives every draft to an author whose id ends in 1, and those authors are
all in `GB`. GB authors write only drafts; everyone else writes only published
articles.

**One plan, read in full.** One author's articles:

```sql
EXPLAIN ANALYZE
SELECT a.id, a.title FROM articles a JOIN authors au ON au.id = a.author_id
WHERE au.id = 42;
```

```
 Nested Loop  (cost=5.49..382.06 rows=100 width=22) (actual time=0.158..0.445 rows=100.00 loops=1)
   Buffers: shared hit=3 read=106
   ->  Index Only Scan using authors_pkey on authors au  (cost=0.29..4.30 rows=1 width=8) (actual time=0.047..0.047 rows=1.00 loops=1)
         Index Cond: (id = 42)
   ->  Bitmap Heap Scan on articles a  (cost=5.20..376.75 rows=100 width=30) (actual time=0.108..0.382 rows=100.00 loops=1)
         Recheck Cond: (author_id = 42)
         Heap Blocks: exact=100
         Buffers: shared read=103
         ->  Bitmap Index Scan on articles_author_id_idx  (cost=0.00..5.17 rows=100 width=0) (actual time=0.030..0.030 rows=100.00 loops=1)
               Index Cond: (author_id = 42)
               Buffers: shared read=3
 Planning Time: 0.619 ms
 Execution Time: 0.539 ms
```

Some lines are trimmed (`Heap Fetches`, `Index Searches`, the planning buffers).
Innermost first: the bitmap index scan read 3 index pages and found 100 entries;
the heap scan fetched them from 100 different table pages, because one author's
articles are spread through the table; the nested loop paired them with the one
author row. Estimated 100 rows, got 100: the planner knew this data. Almost
every page was a `read`, not a `hit`: this was the first query after loading.

**The three joins, on this data.** Plans abbreviated to their join and inputs:

```sql
-- 1. A small outer side and an index on the inner side: nested loop
EXPLAIN (ANALYZE, COSTS OFF)
SELECT a.id, au.name FROM articles a JOIN authors au ON au.id = a.author_id
WHERE au.name IN ('author 1', 'author 2', 'author 3', 'author 4', 'author 5');
--  Nested Loop (actual time=0.096..4.287 rows=500.00 loops=1)
--    ->  Seq Scan on authors au (rows=5.00 loops=1)
--    ->  Bitmap Heap Scan on articles a (actual time=0.044..0.612 rows=100.00 loops=5)

-- 2. A large unsorted side joined on equality: hash join
EXPLAIN (ANALYZE, COSTS OFF)
SELECT a.id, au.name FROM articles a JOIN authors au ON au.id = a.author_id
WHERE au.country = 'NZ';
--  Hash Join (actual time=0.628..118.299 rows=100000.00 loops=1)
--    ->  Seq Scan on articles a (rows=1000000.00 loops=1)
--    ->  Hash (rows=1000.00)   Buckets: 1024  Batches: 1  Memory Usage: 63kB

-- 3. Both sides already in join-key order, and a LIMIT: merge join
EXPLAIN (ANALYZE, COSTS OFF)
SELECT au.id, au.name, a.id FROM authors au JOIN articles a ON a.author_id = au.id
ORDER BY au.id LIMIT 1000;
--  Limit -> Merge Join (actual time=0.010..3.585 rows=1000.00 loops=1)
--    ->  Index Scan using authors_pkey on authors au (rows=10.00 loops=1)
--    ->  Index Scan using articles_author_id_idx on articles a (rows=1000.00 loops=1)
```

In the first, the inner scan's 0.612 ms ran five times: about 3 ms of the 4.3 ms
total. To see what the planner rejected, disable its choice for one session: with
`SET enable_hashjoin = off`, the second query became a parallel nested loop with
`Memoize`, costed 38,836 against the hash join's 23,033, and ran in 104 ms against
118. `enable_*` settings are a diagnostic, not a fix.

**Where a misestimate shows.** Ten published articles by GB authors, of which
there are none:

```sql
EXPLAIN (ANALYZE, BUFFERS OFF)
SELECT a.id FROM articles a JOIN authors au ON au.id = a.author_id
WHERE au.country = 'GB' AND a.status = 'published' ORDER BY a.id LIMIT 10;
```

```
 Limit  (cost=0.72..7.85 rows=10 width=8) (actual time=351.569..351.570 rows=0.00 loops=1)
   ->  Nested Loop  (cost=0.72..64271.03 rows=90140 width=8) (actual time=351.568..351.569 rows=0.00 loops=1)
         ->  Index Scan using articles_pkey on articles a  (cost=0.42..38688.43 rows=901400 width=16) (actual time=0.042..174.414 rows=900000.00 loops=1)
               Filter: (status = 'published'::text)
         ->  Memoize  (cost=0.30..0.32 rows=1 width=8) (actual time=0.000..0.000 rows=0.00 loops=900000)
               Hits: 891000  Misses: 9000
               ->  Index Scan using authors_pkey on authors au  (cost=0.29..0.31 rows=1 width=8) (actual time=0.001..0.001 rows=0.00 loops=9000)
                     Filter: (country = 'GB'::text)
 Execution Time: 351.672 ms
```

The outer scan is estimated well: 901,400 published articles, 900,000 actual. The
lowest wrong number is the inner scan's: it expected about 0.1 GB authors per
lookup (displayed rounded up to `rows=1`; 901,400 × 0.1 is the nested loop's
90,140) and found 0 in all 9,000 loops. The `Limit` costs 7.85 because the
planner expected to stop after the first ten of those 90,140 rows, in id order.
With none to find, it walked all 900,000 published articles. The estimate is
wrong because status and country are correlated across the join, which [Query
planner statistics](query-planner-statistics.md) explains. For GB drafts the
estimate is still wrong, by 10× the other way (about 10,000 against 100,000), but
the plan works out: the same shape found ten rows at once and took 0.2 ms.

**Spills in `BUFFERS`.** Sorting the whole table by title:

```sql
EXPLAIN (ANALYZE, COSTS OFF)
SELECT id, author_id, title FROM articles ORDER BY title;
--  Sort (actual time=1130.247..1308.935 rows=1000000.00 loops=1)
--    Sort Method: external merge  Disk: 40088kB
--    Buffers: shared hit=8872 read=1336 written=94, temp read=10013 written=10030
```

`temp written` is the spill. With `SET work_mem = '128MB'` it sorted in memory
(`quicksort  Memory: 71452kB`, no temp buffers) and took 3.2 to 3.3 s against 1.3
to 1.4 s for the spilled sort, in three runs each. A spill is a fact to check, not
proof of the cause.

### Find the bug

The nightly job that removes year-old drafts has become slow. (In this dataset
every row, draft or not, has a `published_at`.) The on-call engineer's runbook
step, run in `psql` against production:

```sql
EXPLAIN (ANALYZE, BUFFERS)
DELETE FROM articles
WHERE status = 'draft' AND published_at < now() - interval '1 year';
```

<details><summary>Answer</summary>

`ANALYZE` executes the statement. In autocommit mode, as `psql` runs by default,
the delete commits: on the table above (with "now" in December 2026) it removed
68,770 drafts, and the plan printed `Delete on articles (… rows=0.00 …)` above
the scan, a line that reads as if nothing happened. The runbook
deletes production data during working hours, before the job is due.

Fix: run it inside a transaction and roll it back, the approach the `EXPLAIN` docs
give for writes, or use plain `EXPLAIN` when estimates are enough.

```sql
BEGIN;
EXPLAIN (ANALYZE, BUFFERS)
DELETE FROM articles
WHERE status = 'draft' AND published_at < now() - interval '1 year';
ROLLBACK;
```

On 18.7, on a fresh copy of the table, the count of matching drafts was 68,770
before and after. The rolled-back version still does the real work and holds row
locks until `ROLLBACK`: an `UPDATE` of one of the drafts from another session
hit a 1 s `lock_timeout`. Run it where that is acceptable.

</details>

## Tradeoffs & when it's wrong

The decision: which view of a plan to trust for the question at hand.

**Plain `EXPLAIN`, for.** Instant, safe on any statement, and often enough to
spot a sequential scan on a big table or a join on an unindexed column.
**Against:** estimates only, so a misestimate cannot be seen.

**`EXPLAIN ANALYZE`, for.** The truth for one execution: real rows, loops, time
and buffers, so the bad node is found rather than argued about. **Against:** a
full execution, which writes if the statement writes, for one set of parameters,
one cache state and one machine. On development data it describes development
data; at production size the planner may choose another plan.

**Plans captured in production (`auto_explain`), for.** Real parameters, real
data, real cache. **Against:** the overhead and log volume of [finding slow
queries](finding-slow-queries.md), and only after the fact.

Recommendation, given those cases: `EXPLAIN (ANALYZE, BUFFERS)` for read queries
on a copy with production-sized data; plain `EXPLAIN`, or `ANALYZE` inside a
rolled-back transaction, for writes; `auto_explain` for queries that are slow
only in production.

### What would change the answer

- **Does the statement write, or call functions with side effects?** Then never
  run `ANALYZE` outside a transaction you roll back; start with plain `EXPLAIN`.
- **Is it slow only in production?** Then a development `EXPLAIN ANALYZE` answers
  a different question; capture the plan there with `auto_explain`, or run on a
  restored copy of production data.
- **Does it run for minutes, or lock rows others need?** Then plain `EXPLAIN`
  first: `ANALYZE` pays the full cost and holds the locks.
- **Does `pg_test_timing` show a slow clock on this host?** Then per-node timing
  inflates the numbers; use `TIMING OFF` and read rows and buffers. On the test
  machine (`tsc`, about 25 ns per reading) a 1,000,000-row count took 42–45 ms
  plain, 47 ms under `EXPLAIN ANALYZE`, 44–45 ms with `TIMING OFF`.

## Failure modes & operational cost

- **Executing a write by accident**, as in the Find the bug. Triggers fire too.
- **Forgetting `loops`.** A per-loop time looks small until multiplied by
  `loops`: 900,000 in the misestimate above.
- **Plans from small data.** A table of a thousand rows gets plans that say
  nothing about production; plans change with size and statistics.
- **Measuring the wrong time.** `Execution Time` is server work only. Network,
  driver decoding and the round trips of many small queries are not in it; see
  [Phase 4 — Measuring first: profiling](../../04-caching-and-performance/profiling.md).
- **Parameterized statements.** A query pasted with literal values gets a custom
  plan; the application's prepared statement may run a generic one ([Composite
  and partial indexes](composite-and-partial-indexes.md)).

Running cost: each `EXPLAIN ANALYZE` is one full execution of the statement,
plus instrumentation, on the database it runs against.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings, UTC):

- Every plan, buffer count and timing above, run in order on the setup shown; the
  misestimate and the GB-draft estimate (10,077 against 100,000) again on a second fresh cluster.
- `BUFFERS` included by default with `ANALYZE`; fractional actual rows; both listed in the 18 release notes.
- `enable_hashjoin = off`; the timing-overhead runs (single worker); `pg_test_timing` about 25 ns per loop.
- The Find the bug: drafts deleted by the bare form; unchanged count and a blocked `UPDATE` with `BEGIN`/`ROLLBACK`.
- `EXPLAIN` docs: statement executed under `ANALYZE`, the `BEGIN`/`ROLLBACK` approach, `TIMING` overhead.

Not checked:

- Why the in-memory sort was slower than the spilled one here. The data is in
  insertion order and the collation is `en_US.UTF-8`; either may matter.
- Which versions introduced `Memoize` and `Index Searches` (the 18 release notes
  list index lookup counts as new).
- The history in "Why it exists" is from memory; the Selinger DOI was not opened.

Candidate for `practiced`: the section build, reading the plans of three slow
queries before and after each fix.

## Sources

- [PostgreSQL 18 — Using `EXPLAIN`](https://www.postgresql.org/docs/18/using-explain.html)
- [PostgreSQL 18 — `EXPLAIN`](https://www.postgresql.org/docs/18/sql-explain.html)
- [PostgreSQL 18 — Planner method configuration (`enable_*`)](https://www.postgresql.org/docs/18/runtime-config-query.html)
- [PostgreSQL 18 — `pg_test_timing`](https://www.postgresql.org/docs/18/pgtesttiming.html)
- [PostgreSQL 18 — Release notes (`BUFFERS` default, fractional rows)](https://www.postgresql.org/docs/18/release-18.html)
- [Selinger et al., "Access path selection in a relational database management system", SIGMOD 1979](https://doi.org/10.1145/582095.582099)
