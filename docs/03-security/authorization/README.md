# Authorization

Files are created when the topic is studied — see [CLAUDE.md](../../../CLAUDE.md).

- [RBAC, ABAC, ReBAC (Google Zanzibar model) — expressiveness vs complexity](authorization-models.md)
- [Enforcement points: middleware vs service layer vs database (RLS)](enforcement-points.md)
- [IDOR / broken object-level authorization — the most common real-world API vuln](broken-object-level-authorization.md)
- [Policy engines: OPA/Rego, Cedar, OpenFGA](policy-engines.md)
- [Service-to-service auth: mTLS, signed JWTs, workload identity](service-to-service-auth.md)

> `enforcement-points.md` covers where authorization specifically must be enforced; the pipeline mechanism and what belongs in it is
> [Phase 1 — Middleware/interceptor pipelines](../../01-architecture/middleware-pipelines.md).

> `enforcement-points.md` covers choosing where authorization is enforced (middleware, service layer or database); `multi-tenancy.md`
> covers where tenant data lives and row-level security as the mechanism that scopes rows. See [Phase 2 — Multi-tenancy](../../02-data/modeling-patterns/multi-tenancy.md).

> `service-to-service-auth.md` covers choosing how services prove who they are; the TLS handshake and how mTLS works is [Phase 0 — TLS](../../00-mental-models/tls-fundamentals.md).

> `service-to-service-auth.md` covers workload identity and authentication between services; the service mesh as infrastructure that can carry it is [Phase 8 — Load balancers, reverse proxies, service mesh overview](../../08-infrastructure-and-delivery/load-balancers-and-proxies.md).

> `broken-object-level-authorization.md` covers why an unguessable ID is no substitute for an ownership check; the enumeration risk of each ID scheme is [Phase 0 — Identifiers](../../00-mental-models/identifier-strategies.md).

> `enforcement-points.md` covers where authorization must be enforced; what a gateway can offload (authentication, coarse checks) is [Phase 5 — API gateways](../../05-api-design/api-gateways.md).

> `service-to-service-auth.md` covers choosing signed JWTs among the ways services authenticate; issuing and validating JWTs is [JWT correctly](../authentication/jwt-correctly.md).

> `authorization-models.md` covers the models and their expressiveness; the products that evaluate them are [Policy engines](policy-engines.md).
