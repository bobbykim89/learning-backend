# Decision Handbook Revision Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn the repository into a principles book that doubles as a decision handbook: revised conventions, three new topics (JSONB vs normalized columns, what a relational database does, managed relational databases), overlap scope notes, a light pass on Phase 0, a decision index, a Phase 0 chapter build, and updated reading guidance.

**Architecture:** Conventions change first (CLAUDE.md), so every later task writes against them. Curriculum edits come next (new bullet, scope notes). Then Phase 0 gets its `### What would change the answer` subsections, and the decision index is built from them. Reading guidance that links the index lands last, once the index exists.

**Tech Stack:** Markdown only. Verification is `grep`, `awk`, `find`, `diff`, and `git`. No scripts are added to the repository.

**Spec:** [docs/superpowers/specs/2026-12-16-decision-handbook-design.md](../specs/2026-12-16-decision-handbook-design.md). Read it before starting any task: it holds the boundary wording and the rationale this plan only references.

## Testing Adaptation — Read This First

There is no executable code here. Each task keeps TDD's loop in checkable form:
run the verification command first and see it fail, make the edit, run it again
and see it pass, commit. Do not skip the first run.

Run every command from the repository root, `/mnt/projects/learn-backend`.
Wherever a command prints `CLEAN`/`MATCH`/`OK` on success, any other output is a failure.

**Shared check — `LINKCHECK`.** Several tasks end with this. It resolves every
relative link in the folder READMEs and `docs/decisions.md`. A link passes if
the target file exists, or if the target folder's README defines that slug (the
naming contract for unwritten topics):

```bash
{ find docs -name README.md -not -path 'docs/superpowers/*'; ls docs/decisions.md 2>/dev/null; } \
| while read r; do d=$(dirname "$r"); grep -oP '\]\(\K[^)#]+(?=\))' "$r" | grep -v '^https\?:' \
| while read l; do t=$(realpath -m --relative-to=. "$d/$l"); [ -e "$t" ] \
|| grep -qF "]($(basename "$t"))" "$(dirname "$t")/README.md" 2>/dev/null \
|| echo "BROKEN $r -> $l"; done; done | grep . || echo CLEAN
```

It prints `CLEAN` on the tree as it stands before Task 1.

**Shared check — `BULLETCHECK`.** The root README's phase bullets and the folder
README topic links must be identical sets:

```bash
S=/tmp/bulletcheck; mkdir -p $S
awk '/^## Phase 0/,/^## Capstone Projects/' README.md | grep '^- ' | sed 's/^- //' | sort > $S/b
find docs -name README.md -not -path 'docs/superpowers/*' -not -path docs/README.md \
  -exec grep -ohP '^- \[\K.*(?=\]\([a-z0-9-]+\.md\))' {} + | sort > $S/l
wc -l < $S/b; diff $S/b $S/l && echo MATCH
```

Before Task 2 it prints `265` then `MATCH`. From Task 2 on: `268` then `MATCH`.

## Global Constraints

- Docs only. Never add a `package.json`, `pyproject.toml`, lockfile, `Makefile`, or script file.
- Bullet text is copied verbatim between the root README and its one folder README link.
- Slugs are globally unique under `docs/`. Format `^[a-z0-9]+(-[a-z0-9]+)*\.md$`, five words or fewer.
- Never rename or reorder the seven template sections: `## What it is`, `## Why it exists (what came before)`, `## Smallest example`, `## Tradeoffs & when it's wrong`, `## Failure modes & operational cost`, `## Open questions / to verify`, `## Sources`.
- The new subsection heading is exactly `### What would change the answer`, last in `## Tradeoffs & when it's wrong`, 3–6 bullets, each naming a fact about the reader's system **and** which way it points.
- No new `- ` list items in the root README outside the phase bullet lists, and no new `- [` list items in folder READMEs other than the three new topic links from Task 2. Prose and `>` notes only. Both checks above count those patterns.
- Version-specific claims (defaults, thresholds, flags, API names tied to a release) go in **Open questions / to verify**, never in a decision bullet or a decision index entry.
- Scope notes use the existing form: a `>` blockquote after the topic list, naming the local slug in backticks, saying what it covers, and linking the other topic with the target's bullet as link text (see the end of `docs/02-data/modeling-patterns/README.md`).
- Do not delete or reword existing root README prose. Additions only.
- `status:` values are not changed anywhere by this plan.

