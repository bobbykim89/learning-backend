---
title: "Session cookies vs JWTs: the real tradeoffs, and why \"stateless\" isn't free"
phase: 03-security
section: authentication
status: learning
updated: 2026-12-18
---

## What it is

After login, every request carries a credential that ties it to the login
([Authentication vs authorization vs accounting](../foundations/authn-authz-accounting.md)). In
Phase 3 these words have one meaning each:

- A **session** is the authenticated state a login starts and that logout or expiry ends. NIST SP
  800-63B-4 §5.1: its continuity "SHALL be based on the possession of a session secret that is issued
  by the session host at the time of authentication". A session that exists before login, a guest's
  or one waiting for a second factor, is a *pre-login session*: the same mechanism, nobody signed in.
- A **token** is a credential string presented with requests. RFC 6750 §1.2's *bearer token* is one
  that "any party in possession of the token" can use. Tokens come in two kinds:
  - an **opaque token** is random and means nothing without the server's store, so the server checks
    it by lookup. A **session ID** is the opaque token of a **server-side session**, whose state the
    server keeps.
  - a **self-contained token** carries the state inside it, signed by the issuer. The usual format is
    a JWT (RFC 7519), whose claims (`sub`, `exp`, roles) anyone with the key can verify without a
    lookup. Verifying one correctly is [JWT correctly](jwt-correctly.md).

The choice is between a session ID and a self-contained token: where the session's state lives. That
decides how a session ends.

**What "stateless" saves.** No store read on each request, and no store for every instance to share
([Phase 10 — Session storage](../../10-scaling/session-storage.md)). Any service holding the key, or
the public key, verifies a JWT by itself.

**What it then costs.** A JWT stays valid until its `exp`, whatever happens on the server. Logout
deletes the client's copy; any other copy keeps working. Ending a JWT early takes one of:

- **A short lifetime**, so the damage window is the JWT's lifetime; a refresh token restores the
  login ([Refresh tokens](refresh-tokens.md)).
- **A denylist** of revoked JWT IDs (`jti`), kept until each JWT's `exp` and checked on every
  request: a store read per request again, though from a smaller store.
- **A per-user cut-off**, "JWTs issued before T are void", for "sign out everywhere": again a lookup
  per request, keyed by user.
- **Rotating the signing key**, which ends every JWT at once
  ([Phase 1 — Architecture decision records](../../01-architecture/architecture-decision-records.md)
  has an example).

**Size and readability.** In the runs below, a session ID was 43 characters. The smallest JWT was
169 to 185 characters, and 280 to 296 with an email, two roles and a tenant. Every request carries
this. A JWT's payload is base64url, not encrypted: anyone who holds the JWT can read the claims.
RFC 7519 §12: "Omitting privacy-sensitive information from a JWT is the simplest way of minimizing
privacy issues".

**Where each fits:**

| Client | Usual fit |
|---|---|
| Browser, one site | Server-side session in a cookie ([Cookie security](cookie-security.md)) |
| Browser, several first-party sites on different domains | A central login that gives each site its own session ([OAuth 2.1 and OIDC](oauth-and-oidc.md)) |
| Native or mobile app | A token in the `Authorization` header: a short-lived JWT plus refresh token, or an opaque token checked by lookup |
| Third-party API clients | OAuth access tokens, self-contained (JWT) or opaque |
| One service calling another | [Service-to-service auth](../authorization/service-to-service-auth.md) |

In a browser the credential belongs in an `HttpOnly` cookie, whichever kind it is. NIST §5.1: session
secrets "SHOULD NOT be placed in insecure locations (e.g., HTML5 Local Storage)" because of XSS. The
OWASP Session Management Cheat Sheet: "Do not store authentication tokens, session IDs, JWTs, refresh
tokens, or any credential in `localStorage` or `sessionStorage`."

## Why it exists (what came before)

Server-side sessions came first: state in the server's memory, its key in a cookie. Many servers
brought shared session stores or sticky load balancing. JWT (RFC 7519, May 2015) grew out of the OAuth
and OpenID Connect work, where parties that share no database must verify an identity provider's
assertion. "Stateless" then spread to plain browser logins, which pay the revocation cost without
having many verifiers.

## Smallest example

A server-side session and a JWT, both in memory. Session IDs are 256 random bits; OWASP asks for at
least 64 bits of entropy, and NIST §5.1 for secrets "at least 64 bits in length". JWTs are HS256 with
a 32-byte random key, verified against an allowed algorithm list (RFC 8725 §3.1, §3.5). Without the
`revoked` lines, JWT verification reads no shared state.

