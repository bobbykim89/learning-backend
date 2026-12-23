---
title: "Redis fundamentals: data structures, TTLs, expiration, eviction policies (LRU/LFU/allkeys)"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-21
---

## What it is

Redis is an in-memory key-value server: one process holds every key in RAM and executes clients'
commands one at a time. As a cache it sits beside the service, and every instance shares one copy. This
topic covers the server; [caching patterns](caching-patterns.md), [cache key
design](cache-key-design.md), [invalidation](cache-invalidation.md) and [Phase 2 — Key-value,
wide-column, time-series, graph databases](../02-data/beyond-relational/datastore-families.md) cover the
rest. Two terms, used with these meanings throughout Phase 4:

- **Expiration:** removal of a key because its time to live (TTL) has run out. Redis expires keys in two
  ways. *Lazily*: a command that touches an expired key finds it gone. *Actively*: Redis periodically
  samples keys that carry a TTL and deletes the expired ones, so keys nobody reads again still free
  their memory.
- **Eviction:** removal of a key before its TTL, because memory reached `maxmemory`. Which key goes is
  the eviction policy's choice. An evicted key was still valid; an expired one was not.

**Structures a cache uses.** A *string* holds one value of any bytes, here an article's rendered JSON; a
*hash* holds named fields, read or changed one at a time. `SET key value EX 60` stores a value and its
TTL in one command; `SET` without `EX` on an existing key clears its TTL; `TTL key` reads what is left.

**Eviction policies** (`maxmemory-policy`; Redis 8.12.2 accepted these ten):

| Policy | Candidates | Evicts |
|---|---|---|
| `noeviction` | none | nothing: a command that adds data fails with an `OOM` error; reads still work |
| `allkeys-lru` / `volatile-lru` | all keys / keys with a TTL | the least recently used, approximated |
| `allkeys-lfu` / `volatile-lfu` | all / with a TTL | the least frequently used, approximated |
| `allkeys-lrm` / `volatile-lrm` | all / with a TTL | the least recently *modified* (written), approximated |
| `allkeys-random` / `volatile-random` | all / with a TTL | a random key |
| `volatile-ttl` | keys with a TTL | the one with the shortest remaining TTL |

