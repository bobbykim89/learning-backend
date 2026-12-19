# Phase 2, Part D — Beyond relational: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write the last Phase 2 section, Beyond relational, as handbook content: 7 topics and the section's own build. This completes Phase 2.

**Architecture:**
- Task 1 adds the four pairs of scope notes the earlier overlap checks missed for this section.
- Tasks 2–4 write the 7 topics in three batches, in curriculum order.
- Task 5 adds the decision-index entries and the section build, then verifies the tree.

**Tech Stack:**
- The repository is Markdown only. Checks use `grep`, `awk`, `find`, `diff` and `git`.
- SQL is verified in a throwaway PostgreSQL 18 cluster in the session scratchpad.
- Claims about other datastores are verified in throwaway local Docker containers (`CONTAINER`, below). The owner chose this on 2026-12-18. Nothing touches a real cloud account.
- Application snippets are type-checked and run in the scratchpad against libraries installed there (a Python venv, an npm folder).
- No scripts or toolchain files are added to the repository.

**Spec:** [docs/superpowers/specs/2026-12-16-phase-2-data-design.md](../specs/2026-12-16-phase-2-data-design.md). It builds on [the decision handbook design](../specs/2026-12-16-decision-handbook-design.md), CLAUDE.md, and the [Part A](2026-12-16-phase-2a-fundamentals-and-performance.md), [Part B](2026-12-17-phase-2b-transactions-and-orms.md) and [Part C](2026-12-17-phase-2c-schema-evolution-and-modeling.md) plans.

## Testing Adaptation

Each task runs its checks first and sees them fail. It then makes the change, re-runs the checks and sees them pass, and commits. Run every command from `/mnt/projects/learn-backend`. The checks are Part C's, plus `CONTAINER` below.

**`BULLETCHECK`:** expected output `269`, `MATCH`.

```bash
S=<scratchpad>/bulletcheck; mkdir -p $S
awk '/^## Phase 0/,/^## Capstone Projects/' README.md | grep '^- ' | sed 's/^- //' | sort > $S/b
find docs -name README.md -not -path 'docs/superpowers/*' -not -path docs/README.md \
  -exec grep -ohP '^- \[\K.*(?=\]\([a-z0-9-]+\.md\))' {} + | sort > $S/l
wc -l < $S/b; diff $S/b $S/l && echo MATCH
```

**`LINKCHECK`:** expected output `CLEAN`.

```bash
{ find docs -name README.md -not -path 'docs/superpowers/*'; ls docs/decisions.md docs/01-architecture/[a-z]*.md docs/02-data/*/[a-z]*.md 2>/dev/null; } \
| while read r; do d=$(dirname "$r"); grep -oP '\]\(\K[^)#]+(?=\))' "$r" | grep -v '^https\?:' \
| while read l; do t=$(realpath -m --relative-to=. "$d/$l"); [ -e "$t" ] \
|| grep -qF "]($(basename "$t"))" "$(dirname "$t")/README.md" 2>/dev/null \
|| echo "BROKEN $r -> $l"; done; done | grep . || echo CLEAN
```

**`topiccheck FILES…`:** expected output `CHECKED` and nothing else. One change from Part C: a topic may show a non-SQL database language (`json` for OpenSearch or MongoDB queries) in place of SQL.

