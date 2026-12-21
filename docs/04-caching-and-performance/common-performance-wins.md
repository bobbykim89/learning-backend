---
title: "Common wins: connection reuse, batching, N+1 elimination, payload size, compression"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-20
---

## What it is

The short list of changes worth measuring first, once a [profile](profiling.md) or a [load
test](load-testing.md) has said where the time goes: each is a few lines, removes a cost that is easy
to add by accident, and helps only when that cost is the bottleneck. This topic owns the list and the
measurement. Keep-alive is [Phase 0 — TCP fundamentals](../00-mental-models/tcp-fundamentals.md), pool
sizing [Phase 2 — Connection pooling](../02-data/performance/connection-pooling.md), ORM fixes [Phase 2
— The N+1 problem](../02-data/orms-and-access-layers/n-plus-one.md), formats [Phase 0 — Serialization
formats](../00-mental-models/serialization-formats.md), paging [Phase 5 — Pagination](../05-api-design/pagination.md).

| Win | What it removes | How a load test shows it | How a profile shows it |
|---|---|---|---|
| Connection reuse | A handshake per call: TCP, TLS, PostgreSQL's process start and authentication | Latency floor raised by one connect; new connections per request near 1 at the server; sockets in `TIME_WAIT` | Time in connect and client construction (for `httpx`, TLS context set-up) |
| Batching (N+1 elimination) | N − 1 round trips per request | Each extra query adding about one round trip of latency, several times the CPU it adds | Many short driver calls per request: a deterministic profiler's call counts |
| Payload size | Bytes, and the work to produce them, that the client throws away | Bytes received per request well above what the client displays | Rendering and encoding time proportional to items or fields sent |
| Compression | Transfer time on a slow link | Bytes per second near the link's capacity | Compression frames (`zlib`, Brotli) on every response |

## Why it exists (what came before)

Each item is an old fix to a cost that frameworks put back. RFC 9112: "HTTP/1.1 defaults to the use of
"persistent connections"", and database drivers grew pools for the same reason; ORMs and GraphQL
resolvers reintroduced one query per object. RFC 9110 lets a client list the content codings it
accepts, with weights in which "a value of 0 means "not acceptable"". What changes is the price of
each: on loopback compression only costs CPU, and a database on the same host makes N+1 cheap until it
moves. Hence the order: measure, then apply the fix that matches what was measured.

## Smallest example

Setup: the [reference workload](load-testing.md#the-reference-workload), AMD Ryzen 7 5800X (16 logical
CPUs). Each service (CPython 3.14.8, Node 24.24.0) gained the routes below, on CPUs 0,1,8,9; k6 v2.4.0,
open model, on 4–7,12–15; PostgreSQL 18.7 on VM vCPUs 2,3,10,11 of Docker Desktop (whose VM floats over
all CPUs), through its port forwarding; the upstream, a Node HTTP server, on host CPUs 2,3,10,11. Rates
are fractions of saturation throughput (Python 440 req/s, Node 3,000 req/s); 10 s warm-up discarded,
30 s measured, three runs per point interleaved with the other points' in one session per runtime,
median [min–max]. No run dropped an iteration; k6 used at most 0.13 cores (Python) and 0.47 (Node). CPU
is the service's CPU time per request; both services gave byte-identical answers to 4,743 requests.

**Connection reuse.** The reference handler, plus one call to a small upstream that answers each
article's view count (`404` for IDs divisible by 10, mapped to `null`). The shared client is created
once per process; the per-request one is built and closed around each call. Pool limit, idle expiry and
timeout are set explicitly, because the libraries' defaults differ (`httpx`: 100 connections, 5 s idle,
5 s per phase; undici: no limit, 4 s idle):

```python
LIMITS = httpx.Limits(max_connections=20, max_keepalive_connections=20, keepalive_expiry=4.0)
TIMEOUT = httpx.Timeout(1.0)  # httpx's default is 5 s per phase
COUNT = re.compile(r"[0-9]{1,15}")
shared = httpx.AsyncClient(base_url=UPSTREAM, limits=LIMITS, timeout=TIMEOUT)


async def views(client: httpx.AsyncClient, article_id: int) -> int | None:
    """The article's view count from the upstream; None if it has none. Raises on any failure."""
    async with asyncio.timeout(1.0):
        res = await client.get(f"/views/{article_id}")
    if res.status_code == 404:
        return None
    res.raise_for_status()
    if not COUNT.fullmatch(res.text):
        raise ValueError("bad upstream payload")
    return int(res.text)


async def views_fresh(article_id: int) -> int | None:
    async with httpx.AsyncClient(base_url=UPSTREAM, limits=LIMITS, timeout=TIMEOUT) as client:
        return await views(client, article_id)
```

