# Phase 4, Part A — Measuring: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write the measuring half of Phase 4 as handbook content: six topics, every Phase 4 scope note, the new decision-index heading and five decision entries.

**Architecture:**
- Task 1 adds every Phase 4 scope note, phase-wide, so later parts write topics only.
- Tasks 2–4 write the six topics in three batches, in the order their methods are needed:
  - Task 2: the tools that measure (load testing, profiling). It also builds the **reference workload** in the scratchpad, which every later measurement in Phase 4 uses;
  - Task 3: what the numbers mean (latency statistics, queueing theory);
  - Task 4: where effort pays (common wins, cache theory).
- Task 5 adds the `## Caching and performance` heading and the five decision entries, then verifies the tree. Part A has no chapter build; Part C writes it.

**Tech Stack:**
- The repository is Markdown only. Checks use `grep`, `awk`, `find`, `diff` and `git`.
- Application snippets are type-checked and run in the scratchpad (a Python venv, an npm folder): FastAPI on Uvicorn and Express on Node 24, as in Phases 2 and 3.
- PostgreSQL is a throwaway local container (`CONTAINER`). Load comes from k6 and Locust (`LOAD`). Profilers that attach to a process run in a throwaway container (`PROFILE`).
- No scripts or toolchain files are added to the repository.

**Spec:** [docs/superpowers/specs/2026-12-20-phase-4-caching-and-performance-design.md](../specs/2026-12-20-phase-4-caching-and-performance-design.md). It builds on CLAUDE.md, [the decision handbook design](../specs/2026-12-16-decision-handbook-design.md) and the [Phase 3 Part D plan](2026-12-19-phase-3d-data-protection-and-operations.md), whose checks and constraints this plan carries over, adjusted for this phase.

## Testing Adaptation

Each task runs its checks first and sees them fail. It then makes the change, re-runs the checks and sees them pass, and commits. Run every command from `/mnt/projects/learn-backend`.

**`BULLETCHECK`:** unchanged from Phase 3. Expected output: `269`, `MATCH`.

```bash
S=<scratchpad>/bulletcheck; mkdir -p $S
awk '/^## Phase 0/,/^## Capstone Projects/' README.md | grep '^- ' | sed 's/^- //' | sort > $S/b
find docs -name README.md -not -path 'docs/superpowers/*' -not -path docs/README.md \
  -exec grep -ohP '^- \[\K.*(?=\]\([a-z0-9-]+\.md\))' {} + | sort > $S/l
wc -l < $S/b; diff $S/b $S/l && echo MATCH
```

**`LINKCHECK`:** Phase 3's check, with Phase 4 topic files added. Expected output: `CLEAN`.

```bash
{ find docs -name README.md -not -path 'docs/superpowers/*'; ls docs/decisions.md docs/01-architecture/[a-z]*.md docs/02-data/*/[a-z]*.md docs/03-security/*/[a-z]*.md docs/04-caching-and-performance/[a-z]*.md 2>/dev/null; } \
| while read r; do d=$(dirname "$r"); grep -oP '\]\(\K[^)#]+(?=\))' "$r" | grep -v '^https\?:' \
| while read l; do t=$(realpath -m --relative-to=. "$d/$l"); [ -e "$t" ] \
|| grep -qF "]($(basename "$t"))" "$(dirname "$t")/README.md" 2>/dev/null \
|| echo "BROKEN $r -> $l"; done; done | grep . || echo CLEAN
```

**`topiccheck FILES…`:** Phase 3's check, with two changes: the phase is `04-caching-and-performance`, and a Phase 4 topic has no `section:` field. Expected output: `CHECKED` and nothing else.

```bash
topiccheck(){ for f in "$@"; do
  [ -f "$f" ] || { echo "MISSING $f"; continue; }
  fm=$(awk 'NR==1&&/^---$/{i=1;next} i&&/^---$/{exit} i' "$f")
  echo "$fm" | grep -q '^title: .\+' || echo "NO-TITLE $f"
  echo "$fm" | grep -qx 'phase: 04-caching-and-performance' || echo "BAD-PHASE $f"
  echo "$fm" | grep -q '^section:' && echo "STRAY-SECTION $f"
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
  py=$(grep -c '^```python' "$f"); ts=$(grep -cE '^```(typescript|ts|javascript|js)' "$f"); db=$(grep -cE '^```(sql|json|yaml|html|dockerfile)' "$f")
  { [ $db -gt 0 ] || { [ $py -gt 0 ] && [ $ts -gt 0 ]; }; } || echo "NO-SNIPPET $f"
  { [ $py -gt 0 ] && [ $ts -eq 0 ]; } && echo "PY-ONLY $f"
  { [ $ts -gt 0 ] && [ $py -eq 0 ]; } && echo "TS-ONLY $f"
  [ $(wc -l < "$f") -le 370 ] || echo "TOO-LONG $f"
  awk '/^## Sources/{s=1} s' "$f" | grep -q 'https\?://' || echo "NO-SOURCES $f"