```bash
topiccheck(){ for f in "$@"; do
  [ -f "$f" ] || { echo "MISSING $f"; continue; }
  fm=$(awk 'NR==1&&/^---$/{i=1;next} i&&/^---$/{exit} i' "$f")
  echo "$fm" | grep -q '^title: .\+' || echo "NO-TITLE $f"
  echo "$fm" | grep -qx 'phase: 02-data' || echo "BAD-PHASE $f"
  echo "$fm" | grep -qx "section: $(basename "$(dirname "$f")")" || echo "BAD-SECTION $f"
  echo "$fm" | grep -qx 'status: learning' || echo "BAD-STATUS $f"
  echo "$fm" | grep -qx 'updated: [0-9]\{4\}-[0-9]\{2\}-[0-9]\{2\}' || echo "BAD-UPDATED $f"
  secs=$(grep -xF -e '## What it is' -e '## Why it exists (what came before)' -e '## Smallest example' \
    -e "## Tradeoffs & when it's wrong" -e '## Failure modes & operational cost' \
    -e '## Open questions / to verify' -e '## Sources' "$f" | tr '\n' '|')
  [ "$secs" = "## What it is|## Why it exists (what came before)|## Smallest example|## Tradeoffs & when it's wrong|## Failure modes & operational cost|## Open questions / to verify|## Sources|" ] || echo "SECTIONS $f"
  h=$(grep -c '^### What would change the answer$' "$f")
  inside=$(awk '/^## Tradeoffs/{t=1} /^## Failure/{t=0} t && /^### What would change the answer$/' "$f" | wc -l)
  last=$(awk '/^## Tradeoffs/{t=1;next} /^## Failure/{t=0} t && /^###? /{l=$0} END{print l}' "$f")
  stray=$(awk '/^### What would change the answer$/{s=1} /^## Failure/{s=0} !s && /What would change/' "$f" | wc -l)
  n=$(awk '/^### What would change the answer$/{s=1;next} /^##/{s=0} s && /^- /' "$f" | wc -l)
  { [ $h -le 1 ] && [ $h -eq $inside ] && [ $stray -eq 0 ] && { [ $h -eq 0 ] || { [ $n -ge 3 ] && [ $n -le 6 ] && [ "$last" = "### What would change the answer" ]; }; }; } || echo "DECISION $f h=$h stray=$stray bullets=$n"
  b=$(grep -c '^### Find the bug$' "$f")
  if [ $b -gt 0 ]; then
    bin=$(awk '/^## Smallest example/{t=1} /^## Tradeoffs/{t=0} t && /^### Find the bug$/' "$f" | wc -l)
    det=$(awk '/^### Find the bug$/{s=1} /^## /{s=0} s && /<details><summary>Answer<\/summary>/' "$f" | wc -l)
    [ $b -eq 1 ] && [ $bin -eq 1 ] && [ $det -eq 1 ] || echo "FINDBUG $f count=$b inside=$bin details=$det"
  fi
  py=$(grep -c '^```python' "$f"); ts=$(grep -cE '^```(typescript|ts|javascript|js)' "$f"); db=$(grep -cE '^```(sql|json)' "$f")
  { [ $db -gt 0 ] || { [ $py -gt 0 ] && [ $ts -gt 0 ]; }; } || echo "NO-SNIPPET $f"
  { [ $py -gt 0 ] && [ $ts -eq 0 ]; } && echo "PY-ONLY $f"
  { [ $ts -gt 0 ] && [ $py -eq 0 ]; } && echo "TS-ONLY $f"
  [ $(wc -l < "$f") -le 370 ] || echo "TOO-LONG $f"
  awk '/^## Sources/{s=1} s' "$f" | grep -q 'https\?://' || echo "NO-SOURCES $f"
