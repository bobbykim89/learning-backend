---
title: Vector search and embeddings storage (pgvector and alternatives)
phase: 02-data
section: beyond-relational
status: learning
updated: 2026-12-18
---

## What it is

An **embedding** is a fixed-length array of floats that a model computes from a piece of content, so
that content with similar meaning lands close together. The same model embeds the stored items and
each query; its output size (384, 768, 1,536 dimensions) is fixed by the model. Producing, chunking and
refreshing embeddings is the pipeline in [Phase 11 — Retrieval
infrastructure](../../11-advanced/retrieval-infrastructure.md). This topic is storing them and finding
the nearest ones.

**Distance.** pgvector's operators are `<->` (Euclidean, L2), `<#>` (the negative inner product, so that
smaller is closer), `<=>` (cosine distance, 1 − cosine similarity) and `<+>` (L1), plus Hamming and
Jaccard for bit vectors. For unit-length vectors the first three rank identically: on the data below,
exact top tens were the same sets under all three for 100 of 100 queries, and L2 was √(2 × cosine
distance). Which to use follows the model's documentation.

**Exact against approximate.** Without an index, `ORDER BY embedding <=> $1 LIMIT 10` computes the
distance to every row: perfect results, cost linear in rows. An approximate nearest-neighbour (ANN)
index visits a fraction of the rows and can miss true neighbours, measured as **recall@k**, the share of
the exact top k it returned. The README: "you will see different results for queries after adding an
approximate index."

**pgvector's two indexes** (1.0.0, checked here; index access methods in general are [Other index
types](../performance/index-types.md)):

- **HNSW** (Malkov and Yashunin) is a layered proximity graph. A search enters at the sparse top layer
  and walks greedily towards the query, keeping a candidate list of `hnsw.ef_search` (default 40) in the
  bottom layer. Build settings: `m`, links per node (16), and `ef_construction`, the build-time list
  (64). It needs no training, so it can be built on an empty table.
- **IVFFlat** clusters the vectors with k-means into `lists` centroids at build time and searches the
  `ivfflat.probes` lists nearest the query (since 1.0 the default is √lists). The centroids come from the
  rows present at build time, so the README says to build it after loading data.

**Limits.** A `vector` takes 4 × dimensions + 8 bytes (1,544 for 384 dimensions) and holds up to 16,000
dimensions, but HNSW and IVFFlat index at most 2,000: an index on `vector(2001)` failed with "vector
column cannot have more than 2000 dimensions for hnsw index". `halfvec` (2 bytes a dimension) indexes up
to 4,000; binary quantization to `bit`, up to 64,000.

**Filters.** With `WHERE tenant_id = $1`, an ANN index finds near rows first and drops other tenants'
rows afterwards. pgvector 1.0 turned **iterative index scans** on by default for HNSW
(`hnsw.iterative_scan = strict_order`): the scan continues until the `LIMIT` is met or it has visited
`hnsw.max_scan_tuples` (20,000). Before 1.0 iterative scans were off unless enabled (README), and a
filtered query kept only the matches among its first candidate list.

## Why it exists (what came before)

Keyword search matches words, not meaning: "car" does not find "automobile". Neural models made meaning
computable as geometry, and exact search over millions of high-dimensional points is too slow per query,
so approximate methods followed: locality-sensitive hashing, inverted files with product quantization,
and graphs such as HNSW (2016). pgvector (2021) brought them into PostgreSQL, alongside dedicated stores
and search engines' k-NN features. This history is from memory.

## Smallest example

PostgreSQL 18.7 with pgvector 1.0.0 in the `pgvector/pgvector:pg18` container (2 parallel maintenance
workers, `shared_buffers` 128 MB, `work_mem` 4 MB), queried from Python 3.14 over TCP on 127.0.0.1.
**The vectors are synthetic**: Gaussian clusters, not a model's output. Real embeddings are not shaped
like this, so recall on them can be higher or lower; the numbers show the mechanisms, not what a given
model will get. Generated deterministically (the same checksum in two databases):

