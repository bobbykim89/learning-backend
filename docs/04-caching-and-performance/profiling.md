---
title: "Measuring first: profiling Python and Node"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-20
---

## What it is

Profiling finds where the time goes inside one application process. This topic owns that question and
is written as *how to choose a profiler*. Causing, detecting and fixing a blocked event loop is [Phase 0
— Blocking the event loop](../00-mental-models/blocking-the-event-loop.md); finding the slow query from
the database's side is [Phase 2 — Slow query logs and
`pg_stat_statements`](../02-data/performance/finding-slow-queries.md); memory, garbage collection and
leaks are [Phase 11 — Python memory](../11-advanced/python-memory.md) and [Phase 11 — Node
memory](../11-advanced/node-memory.md).

Four terms, used with these meanings throughout Phase 4:

- **Wall-clock time:** real time elapsed between two points, including time spent waiting on a socket,
  a lock or the scheduler.
- **CPU time:** time a CPU spent executing the process's own instructions, user plus kernel. Waiting
  adds none. [CPU-bound vs I/O-bound](../00-mental-models/cpu-bound-vs-io-bound.md) compares the two.
- **Deterministic profiler:** one that records every function call and return. Python's docs: "all
  *function call*, *function return*, and *exception* events are monitored, and precise timings are made
  for the intervals between these events". It gives exact call counts, and its cost is paid per call.
- **Sampling profiler:** one that looks at the stack at intervals and counts which functions it finds.
  Its cost is paid per sample, so it follows the sampling rate, not the number of calls; its shares are
  estimates, and it gives no call counts.

**The properties that differ between profilers**, with current tools as examples:

| Tool (version run) | Kind | How it runs | Waiting appears as |
|---|---|---|---|
| `cProfile` (CPython 3.14.8) | deterministic | in-process: wraps the program or `enable()`/`disable()` | nothing: a suspended coroutine is charged no time |
| `py-spy` 0.4.4 | sampling, 100 Hz default | another process, reading the target's memory (needs `ptrace`) | dropped by default; with `--idle`, stacks ending in the event loop |
| Node `--cpu-prof` (V8, Node 24.24.0) | sampling, 1,000 µs default | in-process flag; writes a `.cpuprofile` on exit | a node named `(idle)` |
| Node `--prof` + `--prof-process` | sampling ("ticks") | in-process flag; writes a V8 log | a C++ symbol in libc (`__syscall_cancel_arch_end`, 61.5% of ticks here) |
| clinic.js 13.0.0 | wrapper tool | `clinic flame -- node app.js` | did not run on Node 24.24.0 (below) |

The README of clinic.js says it "is not being actively maintained".

## Why it exists (what came before)

gprof (Graham, Kessler and McKusick, 1982) already combined the two methods: compiler-inserted call
counting and program-counter sampling. Python shipped deterministic profilers (`profile`, then the C
`cProfile`); the 3.15 docs deprecate the pure-Python one and add a sampling module. Sampling from
outside the process, as py-spy does, came from the need to profile a production process without
restarting it or loading anything into it. Flame graphs (Gregg; CACM 2016) answered the next
problem: a sampling profiler returns thousands of distinct stacks, and a table of functions hides which
path made one expensive. Continuous profiling samples a whole fleet at a low rate all the time (Google-Wide
Profiling, Ren et al., 2010).

## Smallest example