done; echo CHECKED; }
```

**`SCRATCHPG`:** the throwaway database. It runs in the session scratchpad on a Unix socket only, with no TCP listener. Use a fresh cluster for each task and stop it when the task ends.

```bash
P=/usr/lib/postgresql/18/bin; D=<scratchpad>/pg18-<task>
$P/initdb -D $D -U postgres -A trust >/dev/null
$P/pg_ctl -D $D -l $D/log -o "-k $D -c listen_addresses=''" start
psql -h $D -U postgres -c 'select version()'
# … verify …
$P/pg_ctl -D $D stop
```

**`INTERLEAVE`:** how concurrency claims are verified. This is unchanged from Part C. Any claim that a statement waits, blocks, conflicts or shows an anomaly is reproduced with two or more connections whose steps run in a fixed order. The report records the interleaving, the settings, and what each session observed.

**`CONTAINER`:** how claims about a datastore other than the system PostgreSQL 18 are verified.

Where to run:
- Run a throwaway local Docker container, named `lb2d-<task>-<service>`, started with `--rm`.
- Publish ports on `127.0.0.1` only (`-p 127.0.0.1::<port>`).
- Give it no volume outside the scratchpad.

What to use:
- Use the images below with an explicit tag. Record the image tag, its digest (`docker image inspect --format '{{index .RepoDigests 0}}'`) and the server version each one reports in the report.

  | Service | Image | Notes |
  |---|---|---|
  | pgvector | `pgvector/pgvector:pg18` | Also usable for any SQL that needs an extension the system cluster lacks. |
  | OpenSearch | `opensearchproject/opensearch:<pinned 2.x or 3.x tag>` | Single node, security plugin disabled, heap 512 MB. |
  | MongoDB | `mongo:<pinned tag>` | `mongo:latest` is already present; pin a tag anyway. |
  | DynamoDB Local | `amazon/dynamodb-local:<pinned tag>` | |
  | MinIO | `minio/minio:<pinned tag>` | |

- Use only the services the topic needs.

Credentials:
- Run clients with fake credentials (`AWS_ACCESS_KEY_ID=local`, `AWS_SECRET_ACCESS_KEY=local`, `AWS_REGION=us-east-1`, with `AWS_PROFILE` unset) and an explicit local endpoint.
- Never run the `aws` CLI against a real endpoint, and never read `~/.aws`.

Cleanup:
- Stop and remove the task's containers when the task ends.
- Never stop, remove or prune any container, image or volume the task did not create. The Docker host also holds the owner's other images.
- If a pull fails or a service won't start, mark the affected claims docs-only in **Open questions / to verify**, and say so in the report.

**Emulators are not the service.**
- DynamoDB Local and MinIO stand in for DynamoDB and S3 in API shape and basic behaviour only.
- A claim about the real service is docs-only and is flagged in Open questions with the doc it rests on. That covers consistency guarantees, throttling, capacity, partition limits, pricing, durability and replication.
- A behaviour observed on an emulator is written as "on DynamoDB Local" or "on MinIO".

## Global Constraints

- **Docs only.** No `package.json`, `pyproject.toml`, lockfile, `Makefile`, `docker-compose.yml` or script file goes in the repository.
- **Frontmatter.** Every topic follows the CLAUDE.md template:
  - `phase: 02-data`
  - `section: beyond-relational`
  - `status: learning`
  - `updated:` the date the topic is written
- **Status.** `status: learning`, never `practiced`.
- **What would change the answer.** This is the last item in `## Tradeoffs & when it's wrong`.
  - It has 3–6 bullets.
  - Each bullet states a fact about the reader's system and the direction it points.
  - A bullet that points the same way whichever way the fact goes is not allowed.
  - Include the subsection only when the topic bears on a decision.
- **Find the bug.** `### Find the bug` is last inside `## Smallest example`, and appears only where a realistic implementation carries a subtle fault.
  - The snippet has no comment, name or heading that points at the fault.
  - The prose before it, anywhere in the topic, does not explain the fault's mechanism.
  - It has exactly one intended fault, also when checked against the topic's own stated rules.
  - It is followed by one `<details><summary>Answer</summary>` block that names the fault, explains why it is wrong, and shows the fix.
  - The fixed code works when substituted into the snippet.
  - A fix claimed to be faster or safer is measured or reproduced.
