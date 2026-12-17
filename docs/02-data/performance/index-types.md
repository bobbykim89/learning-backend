---
title: Other index types
phase: 02-data
section: performance
status: learning
updated: 2026-12-17
---

## What it is

PostgreSQL has several index structures (access methods). Each serves only the
operators in its **operator class**, so the choice follows from the operator the
query uses, not from the column's type. B-tree is the default and is covered in
[B-tree indexes](btree-indexes.md).

| Type | Structure | Serves | What it cannot do |
|---|---|---|---|
| **B-tree** | sorted keys | `=`, `<`, `>`, ranges, `ORDER BY`, uniqueness | membership inside a value |
| **Hash** | buckets of 32-bit hash codes | `=` only | ranges, ordering, uniqueness, several columns |
| **GIN** | inverted index: each element (array item, JSON key or value, word, trigram) with the list of rows holding it | `@>`, `?`, `&&`, `@@`, `LIKE '%x%'` via `pg_trgm` | ordering; it is costly to write |
| **GiST** | balanced tree whose entries are bounding predicates (a box, an enclosing range) | overlap `&&`, containment, nearest neighbour `ORDER BY <->`, `EXCLUDE` | it may be lossy, depending on the operator class; lossy matches are rechecked against the row |
| **BRIN** | one summary (min and max) per range of table pages | ranges on a column that follows the table's physical order | anything on a column that does not |

On PostgreSQL 18.7, `pg_indexam_has_property` reported that only B-tree supports
unique indexes, and that hash supports neither several columns nor ordering.
SP-GiST (quadtrees, radix tries) also ships with PostgreSQL and is not covered here;
extensions add more, such as the embedding indexes in [Vector
search](../beyond-relational/vector-search.md).

**Hash.** It stores a hash code, so its size does not depend on the key's length.
On 18.7, inserts into a table with a hash index wrote about twice the WAL of the
same inserts with none: changes to the index are WAL-logged like any other.

**GIN.** One row produces many entries, one per element, so inserts are slow. By
default (`fastupdate = on`) new entries go to a pending list, merged into the main
structure by vacuum or when the list passes `gin_pending_list_limit` (4 MB by
default on 18.7). Searches must scan that list too, and the insert that pushes it
over the limit pays for the merge. For `jsonb`, the default `jsonb_ops` indexes
keys and values and serves `@>`, `?`, `?|`, `?&`, `@?` and `@@`; `jsonb_path_ops`
is smaller and serves `@>`, `@?` and `@@` but not `?`. Full-text search over a
`tsvector` is GIN's other main use; see [Full-text
search](../beyond-relational/full-text-search.md).

**GiST.** Each internal entry covers everything below it, as a bounding box covers
its shapes, so a search descends only into subtrees whose bound can match. It is
the usual index behind `EXCLUDE` constraints (no two bookings of a room overlap).
For a plain scalar column inside one, such as `room_id WITH =`, it needs the
`btree_gist` extension: without it, 18.7 refused with `data type bigint has no default operator
class for access method "gist"`.

**BRIN.** A block range index stores, for each 128 table pages by default, the
smallest and largest value in them. A query reads the summaries and then every
page of each range that might match. It is tiny and works only where the column's
order follows the order rows were written in, as an append-only event time does.
`minmax_multi` and `bloom` operator classes cope with some disorder; both exist on
18.7 and were not tested.

## Why it exists (what came before)

A B-tree needs a total order: any two keys must compare as less, equal or greater.
Much data has none that helps. A list of tags, a JSON document, a stretch of time
or a point on a map has no single sort that groups "contains `postgres`" or
"overlaps 10:00–11:00" together.

POSTGRES was designed to let new types bring new access methods. Hellerstein,
Naughton and Pfeffer's Generalized Search Tree (1995) made that one framework: a
balanced tree whose keys are any predicate bounding its subtree, so R-tree-like
structures became operator classes. GIN brought the inverted index of text search
into the database; BRIN serves tables too large for any per-row index.

## Smallest example

Setup for everything below: PostgreSQL 18.7, default settings, UTC. A table of
syndicated feed items, one every 90 seconds from 2024-01-01. Each has two tags out
of 50, a 90-byte URL, and a `source` that is `rss`, `api` or `editor`, except one
item in 997 that comes from the `wire`.

