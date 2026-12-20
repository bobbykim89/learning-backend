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

> `rate-limiting-as-security.md` covers throttling guessing and credential stuffing; enumeration resistance in sign-up, login and reset is [Account lifecycle security](../authentication/account-lifecycle-security.md).

> `security-headers.md` covers the header set as a whole, including CSP and HSTS; content types, the sanitization boundary and `nosniff` are [XSS from the backend's perspective](../application-vulnerabilities/xss-backend-perspective.md).

> `supply-chain-security.md` covers dependency integrity and scanning; the process that responds is [Responsible disclosure, CVE monitoring, patch cadence](disclosure-and-patch-cadence.md).

## Section build

**Build:** Prepare the content service to run in production. Its database credentials come from a local Vault in dev mode, users' email addresses are encrypted under keys Vault holds, and every state-changing request leaves an audit record. Add an erasure request, login throttling, the security header set, a hardened container image and a dependency pipeline. Then attack and audit it from outside, and record what got through, what stopped it, and measurements, in a note as you go.

**Exercises:** [Secrets management](secrets-management.md), [Encryption and key management](encryption-and-key-management.md), [PII and data classification](pii-and-data-classification.md), [Rate limiting and abuse prevention](rate-limiting-as-security.md), [Supply chain security](supply-chain-security.md), [Container and runtime hardening](container-hardening.md), [Security headers](security-headers.md), [Audit logging](audit-logging.md), [Compliance orientation](compliance-basics.md), [Responsible disclosure and patch cadence](disclosure-and-patch-cadence.md)

**Done when:** No secret appears in the repository or its history, the image layers, `docker inspect`, the process environment or the logs, and when the service's database credential expires it keeps serving with a new one; the note records what happened to the connections that were open. A dump of the database shows no plaintext email address, moving an encrypted value to another row makes it unreadable, and after the key encryption key is rotated every row still decrypts; the note records how many rows had to be rewritten and why. After a test run that sends passwords, tokens, cookies and email addresses in bodies, headers and query strings, and provokes a database error on a duplicate email, a search of every log line finds none of them. Every state-changing request writes its audit record in the same transaction as the change; the application's database role cannot change or delete an audit record; a record edited directly in the database is detected. After an erasure request, the note lists every store that held the user's data and what happened to it there, and the audit log still holds the user's actions under a pseudonymous ID. Guessing at one account from many addresses, and spraying from one address, are both refused past their configured limits, a spoofed `X-Forwarded-For` does not reset either, and a concurrent burst does not exceed them; the note records what stuffing from many addresses, one attempt per account, got through and what would stop it. Every response the application sends carries the header set, and the note lists the responses that reached a client without it. In headless Chromium an injected inline script does not run and a page on another origin cannot frame the service. The container runs as a non-root user that cannot write the application's code, with a read-only root filesystem and all capabilities dropped; the note records what had to change for the service to start. A clean checkout installs exactly the locked versions with integrity checked, a tampered package fails the install, an SBOM is produced, and an advisory scan runs on it. The service serves a `security.txt` that meets RFC 9116, and the note states the patch window for each class of finding (exploited or not, reachable or not, impact) and which dependency updates merge without review.

**Result:** _Not built yet._
