# Phase 4, Part C — Cache correctness: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write the cache-correctness part of Phase 4 as handbook content: seven topics measured on the reference workload, the chapter build, and the decision entries they start. This finishes Phase 4.

**Architecture:**
- Tasks 1–4 write the seven topics in four batches. Each batch shares one experiment harness:
  - Task 1: structure (`caching-patterns`, `cache-key-design`). It also rebuilds the reference workload, which a scratchpad wipe removed, and adds the write endpoint every later task uses.
  - Task 2: staleness (`cache-invalidation`, `cache-consistency`), measured with one probe after writes, through every layer.
  - Task 3: load (`cache-stampede`, `cache-failure-patterns`), measured under k6.
  - Task 4: `when-not-to-cache`, and the `## Chapter build` in the Phase 4 README.
- Task 5 adds four decision entries and verifies the tree.
- Task 6 fixes five follow-ups parked when Part B merged.

**Tech Stack:**
- The repository is Markdown only. Checks use `grep`, `awk`, `find`, `diff` and `git`.
- Application snippets are type-checked and run in the scratchpad: FastAPI on Uvicorn and Express 5 on Node 24, as in Parts A and B.
- Throwaway local containers: `postgres:18.7`, `redis:8.12.2` and `varnish:9.1.1`, all already in the local store. Load comes from k6 (`LOAD`).
- No scripts or toolchain files are added to the repository.

**Spec:** [docs/superpowers/specs/2026-12-20-phase-4-caching-and-performance-design.md](../specs/2026-12-20-phase-4-caching-and-performance-design.md). This plan carries over the checks, constraints and reference workload of the [Part A plan](2026-12-20-phase-4a-measuring.md) and the [Part B plan](2026-12-20-phase-4b-cache-layers.md). It also carries over what their reviews and the Codex reviews of PRs #11 and #12 corrected, which the merged topics now state.

## Testing Adaptation

Each task runs its checks first and sees them fail. It then makes the change, re-runs the checks and sees them pass, and commits. Run every command from `/mnt/projects/learn-backend`.

**`BULLETCHECK`**, **`LINKCHECK`** and **`topiccheck FILES…`** are unchanged from the Part A plan. Copy them from its Testing Adaptation section into `<scratchpad>/checks.sh`, and call `topiccheck` explicitly: the copy mirrored in `scratch/lb4b-t4/checks.sh` defines it without calling it. Expected outputs: `269` and `MATCH`; `CLEAN`; `CHECKED` and nothing else.

A k6 script is a `javascript` block and counts with TypeScript. VCL, Redis commands and shell go in `text` or `bash` blocks and count as neither. SQL counts as a database snippet, as in Phase 2.

