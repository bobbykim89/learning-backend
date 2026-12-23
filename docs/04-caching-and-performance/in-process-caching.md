---
title: In-process caching and its multi-instance pitfalls
phase: 04-caching-and-performance
status: learning
updated: 2026-12-21
---

## What it is

A cache held in the service's own memory: a dictionary with a bound and an expiry, checked before the
work it saves. A hit is a hash-table probe in the same process. One term, used with this meaning
throughout Phase 4:

- **Per-instance cache:** a cache whose contents live in one process and serve that process only. N
  instances of a service hold N independent caches. Each fills from its own misses and evicts by its own
  traffic. Each expires entries on its own clock, and each is empty again after its own restart.

**Bounded or unbounded.** An unbounded cache (a module-level `dict`, a `Map`) grows with every distinct
key it sees. A bounded one holds at most N entries or bytes and evicts by a policy, here the LRU of
[Cache theory](cache-theory.md). A TTL limits how old an entry gets; a bound limits its memory. Neither
does the other's job. Why instances should hold no state that matters is [Phase 10 —
Statelessness](../10-scaling/statelessness.md); the shared alternative is [Redis](redis-fundamentals.md);
where reads and writes go is [Caching patterns](caching-patterns.md), and when entries die is
[Invalidation](cache-invalidation.md).

## Why it exists (what came before)

Keeping results already computed is as old as memoisation, and a service running as one long-lived
process could serve most requests from a dictionary. Scaling out put many processes behind a load
balancer, each with its own dictionary. Cache servers every instance shares (memcached, then Redis) moved
the cache out of the process for a round trip per lookup; the in-process cache stayed, because a hit
without that round trip is the cheapest there is.

## Smallest example

Setup: the [reference workload](load-testing.md#the-reference-workload) on an AMD Ryzen 7 5800X (16
logical CPUs). Two instances of each service share host CPUs 0,1,8,9, and request i of the stream goes
to instance i mod 2 (round-robin). CPython 3.14.8 (standard build, `sys._is_gil_enabled()` True) with
cachetools 8.0.5; Node 24.24.0 with lru-cache 11.6.4; PostgreSQL 18.7, and a Redis 8.12.2 for
comparison, on Docker Desktop VM vCPUs 2,3,10,11; k6 v2.4.0 on CPUs 4–7,12–15.

The cache holds each article's JSON, 1,000 entries per instance, TTL 60 s from insertion, LRU order, a
hit not extending the TTL:

```python
local: TTLCache[int, bytes] = TTLCache(maxsize=1000, ttl=60, timer=time.monotonic)
# TTLCache: LRU order, one TTL from insertion; an expired entry is a miss, removed by a write or len()


@app.get("/articles/{article_id}")
async def get_article(article_id: str) -> Response:
    if not ID.fullmatch(article_id) or not 0 < int(article_id) <= MAX_BIGINT:
        return not_found()
    aid = int(article_id)
    cached = local.get(aid)  # None if absent or expired; hit and miss counters omitted
    if cached is not None:
        return Response(cached, media_type="application/json", headers={"X-Cache": "HIT"})
    body = await load(aid)  # read the row and render, as before; None if there is none
    if body is None:
        return not_found()
    local[aid] = body  # evicts the least recently used entry when full
    return Response(body, media_type="application/json", headers={"X-Cache": "MISS"})
```

```typescript
const local = new LRUCache<string, string>({
  max: 1000, // entries
  ttl: 60_000, // milliseconds
  ttlAutopurge: false, // the default: expired entries go when read or evicted
  updateAgeOnGet: false, // the default: a hit does not extend the TTL
  allowStale: false, // the default: an expired entry is a miss
});

app.get("/articles/:id", async (req, res) => {
  const raw = req.params.id;
  if (!ID.test(raw) || BigInt(raw) < 1n || BigInt(raw) > MAX_BIGINT) {
    notFound(res);
    return;
  }
  const id = BigInt(raw).toString(); // "007" and "7" share an entry, as int() does in Python
  const cached = local.get(id); // hit and miss counters omitted
  if (cached !== undefined) {
    res.set("X-Cache", "HIT").type("json").end(cached);
    return;
  }
  const body = await load(id); // read the row and render, as before; null if there is none
  if (body === null) {
    notFound(res);
    return;
  }
  local.set(id, body);
  res.set("X-Cache", "MISS").type("json").end(body);
});
```