```sql
CREATE TABLE feed_items (
  id            bigint      GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  published_at  timestamptz NOT NULL,
  canonical_url text        NOT NULL,
  tags          text[]      NOT NULL,
  metadata      jsonb       NOT NULL
);
INSERT INTO feed_items (published_at, canonical_url, tags, metadata)
SELECT timestamptz '2024-01-01' + g * interval '90 seconds',
       'https://news.example.com/' || md5(g::text) || '/' || md5((g + 1)::text),
       ARRAY['tag' || (g % 50), 'tag' || (g * 7 % 50)],
       jsonb_build_object('source', CASE WHEN g % 997 = 0 THEN 'wire'
                                         ELSE (ARRAY['rss', 'api', 'editor'])[g % 3 + 1] END,
                          'word_count', g % 3000)
FROM generate_series(1, 1000000) g;
VACUUM ANALYZE feed_items;                                    -- table: 228 MB
```

**Hash against B-tree** for exact lookups by URL:

```sql
CREATE INDEX feed_items_url_btree ON feed_items (canonical_url);             -- 119 MB, built in 3.7 s
CREATE INDEX feed_items_url_hash  ON feed_items USING hash (canonical_url);  --  32 MB, built in 0.8 s
-- with only the hash index:
--   WHERE canonical_url = '…'                   Index Scan using feed_items_url_hash
--   WHERE canonical_url > '…' ORDER BY … LIMIT 5   Parallel Seq Scan, then Sort
```

**GIN** for tag membership:

```sql
CREATE INDEX feed_items_tags_idx ON feed_items USING gin (tags);
SELECT count(*) FROM feed_items WHERE tags @> ARRAY['tag7', 'tag49'];   -- 20,000
--  Bitmap Index Scan on feed_items_tags_idx
```

**BRIN** on the publication time, against a B-tree, for one day (960 rows):

```sql
CREATE INDEX feed_items_published_brin ON feed_items USING brin (published_at);
-- BRIN 24 kB, built in 0.06 s; a B-tree on the same column: 21 MB
EXPLAIN (ANALYZE, BUFFERS, COSTS OFF, TIMING OFF)
SELECT count(*) FROM feed_items
WHERE published_at >= '2025-03-01' AND published_at < '2025-03-02';
--  Bitmap Heap Scan … Heap Blocks: lossy=128  Rows Removed by Index Recheck: 3420
--  Buffers: shared hit=90 read=43
```

Copied into a table in random order (`ORDER BY random()`) with the same BRIN
index, the query read the whole table, whether the planner chose a sequential scan
(one run) or the BRIN index (29,354 pages for a 29,312-page table, another run):
every range of pages now held some row from every day.

**GiST** for bookings that must not overlap:

```sql
CREATE EXTENSION btree_gist;
CREATE TABLE bookings (
  id      bigint    GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  room_id bigint    NOT NULL,
  during  tstzrange NOT NULL,
  EXCLUDE USING gist (room_id WITH =, during WITH &&)
);
INSERT INTO bookings (room_id, during) VALUES (1, '[2026-12-16 09:00, 2026-12-16 10:00)');
INSERT INTO bookings (room_id, during) VALUES (1, '[2026-12-16 09:30, 2026-12-16 11:00)');
-- ERROR:  conflicting key value violates exclusion constraint "bookings_room_id_during_excl"
SELECT id FROM bookings WHERE during && tstzrange('2026-12-16 09:30', '2026-12-16 12:00');
--  id 1; with 200,000 more bookings (in 2025): Index Scan using bookings_room_id_during_excl
```

### Find the bug

The API's `feedItems(source:)` filter returns the newest 50 items from one source.
The table is as loaded above, with only its primary key and this index, added for
the filter:

```sql
CREATE INDEX feed_items_metadata_idx ON feed_items USING gin (metadata);

SELECT id, published_at
FROM feed_items
WHERE metadata->>'source' = $1
ORDER BY published_at DESC
LIMIT 50;
```

For `$1 = 'wire'` (1,003 rows of a million) each call takes about 50 ms; for
`'rss'` (a third of the rows), about 65 ms.

<details><summary>Answer</summary>

The index does not fit the query. A GIN index on the whole document serves
operators applied to `metadata`, such as `@>` and `?`; `metadata->>'source' = $1`
compares a text value extracted from it, so the index is never used. GIN also
returns rows unordered, so it could not serve the `ORDER BY … LIMIT` either. On
18.7 both values ran a parallel sequential scan of the whole table (about 29,300
pages). The results are correct, so nothing fails, and the index only costs writes.

