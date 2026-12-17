# Phase 1 — Application Architecture: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write Phase 1 as a chapter of the decision handbook: 22 topic docs (21 existing bullets plus one new one), each with a "Find the bug" exercise where a plausible fault exists, along with scope notes, decision index entries, and a chapter build.

**Architecture:** Task 1 settles the conventions and the curriculum (the Find-the-bug rule, the new bullet, scope notes). Tasks 2–6 write the topics in five batches, in curriculum order. Task 7 adds the decision index entries and the chapter build, then verifies the whole tree.

**Tech Stack:** Markdown only. Verification uses `grep`, `awk`, `find`, `diff` and `git`. No scripts are added to the repository.

**Spec:** [CLAUDE.md](../../../CLAUDE.md) (the conventions contract: template, "Writing a chapter", "How to teach here", and tool-heavy topics) and [docs/superpowers/specs/2026-12-16-decision-handbook-design.md](../specs/2026-12-16-decision-handbook-design.md). The owner settled the Phase 1 specifics in conversation on 2026-12-16; they are recorded under **Phase 1 decisions** below and bind like spec text.

## Testing Adaptation

There is no executable code here. Each task runs its checks first and sees them fail, then makes the change, re-runs them and sees them pass, then commits. Run every command from `/mnt/projects/learn-backend`.

**`BULLETCHECK`.** Root README phase bullets and folder README topic links must be identical sets:

```bash
S=/tmp/bulletcheck; mkdir -p $S
awk '/^## Phase 0/,/^## Capstone Projects/' README.md | grep '^- ' | sed 's/^- //' | sort > $S/b
find docs -name README.md -not -path 'docs/superpowers/*' -not -path docs/README.md \
  -exec grep -ohP '^- \[\K.*(?=\]\([a-z0-9-]+\.md\))' {} + | sort > $S/l
wc -l < $S/b; diff $S/b $S/l && echo MATCH
```

Before Task 1: `268`, `MATCH`. From Task 1 on: `269`, `MATCH`.

**`LINKCHECK`.** Every relative link in folder READMEs, `docs/decisions.md` and Phase 1 topic files resolves. A link passes if its target file exists, or if the target folder's README defines that slug:

```bash
{ find docs -name README.md -not -path 'docs/superpowers/*'; ls docs/decisions.md docs/01-architecture/[a-z]*.md 2>/dev/null; } \
| while read r; do d=$(dirname "$r"); grep -oP '\]\(\K[^)#]+(?=\))' "$r" | grep -v '^https\?:' \
| while read l; do t=$(realpath -m --relative-to=. "$d/$l"); [ -e "$t" ] \
|| grep -qF "]($(basename "$t"))" "$(dirname "$t")/README.md" 2>/dev/null \
|| echo "BROKEN $r -> $l"; done; done | grep . || echo CLEAN
```

**`TOPICCHECK FILES…`.** Structure of each topic doc. It prints `CHECKED` and nothing else on success:

```bash
topiccheck(){ for f in "$@"; do
  [ -f "$f" ] || { echo "MISSING $f"; continue; }
  fm=$(awk 'NR==1&&/^---$/{i=1;next} i&&/^---$/{exit} i' "$f")
  echo "$fm" | grep -q '^title: .\+' || echo "NO-TITLE $f"
  echo "$fm" | grep -qx 'phase: 01-architecture' || echo "BAD-PHASE $f"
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
  grep -q '^```python' "$f" || echo "NO-PYTHON $f"
  grep -qE '^```(typescript|ts|javascript|js)' "$f" || echo "NO-TS $f"
  awk '/^## Sources/{s=1} s' "$f" | grep -q 'https\?://' || echo "NO-SOURCES $f"
