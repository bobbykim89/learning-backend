# Phase 2, Part C — Schema evolution and Modeling patterns: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write the next two Phase 2 sections as handbook content. Schema evolution has 5 topics and Modeling patterns has 6. Each section ends with its own section build.

**Architecture:**
- Task 1 adds the four pairs of scope notes that the earlier overlap checks missed for these sections.
- Tasks 2–5 write the 11 topics in four batches, in curriculum order.
- Task 6 adds the decision index entries and both section builds, then verifies the tree.

**Tech Stack:** Markdown only. Checks use `grep`, `awk`, `find`, `diff` and `git`. SQL is verified in a throwaway PostgreSQL 18 cluster in the session scratchpad. Application snippets and migration tools are type-checked and run in the scratchpad against libraries installed there (a Python venv, an npm folder). No scripts or toolchain files are added to the repository.

**Spec:** [docs/superpowers/specs/2026-12-16-phase-2-data-design.md](../specs/2026-12-16-phase-2-data-design.md). It builds on [the decision handbook design](../specs/2026-12-16-decision-handbook-design.md), CLAUDE.md, and the [Part A](2026-12-16-phase-2a-fundamentals-and-performance.md) and [Part B](2026-12-17-phase-2b-transactions-and-orms.md) plans.

## Testing Adaptation

Each task runs its checks first and sees them fail. It then makes the change, re-runs the checks and sees them pass, and commits. Run every command from `/mnt/projects/learn-backend`. The checks are Part B's, unchanged, plus `UNDERLOAD` below.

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

**`UNDERLOAD`:** how claims about a change on a live table are verified. A claim that a DDL statement or migration blocks reads or writes, waits, queues other sessions behind it, rewrites the table, or runs without blocking is reproduced while a second session (or a small load script) reads and writes the same table. The report records the statements, the lock each one took (from `pg_locks`), what the other sessions observed and for how long, and the row count of the table.

## Global Constraints

