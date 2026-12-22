# Phase 4, Part B — Cache layers: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write the cache-layers part of Phase 4 as handbook content: seven topics, each measured on Part A's reference workload, and the decision entries they start.

**Architecture:**
- Tasks 1–3 write six topics in three batches, one per piece of infrastructure, so each batch stands up one kind of cache:
  - Task 1: the HTTP layer (`http-caching`, `cdn-caching`), with a local Varnish as the shared-cache stand-in and headless Chromium as the private cache;
  - Task 2: Redis (`redis-fundamentals`, `redis-beyond-caching`);
  - Task 3: the application and the database (`in-process-caching`, `precomputation`).
- Task 4 writes `cache-hierarchy`. It rebuilds every layer from the recipes Tasks 1–3 leave behind and measures them side by side in one session.
- Task 5 adds seven decision entries under `## Caching and performance`, extends one existing entry, and verifies the tree.
- Part A added every Phase 4 scope note, so Part B changes no folder README. Part C writes the chapter build.

**Tech Stack:**
- The repository is Markdown only. Checks use `grep`, `awk`, `find`, `diff` and `git`.
- Application snippets are type-checked and run in the scratchpad: FastAPI on Uvicorn and Express 5 on Node 24, as in Part A.
- Throwaway local containers: PostgreSQL (`postgres:18.7`, in the local store), Redis and Varnish (official images, pulled by an exact tag, see `CONTAINER`). Load comes from k6 (`LOAD`). A browser check uses headless Chromium with a fresh scratch profile (`BROWSER`).
- No scripts or toolchain files are added to the repository.

**Spec:** [docs/superpowers/specs/2026-12-20-phase-4-caching-and-performance-design.md](../specs/2026-12-20-phase-4-caching-and-performance-design.md). This plan carries over the checks, constraints and reference workload of the [Part A plan](2026-12-20-phase-4a-measuring.md). It also carries over what Part A's reviews corrected, which the merged Part A topics now state.

## Testing Adaptation

Each task runs its checks first and sees them fail. It then makes the change, re-runs the checks and sees them pass, and commits. Run every command from `/mnt/projects/learn-backend`.

**`BULLETCHECK`**, **`LINKCHECK`** and **`topiccheck FILES…`** are unchanged from the Part A plan; copy them from its Testing Adaptation section. Expected outputs: `269` and `MATCH`; `CLEAN`; `CHECKED` and nothing else.

A k6 script is a `javascript` block and counts with TypeScript. VCL, Redis commands and shell go in `text` or `bash` blocks and count as neither. SQL counts as a database snippet, as in Phase 2.

**`MEASURE`:** Part A's rule, with what its reviews added.
- Every number comes from a run in the scratchpad against the reference workload, or from a simulation with a fixed seed. The report records the command, the raw output file and the statistic taken from it. Count from the output; never estimate. Save the output of every inline computation too.
- Each data point is 3 runs of 30 s after a 10 s warm-up that is discarded. Report the median of the three and their min–max spread. A difference is real only if the spreads do not overlap; otherwise write "no difference measured" and give both spreads.
- Every scenario reaches steady state inside the warm-up: no users or requests that all start at once inside the measured window.
- A comparison uses runs interleaved in one session. Part A measured drift between sessions larger than the spread within one (400 req/s: 9.76–11.13 ms in one session against 11.70–12.90 ms in another). A table that mixes sessions says so.
- Before a comparison, check the generator: its CPU use, and k6's `dropped_iterations`, which must be 0. Also check that in-flight requests, and the p99 per third of the window, are not rising: a run can pass the clean-run test while its queue grows.
- Percentiles use nearest rank with an integer rank, as `latency-statistics` does. A float `ceil(p / 100 * n)` picks the wrong rank at p99.9.
- **Cache state.** Every cached measurement says whether the cache was cold or warm, how it was warmed, and over which requests the hit ratio was counted. The hit ratio is read both from the cache's own counters (Varnish `varnishstat`, Redis `INFO stats`, the in-process cache's counters) and from the client's side, and the two are reconciled in the report.
- A cause is stated only when established; otherwise write "consistent with …, cause not established".
- Numbers are relative (before and after on this machine), never a capacity figure for other hardware. A claim that cannot be measured here goes in **Open questions / to verify** with its source.

