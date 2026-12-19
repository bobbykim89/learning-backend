---
title: "Documents in a relational database: JSONB vs normalized columns"
phase: 02-data
section: modeling-patterns
status: learning
updated: 2026-12-18
---

## What it is

Storing a document means putting a nested structure (an article with its title,
author and forty content blocks) in one `jsonb` value in one row, instead of
spreading it over normalized tables (`articles`, `blocks`, `authors`) joined by
keys. It is a specific denormalization: the parts are nested in their parent,
not copied.

**What it buys.** Reading the whole structure is one row fetched by key: no
joins, and no relation to load in a second query, so no N+1 to fix. Its shape can
vary per row without migrations.

**What it costs**, each measured below:

- **The value is rewritten whole.** Changing one field writes a new version of the
  entire value, and the WAL to go with it.
- **Large values are stored out of line.** Once a row passes about 2 kB after
  compression, the value moves in chunks into the table's TOAST table (The
  Oversized-Attribute Storage Technique); reading one field of it read all of it here.
- **No per-field statistics.** `ANALYZE` keeps statistics per column, so the planner
  guesses at a condition on a document's field unless given expression statistics.
- **Constraints reach only part of it.** Top-level scalars can get a unique index, a
  check, or a foreign key through a generated column. An element of a nested array
  cannot hold a foreign key, and making it unique across rows takes an exclusion
  constraint and an extension.

JSONB as a type, its operators and GIN indexing: [Data types that matter](../relational-fundamentals/data-types.md).
Normalization: [Relational modeling](../relational-fundamentals/relational-modeling.md). N+1 and eager loading:
[The N+1 problem](../orms-and-access-layers/n-plus-one.md). Resolvers and DataLoader: [Phase 5 — GraphQL](../../05-api-design/graphql-basics.md).

## Why it exists (what came before)

Normalized schemas made every nested read a join or several queries, and ORMs made
that N+1. [Document databases](../beyond-relational/document-stores.md) made the nested document the unit of storage instead.
PostgreSQL added `json` (text, kept as written) and then `jsonb` (parsed into a
binary form, indexable), so one database can hold both shapes, and teams now
choose per entity rather than per database. This history is from memory.

## Smallest example

PostgreSQL 18.7, one fresh database, default settings. 5,000 articles of 40
blocks each, stored both ways; block bodies are hex strings that do not compress
(a compressible variant is under Reading a page):

```sql
CREATE TABLE authors (id bigint PRIMARY KEY, name text NOT NULL);
INSERT INTO authors SELECT i, 'author ' || i FROM generate_series(1, 200) i;
CREATE TABLE articles (id bigint PRIMARY KEY, title text NOT NULL, status text NOT NULL,
                       author_id bigint NOT NULL REFERENCES authors);
CREATE TABLE blocks (id bigint PRIMARY KEY, article_id bigint NOT NULL REFERENCES articles,
                     position int NOT NULL, kind text NOT NULL, body text NOT NULL);
CREATE INDEX ON blocks (article_id, position);
INSERT INTO articles
SELECT i, 'Article ' || i, CASE WHEN i % 100 = 0 THEN 'draft' ELSE 'published' END, 1 + i % 200
FROM generate_series(1, 5000) i;
INSERT INTO blocks
SELECT (a - 1) * 40 + p, a, p, CASE WHEN p % 10 = 1 THEN 'heading' ELSE 'paragraph' END,
       (SELECT string_agg(md5(a || '.' || p || '.' || w), ' ') FROM generate_series(1, 8) w)
FROM generate_series(1, 5000) a, generate_series(1, 40) p ORDER BY a, p;
CREATE TABLE article_docs (id bigint PRIMARY KEY, doc jsonb NOT NULL);
INSERT INTO article_docs
SELECT a.id, jsonb_build_object('title', a.title, 'status', a.status,
  'author', jsonb_build_object('id', au.id, 'name', au.name),
  'blocks', (SELECT jsonb_agg(jsonb_build_object('id', b.id, 'kind', b.kind, 'body', b.body) ORDER BY b.position)
             FROM blocks b WHERE b.article_id = a.id))
FROM articles a JOIN authors au ON au.id = a.author_id;
VACUUM ANALYZE;
SELECT avg(pg_column_size(doc))::int AS stored_bytes,
       pg_size_pretty(pg_relation_size('article_docs')) AS heap,
       pg_size_pretty(pg_relation_size(reltoastrelid)) AS toast
FROM article_docs, pg_class WHERE relname = 'article_docs' GROUP BY reltoastrelid;
--  stored_bytes |  heap  | toast
--         13228 | 296 kB | 68 MB
```

