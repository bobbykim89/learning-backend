---
title: "CSRF: when it applies to APIs, double-submit vs SameSite"
phase: 03-security
section: application-vulnerabilities
status: learning
updated: 2026-12-19
---

## What it is

Cross-site request forgery (CWE-352) is a page the attacker controls making the victim's browser send
a state-changing request to your API, with the victim's credentials attached. The attacker never sees
the response and does not need to: the change has happened.

**When an API is exposed.** Only when the browser adds the credential by itself: cookies, HTTP
authentication, TLS client certificates. A bearer token that the client's own code puts in
`Authorization` is safe because the attacker's page never has it; even a CORS policy that allowed
the header would give it nothing to attach. An API that also accepts a session cookie is exposed.

**The browser setup used in Part C.** In Chromium, names under `localhost` resolve to 127.0.0.1 and
`localhost` acts as a top-level domain, so `shop.localhost` is the registrable domain ([Cookie
security](../authentication/cookie-security.md)). The API runs at `http://api.shop.localhost` (FastAPI
on 8001, Express on 8002), the front end that calls it with cookies at `http://www.shop.localhost:8000`,
the attacker at `http://evil.localhost:8000`; `blog.shop.localhost` is a sibling host the shop does not
run, such as a hosted blog. Relations observed in headless Chromium 159.0.8154.6 (the `Sec-Fetch-Site`
sent, and whether a `SameSite=Strict` cookie for the API's host went), not taken from the rules:

| Page making the request to the API | Relation | `Sec-Fetch-Site` | `Strict` cookie sent |
|---|---|---|---|
| `http://api.shop.localhost` (same port) | same-origin | `same-origin` | yes |
| `http://www.shop.localhost:8000` | cross-origin, same-site | `same-site` | yes |
| `http://blog.shop.localhost:8000` | cross-origin, same-site | `same-site` | yes |
| `http://evil.localhost:8000`, `http://www-shop.localhost:8000` | cross-origin, cross-site | `cross-site` | no |

**What another page can send.** RFC 6454 §3.4.2: "Sending information to another origin is
permitted". A safelisted method with only safelisted headers needs no preflight (Fetch Standard
§2.2.1–2.2.2); for `Content-Type` that means `application/x-www-form-urlencoded`,
`multipart/form-data` or `text/plain`. Observed against a local API:

| Request from another origin | Preflight | Arrived with the session cookie |
|---|---|---|
| `<form>` POST in each of the three encodings | no | from `blog`; from `evil` no (`Lax`) |
| `fetch` POST with a string, `URLSearchParams`, `Blob` or `ArrayBuffer` body | no | the same |
| `fetch` with `Content-Type: application/json`, an `X-Requested-With` header, or `PUT` | yes | never sent: the preflight failed |

The page got a `TypeError` for every `fetch`, and the request had still arrived. A `Blob` or
`ArrayBuffer` body went with no `Content-Type` at all. A form can produce valid JSON in `text/plain`:

```html
<form method="POST" action="http://api.shop.localhost:8002/account/email" enctype="text/plain">
  <input name='{"email":"mallory@evil.example","pad":"' value='"}'>
</form>
```

The body arrived as `{"email":"mallory@evil.example","pad":"="}`, which Starlette's
`await request.json()` parsed under `text/plain`, urlencoded or no type at all. FastAPI 0.168.3 does
not parse a body without `Content-Type` into a body parameter (`strict_content_type`, default `True`);
with `False`, a `Blob` POST from `blog` changed the victim's email. Express's `express.json()` parses
only its `type`, set explicitly below.

**Defences:** `SameSite` ([Cookie security](../authentication/cookie-security.md)), an `Origin` or
`Sec-Fetch-Site` check, tokens, refusing simple requests. [CORS](cors.md) governs reading, never sending.

## Why it exists (what came before)

Cookies go with every request to their host, and forms could always post anywhere. Form tokens came
first; `Origin`, `SameSite` and Fetch Metadata later moved part of the defence into the browser
(history from memory).

## Smallest example