- **Find-the-bug balance.** Only application-code exercises count; SQL and query-DSL exercises count for neither runtime. Within each batch, at least as many exercises are in TypeScript as in Python. Across Part D, at least one exercise is in Python.
- **Snippets.** The database's own language is the smallest example where the concept lives there: SQL for PostgreSQL, JSON query DSL for OpenSearch, and so on. Application code comes in both Python and TypeScript. That means driver, SDK or client calls (psycopg, node-postgres, pymongo, the MongoDB Node driver, boto3, AWS SDK v3, opensearch-py, the OpenSearch JS client). The two versions do the same thing, including parameter types and any test with its assertion. Where a driver converts types (dates, numbers, bigint), the snippet handles it in both runtimes.
- **Verified SQL.** Run every SQL snippet, and every answer's fixed SQL substituted into the doc's own snippet, against `SCRATCHPG`. Use the pgvector container for pgvector. Claims marked "Checked" name PostgreSQL 18. Behaviour that differs between versions, or that was not run, goes in **Open questions / to verify**.
- **Verified other datastores.** Every claim about OpenSearch, MongoDB, DynamoDB or S3 behaviour is checked with `CONTAINER`, or is docs-only and flagged. A claim observed on an emulator names the emulator. A claim about the real service that an emulator cannot show is docs-only.
- **Verified libraries.** Snippets are type-checked (`mypy --strict`, `tsc --strict`) and run against the versions installed in the scratchpad. The report names each library and its installed version. An API or behaviour not checked this way, including one named only in prose, goes in **Open questions / to verify**.
- **Observed numbers.** Every count, size, timing, recall or ranking result matches an observed run. The code shown is the code that produced it. The topic states the setup: corpus or row count, versions, settings, and whether results were parsed. A comparison between two products runs both on the same machine, the same data and the same client runtime. Nothing is presented as universal.
- **No prices.** Prices and free-tier limits change and differ by region. A topic may name what a service charges for (requests, storage, transfer, capacity units). Any figure is quoted from the pricing page with its date and listed in Open questions.
- **One meaning per term.** Before writing, read the definitions in neighbouring topics (Parts A–C included) and use the same ones. "Consistency" and "eventual consistency" follow Phase 6 `consistency-models`. "Index" means the data structure and is not used for "a search index" without saying so. Where a term has two senses in the book, name both and link the owner.
- **Argue both sides before recommending.** `## Tradeoffs` makes the strongest case for each option before any recommendation. A dedicated store's case is argued at its strongest, not set up to lose to PostgreSQL. No tool or pattern is endorsed without its operating cost and failure modes.
- **Version-specific claims.** Library APIs, server defaults and settings, and features that arrived in a given version go in **Open questions / to verify** unless they were checked this session.
- **Tool-heavy rule.** Three bullets mostly compare products, so they are written as how to choose: the properties that actually differ, the questions about the system that decide between them, and the named products as current examples of points in that space. CLAUDE.md does not list these categories, and this plan rules that they apply here. The three are:
  - `document-stores`: MongoDB and DynamoDB
  - `full-text-search`: PostgreSQL `tsvector` and Elasticsearch/OpenSearch
  - `vector-search`: pgvector and its alternatives
- **Cross-link, don't duplicate.** A concept owned by another topic gets a link and at most one sentence. Ownership follows the bullets, the scope notes and the batch notes below.
- **Sources.** Prefer primary sources:
  - the PostgreSQL docs (full-text search chapter, GIN and GiST);
  - the pgvector README;
  - the OpenSearch and Elasticsearch reference docs;
  - the MongoDB manual (data modeling, read and write concern);
  - the Amazon DynamoDB Developer Guide (single-table design, consistency, GSIs);
  - the Amazon S3 User Guide (consistency model, lifecycle, storage classes);
  - Kleppmann's *Designing Data-Intensive Applications*;
  - Stonebraker and Çetintemel, "One Size Fits All";
  - Malkov and Yashunin's HNSW paper;
  - Robertson and Zaragoza on BM25.

  Use blog posts only when no primary source covers the point.
- **Length.** Roughly 180–300 lines per topic, with a hard ceiling of 370 lines. Aim for at most 330, so that review fixes have room; Part C's fix rounds filled files to the ceiling. Prose is plain and specific. Open questions holds no padding, and "checked" notes take one line per item.
- **README order.** A folder README goes: topic list, then `>` scope notes, then the build last. Cross-phase scope-note links read `Phase N — <bullet or short form>`; same-phase links drop the prefix.
- **No new list items.** No new `- ` items in the root README, and no new `- [` items in any folder README.

## Review Focus

1. **Consistency and durability claims about other stores.** These claims are the most likely to be repeated from memory, out of date, or confused with the emulator. They include:
   - S3 read-after-write behaviour;
   - DynamoDB eventually versus strongly consistent reads, and how GSIs propagate;
   - MongoDB's default read and write concern, and what an acknowledged write survives;
   - OpenSearch's refresh interval, meaning when a written document becomes searchable.

   Each is checked with `CONTAINER` where the local server is the real product (OpenSearch, MongoDB). Otherwise it is docs-only and flagged with its source.
2. **Comparisons between PostgreSQL and a dedicated store.** These cover latency, index size, ranking quality and recall.
   - Both sides run on the same machine, data and client.
   - The setup is stated.
   - An approximate vector index's recall is measured against exact search, not assumed.
   - Ranking differences (`ts_rank` against BM25) are shown on the same corpus and queries.
   - No result is stated beyond the conditions that produced it.
