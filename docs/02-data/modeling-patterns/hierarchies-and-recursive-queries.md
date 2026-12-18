---
title: Hierarchies, graphs, and recursive queries in SQL
phase: 02-data
section: modeling-patterns
status: learning
updated: 2026-12-17
---

## What it is

A hierarchy is rows that contain other rows: categories, folders, an org chart,
a comment thread. SQL tables are flat, so the tree has to be encoded. There are
four common encodings, and each makes different operations cheap:

- **Adjacency list.** Each row stores its `parent_id`. Inserting a node or moving
  a subtree writes one row. Reading a subtree or a node's ancestors needs
  `WITH RECURSIVE`: a query that runs its recursive part again on the rows the
  previous step produced, until a step produces none. One query, but one index
  probe per node visited. Nothing stops a cycle: a node moved under its own
  descendant is a valid foreign key.
- **Materialized path.** Each row stores the ids of its ancestors as a path,
  `1.2.10`. A subtree is every path with that prefix and the ancestors are in the
  row. PostgreSQL's `ltree` extension gives the type, the `<@` (is descendant
  of) and `@>` (is ancestor of) operators, and a GiST index for them. Moving a
  subtree rewrites the path of every node in it.
- **Nested sets.** Number the nodes in a depth-first walk, giving each a `lft` on
  the way in and a `rgt` on the way out. A node's subtree is every node whose
  `lft` lies between its `lft` and `rgt`: one range scan. An insert or a move
  renumbers every node to its right, and its ancestors.
- **Closure table.** A second table with one row per (ancestor, descendant) pair,
  each node paired with itself at depth 0. Subtree and ancestors are each one
  index lookup. It holds as many rows as the sum of every node's depth plus
  one, and a move deletes and inserts a row per (moved node, outside ancestor)
  pair.

Path, nested sets and closure are all derived from the parent relation: copies
kept for faster reads, with the maintenance cost of any denormalization
([Relational modeling](../relational-fundamentals/relational-modeling.md)). A row
with several parents makes the data a graph. Adjacency (an edge table) and a
recursive query still work, with cycle detection required; paths and nested sets
do not apply. When a graph database fits better is
[Key-value, wide-column, time-series, graph databases](../beyond-relational/datastore-families.md).
The other CTE forms are [Joins, window functions, CTEs](../relational-fundamentals/sql-beyond-crud.md).

## Why it exists (what came before)

SQL-92 had no recursion, so a subtree needed one query per level, or a fixed
number of self-joins. Celko's nested sets and materialized paths encode the tree
so that one non-recursive query reads it. Oracle offered `CONNECT BY`, and
SQL:1999 standardized recursive common table expressions, which made the
adjacency list readable in one statement. Closure tables trade storage for the
same effect. This history is from memory.

## Smallest example

PostgreSQL 18.7, one fresh database with the `ltree` extension. A tree of 50,000
nodes, 8 children per node, depth 0 to 6, with all four encodings derived from
`parent_id`:

