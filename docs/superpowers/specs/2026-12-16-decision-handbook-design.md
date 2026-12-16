# Decision Handbook Revision — Design

**Date:** 2026-12-16
**Status:** Approved (amended the same day: §6 gained two database topics at the owner's request)

## Intent

The repository becomes a small book on backend engineering principles that
doubles as a handbook for making decisions.

The owner's reasoning: with AI-assisted coding now common, writing code matters
less than knowing the principles well enough to choose an efficient
architecture for the situation. Early API work was wiring things up the way the
textbook showed. Real work turned out to be a stream of tradeoff calls. The
triggering example: redesigning a GraphQL content API meant weighing N+1
queries against reading large JSONB documents, without enough background to
contribute.

The book is used two ways:

1. **Learning, now.** Read a chapter (one phase), then build something small
   with it. Chapters are written in curriculum order, and the order is not
   changed to suit the current project: the goal is a solid foundation. The
   root README's existing reading guidance (phases 3–5 can be interleaved once
   Phase 2 is solid) stays.
2. **Reference, later.** Mostly for *making a decision being faced*, partly
   for understanding how something works.

## Goals

- Every topic helps the reader make the decision it bears on, not only
  understand the concept.
- A reader with a decision in mind ("N+1 or one big JSONB blob?") can find the
  relevant topics without knowing which phase they sit in.
- Each chapter ends with a small build that earns `status: practiced`.
- Fix known problems in the curriculum once, before writing Phase 1.

## Non-goals

- Renumbering or reordering phase folders.
- Merging topics. CLAUDE.md's rule stands: two adjacent bullets get two files
  that cross-link.
- Rewriting the 17 Phase 0 topic bodies.
- Writing Phase 1. That is the first chapter written under the new process,
  and it gets its own plan.
- Changing the capstones.

## Anti-goals

This revision fails, even if every file is in place, if any of these happen:

- Topics read fluently but a reader still can't say what to choose and why.
- Topics turn into tool catalogs that go stale within a year.
- The one-bullet, one-file, one-folder mapping between the root README and
  `docs/` breaks.

## Constraints

- Everything in CLAUDE.md still applies unless this document changes it:
  docs only, no toolchain, slugs globally unique, link text in folder READMEs
  copied verbatim from the bullet, `status:` in frontmatter is the only
  progress tracker.
- Existing topic docs must stay valid under the revised template. No change
  may rename or reorder a template section.

## Approaches considered

| Approach | Tradeoff | Outcome |
|---|---|---|
| A. Revise conventions and outline, bring all of Phase 0 up to the new format, then write Phase 1 | Consistent from page one; heavy rework of the chapter that gains least, since Phase 0 is mostly about how things work | Rejected |
| **B. Revise conventions and outline once, light pass on Phase 0, then a decision check at the start of every chapter** | Known problems that cut across chapters get fixed once; gaps get caught chapter by chapter, where it's cheapest; Phase 0 reads a little differently from later chapters | **Chosen by the owner** |
| C. Start Phase 1 now and change conventions as needed | New writing starts fastest; known problems get fixed piecemeal and the format drifts across chapters | Rejected |

## Design

### 1. Decision-focused topics (template change)

The section list and order stay as they are. One addition: inside
`## Tradeoffs & when it's wrong`, a topic that bears on a decision ends with:

```markdown
### What would change the answer

- <a fact about the reader's system, and which way each value of it points>
```

The heading reuses wording already in place. CLAUDE.md's teaching rules say to
ask "what would change your answer?", and 15 of the 17 Phase 0 topics already
end their tradeoffs section with a paragraph that starts "What would change
the answer/these/the choice: …". The subsection formalizes that paragraph. It
is not a second block next to it.

Each bullet names a fact about the system and the choice it implies, e.g.
"Must a login be revocable before it expires? If so, a JWT alone won't do: you
need server-side state." Three to six bullets. Listing factors without saying
which way they point is not enough: the reader must be able to apply each
bullet to their own system. A topic that informs no decision leaves the
subsection out, rather than inventing one.

