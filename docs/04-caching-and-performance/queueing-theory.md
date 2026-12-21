---
title: "Little's Law, queueing theory intuition, utilization vs latency curves"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-20
---

## What it is

This topic owns the intuition for why latency climbs with load. What a latency number means is
[Latency statistics](latency-statistics.md); generating load is [Load testing](load-testing.md);
mechanisms that cap overload are Phase 7's (linked below); forecasting demand is [Phase 7 — Capacity
planning](../07-reliability-and-operations/capacity-planning.md). Five terms, used with these meanings
throughout Phase 4:

- **Arrival rate (λ):** requests arriving per second, whether or not they are served.
- **Throughput:** requests completed per second. Equal to the arrival rate only while the system keeps up.
- **Service time (S):** the time a server spends working on one request, excluding any wait.
- **Wait time:** the time a request spends queued before a server starts on it. Latency is wait time
  plus service time plus any fixed delay (network, a database round trip).
- **Utilization (ρ):** the fraction of time a server is busy; for c servers, ρ = λS / c.

**Little's law.** The average number of requests in a system, L, equals the arrival rate times the
average time each spends in it: L = λW. Little (1961) proved it for stationary processes with finite
means; Little (2011) states the version for a measurement window: for a system "empty at 0 and T", it
holds exactly, under nonstationary conditions, and "independent of queue discipline". With requests
already present at the window's edges it holds approximately, and only when the system is stable:
arrivals equal completions over the window. Units must agree: L is a count, λ requests per second, W
seconds. Little's own explanation of why it holds: "An item in queue is also waiting."

**Three models**, each with its assumptions:

- **M/M/1:** Poisson arrivals (independent, exponential gaps), exponential service times, one server,
  first come first served. Mean wait = S × ρ / (1 − ρ): equal to S at ρ = 0.5, 9 × S at 0.9.
- **M/M/c (Erlang C):** the same with c servers sharing one queue. At the same ρ, the wait shrinks as c
  grows.
- **Kingman's formula (G/G/1):** for any arrival and service distributions, one server, approximately
  mean wait ≈ S × ρ / (1 − ρ) × (ca² + cs²) / 2, where ca² and cs² are the squared coefficients of
  variation (variance over mean squared) of the gaps between arrivals and of the service times. Poisson
  arrivals have ca² = 1, evenly spaced ones 0; exponential service has cs² = 1. Kingman (1961) derived it
  for heavy traffic, ρ near 1; with Poisson arrivals it is exact (the Pollaczek–Khinchine formula).

## Why it exists (what came before)

Queueing theory began with telephone exchanges: Erlang (1909, 1917) sized trunks and operators for
random call arrivals. Kendall (1953) gave the A/S/c notation used above. Little's 1961 proof made L = λW
a theorem; Kingman's 1961 heavy-traffic result explained why variance, not just load, sets the wait.
Computer systems inherited all of it: a CPU, a connection pool and an event loop are servers with
queues. Schroeder, Wierman and Harchol-Balter (NSDI 2006) showed that the arrival model chosen in a
benchmark changes the answer, which is why [Load testing](load-testing.md) cares about open models.

## Smallest example