## Review Focus

1. **Phase 0 rewrites that add content.** Turning a "What would change…" paragraph into bullets must not add new facts or recommendations. A reviewer diffs each file and rejects any claim not already in that topic. (Task 4 Step 6.)
2. **Decision bullets that only list factors.** "Payload size" fails; "Payloads over a few hundred KB? Serialization dominates: treat the handler as CPU-bound" passes. (Task 4 Step 6, reviewer reading.)
3. **Index entries phrased as topics, not decisions.** Every entry must be a question a person would ask while deciding. Pinned by Task 5 Step 1's `?**` check.
4. **Scope notes that resolve but point at the wrong topic.** LINKCHECK proves the link resolves, not that it's the right partner. Pinned by the per-pair grep in Task 3 Step 1.
5. **Root README edits that disturb bullets.** Pinned by BULLETCHECK at the end of Tasks 2 and 7.

---

### Task 1: Revise CLAUDE.md conventions

**Files:**
- Modify: `CLAUDE.md`

**Interfaces:**
- Consumes: spec §1, §2, §3, §4, §5, §8.
- Produces, used by every later task: the subsection name `### What would change the answer`; the decision index path `docs/decisions.md` and its entry format; the `## Chapter build` section and its four fields `**Build:**`, `**Exercises:**`, `**Done when:**`, `**Result:**`; the `## Writing a chapter` workflow.

- [ ] **Step 1: Run the check and see it fail**

```bash
for s in 'decision handbook' '### What would change the answer' '## Writing a chapter' \
  '## Decision index' '### Chapter build' '### Tool-heavy topics' 'docs/decisions.md' \
  '**Done when:**'; do grep -qiF -- "$s" CLAUDE.md || echo "MISSING: $s"; done
awk '/^## Topic template/,/^## Status/' CLAUDE.md | grep -n '^## Tradeoffs\|^### What would\|^## Failure'
```

Expected: eight `MISSING` lines, and the awk shows `## Tradeoffs` then `## Failure` with nothing between.

- [ ] **Step 2: Edit `CLAUDE.md`**

In the repo's plain register, make these changes. Each point names the spec section that carries the content.

1. **"What this repository is":** add a paragraph saying this is a principles book read one chapter (phase) at a time and later used as a decision handbook. Explain why principles outrank code when AI writes much of the code, and that every topic is written to help make the decision it bears on. Use the phrase "decision handbook" (spec Intent).
2. **"Structure" tree:** add `decisions.md` under `docs/` with the comment `decision index: the handbook's way in`. Under the tree, add one sentence saying each phase README ends with a `## Chapter build` section.
3. **Topic template code block:** add `### What would change the answer` as the last line before `## Failure modes & operational cost`. Below the block, add the rule from spec §1: 3–6 bullets, each a fact about the reader's system plus which way it points; left out when the topic informs no decision; one block per topic, never a separate paragraph as well.
4. **New `### Tool-heavy topics` subsection** under Topic template: spec §2's rule, listing its categories.
5. **New `## Decision index` section**: spec §3. Entries grouped under `##` theme headings, not phases. Each entry is a single list item `- **<Question?>** — <links>`, with the question ending in `?` inside the bold. Links to unwritten topics are allowed. The index grows chapter by chapter.
6. **New `## Writing a chapter` section** with spec §5's five numbered steps. Include the line that whoever writes the chapter sets the overlap boundaries and the owner sees them in review.
7. **New `### Chapter build` subsection** inside `## Writing a chapter`: spec §4. Define the four fields as bold-labelled paragraphs, **not list items**, in this order: `**Build:**`, `**Exercises:**`, `**Done when:**`, `**Result:**`. For Phases 2 and 3 the section goes in the phase README. Build code lives outside this repository. `**Result:**` reads `_Not built yet._` until built. Finishing the build is what earns `status: practiced` for the topics it exercised.

