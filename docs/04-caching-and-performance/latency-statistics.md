---
title: "Latency statistics: why averages lie, p50/p95/p99, tail latency amplification"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-20
---

## What it is

This topic owns what a latency number means. Generating load and its measuring errors are [Load
testing](load-testing.md); recording histograms is [Phase 7 — Metrics](../07-reliability-and-operations/metrics.md);
choosing targets is [Phase 7 — SLIs, SLOs, error budgets](../07-reliability-and-operations/slos-and-error-budgets.md).
Three terms, used with these meanings throughout Phase 4:

- **Latency:** the time from a request's intended start to the last byte of its response, as the client
  sees it. A request that was due but not sent, because the client was stuck, is late from when it was
  due ([coordinated omission](load-testing.md)). Below, it is k6's `http_req_duration` in open-model runs
  with no dropped iteration. In the evenly spaced runs `iteration_duration`, which also counts the script
  and connection set-up, was 0.06–0.21 ms higher at p99: without a stall the two agree. [Load
  testing](load-testing.md) reads `iteration_duration` because in a stall the request timer missed up to
  2.1 s. The Poisson-like runs cannot use it: nine in ten of their iterations send nothing, which put
  its p99 3.1–23.1 ms below `http_req_duration`'s.
- **Percentile:** the p-th percentile of n samples is the smallest sample with at least p% of the
  samples at or below it (the nearest-rank definition). p50 is the median; at most 1 request in 100 is
  slower than p99.
- **Tail latency:** the high percentiles, p99 and beyond, and the requests that set them.

## Why it exists (what came before)

Monitoring long reported means: a sum and a count per interval are cheap to keep and add up across
servers. Percentiles need every sample or a histogram. HdrHistogram (Gil Tene) made the histogram cheap
with bounded error: "A Histogram's memory footprint is constant". Dean and Barroso (CACM 2013) made the
tail the subject: for a server whose p99 is one second, "If a user request must collect responses from
100 such servers in parallel, then 63% of user requests will take more than one second."

## Smallest example

Setup: the [reference workload](load-testing.md#the-reference-workload)'s Python service (CPython
3.14.8) on an AMD Ryzen 7 5800X, 16 logical CPUs; service on CPUs 0,1,8,9, k6 v2.4.0 on 4–7,12–15,
PostgreSQL on VM vCPUs 2,3,10,11 of Docker Desktop, whose VM floats over all CPUs. Open model, 10 s warm-up
discarded, 30 s measured, three runs per rate, all in one session; every run had no dropped iteration
and no error, and k6 used at most 0.38 cores. Spreads are min–max over the three runs.

**Mean against percentiles.** At 396 req/s, 90% of saturation, one run's 11,881 measured latencies
(one `#` per 1% of requests, rounded up):

```text
ms       requests
0–2           11  #
2–3          404  ####
3–4        2,162  ###################
4–5        4,123  ###################################
5–6        3,420  #############################
6–8        1,541  #############
8–10         121  ##
10–15         74  #
15–20         21  #
20–30          4  #
```

```text
rate (of saturation)   mean ms            p50 ms             p99 ms             p99.9 ms             max ms
220 req/s (50%)        3.10 [3.10–3.12]   3.14 [3.14–3.16]   4.35 [4.27–4.38]   6.94 [6.69–7.89]     10.12 [8.23–10.48]
396 req/s (90%)        4.95 [4.94–4.97]   4.83 [4.82–4.84]   9.36 [9.30–9.58]   18.37 [17.64–18.89]  22.51 [20.70–26.08]
```

The mean sat within 3% of the median at both rates: it describes the typical request well. It says
nothing about the right-hand side of the histogram: at 90%, p99.9 was 3.7 times the mean, and from 50%
to 90% the mean rose 1.6 times while p99.9 rose 2.6 times. With arrivals as irregular as independent
users' (the Poisson-like arrivals of [queueing theory](queueing-theory.md)) at the same rate, the mean
was 9.65 ms [9.65–9.72], p99 36.96 ms [34.87–40.46], and 63–64% of requests were faster than the mean.