3. **Emulator against service.** Anything observed on DynamoDB Local or MinIO is labelled as such. Anything about throttling, partitions, capacity, cost or durability of the real service rests on its docs.
4. **What "keeping two stores in sync" really costs.** Claims made in `polyglot-persistence`, `full-text-search` and `vector-search` must agree with each other and with Phase 6's `transactional-outbox` and `change-data-capture` scope:
   - dual writes;
   - lag before a write is searchable;
   - drift after a failed sync;
   - rebuilding a search index from the source of truth.

   Failure claims (a write that reached one store and not the other) are reproduced, or flagged.
5. **Duplication and contradiction across topics.** The likely places are:
   - `when-not-relational` against Part A's `what-a-database-does`
   - `document-stores` against Part C's `jsonb-vs-normalized-columns`, Phase 6 `consistency-models`, and Phase 8 `managed-databases`
   - `datastore-families` against Phase 4 `redis-fundamentals` and Part C's `hierarchies-and-recursive-queries`
   - `full-text-search` and `vector-search` against Part A's `index-types`; `vector-search` against Phase 11 `retrieval-infrastructure`
   - `object-storage` against Phase 5 `file-uploads-and-downloads`
   - `polyglot-persistence` against Phase 6 `transactional-outbox`

   Each concept has one owner, and a term means the same thing everywhere.

---

### Task 1: Scope notes for Part D's remaining overlaps

**Files:**
- `docs/02-data/beyond-relational/README.md`
- `docs/02-data/performance/README.md`
- `docs/02-data/modeling-patterns/README.md`
- `docs/06-async-and-distributed/README.md`

**Overlap boundaries.** Each pair gets a `>` scope note on both sides, in the CLAUDE.md format: name the local slug in backticks and link the other topic. The seven pairs already noted in `beyond-relational/README.md` are present on both sides and are not touched.

| Part D topic | Partner | Boundary |
|---|---|---|
| `full-text-search` | same phase: `index-types` (performance) | Full-text search covers text search semantics: parsing, stemming, ranking, and PostgreSQL against a search engine. Index types covers how a GIN or GiST index works and what it costs |
| `vector-search` | same phase: `index-types` (performance) | Vector search covers embeddings, distance, approximate search and recall, and pgvector against the alternatives. Index types covers index access methods in general |
| `document-stores` | same phase: `jsonb-vs-normalized-columns` (modeling-patterns) | Document stores covers a separate document database and access-pattern-first modeling. JSONB covers a document stored inside PostgreSQL |
| `document-stores` | Phase 6 `consistency-models` (06-async-and-distributed) | Phase 2 covers what a document store's read and write settings give a reader in practice. Phase 6 covers the consistency models themselves |

- [ ] **Step 1: Run the checks and see them fail**

```bash
p(){ grep -q "^>.*$2" docs/$1/README.md || echo "MISSING $1 -> $2"; }
p 02-data/beyond-relational 'full-text-search.md`.*index-types'; p 02-data/performance '`index-types.md`.*full-text-search'
p 02-data/beyond-relational 'vector-search.md`.*index-types'; p 02-data/performance '`index-types.md`.*vector-search'
p 02-data/beyond-relational 'document-stores.md`.*jsonb-vs-normalized'; p 02-data/modeling-patterns '`jsonb-vs-normalized-columns.md`.*document-stores'
p 02-data/beyond-relational 'document-stores.md`.*consistency-models'; p 06-async-and-distributed '`consistency-models.md`.*document-stores'
echo DONE
```

Expected output: 8 `MISSING` lines, then `DONE`. A note's first line must name both slugs, so that these patterns match.

- [ ] **Step 2: Add the eight scope notes.** In each README, put the note after the existing scope notes and above any `## Chapter build` or `## Section build`.
- [ ] **Step 3: Verify.** Re-run Step 1: the output is only `DONE`. BULLETCHECK: `269`, `MATCH`. LINKCHECK: `CLEAN`.
- [ ] **Step 4: Commit** with the message `docs(02-data): scope notes for beyond-relational topics`.

---

### Tasks 2–4: Topic batches

Each batch task has the same steps. The topics and the notes specific to each batch follow the steps.

- [ ] **Step 1:** Run `topiccheck <batch files>`. Expected output: one `MISSING` per file, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read:
  - the topics in this section that are already written;
  - the scope notes in this section's README;
  - every topic the batch notes name.

  That keeps each concept with a single owner, keeps terms consistent, and makes links go both ways.