- **Docs only.** No `package.json`, `pyproject.toml`, lockfile, `Makefile` or script file in the repository.
- **Frontmatter.** Every topic follows the CLAUDE.md template. Frontmatter is `phase: 02-data`, `section: <subfolder>`, `status: learning`, and `updated:` set to the date the topic is written.
- **Status.** `status: learning`, never `practiced`.
- **What would change the answer.** `### What would change the answer` is the last item in `## Tradeoffs & when it's wrong`. It has 3–6 bullets, and each bullet states a fact about the reader's system and the direction it points. A bullet that points the same way whichever way the fact goes is not allowed. Include the subsection only when the topic bears on a decision.
- **Find the bug.** `### Find the bug` is last inside `## Smallest example`, and appears only where a realistic implementation carries a subtle fault. The snippet must not contain a comment, name or heading that points at the fault, and the prose just before it must not state the fault's mechanism. It has exactly one intended fault, also when checked against the topic's own stated rules. It is followed by one `<details><summary>Answer</summary>` block that names the fault, explains why it is wrong, and shows the fix. The fixed code must work against the rest of the snippet. A fix, or an alternative fix, that claims to be faster or safer is measured or reproduced, not asserted.
- **Find-the-bug balance.** Only application-code exercises count; SQL exercises count for neither runtime. Within each batch, at least as many exercises are in TypeScript as in Python. Across Part C, at least two exercises are in Python.
- **Snippets.** `Smallest example` uses SQL where the concept lives in the database. Application code (driver, ORM, query-builder or migration-tool code) comes in both Python and TypeScript, and the two versions do the same thing, including any test and its assertion. SQL blocks in one topic run in order in one fresh database; multi-session blocks run in doc order through a multi-connection harness.
- **Verified SQL.** Run every SQL snippet, and every answer's fixed SQL substituted into the doc's own snippet, against `SCRATCHPG`. Claims marked "Checked" name PostgreSQL 18. Behaviour that differs between Postgres versions, or that was not run, goes in **Open questions / to verify**.
- **Verified concurrency and live-table claims.** Every wait, block, deadlock, serialization failure or anomaly is reproduced with `INTERLEAVE`. Every claim about what a migration does to a live table is reproduced with `UNDERLOAD`. A claim that could not be reproduced is removed or moved to **Open questions / to verify**.
- **Verified libraries and tools.** ORM, driver and migration-tool snippets are type-checked (`mypy --strict`, `tsc --strict`) and run against the versions installed in the scratchpad; for a migration tool, the report shows the migration it actually generated. The report names each library and its installed version. An API or behaviour not checked this way, including one named only in prose, goes in **Open questions / to verify**.
- **Observed numbers.** Every count, size, timing or lock duration matches an observed run, the code shown is the code that produced it, and the topic states the setup (row counts, version, settings changed). Nothing is presented as universal.
- **One meaning per term.** Before writing, read the definitions in neighbouring topics (Parts A and B included) and use the same ones. Where a term has two senses in the book, name both and link the owner.
- **Argue both sides before recommending.** `## Tradeoffs` makes the strongest case for each option before any recommendation. No tool or pattern is endorsed without its operating cost and failure modes.
- **Version-specific claims.** Library APIs, tool output, Postgres defaults and settings, and features that arrived in a given version go in **Open questions / to verify** unless they were checked this session.
- **Tool-heavy rule.** `migration-tooling` is tool-heavy (the migration tools category in CLAUDE.md). It is written as how to choose a migration tool: the properties that actually differ, the questions about the system that decide between them, and Alembic, Prisma Migrate and Drizzle Kit as current examples of points in that space.
- **Cross-link, don't duplicate.** A concept owned by another topic gets a link and at most one sentence. Ownership follows the bullets, the scope notes, and the batch notes below.
- **Sources.** Prefer primary sources: the PostgreSQL docs (`ALTER TABLE`, explicit locking, row security policies, `WITH RECURSIVE`, temporal constraints, JSON types), Snodgrass's *Developing Time-Oriented Database Applications in SQL*, Celko's *Trees and Hierarchies in SQL*, the IETF idempotency-key draft, and each tool's official docs. Use blog posts only when no primary source covers the point.
- **Length.** Roughly 180–300 lines per topic, with a hard ceiling of 370 lines. Aim for about 300, so review fixes have room. Prose is plain and specific. Open questions holds no padding, and "checked" notes take one line per item.
- **README order.** A folder README goes: topic list, then `>` scope notes, then the build last. Cross-phase scope-note links read `Phase N — <bullet or short form>`; same-phase links drop the prefix.
- **No new list items.** No new `- ` items in the root README, and no new `- [` items in any folder README.

## Review Focus

1. **Lock claims about DDL.** Which statement takes which lock, what it blocks, for how long, and the queue that forms behind a waiting `ACCESS EXCLUSIVE` request are the claims most likely to be repeated from memory and wrong. So are version-dependent behaviours: when adding a column rewrites the table, when `SET NOT NULL` can skip its scan, what `NOT VALID` and `CONCURRENTLY` allow. Each is reproduced with `UNDERLOAD` on PostgreSQL 18 or listed in Open questions.
2. **Security claims in multi-tenancy.** Who bypasses row-level security (superusers, table owners without `FORCE`, `BYPASSRLS` roles), how views and functions interact with it, and how tenant settings leak across pooled connections. A wrong claim here leaks one tenant's data to another. Each is reproduced or flagged.
3. **Concurrency in idempotency keys and soft deletes.** Two requests with the same key at the same moment, a request retried while the first is still running, and uniqueness among live rows when deleted rows remain. Each claim is reproduced with `INTERLEAVE`.
4. **Migration-tool and library drift.** What Alembic, Prisma Migrate and Drizzle Kit actually generate (renames versus drop-and-add, data migrations, down migrations) changes between versions. Each claim is shown from a generated migration in the report, or listed in Open questions.
5. **Duplication and contradiction across topics.** The likely places are:
   - `dangerous-migrations` against `zero-downtime-migrations` and `backfill-strategies`, and against Part B's `locking-and-deadlocks` and `long-transactions`
   - `migrations-in-cicd` against Phase 8 `cicd-pipelines` and `deployment-strategies`
   - `soft-deletes` against `audit-trails-and-temporal-data`, and against Part A's `keys-and-constraints`
   - `audit-trails-and-temporal-data` against Phase 3 `audit-logging` and Phase 6 `event-sourcing`
   - `idempotency-keys` against Part A's `upserts-and-bulk-operations` and Phase 5 `api-idempotency`
   - `jsonb-vs-normalized-columns` against Part A's `data-types` and `relational-modeling`, and Part B's `n-plus-one`
   - `multi-tenancy` against Phase 3 `enforcement-points`

   Each concept has one owner, and a term means the same thing everywhere.