```sql
CREATE EXTENSION vector;
SELECT setseed(0.42);
CREATE TABLE centers AS                       -- 1,000 cluster centres
SELECT c, array_agg(random_normal() ORDER BY d)::vector(384) AS v
FROM generate_series(1, 1000) c, generate_series(1, 384) d GROUP BY c;
CREATE TABLE items (
  id        bigint      PRIMARY KEY,
  tenant_id int         NOT NULL,
  embedding vector(384) NOT NULL
);
INSERT INTO items                             -- 100,000 points around them, unit length
SELECT n.i, 1 + abs(hashint8(n.i)) % 100, l2_normalize(c.v + n.v)
FROM (SELECT i, array_agg(random_normal(0, 0.7) ORDER BY d)::vector(384) AS v
      FROM generate_series(1, 100000) i, generate_series(1, 384) d GROUP BY i) n
JOIN centers c ON c.c = 1 + n.i % 1000;
CREATE TABLE queries AS                       -- 100 queries drawn the same way
SELECT n.i AS id, l2_normalize(c.v + n.v) AS embedding
FROM (SELECT i, array_agg(random_normal(0, 0.7) ORDER BY d)::vector(384) AS v
      FROM generate_series(1, 100) i, generate_series(1, 384) d GROUP BY i) n
JOIN centers c ON c.c = 1 + (n.i * 7) % 1000;
VACUUM ANALYZE items;
SET enable_indexscan = off;                   -- exact answers, for recall
CREATE TABLE truth AS
SELECT q.id AS qid, n.id
FROM queries q CROSS JOIN LATERAL (
  SELECT id FROM items ORDER BY embedding <=> q.embedding LIMIT 10) n;
RESET enable_indexscan;
```

A query's ten true neighbours averaged cosine similarity 0.70; random pairs, 0.01. Sizes are as
`pg_size_pretty` reports them (MiB): the table is 156 MB. Exact search took 19.2 ms per query at the
client (median; a parallel scan, 2 workers), 32.3 ms without workers. Recall@10 over the 100 queries,
re-run after each setting; latency is the client's median over three runs of each query:

```sql
SET maintenance_work_mem = '1GB';
CREATE INDEX items_hnsw ON items USING hnsw (embedding vector_cosine_ops);
SET hnsw.ef_search = 40;                         -- and 10, 20, 100
SELECT round(avg(hits) / 10, 3) AS recall_at_10 FROM (
  SELECT q.id, count(t.id) AS hits
  FROM queries q CROSS JOIN LATERAL (
    SELECT id FROM items ORDER BY embedding <=> q.embedding LIMIT 10) a
  LEFT JOIN truth t ON t.qid = q.id AND t.id = a.id
  GROUP BY q.id) s;
-- then, with items_hnsw dropped and maintenance_work_mem at its default:
CREATE INDEX items_ivfflat ON items USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
SET ivfflat.probes = 10;                         -- and 1, 40
```

| Index, setting | Recall@10 | Median latency | Builds |
|---|---|---|---|
| none (exact) | 1.000 | 19.2 ms | — |
| HNSW, `ef_search` 10 | 0.821–0.911 | 0.46–0.48 ms | 4 |
| HNSW, `ef_search` 20 | 0.920–0.970 | 0.48–0.51 ms | 4 |
| HNSW, `ef_search` 40 (default) | 0.980–1.000 | 0.53–0.54 ms | 4 |
| HNSW, `ef_search` 100 | 1.000 | 0.69–0.70 ms | 4 |
| IVFFlat, `probes` 1 | 0.949–0.976 | 0.46–0.47 ms | 2 |
| IVFFlat, `probes` 10 (default) | 0.990–0.996 | 1.66–1.71 ms | 2 |
| IVFFlat, `probes` 40 | 0.998–1.000 | 7.18–7.27 ms | 2 |

