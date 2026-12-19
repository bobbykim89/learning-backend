---
title: "Cookie security: `HttpOnly`, `Secure`, `SameSite`, domain/path scoping"
phase: 03-security
section: authentication
status: learning
updated: 2026-12-18
---

## What it is

A server stores a cookie with `Set-Cookie`, and the browser returns it in `Cookie` on later requests
within its scope. For a session cookie, which carries the session ID
([Session cookies vs JWTs](sessions-vs-jwts.md)), the attributes decide who can read it, which
requests carry it, and how long it lasts.

The standard is RFC 6265 (April 2011). Its replacement, draft-ietf-httpbis-rfc6265bis-22 (1 December
2025), was in the RFC Editor queue on 2026-12-18 but is still a draft; `SameSite`, the prefixes and
the 400-day limit are only in the draft. Section numbers below are the draft's. Behaviour marked
*observed* was seen in headless Chromium 161.0.8219.4, using `*.localhost` host names that resolve to
127.0.0.1. Other browsers were not tested.

- **`HttpOnly`** (§4.1.2.6): the browser omits the cookie from "non-HTTP APIs". *Observed:* absent
  from `document.cookie`. It hides the value from page script, but the browser still attaches the
  cookie to requests that script makes.
- **`Secure`** (§4.1.2.5): sent only over a channel the browser considers secure. *Observed:* Chromium
  stored and sent `Secure` cookies over plain HTTP on `*.localhost`, so it counts loopback as secure.
  That is why the runs below work without TLS.
- **`Domain`** (§4.1.2.3): without it the cookie is *host-only*, returned "only to the origin server".
  With `Domain=site.example` it goes to "site.example, www.site.example, and www.corp.site.example".
  *Observed:* the same, with `*.localhost` names.
- **`Path`** (§4.1.2.4): sent only to matching paths. *Observed:* a `Path=/account` cookie went to
  `/account/settings` only, listed first. The draft warns that `Path` "cannot be relied upon for
  security".
- **`Max-Age` and `Expires`** (§4.1.2.2): with both, "the Max-Age attribute has precedence"; with
  neither, the cookie lasts until "the current session is over", as the browser defines it (the
  browser's session, not the login's). Under §5.5 the browser's lifetime limit "SHOULD NOT be greater
  than 400 days". *Observed:* `Max-Age` beat a past `Expires`, and a 1,000-day `Max-Age` was stored as
  400 days.
- **`SameSite`** (§4.1.2.7, §5.6.7, §5.8.3): `Strict` sends the cookie only on same-site requests;
  `Lax` also on cross-site top-level navigations with a safe method; `None` on all. A cookie without
  the attribute is treated like `Lax`, and a browser "MAY" apply "Lax-allowing-unsafe" to it: unsafe
  methods allowed on top-level requests while the cookie is new, "2 minutes or less" in deployment
  experience (§5.6.7.2). *Same-site* compares scheme and registrable domain, so `www.shop.example` and
  `blog.shop.example` are the same site.
- **Prefixes** (§4.1.3): a name starting `__Secure-` must be set with `Secure`; one starting `__Host-`
  must have `Secure`, `Path=/` and no `Domain`. *Observed:* Chromium dropped
  `__Host-` cookies set without `Path`, with `Domain`, or without `Secure`, and `__Secure-` without
  `Secure`.

NIST SP 800-63B-4 §5.1.1 (pages.nist.gov edition dated 2025-08-26) says session cookies "SHALL be
tagged to be accessible only on secure (i.e., HTTPS) sessions" and "SHALL be accessible to the minimum
practical hostnames and paths". They "SHOULD" be `HttpOnly`, carry the `__Host-` prefix with `Path=/`,
set `SameSite=Lax` or `Strict`, and "contain only an opaque string". Their expiry "SHALL NOT be relied
upon to enforce session timeouts": the server enforces those.

**What `SameSite` does and does not stop.** *Observed*, with cookies set on `www.shop.localhost` and
requests started from pages on `evil.localhost` and `127.0.0.1` (cross-site) and `blog.shop.localhost`
(same site):

