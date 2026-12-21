---
title: "Cache theory: temporal/spatial locality, working set, hit ratio economics"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-20
---

## What it is

Why a cache works, how big it must be, and what a hit is worth. Cache layers and patterns are Parts B
and C ([The full cache hierarchy](cache-hierarchy.md), [Caching patterns](caching-patterns.md)); the
decision not to cache is [Knowing when _not_ to cache](when-not-to-cache.md). Four terms, used with
these meanings throughout Phase 4:

- **Hit ratio (h):** hits divided by lookups, over a stated window after the cache has warmed. Requests
  that never consult the cache (a write, an uncacheable response) are in neither count.
- **Byte hit ratio:** bytes served from the cache divided by bytes served. It differs from the hit ratio
  when popular items are larger or smaller than the rest.
- **Working set:** Denning (1968): "We define the working set of information W(t, τ) of a process at
  time t to be the collection of information referenced by the process during the process time
  interval (t − τ, t)", its size ω(t, τ) the number of items in it. Denning wrote it for pages, but "they
  could just as well be any other named units of information": here, article IDs, with τ counted in
  requests.
- **Miss cost:** what a request pays when the item is not in the cache: the lookup, the work the cache
  was meant to save (here a database read and a Markdown render), and storing the result.

**Locality** is why a small cache serves many requests. *Temporal*: an item used recently or often is
likely to be used again. *Spatial*: items near a used one are likely next, which is why disks,
PostgreSQL and CPUs move whole blocks, pages and lines. The reference stream has only the first kind:
its IDs were shuffled away from their popularity ranks.

**What a hit is worth.** With hit ratio h, the mean cost per request is
h × hit cost + (1 − h) × miss cost, in latency, CPU or money. Without a cache every request pays the
origin's cost O. With one, a hit pays the lookup L and a miss pays L + O (plus storing the result,
ignored here). The cache lowers the mean when h × L + (1 − h)(L + O) < O, that is when **h > L / O**:
the hit ratio must exceed the lookup's cost as a fraction of the work it saves.