The API from the setup, with a guard on every unsafe method that runs before any body is read: the
`Origin` must be the front end's, exactly, and the body `application/json`, at most 100 KiB. The
session functions are from [Session cookies vs JWTs](../authentication/sessions-vs-jwts.md).

```python
from collections.abc import Awaitable, Callable
from typing import Annotated
from fastapi import Cookie, FastAPI, HTTPException, Request, Response
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import JSONResponse
from starlette.middleware.body_limit import RequestBodyLimitMiddleware
from pydantic import BaseModel, Field
from sessions import session_user, start_session

FRONT_END = "http://www.shop.localhost:8000"
SAFE_METHODS = {"GET", "HEAD", "OPTIONS"}

app = FastAPI()
app.add_middleware(RequestBodyLimitMiddleware, max_body_size=100 * 1024)  # 413; added first, so runs after the guard

@app.middleware("http")  # before any route reads the body
async def csrf_guard(request: Request, call_next: Callable[[Request], Awaitable[Response]]) -> Response:
    if request.method not in SAFE_METHODS:
        if request.headers.getlist("origin") != [FRONT_END]:
            return JSONResponse({"detail": "cross-origin request refused"}, 403)
        media_type = request.headers.get("content-type", "").split(";")[0].strip().lower()
        if media_type != "application/json":
            return JSONResponse({"detail": "application/json only"}, 415)
    return await call_next(request)

app.add_middleware(CORSMiddleware, allow_origins=[FRONT_END], allow_credentials=True,
                   allow_methods=["GET", "POST"], allow_headers=["Content-Type"], max_age=600)
emails = {"ana": "ana@shop.example"}

class EmailChange(BaseModel):
    email: str = Field(max_length=254, pattern=r"^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+$")

class Credentials(BaseModel):
    username: str
    password: str

@app.post("/login")
def login(credentials: Credentials, response: Response) -> dict[str, str]:
    user_id = credentials.username  # after the password check
    response.set_cookie("__Host-sid", start_session(user_id), path="/", secure=True, httponly=True, samesite="lax")
    return {"status": "signed in"}

@app.post("/account/email")
def change_email(body: EmailChange, sid: Annotated[str | None, Cookie(alias="__Host-sid")] = None) -> dict[str, str]:
    user_id = session_user(sid) if sid else None
    if user_id is None:
        raise HTTPException(401)
    emails[user_id] = body.email
    return {"email": body.email}
```

```typescript
import cookieParser from "cookie-parser";
import cors from "cors";
import express, { type NextFunction, type Request, type Response } from "express";
import { z } from "zod";
import { sessionUser, startSession } from "./sessions.js";

const FRONT_END = "http://www.shop.localhost:8000";
const SAFE_METHODS = new Set(["GET", "HEAD", "OPTIONS"]);

function csrfGuard(req: Request, res: Response, next: NextFunction): void {
  if (SAFE_METHODS.has(req.method)) return next();
  if (req.get("origin") !== FRONT_END) return void res.status(403).json({ detail: "cross-origin request refused" });
  const mediaType = (req.get("content-type") ?? "").split(";")[0].trim().toLowerCase();
  if (mediaType !== "application/json") return void res.status(415).json({ detail: "application/json only" });
  next();
}

export const app = express();
app.use(cors({ origin: [FRONT_END], credentials: true, methods: ["GET", "POST"],
  allowedHeaders: ["Content-Type"], maxAge: 600 }));
app.use(cookieParser(), csrfGuard, express.json({ type: "application/json", limit: "100kb" }));
export const emails = new Map([["ana", "ana@shop.example"]]);
const Credentials = z.object({ username: z.string(), password: z.string() });
const EmailChange = z.object({ email: z.string().max(254).regex(/^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+$/) });

app.post("/login", (req, res) => {
  const credentials = Credentials.safeParse(req.body);
  if (!credentials.success) return void res.status(422).json({ detail: credentials.error.issues });
  const userId = credentials.data.username; // after the password check
  res.cookie("__Host-sid", startSession(userId), { path: "/", secure: true, httpOnly: true, sameSite: "lax" });
  res.json({ status: "signed in" });
});

app.post("/account/email", (req, res) => {
  const body = EmailChange.safeParse(req.body);
  if (!body.success) return void res.status(422).json({ detail: body.error.issues });
  const sid: unknown = req.cookies["__Host-sid"];
  const userId = typeof sid === "string" ? sessionUser(sid) : undefined;
  if (userId === undefined) return void res.status(401).json({ detail: "Unauthorized" });
  emails.set(userId, body.data.email);
  res.json({ email: body.data.email });
});

app.use((err: Error & { status?: number }, _req: Request, res: Response, _next: NextFunction) => {
  const status = err instanceof SyntaxError ? 422 : (err.status ?? 500); // invalid JSON: 422, as FastAPI
  res.status(status).json({ detail: status === 500 ? "Internal Server Error" : "invalid request body" });
});
```