Setup: as in [Latency statistics](latency-statistics.md#smallest-example): the [reference
workload](load-testing.md#the-reference-workload)'s Python service (CPython 3.14.8, one process), AMD
Ryzen 7 5800X; service on CPUs 0,1,8,9, k6 v2.4.0 on 4–7,12–15, PostgreSQL on VM vCPUs 2,3,10,11 of
Docker Desktop, whose VM floats over all CPUs; 10 s warm-up discarded, 30 s measured, three runs per
point, one session. Below 120% of saturation every run had no dropped iteration and no error; k6 used
0.06–0.38 cores. Simulations: CPython 3.14.8 (`random.Random`) and Node 24.24.0 (mulberry32), seeds
1–3, 1,000,000 requests each, the first 10% discarded; median [min–max] of the three seeds.

```python
import random
from collections.abc import Callable

Draw = Callable[[random.Random], float]
SERVICE: dict[str, Draw] = {  # each has mean 1: time is counted in mean service times
    "constant": lambda rng: 1.0,
    "exponential": lambda rng: rng.expovariate(1.0),
    "1 in 10 takes 10x": lambda rng: (10.0 if rng.random() < 0.1 else 1.0) / 1.9,
}


def mean_wait(rho: float, servers: int, service: Draw, poisson: bool,
              n: int = 1_000_000, seed: int = 1) -> float:
    """Mean time a request waits for a free server (FIFO), in mean service times."""
    rng = random.Random(seed)
    gap = 1 / (rho * servers)  # mean time between arrivals
    free = [0.0] * servers  # when each server next falls idle
    t = waited = 0.0
    for i in range(n):
        t += rng.expovariate(1 / gap) if poisson else gap
        k = free.index(min(free))
        start = max(t, free[k])
        free[k] = start + service(rng)
        if i >= n // 10:  # the first 10% is warm-up
            waited += start - t
    return waited / (n - n // 10)
```

```typescript
type Rng = () => number;
const mulberry32 = (seed: number): Rng => () => {
  seed = (seed + 0x6d2b79f5) | 0;
  let t = Math.imul(seed ^ (seed >>> 15), 1 | seed);
  t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
  return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
};
const expo = (rng: Rng, rate: number): number => -Math.log(1 - rng()) / rate;

export const SERVICE: Record<string, (rng: Rng) => number> = { // each has mean 1
  constant: () => 1,
  exponential: (rng) => expo(rng, 1),
  "1 in 10 takes 10x": (rng) => (rng() < 0.1 ? 10 : 1) / 1.9,
};

/** Mean time a request waits for a free server (FIFO), in mean service times. */
export function meanWait(rho: number, servers: number, service: (rng: Rng) => number,
                         poisson: boolean, n = 1_000_000, seed = 1): number {
  const rng = mulberry32(seed);
  const gap = 1 / (rho * servers); // mean time between arrivals
  const free = new Array<number>(servers).fill(0); // when each server next falls idle
  let t = 0;
  let waited = 0;
  for (let i = 0; i < n; i++) {
    t += poisson ? expo(rng, 1 / gap) : gap;
    const k = free.indexOf(Math.min(...free));
    const start = Math.max(t, free[k]);
    free[k] = start + service(rng);
    if (i >= Math.floor(n / 10)) waited += start - t; // the first 10% is warm-up
  }
  return waited / (n - Math.floor(n / 10));
}
```

**The M/M/1 curve.** Mean wait in service times, one server, Poisson arrivals, exponential service:

```text
ρ      formula   Python                TypeScript
0.1    0.111     0.110 [0.110–0.112]   0.111 [0.110–0.111]
0.5    1.000     0.999 [0.992–1.000]   1.001 [0.995–1.006]
0.7    2.333     2.322 [2.307–2.327]   2.340 [2.328–2.360]
0.8    4.000     3.979 [3.945–4.009]   4.009 [4.000–4.035]
0.9    9.000     8.938 [8.715–9.076]   9.013 [8.917–9.074]
0.95   19.00     18.87 [17.49–19.37]   18.93 [18.44–19.50]
```

Going from 50% to 90% busy multiplies the wait by 9; from 90% to 95%, by 2 again. The spread widens
near 1: at high utilization a run of bad luck takes long to drain.

**More servers flatten it; variance steepens it.** Python simulation against the formulas (the
TypeScript runs agreed within their spreads):

```text
servers sharing one queue   wait at ρ 0.8 (Erlang C)   wait at ρ 0.9 (Erlang C)
1                           3.98 (4.00)                8.94 (9.00)
2                           1.77 (1.78)                4.23 (4.26)
4                           0.740 (0.746)              1.95 (1.97)
8                           0.283 (0.286)              0.868 (0.877)

one server, ρ 0.9, service (cs²)   Poisson arrivals (Kingman)   even arrivals (Kingman)
constant (0)                       4.47 (4.50)                  0.00 (0.00)
exponential (1)                    8.94 (9.00)                  4.14 (4.50)
1 in 10 takes 10x (2.02)           13.54 (13.59)                8.72 (9.09)
```

Eight servers at 90% busy wait a tenth as long as one: a request waits only when all eight are busy.
At the same utilization, a 1-in-10 slow request tripled the wait of constant service under Poisson
arrivals, and evenly spaced arrivals with constant service never waited at all. Kingman was exact for
Poisson arrivals and 4–9% high for even ones at ρ 0.9; at ρ 0.5 with even arrivals and exponential
service it predicted 0.50 against a simulated 0.255, being a heavy-traffic approximation.

**The reference service.** Offered rate from 10% to 120% of saturation (440 req/s) with k6's evenly
spaced arrivals, and at three rates a Poisson-like schedule: k6 schedules ten times the rate and sends
when a fixed hash of the iteration's index falls below 1/10 (ca² 0.88–0.91, 0.89 used; the same
requests every run). ρ is the service process's CPU seconds per second. Model inputs: S = 2.10 ms (CPU
per request at 90%); D = 1.00 ms (the mean at 50% minus S, taken as no wait); cs² = 0.055 (render time's
variance, 0.242 ms², over S², the rest of the work taken as constant). Mean and p99 are of the requests
the measured scenario sent. Predicted mean = D + S + wait:

```text
offered         ρ      mean ms               M/M/1   Kingman   p99 ms
44 (10%)        0.10   3.29 [3.28–3.29]      3.33    3.11      4.85 [4.73–4.91]
220 (50%)       0.47   3.10 [3.10–3.12]      4.96    3.15      4.35 [4.27–4.38]
308 (70%)       0.64   3.33 [3.32–3.35]      6.83    3.20      5.80 [5.59–5.95]
352 (80%)       0.73   4.13 [4.11–4.24]      8.77    3.26      7.41 [6.81–11.51]
396 (90%)       0.83   4.95 [4.94–4.97]      13.33   3.38      9.36 [9.30–9.58]
440 (100%)      0.92   6.83 [6.67–6.96]      27.20   3.76      18.14 [16.64–24.12]
484 (110%)      1.00   64.87 [25.02–68.78]   —       —         135.85 [46.78–136.91]
528 (120%)      1.00   ≥1,426 [1,377–1,448]  —       —         ≥2,180 [2,139–2,196]
Poisson-like:
220 (50%)       0.47   4.42 [4.39–4.42]      4.96    3.98      10.20 [9.75–10.27]
308 (70%)       0.65   5.76 [5.70–5.79]      6.99    4.94      16.29 [15.22–17.52]
396 (90%)       0.83   9.65 [9.65–9.72]      13.33   7.94      36.96 [34.87–40.46]
```

≥: at 528 req/s k6 dropped 1,195–1,225 iterations, so that row's latencies are a lower bound. The
curve has the predicted shape: flat to about 70%, then steep. M/M/1 overstated every point,
consistent with neither k6's arrivals nor this service time being exponential. Kingman with the
measured inputs understated: 3.38 ms at 90% where 4.95 was measured, 7.94 where Poisson-like arrivals
gave 9.65; cause not established. The service departs from the model: its event loop interleaves the
stages of several requests instead of serving one at a time, cs² counts only render time, and arrivals
reach it through the network, not exactly on k6's schedule. What held: at the same rate, Poisson-like
arrivals doubled the mean and quadrupled p99 (36.96 against 9.36 ms). Why the mean at 10% exceeded the
mean at 50% is not established either.

