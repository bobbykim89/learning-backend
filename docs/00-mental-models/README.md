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