- [ ] **Step 3:** Verify everything the topics claim, and record exactly what you ran, with versions, in the report:
  - Every SQL snippet and every answer's fixed SQL, against `SCRATCHPG` (or the pgvector container).
  - Every claim about another datastore, with `CONTAINER`, or flagged docs-only.
  - Every concurrency or sync-failure claim, with `INTERLEAVE`.
  - Every application snippet, type-checked and run.
- [ ] **Step 4:** Run `topiccheck <batch files>`. Expected output: only `CHECKED`. Then run LINKCHECK. Expected output: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list each of these claims and say whether it was checked (and how: Postgres, container, or emulator) or listed in Open questions:
  - every consistency and durability claim;
  - every cross-product comparison;
  - every emulator-observed behaviour;
  - every sync or dual-write claim;
  - every library or server behaviour the topics use.

  Also list the batch's Find-the-bug exercises by runtime, and every container started and removed.
- [ ] **Step 6: Commit** with the message `docs(02-data): add <short list of topics>`.

**Task 2: Choosing a store.** `beyond-relational/`: `when-not-relational`, `document-stores`, `datastore-families`.
- **`when-not-relational`** covers when the guarantees of a relational DBMS cost more than they give, and how rarely that is true. Concrete cases:
  - write volume or shape beyond one primary;
  - access patterns that are all key lookups at very high scale;
  - data with no stable schema and no cross-record queries;
  - an operational constraint, such as a managed serverless store with no connection management.

  It does not re-explain what those guarantees are: that is Part A's `what-a-database-does`, so link it. The decision subsection names the facts that would move a team off PostgreSQL, and the facts that look like reasons but aren't.
- **`document-stores`** is tool-heavy. It owns access-pattern-first modeling and single-table design:
  - listing access patterns before the schema;
  - partition and sort keys;
  - overloading keys and GSIs;
  - what a query cannot do without a new index;
  - item size limits;
  - transactions and their limits;
  - read and write consistency settings (DynamoDB consistent reads, MongoDB read and write concern).

  Model the same small content example (articles, authors, comments) in both MongoDB and DynamoDB Local, with snippets in both runtimes. Its decision subsection must help the owner's motivating case: a GraphQL content API choosing between moving content to MongoDB or DynamoDB and keeping JSONB documents in PostgreSQL. Link Part C's `jsonb-vs-normalized-columns` for the in-Postgres side and do not repeat its measurements. Buying a database as a managed service is Phase 8 `managed-databases`, and the consistency models themselves are Phase 6 `consistency-models`.
- **`datastore-families`** covers key-value, wide-column, time-series and graph databases. For each family it covers:
  - the data and query shape it fits;
  - what it gives up;
  - the PostgreSQL feature or extension that covers the common case (for example partitioning or BRIN for time-series, recursive CTEs for graph traversal, hstore or a plain table for key-value);
  - the point where that stops being enough.

  Redis itself is Phase 4 `redis-fundamentals`, and trees and graphs in SQL are Part C's `hierarchies-and-recursive-queries`. Measure at least one PostgreSQL stand-in, such as a time-series range query with and without BRIN at a stated row count. Claims about Cassandra-style, InfluxDB or Neo4j-style systems that aren't run are docs-only.

**Task 3: Search.** `beyond-relational/`: `full-text-search`, `vector-search`.
- **`full-text-search`** is tool-heavy. It covers:
  - `tsvector`/`tsquery`, configurations and stemming, `ts_rank`/`ts_rank_cd`, and phrase search;
  - a GIN index on a generated column;
  - what PostgreSQL lacks out of the box against a search engine: BM25 ranking, typo tolerance beyond `pg_trgm`, faceting at scale, analyzers per language, highlighting cost;
  - the search engine's refresh interval;
  - keeping a separate search index in sync with the source of truth.

  Compare the two on the same corpus (stated size) in OpenSearch: index size, query latency, and the top-10 overlap for a fixed query set. Also measure how long a new document takes to become searchable in each. GIN mechanics are Part A's `index-types`; link it.