**Popularity models.** Under the *independent reference model* each request is an independent draw
from fixed popularities; Breslau et al. (1999) analysed web caching under "a simple model where the Web
accesses are independent" with Zipf-like popularity, the exponent "varying from trace to trace". The
[reference stream](load-testing.md#the-reference-workload) is exactly that model: Zipf with s = 1.0
over 100,000 IDs, a chosen exponent, and independent draws. Real traffic departs from it: popularity
drifts, new items appear, and requests for one item cluster in time, which Denning relied on ("because
references to the same page tend to cluster in time").

## Why it exists (what came before)

Caching began as memory management. Belady (1966) compared page-replacement algorithms and described the
optimal one, which evicts the page whose next use is farthest in the future; it needs the future, so it
serves as a bound. Denning (1968) asked how much memory a program needs and answered with its working
set. Mattson et al. (1970) showed that for LRU and similar "stack" policies one pass over a trace gives
the miss ratio at every cache size: the miss-ratio curve. Web proxies and CDNs carried the same
questions to HTTP, where Breslau et al. found Zipf-like popularity and a weak correlation "between the
access frequency of a Web page and its size". Che, Tung and Wang (2002) gave the approximation for LRU
used below.

## Smallest example

Setup: the reference stream (1,000,000 requests); hits counted over the last 900,000, the first 100,000
warming the cache. Simulations in CPython 3.14.8 and Node 24.24.0 gave identical hit counts.

**How skewed is it.** Zipf with s = 1 gives rank r the probability (1/r) / H(100,000), where H(n) is the
sum of 1/k for k up to n. The top 1% of IDs (1,000) should draw H(1,000) / H(100,000) = 61.91% of
requests; counted in the stream, the 1,000 most-requested IDs drew 61.98%, and the 1,000 most popular by
construction drew 61.90% of the 900,000. The single most popular ID took 8.24%, the top 100 42.99%;
80,808 distinct IDs appeared, 24,504 of them once. 56,422 of the 900,000 requests were first requests for
their ID, misses for any cache: even an infinite one would stop at 93.73%.

**The working set** at each of the 900,000 requests, against the model's expectation, the sum over IDs
of 1 − (1 − p)^τ:

```text
τ (requests)   mean ω(t, τ)   min–max          expected
100            80.8           61–96            80.8
1,000          621.3          566–679          621.6
10,000         4,317.6        4,177–4,490      4,318.7
100,000        24,444.2       24,217–24,686    24,449.0
```

ω grows with τ without levelling off, concave as Denning predicted (each tenfold τ multiplied it by 5.7–7.7,
not 10): with a long tail there is no small set that holds "the" working set, only a curve.

**Policies.** LRU evicts the least recently used entry; LFU the least frequently used (counts kept while
cached, ties to the oldest); Belady's the one used farthest in the future, which needs the whole stream
in advance (LRU and LFU not shown):

```python
import heapq


def belady(stream: list[int], size: int, warm: int) -> int:
    """Belady's MIN: on a miss with the cache full, evict the key whose next use is farthest away."""
    if size < 1:
        raise ValueError("size must be at least 1")
    n = len(stream)
    next_use = [n] * n  # n: never used again
    seen: dict[int, int] = {}
    for i in range(n - 1, -1, -1):
        next_use[i] = seen.get(stream[i], n)
        seen[stream[i]] = i
    cache: dict[int, int] = {}  # key -> its next use
    heap: list[tuple[int, int]] = []  # (-next use, key); stale entries are skipped
    hits = 0
    for i, key in enumerate(stream):
        if key in cache:
            hits += i >= warm
        elif len(cache) == size:
            while True:
                far, victim = heapq.heappop(heap)
                if cache.get(victim) == -far:
                    del cache[victim]
                    break
        cache[key] = next_use[i]
        heapq.heappush(heap, (-next_use[i], key))
    return hits
```

```typescript
/** Belady's MIN: on a miss with the cache full, evict the key whose next use is farthest away. */
export function belady(stream: Int32Array, size: number, warm: number): number {
  if (size < 1) throw new RangeError("size must be at least 1");
  const n = stream.length;
  const nextUse = new Int32Array(n).fill(n); // n: never used again
  const seen = new Map<number, number>();
  for (let i = n - 1; i >= 0; i--) {
    nextUse[i] = seen.get(stream[i]) ?? n;
    seen.set(stream[i], i);
  }
  const cache = new Map<number, number>(); // key -> its next use
  const heap: [number, number][] = []; // max-heap of [next use, key]; stale entries are skipped
  const push = (e: [number, number]): void => {
    let i = heap.push(e) - 1;
    while (i > 0 && heap[(i - 1) >> 1][0] < heap[i][0]) {
      [heap[i], heap[(i - 1) >> 1]] = [heap[(i - 1) >> 1], heap[i]];
      i = (i - 1) >> 1;
    }
  };
  const pop = (): [number, number] => {
    const top = heap[0];
    const last = heap.pop()!;
    if (heap.length > 0) {
      heap[0] = last;
      for (let i = 0; ; ) {
        const l = 2 * i + 1, r = l + 1;
        let m = i;
        if (l < heap.length && heap[l][0] > heap[m][0]) m = l;
        if (r < heap.length && heap[r][0] > heap[m][0]) m = r;
        if (m === i) break;
        [heap[i], heap[m]] = [heap[m], heap[i]];
        i = m;
      }
    }
    return top;
  };
  let hits = 0;
  stream.forEach((key, i) => {
    if (cache.has(key)) {
      if (i >= warm) hits++;
    } else if (cache.size === size) {
      for (;;) {
        const [far, victim] = pop();
        if (cache.get(victim) === far) {
          cache.delete(victim);
          break;
        }
      }
    }
    cache.set(key, nextUse[i]);
    push([nextUse[i], key]);
  });
  return hits;
}
```

**The miss-ratio curve.** Miss ratio over the 900,000 requests, by cache size as a share of the 100,000
IDs; "top-k" holds the k most popular IDs by construction, the best any policy can do without knowing
the future when requests are independent; "Che" is the LRU prediction explained below:

```text
size            LRU      Che      LFU      top-k    Belady
100 (0.1%)      0.7100   0.7102   0.5951   0.5703   0.5281
200 (0.2%)      0.6458   0.6461   0.5363   0.5132   0.4693
500 (0.5%)      0.5596   0.5601   0.4623   0.4378   0.3924
1,000 (1%)      0.4939   0.4938   0.4053   0.3810   0.3346
2,000 (2%)      0.4261   0.4264   0.3489   0.3233   0.2772
5,000 (5%)      0.3345   0.3346   0.2743   0.2475   0.2026
10,000 (10%)    0.2624   0.2627   0.2186   0.1906   0.1474
20,000 (20%)    0.1877   0.1876   0.1619   0.1330   0.0994
```

Three readings. A cache of 1% of the IDs served half the requests under LRU. Each doubling of the cache
moved another 6–8% of requests from misses to hits, at any size, because under Zipf with s = 1 the share
held grows with the logarithm of the size: LRU went from 50.6% to 57.4% hits between 1,000 and 2,000
entries, and from 73.8% to 81.2% between 10,000 and 20,000. And LRU trailed LFU by 2.6–11.5 points, most
at small sizes: with independent requests, recency carries no information beyond popularity, which
frequency estimates better. Belady's bound sat 3.4–4.6 points above top-k.

**Predicting LRU without simulating.** Che's approximation: an LRU of C entries holds roughly the IDs
requested in the last T_C requests, where T_C solves the sum over IDs of 1 − e^(−p T_C) = C; its hit
ratio is then the sum of p (1 − e^(−p T_C)). An LRU is a working set whose window adjusts to fill it
(T_C was 1,736 requests for 1,000 entries, 29,039 for 10,000). It matched the simulation to within
0.0005 at every size, but it assumes independent requests, which this stream has by construction;
against real traffic, check it against a simulation over a real trace.

**Byte hit ratio.** Response sizes from 2,367 to 9,914 bytes (mean 6,103). An LRU of 1,000 entries:
hit ratio 50.61%, byte hit ratio 51.61%, because the stream's popular IDs happen to be slightly larger
(6,249 bytes per request against 6,103 per ID). Reassigning the same sizes by popularity: largest on the
most popular gave a byte hit ratio of 54.35%, smallest on the most popular 40.04%, the hit ratio
unchanged.

**On the service** (Python only). The reference handler behind an in-process LRU of rendered responses
(an `OrderedDict`), at 220 req/s (50% of saturation), set up as in [Common
wins](common-performance-wins.md), restarted empty before each run. The hit ratio, read from a response
header over the 6,600 measured requests, is shown against an LRU simulation of the same stream
positions. Each round predicted its cached runs' mean as h × hit cost + (1 − h) × miss cost, the miss
cost from its no-cache run and the hit cost from a run in which every request named the most popular ID.
Three rounds, median [min–max]; the third ran 40 minutes after the first two, replacing one that another
workload on the machine disturbed, and was about 5% slower throughout:

```text
cache           hit ratio (simulated)   mean ms             CPU per request      formula's error
none            0                       3.14 [3.11–3.27]    2.16 ms [2.13–2.18]
100 entries     0.2910 (0.2909)         2.26 [2.26–2.47]    1.56 ms [1.55–1.66]  −2.6% to +2.0%
1,000 entries   0.5083 (0.5082)         1.66 [1.66–1.80]    1.16 ms [1.15–1.22]  −2.2% to +1.9%
all hits        1                       0.29 [0.29–0.30]    0.26 ms [0.26–0.28]
```

The formula held to within 3%. A hit still cost 0.29 ms, the request itself; the lookup did not show:
misses behind the cache averaged within 3% of requests with no cache (lower in two rounds, higher in
the third), so L / O was near zero and any hit ratio paid.

### Find the bug

A helper to measure the working set of a request log, for sizing a cache:

```python
def working_set_sizes(stream: list[int], window: int) -> list[int]:
    """|W(t, window)|, the distinct keys among the last `window` requests, once `window` requests have been seen."""
    if window < 1:
        raise ValueError("window must be at least 1")
    inside: set[int] = set()
    sizes: list[int] = []
    for t, key in enumerate(stream):
        inside.add(key)
        if t >= window:
            inside.discard(stream[t - window])
        if t >= window - 1:
            sizes.append(len(inside))
    return sizes
```

<details><summary>Answer</summary>

When a request leaves the window, its key is removed even if the same key was requested again inside
the window; when the leaving key is the one just added, the current request is removed as well. Every
popular key drops out of the set until its next request, so the count is low, and lowest where reuse is
heaviest. Over the reference stream's 900,000 requests the mean came out at 564.0 for τ = 1,000 against
621.3 (9% low), 3,747.8 for τ = 10,000 against 4,317.6 (13%), and 19,185.8 for τ = 100,000 against
24,444.2 (22%): a cache sized from it would be up to a fifth too small. Count each key's occurrences in
the window (`from collections import Counter`), changing three lines into these:

```python
    inside: Counter[int] = Counter()
    ...
        inside[key] += 1
        if t >= window:
            old = stream[t - window]
            inside[old] -= 1
            if not inside[old]:
                del inside[old]
```

</details>

## Tradeoffs & when it's wrong

**A cache or none.** For a cache: with skewed popularity a small one does most of the work (1% of the
IDs, half the requests and nearly half the mean latency here, under the simplest policy), and with a cheap
lookup any hit ratio above L / O pays. Against: every cached value can be stale, and keeping it correct
is [invalidation](cache-invalidation.md) and [consistency work](cache-consistency.md); a cold or flushed
cache sends the full load to an origin sized for the misses; expiring hot keys cause
[stampedes](cache-stampede.md); the cache is memory and another thing to run. With flat popularity the
hit ratio is roughly the fraction of items held. The case against, in full, is [Knowing when _not_ to
cache](when-not-to-cache.md).

**Recency or frequency.** For LFU: under independent requests it was closer to the best online policy
at every size (8.9 points better than LRU at 1%). Against: counts outlive popularity, so yesterday's
hit stays cached unless counts are aged, and it cost more to run (1.6–3.0 s per million requests in the
Python simulation against 0.2 s for LRU). For LRU: it adapts at once to shifting popularity and bursts,
which this stream does not have, and it is cheap. Real policies mix the two; Part B's [Redis
fundamentals](redis-fundamentals.md) covers the ones a server offers.

**Bigger or smaller.** Each doubling bought a similar 6–8 points, so the gain per megabyte falls as the
cache grows; the curve, not a rule of thumb, says where to stop.

### What would change the answer

- **How skewed is your key popularity?** Count the share of requests the top 1% of keys draw. If it is
  large (62% here), a cache of a few percent of the keys serves most requests; if it is near 1%, the hit
  ratio tracks the fraction cached and a cache rarely pays.
- **How does a lookup compare with the work it saves?** An in-process lookup next to milliseconds of
  rendering pays at almost any hit ratio (here it did not show at all). A network cache whose round trip
  is a large fraction of the origin's cost needs h > L / O before it saves anything, and an origin that
  is already cheap may not clear that bar.
- **Does popularity shift over hours (news, launches) or hold steady (a catalogue)?** Shifting
  favours recency, LRU or an aged LFU. Steady, independent requests favour frequency: LFU beat LRU by
  2.6–11.5 points here.
- **Are popular items larger or smaller than the rest?** If you pay for bytes (CDN egress, a slow link),
  size the cache by byte hit ratio; if you pay for origin work per request, by hit ratio. At the same 50.6% hit
  ratio, the byte hit ratio ranged from 40% to 54% as sizes were tied to popularity.
- **Does the working set over a useful window fit in memory?** Here 10,000 requests touched 4,318 IDs,
  about 26 MB of responses: cache them all. If ω keeps climbing with τ and the memory is fixed, size by
  the miss-ratio curve's marginal gain instead.

## Failure modes & operational cost

- **A hit ratio with the wrong denominator.** Counting requests that bypassed the cache as misses, or
  leaving them out of a hit ratio reported as the service's, or counting the warm-up: each changes the
  number that the formula multiplies by the miss cost.
- **Cold start.** After a deploy or a flush, h is 0 until the working set is back; 56,422 of 900,000
  requests here were first requests for their ID, misses for any cache. An origin sized for (1 − h) of
  the load gets all of it ([cache stampede](cache-stampede.md), [failure patterns](cache-failure-patterns.md)).
- **A model taken for the traffic.** The curve above holds for independent Zipf requests with s = 1;
  measure the exponent and the burstiness of real traffic before sizing from it.
- **Cost:** memory (the working set times the response size), CPU for the policy, a copy to keep correct.

## Open questions / to verify

Checked in this session: every snippet and statistic above (mypy 2.5.0 and TypeScript 7.1.2, strict);
Denning's definitions, in the scanned 1968 paper; Breslau et al.'s wording, in their web version. Not
checked:

- Real traffic: its Zipf exponent, how far its requests cluster in time, and how LRU, LFU and their mixes
  (ARC, TinyLFU, Redis's approximated LRU and LFU) rank on it. The ranking above is for independent
  requests only.
- Belady (1966), Mattson et al. (1970) and Che et al. (2002) were not read here; the algorithm and the
  approximation are stated as commonly given and checked only by simulation.
- Size-aware policies (evicting by size and cost, not only recency or frequency) for byte hit ratio.

## Sources

- Denning, "The Working Set Model for Program Behavior", Communications of the ACM 11(5), 1968, [doi:10.1145/363095.363141](https://doi.org/10.1145/363095.363141) ([scanned copy](https://denninginstitute.com/pjd/PUBS/WSModel_1968.pdf), read 2026-12-20)
- Belady, "A study of replacement algorithms for a virtual-storage computer", IBM Systems Journal 5(2), 1966, [doi:10.1147/sj.52.0078](https://doi.org/10.1147/sj.52.0078) (not read here)
- Mattson, Gecsei, Slutz and Traiger, "Evaluation techniques for storage hierarchies", IBM Systems Journal 9(2), 1970, [doi:10.1147/sj.92.0078](https://doi.org/10.1147/sj.92.0078) (not read here)
- Breslau, Cao, Fan, Phillips and Shenker, ["Web Caching and Zipf-like Distributions: Evidence and Implications"](https://pages.cs.wisc.edu/~cao/papers/zipf-implications.html), INFOCOM 1999 (read 2026-12-20)
- Che, Tung and Wang, "Hierarchical Web caching systems: modeling, design and experimental results", IEEE Journal on Selected Areas in Communications 20(7), 2002, [doi:10.1109/JSAC.2002.801752](https://doi.org/10.1109/JSAC.2002.801752) (not read here)
