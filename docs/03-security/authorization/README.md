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