**`CONTAINER`:**
- Throwaway local containers named `lb4b-<task>-<service>` (for example `lb4b-t2-redis`), started with `--rm`, ports published on `127.0.0.1` only and on a random host port (`-p 127.0.0.1::6379`), read with `docker port`. The owner runs services on host ports 5432 and 8080: never connect to either, and never rely on a default port.
- Images:
  - `postgres:18.7` is in the local store.
  - Redis and Varnish come from Docker's official images (`redis`, `varnish`), pulled once by an exact version tag, never `latest`. Task 1 pulls Varnish and Task 2 pulls Redis. Later tasks reuse the same tag. The report records each tag and digest.
  - Pull nothing else. Pulled images stay in the store for Part C; the controller offers their removal to the owner when Phase 4 is done.
- Made-up credentials, `example-only-…`, never reused. Redis runs with `--requirepass` set to one.
- Redis persistence is off (`--save "" --appendonly no`) unless the topic measures persistence. `maxmemory` and `maxmemory-policy` are always set explicitly.
- Docker Desktop runs containers in a VM. `--cpuset-cpus` pins VM vCPUs, and bind mounts from the scratchpad are refused: copy files in with `docker cp`. Never change Docker's file-sharing settings.
- No `--privileged`, `--pid=host`, `--network=host` or `--userns=host`, and no Docker socket.
- Stop and remove the task's containers and networks when the task ends. Never stop, remove, prune, inspect, exec into or run a container, network or image the task did not create.

**`LOAD`:**
- Load goes only to servers the task started, on `127.0.0.1` or on a Docker network the task created.
- k6 is the checksum-verified v2.4.0 binary already in the scratchpad (`<scratchpad>/lb4a-ref/`). Run it with `--no-usage-report` and no cloud output.
- CPU split, as Part A ran it: the service on host CPUs 0,1,8,9 (`taskset`); PostgreSQL on `--cpuset-cpus 2,3,10,11`; the generator on host CPUs 4–7,12–15. Redis and Varnish share PostgreSQL's vCPUs, or get their own if the task can show the split. The report states the split.
- Stop only processes the task started, by PID or exact command-line pattern. A broad `pgrep` once matched the owner's editor processes.

**`BROWSER`:** private-cache behaviour is checked with headless Chromium, using a fresh profile directory in the scratchpad that is deleted afterwards, against the task's own services only. Never use or read the owner's browser profiles.

## Global Constraints

- **Docs only.** No `package.json`, `pyproject.toml`, lockfile, `Dockerfile`, VCL file, k6 script or any other script goes in the repository. Code shown in a topic stays inside a fenced block.
- **Frontmatter.** Every topic follows the CLAUDE.md template: `phase: 04-caching-and-performance`, no `section:` field, `status: learning` (never `practiced`), and `updated:` set to the date the topic is written.
- **The reference workload.** This is copied from the Part A plan and is unchanged. [Load testing](../../04-caching-and-performance/load-testing.md) describes it in prose; topics link that description rather than restating it.
  - Data: PostgreSQL 18.7.
    - Tables: `authors(id bigint primary key, display_name text not null)` and `articles(id bigint primary key, author_id bigint not null references authors, slug text unique not null, title text not null, body_md text not null, updated_at timestamptz not null)`.
    - Rows: 1,000 authors and 100,000 articles, with Markdown bodies of 2–8 KiB, generated from seed `42`.
  - Endpoint: `GET /articles/{id}` answers `200` with JSON `{id, slug, title, author, html, updated_at}`.
    - `author` is the display name.
    - `html` is `body_md` rendered by `markdown-it-py` (Python) or `markdown-it` (Node), both in CommonMark mode.
    - An ID that is unknown, or is not a positive integer in `bigint` range, answers `404` with `{"error":"not_found"}`, identically in both runtimes.
  - Servers: FastAPI on Uvicorn with one worker process and a `psycopg_pool` async pool of 10; Express 5 on Node 24, one process, a `pg` `Pool` with `max: 10`. Both are bound to `127.0.0.1`.
  - Key popularity: Zipf with exponent `s = 1.0` over the 100,000 IDs. Ranks are mapped to IDs by a permutation from seed `7`, so popular IDs are not the low ones. A request stream of 1,000,000 IDs is generated once from seed `11` and replayed, so runs and simulations see the same keys.
  - Load: open model, k6's `constant-arrival-rate` executor.
  - Saturation reference values: Python 440 req/s and Node 3,000 req/s, measured on this machine.
    - These are clean-run thresholds from one session. They are reference points, not ceilings or safe rates: a later sweep passed the same clean-run test at 484 req/s while its queue grew.
    - State uncached rates as fractions of these values. A cached service may run above 100%; say so when it does.
  - The build recipe is `<scratchpad>/lb4a-ref/RUN.md`, with its seed and stream scripts, start scripts and `run.sh`. If a reboot has cleared the scratchpad, rebuild the workload from this definition and `load-testing`'s prose. Then verify the checksum RUN.md recorded (`100000|632642a3e6902800f34109fe4254e49a`), and the stream's rank-1 ID (26568) and distinct-ID count (80,808).
  - Never modify Part A's files in `lb4a-ref/`. Add new scripts beside them and new outputs under `lb4a-ref/runs/` with a `B<task>` prefix, or keep them in the task's own `<scratchpad>/lb4b-t<N>/`. Use your own PID and log paths.
