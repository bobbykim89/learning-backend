---
title: "Invalidation strategies: TTL, event-driven, write-invalidate — and why this is genuinely hard"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-22
---

## What it is

A cached value was built from the store at one moment. **Invalidation** is removing (or replacing) it
because the data it was built from has changed, so that the next read goes back to the store. Three
terms, used with these meanings throughout Phase 4:

- **TTL alone** is not invalidation: the entry dies on a timer whether the data changed or not, and
  until then readers get the version it was filled with. It needs no code on the write path.
- **Write-invalidate:** the code that writes the store deletes the entry after its commit, in the same
  request. Facebook's memcache deletes rather than sets "because deletes are idempotent" (Nishtala et al.
  2013, §2).
- **Event-driven invalidation:** the write emits an event (a database notification, a message on a
  channel, an entry in the database's log) and subscribers remove the entry. The writer need not know
  which caches exist, and each instance's in-process layer can subscribe for itself.

It is hard because the store and the cache share no transaction: a reader can put the old row back after
the delete, a process can die before the delete, a subscriber can miss the message, and every layer and
instance holds its own copy. Each case is forced below. Purging HTTP responses is [CDN
caching](cdn-caching.md)'s; versioned keys are [Cache key design](cache-key-design.md)'s; how far behind
a reader may be is [Consistency implications](cache-consistency.md).

## Why it exists (what came before)

HTTP and DNS caches had only expiry: nothing told a browser that a page had changed. Application caches
sit beside a database the application writes, so they can be told. Facebook's paper names the race below:
"A stale set occurs when a web server sets a value in memcache that does not reflect the latest value
that should be cached." Its fix was a lease, "a 64-bit token bound to the specific key the client
originally requested", which a delete invalidates (§3.2.1). Across clusters it moved invalidation out of
the request: a daemon on each database "inspects the SQL statements that its database commits, extracts
any deletes, and broadcasts these deletes" (§4.1), which is event-driven invalidation from the log.
This topic calls the paper's stale set a **late fill**, keeping "stale" for [HTTP caching](http-caching.md).

## Smallest example

**Setup.** The [reference workload](load-testing.md#the-reference-workload)'s data and services with
[Caching patterns](caching-patterns.md)' `PUT /articles/{id}`, on an AMD Ryzen 7 5800X (16 logical CPUs).
Each service instance on host CPUs 0,1,8,9: CPython 3.14.8 with FastAPI 0.168.3, Node 24.24.0 with
Express 5.3.0. PostgreSQL 18.7 (`postgres:18.7`), Redis 8.12.2 (`redis:8.12.2`, persistence off, 256 MB,
`allkeys-lru`) and Varnish 9.1.1 (`varnish:9.1.1`) run in the Docker Desktop VM on CPUs 2,3,10,11; clients
are psycopg 3.3.10, pg 8.23.1, redis-py 8.2.1 and node-redis 6.4.0; in-process layers are cachetools 8.0.5
and lru-cache 11.6.4. Keys come from [`article_key`](cache-key-design.md). No load generator ran: the
only traffic was the probe's, so every figure is unloaded. Before and after each scenario the database
was restored from a snapshot, Redis flushed, services and Varnish restarted, and both checksums
re-verified.

**How staleness is measured.** With [Consistency implications](cache-consistency.md)' probe: one Python
process on CPUs 4–7,12–15, on the host's monotonic clock, writes article 26568 with numbered titles; a
write's staleness runs from its `PUT` response to the last read through the layer under test that still
returned an older title (0 if none). Readers poll every 10 ms (2 ms where stated), the resolution.
Figures are median, p99 by integer nearest rank, and maximum over a run's 20–40 writes.

**TTL alone, then write-invalidate.** Cache-aside with `ARTICLE_TTL=10`; 40 writes 1.0–1.2 s apart
(about 0.9 a second) against a reader polling Redis 100 times a second, so writes were about 0.9% of its
reads. Largest gap between reads: 12 ms in Python, 31 ms in Node. Seconds, median / p99 / max:

```text
                     Python               Node
TTL alone            4.83 / 9.56 / 9.56   4.81 / 9.58 / 9.58
write-invalidate     0 / 0 / 0            0 / 0 / 0           (0 in all 40 writes, at that resolution)
```

The TTL bounds it, and the time a write lands in an entry's life spreads it from 0 to the TTL. Deleting
after the commit, before the response, left nothing old for any reader to see. The write handler runs
`BEGIN`, `UPDATE … RETURNING` (the rendered row and its version), `COMMIT`, and only then this step, the
same in both runtimes (extracts; `# ...` and `// ...` mark the lines left out):

```python
async def invalidate_redis(aid: int, key: str, body: bytes, version: int) -> str:
    try:
        # ... INVALIDATE=versioned and lease, two of the fixes below, return before this
        await cache.delete(key)
        if INVALIDATE == "delete2":
            later(delete_later(key))
        return "DEL"
    except RedisError:
        return "SKIP"
```

```typescript
async function invalidateRedis(key: string, body: string, version: bigint): Promise<string> {
  try {
    // ... INVALIDATE=versioned and lease, two of the fixes below, return before this
    await cache.del(key);
    if (INVALIDATE === "delete2") {
      void sleep(DELETE2_MS).then(() => cache.del(key)).catch(() => {});
    }
    return "DEL";
  } catch {
    return "SKIP";
  }
}
```

`delete_later` sleeps `DELETE2_MS` and deletes again. A Redis error does not fail the write: the entry is
left to its TTL.

**The race, forced.** A reader misses, loads the old row, and is slow to `SET` it; meanwhile the writer
commits and deletes. The reader's `SET` then lands after the delete: a late fill. To force it, the service waits
`FILL_DELAY_MS` = 300 ms between loading the row and its `SET` (an injected delay, only in these trials);
the `PUT` is sent 100 ms after the `GET`. TTL 5 s, 20 trials each, the entry emptied before each; a trial
counts as old if the old title outlived every step of the invalidation (still served 1 s after the
response):

```text
                                       old after 1 s     staleness, median / max (s)
                                       Python   Node     Python        Node
delete after commit                    20/20    20/20    5.19 / 5.20   5.19 / 5.21
  + second delete 500 ms later         0/20     0/20     0.49 / 0.50   0.49 / 0.50
  + second delete, fill delay 800 ms   20/20    20/20    5.69 / 5.70   5.69 / 5.70
versioned values (vset)                0/20     0/20     0 / 0         0 / 0
lease (lset)                           0/20     0/20     0 / 0         0 / 0
```

- **Delete after commit, with a TTL bound.** The race happened every time, and the old title stayed for
  the full TTL counted from the late `SET` (5.2 s), longer than the TTL counted from the write.
- **A delayed second delete** removed it at 500 ms: bounded at 0.5 s. A reader slower than the second
  delete (800 ms) put it back for good, so the delay must exceed the slowest fill.
- **Versioned values.** The entry is a hash `{v, b}` with `v` the row's `updated_at` in microseconds. Every
  fill and the writer's own store go through one Redis Function, `vset`, atomic in Redis: it reads the
  stored `v`, refuses a version not newer, and otherwise sets `v` and `b` and the TTL. The writer stores
  the new body (write-through) rather than deleting.
- **Leases.** A miss takes a token (`SET lease:<key> <token> NX PX 2000`); the fill goes through a
  Function `lset` that sets the entry only if the token is still there; the writer deletes the entry and
  its lease in one `DEL`. This is a few lines in the spirit of the paper's lease, not its protocol (that
  also rate-limits tokens so that other readers wait; Open questions).

The same forcing with the delete inside the transaction (`DEL`, then `COMMIT`; the service held the
transaction open 300 ms before `COMMIT` and the `GET` came 100 ms after the `PUT`): 20 of 20 old in
both runtimes, for 4.79–4.80 s. The reader missed after the delete and, before the commit, could only read
the old row. With the delete after `COMMIT` and the same hold: 0 of 20 in each.

**The gap between commit and invalidation.** With 1,000 ms injected between `COMMIT` and the delete, the
writing instance was killed (`kill -9`) 300 ms into a `PUT`; another instance, B, had just filled Redis
(TTL 30 s). In 10 of 10 trials in each runtime the client got no response, the database held the new
title, and B served the old one from Redis with 29.5 s of its TTL left. The old version stays until the
TTL, and the client cannot know whether its write happened. Without the injected second the gap is one
Redis round trip, so a crash lands in it less often but still can. Closing it means recording the
invalidation in the write's transaction or reading it from the database's log (Phase 6).

**Event-driven, to every instance's in-process layer.** Two instances, each with an in-process layer
(TTL 10 s); writes go to A, and the probe reads through B every 2 ms (largest gap 14 ms in Python, 33 ms
in Node). 30 writes, about 0.9 a second against 500 reads a second through B (writes 0.2% of reads);
seconds through B, median / p99 / max:

```text
                                            Python               Node
no broadcast (TTL alone)                    4.88 / 9.49 / 9.49   4.91 / 9.55 / 9.55
Redis PUBLISH after commit, B drops it      0 / 0 / 0            0 / 0 / 0
PostgreSQL NOTIFY in the transaction        0 / 0 / 0            0 / 0 / 0
```

Without a broadcast B kept its copy for the rest of its TTL, as in [In-process
caching](in-process-caching.md). With either, the first read through B sent after the response was new for all 30
writes; for pub/sub it was sent a median 1.3 ms (Python) and 0.65 ms (Node) later. With `NOTIFY`, a read
sent before the response arrived already returned the new title in 30 of 30 Python writes and 18 of 30
Node ones. PostgreSQL holds a `NOTIFY` "until and unless the transaction is committed", so it cannot announce a write that rolled
back. The same notification deleting the Redis key gave 0 for all 40 writes in both runtimes, polled as
in the first table (largest gap 13 ms in Python, 24 ms in Node).

**A subscriber that was away.** Redis pub/sub is at most once: "If the subscriber is unable to handle the
message (for example, due to an error or a network disconnect) the message is forever lost." Before each
of 20 writes (4 s apart), B's subscriber connection was closed (`CLIENT KILL`, 20 of 20 found and killed)
and B subscribed again 3 s later. Seconds through B:

```text
                                            Python               Node
messages missed, layer kept                 4.26 / 9.60 / 9.60   4.80 / 9.96 / 9.96
layer emptied on (re)subscribe              2.88 / 2.89 / 2.89   2.88 / 2.88 / 2.88
```

Every write sent while B was away was lost, and B served the old title until its TTL ran out (one Python
write found the copy already expired: 0). Emptying the layer when the subscription comes back bounds the
loss by the time away, here 2.9 s, since the write came 0.1 s after the kill.

**Several layers.** Varnish (Part B's purge VCL, tag purge by `xkey`) in front of instance A, whose
in-process layer sits in front of Redis (both TTL 60 s); the origin sends `public, max-age=5`. After the
commit A empties the three layers in one of three orders, with 100 ms injected between layers so that a
read can fall between them. Instance B reads the same Redis, so Redis holds the current version when a
write arrives. All four rows ran in one session: readers every 10 ms (largest gap 18 ms in Python, 42 ms
in Node), 20 writes 7.0–7.2 s apart (0.14% of a reader's reads); seconds:

```text
order after the commit               through Varnish                     straight to A
                                     Python           Node               Python           Node
Varnish, Redis, in-process           4.81/4.82/4.82   4.81/4.82/4.82     0                0
in-process, Redis, Varnish           7.31/12.0/12.0   7.30/11.99/11.99   7.11/12.0/12.0   7.10/12.0/12.0
Redis, in-process, Varnish           0                0                  0                0
Varnish, Redis, in-process, no gap   0/5.01/5.01      0/5.01/5.01        0                0
```

- **Front first,** Varnish refetched from A's in-process layer before it was emptied and kept the old
  response for its `max-age`: every write, 4.8 s.
- **In-process before Redis,** a read of A in the pause refilled the in-process layer from Redis's old
  copy, which A then served until the next write (7.1 s median straight to A, 7.3 s through Varnish, 20
  of 20). The last write was still old when the run ended 12 s later, so the maximum is a lower bound.
- **Each layer before the one in front of it** (Redis, in-process, Varnish): 0 in every write.
- **Without the pause,** front first still left an old response in 1 (Python) and 5 (Node) of 20 writes:
  the window is a round trip, not nothing.

An earlier session without B failed in-process first only on its first write, the one time Redis held a
copy: whether that order fails depends on what the layer behind holds, and one instance can pass it.

**A purge racing a refill.** The origin (no app cache, `max-age=5`) waited 300 ms between loading the
row and answering (injected); a `GET` through Varnish missed, and 100 ms later a `PUT` committed and
purged. 20 trials each:

```text
                                       old after 1 s     staleness, median / max (s)
                                       Python   Node     Python        Node
one purge, after the commit            20/20    20/20    5.50 / 5.51   5.50 / 5.51
  + a second purge 600 ms later        0/20     0/20     0.60 / 0.60   0.60 / 0.60
```

The fetch in flight stored the old response after the purge, and Varnish served it for its `max-age`. It
is the late fill again, one layer out, and the cure is the same: purge again after the slowest fill, or
keep `max-age` short enough to be the bound.

### Find the bug

Every instance keeps an in-process layer and listens for invalidations that writers publish after
their commit (`PUBLISH blog:inval <id>`). The layer, the subscriber's client and its listener:

```python
local: TTLCache[int, tuple[bytes, int]] = TTLCache(maxsize=1000, ttl=10, timer=time.monotonic)
subscriber = Redis.from_url(REDIS_URL, socket_connect_timeout=0.1, socket_timeout=None,
                            retry=Retry(NoBackoff(), 0), health_check_interval=0, protocol=2)


async def listen_redis_ftb() -> None:
    while True:
        try:
            async with subscriber.pubsub() as ps:
                await ps.subscribe(CHANNEL)
                async for message in ps.listen():
                    if message["type"] == "subscribe":
                        local.clear()  # messages published while disconnected are lost
                    elif message["type"] == "message":
                        local.pop(message["data"], None)
        except (RedisError, OSError):
            pass
        await asyncio.sleep(SUB_RECONNECT_MS / 1000)
```

<details><summary>Answer</summary>

`message["data"]` is `bytes`, `b"26568"`: redis-py returns raw bytes unless the client sets
`decode_responses=True`, and this one does not. The layer is keyed by the article ID as an `int`, so
`local.pop(b"26568", None)` finds nothing and returns `None` without a sound. Every message arrived and
nothing was removed. `mypy --strict` passed it, since the message is a `dict[str, Any]`. With the two
instances above (30 writes, B read every 2 ms), B was behind 4.87 / 9.47 / 9.47 s, as with no broadcast
(4.88 / 9.49 / 9.49). Fix: check and parse the ID before using it as a key (`ID` is the route's
`[0-9]{1,19}`; a message that fails it is ignored rather than ending the listener with a `ValueError`):

```python
                    elif message["type"] == "message" and ID.fullmatch(message["data"].decode("latin-1")):
                        local.pop(int(message["data"]), None)
```

With the fix: 0 for all 30 writes. The listener is the code that ran (`BCAST_KEY=raw`), and the fix ran as
this change to it (`BCAST_KEY=fixed`); the two declarations show that run's values (`LOCAL_MAX=1000`,
`LOCAL_TTL=10`) in place of the environment lookups. A cache keyed by anything other than what the
message carries fails the same way: build both from one parsed ID, as [Cache key
design](cache-key-design.md) does for keys.

</details>

## Tradeoffs & when it's wrong

**TTL alone or invalidation on write.** For TTL alone: nothing on the write path to order or lose, and
every layer obeys it, including those no writer can reach (a browser); its bound is exact (9.58 s at most
with a 10 s TTL). Against: every write stays invisible for up to a TTL, and a shorter TTL costs hit ratio
on all data, changed or not. For invalidation on write: the lag of changed data drops below the
probe's resolution (largest gaps 12–31 ms here), so TTLs can be long. Against: each write path must know every key the data is cached under
([Cache key design](cache-key-design.md)), and it adds failures TTL alone does not have: the late fill,
the crash after the commit, the lost message. Keep a TTL under every invalidated entry; it bounds them.

**Delete, or versioned values.** For delete: idempotent, no version needed, and the next reader fills
the current row. Against: a slow reader can fill the old row after it, which only a second delete later
than the slowest fill, or a lease, closes. For versioned values: no assumption about fill timing, 0
of 20 when forced, and the writer stores the new body at once. Against: every fill is a Function call,
Functions are code to deploy into Redis, and the version must order commits. `updated_at = now()`, used
here, does not always: `now()` is the transaction's start, so a transaction that began first but waited
for a later one's row lock commits last with the smaller version, and `vset` refuses it for the rest of
the TTL (not forced here; every run had one writer). A counter column the `UPDATE` increments (`version =
version + 1`) orders commits on the row by construction. To retire many keys at once, a versioned key is cheaper ([Cache
key design](cache-key-design.md)).

**A second delete, or a lease.** For the delayed delete: one line, no Redis code. Against: it guesses the
slowest fill, and an 800 ms fill beat a 500 ms delay every time. For a lease: no guess, 0 of 20. Against:
an extra command on every miss, a Function, and a dead holder stops others filling until its lease ends.

**In the request, or from events.** For the request: the writer answers only after the delete, so its
own next read is current. Against: it reaches only caches the writer knows, and a crash after the commit
skips it. For events: one notification reaches every subscriber, and `NOTIFY` is sent only if the write
commits. Against: Redis pub/sub delivers at most once to whoever is connected, so a returning
subscriber must drop its whole layer, and nothing retries (a dropped `LISTEN` connection was not run). Reliable delivery is [Phase 6 — The transactional
outbox](../06-async-and-distributed/transactional-outbox.md) or [Phase 6 — Change Data
Capture](../06-async-and-distributed/change-data-capture.md).

### What would change the answer

- **Does the data change rarely and get read often?** Then invalidate on write and keep the TTL long; if it
  changes on most reads (a view count), TTL alone, since invalidation would empty entries faster than they
  are read.
- **What does one TTL of the old version cost?** Little: delete after commit, with the TTL bounding the
  races. Much: leases, or versioned values with a version the write increments, because a forced late fill
  lasted a whole TTL.
- **Do several instances keep in-process copies?** Then invalidation must reach each one and survive a
  missed message (clear on resubscribe, a short local TTL); with one instance, or only a shared app cache,
  a delete in the request reaches the only copy.
- **Must a crash after the commit be bounded below the TTL?** If so, publish from the transaction or the
  log (Phase 6); if a TTL of lag after a crash is acceptable, a delete in the request is enough.
- **Are there layers the writer cannot reach (browsers, a CDN without purge)?** Then their lifetime is the
  lag whatever you invalidate: keep it short there. If every layer can be emptied, empty them back to
  front.

## Failure modes & operational cost

- **The late fill needs no fault**, only a slow fill beside a write, so it grows with load and with fill
  latency, and it lasts a whole TTL from the late fill. Nothing reports it. To see it, compare a sample
  of hits with the store (a version kept with each entry makes that cheap) and count mismatches.
- **The crash after the commit** includes a deploy that kills a process mid-request. Each one leaves the
  keys of its in-flight writes old for up to a TTL, and the client cannot tell whether its write landed.
- **The lost message.** Pub/sub keeps no backlog and takes no acknowledgement. Emptying the layer on
  resubscribe turns each reconnect into a burst of misses (many instances reconnecting at once after a
  Redis restart was not run). Compare `PUBSUB NUMSUB` on the channel with
  the number of instances.
- **A delete that matches nothing** (the Find the bug, or a key built differently on the two sides) raises
  no error, and the channel looks healthy. Only a staleness probe or a count of deletes that removed an
  entry shows it.
- **Emptying a layer before the one behind it** lets a read refill it from the copy behind, which it then
  keeps for its own lifetime.
- **Running cost.** A second delete doubles delete traffic; a dead lease holder sends every reader of
  that key to the database until the lease ends; Functions must be loaded into every Redis.

## Open questions / to verify

Checked here: every number above, and every snippet against the code that ran (mypy 2.5.0 and
TypeScript 7.1.2, strict); the Redis pub/sub and Functions pages, PostgreSQL's `NOTIFY` page (current
version, 19; the runs used 18.7) and RFC 9111. Not checked:

- Facebook's lease protocol as deployed: tokens at most once every 10 s per key and readers told to wait
  (§3.2.1), and its "stale values" variant. Only the token check was built here.
- `NOTIFY`'s limits, from its page and not run: a payload under 8000 bytes by default, and a queue (8 GB
  in a standard installation) whose overflow fails transactions at commit.
