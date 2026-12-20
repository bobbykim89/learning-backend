# Phase 4 — Caching and Performance: design

Date: 2026-12-20. Owner-approved in conversation.

## Intent

Write Phase 4 (20 topics, no subsections) as chapter content for the decision handbook. The conventions are the ones
in CLAUDE.md, [the decision handbook design](2026-12-16-decision-handbook-design.md) and the Phase 1–3 plans: the topic
template, a `Find the bug` subsection where a realistic implementation can carry a subtle fault, `What would change the
answer` where the topic bears on a decision, Python and TypeScript snippets where both apply, and one `## Chapter build`
at the end of the phase README.

The chapter's stance is the phase README's: measure before optimising, and treat every cache as a second copy of the
data whose staleness has to be paid for. Each topic is written to help decide where a cache belongs, what it may serve
stale, and whether a change made anything faster.

## Approaches

**GraphQL.** The owner's motivating case is a GraphQL content API, and standard HTTP and CDN caching assume one `GET`
URL per resource.

1. **REST first, GraphQL called out (chosen).** `http-caching` and `cdn-caching` teach with `GET` resources. Each has a
   short passage on what changes for GraphQL: queries sent as `POST` to one URL are not cached by a CDN by default,
   persisted queries sent as `GET` give the cache a key, and response-level caching is the other option. The full
   treatment stays in [Phase 5 — GraphQL in production](../../05-api-design/graphql-in-production.md), and
   resolver-level caching (DataLoader) stays in [Phase 5 — GraphQL](../../05-api-design/graphql-basics.md).
2. **GraphQL as a second running example in every caching topic.** Rejected: it duplicates Phase 5 and pushes topics
   past the length ceiling.
3. **REST only.** Rejected: it leaves the owner's case unanswered until Phase 5.

**Delivery.** Phase 4 has no subsections, so the split into PRs is a delivery choice, not a curriculum structure.

1. **Three PRs, measurement first (chosen).** The caching topics can then report hit ratio and p99 with methods the
   chapter has already written, instead of each inventing its own. Each PR is about seven topics.
2. **Two PRs of ten, in README order.** Rejected: the caching topics would come before the measuring they rely on.
3. **One PR, as Phase 1 was.** Rejected: about 7,000 lines in one review weakens the review, and one weak topic holds
   back the chapter.

Writing order is not reading order. The phase README keeps its bullet order.

## Delivery

Three PRs, each with its own plan, written in sequence:

- **A: Measuring (6).** `latency-statistics`, `queueing-theory`, `profiling`, `load-testing`,
  `common-performance-wins`, `cache-theory`. Part A also adds every scope note and the new decision-index heading.
- **B: Cache layers (7).** `cache-hierarchy`, `http-caching`, `cdn-caching`, `redis-fundamentals`,
  `redis-beyond-caching`, `in-process-caching`, `precomputation`.
- **C: Cache correctness (7).** `caching-patterns`, `cache-key-design`, `cache-invalidation`, `cache-stampede`,
  `cache-failure-patterns`, `cache-consistency`, `when-not-to-cache`. Part C also writes the `## Chapter build`.

The Part A plan is written next and committed with this design. The Part B and Part C plans are written after the part
before them merges, so they can build on what it settled.

