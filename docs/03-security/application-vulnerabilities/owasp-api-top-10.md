---
title: OWASP API Security Top 10, worked through with concrete examples
phase: 03-security
section: application-vulnerabilities
status: learning
updated: 2026-12-19
---

## What it is

The OWASP API Security Top 10 (2023 edition) names ten categories of API risk. It calls itself "a
forward-looking awareness document", and its section on risks says: "Since this edition is not
data-driven, prevalence results from a consensus among the team members." It is a checklist of
classes to look for, ranked by judgement, not a standard to comply with or a measured frequency.

Each category gets a content-service example; owned categories get a link, the other five the depth.

| Category (2023) | Content-service example | Covered in |
|---|---|---|
| API1 Broken Object Level Authorization | a reader fetches `GET /articles/7`, another tenant's draft | [Broken object-level authorization](../authorization/broken-object-level-authorization.md) |
| API2 Broken Authentication | reset tokens guessable, JWTs accepted with `alg: none` | Part A, below |
| API3 Broken Object Property Level Authorization | an author sends `"status": "published"` | [Mass assignment](mass-assignment.md) |
| API4 Unrestricted Resource Consumption | `?limit=1000000`, a search that scans every row, imports without a quota | here |
| API5 Broken Function Level Authorization | an author reaches the editor's publish route | [Enforcement points](../authorization/enforcement-points.md) |
| API6 Unrestricted Access to Sensitive Business Flows | bot accounts inflating the reads authors are paid for | here |
| API7 Server Side Request Forgery | `POST /articles/import` with a metadata URL | [SSRF](ssrf.md) |
| API8 Security Misconfiguration | stack traces in 500s, schema UI on in production | here; [CORS](cors.md), [XSS](xss-backend-perspective.md), [Security headers](../data-protection-and-operations/security-headers.md) |
| API9 Improper Inventory Management | `/v1/articles/:id` still served without the new checks | here |
| API10 Unsafe Consumption of APIs | a translation provider's redirect or response trusted | here |

**API2** includes "Permits credential stuffing"; Part A owns it: [Password
storage](../authentication/password-storage.md), [JWTs](../authentication/jwt-correctly.md), [Account
lifecycle](../authentication/account-lifecycle-security.md),
[MFA](../authentication/mfa-and-passkeys.md), [Service-to-service
auth](../authorization/service-to-service-auth.md), and against stuffing, [Rate
limiting](../data-protection-and-operations/rate-limiting-as-security.md).

The 2023 list has no injection category (the 2019 list's API8 was Injection); APIs still have it, and
[Injection](injection.md), [Insecure deserialization](insecure-deserialization.md) and [Timing
attacks](timing-attacks.md) cover what the list leaves out.

**API4, Unrestricted Resource Consumption.** "An API is vulnerable if at least one of the following
limits is missing or set inappropriately": OWASP lists execution timeouts, memory, file descriptors,
processes, upload size, operations per request, "Number of records per page", and "Third-party service
providers' spending limit". In the content service: the page size of `GET /articles` (`limit`; [Phase 5 —
Pagination](../../05-api-design/pagination.md)); the cost of its `q` search (an unindexed `strpos` reads
every row when nothing matches; `statement_timeout` is in [Phase 2 — Long
transactions](../../02-data/transactions-and-concurrency/long-transactions.md)); body and upload size,
capped per route above the largest valid body in bytes (100 KiB fits [CSRF](csrf.md)'s email change, not
a 100,000-code-point article `body` from [Mass assignment](mass-assignment.md): 400 KB in UTF-8, 1.2 MB
`\u`-escaped), and decompression bombs ([Path traversal and uploads](path-traversal-and-uploads.md));
operations per request ([Phase 5 — GraphQL in production](../../05-api-design/graphql-in-production.md));
and paid work: each `POST /articles/import` costs an outbound fetch and an image conversion. Rate
limiting (above) throttles; these limits hold at any rate.

**API6, Unrestricted Access to Sensitive Business Flows.** A flow that is correct when used by people
and harmful when automated: "buying a ticket, or posting a comment … without compensating for how the
functionality could harm the business if used excessively in an automated manner. This doesn't
necessarily come from implementation bugs." In the content service, authors are paid per distinct
reader. The defence is a business rule about *which* reads count (not the author's, not a co-author's,
one per account, only from verified accounts older than 30 days), plus OWASP's engineering layer:
"Device fingerprinting", "Human detection", "Non-human patterns".

