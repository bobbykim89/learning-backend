---
title: "Redis beyond caching: sorted sets, HyperLogLog, streams, Lua scripting, pipelines"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-21
---

## What it is

The same server as [Redis fundamentals](redis-fundamentals.md), holding data that is not a copy of
something else. The difference that matters is what a lost key costs: an evicted cache entry is a miss,
but a lost leaderboard or queue is lost data, unless it can be rebuilt from a store that kept it.

- **Sorted set:** members, each with a numeric score, kept in score order. `ZINCRBY` adds to a score;
  `ZREVRANGE 0 9 WITHSCORES` reads the top ten. A leaderboard, a rate window, a priority queue.
- **HyperLogLog:** a fixed-size sketch that estimates how many distinct items were added, without
  storing them (Flajolet et al., 2007). `PFADD` adds, `PFCOUNT` estimates. The data-types page, in its
  introduction: "The Redis implementation uses up to 12 KB of memory and provides a standard error rate
  of 0.81%."
- **Stream:** an append-only log of entries, each a small map of fields with a time-based ID. `XADD`
  appends. A *consumer group* shares a stream among consumers: `XREADGROUP` hands each entry to one
  consumer of the group, and the entry stays in the group's *pending entries list* until that consumer
  confirms it with `XACK`. `XPENDING` shows the list. Choosing between Redis Streams and a broker is
  [Phase 6 — Broker landscape](../06-async-and-distributed/broker-landscape.md).
- **Lua scripts and Functions:** code that runs inside the server between two commands, so a multi-step
  read-then-write is atomic: no other client's command runs in the middle. `EVAL` sends a script each
  time (or `EVALSHA` its hash); a Function is loaded once with `FUNCTION LOAD` and called by name with
  `FCALL`.
- **Pipeline:** sending many commands before reading any reply, so N commands cost one round trip
  instead of N. Not atomic: other clients' commands may run between them.

## Why it exists (what came before)

Each structure replaces something an application used to build itself, usually in its database. A
leaderboard was a `count` column updated per event and an `ORDER BY ... LIMIT`; distinct counts were
`count(DISTINCT ...)` over a log of every event, or a set kept in memory; a job queue was a table polled
with `SELECT ... FOR UPDATE SKIP LOCKED`; an atomic read-then-write was a transaction with a row lock.
Redis put each in memory behind one command, at the price of keeping the data in a server that, as run
here, kept nothing on disk. HyperLogLog is Flajolet et al.'s algorithm for estimating a distinct count
in fixed memory.

## Smallest example

Setup as in [Redis fundamentals](redis-fundamentals.md): Redis 8.12.2 without persistence, redis-py
8.2.1 and node-redis 6.4.0 over RESP2, PostgreSQL 18.7, all reached from the host through Docker
Desktop's port forwarding, where one round trip to Redis cost about 0.4 ms (a synchronous `GET` of 6 KB
from Python: 375 µs per call over 20,000, median of three runs [373–383]). Command timeouts were set per
use, the same in both runtimes: 30 s for the leaderboard, sketch and PostgreSQL runs (synchronous
redis-py, Python only, for bulk loads, connect timeout 1 s), 0.5 s for the meter, 1 s for the pipelines,
and 2 s for the stream consumer, above its `BLOCK 1000` (with 0.1 s, redis-py raised `TimeoutError`
after 0.1 s on an idle stream); connect timeouts were otherwise 0.1 s. Events are the reference stream's
1,000,000 reads, each given a reader drawn uniformly from 1–500,000 with `random.Random(23)`.

**A most-read leaderboard** (sorted set). `ZINCRBY reads 1 <article>` for all 1,000,000 events, then
`ZREVRANGE reads 0 9 WITHSCORES`: the top ten matched an exact count, `26568` first with 82,444 reads,
and every one of the 80,808 scores was exact. The set took 1,676,296 bytes (`MEMORY USAGE`, about 21
bytes per member). Against a PostgreSQL table `(article_id PRIMARY KEY, reads)`, from the same client,
one operation per round trip, three rounds interleaved, median of the rounds [min–max]:

```text
                                         PostgreSQL 18.7           Redis 8.12.2
increment, 20,000 one at a time          0.835 [0.833–0.876] ms    0.333 [0.331–0.337] ms
  (upsert, autocommit / ZINCRBY)
top 10 of 80,808, no index on reads      3.94 [3.90–3.95] ms
top 10, index on (reads DESC, id)        0.331 [0.329–0.349] ms    0.378 [0.360–0.389] ms
```

