---
title: "CORS actually understood: preflight, credentials, why `*` fails, common misconfigurations"
phase: 03-security
section: application-vulnerabilities
status: learning
updated: 2026-12-19
---

## What it is

By default a page may send requests to another origin but not read the answers. RFC 6454 §3.4.2:
"Generally, reading information from another origin is forbidden", while "Sending information to
another origin is permitted". This is the same-origin policy; an origin is scheme, host and port,
and "same-site" is the looser comparison that [Cookie security](../authentication/cookie-security.md)
defines.

Cross-Origin Resource Sharing (CORS) is the API's way to relax the reading half. The Fetch Standard
(§3.3, read 2026-12-19) says it "allows responses to declare they can be shared with other origins".
It never relaxes or restricts sending: a request that needs no preflight is sent whatever the policy,
and stopping its effect is [CSRF](csrf.md)'s job. The OWASP HTML5 Security Cheat Sheet: CORS "does not
prevent the requested data from going to an unauthorized location".

**Simple and preflighted requests.** A request with a CORS-safelisted method (`GET`, `HEAD`, `POST`)
and only CORS-safelisted headers goes straight out (Fetch §2.2.1, §2.2.2; which requests qualify,
observed, is the table in [CSRF](csrf.md)). Anything else, such as `Content-Type: application/json`,
a custom header or `PUT`, is first asked about with an `OPTIONS` *preflight* carrying
`Access-Control-Request-Method` and `Access-Control-Request-Headers`, and no cookies. Only if the
answer allows the origin, method and headers is the real request sent. "Safelisted" is the
standard's word for what browsers allow without asking; it is not the API's allowlist.

**The response headers** (Fetch §3.3.3):

- `Access-Control-Allow-Origin` (ACAO): the requesting origin, `null`, or `*`. One value, not a list.
- `Access-Control-Allow-Credentials: true`: the response may be shared when the request was sent
  with cookies (`credentials: "include"`).
- On the preflight: `Access-Control-Allow-Methods`, `-Allow-Headers`, and `-Max-Age`, the seconds the
  answer may be cached, "5 by default".