**API8, Security Misconfiguration** beyond CORS and headers: "Error messages include stack traces, or
expose other sensitive information", "Unnecessary features are enabled", "Transport Layer Security
(TLS) is missing", "Security or cache control directives are not sent to clients". The OWASP Error
Handling Cheat Sheet: "a generic response is returned by the application but the error details are
logged server side for investigation, and not returned to the user." (The body's shape is [Phase 1 —
Error taxonomy for APIs](../../01-architecture/api-error-taxonomy.md).) Defaults differ by framework;
observed with a route that throws an error whose message holds a (fake) connection string:

| App | 500 body | `/docs`, `/openapi.json` |
|---|---|---|
| FastAPI 0.168.3, defaults | `Internal Server Error`, `text/plain` | 200, 200 |
| FastAPI, `debug=True` | traceback including the connection string | 200, 200 |
| Express 5.3.0, `NODE_ENV` unset | HTML stack trace including the connection string; `X-Powered-By: Express` | 404, 404 |
| Express, `NODE_ENV=production` | `Internal Server Error`, HTML; `X-Powered-By: Express` | 404, 404 |
| Both, hardened as below | `{"error": "internal", "id": …}`, no `X-Powered-By` | 404, 404 |

Client errors, hardened as below, got the same answer in both runtimes and echoed nothing: malformed
JSON 400 `{"error": "bad request", "id": …}`; a wrong type or unknown field in the body, or a `limit`
failing `search`'s check, 422 `{"error": "invalid input", "id": …}`. Unhardened, FastAPI's 422 for that
body listed each field's `"input"`, echoing what was sent; Express sent HTML stack traces.

**API9, Improper Inventory Management.** Not knowing what is deployed: "There is no retirement plan for
each API version", "The host's inventory is missing or outdated". OWASP's first scenario is a beta host
running the same API without the rate limit that guarded production. In the content service: `/v1`
routes kept for one partner after `/v2` added the tenant check, a staging host with a copy of
production data, a debug route. The defence is an inventory of hosts and versions with owners and
retirement dates ([Phase 5 — Versioning](../../05-api-design/api-versioning.md) covers deprecation),
production data only on hosts treated as production, and a test that fails when the code serves a route
the inventory does not list. OWASP also says "Make API documentation available only to those authorized
to use the API"; FastAPI serves `/docs` and `/openapi.json` unless told not to.

**API10, Unsafe Consumption of APIs.** "Developers tend to trust data received from third-party APIs more
than user input." The checks are those applied to a request: TLS, a timeout ([Phase 7 —
Timeouts](../../07-reliability-and-operations/timeouts-and-deadlines.md)), a size cap, a parse into a
strict type, and no blind redirects. OWASP's second scenario is a provider answering
`308 Permanent Redirect` to the attacker, and the client re-sending the user's data. Against a local fake
provider whose 308 pointed at a local sink: httpx 0.29.0 by default returned the 308 and sent nothing on;
with `follow_redirects=True`, and Node's `fetch` by default, the `POST` body arrived at the sink. Data
from the provider then goes on as untrusted input: parameters in SQL ([Injection](injection.md)'s
second-order case), escaping in HTML, and the [SSRF](ssrf.md) checks for any URL it contains.

## Why it exists (what came before)

The API list sits beside OWASP's web-application Top 10 ("It does not replace other TOP 10's") and
ranks the risks that dominate when clients are single-page apps, mobile apps and other services: object
ids in every URL, whole objects serialised to JSON, calls out to other APIs. The 2023 edition came
"exactly four years after its first release"; "no data was contributed" to its call for data.

## Smallest example

Python (psycopg 3.3.10, httpx 0.29.0, Pydantic 2.14.4, FastAPI 0.168.3; PostgreSQL 18.7):

