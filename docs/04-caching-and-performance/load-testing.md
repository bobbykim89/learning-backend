---
title: Load testing with k6 and Locust
phase: 04-caching-and-performance
status: learning
updated: 2026-12-20
---

## What it is

A load test drives a service with a modelled workload and reads what comes back. This topic owns both
halves: modelling the workload (who sends requests, when, for which keys) and reading the result (which
numbers can be trusted). It is written as *how to choose a load-testing tool*. What a percentile means
is [Latency statistics](latency-statistics.md); why latency climbs as a service gets busy, and the
terms arrival rate, throughput and utilization, are [Little's Law and queueing
theory](queueing-theory.md); running tests in a pipeline is [Phase 9 — Load, soak, spike, and stress
tests as part of the pipeline](../09-testing-and-quality/performance-tests-in-ci.md).

**Two workload models.** Schroeder, Wierman and Harchol-Balter (NSDI 2006) split workload generators
into those "based on a closed system model where new job arrivals are only triggered by job completions
(followed by think time)" and those based on "an open system model, where new jobs arrive independently
of job completions".

- **Open model:** requests arrive on their own schedule, whether or not earlier ones have finished. The
  arrival rate is the input; how many requests are in flight is an output. It fits many independent
  users, such as a public site, whose next request does not wait for your slow one.
- **Closed model:** a fixed number of users, each sending a request, waiting for the response, thinking,
  and sending the next. The user count and think time are inputs; the arrival rate is an output, and it
  falls when the service slows. It fits a fixed population: eight batch workers, or a caller that reaches
  you through a pool of ten connections.

**Coordinated omission:** a client that waits for each response before sending the next stops sending
while the service stalls, so the requests that would have arrived during the stall, and waited, are
never sent and never measured. The percentiles then describe a gentler workload than the one modelled.
The term is Gil Tene's (from talks; the wrk2 README is the closest written source): "the load generator
coordinating with the server to avoid measurement during high latency periods". A closed-model client
does this by construction. An open-model generator avoids it only while it can still send on schedule.

**What differs between load-testing tools**, with k6 v2.4.0 and Locust 2.48.0 (both run here) as
current examples:

| Property | Why it matters | k6 | Locust |
|---|---|---|---|
| Open-model support | Only an open generator shows a stall at its real size | `constant-arrival-rate`, `ramping-arrival-rate` executors | No: each user is a closed loop; `wait_time` can only slow it down |
| Script language | Who maintains the test, which client libraries it can call | JavaScript on k6's own runtime (not Node) | Python, any library |
| Generator cost | One box must out-run the service | 0.12 cores at 220 req/s, 0.74 at 3,000 | 0.16 cores at 220 req/s |
| Distributed generation | When one box is not enough | By splitting a test across instances (not run here) | Built-in master and workers (not run here) |
| Output | Whether you can recompute a statistic | Per-request CSV or JSON, summary export | Aggregated CSV; per-request only through an event hook |

**What to check in every run**, before reading a single percentile: completed rate equal to offered
rate; for an open-model run, k6's `dropped_iterations` at 0 (an iteration k6 could not start on schedule
because no virtual user was free is counted there, not measured); no errors; in-flight requests, or the
p99 per third of the window, not rising; the generator's own CPU well under its share; the warm-up
excluded; three runs, with the spread stated; and comparisons only between runs interleaved in one
session (two clean sets at 400 req/s from two sessions gave p99 9.76–11.13 and 11.70–12.90 ms).

### The reference workload

Every Phase 4 measurement uses this workload; later topics link here instead of restating it. The code
and the exact commands live in the scratchpad, not in this repository.

- **Data.** PostgreSQL 18.7 with default settings: `authors(id, display_name)` and `articles(id,
  author_id, slug, title, body_md, updated_at)`, 1,000 authors and 100,000 articles with Markdown bodies
  of 2–8 KiB (mean 5,278 bytes), generated from seed 42; 259 MB on disk, twice `shared_buffers`.
- **Endpoint.** `GET /articles/{id}` reads one article joined to its author, renders `body_md` to HTML
  per request in CommonMark mode, and answers JSON `{id, slug, title, author, html, updated_at}`. An
  unknown ID, or one that is not a positive `bigint`, answers `404` `{"error":"not_found"}`. Both services
  answered 3,043 requests byte-identically, including `0`, `-1`, `abc` and `9223372036854775808`.
