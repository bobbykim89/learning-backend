# Phase 2, Part A — Relational fundamentals and Performance: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write the first two Phase 2 sections as handbook content. Relational fundamentals has 6 topics and Performance has 7. Each section ends with its own section build. This part also makes the phase-wide changes: the section-build convention, the SQL snippet rule, every Phase 2 scope note, and four leftover Phase 1 wording fixes.

**Architecture:**
- Task 1 makes the convention change and adds the scope notes for all of Phase 2, so Parts B–D only write topics.
- Tasks 2–5 write the 13 topics in four batches, in curriculum order.
- Task 6 adds the decision index entries and both section builds, then verifies the tree.

**Tech Stack:** Markdown only. Checks use `grep`, `awk`, `find`, `diff` and `git`. SQL is verified in a throwaway PostgreSQL 18 cluster in the session scratchpad. No scripts or toolchain files are added to the repository.

**Spec:** [docs/superpowers/specs/2026-12-16-phase-2-data-design.md](../specs/2026-12-16-phase-2-data-design.md). It builds on [the decision handbook design](../specs/2026-12-16-decision-handbook-design.md) and CLAUDE.md.

## Testing Adaptation

Each task runs its checks first and sees them fail. It then makes the change, re-runs the checks and sees them pass, and commits. Run every command from `/mnt/projects/learn-backend`.

**`BULLETCHECK`:** unchanged from Phase 1. Expected output: `269`, `MATCH`.

```bash
S=/tmp/bulletcheck; mkdir -p $S
awk '/^## Phase 0/,/^## Capstone Projects/' README.md | grep '^- ' | sed 's/^- //' | sort > $S/b
find docs -name README.md -not -path 'docs/superpowers/*' -not -path docs/README.md \
  -exec grep -ohP '^- \[\K.*(?=\]\([a-z0-9-]+\.md\))' {} + | sort > $S/l
wc -l < $S/b; diff $S/b $S/l && echo MATCH
```

**`LINKCHECK`:** extended to the Phase 1 and Phase 2 topic files.

```bash
{ find docs -name README.md -not -path 'docs/superpowers/*'; ls docs/decisions.md docs/01-architecture/[a-z]*.md docs/02-data/*/[a-z]*.md 2>/dev/null; } \
| while read r; do d=$(dirname "$r"); grep -oP '\]\(\K[^)#]+(?=\))' "$r" | grep -v '^https\?:' \
| while read l; do t=$(realpath -m --relative-to=. "$d/$l"); [ -e "$t" ] \
|| grep -qF "]($(basename "$t"))" "$(dirname "$t")/README.md" 2>/dev/null \
|| echo "BROKEN $r -> $l"; done; done | grep . || echo CLEAN
```

**`topiccheck FILES…`:** the Phase 1 check with three changes:
- It expects `phase: 02-data`.
- It expects `section:` to match the file's folder.
- It applies the Phase 2 snippet rule: a SQL block, or both Python and TypeScript. It flags a topic that has only one of the two runtimes.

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
  py=$(grep -c '^```python' "$f"); ts=$(grep -cE '^```(typescript|ts|javascript|js)' "$f"); sq=$(grep -c '^```sql' "$f")
  { [ $sq -gt 0 ] || { [ $py -gt 0 ] && [ $ts -gt 0 ]; }; } || echo "NO-SNIPPET $f"
  { [ $py -gt 0 ] && [ $ts -eq 0 ]; } && echo "PY-ONLY $f"
  { [ $ts -gt 0 ] && [ $py -eq 0 ]; } && echo "TS-ONLY $f"
  [ $(wc -l < "$f") -le 370 ] || echo "TOO-LONG $f"
  awk '/^## Sources/{s=1} s' "$f" | grep -q 'https\?://' || echo "NO-SOURCES $f"