---

### Task 1: Scope notes for Part C's remaining overlaps

**Files:** `docs/02-data/schema-evolution/README.md`, `docs/02-data/modeling-patterns/README.md`, `docs/02-data/transactions-and-concurrency/README.md`, `docs/03-security/authorization/README.md`, `docs/09-testing-and-quality/README.md`.

**Overlap boundaries.** Each pair gets a `>` scope note on both sides, in the CLAUDE.md format: name the local slug in backticks and link the other topic.

| Part C topic (section) | Partner | Boundary |
|---|---|---|
| `dangerous-migrations` (schema-evolution) | same phase: `locking-and-deadlocks` (transactions-and-concurrency) | Dangerous migrations: which DDL takes which lock, and the safer forms of each change. Locking: lock modes, waits and lock ordering in general |
| `backfill-strategies` (schema-evolution) | same phase: `long-transactions` (transactions-and-concurrency) | Backfill strategies: batching, resuming and throttling a large data change. Long transactions: why one long transaction hurts the database |
| `multi-tenancy` (modeling-patterns) | Phase 3 `enforcement-points` (03-security/authorization) | Phase 2: where tenant data lives, and row-level security as the mechanism that scopes rows. Phase 3: choosing where authorization is enforced (middleware, service layer or database) |
| `migration-tooling` (schema-evolution) | Phase 9 `database-testing` (09-testing-and-quality) | Phase 2: choosing and using the migration tool. Phase 9: running migrations as part of a test suite |

- [ ] **Step 1: Run the checks and see them fail**

```bash
p(){ grep -q "^>.*$2" docs/$1/README.md || echo "MISSING $1 -> $2"; }
p 02-data/schema-evolution 'dangerous-migrations.md`.*locking'; p 02-data/transactions-and-concurrency '`locking-and-deadlocks.md`.*dangerous'
p 02-data/schema-evolution 'backfill-strategies.md`.*long-transactions'; p 02-data/transactions-and-concurrency '`long-transactions.md`.*backfill'
p 02-data/modeling-patterns enforcement-points; p 03-security/authorization multi-tenancy
p 02-data/schema-evolution database-testing; p 09-testing-and-quality migration-tooling
echo DONE
```

Expected output: 8 `MISSING` lines, then `DONE`. A note's first line must name both slugs so these patterns match.

- [ ] **Step 2: Add the eight scope notes.** In each README, the note goes after the existing scope notes and above any `## Chapter build` or `## Section build`.
- [ ] **Step 3: Verify.** Re-run Step 1: only `DONE`. BULLETCHECK: `269`, `MATCH`. LINKCHECK: `CLEAN`.
- [ ] **Step 4: Commit** with the message `docs(02-data): scope notes for schema evolution and modeling topics`.

---

### Tasks 2–5: Topic batches

Each batch task has the same steps. The topics and the notes specific to each batch follow the steps.

