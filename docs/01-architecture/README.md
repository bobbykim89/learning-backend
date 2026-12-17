# Phase 1 — Application Architecture and Code Design

Where dependency injection, testability, and "how do I structure this" live.

Files are created when the topic is studied — see [CLAUDE.md](../../CLAUDE.md).

- [Layered architecture: transport → service/use-case → repository → data source](layered-architecture.md)
- [Why the layers exist: dependency direction, and what breaks when you skip them](why-layers-exist.md)
- [Inversion of Control and Dependency Injection — the concept, independent of frameworks](inversion-of-control-and-di.md)
- [Manual/constructor DI in plain Python and plain TypeScript (start here, no library)](manual-di.md)
- [DI in practice: FastAPI `Depends`, `dependency-injector`; NestJS, tsyringe, InversifyJS](di-frameworks.md)
- [Service lifetimes: singleton vs scoped vs transient, and request-scoped state](service-lifetimes.md)
- [DI tradeoffs: when a container is overkill, magic vs explicitness, startup cost](di-tradeoffs.md)
- [Ports and adapters (hexagonal architecture); when it pays off and when it's ceremony](ports-and-adapters.md)
- [SOLID, pragmatically — which principles matter daily, which are academic](solid-pragmatically.md)
- [Composition over inheritance; protocols/structural typing (Python `Protocol`, TS interfaces)](composition-and-protocols.md)
- [Domain modeling: entities, value objects, aggregates, invariants](domain-modeling.md)
- [Transaction script vs domain model: where business logic lives, and the anemic-model trap](transaction-script-vs-domain-model.md)
- [DTOs vs domain models vs DB rows — why collapsing them hurts later](dtos-vs-domain-models.md)
- [Validation at the boundary: Pydantic v2, Zod — parse, don't validate](boundary-validation.md)
- [Error design: exception hierarchies vs result types, expected vs exceptional failures](error-design.md)
- [Error taxonomy for APIs: client vs server, retryable vs terminal, RFC 9457 problem details](api-error-taxonomy.md)
- [Configuration and the 12-factor app; typed config, fail-fast on startup](configuration-and-12-factor.md)
- [Feature flags as an architectural tool](feature-flags.md)
- [Project structure: layer-first vs feature-first, the modular monolith](project-structure.md)
- [When to split a service — and the strong case for _not_ doing microservices yet](when-to-split-a-service.md)
- [Middleware/interceptor pipelines: cross-cutting concerns done right](middleware-pipelines.md)
- [Writing an Architecture Decision Record (ADR) — capturing tradeoffs, not just choices](architecture-decision-records.md)

> The first five Phase 9 topics (test strategy through database testing) pair with Phase 1; see
> [Phase 9 — Testing and Quality](../09-testing-and-quality/README.md).

> `layered-architecture.md` covers the layers and the direction their dependencies point; whether the repository layer earns its cost over the ORM is
> [Phase 2 — The repository pattern](../02-data/orms-and-access-layers/repository-pattern.md).

> `layered-architecture.md` covers which layer owns a use case; where the transaction begins and commits within it is
> [Phase 2 — Transaction scope](../02-data/transactions-and-concurrency/transaction-scope.md).

> `dtos-vs-domain-models.md` covers why the three shapes (DTO, domain model, DB row) stay separate; mapping query results efficiently is
> [Phase 2 — Query result mapping and avoiding over-fetching](../02-data/orms-and-access-layers/result-mapping-and-overfetching.md).

> `boundary-validation.md` covers parsing input into typed values; the over-posting attack and explicit allowlists are
> [Phase 3 — Mass assignment / over-posting](../03-security/application-vulnerabilities/mass-assignment.md).

> `boundary-validation.md` covers rejecting bad input at the edge; the invariants the database enforces whatever the application does are
> [Phase 2 — Keys and constraints](../02-data/relational-fundamentals/keys-and-constraints.md).

> `api-error-taxonomy.md` covers classifying failures (client or server, retryable or terminal) and the problem-details body; what each status code means in HTTP is
> [Phase 0 — HTTP semantics in depth](../00-mental-models/http-semantics.md).

> `configuration-and-12-factor.md` covers typed config loaded once and failing fast; where secrets live and how they are delivered is
> [Phase 3 — Secrets management](../03-security/data-protection-and-operations/secrets-management.md).

> `feature-flags.md` covers flags as a code-design tool, and their lifecycle; rollout mechanics (canary, blue/green) are
> [Phase 8 — Deployment strategies](../08-infrastructure-and-delivery/deployment-strategies.md).

> `when-to-split-a-service.md` covers the case against splitting early, and the signals that change it; coupling, team topology and transaction boundaries once splitting is on the table are
> [Phase 10 — The monolith → services decision](../10-scaling/monolith-to-services.md).

> `middleware-pipelines.md` covers the pipeline mechanism and what belongs in it; where authorization specifically must be enforced is
> [Phase 3 — Enforcement points](../03-security/authorization/enforcement-points.md).

> `architecture-decision-records.md` covers recording a decision after it is made; proposing and reviewing a design before it is made is
> [Phase 11 — RFCs and design docs](../11-advanced/rfcs-and-design-docs.md).

> `transaction-script-vs-domain-model.md` covers where behavior lives. `domain-modeling.md` covers the building
> blocks (entity, value object, aggregate); see [Domain modeling](domain-modeling.md). `layered-architecture.md`
> covers the layers; see [Layered architecture](layered-architecture.md).