done; echo CHECKED; }
```

**`SCRATCHPG`:** the throwaway database used to verify SQL. It runs in the session scratchpad, on a Unix socket only, with no TCP listener, and nothing from it goes into the repo. Stop it when the task ends.

```bash
P=/usr/lib/postgresql/18/bin; D=<scratchpad>/pg18
$P/initdb -D $D -U postgres -A trust >/dev/null
$P/pg_ctl -D $D -l $D/log -o "-k $D -c listen_addresses=''" start
psql -h $D -U postgres -c 'select version()'
# … verify …
$P/pg_ctl -D $D stop
```

## Global Constraints

- **Docs only.** No `package.json`, `pyproject.toml`, lockfile, `Makefile` or script file in the repository.
- **Frontmatter.** Every topic follows the CLAUDE.md template. Frontmatter is `phase: 02-data`, `section: <subfolder>`, `status: learning` and `updated: 2026-12-16`.
- **Status.** `status: learning`, never `practiced`.
- **What would change the answer.** `### What would change the answer` is the last item in `## Tradeoffs & when it's wrong`. It has 3–6 bullets, and each bullet states a fact about the reader's system and the direction it points. Include it only when the topic bears on a decision.
- **Find the bug.** `### Find the bug` is last inside `## Smallest example`, and appears only where a realistic implementation carries a subtle fault. The snippet must not contain a comment, name or heading that points at the fault, and the prose just before it must not state the fault's mechanism. It has exactly one intended fault, also when checked against the topic's own stated rules. It is followed by one `<details><summary>Answer</summary>` block that names the fault, explains why it is wrong, and shows the fix. The fixed code must work against the rest of the snippet.
- **Snippets.** `Smallest example` uses SQL where the concept lives in the database. Application code (driver, ORM or query-builder calls) comes in both Python and TypeScript, and the two versions behave the same. For Find-the-bug exercises in application code, alternate Python and TypeScript across a batch, with at least as many in TypeScript as in Python.
- **Verified SQL.** Run every SQL snippet, and every answer's fixed SQL substituted into the doc's own snippet, against `SCRATCHPG`. Compile or type-check application snippets in scratch the same way. Claims marked "Checked" name PostgreSQL 18. Behaviour that differs between Postgres versions, or that was not run, goes in **Open questions / to verify**.
- **Plans and timings.** `EXPLAIN` output and timings depend on data, version and settings. When a topic shows them, it states the setup (row counts, version, settings changed) and does not present them as universal.
- **Argue both sides before recommending.** `## Tradeoffs` makes the strongest case for each option before any recommendation. No tool or pattern is endorsed without its operating cost and failure modes.
- **Version-specific claims.** Library APIs, Postgres defaults and settings, and features that arrived in a given version go in **Open questions / to verify** unless they were checked this session.
- **Tool-heavy rule.** Tool-heavy topics are written as "how to choose" the tool. `finding-slow-queries` covers how to choose and use the database's query telemetry. `connection-pooling` covers how to choose a pooler, with PgBouncer as one current example.
- **Cross-link, don't duplicate.** A concept owned by another topic gets a link and at most one sentence. Ownership follows the bullets and the scope notes.
- **Sources.** Prefer primary sources: the PostgreSQL docs, Codd's 1970 paper, the textbooks, and the PgBouncer docs. Use blog posts only when no primary source covers the point.
- **Length.** Roughly 180–300 lines per topic, with a hard ceiling of 370 lines. Prose is plain and specific. Open questions holds no padding, and "checked" notes take one line per item.
- **README order.** A folder README goes: topic list, then `>` scope notes, then the build last. Cross-phase scope-note links read `Phase N — <bullet or short form>`.
- **No new list items.** No new `- ` items in the root README, and no new `- [` items in any folder README.

## Phase 2 decisions (owner-approved)

**Section builds.**
- Applies to Phases 2 and 3: each subsection README ends with `## Section build`. It has the same four bold-labelled fields as a chapter build: **Build:**, **Exercises:**, **Done when:** and **Result:**.
- The phase README has no build. It gets one sentence saying the builds live in the section READMEs.
- Finishing a section build earns `practiced` for the topics it exercised.

**Snippet rule.** In Phases 2 and 3, a SQL block can be the smallest example. Application code appears in both runtimes, as above.