- **Builds differ, and lost recall is mostly whole queries.** Each build of the same rows gave different
  recall. At `ef_search` 40, two HNSW builds of four fell short of 1.000, each with a query that got
  none of its true neighbours. On a later build, 110 of the 125 neighbours missed at `ef_search` 10 were
  in 11 queries that got none, and at 20 all 10 were in one. In such a query, on a separate build of an
  identical copy, all ten results were at cosine distance 0.78 or more, the true ones from 0.32.
- **Build time and memory.** HNSW took 30.3 s with the default `maintenance_work_mem` (64 MB), after
  "hnsw graph no longer fits into maintenance_work_mem after 28355 tuples", and 11.25–12.96 s over six
  cosine builds with 1 GB. The index is 195 MB, more than the table. IVFFlat built in 1.5 s, 157 MB. An HNSW
  index on `embedding::halfvec(384)` was 112 MB, built in 9.7 s; its recall was not measured.
- **Writes.** Inserting 20,000 rows took 0.16 s into a table without an index and 25.1 s into one whose
  HNSW index was created empty and grew to 20,000 nodes: each insert walks the graph to link the new
  node. For a bulk load, pgvector's own path is to load first and build the index after.

**Filtered search.** Each query asks for its ten nearest within one tenant (1% of the rows), on two
HNSW builds at `ef_search` 40, with a B-tree on `tenant_id`:

```sql
CREATE INDEX items_tenant_idx ON items (tenant_id);
ANALYZE items;
SET enable_indexscan = off;                      -- exact answers within each tenant
CREATE TABLE ftruth AS
SELECT q.id AS qid, n.id
FROM queries q CROSS JOIN LATERAL (
  SELECT id FROM items WHERE tenant_id = 1 + q.id % 100
  ORDER BY embedding <=> q.embedding LIMIT 10) n;
RESET enable_indexscan;
SET hnsw.iterative_scan = strict_order;          -- also off, relaxed_order; or enable_indexscan = off
SELECT count(a.id) AS rows_returned, round(count(t.id) / 1000.0, 3) AS recall_at_10
FROM queries q CROSS JOIN LATERAL (
  SELECT id FROM items WHERE tenant_id = 1 + q.id % 100
  ORDER BY embedding <=> q.embedding LIMIT 10) a
LEFT JOIN ftruth t ON t.qid = q.id AND t.id = a.id;
```

| Plan, setting | Rows returned of 1,000 | Recall@10 | Mean time per query, in SQL |
|---|---|---|---|
| HNSW, `hnsw.iterative_scan = off` (the pre-1.0 behaviour) | 33 | 0.033 | 1.2–1.4 ms |
| HNSW, `strict_order` (the 1.0 default) | 1,000 | 0.623–0.636 | 25–26 ms |
| HNSW, `relaxed_order` | 1,000 | 0.840–0.843 | 21 ms |
| B-tree on `tenant_id`, then sort (exact) | 1,000 | 1.000 | 2.4 ms |

The planner still chose the HNSW scan; the exact plan ran only with `enable_indexscan = off`, or with
the tenant's rows put in a `MATERIALIZED` CTE as below (recall 1.000, 2.4–2.5 ms). On both builds every
true neighbour within cosine distance 0.5 came back; the 377 and 364 missed were all at 0.797 or more,
rows unrelated to the query. Raising `hnsw.max_scan_tuples` to 100,000 and `hnsw.scan_mem_multiplier`
to 8 left recall at 0.623.

