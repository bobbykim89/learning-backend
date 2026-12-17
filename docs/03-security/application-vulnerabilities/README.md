# Application vulnerabilities

Files are created when the topic is studied — see [CLAUDE.md](../../../CLAUDE.md).

- [OWASP API Security Top 10, worked through with concrete examples](owasp-api-top-10.md)
- [Injection: SQL, NoSQL, command, template, LDAP — parameterization as the fix](injection.md)
- [SSRF: metadata endpoint attacks, allowlists, DNS rebinding](ssrf.md)
- [CSRF: when it applies to APIs, double-submit vs SameSite](csrf.md)
- [XSS from the backend's perspective: content types, sanitization boundaries, `nosniff`](xss-backend-perspective.md)
- [Insecure deserialization: pickle, YAML, prototype pollution](insecure-deserialization.md)
- [Mass assignment / over-posting; explicit allowlists](mass-assignment.md)
- [Path traversal, ZIP slip, unrestricted file upload](path-traversal-and-uploads.md)
- [Timing attacks and constant-time comparison](timing-attacks.md)
- [CORS actually understood: preflight, credentials, why `*` fails, common misconfigurations](cors.md)

> `mass-assignment.md` covers the over-posting attack and explicit allowlists; parsing input into typed values is
> [Phase 1 — Validation at the boundary](../../01-architecture/boundary-validation.md).

> `injection.md` covers the injection attack class across languages; `raw-sql-safely.md` covers building SQL
> safely in code (parameters, typed builders). See [Phase 2 — Dropping to raw SQL
> safely](../../02-data/orms-and-access-layers/raw-sql-safely.md).