| Request to `www.shop.localhost` | `Strict` | `Lax` | `None; Secure` | no attribute |
|---|---|---|---|---|
| Cross-site `<img>`, `<iframe>`, `fetch` with credentials | no | no | yes | no |
| Cross-site link click (top-level `GET`) | no | yes | yes | yes |
| Cross-site form `POST`, cookie under 2 minutes old | no | no | yes | yes |
| Cross-site form `POST`, cookie 130 s old | no | no | yes | no |
| `<img>`, `<iframe>`, `fetch`, link or `POST` from `blog.shop.localhost` | yes | yes | yes | yes |

`Lax` and `Strict` keep the cookie off cross-site subresources and cross-site `POST`s. They do nothing
against a sibling subdomain, a state-changing `GET` under `Lax`, or script running on the site itself.
The draft calls `SameSite` defence in depth: "prudent to ensure that this designation is not the
extent of a site's defense against CSRF" (§8.8.1). CSRF and its defences are
[CSRF](../application-vulnerabilities/csrf.md).

## Why it exists (what came before)

Before RFC 6265 there were the "Netscape cookie specification", RFC 2109 and RFC 2965, none of which,
RFC 6265 says, described "how the Cookie and Set-Cookie headers are actually used". RFC 6265
documented actual use, "many historical infelicities" included. The attributes in this topic were
added one at a time in reaction to attacks: `Secure` against network sniffing, `HttpOnly` against
script theft, `SameSite` against cross-site request forgery, and then the prefixes.

## Smallest example

Sign-in, a protected route and sign-out with a host-only `__Host-` session cookie. `start_session` and
the other session functions are from [Session cookies vs JWTs](sessions-vs-jwts.md).

```python
from typing import Annotated

from fastapi import Cookie, FastAPI, HTTPException, Response

from sessions import end_session, session_user, start_session

SESSION_COOKIE = "__Host-sid"
Sid = Annotated[str | None, Cookie(alias=SESSION_COOKIE)]
app = FastAPI()

@app.post("/login")
def login(response: Response) -> dict[str, str]:
    user_id = "ana"  # after the password check
    response.set_cookie(SESSION_COOKIE, start_session(user_id), max_age=8 * 3600,
                        path="/", secure=True, httponly=True, samesite="lax")
    return {"status": "signed in"}

@app.get("/me")
def me(sid: Sid = None) -> dict[str, str]:
    user_id = session_user(sid) if sid else None
    if user_id is None:
        raise HTTPException(401)
    return {"user": user_id}

@app.post("/logout")
def logout(response: Response, sid: Sid = None) -> dict[str, str]:
    if sid:
        end_session(sid)
    response.delete_cookie(SESSION_COOKIE, path="/", secure=True, httponly=True, samesite="lax")
    return {"status": "signed out"}
```

```typescript
import express, { type CookieOptions } from "express";
import cookieParser from "cookie-parser";
import { endSession, sessionUser, startSession } from "./sessions.js";

const SESSION_COOKIE = "__Host-sid";
const attrs: CookieOptions = { path: "/", secure: true, httpOnly: true, sameSite: "lax" };

export const app = express();
app.use(cookieParser());

app.post("/login", (_req, res) => {
  const userId = "ana"; // after the password check
  res.cookie(SESSION_COOKIE, startSession(userId), { ...attrs, maxAge: 8 * 3600_000 });
  res.json({ status: "signed in" });
});

app.get("/me", (req, res) => {
  const sid: unknown = req.cookies[SESSION_COOKIE];
  const userId = typeof sid === "string" ? sessionUser(sid) : undefined;
  if (!userId) {
    res.status(401).json({ detail: "Unauthorized" });
    return;
  }
  res.json({ user: userId });
});

app.post("/logout", (req, res) => {
  const sid: unknown = req.cookies[SESSION_COOKIE];
  if (typeof sid === "string") endSession(sid);
  res.clearCookie(SESSION_COOKIE, attrs);
  res.json({ status: "signed out" });
});
```

The headers each produced (FastAPI 0.168.3 on Starlette 1.11.1; Express 5.3.0 with cookie-parser 1.4.7):

