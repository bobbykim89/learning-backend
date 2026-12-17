---
title: Query planner statistics
phase: 02-data
section: performance
status: learning
updated: 2026-12-16
---

## What it is

The planner prices each candidate plan, and the price depends mostly on one
number per node: how many rows it will produce (its **cardinality**). It gets
that number from statistics, not from the data.

**What is stored.** `pg_class` holds each table's row and page counts. `ANALYZE`
reads a random sample of each table and writes per-column statistics, readable
in the `pg_stats` view:

- `null_frac` and `n_distinct` (negative means a fraction of rows, `-1` unique);
- `most_common_vals` with `most_common_freqs`: the MCV list;
- `histogram_bounds`: values outside the MCV list, cut into equal-population
  buckets;
- `correlation`: how closely physical row order follows the column's order.

**How an estimate is made.** For `col = v`: if `v` is in the MCV list, its
frequency; if not, the frequency left over after the MCV list, shared equally
among the remaining distinct values. For ranges, the fraction of histogram
buckets covered. For several conditions, the selectivities are multiplied, as if
the columns were independent. For a join, the row counts and `n_distinct` of the
join columns on both sides.

**Who runs `ANALYZE`.** Autovacuum analyzes a table once the rows changed since
the last analyze exceed `autovacuum_analyze_threshold` (50) plus
`autovacuum_analyze_scale_factor` (0.1) times its row count. It does not process
temporary tables, and the docs say it does not analyze partitioned parents.

**The statistics target** sets the maximum length of the MCV list and the number
of histogram buckets, and the sample grows in proportion to it. The default is
`default_statistics_target` (100); `ALTER TABLE … ALTER COLUMN … SET STATISTICS n`
sets one column's target.

**Extended statistics** cover what per-column statistics cannot.
`CREATE STATISTICS` declares them on several columns, or on an expression, of
one table:

- `dependencies`: one column largely determines another; used for equality and
  `IN` conditions on constants;
- `ndistinct`: distinct counts of column combinations, for `GROUP BY` estimates;
- `mcv`: the most common value combinations.

Creating the object only records interest; `ANALYZE` fills it.

**Ways misestimates arise.** Cases 2, 3 and 5 are shown below; case 4 is the
misestimate in [Reading `EXPLAIN ANALYZE`](explain-analyze.md).

1. Stale statistics: a bulk change has not yet been analyzed.
2. Skew beyond the MCV list: a long tail gets one averaged estimate.
3. Correlated columns in one table, multiplied as if independent.
4. Correlation across a join, which no statistic describes.
5. Expressions with no statistics, which get a fixed default selectivity.
6. Parameters: a generic plan estimates for an unknown value ([Composite and
   partial indexes](composite-and-partial-indexes.md)).

## Why it exists (what came before)

Scanning the data to count rows at planning time would cost more than many
queries. System R's optimizer (1979) kept per-relation and per-index counts and
assumed uniform distributions and independent predicates; most of the work since
then has been on relaxing those two assumptions, first with histograms and
most-common-value lists for skew, later with multi-column statistics for
correlation. PostgreSQL added `CREATE STATISTICS` for the second.

## Smallest example