**Computing a percentile.** Nearest rank picks a sample; interpolation draws a line between the two
samples nearest the rank. A histogram keeps a count per bucket instead of every sample:

```python
import math
from collections import Counter


def rank(p: float, n: int) -> int:
    """The nearest rank, ceil(p% of n), computed in integers: p/100 * n in floats can land above it."""
    if n == 0:
        raise ValueError("no samples")
    return max(1, -(-round(p * 1000) * n // 100_000))


def nearest_rank(sorted_ms: list[float], p: float) -> float:
    """The smallest sample with at least p% of the samples at or below it."""
    return sorted_ms[rank(p, len(sorted_ms)) - 1]


def interpolated(sorted_ms: list[float], p: float) -> float:
    """Linear interpolation between the two closest ranks."""
    if not sorted_ms:
        raise ValueError("no samples")
    h = (len(sorted_ms) - 1) * p / 100
    lo = math.floor(h)
    hi = min(lo + 1, len(sorted_ms) - 1)
    return sorted_ms[lo] + (h - lo) * (sorted_ms[hi] - sorted_ms[lo])


GROWTH = 1.01  # each bucket is 1% wider than the one below: values come back within 1%


def record(hist: Counter[int], ms: float) -> None:
    if not ms > 0:
        raise ValueError("latency must be positive")
    hist[math.ceil(math.log(ms) / math.log(GROWTH))] += 1


def merge(*hists: Counter[int]) -> Counter[int]:
    total: Counter[int] = Counter()
    for h in hists:
        total.update(h)
    return total


def hist_percentile(hist: Counter[int], p: float) -> float:
    target = rank(p, hist.total())
    seen = 0
    for bucket in sorted(hist):
        seen += hist[bucket]
        if seen >= target:
            return GROWTH**bucket  # the bucket's upper edge, in ms
    raise ValueError("no samples")
```

```typescript
/** The nearest rank, ceil(p% of n), computed in integers: p/100 * n in floats can land above it. */
export function rank(p: number, n: number): number {
  if (n === 0) throw new Error("no samples");
  return Math.max(1, Math.ceil((Math.round(p * 1000) * n) / 100000));
}

export function nearestRank(sortedMs: Float64Array, p: number): number {
  return sortedMs[rank(p, sortedMs.length) - 1];
}

export function interpolated(sortedMs: Float64Array, p: number): number {
  if (sortedMs.length === 0) throw new Error("no samples");
  const h = ((sortedMs.length - 1) * p) / 100;
  const lo = Math.floor(h);
  const hi = Math.min(lo + 1, sortedMs.length - 1);
  return sortedMs[lo] + (h - lo) * (sortedMs[hi] - sortedMs[lo]);
}

const GROWTH = 1.01; // each bucket is 1% wider than the one below: values come back within 1%

export function record(hist: Map<number, number>, ms: number): void {
  if (!(ms > 0)) throw new Error("latency must be positive");
  const bucket = Math.ceil(Math.log(ms) / Math.log(GROWTH));
  hist.set(bucket, (hist.get(bucket) ?? 0) + 1);
}

export function merge(...hists: Map<number, number>[]): Map<number, number> {
  const total = new Map<number, number>();
  for (const h of hists) for (const [bucket, n] of h) total.set(bucket, (total.get(bucket) ?? 0) + n);
  return total;
}

export function histPercentile(hist: Map<number, number>, p: number): number {
  const target = rank(p, [...hist.values()].reduce((a, b) => a + b, 0));
  let seen = 0;
  for (const bucket of Float64Array.from(hist.keys()).sort()) {
    seen += hist.get(bucket) ?? 0;
    if (seen >= target) return GROWTH ** bucket; // the bucket's upper edge, in ms
  }
  throw new Error("no samples");
}
```