In Chromium both apps behaved the same: from `blog` and `evil`, forms and preflight-free `fetch`es got
403, the JSON `fetch` failed its preflight, a sandboxed iframe's `Origin: null` got 403, and only `www`
changed the email. Without a browser, 44 of 46 requests got the same status from both (two logins
differed only in `Set-Cookie` attribute order): 403 for no `Origin`, `null`, upper case, a trailing
slash, another port or two `Origin` headers; 415 for `text/plain`, no type or urlencoded; 422 for a bad
email or malformed JSON; 413 past 100 KiB, with a length or chunked; 403, unread, for malformed or
oversized bodies from `evil`. Only preflight statuses differ ([CORS](cors.md)). The Python guard is
middleware because a route dependency ran after the body was parsed (malformed JSON from `evil`: 422);
`FastAPI(max_body_size=…)` would answer 413 first.

**Login CSRF.** The `SameSite=Lax` cookie in the response to a cross-site top-level form POST was
stored (not from a cross-site `fetch` or `<img>`), so another site can sign the victim in to the
attacker's account. The guard covers `/login` for that reason; the redirect version is in
[OAuth and OIDC](../authentication/oauth-and-oidc.md).

**Tokens, where forms post straight to the API.** Naive double-submit, a random cookie compared
with a form field, failed to `blog`: a planted `csrf=known; Domain=shop.localhost; Path=/` replaced
the victim's cookie, and a more specific `Path` put it first in `Cookie`; either way the forged form
carrying `csrf=known` was accepted. OWASP's signed double-submit binds the token to the session:

```python
import hashlib, hmac, re, secrets

CSRF_KEY = secrets.token_bytes(32)  # from the secret store, shared by every instance
TOKEN = re.compile(r"([0-9a-f]{64})\.([A-Za-z0-9_-]{22})")

def _mac(session_id: str, nonce: str) -> str:
    message = f"{len(session_id)}!{session_id}!{len(nonce)}!{nonce}".encode()
    return hmac.new(CSRF_KEY, message, hashlib.sha256).hexdigest()

def issue_csrf_token(session_id: str) -> str:
    nonce = secrets.token_urlsafe(16)
    return f"{_mac(session_id, nonce)}.{nonce}"

def valid_csrf_token(session_id: str, submitted: str | None) -> bool:
    match = TOKEN.fullmatch(submitted or "")
    return match is not None and hmac.compare_digest(match[1], _mac(session_id, match[2]))
```

```typescript
import { createHmac, randomBytes, timingSafeEqual } from "node:crypto";

const CSRF_KEY = randomBytes(32); // from the secret store, shared by every instance
const TOKEN = /^([0-9a-f]{64})\.([A-Za-z0-9_-]{22})$/;

function mac(sessionId: string, nonce: string): Buffer {
  return createHmac("sha256", CSRF_KEY).update(`${sessionId.length}!${sessionId}!${nonce.length}!${nonce}`).digest();
}

export function issueCsrfToken(sessionId: string): string {
  const nonce = randomBytes(16).toString("base64url");
  return `${mac(sessionId, nonce).toString("hex")}.${nonce}`;
}

export function validCsrfToken(sessionId: string, submitted: unknown): boolean {
  const match = typeof submitted === "string" ? TOKEN.exec(submitted) : null;
  return match !== null && timingSafeEqual(Buffer.from(match[1], "hex"), mac(sessionId, match[2]));
}
```