Part A's 3,043 parity requests (`404`s and malformed IDs included) were sent to one fresh instance of
each runtime. They gave identical status, body and `X-Cache` in both: 887 `HIT`, 2,145 `MISS` and 11
`404`. The bodies were identical to the uncached path's, and each cache's own counters equalled the
headers.

**Memory per entry.** The JSON of 10,000 articles (mean 6,070 bytes) was stored and measured as live
memory after a garbage collection: in Python the growth `tracemalloc` saw, in Node `heapUsed` with the
cache minus `heapUsed` after clearing it. Three runs each, within 300 bytes of each other in total. Then
all 80,808 distinct IDs of the reference stream went through a bounded cache of 1,000 and through a plain
`dict` / `Map`, what an unbounded cache holds after the stream's 1,000,000 requests:

```text
                             Python               Node
per entry (10,000 entries)   6,326 B (+256)       6,155 B (+85)       (+ over the JSON)
bounded, 1,000 held          6.6 MB live          6.2 MB live
unbounded, 80,808 held       500.7 MB live        500.3 MB live
  process RSS after          585 MB               1,011 MB
```

An entry cost its JSON plus 256 bytes in `TTLCache` (94 in a plain `dict`), 85 in `LRUCache` (89 in a
`Map`). Measured from the start instead, Node's bounded cache came out at 5.6 MB, below its own 6.2 MB of
JSON, because the rest of the heap shrank by 0.63 MB meanwhile. Node's `external` memory also grew, by
11–22 MB, but by 0.06 MB when finalizers ran and a second collection preceded the measurement, so it was
not the cache. RSS exceeded the live data in both runtimes; in Node the bounded cache's churn alone raised
it by 195 MB, consistent with V8 keeping the heap it grew (cause not established).

**Against Redis and no cache.** k6 replayed the stream at 50% of each runtime's saturation reference value
(Python 440 req/s, Node 3,000 req/s: clean-run thresholds from one session, not ceilings), split across
the two instances: no cache, the in-process cache above, and the Redis read path of [Redis
fundamentals](redis-fundamentals.md) against one Redis both instances share, its `maxmemory` set for about
2,000 entries, the two in-process caches combined (`allkeys-lru`, TTL 60 s). Interleaved, three rounds in
one session per runtime. Every run started fresh processes, so the in-process caches were empty. Redis was
emptied with `FLUSHALL` before each run. The 10 s warm-up filled the caches, and hit ratios count the 30 s
measured window, by the client (`X-Cache`) and by each cache's own counters. No run dropped an iteration
or failed a request, and no p99 or in-flight count rose across a window. In-process hit ratios were
identical in all three runs. Milliseconds, median [min–max]; CPU per request:

```text
               p50               p99               mean              service CPU       PostgreSQL CPU    hit ratio
Python 220/s
  no cache     3.45 [3.22–3.47]  5.41 [4.46–5.62]  3.43 [3.17–3.46]  2.36 [2.17–2.38]  0.244 [0.219–0.249]  -
  in-process   0.43 [0.34–0.45]  5.03 [4.25–5.38]  1.85 [1.69–1.89]  1.31 [1.19–1.33]  0.134 [0.122–0.137]  0.5084
  Redis        0.91 [0.89–0.96]  5.52 [5.28–5.67]  2.21 [2.18–2.31]  1.28 [1.26–1.34]  0.106 [0.104–0.113]  0.5723 [0.5708–0.5725]
Node 1,500/s
  no cache     0.89 [0.89–0.89]  1.69 [1.61–3.06]  0.91 [0.91–0.96]  0.34 [0.34–0.37]  0.207 [0.207–0.209]  -
  in-process   0.24 [0.23–0.24]  1.33 [1.33–1.35]  0.54 [0.53–0.54]  0.23 [0.23–0.23]  0.110 [0.109–0.110]  0.5080
  Redis        0.70 [0.70–0.70]  2.96 [2.93–3.00]  1.13 [1.13–1.13]  0.29 [0.29–0.29]  0.101 [0.101–0.101]  0.5717 [0.5714–0.5722]
```