**Out of line, and when.** The same check on small documents: arrays of 40 to 60
hex strings, and of 100 or 8,000 copies of one sentence:

```sql
CREATE TABLE toast_demo (n int PRIMARY KEY, doc jsonb);
INSERT INTO toast_demo
SELECT n, jsonb_build_object('blocks', (SELECT jsonb_agg(md5(n::text || i)) FROM generate_series(1, n) i))
FROM unnest(ARRAY[40, 50, 55, 60]) n
UNION ALL
SELECT 1000 + n, jsonb_build_object('blocks', (SELECT jsonb_agg('the same sentence, again'::text) FROM generate_series(1, n) i))
FROM unnest(ARRAY[100, 8000]) n;
SELECT n, pg_column_size(doc) AS stored, pg_column_compression(doc) AS compressed,
       pg_column_toast_chunk_id(doc) IS NOT NULL AS out_of_line
FROM toast_demo ORDER BY n;
```

The 50-string document (1,828 bytes) stayed in the row; at 55 strings (2,004
bytes) the row passed the threshold and the value moved out of line, uncompressed
because it did not compress. 100 sentences compressed to 114 bytes and stayed in
the row; 8,000 compressed to 3,331 bytes and moved out. The threshold applies to
the compressed size, and so does the cost of every rewrite.

**Rewriting.** One field of 1,000 documents, against the same change to columns.
For the table, each statement ran twice in its own rolled-back transaction, after
`VACUUM` and `CHECKPOINT`:

```sql
BEGIN;
EXPLAIN (ANALYZE, WAL) UPDATE article_docs SET doc = jsonb_set(doc, '{title}', to_jsonb('Retitled ' || id)) WHERE id <= 1000;
EXPLAIN (ANALYZE, WAL) UPDATE article_docs SET doc = jsonb_set(doc, '{blocks,3,body}', '"edited"') WHERE id <= 1000;
EXPLAIN (ANALYZE, WAL) UPDATE articles SET title = 'Retitled ' || id WHERE id <= 1000;
EXPLAIN (ANALYZE, WAL) UPDATE blocks SET body = 'edited' WHERE article_id <= 1000 AND position = 4;
ROLLBACK;
```

| Update of 1,000 rows | WAL bytes per row, first run after `CHECKPOINT` | Second run | Time, second run |
|---|---|---|---|
| Document, title | 28,430 | 14,742 | 241 ms |
| Document, one block's body | 28,174 | 14,478 | 232 ms |
| `articles.title` | 368 | 237 | 3.0 ms |
| `blocks.body`, one block | 8,123 | 127 | 3.2 ms |

The first run after a checkpoint logs each page it touches in full (1,001
full-page images for the 1,000 blocks); the second ran straight after, with those
pages already logged, and its block updates were all HOT (the new version fitted
on the same page). Whichever field changed, a document update wrote about 14.5 kB
of WAL, a little more than the 13.2 kB value, and every replica and WAL archive
receives it. The old chunks stay in the TOAST table until `VACUUM`
([MVCC and VACUUM](../transactions-and-concurrency/mvcc-and-vacuum.md)).