On that run both runtimes gave p99 9.358 ms by nearest rank and 9.340 ms interpolated, and 11.372 and
11.374 ms over the window's first 200 requests: the methods differ by at most the gap between neighbouring
samples. Python's `statistics.quantiles(data, n=100, method="inclusive")` gave the interpolated values.

**How many samples.** The nearest-rank p99 of 200 samples is the third-largest of them, and the chance
that none of the 200 is slower than the true p99 is 0.99^200 = 13.4%. Drawing samples of n from that
run's 11,881 latencies, 10,000 times each (seed 5):

```text
statistic   n        5th percentile of the estimates   median   95th percentile   all 11,881
p99         200      7.37                              8.69     12.59             9.36
p99         1,000    8.16                              9.19     11.05
p99         10,000   9.05                              9.34     9.85
p99.9       1,000    11.84                             15.90    19.60             18.89
p99.9       10,000   15.90                             18.89    19.02
```

A p99 from 200 samples landed anywhere from 7.4 to 12.6 ms in 90% of draws, its median 7% low; a p99.9
from 1,000 samples, the second-largest sample, had its median 16% low. The rank is computed in integers
because in floating point 99.9 / 100 × 1,000 is 999.0000000000001, whose ceiling picks the largest
sample instead. Real windows are as noisy: each second at 396 req/s holds about 396 requests, and the
per-second p99 ranged from 6.7–6.9 to 20.0–20.9 ms in each run.

**Percentiles do not average; histograms add.** Two "instances" behind an uneven balancer (the 44 and
440 req/s runs, pooled), and the 30 one-second windows of a 396 req/s run; run 1, then the 3-run range:

```text
case                       p99 of each, ms   mean of those p99s   p99 of all requests   merged histograms
44 + 440 req/s instances   4.91 and 18.14    11.52 (10.74–14.43)  17.37 (15.76–23.03)   17.39 (15.90–23.20)
30 one-second windows      6.88 to 20.05     8.84 (8.84–9.08)     9.36 (9.30–9.58)      9.38 (9.38–9.67)
```

A percentile is a rank within one set, and the average of two sets' ranks is no rank of their union,
where the busier instance holds 91% of the requests. Histograms with the same buckets add bucket by
bucket; the merged p99 stayed within the 1% bucket width. HdrHistogram's `add`: "Add the contents of
another histogram to this one."

**Fan-out.** If each call is slower than its p99 with probability 1%, independently, a request that
waits for N calls is that slow with probability 1 − 0.99^N: 9.6% for 10 calls, 63.4% for 100. A
simulation, drawing each call's latency from the 396 req/s run, and optionally hedging:

```python
import random


def fan_out(samples: list[float], n: int, hedge_after: float | None = None,
            trials: int = 100_000, seed: int = 9) -> list[float]:
    """Sorted latencies of a request that waits for all of n calls, each an independent draw."""
    rng = random.Random(seed)

    def call() -> float:
        first = rng.choice(samples)
        if hedge_after is None or first <= hedge_after:
            return first
        return min(first, hedge_after + rng.choice(samples))  # a second copy, sent late

    return sorted(max(call() for _ in range(n)) for _ in range(trials))
```

```text
calls per request   slower than one call's p99 (formula)   p50 ms   p99 ms   p99, hedged after p95
1                   1.03% (1.00%)                          4.82     9.52     9.47
10                  9.57% (9.56%)                          6.68     18.89    12.55
100                 62.7% (63.4%)                          10.72    20.21    14.11
```