```typescript
const AGENT = { connections: 20, keepAliveTimeout: 4000 } as const; // undici: no connection limit by default
const COUNT = /^[0-9]{1,15}$/;
const shared = new Agent(AGENT);

/** The article's view count from the upstream; null if it has none. Throws on any failure. */
async function views(dispatcher: Dispatcher, articleId: string): Promise<number | null> {
  const res = await fetch(`${UPSTREAM}/views/${articleId}`, {
    dispatcher, redirect: "manual", signal: AbortSignal.timeout(1000),
  });
  const text = await res.text();
  if (res.status === 404) return null;
  if (!res.ok) throw new Error(`upstream answered ${res.status}`);
  if (!COUNT.test(text)) throw new Error("bad upstream payload");
  return Number(text);
}

async function viewsFresh(articleId: string): Promise<number | null> {
  const agent = new Agent(AGENT);
  try {
    return await views(agent, articleId);
  } finally {
    await agent.close();
  }
}
```

The database version: a new `psycopg.AsyncConnection` or `pg.Client` per request, closed in `async
with` or `finally`, against the reference handler and its pool of 10.

At 10% of saturation (Python 44 req/s, Node 300 req/s):

```text
                                 p50 ms               p99 ms                CPU per request        new connections
Python  upstream, per request    8.52 [8.51–8.53]     16.04 [15.75–16.24]   7.91 ms [7.89–7.93]    1.00 per request
        upstream, shared         4.31 [4.29–4.31]     6.26 [5.93–6.34]      3.25 ms [3.25–3.25]    0
        database, per request    10.37 [10.35–10.37]  13.07 [12.75–13.08]   5.43 ms [5.43–5.43]    1.00 per request
        database, pooled         3.30 [3.29–3.30]     4.68 [4.44–4.76]      2.21 ms [2.21–2.23]    0
Node    upstream, per request    1.41 [1.40–1.42]     2.25 [2.21–2.43]      0.88 ms [0.87–0.93]    1.00 per request
        upstream, shared         1.19 [1.19–1.20]     1.49 [1.46–1.56]      0.58 ms [0.57–0.58]    2–4 per run
        database, per request    8.26 [8.20–8.81]     13.62 [12.56–22.95]   (1,468–1,479 failed)   ~1 per success
        database, pooled         1.03 [1.02–1.06]     1.30 [1.24–1.55]      0.38 ms [0.38–0.44]    0
```

Reuse won everywhere, by different amounts. Python's per-request `httpx` client cost 4.7 ms of CPU:
`cProfile` put 3.2 ms in `load_verify_locations`, loading certificates into a TLS context for a
plain-HTTP call. Node's per-request agent cost 0.3 ms of CPU and 0.22 ms of median. A new PostgreSQL
connection added 7 ms to the median in both runtimes. In every Node per-request database run, from
35.1 s in, about 10,500 connections after the start, new connections failed (a rerun logged
`Connection terminated unexpectedly`): 1,468–1,479 requests got a 500, and the latencies above are of
the rest. That is consistent with a limit in Docker Desktop's port
forwarding; the cause was not established. Python, opening 1,760 per run, never reached it. After each
per-request run, 1,600–1,700 (Python) and 7,300–8,500 (Node) host sockets sat in `TIME_WAIT`.

**Batching.** A list of 10 article summaries (`id`, `slug`, `title`, `author`) for IDs the client
names, in its order, duplicates repeated and unknown IDs skipped, as N queries on one pooled connection
or as one:

```python
SUMMARY = "SELECT a.id, a.slug, a.title, au.display_name FROM articles a JOIN authors au ON au.id = a.author_id"
ONE_SQL = SUMMARY + " WHERE a.id = %s"
LIST_SQL = SUMMARY + " WHERE a.id = ANY(%s)"

# in the /list-n handler, after validating the IDs:
rows = []
async with pool.connection() as conn:
    for i in wanted:
        cur = await conn.execute(ONE_SQL, (i,))
        rows.append(await cur.fetchone())
return JSONResponse([summary(row) for row in rows if row is not None])
```