The approximation is sampling. The eviction page says Redis "samples a small number of keys at random
and then evicts the ones with the longest time since last access" (section "Approximated LRU
algorithm"), with `maxmemory-samples` (5 here) setting how many. LFU keeps a small logarithmic counter
per key that decays over time (`lfu-log-factor` 10 and `lfu-decay-time` 1 minute here). The volatile
policies "behave like `noeviction` if no keys have an associated expiration" (section "Eviction
policies"). The policies are what [Cache theory](cache-theory.md)'s LRU and LFU become in a server.

## Why it exists (what came before)

A dictionary in each service instance is the fastest lookup, but each holds its own copy, warms alone
and drifts ([In-process caching](in-process-caching.md)). memcached moved the cache into a shared
server: one copy, sized apart from the service, for a round trip. Redis kept that shape and added
structures, scripts and persistence ([Redis beyond caching](redis-beyond-caching.md)).

## Smallest example

Setup: the [reference workload](load-testing.md#the-reference-workload), AMD Ryzen 7 5800X (16 logical
CPUs). Redis 8.12.2 (official image `redis:8.12.2`, digest
`sha256:f0f308ce3b9a22a57e11df9e8d7fdfc48daf4351c3ca3d2c017a2fb0e9df071a`) with `--save "" --appendonly
no` (no persistence), a password and an explicit `maxmemory` and policy, on Docker Desktop VM vCPUs
2,3,10,11 beside PostgreSQL 18.7; redis-py 8.2.1 (asyncio, pure-Python parser) on CPython 3.14.8 and
node-redis 6.4.0 on Node 24.24.0, services on CPUs 0,1,8,9, k6 v2.4.0 on 4–7,12–15.

**The read path.** GET; on a miss, read and render, then SET with its TTL in one command. Any Redis
error or timeout falls through to the database, and the SET is then skipped. Every client default that
matters was set, because the two libraries' defaults differ (read in the installed sources):

```python
cache = Redis.from_url(
    os.environ["REDIS_URL"],
    socket_connect_timeout=0.1,  # default 5 s
    socket_timeout=0.1,  # per command; default 5 s
    retry=Retry(NoBackoff(), 0),  # default: 10 retries, exponential backoff up to 1 s
    max_connections=10,  # default 100; past it, MaxConnectionsError (a RedisError)
    health_check_interval=0,  # the default, set explicitly
    protocol=2,  # default 3 (RESP3)
)

# in get_article, after the ID is validated:
    key = f"article:{int(article_id)}"
    try:
        cached = await cache.get(key)
        state = "MISS"
    except RedisError:
        cached, state = None, "SKIP"
    if cached is not None:
        return Response(cached, media_type="application/json", headers={"X-Cache": "HIT"})
    # ... read the row and render, as before; body is the JSON bytes
    if state == "MISS":
        try:
            await cache.set(key, body, ex=TTL)
        except RedisError:
            pass
    return Response(body, media_type="application/json", headers={"X-Cache": state})
```

```typescript
const cache = createClient({
  url: process.env.REDIS_URL,
  RESP: 2, // default 3 (RESP3)
  socket: {
    connectTimeout: 100, // default 5,000 ms
    reconnectStrategy: 500, // default: 50 ms doubling to 2 s, plus up to 200 ms jitter
  },
  disableOfflineQueue: true, // default false: commands wait, unbounded, while reconnecting
  commandOptions: { timeout: 100, rejectInFlight: true }, // default: no command timeout
  pingInterval: 0, // off, the default, set explicitly
});
cache.on("error", () => {}); // reconnect failures; each command sees its own rejection
cache.connect().catch(() => {}); // reconnectStrategy keeps trying in the background

// in the route, after the ID is validated:
  const key = `article:${BigInt(raw)}`;
  let cached: string | null = null;
  let state = "MISS";
  try {
    cached = await cache.get(key);
  } catch {
    state = "SKIP";
  }
  if (cached !== null) {
    res.set("X-Cache", "HIT").type("json").end(cached);
    return;
  }
  // ... read the row and render, as before; body is the JSON string
  if (state === "MISS") {
    try {
      await cache.set(key, body, { expiration: { type: "EX", value: TTL } });
    } catch {
      // serve the body either way
    }
  }
  res.set("X-Cache", state).type("json").end(body);
```

Part A's 3,043 requests (`404`s and malformed IDs included), each service against its own empty cache,
gave identical status, body and `X-Cache` in both runtimes: 894 `HIT`, 2,138 `MISS`. Redis counted 894
hits and 2,140 misses: two valid but unknown IDs were looked up and answered `404`. Entries written by
one runtime were served by the other. With the container stopped, all 3,032 found articles came back
`200 SKIP`, bodies identical to the healthy run. With it paused (port open, no replies), the median
request took 104 ms (Python) and 102 ms (Node): the 100 ms timeout plus the database. When Redis came
back, Python's next request used it; Node's came 0.3 s later, within its 500 ms reconnect interval.

**Memory per entry.** 10,000 articles (JSON mean 6,123 bytes), change in `used_memory` over 10,000:

```text
                         bytes per entry   overhead over the JSON
string, EX 3600          6,855             +732 (12%)
string, no TTL           6,818             +695
hash, 6 fields, EXPIRE   6,940             +817 (fields and values: 6,024 bytes)
```

The TTL cost about 37 bytes; the hash cost 85 more than the string though it stored 99 fewer bytes, in
the `hashtable` encoding rather than the compact `listpack`, consistent with `html` exceeding
`hash-max-listpack-value` (64).

**Expiration, observed.** 10,000 keys of 6,000 bytes with `PX 1000`, loaded in 0.73 s, then only
counters read. With active expiry on, all were gone by 1.75 s and `used_memory` fell from 63.7 MB to 1.6
MB, though no key was read. With it off (`DEBUG SET-ACTIVE-EXPIRE 0`, enabled for this container only),
all 10,000 still held 63.7 MB 2 s after loading; reading 100 returned nothing and removed those 100
(`expired_keys` 100), and a `SCAN` removed the other 9,900. Until expiry runs, an expired key still
occupies memory.

**Eviction policies against the curve.** A replay harness, run inside the Redis container (Node 24.24.0,
node-redis 6.4.0), sent the reference stream in order through the read path's commands (GET; on a miss,
SET with `EX 3600`, so nothing expired) to a fresh Redis per run, at 9,700–18,500 requests a second. As
in [Cache theory](cache-theory.md), the first 100,000 requests warmed the cache, then `CONFIG
RESETSTAT`; the hit ratio counts the last 900,000, and `INFO stats` equalled the harness's count in
every run. The replays wrote filler values with each article's JSON length, not article JSON;
`MEMORY USAGE` averaged 6,807.1 B per key for both. Entry count: `maxmemory` less the empty server's
1.6–1.8 MB, over the 6,855 bytes above, predicts 961–987 entries at 8 MB and 9,527–9,553 at 64 MB; sampled `DBSIZE` averaged 986–1,004 and
9,570–9,659. The model is `cache-theory`'s simulation of the matching exact policy at each cell's own
entry count. Three runs per cell, median [min–max]:

```text
                     8 MB (986–1,004 entries)             64 MB (9,570–9,659 entries)
policy               Redis                   model        Redis                   model
noeviction           0.5084 [0.5084–0.5090]  0.5086 first 0.7344 [0.7344–0.7344]  0.7344 first
allkeys-lru          0.4641 [0.4634–0.4658]  0.5049 LRU   0.7282 [0.7282–0.7286]  0.7331 LRU
  10 samples         0.4642 [0.4631–0.4667]  0.5049 LRU   0.7304 [0.7303–0.7305]  0.7331 LRU
allkeys-lfu          0.5861 [0.5859–0.5864]  0.5938 LFU   0.7684 [0.7678–0.7687]  0.7782 LFU
allkeys-random       0.4619 [0.4602–0.4627]  0.4639 rand  0.6942 [0.6934–0.6944]  0.6962 rand
allkeys-lrm          0.4579 [0.4568–0.4584]  0.4637 FIFO  0.6963 [0.6962–0.6963]  0.6965 FIFO
volatile-lru         0.4634 [0.4621–0.4647]  0.5049 LRU   0.7284 [0.7282–0.7288]  0.7331 LRU
volatile-lfu         0.5847 [0.5841–0.5865]  0.5936 LFU   0.7684 [0.7678–0.7685]  0.7782 LFU
volatile-random      0.4613 [0.4595–0.4620]  0.4638 rand  0.6947 [0.6943–0.6951]  0.6969 rand
volatile-ttl         0.4637 [0.4635–0.4638]  0.4636 FIFO  0.6966 [0.6964–0.6967]  0.6965 FIFO
volatile-lrm         0.4578 [0.4570–0.4582]  0.4637 FIFO  0.6963 [0.6962–0.6963]  0.6965 FIFO
top-k / Belady                               0.618 / 0.665                        0.806 / 0.850
```

"First" admits keys until full and never evicts; "FIFO" evicts the oldest written. Five readings:

- **`volatile-lru`, `-lfu`, `-random` and `-lrm` came within 0.15 points of their `allkeys-*` twins**:
  every key had a TTL. With one TTL for all, `volatile-ttl` and `lrm` (each key written once) evict the
  oldest: both matched FIFO.