```python
import asyncio
import logging
import re
import secrets
from collections.abc import Sequence
from typing import Any

import httpx
import psycopg
from fastapi import FastAPI, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from fastapi.routing import iter_route_contexts
from pydantic import BaseModel, ConfigDict, Field
from starlette.routing import BaseRoute, Mount

log = logging.getLogger("api")
LIMIT = re.compile(r"[1-9][0-9]{0,2}")
PARTNER = "http://127.0.0.1:8341/translate"  # the translation provider; https in production
class BadInput(Exception): ...    # 422
class OverQuota(Exception): ...   # 429
class PartnerError(Exception): ...  # 502

# API4: a bounded page, a bounded query, a quota checked before paid work
def search(conn: psycopg.Connection[Any], tenant_id: int, q: str, limit: str | None) -> list[Any]:
    # conn: autocommit=True, options="-c statement_timeout=500"; QueryCanceled (57014): 503
    if len(q) > 200 or (limit is not None and not (LIMIT.fullmatch(limit) and int(limit) <= 100)):
        raise BadInput("q: at most 200 characters; limit: 1 to 100")
    return conn.execute("""SELECT id::text, title FROM articles WHERE tenant_id = %s AND status = 'published'
        AND strpos(lower(body), lower(%s)) > 0 ORDER BY articles.id LIMIT %s""", (tenant_id, q, int(limit or 20))).fetchall()

def charge_import(conn: psycopg.Connection[Any], tenant_id: int) -> None:
    # autocommit: the charge commits, and the row lock is released, before the paid work starts
    row = conn.execute("""INSERT INTO import_usage (tenant_id, day, n) VALUES (%s, current_date, 1)
        ON CONFLICT (tenant_id, day) DO UPDATE SET n = import_usage.n + 1 RETURNING n""", (tenant_id,)).fetchone()
    if row is None or row[0] > 50:
        raise OverQuota

# API10: the provider's answer is input; its redirects are not followed
class Translation(BaseModel):
    model_config = ConfigDict(extra="ignore", strict=True)
    language: str = Field(pattern=r"^[a-z]{2}$")
    text: str = Field(max_length=100_000)

async def translate(text: str) -> Translation:
    async with asyncio.timeout(5), httpx.AsyncClient(follow_redirects=False) as client:
        async with client.stream("POST", PARTNER, json={"text": text, "to": "de"}) as r:
            body = bytearray()
            async for chunk in r.aiter_bytes():
                body += chunk
                if len(body) > 500_000:
                    raise PartnerError("response too large")
    if r.status_code != 200:
        raise PartnerError(f"status {r.status_code}")
    try:
        return Translation.model_validate_json(bytes(body))
    except ValueError as e:
        raise PartnerError("invalid response") from e

# API8: no stack traces, debug pages or echoed input; API9: no public schema UI, and an inventory test
app = FastAPI(debug=False, docs_url=None, redoc_url=None, openapi_url=None)

@app.exception_handler(RequestValidationError)
@app.exception_handler(BadInput)
async def bad_request(request: Request, exc: Exception) -> JSONResponse:
    bad_json = isinstance(exc, RequestValidationError) and any(e["type"] == "json_invalid" for e in exc.errors())
    return JSONResponse({"error": "bad request" if bad_json else "invalid input", "id": secrets.token_hex(8)},
                        status_code=400 if bad_json else 422)

@app.exception_handler(Exception)
async def unexpected(request: Request, exc: Exception) -> JSONResponse:
    error_id = secrets.token_hex(8)
    log.error("unhandled error %s", error_id, exc_info=exc)
    return JSONResponse({"error": "internal", "id": error_id}, status_code=500)

def served_routes(routes: Sequence[BaseRoute], prefix: str = "") -> set[str]:
    out: set[str] = set()
    for r in iter_route_contexts(routes):  # flattens included routers
        path = prefix + (r.path or "")
        if isinstance(r.route, Mount):  # a mounted app: walk it, or list it as opaque
            out |= served_routes(r.route.routes, path) or {f"MOUNT {path}"}
        else:
            out |= {f"{m} {path}" for m in r.methods or ("WS",)}
    return out
```

TypeScript (pg 8.23.1, `fetch` in Node 24.24.0, Zod 4.6.7, Express 5.3.0):