- **Services.** Python: FastAPI 0.168.3 on Uvicorn 0.58.0 (one process, uvloop, httptools), an
  async `psycopg_pool` of 10, markdown-it-py 4.4.0, CPython 3.14.8. Node: Express 5.3.0 on Node 24.24.0,
  one process, a `pg` 8.23.1 pool of 10, markdown-it 15.1.1. Both on 127.0.0.1, keep-alive 5 s.
- **Keys.** Zipf with exponent 1.0 over the 100,000 IDs, popularity ranks shuffled onto IDs (seed 7),
  one stream of 1,000,000 requests drawn once (seed 11) and replayed in order across the whole test, so
  every run sees the same keys. Breslau et al. found web requests "Zipf-like" with "the exponent varying
  from trace to trace": 1.0 is a chosen value, not a measured one. The most popular ID gets 8.24% of requests, the top 100 get 43.0%, the top
  1,000 get 62.0%; 80,808 distinct IDs appear.
- **Load.** k6's `constant-arrival-rate` (open model), 100 preallocated and at most 1,000 virtual users;
  10 s of warm-up discarded, then 30 s measured; three runs per data point, median and min–max reported.
- **Saturation throughput**, measured here: the highest offered rate at which three runs all had no
  dropped iteration, no error, and a completed rate within 1% of the offered rate, while the next step up
  failed at least one run. **Python 440 req/s; Node 3,000 req/s.** Later topics state rates as a fraction
  of these. Each is the clean-run threshold from one session, a reference point, not a ceiling or a safe
  rate: a later Python sweep passed the same test at 484 req/s while its queue grew ([past
  saturation](queueing-theory.md#smallest-example)).
- **Machine.** AMD Ryzen 7 5800X, 8 cores and 16 logical CPUs. Service and generator ran on separate
  physical cores; PostgreSQL ran in Docker Desktop's VM, whose threads float over every CPU along with
  other containers and the desktop. That shows up as noise: 2 of 6 Python runs at 400 req/s were
  disturbed, one collapsing into 1,999 failed requests.

## Why it exists (what came before)

Early tools ran N threads in a loop: a closed model by construction. Schroeder et al. found "Most of
these generators/benchmarks assume a closed system model", and that "For a given load, mean response
times are significantly lower in closed systems than in open systems". Tene's talks made the same point
about percentiles. Open-model generators followed: wrk2 "measures response latency from the time the
transmission should have occurred", and k6 has arrival-rate executors. Locust kept closed users: "Wait
time can only constrain the throughput, not launch new Users to reach the target."

## Smallest example

Setup: the reference workload's Python service, k6 v2.4.0 pinned to its own cores. The open-model script
replays the stream (`replay.js`, comments trimmed):

```javascript
import http from "k6/http";
import exec from "k6/execution";
import { SharedArray } from "k6/data";

const ids = new SharedArray("ids", () => JSON.parse(open(__ENV.STREAM || "../data/stream.json")));
const BASE = __ENV.BASE_URL;
const RATE = Number(__ENV.RATE);
const WARMUP = __ENV.WARMUP || "10s";
const DURATION = __ENV.DURATION || "30s";
const warmIters = RATE * parseInt(WARMUP, 10); // iterations the warm-up scenario schedules

const scenario = (startTime, duration) => ({
  executor: "constant-arrival-rate",
  rate: RATE,
  timeUnit: "1s",
  duration,
  startTime,
  preAllocatedVUs: Number(__ENV.PREALLOC || 100),
  maxVUs: Number(__ENV.MAXVUS || 1000),
});

export const options = {
  discardResponseBodies: true,
  scenarios: { warmup: scenario("0s", WARMUP), measure: scenario(WARMUP, DURATION) },
  // summaryTrendStats and per-scenario thresholds (reporting only) elided
};

export default function () {
  const i = exec.scenario.iterationInTest + (exec.scenario.name === "measure" ? warmIters : 0);
  http.get(`${BASE}/articles/${ids[i % ids.length]}`, { tags: { name: "article" } });
}
```

The closed-model comparison is the same request in a `constant-vus` scenario with `sleep(THINK)` after
it. Locust's version of the same reader, 22 users each paced at 10 requests a second:

```python
import os
from itertools import count

from locust import HttpUser, constant_throughput, task

IDS = [int(line) for line in open(os.environ.get("STREAM", "../data/stream.txt"))]
_next = count()


class Reader(HttpUser):
    wait_time = constant_throughput(10)

    @task
    def article(self) -> None:
        self.client.get(f"/articles/{IDS[next(_next) % len(IDS)]}", name="/articles/{id}")
```

```bash
RATE=220 BASE_URL=$URL taskset -c 4-7,12-15 k6 run --no-usage-report --out csv=run.csv.gz replay.js
taskset -c 4-7,12-15 locust -f locustfile.py,hooks.py --headless -u 22 -r 100 -t 40s -H $URL
```

(`hooks.py`, not shown, wrote each request's send time and duration through Locust's `request` event.)

**Open against closed at the same nominal rate.** 400 req/s (91% of saturation): open at 400 req/s,
against 40 closed users thinking 100 ms (40 / 0.1 s = 400 req/s if responses took no time). k6
`http_req_duration`, 30 s measured, median of three runs [min–max]. The closed users ran from the
start of the warm-up, their first requests staggered across one think time:

```text
model                     completed req/s       p50 ms              p99 ms               p99.9 ms
open, 400 req/s           400.0 [400.0–400.0]   4.94 [4.91–4.94]    11.02 [9.76–11.13]   22.06 [18.42–33.15]
closed, 40 users, 100 ms  379.4 [379.4–379.6]   4.64 [4.60–4.65]    9.65 [9.40–10.44]    16.76 [15.42–23.06]
```

The closed run delivered 5% less load than its nominal rate, because each user's cycle is think time
plus response time, and its median was lower because the service was less busy. At p99 and p99.9 the
spreads overlap: in steady state, no difference was measured in the tail. An earlier closed script
started all 40 users as the window opened: 28–30 requests over 30 ms in its first 90 ms (40 at about
2 ms of CPU each) put its p99.9 at 62.9 ms [59.3–63.8]. That was the script's start, not the model.

**A 3 s stall.** At 220 req/s (50%), the service was stopped with `SIGSTOP` about 24 s into each run
and resumed 3 s later. Requests in the measured window, and their latency (for k6's open model,
`iteration_duration`, timed from the iteration's start; in the 700-user runs starts stayed on schedule
through the stall, the largest gap between them 7.8–14.5 ms; otherwise the tool's request timer). The
closed row was measured in a later session than the other three:

```text
generator                         sent    not sent        p90 ms                  p99 ms
k6 open, 100 VUs preallocated     6,318   283 dropped     157.8 [151.6–164.3]     2,873.9 [2,869.1–2,874.0]
k6 open, 700 VUs preallocated     6,601   0 dropped       919.4 [917.3–1,373.1]   3,923.8 [2,924.8–3,932.3]
k6 closed, 22 users, 100 ms       5,713   (887 fewer)     4.48 [4.44–4.49]        7.24 [6.84–8.00]
Locust, 22 users at 10/s each     5,892   (708 fewer)     40.15 [39.86–40.19]     48.33 [48.11–48.81]
```

The closed client reported a p99 of 7.2 ms for a service that answered nothing for 3 s: 22 requests
waited, and the 660 that would have arrived during the stall were never sent. The stall shows only at
p99.9, 2,999 ms in the closed run and 3,008 ms in Locust's, whose p99 showed no difference measured:
48.64 ms [48.48–48.87] without the stall, 48.33 [48.11–48.81] with it. The open run with enough
virtual users sent all 6,601 and put the stall into p90. With 100 preallocated, k6 could not start new
users fast enough, dropped 283 iterations, and its p90 fell to 158 ms: the open model had become
partly closed, and `dropped_iterations` was the only sign. In two of the 700-user runs,
`http_req_duration`'s p99 was 1.8 s against `iteration_duration`'s 3.9 s: up to 2.1 s fell outside
the request timer, for a reason not established.

**Which keys.** The same 220 req/s with three key streams, three runs each (the script without its
`name` tag, so each result carried its ID):

```text
keys                            p50 ms              p99 ms              blocks read outside shared_buffers
Zipf stream (reference)         3.13 [3.13–3.13]    4.32 [4.27–4.36]    3 [0–35]
one ID (the most popular)       3.52 [3.52–3.53]    4.78 [4.72–4.86]    12 [0–2,202]
uniform over 100,000 IDs        3.02 [3.02–3.03]    4.37 [4.32–4.47]    4,937 [4,855–5,188]
```

The single hot ID looked 12% slower at p50, because that article's body is 6,063 bytes against a
5,278-byte mean, and it never left PostgreSQL's buffer cache: it measured one article and a cache.
Uniform keys read far more blocks from outside `shared_buffers` (the counter is database-wide, so
autovacuum may explain the one 2,202). With a cache in front (see [Caching patterns](caching-patterns.md)),
one key measures only the cache.

### Find the bug

A quick test of the article endpoint at half of saturation, using the reference stream; the first 10 s
are dropped as warm-up when the CSV is read:

```javascript
import http from "k6/http";
import { SharedArray } from "k6/data";

const ids = new SharedArray("ids", () => JSON.parse(open("./stream.json")));

export const options = {
  scenarios: {
    reads: {
      executor: "constant-arrival-rate",
      rate: 220,
      timeUnit: "1s",
      duration: "40s",
      preAllocatedVUs: 100,
      maxVUs: 1000,
    },
  },
  thresholds: { dropped_iterations: ["count==0"], http_req_failed: ["rate==0"] },
};

export default function () {
  http.get(`${__ENV.BASE_URL}/articles/${ids[__ITER % ids.length]}`);
}
```

<details><summary>Answer</summary>

`__ITER` is "the current iteration number for a specific VU" (k6 docs), not for the test. Each of the
100 preallocated virtual users walks the stream from its own start, so the whole run requests the first
88 entries again and again, and the popularity the stream encodes is lost. Observed, 220 req/s, three
runs, the 30 s after a 10 s warm-up: 54 distinct IDs against 3,087 with the fix. Latency did not move
(p50 3.12 against 3.14 ms), because the reference service has no cache; replayed through a 1,000-entry
LRU (a simulation over the requested IDs), the same two key sequences give a [hit
ratio](cache-theory.md) of 99.3% against 50.8%. Both runs passed their thresholds. The fix counts
iterations across the scenario:

```javascript
import exec from "k6/execution";
// ...
  http.get(`${__ENV.BASE_URL}/articles/${ids[exec.scenario.iterationInTest % ids.length]}`);
```

</details>

## Tradeoffs & when it's wrong

**Open or closed.** For closed: when the callers really are a fixed population (a batch job's workers,
an internal client behind a pool of ten connections, a queue consumer), their rate does fall when the
service slows, and an open test overstates the load. It is self-limiting, so it cannot bury a fragile
staging service, and "how many concurrent users" is the number product owners ask about. Schroeder et
al.: a partly-open system behaves like a closed one "when the expected number of requests per session is
large". Against: it hides stalls (7.24 ms p99 across a 3 s outage) and cannot show the queue past
saturation, because it stops sending. For open: it is the only model that shows what independent users
see during a stall or past saturation. Against: the generator must be sized for the worst case (700
virtual users where 100 sufficed in steady state); it can tip a service into collapse, as one 400 req/s
run did; and k6 starts iterations evenly spaced (gaps of 4.545 ms at 220 req/s, 89–91% of them within
1 ms of that in whole-millisecond timestamps), smoother than independent arrivals, which [queueing
theory](queueing-theory.md) shows queue more. Recommendation: open for public traffic, closed only
where the real callers are a fixed pool; write down which.

**k6 or Locust.** For k6: open-model executors, raw per-request output, and a cheap generator. Against:
its JavaScript runs on k6's own runtime with k6's modules, not Node's, so a team's existing client code
may not carry over. For Locust: Python, any library, and built-in distributed workers. Against: closed
loops only; `constant_throughput` caps a user's rate and cannot make up for a slow response (196.4
req/s sent over a window holding the stall, 217.7 without); and here its own timer added latency.

### What would change the answer

- **Do your real callers wait for a response before sending the next?** If they are a fixed pool, model
  that population closed. If they arrive independently, as public users do, test open: a closed test
  will hide every stall.
- **Does the decision rest on the tail during a bad minute?** If so, run open with `dropped_iterations`
  at 0 and enough preallocated users for the worst stall. If only steady-state throughput matters, a
  closed run or a short open ramp is enough.
- **Is there a cache in the path, and is key popularity skewed?** If so, replay a measured or modelled
  key distribution; one key, or a per-user replay, measures the cache. If there is no cache and payload
  sizes are alike, the key choice matters less (p50 3.02–3.52 ms across three key streams here).
- **Who writes and maintains the test, in what language?** A Python team that needs arbitrary client
  libraries can live with Locust's closed model and calibrate its timer. Otherwise k6's open executors
  are the safer default.
- **Can one generator box out-run the service?** If not, use distributed generation and check every
  generator's CPU. If it can, one pinned k6 process (0.74 cores at 3,000 req/s here) is simpler.

## Failure modes & operational cost

- **The generator in the measurement.** Locust 2.48.0 reported p50 29.38 ms [29.16–29.66] at 217.7
  req/s, where k6 saw 3.13 ms and a plain `requests` loop 3.7 ms on the same service; `FastHttpUser`
  gave 26.5 ms in one 15 s run. Calibrate a generator against a known-fast target before trusting it.
- **A timer that starts late.** k6's `http_req_duration` missed up to 2.1 s of a stall that
  `iteration_duration` caught: with one request per iteration, read `iteration_duration`.
- **Shared CPUs and noise.** Generator and service on SMT siblings, or an unpinned neighbour such as a
  container VM, can move every number. Here they were on separate physical cores, and the same 400 req/s
  still gave p99 11.7–12.9 ms in one set of runs and 41–710 ms in another, for causes not isolated here.
- **Collapse past the edge.** One run at 91% of saturation never recovered from a transient: the pool
  timed out after 5 s, 1,999 requests failed, completions fell to 137/s. See [Phase 7 —
  Backpressure](../07-reliability-and-operations/backpressure.md).
- **Warm-up in the window.** First requests pay for connections, imports and JIT, and closed users
  started together arrive as one burst: discard the warm-up, and keep the same users running into the
  window.
- **Cost:** a dedicated generator box, a staging copy with production-shaped data, and three runs per
  number. A test aimed at a shared environment or a third-party API is load on someone else.

## Open questions / to verify

Checked in this session, by observation, on k6 v2.4.0 and Locust 2.48.0: even spacing of
`constant-arrival-rate` starts, `dropped_iterations` when users run out, `__ITER` per user, the stall
behaviour of each model, generator CPU. Not checked:

- Why `http_req_duration` and `iteration_duration` parted in two 700-user stall runs; why Locust's
  timer read 26–30 ms; whether either reproduces on another host.
- One run with 1,000 preallocated users at 500 req/s completed about 130 req/s for its first 12 s, as
  if new connections were the cost; not repeated.
- k6 and Locust distributed modes; which libraries and protocols k6 scripts can use; wrk2, Gatling,
  Vegeta, JMeter, Artillery; HdrHistogram's coordinated-omission correction.
- Whether real traffic's arrivals look Poisson, evenly spaced, or burstier: see
  [queueing theory](queueing-theory.md).

## Sources

- Schroeder, Wierman and Harchol-Balter, ["Open Versus Closed: A Cautionary Tale"](https://www.usenix.org/legacy/events/nsdi06/tech/full_papers/schroeder/schroeder_html/index.html), NSDI 2006
- Gil Tene, [wrk2 README](https://github.com/giltene/wrk2) (coordinated omission; a README, cited because no paper covers it) and the talk "How NOT to Measure Latency" (talk)
- [k6 — Open and closed models](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/), [constant-arrival-rate](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/), [Dropped iterations](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/dropped-iterations/), [Execution context variables](https://grafana.com/docs/k6/latest/using-k6/execution-context-variables/) (read 2026-12-20)
- [Locust — Writing a locustfile](https://docs.locust.io/en/stable/writing-a-locustfile.html), `wait_time` (read 2026-12-20)
- [HdrHistogram](https://hdrhistogram.github.io/HdrHistogram/)
- Breslau, Cao, Fan, Phillips and Shenker, ["Web Caching and Zipf-like Distributions: Evidence and Implications"](https://pages.cs.wisc.edu/~cao/papers/zipf-implications.html), INFOCOM 1999