**Little's law on the service.** λ = completions per second in the window, W = the mean latency of
those requests (at 528 req/s not the population of the rate table's mean, hence a different value),
against L sampled at 30,000 random instants in the window (seed 13: a fixed 1 ms grid aliased with
k6's whole-millisecond timestamps and was off by up to 10%):

```text
run                   λ (per s)   W ms          λW                     L sampled              in flight: p99, max
220 req/s, even       220.0       3.10–3.11     0.682 [0.682–0.685]    0.684 [0.680–0.687]    1, 2–3
396 req/s, even       396.0       4.94–4.97     1.960 [1.955–1.969]    1.959 [1.953–1.971]    4, 8–9
396 req/s, Poisson    399.9–400   9.65–9.72     3.861 [3.859–3.888]    3.874 [3.867–3.904]    16–18, 25–29
528 req/s (120%)      464.9–465.4 1,312–1,388   634.8 [610.1–646.0]    667.1 [644.0–678.2]    1,000
```

While the service kept up, λW and the sampled L agreed within 1%. At 120% they differed by 5%: the
window opened with 258–289 requests in flight and closed with 999, far from empty at its edges; with the
offered 528 req/s as λ, the product was 693–733, 8% high. For sizing, the mean is the floor. At 396
req/s L was 1.96, but in flight reached 8–9 with even arrivals and 25–29 with Poisson-like ones, which
had more than 10 in flight 4.7–4.9% of the time: a limit of 10 would have turned requests away under
one pattern and never under the other. Size a limit on the in-flight distribution under realistic
arrivals; the database pool and its connection budget are [Phase 2 — Connection
pooling](../02-data/performance/connection-pooling.md).

**Past saturation.** At 484 req/s, 110% of the 440 req/s reference value, all three runs passed the
clean-run test that defines it (no dropped iteration, no error, completions 482.3–484.1 per second,
within 1% of offered), where the sweep that set it had seen 460 req/s fail. Yet the CPU was fully
busy, and in two runs of three the queue grew through the window (in flight 24 → 53 and 14 → 62, about
1–1.7 a second; p99 per 10 s third 60 → 122 → 140 ms in run 1). A clean 30 s run does not show a queue
that grows slowly, so 440 req/s is a reference point, not a ceiling or a safe rate. At 528 req/s
completions fell to 465.0 [464.9–465.4] per second, and the queue grew until k6's cap of 1,000 virtual users was in flight and k6 dropped
1,195–1,225 iterations. The median latency rose from 0.59–0.68 s in the window's first 5 s to 2.11–2.15
s in its last; only the cap set a ceiling, which Little's law puts at 1,000 / 465 per second = 2.15 s.
Nothing in the service bounds its queue. A client timeout bounds the caller's wait, not the queue: an
abandoned request is still served unless the server checks. Shedding work at admission and propagating
backpressure are [Phase 7 — Circuit breakers, bulkheads, load shedding, admission
control](../07-reliability-and-operations/resilience-patterns.md) and [Phase 7 —
Backpressure](../07-reliability-and-operations/backpressure.md).

### Find the bug

A concurrency limit of 10 in front of a slow dependency; a caller that cannot get a slot within 50 ms
gets a `TimeoutError`, which the handler turns into a 503:

```python
import asyncio
from collections.abc import Awaitable, Callable
from typing import TypeVar

T = TypeVar("T")


class ConcurrencyLimit:
    """At most `limit` calls in flight; a caller waits up to `max_wait` seconds for a slot."""

    def __init__(self, limit: int, max_wait: float) -> None:
        self._slots = asyncio.Semaphore(limit)
        self._max_wait = max_wait

    async def run(self, call: Callable[[], Awaitable[T]]) -> T:
        try:
            await asyncio.wait_for(self._slots.acquire(), self._max_wait)
            return await call()
        finally:
            self._slots.release()
```

<details><summary>Answer</summary>

The `finally` releases a slot even when `acquire` timed out, so each timeout adds a slot that was never
taken. `asyncio.Semaphore` accepts the extra release silently; `asyncio.BoundedSemaphore` would have
raised `ValueError: BoundedSemaphore released too many times` (CPython 3.14.8). Run with `limit=10`,
`max_wait=0.05` and bursts of 30, 40 and 40 calls of 100 ms each: the limit admitted 10, then 30, then
40 calls at once, ending with 40 slots. The limit dissolves exactly when overload makes it matter.
With the fix, each burst admitted 10, the rest timed out, and the semaphore stayed at 10:

```python
    async def run(self, call: Callable[[], Awaitable[T]]) -> T:
        await asyncio.wait_for(self._slots.acquire(), self._max_wait)
        try:
            return await call()
        finally:
            self._slots.release()
```

</details>

## Tradeoffs & when it's wrong

**Running hot or keeping headroom.** For running hot: at 90% busy instead of 50%, a fleet needs 44%
fewer servers for the same traffic. With smooth arrivals and uniform work the wait stays small (with
even arrivals, p99 2.2 times higher at 90% than at 50%), and batch work, where only throughput matters,
loses nothing by waiting. For headroom: the tail climbs steeply near saturation, faster with irregular
arrivals (Poisson-like p99 3.6 times higher at 90% than at 50%); headroom absorbs a burst, a lost
instance (its traffic raises everyone else's ρ), a pause or a deploy; past saturation the queue grows
without bound. Against headroom: idle capacity is paid for, and a daily average can hide minutes at
100%. Recommendation: choose the target from the latency objective and the curve measured under
realistic arrivals; here a 10 ms p99 objective would allow up to 90% with even arrivals and under 50%
with Poisson-like ones.

**Trusting a model.** For: M/M/1 and Kingman name the variables that matter (utilization, arrival
variance, service variance) and get the direction right with no measurement at all. Against: on the
reference service, M/M/1 overstated the mean by 2.7 times at 90% and Kingman understated it by a third.
Use the models to decide what to measure, and the measured curve to decide.

### What would change the answer

- **How tight is the latency objective relative to the service time?** If p99 must stay within a few
  service times, as for an interactive API, run well below the knee. If only throughput matters, as for
  a batch drained overnight, run near 100%.
- **Are arrivals smooth or bursty?** Paced, scheduled or rate-limited arrivals (ca² near 0) tolerate
  high utilization. Independent users (ca² about 1) or bursts (above 1) move the knee left: keep more
  headroom.
- **How variable is the work per request?** A mix of cheap and expensive requests (cs² above 1) raises
  every wait in proportion to (ca² + cs²) / 2: keep more headroom or give the expensive requests their
  own queue. Uniform work can run hotter.
- **How many servers share one queue?** Many workers pulling from one queue run hotter safely (eight
  servers at ρ 0.9 waited 0.87 service times, one server 8.9). Single-threaded processes behind a
  random balancer each have their own queue and behave like one server: keep their headroom.
- **Can the service shed load past saturation?** With admission control and deadlines, overload is
  bounded and a higher target is safe. Without them the queue grows without bound, and headroom is the
  only protection.

## Failure modes & operational cost

- **Utilization averaged over too long a window.** A 60% hourly average can hide minutes at 100%, during
  which the queue grows; the curve applies at the time scale of the queue (seconds), not the dashboard.
- **Little's law outside its assumptions.** Mixed units (requests per second times milliseconds is off
  by 1,000); an unstable window (5% off at 120% here); the offered rate used as λ past saturation.
- **M/M/1 for everything.** It overstates the wait of a multi-server pool or smooth arrivals and
  understates it for bursty arrivals or a heavy tail of slow requests.
- **A clean run taken for a stable one.** At 484 req/s every run passed the clean-run test (no drops,
  no errors, completions within 1%) while the queue grew in two of three; watch in-flight requests or
  the p99 per third of the window, not only drops, errors and completions.
- **Cost:** a sweep is three runs per rate across ten or more rates, under arrivals as irregular as the
  real ones.

## Open questions / to verify

Checked in this session: every snippet (mypy 2.5.0 strict, TypeScript 7.1.2 strict) and every formula
against simulation; `Semaphore` and `BoundedSemaphore` over-release on CPython 3.14.8. Not checked:

- Why Kingman understated the reference service; why its mean at 10% exceeded the one at 50% (CPU
  frequency scaling is a candidate, not measured); why throughput fell from 482.6 to 465.0 per second
  between 110% and 120% of saturation, with up to 1,000 connections open.
- The Node service's curve: only Python was swept.
- k6's default request timeout.
- How real traffic's arrivals compare with Poisson at the scale of seconds; measure before choosing ca².

## Sources

- Little, "A Proof for the Queuing Formula: L = λW", Operations Research 9(3), 1961, [doi:10.1287/opre.9.3.383](https://doi.org/10.1287/opre.9.3.383)
- Little, ["Little's Law as Viewed on Its 50th Anniversary"](https://people.cs.umass.edu/~emery/classes/cmpsci691st/readings/OS/Littles-Law-50-Years-Later.pdf), Operations Research 59(3), 2011, [doi:10.1287/opre.1110.0940](https://doi.org/10.1287/opre.1110.0940)
- Kingman, "The single server queue in heavy traffic", Proceedings of the Cambridge Philosophical Society 57(4), 1961
- Schroeder, Wierman and Harchol-Balter, ["Open Versus Closed: A Cautionary Tale"](https://www.usenix.org/legacy/events/nsdi06/tech/full_papers/schroeder/schroeder_html/index.html), NSDI 2006
- Harchol-Balter, *Performance Modeling and Design of Computer Systems: Queueing Theory in Action*, Cambridge University Press, 2013 (M/M/c and Erlang C; textbook)
- [Python `asyncio` synchronization primitives](https://docs.python.org/3/library/asyncio-sync.html) (`Semaphore`, `BoundedSemaphore`)