- **Each layer's recipe.** Tasks 1–3 each leave `<scratchpad>/lb4b-t<N>/RUN.md`: the exact commands to start that task's layer (image tag, flags, config, client settings) in front of the reference service, and to read its hit counters. Task 4 rebuilds the layers from these files.
- **What would change the answer.** All seven topics carry it, as the last item in `## Tradeoffs & when it's wrong`, with 3–6 bullets. Each bullet states a fact about the reader's system and the direction it points, for both answers to the question it asks.
- **Find the bug.** `### Find the bug` is the last item inside `## Smallest example`, and appears only where a realistic implementation carries a subtle fault.
  - No comment, name or heading points at the fault, and no prose anywhere in the topic explains its mechanism first.
  - It has exactly one intended fault, and it also follows the topic's own rules elsewhere (warm-up, cache state, explicit defaults), so a reader cannot fairly name a second one.
  - One `<details><summary>Answer</summary>` block follows. It names the fault, explains why it is wrong, and shows the fix. The fixed code works when substituted into the snippet.
  - The fault and the fix are both shown with `MEASURE` (a wrong number against the right one) or by running the code.
- **Find-the-bug balance.** Within each batch, at least as many exercises are in TypeScript (k6 JavaScript counts) as in Python. Across Part B, at least two are in Python.
- **Snippets.** Application code comes in both Python and TypeScript, and the two versions do the same thing:
  - on malformed input;
  - on every exit path (a timeout or thrown error releases its connection or timer);
  - where a library default differs between runtimes. Set it explicitly in both: Express's default `ETag` against FastAPI's none, client connect and command timeouts, reconnect and retry behaviour, cache sizes and TTLs;
  - in any test, with its assertion.

  Default libraries: those of Part A, plus `redis` (redis-py, asyncio API) and `redis` (node-redis) for Redis, and `cachetools` and `lru-cache` for in-process caches. A topic that uses another library says why.
- **Verified libraries and tools.** Snippets are type-checked (`mypy --strict`, `tsc --strict`) and run against the versions installed in the scratchpad. The report names each library, tool and image with its version.
- **Behaviour from memory goes in Open questions.** A behaviour not checked by running it, including one named only in prose, goes in **Open questions / to verify**. This covers:
  - Varnish's handling of `Cache-Control`, `s-maxage`, `stale-while-revalidate` and grace;
  - Chromium's heuristic freshness;
  - Redis eviction sampling (`maxmemory-samples`), lazy and active expiry, and what `maxmemory` counts;
  - client reconnect defaults;
  - `REFRESH MATERIALIZED VIEW CONCURRENTLY` locking;
  - every CDN vendor's behaviour.

  Vendors and managed Redis services are docs-only and cited from their documentation. The local stand-in shows HTTP semantics, not a vendor's behaviour.
- **Observed numbers.** Every timing, count, rate or size matches an observed run (`MEASURE`), and the code shown is the code that produced it. A timing states the machine (AMD Ryzen 7 5800X, 16 logical CPUs, Docker Desktop VM), the runtime version, rate, sample count and statistic.
- **Models, stated with their assumptions.** A hit ratio predicted from `cache-theory`'s miss-ratio curve, or a cost from `h × hit cost + (1 − h) × miss cost`, is set against a measured result. The topic says where the cache departs from the model. Redis's sampled LRU is not exact LRU; N per-instance caches are not one cache of N times the size.
- **One meaning per term.** Use the terms Part A owns, unchanged:
  - "latency", "percentile" and "tail latency" (`latency-statistics`);
  - "arrival rate", "throughput", "service time", "wait time" and "utilization" (`queueing-theory`);
  - "open model", "closed model" and "coordinated omission" (`load-testing`);
  - "sampling profiler", "deterministic profiler", "wall-clock time" and "CPU time" (`profiling`);
  - "hit ratio", "byte hit ratio", "working set" and "miss cost" (`cache-theory`).

  Part B defines, once each:
  - "fresh", "stale", "validator", "revalidation", "shared cache" and "private cache": `http-caching`;
  - "purge" and "stale serving": `cdn-caching`;
  - "expiration" against "eviction": `redis-fundamentals`;
  - "per-instance cache": `in-process-caching`;
  - "materialized view", "rollup" and "read model": `precomputation`;
  - "cache layer": `cache-hierarchy`.

  "Invalidation", "cache key", "staleness budget" and the pattern names (cache-aside and the rest) belong to Part C's topics. Part B links them rather than defining them.