- [ ] **Step 1:** Run `topiccheck <batch files>`. Expected output: one `MISSING` per file, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read the topics in the same section that are already written, the scope notes in this section's README, and every topic the batch notes name. That keeps each concept with a single owner, keeps terms consistent, and makes links go both ways.
- [ ] **Step 3:** Verify all SQL, and every answer's fixed SQL, against `SCRATCHPG`. Reproduce every concurrency claim with `INTERLEAVE` and every live-table claim with `UNDERLOAD`. Type-check and run every application snippet, and run every migration tool shown, against versions installed in the scratchpad. Record exactly what you ran, and the versions, in the report.
- [ ] **Step 4:** Run `topiccheck <batch files>`. Expected output: only `CHECKED`. Then run LINKCHECK. Expected output: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list every Postgres version-specific claim, every lock or live-table claim, every concurrency claim, every security claim, and every library or tool behaviour the topics use. For each one, say whether it was checked (and how) or listed in Open questions. List the batch's Find-the-bug exercises by runtime.
- [ ] **Step 6: Commit** with the message `docs(02-data): add <short list of topics>`.

**Task 2: Changing a schema safely.** `schema-evolution/`: `migration-tooling`, `zero-downtime-migrations`, `dangerous-migrations`.
- `migration-tooling` is tool-heavy (see Global Constraints). The properties to compare include: where the source of truth lives (models, a schema file, or hand-written SQL), whether migrations are generated or written, how renames are detected, whether data migrations and down migrations are supported, how the tool records what has run, and how it fits the ORM (link Part B `orm-landscape`). Running migrations in a test suite is Phase 9 `database-testing`.
- `zero-downtime-migrations` owns expand → migrate → contract: why old and new code must both work against the schema during a deploy, and the sequence for renames, type changes and column splits. It links `dangerous-migrations` for each step's lock behaviour, `backfill-strategies` for the migrate step, and Phase 8 `deployment-strategies` for how the code rolls out.
- `dangerous-migrations` owns which DDL takes which lock and for how long; the lock queue behind a waiting `ACCESS EXCLUSIVE`; `lock_timeout` with retry; and the safer forms (`CONCURRENTLY`, `NOT VALID` then `VALIDATE`, adding `NOT NULL` without a long scan, type changes that do or do not rewrite). Lock modes in general are Part B `locking-and-deadlocks`; link it.

**Task 3: Moving data and shipping the change.** `schema-evolution/`: `backfill-strategies`, `migrations-in-cicd`.
- `backfill-strategies` owns updating many rows on a live table: batching by key range, resumability (recording progress, making each batch idempotent), throttling against replication lag and vacuum, and rows written by the running application during the backfill. Why one long transaction hurts is Part B `long-transactions`; dead rows and vacuum are Part B `mvcc-and-vacuum`. Link both.
- `migrations-in-cicd` owns ordering migrations against deploys (before, after, or a separate step), what rollback means for a schema (forward fixes versus down migrations), concurrent deploys running the same migration, and gating a deploy on a migration. The pipeline itself is Phase 8 `cicd-pipelines`; how code rolls out is Phase 8 `deployment-strategies`.

**Task 4: What a row means over time and per tenant.** `modeling-patterns/`: `soft-deletes`, `audit-trails-and-temporal-data`, `multi-tenancy`.
- `soft-deletes` owns the case for and against a deleted flag or timestamp: uniqueness among live rows (link Part A `keys-and-constraints` for partial unique indexes), foreign keys to deleted rows, every query needing the filter (link Part B `repository-pattern`, whose exercise already covers a bypassed filter, and do not repeat it), archive tables as the alternative, and restore. When the law requires the data gone is Phase 3 `compliance-basics`.
- `audit-trails-and-temporal-data` owns history tables (trigger-written or application-written), valid time versus transaction time, bitemporal data, and querying "as of" a time. It checks what PostgreSQL 18 supports natively for temporal keys before claiming it. Security audit logs are Phase 3 `audit-logging`; the event log as source of truth is Phase 6 `event-sourcing`.
- `multi-tenancy` owns shared schema versus schema-per-tenant versus database-per-tenant, and row-level security: policies, who bypasses them, `FORCE ROW LEVEL SECURITY`, setting the tenant per transaction, and what pooling does to that setting (link Part A `connection-pooling`). Where authorization is enforced in general is Phase 3 `enforcement-points`; noisy neighbours are Phase 10 `tenant-isolation-and-fairness`.

