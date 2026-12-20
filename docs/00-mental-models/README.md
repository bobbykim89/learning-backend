# Phase 0 — Mental Models: What Actually Happens When a Request Arrives

The layer most CRUD experience skips entirely. Everything later depends on this.

Files are created when the topic is studied — see [CLAUDE.md](../../CLAUDE.md).

- [The lifecycle of a request: DNS → TCP → TLS → HTTP → your handler → response](request-lifecycle.md)
- [Process vs thread vs coroutine; what "concurrency" vs "parallelism" actually means](process-thread-coroutine.md)
- [CPU-bound vs I/O-bound work, and why the answer changes your entire architecture](cpu-bound-vs-io-bound.md)
- [Python's execution model: the GIL, `asyncio` event loop, when threads still help, `multiprocessing`](python-execution-model.md)
- [Node's execution model: libuv, event loop phases, the microtask queue, worker threads](node-execution-model.md)
- [WSGI vs ASGI (Gunicorn, Uvicorn, workers vs threads); Node clustering](wsgi-asgi-and-clustering.md)
- [Blocking the event loop: how to cause it, how to detect it, how to fix it in both runtimes](blocking-the-event-loop.md)
- [Sockets, file descriptors, and why "too many open files" happens](sockets-and-file-descriptors.md)
- [TCP fundamentals: handshake, keep-alive, connection reuse, head-of-line blocking](tcp-fundamentals.md)
- [TLS: handshake, certificates, chain of trust, termination points, mTLS preview](tls-fundamentals.md)
- [HTTP/1.1 vs HTTP/2 vs HTTP/3 — multiplexing, and what changes for your server](http-versions.md)
- [HTTP semantics in depth: safe vs idempotent methods, status code selection, header taxonomy](http-semantics.md)
- [Serialization formats: JSON, MessagePack, Protobuf, Avro — size, speed, schema evolution](serialization-formats.md)
- [Text encoding, Unicode, normalization, and the bugs they cause](text-encoding-and-unicode.md)
- [Time: UTC discipline, timezones, DST, monotonic vs wall clock, storing timestamps](time-and-timezones.md)
- [Identifiers: auto-increment vs UUIDv4 vs UUIDv7/ULID — index locality and enumeration risk](identifier-strategies.md)
- [Structured logging from day one (why `print`/`console.log` doesn't survive contact with prod)](structured-logging-basics.md)

> `structured-logging-basics.md` covers why logs need structure and the shape of a log line; correlation IDs, sampling,
> levels and cost at scale are
> [Phase 7 — Structured logging, correlation/request IDs, log levels, sampling, cost control](../07-reliability-and-operations/logging-in-production.md).

> `node-execution-model.md` covers the model you need to write correct Node code; event loop phases in detail, streams and backpressure are
> [Phase 11 — Node internals](../11-advanced/node-internals.md).

> `python-execution-model.md` covers the model you need to write correct Python concurrent code; `asyncio` internals and structured concurrency are
> [Phase 11 — Python performance: `asyncio` internals](../11-advanced/python-async-internals.md).

> `serialization-formats.md` covers compatibility rules across formats; applying them to a live RPC API is
> [Phase 5 — gRPC and Protobuf](../05-api-design/grpc-and-protobuf.md).

> `http-semantics.md` covers what the HTTP spec means by safe and idempotent methods; making an unsafe method idempotent with keys is
> [Phase 5 — Idempotency for unsafe methods](../05-api-design/api-idempotency.md).

> `http-semantics.md` covers what each status code means in HTTP; classifying failures (client or server, retryable or terminal) and the problem-details body is
> [Phase 1 — Error taxonomy for APIs](../01-architecture/api-error-taxonomy.md).

> `time-and-timezones.md` covers UTC discipline and what a stored timestamp must capture; `data-types.md`
> covers which Postgres type holds a timestamp and how `timestamptz` behaves. See [Phase 2 — Data types that
> matter](../02-data/relational-fundamentals/data-types.md).

> `identifier-strategies.md` covers choosing an ID scheme; `btree-indexes.md` covers what random versus
> ordered keys do to a B-tree. See [Phase 2 — How B-tree indexes
> work](../02-data/performance/btree-indexes.md).

> `wsgi-asgi-and-clustering.md` covers workers, threads and processes per host; `connection-pooling.md`
> covers how many database connections that implies, and pooling them. See [Phase 2 — Connection
> pooling](../02-data/performance/connection-pooling.md).

> `tls-fundamentals.md` covers the TLS handshake and how mTLS works; choosing how services prove who they are is [Phase 3 — Service-to-service auth](../03-security/authorization/service-to-service-auth.md).

> `identifier-strategies.md` covers the enumeration risk of each ID scheme; why an unguessable ID is no substitute for an ownership check is [Phase 3 — IDOR / broken object-level authorization](../03-security/authorization/broken-object-level-authorization.md).

> `serialization-formats.md` covers formats and their compatibility; formats whose loading runs code or changes prototypes are [Phase 3 — Insecure deserialization](../03-security/application-vulnerabilities/insecure-deserialization.md).

> `tls-fundamentals.md` covers how TLS works; which layers to encrypt and who holds the keys is [Phase 3 — Encryption at rest vs in transit vs application-level](../03-security/data-protection-and-operations/encryption-and-key-management.md).

> `blocking-the-event-loop.md` covers causing, detecting and fixing a blocked loop; finding where time goes in general, and choosing a profiler, is [Phase 4 — Profiling](../04-caching-and-performance/profiling.md).

> `tcp-fundamentals.md` covers how keep-alive and connection reuse work; measuring the win from reusing connections is [Phase 4 — Common wins](../04-caching-and-performance/common-performance-wins.md).

> `serialization-formats.md` covers choosing a format; payload size and compression as a measured win is [Phase 4 — Common wins](../04-caching-and-performance/common-performance-wins.md).

## Chapter build

**Build:** One small HTTP server, written twice, once in Python (`asyncio`-based)
and once in Node. Each exposes a `/ping` endpoint that returns immediately and a
`/work` endpoint that does about 200 ms of synchronous CPU work inline. In the Python
server, make it a pure-Python loop (see
[Python's execution model](python-execution-model.md)); in Node, hashing in a
tight loop or parsing a large JSON string will do. Run each server as a
single worker. Drive it with a load tool of your choice (`wrk`, `hey`, `autocannon`
or `k6` are examples) at a fixed concurrency, with `/work` and `/ping` requests
mixed. Record `/ping` latency percentiles, and record loop delay measured inside
the process. Then fix the blocking in each runtime by offloading the work, and measure again
under the same load. In Python, try a thread first and record the result, then try
a process. Keep the load shape
identical across all runs: 50 concurrent connections, 10% of requests to `/work`,
60 seconds per run, plus a baseline run of pure `/ping` with no `/work` traffic.
As an optional follow-up, run the unfixed server with several workers and fire at
least as many concurrent `/work` calls as workers, to see that they still stall every worker. `wsgi-asgi-and-clustering` earns
`practiced` only if the follow-up is done.

**Exercises:** The build puts [Blocking the event loop](blocking-the-event-loop.md)
into practice end to end, causing it, detecting it and fixing it. It uses
[CPU-bound vs I/O-bound](cpu-bound-vs-io-bound.md) to decide which kind of work
`/work` is and which fix suits it, and
[Python's execution model](python-execution-model.md) and
[Node's execution model](node-execution-model.md) to explain why the same fault
looks different in each runtime. The optional follow-up, where more workers
only raise the number of concurrent bad requests needed to stall the service, draws
on [WSGI vs ASGI and Node clustering](wsgi-asgi-and-clustering.md).

**Done when:** For each runtime, Result holds three `/ping` p99 figures taken
at the load shape above: the pure-`/ping` baseline, the before-fix run, and the
after-fix run. For Python, also record the thread attempt and one sentence on why
it did or did not help. The before-fix p99 is clearly worse than the baseline, and the
after-fix p99 is within about 2x the baseline. Loop delay p99 from inside the
process is recorded for the before and after runs. You have also stated, in one
sentence per runtime, what the offload costs (memory, extra processes, or
serialisation overhead).

**Result:** _Not built yet._