- [ ] **Step 3: Re-run the Step 1 check**

Expected: no `MISSING` lines; the awk shows `## Tradeoffs`, then `### What would change the answer`, then `## Failure`.

- [ ] **Step 4: Commit**

```bash
git add CLAUDE.md
git commit -m "docs(claude): conventions for the decision handbook

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 2: Add the three new topics and their scope notes

**Files:**
- Modify: `README.md` (three bullets)
- Modify: `docs/02-data/modeling-patterns/README.md`
- Modify: `docs/02-data/relational-fundamentals/README.md`
- Modify: `docs/02-data/orms-and-access-layers/README.md`
- Modify: `docs/02-data/beyond-relational/README.md`
- Modify: `docs/05-api-design/README.md`
- Modify: `docs/07-reliability-and-operations/README.md`
- Modify: `docs/08-infrastructure-and-delivery/README.md`
- Modify: `docs/10-scaling/README.md`
- Modify: `docs/11-advanced/README.md`

**Interfaces:**
- Consumes: scope note form (Global Constraints); spec §6 "New topics" for bullet text and boundary wording.
- Produces: topic links `jsonb-vs-normalized-columns.md`, `what-a-database-does.md`, `managed-databases.md`, which Task 5 links from the decision index.

| Bullet (exact text) | Slug | Root README position | Folder README position |
|---|---|---|---|
| `Documents in a relational database: JSONB vs normalized columns` | `jsonb-vs-normalized-columns.md` | last under `### Modeling patterns`, after `- Hierarchies, graphs, and recursive queries in SQL` | `02-data/modeling-patterns/`, last topic link, before the existing `>` note |
| `What a relational database does for you: the relational model, declarative SQL, and the DBMS's job` | `what-a-database-does.md` | **first** under `### Relational fundamentals` | `02-data/relational-fundamentals/`, first topic link |
| `Managed relational databases: self-hosted Postgres vs RDS vs Aurora — what you buy and what it costs` | `managed-databases.md` | Phase 8, directly after `- Simpler alternatives: ECS/Fargate, …` | `08-infrastructure-and-delivery/`, directly after the `managed-platforms.md` link |

Scope-note pairs, both directions, with the boundaries from spec §6. Paths go from the partner's README to the new topic:

| New topic | Partner (README dir: slug) | Path from partner README |
|---|---|---|
| jsonb-vs-normalized-columns | `02-data/relational-fundamentals: data-types` | `../modeling-patterns/jsonb-vs-normalized-columns.md` |
| jsonb-vs-normalized-columns | `02-data/relational-fundamentals: relational-modeling` | `../modeling-patterns/jsonb-vs-normalized-columns.md` |
| jsonb-vs-normalized-columns | `02-data/orms-and-access-layers: n-plus-one` | `../modeling-patterns/jsonb-vs-normalized-columns.md` |
| jsonb-vs-normalized-columns | `05-api-design: graphql-basics` | `../02-data/modeling-patterns/jsonb-vs-normalized-columns.md` |
| what-a-database-does | `02-data/beyond-relational: when-not-relational` | `../relational-fundamentals/what-a-database-does.md` |
| what-a-database-does | `11-advanced: database-internals` | `../02-data/relational-fundamentals/what-a-database-does.md` |
| managed-databases | `10-scaling: distributed-sql` | `../08-infrastructure-and-delivery/managed-databases.md` |
| managed-databases | `07-reliability-and-operations: backups` | `../08-infrastructure-and-delivery/managed-databases.md` |