**Task 5: Shapes the relational model handles awkwardly.** `modeling-patterns/`: `idempotency-keys`, `hierarchies-and-recursive-queries`, `jsonb-vs-normalized-columns`.
- `idempotency-keys` owns the storage-side design: the key table, recording the request fingerprint and the stored response, a key reused with a different body, a retry arriving while the first request is still running, expiry, and what "exactly once" can and cannot mean. It builds on `ON CONFLICT` from Part A `upserts-and-bulk-operations` without re-explaining it. The HTTP contract is Phase 5 `api-idempotency`; message deduplication is Phase 6 `idempotent-consumers`.
- `hierarchies-and-recursive-queries` owns adjacency lists with `WITH RECURSIVE` (including cycles and depth limits), materialized paths (with `ltree` as one option), nested sets, and closure tables: what each costs to read, move and insert. Part A `sql-beyond-crud` links here for recursion. When a graph database fits better is `datastore-families`.
- `jsonb-vs-normalized-columns` owns when to store a document in a row instead of normalized tables, and what it costs: whole-value rewrites on update, large values stored out of line, no per-field planner statistics, constraints that cannot be expressed. What JSONB is as a type is Part A `data-types`; normalization in general is Part A `relational-modeling`; N+1 and its fixes are Part B `n-plus-one`. This topic is the core of the owner's motivating case: its decision subsection must help with a GraphQL content API choosing between nested JSONB documents and normalized tables read with batched queries.

---

### Task 6: Decision index, section builds, verification

**Files:** `docs/decisions.md`, `docs/02-data/schema-evolution/README.md`, `docs/02-data/modeling-patterns/README.md`.

**Required decision entries.** Each entry is one line. The question text below is verbatim, and each entry links at least the listed topics. Follow the CLAUDE.md index rules: reuse an existing heading, and extend an existing entry rather than adding a second phrasing of the same question. All of these go under `## Data stores and modeling`.

- `**Which migration tool, and should it follow the ORM?**`: `migration-tooling`, `orm-landscape`
- `**Can this schema change ship in one deploy, or does it need expand, migrate, contract?**`: `zero-downtime-migrations`, `dangerous-migrations`, Phase 8 `deployment-strategies`
- `**Is this migration safe to run on a live table?**`: `dangerous-migrations`, `locking-and-deadlocks`, `long-transactions`
- `**Backfill in one statement, or in batches?**`: `backfill-strategies`, `long-transactions`, `mvcc-and-vacuum`
- `**Run migrations before the deploy, after it, or as their own step, and how do we roll back?**`: `migrations-in-cicd`, `zero-downtime-migrations`, Phase 8 `cicd-pipelines`
- `**Soft delete, hard delete, or move to an archive table?**`: `soft-deletes`, `audit-trails-and-temporal-data`, Phase 3 `compliance-basics`
- `**History table, temporal columns, or an event log?**`: `audit-trails-and-temporal-data`, Phase 6 `event-sourcing`, Phase 3 `audit-logging`
- `**Shared schema, schema per tenant, or database per tenant?**`: `multi-tenancy`, Phase 3 `enforcement-points`, Phase 10 `tenant-isolation-and-fairness`
- `**Store an idempotency key, or make the operation naturally idempotent?**`: `idempotency-keys`, `upserts-and-bulk-operations`, Phase 5 `api-idempotency`
- `**Adjacency list, materialized path, nested sets, or closure table for this tree?**`: `hierarchies-and-recursive-queries`, `datastore-families`
- `**Which fields get their own columns, and which go in a JSONB document?**`: `jsonb-vs-normalized-columns`, `data-types`, `index-types`

The existing entries "N+1 queries, or one big JSONB document?" and "Normalize this, or denormalize it on purpose?" already link `jsonb-vs-normalized-columns`. Extend them only if the topic's decision subsection argues something they don't yet link.

**Section builds.** Use the CLAUDE.md format: four bold-labelled paragraphs, with `**Result:** _Not built yet._`. The Build text must not give away what the build is meant to teach. State the constraints and checkable outcomes, and let the reader find the surprises. Size each build to an evening or a weekend. Exercises lists only topics that at least one Done-when item exercises.

