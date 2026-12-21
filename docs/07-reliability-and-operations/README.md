# Phase 7 — Reliability and Operations

Failure handling, observability, and SLOs.

Files are created when the topic is studied — see [CLAUDE.md](../../CLAUDE.md).

- [Failure taxonomy: crash, partial, gray failures, cascading failure](failure-taxonomy.md)
- [Timeouts everywhere; deadline propagation and request budgets](timeouts-and-deadlines.md)
- [Circuit breakers, bulkheads, load shedding, admission control](resilience-patterns.md)
- [Backpressure: propagating it correctly instead of buffering to death](backpressure.md)
- [Graceful shutdown: SIGTERM handling, connection draining, in-flight work](graceful-shutdown.md)
- [Health checks: liveness vs readiness vs startup; the danger of deep health checks](health-checks.md)
- [Degraded modes and fallbacks; designing what "partially working" looks like](degraded-modes.md)
- [Observability pillars: logs, metrics, traces, and how they compose](observability-pillars.md)
- [Structured logging, correlation/request IDs, log levels, sampling, cost control](logging-in-production.md)
- [Metrics: counters/gauges/histograms, cardinality explosions, RED and USE methods](metrics.md)
- [Distributed tracing and OpenTelemetry: spans, context propagation, instrumenting Python and Node](distributed-tracing.md)
- [Dashboards that answer questions; alerting on symptoms, not causes](dashboards-and-alerting.md)
- [SLIs, SLOs, error budgets — and using them to make engineering decisions](slos-and-error-budgets.md)
- [On-call practice: runbooks, escalation, incident command, blameless postmortems](on-call-and-incidents.md)
- [Backups: full vs incremental, point-in-time recovery, and testing restores](backups.md)
- [Disaster recovery: RPO/RTO, failover strategy, multi-AZ vs multi-region](disaster-recovery.md)
- [Chaos engineering and game days](chaos-engineering.md)
- [Capacity planning and forecasting](capacity-planning.md)

> `backups.md` covers backup strategy and restore testing, whoever runs the database; which backup and recovery
> features a managed offering includes and what they cost is `managed-databases.md`. See
> [Phase 8 — Managed relational databases](../08-infrastructure-and-delivery/managed-databases.md).

> `logging-in-production.md` covers correlation, sampling, levels and cost at scale; why structure and the shape of a log line are
> [Phase 0 — Structured logging from day one](../00-mental-models/structured-logging-basics.md).

> `timeouts-and-deadlines.md` covers request deadlines and propagating budgets across calls; `long-transactions.md` covers
> database-side timeouts and why a long transaction hurts the database. See [Phase 2 — Long transactions and why they're a
> production hazard](../02-data/transactions-and-concurrency/long-transactions.md).

> `degraded-modes.md` covers designing partial operation and fallbacks; fail-closed as a security default, and where it must hold, is [Phase 3 — Defense in depth, least privilege, fail-closed, secure defaults](../03-security/foundations/security-principles.md).

> `logging-in-production.md` covers the log pipeline, levels, sampling and cost; what must never be logged, and redaction, is [Phase 3 — PII handling, data classification, tokenization, log redaction](../03-security/data-protection-and-operations/pii-and-data-classification.md).

> `logging-in-production.md` covers operational logs; the security audit log is [Phase 3 — Audit logging](../03-security/data-protection-and-operations/audit-logging.md).

> `metrics.md` covers recording histograms and their cardinality; what percentiles mean and why averages lie is [Phase 4 — Latency statistics](../04-caching-and-performance/latency-statistics.md).

> `slos-and-error-budgets.md` covers choosing targets and spending the budget; the statistics a latency SLI rests on are [Phase 4 — Latency statistics](../04-caching-and-performance/latency-statistics.md).

> `backpressure.md` covers propagating backpressure instead of buffering; why queues grow without bound past saturation is [Phase 4 — Queueing theory](../04-caching-and-performance/queueing-theory.md).

> `resilience-patterns.md` covers load shedding and admission control, which cap latency; why latency climbs with utilization is [Phase 4 — Queueing theory](../04-caching-and-performance/queueing-theory.md).

> `capacity-planning.md` covers forecasting demand and provisioning headroom; the utilization-latency curve is [Phase 4 — Queueing theory](../04-caching-and-performance/queueing-theory.md).