```typescript
// the same SQL with $1; in the /list-n handler, after validating the IDs:
const client = await pool.connect();
const rows: SummaryRow[] = [];
try {
  for (const id of wanted) rows.push(...(await client.query<SummaryRow>(ONE_SQL, [id])).rows);
} finally {
  client.release();
}
res.json(rows.map(summary));
```

**Payload size.** The same list with each article's rendered `html` added, which a list view does not
show; and a keyset page (`WHERE a.id > $1 ORDER BY a.id LIMIT $2`) of 100 summaries against 20.

Lists at 5% of saturation (Python 22 req/s, Node 150 req/s), pages at 50% (220 and 1,500 req/s):

```text
                                 p50 ms               p99 ms               CPU per request        bytes received
Python  10 IDs, 10 queries       4.84 [4.82–4.88]     6.36 [6.19–6.82]     1.77 ms [1.77–1.82]    1,463
        10 IDs, 1 query          2.00 [1.98–2.02]     2.51 [2.50–2.58]     0.77 ms [0.77–0.82]    1,463
        10 IDs, 1 query, html    17.02 [17.01–17.07]  21.68 [21.68–21.75]  15.77 ms [15.68–15.82]  62,092
        page of 100              2.01 [2.00–2.02]     2.50 [2.50–2.59]     0.78 ms [0.78–0.79]    13,371
        page of 20               1.72 [1.72–1.73]     2.06 [2.05–2.10]     0.64 ms [0.64–0.64]    2,798
Node    10 IDs, 10 queries       4.41 [4.40–4.55]     5.74 [5.68–6.47]     0.67 ms [0.67–0.71]    1,533
        10 IDs, 1 query          0.93 [0.93–0.95]     1.09 [1.09–1.42]     0.21 ms [0.21–0.23]    1,533
        10 IDs, 1 query, html    2.71 [2.69–2.76]     4.15 [4.08–4.24]     1.72 ms [1.71–1.75]    62,766
        page of 100              1.00 [1.00–1.01]     2.81 [2.63–2.85]     0.29 ms [0.27–0.29]    13,435
        page of 20               0.66 [0.66–0.67]     1.33 [1.32–1.35]     0.17 ms [0.16–0.17]    2,868
```

Nine extra round trips cost 2.8 ms in Python and 3.5 ms in Node, 0.32–0.39 ms each, on the same host;
over a network each adds its round-trip time. The unused `html` multiplied the bytes by 41–42 and the
Python CPU by 20, because each article was rendered to be thrown away. The smaller page was faster in
both runtimes, by 0.29–0.34 ms at the median: real, but small next to the other two, because a summary
row is cheap to produce. Bytes received include response headers.

**Compression.** The reference handler with its body encoded as the client asks, Brotli preferred,
below a minimum size never; `accepted` (not shown) returns the codings the header lists with a weight
above 0:

```python
MIN_SIZE = 1024  # bytes; a smaller body is sent as it is
GZIP_LEVEL = 6  # gzip.compress defaults to 9, Node's zlib to 6
BR_QUALITY = 4  # both brotli bindings default to 11

def encode(body: bytes, accept_encoding: str) -> tuple[bytes, dict[str, str]]:
    headers = {"vary": "Accept-Encoding"}
    if len(body) < MIN_SIZE:
        return body, headers
    codings = accepted(accept_encoding)
    if "br" in codings:
        return brotli.compress(body, quality=BR_QUALITY), headers | {"content-encoding": "br"}
    if "gzip" in codings:
        return gzip.compress(body, compresslevel=GZIP_LEVEL, mtime=0), headers | {"content-encoding": "gzip"}
    return body, headers
```

```typescript
const MIN_SIZE = 1024; // bytes; a smaller body is sent as it is
const GZIP_LEVEL = 6; // gzip.compress defaults to 9, Node's zlib to 6
const BR_QUALITY = 4; // both brotli bindings default to 11

function encode(body: Buffer, acceptEncoding: string): [Buffer, Record<string, string>] {
  const headers: Record<string, string> = { vary: "Accept-Encoding" };
  if (body.length < MIN_SIZE) return [body, headers];
  const codings = accepted(acceptEncoding);
  if (codings.has("br")) {
    const br = brotliCompressSync(body, { params: { [constants.BROTLI_PARAM_QUALITY]: BR_QUALITY } });
    return [br, { ...headers, "content-encoding": "br" }];
  }
  if (codings.has("gzip")) return [gzipSync(body, { level: GZIP_LEVEL }), { ...headers, "content-encoding": "gzip" }];
  return [body, headers];
}
```