```
FastAPI  login:  __Host-sid=<id>; HttpOnly; Max-Age=28800; Path=/; SameSite=lax; Secure
FastAPI  logout: __Host-sid=""; expires=<now>; HttpOnly; Max-Age=0; Path=/; SameSite=lax; Secure
Express  login:  __Host-sid=<id>; Max-Age=28800; Path=/; Expires=<in 8 h>; HttpOnly; Secure; SameSite=Lax
Express  logout: __Host-sid=; Path=/; Expires=Thu, 01 Jan 1970 00:00:00 GMT; HttpOnly; Secure; SameSite=Lax
```

In Chromium, both behaved the same. Before sign-in `/me` gave 401. After it, the cookie was host-only
on `www.shop.localhost`, `document.cookie` was empty, and `/me` gave 200. Sign-out removed the cookie,
and `/me` gave 401 again.

### Find the bug

The session cookie used to be called `sid`, host-only on `www.shop.example`. A release renamed it to
`__Host-sid`, set as in the example above. Sessions last eight hours, so rather than sign everyone
out, the app keeps accepting the old name until they expire. Other teams run their own sites under
`shop.example`. Every route gets the session ID from this function:

```typescript
import type { Request } from "express";

export function sessionId(req: Request): string | undefined {
  const current: unknown = req.cookies["__Host-sid"];
  if (typeof current === "string") return current;
  const legacy: unknown = req.cookies["sid"];
  return typeof legacy === "string" ? legacy : undefined;
}
```

<details><summary>Answer</summary>

The fallback trusts a cookie that other hosts can set. `sid` has no prefix, so any host under
`shop.example` may set `sid=…; Domain=shop.example`, and the browser sends it to `www` like its own;
the server "will be unable to distinguish" the two (RFC 6265bis §8.6). An attacker signs in to their
own account and plants that session ID from a sibling site in a signed-out visitor's browser. The
visitor is now using the attacker's account, and a card or address they save lands where the attacker
can read it. A network attacker can do the same by answering a plain-HTTP request (§8.6): a cookie
without `Secure` may be set from an `http://` response, and a `__Host-` one may not (§5.7).
Signed-in visitors are covered only while `__Host-sid` is present and read first.

Reproduced in headless Chromium 161.0.8219.4, with `shop.localhost` standing in for `shop.example`
and both servers on 127.0.0.1. `mallory` signed in from a script and kept her session ID. The
signed-out victim opened a page on `blog.shop.localhost` that set `sid=<mallory's ID>;
Domain=shop.localhost; Path=/`. Then, on `www.shop.localhost`, `/me` answered
`200 {"user":"mallory"}`, and a card the victim saved appeared in `mallory`'s `GET /account/cards`.
With the fix, `/me` and the card request got 401.

Fix: read only `__Host-sid`, and let holders of an old cookie sign in again. Copying `sid` into a new
`__Host-sid` on first sight does not help: the server still cannot tell who set `sid`.

```typescript
export function sessionId(req: Request): string | undefined {
  const current: unknown = req.cookies["__Host-sid"];
  return typeof current === "string" ? current : undefined;
}
```

</details>

## Tradeoffs & when it's wrong

**What a subdomain can do** (§8.6, "Weak Integrity"). Any host under a domain receives the cookies
scoped to that domain. It can also set a cookie with `Domain=` the parent, which its siblings then
receive, and a server "will be unable to distinguish" it from its own. *Observed:* after
`blog.shop.localhost` set `sid=evil; Domain=shop.localhost`, requests to `www` carried
`__Host-sid=good; sid=good; sid=evil`. Which `sid` an application reads depends on its parser:
cookie-parser 1.4.7 took the first, Starlette 1.11.1 the last. The same sibling's attempt to set
`__Host-sid` with a `Domain` was dropped; its `__Secure-x` with a `Domain` was accepted. Only
`__Host-` keeps siblings out. An active network attacker can also inject cookies through plain HTTP
(§8.6), which HSTS narrows ([Security headers](../data-protection-and-operations/security-headers.md)).

**Share sign-in across subdomains with `Domain`, or keep cookies host-only.** For `Domain`: one
sign-in covers `app.`, `admin.` and the apex, with no extra protocol. For host-only: no other host
receives or can overwrite the session, which is NIST's "minimum practical hostnames"; shared sign-in
then comes from a central login that gives each host its own session
([OAuth 2.1 and OIDC](oauth-and-oidc.md)). Recommendation: host-only `__Host-` session cookies, unless
every host under the domain is yours, equally trusted, and will stay that way.