- **`allkeys-lru` at 8 MB was 4.1 points below exact LRU, 0.2 points above random**; 10 samples changed
  nothing. Exact LRU at about 1,000 entries keeps a key for about 1,736 requests (`cache-theory`'s T_C),
  0.1–0.2 s at replay speed, and `OBJECT IDLETIME` counts whole seconds. Paced at 250 requests a second
  (requests 50,000–150,000, three runs), `allkeys-lru` gave 0.4999 [0.4998–0.5001] against exact LRU's
  0.5030; unpaced, 0.4613 [0.4601–0.4617], and random 0.4583. The gap came from the request rate,
  consistent with recency kept in whole seconds. At 64 MB (T_C about 2 s) LRU came within 0.5 points.
- **`allkeys-lfu` came within 1 point of exact LFU, and lost 2 more paced**: 0.5534 [0.5524–0.5538] over
  10 minutes, against 0.5743 unpaced and 0.5888 exact on that window, consistent with counters decaying
  each minute (`lfu-decay-time` 1). Paced, LFU still beat LRU by 5.35 points.
- **`noeviction` matched "first"**: the cache froze with the first articles, which here stayed popular.
- **The policy moved the hit ratio by 12.8 points at 8 MB and 7.4 at 64 MB**; top-k, the bound without
  knowing the future, sat 3.2 and 3.8 points above the best policy.

**At `maxmemory` under `noeviction`.** A 4 MB Redis filled after 384 articles. From then every SET got
`OOM command not allowed when used memory > 'maxmemory'.` (1,413 of 3,000 requests in Python, 1,414 in
Node), reads kept working, and both services answered all 3,000 requests `200`: 1,203 `HIT` and 1,797
`MISS`, identically. The cache froze with whichever articles came first; `used_memory` stood at
4,242,776, above the 4,194,304 limit, consistent with the check running before a command, not after.

**Against no cache.** k6 replayed the stream at 50% of each runtime's saturation reference value (Python
440 req/s, Node 3,000 req/s: clean-run thresholds from one session, not ceilings) to Part A's service
and to the read path above (256 MB, `allkeys-lru`, TTL 60 s: nothing evicted or expired). Each Redis run
began with `FLUSHALL` and `CONFIG RESETSTAT`, so the 10 s warm-up filled an empty cache and the hit
ratio counts the 30 s measured window. Three runs each, interleaved in one session per runtime; none
dropped an iteration or failed a request, and no p99 or in-flight count trended up across a window.
Milliseconds, median [min–max]; CPU per request, the service's and Redis's:

```text
                 p50               p99               mean              service CPU       Redis CPU
Python 220/s
  no cache       3.18 [3.16–3.21]  4.54 [4.43–4.80]  3.15 [3.13–3.16]  2.14 [2.13–2.14]  -
  Redis          0.87 [0.87–0.91]  5.29 [5.25–5.93]  2.11 [2.08–2.19]  1.19 [1.19–1.23]  0.087 [0.086–0.090]
    HIT          0.80 [0.80–0.82]  1.33 [1.23–1.83]
    MISS         3.98 [3.94–4.08]  5.95 [5.89–6.95]
Node 1,500/s
  no cache       1.01 [0.98–1.01]  2.25 [2.20–2.40]  1.06 [1.02–1.07]  0.30 [0.30–0.31]  -
  Redis          0.62 [0.61–0.64]  2.77 [2.68–2.98]  0.95 [0.94–0.99]  0.19 [0.19–0.21]  0.050 [0.049–0.050]
    HIT          0.58 [0.57–0.59]  1.49 [1.48–1.79]
    MISS         1.86 [1.83–1.93]  3.97 [3.69–4.05]
```

Hit ratio over the window: Python 0.5951 by the client, 0.5946 [0.5946–0.5951] by `INFO stats`; Node
0.7511 and 0.7510 (Redis's samples sit up to 0.23 s from the window's edges). Over each whole run the
two counts were equal (Python: 4,916 hits, 3,885 misses). Node's ratio is higher because at 1,500 a
second a run covers more of the stream, so more requests repeat an article. The mean fell by a third in
Python and a tenth in Node, and the service's CPU per request by 44% and 37%. The p99 rose in both: the
slowest requests are misses, and a miss paid the `GET` and the `SET` on top of the database: 0.80 ms
(Python) and 0.85 ms (Node) more than no cache at the median.