**Overlap boundaries.** Each pair gets a `>` scope note on both sides. Partner folders are given relative to `docs/`.

| Phase 2 topic (section) | Partner | Boundary |
|---|---|---|
| `data-types` (relational-fundamentals) | Phase 0 `time-and-timezones` (00-mental-models) | Phase 0: UTC discipline and what a stored timestamp must capture. Phase 2: which Postgres type holds it and how `timestamptz` behaves |
| `btree-indexes` (performance) | Phase 0 `identifier-strategies` (00-mental-models) | Phase 0: choosing an ID scheme. Phase 2: what random versus ordered keys do to a B-tree |
| `connection-pooling` (performance) | Phase 0 `wsgi-asgi-and-clustering` (00-mental-models) | Phase 0: workers, threads and processes per host. Phase 2: how many database connections that implies, and pooling them |
| `relational-modeling` (relational-fundamentals) | Phase 4 `precomputation` (04-caching-and-performance) | Phase 2: denormalization as a schema design choice. Phase 4: precomputed read models (materialized views, rollups) as a performance technique |
| `finding-slow-queries` (performance) | Phase 4 `profiling` (04-caching-and-performance) | Phase 2: finding the slow query from the database's side. Phase 4: profiling the application process |
| `isolation-levels` (transactions-and-concurrency) | Phase 6 `consistency-models` (06-async-and-distributed) | Phase 2: anomalies inside one database's transactions. Phase 6: what readers see across replicas and services |
| `locking-and-deadlocks` (transactions-and-concurrency) | Phase 6 `distributed-locks` (06-async-and-distributed) | Phase 2: locks the database grants inside a transaction. Phase 6: locks coordinated across processes with no shared transaction |
| `optimistic-vs-pessimistic-locking` (transactions-and-concurrency) | Phase 4 `http-caching` (04-caching-and-performance) | Phase 2: version columns and compare-and-set in the database. Phase 4: `ETag` and conditional requests carrying the version over HTTP |
| `raw-sql-safely` (orms-and-access-layers) | Phase 3 `injection` (03-security/application-vulnerabilities) | Phase 2: building SQL safely in code (parameters, typed builders). Phase 3: the injection attack class across languages |
| `migrations-in-cicd` (schema-evolution) | Phase 8 `cicd-pipelines` (08-infrastructure-and-delivery) | Phase 2: ordering migrations against deploys, and rollback. Phase 8: the pipeline that runs them |
| `zero-downtime-migrations` (schema-evolution) | Phase 8 `deployment-strategies` (08-infrastructure-and-delivery) | Phase 2: schema changes that old and new code both survive. Phase 8: how the new code rolls out |
| `soft-deletes` (modeling-patterns) | Phase 3 `compliance-basics` (03-security/data-protection-and-operations) | Phase 2: the modeling tradeoff of hiding rows. Phase 3: when the law requires the data actually gone |
| `audit-trails-and-temporal-data` (modeling-patterns) | Phase 3 `audit-logging` (03-security/data-protection-and-operations) | Phase 2: history tables and temporal data as part of the model. Phase 3: security audit logs (what to record, tamper resistance, retention) |
| `audit-trails-and-temporal-data` (modeling-patterns) | Phase 6 `event-sourcing` (06-async-and-distributed) | Phase 2: keeping history beside current state. Phase 6: the event log as the source of truth |
| `multi-tenancy` (modeling-patterns) | Phase 10 `tenant-isolation-and-fairness` (10-scaling) | Phase 2: where tenant data lives and row-level security. Phase 10: noisy neighbours and fair resource sharing |
| `idempotency-keys` (modeling-patterns) | Phase 6 `idempotent-consumers` (06-async-and-distributed) | Phase 2: storing keys and results for client requests. Phase 6: deduplicating message deliveries |
| `object-storage` (beyond-relational) | Phase 5 `file-uploads-and-downloads` (05-api-design) | Phase 2: S3 semantics, consistency, lifecycle and storage classes. Phase 5: the upload and download API (presigned URLs, multipart) |
| `vector-search` (beyond-relational) | Phase 11 `retrieval-infrastructure` (11-advanced) | Phase 2: storing and querying embeddings. Phase 11: the retrieval pipeline built on them |
| `document-stores` (beyond-relational) | Phase 8 `managed-databases` (08-infrastructure-and-delivery) | Phase 2: modeling for a document store. Phase 8: buying a database as a managed service |
| `datastore-families` (beyond-relational) | Phase 4 `redis-fundamentals` (04-caching-and-performance) | Phase 2: where key-value stores fit among datastore families. Phase 4: Redis itself |
| `polyglot-persistence` (beyond-relational) | Phase 6 `transactional-outbox` (06-async-and-distributed) | Phase 2: the cost of each added datastore. Phase 6: keeping two stores consistent with an outbox |
| `mvcc-and-vacuum` (transactions-and-concurrency) | Phase 11 `database-internals` (11-advanced) | Phase 2: MVCC as it affects application behaviour (bloat, `VACUUM`, long transactions). Phase 11: storage, WAL and buffer-pool internals |
| `upserts-and-bulk-operations` (relational-fundamentals) | same phase: `idempotency-keys` (modeling-patterns) | Upserts: `ON CONFLICT` mechanics. Idempotency keys: the request-deduplication design built on them |
| `locking-and-deadlocks` (transactions-and-concurrency) | same phase: `optimistic-vs-pessimistic-locking` | Locking: lock modes, ordering and deadlocks. Optimistic vs pessimistic: choosing the strategy |
| `hierarchies-and-recursive-queries` (modeling-patterns) | same phase: `datastore-families` (beyond-relational) | Hierarchies: trees and graphs in SQL. Datastore families: when a graph database is the better fit |