- [ ] **Step 1: Run the checks and see them fail**

```bash
n(){ grep -q "^>.*$2" docs/$1/README.md || echo "MISSING $1 -> $2"; }
for s in jsonb-vs-normalized-columns what-a-database-does managed-databases; do
  find docs -name "$s.md" | grep . && echo "TAKEN $s"; done
n 02-data/modeling-patterns data-types; n 02-data/modeling-patterns relational-modeling
n 02-data/modeling-patterns n-plus-one; n 02-data/modeling-patterns graphql-basics
n 02-data/relational-fundamentals jsonb-vs-normalized-columns
n 02-data/orms-and-access-layers jsonb-vs-normalized-columns; n 05-api-design jsonb-vs-normalized-columns
n 02-data/relational-fundamentals when-not-relational; n 02-data/relational-fundamentals database-internals
n 02-data/beyond-relational what-a-database-does; n 11-advanced what-a-database-does
n 08-infrastructure-and-delivery distributed-sql; n 08-infrastructure-and-delivery backups
n 10-scaling managed-databases; n 07-reliability-and-operations managed-databases
echo DONE
```

Then run BULLETCHECK. Expected: no `TAKEN` lines; 15 `MISSING` lines, then `DONE`; BULLETCHECK prints `265`, `MATCH`.

- [ ] **Step 2: Add the three bullets** to the root README and their links to the folder READMEs, at the positions in the table.

- [ ] **Step 3: Add the scope notes** in both directions for all eight pairs.

- [ ] **Step 4: Verify**

Re-run Step 1: only `DONE`. BULLETCHECK: `268`, `MATCH`. LINKCHECK: `CLEAN`.

- [ ] **Step 5: Commit**

```bash
git add README.md docs
git commit -m "docs: add JSONB, what-a-database-does, and managed-databases topics

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 3: Overlap scope notes

**Files:**
- Modify: `docs/00-mental-models/README.md`
- Modify: `docs/02-data/orms-and-access-layers/README.md`
- Modify: `docs/04-caching-and-performance/README.md`
- Modify: `docs/05-api-design/README.md`
- Modify: `docs/07-reliability-and-operations/README.md`
- Modify: `docs/09-testing-and-quality/README.md`
- Modify: `docs/11-advanced/README.md`

**Interfaces:**
- Consumes: spec §6 overlap table (boundary wording).
- Produces: nothing later tasks depend on.

The pairs, as `README-dir:slug` ↔ `README-dir:slug`. Each side needs a `>` note that names its own slug in backticks and links the other.

| # | Side A | Side B (and C) |
|---|---|---|
| 1 | `00-mental-models:structured-logging-basics` | `07-reliability-and-operations:logging-in-production` |
| 2 | `00-mental-models:node-execution-model` | `11-advanced:node-internals` |
| 3 | `00-mental-models:python-execution-model` | `11-advanced:python-async-internals` |
| 4 | `05-api-design:openapi-first-design` | `09-testing-and-quality:contract-testing` |
| 5 | `04-caching-and-performance:load-testing` | `09-testing-and-quality:performance-tests-in-ci` |
| 6 | `02-data/orms-and-access-layers:n-plus-one` | `05-api-design:graphql-basics`, `04-caching-and-performance:common-performance-wins` (all three link each other) |
| 7 | `00-mental-models:serialization-formats` | `05-api-design:grpc-and-protobuf` |
| 8 | `00-mental-models:http-semantics` | `05-api-design:api-idempotency` |

- [ ] **Step 1: Run the pair check and see it fail**

For every directed pair, the side's README must contain a `>` line that links the partner slug:

```bash
p(){ grep -q "^>.*$2" docs/$1/README.md || echo "MISSING $1 -> $2"; }
p 00-mental-models logging-in-production; p 07-reliability-and-operations structured-logging-basics
p 00-mental-models node-internals;        p 11-advanced node-execution-model
p 00-mental-models python-async-internals; p 11-advanced python-execution-model
p 05-api-design contract-testing;         p 09-testing-and-quality openapi-first-design
p 04-caching-and-performance performance-tests-in-ci; p 09-testing-and-quality load-testing
p 02-data/orms-and-access-layers graphql-basics; p 02-data/orms-and-access-layers common-performance-wins
p 05-api-design n-plus-one;               p 05-api-design common-performance-wins
p 04-caching-and-performance n-plus-one;  p 04-caching-and-performance graphql-basics
p 00-mental-models grpc-and-protobuf;     p 05-api-design serialization-formats
p 00-mental-models api-idempotency;       p 05-api-design http-semantics
echo DONE
```

Expected: 20 `MISSING` lines, one per directed pair, then `DONE`. If a Task 2 note already happens to link one of these slugs, that line passes early; that is fine.

- [ ] **Step 2: Write the notes**

Add `>` notes after each README's topic list (after any notes already there), using the spec's boundary wording for each pair. One note may cover several pairs where they share a README.

- [ ] **Step 3: Verify**

Re-run Step 1: only `DONE`. Then LINKCHECK: `CLEAN`. Then BULLETCHECK: `268`, `MATCH`.

- [ ] **Step 4: Commit**

```bash
git add docs
git commit -m "docs: scope notes for overlapping topics across phases

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 4: Phase 0 light pass

