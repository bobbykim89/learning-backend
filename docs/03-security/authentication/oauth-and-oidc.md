---
title: "OAuth 2.1 and OIDC: authorization code + PKCE, client credentials, device flow"
phase: 03-security
section: authentication
status: learning
updated: 2026-12-18
---

## What it is

**OAuth** is delegated authorization: a user (the *resource owner*) lets an app (the *client*) call
an API (the *resource server*) on their behalf, and an *authorization server* gives the client an
**access token** for it. RFC 6749 §1.4: the token is "usually opaque to the client". It is for the
API, and tells the client nothing it should rely on about who signed in.

**OpenID Connect** (OIDC) adds identity. OIDC Core 1.0 §2: "The primary extension that OpenID Connect
makes to OAuth 2.0 to enable End-Users to be Authenticated is the ID Token". The authorization server
is then an *OpenID provider*, the role an [identity provider](identity-providers.md) plays in OIDC.
The **ID token** is a JWT whose `aud` "MUST contain the OAuth 2.0 client_id of the Relying Party": it
tells the client who signed in, and goes to no API. Validating it is [JWT
correctly](jwt-correctly.md); "token" is defined in [Session cookies vs JWTs](sessions-vs-jwts.md).
Clients are *confidential*, servers that can keep a secret, or *public*, browser and native apps that
cannot (RFC 6749 §2.1).

**Authorization code with PKCE**, step by step:

1. The client makes `state`, an OIDC `nonce` and a PKCE `code_verifier` (RFC 7636 §4.1: "high-entropy
   cryptographic random", 43 to 128 characters), keeps them, and redirects the browser to the
   authorization endpoint with `client_id`, `redirect_uri`, `scope`, `state`, `nonce` and
   `code_challenge` = BASE64URL(SHA-256(verifier)), `code_challenge_method=S256` (§4.2: "If the client
   is capable of using "S256", it MUST use "S256"").
2. The user signs in at the identity provider, which redirects to `redirect_uri` with a one-time
   `code`, the same `state`, and, under RFC 9207, its `iss`.
3. The client checks `state` (RFC 6749 §10.12) and sends the code and verifier to the token endpoint,
   authenticating itself if confidential. The server checks the verifier against the challenge.
4. The client receives an access token, an ID token and often a refresh token
   ([Refresh tokens](refresh-tokens.md)), validates the ID token (OIDC Core §3.1.3.7) and its `nonce`,
   and starts its own session, in a browser a cookie ([Cookie security](cookie-security.md)).

A code lives "10 minutes" at most (RFC 6749 §4.1.2, RECOMMENDED); a reused code is refused, and the
server "SHOULD revoke (when possible) all tokens previously issued based on that authorization code".

**Who must use PKCE.** RFC 9700 (January 2025) §2.1.1: "Public clients MUST use PKCE"; confidential
clients: "RECOMMENDED"; "With additional precautions, described in Section 4.5.3.2, confidential
OpenID Connect ... clients MAY use the nonce parameter" instead. The OAuth 2.1 draft
(draft-ietf-oauth-v2-1-18, December 2026, not yet an RFC) §7.5.1.1 requires PKCE unless the client is
confidential *and* the server has "reasonable assurance" it checks `nonce`; §7.5.2 forbids the `plain`
method.

**Redirect URIs.** The server sends the code wherever the accepted `redirect_uri` points. RFC 9700
§2.1: servers "MUST utilize exact string matching except for port numbers in localhost redirection
URIs of native apps"; §4.1.3 explains why patterns fail. Under a pattern, an *open redirector* (a page
that forwards the browser onwards) can pass the code on, if it forwards the query or the next page's
`Referer` carries it (§4.1.2, §4.2); §2.1 forbids open redirectors.

**Client credentials** (RFC 6749 §4.4): a machine client with no user authenticates and gets a token
for itself; "A refresh token SHOULD NOT be included" (§4.4.3). **Device authorization** (RFC 8628):
a device without a browser or keyboard shows a `user_code` and `verification_uri`, then polls the
token endpoint while the user approves on a phone, every `interval` seconds, "5 as the default"
(§3.2), plus 5 after each `slow_down` (§3.5).

**What OAuth 2.1 drops.** draft-18 §10 lists PKCE in the code grant, exact redirect URI matching, and
no implicit grant (`response_type=token`, the token in the URL) or password grant (the client collects
the password), following RFC 9700: clients "SHOULD NOT use the implicit grant" (§2.1.2), and the
password grant "MUST NOT be used" (§2.4). The device grant stays a separate RFC.

## Why it exists (what came before)

Apps that wanted a user's data elsewhere used to ask for that site's password. OAuth 2.0 (RFC 6749,
October 2012) replaced that with tokens; apps then used access tokens to log users in, which they
were never meant to prove, and OIDC added the ID token. PKCE (RFC 7636, 2015) was made for native
apps whose codes could be intercepted; RFC 9700 extends it to all clients, and OAuth 2.1 folds it in.

## Smallest example

A shop signs customers in through its identity provider as a confidential client: code flow with
PKCE, `state` and `nonce`, then a server-side session of its own, whose opaque ID is the cookie.
`store` is a shared key-value store with expiry: `put` with a lifetime in seconds, `get`, and
`take`, which reads and deletes. Authlib's Starlette integration keeps the three values in
Starlette's session, a signed cookie that carries its contents; after sign-in that cookie holds only
the session ID, so signing out can end the session on the server. Cookie names carry the `__Host-`
prefix ([Cookie security](cookie-security.md)).

```python
import os
import secrets

from authlib.integrations.starlette_client import OAuth
from fastapi import FastAPI, Request
from fastapi.responses import RedirectResponse
from starlette.middleware.sessions import SessionMiddleware

from store import store

ISSUER = "https://id.example.test/realms/shop"
REDIRECT_URI = "https://shop.example.test/callback"  # registered exactly

app = FastAPI()
app.add_middleware(SessionMiddleware, secret_key=os.environ["SESSION_SECRET"], https_only=True,
                   session_cookie="__Host-session", same_site="lax", max_age=8 * 3600)
oauth = OAuth()
oauth.register(
    "idp", client_id="shop-web", client_secret=os.environ["CLIENT_SECRET"],
    server_metadata_url=f"{ISSUER}/.well-known/openid-configuration",
    client_kwargs={"scope": "openid email", "code_challenge_method": "S256"})

@app.get("/login")
async def login(request: Request) -> RedirectResponse:
    # Makes state, nonce and the PKCE verifier; keeps them in request.session.
    response: RedirectResponse = await oauth.idp.authorize_redirect(request, REDIRECT_URI)
    return response

@app.get("/callback")
async def callback(request: Request) -> RedirectResponse:
    # Checks state, sends the verifier, validates the ID token and its nonce.
    tokens = await oauth.idp.authorize_access_token(request)
    claims = tokens["userinfo"]
    sid = secrets.token_urlsafe(32)
    await store.put(f"session:{sid}", {"iss": claims["iss"], "sub": claims["sub"]}, 8 * 3600)
    request.session.clear()
    request.session["sid"] = sid  # the signed cookie now carries only this opaque ID
    return RedirectResponse("/")
```

```typescript
import { randomBytes } from "node:crypto";
import cookieParser from "cookie-parser";
import express from "express";
import * as oidc from "openid-client";
import { store } from "./store.js";

const ISSUER = new URL("https://id.example.test/realms/shop");
const ORIGIN = "https://shop.example.test";
const REDIRECT_URI = `${ORIGIN}/callback`; // registered exactly
const config = await oidc.discovery(ISSUER, "shop-web", process.env.CLIENT_SECRET!);
const cookie = { httpOnly: true, secure: true, sameSite: "lax", path: "/" } as const;
type Login = { state: string; nonce: string; verifier: string };

export const app = express().use(cookieParser());

app.get("/login", async (_req, res) => {
  const login: Login = { state: oidc.randomState(), nonce: oidc.randomNonce(),
    verifier: oidc.randomPKCECodeVerifier() };
  const loginId = randomBytes(32).toString("base64url");
  await store.put(`login:${loginId}`, login, 600);
  res.cookie("__Host-login", loginId, { ...cookie, maxAge: 600_000 });
  res.redirect(oidc.buildAuthorizationUrl(config, {
    redirect_uri: REDIRECT_URI, scope: "openid email", state: login.state, nonce: login.nonce,
    code_challenge: await oidc.calculatePKCECodeChallenge(login.verifier),
    code_challenge_method: "S256",
  }).href);
});

app.get("/callback", async (req, res) => {
  const login = await store.take<Login>(`login:${req.cookies["__Host-login"]}`);
  res.clearCookie("__Host-login", cookie);
  if (!login) return void res.status(400).send("no sign-in in progress");
  // Checks state, sends the verifier, validates the ID token and its nonce.
  const tokens = await oidc.authorizationCodeGrant(config, new URL(req.originalUrl, ORIGIN), {
    expectedState: login.state, expectedNonce: login.nonce, pkceCodeVerifier: login.verifier,
  });
  const { iss, sub } = tokens.claims()!;
  const sid = randomBytes(32).toString("base64url");
  await store.put(`session:${sid}`, { iss, sub }, 8 * 3600);
  res.cookie("__Host-sid", sid, { ...cookie, maxAge: 8 * 3600_000 });
  res.redirect("/");
});
```

A report job (client credentials) and a TV app (device flow). Authlib 1.9.12's device grant is
server-side only; a hand-written Python poller, not shown, behaved like the TypeScript one.

```python
import os
from typing import Any

from authlib.integrations.httpx_client import AsyncOAuth2Client

TOKEN_URL = "https://id.example.test/realms/shop/protocol/openid-connect/token"  # from discovery

async def machine_token() -> dict[str, Any]:  # client credentials: no user involved
    async with AsyncOAuth2Client("reports-job", os.environ["JOB_SECRET"]) as client:
        token: dict[str, Any] = await client.fetch_token(TOKEN_URL, grant_type="client_credentials")
        return token
```

```typescript
import * as oidc from "openid-client";

const ISSUER = new URL("https://id.example.test/realms/shop");

export async function machineToken() { // client credentials: no user involved
  const job = await oidc.discovery(ISSUER, "reports-job", process.env.JOB_SECRET!);
  return oidc.clientCredentialsGrant(job);
}

export async function deviceSignIn() { // a TV app: public client, no browser
  const tv = await oidc.discovery(ISSUER, "tv-app", undefined, oidc.None());
  const grant = await oidc.initiateDeviceAuthorization(tv, { scope: "openid" });
  console.log(`On your phone, open ${grant.verification_uri} and enter ${grant.user_code}`);
  return oidc.pollDeviceAuthorizationGrant(tv, grant); // waits `interval`, backs off on slow_down
}
```

Run against Keycloak 26.8.3 (development mode, HTTPS on 127.0.0.1) with Authlib 1.9.12, FastAPI
0.168.3, openid-client 6.9.1 and Express 5.3.0, browser steps in headless Chromium 161.0.8219.4;
`shop-web` had exact redirect URIs `http://localhost:18701/callback` and `…18702/callback`, PKCE required.

| Step | Observed on Keycloak 26.8.3 |
|---|---|
| Sign in through either app | session holds `iss` and `sub` (read via a `/me` route added for the run); cookies `__Host-session`, `__Host-login`, `__Host-sid` set `HttpOnly; Secure; SameSite=Lax`, `Path=/`, no `Domain` |
| Same callback URL again; or `state` altered | rejected by both apps |
| `redirect_uri` with extra path or query, `/Callback`, trailing slash, other port | `Invalid parameter: redirect_uri` |
| Client registered as `http://localhost:18701/*`, asked for `/logout?next=https://evil.test` | accepted |
| No `code_challenge`, or `plain` | `invalid_request`; a client without the PKCE setting accepted no challenge |
| `response_type=token` | `unauthorized_client`: implicit and password grants off for clients made through the admin API, though discovery lists both |
| Wrong verifier, then the right one | `PKCE verification failed`, then `invalid_grant`: the code was used up |
| Code used twice | `invalid_grant`; the first use's access token then got 401 at `/userinfo` |
| ID and access tokens | RS256 JWTs, header `typ` `JWT`, so an `at+jwt` check ([JWT correctly](jwt-correctly.md)) rejects the access token; ID token `aud` the client, access token `aud` `account` |
| Client credentials | token for `service-account-reports-job`, no refresh token |
| Device flow | code `XXXX-XXXX`, `interval` 5, `expires_in` 600; an immediate second poll got `slow_down`; Keycloak asked to grant `tv-app` access; tokens after 5.1 s |

### Find the bug

The TypeScript app changes to have one cookie fewer: each pending sign-in is kept in `store` under its
`state`, which the identity provider sends back anyway. Pending sign-ins still expire after ten minutes
and are used once, PKCE is still required, and everything outside these handlers is as in the example.

```typescript
app.get("/login", async (_req, res) => {
  const login: Login = { state: oidc.randomState(), nonce: oidc.randomNonce(),
    verifier: oidc.randomPKCECodeVerifier() };
  await store.put(`login:${login.state}`, login, 600);
  res.redirect(oidc.buildAuthorizationUrl(config, {
    redirect_uri: REDIRECT_URI, scope: "openid email", state: login.state, nonce: login.nonce,
    code_challenge: await oidc.calculatePKCECodeChallenge(login.verifier),
    code_challenge_method: "S256",
  }).href);
});

app.get("/callback", async (req, res) => {
  const login = await store.take<Login>(`login:${req.query.state}`);
  if (!login) return void res.status(400).send("unknown or expired sign-in");
  const tokens = await oidc.authorizationCodeGrant(config, new URL(req.originalUrl, ORIGIN), {
    expectedState: login.state, expectedNonce: login.nonce, pkceCodeVerifier: login.verifier,
  });
  const { iss, sub } = tokens.claims()!;
  const sid = randomBytes(32).toString("base64url");
  await store.put(`session:${sid}`, { iss, sub }, 8 * 3600);
  res.cookie("__Host-sid", sid, { ...cookie, maxAge: 8 * 3600_000 });
  res.redirect("/");
});
```

<details><summary>Answer</summary>

The pending sign-in is found by `state` alone, so it belongs to no browser. Mallory starts a sign-in at
the shop, signs in at the identity provider as herself, stops before her browser follows the redirect
back, and sends that callback URL (her code, her `state`) to a victim. In the victim's browser the
store hands over Mallory's verifier and nonce, `state`, PKCE and `nonce` all pass, and the victim is
signed in as Mallory: whatever they save goes into her account. This is the CSRF against the redirect
URI of RFC 6749 §10.12. RFC 9700 §2.1.1: the PKCE challenge or nonce "MUST be transaction-specific and
securely bound to the client and the user agent in which the transaction was started".

Reproduced on Keycloak 26.8.3 in headless Chromium 161.0.8219.4, Mallory's sign-in driven with
Playwright's request API and redirects off, the victim in a fresh profile:

| Victim opens Mallory's callback URL | Faulty | Fixed |
|---|---|---|
| signed out | 200, `/me` gives Mallory's `sub` | 400 `no sign-in in progress` |
| signed in as alice | 200, now Mallory | 400, still alice |
| with an abandoned sign-in of their own pending | 200, now Mallory | 500, openid-client: unexpected `state` |

Alice's own sign-in worked in both. The Python example refused the URL in all three cases.

Fix: key the pending sign-in by a random ID in a cookie of the browser that started it. The `store.put`
line in `/login` becomes the first three lines; the first two lines of `/callback`, the last three.

```typescript
  const loginId = randomBytes(32).toString("base64url");
  await store.put(`login:${loginId}`, login, 600);
  res.cookie("__Host-login", loginId, { ...cookie, maxAge: 600_000 });
// ...
  const login = await store.take<Login>(`login:${req.cookies["__Host-login"]}`);
  res.clearCookie("__Host-login", cookie);
  if (!login) return void res.status(400).send("no sign-in in progress");
```

Keep the prefix. With the cookie named `login`, a page on `blog.shop.localhost` that set
`login=<her ID>; Domain=shop.localhost` signed the victim in as Mallory at `www.shop.localhost`; as
`__Host-login`, Chromium dropped it and the callback got 400. A plain-HTTP attacker can plant one too
([Cookie security](cookie-security.md)).

</details>

## Tradeoffs & when it's wrong

**Where a browser app's OAuth client runs.** RFC 10017 (August 2026) §6 lists three patterns "in
decreasing order of security"; this argues the first and the last. For the browser as client: no
backend, static hosting, APIs called from the page. Against: a public client, so PKCE without a
secret, and tokens in JavaScript that any script running in the page can use (§5). For a backend for
frontend (BFF, §6.1), a confidential client holding the tokens and giving the browser only a session
cookie: tokens never reach the page. Against: a server in every API call's path, CSRF to defend, one
more service to run. Recommendation: a BFF whenever the app has a backend; if it calls only its own
API, OIDC to sign in and its own session, without OAuth between frontend and backend (§7.1).

**Device flow or code flow.** For the device flow: it works where no sign-in page can be shown.
Against: remote phishing (RFC 8628 §5.4), where an attacker starts a flow on their own device and gets
a victim to enter the code; §5.4 recommends telling users they are authorizing a device and confirming
it is in their possession; Keycloak's screen read "Grant Access to tv-app" and confirmed nothing.
Recommendation: only for devices without a usable browser.

**Client credentials for jobs.** For: the job has its own identity, scopes and revocation, and does
not depend on a person's account. Against: a secret to store and rotate, and whoever holds it is the
job; OIDC Core §9's `private_key_jwt` signs with a key instead. The wider choice is
[Service-to-service auth](../authorization/service-to-service-auth.md).

### What would change the answer

- **Does the app only sign users in, or also call another party's API for them?** Only sign in: OIDC,
  the ID token, then your own session (RFC 10017 §7.1). An API too: keep the access token, limited to
  that API's audience and scopes (RFC 9700 §2.3).
- **Does a backend serve the browser app?** Then a BFF: a confidential client with PKCE, tokens on the
  server. With no backend, a public client that holds tokens in the page.
- **Can the device show a browser and take input?** If not, the device flow, its consent screen naming
  the device and asking the user to confirm holding it. If it can, the code flow: no phishing added.
- **Does the job act for no user?** Then client credentials, its own client and scopes. If it reads a
  person's data, a flow that person approves, so that they can revoke it.
- **Does the client accept sign-ins from more than one authorization server?** Then a mix-up defence:
  check `iss` in the authorization response (RFC 9207) or use one redirect URI per server (RFC 9700
  §2.1). With one server, checking the ID token's `iss` is enough.

## Failure modes & operational cost

- **Pattern redirect URIs.** Keycloak 26.8.3 accepted anything under `http://localhost:18701/*`, where
  one open redirect can hand out codes (RFC 9700 §4.1.2). Exact URIs mean a registration per environment.
- **PKCE allowed, not required.** A client without the setting accepted no challenge, the downgrade of
  RFC 9700 §4.8.
- **Retried code exchanges.** On Keycloak a failed exchange used the code up; a client retrying after a timeout
  gets `invalid_grant`, and the user starts again.
- **An access token taken as proof of sign-in.** It was issued for an API, maybe to another client;
  sign-in rests on an ID token whose `aud` is this client.

## Open questions / to verify

Checked in this session:

- Every RFC, draft-18 and OIDC Core section cited above and in Sources, read in this session.
- Snippets type-checked (`mypy --strict`, Authlib untyped; `tsc --strict`) and run against Keycloak.

Not checked:

- Hosted identity providers: none was called, so nothing here says what they accept.
- Whether openid-client 6.9.1 and Authlib 1.9.12 check RFC 9207's `iss` parameter.
- Pushed authorization requests (RFC 9126), DPoP, `private_key_jwt`; Keycloak console defaults.
- The history in "Why it exists" is from memory, apart from RFC numbers and dates.

## Sources

- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749), §1.4, §2.1, §4.1.2, §4.4, §10.12
- [RFC 7636 — Proof Key for Code Exchange](https://www.rfc-editor.org/rfc/rfc7636), §4.1, §4.2
- [RFC 8628 — OAuth 2.0 Device Authorization Grant](https://www.rfc-editor.org/rfc/rfc8628), §3.2, §3.5, §5.4
- [RFC 9207 — OAuth 2.0 Authorization Server Issuer Identification](https://www.rfc-editor.org/rfc/rfc9207)
- [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700)
- [RFC 10017 — OAuth 2.0 for Browser-Based Applications](https://www.rfc-editor.org/rfc/rfc10017), §5–§7.1
- [draft-ietf-oauth-v2-1-18 — The OAuth 2.1 Authorization Framework](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-18), §2.3.1, §7.5, §10
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html), §2, §3.1.3.7, §9
- [Authlib](https://docs.authlib.org/), [openid-client](https://github.com/panva/openid-client)
