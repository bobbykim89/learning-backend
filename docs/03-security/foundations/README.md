# Foundations

Files are created when the topic is studied — see [CLAUDE.md](../../../CLAUDE.md).

- [Threat modeling with STRIDE; trust boundaries; thinking like an attacker](threat-modeling.md)
- [Defense in depth, least privilege, fail-closed, secure defaults](security-principles.md)
- [Authentication vs authorization vs accounting — precise definitions](authn-authz-accounting.md)

> `security-principles.md` covers fail-closed as a security default, and where it must hold; designing partial operation and fallbacks is [Phase 7 — Degraded modes and fallbacks](../../07-reliability-and-operations/degraded-modes.md).

> `authn-authz-accounting.md` covers the definitions, and where each happens in a request; designing the audit record itself is [Audit logging](../data-protection-and-operations/audit-logging.md).

## Section build

**Build:** Take the content service from the Phase 2 builds and threat-model it, then harden one path. The deliverables are a data-flow diagram with its trust boundaries, a STRIDE table, one attempted attack with its before and after, a failure test for the authorization dependency, and a note of the status code each protected route should return.

**Exercises:** [Threat modeling](threat-modeling.md), [Security principles](security-principles.md), [Authentication, authorization, accounting](authn-authz-accounting.md)

**Done when:** A data-flow diagram marks every trust boundary, and a STRIDE table lists at least one threat per boundary crossing, each marked mitigated, accepted (with the reason) or open. One threat from the table is attempted against the running service before and after its mitigation, and both results are recorded. The authorization dependency is made to fail (stopped, or made to time out), and every protected route is shown to deny rather than allow. Each protected route returns 401 or 403 (or 404 where existence is hidden) as the note says it should, checked by a test, and each denial leaves a record of who, what and when.

**Result:** _Not built yet._