**Files:**
- Modify: all 17 topic files in `docs/00-mental-models/` (not its README)

**Interfaces:**
- Consumes: the subsection rule from Task 1.
- Produces: the set of Phase 0 topics with a `### What would change the answer` subsection. Task 5 must index every one of them.

Where the existing paragraphs are (line numbers as of commit `9203316`):

| File | Paragraph starts | Note |
|---|---|---|
| `blocking-the-event-loop.md` | 197 "What would change the choice:" | |
| `cpu-bound-vs-io-bound.md` | 167 | |
| `http-semantics.md` | 241 "What would change these answers:" | |
| `http-versions.md` | 147 | |
| `identifier-strategies.md` | 169 | |
| `node-execution-model.md` | 167 | |
| `process-thread-coroutine.md` | 186 "…the recommendation:" | |
| `python-execution-model.md` | 177 | begins mid-paragraph after "enough." |
| `request-lifecycle.md` | 133 "What would change that:" | |
| `serialization-formats.md` | 164 | |
| `sockets-and-file-descriptors.md` | 167 | |
| `text-encoding-and-unicode.md` | 174 | |
| `time-and-timezones.md` | 182 | |
| `tls-fundamentals.md` | 186 | begins mid-paragraph after "…degraded one." |
| `wsgi-asgi-and-clustering.md` | 194 | |
| `structured-logging-basics.md` | none | add subsection (decision: log format, what goes in every line) |
| `tcp-fundamentals.md` | none | add only if a real decision exists; builder's call |

- [ ] **Step 1: Run the structure check and see it fail**

```bash
for f in docs/00-mental-models/*.md; do [ "$(basename $f)" = README.md ] && continue
  h=$(grep -c '^### What would change the answer$' $f)
  inside=$(awk '/^## Tradeoffs/{t=1} /^## Failure/{t=0} t && /^### What would change the answer$/' $f | wc -l)
  stray=$(awk '/^### What would change the answer$/{s=1} /^## Failure/{s=0} !s && /What would change/' $f | wc -l)
  n=$(awk '/^### What would change the answer$/{s=1;next} /^##/{s=0} s && /^- /' $f | wc -l)
  secs=$(grep -xF -e '## What it is' -e '## Why it exists (what came before)' -e '## Smallest example' \
    -e "## Tradeoffs & when it's wrong" -e '## Failure modes & operational cost' \
    -e '## Open questions / to verify' -e '## Sources' $f | tr '\n' '|')
  [ "$secs" = "## What it is|## Why it exists (what came before)|## Smallest example|## Tradeoffs & when it's wrong|## Failure modes & operational cost|## Open questions / to verify|## Sources|" ] || echo "SECTIONS $f"
  [ $h -le 1 ] && [ $h -eq $inside ] && [ $stray -eq 0 ] && { [ $h -eq 0 ] || { [ $n -ge 3 ] && [ $n -le 6 ]; }; } || echo "FAIL $f h=$h stray=$stray bullets=$n"
done; grep -l '^### What would change the answer$' docs/00-mental-models/*.md | wc -l
```

