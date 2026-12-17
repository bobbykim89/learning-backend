# Phase 2, Part B — Transactions and concurrency, ORMs and access layers: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write the next two Phase 2 sections as handbook content. Transactions and concurrency has 7 topics and ORMs and access layers has 6. Each section ends with its own section build.

**Architecture:**
- Task 1 adds the four scope notes that Part A's phase-wide overlap check missed for these sections.
- Tasks 2–5 write the 13 topics in four batches, in curriculum order.
- Task 6 adds the decision index entries and both section builds, then verifies the tree.

The section-build convention, the SQL snippet rule and the other Phase 2 scope notes landed in Part A and are not repeated here.

**Tech Stack:** Markdown only. Checks use `grep`, `awk`, `find`, `diff` and `git`. SQL is verified in a throwaway PostgreSQL 18 cluster in the session scratchpad. Application snippets are type-checked and run in the scratchpad against libraries installed there (a Python venv, an npm folder). No scripts or toolchain files are added to the repository.

**Spec:** [docs/superpowers/specs/2026-12-16-phase-2-data-design.md](../specs/2026-12-16-phase-2-data-design.md). It builds on [the decision handbook design](../specs/2026-12-16-decision-handbook-design.md), CLAUDE.md, and [the Part A plan](2026-12-16-phase-2a-fundamentals-and-performance.md).

## Testing Adaptation

Each task runs its checks first and sees them fail. It then makes the change, re-runs the checks and sees them pass, and commits. Run every command from `/mnt/projects/learn-backend`. The checks are Part A's, unchanged.

**`BULLETCHECK`:** expected output `269`, `MATCH`.

