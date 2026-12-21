# Phase 10 — Scaling

Replicas, sharding, rate limiting, and multi-region.

Files are created when the topic is studied — see [CLAUDE.md](../../CLAUDE.md).

- [Vertical vs horizontal scaling; knowing which problem you have](vertical-vs-horizontal-scaling.md)
- [Statelessness as an enabler; where state actually lives](statelessness.md)
- [Session storage and sticky sessions — and why to avoid them](session-storage.md)
- [Read replicas: replication lag, read-your-writes, routing reads safely](read-replicas.md)
- [Failover, promotion, synchronous vs asynchronous replication](replication-and-failover.md)
- [Partitioning within a database (Postgres declarative partitioning)](table-partitioning.md)
- [Sharding: key selection, hash vs range, consistent hashing, resharding pain](sharding.md)
- [Cross-shard queries, distributed joins, global uniqueness under sharding](cross-shard-queries.md)
- [Distributed SQL (CockroachDB, Vitess, Citus, Aurora) — what they buy you](distributed-sql.md)
- [Rate limiting algorithms: fixed/sliding window, token bucket, leaky bucket](rate-limiting-algorithms.md)
- [Distributed rate limiting and quota enforcement without a bottleneck](distributed-rate-limiting.md)
- [Fan-out strategies: write-time vs read-time (the timeline problem)](fan-out-strategies.md)
- [Multi-region: latency, data residency, active-active vs active-passive, conflict resolution](multi-region.md)
- [Edge compute and CDN-level logic](edge-compute.md)
- [Noisy neighbors, per-tenant isolation, fairness and prioritization](tenant-isolation-and-fairness.md)
- [The monolith → services decision: coupling, team topology, transaction boundaries](monolith-to-services.md)
- [Strangler fig migrations and extracting a service safely](strangler-fig-migration.md)

> `rate-limiting-algorithms.md` and `distributed-rate-limiting.md` cover mechanism and
> coordination; rate limiting as an abuse-prevention control lives in
> [Phase 3 — Rate limiting and abuse prevention](../03-security/data-protection-and-operations/rate-limiting-as-security.md).

> `distributed-sql.md` covers databases that spread writes or storage across nodes to scale; hosting and
> operating a single-primary relational database is `managed-databases.md` (Aurora appears in both, from these
> two angles). See [Phase 8 — Managed relational databases](../08-infrastructure-and-delivery/managed-databases.md).

> `monolith-to-services.md` covers coupling, team topology and transaction boundaries once splitting is on the table; the case against splitting early, and the signals that change it, is
> [Phase 1 — When to split a service](../01-architecture/when-to-split-a-service.md).

> `tenant-isolation-and-fairness.md` covers noisy neighbours and fair resource sharing; `multi-tenancy.md`
> covers where tenant data lives and row-level security. See [Phase 2 —
> Multi-tenancy](../02-data/modeling-patterns/multi-tenancy.md).

> `session-storage.md` covers storing session state across instances, and sticky sessions; the security tradeoff (revocation, theft, where authentication state lives) is [Phase 3 — Session cookies vs JWTs](../03-security/authentication/sessions-vs-jwts.md).

> `multi-region.md` covers the architecture that serves data residency; data residency as a legal requirement is [Phase 3 — Compliance orientation](../03-security/data-protection-and-operations/compliance-basics.md).

> `edge-compute.md` covers running logic at the edge; caching responses at the CDN (keys, purging, stale serving) is [Phase 4 — CDN caching](../04-caching-and-performance/cdn-caching.md).

> `read-replicas.md` covers read-your-own-writes through replica lag; read-your-own-writes through a cache is [Phase 4 — Cache consistency](../04-caching-and-performance/cache-consistency.md).

> `sharding.md` covers sharding the system of record, where a lost shard is lost data; sharding a cache, where a lost shard is a miss, is [Phase 4 — Cache failure patterns](../04-caching-and-performance/cache-failure-patterns.md).

> `statelessness.md` covers why instances should hold no state that matters; per-instance caches and how instances drift apart are [Phase 4 — In-process caching](../04-caching-and-performance/in-process-caching.md).
