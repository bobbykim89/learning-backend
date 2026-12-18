---
title: "Full-text search: Postgres `tsvector` vs Elasticsearch/OpenSearch tradeoffs"
phase: 02-data
section: beyond-relational
status: learning
updated: 2026-12-18
---

## What it is

Full-text search finds the documents that contain a query's words, in any inflection, and orders them by
how well they match. PostgreSQL and a search engine share the core: an analyzer turns text into
normalized terms, an inverted index maps each term to the documents that hold it, and a ranking function
orders the matches. In PostgreSQL that index is GIN (GiST also serves `tsvector`); the mechanics and
write cost are [Other index types](../performance/index-types.md). The two differ around the core.

**PostgreSQL.** `to_tsvector(config, text)` normalizes each word to a lexeme with the configuration's
dictionaries, keeping positions. A `tsquery` combines lexemes with `&`, `|`, `!` and `<->` (followed
by), and `@@` matches. On 18.7:

```sql
SELECT to_tsvector('english', 'The connection pools were exhausted; pooling connections helps.');
--  'connect':2,7 'exhaust':5 'help':8 'pool':3,6
SELECT websearch_to_tsquery('english', '"connection pool" -redis or pgbouncer');
--  'connect' <-> 'pool' & !'redi' | 'pgbouncer'
```

Stop words drop and stems merge; the `simple` configuration only lowercases. `to_tsquery` expects
operator syntax (it raised a syntax error on `read file line`); `websearch_to_tsquery` accepts what users
type. `ts_rank` scores how often matching lexemes occur, weighted by labels A to D (1.0, 0.4, 0.2, 0.1 by
default); `ts_rank_cd` also rewards matches close together. The docs: "the ranking functions do not use
any global information", and the default normalization "ignores the document length".

**A search engine** (OpenSearch, Elasticsearch; both built on Lucene) stores JSON documents, with an
analyzer per text field set in the OpenSearch index's mapping, in shards made of immutable segments. Its
default ranking, BM25, uses corpus statistics: rare terms weigh more, long fields less. A write is
acknowledged from the shard's transaction log, but a search sees it only after a **refresh** opens a new
segment. The docs: the refresh interval defaults to `1s`, and unless it is set explicitly, a shard with
no search for `index.search.idle.after` (30 s) stops refreshing "until the next search request arrives".
An OpenSearch *index* is a named collection of documents, like a table; here "index" alone means the
data structure, and the other sense is always "OpenSearch index" or "search index".

| Property | PostgreSQL 18.7 | OpenSearch 3.10.1 |
|---|---|---|
| Where the index lives | in the database, updated in the row's transaction | a separate cluster, fed by a sync pipeline |
| A write is searchable | at commit | after the next refresh |
| Ranking | per document, no corpus statistics | BM25; per-field boosts |
| Typos | none in text search; `pg_trgm` similarity on words | fuzzy matching by edit distance |
| Analysis | 29 languages plus `simple`; the sentence above as shown | per field; `english` kept `were`, same stems |
| Scaling out | read replicas | shards and replicas across nodes |

## Why it exists (what came before)

`LIKE '%word%'` reads every row, knows nothing of inflection and cannot rank. PostgreSQL's text search
began as the `tsearch2` extension and entered core in 8.3; Lucene (1999) became the engine under
Elasticsearch (2010), which OpenSearch forked in 2021 after a licence change. This history is from memory.

## Smallest example

The corpus: the Python 3.14 documentation as plain text (the archive dated 2026-12-10), split at section
headings into 4,669 sections of at least 200 characters, 12.3 million characters in all (median section
1,312). PostgreSQL 18.7 in the `pgvector/pgvector:pg18` container (`shared_buffers` 128 MB, `work_mem` 4
MB) and OpenSearch 3.10.1 (single node, 512 MB heap) ran in Docker on one host and were queried over TCP
on 127.0.0.1 by the same Python 3.14 client. The table, loaded with `COPY`:

```sql
CREATE TABLE sections (
  id     bigint PRIMARY KEY,
  path   text   NOT NULL,
  title  text   NOT NULL,
  body   text   NOT NULL,
  search tsvector GENERATED ALWAYS AS (
           setweight(to_tsvector('english', title), 'A') ||
           setweight(to_tsvector('english', body), 'B')) STORED
);
CREATE INDEX sections_search_idx ON sections USING gin (search);
VACUUM ANALYZE sections;
```