**A dedicated alternative, on the same vectors.** OpenSearch 3.10.1's k-NN (Faiss HNSW, `m` 16,
`ef_construction` 64, its default `ef_search` 100), loaded from Python over HTTP: bulk 39 s, refresh
1.7 s, force-merge to one segment 15.8 s; 310 MB on disk, vectors included, against pgvector's 351 MB of
table and index. Recall@10 was 1.000 at a median of 1.54–1.95 ms; filtered by tenant, 1.000 at 1.74 ms.
From the same client, also timing repeats of each query, pgvector took 0.59 ms unfiltered; filtered,
9.3–9.7 ms (p95 20–23 ms) with the default plan and 1.2–1.3 ms with the CTE below. First runs on the
default plan averaged 27 ms, like the SQL means above; one read 6,581 buffers that its repeats found in
shared buffers (128 MB, against a 195 MB index). OpenSearch's docs:
its filtering chooses exact search over the filtered documents or approximate search from the index
size, the filter's matches and k.

Storing and querying from application code, in Python (psycopg with the `pgvector` package):

```python
import os

import psycopg
from pgvector import Vector
from pgvector.psycopg import register_vector

conn = psycopg.connect(os.environ["DATABASE_URL"], autocommit=True)
register_vector(conn)

def add_item(item_id: int, tenant_id: int, embedding: list[float]) -> None:
    conn.execute("INSERT INTO items (id, tenant_id, embedding) VALUES (%s, %s, %s)",
                 (item_id, tenant_id, Vector(embedding)))

def nearest(tenant_id: int, embedding: list[float]) -> list[tuple[int, float]]:
    rows = conn.execute(
        """WITH mine AS MATERIALIZED (SELECT id, embedding FROM items WHERE tenant_id = %s)
           SELECT id, embedding <=> %s AS distance FROM mine ORDER BY distance LIMIT 10""",
        (tenant_id, Vector(embedding))).fetchall()
    return [(r[0], r[1]) for r in rows]
```

In TypeScript (node-postgres with `pgvector`), converting the `bigint` id:

```typescript
import pg from "pg";
import pgvector from "pgvector/pg";

export const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });

export async function addItem(id: number, tenantId: number, embedding: number[]): Promise<void> {
  await pool.query("INSERT INTO items (id, tenant_id, embedding) VALUES ($1, $2, $3)",
    [id, tenantId, pgvector.toSql(embedding)]);
}

export async function nearest(tenantId: number, embedding: number[]): Promise<[number, number][]> {
  const { rows } = await pool.query(
    `WITH mine AS MATERIALIZED (SELECT id, embedding FROM items WHERE tenant_id = $1)
     SELECT id, embedding <=> $2 AS distance FROM mine ORDER BY distance LIMIT 10`,
    [tenantId, pgvector.toSql(embedding)]);
  return rows.map((r): [number, number] => [Number(r.id), r.distance]);
}
```

Both returned the exact top ten for tenant 2 and query 1, ids as numbers and distances as floats; an
item added with the query's own vector came back first at distance 0, at once. They assume
`items_tenant_idx`, and suit small filters: `nearest` computes the distance to every row of the tenant,
so a tenant holding much of the table becomes a scan of all its rows.

### Find the bug

A search box embeds the text a user typed, with the items' model, and shows up to ten items within
cosine distance 0.5 of it, and nothing when none is that close. The vectors are unit length, so the
team indexed them for inner product, which ranks unit vectors as cosine does: `CREATE INDEX
items_hnsw_ip ON items USING hnsw (embedding vector_ip_ops)`. The database sets `hnsw.ef_search` to 100.
Its tests pass: each of the 100 test queries, none of them a stored item, gets ten items.

```typescript
import pg from "pg";
import pgvector from "pgvector/pg";

const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });
const MAX_DISTANCE = 0.5;

export async function similarItems(embedding: number[]): Promise<{ id: number; distance: number }[]> {
  const { rows } = await pool.query(
    `SELECT id, embedding <#> $1 AS distance
     FROM items ORDER BY embedding <#> $1 LIMIT 10`,
    [pgvector.toSql(embedding)]);
  return rows
    .map((r) => ({ id: Number(r.id), distance: r.distance as number }))
    .filter((r) => r.distance < MAX_DISTANCE);
}
```

<details><summary>Answer</summary>

`<#>` returns the negative inner product, which for unit vectors is −cosine similarity: about −0.72 for
a close item and about 0 for an unrelated one. Every value is below 0.5, so the filter keeps everything,
and "nothing close" never happens. The ranking is right, which is why the tests pass.