A 100-way fan-out's median was above one call's p99: the slowest of N calls has its median at one
call's percentile 100 × 0.5^(1/N), p99.3 for N = 100 (10.73 ms in the run's data). Dean and Barroso
measured the shape at Google: p99 10 ms for one random leaf, 140 ms for all leaves to finish.
Resampling cannot exceed the run's maximum, 20.70 ms, so the 100-way p99 here is an underestimate. The
hedge sent a copy after one call's p95 (6.92 ms) and took the first answer: 5.0% more calls, and the
100-way p99 fell from 20.21 to 14.11 ms. Dean and Barroso: hedging after the p95 "limits the additional
load to approximately 5%"; a BigTable hedge cut p99.9 "from 1,800ms to 74ms while sending just 2% more
requests". Deadlines and cancelling the loser are [Phase 7 — Timeouts and deadlines](../07-reliability-and-operations/timeouts-and-deadlines.md).

**Reporting a claim.** A latency number is checkable when it names the percentile, the window, the
sample count and the spread: "p99 9.36 ms [9.30–9.58], three runs of 30 s, 11,880 requests each, Python
reference service at 396 req/s (90% of saturation) on a Ryzen 7 5800X." Without all four, no comparison.

### Find the bug

A script to summarise a k6 run from its raw CSV, written to check the summary k6 prints:

```typescript
import { createReadStream } from "node:fs";
import { createInterface } from "node:readline";
import { createGunzip } from "node:zlib";

const nearestRank = (sorted: number[], p: number): number =>
  sorted[Math.max(1, Math.ceil((Math.round(p * 1000) * sorted.length) / 100000)) - 1];

const lines = createInterface({ input: createReadStream(process.argv[2]).pipe(createGunzip()) });
let header: string[] = [];
const ms: number[] = [];
for await (const line of lines) {
  const cols = line.split(",");
  if (header.length === 0) {
    header = cols;
    continue;
  }
  const row = Object.fromEntries(header.map((name, i) => [name, cols[i]]));
  if (row.metric_name === "http_req_duration" && row.scenario === "measure") ms.push(Number(row.metric_value));
}
ms.sort();
console.log(`n=${ms.length} p50=${nearestRank(ms, 50)} p99=${nearestRank(ms, 99)} p99.9=${nearestRank(ms, 99.9)}`);
```

<details><summary>Answer</summary>

`Array.prototype.sort` with no comparator converts the elements to strings and sorts them as text, so
`18.9` sorts between `1.9` and `2.1`; `tsc --strict` accepts it, the comparator being optional. A
`Float64Array`, as in the functions above, sorts numerically; a plain `number[]` does not. Below 10 ms
text order matches numeric order, so at 220 req/s, with one request over 10 ms, the script nearly agreed
with the correct one (p99 4.341 against 4.352 ms). At 396 req/s, 99–102 requests per run passed 10 ms,
and it reported p99 7.94–8.20 ms against 9.30–9.58, and p99.9 9.47–9.68 ms against 17.64–18.89: the tail
vanished exactly when it mattered. The fix:

```typescript
ms.sort((a, b) => a - b);
```

</details>

## Tradeoffs & when it's wrong

