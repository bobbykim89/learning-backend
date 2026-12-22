---
title: "Consistency implications: stale reads, read-your-own-writes, acceptable staleness budgets"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-22
---

## What it is

A cache in front of a store answers, for a while, with a version the store has replaced. This topic is
how long, for whom, and how much of it to accept. Three terms, used with these meanings throughout
Phase 4:

- **Staleness:** how far a served version is behind the latest commit, as time: from the moment a write
  is known to have committed to the last read that still returned the version before it. "Stale reads",
  in this topic only, means reads served inside that lag.
- **Staleness budget:** the longest lag one kind of data may show, set per kind (a title, a view count,
  a price) by what serving the old version costs, and checked against a measured distribution.
- **Read-your-own-writes:** a client that wrote a value, and then reads it, sees its write or a later
  one, whatever other readers see.

This is not [HTTP caching](http-caching.md)'s "stale", a response past its freshness lifetime. The two
are independent: a fresh response can be behind (a `max-age=60` copy taken one second before an edit is
fresh, and old), and a stale one can be current (a copy past its lifetime of an article nobody has
edited). Freshness is about the clock; staleness is about the data.

Monotonic reads, where a client's successive reads never go back to an older version, is observed below.
The models themselves are [Phase 6 — Consistency models](../06-async-and-distributed/consistency-models.md);
the same questions for replica lag are [Phase 10 — Read replicas](../10-scaling/read-replicas.md); how
entries are removed is [Invalidation strategies](cache-invalidation.md).

## Why it exists (what came before)

A single database answers every read with the latest commit, so its users never had to ask how old an
answer was. Replication made reads cheap by sending them to copies, and the copies lag; Terry et al.
(1994) proposed guarantees per session rather than per system, among them Read Your Writes, "read
operations reflect previous writes", and Monotonic Reads, "successive reads reflect a non-decreasing set
of writes". Their sessions carried the identifiers of the writes they had made or seen and checked each
server against them before reading: the version token below is the same idea. A cache is a copy with the
same lag and none of the database's machinery, so the application has to decide which of these
guarantees it needs and build them.

## Smallest example