```bash
S=/tmp/bulletcheck; mkdir -p $S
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

**`topiccheck FILES…`:** expected output `CHECKED` and nothing else.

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

**`SCRATCHPG`:** the throwaway database. It runs in the session scratchpad, on a Unix socket only, with no TCP listener. Use a fresh cluster per task and stop it when the task ends.

```bash
P=/usr/lib/postgresql/18/bin; D=<scratchpad>/pg18-<task>
$P/initdb -D $D -U postgres -A trust >/dev/null
$P/pg_ctl -D $D -l $D/log -o "-k $D -c listen_addresses=''" start
psql -h $D -U postgres -c 'select version()'
# … verify …
$P/pg_ctl -D $D stop
```

**`INTERLEAVE`:** how concurrency claims are verified. Any claim that a statement waits, blocks, deadlocks, fails with a serialization error, or shows an anomaly is reproduced with two or more connections whose steps run in a fixed order. Use a scratch script (psycopg or node-postgres, installed in the scratchpad) or several `psql` processes fed step by step. The report records the exact interleaving (session, statement, in order), the isolation level, and what each session observed: rows, waits, or the SQLSTATE of the error.

## Global Constraints

- **Docs only.** No `package.json`, `pyproject.toml`, lockfile, `Makefile` or script file in the repository.
- **Frontmatter.** Every topic follows the CLAUDE.md template. Frontmatter is `phase: 02-data`, `section: <subfolder>`, `status: learning`, and `updated:` set to the date the topic is written.
- **Status.** `status: learning`, never `practiced`.
- **What would change the answer.** `### What would change the answer` is the last item in `## Tradeoffs & when it's wrong`. It has 3–6 bullets, and each bullet states a fact about the reader's system and the direction it points. Include it only when the topic bears on a decision.
- **Find the bug.** `### Find the bug` is last inside `## Smallest example`, and appears only where a realistic implementation carries a subtle fault. The snippet must not contain a comment, name or heading that points at the fault, and the prose just before it must not state the fault's mechanism. It has exactly one intended fault, also when checked against the topic's own stated rules. It is followed by one `<details><summary>Answer</summary>` block that names the fault, explains why it is wrong, and shows the fix. The fixed code must work against the rest of the snippet. A fix that claims to be faster or safer is measured or reproduced, not asserted.
- **Find-the-bug balance.** Only application-code exercises count; SQL exercises count for neither runtime. Within each batch, at least as many exercises are in TypeScript as in Python. Across Part B, at least two exercises are in Python, because Part A ended with none.
- **Snippets.** `Smallest example` uses SQL where the concept lives in the database. Application code (driver, ORM or query-builder calls) comes in both Python and TypeScript, and the two versions behave the same. SQL blocks in one topic run in order in one fresh database.
- **Verified SQL.** Run every SQL snippet, and every answer's fixed SQL substituted into the doc's own snippet, against `SCRATCHPG`. Claims marked "Checked" name PostgreSQL 18. Behaviour that differs between Postgres versions, or that was not run, goes in **Open questions / to verify**.
- **Verified concurrency.** Every wait, block, deadlock, serialization failure or anomaly the text claims is reproduced with `INTERLEAVE`. A claim that could not be reproduced is removed or moved to **Open questions / to verify**.
- **Verified libraries.** ORM, query-builder and driver snippets are type-checked (`mypy --strict`, `tsc --strict`) and run against the libraries installed in the scratchpad. The report names each library and its installed version. An API that was not checked this way goes in **Open questions / to verify**.
- **Plans and timings.** `EXPLAIN` output, timings and throughput numbers depend on data, version and settings. When a topic shows them, it states the setup and does not present them as universal.
- **Argue both sides before recommending.** `## Tradeoffs` makes the strongest case for each option before any recommendation. No tool or pattern is endorsed without its operating cost and failure modes.
- **Version-specific claims.** Library APIs, Postgres defaults and settings, and features that arrived in a given version go in **Open questions / to verify** unless they were checked this session.
- **Tool-heavy rule.** `orm-landscape` is tool-heavy (the ORMs category in CLAUDE.md). It is written as how to choose an ORM or query builder: the properties that actually differ, the questions about the system that decide between them, and SQLAlchemy, Prisma, Drizzle, Kysely and TypeORM as current examples of points in that space.
- **Cross-link, don't duplicate.** A concept owned by another topic gets a link and at most one sentence. Ownership follows the bullets, the scope notes, and the batch notes below.
- **Sources.** Prefer primary sources: the PostgreSQL docs (the MVCC, explicit locking and routine vacuuming chapters), Berenson et al. 1995 "A Critique of ANSI SQL Isolation Levels", Ports and Grittner 2012 on SSI in PostgreSQL, Fowler's *Patterns of Enterprise Application Architecture*, and each library's official docs. Use blog posts only when no primary source covers the point.
- **Length.** Roughly 180–300 lines per topic, with a hard ceiling of 370 lines. Prose is plain and specific. Open questions holds no padding, and "checked" notes take one line per item.
- **README order.** A folder README goes: topic list, then `>` scope notes, then the build last. Cross-phase scope-note links read `Phase N — <bullet or short form>`; same-phase links drop the prefix.
- **No new list items.** No new `- ` items in the root README, and no new `- [` items in any folder README.

## Review Focus

1. **Standard isolation levels confused with Postgres's.** The SQL standard defines levels by the anomalies they forbid; Postgres implements them differently (what `READ UNCOMMITTED` does, what `REPEATABLE READ` allows and forbids, what `SERIALIZABLE` costs and how it fails). Every claim about what a level permits says which one it describes, and every Postgres claim is reproduced with `INTERLEAVE`.
2. **Unreproduced concurrency claims.** Part A's one Critical finding was a false claim that a read waits on a lock. Reviewers check that every "waits", "blocks", "deadlocks" or "fails" in these topics has an interleaving in the report.
3. **ORM API drift.** Loader options, relation-loading modes, raw-query helpers and transaction APIs differ between versions of SQLAlchemy, Prisma, Drizzle, Kysely and TypeORM. Each such claim is either checked against an installed version named in the report or listed in Open questions.
4. **Find-the-bug quality.** Exactly one fault, no giveaway, a fix that works in the doc's own snippet and does not make something else worse. A careful reader should be able to find the fault without the answer.
5. **Duplication across adjacent topics.** The likely places are:
   - `acid` against Part A's `what-a-database-does`
   - `mvcc-and-vacuum` against `long-transactions`
   - `locking-and-deadlocks` against `optimistic-vs-pessimistic-locking`
   - `what-an-orm-does` against `n-plus-one` (lazy loading)
   - `orm-landscape` against `raw-sql-safely` and `repository-pattern`
   - `result-mapping-and-overfetching` against Phase 1 `dtos-vs-domain-models`

   Each concept has one owner. Factor-only decision bullets are flagged as in earlier phases.