**Phase 1 leftovers.** These come from the Phase 1 final review and are fixed in Task 1:
1. `docs/01-architecture/di-frameworks.md`: the trim dropped the `@pytest.fixture` with `yield` teardown API from Open questions, but the snippets at :131–:177 still use it. Restore it as one "not checked" item.
2. `docs/01-architecture/manual-di.md:219-220`: "Nothing calls `end()` on them" covers both objects, but the mailer's method is `close()`. Change it to "Nothing calls `pool.end()` or `mailer.close()`; the pool's connections linger until its idle timeout."
3. `docs/01-architecture/api-error-taxonomy.md:175`: the sentence about the `RedeemError` union reads as if it describes this snippet. Make it conditional ("would switch on `kind`").
4. `docs/01-architecture/architecture-decision-records.md:203`: "looked up in accounts by every service" includes accounts itself. Change it to "by every other service".

## Review Focus

1. **Unflagged Postgres version claims.** Defaults, settings, and features introduced in a specific version (for example, adding a column with a default without a rewrite, B-tree deduplication, `uuidv7()`) must be checked against PostgreSQL 18 this session or listed in Open questions. Reviewers check every such claim.
2. **Find-the-bug quality.** Check for exactly one fault, no giveaway, and a fix that works in the doc's own snippet. A careful reader should be able to find the fault without the answer.
3. **Plans and timings presented as universal.** Any `EXPLAIN` output or timing must state its setup. Reviewers flag claims like "the planner will choose X" made without stating the conditions.
4. **Duplication across adjacent topics.** The likely places are:
   - the index trio (`btree-indexes`, `composite-and-partial-indexes`, `index-types`)
   - the planner trio (`explain-analyze`, `query-planner-statistics`, `finding-slow-queries`)
   - `data-types` against `jsonb-vs-normalized-columns`
   - `relational-modeling` against `jsonb-vs-normalized-columns`
   Each concept has one owner.
5. **Factor-only decision bullets.** Same rule as Phases 0 and 1.

---

### Task 1: Section-build convention, Phase 2 scope notes, Phase 1 leftovers

**Files:**
- `CLAUDE.md`
- `docs/02-data/README.md`
- `docs/03-security/README.md`
- the seven `docs/02-data/*/README.md`
- the partner READMEs named in the overlap table
- the four Phase 1 files named under Phase 1 leftovers