```typescript
import { randomBytes } from "node:crypto";
import type { ErrorRequestHandler, Express, RequestHandler } from "express";
import type pg from "pg";
import { z } from "zod";

const LIMIT = /^[1-9][0-9]{0,2}$/;
const PARTNER = "http://127.0.0.1:8341/translate"; // the translation provider; https in production
export class BadInput extends Error {}     // 422
export class OverQuota extends Error {}    // 429
export class PartnerError extends Error {} // 502

// API4: a bounded page, a bounded query, a quota checked before paid work
export async function search(pool: pg.Pool, tenantId: number, q: string, limit: string | undefined) {
  // pool created with { statement_timeout: 500 }; error code 57014: 503
  if ([...q].length > 200 || (limit !== undefined && !(LIMIT.test(limit) && Number(limit) <= 100)))
    throw new BadInput("q: at most 200 characters; limit: 1 to 100");
  return (await pool.query(`SELECT id::text, title FROM articles WHERE tenant_id = $1 AND status = 'published'
    AND strpos(lower(body), lower($2)) > 0 ORDER BY articles.id LIMIT $3`, [tenantId, q, Number(limit ?? 20)])).rows;
}

export async function chargeImport(pool: pg.Pool, tenantId: number) {
  const { rows: [row] } = await pool.query<{ n: number }>(`INSERT INTO import_usage (tenant_id, day, n)
    VALUES ($1, current_date, 1) ON CONFLICT (tenant_id, day) DO UPDATE SET n = import_usage.n + 1 RETURNING n`, [tenantId]);
  if (row === undefined || row.n > 50) throw new OverQuota();
}

// API10: the provider's answer is input; its redirects are not followed
const Translation = z.object({ language: z.string().regex(/^[a-z]{2}$/),
  text: z.string().refine((s) => s.isWellFormed() && [...s].length <= 100_000) });

export async function translate(text: string) {
  const r = await fetch(PARTNER, { method: "POST", redirect: "manual", signal: AbortSignal.timeout(5_000),
    headers: { "content-type": "application/json" }, body: JSON.stringify({ text, to: "de" }) });
  const chunks: Uint8Array[] = [];
  let size = 0;
  for await (const chunk of r.body ?? []) {
    chunks.push(chunk);
    if ((size += chunk.length) > 500_000) throw new PartnerError("response too large");
  }
  if (r.status !== 200) throw new PartnerError(`status ${r.status}`);
  try {
    return Translation.parse(JSON.parse(new TextDecoder("utf-8", { fatal: true }).decode(Buffer.concat(chunks))));
  } catch (e) {
    throw new PartnerError("invalid response", { cause: e });
  }
}

// API8: no stack traces, banner or echoed input (call after the routes); API9: an inventory test
export function harden(app: Express) {
  app.disable("x-powered-by");
  const unexpected: ErrorRequestHandler = (err, req, res, next) => {
    const invalid = err instanceof BadInput || err instanceof z.ZodError;
    const status = invalid ? 422 : Number.isInteger(err?.status) && err.status >= 400 && err.status < 500 ? err.status : 500;
    const errorId = randomBytes(8).toString("hex");
    if (status === 500) console.error(`unhandled error ${errorId}`, err);
    res.status(status).json({ error: status === 500 ? "internal" : invalid ? "invalid input" : "bad request", id: errorId });
  };
  const notFound: RequestHandler = (_req, res) => void res.status(404).json({ detail: "Not Found" }); // as FastAPI
  app.use(notFound, unexpected);
}

type Layer = { rawPath: unknown; name: string; handle: { stack?: Layer[] };
  route?: { path: string; methods: Record<string, boolean> } };

export function servedRoutes(app: Express): Set<string> {
  const walk = (stack: Layer[], prefix: string): string[] => stack.flatMap((layer) => {
    const path = prefix + (layer.rawPath === "/" ? "" : String(layer.rawPath));
    if (layer.route) return Object.keys(layer.route.methods).map((m) => `${m.toUpperCase()} ${prefix}${layer.route!.path}`);
    if (layer.handle.stack) return walk(layer.handle.stack, path); // a mounted express.Router()
    return layer.name === "mounted_app" ? [`MOUNT ${path}`] : []; // a sub-app: opaque from here
  });
  return new Set(walk(app.router.stack as unknown as Layer[], ""));
}
```

API6 is a rule in SQL, run from both runtimes with the reader and article as parameters:

```sql
INSERT INTO paid_reads (reader_id, article_id)  -- primary key (reader_id, article_id)
SELECT r.id, a.id FROM accounts r JOIN articles a ON a.tenant_id = r.tenant_id
WHERE r.id = $1 AND a.id = $2 AND a.status = 'published'
  AND r.email_verified AND r.created_at < now() - interval '30 days'
  AND r.id <> a.author_id AND r.id <> ALL (a.coauthors)
ON CONFLICT DO NOTHING;
```

Observed, the same in both runtimes unless one is named:

- **API4.** `limit` 1, 100 or absent returned that many rows (20 by default); `101`, `0`, `01`, `1e2`,
  `-1`, `" 1"`, `"1 "`, `"100\n"`, `abc`, empty and Arabic-Indic `١٠` were 422; so were 201 characters or
  201 emoji in `q`. With 400,000 published rows, a search for a word in every row returned 20 rows; a
  word in none took 3.53 s without the timeout and was cancelled at 0.50 s with it (SQLSTATE 57014), and
  the connection stayed usable. A 200-character `q` hit the same timeout; so did tenant 2's one-match
  search, once, in Python on a just-started database (cause not established; the rerun and Node returned
  the row). With psycopg's default `autocommit=False`, the cancelled connection failed every statement
  (`InFailedSqlTransaction`) until a rollback, and an uncommitted charge held the row lock (a second
  charge hit `lock_timeout`). Sixty sequential imports: 50 charged, 10 refused; 100 at once from 20
  workers: exactly 50 admitted, because the count is incremented and read in one statement.