The OpenSearch index, loaded with the bulk API in batches of 500, then refreshed and force-merged:

```json
{ "settings": { "number_of_shards": 1, "number_of_replicas": 0 },
  "mappings": { "properties": {
    "path":  { "type": "keyword" },
    "title": { "type": "text", "analyzer": "english" },
    "body":  { "type": "text", "analyzer": "english" } } } }
```

Both queries, timed exactly as in the code below (id, title and score), require every term and weigh the
title above the body, so the top tens differ by ranking and analysis. Twenty queries of two to five
words (`read file line by line`, `thread pool executor`, `timezone aware datetime`, …), each run 30
times after 5 warm-up runs; ranges are over three runs of the set, after a first that warmed OpenSearch
(2.77 ms):

| Measure | PostgreSQL | OpenSearch |
|---|---|---|
| Size on disk (10⁶ bytes) | 21.6 MB: table 17.2 MB (the stored `tsvector`s 7.8 MB), GIN 4.3 MB | 9.5 MB, including the original text |
| Load | `COPY` 1.6 s, GIN build 0.19 s | bulk and refresh 1.7 s |
| Latency at the client, all 20 queries | median 0.71–0.77 ms, p95 1.26–1.38 ms | median 1.88–2.01 ms, p95 2.87–3.04 ms |
| Four broad queries (1,098–2,294 matches in PostgreSQL) | 4.2–5.0 ms | 1.8–2.5 ms |
| Ten copies of the corpus (a 151 MiB table), `function` (21,300 matches) | 55.8 ms | 3.1 ms |

- **Matches** were close, not equal, as stemmers and stop words differ: `http server` 71 against 97.
- **Top ten.** For the 16 queries with ten or more matches in both, the top tens shared 0.61 of their
  results on average (0.58 with `ts_rank_cd`, 0.64 with normalization 1); the first result agreed for 3
  of 20. Which ordering is better was not judged.
- **`ts_rank` saturates.** Scores approached 1 as matches piled up: 57 of the 200 top-ten slots scored
  at least 0.9999; for `parse command line arguments` 15 sections tied, and `id` chose the top ten.
- **Why PostgreSQL slows with matches.** On ten copies the ranked query fetched all 21,300 matching rows
  (51,917 buffers) to compute `ts_rank` for each, then kept 10; without `ORDER BY` it took 0.25 ms.

**When a write becomes searchable.** In PostgreSQL, 20 of 20 committed inserts were found by the next
statement on another connection, through the GIN index. In OpenSearch, 30 writes at random moments
became searchable 95 to 1,005 ms after acknowledgement (median about 700 ms, polling every 5 ms); a `GET`
by id found each at once. With `refresh=wait_for` the write returned after 305 to 918 ms and the next
search found it. After 35 s without searches, no refresh ran in the 2 s after a write; the first search
then took 361 to 1,008 ms and found it (4 trials).

**Typos and highlighting.** `asyncoi tiemout` matched nothing in PostgreSQL and 22 sections in
OpenSearch with `"fuzziness": "AUTO"`; over the 39,579 distinct lexemes, `pg_trgm` ranked `asyncor` and
`async` above `asyncio`. `ts_headline` (which re-parses the text) on the top ten of `function` took the
query from 7 to 34 ms on the scratch cluster, run after the sort; over all 2,130 matches, 760 ms. An
OpenSearch highlight on `body` took the median server time from 0 to 9 ms.

The same search from application code, in Python (psycopg, opensearch-py):

```python
import os
from typing import NamedTuple

import psycopg
from opensearchpy import OpenSearch

class Hit(NamedTuple):
    id: int
    title: str
    score: float

db = psycopg.connect(os.environ["DATABASE_URL"], autocommit=True)
search = OpenSearch(os.environ["OPENSEARCH_URL"])

def pg_search(text: str) -> list[Hit]:
    rows = db.execute(
        """SELECT id, title, ts_rank(search, q) AS score
           FROM sections, websearch_to_tsquery('english', %s) q
           WHERE search @@ q ORDER BY score DESC, id LIMIT 10""", (text,)).fetchall()
    return [Hit(*r) for r in rows]

def os_search(text: str) -> list[Hit]:
    res = search.search(index="sections", body={"size": 10, "_source": ["title"], "query": {
        "multi_match": {"query": text, "type": "cross_fields", "operator": "and",
                        "fields": ["title^2.5", "body"]}}})
    return [Hit(int(h["_id"]), h["_source"]["title"], h["_score"]) for h in res["hits"]["hits"]]
```