Setup: PostgreSQL 18.7, default settings, UTC. Starting state: a fresh database
with the `articles` table from [B-tree indexes](btree-indexes.md#smallest-example)
(first block) and the `authors` table and `articles_author_id_idx` from [Reading
`EXPLAIN ANALYZE`](explain-analyze.md#smallest-example) (setup block). Exact
estimates vary between `ANALYZE` runs, since each reads a new random sample.

**What `ANALYZE` stored, and the estimate it gives:**

```sql
SELECT n_distinct, most_common_vals, most_common_freqs
FROM pg_stats WHERE tablename = 'articles' AND attname = 'status';
--  2 | {published,draft} | {0.89953333,0.10046667}

EXPLAIN SELECT id FROM articles WHERE status = 'draft';
--  Seq Scan on articles … rows=100467   (1,000,000 × 0.1005; actual 100,000)
```

**Skew beyond the MCV list.** Tags, where tag *k* is about *1/k* as common as
the most popular one:

```sql
CREATE TABLE article_tags (
  article_id bigint NOT NULL,
  tag        text   NOT NULL,
  PRIMARY KEY (article_id, tag)
);
SELECT setseed(0.42);
INSERT INTO article_tags
SELECT DISTINCT a.id, 'tag-' || floor(exp(random() * ln(5000)))::int
FROM articles a, generate_series(1, 2) s;              -- 1,986,395 rows, 4,999 tags
CREATE INDEX article_tags_tag_idx ON article_tags (tag);
ANALYZE article_tags;

EXPLAIN SELECT article_id FROM article_tags WHERE tag = 'tag-150';
--  Bitmap Heap Scan on article_tags … rows=233     (actual 1,559)
EXPLAIN SELECT article_id FROM article_tags WHERE tag = 'tag-4000';
--  Bitmap Heap Scan on article_tags … rows=233     (actual 49)
```

The MCV list holds the 100 most common tags. Every other tag, `tag-150` and
`tag-4000` alike, gets the same share of what is left: 233 rows. `n_distinct`
came out at 4,019 against 4,999 real ones.

**Correlated columns in one table.** Every article by author 41 is a draft:

```sql
EXPLAIN SELECT id FROM articles WHERE author_id = 41 AND status = 'draft';
--  rows=10      (100 for the author × 0.10 for drafts; actual 100)

CREATE STATISTICS articles_author_status (dependencies) ON author_id, status FROM articles;
EXPLAIN SELECT id FROM articles WHERE author_id = 41 AND status = 'draft';
--  rows=10      (not yet: the object is empty)
ANALYZE articles;
--  pg_stats_ext.dependencies: {"2 => 3": 1.000000}   (author_id determines status)
EXPLAIN SELECT id FROM articles WHERE author_id = 41 AND status = 'draft';
--  rows=100
EXPLAIN SELECT id FROM articles WHERE author_id = 42 AND status = 'draft';
--  rows=100     (actual 0: author 42 writes only published articles)
DROP STATISTICS articles_author_status;
```

The dependency fixed the case that matches it and broke the opposite one: the
planner assumes the values given are compatible, as the docs say, and a
dependency cannot know that author 42 has no drafts.

**Expressions.** Conditions on an expression have no statistics until asked:

```sql
EXPLAIN SELECT id FROM articles WHERE lower(status) = 'draft';
--  rows=5000    (0.5% of the table, a fixed default; actual 100,000)
CREATE STATISTICS articles_lower_status ON (lower(status)) FROM articles;
ANALYZE articles;
EXPLAIN SELECT id FROM articles WHERE lower(status) = 'draft';
--  rows=101433
DROP STATISTICS articles_lower_status;
```

`lower(title) = 'article 42'` got the same 5,000 (actual 1). An expression index
also gives `ANALYZE` something to collect: with one on `lower(status)` and no
statistics object, the estimate after `ANALYZE` was 99,833.

**Across a join.** The 90,140-row guess for published articles by GB authors in
[Reading `EXPLAIN ANALYZE`](explain-analyze.md#smallest-example) is case 4: the
planner multiplied 10% GB authors by 90% published articles, and no `CREATE
STATISTICS` can span two tables. On a copy of `articles` with `country` stored in
it, the same condition was estimated at 89,119 rows, and at 1 once an `mcv`
statistics object on `(country, status)` existed and had been analyzed.

### Find the bug

Starting state: the end of the skew block above. The tag page for mid-popularity
tags got poor plans from the 233-row estimate, so this migration was written:

```sql
SET default_statistics_target = 1000;
ANALYZE article_tags;
```

Afterwards, `EXPLAIN` estimated `tag-150` at 1,443 rows and `tag-4000` at 93,
the MCV list held 1,000 tags, and the change was merged.

<details><summary>Answer</summary>

`SET` lasts for the migration's session. The column's own target is still the
default, so the next `ANALYZE` uses whatever default the session running it
has, and autovacuum runs with the server's 100. The fix lasts until the next
automatic analyze.

On 18.7, with `autovacuum_naptime` set to 1 s and the table's analyze threshold
lowered to 1,000 rows so autovacuum would run soon, inserting 2,000 rows
triggered an automatic analyze within seconds. The MCV list was back to 100
entries and `tag-150` back to 235 rows.

Fix: store the target on the column, where every `ANALYZE` finds it.

```sql
ALTER TABLE article_tags ALTER COLUMN tag SET STATISTICS 1000;
ANALYZE article_tags;
```

Applied after that revert, it gave 1,690 rows for `tag-150`; after another
automatic analyze, the list still held 1,000 entries and the estimate was 1,606.
It costs every analyze of this table more: 74 to 92 ms became 577 to 588 ms
here. Raising `default_statistics_target` in the server configuration would also
last, but would raise that cost for every column of every table.

</details>

## Tradeoffs & when it's wrong

The decision: when the plan is bad because an estimate is wrong, fix the
statistics, change the query or schema, or force the plan.

**Fix the statistics, for.** It fixes the cause, and the planner keeps adapting
as the data changes; a per-column target or one `CREATE STATISTICS` is a small,
reversible change. **Against:** it only covers what statistics can describe:
not correlation across tables, not expressions nobody declared, and
`dependencies` overestimates combinations that never occur. Each addition
lengthens `ANALYZE`, and the 18 release notes say `pg_upgrade` does not carry
extended statistics over.

**Change the query or schema, for.** Storing a column on the table that is
filtered, or splitting a query so no single guess decides everything, removes
the misestimate rather than tuning it. **Against:** more code or a denormalized
column to keep correct ([Relational
modeling](../relational-fundamentals/relational-modeling.md)), for one query's
sake.

**Force the plan, for.** `SET LOCAL enable_nestloop = off` inside one
transaction, a `MATERIALIZED` CTE, or a hint extension works today and can be
scoped to one query. **Against:** it freezes a choice that was right for today's
data, and nothing warns when it stops being right.

Recommendation, given those cases: first confirm the misestimate in the plan,
then fix the statistics when the correlation or skew lives in one table, and
change the schema or query when it crosses a join. Force a plan only as a dated,
temporary measure.

### What would change the answer

- **Are the correlated columns in the same table?** Then `CREATE STATISTICS` on
  them is the fix. If they are in two tables, no statistic helps: change the
  schema or the query.
- **Is the misestimated value in the long tail of a skewed column?** Then raise
  that column's target with `ALTER TABLE`. If the column is roughly uniform, a
  higher target buys only slower `ANALYZE`.
- **Is the table loaded or rewritten in bulk and queried straight away?** Then
  run `ANALYZE` as the load's last step; autovacuum waits for 10% of the rows
  to change, and never analyzes a temporary table.
- **Is the condition on an expression** (`lower(email)`, a JSON field)? Then
  declare statistics on the expression, or add an expression index if the query
  also needs one.
- **Do the values queried together sometimes contradict each other** (an author
  with no drafts)? Then `dependencies` will overestimate those cases; an `mcv`
  object can represent which combinations exist, if they fit in its list.

## Failure modes & operational cost

- **Statistics that revert**, as in the Find the bug, or after `pg_upgrade` for
  extended statistics.
- **Stale statistics after a load.** A table loaded and queried in the same job
  is planned on numbers from before the load.
- **Plan flips with no deploy.** An automatic analyze moves an estimate across a
  threshold and the plan changes, for better or worse. `auto_explain` shows the
  new plan ([Finding slow queries](finding-slow-queries.md)).
- **Over-confident dependencies**, as with author 42 above.
- **Partitioned tables.** Per the `ANALYZE` docs, autovacuum does not analyze the
  parent; run it by hand. Not tried here.

Running cost: autovacuum's analyze work and catalog space, both growing with
the targets and statistics objects you add.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings, UTC):

- Every estimate above, in order on the stated starting state; actual counts by `count(*)`.
- `dependencies` before and after `ANALYZE`; author 42 overestimated; expression statistics and an expression index.
- The denormalized copy: 89,119 rows without and 1 with `mcv` on `(country, status)`.
- The Find the bug: session target reverted by a real autovacuum analyze; the column target kept.
- ANALYZE time at targets 100 and 1000; a temporary table left unanalyzed by autovacuum.
- Defaults read from `pg_settings`: target 100, threshold 50, scale factor 0.1.
- PostgreSQL 18 docs: compatible-values assumption, `dependencies` limited to
  equality and `IN`, objects filled only by `ANALYZE`; release notes on `pg_upgrade`.

Not checked:

- The sample size formula (the docs say only that it is proportional to the target).
- Which versions introduced `CREATE STATISTICS`, the `mcv` kind and expression statistics.
- Autovacuum skipping partitioned parents: from the docs, not run.
- Planning-time cost of large targets on wide tables; here it stayed near 0.1 ms.
- The history in "Why it exists" is from memory.

Candidate for `practiced`: the section build, reproducing one misestimate and
correcting it.

## Sources

- [PostgreSQL 18 — Statistics used by the planner](https://www.postgresql.org/docs/18/planner-stats.html)
- [PostgreSQL 18 — Row estimation examples](https://www.postgresql.org/docs/18/row-estimation-examples.html)
- [PostgreSQL 18 — `CREATE STATISTICS`](https://www.postgresql.org/docs/18/sql-createstatistics.html)
- [PostgreSQL 18 — `ANALYZE`](https://www.postgresql.org/docs/18/sql-analyze.html)
- [PostgreSQL 18 — Routine vacuuming (autovacuum)](https://www.postgresql.org/docs/18/routine-vacuuming.html)
- [PostgreSQL 18 — Release notes (`pg_upgrade` and statistics)](https://www.postgresql.org/docs/18/release-18.html)
- [Selinger et al., "Access path selection in a relational database management system", SIGMOD 1979](https://doi.org/10.1145/582095.582099)