```sql
CREATE EXTENSION ltree;
CREATE TABLE nodes (
  id        bigint PRIMARY KEY,
  parent_id bigint REFERENCES nodes,
  name      text NOT NULL
);
CREATE INDEX ON nodes (parent_id);
INSERT INTO nodes SELECT i, CASE WHEN i > 1 THEN (i - 2) / 8 + 1 END, 'node ' || i
FROM generate_series(1, 50000) i;

ALTER TABLE nodes ADD COLUMN path ltree;                      -- materialized path
WITH RECURSIVE t AS (
  SELECT id, text2ltree(id::text) AS path FROM nodes WHERE parent_id IS NULL
  UNION ALL
  SELECT n.id, t.path || n.id::text FROM nodes n JOIN t ON n.parent_id = t.id
)
UPDATE nodes SET path = t.path FROM t WHERE nodes.id = t.id;
CREATE INDEX ON nodes USING gist (path);

CREATE TABLE node_closure (                                   -- closure table
  ancestor   bigint NOT NULL REFERENCES nodes,
  descendant bigint NOT NULL REFERENCES nodes,
  depth      int    NOT NULL,
  PRIMARY KEY (ancestor, descendant)
);
CREATE INDEX ON node_closure (descendant);
INSERT INTO node_closure
SELECT a::text::bigint, n.id, nlevel(n.path) - i
FROM nodes n, unnest(string_to_array(ltree2text(n.path), '.')) WITH ORDINALITY AS u(a, i);
--  INSERT 0 307202

ALTER TABLE nodes ADD COLUMN lft int, ADD COLUMN rgt int;     -- nested sets
WITH RECURSIVE t AS (
  SELECT id, 0 AS depth FROM nodes WHERE parent_id IS NULL
  UNION ALL
  SELECT n.id, t.depth + 1 FROM nodes n JOIN t ON n.parent_id = t.id
) SEARCH DEPTH FIRST BY id SET ord,
pre AS (SELECT id, depth, row_number() OVER (ORDER BY ord) AS p FROM t),
sz AS (SELECT ancestor AS id, count(*) AS size FROM node_closure GROUP BY ancestor)
UPDATE nodes SET lft = 2 * pre.p - pre.depth - 1, rgt = 2 * pre.p - pre.depth + 2 * sz.size - 2
FROM pre JOIN sz USING (id) WHERE nodes.id = pre.id;
CREATE INDEX ON nodes (lft);
CREATE INDEX ON nodes (rgt);
VACUUM ANALYZE nodes, node_closure;
```

`SEARCH DEPTH FIRST BY id SET ord` adds a column that sorts the rows in
depth-first order. Node 10's subtree, four ways (4,681 rows each):

```sql
WITH RECURSIVE sub AS (
  SELECT id FROM nodes WHERE id = 10
  UNION ALL
  SELECT n.id FROM nodes n JOIN sub ON n.parent_id = sub.id
) SELECT id FROM sub;
SELECT id FROM nodes WHERE path <@ (SELECT path FROM nodes WHERE id = 10);
SELECT c.id FROM nodes c JOIN nodes p ON c.lft BETWEEN p.lft AND p.rgt WHERE p.id = 10;
SELECT descendant FROM node_closure WHERE ancestor = 10;
```

Node 10 moved under node 3, four ways. For the timings below, each encoding's
statements ran in a transaction of their own, rolled back:

```sql
BEGIN;
UPDATE nodes SET parent_id = 3 WHERE id = 10;                                 -- 1 row
UPDATE nodes SET path = (SELECT path FROM nodes WHERE id = 3) || subpath(path, 2)
WHERE path <@ '1.2.10';                                                       -- 4,681 rows
DELETE FROM node_closure                                                      -- 9,362 rows
WHERE descendant IN (SELECT descendant FROM node_closure WHERE ancestor = 10)
  AND ancestor NOT IN (SELECT descendant FROM node_closure WHERE ancestor = 10);
INSERT INTO node_closure (ancestor, descendant, depth)                        -- 9,362 rows
SELECT a.ancestor, d.descendant, a.depth + d.depth + 1
FROM node_closure a, node_closure d WHERE a.descendant = 3 AND d.ancestor = 10;
WITH m AS (SELECT s.lft AS l, s.rgt AS r, s.rgt - s.lft + 1 AS w, p.rgt AS p  -- 21,913 rows
           FROM nodes s, nodes p WHERE s.id = 10 AND p.id = 3)
UPDATE nodes SET
  lft = CASE WHEN lft BETWEEN m.l AND m.r THEN lft + m.p - m.r - 1
             WHEN lft > m.r AND lft < m.p THEN lft - m.w ELSE lft END,
  rgt = CASE WHEN rgt BETWEEN m.l AND m.r THEN rgt + m.p - m.r - 1
             WHEN rgt > m.r AND rgt < m.p THEN rgt - m.w ELSE rgt END
FROM m WHERE lft BETWEEN m.l AND m.p - 1 OR rgt BETWEEN m.l AND m.p - 1;
ROLLBACK;
```