**Produces:** the `## Section build` convention and the Phase 2 snippet rule, which Tasks 2–6 and Parts B–D follow.

- [ ] **Step 1: Run the checks and see them fail**

```bash
grep -c 'Section build' CLAUDE.md
grep -c 'Section build\|section README' docs/02-data/README.md docs/03-security/README.md
p(){ grep -q "^>.*$2" docs/$1/README.md || echo "MISSING $1 -> $2"; }
p 02-data/relational-fundamentals time-and-timezones; p 00-mental-models data-types
p 02-data/performance identifier-strategies; p 00-mental-models btree-indexes
p 02-data/performance wsgi-asgi-and-clustering; p 00-mental-models connection-pooling
p 02-data/relational-fundamentals precomputation; p 04-caching-and-performance relational-modeling
p 02-data/performance '04-caching-and-performance/profiling'; p 04-caching-and-performance finding-slow-queries
p 02-data/transactions-and-concurrency consistency-models; p 06-async-and-distributed isolation-levels
p 02-data/transactions-and-concurrency distributed-locks; p 06-async-and-distributed locking-and-deadlocks
p 02-data/transactions-and-concurrency http-caching; p 04-caching-and-performance optimistic-vs-pessimistic-locking
p 02-data/orms-and-access-layers injection; p 03-security/application-vulnerabilities raw-sql-safely
p 02-data/schema-evolution cicd-pipelines; p 08-infrastructure-and-delivery migrations-in-cicd
p 02-data/schema-evolution deployment-strategies; p 08-infrastructure-and-delivery zero-downtime-migrations
p 02-data/modeling-patterns compliance-basics; p 03-security/data-protection-and-operations soft-deletes
p 02-data/modeling-patterns audit-logging; p 03-security/data-protection-and-operations audit-trails-and-temporal-data
p 02-data/modeling-patterns event-sourcing; p 06-async-and-distributed audit-trails-and-temporal-data
p 02-data/modeling-patterns tenant-isolation-and-fairness; p 10-scaling multi-tenancy
p 02-data/modeling-patterns idempotent-consumers; p 06-async-and-distributed idempotency-keys
p 02-data/beyond-relational file-uploads-and-downloads; p 05-api-design object-storage
p 02-data/beyond-relational retrieval-infrastructure; p 11-advanced vector-search
p 02-data/beyond-relational managed-databases; p 08-infrastructure-and-delivery document-stores
p 02-data/beyond-relational redis-fundamentals; p 04-caching-and-performance datastore-families
p 02-data/beyond-relational transactional-outbox; p 06-async-and-distributed polyglot-persistence
p 02-data/transactions-and-concurrency database-internals; p 11-advanced mvcc-and-vacuum
p 02-data/relational-fundamentals idempotency-keys; p 02-data/modeling-patterns upserts-and-bulk-operations
p 02-data/transactions-and-concurrency '`locking-and-deadlocks.md`.*optimistic'
p 02-data/modeling-patterns datastore-families; p 02-data/beyond-relational hierarchies-and-recursive-queries
grep -c 'pytest.fixture' docs/01-architecture/di-frameworks.md
grep -cF 'Nothing calls `pool.end()` or' docs/01-architecture/manual-di.md
grep -c 'would switch' docs/01-architecture/api-error-taxonomy.md
grep -c 'every other service' docs/01-architecture/architecture-decision-records.md
echo DONE
```

Expected output:
- `0`, then `0` for each of the two READMEs.
- 49 `MISSING` lines.
- `2` (the two snippet decorators only), then `0`, `0`, `0`.
- `DONE`.

Then run BULLETCHECK: `269`, `MATCH`.

- [ ] **Step 2: Update CLAUDE.md.**
  - In "Structure", next to `docs/` / "Each phase README gets a `## Chapter build`", add that Phases 2 and 3 use section builds.
  - In "Writing a chapter", step 5 and "### Chapter build": for Phases 2 and 3, each subsection README ends with `## Section build`. It has the same four fields as a chapter build, and the phase README has none. Replace the current sentence "For Phases 2 and 3 it goes in the phase README, not the subsection READMEs".
  - In the topic template note, "`Smallest example` carries Python and TypeScript/Node snippets where both apply", add the Phase 2/3 SQL rule from **Phase 2 decisions**.
  - Make no other changes to CLAUDE.md.