**`Strict` or `Lax`.** For `Strict`: no cross-site request carries the cookie, not even a link. Against:
a user following a link from email or another site arrives looking signed out, which the draft
describes (§8.8.2). For `Lax`: links work, and cross-site `POST`s still go without the cookie. The
draft's middle way is two cookies: a `Lax` one for reading, and a `Strict` one whose absence forces
re-authentication before any non-idempotent action. Recommendation: `Lax` for the session cookie, with
CSRF defences for unsafe methods.

### What would change the answer

- **Does any host under your domain run code you do not control** (hosted blog, status page, customer
  subdomains)? Then host-only `__Host-` cookies only. If every subdomain is yours and equally trusted,
  a `Domain` cookie for shared sign-in is defensible.
- **Do users reach signed-in pages from links in email or on other sites?** Then `Lax`, since `Strict`
  shows them a signed-out page on arrival. For an admin tool reached by bookmark, `Strict` costs little.
- **Must the app work inside another site's iframe, or take credentialed cross-site requests?** Then
  `SameSite=None; Secure` with CSRF defences, and browsers' third-party cookie rules decide whether it
  works. If not, never `None`.
- **Does any state-changing endpoint accept `GET`?** Then `Lax` sends the cookie to it from any site;
  change the endpoint ([CSRF](../application-vulnerabilities/csrf.md)). If all such endpoints need an
  unsafe method, `Lax` covers the cross-site form case.

## Failure modes & operational cost

- **Deletion that does not match.** A cookie is replaced only by one with the same "name, domain,
  host-only-flag, and path" (§5.7), and a `__Host-` deletion must itself carry `Secure` and `Path=/`.
  *Observed:* Starlette 1.11.1's `delete_cookie("__Host-sid")`, whose `secure` defaults to `False`,
  left the cookie in place; a host-only deletion left a `Domain` cookie of the same name.
- **Two cookies with one name.** A sibling's tossed `sid` sits next to the real one, and the parser
  decides which wins (see above). Reading only a `__Host-` name avoids the question.
- **Cookie expiry treated as session expiry.** `Max-Age` is advice to the browser; a copied cookie
  works until the server ends the session.
- **`HttpOnly` read as XSS protection.** It keeps the value from script, but script on the page can
  still act with the session ([XSS from the backend's perspective](../application-vulnerabilities/xss-backend-perspective.md)).
- **Development over HTTP, production behind TLS.** Loopback is treated as secure, so a `Secure`
  cookie that works on `localhost` says nothing about a staging host on plain HTTP.

## Open questions / to verify

Checked in this session:

- draft-ietf-httpbis-rfc6265bis-22 §4.1.2–§4.1.3, §5.5, §5.6.7, §5.7, §5.8.3, §8.6, §8.8.1, §8.8.2;
  its state ("RFC Ed Queue") from the IETF datatracker on 2026-12-18. RFC 6265 header and §1. NIST
  SP 800-63B-4 §5.1.1.
- Every *observed* claim, in headless Chromium 161.0.8219.4 (Playwright 1.66.1), fresh profile per run,
  against local servers only.
- Snippets type-checked (`mypy --strict`, `tsc --strict`) and run in that browser; Find the bug
  reproduced there, and the fix shown to stop it.

Not checked:

- Firefox and Safari: their default for cookies without `SameSite`, whether they apply
  "Lax-allowing-unsafe", their third-party cookie rules, and whether they treat `http://localhost` as
  secure.
- Chromium with a normal profile and user settings; headless sent `SameSite=None` cookies on
  cross-site subresources, which a user's third-party cookie settings may block.
- Partitioned cookies (CHIPS) and per-cookie size limits.
- The history in "Why it exists" is from memory, apart from RFC 6265's own account.

## Sources

- [draft-ietf-httpbis-rfc6265bis-22 — Cookies: HTTP State Management Mechanism](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-rfc6265bis-22)
- [RFC 6265 — HTTP State Management Mechanism](https://www.rfc-editor.org/rfc/rfc6265)
- [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html), §5.1.1
- [OWASP Session Management Cheat Sheet — cookies](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html#cookies) (read 2026-12-18)
- [MDN — `Set-Cookie`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