---

### Task 1: Scope notes for Part B's remaining overlaps

**Files:** `docs/02-data/transactions-and-concurrency/README.md`, `docs/02-data/orms-and-access-layers/README.md`, `docs/02-data/schema-evolution/README.md`, `docs/06-async-and-distributed/README.md`, `docs/07-reliability-and-operations/README.md`, `docs/09-testing-and-quality/README.md`.

**Overlap boundaries.** Each pair gets a `>` scope note on both sides, in the CLAUDE.md format: name the local slug in backticks and link the other topic.

| Part B topic (section) | Partner | Boundary |
|---|---|---|
| `transaction-scope` (transactions-and-concurrency) | Phase 6 `transactional-outbox` (06-async-and-distributed) | Phase 2: keeping network calls out of the transaction, and where it begins and commits. Phase 6: the outbox pattern for publishing reliably from that transaction |
| `long-transactions` (transactions-and-concurrency) | Phase 7 `timeouts-and-deadlines` (07-reliability-and-operations) | Phase 2: database-side timeouts and why a long transaction hurts the database. Phase 7: request deadlines and propagating budgets across calls |
| `repository-pattern` (orms-and-access-layers) | Phase 9 `test-doubles` (09-testing-and-quality) | Phase 2: whether a repository earns its cost, with testability as one argument. Phase 9: fakes, stubs and mocks, and how to write them |
| `orm-landscape` (orms-and-access-layers) | same phase: `migration-tooling` (schema-evolution) | ORM landscape: choosing the ORM or query builder. Migration tooling: choosing the migration tool, which is often tied to that choice |

- [ ] **Step 1: Run the checks and see them fail**

```bash
p(){ grep -q "^>.*$2" docs/$1/README.md || echo "MISSING $1 -> $2"; }
p 02-data/transactions-and-concurrency transactional-outbox; p 06-async-and-distributed transaction-scope
p 02-data/transactions-and-concurrency timeouts-and-deadlines; p 07-reliability-and-operations long-transactions
p 02-data/orms-and-access-layers test-doubles; p 09-testing-and-quality repository-pattern
p 02-data/orms-and-access-layers migration-tooling; p 02-data/schema-evolution orm-landscape
echo DONE
```

Expected output: 8 `MISSING` lines, then `DONE`.

- [ ] **Step 2: Add the eight scope notes.** In each README, the note goes after the existing scope notes and above any `## Chapter build` or `## Section build`.
- [ ] **Step 3: Verify.** Re-run Step 1: only `DONE`. BULLETCHECK: `269`, `MATCH`. LINKCHECK: `CLEAN`.
- [ ] **Step 4: Commit** with the message `docs(02-data): scope notes for transactions and ORM topics`.

---

### Tasks 2–5: Topic batches

Each batch task has the same steps. The topics and the notes specific to each batch follow the steps.

- [ ] **Step 1:** Run `topiccheck <batch files>`. Expected output: one `MISSING` per file, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read the topics in the same section that are already written, the scope notes in this section's README, and any Part A topic the batch notes name. That keeps each concept with a single owner and makes links go both ways.
- [ ] **Step 3:** Verify all SQL, and every answer's fixed SQL, against `SCRATCHPG`. Reproduce every concurrency claim with `INTERLEAVE`. Type-check and run every application snippet against libraries installed in the scratchpad. Record exactly what you ran, and the library versions, in the report.
- [ ] **Step 4:** Run `topiccheck <batch files>`. Expected output: only `CHECKED`. Then run LINKCHECK. Expected output: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list every Postgres version-specific claim, every concurrency claim, and every library API the topics use. For each one, say whether it was checked (and how) or listed in Open questions. List the batch's Find-the-bug exercises by runtime.
- [ ] **Step 6: Commit** with the message `docs(02-data): add <short list of topics>`.