- [ ] **Step 3: Add the builds pointer.** Add one sentence to `docs/02-data/README.md` and to `docs/03-security/README.md` saying that each section's build lives in its section README.
- [ ] **Step 4: Add the scope notes.** Add a scope note for every row of the overlap table, on both sides. Follow the CLAUDE.md format: name the local slug in backticks and link the other topic. The order within each README is: topic list, then scope notes, then the build. Partner READMEs that already have a `## Chapter build` keep it last, with the new note added above it.
- [ ] **Step 5: Fix the four Phase 1 leftovers** exactly as worded under **Phase 1 leftovers**.
- [ ] **Step 6: Verify.**
  - Re-run Step 1. Expected output: `1` or more, then `1` for each README, then only the leftover counts (`3` or more, then `1`, `1`, `1`), then `DONE`.
  - BULLETCHECK: `269`, `MATCH`.
  - LINKCHECK: `CLEAN`.
- [ ] **Step 7: Commit** with the message `docs(02-data): section builds, scope notes, Phase 1 leftovers`.

---

### Tasks 2–5: Topic batches

Each batch task has the same steps. The topics and the notes specific to each batch follow the steps.

- [ ] **Step 1:** Run `topiccheck <batch files>`. Expected output: one `MISSING` per file, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read the topics in the same section that are already written, and the scope notes in this section's README. That keeps each concept with a single owner and makes links go both ways.
- [ ] **Step 3:** Verify all SQL, and every answer's fixed SQL, against `SCRATCHPG`. Compile or type-check any application code in scratch. Record exactly what you ran in the report.
- [ ] **Step 4:** Run `topiccheck <batch files>`. Expected output: only `CHECKED`. Then run LINKCHECK. Expected output: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list every Postgres version-specific claim and every library API the topics use. For each one, say whether it was checked against PostgreSQL 18 or listed in Open questions.
- [ ] **Step 6: Commit** with the message `docs(02-data): add <short list of topics>`.

**Task 2: The model and its guarantees.** `relational-fundamentals/`: `what-a-database-does`, `relational-modeling`, `keys-and-constraints`.
- `what-a-database-does` owns the list of what a DBMS guarantees. It links to `when-not-relational` for when those guarantees aren't worth it, and to Phase 11 `database-internals` for how they are delivered.
- `relational-modeling` owns normalization and denormalization in general. Nesting a document inside a row is `jsonb-vs-normalized-columns`, and precomputed read models are Phase 4 `precomputation`.
- `keys-and-constraints` owns invariants the database enforces: the `ON DELETE` choices on foreign keys, partial unique indexes as constraints, and deferrable constraints. Rejecting bad input at the edge is Phase 1 `boundary-validation`. The choice of ID scheme is Phase 0 `identifier-strategies`.

**Task 3: Types and SQL.** `relational-fundamentals/`: `data-types`, `sql-beyond-crud`, `upserts-and-bulk-operations`.
- `data-types` covers:
  - `numeric`, integer cents, or float for money
  - `timestamptz` semantics
  - `text` vs `varchar(n)`
  - a Postgres enum vs a check constraint vs a lookup table
  - arrays
  - JSONB as a column type: operators, and GIN at most one sentence, linking `index-types`

  It does not cover when to store a document; that is `jsonb-vs-normalized-columns`.
- `sql-beyond-crud` makes the case for one query with joins, windows, CTEs or `LATERAL` over several queries stitched together in code. It links to `n-plus-one` and does not restate it. Keyset pagination is Phase 5.
- `upserts-and-bulk-operations` owns `ON CONFLICT` (including what `DO NOTHING` returns), `RETURNING`, `MERGE` where relevant, multi-row inserts, and `COPY`. The request-deduplication design is `idempotency-keys`.