An in-process hit took 0.30 ms (Python) and 0.12 ms (Node) at the median, against 0.82 and 0.56 ms for a
Redis hit ([Redis fundamentals](redis-fundamentals.md) measured 0.80 and 0.58 in another session, with
one instance). Redis CPU per request was 0.088 ms (Python) and 0.057 ms (Node). Every Redis round trip
went through Docker Desktop's port forwarding, about 375 µs per call from Python in another session
([Redis beyond caching](redis-beyond-caching.md)). With it, Redis cost Node more than it saved: its mean
rose from 0.91 to 1.13 ms. Redis's higher hit ratio is the next section. The Python p99 spreads overlap
(no difference measured). In Node the in-process p99 (1.33–1.35) was below both; Redis's (2.93–3.00) and
no cache's (1.61–3.06) overlap.

**Two caches of 1,000 are not one of 2,000.** Each instance's hit ratio, against `cache-theory`'s exact
LRU simulation of the same stream positions with the same split, and against its steady-state curve:

```text
                                Python 220/s           Node 1,500/s           curve (steady state)
                                measured (simulated)   measured (simulated)
instance 0, 1,000 entries       0.5120 (0.5115)        0.5077 (0.5076)        LRU 1,000: 0.5061
instance 1, 1,000 entries       0.5048 (0.5048)        0.5084 (0.5084)
shared Redis, about 2,000       0.5723 (0.5702)        0.5717 (0.5746)        LRU 2,000: 0.5739
```