- **API6.** One established reader reading article 2 five times: counted once. Two hundred verified
  accounts created that day: none counted. An unverified account, the author, a co-author, a draft,
  another tenant's article and an unknown reader: none.
- **API9.** With `/v1` on its own router (the forgotten `GET /v1/articles/{id}`, a nested
  `POST /v1/admin/reindex`), a `GET /boom` debug route and mounted sub-apps, both walkers flagged all three
  routes. FastAPI walked into a mounted FastAPI app and listed a raw ASGI mount as `MOUNT /legacy`;
  Express listed its sub-app as `MOUNT /internal`. The first version, reading only the app's own
  routes, missed the sub-routers in both.
- **API10.** A valid answer parsed, unknown keys (`html`, `admin`) dropped; a duplicate key: last
  wins. A 308, a 500, HTML, 10 MB, a 10 s drip (cut at 5 s), `text` as a number or 100,001 characters,
  `language` `DE` or `"de\n"`, a lone surrogate, invalid UTF-8: all errors; the sink got nothing.

## Tradeoffs & when it's wrong

**Reject an over-limit page size, or clamp it.** Clamping keeps careless clients working; rejecting
tells them before they miss rows. This topic rejects, for clients that paginate anyway.

**A statement timeout, or an index.** The timeout bounds every query, including ones nobody predicted,
but fails honest searches that happen to be slow; only an index (full-text or trigram) makes the
rare-word search cheap. Both: the index for expected queries, the timeout for the rest.

**Friction on a business flow.** Account age, verification and human checks cut fake reads, and real
ones: a reader's first month counts for nothing. The thresholds are business decisions; OWASP notes the
risk "might change between industries and businesses".

**Following a provider's redirects.** Some redirect legitimately (a moved endpoint). Then follow only
to allowlisted hosts, re-checking each hop as [SSRF](ssrf.md) does; never everywhere with the body.

## Failure modes & operational cost

- **A limit on one path only.** The page size capped on `GET /articles` and not on an export, a
  GraphQL field or a batch endpoint.
- **A quota checked, then charged.** `SELECT count(*)` followed by an insert can admit more than the
  limit when two requests interleave (not run here); the single upsert above held at 50.
- **An inventory kept by hand.** It goes stale. The route test above catches routes the code
  registers, on sub-routers too, and flags mounts it cannot see into; not routes added at run time,
  other services, or forgotten hosts, which need the deployment system's list.

Running cost: a test per limit; thresholds and someone watching the counts; an owner per host.

## Open questions / to verify

Checked (Python 3.14.8, Node 24.24.0, mypy 2.5.0 and TypeScript 7.1.2 `--strict`, versions above,
PostgreSQL 18.7): every observed result above, against local servers and a fake provider. Read
2026-12-19: OWASP API Security Top 10 2023 (list, release notes, risks section, and API2, 4, 6, 8, 9 and
10, quoted), the 2019 list, and the OWASP Error Handling Cheat Sheet (commit 2026-11-10).

Not checked:

- Behaviour behind a reverse proxy or gateway, which may add its own limits, error pages and headers.
- The walkers use undocumented internals (`fastapi.routing.iter_route_contexts` in FastAPI 0.168.3;
  `layer.rawPath` and the `mounted_app` name in Express 5.3.0's router 2.3.0); an upgrade may break them.
- How well account age and verification separate bots from readers in practice.

## Sources

- [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [OWASP API Security Top 10 (2023) — Release notes](https://owasp.org/API-Security/editions/2023/en/0x04-release-notes/)
- [OWASP API Security Top 10 (2023) — API Security Risks](https://owasp.org/API-Security/editions/2023/en/0x10-api-security-risks/)
- [API2:2023 Broken Authentication](https://owasp.org/API-Security/editions/2023/en/0xa2-broken-authentication/)
- [API4:2023 Unrestricted Resource Consumption](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/)
- [API6:2023 Unrestricted Access to Sensitive Business Flows](https://owasp.org/API-Security/editions/2023/en/0xa6-unrestricted-access-to-sensitive-business-flows/)
- [API8:2023 Security Misconfiguration](https://owasp.org/API-Security/editions/2023/en/0xa8-security-misconfiguration/)
- [API9:2023 Improper Inventory Management](https://owasp.org/API-Security/editions/2023/en/0xa9-improper-inventory-management/)
- [API10:2023 Unsafe Consumption of APIs](https://owasp.org/API-Security/editions/2023/en/0xaa-unsafe-consumption-of-apis/)
- [OWASP — Error Handling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Error_Handling_Cheat_Sheet.html)
- [OWASP API Security Top 10 (2019)](https://owasp.org/API-Security/editions/2019/en/0x11-t10/)