- **`vector-search`** is tool-heavy. It covers:
  - what an embedding is and where it comes from (the pipeline is Phase 11 `retrieval-infrastructure`);
  - distance metrics;
  - exact against approximate search;
  - pgvector's HNSW and IVFFlat with their build and query settings, measured recall@k against exact search, and index build time and memory;
  - filtering combined with ANN, and its recall trap;
  - dimension limits;
  - when a dedicated vector store's strongest case applies.

  Use the `pgvector/pgvector:pg18` container. Generate embeddings deterministically, from a small local model or synthetic vectors, and state which; synthetic vectors behave differently from real ones, so say so. A dedicated vector store's behaviour is run if its image is pulled, otherwise it is docs-only.

**Task 4: Files and more stores.** `beyond-relational/`: `object-storage`, `polyglot-persistence`.
- **`object-storage`** covers:
  - S3 semantics: key namespace and prefixes; no rename and no append; conditional writes; versioning;
  - the consistency model, which is docs-only for real S3. Run it on MinIO and label the result;
  - multipart upload as a storage mechanism;
  - lifecycle rules and storage classes, including retrieval delay and minimum-duration charges, named without prices;
  - why file bytes don't belong in the database (bytea and large objects against object storage, measured on PostgreSQL for the database side).

  The upload and download API (presigned URLs, the multipart client flow) is Phase 5 `file-uploads-and-downloads`; link it. Snippets use boto3 and AWS SDK v3 against MinIO with fake credentials.
- **`polyglot-persistence`** covers the cost of every added datastore:
  - operations: backups (Phase 7 `backups`), monitoring, upgrades, on-call knowledge;
  - consistency between stores: dual writes and their failure, rebuild from the source of truth, drift detection;
  - the "PostgreSQL for everything" counter-case argued at its strongest.

  Reproduce a dual write that reaches one store and not the other: PostgreSQL and OpenSearch, or PostgreSQL and MinIO. Keeping two stores consistent with an outbox is Phase 6 `transactional-outbox`, and CDC is Phase 6 `change-data-capture`; link both and do not re-teach them. The decision subsection states which facts justify a new store and which don't.

---

### Task 5: Decision index, section build, verification

**Files:** `docs/decisions.md`, `docs/02-data/beyond-relational/README.md`.

**Decision entries.** Each entry is one line, and the question text below is verbatim. Each entry links at least the listed topics. Follow the CLAUDE.md index rules:
- Reuse an existing heading.
- Extend an existing entry rather than adding a second phrasing of the same question.
- Match the existing link-text style in `docs/decisions.md`, which has no `Phase N —` prefix.

All of these go under `## Data stores and modeling`.

- **Extend** the existing `**Relational database, or something else, for this data?**` with `datastore-families`.
- `**A document database, or documents in Postgres?**`: `document-stores`, `jsonb-vs-normalized-columns`, `when-not-relational`
- `**Which datastore family fits this workload: key-value, wide-column, time-series or graph?**`: `datastore-families`, `hierarchies-and-recursive-queries`, Phase 4 `redis-fundamentals`
- `**Postgres full-text search, or a dedicated search engine?**`: `full-text-search`, `index-types`, `polyglot-persistence`
- `**pgvector, or a dedicated vector database?**`: `vector-search`, `index-types`, Phase 11 `retrieval-infrastructure`
- `**Files in the database, or in object storage, and in which storage class?**`: `object-storage`, `data-types`, Phase 5 `file-uploads-and-downloads`
- `**Add another datastore, or stretch the one we have?**`: `polyglot-persistence`, `when-not-relational`, Phase 6 `transactional-outbox`, Phase 6 `change-data-capture`

**Section build.** Use the CLAUDE.md format: four bold-labelled paragraphs, with Done when written as one paragraph like the earlier builds, and `**Result:** _Not built yet._`.
- The Build text must not give away what the build is meant to teach. State the constraints and the checkable outcomes, and let the reader find the surprises.
- Size it to a weekend.
- Exercises lists only topics that at least one Done-when item exercises.