- **One value per shared fact.** The reference workload's values, the saturation values with their caveat, the Zipf shares and the image tags are stated identically wherever they appear.
- **Argue both sides before recommending.** `## Tradeoffs` makes the strongest case for each option before any recommendation:
  - for caching at the edge as well as only at the origin;
  - for a long `max-age` as well as `no-cache` with a validator;
  - for Redis as well as an in-process cache;
  - for Redis as a primary store for a structure as well as keeping it in PostgreSQL;
  - for precomputing as well as computing on read.

  No tool or pattern is endorsed without its operating cost and failure modes.
- **Cross-link, don't duplicate.** A concept owned by another topic gets a link and at most one sentence. Ownership follows the bullets and the scope notes in the Phase 4 README. In particular:
  - Where reads and writes go (cache-aside and the rest) is Part C's `caching-patterns`.
  - Key design is `cache-key-design`.
  - When entries die is `cache-invalidation`.
  - Stampedes are `cache-stampede`.
  - Hot keys, negative caching and sharding are `cache-failure-patterns`.
  - Staleness budgets and read-your-own-writes are `cache-consistency`.
  - Not caching is `when-not-to-cache`.
  - GraphQL caching in full is Phase 5's `graphql-in-production`.
  - Edge logic is Phase 10's `edge-compute`.
  - Choosing a broker is Phase 6's `broker-landscape`.
  - How the buffer pool works is Phase 11's `database-internals`.
  - Instance state is Phase 10's `statelessness`.
  - Read models as architecture are Phase 6's `cqrs`.
  - Stream-maintained views are Phase 11's `stream-processing`.
  - Denormalization as schema design is Phase 2's `relational-modeling`.
  - Datastore families are Phase 2's `datastore-families`.
- **Sources.** Prefer primary sources:
  - RFC 9111 (HTTP Caching), RFC 9110 (semantics, conditional requests), RFC 5861 (`stale-while-revalidate`, `stale-if-error`), RFC 8246 (`immutable`);
  - the Varnish, Redis and PostgreSQL documentation (eviction, expiry, data types, streams, scripting, pipelining; materialized views, `pg_buffercache`);
  - Flajolet et al. (2007), "HyperLogLog";
  - CDN vendor documentation, labelled as vendor behaviour and unverified here.

  Blog posts only where no primary source covers the point, labelled as such.
- **Length.** Roughly 180–300 lines per topic, hard ceiling 370, aim at most 330.
- **No README changes.** No folder README, and no root README, is changed. If a topic's coverage no longer matches its scope note, the report says so; the final review decides.

## Review Focus

1. **A cache measured in a state nobody states.**
   - A warm cache reported as typical, or a cold start inside the measured window.
   - A hit ratio counted over requests that bypass the cache.
   - A cache warmed with the same stream it is measured on, without saying so.
   - Counters reset at the wrong moment.

   Reviewers recompute one hit ratio per topic from the raw counters.
2. **A response cached where it must not be.**
   - A personalised or authenticated response stored by a shared cache (missing `private`, or `Vary` on the wrong header).
   - A `Vary` that splits the key into thousands of variants.
   - A `404` or error response cached with the success lifetime.
   - `no-cache` read as "do not store".

   Each claim is shown with a request against Varnish or Chromium.
3. **Behaviour stated from memory.**
   - How Varnish maps `Cache-Control` and `stale-while-revalidate` to TTL and grace.
   - Whether Express sends a weak `ETag` by default.
   - Redis's approximated LRU and LFU, `maxmemory` accounting, lazy expiry.
   - Client reconnect and timeout defaults.
   - `REFRESH MATERIALIZED VIEW CONCURRENTLY` needing a unique index.

   Each is checked and labelled with its version, or flagged.
