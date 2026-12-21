# CLAUDE.md

## What this repository is

A personal study repository for backend engineering, worked through with AI
assistance. It contains **documentation only** — no runnable projects, no
package manifests, no build step. Code examples live inline in `.md` files as
fenced blocks.

The root `README.md` is the curriculum: twelve phases (Phase 0–11) plus six
capstone projects, 269 topic bullets, each scoped to one 30–90 minute study
session. The `docs/` tree mirrors that curriculum exactly.

This is a principles book first, and a decision handbook afterwards. It is read
one chapter (one phase) at a time, with a small build after each, and later used
as a reference when a real decision has to be made. Principles outrank code
because AI now writes much of the code: what stays with the engineer is knowing
the principles well enough to choose an architecture that fits the situation.
Every topic is therefore written to help make the decision it bears on, not only
to explain the concept.

Capstone project code lives in separate repositories. `capstones/` here holds
notes and design decisions only.

## Structure

```
docs/
  README.md                     index of phases
  decisions.md                  decision index: the handbook's way in
  00-mental-models/
  01-architecture/
  02-data/                      has subsection subfolders
  03-security/                  has subsection subfolders
  04-caching-and-performance/
  05-api-design/
  06-async-and-distributed/
  07-reliability-and-operations/
  08-infrastructure-and-delivery/
  09-testing-and-quality/
  10-scaling/
  11-advanced/
  capstones/
  superpowers/                  meta: specs and plans, not curriculum
```

Every folder has a `README.md` listing its topics as links. A link may point at
a file that does not exist yet — that is the naming contract for a topic not yet
studied, not a broken link to fix.

Each phase README gets a `## Chapter build` section when its chapter is written (see Writing a chapter).
Phases 2 and 3 use section builds instead: each subsection README ends with a `## Section build`, and the phase README has no build.

Only Phase 2 and Phase 3 nest, because only they have `###` subsections in the
root README. Do not invent subsections for the other phases.

## Filename convention

Kebab-case slug of the topic bullet, trimmed to the core concept, no number
prefix, five words or fewer.

| Bullet | Filename |
|---|---|
| How B-tree indexes work; why an index is a sorted copy with a cost | `btree-indexes.md` |
| CAP and PACELC — stated precisely, not as a slogan | `cap-and-pacelc.md` |

One bullet, one file, one folder. Before creating a topic file, check the
relevant folder README — the filename is already chosen there.

### Adding a topic

When the curriculum gains a bullet:

1. Add the bullet to the root `README.md`, under the phase it belongs to.
2. Add one link for it in exactly one folder README — the phase folder, or the
   subsection folder for Phases 2 and 3. The link text is the bullet verbatim,
   minus nothing and reworded nowhere.
3. Choose a slug that does not already exist anywhere under `docs/`. Slugs are
   globally unique, not unique per folder.

Two bullets covering adjacent ground get two files with distinct slugs that link to
each other. They are never merged. One bullet, one file, one folder — that
correspondence is what makes this tree trustworthy, and it is only as good as the
last topic added.

## Topic template

Every topic doc under a phase folder uses this frontmatter and these sections, in this order:

```markdown
---
title: <topic name>
phase: <phase folder name>
status: not-started | learning | practiced
updated: YYYY-MM-DD
---

## What it is

## Why it exists (what came before)

## Smallest example

### Find the bug

## Tradeoffs & when it's wrong

### What would change the answer

## Failure modes & operational cost

## Open questions / to verify

## Sources
```

The `### What would change the answer` subsection is conditional: include it only
if the topic bears on a decision, and delete the heading otherwise.

The `Find the bug` subsection is conditional too: include it only where a
realistic implementation can carry a subtle fault, and delete the heading
otherwise. It goes last inside `## Smallest example`. It holds a realistic
snippet with no comment, name or heading that points at the fault, followed by
one `<details><summary>Answer</summary>` block that names the fault, explains why
it is wrong, and shows the fix. The rule applies from Phase 1 onward; Phase 0
predates it and is not retrofitted.

`phase:` is the numbered phase folder — `02-data`, not `performance`. A topic inside a
Phase 2 or Phase 3 subsection adds a second field naming that subfolder:

```
phase: 02-data
section: performance
```

`Smallest example` carries Python and TypeScript/Node snippets where both apply. In Phases 2
and 3, a SQL block can be the smallest example where the concept lives in the database;
application code (driver, ORM or query-builder calls) still appears in both runtimes.

Leave a section empty rather than padding it. An empty **Tradeoffs** or **Open
questions** section is useful signal that the topic is not finished.

`### What would change the answer` goes last inside `## Tradeoffs & when it's
wrong`. It holds 3–6 bullets. Each bullet states a fact about the reader's system
and which way it points, for example: "Must a login be revocable before it
expires? If so, a JWT alone won't do: you need server-side state." Listing
factors without saying where they point is not enough. A topic that informs no
decision leaves the subsection out rather than inventing one. There is one such
block per topic, never a separate "what would change" paragraph as well.

### Tool-heavy topics

Some bullets mostly compare products. Their bullet text stays as it is, so the
slug and link contracts are untouched, but the doc is written as *how to choose a
<category>*: the properties that actually differ, the questions about the system
that decide between them, and the named tools as current examples of points in
that space. Anything version-specific goes in **Open questions / to verify**.
Categories: ORMs, migration tools, frameworks, brokers, task queues,
durable-execution engines, policy engines, identity providers, DI containers,
profilers, load-testing tools, IaC tools, PaaS options, distributed SQL, managed
databases.

