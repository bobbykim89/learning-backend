# Phase 11 — Advanced and Specialized

Runtime and database internals, and specialised workloads.

Files are created when the topic is studied — see [CLAUDE.md](../../CLAUDE.md).

- [Python performance: `asyncio` internals, uvloop, structured concurrency, TaskGroups](python-async-internals.md)
- [Python at the edges: C extensions, Cython, Rust via PyO3, free-threaded builds](python-native-extensions.md)
- [Python memory: reference counting, GC, leak hunting, `tracemalloc`](python-memory.md)
- [Node internals: event loop phases in detail, streams and backpressure, worker threads](node-internals.md)
- [Node memory: V8 heap, GC pauses, heap snapshots, leak patterns](node-memory.md)
- [Database internals: storage layout, WAL, buffer pool, B-tree vs LSM tree, compaction](database-internals.md)
- [Writing middleware, an ASGI app, or a small HTTP server from scratch](building-from-scratch.md)
- [Designing a protocol: framing, versioning, backwards/forwards compatibility](protocol-design.md)
- [OLTP vs OLAP; data warehouses, ELT, dbt, analytics without wrecking production](oltp-vs-olap.md)
- [Streaming data processing and materialized views over event streams](stream-processing.md)
- [Serving ML/LLM workloads: batching, GPU vs CPU constraints, queues, timeouts, streaming responses](serving-ml-workloads.md)
- [Retrieval infrastructure: vector stores, hybrid search, embedding pipelines](retrieval-infrastructure.md)
- [Platform engineering: golden paths, internal libraries, developer experience](platform-engineering.md)
- [Buy vs build, and evaluating vendors and open-source dependencies](buy-vs-build.md)
- [Writing RFCs and design docs; running a design review](rfcs-and-design-docs.md)
- [System design practice: sketching, estimating, and defending tradeoffs out loud](system-design-practice.md)

> `database-internals.md` covers how storage, WAL and the buffer pool deliver a DBMS's responsibilities;
> `what-a-database-does.md` covers those responsibilities as a user sees them. See
> [Phase 2 — What a relational database does for you](../02-data/relational-fundamentals/what-a-database-does.md).

> `node-internals.md` covers event loop phases, streams and backpressure; the model needed to write correct code is
> [Phase 0 — Node's execution model](../00-mental-models/node-execution-model.md).

> `python-async-internals.md` covers `asyncio` internals and structured concurrency; the model needed to write correct code is
> [Phase 0 — Python's execution model](../00-mental-models/python-execution-model.md).

> `rfcs-and-design-docs.md` covers proposing and reviewing a design before it is made; recording a decision after it is made is
> [Phase 1 — Architecture Decision Records](../01-architecture/architecture-decision-records.md).

> `retrieval-infrastructure.md` covers the retrieval pipeline built on stored embeddings; `vector-search.md` covers
> storing and querying embeddings. See [Phase 2 — Vector search and embeddings
> storage](../02-data/beyond-relational/vector-search.md).

> `database-internals.md` covers storage, WAL and buffer-pool internals; `mvcc-and-vacuum.md` covers MVCC as
> it affects application behaviour (bloat, `VACUUM`, long transactions). See [Phase 2 — MVCC in Postgres;
> bloat and `VACUUM`](../02-data/transactions-and-concurrency/mvcc-and-vacuum.md).

> `buy-vs-build.md` covers evaluating vendors in general; what to delegate for identity and what stays yours is [Phase 3 — Identity providers](../03-security/authentication/identity-providers.md).

> `buy-vs-build.md` covers deciding whether to adopt a dependency; the integrity and vulnerabilities of dependencies are [Phase 3 — Supply chain](../03-security/data-protection-and-operations/supply-chain-security.md).

> `python-memory.md` covers memory, garbage collection and leak hunting; CPU and wall-clock time is [Phase 4 — Profiling](../04-caching-and-performance/profiling.md).

> `node-memory.md` covers the heap, garbage collection and leaks; CPU and wall-clock time is [Phase 4 — Profiling](../04-caching-and-performance/profiling.md).

> `database-internals.md` covers how the buffer pool works; the buffer pool as one layer of the cache hierarchy is [Phase 4 — Cache hierarchy](../04-caching-and-performance/cache-hierarchy.md).

> `stream-processing.md` covers views maintained incrementally from event streams; views and rollups refreshed in the database or on a schedule are [Phase 4 — Precomputation](../04-caching-and-performance/precomputation.md).