4. **Staleness or drift claimed but not measured.** A layer said to add "up to N seconds" of staleness without a run that measures the window. Per-instance caches said to diverge without two instances observed. A refresh's cost stated without timing it.
5. **Duplication with Part C, and directionless decisions.**
   - Patterns, invalidation, stampedes, key design and consistency explained in full here instead of linked.
   - `cache-hierarchy` restating each layer's topic instead of comparing them.
   - Decision bullets that list factors without a direction. Facts that point include: per-user content, tolerance for stale reads, number of instances, the working set against the memory limit, and write rate against read rate.

---

### Task 1: The HTTP layer

**Files:** create, in `docs/04-caching-and-performance/`: `http-caching.md` and `cdn-caching.md`.

**Interfaces:**
- Consumes: the reference workload; `cache-theory`'s terms and miss-ratio curve; `load-testing`'s method.
- Produces: `<scratchpad>/lb4b-t1/RUN.md`, giving the Varnish tag and digest, its VCL, how it is started in front of each service, and how to read `varnishstat` hit and miss counters. Also the terms `http-caching` and `cdn-caching` own. Task 4 uses both.

- [ ] **Step 1:** Run `topiccheck <the two files>`. Expected output: two `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Add header support to both reference services, the same in each runtime:
  - `Cache-Control` per route;
  - a strong `ETag` derived from `id` and `updated_at`;
  - `Last-Modified`;
  - `304` on a matching `If-None-Match`;
  - Express's default `ETag` turned off explicitly, so both runtimes send the same validator.

  Check parity on the same IDs and on `404`s, as Part A did.
- [ ] **Step 3:** Write each topic to the template and the Global Constraints. First read the six Part A topics, the Phase 4 README's scope notes for both topics, and Phase 5's `graphql-in-production` and Phase 10's `edge-compute` where they exist.
- [ ] **Step 4:** Verify everything the topics claim, and record it in the report: every snippet run and type-checked; every number under `MEASURE`; every behaviour shown with a request against Varnish or Chromium, or flagged.
- [ ] **Step 5:** Run `topiccheck <the two files>`: only `CHECKED`. LINKCHECK: `CLEAN`.
- [ ] **Step 6: Self-review against Review Focus 1–5.** In the report, list:
  - every number with its run, cache state and spread;
  - every hit ratio, from both the cache's counters and the client;
  - every behaviour, observed with its version or flagged;
  - the batch's Find-the-bug exercises by runtime with their evidence;
  - every container and image, with tag and digest.
- [ ] **Step 7: Commit** with the message `docs(04-caching-and-performance): add HTTP caching and CDN caching`.

**Batch notes.**
- **`http-caching`** owns HTTP caching semantics. It covers:
  - shared and private caches;
  - the directives (`max-age`, `s-maxage`, `no-cache`, `no-store`, `private`, `public`, `must-revalidate`, `immutable`);
  - freshness and heuristic freshness;
  - validators (strong and weak `ETag`, `Last-Modified`) and conditional requests: bytes and latency saved by a `304`, measured;
  - `Vary`, including what it does to a shared cache's hit ratio;
  - what a cached `404` or error response does;
  - the GraphQL passage: a query sent as `POST` to one URL falls outside these semantics, with a link to Phase 5.

  `ETag` as a concurrency token is Phase 2's; link `optimistic-vs-pessimistic-locking`.
- **`cdn-caching`** owns shared caches at the edge, shown with Varnish. It covers:
  - `stale-while-revalidate` and `stale-if-error` (RFC 5861): the origin stopped mid-run, with what clients saw and for how long, measured;
  - shared-cache keys: normalising query strings, and the hit ratio lost to unnormalised keys on the reference stream;
  - purging by URL, by ban or tag, and through vendor surrogate keys (docs-only);
  - origin shielding and tiered caching, docs-only;
  - what a CDN can cache of a GraphQL API (persisted queries sent as `GET`), with a link to Phase 5.

  Key design in general is `cache-key-design`; invalidation strategy is `cache-invalidation`. Link both.

---

### Task 2: Redis

**Files:** create, in `docs/04-caching-and-performance/`: `redis-fundamentals.md` and `redis-beyond-caching.md`.

**Interfaces:**
- Consumes: the reference workload; `cache-theory`'s miss-ratio curve for the reference stream (LRU, LFU and Belady at 0.1–20% of the IDs).
- Produces: `<scratchpad>/lb4b-t2/RUN.md`, giving the Redis tag and digest, its flags, the client settings in both runtimes, and how to read `INFO stats`. Also the terms `redis-fundamentals` owns. Task 3 and Task 4 use both.

- [ ] **Step 1:** Run `topiccheck <the two files>`. Expected output: two `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Add a Redis-backed read path to both reference services, the same in each runtime.
  - It caches the article JSON under a TTL: check Redis, on a miss read and render, then set the value with its TTL in one command.
  - It has explicit connect and command timeouts.
  - A Redis error or timeout falls through to the database rather than failing the request.

  Check parity, including the behaviour with Redis stopped.