Run on the data above: for a random unit vector unrelated to every cluster, standing in for text about
nothing in the catalogue, the function returned ten items, the nearest at −0.22 (cosine similarity
0.22). For unit vectors, cosine distance is 1 plus the negative inner product. Fix:

```typescript
    .map((r) => ({ id: Number(r.id), distance: 1 + (r.distance as number) }))
```

With it, the unrelated query returned nothing, and the 100 test queries still returned ten items each
(their tenth neighbours all within 0.5).

</details>

## Tradeoffs & when it's wrong

**The case for pgvector.** Embeddings sit next to the rows they describe, so a query filters by tenant,
permission or date and joins to the content in one statement and one transaction, and a new item is
searchable at commit. There is no second store to run or keep in sync. On 100,000 vectors HNSW answered
in 0.5–0.7 ms at recall 0.98–1.00, and exact search over a tenant's 1,000 rows in 1.2–1.3 ms at the
client. Backups, replicas and point-in-time recovery cover the vectors, which are in the WAL (README).

**The case for a dedicated vector store** (Qdrant, Milvus, Pinecone, Weaviate, or a search engine's
k-NN). Filtering is planned with the vector search: OpenSearch, on the same data and client, kept
recall at 1.000 in 1.7 ms under the tenant filter, where pgvector's default plan gave 0.623–0.636 in
9.3–9.7 ms. Such stores offer quantization and disk-resident indexes, build on their own nodes, shard,
and some combine keyword and vector ranking in one query (from memory; only OpenSearch was run). The
costs are those in [Polyglot persistence](polyglot-persistence.md): a second store and a sync pipeline, with
lag and drift. A new model means re-embedding in either.

Recommendation, given those cases: keep embeddings in PostgreSQL while the index fits in memory, above
all when results are filtered and joined in SQL; search small filters exactly. Measure recall@k against
exact search on your embeddings, per build, and set `ef_search` from it. Move to a dedicated store when
filtered recall, index size or build load cannot be fixed in PostgreSQL (partitions, `halfvec`, replicas).

### What would change the answer

- **How many rows does a typical filter keep?** Around a thousand: exact search over them took 1.2–1.3
  ms at the client here, with perfect recall, so pgvector. A small share of a very large table, yet too
  many rows to scan exactly: post-filtered HNSW kept 0.623–0.636 at 1% here, so an engine that plans
  filtered ANN, or pgvector partitioned by the filter (README).
- **Do the vectors and the HNSW graph fit in memory?** Yes (195 MB of index for 100,000 × 384 here):
  pgvector. Hundreds of millions of vectors: a store with quantization or disk-resident indexes, or
  `halfvec` and binary quantization first.
- **Must results respect permissions or other rows in the same transaction?** Yes: pgvector, where
  filter and join are SQL. A read-only, rebuildable index: a separate store costs less coupling.
- **Is the write rate high, and must new items be findable at once?** Findable at commit: pgvector,
  at about 1.3 ms of graph work per insert on the primary (a graph grown from empty to 20,000 here).
  Bulk loads: load, then build the index. Heavy ingest that can wait: a store that builds off the primary.

## Failure modes & operational cost

- **Silent recall loss.** Nothing errors when an ANN index misses; recall moves with a rebuild, a
  setting or new data, and averages hide queries that got nothing. Keep queries with exact answers.