Expected now: 15 `FAIL` lines with `h=0 stray=1`, no `SECTIONS` lines, and a final count of `0`.

Four files (`cpu-bound-vs-io-bound`, `sockets-and-file-descriptors`,
`time-and-timezones`, `wsgi-asgi-and-clustering`) carry one extra `##` section
between `## Smallest example` and `## Tradeoffs`, from before this plan. Leave
them. The check confirms the seven template sections appear in order and ignores
extras.

- [ ] **Step 2: Restructure the 15 existing paragraphs**

For each file in the table with a paragraph: insert `### What would change the answer` on its own line, with blank lines around it, directly above the paragraph. In the two mid-paragraph cases, split the paragraph first. Rewrite the paragraph as 3–6 bullets, each a fact about the reader's system plus the direction it points. Drop the "What would change …:" lead-in, since the heading now says it. Use only claims already present in that topic.

- [ ] **Step 3: Add the subsection to `structured-logging-basics.md`, and decide on `tcp-fundamentals.md`**

Same rule. Draw only on what each topic already says. If `tcp-fundamentals.md` gets none, say so in the commit message body.

- [ ] **Step 4: Set `updated:`** to today's date in every file changed in Steps 2–3. Leave `status:` untouched.

- [ ] **Step 5: Re-run the Step 1 check**

Expected: no `FAIL` or `SECTIONS` lines; final count `16` (or `17` if `tcp-fundamentals.md` got one).

- [ ] **Step 6: Content review**

Run `git diff --word-diff docs/00-mental-models/` and read every change. Reject any bullet that introduces a fact, number, or recommendation not already present in the same file (Review Focus 1). Reject any bullet that names a factor without a direction (Review Focus 2). Confirm `git diff --stat` touches only the files changed in Steps 2–3.

- [ ] **Step 7: Commit**

```bash
git add docs/00-mental-models
git commit -m "docs(00-mental-models): give each decision block its own subsection

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 5: Decision index

**Files:**
- Create: `docs/decisions.md`
- Modify: `docs/README.md` (one link)

**Interfaces:**
- Consumes: entry format from Task 1; the Phase 0 subsection set from Task 4; the three slugs from Task 2.
- Produces: `docs/decisions.md`, linked by Task 7 from the root README.

File shape: `# Decision index`, a two-to-three sentence intro (what it's for; links may point at unwritten topics), then `## <Theme>` sections with entries in the format `- **<Question?>** — [<target bullet text or a short form>](<path>), …`. Paths are relative to `docs/`. Theme names are the builder's call; spec §3 lists candidates. Include only themes that have entries.

Required entry, verbatim question: `**N+1 queries, or one big JSONB document?**`, linking `02-data/modeling-patterns/jsonb-vs-normalized-columns.md`, `02-data/orms-and-access-layers/n-plus-one.md`, `04-caching-and-performance/precomputation.md`, `05-api-design/graphql-basics.md`.

Also required, verbatim questions:
- `**Relational database, or something else, for this data?**`, linking `02-data/relational-fundamentals/what-a-database-does.md`, `02-data/beyond-relational/when-not-relational.md`, `02-data/beyond-relational/document-stores.md`, `02-data/beyond-relational/polyglot-persistence.md`.
- `**Self-hosted Postgres, RDS, or Aurora?**`, linking `08-infrastructure-and-delivery/managed-databases.md`, `10-scaling/distributed-sql.md`, `07-reliability-and-operations/backups.md`.