- [ ] **Step 3:** Write each topic to the template and the Global Constraints. First read the Part A topics, the scope notes for both topics, and Phase 2's `datastore-families` and Phase 6's `broker-landscape` where they exist.
- [ ] **Step 4:** Verify everything the topics claim, as in Task 1 Step 4. Each eviction-policy hit ratio is set against `cache-theory`'s curve at the same memory-limited entry count, and the report says how the entry count was derived from `maxmemory`.
- [ ] **Step 5:** Run `topiccheck <the two files>`: only `CHECKED`. LINKCHECK: `CLEAN`.
- [ ] **Step 6: Self-review against Review Focus 1–5**, listing the same items as Task 1 Step 6, plus every client default set explicitly with its value in each runtime.
- [ ] **Step 7: Commit** with the message `docs(04-caching-and-performance): add Redis fundamentals and Redis beyond caching`.

**Batch notes.**
- **`redis-fundamentals`** owns Redis as a cache. It covers:
  - the data structures a cache uses (strings, hashes), with the memory per entry measured;
  - TTLs, and expiration (lazy and active) against eviction;
  - the eviction policies (`noeviction`, `allkeys-lru`, `allkeys-lfu`, the `volatile-*` set) with the hit ratio of each on the reference stream at two memory limits, against `cache-theory`'s curve;
  - what happens at `maxmemory` under `noeviction`;
  - the Redis read path against no cache: p50, p99 and CPU per request at one rate below saturation;
  - what Redis costs to run: one more network hop, a single-threaded command loop, memory overhead, failover.

  Forks and compatible servers (Valkey and others) and managed services go in Open questions. Cache-aside as a pattern is `caching-patterns`; link it.
- **`redis-beyond-caching`** owns the other uses of the same server. It covers:
  - sorted sets (a most-read leaderboard built from the reference stream);
  - HyperLogLog (distinct readers, with its error measured against an exact count);
  - Streams (`XADD`, consumer groups, pending entries), with the broker decision linked to Phase 6;
  - Lua scripting and Functions for atomic multi-step operations;
  - pipelines: round trips saved, measured against one command per round trip.

  For each use, it says what is lost if Redis loses the data, and whether PostgreSQL could hold it instead.

---

### Task 3: The application and the database

**Files:** create, in `docs/04-caching-and-performance/`: `in-process-caching.md` and `precomputation.md`.

**Interfaces:**
- Consumes: the reference workload; Task 2's `RUN.md` for the Redis comparison; `cache-theory`'s miss-ratio curve.
- Produces: `<scratchpad>/lb4b-t3/RUN.md`, giving the in-process cache settings in both runtimes, how to start two instances, and the precomputed read-model schema and its refresh command. Task 4 uses it.