**Setup.** The [reference workload](load-testing.md#the-reference-workload)'s data and services with
[Caching patterns](caching-patterns.md)' `PUT /articles/{id}`, on an AMD Ryzen 7 5800X (16 logical CPUs).
Each service instance on host CPUs 0,1,8,9: CPython 3.14.8 with FastAPI 0.168.3, Node 24.24.0 with
Express 5.3.0. PostgreSQL 18.7 (`postgres:18.7`) and Redis 8.12.2 (`redis:8.12.2`, persistence off, 256
MB, `allkeys-lru`) run in the Docker Desktop VM on CPUs 2,3,10,11; clients are psycopg 3.3.10, pg 8.23.1,
redis-py 8.2.1 and node-redis 6.4.0; in-process layers are cachetools 8.0.5 and lru-cache 11.6.4. No load
generator ran: every figure is unloaded. Before and after each scenario the database was restored from a
snapshot, Redis flushed, services restarted (emptying in-process layers) and both checksums re-verified.

**Measuring staleness.** Staleness is measured, never derived from a TTL. One probe (a Python process on
CPUs 4–7,12–15) does it all on the host's monotonic clock. It writes article 26568 with numbered titles
(`p<run>-1`, `p<run>-2`, …), so every response says which write it reflects:

- the clock for write *i* starts when its `PUT` response arrives, an upper bound on the commit;
- readers poll through the layer under test every 10 ms, the resolution of every figure;
- the staleness of write *i* is the time from that response to the send time of the last read that
  returned a title older than *i*; 0 if no read sent after the response did;
- a run gives one value per write, reported over all of them (20–40 writes) as median, p99 by integer
  nearest rank (with 40 writes, the maximum) and maximum.

**Staleness per pattern.** One instance A ran each of [Caching patterns](caching-patterns.md)' five,
`ARTICLE_TTL=10`, refresh-ahead reloading in the last 20%; a second instance B, with no cache, showed the
database. 40 writes 1.0–1.2 s apart (about 0.9 a second), against two readers at 100 reads/s each (writes
about 0.9% of one reader's reads).
Seconds, median / p99 / max:

```text
                    through Redis (A)                      the database (B)
                    Python              Node               Python             Node
cache-aside         4.83 / 9.56 / 9.56  4.81 / 9.58 / 9.58  0                  0
read-through        4.70 / 9.99 / 9.99  4.81 / 9.58 / 9.58  0                  0
refresh-ahead       3.69 / 7.99 / 7.99  3.68 / 7.85 / 7.85  0                  0
write-through       0                   0                   0                  0
write-behind        0                   0                   0 / 0.93 / 0.93    0 / 0.95 / 0.95
```

A plain write leaves readers of the cache behind by up to one TTL, by half of it at the median, since a
write lands anywhere in an entry's life. Refresh-ahead cut the maximum to the 8 s at which a polled entry
reloads. Write-through and write-behind showed nothing old through the cache, but write-behind's database
was up to 0.95 s behind (27 and 24 of 40 writes at 0: the worker applies at once when it is waiting on
the stream, up to its 1 s sleep otherwise), so a report or a service that reads the database directly
sees the lag. The largest gap between one reader's requests was 14 ms in Python and 31 ms in Node, where
some responses took that long; cause not established. 0 here means below the resolution, and
[Invalidation strategies](cache-invalidation.md) shows forced races in which a write-invalidated cache
stays behind for a whole TTL.

**Read-your-own-writes, across instances.** Two instances, each with an in-process layer (TTL 10 s, no
invalidation reaching the other). The writer sends each `PUT` to A and then reads once; reader r0 polls B
and reader alt0 alternates A and B, every 10 ms. 30 writes, about 0.9 a second (0.9% of a reader's reads):

```text
the writer's next read            own read old    r0 through B, s (median / p99 / max)    alt0 went back
                                  Python  Node    Python              Node                Python  Node
through B, no fix                 30/30   30/30   4.87 / 9.49 / 9.49  4.92 / 9.56 / 9.56  30/30   30/30
through B, X-Read-Through: 1      0/30    0/30    0 / 0 / 0           0 / 0 / 0           0/30    0/30
through B, X-Min-Version token    0/30    0/30    below 10 ms (*)     below 10 ms (*)     0/30    0/30
routed to A, its own instance     0/30    0/30    4.82 / 9.39 / 9.39  4.90 / 9.52 / 9.52  30/30   30/30
```

The writer read its own old title through B after every write: its `PUT` had gone to A, and B's copy
lived out its TTL. All three fixes gave 0 of 30. Two of them also changed what everyone else saw: the
writer's reread through B refilled B's copy, so r0 was current within the 10 ms resolution. (*) With the
token, 6 of 30 writes (Python) and 3 of 30 (Node) had one old read through B sent just after the response,
before the writer's reread had refilled it; the rest had none. Routing the writer helped
only the writer; r0 stayed as far behind as with no fix. The largest gap between one reader's requests
was 13 ms in Python and 33 ms in Node.

The two fixes that act on B, as they ran. Both services answer `PUT` with `X-Version`, the row's
`updated_at` in microseconds, which the token writer sends back as `X-Min-Version`; `current_enough`
compares it with the version stored beside each copy, and a miss loads the body and its version:

```python
    if request.headers.get("x-read-through") == "1":  # the writer, just after its write
        local.pop(aid, None)
    cached = local.get(aid)
    if cached is not None and current_enough(cached, request.headers.get("x-min-version")):
        stats["hits"] += 1
        return found(cached[0], "HIT", aid)
    loaded = await load_v(aid)
```

```typescript
  if (req.get("x-read-through") === "1") local.delete(k); // the writer, just after its write
  const cached = local.get(k);
  if (cached !== undefined && currentEnough(cached, req.get("x-min-version"))) {
    stats.hits++;
    return found(res, cached[0], "HIT", id);
  }
  const loaded = await loadV(id);
```

**Monotonic reads.** alt0 alternated A and B. With A current and B not, it read the new title from A
and then the old one from B after 30 of 30 writes; across one run, 1,703 of its 4,790 reads (Python) and
1,713 of 4,782 (Node) returned a version older than one it had already seen. r0, which read only B, never
went back, though it was just as far behind. The model is [Phase 6 — Consistency
models](../06-async-and-distributed/consistency-models.md)' monotonic reads; here it fails because two
copies drift apart, as in [In-process caching](in-process-caching.md).

**A staleness budget.** Set one per kind of data from what an old version costs, then hold a measured
distribution against it: its maximum, and the forced failures, not its median. Seconds, from the runs
above and from [Invalidation strategies](cache-invalidation.md)' forced race (TTL 5 s there):

```text
kind            an old version costs           budget   measured                                verdict
title           last minute's headline         60       cache-aside, TTL 10: max 9.58           within
view count      nothing, it is approximate     300      any pattern above                       within
price, shown    a quote checkout must correct  1        cache-aside, TTL 10: max 9.58           over
                                                        write-invalidate: max 0; forced, 5.21   over
                                                        versioned values: forced, 0             within
price, charged  the wrong amount               0        -                                       read the store
```

Write-invalidate looks within a 1 s budget until its race is forced (maximum 5.20 s in Python, 5.21 s in
Node). Versioned values were run only in the forced race, and hold only while versions order commits
(see the Find the bug's answer). The charged price is not a caching
decision: the step that commits money reads the store, or checks a version, whatever the page showed.

### Find the bug

Another version of the token fix. `PUT` answers with the article's new `updated_at`, the string every
response body carries, and the client sends it back as `X-Min-Version` on its next read; each instance
serves its in-process copy only if that copy is at least that version. The layer is lru-cache 11.6.4
(`max: 1000`, `ttl: 10_000`), holding each body as its JSON string:

```typescript
interface Article {
  updated_at: string; // to_char(updated_at AT TIME ZONE 'UTC', 'YYYY-MM-DD"T"HH24:MI:SS"Z"')
}

// PUT /articles/:id, after the commit: the client keeps the new version and sends it back when it reads.
export function answerWrite(res: express.Response, row: Row): void {
  res.status(204).set("X-Version", row.updated_at).end();
}

// GET /articles/:id on every instance, in front of its in-process layer.
function currentEnough(cached: string, minVersion: string | undefined): boolean {
  if (minVersion === undefined) return true;
  return (JSON.parse(cached) as Article).updated_at >= minVersion;
}

export async function getArticle(id: bigint, req: express.Request, res: express.Response): Promise<void> {
  const k = id.toString();
  const cached = local.get(k);
  if (cached !== undefined && currentEnough(cached, req.get("x-min-version"))) {
    res.set("X-Cache", "HIT").type("json").end(cached);
    return;
  }
  const loaded = await loadRow(id); // [body, row] from the database, or null
  if (loaded === null) {
    res.status(404).json({ error: "not_found" });
    return;
  }
  local.set(k, loaded[0]);
  res.set("X-Cache", "MISS").type("json").end(loaded[0]);
}
```

<details><summary>Answer</summary>

The version has one-second resolution, so two writes in the same second carry the same token. A
client that writes, reads, and writes again within that second gets the first write back: its new token
equals the copy's `updated_at`, `>=` holds, and the old copy is served as current. The string comparison
itself is sound for this fixed format; the resolution is the fault. Forced with writes in pairs 50 ms
apart, the writer reading through B with its token after each, 20 pairs: the second read returned the
first write's title in 18 of 20 pairs in Node and 20 of 20 in Python's service, which has the same check;
the two Node pairs that escaped straddled a second boundary. Fix: give every write a version that changes,
keep it with the copy, and compare numbers:

```typescript
interface Row {
  id: string;
  version: string; // (extract(epoch FROM updated_at) * 1000000)::bigint, int8 as a string
}
const MIN_VERSION = /^[0-9]{1,18}$/;

const local = new LRUCache<string, [string, bigint]>({ max: 1000, ttl: 10_000, updateAgeOnGet: false, allowStale: false }); // body, version

export function answerWrite(res: express.Response, row: Row): void {
  res.status(204).set("X-Version", row.version).end(); // (extract(epoch FROM updated_at) * 1000000)::bigint
}

function currentEnough(cached: [string, bigint], minVersion: string | undefined): boolean {
  if (minVersion === undefined) return true;
  return MIN_VERSION.test(minVersion) && cached[1] >= BigInt(minVersion);
}

// ... in getArticle, a hit sends the body and a miss stores it with its version:
    res.set("X-Cache", "HIT").type("json").end(cached[0]);
  local.set(k, [loaded[0], BigInt(loaded[1].version)]);
```

These replace `Article`, `Row`, `local`, `answerWrite`, `currentEnough` and the two lines of `getArticle`
above; the result type-checks. Same forcing: 0 of 20 in each runtime, with 17 (Python) and 18 (Node) of
the 20 pairs inside one second. Microseconds are still not safe. `updated_at = now()` is the
transaction's start time, so a transaction that began first but waited for the row lock of a later one
commits last with the smaller version, and the token then passes the earlier commit's copy as current
(not run: every run here had one writer). A counter column the `UPDATE` increments (`version = version +
1`) orders commits on the row by construction. Both snippets are rewritten from the service that ran
(`server.ts`), which keeps both checks behind a switch (`TOKEN=seconds` or `us`) and stores
`[body, version]` with every copy in either mode.

</details>

## Tradeoffs & when it's wrong

**A TTL as the budget, or invalidation.** For the TTL: if the budget is at least the TTL, the TTL meets it
by construction, with no code and nothing to fail (9.99 s at most with a 10 s TTL in any pattern here). Against: the
whole lag is paid on every write, and a tighter budget means a shorter TTL for all data and a lower hit
ratio. For invalidation: the typical lag drops below the probe's resolution. Against: its tail is set by
failures, not by the TTL alone; forced races and a lost message kept the old version for a whole TTL in
[Invalidation strategies](cache-invalidation.md), so a budget below the TTL holds only if those are
closed too.

**Read-your-own-writes for the writer, or for everyone.** Making every instance current (a broadcast,
a shared app cache only) gives everyone the writer's view, at the cost of a channel and its failure
modes. The per-writer fixes are cheaper:

- *Read through after a write.* Simple, no versions. Against: the client must know it wrote recently (a
  cookie or a window), and each such read costs a database read; here it also refreshed B for others.
- *A version token.* Rereads only when the copy is behind, and works for any instance and any layer that
  stores the version. Against: every entry needs a version precise enough to order writes (the Find the
  bug), and the client must carry it.
- *Routing the writer.* No cache code at all. Against: sticky routing unbalances load, breaks when the
  instance goes away, and leaves every other reader as far behind as before (4.82 s median through B).

**Monotonic reads: sticky, or carried.** Pinning a reader to one instance gives it monotonic reads for
free (r0, which read only B, never went back) and costs balance; carrying the highest version seen (the token again) works across instances but
needs a version on every response. A shared app cache with no in-process layer avoids the problem, at a
network round trip per read ([In-process caching](in-process-caching.md)).

### What would change the answer

- **Must a user see their own edit on the next page?** If so, a token or routing for the writer (0 of
  30 here); if a TTL of their old version is acceptable, nothing beyond the cache.
- **Do a reader's requests move between instances with in-process copies?** If so, expect new-then-old
  sequences (30 of 30 writes here) unless reads are pinned or carry a version; if one instance or only a
  shared app cache serves them, reads cannot go back.
- **What does serving the old version cost?** A cosmetic field tolerates its TTL; money or permissions
  cannot, so the decision reads the store or checks a version, whatever the display shows.
- **Is the budget shorter than the TTL?** If not, the TTL alone meets it; if so, invalidation plus its
  failure cases (versioned values, a TTL under each entry) must be measured against the budget.
- **Does the version you compare order commits?** If two writes can share it (second resolution here),
  or a transaction's start time can be older than a commit before it (`now()` under a lock wait), the
  token passes an old copy; a counter column the write increments does not.

## Failure modes & operational cost

- **Budgets checked against typical runs.** An unforced run of write-invalidate showed 0; the forced
  race showed a whole TTL. A budget must be checked against both.
- **A writer that cannot see its own edit** through another instance: 30 of 30 here, and users repeat
  the edit or report it lost.
- **Time going backwards for a reader** across instances: 30 of 30 writes, 1,703 old reads after a new
  one in one Python run.
- **Hidden lag behind the cache:** write-behind kept the cache current while the database lagged up to
  0.95 s, so a report or a second service reading the database saw older data than the users.
- **A token with too little resolution** passes old copies silently (the Find the bug).
- **Cost:** a version per entry and on every write response; a header or cookie on the client; for
  routing, a balancer that can pin. Measuring staleness needs a probe of its own, as here: no cache
  counter reports it.

## Open questions / to verify

Checked here: every snippet and number above (mypy 2.5.0 and TypeScript 7.1.2, strict). Not checked:

- Every figure is unloaded and from one article. Under load, fills and deletes queue behind other work,
  and the distributions will widen; not measured.
- Terry et al.'s other two guarantees (writes follow reads, monotonic writes) and causal consistency
  across services; [Phase 6 — Consistency models](../06-async-and-distributed/consistency-models.md).
- A version token through HTTP layers: an `ETag` compared against the token, or `Cache-Control:
  no-cache` for the writer's next request ([HTTP caching](http-caching.md)); not run.
- A lock wait inverting `now()`-based versions (described in the Find the bug's answer) was not forced;
  every run had one writer.
- Clock-based versions across database primaries or regions, where `now()` on two machines does not
  order commits; replica lag is [Phase 10 — Read replicas](../10-scaling/read-replicas.md).
- Budgets in a service-level objective (the share of reads within budget, alerting on it) belong to
  [Phase 7 — SLIs, SLOs, error budgets](../07-reliability-and-operations/slos-and-error-budgets.md); not built here.

## Sources

- Terry, Demers, Petersen, Spreitzer, Theimer and Welch, ["Session Guarantees for Weakly Consistent Replicated Data"](https://www.cs.cornell.edu/courses/cs734/2000FA/cached%20papers/SessionGuaranteesPDIS_1.html), Xerox PARC, 1994: the introduction and the definitions of the Read Your Writes and Monotonic Reads guarantees (read 2026-12-22)
- Nishtala et al., ["Scaling Memcache at Facebook"](https://www.usenix.org/system/files/conference/nsdi13/nsdi13-final170_update.pdf), NSDI 2013, §4.1: a web server sending invalidations to its own cluster "to provide read-after-write semantics for a single user request" (read 2026-12-22)
- [RFC 9111, HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111), §4.2 (fresh and stale responses), against which this topic's "staleness" is defined (read 2026-12-22)