The query always asks about one key and wants the newest rows, which is a B-tree's
job. Fix: replace the GIN index with an expression index that matches the
condition and carries the sort column.

```sql
DROP INDEX feed_items_metadata_idx;
CREATE INDEX feed_items_source_idx
  ON feed_items ((metadata->>'source'), published_at DESC);
```

With the query unchanged, 18.7 used `Index Scan using feed_items_source_idx` under
the `Limit`, also as a generic plan, and stopped after 50 rows: 53 pages for `wire`
and 10 for `rss`, both under 0.2 ms, against 50 ms and 65 ms before. The index is
30 MB, against 8.2 MB for the GIN index.

Rewriting the condition as `metadata @> jsonb_build_object('source', $1::text)`
would make the existing GIN index usable, but only for rare values: `wire` took
about 5 ms, while `rss` took 134 to 153 ms, slower than the 65 ms sequential scan,
because it fetched and sorted 333,000 rows.

</details>

## Tradeoffs & when it's wrong

The decision is which structure, if any, serves a query a B-tree cannot.

**GIN, for.** One index answers containment and existence questions about any key
or element, including ones nobody planned for, which suits arrays, `jsonb` filters
and text search. **Against:** each row writes many entries. Loading 200,000 rows
took 0.21 s with no index, 0.8 s with GIN indexes on `tags` and `metadata`, and
2.4 s with the same indexes and `fastupdate = off` (two runs each); the pending
list moves that cost to readers and vacuum. GIN returns rows unordered, so `ORDER
BY … LIMIT` sorts every match. A trigram index on the URL took 167 MB and 9.9 s.

**A B-tree on an expression or on extracted columns, for.** When the query always
asks about the same key, an expression index or a real column is smaller, cheaper
to write, ordered, and can be unique. Whether that field should be a column at all
is [JSONB vs normalized columns](../modeling-patterns/jsonb-vs-normalized-columns.md).
**Against:** each new filter needs a new index and a migration.

**BRIN, for.** About 900 times smaller than the B-tree here, built in 0.06 s, and
fast for wide time ranges on append-only tables. **Against:** it reads at least a
whole range of pages per match (3,420 rows rechecked for 960 returned), degrades
once the physical order breaks, and cannot enforce uniqueness. A huge time-series
table often wants [Phase 10 — Partitioning within a database](../../10-scaling/table-partitioning.md)
as well, so old data can be dropped by partition.

**Hash, for.** For long keys queried only by equality, it was a quarter of the
B-tree's size and built about five times faster. **Against:** no uniqueness, no
ranges, no ordering, no multicolumn, and a B-tree on the same column does
everything it does. It is a space optimization, not a default.

**GiST, for.** It is the usual choice for overlap, nearest neighbour and
exclusion constraints on ranges and geometry; SP-GiST covers some of the same
ground and was not tested. **Against:** some operator classes are lossy, so
matches are rechecked against the table (the range class in the bookings example
removed no rows on recheck), and scalar columns in it need `btree_gist`, an
extension that a managed database must allow.

Recommendation, given those cases: start with a B-tree, on an expression if the
query asks about one field. Use GIN when queries ask about arbitrary keys or
elements and the write rate can afford it, GiST for ranges, overlap and nearest
neighbour, and BRIN for large append-only tables queried by time. Use hash only
when its size saving has been measured to matter.

### What would change the answer

- **Which operator does the query use?** Equality, ranges and sorting point to a
  B-tree. Containment, existence or text search (`@>`, `?`, `&&`, `@@`) point to
  GIN. Overlap, nearest neighbour or an `EXCLUDE` constraint point to GiST.
- **Does the query always ask about the same JSON key?** Then a B-tree expression
  index on that key beats a GIN index on the whole document. If filters reach
  arbitrary keys, GIN.
- **Is the table append-only, with the column following insert order** (event
  time, a sequence)? Then BRIN costs kilobytes. If rows are updated, backfilled or
  arrive out of order, use a B-tree.
- **How write-heavy is the GIN-indexed table?** If inserts dominate, keep
  `fastupdate` on and let vacuum merge. If read latency must stay steady, turn it
  off and pay about three times the insert cost.
- **Are the keys long and looked up only by equality, with no uniqueness
  needed?** Then a hash index is smaller. If the column must be unique or sorted,
  B-tree.