- [ ] **Step 1:** Run `topiccheck <the two files>`. Expected output: two `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Add the two read paths to both reference services, the same in each runtime:
  - a bounded in-process cache of article JSON (`cachetools` and `lru-cache`, size and TTL set explicitly);
  - a precomputed read path, where `html` is rendered once into a read-model table and served without rendering.

  Check parity.
- [ ] **Step 3:** Write each topic to the template and the Global Constraints. First read the Part A topics, Task 2's topics, the scope notes for both topics, and Phase 2's `relational-modeling`, Phase 6's `cqrs`, Phase 10's `statelessness` and Phase 11's `stream-processing` where they exist.
- [ ] **Step 4:** Verify everything the topics claim, as in Task 1 Step 4. The multi-instance claims are measured with two instances of the service:
  - each instance's hit ratio against one shared cache of the combined size, set against `cache-theory`'s curve;
  - how long the instances serve different versions of an article after an update, measured.
- [ ] **Step 5:** Run `topiccheck <the two files>`: only `CHECKED`. LINKCHECK: `CLEAN`.
- [ ] **Step 6: Self-review against Review Focus 1–5**, listing the same items as Task 2 Step 6, plus every refresh timing and staleness window with its run.
- [ ] **Step 7: Commit** with the message `docs(04-caching-and-performance): add in-process caching and precomputation`.

**Batch notes.**
- **`in-process-caching`** owns caches inside the application process. It covers:
  - bounded against unbounded caches, and memory per entry measured;
  - the in-process path against the Redis path and no cache: p50, p99 and CPU per request at one rate, interleaved in one session;
  - the multi-instance pitfalls, measured: hit ratio diluted across instances, instances that disagree after a write, and a cold cache after each deploy or restart;
  - the runtime traps: the GIL against Node's single thread, and handing out a cached mutable object.

  Instance state in general is Phase 10's `statelessness`; link it.
- **`precomputation`** owns precomputed read models in the database. It covers:
  - a read model with the rendered `html` stored against render-on-read, measured;
  - a materialized view for a rollup (per-author counts and latest articles), its `REFRESH` and `REFRESH … CONCURRENTLY` timed, and what each locks, observed;
  - rollup tables maintained by triggers or a scheduled job, against a view;
  - how stale each one is between refreshes, measured;
  - storage and write cost.

  Read models as architecture are Phase 6's `cqrs`; stream-maintained views are Phase 11's `stream-processing`; denormalization as schema design is Phase 2's `relational-modeling`. Link them.

---

### Task 4: The hierarchy, measured side by side

**Files:** create `docs/04-caching-and-performance/cache-hierarchy.md`.

**Interfaces:**
- Consumes: the `RUN.md` files from Tasks 1–3, and their topics' terms.
- Produces: one table of per-layer costs (a hit at each layer, and a full miss) measured in one session, which Part C's topics cite.

- [ ] **Step 1:** Run `topiccheck docs/04-caching-and-performance/cache-hierarchy.md`. Expected output: `MISSING`, then `CHECKED`.
- [ ] **Step 2:** Rebuild every layer from the recipes and measure them in one session, interleaved, under `MEASURE`:
  - a Chromium cache hit;
  - a Varnish hit;
  - an in-process hit;
  - a Redis hit;
  - a database read from shared buffers against one from disk or the OS cache (`EXPLAIN (ANALYZE, BUFFERS)` and `pg_buffercache`);
  - a full miss that renders the article.

  For each layer, record the hit latency and where the response's bytes come from.
- [ ] **Step 3:** Write the topic to the template and the Global Constraints. It compares the layers: where each sits, what a hit costs, who can see the cached data, how it is purged and what staleness it adds. It links each layer's own topic rather than re-explaining it. It ends on placing a response: the layers a request crosses, and the ones that may hold a personalised response. How the buffer pool works is Phase 11's `database-internals`; link it.
- [ ] **Step 4:** Verify as in Task 1 Step 4.
- [ ] **Step 5:** Run `topiccheck docs/04-caching-and-performance/cache-hierarchy.md`: only `CHECKED`. LINKCHECK: `CLEAN`.
- [ ] **Step 6: Self-review against Review Focus 1–5.** In the report, give the per-layer table with spreads and the session it came from, and every image tag it reused. A Find-the-bug here, if any, is in TypeScript (the batch rule).
- [ ] **Step 7: Commit** with the message `docs(04-caching-and-performance): add the cache hierarchy`.

---

### Task 5: Decision entries, verification

**Files:** `docs/decisions.md`.

**Decision entries.** Each entry is one line, and the question text below is verbatim. Each links at least the listed topics, with the topic's short title as link text and no `Phase N —` prefix. Reuse the link text already used in `docs/decisions.md` for a topic that appears there (for example "Knowing when not to cache", "Cache theory", "Relational modeling and normalization", "Key-value, wide-column, time-series, graph databases"). All go under `## Caching and performance`, after the existing five entries.

- `**Where should this response be cached: browser, CDN, reverse proxy, app, or nowhere?**`: `cache-hierarchy`, `http-caching`, `when-not-to-cache`
- ``**What `Cache-Control` should this endpoint send?**``: `http-caching`, `cdn-caching`
- `**Can a CDN cache this GraphQL API?**`: `cdn-caching`, `http-caching`, Phase 5 `graphql-in-production`
- `**In-process cache, Redis, or both?**`: `in-process-caching`, `redis-fundamentals`
- `**Which Redis eviction policy and memory limit?**`: `redis-fundamentals`, `cache-theory`
- `**Redis for more than caching: counters, leaderboards, streams?**`: `redis-beyond-caching`, Phase 2 `datastore-families`, Phase 6 `broker-landscape`
- `**Precompute, or compute on read?**`: `precomputation`, Phase 2 `relational-modeling`, Phase 6 `cqrs`