- **Filtered queries.** With iterative scans off, tenants got 33 rows of 1,000; with them on, a plan
  about ten times slower than the exact one, which the planner did not choose. The 1.0 upgrade note:
  iterative scans slow queries with a distance filter (`embedding <-> $1 < 5`); use a materialized CTE
  around the ANN query, with the distance filter outside it (unlike the exact tenant CTE above).
- **Slow builds.** A graph larger than `maintenance_work_mem` builds more than twice as slowly here.
  Build with `CREATE INDEX CONCURRENTLY` in production (README) to avoid blocking writes.
- **Model changes.** Embeddings from two models are not comparable. A new model means re-embedding every
  row into a new column, indexing it, and switching queries, with both columns stored meanwhile.
- **What an index skips.** Centroids trained on too little data give poor IVFFlat lists; `NULL`
  vectors, and zero vectors under cosine, are not indexed and never come back from an index scan (README).

Running cost: memory for the graph (larger than the table here), build time and `maintenance_work_mem`
on the primary, slower inserts, and HNSW vacuuming, which "can take a while" (README). A dedicated store
adds its cluster and the sync pipeline.

## Open questions / to verify

Checked in this session on `pgvector/pgvector:pg18` (PostgreSQL 18.7, pgvector 1.0.0),
`opensearchproject/opensearch:3.10.1` (k-NN plugin 3.10.1.0), Python 3.14.8 with psycopg 3.3.10 and
pgvector 0.5.1 (`mypy --strict`), Node 24 with pg 8.23.1 and pgvector 0.3.1 (`tsc --strict`):

- The setup (one checksum in two databases), every figure above, six cosine HNSW and two IVFFlat builds, the
  plans, and the defaults (`ef_search` 40, `strict_order`, 20,000, `probes` −1, IVFFlat scans off).
- Operator rank equality on unit vectors; 1,544 bytes a vector; the errors for `vector(2001)`,
  `halfvec(4001)` and `vector(16001)`; both snippets; the Find the bug and fix on 101 queries.
- OpenSearch k-NN's reported `ef_search` (100), recall and latency.

Not checked:

- Real embeddings from a model: all recall figures are for synthetic clusters.
- Larger collections, memory pressure, and disk-resident behaviour; vacuuming HNSW; IVFFlat built on
  partial data; recall of `halfvec` and binary-quantized indexes.
- Qdrant, Milvus, Pinecone and Weaviate: nothing run or read; their features are from memory.
  OpenSearch's filtering rule is from its docs. pgvector before 1.0 is from the README; not run.
- From the README only: IVFFlat's 2,000-dimension limit, `bit`'s 64,000, the 1.0 note on distance
  filters, `CREATE INDEX CONCURRENTLY`, and that `NULL` and zero vectors are not indexed.

## Sources

- [pgvector README, v1.0.0 (indexes, filtering, upgrade notes)](https://github.com/pgvector/pgvector/blob/v1.0.0/README.md); [Changelog](https://github.com/pgvector/pgvector/blob/v1.0.0/CHANGELOG.md)
- [Malkov and Yashunin — Efficient and robust approximate nearest neighbor search using Hierarchical Navigable Small World graphs, 2016](https://arxiv.org/abs/1603.09320)
- [Jégou, Douze and Schmid — Product quantization for nearest neighbor search, IEEE TPAMI 2011](https://inria.hal.science/inria-00514462/document)
- [OpenSearch — Efficient k-NN filtering](https://docs.opensearch.org/latest/vector-search/filter-search-knn/efficient-knn-filtering/)
- [OpenSearch — k-NN vector field type and methods](https://docs.opensearch.org/latest/field-types/supported-field-types/knn-vector/)
- [PostgreSQL 18 — `WITH` queries (materialization)](https://www.postgresql.org/docs/18/queries-with.html); [Planner method configuration](https://www.postgresql.org/docs/18/runtime-config-query.html)
- [pgvector-python](https://github.com/pgvector/pgvector-python); [pgvector-node](https://github.com/pgvector/pgvector-node)