Then one or more entries per Phase 0 topic that has the subsection. Write each question from the decision that subsection informs, e.g. `identifier-strategies` → "Auto-increment integer or UUIDv7 for this table's primary key?"

- [ ] **Step 1: Run the checks and see them fail**

```bash
f=docs/decisions.md; [ -f $f ] || echo NOFILE
for q in 'N+1 queries, or one big JSONB document?' 'Relational database, or something else, for this data?' \
  'Self-hosted Postgres, RDS, or Aurora?'; do grep -qF "$q" $f 2>/dev/null || echo "NO-ENTRY: $q"; done
grep '^- ' $f 2>/dev/null | grep -v '^- \*\*[^*]*?\*\* — \[' && echo BAD-ENTRY-FORMAT
for t in $(grep -l '^### What would change the answer$' docs/00-mental-models/*.md); do
  grep -q "00-mental-models/$(basename $t)" $f 2>/dev/null || echo "UNINDEXED $(basename $t)"; done
grep -q '](decisions.md)' docs/README.md || echo NO-README-LINK
```

Expected: `NOFILE`, three `NO-ENTRY` lines, 16 or 17 `UNINDEXED` lines, `NO-README-LINK`.

- [ ] **Step 2: Write `docs/decisions.md`**

- [ ] **Step 3: Link it from `docs/README.md`**

Add a `## Handbook` section between the intro and `## Phases`, holding one item:
`- [Decision index](decisions.md) — start here when you're facing a decision`

- [ ] **Step 4: Verify**

Re-run Step 1: no output. Then LINKCHECK: `CLEAN`. Then confirm the README link count rose by exactly four over the starting 292 (three topics, one index link):

```bash
grep -rhc '^- \[' docs --include=README.md | paste -sd+ | bc
```

Expected: `296`.

- [ ] **Step 5: Commit**

```bash
git add docs/decisions.md docs/README.md
git commit -m "docs: add decision index, seeded with Phase 0 and database decisions

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 6: Phase 0 chapter build

**Files:**
- Modify: `docs/00-mental-models/README.md`

**Interfaces:**
- Consumes: `## Chapter build` format from Task 1.
- Produces: the model later chapters copy.

Content is the builder's call within spec §4 and its suggestion: one small server, written in both Python and Node, that blocks its event loop under load. Measure it, fix it, and measure again. `**Exercises:**` names the topics it puts into practice as inline links in a sentence, not list items. `**Done when:**` is checkable, e.g. "p99 latency under N concurrent requests, measured before and after the fix, recorded in Result". `**Result:**` is `_Not built yet._`

- [ ] **Step 1: Run the check and see it fail**

```bash
f=docs/00-mental-models/README.md
awk '/^## Chapter build/{c=1} c' $f | grep -c '^\*\*\(Build\|Exercises\|Done when\|Result\):\*\*'
awk '/^## Chapter build/{c=1} c' $f | grep -c '^- '
```

Expected: `0`, `0`. Passing means `4` and `0`.

- [ ] **Step 2: Append the `## Chapter build` section** after the topic list and any scope notes.

- [ ] **Step 3: Verify**

Re-run Step 1: `4`, `0`. Confirm `**Result:** _Not built yet._` is present. Run LINKCHECK (`CLEAN`) and BULLETCHECK (`268`, `MATCH`).

- [ ] **Step 4: Commit**

