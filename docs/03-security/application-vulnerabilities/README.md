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

## Section build

**Build:** Add to the content service a sortable, searchable article list; import of an image from a URL; attachments uploaded singly or as a ZIP, and downloaded; and a browser front end on a second local origin that uses the API with cookies. Attack each from a third, cross-site local origin and from a script, and record what got through, what stopped it, and measurements, in a note as you go.

**Exercises:** [OWASP API Security Top 10](owasp-api-top-10.md), [Injection](injection.md), [SSRF](ssrf.md), [CSRF](csrf.md), [XSS from the backend's perspective](xss-backend-perspective.md), [Insecure deserialization](insecure-deserialization.md), [Mass assignment](mass-assignment.md), [Path traversal, ZIP slip, unrestricted file upload](path-traversal-and-uploads.md), [Timing attacks](timing-attacks.md), [CORS](cors.md)

**Done when:** Every string and sort parameter of the list endpoint is tried with injection payloads, none produces a database error or a changed query, and the note records how the sort column reaches the SQL. The import endpoint is pointed at a fake metadata server on `127.0.0.1` directly, through a redirect, through another encoding of its address, and through a name the test's resolver answers first with an allowed address and then with the loopback one, and in every case the fake metadata server's log shows no request. No input reaches `pickle`, an unsafe YAML loader or a recursive merge, and a JSON body or query string containing `__proto__` changes no other object. An attachment named with `../`, an absolute path or a ZIP entry that leaves the target folder causes nothing to be written or read outside the store; an uploaded HTML or SVG file, downloaded in headless Chromium, runs no script; an upload over the size limit is rejected before it is fully read. A form on the cross-site origin, or on a same-site sibling host, cannot change an article with the user's cookie, and the note records which defence stopped it and what happens with that defence removed. The front end reads the API's responses with credentials, the cross-site origin cannot, and a request from an origin the policy rejects receives no CORS headers that allow it. An article body containing a script tag, returned by every endpoint that returns it, runs no script in headless Chromium, and every JSON response carries its content type and `nosniff`. A request that sets `tenant_id`, `author_id` or `status` beyond the caller's rights leaves the stored row unchanged, and no response returns a field the caller may not read. API keys or webhook signatures are compared in constant time, and the note records the timing difference measured, before and after, between a key wrong in its first byte and one wrong in its last. The note walks the OWASP API Security Top 10 (2023 edition) category by category against the service, naming the endpoint checked and the result, with the page-size and body-size limits observed to hold.

**Result:** _Not built yet._