- Redis's own change signals (keyspace notifications, `CLIENT TRACKING`), and Redis Cluster, where a
  Function's keys must share a slot (`lset`'s two would need a hash tag); not run. Functions are lost
  when a Redis without persistence restarts; `FLUSHALL` kept them here.
- A fetch begun before a purge being stored after it was seen with Varnish 9.1.1 and Part B's VCL only;
  CDNs were not tested, nor their purge delay.
- `LISTEN` across a dropped connection: both services' `listen_pg` reconnect but do not empty the
  in-process layer, so what they miss while away is left to its TTL; not run.
- RFC 9111 §4.4 has a cache invalidate a stored response when an unsafe request (a `PUT`) passes through
  it; here writes went straight to the origin, so Varnish never saw them. Not tested.
- Every figure is unloaded; delivery delay under load was not measured.

## Sources

- Nishtala et al., ["Scaling Memcache at Facebook"](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf), NSDI 2013, §2, §3.2.1 (leases, stale sets), §4.1 (invalidation from committed SQL) (read 2026-12-22)
- Redis, ["Redis Pub/sub"](https://redis.io/docs/latest/develop/pubsub/), section "Delivery semantics" (read 2026-12-22)
- Redis, ["Redis functions"](https://redis.io/docs/latest/develop/programmability/functions-intro/): atomic execution, persistence and ephemeral instances (read 2026-12-22)
- PostgreSQL, ["NOTIFY"](https://www.postgresql.org/docs/current/sql-notify.html): delivery at commit, payload and queue limits (read 2026-12-22)
- [RFC 9111, HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111), §4.2 (freshness, `max-age`), §4.4 (invalidating stored responses) (read 2026-12-22)