```bash
git add docs/00-mental-models/README.md
git commit -m "docs(00-mental-models): add chapter build

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 7: Reading guidance, then whole-tree verification

**Files:**
- Modify: `README.md` ("How to use this" paragraph and "Track it" paragraph only)
- Modify: `docs/01-architecture/README.md`
- Modify: `docs/09-testing-and-quality/README.md`

**Interfaces:**
- Consumes: `docs/decisions.md` (Task 5), the chapter build convention (Task 1).
- Produces: nothing. Final task.

- [ ] **Step 1: Run the checks and see them fail**

```bash
grep -q 'docs/decisions.md' README.md || echo NO-INDEX-LINK
grep -qi 'chapter build' README.md || echo NO-CHAPTER-BUILD
grep -q 'phases 3–5 can be interleaved once Phase 2 is solid' README.md && echo KEPT-INTERLEAVE
grep -q '09-testing-and-quality' docs/01-architecture/README.md || echo NO-01-NOTE
grep -q '01-architecture' docs/09-testing-and-quality/README.md || echo NO-09-NOTE
```

Expected: `NO-INDEX-LINK`, `NO-CHAPTER-BUILD`, `KEPT-INTERLEAVE`, `NO-01-NOTE`, `NO-09-NOTE`.

- [ ] **Step 2: Edit the root README**

Leave the existing "How to use this" sentence untouched. Directly after it, add a short prose paragraph (no list items) covering:
- Read a chapter, then do its chapter build.
- When facing a decision, start at [docs/decisions.md](docs/decisions.md).
- The first five Phase 9 topics (test strategy, test doubles, unit testing, integration testing, database testing) can be read alongside Phase 1.

Append one sentence to the "Track it" paragraph: a chapter's build is the usual way to earn `status: practiced`.

- [ ] **Step 3: Add the testing notes**

In `docs/01-architecture/README.md` and `docs/09-testing-and-quality/README.md`, add a `>` note after the topic list. Each says the first five Phase 9 topics pair with Phase 1, and links the other README (`../09-testing-and-quality/README.md` and `../01-architecture/README.md`).

- [ ] **Step 4: Re-run Step 1**

Expected: only `KEPT-INTERLEAVE`.

- [ ] **Step 5: Whole-tree verification (spec §Verification)**

```bash
# 1. bullets ↔ links verbatim
BULLETCHECK                                   # expect 268, MATCH
# 2. slugs unique
find docs -name README.md -not -path 'docs/superpowers/*' -exec grep -ohP '\]\(\K[a-z0-9-]+\.md(?=\))' {} + \
  | grep -v README.md | sort | uniq -d | grep . || echo UNIQUE
# 3. links resolve
LINKCHECK                                     # expect CLEAN
# 4. overlap pairs: re-run Task 3 Step 1      # expect only DONE
# 5. Phase 0 structure: re-run Task 4 Step 1  # expect no FAIL/SECTIONS
# 6. no toolchain
find . -maxdepth 3 \( -name package.json -o -name pyproject.toml -o -name requirements.txt \
  -o -name '*.lock' -o -name Makefile \) -not -path './.git/*' | grep . || echo CLEAN
```

(`BULLETCHECK` and `LINKCHECK` stand for the shared commands at the top of this plan.) Expected: `268`, `MATCH`, `UNIQUE`, `CLEAN`, `DONE`, no Phase 0 failures, `CLEAN`.

- [ ] **Step 6: Commit**

```bash
git add README.md docs/01-architecture/README.md docs/09-testing-and-quality/README.md
git commit -m "docs: reading guidance for chapter builds, decision index, and testing

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
git log --oneline 9203316..HEAD
```

Expected: the plan commit plus seven task commits.

---

## Self-Review

| Spec section | Task |
|---|---|
| §1 subsection and rule | 1 (convention), 4 (Phase 0) |
| §2 tool-heavy topics | 1 |
| §3 decision index | 1 (format), 5 (file), 7 (root link) |
| §4 chapter build | 1 (format), 6 (Phase 0) |
| §5 per-chapter workflow | 1 |
| §6 three new topics + boundaries | 2 |
| §6 overlap table | 3 |
| §6 testing note | 7 |
| §7 Phase 0 light pass | 4 |
| §8 CLAUDE.md / root README / docs/README | 1, 7, 5 |
| Verification | 7 Step 5 |
