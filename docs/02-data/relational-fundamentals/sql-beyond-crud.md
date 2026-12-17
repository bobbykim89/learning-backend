---
title: SQL beyond CRUD
phase: 02-data
section: relational-fundamentals
status: learning
updated: 2026-12-17
---

## What it is

CRUD by key reads or writes one row at a time. The rest of SQL answers questions
about sets of rows in one statement, next to the data:

- **Joins** combine rows from several tables by a condition. An inner join keeps
  only matched rows. A `LEFT JOIN` keeps every row of the left table and fills the
  right side with nulls where nothing matches, so conditions on the right table
  belong in its `ON` clause. "Rows with no match" is an anti-join, written
  `NOT EXISTS`.
- **Aggregates with `GROUP BY`** collapse each group to one row: `count`, `sum`,
  `max`, `bool_or`, `json_agg`. `HAVING` filters groups; `count(*) FILTER (WHERE …)`
  counts a subset; `count(col)` skips nulls. Grouping by a primary key lets the
  query select that table's other columns.
- **Window functions** compute over rows related to the current row without
  collapsing them: `row_number()`, `rank()`, `lag()`, a running `sum()`.
  `PARTITION BY` sets the group and `ORDER BY` the order inside it.
- **Common table expressions** (`WITH name AS (…)`) name a subquery so a query
  reads top to bottom. On PostgreSQL 18, with the example tables below, a CTE
  referenced once and without side effects was folded into the main query: a
  filter on `id` outside it became an index scan on the primary key. `AS
  MATERIALIZED` computed the CTE on its own first, and the filter ran over it.
  `WITH RECURSIVE` walks trees; that is
  [Hierarchies and recursive queries](../modeling-patterns/hierarchies-and-recursive-queries.md).
- **`LATERAL`** lets a subquery in `FROM` refer to columns of the tables before
  it, so it is evaluated as if once per outer row: the latest three articles *per
  author*, or a count per article. When the subquery is a plain filter the
  planner may turn it into an ordinary join, while a `LIMIT` or aggregate inside
  it keeps it per row.

The decision this topic bears on: compute an answer in one query, or fetch rows
with several simple queries and stitch them together in code. The worst form of
the second, one query per row, is
[The N+1 problem](../orms-and-access-layers/n-plus-one.md). Milder forms are one
batched query per table, joined in code, and fetching rows only to count or sort
them in code.

## Why it exists (what came before)

SQL was designed as a language over sets: joins, grouping and aggregates were in
it from the start, and the explicit `JOIN … ON` and `LEFT JOIN` syntax arrived
with SQL-92. Common table expressions, recursive queries and `LATERAL` came in
SQL:1999, and window functions in SQL:2003, which is why older tutorials and
older ORMs rarely use them.

ORMs taught a generation to navigate an object graph in code instead: the author,
then `author.articles`, then each article's comments, a query per step, with
grouping, ranking and "latest per group" done in loops over fetched rows.

## Smallest example

A content schema, run on PostgreSQL 18.7. The foreign keys are indexed; the
revision index also serves "latest revision per article".

```sql
CREATE TABLE authors (id bigint PRIMARY KEY, name text NOT NULL);
CREATE TABLE articles (
  id           bigint PRIMARY KEY,
  author_id    bigint NOT NULL REFERENCES authors,
  title        text   NOT NULL,
  published_at timestamptz
);
CREATE INDEX articles_author_id_idx ON articles (author_id);
CREATE TABLE revisions (
  id         bigint      PRIMARY KEY,
  article_id bigint      NOT NULL REFERENCES articles,
  body       text        NOT NULL,
  created_at timestamptz NOT NULL
);
CREATE INDEX revisions_article_latest_idx ON revisions (article_id, created_at DESC);

INSERT INTO authors VALUES (1, 'Ana'), (2, 'Ben'), (3, 'Cy');
INSERT INTO articles VALUES
  (10, 1, 'Indexes 101', '2026-12-01'), (11, 1, 'Why 3NF', '2026-12-10'),
  (12, 1, 'Draft on MVCC', NULL),       (13, 2, 'Upserts', '2026-12-05');
INSERT INTO revisions VALUES
  (100, 10, 'v1', '2026-11-30'), (101, 10, 'v2', '2026-12-02'),
  (102, 11, 'v1', '2026-12-09'), (103, 13, 'v1', '2026-12-04'),
  (104, 13, 'v2', '2026-12-06'), (105, 13, 'v3', '2026-12-07');
```

Published articles per author, including authors with none. The condition sits
in `ON`, and `count(ar.id)` counts only matched rows:

```sql
SELECT au.name, count(ar.id) AS published
FROM authors au
LEFT JOIN articles ar ON ar.author_id = au.id AND ar.published_at IS NOT NULL
GROUP BY au.id
ORDER BY au.name;
--  Ana | 2
--  Ben | 1
--  Cy  | 0
```

The latest revision of each article, with a window function. The `id` breaks ties
between revisions with the same timestamp, so "latest" has one answer:

```sql
SELECT article_id, body
FROM (
  SELECT r.*, row_number() OVER (
           PARTITION BY article_id ORDER BY created_at DESC, id DESC) AS rn
  FROM revisions r
) ranked
WHERE rn = 1
ORDER BY article_id;
--  10 | v2
--  11 | v1
--  13 | v3
```

A CTE feeding two windows: each article's revision count, its rank within its
author, and the author's total, in one pass:

```sql
WITH revision_counts AS (
  SELECT ar.author_id, ar.title, count(r.id) AS revisions
  FROM articles ar
  LEFT JOIN revisions r ON r.article_id = ar.id
  GROUP BY ar.id
)
SELECT author_id, title, revisions,
       rank() OVER (PARTITION BY author_id ORDER BY revisions DESC) AS rank_in_author,
       sum(revisions) OVER (PARTITION BY author_id) AS author_total
FROM revision_counts
ORDER BY author_id, rank_in_author, title;
--  1 | Indexes 101   | 2 | 1 | 3
--  1 | Why 3NF       | 1 | 2 | 3
--  1 | Draft on MVCC | 0 | 3 | 3
--  2 | Upserts       | 3 | 1 | 3
```

Each author's most recent published article, with `LATERAL`. `LEFT JOIN … ON
true` keeps Cy, who has none:

```sql
SELECT au.name, recent.title
FROM authors au
LEFT JOIN LATERAL (
  SELECT title
  FROM articles
  WHERE author_id = au.id AND published_at IS NOT NULL
  ORDER BY published_at DESC
  LIMIT 1
) recent ON true
ORDER BY au.name;
--  Ana | Why 3NF
--  Ben | Upserts
--  Cy  |
```

### Find the bug

An author's dashboard lists their articles, each with its number of revisions
and comments. Comments arrive with this table:

```sql
CREATE TABLE comments (
  id         bigint PRIMARY KEY,
  article_id bigint NOT NULL REFERENCES articles,
  body       text   NOT NULL
);
CREATE INDEX comments_article_id_idx ON comments (article_id);
INSERT INTO comments VALUES
  (1, 10, 'Nice'), (2, 10, 'Typo in para 2'), (3, 10, 'Thanks'), (4, 12, 'When?');

SELECT ar.id, ar.title, count(r.id) AS revisions, count(c.id) AS comments
FROM articles ar
LEFT JOIN revisions r ON r.article_id = ar.id
LEFT JOIN comments c ON c.article_id = ar.id
WHERE ar.author_id = $1
GROUP BY ar.id
ORDER BY ar.id;
```

<details><summary>Answer</summary>

Revisions and comments are two independent one-to-many relations, and joining
both to the article produces every combination of them before grouping. Article
10 has 2 revisions and 3 comments, so the join made 6 rows for it, and both counts
came out as 6. An article with no rows in one of the two relations counts
correctly, which is why a small test passes. On PostgreSQL 18.7, for author 1:

```
 10 | Indexes 101   | 6 | 6     (should be 2 and 3)
 11 | Why 3NF       | 1 | 0
 12 | Draft on MVCC | 0 | 1
