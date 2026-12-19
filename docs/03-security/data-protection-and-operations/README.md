# Data protection and operations

Files are created when the topic is studied — see [CLAUDE.md](../../../CLAUDE.md).

- [Secrets management: Vault, cloud secret managers; never in env files in git](secrets-management.md)
- [Encryption at rest vs in transit vs application-level; envelope encryption, KMS, key rotation](encryption-and-key-management.md)
- [PII handling, data classification, tokenization, log redaction](pii-and-data-classification.md)
- [Rate limiting and abuse prevention as security controls](rate-limiting-as-security.md)
- [Supply chain: lockfiles, integrity hashes, SBOM, `npm audit`/`pip-audit`, Dependabot, typosquatting](supply-chain-security.md)
- [Container and runtime hardening: non-root, read-only FS, minimal images](container-hardening.md)
- [Security headers and HTTPS enforcement (HSTS, CSP as a backend concern)](security-headers.md)
- [Audit logging: what to record, tamper-resistance, retention](audit-logging.md)
- [Compliance orientation: GDPR/CCPA basics, SOC 2 concepts, data residency, right to erasure](compliance-basics.md)
- [Responsible disclosure, CVE monitoring, patch cadence](disclosure-and-patch-cadence.md)

> `rate-limiting-as-security.md` covers the control; the algorithms and their
> distributed coordination live in
> [Phase 10 — Rate limiting algorithms](../../10-scaling/rate-limiting-algorithms.md)
> and [Distributed rate limiting](../../10-scaling/distributed-rate-limiting.md).

> `secrets-management.md` covers where secrets live and how they are delivered; typed config loaded once and failing fast is
> [Phase 1 — Configuration and the 12-factor app](../../01-architecture/configuration-and-12-factor.md).

> `compliance-basics.md` covers when the law requires the data actually gone; `soft-deletes.md` covers the
> modeling tradeoff of hiding rows. See [Phase 2 — Soft
> deletes](../../02-data/modeling-patterns/soft-deletes.md).

> `audit-logging.md` covers security audit logs (what to record, tamper resistance, retention);
> `audit-trails-and-temporal-data.md` covers history tables and temporal data as part of the model. See
> [Phase 2 — Audit trails, history tables, temporal/bitemporal
> data](../../02-data/modeling-patterns/audit-trails-and-temporal-data.md).

> `pii-and-data-classification.md` covers what must never be logged, and redaction; the log pipeline, levels, sampling and cost are [Phase 7 — Structured logging, correlation/request IDs, log levels, sampling, cost control](../../07-reliability-and-operations/logging-in-production.md).

> `audit-logging.md` covers the security audit log; operational logs are [Phase 7 — Structured logging, correlation/request IDs, log levels, sampling, cost control](../../07-reliability-and-operations/logging-in-production.md).

> `secrets-management.md` covers where application secrets live and how they reach the running process; secrets in CI, and OIDC federation for pipelines, are [Phase 8 — Secrets in CI, OIDC-based cloud auth](../../08-infrastructure-and-delivery/ci-secrets-and-oidc.md).

> `encryption-and-key-management.md` covers which layers to encrypt and who holds the keys; how TLS works is [Phase 0 — TLS](../../00-mental-models/tls-fundamentals.md).

> `supply-chain-security.md` covers the integrity and vulnerabilities of dependencies; deciding whether to adopt one is [Phase 11 — Buy vs build, and evaluating vendors and open-source dependencies](../../11-advanced/buy-vs-build.md).

> `container-hardening.md` covers runtime restrictions as a security control (non-root, read-only filesystem, dropped capabilities); building small, reproducible images is [Phase 8 — Image hygiene](../../08-infrastructure-and-delivery/image-hygiene.md).

> `compliance-basics.md` covers data residency as a legal requirement; the architecture that serves it is [Phase 10 — Multi-region](../../10-scaling/multi-region.md).

> `audit-logging.md` covers designing the record itself; the definitions, and where each of authentication, authorization and accounting happens in a request, are [Authentication vs authorization vs accounting](../foundations/authn-authz-accounting.md).

> `rate-limiting-as-security.md` also covers throttling guessing and credential stuffing; enumeration resistance in sign-up, login and reset is [Account lifecycle security](../authentication/account-lifecycle-security.md).

> `security-headers.md` covers the header set as a whole, including CSP and HSTS; content types, the sanitization boundary and `nosniff` are [XSS from the backend's perspective](../application-vulnerabilities/xss-backend-perspective.md).

> `supply-chain-security.md` covers dependency integrity and scanning; the process that responds is [Responsible disclosure, CVE monitoring, patch cadence](disclosure-and-patch-cadence.md).