In TypeScript (node-postgres, the OpenSearch JS client), converting the `bigint` id that node-postgres
returns as a string:

```typescript
import pg from "pg";
import { Client } from "@opensearch-project/opensearch";

export type Hit = { id: number; title: string; score: number };

export const db = new pg.Pool({ connectionString: process.env.DATABASE_URL });
export const search = new Client({ node: process.env.OPENSEARCH_URL! });

export async function pgSearch(text: string): Promise<Hit[]> {
  const { rows } = await db.query(
    `SELECT id, title, ts_rank(search, q) AS score
     FROM sections, websearch_to_tsquery('english', $1) q
     WHERE search @@ q ORDER BY score DESC, id LIMIT 10`, [text]);
  return rows.map((r) => ({ id: Number(r.id), title: r.title, score: r.score }));
}

export async function osSearch(text: string): Promise<Hit[]> {
  const res = await search.search({ index: "sections", body: { size: 10, _source: ["title"], query: {
    multi_match: { query: text, type: "cross_fields", operator: "and", fields: ["title^2.5", "body"] } } } });
  return res.body.hits.hits.map((h) => ({
    id: Number(h._id), title: (h._source as { title: string }).title, score: h._score ?? 0 }));
}
```

Both runtimes returned the same ids, titles and scores. For `read file line by line`, PostgreSQL ranked
the table of contents first, OpenSearch a short "Command-line options" section.

### Find the bug

The OpenSearch index is kept current from PostgreSQL. `sections` has gained `updated_at timestamptz NOT
NULL DEFAULT now()`, with a B-tree index; every write sets `updated_at = now()`, and sections are edited,
never deleted. A worker calls `sync_once` every second, passing in the value it returned last time, on a
connection opened with `autocommit=True`. Its tests pass.

```python
from datetime import datetime

import psycopg
from opensearchpy import OpenSearch, helpers
from psycopg.rows import TupleRow

def sync_once(conn: psycopg.Connection[TupleRow], search: OpenSearch, since: datetime) -> datetime:
    rows = conn.execute(
        "SELECT id, path, title, body, updated_at FROM sections"
        " WHERE updated_at > %s ORDER BY updated_at", (since,)).fetchall()
    helpers.bulk(search, ({"_index": "sections", "_id": str(r[0]), "path": r[1], "title": r[2],
                           "body": r[3]} for r in rows))
    last: datetime = rows[-1][4] if rows else since
    return last
```

<details><summary>Answer</summary>

`now()` is when the writing transaction started, but the row becomes visible only at its commit. A
transaction that commits after a later-stamped one has been read appears behind the watermark, and
`updated_at > since` skips it for good. Nothing fails; the search index keeps the old text.

Reproduced: S1 began and updated section 1 (stamped 12:08:31.707); S2 updated section 2 and committed
(31.759); `sync_once` returned 31.759; S1 committed; the next `sync_once` read nothing, and OpenSearch
kept section 1's old text. `clock_timestamp()` failed the same way: the stamp precedes the commit.

Fix: record each change in a queue table inside the writing transaction, and consume what is visible,
so nothing depends on timestamps or commit order. The worker no longer passes a watermark:

```sql
CREATE TABLE search_queue (
  seq        bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  section_id bigint NOT NULL
);
CREATE FUNCTION enqueue_section() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  INSERT INTO search_queue (section_id) VALUES (NEW.id);
  RETURN NULL;
END $$;
CREATE TRIGGER sections_enqueue AFTER INSERT OR UPDATE ON sections
  FOR EACH ROW EXECUTE FUNCTION enqueue_section();
```

```python
def sync_once(conn: psycopg.Connection[TupleRow], search: OpenSearch) -> int:
    with conn.transaction():
        rows = conn.execute(
            "WITH done AS (DELETE FROM search_queue RETURNING section_id)"
            " SELECT id, path, title, body FROM sections"
            " WHERE id IN (SELECT section_id FROM done)").fetchall()
        helpers.bulk(search, ({"_index": "sections", "_id": str(r[0]), "path": r[1], "title": r[2],
                               "body": r[3]} for r in rows))
    return len(rows)
```