**`MEASURE`:** copied unchanged from the Part B plan (every number from a saved run; 3 runs of 30 s after a 10 s warm-up; median and min–max; overlapping spreads mean "no difference measured"; steady state inside the warm-up; one session per comparison; generator checks, `dropped_iterations` 0, in-flight and per-third p99 not rising; integer nearest rank; cache state stated, hit ratio from the cache's counters and the client, reconciled; causes only when established; relative numbers only). Part C adds three rules:
- **Races are forced, then counted.** A race is shown by forcing the interleaving: an injected delay, or a barrier between two clients. The result is reported as k of N trials, with the forcing method. A fix is shown by the same forcing giving 0 of N. A race that "did not happen" in unforced runs proves nothing and is not reported as a fix. A delay injected for the demonstration is named in the topic (where, and how long). Otherwise the snippet shown matches the code that ran, and the report gives the diff.
- **Staleness is measured, never derived.** Use one probe for every staleness number, written once by Task 2 and reused:
  - the writer's clock starts when the `PUT` response arrives, which is an upper bound on the commit;
  - readers poll through the layer under test at a fixed interval;
  - the staleness of one write is the time from that response to the last read that returned the old version;
  - the poll interval is the resolution, and it is stated with every number;
  - all times come from the host's monotonic clock;
  - report the distribution over at least 20 writes (median, p99 by integer nearest rank, maximum), not one trial.
- **Stampede counts state their inputs.** Every count of recomputes per expiry states the arrival rate, the recompute time (measured) and the number of instances. These three set the count.

**`CONTAINER`:**
- Copied unchanged from the Part B plan: names `lb4c-t<N>-<service>`; `--rm`; ports on `127.0.0.1` only and on random host ports, read with `docker port`; never connect to the owner's ports 5432 and 8080, and never rely on a default port; made-up `example-only-…` credentials, never reused; Redis with `--requirepass`, persistence off unless measured, `maxmemory` and `maxmemory-policy` always explicit; `docker cp` instead of bind mounts; no `--privileged`, `--pid=host`, `--network=host` or `--userns=host`, and no Docker socket.
- Images: `postgres:18.7`, `redis:8.12.2` and `varnish:9.1.1` are in the local store. Pull nothing. Use Redis 8's probabilistic commands (`BF.*`) only after checking that `redis:8.12.2` answers them; if it does not, Bloom filters are docs-only.
- Stop and remove the task's own containers and networks when the task ends. Never stop, remove, prune, inspect, exec into or run a container, network or image the task did not create.

**`LOAD`:** copied unchanged from the Part B plan. Load goes only to servers the task started. k6 runs with `--no-usage-report` and no cloud output. CPU split: the service on host CPUs 0,1,8,9 (`taskset`); PostgreSQL, Redis and Varnish on `--cpuset-cpus 2,3,10,11`; the generator on 4–7,12–15. Stop only processes the task started, by PID or exact command-line pattern. A broad `pgrep` once matched the owner's editor.

**`REBUILD`:** the scratchpad was wiped on 2026-12-22, after Part B merged. Nothing is left: no data, venvs, `node_modules`, k6 binary or check script. Durable copies of sources and recipes, without data or binaries, are in the repository's git-ignored `scratch/`: `lb4-ref` (the reference workload), `lb4b-t1` (Varnish; its `py/app.py` and `ts/server.ts` send the `xkey` purge tag from the row), `lb4b-t2` (Redis), `lb4b-t3` (in-process caching and precomputation), `lb4b-t4` (the hierarchy), `lb4b-fw` (the final fix wave).
- Task 1 rebuilds `<scratchpad>/lb4a-ref/` from `scratch/lb4-ref/RUN.md`:
  - a CPython 3.14.8 venv with the exact versions in RUN.md's Versions section, plus `redis==8.2.1` and `cachetools==8.0.5`;
  - `node_modules` from `npm ci` against the mirrored `package-lock.json`, plus `redis@6.4.0` and `lru-cache@11.6.4` (Part B's versions);
  - k6 v2.4.0, downloaded from the official GitHub release with SHA-256 `5a5ecf23529ccf93135bc7e5b0c1cd5126ecf5f2672e22eed1556a0ab74abb87` verified against the release's `k6-v2.4.0-checksums.txt` before it is run.

  Install only those exact package names. Then seed and verify:
  - the checksum `100000|632642a3e6902800f34109fe4254e49a`;
  - the authors checksum `1000|a631a84091a710caba1602b81db4f731`;
  - the stream's rank-1 ID (26568) and its distinct-ID count (80,808).
- Every later task first checks that these exist. If they do not, it rebuilds them the same way.
- **Mirror as you go.** At the end of each task, copy the task's sources, recipes and every text output a number in the topics comes from into `scratch/lb4c-t<N>/`. Leave out data dumps, venvs, `node_modules` and binaries. Part B lost run outputs to two wipes. Part C keeps its evidence.

## Global Constraints

- **Docs only.** No `package.json`, `pyproject.toml`, lockfile, `Dockerfile`, VCL file, k6 script or any other script goes in the repository. Code shown in a topic stays inside a fenced block.
- **Frontmatter.** Every topic follows the CLAUDE.md template: `phase: 04-caching-and-performance`, no `section:` field, `status: learning` (never `practiced`), and `updated:` set to the date the topic is written.
- **The reference workload.** Copied unchanged from the Part B plan's Global Constraints: data, endpoint, servers, Zipf `s = 1.0` with the seed-7 permutation and the seed-11 stream, the open model, and the saturation reference values (Python 440 req/s, Node 3,000 req/s) with their caveat. Those values are clean-run thresholds from one session, not ceilings or safe rates: a later sweep passed the same test at 484 req/s while its queue grew. State uncached rates as fractions of them, and say so when a cached service runs above 100%. [Load testing](../../04-caching-and-performance/load-testing.md) describes the workload in prose; topics link that description rather than restating it.
- **The write extension (new in Part C, the same in both runtimes).**
  - `PUT /articles/{id}` takes the JSON body `{"title": "<1–200 characters>"}`. It sets `title` and `updated_at = now()` in one statement and answers `204`.
  - An unknown or malformed ID answers `404` `{"error":"not_found"}`, by the same ID rule as `GET`. A missing, non-string or out-of-range title answers `422` `{"error":"invalid"}`.
  - The write stream is Zipf `s = 1.0` over the same seed-7 permutation, 100,000 draws from seed `17`, saved as `<scratchpad>/lb4a-ref/data/writes.txt`. A run states its write rate as a fraction of its read rate.
  - Before the first write run against a database, snapshot `(id, title, updated_at)` into `articles_snapshot`. After every write scenario, restore from it, flush every cache, and re-verify the checksum before the next measurement.
- **Canonical IDs.** Every cache key and purge tag is built from the ID as the database returns it, or from the ID parsed to an integer, never from the URL's text. Both services answer `/articles/026568` and `/articles/%32%36%35%36%38` as article 26568 (PR #12's Codex review). `cache-key-design` shows this; the other topics follow it.
- **Atomic multi-command reads and writes.** Values that must agree (a body and its TTL, a value and its version) are read or written in one `MULTI`/`EXEC` or one Function, never a plain pipeline: redis-py `pipeline(transaction=True)`, node-redis `.multi()…execTyped()` (PR #12's Codex review).
- **Each batch's recipe.** Each task leaves `<scratchpad>/lb4c-t<N>/RUN.md` with the exact commands for its harness, and mirrors it (`REBUILD`).
- **What would change the answer.** All seven topics carry it, as the last item in `## Tradeoffs & when it's wrong`, with 3–6 bullets. Each bullet states a fact about the reader's system and the direction it points, for both answers to the question it asks.
- **Find the bug.** These rules are unchanged from the Part B plan:
  - It is the last item inside `## Smallest example`, and appears only where a realistic implementation carries a subtle fault.
  - No comment, name or heading points at the fault, and no prose before it explains the mechanism.
  - It has exactly one intended fault, and every setting the snippet depends on is stated.
  - One `<details><summary>Answer</summary>` block follows, with a fix that works when substituted.
  - The fault and the fix are both shown with `MEASURE`, or for a race with the forced k of N.
- **Find-the-bug balance.** Within each batch, at least as many exercises are in TypeScript (k6 JavaScript counts) as in Python. Across Part C, at least two are in Python.
- **Snippets.** The Part B rule is unchanged. Application code comes in both Python and TypeScript, and the two do the same thing:
  - on malformed input;
  - on every exit path;
  - where a library default differs: set it explicitly in both;
  - in any test, with its assertion.

  Default libraries: those of Parts A and B (redis-py asyncio and node-redis; `cachetools` and `lru-cache`; `psycopg` and `pg`). Singleflight, probabilistic early expiry and consistent hashing are written by hand, in a few lines. A topic that uses another library says why.
- **Verified libraries and tools.** Snippets are type-checked (`mypy --strict`, `tsc --strict`) and run against the versions installed by `REBUILD`. The report names each library, tool and image with its version.
- **Behaviour from memory goes in Open questions.** A behaviour not checked by running it goes in **Open questions / to verify**. This includes:
  - Redis pub/sub delivery to a disconnected subscriber;
  - keyspace notifications;
  - `LISTEN`/`NOTIFY` delivery and payload limits;
  - Redis Cluster slot migration;
  - client-side caching (`CLIENT TRACKING`);
  - any CDN vendor's behaviour;
  - managed Redis services;
  - the Facebook memcache lease protocol as deployed.

  Vendors and managed services are docs-only.
- **Observed numbers.** Every timing, count, rate or size matches an observed run (`MEASURE`), and the code shown is the code that produced it. A timing states the machine (AMD Ryzen 7 5800X, 16 logical CPUs, Docker Desktop VM), the runtime version, rate, sample count and statistic. A topic may cite Part B's per-layer table, labelled with the session it came from, but never mixes it into a new comparison.
- **One meaning per term.** Use the terms Parts A and B own, unchanged, with their owners as listed in the Part B plan. Two of them need care:
  - "stale" belongs to `http-caching` (past its freshness lifetime). For lag, Part B wrote "behind".
  - "shared cache" means an HTTP intermediary; Redis is a "shared app cache".

  Part C defines, once each:
  - "cache-aside", "read-through", "write-through", "write-behind" and "refresh-ahead": `caching-patterns`;
  - "cache key", "namespace" and "versioned key": `cache-key-design`;
  - "invalidation", "write-invalidate" and "event-driven invalidation": `cache-invalidation`;
  - "staleness", "staleness budget" and "read-your-own-writes": `cache-consistency`. "Staleness" here means how far a served version is behind the latest commit. The topic states once how this differs from `http-caching`'s "stale": a fresh response can be behind, and a stale one can be current. The bullet's "stale reads" is used only in that sense, in that topic;
  - "cache stampede" (with "thundering herd" as a synonym, named once), "singleflight" and "probabilistic early expiry": `cache-stampede`;
  - "negative caching", "hot key" and "cache penetration": `cache-failure-patterns`.
- **One value per shared fact.** The workload's values, the saturation values with their caveat, the Zipf shares, the image tags and Part B's per-layer numbers are stated identically wherever they appear.
- **Argue both sides before recommending.** `## Tradeoffs` makes the strongest case for each option before any recommendation:
  - cache-aside as well as read-through, and write-through as well as write-behind;
  - TTL alone as well as invalidation on write;
  - versioned keys as well as deleting keys;
  - a lock as well as serving the old version while one request refreshes;
  - negative caching as well as not caching misses;
  - a sharded cache as well as one larger instance;
  - caching as well as not caching.

  No tool or pattern is endorsed without its operating cost and failure modes.
- **Cross-link, don't duplicate.** A concept owned by another topic gets a link and at most one sentence. Ownership follows the bullets and the scope notes in the Phase 4 README. In particular:
  - Purge mechanics are `cdn-caching`'s.
  - Eviction is `redis-fundamentals`'.
  - Per-instance drift is `in-process-caching`'s.
  - Per-layer costs are `cache-hierarchy`'s.
  - Locks whose loss breaks correctness are Phase 6's `distributed-locks`.
  - Consistency models are Phase 6's `consistency-models`.
  - Publishing an invalidation reliably from a transaction is Phase 6's `transactional-outbox` and `change-data-capture`.
  - Replica lag is Phase 10's `read-replicas`.
  - Sharding the system of record is Phase 10's `sharding`.
  - GraphQL response caching in full is Phase 5's `graphql-in-production`.
- **Keep Part B's promises.** Part B topics defer these to Part C, and Part C delivers them:
  - `cache-hierarchy`: the order in which layers are emptied after a write → `cache-invalidation`.
  - `in-process-caching`'s Open questions: invalidation broadcast to every instance → `cache-invalidation`.
  - `cdn-caching`: a purge racing a refill → `cache-invalidation`.
  - `in-process-caching`: duplicate misses per instance at 750 req/s → `cache-stampede`.
  - `cache-theory`: hot keys expiring send the full load to the origin → `cache-stampede` and `cache-failure-patterns`.
- **Sources.** Prefer primary sources:
  - the Redis documentation (keys, `SET` options, transactions, pub/sub, keyspace notifications, client-side caching, Bloom filters, cluster key slots);
  - the PostgreSQL documentation (`LISTEN`/`NOTIFY`, `pg_stat_statements`);
  - RFC 9111 and RFC 5861 where HTTP layers appear;
  - Nishtala et al. (2013), "Scaling Memcache at Facebook" (leases, look-aside invalidation);
  - Vattani, Chierichetti and Lowenstein (2015), "Optimal Probabilistic Cache Stampede Prevention";
  - Karger et al. (1997), consistent hashing;
  - Bloom (1970);
  - Terry et al. (1994), "Session Guarantees for Weakly Consistent Replicated Data" (read-your-writes, monotonic reads).

  Blog posts only where no primary source covers the point, labelled as such.
- **Length.** Roughly 180–300 lines per topic, hard ceiling 370, aim at most 330.
- **README changes.** Only these:
  - Task 2's scope notes in the Phase 4 and Phase 6 READMEs;
  - Task 4's `## Chapter build` at the end of the Phase 4 README.

  No other README, and not the root README.

## Review Focus

1. **A race shown by luck, or a fix shown by absence.**
   - A race claimed without forcing it.
   - A fix claimed because unforced runs never hit the race.
   - Two values that must agree, read or written by a plain pipeline.

   Reviewers check that each race and each fix has its forcing method and its k of N.
2. **Staleness measured with the wrong clock or too coarsely.**
   - A window started at the request rather than the response.
   - A container clock mixed with the host's.
   - A poll interval coarser than the number reported.
   - One trial reported as typical.

   Reviewers recompute one staleness distribution per topic from the saved probe output.
3. **Writes that leak between measurements.** A write run that leaves titles changed, a cache not flushed between scenarios, or a checksum not re-verified, so a later number was measured on different data. Each write scenario ends with restore, flush and checksum, and the report shows them.
4. **Keys that disagree with the data.**
   - A key or tag built from the URL's text.
   - A key missing a dimension the response depends on (a format version, a locale, the user).
   - JSON-encoded parameters whose key order varies.
   - A versioned-key scheme whose old keys are never reclaimed.

   Each is shown with a request against the running service.
5. **Duplication with Part B and Phase 6, and directionless decisions.**
   - Purging, eviction or per-instance drift re-explained instead of linked.
   - The stampede lock treated as a correctness lock (that is `distributed-locks`).
   - Consistency models defined here.
   - Decision bullets that list factors without a direction. Facts that point include: write rate against read rate, recompute cost, how many instances, whether a missing ID can start to exist, whether a user must see their own edit, and the cost of serving an old version.

---

### Task 1: Structure — patterns and keys, on a rebuilt workload

**Files:** create, in `docs/04-caching-and-performance/`: `caching-patterns.md` and `cache-key-design.md`.

**Interfaces:**
- Consumes: `REBUILD`'s mirrors; Part B's Redis recipe (`scratch/lb4b-t2/RUN.md`) and in-process recipe (`scratch/lb4b-t3/RUN.md`).
- Produces: `<scratchpad>/lb4c-t1/RUN.md`, which Tasks 2–4 use. It gives:
  - the rebuilt workload's verified checksums;
  - the write endpoint;
  - the snapshot and restore commands;
  - each pattern's read and write path in both runtimes, selected by environment variables with the same names and values in each runtime;
  - the canonical key function: `article_key(article_id: int) -> str` in Python, `articleKey(articleId: bigint) -> string` in TypeScript, returning the same string.

  Also the terms these two topics own.

- [ ] **Step 1:** Run `topiccheck <the two files>`. Expected output: two `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Rebuild the workload (`REBUILD`) and record every checksum and version in the report.
- [ ] **Step 3:** Add to both reference services, the same in each runtime:
  - the write extension;
  - read-through (a cache object that owns its loader);
  - write-through (the cache set after the commit, in the request);
  - write-behind (writes queued in Redis, applied to PostgreSQL by a worker);
  - refresh-ahead (a refresh started when an entry is read in the last fraction of its TTL; the fraction is set explicitly).

  Cache-aside is Part B's Redis read path, unchanged. Check parity on reads, writes, `404` and `422`, including with Redis stopped.
- [ ] **Step 4:** Write each topic to the template and the Global Constraints. First read the 13 merged Phase 4 topics, the scope notes for both topics, and Phase 5's `graphql-in-production` and Phase 6's `transactional-outbox` where they exist.
- [ ] **Step 5:** Verify everything the topics claim, and record it in the report: every snippet run and type-checked; every number under `MEASURE`; every behaviour observed with its version, or flagged.
- [ ] **Step 6:** Run `topiccheck <the two files>`: only `CHECKED`. LINKCHECK: `CLEAN`.
- [ ] **Step 7: Self-review against Review Focus 1–5.** In the report, list:
  - every number with its run, cache state and spread;
  - every write scenario's restore, flush and checksum;
  - every race with its forcing method and k of N;
  - the batch's Find-the-bug exercises by runtime with their evidence;
  - every container and image.

  Mirror `<scratchpad>/lb4c-t1/` (`REBUILD`).
- [ ] **Step 8: Commit** with the message `docs(04-caching-and-performance): add caching patterns and cache key design`.

**Batch notes.**
- **`caching-patterns`** owns where reads and writes go. It covers the five patterns, each with who loads the data, who writes the cache, and what happens on a cache failure. It measures:
  - read-through against cache-aside: no difference is expected, and the code's ownership is what differs;
  - write-through's write latency against a plain write;
  - write-behind's write latency, and the writes lost when the worker or Redis stops with writes queued (stop it mid-run and count);
  - refresh-ahead's miss ratio against plain TTL expiry on the reference stream at one TTL.

  The staleness each pattern produces is `cache-consistency`'s: link it, and give at most one sentence per pattern. Write-behind's durability ties to Phase 6's `transactional-outbox`: link it.
- **`cache-key-design`** owns what goes into a key. It covers:
  - the anatomy of a key (namespace, entity, canonical ID, variant);
  - canonical IDs, shown with the zero-padded and percent-encoded spellings against a key built from the URL;
  - every input that changes the response belongs in the key: show a key missing one (a format version or a locale), with the wrong response it serves;
  - parameter objects serialised with a varying key order;
  - key length against Redis memory, measured, and hashing long keys;
  - namespacing, and deleting a namespace by `SCAN` against a versioned namespace (a counter in the key): the cost of each measured, including old keys left until TTL or eviction reclaims them;
  - schema versions in keys across a rolling deploy, where old and new instances both run;
  - the GraphQL passage: a response-cache key is the normalised query, its variables and the user's scope, with a link to Phase 5.

  When entries die is `cache-invalidation`'s: link it.

---

### Task 2: Staleness — invalidation and consistency

**Files:** create, in `docs/04-caching-and-performance/`: `cache-invalidation.md` and `cache-consistency.md`. Modify the Phase 4 and Phase 6 READMEs (one scope-note pair).

**Interfaces:**
- Consumes: `<scratchpad>/lb4c-t1/RUN.md`; Part B's Varnish recipe (`scratch/lb4b-t1/RUN.md`, with the origin's `xkey`); Part B's two-instance in-process recipe (`scratch/lb4b-t3/RUN.md`).
- Produces: `<scratchpad>/lb4c-t2/RUN.md`, giving the staleness probe (`MEASURE`) and how to run it through any layer, and the invalidation broadcast in both runtimes. Task 4's chapter build cites the probe's method.

- [ ] **Step 1:** Run `topiccheck <the two files>`. Expected output: two `MISSING` lines, then `CHECKED`. Then run the scope-note check below. Expected output: `NO-NOTE-4` and `NO-NOTE-6`.

```bash
grep -q '`cache-invalidation.md` covers' docs/04-caching-and-performance/README.md || echo NO-NOTE-4
grep -q 'cache-invalidation.md)' docs/06-async-and-distributed/README.md || echo NO-NOTE-6
```

- [ ] **Step 2:** Write the staleness probe once, in Python, as `MEASURE` defines it. Add invalidation to both services, the same in each runtime:
  - write-invalidate (delete after commit);
  - event-driven invalidation (PostgreSQL `LISTEN`/`NOTIFY` from the write, and Redis pub/sub to every instance's in-process layer);
  - versioned values (a `SET` that refuses an older version, in one Function or `MULTI`/`EXEC`).

  Check parity.
- [ ] **Step 3: Scope notes.** The overlap check found one boundary that no note covers yet: invalidation sent after a commit, against publishing reliably from a transaction. Add one `>` note to the Phase 4 README, after the existing notes and before any build:

  > `cache-invalidation.md` covers when and how cache entries are removed, including invalidation sent after a commit; publishing that message reliably is [Phase 6 — The dual-write problem and the transactional outbox pattern](../06-async-and-distributed/transactional-outbox.md), or [Phase 6 — Change Data Capture](../06-async-and-distributed/change-data-capture.md) from the database's log.

  Add the matching note to the Phase 6 README, after its existing notes, in its own wording: `transactional-outbox.md` and `change-data-capture.md` cover delivering the event; removing cache entries on it is [Phase 4 — Invalidation strategies](../04-caching-and-performance/cache-invalidation.md). Use Phase 6's bullet text for the two link texts, and check both slugs against the Phase 6 README first.
- [ ] **Step 4:** Write each topic to the template and the Global Constraints. First read the merged Phase 4 topics, Task 1's topics, the scope notes for both topics, and Phase 6's `consistency-models`, `transactional-outbox` and `change-data-capture` and Phase 10's `read-replicas` where they exist.
- [ ] **Step 5:** Verify as in Task 1 Step 5. Every staleness number comes from the probe.
- [ ] **Step 6:** Run `topiccheck <the two files>`: only `CHECKED`. LINKCHECK: `CLEAN`. The scope-note check prints nothing.
- [ ] **Step 7: Self-review against Review Focus 1–5**, listing the same items as Task 1 Step 7, plus every staleness distribution with its layer, poll interval and number of writes. Mirror `<scratchpad>/lb4c-t2/`.
- [ ] **Step 8: Commit** with the message `docs(04-caching-and-performance): add invalidation and cache consistency`.

**Batch notes.**
- **`cache-invalidation`** owns when and how entries are removed, and why that is hard. It covers:
  - TTL alone, with staleness bounded by the TTL, measured;
  - write-invalidate, and the race in which a reader that loaded the old row sets it after the writer's delete. Force it and count; then the fixes, each forced: delete after commit with a TTL bound, a delayed second delete, versioned values, and leases (Nishtala et al.; the lease protocol itself docs-only);
  - event-driven invalidation: delivery latency measured, and what a subscriber that was disconnected misses (shown with Redis pub/sub);
  - the dual-write gap between commit and invalidation, linked to Phase 6;
  - invalidation broadcast to every instance's in-process layer (Part B's promise);
  - the order for emptying several layers after a write (in-process, Redis, Varnish), with both orders measured (Part B's promise);
  - a purge racing a refill (Part B's promise).

  Purge mechanics are `cdn-caching`'s; versioned keys as a mechanism are `cache-key-design`'s. Link both.
- **`cache-consistency`** owns how far behind a reader may be, and the budget for it. It covers:
  - staleness as lag, set against `http-caching`'s "stale" (`Global Constraints`);
  - the staleness each Task 1 pattern produces, measured with the probe at one write rate;
  - read-your-own-writes through a cache: show a writer reading its own old version through another instance's in-process layer. Then the fixes, each measured: invalidate and read through for the writer, a version token carried by the client and checked against the cached version, and routing the writer to one instance;
  - monotonic reads across instances (new, then old), observed, with the model linked to Phase 6;
  - the staleness budget: how to set one per kind of data (a title, a view count, a price), and checking a measured distribution against it.

  The consistency models themselves are Phase 6's `consistency-models`; replica lag is Phase 10's `read-replicas`. Link both.

---

### Task 3: Load — stampedes and failure patterns

**Files:** create, in `docs/04-caching-and-performance/`: `cache-stampede.md` and `cache-failure-patterns.md`.

**Interfaces:**
- Consumes: `<scratchpad>/lb4c-t1/RUN.md` and its key function; Part B's Redis recipe.
- Produces: `<scratchpad>/lb4c-t3/RUN.md`, giving the stampede harness (a hot key expiring under k6 load, with recomputes counted by the service and by `pg_stat_statements`) and the sharded-cache setup. Task 4 cites both.

- [ ] **Step 1:** Run `topiccheck <the two files>`. Expected output: two `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Add to both services, the same in each runtime:
  - a recompute counter;
  - per-process singleflight;
  - a Redis lock (`SET NX PX`) where the loser serves the old value or waits, set explicitly;
  - probabilistic early expiry (XFetch, with β stated);
  - jittered TTLs;
  - negative caching of `404`s with its own TTL;
  - client-side sharding over 2–3 Redis containers by consistent hashing and by modulo, selected by environment variables.

  Check parity.
- [ ] **Step 3:** Write each topic to the template and the Global Constraints. First read the merged Phase 4 topics, Tasks 1–2's topics, the scope notes for both topics, and Phase 6's `distributed-locks` and Phase 10's `sharding` where they exist.
- [ ] **Step 4:** Verify as in Task 1 Step 5. Every stampede number states rate, recompute time and instances (`MEASURE`).
- [ ] **Step 5:** Run `topiccheck <the two files>`: only `CHECKED`. LINKCHECK: `CLEAN`.
- [ ] **Step 6: Self-review against Review Focus 1–5**, listing the same items as Task 1 Step 7, plus every recompute count with its inputs. Mirror `<scratchpad>/lb4c-t3/`.
- [ ] **Step 7: Commit** with the message `docs(04-caching-and-performance): add cache stampede and cache failure patterns`.

**Batch notes.**
- **`cache-stampede`** owns many requests recomputing one expiring key. It covers:
  - the stampede reproduced: the rank-1 article (26568, 8.24% of requests) expiring under load at 50% of each runtime's saturation value. Report recomputes per expiry, the database's query count and p99 around the expiry. A slower recompute may be injected to show the scaling, and is named;
  - each fix measured the same way, in both runtimes:
    - singleflight, per process and therefore per instance;
    - the Redis lock, with what the losers do;
    - probabilistic early expiry;
    - jittered TTLs for many keys filled at once (after a deploy or a flush);
    - serving the old value while one request refreshes;
  - the per-instance duplicate misses Part B measured at 750 req/s (Part B's promise).

  The stampede lock is lost safely (a duplicate recompute). Locks whose loss breaks correctness are Phase 6's `distributed-locks`: link it, per the scope note.
- **`cache-failure-patterns`** owns absent keys, hot keys and sharding. It covers:
  - negative caching: database load from a stream of IDs that do not exist, with and without it, and an ID created while its `404` is cached;
  - cache penetration and a Bloom filter in front (`BF.*` if `redis:8.12.2` answers it, otherwise docs-only), with its false-positive rate measured against the configured one;
  - hot keys: the rank-1 key's share of Redis commands and Redis CPU, and the fixes (an in-process near-cache for hot keys, or copies under suffixed keys), each measured;
  - sharding a cache: keys moved when a shard is added, by modulo against consistent hashing, counted; a lost shard as misses, and the load it sends to PostgreSQL, measured. Redis Cluster is docs-only.

  Sharding the system of record is Phase 10's `sharding`; link it, per the scope note.

---

### Task 4: Knowing when not to cache, and the chapter build

**Files:** create `docs/04-caching-and-performance/when-not-to-cache.md`. Modify `docs/04-caching-and-performance/README.md`, adding `## Chapter build` at the end.

**Interfaces:**
- Consumes: every Phase 4 topic, and Tasks 1–3's recipes.
- Produces: the chapter build, which earns `practiced` for the topics it exercises once the owner builds it.

- [ ] **Step 1:** Run `topiccheck docs/04-caching-and-performance/when-not-to-cache.md`. Expected output: `MISSING`, then `CHECKED`. Then `grep -c '^## Chapter build$' docs/04-caching-and-performance/README.md`. Expected output: `0`.
- [ ] **Step 2:** Measure what the topic claims beyond earlier topics:
  - Redis cache-aside on a uniform (not Zipf) stream of the same length against no cache, at one rate: does a low hit ratio make p50 worse?
  - the hit ratio as the write rate rises, with write-invalidate, at three write rates.

  Everything else cites earlier topics' numbers, labelled with their sessions.
- [ ] **Step 3:** Write the topic to the template and the Global Constraints. It owns the decision not to cache, and covers:
  - a low hit ratio, where the cache adds its hit cost to every miss;
  - a cheap computation, where a hop costs more than the work (Part B's hop costs);
  - write-heavy data, with invalidation churn;
  - personalised or permission-checked data;
  - reads whose correctness cannot tolerate any staleness (balances, stock), linked to Phase 2's `optimistic-vs-pessimistic-locking`;
  - fixing the query or the payload first, linked to `common-performance-wins` and Phase 2's `n-plus-one`.

  Locality and hit-ratio economics are `cache-theory`'s, per the scope note: link it.
- [ ] **Step 4:** Append this section to the end of the Phase 4 README, verbatim, after the last scope note:

```markdown
## Chapter build

**Build:** One article-read service over PostgreSQL, in the runtime of your choice: 100,000 articles with
Markdown bodies rendered to HTML on every read, and an edit endpoint that changes a title. Measure it before
changing anything: an open-model load test at a fixed arrival rate below saturation, reporting p50, p95 and
p99 over three runs, and a profile that names the hot path. Then add caching one layer at a time, measuring
after each: HTTP caching headers behind a local reverse proxy (Varnish or nginx), then a Redis cache-aside
layer in the service. Make the most-read article expire under load until the database shows a stampede, fix
it, and measure again. Last, write down how far behind an edited article may be served, and measure how far
behind it actually is, through every layer.

**Exercises:** Measuring first draws on [Latency statistics](latency-statistics.md),
[Load testing](load-testing.md), [Queueing theory](queueing-theory.md) for choosing a rate below
saturation, and [Profiling](profiling.md). Deciding what to cache, and where, uses
[Cache theory](cache-theory.md), [The cache hierarchy](cache-hierarchy.md),
[HTTP caching](http-caching.md), [CDN caching](cdn-caching.md),
[Redis fundamentals](redis-fundamentals.md) and [Caching patterns](caching-patterns.md). The edit endpoint
forces [Cache key design](cache-key-design.md) and [Invalidation strategies](cache-invalidation.md). The
expiring article is [Cache stampede](cache-stampede.md), and the budget is
[Consistency implications](cache-consistency.md). A layer that does not pay for itself is
[Knowing when not to cache](when-not-to-cache.md).

**Done when:** A table gives p50, p95, p99 and hit ratio for no cache, the proxy alone, and the proxy with
Redis, each the median of three runs at the same arrival rate with its min–max spread, and each hit ratio
from the cache's own counters agrees with the client's count. The stampede is reproduced: at one expiry of
the most-read article, the database runs the article query more than once, counted from
`pg_stat_statements` or the service's own counter, and after the fix it runs it once per expiry on each
instance. A staleness budget in seconds is written down before measuring, then the time from each edit's
response to the last read that returned the old title, through every layer, over at least 20 edits, has a
maximum within the budget.

**Result:** _Not built yet._
```

- [ ] **Step 5:** Verify as in Task 1 Step 5. Run `topiccheck docs/04-caching-and-performance/when-not-to-cache.md`: only `CHECKED`. LINKCHECK: `CLEAN`. Check the README's order with the commands below. Expected output: `1`, then `## Chapter build`, and nothing else.

```bash
grep -c '^## Chapter build$' docs/04-caching-and-performance/README.md
grep '^## \|^> ' docs/04-caching-and-performance/README.md | tail -1
awk '/^## Chapter build$/{b=1} b && /^> /' docs/04-caching-and-performance/README.md
```

- [ ] **Step 6: Self-review against Review Focus 1–5**, as in Task 1 Step 7. Mirror `<scratchpad>/lb4c-t4/`.
- [ ] **Step 7: Commit** with the message `docs(04-caching-and-performance): add when not to cache and the chapter build`.

---

### Task 5: Decision entries, verification

**Files:** `docs/decisions.md`.

**Decision entries.** Each entry is one line, and the question text below is verbatim. Each links at least the listed topics, with the topic's short title as link text and no `Phase N —` prefix. Reuse a link text already in `docs/decisions.md` where the topic appears there. All four go under `## Caching and performance`, after the existing twelve.

- `**Cache-aside, read-through, write-through or write-behind?**`: `caching-patterns`, `cache-consistency`
- `**TTL, event-driven invalidation, or versioned keys?**`: `cache-invalidation`, `cache-key-design`
- `**How stale may this data be, and must a user see their own write?**`: `cache-consistency`, `cache-invalidation`, Phase 6 `consistency-models`
- `**What happens when a hot key expires under load?**`: `cache-stampede`, `cache-failure-patterns`

`when-not-to-cache` is already linked from two entries. A topic whose report named another entry it bears on is linked by extending that entry, never by a new question; the controller rules on each, in the ledger.

- [ ] **Step 1: Run the checks and see them fail**

```bash
for q in 'Cache-aside, read-through, write-through or write-behind' 'TTL, event-driven invalidation, or versioned keys' 'How stale may this data be, and must a user see their own write' 'What happens when a hot key expires under load'; do grep -qF "$q" docs/decisions.md || echo "NO-ENTRY: $q"; done
for t in docs/04-caching-and-performance/[a-z]*.md; do grep -q "### What would change the answer" "$t" && { grep -q "$(basename $t)" docs/decisions.md || echo "UNINDEXED $(basename $t)"; }; done
grep '^- ' docs/decisions.md | grep -v '^- \*\*[^*]*?\*\* — \[' && echo BAD-ENTRY-FORMAT
```

Expected output: four `NO-ENTRY` lines; `UNINDEXED` for `cache-consistency.md`, `cache-failure-patterns.md`, `cache-invalidation.md`, `cache-key-design.md`, `cache-stampede.md` and `caching-patterns.md`; no `BAD-ENTRY-FORMAT`.

- [ ] **Step 2:** Add the four entries, and any extensions ruled in the ledger.
- [ ] **Step 3: Verify.**
  - Re-run Step 1. Expected output: nothing.
  - `topiccheck docs/04-caching-and-performance/[a-z]*.md`: only `CHECKED`.
  - BULLETCHECK: `269`, `MATCH`. LINKCHECK: `CLEAN`.
  - The slug, count and README checks below.

```bash
find docs -name README.md -not -path 'docs/superpowers/*' -exec grep -hoP '^- \[.*\]\(\K[a-z0-9-]+\.md(?=\))' {} + | sort | uniq -d | grep . || echo UNIQUE
ls docs/04-caching-and-performance/[a-z]*.md | wc -l    # 20
awk '/^## Caching and performance/{c=1;next} /^## /{c=0} c && /^- /' docs/decisions.md | wc -l    # 16
git diff --stat master -- README.md 'docs/*README.md' | sed '$d'    # only the Phase 4 and Phase 6 READMEs
```

- [ ] **Step 4: Commit** with the message `docs(04-caching-and-performance): decision entries for cache correctness`.

---

### Task 6: Part B follow-ups

**Files:** `docs/04-caching-and-performance/cache-hierarchy.md`, `redis-fundamentals.md`, `precomputation.md` and `cdn-caching.md`.

Part B's final review parked these when it merged. Find each by its text; line numbers have moved since.

- [ ] **Step 1:** Fix each one, changing nothing else:
  1. `cache-hierarchy`, the cache-state paragraph: "round 1's Node figures differed from rounds 2–3's by at most 0.01 ms at p50 and mean and 0.08 ms at p99". Rewrite it to say what the review established: these are the distances by which round 1 fell outside rounds 2–3's range, not round-against-round differences.
  2. `redis-fundamentals`, "Eviction policies against the curve": restore the disclosure that the replays wrote filler of the same length (6,807.1 B), not article JSON.
  3. `precomputation`, Open questions: "Checked in this session" is wrong, because the topic's runs span two sessions. Say which checks came from which session, or write "in the sessions behind this topic".
  4. `cdn-caching`, "Caching at the edge, or only at the origin": the sentence links `in-process-caching.md` twice. Keep the first link.
  5. `redis-fundamentals`, "Redis or an in-process cache": "serves its own staleness" uses the stale family for lag. Rewrite it with "behind".

  Not fixed here: the GraphQL decision entry has no "What would change the answer" bullet behind it. `cdn-caching`'s list already has the six-bullet maximum, and the decision belongs to Phase 5's `graphql-in-production`, whose own bullets will carry it. Record this ruling in the ledger. The ~35 polish items Part B parked are not recoverable, because the ledger copy was lost with the scratchpad.
- [ ] **Step 2:** `topiccheck` on the four files: only `CHECKED`. LINKCHECK: `CLEAN`. `git diff --stat` lists only the four files.
- [ ] **Step 3: Commit** with the message `docs(04-caching-and-performance): fix parked Part B follow-ups`.

---

## Self-Review

| Requirement (spec) | Task |
|---|---|
| Part C topics: `caching-patterns`, `cache-key-design`, `cache-invalidation`, `cache-stampede`, `cache-failure-patterns`, `cache-consistency`, `when-not-to-cache` | 1, 2, 3, 4 |
| The `## Chapter build`: before-and-after table, a reproduced and fixed stampede, measured staleness against a stated budget | 4 (exact text) |
| Entries for decisions whose first topic is in Part C; existing entries extended, not rephrased | 5 |
| Reference workload copied unchanged, with the caveats its reviews added | Global Constraints, `MEASURE`, `REBUILD` |
| Laptop numbers relative only; differences inside the spread reported as none | `MEASURE` |
| Throwaway containers on `127.0.0.1`; nothing pulled | `CONTAINER` |
| Managed services and vendors docs-only | Global Constraints (behaviour from memory) |
| Load and stampede demonstrations only against servers the task started | `LOAD` |
| Version checks by running the tool or against primary docs | Global Constraints (verified libraries and tools) |
| Scope notes in both folder READMEs for every real boundary | 2 (one new pair); the others exist |
| Link and slug integrity; no new topics | 1–6 (BULLETCHECK, LINKCHECK, slug check) |

Deviations from the spec, with reasons:
- **A write endpoint is added to the reference workload.** The spec's workload is read-only. Invalidation, consistency and the write patterns cannot be shown without writes. It is defined once, identically in both runtimes, and restored after every run, so read measurements stay comparable with Parts A and B.
- **Batches follow shared harnesses, not README order.** Patterns pair with keys (structure), invalidation with consistency (both use the staleness probe), and stampede with failure patterns (both run under load). Reading order is unchanged.
- **One scope-note pair is added.** The spec had Part A add every note phase-wide. Part C's overlap check found that event-driven invalidation meets Phase 6's outbox and CDC, and CLAUDE.md requires a note on both sides.
- **Task 6 is not in the spec.** It fixes five items parked when Part B merged, as the carry-forward note asked. It changes Phase 4 topics only, and can be dropped without affecting Tasks 1–5.
