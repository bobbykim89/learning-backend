# Phase 3 — Security: design

Date: 2026-12-18. Owner-approved in conversation.

## Intent

Write Phase 3 (37 topics in five sections) as chapter content for the decision handbook. The conventions are the ones in
CLAUDE.md, [the decision handbook design](2026-12-16-decision-handbook-design.md) and [the Phase 2
design](2026-12-16-phase-2-data-design.md): a `## Section build` at the end of each subsection README and no build in
the phase README, SQL allowed as the smallest example where the concept lives in the database, application code in both
Python and TypeScript.

Security here is treated as a design constraint that shapes each layer, as the phase README says, not as a checklist.
Every topic is written to help with the decision it bears on.

## Decision check

The chapter should help with these decisions. Each maps onto topics that already exist, so no topic is added.

| Decision | Topics |
|---|---|
| Which threats are worth designing against, and where are the trust boundaries? | `threat-modeling`, `security-principles` |
| Fail open or fail closed when a security dependency is down? | `security-principles`, Phase 7 `degraded-modes` |
| 401, 403 or 404 for this request, and what goes in the audit trail? | `authn-authz-accounting`, `broken-object-level-authorization`, `audit-logging` |
| Which password hash, and with what cost settings? | `password-storage` |
| Session cookies or JWTs for this login? | `sessions-vs-jwts`, `cookie-security`, `refresh-tokens`, Phase 10 `session-storage` |
| Where does the browser keep the credential? | `cookie-security`, `sessions-vs-jwts`, `csrf`, `xss-backend-perspective` |
| Symmetric or asymmetric signing for these tokens? | `jwt-correctly`, `service-to-service-auth` |
| How long do access and refresh tokens live, and how is a stolen one stopped? | `refresh-tokens`, `jwt-correctly`, `sessions-vs-jwts` |
| Which OAuth flow fits this client? | `oauth-and-oidc`, `identity-providers` |
| Build login in-house, or delegate it to an identity provider? | `identity-providers`, `oauth-and-oidc`, `password-storage`, `mfa-and-passkeys` |
| Which second factors, and how does an account recover without them? | `mfa-and-passkeys`, `account-lifecycle-security` |
| How much account enumeration to resist, at what cost to sign-up and reset? | `account-lifecycle-security`, `rate-limiting-as-security` |
| RBAC, ABAC or ReBAC? | `authorization-models`, `policy-engines` |
| Where is authorization enforced: middleware, service layer, or the database? | `enforcement-points`, `broken-object-level-authorization`, Phase 2 `multi-tenancy` |
| Policy engine, or authorization in code? | `policy-engines`, `authorization-models` |
| How do services prove who they are to each other? | `service-to-service-auth`, Phase 0 `tls-fundamentals` |
| Does this API need CSRF protection? | `csrf`, `cookie-security`, `cors` |
| What CORS policy does this API need? | `cors`, `csrf` |
| How is a server-side fetch of a user-supplied URL made safe? | `ssrf`, Phase 5 `sending-webhooks` |
| How are user files accepted and stored safely? | `path-traversal-and-uploads`, Phase 5 `file-uploads-and-downloads` |
| Where do secrets live, and how do they reach the process? | `secrets-management`, Phase 1 `configuration-and-12-factor` |
| What to encrypt, at which layer, and who holds the keys? | `encryption-and-key-management`, Phase 0 `tls-fundamentals` |
| What may be logged, and what must never be? | `pii-and-data-classification`, `audit-logging` |
| How fast are dependency vulnerabilities patched, and what is merged automatically? | `supply-chain-security`, `disclosure-and-patch-cadence` |
| Delete, retain or anonymize a user's data on request? | `compliance-basics`, Phase 2 `soft-deletes` |

Where the decision-index wording differs from this table, the plan for each part sets the exact text.

## Overlap check

About 31 topic pairs need scope notes, beyond the eight pairs that earlier phases already noted on both sides. Part A
adds all of them, phase-wide, as Phase 2 Part A did. The table of pairs and boundaries is in the Part A plan.

## Other decisions

- **Decision index heading.** None of the six existing headings fits security decisions. Part A adds
  `## Security and identity` to `docs/decisions.md` and to the heading list in CLAUDE.md. Security questions that are
  already filed under another heading (TLS at the edge, input validation, middleware, config, multi-tenancy, deletion)
  stay where they are; the new heading takes new entries only.
- **Delivery.** Phase 3 ships as four PRs, each with its own plan, written in sequence:
  - A: Foundations and Authentication (12 topics), plus all scope notes and the new heading
  - B: Authorization (5)
  - C: Application vulnerabilities (10)
  - D: Data protection and operations (10)
- **Verification.** As in Phase 2 Part D: throwaway local Docker containers, started with `--rm`, published on
  `127.0.0.1` only, with fake credentials. Likely services are Keycloak for OIDC flows, PostgreSQL for row-level
  security, OPA and OpenFGA for policy engines, and Vault in dev mode for secrets. Browser behaviour (cookie
  attributes, `SameSite`, CORS, WebAuthn with a virtual authenticator) is checked in headless Chromium in the scratchpad
  where it can be, and labelled with the browser and version.
- **Attack demonstrations.** Every Find-the-bug fault that is an attack is reproduced against a local target the task
  started, and shown to fail against the fix. Nothing is sent to a third-party host. SSRF uses a fake metadata server,
  never a real cloud metadata endpoint. No real identity-provider tenant or cloud account is created.
- **Advisory databases.** `pip-audit` and `npm audit` run only on scratch projects, because they send the package list
  to public advisory services.
- **What can't be run here** (hardware authenticators, a real SOC 2 audit, a real cloud KMS) is marked unverified and
  rests on cited documents, not on a described test.
- **Standards drift.** Security guidance changes (NIST SP 800-63B revisions, OAuth 2.1 still a draft, browser cookie
  defaults). A claim about a standard cites its section and the revision read; a claim about a draft says so.

## Non-goals

- No new topics.
- No change to Phase 0–2 topics beyond scope notes.
- No toolchain in the repository.