```python
import secrets
import time
from dataclasses import dataclass
from typing import Any

import jwt

SESSION_TTL = 8 * 3600
TOKEN_TTL = 15 * 60

@dataclass
class Session:
    user_id: str
    expires_at: float

sessions: dict[str, Session] = {}

def start_session(user_id: str) -> str:
    sid = secrets.token_urlsafe(32)
    sessions[sid] = Session(user_id, time.time() + SESSION_TTL)
    return sid

def session_user(sid: str) -> str | None:
    session = sessions.get(sid)
    return session.user_id if session and session.expires_at > time.time() else None

def end_session(sid: str) -> None:
    sessions.pop(sid, None)

KEY = secrets.token_bytes(32)
revoked: dict[str, int] = {}  # jti -> exp; an entry can go once exp has passed

def issue_token(user_id: str, **claims: Any) -> str:
    now = int(time.time())
    return jwt.encode({**claims, "sub": user_id, "jti": secrets.token_urlsafe(16),
                       "iat": now, "exp": now + TOKEN_TTL}, KEY, algorithm="HS256")

def verified_claims(token: str) -> dict[str, Any]:
    return jwt.decode(token, KEY, algorithms=["HS256"],
                      options={"require": ["sub", "jti", "exp"]})

def token_user(token: str) -> str | None:
    try:
        claims = verified_claims(token)
    except jwt.InvalidTokenError:
        return None
    if claims["jti"] in revoked:
        return None
    return str(claims["sub"])

def revoke_token(token: str) -> None:
    claims = verified_claims(token)
    revoked[claims["jti"]] = claims["exp"]
```

```typescript
import { randomBytes } from "node:crypto";
import { SignJWT, errors, jwtVerify, type JWTPayload } from "jose";

const SESSION_TTL_MS = 8 * 3600_000;
type Session = { userId: string; expiresAt: number };
const sessions = new Map<string, Session>();

export function startSession(userId: string): string {
  const sid = randomBytes(32).toString("base64url");
  sessions.set(sid, { userId, expiresAt: Date.now() + SESSION_TTL_MS });
  return sid;
}

export function sessionUser(sid: string): string | undefined {
  const session = sessions.get(sid);
  return session && session.expiresAt > Date.now() ? session.userId : undefined;
}

export function endSession(sid: string): void {
  sessions.delete(sid);
}

const key = randomBytes(32);
const revoked = new Map<string, number>(); // jti -> exp; an entry can go once exp has passed

export function issueToken(userId: string, claims: JWTPayload = {}): Promise<string> {
  return new SignJWT(claims).setProtectedHeader({ alg: "HS256" }).setSubject(userId)
    .setJti(randomBytes(16).toString("base64url")).setIssuedAt().setExpirationTime("15m")
    .sign(key);
}

async function verifiedClaims(token: string) {
  const { payload } = await jwtVerify<{ sub: string; jti: string; exp: number }>(token, key, {
    algorithms: ["HS256"], requiredClaims: ["sub", "jti", "exp"],
  });
  return payload;
}

export async function tokenUser(token: string): Promise<string | undefined> {
  try {
    const claims = await verifiedClaims(token);
    return revoked.has(claims.jti) ? undefined : claims.sub;
  } catch (err) {
    if (err instanceof errors.JOSEError) return undefined;
    throw err;
  }
}

export async function revokeToken(token: string): Promise<void> {
  const claims = await verifiedClaims(token);
  revoked.set(claims.jti, claims.exp);
}
```

Run with PyJWT 2.15.1 on Python 3.14.8 and jose 6.3.1 on Node 24.24.0, with the same results:

| Step | Session ID | JWT |
|---|---|---|
| Right after login | `ana` | `ana` |
| Logout (`end_session`; the client discards its JWT), then a copy is replayed | rejected | **`ana`**, until `exp` |
| After `revoke_token` (denylist) | — | rejected |
| Clock moved past `exp`, or signed with another key | — | rejected |

The Python JWTs were 16 characters longer: PyJWT's header also carries `"typ":"JWT"`.

### Find the bug

Guests get a session too, with no `userId`, so their cart survives until checkout, and the guest's
cart carries over at sign-in. The login route checks the password, then calls `signIn` with the `sid`
cookie it received and sets the cookie to the ID returned.

```typescript
import { randomBytes } from "node:crypto";

type Session = { userId?: string; cart: string[]; expiresAt: number };
const sessions = new Map<string, Session>();
const TTL_MS = 8 * 3600_000;
const newId = () => randomBytes(32).toString("base64url");

export function sessionFor(sid: string | undefined): Session | undefined {
  const session = sid ? sessions.get(sid) : undefined;
  return session && session.expiresAt > Date.now() ? session : undefined;
}

export function signIn(currentSid: string | undefined, userId: string): string {
  const current = sessionFor(currentSid);
  if (currentSid && current) {
    current.userId = userId;
    current.expiresAt = Date.now() + TTL_MS;
    return currentSid;
  }
  const sid = newId();
  sessions.set(sid, { userId, cart: [], expiresAt: Date.now() + TTL_MS });
  return sid;
}
```

<details><summary>Answer</summary>

The session ID survives sign-in. Whoever knew the guest ID before login now holds a signed-in
session. This is session fixation, which RFC 6265bis §8.4 describes in three steps. The attacker gets a
guest ID by visiting the shop, then plants it in the victim's browser; a sibling subdomain can set a
cookie for the parent domain ([Cookie security](cookie-security.md)). The victim signs in, and the
attacker uses the same ID.