**Extend** the existing entry `**Which datastore family fits this workload: key-value, wide-column, time-series or graph?**` with a link to `redis-beyond-caching`. Existing entries that already link `http-caching`, `redis-fundamentals` or `precomputation` stay as they are. A topic whose report named another entry it bears on is linked by extending that entry, never by a new question.

- [ ] **Step 1: Run the checks and see them fail**

```bash
for q in 'Where should this response be cached: browser, CDN, reverse proxy, app, or nowhere' 'should this endpoint send' 'Can a CDN cache this GraphQL API' 'In-process cache, Redis, or both' 'Which Redis eviction policy and memory limit' 'Redis for more than caching: counters, leaderboards, streams' 'Precompute, or compute on read'; do grep -qF "$q" docs/decisions.md || echo "NO-ENTRY: $q"; done
grep -F 'Which datastore family fits this workload' docs/decisions.md | grep -q 'redis-beyond-caching' || echo NO-EXTEND
for t in docs/04-caching-and-performance/[a-z]*.md; do grep -q "### What would change the answer" "$t" && { grep -q "$(basename $t)" docs/decisions.md || echo "UNINDEXED $(basename $t)"; }; done
grep '^- ' docs/decisions.md | grep -v '^- \*\*[^*]*?\*\* — \[' && echo BAD-ENTRY-FORMAT
```

Expected output:
- seven `NO-ENTRY` lines, then `NO-EXTEND`;
- `UNINDEXED` for `cache-hierarchy.md`, `cdn-caching.md`, `in-process-caching.md` and `redis-beyond-caching.md`. `http-caching`, `redis-fundamentals` and `precomputation` are already linked by Phase 2 entries;
- no `BAD-ENTRY-FORMAT`.

- [ ] **Step 2:** Add the seven entries and the extension.
- [ ] **Step 3: Verify.**
  - Re-run Step 1. Expected output: nothing.
  - `topiccheck docs/04-caching-and-performance/[a-z]*.md`: only `CHECKED`.
  - BULLETCHECK: `269`, `MATCH`. LINKCHECK: `CLEAN`.
  - The slug and count checks below.

```bash
find docs -name README.md -not -path 'docs/superpowers/*' -exec grep -hoP '^- \[.*\]\(\K[a-z0-9-]+\.md(?=\))' {} + | sort | uniq -d | grep . || echo UNIQUE
ls docs/04-caching-and-performance/[a-z]*.md | wc -l    # 13
awk '/^## Caching and performance/{c=1;next} /^## /{c=0} c && /^- /' docs/decisions.md | wc -l    # 12
git diff --stat master -- docs/*/README.md docs/*/*/README.md README.md | tail -1    # empty: no README changed
```

- [ ] **Step 4: Commit** with the message `docs(04-caching-and-performance): decision entries for cache layers`.

---

## Self-Review

| Requirement (spec) | Task |
|---|---|
| Part B topics: `cache-hierarchy`, `http-caching`, `cdn-caching`, `redis-fundamentals`, `redis-beyond-caching`, `in-process-caching`, `precomputation` | 1, 2, 3, 4 |
| GraphQL called out in `http-caching` and `cdn-caching`, full treatment left to Phase 5 | 1 (batch notes) |
| Entries for decisions whose first topic is in Part B; existing entries extended, not rephrased | 5 |
| Reference workload copied unchanged from Part A, with the caveats its reviews added | Global Constraints, `MEASURE` |
| Laptop numbers relative only; differences inside the spread reported as none | `MEASURE` |
| Throwaway containers on `127.0.0.1`; Redis and Varnish as local stand-ins | `CONTAINER` |
| Real CDNs and managed Redis docs-only, marked unverified | Global Constraints (behaviour from memory) |
| Load only against servers the task started | `LOAD` |
| Version checks by running the tool or against primary docs | Global Constraints (verified libraries and tools) |
| Redis taught as Redis, forks noted in Open questions | 2 (batch notes) |
| Link and slug integrity; no new topics; no README changes | 1–5 (BULLETCHECK, LINKCHECK, slug check, README diff) |

Deviations from the spec, with reasons:
- `cache-hierarchy` is written last rather than first, so that its per-layer table can be measured in one session from layers already built. A table assembled from separate sessions would break the same-session rule Part A's reviews added.
- The spec's verification environment names "Varnish or nginx". This plan uses Varnish only. It has purge and ban built in, and grace serves stale responses. One stand-in keeps the image count down; nginx behaviour, where a topic needs it, is cited and flagged.