Cost and gain per response body, on the JSON responses for the stream's first 2,000 articles (mean
6,242 bytes), CPU time per body, three rounds, median [min–max]; sizes are Python's (Node's Brotli
output was identical, its gzip output within 0.7%):

```text
coding, level          compressed size    Python µs per body    Node µs per body
gzip 6                 33.7%              100.8 [100.7–100.9]   104.9 [98.7–106.8]
Brotli 4               34.2%              113.2 [112.5–113.3]   131.0 [116.9–132.5]
Brotli 11              29.6%              5,971 [5,959–5,995]   5,617 [5,614–5,624]
gzip 6, already gzip   101.1%             44.1 [44.1–44.2]      52.3 [44.1–52.4]
Brotli 4, already gzip 100.2%             39.0 [38.9–39.0]      53.3 [45.8–54.6]
```

Brotli's default quality, 11, cost 6 ms a body, nearly three times the Python service's whole CPU per
request, for 12% fewer bytes than gzip 6; quality 4 was no smaller than gzip 6. Content already
compressed came out larger and still cost the CPU. The 21-byte `404` body became 41 bytes under gzip and 25 under
Brotli, which is what the minimum size is for.

On the service, 50% of saturation, the same requests with three `Accept-Encoding` values:

```text
                     p50 ms             p99 ms             CPU per request        bytes received
Python  identity     3.15 [3.15–3.16]   4.36 [4.27–4.41]   2.14 ms [2.14–2.14]    6,346
        gzip         3.28 [3.28–3.29]   4.57 [4.51–4.71]   2.26 ms [2.26–2.26]    2,265
        br           3.30 [3.29–3.30]   4.58 [4.50–4.98]   2.28 ms [2.27–2.28]    2,292
Node    identity     0.94 [0.94–0.96]   2.02 [2.00–2.27]   0.30 ms [0.29–0.30]    6,474
        gzip         1.27 [1.26–1.28]   4.21 [4.17–4.26]   0.50 ms [0.50–0.51]    2,359
        br           1.41 [1.40–1.43]   5.11 [4.71–5.12]   0.53 ms [0.53–0.53]    2,378
```

Compression cut the bytes by 64% and made every latency worse, because on loopback the bytes cost
nothing to move. It added 0.11–0.14 ms of CPU per Python request, close to the benchmark; in Node it
added 0.21–0.24 ms, about twice the benchmark's figure, and at least doubled p99; why Node paid more is not
established. What it would save on a real link is arithmetic, not measured: 4,081 fewer bytes is 3.3 ms
at 10 Mbit/s and 0.03 ms at 1 Gbit/s.

### Find the bug

The batched list, rewritten in TypeScript from the N-query loop above; a test that asks for
`?ids=1,2,3` checks that three summaries come back, and passes:

```typescript
app.get("/list", async (req, res) => {
  const wanted = parseIds(one(req, "ids"));
  if (wanted === null) return badRequest(res);
  const { rows } = await pool.query<SummaryRow>(LIST_SQL, [wanted]);
  res.json(rows.map(summary));
});
```

<details><summary>Answer</summary>

`= ANY($1)` returns each matching row once, in whatever order the plan produces, not in the order of
the array: the client's order is lost, and an ID asked for twice comes back once, against the
handler's own contract. The test passes because it counts. Here the plan was a hash join on the author,
so `?ids=1,2,3` came back as 2, 1, 3 and `?ids=5,3,5` as 5, 3. Over the first 1,000 lists k6 sends,
all 1,000 responses differed from the 10-query version's, and the 365 lists that named an ID twice came
back short. Put the rows back in the order asked for, in place of the
last line of the handler:

```typescript
  const byId = new Map(rows.map((r) => [BigInt(r.id), r]));
  res.json(wanted.flatMap((id) => byId.get(BigInt(id)) ?? []).map(summary));
```

</details>

## Tradeoffs & when it's wrong

**Reuse or a client per call.** For per-call clients: no shared state, nothing to size, nothing that
outlives a failover; for a call a minute the handshake is noise. Against: the cost per call (4.7 ms of
CPU per `httpx` client, 7 ms per PostgreSQL connection here) and the churn. For reuse: those costs
vanish. Against: a pool is state to size and watch ([Phase 2 — Connection
pooling](../02-data/performance/connection-pooling.md)); an idle connection can die silently or be
closed by the server as it is reused, so the client's idle expiry sits below the server's (4 s against
5 s here); and a long-lived connection keeps the address it resolved, pinning load to one backend
behind a layer-4 balancer.