Each instance got the hit ratio of a cache of its own size, not of the 2,000 entries the pair holds. Each
instance sees every other request of the same stream, so its 1,000 entries behave like one cache of 1,000
seeing all of it. Simulated at the end of the stream, the two held 1,806 distinct articles, 194 of them
in both, but a request can only hit the half on its own instance. The shared app cache, with the same
total memory, served 6.4 more points of requests. It departed from exact LRU by 0.2–0.3 points, above it
in Python though holding fewer entries and below it in Node, consistent with Redis approximating LRU by
sampling and its entry count moving around 2,000 (`DBSIZE` averaged 1,914–1,918 in the Python windows,
which began before Redis had filled, and 2,000–2,002 in Node's); cause not established. Whole-run hit and
miss counts from the caches' own counters equalled the client's exactly in all 12 cached runs.

**Two instances after a write.** Two Node instances (TTL 60 s) served the stream at 1,500 req/s for 135
s, and k6 recorded which `updated_at` each served for the articles at popularity ranks 1, 3 and 10. At 70
s one `UPDATE` changed it. In the restart case instance 1 was restarted at 35 s, as one step of a rolling
deploy (300–324 requests failed in its 0.5 s down). Three runs each. Seconds after the commit until each
instance served the new version:

```text
                                   instance 0     instance 1     the two disagreed for
started together, in-process       50.8–51.1      50.9–51.3      0–0.4 s
instance 1 restarted, in-process   50.8–51.1      25.2–25.4      25.5–25.8 s
instance 1 restarted, Redis        50.8–51.1      50.8–51.3      0–0.4 s
```

Each instance served the old version until its own entry expired, which can take the whole TTL. Started
together, the two expired within a fraction of a second. One restart moved instance 1's clock by 35 s,
and for 25.5 s round-robin then alternated new and old responses: a user could see the update and then
lose it. With Redis both read one entry and switched together. Articles of lower rank were requested too
rarely to time their switch closely.

**After a restart.** Every in-process run above began cold. The client hit ratio climbed with the
stream:

```text
                      second 0       seconds 1–4    seconds 5–9    window (10–39)
Python, in-process    0.204 (176/s)  0.345 (144/s)  0.473 (116/s)  0.508 (108/s)
Node, in-process      0.359 (965/s)  0.504 (744/s)  0.516 (727/s)  0.508 (738/s)
```

Hit ratio (misses per second, all sent to the database); the three runs agreed within 0.002. A restart
sent the database 1.6 times (Python) and 1.3 times (Node) its steady miss rate in the first second, and
under this skewed stream the hot articles came back within seconds. A deploy empties every in-process
cache together; a Redis cache survives it.

**Threads and the event loop.** Both services serve every request on one thread. In an `async def`
handler, as in Node, no other request runs between `local.get` and the next `await`, so the cache needs
no lock. Between a miss and its `set` there is an `await`, and another request for the same key can miss
too. The instances counted these duplicate loads: none in Python at 110 req/s each, and 1–4 per Node
instance per run at 750 req/s ([Cache stampede](cache-stampede.md) covers them). Threads are different.
Eight threads sharing one cachetools cache of 100 entries, each running 200,000 get-or-set operations
with the GIL enabled, three runs per case:

```text
                  no lock                                              threading.Lock
LRUCache          48–52 KeyError, 15–23 RuntimeError; len 91–96, currsize 100     0 errors, len 100
TTLCache          1,331,456–1,346,808 KeyError, 42–44 RuntimeError                0 errors, len 100
```

Unlocked, `LRUCache` lost entries while still counting itself full. `TTLCache` raised on 83–84% of all
operations, consistent with its internal links breaking (cause not established). The cachetools
documentation says it directly: "Please be aware that all these classes are not thread-safe", and access
from several threads "must be properly synchronized" (section "Cache implementations"). The GIL did not
prevent the races, consistent with it serialising the interpreter rather than a cache method's several
steps. A plain `def` route in FastAPI runs in a thread pool, so such a cache needs a lock there. Node's
`worker_threads` share memory only "by transferring `ArrayBuffer` instances or sharing
`SharedArrayBuffer` instances" (Node documentation), so a worker holds its own cache, like another
instance.

### Find the bug

A version of the Node route with sparse fieldsets (`?fields=id,title`) and the same cache settings
(1,000 entries, TTL 60 s, `updateAgeOnGet` false). `loadArticle` reads the row and renders it into a new
`Article` on each call; validation and `notFound` are as above.

```typescript
interface Article { id: number; slug: string; title: string; author: string; html: string; updated_at: string }

const articles = new LRUCache<string, Article>({
  max: 1000, ttl: 60_000, ttlAutopurge: false, updateAgeOnGet: false, allowStale: false,
});
const FIELDS = ["id", "slug", "title", "author", "html", "updated_at"] as const;

app.get("/articles/:id", async (req, res) => {
  // ... validate req.params.id as above
  const id = BigInt(raw).toString();
  let article = articles.get(id);
  if (article === undefined) {
    const loaded = await loadArticle(id);
    if (loaded === null) {
      notFound(res);
      return;
    }
    article = loaded;
    articles.set(id, article);
  }
  const view: Partial<Article> = article;
  const wanted = typeof req.query.fields === "string" ? new Set(req.query.fields.split(",")) : new Set(FIELDS);
  for (const key of FIELDS) {
    if (!wanted.has(key)) delete view[key];
  }
  res.json(view);
});
```

<details><summary>Answer</summary>

`view` is not a copy: it is the cached object under a wider type. The `delete` removes fields from the
entry every later request reads, so after one sparse request for an article, full requests get `id` and
`title` only until the entry expires or is evicted. The stream's first 3,000 IDs were sent in order with
every 20th request sparse. 587 of the 2,850 full responses (20.6%) came back without `html`, and all 150
sparse ones were correct. A shallow copy per request fixes it, because every field is a primitive:

```typescript
  const view: Partial<Article> = { ...article };
```

With the fix, 0 of 2,850 were missing `html`. Freezing the object on insertion (`Object.freeze(loaded)`)
turns the silent corruption into an error instead: in a module, strict mode, each sparse request threw
`TypeError: Cannot delete property 'slug'` and answered `500`. Caching the serialized JSON, as the main
route does, leaves nothing to mutate.

</details>

## Tradeoffs & when it's wrong

**In-process or Redis.** For in-process: a hit is the cheapest there is (0.12 ms in Node, against 0.56 ms
through Redis), there is nothing to run, and a Redis outage cannot touch it. It gave the lowest mean in
both runtimes here, despite the lower hit ratio. Against: N instances buy one instance's hit ratio for N
times the memory; each falls behind on its own schedule, starts cold on every deploy, and must be reached
one by one to remove an entry. For Redis: one copy, the combined size's hit ratio (6.4 points
more here), one place to remove an entry, and it survives deploys. Against: every lookup pays a round
trip, which at this hit ratio made Node slower than no cache at all, plus a server to run ([Redis
fundamentals](redis-fundamentals.md)). Using both, a small in-process layer in front of Redis, trades
between them; [The full cache hierarchy](cache-hierarchy.md) compares the layers.

**Bound by entries or by bytes.** An entry bound is simple, but with responses of 2.4–9.9 KB its memory
varies fourfold; lru-cache's `maxSize` with `sizeCalculation`, and cachetools' `getsizeof`, bound by bytes
instead (not measured here).

**A short TTL or a long one.** The TTL is the longest an instance serves an old version, and with several
instances it is also how long they can disagree. A shorter TTL also means more misses. How long an old
version is acceptable is a [staleness budget](cache-consistency.md); removing entries on change instead
is [invalidation](cache-invalidation.md).