**Mean or percentiles.** For the mean: it is the one statistic that adds up. Mean × count is total time,
the right number for CPU-seconds, cost and throughput; by [Little's law](queueing-theory.md) it gives
average concurrency; it merges exactly across instances from two stored numbers; it is stable with few
samples. Against: it hides the tail, moving 1.6 times where p99.9 moved 2.6 times. For percentiles: they
say what individual requests experience, and timeouts and users live in the tail. Against: a p99 from
1,000 samples still varied 8.2–11.1 ms, percentiles cannot be averaged, and a p99 says nothing about how
slow the slowest 1% were. Recommendation: report p50 and p99, p99.9 where the count supports it, each
with count and window; do capacity arithmetic with the mean.

**Exact samples or histograms.** Exact samples are lossless, but storage grows with traffic. A histogram
has fixed memory, merges, and a known error (1% here); but its range and precision are fixed in advance,
it merges only with matching buckets, and from coarse buckets a percentile is a bucket edge.

**Hedging.** For: cheap tail cuts when slowness comes from interference, about 5% more calls. Against:
it adds load where [queueing theory](queueing-theory.md) shows waits climbing fastest; it duplicates
work unless the loser is cancelled; it is unsafe for non-idempotent calls; a slow request's copy is slow.

### What would change the answer

- **Does one user request fan out to many backend calls?** If so, set backend targets at p99.9 or
  beyond, because a 100-way fan-out's median sits above one call's p99. If each request touches one
  server, that server's p99 is the user's p99.
- **Is the number for capacity or for users?** For CPU-seconds, cost or concurrency, use the mean,
  which adds up. For what users experience, use percentiles, which do not.
- **How many requests fall in one reporting window?** Under about 1,000, a per-window p99 is mostly
  sampling noise: lengthen the window or report p90. With 10,000 or more, p99.9 becomes meaningful.
- **Does your metrics store keep histograms or only precomputed percentiles?** Histograms with shared
  buckets merge into a fleet-wide or daily percentile; precomputed percentiles cannot, so record
  histograms.
- **Is the slowness interference or the request itself?** Interference (a pause, a busy replica) is
  what hedging fixes; an inherently expensive request repeats its cost on the copy, so split or speed
  up the request instead.
- **How close is the backend to saturation?** Well below it, a hedge's 5% extra load is cheap; near it,
  the extra load lengthens the queue the hedge was meant to escape.

## Failure modes & operational cost

- **Averaged percentiles.** A dashboard that averages per-pod or per-minute p99 series reports a number
  that is no percentile of anything: 11.52 ms where the pooled p99 was 17.37 ms.
- **Too few samples.** A per-second p99 panel at a few hundred requests a second swings threefold on
  noise alone (6.7–20.9 ms above).
- **Coarse buckets.** With bucket edges at 5 and 10 ms, every p99 between them reads as 10 ms, and a
  regression from 6 to 9 ms is invisible. Recording is [Phase 7 — Metrics](../07-reliability-and-operations/metrics.md).
- **Cost:** raw samples cost storage per request; histograms cost fixed memory per series, multiplied
  by label cardinality (Phase 7 — Metrics).

## Open questions / to verify

Checked here (CPython 3.14.8, mypy 2.5.0 strict, Node 24.24.0, TypeScript 7.1.2 strict): every snippet;
`statistics.quantiles` with `method="inclusive"`; the comparator-less `sort()`. Not checked:

- The percentile methods of k6's end-of-test summary (disabled here), numpy, Prometheus's
  `histogram_quantile` and APM tools; the HdrHistogram libraries for Python and Node (only the Java
  documentation was read).
- Fan-out against real independent servers: the simulation treats each call as independent, while calls
  that share a database or a pause are correlated.
- Whether hedging helps the reference service: a copy of a request renders the same article, so part of
  its latency (render time, standard deviation 0.49 ms here) is inherent in the request.

## Sources

- Dean and Barroso, ["The Tail at Scale"](https://www.barroso.org/publications/TheTailAtScale.pdf), CACM 56(2), 2013, [doi:10.1145/2408776.2408794](https://doi.org/10.1145/2408776.2408794)
- [HdrHistogram](https://hdrhistogram.github.io/HdrHistogram/) and its [Java API documentation](https://hdrhistogram.github.io/HdrHistogram/JavaDoc/org/HdrHistogram/AbstractHistogram.html) (`add`, `getValueAtPercentile`; read 2026-12-20)
- [Python `statistics.quantiles`](https://docs.python.org/3/library/statistics.html#statistics.quantiles)
- [MDN — `Array.prototype.sort()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) and [`TypedArray.prototype.sort()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray/sort)
- Hyndman and Fan, "Sample Quantiles in Statistical Packages", The American Statistician 50(4), 1996 (the competing percentile definitions)
- [k6 — Metrics reference](https://grafana.com/docs/k6/latest/using-k6/metrics/reference/) (`http_req_duration`, `iteration_duration`)
