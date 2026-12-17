# Phase 2 — Data: design

Date: 2026-12-16. Owner-approved in conversation.

## Intent

Write Phase 2 (44 topics in seven sections) as chapter content for the decision handbook. The conventions are the ones in
[the decision handbook design](2026-12-16-decision-handbook-design.md) and CLAUDE.md, with the one change below. Phase 2
is the area behind the owner's motivating case: redesigning a GraphQL content API around table design, querying, N+1
and large JSONB documents.

## The change: one build per section

The current rule puts one `## Chapter build` in each phase README. Phase 2 has 44 topics, so that rule would mean about
44 study sessions before anything is built. The owner reads a chapter and then builds something small, and wants to
keep that rhythm.

**Approaches considered**

1. **One build at the end (the current rule).** It keeps a single convention for every phase. But the build either
   becomes large or touches each topic shallowly, and the gap between reading and building is long.
2. **One build per section (chosen).** Seven small builds, each placed after the 5–7 topics of its section. Phases 2
   and 3 are the only phases whose sections are real subsections with their own folders, so each build lives in its
   subsection README. The cost is two conventions instead of one.
3. **Builds grouping two or three sections.** This was rejected, because it would invent groupings that the curriculum
   does not have.

**Decision.** For Phases 2 and 3, each subsection README ends with a `## Section build`. It has the same four fields as
a chapter build. The phase README has no build of its own. Every other phase is unchanged.

## Other decisions

- **Decision check.** About 25 decisions map onto existing topics. No gap needs a new topic. Queues on `SKIP LOCKED`,
  pagination, partitioning and materialized views belong to Phases 6, 5, 10 and 4.
- **Overlap check.** About 24 pairs need scope notes. The plan for Part A adds all of them, phase-wide.
- **Snippets.** Many Phase 2 topics live in the database, so for those topics a SQL snippet is the smallest example.
  When a topic shows application code (driver, ORM or query-builder calls), that code comes in both Python and
  TypeScript.
- **Verification.** SQL is checked against a throwaway local PostgreSQL 18 cluster in scratch, never in the repo.
  "Checked" claims name the version. Behaviour that differs by version, or that is unverified, goes under
  **Open questions / to verify**.
- **Delivery.** Phase 2 ships as four PRs, each with its own plan, written in sequence:
  - A: Relational fundamentals and Performance (13 topics)
  - B: Transactions and concurrency, ORMs and access layers (13)
  - C: Schema evolution and Modeling patterns (11)
  - D: Beyond relational (7)

  Part A also carries the phase-wide convention change, all the scope notes, and four leftover Phase 1 wording fixes.

## Non-goals

- No change to Phase 0 or Phase 1 builds.
- No new topics.
- No toolchain in the repository.