- **Schema evolution.** Take a table of at least 2,000,000 rows that a load script reads and writes continuously, recording every error and the slowest request each second. Reuse the content schema from earlier builds if it exists. Ship three changes with the load running: a new required column with a value computed for existing rows, a rename of a column the running application uses, and a new constraint on existing data. Run the migrations from a CI job or a script that stands in for one.

  **Done when:**
  - The load script records zero failed requests through all three changes, and the slowest request during each change is recorded.
  - One of the changes is first run the obvious way against a copy under the same load, and how long requests were blocked is recorded.
  - The backfill is killed partway, restarted, and finishes without redoing completed rows.
  - Old and new application versions run against the schema at the same time during the rename, and both pass a smoke test.
  - The last migration is rolled back, or rolled forward with a fix, from the job, and the note records which was chosen and why.
- **Modeling patterns.** Extend the content service: two or more tenants, articles that can be deleted and restored, article history, threaded comments, a create endpoint that clients retry, and article metadata whose fields vary by article type.

  **Done when:**
  - A test removes the tenant condition from one application query and gets zero rows belonging to another tenant.
  - A deleted article's slug can be reused by a new article, and restoring the deleted one reports the conflict.
  - One query returns an article as it was at a given past time.
  - A thread of at least 1,000 comments, with its depth, is fetched in one query, and the time is recorded.
  - Twenty concurrent identical create requests with one idempotency key produce one article and twenty identical responses.
  - A note records which metadata fields became columns and which stayed in JSONB, with the plan of one query that filters on a JSONB field.

- [ ] **Step 1: Run the checks and see them fail**

```bash
for q in 'Is this migration safe to run on a live table' 'Shared schema, schema per tenant, or database per tenant' 'Which fields get their own columns, and which go in a JSONB document'; do grep -qF "$q" docs/decisions.md || echo "NO-ENTRY: $q"; done
for t in docs/02-data/schema-evolution/[a-z]*.md docs/02-data/modeling-patterns/[a-z]*.md; do grep -q "### What would change the answer" "$t" && { grep -q "$(basename $t)" docs/decisions.md || echo "UNINDEXED $(basename $t)"; }; done
grep '^- ' docs/decisions.md | grep -v '^- \*\*[^*]*?\*\* — \[' && echo BAD-ENTRY-FORMAT
for s in schema-evolution modeling-patterns; do awk '/^## Section build/{c=1} c' docs/02-data/$s/README.md | grep -c '^\*\*\(Build\|Exercises\|Done when\|Result\):\*\*'; done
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
  - `topiccheck docs/02-data/schema-evolution/[a-z]*.md docs/02-data/modeling-patterns/[a-z]*.md`: only `CHECKED`.
  - BULLETCHECK: `269`, `MATCH`.
  - LINKCHECK: `CLEAN`.
  - The slug check below:

```bash
find docs -name README.md -not -path 'docs/superpowers/*' -exec grep -hoP '^- \[.*\]\(\K[a-z0-9-]+\.md(?=\))' {} + | sort | uniq -d | grep . || echo UNIQUE
ls docs/02-data/schema-evolution/[a-z]*.md docs/02-data/modeling-patterns/[a-z]*.md | wc -l    # 11
```

- [ ] **Step 5: Commit** with the message `docs(02-data): decision index entries and section builds for schema evolution and modeling`.

---

## Self-Review

| Requirement (spec) | Task |
|---|---|
| Overlap check, both sides (the four pairs earlier checks missed) | 1 |
| 11 topics, SQL verified against PostgreSQL 18 | 2–5 |
| Live-table and concurrency claims reproduced | 2–5 (`UNDERLOAD`, `INTERLEAVE`) |
| Application code in both runtimes; migration tools run | 2–5 |
| Tool-heavy rule for `migration-tooling` | 2 |
| Decision index entries | 6 |
| Two section builds | 6 |
| Mapping, link and slug integrity | 1, 6 |

The decision check found no decision without a topic: every question above maps onto an existing Part C bullet, so no topic is added.