The document is also the unit of locking. Two sessions at read committed,
editing blocks 3 and 20 of article 7 with `jsonb_set`: the second `UPDATE` waited
(`transactionid`) until the first committed, then applied its change to the new
version, and both edits were kept. The same edits as `UPDATE blocks` did not wait.

**Planner statistics.** 99% of articles are published:

```sql
VACUUM ANALYZE article_docs, articles;
EXPLAIN (ANALYZE, BUFFERS) SELECT id FROM article_docs WHERE doc->>'status' = 'published';
--  Seq Scan on article_docs (… rows=25 …) (actual … rows=4950.00 …)    22,544 buffers
EXPLAIN (ANALYZE, BUFFERS) SELECT id FROM articles WHERE status = 'published';
--  Seq Scan on articles (… rows=4950 …) (actual … rows=4950.00 …)        42 buffers
CREATE STATISTICS article_docs_status ON (doc->>'status') FROM article_docs;
ANALYZE article_docs;
EXPLAIN (ANALYZE, BUFFERS) SELECT id FROM article_docs WHERE doc->>'status' = 'published';
--  Seq Scan on article_docs (… rows=4950 …) (actual … rows=4950.00 …)
```

Without statistics the planner estimated 25 rows (0.5%) for `'published'` and
`'draft'` alike; actual 4,950 and 50. `doc @> '{"status": "published"}'` was
estimated at 50 rows, before and after the expression statistics. An expression
index on `(doc->>'status')`, in place of the statistics object, gave the same
4,950 after `ANALYZE`. Statistics fix the estimate, not the scan: the filter
detoasted every document, about 22,500 buffers against 42 ([Planner statistics](../performance/query-planner-statistics.md)).

**Reading a page.** Twenty articles with all their blocks, as a GraphQL list query
asks for them. A second document table stands in for prose: each body becomes 38
six-character words from a vocabulary of 400, about the same length:

```sql
CREATE TABLE article_docs_prose AS
SELECT id, jsonb_set(doc, '{blocks}', (
  SELECT jsonb_agg(jsonb_set(b, '{body}', to_jsonb((
    SELECT string_agg(substr(md5((1 + abs(hashint4((b->>'id')::int * 64 + k)) % 400)::text), 1, 6), ' ')
    FROM generate_series(1, 38) k))) ORDER BY ord)
  FROM jsonb_array_elements(doc->'blocks') WITH ORDINALITY AS e(b, ord))) AS doc
FROM article_docs;
ALTER TABLE article_docs_prose ADD PRIMARY KEY (id); VACUUM ANALYZE article_docs_prose;
-- 12,633 bytes of JSON text (hex: 12,553); stored 6,488 after pglz, still out of line
PREPARE docs(bigint[]) AS SELECT id, doc FROM article_docs WHERE id = ANY($1);  -- or _prose
-- normalized, one query per level, as a batching loader (DataLoader) sends them:
PREPARE arts(bigint[]) AS SELECT id, title, status, author_id FROM articles WHERE id = ANY($1);
PREPARE blks(bigint[]) AS
  SELECT id, article_id, kind, body FROM blocks WHERE article_id = ANY($1) ORDER BY article_id, position;
-- each page: EXECUTE docs('{1,251,501,…,4751}'), or arts(…) then blks(…)
```

Timed with each document parsed, as a resolver needs it: node-postgres (one
client, named statements, `jsonb` through `JSON.parse` by default) and psycopg
(prepared, `jsonb` through `json.loads` by default). Median of 500 page loads
after warm-up, two runs, on the Unix socket and through a 127.0.0.1 TCP proxy
that held each server-to-client packet for a fixed delay; ms, Node / Python:

| Page of 20 articles | Socket | +1 ms | +5 ms | Buffers |
|---|---|---|---|---|
| Documents, hex (1 query) | 0.43–0.44 / 1.02–1.03 | 1.68–1.71 / 2.32–2.37 | 5.82–5.84 / 6.52–6.55 | 46 + 90 sending |
| Documents, prose (1 query) | 0.67–0.68 / 1.30–1.34 | 1.94–1.96 / 2.66–2.74 | 6.01–6.07 / 6.74–6.78 | 46 + 60 sending |
| Normalized (2 queries) | 0.71 / 0.64 | 3.00–3.11 / 3.07–3.10 | 11.21–11.29 / 11.30–11.32 | 46 + 111 |
| Title only (`doc->>'title'`), hex | 0.12 / 0.16 | 1.29 / 1.32–1.33 | 5.38 / 5.42 | 136 |
| Title only, prose | 0.39–0.42 / 0.42 | 1.56–1.57 / 1.60 | 5.70–5.72 / 5.75–5.76 | 106 |
| `articles.title` only | 0.07–0.10 / 0.10 | 1.25 / 1.26–1.27 | 5.32–5.34 / 5.34–5.35 | 46 |

On the socket the runtimes disagree. In Node, hex documents beat the two batched
queries and prose documents about tied; in Python, `json.loads` on twenty documents
cost more than the second query, and normalized won against both. Prose documents
read fewer TOAST pages than hex yet took longer: `EXPLAIN SERIALIZE` put sending
them at 0.57–0.65 ms against 0.24–0.27, which points to decompression. A document
read pays one round trip and the batched read one per level, so at +1 ms documents
won in both runtimes; a third level (blocks → media) would add a third, by
arithmetic, not measured. With blocks inserted position-first (each article's blocks
on 40 pages), the blocks query read 860 buffers and the page took 1.15 ms on the
socket (psycopg). A hex document's title read all of it (136 buffers) to return 308
bytes of ids and titles.

**Constraints.** What can still be declared on a document:

```sql
BEGIN;
ALTER TABLE article_docs ADD COLUMN author_id bigint
  GENERATED ALWAYS AS ((doc->'author'->>'id')::bigint) STORED REFERENCES authors;
CREATE UNIQUE INDEX ON article_docs ((doc->>'title'));
ALTER TABLE article_docs ADD CHECK (NOT jsonb_path_exists(doc, '$.blocks[*] ? (!exists(@.id))'));
CREATE EXTENSION intarray;  -- overlap (&&) on int4 arrays, indexable with GiST
CREATE FUNCTION block_ids(d jsonb) RETURNS int[] LANGUAGE sql IMMUTABLE
  RETURN ARRAY(SELECT (b->>'id')::int FROM jsonb_array_elements(d->'blocks') b WHERE b ? 'id');
ALTER TABLE article_docs ADD COLUMN bids int[] GENERATED ALWAYS AS (block_ids(doc)) STORED,
  ADD EXCLUDE USING gist (bids gist__int_ops WITH &&), ADD CHECK (#bids = #uniq(sort(bids)));
INSERT INTO article_docs (id, doc) VALUES (9001, '{"title": "x", "author": {"id": 999}, "blocks": []}');
-- ERROR:  insert or update on table "article_docs" violates foreign key constraint "article_docs_author_id_fkey"
ROLLBACK;
```

In the same transaction, a duplicate title failed on the unique index; a block
without an `id` on the first check; a document reusing block id 5 on the
exclusion constraint ("conflicting key value"); and one repeating its own block
id on the second check, since an exclusion constraint does not compare a row
with itself. The `ALTER` that added the last two took 10 s over 5,000 documents
and built a 2 MB GiST index, and `int[]` limits ids to 4 bytes. No constraint
can point a block at a row in another table: a foreign key takes one value per
row, and a block is one of forty in an array.

### Find the bug

Several services write article documents. A check constraint guards their shape,
and its tests pass: an empty title is rejected, and so is `"blocks": {}`.

```sql
ALTER TABLE article_docs ADD CONSTRAINT doc_shape
  CHECK (jsonb_typeof(doc->'blocks') = 'array' AND doc->>'title' <> '');
INSERT INTO article_docs (id, doc) VALUES (9004, '{"title": "", "blocks": []}');   -- rejected
INSERT INTO article_docs (id, doc) VALUES (9005, '{"title": "T", "blocks": {}}');  -- rejected
```