```

Fix: aggregate each relation on its own, then attach the results. A subquery
with an aggregate and no `GROUP BY` returns exactly one row, so `CROSS JOIN
LATERAL` keeps every article:

```sql
SELECT ar.id, ar.title, r.revisions, c.comments
FROM articles ar
CROSS JOIN LATERAL (SELECT count(*) AS revisions FROM revisions WHERE article_id = ar.id) r
CROSS JOIN LATERAL (SELECT count(*) AS comments FROM comments WHERE article_id = ar.id) c
WHERE ar.author_id = $1
ORDER BY ar.id;
```

It returned 2 and 3 for article 10, and the same counts as before for 11 and 12.
`count(DISTINCT r.id)` and `count(DISTINCT c.id)` also gave the right numbers,
but they still build the product first (20 revisions and 200 comments is 4,000
rows for one article), and the trick does not extend to `sum`, where two equal
amounts are not duplicates.

</details>

## Tradeoffs & when it's wrong

**The case for one query.** One round trip, whatever the row count. The planner
chooses join order and algorithms from statistics, and chooses again as the data
grows. An aggregate returns one row per group instead of shipping every row to be
counted. One statement also reads one snapshot. Several statements under read
committed, the PostgreSQL default, each take their own: on PostgreSQL 18.7, a
count returned 1, another session committed an insert, and the next query in the
same transaction listed 2 rows. Under repeatable read it listed 1.

**The case for several queries stitched in code.** Each query is small, uses an
obvious index, and is reused by many callers; a GraphQL server resolves fields
this way, one batched query per entity type
([Phase 5 — GraphQL](../../05-api-design/graphql-basics.md)). A flat join repeats
the parent's columns on every child row and multiplies with each further
one-to-many relation, the Find the bug, while one query per relation returns each
row once. A large query concentrates risk: one bad row estimate can spoil the
whole plan, and planning itself changes with size. PostgreSQL 18 defaults
`join_collapse_limit` to 8, beyond which explicit joins are not all reordered,
and `geqo_threshold` to 12, from which a genetic search replaces the exhaustive
one. And a team that reads TypeScript better than SQL reviews the code version
more reliably.

The cases meet in the middle. Stitching in code is fine at a fixed number of
queries, one per relation, batched by key (`WHERE article_id = ANY($1)`); it is
wrong when the count of queries grows with the rows.

Recommendation, given those cases: answers that are one result set (a report,
counts, rankings, latest per group, a filtered list) are one query. Nested shapes
with several one-to-many children are one batched query per relation, or one
query that aggregates each child set separately. Per-row queries in a loop are
never the answer.

### What would change the answer

- **Does each parent carry two or more one-to-many relations** (revisions and
  comments, tags and authors)? Then do not flat-join them together: aggregate
  each in its own subquery, or fetch each with its own batched query.
- **Must the numbers agree with each other** (a total and its rows, a count and a
  list)? Then one statement, or several inside one repeatable-read transaction:
  separate read-committed queries can disagree.
- **Is the result an aggregate over many rows** (counts, sums, latest per group)?
  Then compute it in SQL; fetching the rows moves all of them to produce a few
  numbers.
- **Is each round trip expensive** (the database in another zone or region)?
  Then collapse to one query or a fixed few batched ones; per-row loops cost the
  most here.
- **Are the pieces fetched by independent resolvers that many screens reuse?**
  Then per-entity batched queries compose better than a bespoke query per screen;
  keep bespoke single queries for reports and the hottest pages.

## Failure modes & operational cost

- **Fan-out.** The Find the bug: joined one-to-many relations multiply each other.
- **A `WHERE` that undoes a `LEFT JOIN`.** Moving `ar.published_at IS NOT NULL`
  from `ON` to `WHERE` dropped Cy from the first query: his null row failed the
  filter, which made it an inner join.
- **`count(*)` over a `LEFT JOIN`.** It counts the null-filled row, so Cy, with no
  articles, showed 1.
- **`NOT IN` with a null.** `id NOT IN (subquery)` returned no rows at all once
  the subquery produced one null; `NOT EXISTS` returned Cy as expected.
- **Ties in a window.** Without a unique last key in the window's `ORDER BY`,
  which tied row gets `row_number() = 1` is not specified.
- **A plan that goes wrong.** A big query is only as fast as its worst estimate;
  reading the plan is [Reading `EXPLAIN ANALYZE`](../performance/explain-analyze.md)
  and fixing estimates is [Query planner statistics](../performance/query-planner-statistics.md).

Running cost: SQL becomes code the team must read, review and test against a real
database. A bespoke query per screen multiplies the queries to keep indexed as
the schema changes.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings):

- The schema, every query and output above, the Find the bug (6 and 6) and its fix (2 and 3), and the `count(DISTINCT …)` variant.
- `LATERAL` plans: a plain filter became a `Hash Join`; with `count(*)` or `LIMIT 1` inside, a `Nested Loop`.
- The CTE inlining and `MATERIALIZED` plans; `join_collapse_limit` 8, `from_collapse_limit` 8, `geqo_threshold` 12 by `SHOW`; their meaning from the PostgreSQL 18 docs.
- The `LEFT JOIN`/`WHERE`, `count(*)` and `NOT IN` traps, as described.
- Read committed against repeatable read for two queries around a concurrent insert (psycopg 3.3.10, two connections).

Not checked:

- The SQL standard years (SQL-92, SQL:1999, SQL:2003) and the ORM history are from memory.
- Which PostgreSQL version first inlined CTEs, and which added `LATERAL` and window functions.
- Tie order in `row_number()` was not reproduced; the claim rests on rows being unordered without `ORDER BY`.

Candidate for `practiced`: the section build's report, written as one query, and
the same report written as stitched queries, with both results compared.

## Sources

- [PostgreSQL 18 — Joins between tables](https://www.postgresql.org/docs/18/tutorial-join.html)
- [PostgreSQL 18 — Table expressions (`FROM`, `LATERAL`, `GROUP BY`)](https://www.postgresql.org/docs/18/queries-table-expressions.html)
- [PostgreSQL 18 — Window functions tutorial](https://www.postgresql.org/docs/18/tutorial-window.html)
- [PostgreSQL 18 — `WITH` queries](https://www.postgresql.org/docs/18/queries-with.html)
- [PostgreSQL 18 — Aggregate functions and `FILTER`](https://www.postgresql.org/docs/18/sql-expressions.html#SYNTAX-AGGREGATES)
- [PostgreSQL 18 — Transaction isolation (read committed snapshots)](https://www.postgresql.org/docs/18/transaction-iso.html)
- [PostgreSQL 18 — Query planning settings](https://www.postgresql.org/docs/18/runtime-config-query.html)