**Task 4: Indexes.** `performance/`: `btree-indexes`, `composite-and-partial-indexes`, `index-types`.
- `btree-indexes` owns:
  - the structure
  - why an index is a sorted copy that costs writes and space
  - random vs ordered keys (linking Phase 0 `identifier-strategies`)

  It does not cover plan reading; that is `explain-analyze`.
- `composite-and-partial-indexes` owns column order, partial indexes, `INCLUDE`, and index-only scans. It links to `mvcc-and-vacuum` for the visibility map and does not explain it.
- `index-types` owns choosing GIN, GiST, BRIN or hash. It links to `full-text-search`, `vector-search` and Phase 10 `table-partitioning` where those apply.

**Task 5: Reading plans and finding bottlenecks.** `performance/`: `explain-analyze`, `query-planner-statistics`, `finding-slow-queries`, `connection-pooling`.
- `explain-analyze` owns reading a plan: node types, the three join algorithms, estimated vs actual rows, and `BUFFERS`. It states the setup of every plan it shows.
- `query-planner-statistics` owns `ANALYZE`, the statistics targets, correlated columns and extended statistics, and the ways misestimates arise. `explain-analyze` shows where a misestimate appears in a plan; this topic explains why it happens.
- `finding-slow-queries` is tool-heavy. It covers how to choose and use query telemetry: `log_min_duration_statement`, `auto_explain` and `pg_stat_statements`, and ranking by total time vs mean time. Application profiling is Phase 4 `profiling`.
- `connection-pooling` is tool-heavy. It covers:
  - pool sizing math
  - application pools vs an external pooler
  - PgBouncer's pooling modes, and what transaction mode breaks (session state, and prepared statements depending on version, which goes in Open questions)
  - the symptoms of pool exhaustion

  Workers per host are Phase 0 `wsgi-asgi-and-clustering`. Pool lifecycle in code is Phase 1 `manual-di`; link it.

---

### Task 6: Decision index, section builds, verification

**Files:** `docs/decisions.md`, `docs/02-data/relational-fundamentals/README.md`, `docs/02-data/performance/README.md`.

**Required decision entries.** Each entry is one line. The question text below is verbatim, and each entry links at least the listed topics. Follow the CLAUDE.md index rules: reuse an existing heading, and extend an existing entry rather than adding a second phrasing of the same question. Most of these entries go under `## Data stores and modeling`.

- `**Normalize this, or denormalize it on purpose?**`: `relational-modeling`, `jsonb-vs-normalized-columns`, Phase 4 `precomputation`
- `**Which invariants does the database enforce, and which does the application?**`: `keys-and-constraints`, Phase 1 `boundary-validation`, Phase 1 `domain-modeling`
- `**numeric, integer cents, or float for this amount?**`: `data-types`
- `**Postgres enum, check constraint, or lookup table for this set of values?**`: `data-types`, `keys-and-constraints`
- `**One query with joins, windows or CTEs, or several queries stitched in code?**`: `sql-beyond-crud`, `n-plus-one`
- `**Read-then-write, upsert, or insert and catch the conflict?**`: `upserts-and-bulk-operations`, `idempotency-keys`, `optimistic-vs-pessimistic-locking`
- `**Row-by-row inserts, batched inserts, or COPY?**`: `upserts-and-bulk-operations`
- `**Add an index for this query, and which columns in which order?**`: `btree-indexes`, `composite-and-partial-indexes`, `explain-analyze`
- `**B-tree, or GIN, GiST, BRIN or hash?**`: `index-types`
- `**Why is this query slow: the plan, the statistics, or something outside the query?**`: `explain-analyze`, `query-planner-statistics`, `finding-slow-queries`
- `**How big should the connection pool be, and is an external pooler needed?**`: `connection-pooling`, Phase 0 `wsgi-asgi-and-clustering`

**Section builds.** Use the CLAUDE.md format: four bold-labelled paragraphs, with `**Result:** _Not built yet._`. The Build text must not give away what the build is meant to teach. State the constraints and checkable outcomes, and let the reader find the surprises. Size each build to an evening or a weekend. Exercises lists only the topics the build actually exercises.