**Credentials.** With `credentials: "include"`, ACAO cannot be `*` (Fetch §3.3.5's table). That is
what makes `*` safe for public data: it can never expose a response the browser fetched with the
user's cookies. The Fetch Standard's own advice is that `*` is fine for anything "accessed from a
random device connected to the web using curl and wget", and wrong for resources protected by IP
address or firewall. The dangerous policy is the one that works around the refusal by echoing the
request's `Origin` together with `Access-Control-Allow-Credentials: true`.

**`Vary: Origin`.** When ACAO depends on the request, a cache must not reuse one origin's response
for another. The Fetch Standard ("CORS protocol and HTTP caches") asks for `Vary: Origin` whenever the
policy is more than `*` or one static origin ([Phase 4 — HTTP caching](../../04-caching-and-performance/http-caching.md)).

## Why it exists (what came before)

Browsers enforced the same-origin policy long before APIs were called from other origins, so pages
used workarounds: JSONP (a `<script>` tag that runs the API's response, giving it full trust), proxies
on the page's own origin, and `postMessage` between frames. CORS made the exception explicit and
opt-in, per response. The Fetch Standard (§3.3) gives the reason it must be opt-in: "to prevent
leaking data from responses behind a firewall (intranets)". The JSONP history is from memory.

## Smallest example

The CORS lines of the API in [CSRF](csrf.md): exactly one origin, the front end at
`http://www.shop.localhost:8000`, may read responses, with cookies, for `GET` and `POST` with a JSON
body. Every option is set explicitly, because the libraries' defaults differ.

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

FRONT_END = "http://www.shop.localhost:8000"

app = FastAPI()
app.add_middleware(CORSMiddleware, allow_origins=[FRONT_END], allow_credentials=True,
                   allow_methods=["GET", "POST"], allow_headers=["Content-Type"], max_age=600)
```

```typescript
import cors from "cors";
import express from "express";

const FRONT_END = "http://www.shop.localhost:8000";

export const app = express();
app.use(cors({ origin: [FRONT_END], credentials: true, methods: ["GET", "POST"],
  allowedHeaders: ["Content-Type"], maxAge: 600 }));
```

What each sent (FastAPI 0.168.3 on Starlette 1.11.2; Express 5.3.0 with cors 2.8.6):

| Request | FastAPI | Express |
|---|---|---|
| Preflight from `www` | 200; ACAO `www`, credentials, methods `GET, POST`, headers `Accept, Accept-Language, Content-Language, Content-Type`, max-age 600 | 204; the same, headers `Content-Type` |
| Preflight from `blog.shop.localhost` | 400, no ACAO | 204, no ACAO |
| Preflight for `PUT` or header `X-Foo` from `www` | 400; methods and headers as above | 204; the same lists |
| Real request from `www` | ACAO `www`, credentials, `Vary: Origin` | the same |
| From `blog`, or with no `Origin` | no ACAO, `Vary: Origin` | the same |

Both refuse the same requests, in different ways: Starlette answers 400, the `cors` package answers
204 and leaves the refusal to the browser, which compares the lists with what it asked for. In
headless Chromium 159.0.8154.6, `www`'s calls worked, and preflighted requests from `blog` and
`evil.localhost` were never sent (the runs in [CSRF](csrf.md)).

**The misconfigurations, run.** A lab API allowed credentials and answered `/account` with the
victim's email if their cookie came, 401 if not. Read from pages on each origin, with the session
cookie `SameSite=Lax`, then `SameSite=None; Secure`:

| Policy | Read from `blog` (same-site) | From another site, `Lax` cookie | From another site, `None` cookie |
|---|---|---|---|
| Exact `www` | refused | refused | refused |
| Reflect any `Origin` | email | 401 (no cookie sent) | email |
| `*` with credentials | refused | refused | refused |
| `www` or `null` | refused | sandboxed iframe: 401 | sandboxed iframe: email |
| `origin.endsWith("shop.localhost:8000")` | email | `evilshop.localhost`: 401 | `evilshop.localhost`: email |
| Unanchored `/http:\/\/www\.shop\.localhost/` | refused | `www.shop.localhost.evil.localhost`: 401 | the same: email |
| Any subdomain, `^http://[a-z0-9-]+\.shop\.localhost:8000$` | email | refused | refused |

So with `Lax` cookies a loose policy leaks to every same-site host at once; with `None`, which a
front end on another site needs, it leaks to the whole web. `*` without credentials was readable from
everywhere and carried no cookie (401). A response with ACAO twice, as when the application and a
gateway both add CORS, was refused even from `www`.

**The libraries' own defaults.** Starlette with `allow_origins=["*"]` and `allow_credentials=True`
echoed `http://evil.localhost:8000` with credentials: the reflect row above. The `cors` package with
`origin: "*", credentials: true` sent `*`, which the browser refuses, and `origin: true` reflected.
For patterns, Starlette's `allow_origin_regex` uses `fullmatch`, so it refused
`www.shop.localhost.evil.localhost` for an unanchored pattern; the `cors` package calls `RegExp.test`
and accepted it.

**Caching.** With no `Access-Control-Max-Age`, two preflighted `POST`s 1 s apart caused one preflight
and 6 s apart two, matching the 5 s default; `600` gave one, `0` two. The preflight cache was keyed by
URL: the same path with another query string was preflighted again. A response cacheable for 600 s
without `Vary` was fetched by `www`, then served from the browser cache to `admin.shop.localhost`,
which the policy also allowed, and refused there because ACAO named `www`; a top-level navigation to
the URL followed by `www`'s `fetch` failed the same way. With `Vary: Origin` both worked.

**`RACE`: a cached preflight.** The policy allowed `www`, `www` sent a preflighted `POST` (preflight
cached for 600 s), the policy then dropped `www`, and `www` sent the same `POST` again. The second
request went out with its cookie and no new preflight; only its response was unreadable. Changing the
CORS policy does not stop requests for up to `Max-Age`; the server's own `Origin` check does.

### Find the bug

The shop's checkout also runs inside partner stores' pages, so the session cookie is
`SameSite=None; Secure`. The API lets its two front ends read responses:

```typescript
import cookieParser from "cookie-parser";
import cors from "cors";
import express from "express";
import { sessionUser } from "./sessions.js";

const FRONT_ENDS = /^http:\/\/(www|admin).shop.localhost:8000$/;
const emails = new Map([["ana", "ana@shop.example"]]);

export const app = express();
app.use(cors({ origin: FRONT_ENDS, credentials: true, methods: ["GET", "POST"],
  allowedHeaders: ["Content-Type"], maxAge: 600 }));
app.use(cookieParser());

app.get("/account", (req, res) => {
  const sid: unknown = req.cookies["__Host-sid"];
  const userId = typeof sid === "string" ? sessionUser(sid) : undefined;
  if (userId === undefined) return void res.status(401).json({ detail: "Unauthorized" });
  res.json({ user: userId, email: emails.get(userId) });
});
```

<details><summary>Answer</summary>

The dots are not escaped. In a regular expression `.` matches any character, so
`(www|admin).shop.localhost` also matches `www-shop.localhost` or `wwwxshop.localhost`, names anyone
can register under the real domain's suffix (`www-shop.example`). The anchors are right, which is
why the pattern looks safe. Reproduced in headless Chromium 159.0.8154.6 on Express 5.3.0 with cors
2.8.6: pages on `www-shop.localhost`, `wwwxshop.localhost` and `admin-shop.localhost`, all cross-site,
read `{"user":"ana","email":"ana@shop.example"}` with the victim's cookie.
`www.shop.localhost.evil.localhost`, `blog.shop.localhost` and `evil.localhost` were refused.

Fix: escape them. A list of exact origins, as in the example above, avoids patterns altogether.

```typescript
const FRONT_ENDS = /^http:\/\/(www|admin)\.shop\.localhost:8000$/;
```

With it, `www` and `admin` still read `/account`; the other six origins got a CORS error.
Starlette's `allow_origin_regex` has the same flaw for this pattern: its `fullmatch` anchors, but
does not escape.

</details>

## Tradeoffs & when it's wrong

**CORS, or one origin.** For CORS: the front end and API deploy, scale and cache independently, on
their own hosts. Against: every unsafe call pays a preflight unless cached, the policy is one more
thing to get right, and credentialed CORS across sites needs `SameSite=None` cookies, which browsers'
third-party cookie rules may block. For serving the API under the front end's origin (a reverse
proxy routing `/api` to the API, or a [BFF](../../05-api-design/bff-pattern.md)): no CORS at all,
the session cookie can be `Strict` or `Lax` and host-only, and nothing cross-origin can read
responses. Against: one more hop, and the proxy couples the two deployments.

**Where the policy lives.** In the application: it knows which routes use cookies and which data is
public, so policy can differ per route, and it is tested with the code. In a gateway
([Phase 5 — API gateways](../../05-api-design/api-gateways.md)): one policy for many services and one
place to audit, but it knows nothing about which routes carry credentials, and if the service also
sets CORS the response carries ACAO twice, which the browser refused. At a CDN: it must see `Origin`,
forward it, and include it in the cache key, or the `Vary` problem above happens at scale
([Phase 4 — CDN caching](../../04-caching-and-performance/cdn-caching.md)).

**Exact list, or pattern.** For a list: nothing to get wrong but spelling, and each origin is a
decision. For a pattern: preview deployments and tenant subdomains work without a deploy. Against:
every row of the misconfiguration table is a pattern. Recommendation, this topic's own: a list of
exact origins in configuration, in the application, with `Vary: Origin`; serve from one origin where
the deployment allows it.

### What would change the answer

- **Does a page on another origin call the API from the browser?** If no, send no CORS headers at
  all; the default refuses everything. If yes, allow exactly the origins that do.
- **Does that page need the user's cookies?** If yes, list exact origins, never `*` or a reflected
  `Origin`, and vary on `Origin`. If the data is public and could be fetched with curl, `*` without
  credentials is safe.
- **Is the front end on another site, so the cookie must be `SameSite=None`?** Then any CORS mistake
  is readable from the whole web: list exact origins only, never a pattern, and prefer serving the API
  under the front end's origin so the cookie can stay `Lax`. If the front end is same-site and the
  cookie `Lax`, a mistake reaches only same-site hosts: the exact list still applies, and a pattern
  for your own subdomains is tolerable only if every host under the domain is yours.
- **Is the API trusted because of where it runs** (intranet, `localhost`, a private address)? Then no
  CORS for untrusted origins, and real authentication, since CORS exists to protect exactly these
  responses. If it authenticates every request, network position adds nothing to the decision.
- **Can the front end be served from the API's origin?** Then drop CORS; if not, the list above.

## Failure modes & operational cost

- **Reflection with credentials**, often from a library flag: Starlette's `["*"]` with
  `allow_credentials=True`, or `origin: true`.
- **`OPTIONS` rejected by authentication.** The preflight carries no cookies, so an auth check that
  runs before the CORS handler fails every preflight.
- **Policy changes lag** by `Max-Age` for sending; reads stop at once.
- **Missing `Vary: Origin`** behind a shared cache: one origin's ACAO served to another, which
  breaks rather than leaks when the policy is an exact list.
- **Duplicate headers** when the gateway and the application both add CORS.
- **Cost.** An allowlist per environment, and a preflight round trip per new URL and per `Max-Age`.

## Open questions / to verify

Checked in this session: every observed result above, in headless Chromium 159.0.8154.6
(Playwright 1.66.1, fresh profile per run, local servers only); FastAPI 0.168.3, Starlette 1.11.2,
Express 5.3.0, cors 2.8.6, Python 3.14.8, Node 24.24.0; snippets checked with `mypy --strict` 2.5.0
and `tsc --strict` 7.1.2. Read 2026-12-19: Fetch Standard §2.2, §3.3 and "CORS protocol and HTTP
caches" (Living Standard, 19 December 2026); RFC 6454 §3.4.2; OWASP HTML5 Security Cheat Sheet
(source commit 2026-12-19) and REST Security Cheat Sheet. Not checked:

- Private Network Access, now Local Network Access in Chromium: permission prompts and preflights
  for public pages calling private addresses. Docs-only and version-specific; every host here was
  loopback calling loopback.
- Browsers' caps on `Access-Control-Max-Age` (Chromium's is said to be 2 hours).
- Firefox and Safari, including their third-party cookie rules for `SameSite=None`.
- How specific CDNs and gateways key caches on `Origin`.

## Sources

- [WHATWG Fetch Standard — CORS protocol](https://fetch.spec.whatwg.org/#http-cors-protocol), §3.3, §2.2.1–2.2.2, "CORS protocol and HTTP caches" (read 2026-12-19)
- [RFC 6454 — The Web Origin Concept](https://www.rfc-editor.org/rfc/rfc6454), §3.4.2, §5
- [OWASP — HTML5 Security Cheat Sheet, CORS](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html#cross-origin-resource-sharing) (read 2026-12-19)
- [OWASP — REST Security Cheat Sheet, CORS](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html#cors) (read 2026-12-19)
- [CWE-942 — Permissive Cross-domain Security Policy with Untrusted Domains](https://cwe.mitre.org/data/definitions/942.html)
- [CWE-346 — Origin Validation Error](https://cwe.mitre.org/data/definitions/346.html)
- [Starlette — CORSMiddleware](https://www.starlette.io/middleware/#corsmiddleware)
- [cors (Express middleware) — README](https://github.com/expressjs/cors)