- **Are old rows deleted and their space reused** (retention by `DELETE`)? Then
  new rows land in freed pages among old ones and BRIN's ranges widen; prefer a
  B-tree, or partition by time (Phase 10) so old data leaves as whole partitions.

## Failure modes & operational cost

- **The operator does not match the index.** As in the Find the bug: an index on
  the column exists and is never used. On 18.7, `'tag7' = ANY (tags)` did not use
  the GIN index on `tags`; `tags @> ARRAY['tag7']` did. `metadata ? 'key'` did not
  use a `jsonb_path_ops` index.
- **GIN write amplification.** Slow inserts, a pending list that grows between
  vacuums and slows searches, and occasional inserts that pay for flushing it.
- **BRIN losing its order.** Correlation decays silently with updates, backfills
  and deletes whose space is reused. On a 1,000,000-row event table, one day read
  133 pages through BRIN; after deleting the oldest 30%, vacuuming and inserting
  300,000 newer rows, a day read 3,592 to 5,634 pages. New page ranges are
  summarized by vacuum unless `autosummarize` is on (off by default per the docs).
- **Extension dependencies.** `pg_trgm`, `btree_gist` and vector indexes are
  extensions; a managed database may not offer the one you need, or the version.

Running cost: every index type adds work to writes, vacuum and disk. GIN's write
cost is measured above; GiST's and BRIN's were not measured here.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings, UTC):

- Every statement, plan, size and timing above, including the shuffled-table BRIN run.
- `pg_indexam_has_property` results; unique and multicolumn hash indexes refused;
  hash WAL roughly doubling insert WAL.
- `jsonb_ops` serving `?` and `@>`, `jsonb_path_ops` serving `@>` and not `?`; GIN
  on arrays serving `@>` and `&&` but not `= ANY`; GIN on `to_tsvector` serving
  `@@`; trigram GIN serving `LIKE '%…%'`.
- `fastupdate` timings; `gin_pending_list_limit` 4 MB; BRIN `pagesperrange` 128;
  `minmax_multi` and `bloom` opclasses present; GiST nearest neighbour on `point`.
- The Find the bug with the GIN index only (`wire` and `rss`), the `@>` rewrite for
  both, and the expression B-tree fix for both, including its generic plan.
- GiST bookings overlap query: no rows removed on recheck. BRIN after deleting the
  oldest 30%, `VACUUM` and 300,000 newer inserts (table size unchanged).
- Docs: `fastupdate` on and BRIN `autosummarize` off by default; the pending-list
  costs; the operators of `jsonb_ops` and `jsonb_path_ops`.

Not checked:

- Which versions made hash indexes WAL-logged, and added BRIN `minmax_multi`.
- pgvector's HNSW and IVFFlat (not installed in the scratch cluster).
- SP-GiST, and GiST against GIN for text search; the write cost of GiST and BRIN.
- Which GiST operator classes are lossy; the docs give `tsvector` signatures as one.
- The POSTGRES and GIN history is from the papers' standard accounts, not re-read.

Candidate for `practiced`: the section build, if one of its slow queries needs a
GIN or BRIN index rather than a B-tree.

## Sources

- [PostgreSQL 18 — Index types](https://www.postgresql.org/docs/18/indexes-types.html)
- [PostgreSQL 18 — GIN indexes](https://www.postgresql.org/docs/18/gin.html)
- [PostgreSQL 18 — GiST indexes](https://www.postgresql.org/docs/18/gist.html)
- [PostgreSQL 18 — BRIN indexes](https://www.postgresql.org/docs/18/brin.html)
- [PostgreSQL 18 — Hash indexes](https://www.postgresql.org/docs/18/hash-index.html)
- [PostgreSQL 18 — JSON types: `jsonb` indexing](https://www.postgresql.org/docs/18/datatype-json.html#JSON-INDEXING)
- [PostgreSQL 18 — CREATE INDEX (storage parameters)](https://www.postgresql.org/docs/18/sql-createindex.html)
- [PostgreSQL 18 — pg_trgm](https://www.postgresql.org/docs/18/pgtrgm.html) and [btree_gist](https://www.postgresql.org/docs/18/btree-gist.html)
- [Hellerstein, Naughton and Pfeffer, "Generalized Search Trees for Database Systems", VLDB 1995](https://www.vldb.org/conf/1995/P562.PDF)