Inserting a leaf under node 10 writes one row for adjacency and path (the path
is the parent's plus the new id); nested sets and the closure table need more:

```sql
BEGIN;
UPDATE nodes SET lft = CASE WHEN lft > p.r THEN lft + 2 ELSE lft END, rgt = rgt + 2
FROM (SELECT rgt AS r FROM nodes WHERE id = 10) p WHERE rgt >= p.r;           -- 45,320 rows
INSERT INTO nodes (id, parent_id, name, path, lft, rgt)
SELECT 60001, 10, 'new', path || '60001', rgt - 2, rgt - 1 FROM nodes WHERE id = 10;
INSERT INTO node_closure (ancestor, descendant, depth)                        -- 4 rows
SELECT ancestor, 60001, depth + 1 FROM node_closure WHERE descendant = 10
UNION ALL SELECT 60001, 60001, 0;
ROLLBACK;
```

After each write, the subtree counts matched across the encodings it changed.

| Operation | Adjacency | Path (`ltree`) | Nested sets | Closure |
|---|---|---|---|---|
| Subtree of node 10 (4,681 rows) | 6.9 ms, 10,129 buffers | 0.50 ms, 192 | 0.50 ms, 103 | 0.29 ms, 21 |
| Ancestors of node 50000 (7 rows) | 0.024 ms | 0.043 ms | 1.2 ms, 309 buffers | 0.007 ms |
| Insert a leaf | 0.17 ms, 1 row | 0.19 ms, 1 row | 487 ms, 45,321 rows | 0.32 ms, 5 rows |
| Move node 10 under node 3 | 0.18 ms, 1 row | 65 ms, 4,681 rows | 241 ms, 21,913 rows | 122 ms, 18,724 rows |

Setup: one machine, Unix socket, default settings. Reads: median of seven
`EXPLAIN (ANALYZE, BUFFERS, TIMING OFF)` execution times. Writes: median of five
runs timed around the statements from psycopg, each rolled back and followed by
`VACUUM`. All four encodings live in one `nodes` table with five indexes, so
every updated row also maintained the other encodings' indexes (not measured
apart). For depth-first display order, `ORDER BY path` is cheap, but
`ltree` compares labels as text: `SELECT id FROM nodes WHERE parent_id = 13 ORDER
BY path` returned 100 to 105, then 98 and 99. Pad the labels to one width, or
order with `SEARCH DEPTH FIRST` instead.

**Cycles.** Moving node 10 under its own child 74 is accepted by the foreign key.
A recursive query then needs a guard. The `CYCLE` clause marks a row whose `id`
already appears on its path, and does not recurse from it:

```sql
BEGIN;
UPDATE nodes SET parent_id = 74 WHERE id = 10;
WITH RECURSIVE sub AS (
  SELECT id FROM nodes WHERE id = 10
  UNION ALL
  SELECT n.id FROM nodes n JOIN sub ON n.parent_id = sub.id
) CYCLE id SET is_cycle USING visited
SELECT count(*) FILTER (WHERE NOT is_cycle) AS nodes, count(*) FILTER (WHERE is_cycle) AS cycles FROM sub;
--  nodes | cycles
--   4681 |      1
WITH RECURSIVE sub AS (
  SELECT id, 0 AS depth FROM nodes WHERE id = 10
  UNION ALL
  SELECT n.id, sub.depth + 1 FROM nodes n JOIN sub ON n.parent_id = sub.id WHERE sub.depth < 3
) SELECT count(*), max(depth) FROM sub;
--  594 | 3
ROLLBACK;
```

The depth limit stopped too, but returned 594 rows where the tree has 585 nodes
to depth 3: node 10 and its children came round again. The same query with no
guard was still running when a 3 s `statement_timeout` cancelled it.