<details><summary>Answer</summary>

A document missing either key passes. `doc->'blocks'` on a missing key is null,
so `jsonb_typeof(null) = 'array'` is null, and a check fails only on false. On
PostgreSQL 18.7, `{"headline": "T", "body": []}` from a service using an older
shape, and `{"title": "T"}`, were both accepted. A column would have had `NOT
NULL`; a field inside a document has no such declaration.

Fix: make null count as a violation.

```sql
ALTER TABLE article_docs ADD CONSTRAINT doc_shape
  CHECK ((jsonb_typeof(doc->'blocks') = 'array' AND doc->>'title' <> '') IS TRUE);
```

With it, both documents were rejected, the two tested documents still were, and
`{"title": "T", "blocks": []}` was accepted.

</details>

## Tradeoffs & when it's wrong

**The case for documents.** The structure is read whole, by key, in one query:
one round trip, where the batched alternative pays one per level. At 1 ms per
round trip, documents beat two batched queries in both runtimes, parsing
included. There is no loader code, no join fan-out, and the shape
matches what the API returns. Variable or sparse attributes need no migrations.

**The case for normalized tables with batched reads.** Each part is a row: an
edit writes that row (237 bytes of WAL for a title, against 14.5 kB for an
incompressible document and 7.5 kB for a prose one), two editors of different
blocks do not wait for each other, filters use per-column statistics and indexes
without detoasting, and partial reads cost what they return. Foreign keys cover
every part. On the same host, two batched queries beat parsed documents in
Python and tied with compressible ones in Node. **Against:** a round trip per
level, loader code, and two queries' worth of mapping.

**The hybrid.** Columns for what is filtered, sorted, joined or constrained
(status, author, published date), and JSONB for the nested part that is only
read and written with its parent. Or keep normalized tables as the source of
truth and maintain a document per article as a read model, which moves the
rewrite cost to a refresh ([Phase 4 — Precomputation](../../04-caching-and-performance/precomputation.md)).

Recommendation, given those cases: normalize what is edited in parts, shared,
filtered or constrained; nest what is small, owned by one parent, and read and
written whole. For a content API whose article bodies are edited block by block,
that means normalized blocks read with one batched query per level, and JSONB
only for per-block attributes that vary by kind.

### What would change the answer

- **How often is a nested part updated on its own?** Often (editors save one block,
  comments arrive): normalize it, since each edit then writes one row instead of
  the whole document and editors do not queue on one row lock. Rarely (written
  whole on publish): the rewrite is paid once, and a document is cheap.
- **Are fields filtered or sorted on?** Yes (status, author, date): make them
  columns, with statistics and indexes. If documents are only fetched by id, the
  missing statistics never matter.
- **Are parts shared across documents** (authors, tags, media)? Then normalize
  them: one row to update, and a foreign key to hold. If a part belongs to one
  document (its blocks), nesting copies nothing.
- **Is the document, compressed, above about 2 kB?** Then it lives out of line:
  every update rewrites all of its chunks, and any field read reads all of it.
  Below, it stays in the row and the rewrite is small.
- **Do clients ask for a subset of fields** (GraphQL selection sets on list
  pages)? Mostly subsets: columns or normalized tables, which read only what was
  asked (46 buffers against 106–136 here). Mostly whole documents: the next
  question decides.
- **How many levels does a typical query nest, and how far away is the database?**
  Two or more levels over a network (1 ms per round trip here): documents in both
  runtimes, one round trip against one per level. Same host: the runtime's JSON
  parsing decides. Python: batched normalized reads (0.64 ms against 1.02 or more).
  Node: documents that do not compress (0.43 against 0.71); compressible ones about
  tie, so the write side decides.

## Failure modes & operational cost