### 2. Tool-heavy topics are written as "how to choose"

Some bullets mostly compare products: ORMs, migration tools, frameworks,
brokers, task queues, durable-execution engines, policy engines, identity
providers, DI containers, profilers, load-testing tools, IaC tools, PaaS
options, distributed SQL. Their bullet text stays as is, so the slug and link
contracts are untouched. The doc is written as *how to choose a <category>*:

- the properties that actually differ, and the questions about the system that
  decide between them;
- the named tools as current examples of points in that space;
- anything version-specific in **Open questions / to verify**, as CLAUDE.md
  already requires.

### 3. Decision index

A new file, `docs/decisions.md`, is the way into the book when it's used as a
handbook. The phases remain the way through it as a course.

- Entries are grouped by theme (e.g. *Data modeling*, *Querying*,
  *Consistency*, *API shape*, *Identity and access*, *Caching*, *Async work*,
  *Reliability*, *Delivery*, *Testing*, *Scaling*), not by phase. A decision
  routinely spans several phases.
- Each entry is a decision phrased the way it arrives, as a question, followed
  by links to the topics that inform it:

  ```markdown
  - **N+1 queries, or one big JSONB document?** —
    [JSONB vs normalized columns](02-data/modeling-patterns/jsonb-vs-normalized-columns.md),
    [The N+1 problem](02-data/orms-and-access-layers/n-plus-one.md),
    [Denormalized read models](04-caching-and-performance/precomputation.md),
    [GraphQL and DataLoader](05-api-design/graphql-basics.md)
  ```

  Link targets come from the slugs the folder READMEs already define.
- Links may point to topics not yet written. That is the existing naming
  contract, not a broken link.
- The index grows chapter by chapter. It starts with Phase 0's decisions and
  the N+1/JSONB entry.
- Linked from `docs/README.md` and from the root README's "How to use this".

### 4. Chapter build

Each phase folder's `README.md` gets a `## Chapter build` section after the
topic list. For Phases 2 and 3 it goes in the phase README, not the subsection
READMEs. It contains:

- **Build:** one small project, sized to an evening or a weekend, that forces
  the chapter's central decisions into code.
- **Exercises:** the topics it puts into practice.
- **Done when:** a concrete, checkable outcome, ideally a measurement or an
  observed failure.
- **Result:** empty until built. Then a link to the code (which lives outside
  this repository, like the capstones) and a few lines on what was decided and
  what surprised.

Completing the build is what earns `status: practiced` for the topics it
exercised, consistent with the existing rule.

### 5. Per-chapter workflow (added to CLAUDE.md)

Before writing a chapter:

1. **Decision check.** List the real decisions the chapter should help with,
   phrased as questions. Map each to its topics. A decision with no topic gets
   one, through the existing "Adding a topic" procedure.
2. **Overlap check.** For each topic that touches another phase's topic,
   decide the boundary and record it as a scope note in both folder READMEs.
   Whoever writes the chapter sets it, and the owner sees it when reviewing the
   chapter. No separate sign-off. Use
   the existing `>` blockquote form (see the idempotency notes in
   `02-data/modeling-patterns/README.md` and `05-api-design/README.md`).

Then:

3. Write the topics.
4. Add the chapter's decisions to `docs/decisions.md`.
5. Write the `## Chapter build` section.

### 6. Curriculum fixes (one pass, now)

**New topics.** Three bullets join the curriculum.

*1. JSONB vs normalized columns.* Add to Phase 2 → Modeling patterns, as the last item:

- Bullet: `Documents in a relational database: JSONB vs normalized columns`
- Slug: `jsonb-vs-normalized-columns.md` (confirmed unused under `docs/`)
- Scope notes, both directions, with these boundaries:

