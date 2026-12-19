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

> `policy-engines.md` covers keeping a relationship store in step with the application database for authorization: what goes stale, and a relay that re-reads current state; the dual-write problem and the outbox pattern themselves are [Phase 6 — The dual-write problem and the transactional outbox pattern](../../06-async-and-distributed/transactional-outbox.md).

## Section build

**Build:** Add authorization to the content service, following the article rules in [Authorization models](authorization-models.md). Add a second, internal service that calls the content API (a thumbnail or search-indexing worker). Record measurements and observed behaviour in a note as you go.

**Exercises:** [Authorization models](authorization-models.md), [Enforcement points](enforcement-points.md), [Broken object-level authorization](broken-object-level-authorization.md), [Policy engines](policy-engines.md), [Service-to-service auth](service-to-service-auth.md)

**Done when:** A table of (user, action, article, expected result) cases runs against every endpoint that takes an article ID, including list, search and any export or bulk endpoint, as a second author and as a user from another tenant, and passes. The API can answer "who can edit this article?", and the answer matches the table. The same rules run a second time in one policy engine (OPA, Cedar or OpenFGA), the table passes against both, the decision latency of each is measured, and with the engine stopped every protected route denies. With the ownership filter removed from one query in the application, the database still returns only the rows the caller may see, and the note records which database role the application connects as. The internal service's calls are rejected without its credential, and rejected with a credential issued for a different service; its credential is rotated while its requests keep succeeding.

**Result:** _Not built yet._
