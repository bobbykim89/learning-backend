# Phase 8 — Infrastructure and Delivery

Containers, orchestration, IaC, and CI/CD.

Files are created when the topic is studied — see [CLAUDE.md](../../CLAUDE.md).

- [Containers: images, layers, caching, multi-stage builds for Python and Node](container-images.md)
- [Image hygiene: slim/distroless bases, non-root users, `.dockerignore`, reproducible builds](image-hygiene.md)
- [Docker Compose for local development that mirrors production](docker-compose-local-dev.md)
- [Orchestration concepts: pods, deployments, services, ingress, configmaps, secrets](kubernetes-concepts.md)
- [Resource requests/limits, autoscaling (HPA), OOM kills, CPU throttling](resource-limits-and-autoscaling.md)
- [Simpler alternatives: ECS/Fargate, Fly.io, Render, Railway — and when they're the right call](managed-platforms.md)
- [Managed relational databases: self-hosted Postgres vs RDS vs Aurora — what you buy and what it costs](managed-databases.md)
- [Serverless: cold starts, execution limits, connection pooling problems, cost model](serverless.md)
- [Load balancers L4 vs L7, reverse proxies (Nginx, Caddy, Envoy), service mesh overview](load-balancers-and-proxies.md)
- [Networking: VPCs, subnets, security groups, private links, egress control](cloud-networking.md)
- [DNS operationally: TTLs, failover, blue/green cutover](dns-operations.md)
- [Infrastructure as Code: Terraform or Pulumi, state management, drift](infrastructure-as-code.md)
- [CI/CD pipelines: build once, promote artifacts, environment parity](cicd-pipelines.md)
- [Deployment strategies: rolling, blue/green, canary, progressive delivery with flags](deployment-strategies.md)
- [Ephemeral preview environments and seeded test data](preview-environments.md)
- [Secrets in CI, OIDC-based cloud auth, least-privilege pipelines](ci-secrets-and-oidc.md)
- [Cost engineering: egress charges, storage tiers, right-sizing, the cost of idle capacity](cost-engineering.md)

> `managed-databases.md` covers hosting and operating a single-primary relational database; databases that spread
> writes or storage across nodes to scale are `distributed-sql.md` (Aurora appears in both, from these two
> angles). See [Phase 10 — Distributed SQL](../10-scaling/distributed-sql.md).

> `managed-databases.md` covers which backup and recovery features a managed offering includes and what they
> cost; backup strategy and restore testing, whoever runs the database, is `backups.md`. See
> [Phase 7 — Backups](../07-reliability-and-operations/backups.md).

> `deployment-strategies.md` covers rollout mechanics (canary, blue/green); flags as a code-design tool, and their lifecycle, are
> [Phase 1 — Feature flags as an architectural tool](../01-architecture/feature-flags.md).

> `cicd-pipelines.md` covers the pipeline that runs migrations; `migrations-in-cicd.md` covers ordering migrations
> against deploys, and rollback. See [Phase 2 — Running migrations in
> CI/CD](../02-data/schema-evolution/migrations-in-cicd.md).

> `deployment-strategies.md` covers how the new code rolls out; `zero-downtime-migrations.md` covers schema
> changes that old and new code both survive. See [Phase 2 — Zero-downtime schema
> changes](../02-data/schema-evolution/zero-downtime-migrations.md).

> `managed-databases.md` covers buying a database as a managed service; `document-stores.md` covers modeling
> for a document store. See [Phase 2 — Document stores](../02-data/beyond-relational/document-stores.md).

> `load-balancers-and-proxies.md` covers the service mesh as infrastructure that can carry service identity; workload identity and authentication between services is [Phase 3 — Service-to-service auth](../03-security/authorization/service-to-service-auth.md).

> `cloud-networking.md` covers egress control in the network; allowlists and DNS rebinding in the application are [Phase 3 — SSRF](../03-security/application-vulnerabilities/ssrf.md).

> `ci-secrets-and-oidc.md` covers secrets in CI, and OIDC federation for pipelines; where application secrets live and how they reach the running process is [Phase 3 — Secrets management](../03-security/data-protection-and-operations/secrets-management.md).

> `image-hygiene.md` covers building small, reproducible images; runtime restrictions as a security control (non-root, read-only filesystem, dropped capabilities) are [Phase 3 — Container and runtime hardening](../03-security/data-protection-and-operations/container-hardening.md).