Both accepted a token only for its own session, and refused the attacker's own valid token, a changed
digit or nonce, a trailing newline, upper-case hex, non-ASCII, missing or huge input; the format check
comes first because Python's `compare_digest` raises on non-ASCII. **`RACE`:** a pre-login token was
refused after sign-in rotated the session ID, so a request in flight across sign-in fails and the
client fetches a new token; eight concurrent requests with one token all passed.

### Find the bug

A later version adds a newsletter sign-up that partner sites post to, so the guard now covers only
the signed-in routes, which all live under `/account/`. Sign-in has moved to a separate service.

```typescript
function csrfGuard(req: Request, res: Response, next: NextFunction): void {
  if (SAFE_METHODS.has(req.method) || !req.path.startsWith("/account/")) return next();
  if (req.get("origin") !== FRONT_END) return void res.status(403).json({ detail: "cross-origin request refused" });
  const mediaType = (req.get("content-type") ?? "").split(";")[0].trim().toLowerCase();
  if (mediaType !== "application/json") return void res.status(415).json({ detail: "application/json only" });
  next();
}

app.use(cookieParser(), csrfGuard, express.json({ type: "application/json", limit: "100kb" }));
app.post("/newsletter", (_req, res) => void res.status(202).json({ status: "check your inbox" }));

app.post("/account/delete", (req, res) => {
  const sid: unknown = req.cookies["__Host-sid"];
  const userId = typeof sid === "string" ? sessionUser(sid) : undefined;
  if (userId === undefined) return void res.status(401).json({ detail: "Unauthorized" });
  emails.delete(userId);
  res.status(204).end();
});
```

<details><summary>Answer</summary>

The guard compares the path case-sensitively; Express routes case-insensitively by default. `POST
/ACCOUNT/delete` skips the guard and still reaches `/account/delete`, and with no body a plain form
is enough. In headless Chromium 159.0.8154.6 on Express 5.3.0, a form on `blog.shop.localhost`
posting to `/ACCOUNT/delete` or `/Account/delete` deleted the victim's account (204);
`/account/DELETE`, `/account/delete/` and `/account//delete` got 403, `//account/delete` and
`/%61ccount/delete` 404. From `evil`: 401, no `Lax` cookie. Starlette routes are case-sensitive
(FastAPI: 404 for `/ACCOUNT/email`).

Fix: let the router apply the guard, so it matches paths as the routes do.

```typescript
  if (SAFE_METHODS.has(req.method)) return next();
// ...
app.use("/account", csrfGuard);
app.use(cookieParser(), express.json({ type: "application/json", limit: "100kb" }));
```

With it, all eight paths got 403 or 404 from `blog` and `evil`; `www`'s delete and newsletter calls
still worked (204, 202).

</details>

## Tradeoffs & when it's wrong

**`SameSite=Lax` alone.** For it: no code, every endpoint covered, and in Chromium it kept the cookie
off every cross-site `fetch` and `POST` above. Against: nothing for same-site hosts (`blog` got the
cookie on everything), nothing for state-changing `GET`s, and browser defaults differ. OWASP's
conditions for it to suffice include that no host you do not control shares the registrable domain.

**An `Origin` or `Sec-Fetch-Site` check.** For it: a few lines, no client changes, no state, headers
only the browser sets. `Origin` compared exactly separates `www` from `blog`; `Sec-Fetch-Site` cannot
(both `same-site`). Against: OWASP notes Fetch Metadata is "only sent to potentially trustworthy
URLs" and proxies may strip headers; and the check must cover every route, as the exercise shows.

**Tokens.** For them: they hold whatever the browser sends and whoever shares the domain, and are
the only option for forms posting straight to the API. Against: client changes on every unsafe call,
a key to manage, a new token after each sign-in, and a binding to get wrong. A synchronizer token
suits server-side sessions; the signed double-submit above needs no storage.

**Refusing simple requests** (JSON only, or a required custom header). For it: another origin's
request then needs a preflight, which an exact allowlist fails, so it is never sent. Against: it rests
on the [CORS](cors.md) policy, and a cached preflight kept requests flowing after it dropped the origin.