## Status

`status:` in the frontmatter is the single source of truth for progress. The root
README is a curriculum outline, not a tracker — do not add checkboxes back to it.

- `not-started` — file exists as a stub only
- `learning` — being read and written up
- `practiced` — something was built with the concept

`practiced` requires having built something. Reading about a topic does not earn it.

At the end of a session, update `status` and set `updated` to today's date.

### Capstone notes

`docs/capstones/` holds notes on builds, not topics, so it uses a different shape.
Frontmatter is `phase: capstones` with the same `status:` and `updated:` fields, and
the sections are:

```
## What I built
## Design decisions and why
## What went wrong
## Measured result
## Sources
```

The project code itself lives in its own repository. What belongs here is the
reasoning and the evidence — the decisions, the failures, and the numbers.

## Decision index

`docs/decisions.md` is the way into the book when it is used as a handbook; the
phases are the way through it as a course.

- Entries are grouped under `##` theme headings (Data stores and modeling,
  Security and identity, Caching and performance, Concurrency and runtimes,
  Network and protocols, API shape, Observability, Code structure and design),
  not by phase, because a decision routinely spans several phases.
- Each entry is a decision phrased the way it arrives, as a question, followed by
  links to the topics that inform it.
- Each entry is a single list item on **one line**, with no wrapping, because
  checks read the file line by line. The question ends in `?` inside the bold:

  ```markdown
  - **N+1 queries, or one big JSONB document?** — [JSONB vs normalized columns](02-data/modeling-patterns/jsonb-vs-normalized-columns.md), [The N+1 problem](02-data/orms-and-access-layers/n-plus-one.md)
  ```

- Reuse an existing `##` heading in `docs/decisions.md` before adding a new one.
  Extend an existing entry's links rather than adding a second phrasing of the
  same question. Every topic with a `### What would change the answer`
  subsection appears in at least one entry.
- Link targets come from slugs the folder READMEs already define. Links to topics
  not yet written are allowed; that is the naming contract again.
- Version-specific claims do not go in entries.
- The index grows chapter by chapter, as each chapter's decisions are added.

## Writing a chapter

A chapter is one phase. Before writing it:

1. **Decision check.** List the real decisions the chapter should help with,
   phrased as questions. Map each to its topics. A decision with no topic gets
   one, through "Adding a topic".
2. **Overlap check.** For each topic that touches another phase's topic, decide
   the boundary and record it as a scope note in both folder READMEs, using a `>`
   blockquote that names the local slug in backticks and links the other topic.
   Cross-phase links use `Phase N — <bullet or short form>` as link text;
   same-phase links drop the prefix (see `docs/02-data/modeling-patterns/README.md`).
   Order within a README: topic list, then `>` scope notes, then the build
   (`## Chapter build`, or `## Section build` in a Phase 2/3 subsection README)
   last. A scope note added to a README that already has a build goes above it.
   Whoever writes the chapter sets the boundary, and the owner sees it when
   reviewing the chapter. There is no separate sign-off.

Then:

3. Write the topics.
4. Add the chapter's decisions to `docs/decisions.md`.
5. Write the `## Chapter build` section (for Phases 2 and 3, a `## Section build` in each
   subsection README).

### Chapter build

Each phase folder's `README.md` has a `## Chapter build` section after the topic
list. For Phases 2 and 3, each subsection README ends with a `## Section build`
instead, and the phase README has no build. A section build has the same four
fields as a chapter build. The fields are written as bold-labelled paragraphs,
not list items, in this order:

**Build:** one small project, sized to an evening or a weekend, that forces the
chapter's central decisions into code.

**Exercises:** the topics it puts into practice.

**Done when:** a concrete, checkable outcome, ideally a measurement or an
observed failure.

**Result:** `_Not built yet._` until built. Then a link to the code and a few
lines on what was decided and what surprised.

Build code lives outside this repository, like the capstones. Finishing the build
(a section build, in Phases 2 and 3) is what earns `status: practiced` for the topics
it exercised.

## How to teach here

The failure mode of AI-assisted learning is fluent summaries mistaken for
understanding. Accordingly:

- **Argue both sides of a tradeoff before recommending anything.** For any
  decision (JWTs vs sessions, ORM vs raw SQL), make the strongest case for each
  option, then name the questions about the system that decide it.
- **Failure modes and operational cost come before endorsement.** Never
  recommend a tool or pattern without stating what it costs to run and how it
  breaks.
- **Flag version-specific claims as unverified.** Library APIs, defaults, and
  flags drift. Any concrete claim about a version belongs in **Open questions /
  to verify** unless it was checked against primary docs in this session.
- **Plant the bug rather than explaining the pitfall.** Show a realistic
  implementation with a subtle fault in it and let it be found before naming it.
  Recognising a correct explanation is not the same skill as spotting a wrong
  implementation.
  Topics carry this as a `Find the bug` subsection; see the topic template.
- **Ask "what would change your answer?"** after any recommendation, so the
  conditions it depends on stay visible.
- **Quiz with scenarios, not definitions,** and do not reveal the answer until
  an answer has been committed to.
- **Say "I don't know."** A gap named is worth more than a confident paragraph.

## Conventions

- Prose in docs is plain and specific. No filler, no marketing register.
- Cite sources with links in the **Sources** section; prefer primary docs and
  papers over blog posts.
- `scratch/` is gitignored — put throwaway experiments there.
- Never add a language toolchain to this repository.
