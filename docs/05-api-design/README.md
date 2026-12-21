# Phase 5 — API Design and Contracts

Resources, pagination, versioning, realtime, and webhooks.

Files are created when the topic is studied — see [CLAUDE.md](../../CLAUDE.md).

- [Resource modeling, URL design, and Richardson maturity levels](resource-modeling.md)
- [Pagination: offset vs keyset/cursor, stable ordering, total counts](pagination.md)
- [Filtering, sorting, sparse fieldsets, expansion — without reinventing GraphQL badly](filtering-and-field-selection.md)
- [Versioning strategies: URL, header, media type; deprecation policy and sunset headers](api-versioning.md)
- [Idempotency for unsafe methods; idempotency keys end-to-end](api-idempotency.md)
- [Bulk and batch endpoints; partial success semantics](bulk-endpoints.md)
- [Long-running operations: 202 + status resource, polling vs callbacks](long-running-operations.md)
- [OpenAPI-first design, codegen for clients and servers, contract testing (Pact)](openapi-first-design.md)
- [Framework comparison: FastAPI, Litestar, Django REST vs Express, Fastify, NestJS, Hono](framework-comparison.md)
- [GraphQL: schema design, resolvers, N+1 and DataLoader, pagination conventions](graphql-basics.md)
- [GraphQL in production: depth/complexity limits, persisted queries, caching difficulties, federation](graphql-in-production.md)
- [gRPC and Protobuf: streaming modes, schema evolution, when RPC beats REST](grpc-and-protobuf.md)
- [tRPC and type-safe RPC in a TypeScript monorepo](trpc-and-type-safe-rpc.md)
- [Realtime: polling vs long polling vs SSE vs WebSockets — tradeoffs and scaling each](realtime-transports.md)
- [WebSocket production concerns: auth, heartbeats, reconnection, fan-out via pub/sub, backpressure](websockets-in-production.md)
- [Webhooks you _send_: signing (HMAC), retries, ordering, replay protection, subscriber management](sending-webhooks.md)
- [Webhooks you _receive_: verification, idempotency, fast-ack + async processing](receiving-webhooks.md)
- [File handling: presigned URLs, multipart and resumable uploads, streaming, content validation](file-uploads-and-downloads.md)
- [API gateways: routing, auth offload, rate limiting, request transformation](api-gateways.md)
- [BFF pattern — where your frontend experience gives you an edge](bff-pattern.md)

> `api-idempotency.md` covers the request-handling contract; the storage-side
> treatment lives in [Phase 2 — Idempotency keys](../02-data/modeling-patterns/idempotency-keys.md).

> `graphql-basics.md` covers resolver-level N+1 and DataLoader; the storage shape those resolvers read from is
> `jsonb-vs-normalized-columns.md`. See
> [Phase 2 — Documents in a relational database](../02-data/modeling-patterns/jsonb-vs-normalized-columns.md).

> `openapi-first-design.md` covers designing the contract; verifying it between services is
> [Phase 9 — Contract testing between services](../09-testing-and-quality/contract-testing.md).

> `graphql-basics.md` also links the other two N+1 topics: the problem and ORM-level fixes are
> [Phase 2 — The N+1 problem](../02-data/orms-and-access-layers/n-plus-one.md), and N+1 as a checklist item is
> [Phase 4 — Common wins](../04-caching-and-performance/common-performance-wins.md).

> `grpc-and-protobuf.md` covers applying schema-evolution rules to a live RPC API; the compatibility rules across formats are
> [Phase 0 — Serialization formats](../00-mental-models/serialization-formats.md).

> `api-idempotency.md` covers making an unsafe method idempotent with keys; what the HTTP spec says idempotent means is
> [Phase 0 — HTTP semantics in depth](../00-mental-models/http-semantics.md).

> `file-uploads-and-downloads.md` covers the upload and download API (presigned URLs, multipart);
> `object-storage.md` covers S3 semantics, consistency, lifecycle and storage classes. See [Phase 2 — Object
> storage](../02-data/beyond-relational/object-storage.md).

> `api-gateways.md` covers what a gateway can offload (authentication, coarse checks); where authorization must be enforced is [Phase 3 — Enforcement points](../03-security/authorization/enforcement-points.md).

> `graphql-in-production.md` covers GraphQL depth and complexity limits; unrestricted resource consumption as a vulnerability class is [Phase 3 — OWASP API Security Top 10](../03-security/application-vulnerabilities/owasp-api-top-10.md).

> `sending-webhooks.md` covers webhook delivery (signing, retries, ordering); making any server-side fetch of a user-supplied URL safe is [Phase 3 — SSRF](../03-security/application-vulnerabilities/ssrf.md).

> `receiving-webhooks.md` covers verifying a webhook end to end; constant-time comparison is [Phase 3 — Timing attacks and constant-time comparison](../03-security/application-vulnerabilities/timing-attacks.md).

> `file-uploads-and-downloads.md` covers the upload and download API; attacks through file names, archives and content are [Phase 3 — Path traversal, ZIP slip, unrestricted file upload](../03-security/application-vulnerabilities/path-traversal-and-uploads.md).

> `graphql-in-production.md` covers GraphQL's caching difficulties in full; HTTP caching semantics for `GET` resources, and why a `POST` query falls outside them, is [Phase 4 — HTTP caching](../04-caching-and-performance/http-caching.md).

> `graphql-in-production.md` covers persisted queries as a GraphQL feature; what a CDN can cache of a GraphQL API (persisted queries over `GET`) is [Phase 4 — CDN caching](../04-caching-and-performance/cdn-caching.md).