Preventing cycles at write time takes more than a check. Two sessions at read
committed each checked that the new parent was outside the moved node's subtree,
then moved: S1 moved 3 under 10 while S2 moved 2 under 18. Both checks passed,
both committed, and nodes 2 and 3 were left in a cycle. At serializable, S2's
`COMMIT` failed with `40001`. With `pg_advisory_xact_lock(42)` taken first by
every move, S2 waited, then its check saw S1's move and refused.

### Find the bug

The shop shows breadcrumbs above each category page. Categories are an adjacency
list like `nodes`, and admins re-parent them from a back-office screen.

```sql
WITH RECURSIVE crumbs AS (
  SELECT id, parent_id, name, 0 AS depth FROM nodes WHERE id = 50000
  UNION
  SELECT p.id, p.parent_id, p.name, c.depth + 1
  FROM nodes p JOIN crumbs c ON p.id = c.parent_id
)
SELECT string_agg(name, ' > ' ORDER BY depth DESC) FROM crumbs;
--  node 1 > node 2 > node 13 > node 98 > node 782 > node 6250 > node 50000
```

<details><summary>Answer</summary>

It does not stop if the ancestors form a cycle. `UNION` discards a row only if
an identical row was already produced, and `depth` makes every lap around a cycle
a new row. After `UPDATE nodes SET parent_id = 6250 WHERE id = 13` (an admin
moving a category under its own descendant), the query was still running when a
5 s `statement_timeout` cancelled it. The page's tests, on a tree without cycles,
pass.

Fix: detect the cycle with the `CYCLE` clause, and drop the repeated row:

```sql
WITH RECURSIVE crumbs AS (
  SELECT id, parent_id, name, 0 AS depth FROM nodes WHERE id = 50000
  UNION ALL
  SELECT p.id, p.parent_id, p.name, c.depth + 1
  FROM nodes p JOIN crumbs c ON p.id = c.parent_id
) CYCLE id SET is_cycle USING visited
SELECT string_agg(name, ' > ' ORDER BY depth DESC) FROM crumbs WHERE NOT is_cycle;
--  node 13 > node 98 > node 782 > node 6250 > node 50000
```

It returned in 0.46 ms with the cycle in place. The breadcrumb is now short of the
root, which is the data's fault; `bool_or(is_cycle)` over the same CTE returned
true, so the page can log it. On the tree without the cycle the result is
unchanged.

</details>

## Tradeoffs & when it's wrong

**The case for an adjacency list.** One fact per row, the parent, so there is
nothing to keep in step; an insert or a move writes one row. A recursive query
reads any subtree or ancestor chain. **Against:** a large
subtree costs a probe per node (6.9 ms for 4,681 nodes here, 14 to 24 times the
others), every reader needs a cycle guard, and moves must be serialized to stay
acyclic.

**The case for a materialized path.** The subtree and the ancestors come from
one indexed column, and sorting by a padded path gives depth-first order.
**Against:** a move rewrites the whole subtree's paths, the path is a copy of
the parent chain that can drift from `parent_id`, and labels sort as text.

**The case for nested sets.** Subtree reads are one range scan and need no
extension. **Against:** an insert near the left of the tree renumbered 45,320 of
50,000 rows here, so an insert locks most of the table's rows. Two concurrent
inserts at read committed in different subtrees: the second waited for the
first, then shifted using a boundary it read before the first committed, and the
numbering had duplicate values afterwards (100,002 distinct bounds for 50,002
nodes). With an advisory lock serializing the inserts, the count was right.
Ancestor queries scan a range (1.2 ms here, against 0.007 ms for a closure table).

**The case for a closure table.** The fastest reads in both directions, plain
b-tree indexes, and concurrent inserts in different subtrees did not wait for
each other. **Against:** storage of each node's depth plus one, summed
(307,202 rows for 50,000 nodes), moves that rewrite the subtree times its
ancestors, and a second table to maintain in the same transaction as every
change to `parent_id`.

