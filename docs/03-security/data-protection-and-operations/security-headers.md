---
title: "Security headers and HTTPS enforcement (HSTS, CSP as a backend concern)"
phase: 03-security
section: data-protection-and-operations
status: learning
updated: 2026-12-20
---

## What it is

Security headers tell the browser to refuse things it would otherwise allow. They protect people
using a browser that honours them, and do nothing against a client that ignores them (curl, a bot,
an attacker calling the API), so they add to server-side controls and never replace them:

| Header and value | Stops | Does not stop |
|---|---|---|
| `Content-Security-Policy` on pages: `default-src 'self'; script-src 'nonce-…' 'strict-dynamic'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'; form-action 'self'` | injected markup running as script, a `<base>` re-pointing relative URLs, plugin content, framing | an injection that knows the nonce; a script the page itself loads from a compromised source; injected markup that needs no script |
| `Content-Security-Policy` on JSON: `default-src 'none'; frame-ancestors 'none'` | a JSON response opened as a page loading anything, or being framed | anything outside the browser |
| `Strict-Transport-Security: max-age=31536000; includeSubDomains`, over HTTPS only | later visits being downgraded to HTTP (SSL stripping); cookies injected over HTTP on covered names | the first visit; any host the header does not cover |
| `X-Frame-Options: DENY` | framing, in browsers without `frame-ancestors` | nothing where `frame-ancestors` is enforced: it overrides this header |
| `Referrer-Policy: strict-origin-when-cross-origin` | the path and query (a reset token, say) reaching other origins in `Referer` | a link or `<meta>` on the page that sets a looser policy |
| `Permissions-Policy: camera=(), microphone=(), geolocation=(), payment=()` | an injected script or embedded frame using those features | features not listed |
| `Cross-Origin-Opener-Policy: same-origin` | a cross-origin page that opened this one keeping a handle to it: navigating it, counting its frames | a same-origin page doing the same |
| `Cross-Origin-Resource-Policy: same-origin` | another origin embedding the response with `<img>`, `<script>` and other no-cors loads | reads through CORS, which [CORS](../application-vulnerabilities/cors.md) governs |