The `DELETE` and the `SELECT` share one snapshot, so a queue row is consumed with the text committed
alongside it. In the same interleaving the next run indexed section 1. With OpenSearch unreachable the
bulk call raised, the transaction rolled back and the queue row stayed; a writer that committed while
the worker's transaction was open left its row for the next run. A crash between the bulk call and the
commit re-indexes the same ids, harmless since each is written by `_id`. This is the transactional
outbox ([Phase 6 — The dual-write problem and the transactional
outbox](../../06-async-and-distributed/transactional-outbox.md)), here for a single worker.

The fix has costs. Its transaction stays open across the bulk call: against an OpenSearch that accepted
connections and never answered, the worker sat idle in transaction until the client's 10 s timeout,
`VACUUM` left 100 updated `sections` rows "dead but not yet removable", and a second worker's `DELETE`
waited on the queue rows' locks. The `DELETE` takes the whole backlog: a bulk `UPDATE` of 2,000 rows
queued 2,000 (one trigger insert each), all indexed in one 0.72 s transaction. Production needs a client
timeout far shorter than the default 10 s, a bounded batch, and vacuuming of a queue that every write churns.

</details>

## Tradeoffs & when it's wrong

**The case for PostgreSQL.** The index changes in the row's transaction, so search sees every committed
write and there is no pipeline to build, monitor or repair. Search joins, filters and authorizes with
the same SQL as everything else, under one backup and one access model. Queries matching hundreds of
rows answered in under 2 ms here, faster at the client than OpenSearch over HTTP. Stemming covers 29
languages, phrases and prefixes work (`async:*` matched 366 sections), and `pg_trgm` adds suggestions.
Its costs: `ts_rank` without corpus statistics (saturated and tied here), ranking work that grows with
the matches, no typo tolerance, and GIN writes on the primary.

**The case for a search engine.** Ranking is the product: BM25 weighs rare words and short fields;
analyzers and synonyms are OpenSearch index settings, and fuzziness and boosts are set per query (docs).
A common word cost 3.1 ms at 21,300 matches against PostgreSQL's 55.8 ms; how Lucene avoids scoring
every match was not checked. Facet counts are aggregations over columnar doc values (docs, not
measured). Search runs on its own nodes, scaled by shards and replicas, away from the primary. Its
costs: a second cluster to run, upgrade and back up; a sync pipeline with lag (the sync's own delay plus
a refresh) and drift when it fails; and a full reindex when an analyzer or a field's type changes.

Recommendation, given those cases: start in PostgreSQL with a generated `tsvector` column, a GIN index
and `websearch_to_tsquery`, when search is one feature over data already there. Add a search engine when
users judge relevance, when common queries match tens of thousands of documents, or when search load
must leave the primary, and feed it from an outbox or CDC, not from dual writes.

### What would change the answer

- **Do users judge the result order, and misspell?** Yes: a search engine (BM25, boosts, synonyms,
  fuzzy matching). An admin lookup or a filter by words: PostgreSQL's ranking is enough.
- **Do common queries match tens of thousands of documents?** Yes: PostgreSQL ranks every match (55.8 ms
  at 21,300 here, growing with the count); a search engine. At 1,098–2,294 matches it took 4.2–5.0 ms,
  in the hundreds under 2 ms: PostgreSQL, if that fits the latency budget.
- **Must a writer see their own change in search at once?** Yes: PostgreSQL, or a UI that waits for the
  change to reach the engine or patches it into the results; behind an outbox the save never calls the
  engine, so `refresh=wait_for` holds only the worker. Sync delay plus a refresh is fine: an engine.
- **Can the team run a second store and its sync pipeline?** No: PostgreSQL ([Polyglot
  persistence](polyglot-persistence.md) prices each added store). Yes, with an outbox or [Phase 6 —
  Change Data Capture](../../06-async-and-distributed/change-data-capture.md): a search engine is open.
- **Is the text in a language without spaces between words, or are synonyms managed by the team?**
  Yes: a search engine (its `cjk` analyzer made bigrams; PostgreSQL kept a Japanese sentence as one
  token, and synonym dictionaries are server files). A stemmed, space-separated language: PostgreSQL.

## Failure modes & operational cost

- **Drift.** A timestamp watermark skips late commits (Find the bug). A dual write whose second call
  failed left PostgreSQL with the new title and OpenSearch the old (reproduced). Deletes need a path too.