done; echo CHECKED; }
```

A k6 script is a `javascript` block and counts with TypeScript. Shell commands go in `bash` blocks, and command output in `text` blocks; neither counts as a snippet.

**`MEASURE`:** how a performance claim is verified.
- Every number comes from a run in the scratchpad against the reference workload (Global Constraints), or from a simulation with a fixed seed, and the report records the command, the raw output file and the statistic taken from it. Count from the output; never estimate.
- Each data point is 3 runs of 30 s after a 10 s warm-up that is discarded. Report the median of the three runs and their min–max spread. Call a difference real only if the spreads do not overlap; otherwise write that no difference was measured, and give the spread.
- Before a comparison, check that the load generator was not the bottleneck: its CPU use, and for k6 the `dropped_iterations` count, which must be 0 for an open-model run to mean what it says.
- A number is written with the machine, runtime and tool versions, the rate and the duration, and is presented as relative (before and after on this machine), never as a capacity figure for other hardware.
- A claim that cannot be measured here goes in **Open questions / to verify** with the source it rests on.

**`CONTAINER`:**
- Run throwaway local containers named `lb4a-<task>-<service>`, started with `--rm`, with ports published on `127.0.0.1` only and on a random host port (`-p 127.0.0.1::5432`). The owner runs another PostgreSQL on host port 5432: never connect to `127.0.0.1:5432`, and never rely on a default port.
- PostgreSQL: `postgres:18.7`, already in the local image store. A made-up password, never reused.
- No volume or bind mount outside the scratchpad. Never mount the Docker socket, never use `--privileged`, `--pid=host`, `--network=host` or `--userns=host`.
- Record each image's tag and digest. Stop and remove the task's containers and any image the task built when the task ends. Never stop, remove, prune, inspect or run a container or image the task did not create; the host also holds the owner's containers and images.

**`LOAD`:** how load is generated.
- Load goes only to servers the task started, on `127.0.0.1` or on a Docker network the task created. Never to a host name that resolves elsewhere, the owner's containers, or any port the task did not open.
- k6 is the official release binary, downloaded into the scratchpad and checked against the release's published checksums, or the official `grafana/k6` image on a task-created network. Run it with usage reporting off (`--no-usage-report`) and no cloud output. Locust is installed with pip in the scratchpad venv.
- CPU sets keep the parts apart: the service under test on CPUs 0–3, the PostgreSQL container on 4–7 (`--cpuset-cpus`), the load generator on 8–15 (`taskset`). The report states the split if the machine differs.

**`PROFILE`:** how profilers run.
- A profiler that attaches to a running process (`py-spy`) runs inside a throwaway container granted only `--cap-add SYS_PTRACE`, profiling a service started inside that container. Never attach to a process the task did not start, never use `sudo`, and never change a kernel setting (`perf_event_paranoid`, `ptrace_scope`). Linux `perf` is docs-only unless it runs without changing one.
- In-process profilers (`cProfile`, Node's `--cpu-prof` and `--prof`, clinic.js) run on the reference service in the scratchpad.
- Profiles stay on this machine. Never upload one (`clinic upload`, a hosted flame-graph or speedscope viewer); view them locally.

## Global Constraints

- **Docs only.** No `package.json`, `pyproject.toml`, lockfile, `Dockerfile`, k6 or Locust script, or any other script goes in the repository. Code shown in a topic stays inside a fenced block.
- **Frontmatter.** Every topic follows the CLAUDE.md template, with `phase: 04-caching-and-performance`, no `section:` field, `status: learning` (never `practiced`) and `updated:` the date the topic is written.
- **The reference workload.** Task 2 builds it in `<scratchpad>/lb4a-ref/`, and every measurement in Phase 4 uses it. Parts B and C copy this definition unchanged. `load-testing` describes it in prose, so later topics can link one place.
  - Data: PostgreSQL 18.7. Tables `authors(id bigint primary key, display_name text not null)` and `articles(id bigint primary key, author_id bigint not null references authors, slug text unique not null, title text not null, body_md text not null, updated_at timestamptz not null)`. 1,000 authors and 100,000 articles, with Markdown bodies of 2–8 KiB, generated from seed `42`.
  - Endpoint: `GET /articles/{id}` answers `200` with JSON `{id, slug, title, author, html, updated_at}`, where `author` is the display name and `html` is `body_md` rendered by `markdown-it-py` (Python) or `markdown-it` (Node), both in CommonMark mode. An ID that is unknown, or is not a positive integer in `bigint` range, answers `404` with `{"error":"not_found"}`, identically in both runtimes.
  - Servers: FastAPI on Uvicorn with one worker process and a `psycopg_pool` async pool of 10; Express 5 on Node 24, one process, a `pg` `Pool` with `max: 10`. Both bound to `127.0.0.1`.
  - Key popularity: Zipf with exponent `s = 1.0` over the 100,000 IDs, ranks mapped to IDs by a permutation from seed `7`, so popular IDs are not the low ones. A request stream is generated once from seed `11` and replayed, so runs and simulations see the same keys.
  - Load: open model, k6's `constant-arrival-rate` executor. Task 2 measures each runtime's saturation throughput on this machine and records it. Later runs state their rate as a fraction of it (for example 50% and 90%).
  - Runs and noise as in `MEASURE`.
- **What would change the answer.** The last item in `## Tradeoffs & when it's wrong`, with 3–6 bullets. Each bullet states a fact about the reader's system and the direction it points, for both answers to the question it asks. These five topics carry it: `latency-statistics`, `queueing-theory`, `profiling`, `load-testing`, `cache-theory`. `common-performance-wins` leaves it out unless the implementer finds a decision it really bears on; then the report names the decision-index entry that should link it.
- **Find the bug.** `### Find the bug` is last inside `## Smallest example`, and appears only where a realistic implementation carries a subtle fault.
  - No comment, name or heading points at the fault, and no prose anywhere in the topic explains its mechanism first.
  - It has exactly one intended fault, also against the topic's own stated rules and the inputs its own validation accepts.
  - One `<details><summary>Answer</summary>` block follows. It names the fault, explains why it is wrong, and shows the fix. The fixed code works when substituted into the snippet.
  - The fault and the fix are both shown with `MEASURE` (a wrong number against the right one) or by running the code.