Recommendation, given those cases: start with an adjacency list and
`WITH RECURSIVE`, with a `CYCLE` guard and serialized moves. Add a path or a
closure table, maintained in the same transaction, when measured reads of large
subtrees or ancestor chains are on a hot path. Use nested sets only for trees
that are read constantly and rebuilt in bulk, never edited online.

### What would change the answer

- **How often does the tree change, and by whom?** A taxonomy edited weekly can
  carry any derived encoding; comments added every second rule out nested sets,
  whose inserts lock most of the rows.
- **Are subtree moves common and large?** Then the adjacency list, which moves
  any subtree by writing one row. If moves are rare or the subtrees small, a path
  or closure table rewriting the subtree is affordable.
- **Do hot reads need whole subtrees or ancestor chains of thousands of nodes?**
  Then a closure table or a path index. If they read a node's children, or the
  trees are small, the adjacency list's recursive query is enough.
- **Can a node have more than one parent?** Then it is a graph: an edge table
  with a recursive query and cycle detection, or a graph database. If not, every
  encoding here applies.
- **Must the tree be read in depth-first display order** (a comment thread)?
  For long threads, store a path with padded labels and sort with `ORDER BY`. For
  short ones, `SEARCH DEPTH FIRST` over the adjacency list needs no stored column.

## Failure modes & operational cost

- **Cycles.** A move under a descendant, or two concurrent moves, leave a loop
  the foreign key accepts. An unguarded recursive query then runs until a timeout.
- **A depth limit as the only guard** stops the query but returns repeated rows.
- **Drift.** A path, nested-set numbers or closure rows not updated with
  `parent_id` (a script, a bulk load) give wrong subtrees with no error; compare
  them against a recursive query on a schedule.
- **Unpadded `ltree` labels** sort `100` before `98`.
- **Nested-set writes** lock most of the rows and, unserialized, corrupt the
  numbering.

Running cost: an adjacency list costs one index on `parent_id`. Each derived
encoding adds its index, its write amplification on moves, and the code or
triggers that keep it in step.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings,
ltree 1.3):

- Every SQL block in order with the results shown; the timings and row counts in the table, setup as stated under it.
- `ORDER BY path` on node 13's children (100–105 before 98, 99).
- Two-session runs (psycopg 3.3.10): concurrent moves (cycle at read committed, `40001` at serializable, wait then refusal with an advisory lock); concurrent nested-set inserts (wait, then duplicate bounds; correct with an advisory lock); concurrent closure inserts (no wait).
- The Find the bug: the cycle, the 5 s timeout, the fix and `bool_or(is_cycle)`.

Not checked:

- `CYCLE` and `SEARCH` arrived in PostgreSQL 14, as I understand it; on older
  versions, track the path in an array and test `id = ANY(path)`.
- A text path with `LIKE 'prefix%'` and a b-tree index (`text_pattern_ops`)
  instead of `ltree`; triggers that maintain a closure table.
- How memory or temp files grow while an unguarded recursive query runs without
  a timeout; the history in "Why it exists".

Candidate for `practiced`: a comment thread stored as adjacency plus path, with a
move endpoint, cycle refusal under concurrency, and the read timings recorded.

## Sources

- [PostgreSQL 18 — `WITH` queries (recursive, `SEARCH`, `CYCLE`)](https://www.postgresql.org/docs/18/queries-with.html)
- [PostgreSQL 18 — `ltree`](https://www.postgresql.org/docs/18/ltree.html)
- [PostgreSQL 18 — Advisory locks](https://www.postgresql.org/docs/18/explicit-locking.html#ADVISORY-LOCKS)
- Joe Celko, *Trees and Hierarchies in SQL for Smarties*, 2nd ed. (Morgan Kaufmann, 2012)