- **Build:** Extend the content service with these features:
  - search over articles, with ranking;
  - "related articles" from embeddings;
  - article images in S3-compatible object storage;
  - one read path served from a document store, modeled for that store.

  Run every added store locally. Keep PostgreSQL as the source of truth.

  **Done when:**
  - The same fixed set of 20 queries runs against at least 100,000 articles in both PostgreSQL full-text search and a search engine. The note records latency, index size, how many of each query's top 10 the two share, and how long a new article takes to become searchable in each.
  - Related articles come from an approximate vector index over at least 100,000 embeddings. Recall@10 against exact search and query latency are recorded at two index settings, and the note says where the embeddings came from.
  - Deleting an article leaves no orphaned image objects once the cleanup has run. The note records how a failure between the database delete and the object delete is detected.
  - The document-store read path lists its access patterns before its keys. The note names one query that it can't serve without adding an index.
  - The search sync process is killed partway through. The index is then brought back in line with PostgreSQL, and the note records how the drift was detected.
  - A note lists every datastore the service now runs. For each one it gives what it costs to operate (backups, monitoring, upgrades), what keeps it in step with PostgreSQL, what PostgreSQL alone would have done instead, and which store would be removed first.

- [ ] **Step 1: Run the checks and see them fail**

```bash
for q in 'A document database, or documents in Postgres' 'Postgres full-text search, or a dedicated search engine' 'pgvector, or a dedicated vector database' 'Files in the database, or in object storage' 'Add another datastore, or stretch the one we have' 'Which datastore family fits this workload'; do grep -qF "$q" docs/decisions.md || echo "NO-ENTRY: $q"; done
grep -F '**Relational database, or something else, for this data?**' docs/decisions.md | grep -q 'datastore-families' || echo "NOT-EXTENDED"
for t in docs/02-data/beyond-relational/[a-z]*.md; do grep -q "### What would change the answer" "$t" && { grep -q "$(basename $t)" docs/decisions.md || echo "UNINDEXED $(basename $t)"; }; done
grep '^- ' docs/decisions.md | grep -v '^- \*\*[^*]*?\*\* — \[' && echo BAD-ENTRY-FORMAT
awk '/^## Section build/{c=1} c' docs/02-data/beyond-relational/README.md | grep -c '^\*\*\(Build\|Exercises\|Done when\|Result\):\*\*'
```

Expected output:
- 6 `NO-ENTRY` lines and `NOT-EXTENDED`.
- `UNINDEXED` lines only for topics not already linked from the index. Before any topic exists, the glob prints a `No such file or directory` error instead; that is expected.
- No `BAD-ENTRY-FORMAT`.
- `0`.

- [ ] **Step 2:** Add the six entries and extend the existing one. Every topic in the section that has the decision subsection must be linked from at least one entry.
- [ ] **Step 3:** Append `## Section build` to `beyond-relational/README.md`, as the last section after the scope notes.
- [ ] **Step 4: Verify.**
  - Re-run Step 1. Expected output: no `NO-ENTRY`, no `NOT-EXTENDED`, no `UNINDEXED`, then `4`.
  - `topiccheck docs/02-data/beyond-relational/[a-z]*.md`: only `CHECKED`.
  - BULLETCHECK: `269`, `MATCH`.
  - LINKCHECK: `CLEAN`.
  - The slug and count checks below. The second confirms that Phase 2 is complete.

```bash
find docs -name README.md -not -path 'docs/superpowers/*' -exec grep -hoP '^- \[.*\]\(\K[a-z0-9-]+\.md(?=\))' {} + | sort | uniq -d | grep . || echo UNIQUE
ls docs/02-data/beyond-relational/[a-z]*.md | wc -l    # 7
ls docs/02-data/*/[a-z]*.md | wc -l                    # 44
```

- [ ] **Step 5: Commit** with the message `docs(02-data): decision index entries and section build for beyond relational`.

---

## Self-Review

| Requirement (spec) | Task |
|---|---|
| Overlap check, both sides (the four pairs earlier checks missed) | 1 |
| 7 topics; SQL verified against PostgreSQL 18 | 2–4 |
| Other datastores verified locally, never against a real cloud account | 2–4 (`CONTAINER`) |
| Application code in both runtimes | 2–4 |
| Tool-heavy shape for document stores, full-text search and vector search | 2, 3 |
| Decision index entries | 5 |
| One section build | 5 |
| Phase 2 complete (44 topics); mapping, link and slug integrity | 1, 5 |

The decision check found no decision without a topic. Every question above maps onto an existing Part D bullet, so no topic is added.