Reproduced against Express 5.3.0 on 127.0.0.1. The attacker's `GET /cart` returned a guest `sid`.
The victim's `POST /login`, sent with that cookie (the planting step simulated), returned the same
`sid`, and the attacker's `GET /me` with it returned `200 {"user":"ana",…}`. With the fix, login
returned a new `sid`, the attacker's `GET /me` returned 401, and the victim's cart was carried over.

Fix: issue a new ID at sign-in and delete the old one. The OWASP Session Management Cheat Sheet makes
this a rule: "Renew the Session ID After Any Privilege Level Change".

```typescript
export function signIn(currentSid: string | undefined, userId: string): string {
  const cart = sessionFor(currentSid)?.cart ?? [];
  if (currentSid) sessions.delete(currentSid);
  const sid = newId();
  sessions.set(sid, { userId, cart, expiresAt: Date.now() + TTL_MS });
  return sid;
}
```

</details>

## Tradeoffs & when it's wrong

**The case for server-side sessions.** Ending a session works on the next request, as the run showed.
Permission changes apply at once, because roles are looked up, not carried. The credential is short
and reveals nothing, and every web framework supports it. The cost: a store read on every
authenticated request, from a store all instances share, whose outage takes down every signed-in route.

**The case for JWTs.** Verification needs only a key, so any number of services, regions or edge
nodes authenticate a request without calling anything, and no store outage signs users out. With
asymmetric keys, parties that share no secret can verify, and claims carry the context a service
needs. The cost: no ending a JWT before `exp` without a lookup; stale claims (a removed role stays
until expiry); several hundred bytes per request; readable claims; and keys to rotate and distribute.

**Recommendation.** For a browser application on one site, a server-side session in a cookie. Use
JWTs where many independent verifiers make the store read expensive or impossible, keep their
lifetime short, and write down how long a revoked user's JWT keeps working. A common split is a
cookie session at the edge of the system and short-lived JWTs between its services.

### What would change the answer

- **Must logout, a password change or a disabled account take effect on the next request?** Then a
  server-side session, or a JWT with a denylist read on every request. If a lag of the JWT's
  lifetime is acceptable, short-lived JWTs alone.
- **Does the application that checks the credential also issue it?** Then a session ID, in a cookie
  for a browser or the `Authorization` header for a native app; a JWT would save one lookup and add
  size and the revocation problem. If another party issues it (an identity provider, or an
  authorization server for other companies' clients), a JWT verified with the issuer's public key.
- **Do several independent services authenticate the same caller?** Then signed JWTs, verified with a
  published public key, spare each service a call. If one application serves every request, the
  session lookup is one read in a process that already has a database connection.
- **Can permissions change mid-session and need to apply at once?** Then sessions, or a per-request
  lookup of roles. If roles change rarely and minutes of lag are acceptable, claims in a JWT work.
- **Would the claims you need expose personal or business data to the client?** Then keep them
  server-side, in a session. If the JWT carries only an opaque subject ID, readability costs little.

## Failure modes & operational cost

- **Logout that only forgets the JWT.** A copy taken earlier keeps working until `exp`, as the run
  showed.
- **A denylist in each instance's memory.** With several instances, a revocation reaches only the one
  that handled it. The denylist, like a session store, must be shared.
- **A denylist lookup that fails open.** An error read as "not revoked" turns revocation off silently;
  fail closed ([Defense in depth, least privilege, fail-closed](../foundations/security-principles.md)).
- **Session ID or JWT in `localStorage`.** One XSS reads it and sends it elsewhere, where it works
  from any machine until it ends.

## Open questions / to verify

Checked in this session:

- NIST SP 800-63B-4 (pages.nist.gov edition dated 2025-08-26) §5.1. RFC 6750 §1.2. RFC 7519 §12 and
  date. RFC 8725 §3.1, §3.5. RFC 6265bis-22 §8.4. OWASP Session Management Cheat Sheet (GitHub
  source, last commit 2026-12-09), read 2026-12-18: entropy, `localStorage` and session ID renewal.
- Snippets type-checked (`mypy --strict`, `tsc --strict`) and run with the versions above; Find the
  bug reproduced on Express 5.3.0, and the fix shown to stop it.

Not checked:

- Header size limits at proxies and servers, where large JWTs fail; they vary and were not tested.
- NIST §5.1 mentions device-bound session credentials (DBSC), "emerging", which prove possession of a
  session secret instead of presenting it. Not read or tried.
- The history in "Why it exists" is from memory, apart from RFC 7519's date.

## Sources

- [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html), §5.1
- [RFC 6750 — OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750), §1.2
- [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519), §12
- [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725), §3.1, §3.5
- [draft-ietf-httpbis-rfc6265bis-22 — Cookies: HTTP State Management Mechanism](https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-rfc6265bis-22), §8.4
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) (read 2026-12-18)
- [PyJWT documentation](https://pyjwt.readthedocs.io/)
- [jose (panva)](https://github.com/panva/jose)