**Batching or N queries.** For batching: one round trip, whatever N is. Against: a second code path
that must preserve the first's contract (order, duplicates, missing IDs), one large result instead of
several small ones, and all-or-nothing failure. Leaving N+1 alone is fine when N is small and fixed and
the database is a socket away: the cost is a round trip per item, so measure the round trip.

**Smaller payloads.** For: the unused field cost twenty times the CPU in Python. Against: more endpoint
shapes or a field parameter, each its own cache key; a client that needs the field later makes a second
request; smaller pages mean more requests to read everything.

**Compression.** For: 64% fewer bytes, which on a slow or metered link is most of the response time and
the bill. Against: CPU on every response, a worse latency wherever the link is fast (measured here),
nothing gained on content already compressed, and with TLS, compressing secrets next to attacker-chosen
text in one response has leaked secrets (BREACH; not tested here). Commonly done once at a reverse proxy
or CDN rather than in every service.

### What would change the answer

- **Is the service CPU-bound or waiting?** If CPU-bound, compression and per-call clients take capacity
  away, and dropping unused fields gives it back. If it mostly waits on the network, reuse and batching
  are where the latency is.
- **How far away is each dependency?** On one host a round trip cost 0.3–0.4 ms; across a network or
  with TLS it costs more, and every per-call connection and every N+1 query multiplies it. The farther
  away, the more reuse and batching pay.
- **How fast is the client's link?** On a slow or metered link compression pays: 4,081 bytes is 3.3 ms at
  10 Mbit/s. Between services in one data centre it costs more CPU than it saves time.
- **How often is the call made?** A few calls a minute can afford a client per call; hundreds a second
  need a shared one. Here, opening 300 database connections a second, new ones began to fail after
  about 10,500 had been opened, for a cause not established.

## Failure modes & operational cost

- **A win measured where it cannot show.** On loopback compression only costs and N+1 looks cheap;
  measure on the path users take, or state the link.
- **A rewrite that changes behaviour.** Compare the batched or trimmed response with the old one over
  real inputs before trusting the speedup.
- **Stale pools.** A shared client keeps reusing connections that went stale; set idle expiry and
  timeouts explicitly in every runtime, because the defaults differ.
- **Churn limits in the middle.** Per-call connections fail in proxies, NAT tables and port ranges
  before the service's CPU shows anything (the 500s above).
- **Cost:** each win is code to keep and test; compression is CPU on every response.

## Open questions / to verify

Checked here, by running them: every snippet (mypy 2.5.0 and TypeScript 7.1.2, strict); `httpx`
0.29.0's defaults (100 connections, 20 kept alive, 5 s idle, 5 s per phase) and `raise_for_status` on
any non-2xx; undici 7.30.4's (no limit, 4 s idle), from its source; `gzip.compress`'s level 9 and both
Brotli bindings' 11; Starlette 1.11.2's `GZipMiddleware` defaults (500 bytes, level 9, a list of
already-compressed types it skips); timeout, 500, bad payload, redirect and a dead upstream all giving
502 in both runtimes. Not checked:

- Why Node's new PostgreSQL connections failed after about 10,500, and why its compression cost twice
  the benchmark; whether either happens off Docker Desktop.
- Express's `compression` middleware and its threshold; compression at a proxy or CDN; BREACH.
- Any of it over a real network, with TLS, or over HTTP/2, where one connection carries many requests.

## Sources

- [RFC 9112 — HTTP/1.1](https://www.rfc-editor.org/rfc/rfc9112.html), §9.3 Persistence (read 2026-12-20)
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html), §8.4 Content-Encoding, §12.4.2 Quality Values, §12.5.3 Accept-Encoding, §12.5.5 Vary (read 2026-12-20)
- [HTTPX — Resource limits and timeouts](https://www.python-httpx.org/advanced/resource-limits/), checked against the installed 0.29.0
- [undici — Agent and Client options](https://github.com/nodejs/undici/blob/main/docs/docs/api/Client.md), checked against the installed 7.30.4
- [psycopg — Connection pools](https://www.psycopg.org/psycopg3/docs/advanced/pool.html); [node-postgres — Pool](https://node-postgres.com/apis/pool)
- [Python `gzip`](https://docs.python.org/3/library/gzip.html), [Node.js `zlib`](https://nodejs.org/docs/latest-v24.x/api/zlib.html) (Brotli parameters)
- [Starlette — GZipMiddleware](https://www.starlette.io/middleware/#gzipmiddleware)