Setup: the [reference workload](load-testing.md#the-reference-workload); AMD Ryzen 7 5800X, 16 logical
CPUs; code run on the host pinned to two physical cores. First, one runtime's profiler over pure CPU work:
rendering the stream's first 2,000 articles, once without and once with the profiler.

```python
import cProfile
import os
import pstats
import time

import psycopg
from markdown_it import MarkdownIt

md = MarkdownIt("commonmark")
ids = [int(line) for line in open("../data/stream.txt")][:2000]  # the reference stream's first 2,000
with psycopg.connect(os.environ["DATABASE_URL"]) as conn:
    bodies: dict[int, str] = dict(conn.execute("SELECT id, body_md FROM articles WHERE id = ANY(%s)", (ids,)).fetchall())


def render_all() -> float:
    start = time.perf_counter()
    for i in ids:
        md.render(bodies[i])
    return (time.perf_counter() - start) * 1000


render_all()                                   # warm-up: imports, caches
plain = render_all()
prof = cProfile.Profile()
prof.enable()
profiled = render_all()
prof.disable()
print(f"{len(ids)} renders: {plain:.0f} ms plain, {profiled:.0f} ms under cProfile")
pstats.Stats(prof).sort_stats("tottime").print_stats(4)
```

```typescript
import { readFileSync, writeFileSync } from "node:fs";
import { Session } from "node:inspector/promises";
import MarkdownIt from "markdown-it";
import pg from "pg";

const md = new MarkdownIt("commonmark");
const ids = readFileSync("../data/stream.txt", "utf8").trim().split("\n").slice(0, 2000).map(Number);
const client = new pg.Client({ connectionString: process.env.DATABASE_URL });
await client.connect();
const { rows } = await client
  .query<{ id: string; body_md: string }>("SELECT id, body_md FROM articles WHERE id = ANY($1)", [ids])
  .finally(() => client.end());
const bodies = new Map(rows.map((r) => [Number(r.id), r.body_md]));

const renderAll = (): number => {
  const start = performance.now();
  for (const id of ids) md.render(bodies.get(id) ?? "");
  return performance.now() - start;
};

renderAll(); // warm-up: module load, JIT
const plain = renderAll();
const session = new Session();
session.connect();
await session.post("Profiler.enable");
await session.post("Profiler.setSamplingInterval", { interval: 1000 }); // µs, the --cpu-prof default
await session.post("Profiler.start");
const profiled = renderAll();
const { profile } = await session.post("Profiler.stop");
session.disconnect();
writeFileSync("render.cpuprofile", JSON.stringify(profile));
console.log(`${ids.length} renders: ${plain.toFixed(0)} ms plain, ${profiled.toFixed(0)} ms under the sampler`);
```

Three runs each, median [min–max]: Python (markdown-it-py 4.4.0) 2,850 ms [2,821–2,874] plain and
8,203 ms [8,169–8,258] under `cProfile`, 2.9 times as long; Node (markdown-it 15.1.1) 228 ms
[225–229] plain and 227 ms [227–229] sampled, no difference measured. The top of the Python table:

```text
   ncalls  tottime  percall  cumtime  percall filename:lineno(function)
  2587948    0.354    0.000    0.354    0.000 {method 'append' of 'list' objects}
130141/46866    0.321    0.000    2.034    0.000 markdown_it/rules_block/list.py:101(list_block)
38802/2000    0.303    0.000    3.017    0.002 markdown_it/parser_block.py:60(tokenize)
   587477    0.303    0.000    0.523    0.000 <string>:2(__init__)
```

A deterministic profiler charges its own per-call cost to whatever makes the most calls, so
`list.append`, 2.6 million times, tops the table.

**Profiling the running service** at 50% of its saturation throughput (Python 220 req/s, Node 1,500
req/s), 10 s warm-up and 30 s measured, three runs, interleaved with unprofiled runs:

```bash
python -m cProfile -o svc.prof -m uvicorn app:app --host 127.0.0.1 --port $PY_PORT --loop uvloop --http httptools
docker run --rm --cap-add SYS_PTRACE ... python:3.12-slim   # py-spy only inside its own container
py-spy record --pid $PID --idle --format raw --output spy.txt --duration 42
node --cpu-prof --cpu-prof-dir=prof dist/server.js
node --prof --logfile=v8.log --no-logfile-per-isolate dist/server.js && node --prof-process v8.log
```

The four container rows ran on Docker Desktop: in its VM, on four vCPUs (`--cpuset-cpus 0,1,8,9`) that
float across the host's CPUs, with py-spy sharing them with the service. Compare them with each other,
not with the host rows.

```text
profiler                          CPU per request        p50 ms               p99 ms
Python, none (host, CPython 3.14) 2.11 ms [2.11–2.12]    3.14 [3.14–3.14]     4.28 [4.28–4.32]
Python, cProfile                  5.06 ms [5.03–5.07]    1,531 (saturated: 197.5 req/s completed, 371 dropped)
Python, none (container, 3.12)    2.35 ms [2.35–2.36]    2.87 [2.87–2.90]     11.38 [10.41–12.04]
Python, py-spy 100 Hz             2.38 ms [2.38–2.39]    3.03 [3.02–3.05]     12.95 [12.16–13.48]
Python, py-spy 1,000 Hz           2.87 ms [2.82–2.89]    4,242 (collapsed: 160.8 req/s, 511 failed)
Python, py-spy 1,000 Hz nonblock  2.41 ms [2.35–2.41]    2.95 [2.88–2.95]     11.21 [11.09–11.68]
Node, none                        287 µs [286–288]       0.93 [0.93–0.94]     1.81 [1.78–1.89]
Node, --cpu-prof                  304 µs [304–304]       0.95 [0.94–0.95]     1.82 [1.77–1.94]
Node, --prof                      308 µs [307–311]       0.95 [0.95–0.96]     1.89 [1.89–1.92]
```

`cProfile` took 2.4 times the CPU per request and pushed the service past saturation at half load.
py-spy pauses the target for each sample by default: at 100 Hz it added 0.16 ms to the median (the
spreads do not overlap), at 1,000 Hz the service collapsed, and `--nonblocking` at 1,000 Hz showed no
difference from no profiler. Both V8 profilers added 6–7% CPU per request. clinic.js 13.0.0's `flame`
and `doctor` exited at once, printing only a `DEP0174` deprecation warning and never starting the
service.

**Where the reference service's time goes.** Share of samples with each category on the stack, over
each whole profile, a second or two of idle before and after the load included (three runs; categories
overlap where one calls another):

```text
                     Python, py-spy --idle (~4,197 samples)   Node, --cpu-prof (~40,400 samples)
waiting (loop idle)  48.7% [47.4–50.0]                        62.9% [62.7–63.0]  "(idle)"
Markdown rendering   37.7% [37.5–38.6]                        20.2% [19.9–20.3]
database driver      7.1%  [6.3–7.2]   psycopg                5.3%  [5.1–5.4]   pg
JSON encoding        1.0%  [1.0–1.1]                          2.0%  [1.9–2.0]   JSON.stringify
garbage collector    (not separated)                          0.5%  [0.5–0.6]
```

Rendering is three quarters of the Python service's busy samples and over half of Node's. The waiting
half is not "the database": it is the event loop with nothing to run, which includes waiting for
PostgreSQL and waiting for the next request, which the profile cannot tell apart.

**`cProfile` under `asyncio`.** In each profiled run `get_article` showed 4.99 calls per request
(41,683 for 8,352 in the median run): every resumption after an `await` starts a new call and every
suspension ends one. Its `cumtime`, 39.2–39.3 s, is the sum of the stretches it ran, not the time its
requests took; time suspended is charged to nothing in the handler. In Python the awaiting callers stay on the stack when a coroutine
resumes: Starlette's frames were under every py-spy sample inside markdown-it-py. In Node, code after an
`await` runs from the microtask queue: Express's frames were in none of the 8,160 samples inside
`md.render`.

**Reading a flame graph.** Gregg: "The x-axis shows the stack profile population, sorted
alphabetically (it is not the passage of time)", and "the y-axis shows stack depth". Each box is a
function, the boxes on it are what it called, and its width is the number of samples in which it was on
the stack. A function called from many places appears as many narrow boxes. With `--idle`, half the
reference service's graph is one wide tower ending in the event loop.

### Find the bug

py-spy's raw output is one line per distinct stack, frames separated by `;`, then a sample count. A
helper that reports each function's share of samples:

```python
import re
from collections import Counter


def frame_name(frame: str) -> str:
    return re.sub(r":\d+\)$", ")", frame)  # "f (mod.py:12)" -> "f (mod.py)": one key per function


def inclusive_shares(path: str) -> dict[str, float]:
    """Share of samples with each function on the stack, from `py-spy record --format raw`."""
    on_stack: Counter[str] = Counter()
    total = 0
    with open(path) as f:
        for line in f:
            stack, _, count = line.rstrip("\n").rpartition(" ")
            n = int(count)
            total += n
            for frame in stack.split(";"):
                on_stack[frame_name(frame)] += n
    return {name: hits / total for name, hits in on_stack.items()}
```

<details><summary>Answer</summary>

A function that appears more than once in one stack is counted once per appearance, so its share is
inflated and can pass 100%. On the three 100 Hz profiles above: Starlette's
`wrap_app_handling_exceptions.<locals>.wrapped_app`, twice in every request's stack, came out at
96.0–101.5% against a true 48.3–51.1%; markdown-it-py's `ParserBlock.tokenize`, repeated in stacks
through nested blocks such as list items, at 21.3–22.3% against 14.7–15.0%. Count each function once
per stack:

```python
            for name in {frame_name(frame) for frame in stack.split(";")}:
                on_stack[name] += n
```

</details>

## Tradeoffs & when it's wrong

**Deterministic or sampling.** For deterministic: exact call counts, which are the evidence for
chattiness (how many `execute` calls one request made; see [Phase 2 — The N+1
problem](../02-data/orms-and-access-layers/n-plus-one.md)), no sampling error on short runs, and in
Python it ships with the runtime and needs no privileges. Against: its cost is per call, so it distorts
exactly the code that makes many small calls, a parser or a template engine: 2.9 times the render time,
2.4 times the service's CPU per request, and `list.append` promoted to the top of the table. For
sampling: cost set by the rate, not the code (6–7% for both V8 profilers, 0.16 ms of median for py-spy
at 100 Hz), shares that are not inflated by call counts, and, for py-spy, a process that needs no
restart. Against: shares are estimates with sampling error, there are no call counts, and an attaching
sampler needs `ptrace` and may pause the target. Recommendation: sample first, on anything that serves
traffic; reach for a deterministic profiler on a test harness when the question is how many calls.

**Wall-clock or CPU time.** A CPU-time view answers "what is the processor doing", and is enough for a
CPU-bound service. A wall-clock view with idle time included answers "what is a request waiting for",
but in an async service the wait belongs to the event loop, not to the request that caused it; that
question needs a timer per request or a trace ([Phase 7 — Distributed
tracing](../07-reliability-and-operations/distributed-tracing.md)).

**Restart with a flag, or attach.** A flag (`cProfile`, `--cpu-prof`, `--prof`) costs a restart and
reproduces nothing that needed a long-running process to happen. Attaching (py-spy) profiles the
process that is misbehaving now, at the price of a capability: `--cap-add SYS_PTRACE` in a container.

### What would change the answer

- **Is the suspect code made of many small calls (a parser, a serializer, a template engine)?** Then a
  deterministic profiler misleads; sample instead. If the question is how many times something ran per
  request, only a deterministic profiler, or a counter, answers it.
- **Is the service waiting more than computing (wall-clock time well above CPU time)?** Then a CPU
  profile describes the small busy part; include idle samples and pair the profile with per-request
  timing and the database's view. If it is CPU-bound, a CPU sampling profile is the whole story.
- **Can you restart the process with a flag?** If yes, `--cpu-prof` or `cProfile` on a copy is the
  simplest. If the problem lives in the running process, attach with py-spy, which needs `SYS_PTRACE`;
  for Node, attaching through the inspector was not tried here.
- **Will the profiler run while real traffic is served?** Then sample at the default rate, non-blocking
  where offered, and never deterministically (the service saturated at half load). On a test harness,
  overhead only skews the numbers.
- **Is this Python on asyncio?** Then read `cProfile`'s call counts and times per resumption, not per
  request, and prefer py-spy's stacks. In Node, expect callers to vanish after each `await`.

## Failure modes & operational cost

- **What a profile cannot show.** Time a request spent queued before its handler ran is in no stack:
  it is the gap between the load test's latency and the handler's own time ([queueing
  theory](queueing-theory.md)). Time spent inside PostgreSQL is in another process; this one only shows
  waiting ([Phase 2 — Slow query logs](../02-data/performance/finding-slow-queries.md)).
- **The observer changes the observed.** `cProfile` saturated the Python service at 50% load; py-spy at
  1,000 Hz, pausing the target, collapsed it (511 failed requests).
- **Misread output.** `--prof` charged the waiting to a libc symbol and left 10.9% [10.8–10.9] of ticks
  "Unaccounted"; py-spy without `--idle` drops waiting samples, so its shares are of busy time only;
  with `--native`, uvloop's C frames (`uv_run`, `Loop__run`) appear under the Python ones.
- **An unmaintained tool.** clinic.js did not start on Node 24.24.0.
- **Permissions.** py-spy needs `ptrace`; grant `SYS_PTRACE` to one container, never `--privileged`.
  `py-spy dump --locals` prints local variables, which can hold secrets; a profile names files, paths and
  functions. Keep profiles on the machine; never upload one to a hosted viewer.
- **Continuous profiling** (not run here): an agent on every host, storage for profiles, and the same
  data-exposure question at fleet scale; its overhead claims are the vendor's.

## Open questions / to verify

Checked in this session, by running them: py-spy 0.4.4 (container, CPython 3.12.13, `SYS_PTRACE` only)
flags `--idle`, `--native`, `--rate`, `--nonblocking`, `dump`; Node 24.24.0 `--cpu-prof`, `--prof`,
`--prof-process`; clinic.js 13.0.0 failing to start. Not checked:

- `cProfile`'s default timer, wall-clock or CPU, in CPython 3.14; the 3.15 `profiling.sampling` module
  the docs describe.
- py-spy on CPython 3.14 (the host's runtime); py-spy's overhead on a CPU-bound service at saturation.
- Linux `perf` (would need a kernel setting changed); attaching to Node through `--inspect`; what clinic.js
  does on older Node versions.
- Continuous profilers (Pyroscope, Parca, Datadog, Google Cloud Profiler) and their overhead claims.

## Sources

- [Python — The Python Profilers](https://docs.python.org/3/library/profile.html) (3.15 docs, read 2026-12-20)
- [py-spy README](https://github.com/benfred/py-spy) and `py-spy record --help` (0.4.4)
- [Node.js 24 — Command-line options](https://nodejs.org/docs/latest-v24.x/api/cli.html): `--cpu-prof`, `--cpu-prof-interval`, `--prof`, `--prof-process` (read 2026-12-20)
- [clinic.js README](https://github.com/clinicjs/node-clinic) (read 2026-12-20)
- Brendan Gregg, "The Flame Graph", Communications of the ACM 59(6), 2016; [Flame Graphs](https://www.brendangregg.com/flamegraphs.html)
- Graham, Kessler and McKusick, "gprof: a Call Graph Execution Profiler", SIGPLAN 1982
- Ren et al., "Google-Wide Profiling: A Continuous Profiling Infrastructure for Data Centers", IEEE Micro, 2010