- **Relational fundamentals.** Design and load the schema for a small content service: articles, authors, tags, and revisions of an article's body.
  - The schema must reject invalid data on its own, whatever the application does.
  - The service needs:
    - one report that is naturally a window function or CTE (for example, each author's latest revision)
    - one idempotent write
    - one bulk load

  **Done when:**
  - A script of deliberately invalid writes fails every one of them, each with an error that names its constraint.
  - The report runs as a single query.
  - Loading the same 1,000,000 rows row-by-row, in batches, and with `COPY` produces three recorded timings.
- **Performance.** Load a table of at least 1,000,000 rows with a realistic skew, then take three slow queries and make each one fast.

  **Done when:**
  - `EXPLAIN (ANALYZE, BUFFERS)` before and after is recorded for each query.
  - At least one planner misestimate is reproduced and then corrected.
  - Pool exhaustion is caused on purpose under load, and its symptom is recorded as the client saw it.

- [ ] **Step 1: Run the checks and see them fail**

```bash
for q in 'Normalize this, or denormalize it on purpose' 'B-tree, or GIN, GiST, BRIN or hash' 'How big should the connection pool be'; do grep -qF "$q" docs/decisions.md || echo "NO-ENTRY: $q"; done
for t in docs/02-data/relational-fundamentals/[a-z]*.md docs/02-data/performance/[a-z]*.md; do grep -q "### What would change the answer" "$t" && { grep -q "$(basename $t)" docs/decisions.md || echo "UNINDEXED $(basename $t)"; }; done
grep '^- ' docs/decisions.md | grep -v '^- \*\*[^*]*?\*\* — \[' && echo BAD-ENTRY-FORMAT
for s in relational-fundamentals performance; do awk '/^## Section build/{c=1} c' docs/02-data/$s/README.md | grep -c '^\*\*\(Build\|Exercises\|Done when\|Result\):\*\*'; done
```

Expected output:
- 3 `NO-ENTRY` lines.
- Some `UNINDEXED` lines: topics that are already linked from the index do not appear.
- No `BAD-ENTRY-FORMAT`.
- `0` and `0`.

- [ ] **Step 2:** Add the 11 entries. Every topic in the two sections that has the decision subsection must be linked from at least one entry.
- [ ] **Step 3:** Append `## Section build` to each of the two section READMEs, as the last section after the scope notes.
- [ ] **Step 4: Verify.**
  - Re-run Step 1. Expected output: no `NO-ENTRY`, no `UNINDEXED`, then `4` and `4`.
  - `topiccheck docs/02-data/relational-fundamentals/[a-z]*.md docs/02-data/performance/[a-z]*.md`: only `CHECKED`.
  - BULLETCHECK: `269`, `MATCH`.
  - LINKCHECK: `CLEAN`.
  - The slug check below:

```bash
find docs -name README.md -not -path 'docs/superpowers/*' -exec grep -hoP '^- \[.*\]\(\K[a-z0-9-]+\.md(?=\))' {} + | sort | uniq -d | grep . || echo UNIQUE
ls docs/02-data/relational-fundamentals/[a-z]*.md docs/02-data/performance/[a-z]*.md | wc -l    # 13
```

- [ ] **Step 5: Commit** with the message `docs(02-data): decision index entries and section builds for fundamentals and performance`.

---

## Self-Review

| Requirement (spec) | Task |
|---|---|
| Section-build convention for Phases 2 and 3 | 1 (rule), 6 (applied) |
| SQL snippet rule | 1 (rule), 2–5 (applied) |
| Overlap check: 25 pairs, both sides | 1 |
| Phase 1 leftovers | 1 |
| 13 topics, verified against PostgreSQL 18 | 2–5 |
| Decision index entries | 6 |
| Two section builds | 6 |
| Mapping, link and slug integrity | 1, 6 |

Parts B–D will each get a plan in this shape. They reuse the Testing Adaptation, the Global Constraints and the Review Focus, and add only their topic batches, decision entries and section builds.