Each increment cost PostgreSQL 2.5 times what `ZINCRBY` did, with every upsert committed and flushed
(`synchronous_commit` and `fsync` on; on Docker Desktop, to the VM's disk), where this Redis wrote
nothing to disk. With an index on the count, PostgreSQL read the top ten as fast as Redis, by an
index-only scan; without one it had to read all 80,808 rows. Both held the same counts and the same top
ten.

**Distinct readers** (HyperLogLog). `PFADD readers <reader>` per event, `PFCOUNT` against an exact
Python set:

```text
requests     exact distinct   PFCOUNT    error
1,000        998              1,011      +1.30%
10,000       9,897            9,928      +0.31%
100,000      90,622           91,599     +1.08%
1,000,000    431,934          429,141    −0.65%
```

One sketch per article (`readers:<id>`) for the 1,000 most-read articles, whose true distinct counts ran
from 83 to 76,182: relative error RMS 0.59%, median |error| 0.31%, maximum 2.80%, mean −0.04%. The
sketch for all readers took 14,362 bytes; a Redis set of the same 431,934 reader IDs took 14,464,706, a
thousand times more. PostgreSQL's exact `count(DISTINCT reader)` over a 1,000,000-row log (44 MB) took
199 [199–201] ms; `PFCOUNT` took 0.37 [0.31–0.38] ms.

**A stream with a consumer group.** 10,000 read events appended with `XADD` took 187,493 bytes, 18.7 per
entry, and one consumer group read them in batches of 100:

```text
XADD reads * article 86569 reader 484896
XGROUP CREATE reads counters 0
XREADGROUP GROUP counters c1 COUNT 100 BLOCK 1000 STREAMS reads >
XACK reads counters <entry id>
XPENDING reads counters
```

**An atomic meter** (Functions). A reader may open three distinct articles free; reopening one already
counted is free. Written as three commands from the application, then as one Function:

```python
async def open_article_app(reader: int, article: int) -> bool:
    key = f"opened:{reader}"
    if await r.sismember(key, str(article)):
        return True
    if await r.scard(key) >= LIMIT:
        return False
    await r.sadd(key, str(article))
    return True


async def open_article_fn(reader: int, article: int) -> bool:
    return bool(await r.fcall("meter_open", 1, f"opened:{reader}", str(article), str(LIMIT)))
```

```typescript
async function openArticleApp(reader: number, article: number): Promise<boolean> {
  const key = `opened:${reader}`;
  if (await r.sIsMember(key, String(article))) return true;
  if ((await r.sCard(key)) >= LIMIT) return false;
  await r.sAdd(key, String(article));
  return true;
}

async function openArticleFn(reader: number, article: number): Promise<boolean> {
  return (await r.fCall("meter_open", { keys: [`opened:${reader}`], arguments: [String(article), String(LIMIT)] })) === 1;
}
```

```text
#!lua name=meter
redis.register_function('meter_open', function(keys, args)
  if redis.call('SISMEMBER', keys[1], args[1]) == 1 then return 1 end
  if redis.call('SCARD', keys[1]) >= tonumber(args[2]) then return 0 end
  redis.call('SADD', keys[1], args[1])
  return 1
end)
```

1,000 readers had opened two articles each; each then opened four new ones at once (`asyncio.gather`
over a pool of 10 connections; `Promise.all` on node-redis's one connection). Two trials each:

```text
                              allowed (correct: 1,000 of 4,000)   readers over the limit
Python, three commands        3,986 / 3,993                       999 / 1,000
Python, FCALL meter_open      1,000 / 1,000                       0 / 0
Node, three commands          4,000 / 4,000                       1,000 / 1,000
Node, FCALL meter_open        1,000 / 1,000                       0 / 0
```

Each of the three commands was atomic; the sequence was not. In Node every one of the four checks saw
two articles, consistent with all four being sent before any reply came back. The Function ran the check
and the write with no other command between them.

**Pipelines.** 100 `GET`s of the 100 most-read articles' JSON (618 KB in all), four ways, three rounds
of 50 batches, interleaved; ms per batch, median [min–max of the round medians]:

```text
                         Python                 Node
one await per GET        42.77 [42.37–43.07]    36.69 [35.95–38.35]
gather / Promise.all     13.59 [13.53–13.63]     4.30 [4.17–4.35]
pipeline                  4.79 [4.79–5.05]       4.35 [4.28–4.35]
MGET                      4.41 [4.27–4.44]       4.05 [4.05–4.09]
```

```python
async with r.pipeline(transaction=False) as p:
    for k in keys:
        p.get(k)
    values = await p.execute()
```

```typescript
const m = r.multi();
for (const k of keys) m.get(k);
const values = await m.execAsPipeline();
```

One await per `GET` paid 100 round trips; a pipeline or `MGET` paid one, plus moving 618 KB, in about a
ninth of the time. `asyncio.gather` over 10 connections came between. Its pool had to be a
`BlockingConnectionPool`: the plain pool, capped at 10, raised `MaxConnectionsError` at the 11th
concurrent command instead of waiting. node-redis's `Promise.all` on its one connection matched the
pipeline, consistent with the client writing every command before reading the replies.

### Find the bug

A worker that counts reads from the stream above. `handle` is idempotent: it records each entry by its
ID, so handling one twice does no harm. The client's command timeout is 2 s, above `BLOCK 1000`.

```python
Handler = Callable[[bytes, dict[bytes, bytes]], Awaitable[None]]
Batches = list[tuple[bytes, list[tuple[bytes, dict[bytes, bytes]]]]]  # RESP2 reply of XREADGROUP


async def consume(r: Redis, stream: str, group: str, name: str, handle: Handler) -> None:
    while True:
        batches = cast(Batches, await r.xreadgroup(group, name, {stream: ">"}, count=100, block=1000))
        for _stream, entries in batches:
            for entry_id, fields in entries:
                await handle(entry_id, fields)
                await r.xack(stream, group, entry_id)
```

<details><summary>Answer</summary>

`>` asks only for entries never delivered to anyone in the group. An entry delivered to a consumer that
dies before its `XACK` stays in the pending entries list under that consumer's name, and no `>` read
returns it again. The worker was made to crash while handling its 2,551st entry, halfway through a
batch, and was then restarted with the same name. Of 10,000 entries, 9,950 were handled; 50 stayed
pending on `c1` with a delivery count of 1 for as long as the run lasted. `XINFO GROUPS` meanwhile
reported a lag of 0 and 10,000 entries read: the group looked caught up. Fix: on start, read the
consumer's own pending entries by asking for ID `0` until none are left, then switch to `>`:

```python
async def consume_fixed(r: Redis, stream: str, group: str, name: str, handle: Handler) -> None:
    start = "0"  # first this consumer's own pending entries, then new ones
    while True:
        batches = cast(Batches, await r.xreadgroup(group, name, {stream: start}, count=100,
                                                  block=1000))
        entries = batches[0][1] if batches else []
        if start == "0" and not entries:
            start = ">"
            continue
        for entry_id, fields in entries:
            await handle(entry_id, fields)
            await r.xack(stream, group, entry_id)
```

Restarted with it, the worker handled all 10,000 and left 0 pending; the node-redis twin gave the same
(9,950 and 50 pending with `>` alone). A worker that comes back under a new name has no history of its
own: the handled count stayed at 9,950, with 50 still pending on `c1`. For that case another consumer
must claim idle entries: `XAUTOCLAIM reads counters c2 1000 0-0` moved the 50 to `c2` after 1 s and all
10,000 were handled. In 8.12.2 `XREADGROUP ... CLAIM <min-idle-ms>` also returned another consumer's
idle pending entries: in a separate 5-entry run, `c2` with `CLAIM 1000` received all five that `c1` had
left unacknowledged for 1.1 s, and they moved to `c2`'s pending list. The idempotent `handle` is what
makes redelivery safe.

</details>

## Tradeoffs & when it's wrong

**Redis as the store for a structure, or PostgreSQL.** For Redis: each operation is one command on a
structure that keeps itself in order, so the top ten cost the same at 80,808 members as at ten; a
HyperLogLog answers a distinct count in 14 KB where the exact answer needs every event kept; a Function
makes a check-and-write atomic without a transaction or a row lock; a stream with a consumer group is a
work queue with acknowledgement built in. For PostgreSQL: it is durable by default, where this Redis
kept nothing across a restart; it is transactional with the rest of the data, so a read count can change
in the same transaction as the article; it answers questions nobody planned (reads by author, by day,
which readers), where a sketch or a sorted set answers only the one it was built for; and it is already
run, backed up and replicated. Measured, the gap was narrower than that list suggests: 2.5 times per
write, none for an indexed top ten; only the distinct count differed by orders of magnitude.

**What each loses with the server.** A leaderboard can be rebuilt if the events are kept elsewhere (here
a `GROUP BY` over a 1,000,000-row log rebuilt it exactly in 126 ms); if not, it is gone. A HyperLogLog
cannot be rebuilt without the raw events it was made to avoid keeping. A stream that is the only copy of
unprocessed work loses that work. The meter fails open: readers get free articles again. A pipeline
holds no state.

**Pipeline, Function or transaction.** A pipeline saves round trips and nothing else; other clients'
commands still run between its commands. A Function makes a sequence atomic but runs on the server's
single command loop, so a slow one stalls every client ([Redis fundamentals](redis-fundamentals.md)).
When the steps must also agree with data in PostgreSQL, the transaction belongs in PostgreSQL.

### What would change the answer

- **Can the data be rebuilt from a store of record?** If so (counts from an event log), Redis can hold
  it without persistence and a restart costs a rebuild. If Redis would hold the only copy (a queue of
  unprocessed work, a meter), keep it in PostgreSQL, or run Redis with persistence and replication.
- **Is an estimate within about 1% good enough?** For a distinct-visitor count, yes: a HyperLogLog at 14
  KB. For billing, an audit, or "which readers", no: keep the events and count them exactly.
- **Must the change commit together with other data?** If a read count, a payment and an article row
  must agree, use a PostgreSQL transaction. If the steps touch only Redis keys, a Function is enough.
- **How often is the ranking written?** Rarely, and read often: an indexed PostgreSQL table read the top
  ten as fast as Redis here, so keep it there. Per event at a high rate: Redis, where `ZINCRBY` cost
  0.333 ms against PostgreSQL's 0.835 ms durable upsert.
- **How many commands does one request send?** One or two: pipelining saves little. Tens or hundreds of
  independent reads: pipeline them, or `MGET`, which removed 90% of the time here (42.8 to 4.4 ms per
  100 in Python).
- **Do you already run a broker?** If so, a work queue belongs there; if Redis is already in place and
  the queue is small, Streams may do. The choice is [Phase 6 — Broker
  landscape](../06-async-and-distributed/broker-landscape.md).

## Failure modes & operational cost

- **Lost on restart.** With persistence off, `docker restart` took `DBSIZE` from 3 to 0: the sorted set,
  the HyperLogLog, the stream and the loaded Function library were all gone, and `FCALL meter_open`
  answered `ERR Function not found` until the library was loaded again.
- **Pending entries nobody owns:** the Find the bug above. Watch `XPENDING` counts and idle times, not
  only the group's lag, which read 0 while 50 entries were never handled.
- **A stream grows until trimmed.** 18.7 bytes per small entry here; `XADD ... MAXLEN` or `XTRIM` must
  cap it, or memory grows with every event.
- **A sketch is an estimate.** One article's distinct count was 2.80% off; sums of per-article sketches
  are not a site-wide distinct count.
- **Atomic means exclusive.** A Function holds the command loop while it runs, like the 280 ms script in
  [Redis fundamentals](redis-fundamentals.md); keep Functions short and bounded.
- **Operational cost:** the memory for every structure, persistence and replication if the data matters,
  Function libraries to load on every server, and monitoring of pending entries and stream length.

## Open questions / to verify

Checked in this session: every snippet and number above (mypy 2.5.0 and TypeScript 7.1.2, strict, for
the code shown); the HyperLogLog wording, in the data-types page. Not checked:

- Persistence: how much an append-only file with `appendfsync everysec` loses on a crash, and the cost
  of RDB snapshots. Every run here had persistence off.
- Whether Functions survive a restart with persistence on (their documentation says they are stored with
  the data; not read here), and replication of Functions to replicas.
- Streams at scale: `XADD ... MAXLEN ~` trimming precision, memory for large entries, and consumer
  groups across a Redis Cluster.
- Very large pipelines: how much memory replies take on the client and server. Batches here were 100
  commands.
- The sorted-set encoding: `OBJECT ENCODING` reported `btree` for 80,808 members on 8.12.2; the memory
  and speed of that encoding against earlier versions were not compared.
- Flajolet et al. (2007) was not read; the standard error is quoted from Redis's documentation.

## Sources

- Flajolet, Fusy, Gandouet and Meunier, ["HyperLogLog: the analysis of a near-optimal cardinality estimation algorithm"](https://algo.inria.fr/flajolet/Publications/FlFuGaMe07.pdf), AofA 2007 (not read here)
- [Redis documentation: HyperLogLog](https://redis.io/docs/latest/develop/data-types/probabilistic/hyperloglogs/) (read 2026-12-21)
- [Redis documentation: Streams](https://redis.io/docs/latest/develop/data-types/streams/) (not read here; behaviour observed with 8.12.2)
- [Redis documentation: Functions](https://redis.io/docs/latest/develop/programmability/functions-intro/) and [Lua scripting](https://redis.io/docs/latest/develop/programmability/eval-intro/) (not read here)
- [Redis documentation: Pipelining](https://redis.io/docs/latest/develop/using-commands/pipelining/) (not read here)