- **Read-after-write surprises.** A user saves and searches within the refresh interval and their change
  is missing; or the first search after an idle period waits for a refresh (up to 1 s here).
- **Reindexing.** A new analyzer or field type means a new OpenSearch index built from the source of
  truth, with readers switched by an alias (docs); 1.7 s here, growing with the corpus, while the sync
  keeps up.
- **PostgreSQL ranking cost.** `ORDER BY ts_rank` reads every matching row; `ts_headline` over all
  matches instead of the top ten took 760 ms. An expression index instead of a stored column is used
  only if the query repeats the expression, configuration included (docs).
- **Silent limits.** Positions stop at 16,383 and at 256 per lexeme (docs): a phrase after 20,000 words
  did not match, while the same words with `&` did. `to_tsquery` on raw user input raises errors.

Running cost. PostgreSQL: the stored `tsvector` (7.8 MB, more than the 6.4 MB of compressed text) and
GIN upkeep on the primary. A search engine: nodes with heap and file cache, snapshots, upgrades, the
sync worker and its monitoring, and capacity for reindexing.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (the scratch cluster, and the `pgvector/pgvector:pg18`
container for the comparison), `opensearchproject/opensearch:3.10.1`, Python 3.14.8 with psycopg 3.3.10
and opensearch-py 3.2.0 (`mypy --strict`), Node 24 with pg 8.23.1 and @opensearch-project/opensearch
3.10.0 (`tsc --strict`):

- The examples' output, `to_tsquery`'s error, phrase (`"thread pool"` 3 sections, `thread pool` 26) and
  prefix matching, 29 configurations, the Japanese token, both analyzers, fuzzy and trigram results.
- Every comparison figure, the plans, highlighting, the refresh, `wait_for`, `GET` and search-idle
  trials, and the `1s`, `30s` and `REQUEST` (translog) defaults reported by the OpenSearch index settings.
- Both snippets; the Find the bug and fix as interleaved, the failed bulk call and the mid-sync writer;
  the fix's costs (a hung OpenSearch, `VACUUM`, a second worker, the backlog); the failed dual write;
  the position limit.

Not checked:

- A larger corpus of distinct documents: the comparison ran at 4,669 sections and at ten copies.
- Which ranking is better: overlap measures agreement, not relevance; no judged query set was used.
- From the docs only: translog durability, the refresh and search-idle rules, BM25, aggregations,
  highlighters, aliases for reindexing, synonym files, expression-index matching, the `tsvector` limits.
- Elasticsearch itself: only OpenSearch was run. The history in "Why it exists" is from memory.

## Sources

- [PostgreSQL 18 — Controlling text search (ranking, headlines)](https://www.postgresql.org/docs/18/textsearch-controls.html)
- [PostgreSQL 18 — Tables and indexes for text search](https://www.postgresql.org/docs/18/textsearch-tables.html); [Limitations](https://www.postgresql.org/docs/18/textsearch-limitations.html)
- [PostgreSQL 18 — Dictionaries](https://www.postgresql.org/docs/18/textsearch-dictionaries.html); [GIN indexes](https://www.postgresql.org/docs/18/gin.html); [pg_trgm](https://www.postgresql.org/docs/18/pgtrgm.html)
- [OpenSearch — Index settings (refresh interval, search idle)](https://docs.opensearch.org/latest/install-and-configure/configuring-opensearch/index-settings/)
- [OpenSearch — Refresh index API](https://docs.opensearch.org/latest/api-reference/index-apis/refresh/); [Language analyzers](https://docs.opensearch.org/latest/analyzers/language-analyzers/index/)
- [OpenSearch — Multi-match queries](https://docs.opensearch.org/latest/query-dsl/full-text/multi-match/); [Fuzzy queries](https://docs.opensearch.org/latest/query-dsl/term/fuzzy/)
- [Robertson and Zaragoza — The Probabilistic Relevance Framework: BM25 and Beyond, 2009](https://www.staff.city.ac.uk/~sbrp622/papers/foundations_bm25_review.pdf)
- [Python 3.14 documentation downloads (the corpus)](https://docs.python.org/3.14/download.html)
- Martin Kleppmann, *Designing Data-Intensive Applications*, chapters 3 (full-text indexes) and 11 (keeping derived data in sync)