### What would change the answer

- **How many instances serve the same keys?** One: an in-process cache gets the hit ratio of a shared
  cache of its size, at the lowest cost per hit. Two or more behind a round-robin balancer: each gets only
  its own size's ratio (6.4 points below a shared app cache of the same total memory at two, here), so
  one cache the instances share serves more requests from that memory.
- **Is a miss expensive against a network round trip?** Python's 3.4 ms render made either cache pay. A
  cheap origin (Node's 0.9 ms) gained from the in-process cache and, at this 0.57 hit ratio, lost from
  Redis; at 0.75 in [Redis fundamentals](redis-fundamentals.md) Redis saved Node a tenth. Where it breaks
  even depends on the hit ratio.
- **May two users see different versions of an entry, for up to a TTL?** If not, an in-process cache
  needs a short TTL or invalidation that reaches every instance; if they may, a TTL alone will do.
- **Do you deploy many times a day?** Then every deploy empties every in-process cache, and the database
  sees the miss rate of a cold start (1.3–1.6 times the steady one in the first second here); a shared
  app cache keeps its contents. Deploying rarely, cold starts are rare too, and on a skewed stream like
  this one over within seconds, so they need not decide it.
- **Does the cache you need fit in every process's memory?** At 6.2–6.3 KB per entry here, 1,000
  entries cost about 6 MB per process, times instances and workers. If it fits, the in-process cache
  costs only that memory. If not, each instance hits like the smaller cache it can afford: prefer one
  shared app cache, or a small in-process layer in front of it.
- **Do handlers run on threads (sync Python, thread pools)?** Then the cache needs a lock. On one event
  loop it needs none, but concurrent misses for a key still each load it.

## Failure modes & operational cost

- **Unbounded growth.** A cache without a bound grew to 500 MB of live data per instance on one pass of
  the stream, and keeps growing with every new key. RSS rose past the live data in both runtimes: size
  containers by RSS observed under churn, not by entries × entry size.
- **Instances that disagree.** After a write, each instance serves its old copy until its own entry
  expires (measured above). Users routed to different instances see different versions, and a user can
  see a version go backwards between two requests.
- **Cold after every deploy, and diluted.** Every instance restarts empty at once, and N caches of C
  entries hit like one cache of C, not one of N × C.
- **Shared mutable state.** Threads without a lock break the cache itself, GIL or not; a cached object
  handed out and changed (the Find the bug) changes it for every later reader.
- **Cost:** memory in every process and nothing to operate; invalidation must reach every instance, a
  broadcast to build.

## Open questions / to verify

Checked in this session: every snippet and number above (mypy 2.5.0 and TypeScript 7.1.2, strict); the
defaults named in the comments, read in the installed sources of cachetools 8.0.5 and lru-cache 11.6.4;
the thread-safety and worker quotes against the current documentation. Not checked:

- The free-threaded CPython build (3.14t). The Python documentation says built-in `dict`, `list` and
  `set` "use internal locks"; whether cachetools' multi-step methods race more or less there was not run.
- That FastAPI runs a plain `def` route in a thread pool is from its documentation, not run here.
- Load balancers that route by key (consistent hashing) give each instance a disjoint share of the keys,
  so N caches would hold N different sets. Not measured; only round-robin was run.
- What keeps Node's RSS high after churn; bounding by bytes. Neither was run. The invalidation broadcast
  to every instance is now measured in [Invalidation strategies](cache-invalidation.md). Every Redis
  round trip went through Docker Desktop's port forwarding; on a real network the gap between an
  in-process hit and a Redis hit will differ.

## Sources

- [cachetools 8.0.5 documentation](https://cachetools.readthedocs.io/en/stable/), section "Cache implementations" (read 2026-12-21); source of `TTLCache` in the installed package
- [lru-cache](https://github.com/isaacs/node-lru-cache) 11.6.4: option documentation and defaults read in the installed `dist/esm/index.d.ts` and `index.js`
- [Python 3.14: Python support for free threading](https://docs.python.org/3.14/howto/free-threading-python.html), sections "Identifying free-threaded Python", "Thread safety" (read 2026-12-21)
- [Node.js 24: Worker threads](https://nodejs.org/docs/latest-v24.x/api/worker_threads.html), introduction (read 2026-12-21)
- [Cache theory](cache-theory.md) for the miss-ratio curve and its simulator; [Redis fundamentals](redis-fundamentals.md) for the Redis read path and its round trip