Recommendation, this topic's own: `SameSite=Lax`, an exact `Origin` check on every unsafe method
including sign-in, and JSON-only bodies. Add signed or synchronizer tokens where the API must accept
forms or clients that send no `Origin`.

### What would change the answer

- **Does the browser attach the credential by itself** (cookie, HTTP authentication, client
  certificate)? Then the API needs CSRF defences. If the only credential is a token the client's own
  code puts in `Authorization`, it is not exposed, provided no endpoint also accepts a cookie.
- **Do hosts you do not run share your registrable domain** (hosted blog, customer subdomains, a
  dangling CNAME)? Then `SameSite` and `Sec-Fetch-Site: same-site` do not separate them from you:
  compare `Origin` exactly, or use tokens. If every host is yours, rejecting `cross-site` on unsafe
  methods is close to enough.
- **Must an endpoint accept simple requests** (HTML forms, `text/plain`, an empty body)? Then the
  preflight protects nothing there: an `Origin` check or a token on it. If every unsafe endpoint takes
  only `application/json`, the preflight does the work and the `Origin` check backs it up.
- **Must clients that send no `Origin` header work** (old browsers, some webviews)? Then tokens:
  synchronizer if sessions are server-side, signed double-submit if not. If all clients are current
  browsers, header checks need no client changes.

## Failure modes & operational cost

- **A guard that does not see every route**: path tests that disagree with the router, routes
  registered before the middleware, a second router mounted elsewhere.
- **State changed by `GET`.** `Lax` sends the cookie on a top-level `GET` from any site, and the
  `Origin` header is often absent on `GET`.
- **The JSON assumption.** A parser that accepts any content type, or a framework setting that
  parses bodies with none, turns a preflighted API back into one forms can reach.
- **Allowlist drift and cost.** A new front end or port breaks until added, and the tempting fix is
  a pattern ([CORS](cors.md)); tokens add a key to rotate and a round trip to fetch them.

## Open questions / to verify

Checked in this session: every *observed* result, in headless Chromium 159.0.8154.6 (Playwright
1.66.1, fresh profile per run, local servers) with FastAPI 0.168.3 (Starlette 1.11.2, Pydantic 2.14.4,
Python 3.14.8) and Express 5.3.0 (cookie-parser 1.4.7, cors 2.8.6, Zod 4.6.7, Node 24.24.0); `mypy
--strict` 2.5.0, `tsc --strict` 7.1.2. Read 2026-12-19: OWASP CSRF Prevention Cheat Sheet (source
commit 2026-11-10), Fetch Standard (19 December 2026), Fetch Metadata §2.3, RFC 6454. Not checked:

- Firefox and Safari: their `SameSite` defaults and whether they send `Sec-Fetch-Site`.
- Cookie-security's results were from Chromium 161.0.8219.4; this topic used 159.0.8154.6 and
  re-checked only the pairs in the table.
- When browsers omit `Origin` on `POST` (Fetch §3.2 sends `null` under some referrer policies).
- FastAPI's history of `strict_content_type` and `max_body_size`, and of Starlette's
  `RequestBodyLimitMiddleware`: only FastAPI 0.168.3 and Starlette 1.11.2 were run.

## Sources

- [OWASP — Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) (read 2026-12-19)
- [WHATWG Fetch Standard](https://fetch.spec.whatwg.org/), §2.2.1 methods, §2.2.2 CORS-safelisted request-header, §3.2 `Origin` (read 2026-12-19)
- [W3C — Fetch Metadata Request Headers](https://www.w3.org/TR/fetch-metadata/), §2.3 `Sec-Fetch-Site`
- [RFC 6454 — The Web Origin Concept](https://www.rfc-editor.org/rfc/rfc6454), §3.4.2
- [draft-ietf-httpbis-rfc6265bis-22 — Cookies](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-rfc6265bis-22), §8.8
- [CWE-352 — Cross-Site Request Forgery](https://cwe.mitre.org/data/definitions/352.html)
- [FastAPI — Strict Content-Type](https://fastapi.tiangolo.com/advanced/strict-content-type/)
- [Express 5 — application settings (`case sensitive routing`)](https://expressjs.com/en/5x/api.html#app.settings.table)