- **Write amplification.** A one-field edit to a large document writes the whole
  value to the table, the WAL, replicas and backups, and leaves dead TOAST chunks
  for `VACUUM`.
- **Misestimated filters** on document fields, and filters that detoast every row;
  fix the estimate with expression statistics, the scan with a column or an index.
- **Shape drift.** Old documents keep old shapes; nothing migrates them, and
  checks miss absent keys (Find the bug).
- **Lost update** ([Isolation levels](../transactions-and-concurrency/isolation-levels.md))
  from read-modify-write in application code: two sessions at read committed each
  read article 8, changed blocks 3 and 20 in Python and wrote the document back;
  block 3's edit was gone. Edit in SQL, as `jsonb_set` above, or use a version
  check ([Optimistic vs pessimistic concurrency](../transactions-and-concurrency/optimistic-vs-pessimistic-locking.md)).
- **Copies inside documents** (an author's name in every article) drift from their source.

Running cost: TOAST storage and its vacuuming, WAL volume proportional to document size
times edit rate, and application-side validation for every shape rule the database cannot hold.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings,
`default_toast_compression = pglz`):

- Every SQL block in order with the outputs shown; the TOAST demo; the four updates' WAL, twice; the estimates before and after `CREATE STATISTICS`, and with an expression index instead; the Find the bug and its fix. Re-run on a second fresh cluster: the setup, the prose table and its title update's WAL (14,307 then 7,454 bytes per row), and the constraints block, each constraint tested with its own insert.
- Two sessions at read committed (psycopg 3.3.10): `jsonb_set` on one document waited and kept both edits; `blocks` updates did not wait; read-modify-write lost an edit.
- Page reads on a third fresh cluster (blocks 1–5 re-run in order), documents parsed: node-postgres 8.23.1 (Node 24, TypeScript 7.0.2 `--strict`) and psycopg 3.3.10, 2 × 500 timed loads per variant after 50 warm-up loads; the proxy was a Python script on 127.0.0.1 with `TCP_NODELAY`, delaying only server-to-client data; buffers and serialization from `EXPLAIN (ANALYZE, BUFFERS, SERIALIZE)`, second execution (those figures from the second cluster); the position-first layout.

Not checked:

- Versions: `pg_column_toast_chunk_id` and `EXPLAIN (SERIALIZE)` arrived in PostgreSQL 17, statistics on expressions in 14, and virtual generated columns in 18, as I understand it. On 18.7, a generated column without `STORED` was virtual, and a foreign key on it was refused ("not supported").
- `lz4` compression, and real prose: the stand-in repeats six-character strings, and English may compress better or worse.
- Latency other than a fixed loopback delay (jitter, bandwidth, a real network), and any query nesting deeper than two levels; the third-level cost is arithmetic.
- DataLoader itself, and resolver work beyond parsing: the timed code sent the two queries directly.
- The history in "Why it exists".

Candidate for `practiced`: one content API built both ways, recording WAL per edit and page reads.

## Sources

- [PostgreSQL 18 — JSON types](https://www.postgresql.org/docs/18/datatype-json.html)
- [PostgreSQL 18 — TOAST](https://www.postgresql.org/docs/18/storage-toast.html)
- [PostgreSQL 18 — `CREATE STATISTICS`](https://www.postgresql.org/docs/18/sql-createstatistics.html)
- [PostgreSQL 18 — Generated columns](https://www.postgresql.org/docs/18/ddl-generated-columns.html)
- [PostgreSQL 18 — `EXPLAIN`](https://www.postgresql.org/docs/18/sql-explain.html)
- [PostgreSQL 18 — JSON functions (`jsonb_set`, `jsonb_path_exists`)](https://www.postgresql.org/docs/18/functions-json.html)
- [PostgreSQL 18 — `intarray`](https://www.postgresql.org/docs/18/intarray.html)
- [graphql/dataloader](https://github.com/graphql/dataloader)