**Task 2: What a transaction guarantees.** `transactions-and-concurrency/`: `acid`, `isolation-levels`, `mvcc-and-vacuum`.
- `acid` owns what each letter buys, shown concretely: the failure you get without it. Part A's `what-a-database-does` already lists what a DBMS guarantees; read it and do not restate it. Consistency in ACID is the database enforcing declared constraints; link `keys-and-constraints`. Isolation gets one paragraph and a link to `isolation-levels`. Durability's mechanism (WAL, fsync) is at most one sentence linking Phase 11 `database-internals`; the trade of weakening durability for speed belongs here.
- `isolation-levels` owns the anomalies (dirty read, non-repeatable read, phantom, lost update, write skew), the standard levels, Postgres's actual behaviour at each, and what a serialization failure means for the application: the whole transaction is retried, and something must own that retry. Retry policy in general is Phase 6 `retries-and-backoff`. What readers see across replicas is Phase 6 `consistency-models`.
- `mvcc-and-vacuum` owns row versions, snapshots, dead tuples, `VACUUM` and autovacuum, bloat, the visibility map (Part A's `composite-and-partial-indexes` links here for index-only scans), HOT updates, and transaction ID wraparound at the level an application developer needs. It explains the xmin horizon; what holds the horizon back in practice is `long-transactions`, linked. Storage and WAL internals are Phase 11 `database-internals`.

**Task 3: Controlling concurrent writes.** `transactions-and-concurrency/`: `locking-and-deadlocks`, `optimistic-vs-pessimistic-locking`, `transaction-scope`, `long-transactions`.
- `locking-and-deadlocks` owns the row-lock modes, table-lock modes in brief, which statements take which locks and what they conflict with, lock ordering, deadlock detection, `NOWAIT` and `SKIP LOCKED`, and diagnosing a wait (`pg_locks`, `pg_blocking_pids`). Which DDL takes heavy locks is `dangerous-migrations`; link it. Queues built on `SKIP LOCKED` are Phase 6; one sentence. Advisory locks get one sentence and a link to Phase 6 `distributed-locks`.
- `optimistic-vs-pessimistic-locking` owns choosing the strategy: version columns and compare-and-set, detecting zero rows updated, retrying, and how contention decides it. It links `locking-and-deadlocks` for the lock mechanics, Part A's `upserts-and-bulk-operations` for insert conflicts, and Phase 4 `http-caching` for carrying the version over HTTP as an `ETag`.
- `transaction-scope` owns where the transaction begins and commits relative to the service layer: per use case vs per request, passing the transaction to repositories, savepoints for nesting, and keeping network calls out. Application code in both runtimes. Which layer owns the use case is Phase 1 `layered-architecture`; the outbox is Phase 6 `transactional-outbox`.
- `long-transactions` owns the operational hazard: locks held, cleanup held back, idle-in-transaction sessions, the database-side timeouts that bound them, and finding them in `pg_stat_activity`. It links `mvcc-and-vacuum` for the mechanism and does not re-explain it. Request deadlines across services are Phase 7 `timeouts-and-deadlines`.

**Task 4: What the ORM does for you.** `orms-and-access-layers/`: `what-an-orm-does`, `n-plus-one`, `orm-landscape`.
- `what-an-orm-does` owns identity map, unit of work, change tracking and lazy loading as concepts, with Fowler's definitions, and where each helps and surprises. It names lazy loading as the source of N+1 and links `n-plus-one` for detection and fixes. Which tools implement which concepts belongs in `orm-landscape`; here, one example per runtime is enough.
- `n-plus-one` owns detecting N+1 (query logs, counting queries in a test, `pg_stat_statements` call counts) and the eager-loading strategies: a join, a second batched query with `IN` or `ANY`, and a subquery or lateral load. It states the cost of each, including the row multiplication of joining two collections. DataLoader gets one sentence and a link to Phase 5 `graphql-basics`. Nesting the data instead is `jsonb-vs-normalized-columns`. This topic is the core of the owner's motivating case; its decision subsection should help with a GraphQL content API.
- `orm-landscape` is tool-heavy (see Global Constraints). The properties to compare include: where the schema is defined, whether there is an identity map and unit of work, how typed the queries are, how relations load, the raw-SQL escape hatch, migration tooling (link `migration-tooling`), and runtime constraints. Every version-specific claim goes in Open questions unless checked.

**Task 5: Living with the access layer.** `orms-and-access-layers/`: `repository-pattern`, `raw-sql-safely`, `result-mapping-and-overfetching`.
- `repository-pattern` owns whether a repository earns its cost over the ORM: the case for it (a seam for tests, a query vocabulary, hiding the ORM) and against it (a generic repository that re-wraps the ORM, per-table repositories that force N+1, transaction handling pushed into the wrong place). Layers and dependency direction are Phase 1 `layered-architecture` and `ports-and-adapters`. How to write fakes is Phase 9 `test-doubles`.
- `raw-sql-safely` owns building SQL in code safely: placeholders, what cannot be a parameter (identifiers, sort direction, `LIMIT` in some drivers, list membership) and how to handle each (allowlists, `= ANY($1)`), tagged-template helpers and their unsafe twins, and typed query builders. The injection attack class is Phase 3 `injection`.
- `result-mapping-and-overfetching` owns selecting only the columns a caller needs, mapping rows into result shapes efficiently, and the costs of over-fetching: wide rows, large `text` or JSONB columns, and loading whole entities to read one field. GraphQL field selection is one sentence linking Phase 5 `graphql-basics`. Why the three shapes stay separate is Phase 1 `dtos-vs-domain-models`.

---

### Task 6: Decision index, section builds, verification

**Files:** `docs/decisions.md`, `docs/02-data/transactions-and-concurrency/README.md`, `docs/02-data/orms-and-access-layers/README.md`.

**Required decision entries.** Each entry is one line. The question text below is verbatim, and each entry links at least the listed topics. Follow the CLAUDE.md index rules: reuse an existing heading, and extend an existing entry rather than adding a second phrasing of the same question.

Under `## Concurrency and runtimes`:
- `**Does this operation need a transaction, and where does it begin and commit?**`: `transaction-scope`, `acid`, Phase 1 `layered-architecture`
- `**Which isolation level does this transaction need, and who retries when it fails?**`: `isolation-levels`, `acid`, Phase 6 `retries-and-backoff`
- `**Version column or SELECT FOR UPDATE for this concurrent update?**`: `optimistic-vs-pessimistic-locking`, `locking-and-deadlocks`, Phase 4 `http-caching`
- `**Can this transaction wait on a network call or a user?**`: `long-transactions`, `transaction-scope`, Phase 6 `transactional-outbox`
- `**Is autovacuum keeping up with this table, or does it need its own settings?**`: `mvcc-and-vacuum`, `long-transactions`

Under `## Data stores and modeling`:
- `**ORM, query builder, or raw SQL?**`: `orm-landscape`, `what-an-orm-does`, `raw-sql-safely`
- `**Lazy loading, a join, or a second batched query for related rows?**`: `n-plus-one`, `what-an-orm-does`, Phase 5 `graphql-basics`
- `**Load whole entities, or select only the columns this caller needs?**`: `result-mapping-and-overfetching`, Phase 1 `dtos-vs-domain-models`, Phase 5 `filtering-and-field-selection`

The existing entries "Repository, or call the ORM straight from the service?" and "Read-then-write, upsert, or insert and catch the conflict?" already link `repository-pattern` and `optimistic-vs-pessimistic-locking`. Extend them only if a topic's decision subsection argues something they don't yet link.

**Section builds.** Use the CLAUDE.md format: four bold-labelled paragraphs, with `**Result:** _Not built yet._`. The Build text must not give away what the build is meant to teach. State the constraints and checkable outcomes, and let the reader find the surprises. Size each build to an evening or a weekend. Exercises lists only the topics the build actually exercises.

- **Transactions and concurrency.** A small ticketing service: events with a fixed number of seats, and concurrent requests to book them. It also enforces one rule that spans rows, such as "every shift keeps at least one person on call". Correctness under concurrency is shown by a load script, not argued.

  **Done when:**
  - A script with at least 50 concurrent clients oversells the naive version, and the oversold count is recorded.
  - The same script oversells nothing against two fixed versions, one with a version column and one with a row lock. Throughput and the number of conflicts or retries are recorded for both.
  - Two concurrent transactions break the cross-row rule at the default isolation level. The rule is then protected, and the note records which fix was chosen and the error the losing transaction saw.
  - A deadlock is caused on purpose, its server log entry is recorded, and it is then removed without changing the isolation level.
  - A session left idle in a transaction is shown holding back cleanup of a busy table, with dead-row counts recorded before and after it ends.
- **ORMs and access layers.** Serve a paginated content listing (articles with their author, tags and latest revision) through an ORM in one runtime. Reuse the schema from the Relational fundamentals build if it exists.

  **Done when:**
  - Queries per request are counted automatically, by a test or a logging hook, and recorded at page sizes 10 and 100, before and after the fix. After the fix, the count does not grow with page size.
  - One endpoint is rewritten with a typed query builder or raw SQL. A test sends hostile input into every parameter, including the sort column, and the statements the database actually received are recorded.
  - Rows and columns fetched per request, or bytes, are recorded before and after narrowing the select.
  - A short note says whether a repository layer earned its place in this build, with the evidence.

- [ ] **Step 1: Run the checks and see them fail**

```bash
for q in 'Which isolation level does this transaction need' 'ORM, query builder, or raw SQL' 'Lazy loading, a join, or a second batched query'; do grep -qF "$q" docs/decisions.md || echo "NO-ENTRY: $q"; done
for t in docs/02-data/transactions-and-concurrency/[a-z]*.md docs/02-data/orms-and-access-layers/[a-z]*.md; do grep -q "### What would change the answer" "$t" && { grep -q "$(basename $t)" docs/decisions.md || echo "UNINDEXED $(basename $t)"; }; done
grep '^- ' docs/decisions.md | grep -v '^- \*\*[^*]*?\*\* — \[' && echo BAD-ENTRY-FORMAT
for s in transactions-and-concurrency orms-and-access-layers; do awk '/^## Section build/{c=1} c' docs/02-data/$s/README.md | grep -c '^\*\*\(Build\|Exercises\|Done when\|Result\):\*\*'; done
```

Expected output:
- 3 `NO-ENTRY` lines.
- Some `UNINDEXED` lines: topics that are already linked from the index do not appear.
- No `BAD-ENTRY-FORMAT`.
- `0` and `0`.

- [ ] **Step 2:** Add the 8 entries. Every topic in the two sections that has the decision subsection must be linked from at least one entry.
- [ ] **Step 3:** Append `## Section build` to each of the two section READMEs, as the last section after the scope notes.
- [ ] **Step 4: Verify.**
  - Re-run Step 1. Expected output: no `NO-ENTRY`, no `UNINDEXED`, then `4` and `4`.
  - `topiccheck docs/02-data/transactions-and-concurrency/[a-z]*.md docs/02-data/orms-and-access-layers/[a-z]*.md`: only `CHECKED`.
  - BULLETCHECK: `269`, `MATCH`.
  - LINKCHECK: `CLEAN`.
  - The slug check below:

```bash
find docs -name README.md -not -path 'docs/superpowers/*' -exec grep -hoP '^- \[.*\]\(\K[a-z0-9-]+\.md(?=\))' {} + | sort | uniq -d | grep . || echo UNIQUE
ls docs/02-data/transactions-and-concurrency/[a-z]*.md docs/02-data/orms-and-access-layers/[a-z]*.md | wc -l    # 13
```

- [ ] **Step 5: Commit** with the message `docs(02-data): decision index entries and section builds for transactions and ORMs`.

---

## Self-Review

| Requirement (spec) | Task |
|---|---|
| Overlap check, both sides (the four pairs Part A missed) | 1 |
| 13 topics, SQL verified against PostgreSQL 18 | 2–5 |
| Concurrency claims reproduced | 2–3 (`INTERLEAVE`) |
| Application code in both runtimes, checked against installed libraries | 3–5 |
| Tool-heavy rule for `orm-landscape` | 4 |
| Decision index entries | 6 |
| Two section builds | 6 |
| Mapping, link and slug integrity | 1, 6 |

The decision check found no decision without a topic: every question above maps onto an existing Part B bullet, so no topic is added.