done; echo CHECKED; }
```

This check was validated against Phase 0 (with the phase name swapped): it flags only the two topics that cover a single runtime.

## Global Constraints

- Docs only. No `package.json`, `pyproject.toml`, lockfile, `Makefile`, or script file.
- Every topic follows CLAUDE.md's template exactly. The seven sections appear in order, with frontmatter `phase: 01-architecture`, `status: learning`, `updated: 2026-12-16`.
- `status: learning`, never `practiced`. Reading does not earn `practiced`.
- `### What would change the answer` is the last item in `## Tradeoffs & when it's wrong` and has 3–6 bullets. Each bullet is a fact about the reader's system plus the direction it points. Include it only if the topic bears on a decision.
- `### Find the bug` goes last inside `## Smallest example`, only where a realistic implementation can carry a subtle fault. It holds a realistic snippet with no comment, name or heading that points at the fault, followed by one `<details><summary>Answer</summary>` block that names the fault, explains why it is wrong, and shows the fix.
- `Smallest example` carries Python **and** TypeScript snippets.
- **Argue both sides before recommending.** `## Tradeoffs` makes the strongest case for each option before any recommendation. No tool or pattern is endorsed without its operating cost and failure modes.
- **Version-specific claims** (library APIs, defaults, flags) go in **Open questions / to verify** unless checked against primary docs in the session. Snippets that rely on a specific library API list that API there.
- **Tool-heavy rule:** `di-frameworks` is written as *how to choose a DI container*, with the named libraries as examples.
- **Cross-link, don't duplicate.** A concept owned by another topic gets a link and at most one sentence. Ownership follows the bullets and the scope notes.
- **Sources** prefer primary docs, papers and books (Fowler, Evans, Cockburn's hexagonal article, RFC 9457, 12factor.net, the official framework docs) over blog posts.
- Length is in line with Phase 0: roughly 180–300 lines per topic. Prose is plain and specific: no filler and no marketing register.
- Folder README order: topic list, then `>` scope notes, then `## Chapter build` last. Cross-phase scope-note links read `Phase N — <bullet or short form>`.
- No new `- ` items in the root README outside the phase bullet lists. In folder READMEs, the only new `- [` item is the one topic link added in Task 1.

## Phase 1 decisions (owner-approved)

**New topic.** Bullet `Transaction script vs domain model: where business logic lives, and the anemic-model trap`, slug `transaction-script-vs-domain-model.md`. It goes directly after `Domain modeling: entities, value objects, aggregates, invariants` in the root README and in `docs/01-architecture/README.md`.

**Overlap boundaries.** Each pair gets a `>` scope note on both sides:

| Phase 1 topic | Partner | Boundary |
|---|---|---|
| `layered-architecture` | Phase 2 `repository-pattern` | Phase 1: the layers and the direction their dependencies point. Phase 2: whether the repository layer earns its cost over the ORM |
| `layered-architecture` | Phase 2 `transaction-scope` | Phase 1: which layer owns a use case. Phase 2: where the transaction begins and commits within it |
| `dtos-vs-domain-models` | Phase 2 `result-mapping-and-overfetching` | Phase 1: why the three shapes stay separate. Phase 2: mapping query results efficiently |
| `boundary-validation` | Phase 3 `mass-assignment` | Phase 1: parsing input into typed values. Phase 3: the over-posting attack and explicit allowlists |
| `boundary-validation` | Phase 2 `keys-and-constraints` | Phase 1: rejecting bad input at the edge. Phase 2: invariants the database enforces whatever the application does |
| `api-error-taxonomy` | Phase 0 `http-semantics` | Phase 1: classifying failures (client or server, retryable or terminal) and the problem-details body. Phase 0: what each status code means in HTTP |
| `configuration-and-12-factor` | Phase 3 `secrets-management` | Phase 1: typed config loaded once and failing fast. Phase 3: where secrets live and how they are delivered |
| `feature-flags` | Phase 8 `deployment-strategies` | Phase 1: flags as a code-design tool, and their lifecycle. Phase 8: rollout mechanics (canary, blue/green) |
| `when-to-split-a-service` | Phase 10 `monolith-to-services` | Phase 1: the case against splitting early, and the signals that change it. Phase 10: coupling, team topology and transaction boundaries once splitting is on the table |
| `middleware-pipelines` | Phase 3 `enforcement-points` | Phase 1: the pipeline mechanism and what belongs in it. Phase 3: where authorization specifically must be enforced |
| `architecture-decision-records` | Phase 11 `rfcs-and-design-docs` | Phase 1: recording a decision after it's made. Phase 11: proposing and reviewing a design before it is |
| `transaction-script-vs-domain-model` | same phase: `domain-modeling`, `layered-architecture` | Domain-modeling covers the building blocks (entity, value object, aggregate). Layered-architecture covers the layers. This topic covers where behavior lives |

**Find the bug.** Added to CLAUDE.md as a template rule in Task 1. It applies to Phase 1 onward. Phase 0 is not retrofitted.

## Review Focus

1. **Unflagged version claims.** FastAPI `Depends`, Pydantic v2, Zod, NestJS scopes, tsyringe and InversifyJS APIs drift. Any snippet or sentence relying on one must list it in Open questions. Reviewers check every library call.
2. **Find-the-bug giveaways.** A comment, variable name or heading that points at the fault, or a fault the answer block doesn't actually explain. Reviewers judge whether a careful reader could find it without the answer.
3. **One-sided tradeoffs.** A recommendation that comes before the strongest case for the other side, or a pattern endorsed with no running cost.
4. **Duplication across adjacent topics.** The four DI topics, the three domain topics and the two error topics are the likely places. Each concept should have one owner, with the rest linking to it.
5. **Factor-only decision bullets.** Same rule as Phase 0.

---

### Task 1: Conventions and curriculum for Phase 1

**Files:** `CLAUDE.md`; `README.md`; `docs/01-architecture/README.md`; partner READMEs: `docs/00-mental-models/README.md`, `docs/02-data/orms-and-access-layers/README.md`, `docs/02-data/transactions-and-concurrency/README.md`, `docs/02-data/relational-fundamentals/README.md`, `docs/03-security/application-vulnerabilities/README.md`, `docs/03-security/authorization/README.md`, `docs/03-security/data-protection-and-operations/README.md`, `docs/08-infrastructure-and-delivery/README.md`, `docs/10-scaling/README.md`, `docs/11-advanced/README.md`.

**Produces:** the `### Find the bug` rule that Tasks 2–6 follow, and the slug `transaction-script-vs-domain-model.md` written in Task 4.

- [ ] **Step 1: Run the checks and see them fail**

```bash
grep -c '### Find the bug' CLAUDE.md
grep -c 'transaction-script-vs-domain-model' README.md docs/01-architecture/README.md
p(){ grep -q "^>.*$2" docs/$1/README.md || echo "MISSING $1 -> $2"; }
p 01-architecture repository-pattern; p 02-data/orms-and-access-layers layered-architecture
p 01-architecture transaction-scope; p 02-data/transactions-and-concurrency layered-architecture
p 01-architecture result-mapping-and-overfetching; p 02-data/orms-and-access-layers dtos-vs-domain-models
p 01-architecture mass-assignment; p 03-security/application-vulnerabilities boundary-validation
p 01-architecture keys-and-constraints; p 02-data/relational-fundamentals boundary-validation
p 01-architecture http-semantics; p 00-mental-models api-error-taxonomy
p 01-architecture secrets-management; p 03-security/data-protection-and-operations configuration-and-12-factor
p 01-architecture deployment-strategies; p 08-infrastructure-and-delivery feature-flags
p 01-architecture monolith-to-services; p 10-scaling when-to-split-a-service
p 01-architecture enforcement-points; p 03-security/authorization middleware-pipelines
p 01-architecture rfcs-and-design-docs; p 11-advanced architecture-decision-records
grep -A4 '^>.*`transaction-script-vs-domain-model.md`' docs/01-architecture/README.md | grep -q 'domain-modeling.md' || echo 'MISSING same-phase note: transaction-script-vs-domain-model'
echo DONE
```

Then run BULLETCHECK. Expected: `0`; `0` and `0`; 23 `MISSING` lines, then `DONE`; `268`, `MATCH`.

- [ ] **Step 2: CLAUDE.md.** In the template code block, add `### Find the bug` as the last line under `## Smallest example`. Below the block, add the rule from Global Constraints (the conditional, no giveaways, one `<details><summary>Answer</summary>` block naming the fault, why it is wrong, and the fix). Add one line saying Phase 0 predates the rule. In "How to teach here", have the "Plant the bug" bullet point at the subsection.
- [ ] **Step 3: Add the new bullet** to the root README and to the Phase 1 README, at the position given under Phase 1 decisions.
- [ ] **Step 4: Add the scope notes** for every row of the overlap table, on both sides. The same-phase notes for the new topic go in `docs/01-architecture/README.md`.
- [ ] **Step 5: Verify.** Step 1 now prints `1`, `1` and `1`, then only `DONE`. BULLETCHECK: `269`, `MATCH`. LINKCHECK: `CLEAN`.
- [ ] **Step 6: Commit** `docs(01-architecture): find-the-bug rule, new topic, scope notes`

---

### Tasks 2–6: Topic batches

Each batch task has the same steps. The topics and the notes specific to each batch follow the steps.

- [ ] **Step 1:** `topiccheck <batch files>`. Expected: one `MISSING` per file, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. Read the neighbouring Phase 1 topics already written, so that ownership stays single and links go both ways.
- [ ] **Step 3:** `topiccheck <batch files>`. Expected: only `CHECKED`. Then run LINKCHECK: `CLEAN`.
- [ ] **Step 4: Self-review against Review Focus 1–5.** List in the report every library API the snippets use, and confirm each one appears in Open questions.
- [ ] **Step 5: Commit** `docs(01-architecture): add <short list of topics>`

**Task 2: Layers and the DI concept.** `layered-architecture`, `why-layers-exist`, `inversion-of-control-and-di`, `manual-di`.
- `manual-di` owns the composition root. The other DI topics link to it.
- `why-layers-exist` shows what breaks, with code, when a layer is skipped.

**Task 3: DI in practice and hexagonal.** `di-frameworks`, `service-lifetimes`, `di-tradeoffs`, `ports-and-adapters`.
- `di-frameworks` follows the tool-heavy rule.
- `service-lifetimes` owns the captive-dependency failure: a request-scoped dependency held by a singleton. Its Find-the-bug exercise is a strong candidate for that failure.
- `ports-and-adapters` links back to `layered-architecture` instead of re-explaining layers.

**Task 4: Design principles and the domain.** `solid-pragmatically`, `composition-and-protocols`, `domain-modeling`, `transaction-script-vs-domain-model`, `dtos-vs-domain-models`.
- `solid-pragmatically` says which principles matter day to day and which are academic, and argues both sides of each.
- The new topic owns the anemic-model trap and the transaction-script choice.

**Task 5: Boundaries, errors, config, flags.** `boundary-validation`, `error-design`, `api-error-taxonomy`, `configuration-and-12-factor`, `feature-flags`.
- `error-design` covers in-process failure modelling. `api-error-taxonomy` covers what crosses the wire, including the RFC 9457 field names.
- RFC 9457 is a primary source. Cite it, and quote field names only as the RFC gives them.

**Task 6: Structure and recording decisions.** `project-structure`, `when-to-split-a-service`, `middleware-pipelines`, `architecture-decision-records`.
- `architecture-decision-records` includes a short example ADR in the repo's own register. It may use a decision from this repo, such as "one bullet, one file".

---

### Task 7: Decision index, chapter build, whole-tree verification

**Files:** `docs/decisions.md`, `docs/01-architecture/README.md`.

**Required decision entries** (verbatim questions, one line each, linking at least the listed Phase 1 topics plus any partner topics named in the decision-check table):

- `**Does this service need layers, or can the handler call the database?**`
- `**Plain layers, or ports and adapters?**`
- `**DI container, or wire it by hand?**`
- `**Singleton, per-request, or new each time — for this dependency?**`
- `**An interface here, or just the concrete class?**`
- `**Inheritance or composition?**`
- `**Where does the business logic live: service functions or domain objects?**`
- `**One model end to end, or separate DTO, domain model and DB row?**`
- `**Entity or value object, and where does this invariant live?**`
- `**Where does input validation happen?**`
- `**Exception or result type for this failure?**`
- `**Which error status and body, and is it retryable?**`
- `**Fail at startup or at first use, and where does config come from?**`
- `**Feature flag, or a branch and a deploy?**`
- `**Organize the code by layer or by feature?**`
- `**Split this into its own service now?**`
- `**Middleware, decorator, or an explicit call in the handler?**`
- `**Repository, or call the ORM straight from the service?**`
- `**Does this decision deserve an ADR?**`

Following CLAUDE.md's Decision index rules: reuse an existing `##` heading where an entry fits. Otherwise add one `## Code structure and design` heading. If an existing entry already asks the same question, extend its links instead of adding a duplicate.

**Chapter build.** Use the CLAUDE.md format. The content is the builder's call within these constraints:
- One small service (a single resource, e.g. orders) in one runtime, with the other runtime optional.
- Layered, with manual DI through a composition root.
- Swapping the repository between in-memory and Postgres touches only the composition root.
- Typed config fails at startup on a missing value.
- Boundary validation, and RFC 9457 problem-details errors.

`**Done when:**` must be checkable. For example: service-layer tests run against the in-memory adapter with no I/O; the Postgres swap is a diff confined to the composition root; a missing config value exits non-zero before the server listens; an invalid request returns a body with the RFC 9457 members. `**Result:**` is `_Not built yet._`.

- [ ] **Step 1: Run the checks and see them fail**

```bash
for q in 'Does this service need layers' 'DI container, or wire it by hand' 'Does this decision deserve an ADR'; do grep -qF "$q" docs/decisions.md || echo "NO-ENTRY: $q"; done
for t in docs/01-architecture/[a-z]*.md; do grep -q "01-architecture/$(basename $t)" docs/decisions.md || echo "UNINDEXED $(basename $t)"; done
grep '^- ' docs/decisions.md | grep -v '^- \*\*[^*]*?\*\* — \[' && echo BAD-ENTRY-FORMAT
awk '/^## Chapter build/{c=1} c' docs/01-architecture/README.md | grep -c '^\*\*\(Build\|Exercises\|Done when\|Result\):\*\*'
```

Expected: 3 `NO-ENTRY`, 22 `UNINDEXED`, no `BAD-ENTRY-FORMAT`, `0`.

- [ ] **Step 2:** Add all 19 required entries. Every Phase 1 topic with `### What would change the answer` must be linked from at least one entry.
- [ ] **Step 3:** Append `## Chapter build` to `docs/01-architecture/README.md`, last, after the scope notes.
- [ ] **Step 4: Verify.** Step 1: no `NO-ENTRY`; `UNINDEXED` only for topics without the subsection (name them in the report); `4`. Then run `topiccheck docs/01-architecture/[a-z]*.md` (only `CHECKED`), BULLETCHECK (`269`, `MATCH`), LINKCHECK (`CLEAN`), and the slug check:

```bash
find docs -name README.md -not -path 'docs/superpowers/*' -exec grep -hoP '^- \[.*\]\(\K[a-z0-9-]+\.md(?=\))' {} + | sort | uniq -d | grep . || echo UNIQUE
ls docs/01-architecture/[a-z]*.md | wc -l    # 22
```

- [ ] **Step 5: Commit** `docs(01-architecture): decision index entries and chapter build`

---

## Self-Review

| Requirement | Task |
|---|---|
| Decision check: new topic for the business-logic gap | 1, 4 |
| Overlap check: scope notes for 11 pairs plus same-phase notes | 1 |
| Find-the-bug convention | 1 (rule), 2–6 (applied) |
| Write the 22 topics | 2–6 |
| Decision index entries | 7 |
| Chapter build | 7 |
| Mapping, link and slug integrity | 1, 7 |
