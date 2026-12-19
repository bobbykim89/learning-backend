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

> `owasp-api-top-10.md` covers unrestricted resource consumption as a vulnerability class; GraphQL depth and complexity limits are [Phase 5 — GraphQL in production](../../05-api-design/graphql-in-production.md).

> `ssrf.md` covers making any server-side fetch of a user-supplied URL safe; webhook delivery (signing, retries, ordering) is [Phase 5 — Webhooks you send](../../05-api-design/sending-webhooks.md).

> `ssrf.md` covers allowlists and DNS rebinding in the application; egress control in the network is [Phase 8 — Networking](../../08-infrastructure-and-delivery/cloud-networking.md).

> `timing-attacks.md` covers constant-time comparison; verifying a webhook end to end is [Phase 5 — Webhooks you receive](../../05-api-design/receiving-webhooks.md).

> `path-traversal-and-uploads.md` covers attacks through file names, archives and content; the upload and download API is [Phase 5 — File handling](../../05-api-design/file-uploads-and-downloads.md).

> `insecure-deserialization.md` covers formats whose loading runs code or changes prototypes; formats and their compatibility are [Phase 0 — Serialization formats](../../00-mental-models/serialization-formats.md).

> `csrf.md` covers the attack and its defences, of which `SameSite` is one; the cookie attributes and their scoping are [Cookie security](../authentication/cookie-security.md).

> `xss-backend-perspective.md` covers content types, the sanitization boundary and `nosniff`; the header set as a whole, including CSP and HSTS, is [Security headers](../data-protection-and-operations/security-headers.md).

> `csrf.md` covers forged state-changing requests; what a browser lets another origin read, and why that is no CSRF defence, is [CORS](cors.md).