**One command at a time.** Client A sent `GET` every 2 ms for 4 s; client B, in another process, ran a
Lua busy loop with `EVAL`, then `KEYS *` over 100,000 keys. In three runs `SLOWLOG` timed the loop at
276–280 ms on the server, and A's slowest `GET` in that second took 276–279 ms against a median of 0.46
ms: no other command ran meanwhile. `KEYS *` ran 10.7 and 11.5 ms (under the 10 ms log threshold in the
third run) and A's slowest `GET` took 8–12 ms; B itself waited 370–375 ms, mostly receiving and parsing
100,001 keys, which stalled no other client.

### Find the bug

Another version of the Node route, with the same client settings as above.

```typescript
  const key = `article:${BigInt(raw)}`;
  let cached: string | null = null;
  let state = "MISS";
  try {
    cached = await cache.get(key);
  } catch {
    state = "SKIP";
  }
  if (cached !== null) {
    res.set("X-Cache", "HIT").type("json").end(cached);
    return;
  }
  // ... read the row and render, as before; body is the JSON string
  if (state === "MISS") {
    cache.set(key, body, { expiration: { type: "EX", value: TTL } });
  }
  res.set("X-Cache", state).type("json").end(body);
```

<details><summary>Answer</summary>

The SET's promise is neither awaited nor given a `.catch`, so when it rejects nothing handles it, and
Node 24 ends the process on an unhandled rejection. A GET that succeeds followed by a SET that fails is
enough: a timeout, Redis stopping between the two, or a full `noeviction` cache. Against the 4 MB
`noeviction` Redis above, the route served 538 requests; the first SET refused with `OOM` killed the
process (`SimpleError: OOM command not allowed …`, exit code 1), and the next 2,461 requests were
refused, where the read path above served all 3,000. The fault hides while Redis is healthy, and with
Redis stopped too, because a failed GET skips the SET. Fix: await the SET inside `try`/`catch`, as
above, or attach `.catch(() => {})` so the response does not wait for it.

</details>

## Tradeoffs & when it's wrong

**Redis or an in-process cache.** For Redis: every instance shares one copy, so the fleet gets the hit
ratio of one cache of that size rather than N smaller caches that each warm and drift; it survives a
deploy; its memory is sized apart from the service; and an entry is removed in one place. Against: every
lookup is a round trip (a hit took 0.80 ms in Python and 0.58 ms in Node here), latency now depends on
another server and on client settings easy to leave at their defaults, and the server has to be run,
monitored and failed over. For an in-process cache: a lookup costs no hop and nothing to operate.
Against: each instance holds its own copy, warms from nothing on every start, and serves data as far
behind as its own last load ([In-process caching](in-process-caching.md)).

**Which policy.** On this stream `allkeys-lfu` beat `allkeys-lru` at both sizes (12.2 points at 8 MB,
4.0 at 64 MB, 5.35 paced), because requests were independent draws from fixed popularities, where
frequency is the better signal. The documentation suggests `allkeys-lru` as the default when some keys
are read far more than others, and LRU adapts at once when popularity shifts, which this stream never
does. `noeviction` did well only because the first keys stayed popular; it is the policy for data that
must not be dropped, and a cache under it stops admitting anything new. The `volatile-*` policies let
one instance mix cache entries (with TTLs) and keys that must stay (without), at the risk of evicting
nothing when no key has a TTL; the documentation recommends two instances instead.

**String or hash.** A string returns the whole JSON in one read and cost 85 bytes less per entry here. A
hash lets one field be read or updated alone, which pays when fields change independently or are read
separately; with large fields it loses the compact encoding. How long an entry may live is a [staleness
budget](cache-consistency.md) and its removal on change is [invalidation](cache-invalidation.md).

### What would change the answer

- **How many instances of the service are there?** One: an in-process cache gives the same hit ratio
  without the hop. Many: Redis gives them one shared hit ratio instead of N cold, drifting ones.
- **Is a miss expensive against a round trip to Redis?** If so, a cache pays: Python's 3.2 ms render
  against a 0.80 ms hit cut the mean by a third. If not, it barely does (Node, at a 0.75 hit ratio: 1.0
  ms against 0.58, a tenth), and in both the p99 rose, because a miss also paid the cache's round trips.