| Other topic | Boundary |
|---|---|
| `relational-fundamentals/data-types.md` | data-types: what JSONB is and how it behaves as a column type (operators, indexing with GIN). The new topic: when to store a document instead of normalized tables, and what it costs (whole-value rewrites on update, large values stored out of line, no per-field planner statistics, constraints that can't be expressed) |
| `relational-fundamentals/relational-modeling.md` | relational-modeling: normalization and denormalization in general. The new topic: the specific denormalization of nesting a document inside a row |
| `orms-and-access-layers/n-plus-one.md` | n-plus-one: detecting N+1 and fixing it with eager loading. The new topic: the modeling alternative, nesting the data so there is nothing to join, and when that beats batching |
| `05-api-design/graphql-basics.md` | graphql-basics: resolver-level N+1 and DataLoader. The new topic: the storage shape those resolvers read from |

The version-specific details in the first row (Postgres's out-of-line storage
threshold, update behavior) go in the new topic's **Open questions / to
verify** until checked against the Postgres docs.

*2. What a relational database does.* Add to Phase 2 → Relational fundamentals,
as the **first** item, because the rest of Phase 2 builds on it:

- Bullet: `What a relational database does for you: the relational model, declarative SQL, and the DBMS's job`
- Slug: `what-a-database-does.md` (confirmed unused)
- Scope notes, both directions:

| Other topic | Boundary |
|---|---|
| `02-data/beyond-relational/when-not-relational.md` | what-a-database-does: what the relational model and a DBMS give you (declarative queries, a planner, transactions, constraints, concurrent access). when-not-relational: when those guarantees aren't worth their cost |
| `11-advanced/database-internals.md` | what-a-database-does: the DBMS's responsibilities as a user sees them. database-internals: how storage, WAL and the buffer pool deliver them |

*3. Managed relational databases.* Add to Phase 8, directly after the
`Simpler alternatives: ECS/Fargate, …` bullet. The choice is about operations
(backups, failover, storage scaling, cost, lock-in), not the data model, so it
sits with infrastructure. The decision index makes it findable from the database
question.

- Bullet: `Managed relational databases: self-hosted Postgres vs RDS vs Aurora — what you buy and what it costs`
- Slug: `managed-databases.md` (confirmed unused)
- Written under §2's "how to choose" rule; the products are examples.
- Scope notes, both directions:

| Other topic | Boundary |
|---|---|
| `10-scaling/distributed-sql.md` | managed-databases: hosting and operating a single-primary relational database. distributed-sql: databases that spread writes or storage across nodes to scale (Aurora appears in both, from these two angles) |
| `07-reliability-and-operations/backups.md` | managed-databases: which backup and recovery features a managed offering includes and what they cost. backups: backup strategy and restore testing, whoever runs the database |

**Overlap scope notes.** Pairs that cover adjacent ground get `>` scope notes
in both folder READMEs, the way idempotency already does:

| Pair | Boundary |
|---|---|
| Structured logging: Phase 0 `structured-logging-basics` ↔ Phase 7 `logging-in-production` | Phase 0: why structure, and the shape of a log line. Phase 7: correlation, sampling, levels, cost at scale |
| Node event loop: Phase 0 `node-execution-model` ↔ Phase 11 `node-internals` | Phase 0: the model you need to write correct code. Phase 11: phase-level internals, streams, backpressure |
| Python async: Phase 0 `python-execution-model` ↔ Phase 11 `python-async-internals` | Same split as Node |
| Contract testing: Phase 5 `openapi-first-design` ↔ Phase 9 `contract-testing` | Phase 5: designing the contract. Phase 9: verifying it between services |
| Load testing: Phase 4 `load-testing` ↔ Phase 9 `performance-tests-in-ci` | Phase 4: modeling workloads and reading results. Phase 9: running them in the pipeline |
| N+1: Phase 2 `n-plus-one` ↔ Phase 5 `graphql-basics` ↔ Phase 4 `common-performance-wins` | n-plus-one: the problem and ORM-level fixes. graphql-basics: why resolvers cause it, and DataLoader. common-performance-wins: N+1 as one item on a checklist, linking to the other two |
| Schema evolution: Phase 0 `serialization-formats` ↔ Phase 5 `grpc-and-protobuf` | Phase 0: compatibility rules across formats. Phase 5: applying them to a live RPC API |
| Idempotent methods: Phase 0 `http-semantics` ↔ Phase 5 `api-idempotency` | Phase 0: what the HTTP spec says idempotent means. Phase 5: making an unsafe method idempotent with keys |
| Rate limiting: Phase 3 `rate-limiting-as-security` ↔ Phase 10 `rate-limiting-algorithms`, `distributed-rate-limiting` | Already cross-linked both ways; no change |

Idempotency storage vs contract (Phase 2 ↔ Phase 5) is already done.

This table is the complete list for this pass. It is not a sweep of all
bullets: other overlaps get caught by the overlap check at the start of each
chapter (§5).

**Testing pairs with Phase 1.** Phase 1's case for dependency injection rests
on testability, and the first five Phase 9 topics (strategy, test doubles,
unit testing, integration testing, database testing) are what make that case
concrete. Add a reading note in three places: the root README "How to use
this", `docs/01-architecture/README.md`, and `docs/09-testing-and-quality/README.md`.
It says these five Phase 9 topics can be read alongside Phase 1. Folders and
numbering are unchanged.

### 7. Phase 0 light pass

For each of the 17 Phase 0 topics:

- **Where a "What would change …" paragraph exists** (15 topics): put the
  `### What would change the answer` heading above it, splitting it off the
  preceding paragraph where it begins mid-paragraph (`python-execution-model`,
  `tls-fundamentals`). Where the paragraph only lists factors, rewrite it as
  bullets that say which way each factor points (§1). Its content stays; only
  its form changes.
- **Where none exists** (`structured-logging-basics`, `tcp-fundamentals`):
  add the subsection only if the topic really bears on a decision.
  `structured-logging-basics` likely does (log format and what to put in
  every line); `tcp-fundamentals` may not.
- Set `updated:` to the edit date. `status:` stays `learning`.
- No other body changes.

Then add Phase 0's entries to `docs/decisions.md`, and a `## Chapter build`
section to `docs/00-mental-models/README.md`.

### 8. Convention updates

- **CLAUDE.md:** state the book/handbook purpose and the decision focus under
  "What this repository is"; add `### What would change the answer` to the
  template and its rule; add the "how to choose" rule for tool-heavy topics;
  add the decision index and the chapter build to Structure; add the
  per-chapter workflow.
- **Root README "How to use this":** read a chapter, do its chapter build;
  `docs/decisions.md` for when you're facing a decision; the testing note.
  The existing "phases 3–5 can be interleaved" sentence stays.
- **Root README "Track it":** add that a chapter's build is the usual way to
  earn `status: practiced`. The existing rule stays.
- **`docs/README.md`:** link the decision index.

## Left to the builder

- Whether `tcp-fundamentals` earns a "What would change the answer"
  subsection.
- The exact theme names in `docs/decisions.md`.
- The Phase 0 chapter build. It should exercise the execution-model chain,
  e.g. a small server that blocks its event loop under load, measured, then
  fixed, in Python and Node.
- The wording of scope notes and of the new CLAUDE.md sections, in the
  repository's plain register.

## Verification

- Every folder README link's text matches its root README bullet verbatim
  (including the three new bullets).
- No slug appears twice under `docs/`.
- Every link to an *existing* file resolves. Links to unwritten topics match
  a slug defined in some folder README.
- Every pair in §6's tables has scope notes in both directions.
- No Phase 0 topic has both a "What would change …" paragraph and a separate
  subsection: each has exactly one, or none.
- All 17 Phase 0 topics still have the seven template sections in order.