`X-Content-Type-Options: nosniff` belongs to the set too; it, content types and sanitization are
[XSS from the backend's perspective](../application-vulnerabilities/xss-backend-perspective.md).

## Why it exists (what came before)

Browsers default to the permissive behaviour the early web relied on: any page can frame any other,
inline script runs, a typed host name is tried over HTTP first, and an opened window stays
reachable from its opener. Each header opts one site out of one of these.

CSP began as host allowlists. OWASP's Content Security Policy Cheat Sheet (read 2026-12-20) calls the
"Strict" form, a nonce or hash with `'strict-dynamic'`, "current leading practice" and "less likely
to be bypassed". CSP Level 3 is still a W3C Working Draft (8 December 2026). HSTS (RFC 6797, 2012)
answers active network attackers (§2.3.1.2): one who answers the plain-HTTP request sent before any
redirect to HTTPS (§14.6), or who counts on a user clicking through a certificate warning.

## Smallest example

One header set in both runtimes: pages get a policy with a nonce made for that response, `/api/`
routes the JSON policy, and HSTS goes only on requests that arrived over HTTPS (through the trusted
proxy), since a host "MUST NOT include the STS header field" over HTTP (RFC 6797 §7.2).

```python
import os
import secrets

import uvicorn
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse
from starlette.types import ASGIApp, Message, Receive, Scope, Send

EVERY = {
    "x-content-type-options": "nosniff",
    "x-frame-options": "DENY",
    "referrer-policy": "strict-origin-when-cross-origin",
    "permissions-policy": "camera=(), microphone=(), geolocation=(), payment=()",
    "cross-origin-opener-policy": "same-origin",
    "cross-origin-resource-policy": "same-origin",
}
HSTS = "max-age=31536000; includeSubDomains"
API_CSP = "default-src 'none'; frame-ancestors 'none'"
PAGE_CSP = ("default-src 'self'; script-src 'nonce-{}' 'strict-dynamic'; object-src 'none'; "
            "base-uri 'none'; frame-ancestors 'none'; form-action 'self'")

class SecurityHeaders:
    def __init__(self, app: ASGIApp) -> None:
        self.app = app

    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:
        if scope["type"] != "http":
            return await self.app(scope, receive, send)
        nonce = secrets.token_urlsafe(18)
        scope.setdefault("state", {})["nonce"] = nonce
        own = EVERY | {"content-security-policy": API_CSP if scope["path"].startswith("/api/")
                       else PAGE_CSP.format(nonce)}
        if scope["scheme"] == "https":
            own["strict-transport-security"] = HSTS

        async def send_with_headers(message: Message) -> None:
            if message["type"] == "http.response.start":
                present = {k.lower().decode() for k, _ in message["headers"]}
                message["headers"] = [*message["headers"],
                                      *((k.encode(), v.encode()) for k, v in own.items() if k not in present)]
            await send(message)

        await self.app(scope, receive, send_with_headers)

api = FastAPI(max_body_size=100 * 1024)

@api.get("/")
def home(request: Request) -> HTMLResponse:
    script = f'<script nonce="{request.state.nonce}">document.body.dataset.ready = "1"</script>'
    return HTMLResponse(f"<!doctype html><p>Shop</p>{script}", headers={"cache-control": "no-store"})

@api.get("/api/me")
def me() -> dict[str, str]:
    return {"user": "example"}

app = SecurityHeaders(api)

if __name__ == "__main__":
    uvicorn.run(app, host=os.environ["LISTEN_HOST"], port=8001, server_header=False,
                proxy_headers=True, forwarded_allow_ips=os.environ["TRUSTED_PROXY"])
```

```typescript
import { randomBytes } from "node:crypto";
import type { IncomingMessage, ServerResponse } from "node:http";
import express, { type NextFunction, type Request, type Response } from "express";
import helmet, { type HelmetOptions } from "helmet";

const env = (name: string): string => {
  const value = process.env[name];
  if (!value) throw new Error(`${name} is not set`);
  return value;
};
const HSTS = "max-age=31536000; includeSubDomains";
const nonce = (_req: IncomingMessage, res: ServerResponse) => `'nonce-${(res as Response).locals.nonce}'`;
export const every: HelmetOptions = {
  xContentTypeOptions: true,
  xFrameOptions: { action: "deny" },
  referrerPolicy: { policy: "strict-origin-when-cross-origin" },
  crossOriginOpenerPolicy: { policy: "same-origin" },
  crossOriginResourcePolicy: { policy: "same-origin" },
  xPoweredBy: true,
  strictTransportSecurity: false, crossOriginEmbedderPolicy: false, originAgentCluster: false,
  xDnsPrefetchControl: false, xDownloadOptions: false, xPermittedCrossDomainPolicies: false, xXssProtection: false,
};
const apiHeaders = helmet({ ...every, contentSecurityPolicy: { useDefaults: false, directives: {
  defaultSrc: ["'none'"], frameAncestors: ["'none'"] } } });
const pageHeaders = helmet({ ...every, contentSecurityPolicy: { useDefaults: false, directives: {
  defaultSrc: ["'self'"], scriptSrc: [nonce, "'strict-dynamic'"], objectSrc: ["'none'"],
  baseUri: ["'none'"], frameAncestors: ["'none'"], formAction: ["'self'"] } } });

export const app = express();
app.set("trust proxy", env("TRUSTED_PROXY"));
app.set("case sensitive routing", true);
app.use((req: Request, res: Response, next: NextFunction) => {
  res.locals.nonce = randomBytes(18).toString("base64url");
  res.set("Permissions-Policy", "camera=(), microphone=(), geolocation=(), payment=()");
  if (req.secure) res.set("Strict-Transport-Security", HSTS);
  (req.path.startsWith("/api/") ? apiHeaders : pageHeaders)(req, res, next);
});

app.get("/", (_req, res) => {
  const script = `<script nonce="${res.locals.nonce}">document.body.dataset.ready = "1"</script>`;
  res.set("Cache-Control", "no-store").type("html").send(`<!doctype html><p>Shop</p>${script}`);
});
app.get("/api/me", (_req, res) => { res.json({ user: "example" }); });
app.use((_req: Request, res: Response) => { res.status(404).json({ detail: "Not Found" }); });
app.use((err: Error, _req: Request, res: Response, _next: NextFunction) => {
  res.status(500).json({ detail: "Internal Server Error" });
});

if (import.meta.main) app.listen(8002, env("LISTEN_HOST"));
```

**Every option is set, because the defaults differ.** Left to its defaults, helmet 9.0.0 (read
from its source) sends its own CSP, HSTS even over plain HTTP, `Referrer-Policy: no-referrer`,
`X-Frame-Options: SAMEORIGIN` and eight more headers, and no `Permissions-Policy`. Compared header by
header over 200, 404, 422 and 500 responses, HTTP and HTTPS, the two apps matched except in CSP
spacing and the type of Python's 500 body. An 18-byte nonce is 144 bits; CSP3 §7.1 asks for 128.
A route may set its own value (Python adds only what is missing; helmet runs before the route).

**Where the middleware sits decides what it covers.** On FastAPI 0.168.3 and Starlette 1.11.2, a
header set in `@app.middleware("http")` was missing from the 500 for an unhandled exception, as with
[XSS from the backend's perspective](../application-vulnerabilities/xss-backend-perspective.md)'s
`nosniff` middleware; the ASGI wrapper above covered both. Neither app covered what the server
rejected before the app ran: a malformed request line got a bare 400 from Uvicorn 0.58.0 and Node
24.24.0, oversized headers a bare 400 and 431. Routing must agree with the path test: `/%61pi/me` got
JSON under the JSON policy from FastAPI, a 404 from Express 5.3.0; with Express's
`case sensitive routing` at its default, `/API/me` got JSON under the page policy.

In headless Chromium 159.0.8154.6, pages on `www.shop.localhost:8001` (Python) and `:8002`
(Express), attacker on `evil.localhost:8000` (cross-site), and a harness-only route echoing `q`
unescaped ahead of the page's nonce'd script, both runtimes gave the same results:

| Injected | Nonce policy | Allowlist `script-src 'self'` |
|---|---|---|
| `<script>…</script>` | blocked | blocked |
| `<img src=x onerror=…>` | blocked | not tried |
| `<script src="http://evil.localhost:8000/…">` | blocked | blocked |
| `<script src="/lab/jsonp?cb=…">`, a same-origin JSONP endpoint | blocked | **ran** |
| `<script nonce="…">`, with the nonce from an earlier response | blocked | not tried |
| `<base href="http://evil.localhost:8000/">` | blocked by `base-uri` | not tried |
| `<object data="http://evil.localhost:8000/…">` | blocked by `object-src` | not tried |
| `<script src="http://evil.localhost:8000/…" x=`, left open | blocked; it swallowed the page's own script | not tried |

The page's own script ran, and so did one it created, through `'strict-dynamic'`. Framing, with the
parent on `evil.localhost:8000` unless stated:

| The framed response sends | Result |
|---|---|
| either app's `/` or `/api/me` | blocked |
| nothing | framed |
| `X-Frame-Options: DENY`, or only `frame-ancestors 'none'` | blocked |
| `X-Frame-Options: DENY` and `frame-ancestors http://evil.localhost:8000` | framed: `frame-ancestors` overrides it (CSP3 §6.4.2.2) |
| `X-Frame-Options: ALLOW-FROM http://evil.localhost:8000`, or `frame-ancestors 'none'` in a `<meta>` tag | framed; Chromium logged the first as invalid, the second as ignored |
| `frame-ancestors 'none'` in `Content-Security-Policy-Report-Only` | framed, and a violation logged |
| `SAMEORIGIN` or `frame-ancestors 'self'`, parent `blog.shop.localhost` (same-site) | blocked |
| the same, parent `www.shop.localhost` inside a top page on `evil.localhost` | blocked: every ancestor is checked |

**Report-only and reporting endpoints.** Under `Content-Security-Policy-Report-Only` the injected
script ran and a report went out. `report-to` with `Reporting-Endpoints` delivered within a second
from an HTTPS page and not at all in 130 seconds over HTTP. The deprecated `report-uri` worked over
HTTP, but with both present only `report-to` counts (CSP3 §6.5.1). An endpoint on another origin got
a CORS preflight first. Every report carried the page's full URL, query string included.

**HSTS.** The header counts only over HTTPS without certificate errors (RFC 6797 §8.1). Until
`max-age` runs out, the browser rewrites every `http` URL for that host to `https`, on any port
(§8.3), and a certificate error ends the connection with no click-through (§8.4, §12.1); `max-age=0`
deletes the entry. `includeSubDomains` reaches subdomains of the sending host, not siblings (§8.2):
only the apex's header covers `blog` as well as `www`, protecting domain cookies (§14.4) and
narrowing cookie injection ([Cookie security](../authentication/cookie-security.md)). None of this
could be observed: in headless Chromium 159.0.8154.6, the header from `https://www.shop.localhost:8443`
(certificate trusted through `--ignore-certificate-errors-spki-list`) was not recorded in
`chrome://net-internals`, and even an entry added there by hand did not upgrade `http://`. Observed
instead was the gap HSTS closes: with only a 301 to HTTPS, the first request reached
`http://www.shop.localhost:8180` in plain text, carrying the session cookie the HTTPS site had set.

**The other four**, against `evil.localhost`:
- **Referrer-Policy.** From `www.shop.localhost:8110/reset/example-only-token`, the header or no
  header sent only the origin; `unsafe-url` sent the token. It is a default, not a ceiling: a link's
  `referrerpolicy="unsafe-url"` and a `<meta name="referrer">` both overrode it.
- **COOP.** Opening the page without COOP, `evil.localhost` read `closed: false`, counted its frames
  and navigated it. With `same-origin` (both apps), the handle read `closed: true`, the navigation
  went nowhere, and the page's `window.opener` was `null`.
- **CORP.** A PNG on `www` loaded on every origin without CORP; with `same-origin` only on `www`,
  with `same-site` on `www` and `blog`. The apps' JSON pulled in by `<script>` or `<img>` was
  blocked by CORP; without CORP, Chromium's ORB blocked a JSON body anyway. CORP applies only to
  no-cors requests (Fetch §3.7).
- **Permissions-Policy.** With `geolocation=()`, `getCurrentPosition` failed "by permissions
  policy" in the page and in an `<iframe allow="geolocation">` inside it.

### Find the bug

An admin section, mounted before the 404 handler, builds its page headers in a factory. `every` is
the option set from the module above:

```typescript
export function pageSecurity(): express.RequestHandler[] {
  const nonce = randomBytes(18).toString("base64url");
  const fromLocals = (_req: IncomingMessage, res: ServerResponse) => `'nonce-${(res as Response).locals.nonce}'`;
  return [
    (_req, res, next) => { res.locals.nonce = nonce; next(); },
    helmet({ ...every, contentSecurityPolicy: { useDefaults: false, directives: {
      defaultSrc: ["'self'"], scriptSrc: [fromLocals, "'strict-dynamic'"], objectSrc: ["'none'"],
      baseUri: ["'none'"], frameAncestors: ["'none'"], formAction: ["'self'"] } } }),
  ];
}

export const admin = express.Router();
admin.use(pageSecurity());
admin.get("/orders", (_req, res) => {
  const script = `<script nonce="${res.locals.nonce}" src="/admin/orders.js"></script>`;
  res.set("Cache-Control", "no-store").type("html").send(`<!doctype html><h1>Orders</h1>${script}`);
});
```

<details><summary>Answer</summary>

The nonce never changes. `pageSecurity()` runs once, when the router is built, so `randomBytes` runs
once per process; the per-request function only reads what the first middleware writes, the same
value every time. CSP3 §7.1: the server "MUST generate a unique value each time it transmits a
policy". Anyone who loads one admin response reads the nonce from its header and puts it on an
injected `<script>`. Observed in headless Chromium 159.0.8154.6 on `www.shop.localhost:8003`, with
the harness route that echoes `q`: six responses carried one nonce, and an injected script carrying
it ran. With the fix, six responses carried six nonces and the same injection was blocked:

```typescript
    (_req, res, next) => { res.locals.nonce = randomBytes(18).toString("base64url"); next(); },
```

A shared cache that stores a nonce'd page repeats its nonce the same way; hence `no-store`.

</details>

## Tradeoffs & when it's wrong

**A strict CSP, or a looser one the team can keep.** For strict: the nonce policy blocked every
injection tried, including the same-origin JSONP the allowlist let through, and `'strict-dynamic'`
lets trusted scripts load others without a policy change. It costs a page rendered per response (a
nonce cannot live in a static or cached file; hashes can), rewriting every inline handler and
`javascript:` URL, and third-party tags that write inline script. OWASP warns against a middleware
that stamps nonces onto every `<script>`, injected ones included. For looser: `object-src 'none';
base-uri 'none'; frame-ancestors 'none'` with `script-src 'self'` can be enforced on an old
application the day it ships, and blocked inline and foreign-host injections here. It fails once an
allowed origin serves JSONP, uploads or an old template library. The strongest case for it: an
enforced policy beats a strict one left in report-only for a year.

**In the application, or at the proxy or CDN.** The application knows which route is a page, makes
the nonce, and behaves the same in every environment. The edge sees what the application never
produced: the bare 400 and 431 above, its own 502 pages, static files. Setting a header at both
duplicates it: every CSP present is enforced, so a second can only restrict more (CSP3 §8.1), and of
two HSTS headers the first wins (RFC 6797 §8.1). One owner per header; the nonce'd CSP is always the
application's.

**HSTS scope.** For apex `includeSubDomains` and preload: they cover names an attacker could use for
cookie injection, and preload covers the first visit (§12.3, §14.6). Against: every browser that saw
the header is bound for `max-age`, an HTTP-only subdomain (an intranet host, a vendor's CNAME) goes
dark, and OWASP's HSTS Cheat Sheet warns preload can have "PERMANENT CONSEQUENCES". RFC 6797 §11.2
suggests a configuration default of `max-age=0`, so enabling it is deliberate; ramp up from minutes.

**COOP and CORP values.** `same-origin` COOP makes a cross-origin popup the page opens "appear
closed" to it (HTML §7.1.3), breaking sign-in or payment popups; `same-origin-allow-popups` keeps them. `same-origin` CORP blocks a sibling
front end's `<img>` from the API host; `same-site` allowed `blog` here, and is what OWASP's HTTP
Headers Cheat Sheet recommends.

### What would change the answer

- **Is each page rendered per request?** If so, a nonce per response with `'strict-dynamic'`. If pages
  are static files behind a CDN, hashes or `'self'` with no inline script: a cached nonce is static.
- **Does any allowed origin serve JSONP, uploads or an old template library?** If so, an allowlist is
  bypassable (the JSONP row): use nonces or hashes. If `'self'` serves only your bundle, it holds.
- **Does every response pass through a proxy or CDN you configure?** If so, set static headers there
  once and keep only the nonce'd CSP in the application. If not, the application owns the whole set.
- **Will every subdomain serve HTTPS for the next `max-age`?** If so, send `includeSubDomains` from
  the apex, and preload is possible. If any is HTTP-only, keep HSTS to named hosts.
- **Is the response JSON no one renders as a page?** Then the JSON CSP, `nosniff` and CORP do the
  work; a nonce, `Referrer-Policy` and `Permissions-Policy` change nothing for it. If the route can
  also be opened as a page (an HTML error page, a download), it needs the page policy and its nonce,
  so decide the route's kind on the server, not from the path.
- **Does someone read violation reports and own the policy?** If so, run strict in report-only, then
  enforce. If not, enforce the looser policy now rather than collect reports nobody reads.

## Failure modes & operational cost

- **Headers missing where nobody looks:** an error sent outside the middleware, a request the server
  rejects before the application runs, the proxy's own error page. A header diff over 404, 422 and
  500 responses in each runtime catches the first.
- **A nonce that repeats:** built once (the bug above), cached, or copied by a template into markup
  it did not author. Injected script then carries a valid nonce.
- **A policy that breaks the page quietly:** a new script without a nonce just does not run. Without
  a report pipeline, the first signal is a user saying the button does nothing.
- **The report endpoint is public input:** anyone can POST to it, and reports carry full URLs with
  their query strings. Cap the body, [rate-limit it](rate-limiting-as-security.md), and treat it as
  a log that may hold tokens ([PII handling](pii-and-data-classification.md)).
- **HSTS lockout:** an expired certificate under a long `max-age` leaves users no way in.
- **Cost:** a policy kept in step with the front end, nonce plumbing in every template, a report
  pipeline, and a header check in CI for each kind of response.

## Open questions / to verify

Checked in this session: everything stated above with a version, `mypy --strict` 2.5.0, `tsc
--strict` 7.1.2, and helmet 9.0.0's defaults, read from its source. Not checked:

- Every HSTS behaviour. Chromium 159.0.8154.6 neither recorded nor applied it for `*.localhost`
  here; whether the names or the certificate flag caused that was not established. Preload
  submission and removal times are docs-only.
- A `Secure` cookie also went to `http://www.shop.localhost:8180`, a secure context to Chromium.
- Firefox and Safari, including ORB, `Reporting-Endpoints` and `ALLOW-FROM`; Trusted Types, COEP.
- How long Chromium batches `report-to` reports, and whether skipping them over HTTP is by design.

## Sources

- [Content Security Policy Level 3](https://www.w3.org/TR/CSP3/), W3C Working Draft, 8 December 2026 (a draft; read 2026-12-20), §6.4.2.2, §6.5.1, §7.1, §7.2, §8.1
- [RFC 6797 — HTTP Strict Transport Security](https://www.rfc-editor.org/rfc/rfc6797), §2.3.1.2, §7.2, §8.1, §8.2, §8.3, §11.2, §12.1, §12.3, §14.4, §14.6
- [Fetch Standard](https://fetch.spec.whatwg.org/), last updated 19 December 2026 (read 2026-12-20), §3.7 `Cross-Origin-Resource-Policy`
- [HTML Standard](https://html.spec.whatwg.org/multipage/browsers.html#cross-origin-opener-policies), last updated 18 December 2026 (read 2026-12-20), §7.1.3 Cross-origin opener policies
- [Permissions Policy](https://www.w3.org/TR/permissions-policy-1/), W3C Working Draft, 26 October 2026 (a draft; read 2026-12-20), §6.1
- [OWASP HTTP Security Response Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html) (read 2026-12-20)
- [OWASP Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html), "Strict CSP" (read 2026-12-20)
- [OWASP HTTP Strict Transport Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Strict_Transport_Security_Cheat_Sheet.html) (read 2026-12-20)
- [helmet](https://github.com/helmetjs/helmet), version 9.0.0, source read from the installed package