- **Does the working set fit under `maxmemory`?** If the memory holds most of what is read, the policy
  barely matters and the cheapest one will do; if it holds a small fraction (1% of IDs at 8 MB here),
  the policy moved the hit ratio by 12.8 points.
- **Does popularity shift over hours, or hold steady?** Steady, independent requests favour
  `allkeys-lfu`; shifts and bursts favour `allkeys-lru`, which forgets old popularity at once.
- **Must a request succeed when Redis does not answer?** If so, set connect and command timeouts, fall
  through, as above, and size the database for every read (at the defaults a paused Redis held a request
  59 s in Python, indefinitely in Node). If it may fail, the database need not take every read.
- **Do keys that must never be evicted live in the same instance?** If so, `noeviction` or a
  `volatile-*` policy with TTLs only on cache entries; if not, `allkeys-*`, which needs no TTL to
  choose.

## Failure modes & operational cost

- **Client defaults turn a stalled cache into a stalled service.** Against a paused container, redis-py
  8.2.1 at its defaults raised `TimeoutError` after 59.3 s (consistent with its source's 5 s timeout and
  10 retries); node-redis 6.4.0 had neither answered nor errored after 90 s. With the settings above,
  0.1 s.
- **A cache write that can crash the service:** the Find the bug above. Every Redis call needs a handled
  failure path, the write as much as the read.
- **Full under `noeviction`, or under a `volatile-*` policy with no TTLs:** every write fails with
  `OOM`, the cache keeps whatever arrived first, and `used_memory` can sit above `maxmemory`.
- **One slow command delays every client:** the 280 ms script above stalled every `GET` for as long; a
  command whose cost grows with the keyspace, like `KEYS`, grows that stall with it.
- **Memory beyond the data:** 12% over the JSON per string entry here, plus the empty server's 1.6 MB,
  and whatever a replicated or persisted instance holds outside `maxmemory` (Open questions).
- **A restart empties it:** all reads hit the database until the [working set](cache-theory.md) is back.
- **Cost to run:** one more server, its memory, monitoring (`INFO stats`), failover, and client
  settings.

## Open questions / to verify

Checked in this session: every snippet and number above (mypy 2.5.0 and TypeScript 7.1.2, strict); the
policy list and settings named above by `CONFIG GET` on 8.12.2; expiry; the `OOM` reply; the clients'
defaults, in their sources and against a paused server. Not checked:

- Valkey, KeyDB, Dragonfly, and managed services (ElastiCache, Memorystore, Azure Cache for Redis):
  whether eviction, expiry, memory accounting and defaults match Redis 8.12.2. None was run or read.
- Failover (Sentinel, Cluster) and what a promoted replica lacks; persistence and its cost. Not run.
- What sets the LRU's resolution: whole seconds is consistent with `OBJECT IDLETIME` and the paced runs,
  but Redis's source was not read. LFU decay over hours; `maxmemory-samples` above 10.
- Active expiry with millions of keys or mass expiry (`hz` 10 here); only 10,000 keys were observed.
- I/O threads (`io-threads` > 1), and round trips on a real network: every number here went through
  Docker Desktop's port forwarding.
- What `maxmemory` leaves out: the eviction page says replication and append-only-file buffers are not
  counted against it (section "Setting maxmemory for a replicated or persisted instance"). Not run.

## Sources

- [Redis documentation: Key eviction](https://redis.io/docs/latest/develop/reference/eviction/), sections "Eviction policies", "Approximated LRU algorithm", "LFU eviction", "LRM eviction" (read 2026-12-21)
- [Redis documentation: `EXPIRE`](https://redis.io/docs/latest/commands/expire/), appendix "How Redis expires keys" (read 2026-12-21)
- [redis-py](https://github.com/redis/redis-py) 8.2.1 and [node-redis](https://github.com/redis/node-redis) 6.4.0: defaults read in the installed sources (`redis/_defaults.py`, `redis/asyncio/client.py`; `@redis/client/dist/lib/client/socket.js`, `commands-queue.d.ts`)