- **Find-the-bug balance.** Within each batch, at least as many exercises are in TypeScript (k6 JavaScript counts) as in Python. Across Part A, at least two are in Python.
- **Snippets.** Application code comes in both Python and TypeScript, and the two versions do the same thing: on malformed input, on every exit path (a timeout or thrown error releases its connection or timer), where a library default differs between runtimes (set it explicitly in both: keep-alive, pool size, compression threshold), and in any test with its assertion. Default libraries: `psycopg` 3 with `psycopg_pool`; `pg`; `httpx`; `fetch` (with an explicit `undici` agent where connection reuse is the point); `markdown-it-py`; `markdown-it`.
- **Verified libraries and tools.** Snippets are type-checked (`mypy --strict`, `tsc --strict`) and run against the versions installed in the scratchpad. The report names each library and tool with its installed version. A behaviour not checked this way, including one named only in prose, goes in **Open questions / to verify**: k6 executor semantics, Locust's `wait_time` functions, `py-spy` flags, clinic.js's maintenance status, Node's profiler flags, Uvicorn's and Node's keep-alive defaults, compression middleware thresholds.
- **Observed numbers.** Every timing, count, rate or size matches an observed run (`MEASURE`), and the code shown is the code that produced it. A timing states the machine (CPU model, core count), runtime version, rate, sample count and statistic. A difference within the run-to-run spread is reported as no difference.
- **Models, stated with their assumptions.** Little's Law, M/M/1 and M/M/c, Kingman's formula, Zipf popularity and the working-set model each state the assumptions they need, and the topic shows where the reference service departs from them. A formula's prediction is compared with a measured or simulated result, not presented alone.
- **One meaning per term.** Before writing, read the topics already written and use their definitions. This part fixes, once each:
  - "latency" (time from the request's intended start to its last response byte, as the client sees it), "percentile" and "tail latency": `latency-statistics`;
  - "arrival rate", "throughput", "service time", "wait time" and "utilization": `queueing-theory`;
  - "open model", "closed model" and "coordinated omission": `load-testing`;
  - "sampling profiler", "deterministic profiler", "wall-clock time" and "CPU time": `profiling`;
  - "hit ratio", "byte hit ratio", "working set" and "miss cost": `cache-theory`.
- **One value per shared fact.** The reference workload's values, the saturation throughputs Task 2 measures, and any shared constant are stated identically wherever they appear.
- **Argue both sides before recommending.** `## Tradeoffs` makes the strongest case for each option before any recommendation: for the mean as well as percentiles, for running hot as well as keeping headroom, for deterministic as well as sampling profilers, for closed as well as open models, for each common win as well as leaving it out, for a cache as well as none. No tool or pattern is endorsed without its operating cost and failure modes.
- **Cross-link, don't duplicate.** A concept owned by another topic gets a link and at most one sentence. Ownership follows the bullets and the scope notes Task 1 adds. In particular:
  - Detecting a blocked event loop is Phase 0's `blocking-the-event-loop`; memory profiling and leak hunting are Phase 11's `python-memory` and `node-memory`; slow queries seen from the database are Phase 2's `finding-slow-queries`.
  - How keep-alive works is Phase 0's `tcp-fundamentals`; format choice is Phase 0's `serialization-formats`; pool sizing is Phase 2's `connection-pooling`; the N+1 problem is Phase 2's `n-plus-one`.
  - Recording histograms is Phase 7's `metrics`; setting targets is Phase 7's `slos-and-error-budgets`; mechanisms that cap overload are Phase 7's `backpressure` and `resilience-patterns`; forecasting is Phase 7's `capacity-planning`.
  - Running load tests in a pipeline is Phase 9's `performance-tests-in-ci`.
  - Deciding not to cache is Part C's `when-not-to-cache`; cache layers and patterns are Parts B and C.
- **Sources.** Prefer primary sources: Little (1961), "A Proof for the Queuing Formula L = λW"; Schroeder, Wierman and Harchol-Balter (NSDI 2006), "Open Versus Closed: A Cautionary Tale"; Dean and Barroso (CACM 2013), "The Tail at Scale"; Denning (CACM 1968), "The Working Set Model for Program Behavior"; Belady (1966) on optimal replacement; Breslau et al. (INFOCOM 1999) on Zipf-like web requests; Gregg (CACM 2016), "The Flame Graph"; the HdrHistogram documentation; RFC 9110 and RFC 9112 for content coding and persistent connections; the k6, Locust, `py-spy`, Python `profile`, Node CLI and clinic.js documentation. Talks and blog posts (coordinated omission) only where no primary source covers the point, labelled as such.
- **Length.** Roughly 180–300 lines per topic, hard ceiling 370, aim at most 330.
- **README order.** No folder README changes outside Task 1.
- **No new list items.** No new `- ` items in the root README, and no new `- [` items in any folder README.

## Review Focus

1. **A statistic that is computed wrong but looks right.** Percentiles averaged across instances or time windows; a p99 from too few samples; latency measured from when a request was sent rather than when it was due (coordinated omission); warm-up included; histogram buckets too coarse for the percentile reported; hit ratio counted over requests that bypass the cache. Reviewers recompute at least one reported statistic per topic from the raw output.
2. **A measurement artefact presented as a finding.** A saturated load generator; `dropped_iterations` above 0; the generator and service sharing CPUs; a difference inside the run-to-run spread; profiler overhead; a debug build or reload mode; first-request import or JIT cost in the window.
3. **Behaviour stated from memory.** k6 executors and what `vus` means in each; Locust's `wait_time` functions and whether they pace a rate; `py-spy` needing `ptrace`, `--idle`, `--native`; `cProfile` under `asyncio`; `--prof` against `--cpu-prof`; clinic.js maintenance status; keep-alive defaults in Uvicorn, Node's HTTP server, `httpx` and `fetch`; compression thresholds. Each is checked and labelled with the version, or flagged.
4. **A model applied outside its assumptions.** Little's Law with mixed units or an unstable system; the M/M/1 curve applied to a multi-server service or non-exponential service times without saying so; a Zipf exponent assumed rather than measured; utilization averaged over a window too long to show bursts. Each prediction is checked against a run or a simulation.
5. **Duplication, contradiction and directionless decisions.** `latency-statistics` against `load-testing` (percentile maths against measuring error), `queueing-theory` against Phase 7, `common-performance-wins` against Phase 2's `n-plus-one` and `connection-pooling`, `cache-theory` against Part C's `when-not-to-cache`, `profiling` against Phase 0 and Phase 2. Each concept has one owner, and decision bullets name facts about the reader's system (fan-out, traffic shape, whether the service is CPU- or I/O-bound, key popularity, the cost of a miss) and the direction each answer points.

---

### Task 1: Scope notes for all of Phase 4

**Files:**
- `docs/04-caching-and-performance/README.md`
- `docs/00-mental-models/README.md`
- `docs/02-data/performance/README.md`
- `docs/05-api-design/README.md`
- `docs/06-async-and-distributed/README.md`
- `docs/07-reliability-and-operations/README.md`
- `docs/10-scaling/README.md`
- `docs/11-advanced/README.md`

**Overlap boundaries.** Each pair gets a `>` scope note on both sides, in the CLAUDE.md format: name the local slug in backticks and link the other topic, with `Phase N — <bullet or short form>` as link text across phases and no prefix within Phase 4. A pair inside the Phase 4 README gets one note. The seven boundaries already noted on both sides (`load-testing`, `common-performance-wins` twice, `precomputation`, `profiling`, `http-caching`, `redis-fundamentals`, with their Phase 2, 5 and 9 partners) are not touched.

The spec listed `redis-beyond-caching` ↔ Phase 6 `distributed-locks`. That pair is dropped: the bullet covers Lua scripting and atomic operations, not locks, and the lock boundary is `cache-stampede`'s.

| Phase 4 topic | Partner | Boundary |
|---|---|---|
| `profiling` | Phase 0 `blocking-the-event-loop` | Phase 0: causing, detecting and fixing a blocked loop. Phase 4: finding where time goes in general, and choosing a profiler |
| `profiling` | Phase 11 `python-memory` | Phase 4: CPU and wall-clock time. Phase 11: memory, garbage collection and leak hunting |
| `profiling` | Phase 11 `node-memory` | Phase 4: CPU and wall-clock time. Phase 11: heap, garbage collection and leaks |
| `common-performance-wins` | Phase 0 `tcp-fundamentals` | Phase 0: how keep-alive and connection reuse work. Phase 4: measuring the win from reusing connections |
| `common-performance-wins` | Phase 0 `serialization-formats` | Phase 0: choosing a format. Phase 4: payload size and compression as a measured win |
| `common-performance-wins` | Phase 2 `connection-pooling` | Phase 2: pool sizing and exhaustion. Phase 4: connection reuse as one item on the checklist |
| `latency-statistics` | Phase 7 `metrics` | Phase 4: what percentiles mean and why averages lie. Phase 7: recording histograms and their cardinality |
| `latency-statistics` | Phase 7 `slos-and-error-budgets` | Phase 4: the statistics a latency SLI rests on. Phase 7: choosing targets and spending the budget |
| `queueing-theory` | Phase 7 `backpressure` | Phase 4: why queues grow without bound past saturation. Phase 7: propagating backpressure instead of buffering |
| `queueing-theory` | Phase 7 `resilience-patterns` | Phase 4: why latency climbs with utilization. Phase 7: load shedding and admission control that cap it |
| `queueing-theory` | Phase 7 `capacity-planning` | Phase 4: the utilization–latency curve. Phase 7: forecasting demand and provisioning headroom |
| `cache-hierarchy` | Phase 11 `database-internals` | Phase 4: the buffer pool as one layer of the hierarchy. Phase 11: how the buffer pool works |
| `http-caching` | Phase 5 `graphql-in-production` | Phase 4: HTTP caching semantics for `GET` resources, and why a `POST` query falls outside them. Phase 5: GraphQL's caching difficulties in full |
| `cdn-caching` | Phase 5 `graphql-in-production` | Phase 4: what a CDN can cache of a GraphQL API (persisted queries over `GET`). Phase 5: persisted queries as a GraphQL feature |
| `cdn-caching` | Phase 10 `edge-compute` | Phase 4: caching responses at the CDN (keys, purging, stale serving). Phase 10: running logic at the edge |
| `redis-beyond-caching` | Phase 6 `broker-landscape` | Phase 4: Redis Streams as a data structure and its commands. Phase 6: choosing a broker |
| `cache-stampede` | Phase 6 `distributed-locks` | Phase 4: a lock that lets one request recompute a value, where losing it costs a duplicate recompute. Phase 6: locks whose loss breaks correctness, and fencing tokens |
| `cache-consistency` | Phase 6 `consistency-models` | Phase 4: staleness budgets for a cache in front of a store. Phase 6: the consistency models themselves |
| `cache-consistency` | Phase 10 `read-replicas` | Phase 4: read-your-own-writes through a cache. Phase 10: read-your-own-writes through replica lag |
| `precomputation` | Phase 6 `cqrs` | Phase 4: precomputed read models as a performance technique. Phase 6: separate read and write models as architecture |
| `precomputation` | Phase 11 `stream-processing` | Phase 4: views and rollups refreshed in the database or on a schedule. Phase 11: views maintained incrementally from event streams |
| `cache-failure-patterns` | Phase 10 `sharding` | Phase 4: sharding a cache, where a lost shard is a miss. Phase 10: sharding the system of record, where a lost shard is lost data |
| `in-process-caching` | Phase 10 `statelessness` | Phase 4: per-instance caches and how instances drift apart. Phase 10: why instances should hold no state that matters |
| `cache-theory` | same README: `when-not-to-cache` | Cache theory: locality, working sets and hit-ratio economics. When not to cache: the decision and the cases against |
| `http-caching` | same README: `cdn-caching` | HTTP caching: the directives, validators and `Vary`. CDN caching: shared-cache keys, purging and stale serving |
| `redis-fundamentals` | same README: `redis-beyond-caching` | Fundamentals: structures, TTLs and eviction for a cache. Beyond caching: other uses of the same server |
| `cache-key-design` | same README: `cache-invalidation` | Key design: namespacing and versioned keys as a mechanism. Invalidation: choosing when and how entries die |
| `cache-stampede` | same README: `cache-failure-patterns` | Stampede: many requests recomputing one expiring key. Failure patterns: absent keys, hot keys and sharding |
| `caching-patterns` | same README: `cache-consistency` | Patterns: where reads and writes go. Consistency: the staleness each pattern produces, and the budget for it |
| `latency-statistics` | same README: `load-testing` | Latency statistics: percentile maths and tail amplification. Load testing: generating load and the measuring errors it can introduce |

- [ ] **Step 1: Run the checks and see them fail**

```bash
p(){ grep -q "^>.*$2" docs/$1/README.md || echo "MISSING $1 -> $2"; }
P4=04-caching-and-performance; P0=00-mental-models; P2=02-data/performance; P5=05-api-design
P6=06-async-and-distributed; P7=07-reliability-and-operations; P10=10-scaling; P11=11-advanced
p $P4 '`profiling.md`.*blocking-the-event-loop'; p $P0 '`blocking-the-event-loop.md`.*profiling'
p $P4 '`profiling.md`.*python-memory'; p $P11 '`python-memory.md`.*profiling'
p $P4 '`profiling.md`.*node-memory'; p $P11 '`node-memory.md`.*profiling'
p $P4 '`common-performance-wins.md`.*tcp-fundamentals'; p $P0 '`tcp-fundamentals.md`.*common-performance-wins'
p $P4 '`common-performance-wins.md`.*serialization-formats'; p $P0 '`serialization-formats.md`.*common-performance-wins'
p $P4 '`common-performance-wins.md`.*connection-pooling'; p $P2 '`connection-pooling.md`.*common-performance-wins'
p $P4 '`latency-statistics.md`.*metrics'; p $P7 '`metrics.md`.*latency-statistics'
p $P4 '`latency-statistics.md`.*slos-and-error-budgets'; p $P7 '`slos-and-error-budgets.md`.*latency-statistics'
p $P4 '`queueing-theory.md`.*backpressure'; p $P7 '`backpressure.md`.*queueing-theory'
p $P4 '`queueing-theory.md`.*resilience-patterns'; p $P7 '`resilience-patterns.md`.*queueing-theory'
p $P4 '`queueing-theory.md`.*capacity-planning'; p $P7 '`capacity-planning.md`.*queueing-theory'
p $P4 '`cache-hierarchy.md`.*database-internals'; p $P11 '`database-internals.md`.*cache-hierarchy'
p $P4 '`http-caching.md`.*graphql-in-production'; p $P5 '`graphql-in-production.md`.*http-caching'
p $P4 '`cdn-caching.md`.*graphql-in-production'; p $P5 '`graphql-in-production.md`.*cdn-caching'
p $P4 '`cdn-caching.md`.*edge-compute'; p $P10 '`edge-compute.md`.*cdn-caching'
p $P4 '`redis-beyond-caching.md`.*broker-landscape'; p $P6 '`broker-landscape.md`.*redis-beyond-caching'
p $P4 '`cache-stampede.md`.*distributed-locks'; p $P6 '`distributed-locks.md`.*cache-stampede'
p $P4 '`cache-consistency.md`.*consistency-models'; p $P6 '`consistency-models.md`.*cache-consistency'
p $P4 '`cache-consistency.md`.*read-replicas'; p $P10 '`read-replicas.md`.*cache-consistency'
p $P4 '`precomputation.md`.*cqrs'; p $P6 '`cqrs.md`.*precomputation'
p $P4 '`precomputation.md`.*stream-processing'; p $P11 '`stream-processing.md`.*precomputation'
p $P4 '`cache-failure-patterns.md`.*sharding'; p $P10 '`sharding.md`.*cache-failure-patterns'
p $P4 '`in-process-caching.md`.*statelessness'; p $P10 '`statelessness.md`.*in-process-caching'
p $P4 '`cache-theory.md`.*when-not-to-cache'
p $P4 '`http-caching.md`.*cdn-caching'
p $P4 '`redis-fundamentals.md`.*redis-beyond-caching'
p $P4 '`cache-key-design.md`.*cache-invalidation'
p $P4 '`cache-stampede.md`.*cache-failure-patterns'
p $P4 '`caching-patterns.md`.*cache-consistency'
p $P4 '`latency-statistics.md`.*load-testing'
echo DONE
```

Expected output: 53 `MISSING` lines, then `DONE`. A note's first line must name both slugs, the local one in backticks and the partner in its link, so that these patterns match. Where two notes in one README share a local slug, they are two separate notes.

- [ ] **Step 2: Add the scope notes.** In each README, put new notes after the existing scope notes and above any `## Chapter build` or `## Section build` (`docs/00-mental-models/README.md` and `docs/02-data/performance/README.md` have one).
- [ ] **Step 3: Verify.** Re-run Step 1: the output is only `DONE`. BULLETCHECK: `269`, `MATCH`. LINKCHECK: `CLEAN`. `git diff --stat` touches only the eight READMEs.
- [ ] **Step 4: Commit** with the message `docs(04-caching-and-performance): scope notes for Phase 4`.

---

### Task 2: The tools that measure

**Files:** create, in `docs/04-caching-and-performance/`: `load-testing.md` and `profiling.md`.

**Interfaces:**
- Consumes: the scope notes from Task 1; Phase 0's `blocking-the-event-loop` and `cpu-bound-vs-io-bound`; Phase 2's `finding-slow-queries` and `connection-pooling`.
- Produces, for Tasks 3–4 and for Parts B and C:
  - the reference workload in `<scratchpad>/lb4a-ref/`, as Global Constraints define it: a seeding script, the Python and Node services, the Zipf request stream, a k6 script that replays it at a given rate, and a `RUN.md` with the exact commands to start PostgreSQL, seed it, start each service and run a load test;
  - each runtime's measured saturation throughput on this machine, in the report and in `RUN.md`;
  - `load-testing`'s prose description of the reference workload, which later topics link instead of restating.

- [ ] **Step 1:** Run `topiccheck <the two files>`. Expected output: two `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Build the reference workload and measure each runtime's saturation throughput with `MEASURE`. Check that both services answer the same JSON for the same IDs, and the same `404` for an unknown ID, `0`, `-1`, `abc` and `9223372036854775808`.
- [ ] **Step 3:** Write each topic to the template and the Global Constraints. First read Phase 0's `blocking-the-event-loop` and `cpu-bound-vs-io-bound`, Phase 2's `finding-slow-queries`, Phase 9's `performance-tests-in-ci` where it exists, and the scope notes in `docs/04-caching-and-performance/README.md`.
- [ ] **Step 4:** Verify everything the topics claim, and record exactly what you ran, with versions, in the report:
  - every snippet, and every answer's fixed code substituted in, type-checked and run;
  - every number with `MEASURE`, every load test with `LOAD`, every profile with `PROFILE`;
  - every tool behaviour (executors, `wait_time`, profiler flags and overhead) observed and labelled with the version, or flagged.
- [ ] **Step 5:** Run `topiccheck <the two files>`. Expected output: only `CHECKED`. Then LINKCHECK: `CLEAN`.
- [ ] **Step 6: Self-review against Review Focus 1–5.** In the report, list: every number with its run, rate and spread; every tool behaviour, observed (with version) or flagged; the batch's Find-the-bug exercises by runtime with their evidence; every container started and removed; every download with its checksum.
- [ ] **Step 7: Commit** with the message `docs(04-caching-and-performance): add load testing and profiling`.

**Batch notes.**
- **`load-testing`** is written as *how to choose a load-testing tool* (CLAUDE.md tool-heavy topics), and owns modelling a workload and reading the result. It covers:
  - open against closed models (Schroeder et al.): what each assumes about users, and the same service under both at the same nominal rate, with `MEASURE`;
  - coordinated omission: a closed-loop client that hides a stall, shown by pausing the service for a few seconds mid-run and comparing the percentiles each model reports;
  - k6's executors (`constant-arrival-rate` against `constant-vus`) and Locust's users and `wait_time`, each observed; what to check in a run (`dropped_iterations`, generator CPU, errors);
  - a realistic workload: key popularity, data size, warm-up and ramp, and why one hot ID measures a cache rather than the service; the reference workload described here in prose;
  - the properties that differ between tools (open-model support, scripting language, distributed generation, output), with k6 and Locust as current examples.

  Running load tests in CI is Phase 9's `performance-tests-in-ci`; link it.
- **`profiling`** is written as *how to choose a profiler*, and owns finding where the time goes in the application process. It covers:
  - sampling against deterministic profilers, wall-clock against CPU time, and each one's overhead measured on the reference service;
  - Python: `cProfile` and what it shows under `asyncio`; `py-spy` under `PROFILE`, including idle threads and native frames. Node: `--cpu-prof`, `--prof` with `--prof-process`, and clinic.js;
  - reading a flame graph (width is samples, not time order), with the reference service's profile showing how its time splits between Markdown rendering and waiting on the database;
  - what a profile cannot show (time spent queued before the handler, time in PostgreSQL), and which topic covers each;
  - continuous profiling in production, docs-only.

  Detecting a blocked loop is Phase 0's; slow queries are Phase 2's `finding-slow-queries`; memory is Phase 11's. Link them.

---

### Task 3: What the numbers mean

**Files:** create, in `docs/04-caching-and-performance/`: `latency-statistics.md` and `queueing-theory.md`.

**Interfaces:**
- Consumes: Task 2's reference workload, saturation throughputs and `load-testing`'s definitions.
- Produces: the terms `latency-statistics` and `queueing-theory` own (Global Constraints), which Task 4 and Parts B and C use unchanged.

- [ ] **Step 1:** Run `topiccheck <the two files>`. Expected output: two `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read Task 2's topics and `<scratchpad>/lb4a-ref/RUN.md`, Phase 2's `connection-pooling`, Phase 7's `metrics`, `slos-and-error-budgets`, `backpressure`, `resilience-patterns` and `capacity-planning` where they exist, and the scope notes.
- [ ] **Step 3:** Verify everything the topics claim, as in Task 2 Step 4. Every formula's prediction is set against a simulation with a fixed seed and against the reference service where it can be.
- [ ] **Step 4:** Run `topiccheck <the two files>`. Expected output: only `CHECKED`. Then LINKCHECK: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list: every number with its run or simulation, seed and spread; every model with its assumptions and where the reference service departs from them; the batch's Find-the-bug exercises by runtime with their evidence.
- [ ] **Step 6: Commit** with the message `docs(04-caching-and-performance): add latency statistics and queueing theory`.

**Batch notes.**
- **`latency-statistics`** owns what a latency number means. It covers:
  - the mean against percentiles on the reference service's skewed latency distribution, with the histogram shown;
  - how a percentile is computed (nearest rank against interpolation), how many samples a p99 or p99.9 needs, and what a p99 from 200 samples is;
  - why percentiles cannot be averaged across instances or intervals, and merging histograms instead (HdrHistogram; Phase 7's `metrics` for recording);
  - tail amplification under fan-out: the chance that at least one of N calls is slow, simulated and compared with Dean and Barroso; hedged requests as a mitigation, linking Phase 7;
  - reporting a latency claim: the percentile, the window, the sample count and the spread.
- **`queueing-theory`** owns the intuition for why latency climbs with load. It covers:
  - Little's Law with its stability assumption and units, applied to sizing a pool or a concurrency limit (link Phase 2's `connection-pooling`);
  - the utilization–latency curve: M/M/1's prediction, a simulation in both runtimes, and the reference service measured across a sweep of arrival rates from 10% to beyond saturation;
  - why several servers flatten the curve, and why variance in service time steepens it (Kingman's formula), each shown by simulation;
  - what happens past saturation (the queue grows without bound) and what that means for timeouts, linking Phase 7's `backpressure` and `resilience-patterns`;
  - choosing a utilization target as a tradeoff between cost and tail latency, argued both ways.

---

### Task 4: Where effort pays

**Files:** create, in `docs/04-caching-and-performance/`: `common-performance-wins.md` and `cache-theory.md`.

**Interfaces:**
- Consumes: Tasks 2 and 3 (the reference workload, the terms and the measuring method).
- Produces: the terms `cache-theory` owns, and its miss-ratio curve for the reference request stream, which Parts B and C cite when sizing caches.

- [ ] **Step 1:** Run `topiccheck <the two files>`. Expected output: two `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read Tasks 2 and 3's topics, Phase 0's `tcp-fundamentals` and `serialization-formats`, Phase 2's `connection-pooling` and `n-plus-one`, and the scope notes.
- [ ] **Step 3:** Verify everything the topics claim, as in Task 2 Step 4. Each win is measured before and after on the reference service.
- [ ] **Step 4:** Run `topiccheck <the two files>`. Expected output: only `CHECKED`. Then LINKCHECK: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list: every before-and-after number with its spread; every library default set explicitly and its value in each runtime; the batch's Find-the-bug exercises by runtime with their evidence.
- [ ] **Step 6: Commit** with the message `docs(04-caching-and-performance): add common performance wins and cache theory`.

**Batch notes.**
- **`common-performance-wins`** owns the short list of changes that are usually worth measuring first. Each is shown before and after on the reference service, including where it did not help:
  - connection reuse: a client created per request against a shared one, for outbound HTTP (`httpx`, `fetch` with an explicit agent) and the database pool;
  - batching: N round trips against one, linking Phase 2's `n-plus-one` for the ORM side;
  - payload size: fields the client does not use, and pagination, linking Phase 5;
  - compression: gzip and Brotli on the article JSON, the CPU it costs, a minimum size, and content that is already compressed.

  Each item says how to tell, from a profile or a load test, that it is the bottleneck.
- **`cache-theory`** owns why caches work and what a hit is worth. It covers:
  - temporal and spatial locality, and Denning's working set;
  - hit ratio and byte hit ratio; expected latency and cost as `h × hit cost + (1 − h) × miss cost`, and the hit ratio a cache needs to pay for itself;
  - Zipf popularity: the share of requests the top 1% of IDs draw in the reference stream, computed and counted;
  - a miss-ratio curve for the reference stream, simulated in both runtimes for LRU, LFU and Belady's optimal policy across cache sizes from 0.1% to 20% of the IDs;
  - what the theory leaves out (invalidation, staleness, stampedes), with forward links to Part B and C topics.

  The decision not to cache is Part C's `when-not-to-cache`; link it.

---

### Task 5: Decision index heading and entries, verification

**Files:** `docs/decisions.md`, `CLAUDE.md`.

**Heading.** Add `## Caching and performance` to `docs/decisions.md` directly after the `## Security and identity` section, and add "Caching and performance" to the heading list in CLAUDE.md's Decision index section, directly after "Security and identity" on the same line (`Security and identity, Caching and performance,`), re-wrapping the paragraph if needed. No other change to CLAUDE.md.

**Decision entries.** Each entry is one line, and the question text below is verbatim. Each links at least the listed topics, with the topic's short title as link text and no `Phase N —` prefix. All go under the new heading.

- `**Which latency number goes in the target, and how is it measured?**`: `latency-statistics`, `load-testing`, Phase 7 `slos-and-error-budgets`
- `**How busy can this service run before latency climbs?**`: `queueing-theory`, `load-testing`, Phase 7 `capacity-planning`
- `**Where is the time going, and which tool finds it?**`: `profiling`, Phase 2 `finding-slow-queries`, Phase 0 `blocking-the-event-loop`
- `**Open or closed workload model for this load test?**`: `load-testing`, `queueing-theory`
- `**Is a cache worth it here at all?**`: `cache-theory`, `when-not-to-cache`, `common-performance-wins`

The spec's other decisions start with a Part B or C topic and are added by those parts. A Task 2–4 topic that added a decision subsection outside the five named in Global Constraints is linked by extending the entry its report named.

- [ ] **Step 1: Run the checks and see them fail**

```bash
grep -qx '## Caching and performance' docs/decisions.md || echo NO-HEADING
grep -q 'Security and identity, Caching and performance' CLAUDE.md || echo NO-CLAUDE-HEADING
for q in 'Which latency number goes in the target, and how is it measured' 'How busy can this service run before latency climbs' 'Where is the time going, and which tool finds it' 'Open or closed workload model for this load test' 'Is a cache worth it here at all'; do grep -qF "$q" docs/decisions.md || echo "NO-ENTRY: $q"; done
for t in docs/04-caching-and-performance/[a-z]*.md; do grep -q "### What would change the answer" "$t" && { grep -q "$(basename $t)" docs/decisions.md || echo "UNINDEXED $(basename $t)"; }; done
grep '^- ' docs/decisions.md | grep -v '^- \*\*[^*]*?\*\* — \[' && echo BAD-ENTRY-FORMAT
```

Expected output: `NO-HEADING`, `NO-CLAUDE-HEADING`, five `NO-ENTRY` lines, then `UNINDEXED` for `cache-theory.md`, `latency-statistics.md`, `load-testing.md`, `profiling.md` and `queueing-theory.md` (plus any topic that added the subsection outside the five). No existing entry links a Part A topic. No `BAD-ENTRY-FORMAT`.

- [ ] **Step 2:** Add the heading in both files, and the five entries.
- [ ] **Step 3: Verify.**
  - Re-run Step 1. Expected output: nothing.
  - `topiccheck docs/04-caching-and-performance/[a-z]*.md`: only `CHECKED`.
  - BULLETCHECK: `269`, `MATCH`. LINKCHECK: `CLEAN`.
  - The slug and count checks below.

```bash
find docs -name README.md -not -path 'docs/superpowers/*' -exec grep -hoP '^- \[.*\]\(\K[a-z0-9-]+\.md(?=\))' {} + | sort | uniq -d | grep . || echo UNIQUE
ls docs/04-caching-and-performance/[a-z]*.md | wc -l    # 6
awk '/^## Caching and performance/{c=1;next} /^## /{c=0} c && /^- /' docs/decisions.md | wc -l    # 5
```

- [ ] **Step 4: Commit** with the message `docs(04-caching-and-performance): decision index heading and entries for measuring`.

---

## Self-Review

| Requirement (spec) | Task |
|---|---|
| Part A topics: `latency-statistics`, `queueing-theory`, `profiling`, `load-testing`, `common-performance-wins`, `cache-theory` | 2, 3, 4 |
| Every Phase 4 scope note, phase-wide, slugs confirmed | 1 |
| `## Caching and performance` heading in `docs/decisions.md` and CLAUDE.md | 5 |
| Entries for decisions whose first topic is in Part A | 5 |
| Tool-heavy topics written as *how to choose* | 2 (`load-testing`, `profiling`) |
| Shared reference workload, defined once and reused by Parts B and C | Global Constraints, 2 |
| Laptop numbers relative only; differences inside the spread reported as none | `MEASURE` |
| Throwaway containers, `127.0.0.1` only; profilers needing `ptrace` in a container | `CONTAINER`, `PROFILE` |
| Load only against servers the task started | `LOAD` |
| Version checks against primary docs or by running the tool | Global Constraints (verified libraries and tools) |
| Link and slug integrity; no new topics | 1–5 (BULLETCHECK, LINKCHECK, slug check) |

Deviations from the spec, with reasons: the scope-note table has 23 cross-phase pairs, not about a dozen, because reading each partner bullet found real boundaries the spec's list missed (`python-memory`, `node-memory`, `serialization-formats`, `resilience-patterns`, `read-replicas`, `statelessness`); one spec pair (`redis-beyond-caching` ↔ `distributed-locks`) is dropped, as the spec allows, with the reason in Task 1.