**Decision-index entries (builder's call, settled here).** An entry is added by the part that writes the first topic it
links. It may link topics from later parts (the naming contract allows links to unwritten topics), and a later part
extends an entry's links rather than adding a second phrasing.

## Decision check

The chapter should help with these decisions. Each maps onto topics that already exist, so no topic is added.

| Decision | Topics |
|---|---|
| Which latency number goes in the target, and how is it measured? | `latency-statistics`, `load-testing`, Phase 7 `slos-and-error-budgets` |
| How busy can this service run before latency climbs? | `queueing-theory`, `load-testing`, Phase 7 `capacity-planning` |
| Where is the time going, and which tool finds it? | `profiling`, Phase 2 `finding-slow-queries`, Phase 0 `blocking-the-event-loop` |
| Open or closed workload model for this load test? | `load-testing`, `queueing-theory` |
| Is a cache worth it here at all? | `cache-theory`, `when-not-to-cache`, `common-performance-wins` |
| Where should this response be cached: browser, CDN, reverse proxy, app, or nowhere? | `cache-hierarchy`, `http-caching`, `when-not-to-cache` |
| What `Cache-Control` should this endpoint send? | `http-caching`, `cdn-caching` |
| Can a CDN cache this GraphQL API? | `cdn-caching`, `http-caching`, Phase 5 `graphql-in-production` |
| In-process cache, Redis, or both? | `in-process-caching`, `redis-fundamentals` |
| Which Redis eviction policy and memory limit? | `redis-fundamentals`, `cache-theory` |
| Redis for more than caching: counters, leaderboards, streams? | `redis-beyond-caching`, Phase 2 `datastore-families`, Phase 6 `broker-landscape` |
| Precompute, or compute on read? | `precomputation`, Phase 2 `relational-modeling`, Phase 6 `cqrs` |
| Cache-aside, read-through, write-through or write-behind? | `caching-patterns`, `cache-consistency` |
| TTL, event-driven invalidation, or versioned keys? | `cache-invalidation`, `cache-key-design` |
| How stale may this data be, and must a user see their own write? | `cache-consistency`, `cache-invalidation`, Phase 6 `consistency-models` |
| What happens when a hot key expires under load? | `cache-stampede`, `cache-failure-patterns` |

Where the decision-index wording differs from this table, each part's plan sets the exact text. Existing entries that
already link Phase 4 topics (N+1 vs JSONB, normalize vs denormalize, datastore families, version column vs `SELECT FOR
UPDATE`) are extended where a Phase 4 topic adds to them, not duplicated.

## Overlap check

Seven boundaries are already noted on both sides, from earlier phases (six notes in the Phase 4 README, one of which
covers two):

- `load-testing` ↔ Phase 9 `performance-tests-in-ci`
- `common-performance-wins` ↔ Phase 2 `n-plus-one`, and ↔ Phase 5 `graphql-basics`
- `precomputation` ↔ Phase 2 `relational-modeling`
- `profiling` ↔ Phase 2 `finding-slow-queries`
- `http-caching` ↔ Phase 2 `optimistic-vs-pessimistic-locking`
- `redis-fundamentals` ↔ Phase 2 `datastore-families`

About a dozen more need scope notes in both folder READMEs. Part A adds all of them, phase-wide; the Part A plan holds
the table of pairs and boundaries. The pairs, each slug confirmed against its folder README on 2026-12-20:

- `profiling` ↔ Phase 0 `blocking-the-event-loop`
- `common-performance-wins` ↔ Phase 0 `tcp-fundamentals`, Phase 2 `connection-pooling`
- `latency-statistics` ↔ Phase 7 `metrics`, Phase 7 `slos-and-error-budgets`
- `queueing-theory` ↔ Phase 7 `backpressure`, Phase 7 `capacity-planning`
- `redis-beyond-caching` ↔ Phase 6 `broker-landscape`, Phase 6 `distributed-locks`
- `cache-stampede` ↔ Phase 6 `distributed-locks`
- `cache-consistency` ↔ Phase 6 `consistency-models`
- `precomputation` ↔ Phase 6 `cqrs`, Phase 11 `stream-processing`
- `cache-failure-patterns` ↔ Phase 10 `sharding`
- `cdn-caching` ↔ Phase 10 `edge-compute`; `http-caching` and `cdn-caching` ↔ Phase 5 `graphql-in-production`
- `cache-hierarchy` ↔ Phase 11 `database-internals` (the buffer pool)

If the plan finds a pair whose boundary is not real once both bullets are read, it drops that note and says so in the
plan. It never adds a topic to make a pair fit (builder's call, settled here).

## Other decisions

- **Decision index heading.** No existing heading fits caching and performance decisions. Part A adds
  `## Caching and performance` to `docs/decisions.md` and to the heading list in CLAUDE.md. Questions already filed
  under another heading stay there.
- **Tool-heavy topics.** `profiling` (profilers) and `load-testing` (load-testing tools) are written as *how to choose*,
  per CLAUDE.md. Redis is a single product named by its bullet, so `redis-fundamentals` teaches Redis itself and notes
  where forks and compatible servers differ, under **Open questions / to verify**.
- **Measurements.** Performance claims rest on runs made in the scratchpad, never in the repository. Every reported
  number names the machine class, runtime and tool versions, and the workload. Numbers from a laptop are reported as
  relative (before and after on the same machine), not as capacity figures. A difference smaller than the run-to-run
  noise is reported as no difference, with the noise stated.
- **Verification environment.** Throwaway local Docker containers, started with `--rm`, published on `127.0.0.1` only,
  with fake credentials, as in Phases 2 and 3. Likely images: Redis, Varnish or nginx as a stand-in for a CDN and
  reverse proxy, PostgreSQL for precomputation, k6 and Locust. Profilers that need `ptrace` run inside a throwaway
  container granted that capability, never against the owner's processes.
- **Shared reference workload (builder's call, settled here).** Part A defines one reference service and workload
  that Parts B and C reuse: an article-read endpoint over PostgreSQL in both runtimes, a fixed dataset size, a
  key-popularity distribution with a stated skew, and an open-model arrival rate. It also fixes how noise is reported
  (repeated runs, the spread stated next to each number). The definition lives in the Part A plan's Global
  Constraints and is copied into the Part B and C plans, because scratch code does not survive between sessions.
- **Version checks.** Tool versions and flags (k6, Locust, `py-spy`, clinic.js, Redis, Varnish or nginx) are checked
  against primary documentation during the task, or by running the tool. Anything not checked goes under **Open
  questions / to verify**.
- **Load generation.** Load tests and stampede demonstrations target only servers the task started on `127.0.0.1`.
  Nothing is load-tested that the task did not start.
- **What can't be run here.** A real CDN (purge APIs, surrogate keys, vendor support for `stale-while-revalidate`) and
  managed Redis services are cited from their documentation and marked unverified. The local stand-in shows the HTTP
  semantics; it does not stand for a vendor's behaviour.

## Chapter build (direction for Part C)

One build, sized to a weekend, that forces the chapter's central decisions into numbers: take a slow article-read
endpoint, measure it first (an open-model load test giving p50/p95/p99, and a profile naming the hot path), then add
HTTP caching behind a local reverse proxy and a Redis cache-aside layer, one at a time, measuring after each. Then
expire a hot key under load to reproduce a stampede, fix it, and measure how stale a read can be after an edit. The
**Done when** should require a before-and-after table, a reproduced and fixed stampede, and a measured staleness
checked against a stated budget. The Part C plan sets the exact text.

## Non-goals

- No new topics.
- No change to Phase 0–3 topics beyond scope notes and decision-index links.
- No subsections in Phase 4, and no section builds.
- No toolchain in the repository.
