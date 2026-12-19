---
title: "Refresh tokens: rotation, reuse detection, revocation, token families"
phase: 03-security
section: authentication
status: learning
updated: 2026-12-18
---

## What it is

A sign-in yields two tokens ([Session cookies vs JWTs](sessions-vs-jwts.md) defines the kinds):

- An **access token**, short-lived, sent with every API request. Often a JWT checked without a lookup
  ([JWT correctly](jwt-correctly.md)), so it cannot be ended before its `exp`.
- A **refresh token**, longer-lived, an opaque token sent only to the endpoint that issues access
  tokens. RFC 6749 §1.5: refresh tokens "are never sent to resource servers".

**Why split them.** A short access token bounds how long a leaked one works; the refresh token,
checked against server state, is where revocation takes effect. RFC 6819 §3.3: the server "can revoke
the refresh token at any time, causing the granted access to be revoked once the current access token
expires. Because of this, a short access token lifetime is important if timely revocation is a high
priority."

**Lifetimes.** No source gives one number. RFC 6819 §5.1.5.2 lists what decides them, among them the
"risk associated with token leakage" and the "duration until the modification of an access grant
should take effect", with examples from "a few minutes (e.g., for payment transactions)" to "hours
(e.g., read access to contacts)". RFC 9700 §4.14.2: refresh tokens "SHOULD expire if the client has
been inactive for some time". The snippets' 15 minutes, 14 days and 10 seconds are examples.

**Rotation, reuse detection, token families.** For public clients (browser and native apps,
"incapable of maintaining the confidentiality of their credentials", RFC 6749 §2.1), RFC 9700 (January
2025) §4.14.2 requires sender-constrained refresh tokens (bound to a key the client holds: DPoP, RFC
9449, or mutual TLS, RFC 8705) or rotation:

> the authorization server issues a new refresh token with every access token refresh response. The
> previous refresh token is invalidated [...] The authorization server cannot determine which party
> submitted the invalid refresh token, but it will revoke the active refresh token.

The chain of tokens descended from one sign-in is a **token family**. Presenting a token that was
already rotated is **reuse**, and it revokes the whole family: the thief's copy and the user's.

**The two-tab race.** Two tabs of one app, or two threads of a mobile app, hold refresh token R1 and
both send it. The first rotates it; the second is reuse, and the user is signed out though nothing was
stolen. A **grace window** accepts a just-rotated token for a few seconds. The snippets give such a
request an access token but no refresh token, and leave the family alone; for those seconds, a thief's
replay goes unnoticed too. This helps only when the refreshers share one token store (the browser's
cookie jar when the token is an `HttpOnly` cookie, or one app's storage), so the late one next uses R2.
A refresher that keeps its own copy still holds R1, and its next refresh is reuse.

**Storage on the server.** Keep a SHA-256 digest of each refresh token, so a leaked table cannot be
replayed. A password hash's salt and slowness defend guessable secrets
([Password storage](password-storage.md)); a 256-bit random token cannot be guessed, and a plain digest
can be looked up by index. RFC 6819 §5.1.4.1.3: "Typical approaches are to store hashes instead or to
encrypt credentials", adding a salt "If the credential lacks a reasonable entropy level".

**Revocation.** Sign-out revokes the presented token's family; a password change, every family of the
user. RFC 9700 §4.14.2: servers "MAY revoke refresh tokens automatically" on "password change" or
"logout at the authorization server". Access tokens already issued work until `exp`. Which account
events must end sessions is [Account lifecycle security](account-lifecycle-security.md).

## Why it exists (what came before)

OAuth 2.0 (RFC 6749, October 2012) introduced refresh tokens; RFC 6819 (January 2013) §5.2.2.3
described rotation and warned it "may cause problems in clustered environments".

## Smallest example

A module `refresh_tokens`, storing in memory in one process: sign-in starts a family; `refresh`
rotates, detects reuse and applies the grace window; sign-out and password change revoke. `issue_token`
is the 15-minute JWT from [Session cookies vs JWTs](sessions-vs-jwts.md). Between reading a token and
marking it used there is no `await` and, called from FastAPI `async def` endpoints, no thread switch.

```python
import hashlib
import secrets
import time
from dataclasses import dataclass

from sessions import issue_token

IDLE_TTL = 14 * 24 * 3600  # a refresh token unused for this long expires
GRACE = 10  # seconds during which a just-rotated token still gets an access token

@dataclass
class Family:  # every refresh token descended from one sign-in
    user_id: str
    revoked: bool = False

@dataclass
class RefreshToken:
    family_id: str
    expires_at: float
    used_at: float | None = None

families: dict[str, Family] = {}
tokens: dict[str, RefreshToken] = {}  # keyed by SHA-256 of the token, never the token

def digest(token: str) -> str:
    return hashlib.sha256(token.encode()).hexdigest()

def new_refresh_token(family_id: str) -> str:
    token = secrets.token_urlsafe(32)
    tokens[digest(token)] = RefreshToken(family_id, time.time() + IDLE_TTL)
    return token

def sign_in(user_id: str) -> tuple[str, str]:
    family_id = secrets.token_urlsafe(16)
    families[family_id] = Family(user_id)
    return issue_token(user_id), new_refresh_token(family_id)

def refresh(presented: str) -> tuple[str, str | None] | None:
    now = time.time()
    token = tokens.get(digest(presented))
    if token is None or token.expires_at <= now:
        return None
    family = families[token.family_id]
    if family.revoked:
        return None
    if token.used_at is not None:  # this token was rotated before
        if now - token.used_at <= GRACE:
            return issue_token(family.user_id), None
        family.revoked = True
        return None
    token.used_at = now
    return issue_token(family.user_id), new_refresh_token(token.family_id)

def sign_out(presented: str) -> None:
    token = tokens.get(digest(presented))
    if token is not None:
        families[token.family_id].revoked = True

def revoke_user(user_id: str) -> None:  # after a password change
    for family in families.values():
        if family.user_id == user_id:
            family.revoked = True
```

```typescript
import { createHash, randomBytes } from "node:crypto";
import { issueToken } from "./sessions.js";

const IDLE_TTL_MS = 14 * 24 * 3600_000; // a refresh token unused for this long expires
const GRACE_MS = 10_000; // a just-rotated token still gets an access token this long

type Family = { userId: string; revoked: boolean }; // every token from one sign-in
type RefreshToken = { familyId: string; expiresAt: number; usedAt?: number };

const families = new Map<string, Family>();
const tokens = new Map<string, RefreshToken>(); // keyed by SHA-256 of the token

const digest = (token: string) => createHash("sha256").update(token).digest("hex");

function newRefreshToken(familyId: string): string {
  const token = randomBytes(32).toString("base64url");
  tokens.set(digest(token), { familyId, expiresAt: Date.now() + IDLE_TTL_MS });
  return token;
}

export async function signIn(userId: string): Promise<[string, string]> {
  const familyId = randomBytes(16).toString("base64url");
  families.set(familyId, { userId, revoked: false });
  return [await issueToken(userId), newRefreshToken(familyId)];
}

export async function refresh(presented: string): Promise<[string, string?] | undefined> {
  const now = Date.now();
  const token = tokens.get(digest(presented));
  if (!token || token.expiresAt <= now) return undefined;
  const family = families.get(token.familyId)!;
  if (family.revoked) return undefined;
  if (token.usedAt !== undefined) { // this token was rotated before
    if (now - token.usedAt <= GRACE_MS) return [await issueToken(family.userId)];
    family.revoked = true;
    return undefined;
  }
  token.usedAt = now;
  const next = newRefreshToken(token.familyId);
  return [await issueToken(family.userId), next];
}

export function signOut(presented: string): void {
  const token = tokens.get(digest(presented));
  if (token) families.get(token.familyId)!.revoked = true;
}

export function revokeUser(userId: string): void { // after a password change
  for (const family of families.values()) if (family.userId === userId) family.revoked = true;
}
```

Run behind FastAPI 0.168.3 and Express 5.3.0 on 127.0.0.1 (PyJWT 2.15.1, jose 6.3.1), with the same
results. The race used a fixed interleaving: both tabs read R1 before either sent it; tab A sent it
at *t* and had its answer by *t* + 3 ms; tab B sent its copy of R1 at *t* + 100 ms.

| Step | `GRACE` 0 | `GRACE` 10 s |
|---|---|---|
| Tab A refreshes with R1 | 200, access token and R2 | 200, access token and R2 |
| Tab B refreshes with R1, 100 ms later | 401: reuse, family revoked | 200, access token only |
| Tab A refreshes with R2, 1 s later | 401: the user is signed out | 200, access token and R3 |
| R1 replayed 12 s after its rotation | — | 401: reuse, family revoked |
| Tab A refreshes with R3 after that | — | 401 |

Called directly, with the clock moved: `sign_out` ended the phone's family, not the laptop's, and the
phone's access token still verified; `revoke_user` ended both. A thief who used a stolen R1 *first*
got R2; the user's R1 two seconds later got only an access token; the user's next refresh, 15 minutes
on, was reuse and revoked the family, the thief's R2 with it. A token unused for 14 days was refused.

### Find the bug

A banking app adapts the example, importing its dataclasses, `digest`, `families` and `tokens` from
`refresh_tokens`. Its rule: a sign-in lasts at most 30 days, then the user enters the password again,
so that a stolen or lost phone stops working within a month. Each device signs in separately. The
team dropped the grace window; sign-out and password change are as in the example.

```python
import secrets
import time

from refresh_tokens import Family, RefreshToken, digest, families, tokens
from sessions import issue_token

SIGN_IN_TTL = 30 * 24 * 3600

def new_refresh_token(family_id: str) -> str:
    token = secrets.token_urlsafe(32)
    tokens[digest(token)] = RefreshToken(family_id, time.time() + SIGN_IN_TTL)
    return token

def sign_in(user_id: str) -> tuple[str, str]:
    family_id = secrets.token_urlsafe(16)
    families[family_id] = Family(user_id)
    return issue_token(user_id), new_refresh_token(family_id)

def refresh(presented: str) -> tuple[str, str] | None:
    now = time.time()
    token = tokens.get(digest(presented))
    if token is None or token.expires_at <= now:
        return None
    family = families[token.family_id]
    if family.revoked:
        return None
    if token.used_at is not None:
        family.revoked = True
        return None
    token.used_at = now
    return issue_token(family.user_id), new_refresh_token(token.family_id)
```

<details><summary>Answer</summary>

Every rotation starts a new 30 days: `new_refresh_token` dates each token's expiry from *now*, so the
code enforces 30 days without use, not 30 days since sign-in. Whoever holds the phone, or a copy of
its refresh token, refreshes at least every 30 days and stays signed in for ever; reuse detection never
fires, because the owner's other devices are in other families. The app's own rule, 30 days from
sign-in, is what the code breaks. Two rules stated for browser apps say the same, and apply here by
analogy: RFC 10017 (August 2026) §6.3.2.3, servers "MUST NOT, upon issuing a rotated refresh token,
extend the lifetime of the new refresh token beyond the lifetime of the initial refresh token if the
refresh token has a preestablished expiration time"; and OAuth 2.1 (draft-ietf-oauth-v2-1-18, still a
draft) §9.3.2, "Refresh Tokens for Browser-Based Applications".

Reproduced by calling the code with the clock moved and the stolen token refreshed every six days: on
day 90 it still got access tokens. With the fix, refreshes worked until day 24 and were refused on
day 30.

Fix: set the expiry once, at sign-in, and pass it on unchanged. In `refresh`, the last line becomes
`return issue_token(family.user_id), new_refresh_token(token.family_id, token.expires_at)`.

```python
def new_refresh_token(family_id: str, expires_at: float) -> str:
    token = secrets.token_urlsafe(32)
    tokens[digest(token)] = RefreshToken(family_id, expires_at)
    return token

def sign_in(user_id: str) -> tuple[str, str]:
    family_id = secrets.token_urlsafe(16)
    families[family_id] = Family(user_id)
    return issue_token(user_id), new_refresh_token(family_id, time.time() + SIGN_IN_TTL)
```

</details>

## Tradeoffs & when it's wrong

**Rotation or sender-constrained tokens.** For rotation: plain bearer tokens, no keys in the client,
and theft shows up as reuse. Against: a write on every refresh, the two-tab race, and lost responses;
OAuth 2.1 draft-18 §4.3.3: "a failure to deliver the refresh token response (e.g., due to a network
error) can leave the client holding only an invalidated refresh token, forcing a new authorization
flow". For DPoP or mTLS binding: a stolen token is useless without the client's private key, and
concurrent refreshes are harmless. Against: every client must create, guard and use a key, and the
server must check proofs. Neither binding was built here.

**Grace window or strict reuse detection.** For a window: refreshers that share one token store do
not sign the user out by refreshing together. Against: for its length a replay passes silently, and a
thief who rotated first is caught only at the user's next refresh, as the run showed. It does nothing
for refreshers with separate copies: the late one's next refresh, one access-token lifetime on, is
reuse, as the direct-call run showed. The alternative, one refresh at a time per client, keeps
detection strict and moves the work into every client. Recommendation: strict detection where the
client can serialize refreshes; a window of seconds, sized to how far apart concurrent refreshes
arrive, where several refreshers share one store and cannot be serialized (tabs sharing an `HttpOnly`
cookie). Refreshers with separate copies need serializing, or separate sign-ins.

**Idle expiry or a fixed sign-in lifetime.** Idle expiry alone, as in the smallest example, keeps an
active user, or a thief who keeps the token in use, signed in for ever. A lifetime fixed at sign-in and
carried through rotation, as in the fix, makes everyone sign in again on schedule. For browser apps
RFC 10017 §6.3.2.3 requires one or the other, and its example pairs a 10-minute access token with a
refresh token that lasts 8 hours from the first authorization.

### What would change the answer

- **Is the client public (browser, mobile) or confidential (a server with credentials)?** Public:
  rotation or sender-constrained tokens are required (RFC 9700 §4.14.2). Confidential: the token is
  usable only by its client already (RFC 9700 §2.2.2), so rotation is optional.
- **Can the client hold a private key and prove possession on each refresh?** Then sender-constrained
  tokens avoid rotation's race and lost responses. If not, rotation.
- **Can several refreshers sharing one token store refresh at once (tabs on one cookie, threads)?**
  Then a grace window of seconds, or serialized refreshes. If one refresher at a time, strict reuse
  detection; if they keep separate copies, a window does not help: serialize, or sign each in.
- **Must a stolen or lost device stop working by a fixed date?** Then a lifetime fixed at sign-in and
  never extended. If inactivity is the only concern, idle expiry alone.
- **How soon must sign-out or a password change cut off API access?** Within one access-token
  lifetime: revoking families is enough. Within seconds: add a per-request check of access tokens
  ([Session cookies vs JWTs](sessions-vs-jwts.md)).

## Failure modes & operational cost

- **Read, then mark, as two database statements.** On PostgreSQL 18.7 at `READ COMMITTED`, two
  sessions both read R1 as unused and both marked it: two live tokens in one family, no reuse seen.
  With one statement, `UPDATE refresh_tokens SET used_at = now() WHERE digest = $1 AND used_at IS NULL
  RETURNING family_id`, the second session waited on the first's row lock and then matched no row.
- **An in-memory store behind several instances.** Reuse presented to another instance goes unseen;
  the store must be shared.
- **Revoking only the presented token.** The thief's newer token in the same family keeps working.
- **Raw tokens in the table.** A database leak or backup becomes a set of live sign-ins.

## Open questions / to verify

Checked in this session:

- RFC 6749 §1.5, §2.1; RFC 6819 §3.3, §5.1.4.1.3, §5.1.5.2, §5.2.2.3; RFC 9700 §2.2.2, §4.14; RFC
  10017 §6.3.2.3; draft-ietf-oauth-v2-1-18 §4.3.3, §9.3.2; PostgreSQL 18 docs §13.2.1.
- Snippets type-checked (`mypy --strict`, `tsc --strict`) and run as described; FastAPI ran `async
  def` endpoints on uvicorn's main thread; Find the bug reproduced and the fix shown to stop it.

Not checked:

- How identity providers implement grace windows: no vendor documentation read, no provider run.
- Browser APIs for one refresh at a time across tabs (Web Locks, `BroadcastChannel`).
- DPoP (RFC 9449) and mTLS-bound (RFC 8705) refresh tokens, beyond RFC 9700's summary.
- The history in "Why it exists" is from memory, apart from the RFC dates and RFC 6819's warning.

## Sources

- [RFC 6749 — The OAuth 2.0 Authorization Framework](https://www.rfc-editor.org/rfc/rfc6749), §1.5, §2.1
- [RFC 6819 — OAuth 2.0 Threat Model and Security Considerations](https://www.rfc-editor.org/rfc/rfc6819), §3.3, §5.1.4.1.3, §5.1.5.2, §5.2.2.3
- [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://www.rfc-editor.org/rfc/rfc9700), §2.2.2, §4.14
- [RFC 10017 — OAuth 2.0 for Browser-Based Applications](https://www.rfc-editor.org/rfc/rfc10017), §6.3.2.3
- [draft-ietf-oauth-v2-1-18 — The OAuth 2.1 Authorization Framework](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-18), §4.3.3, §9.3.2
- [PostgreSQL 18 — Transaction isolation](https://www.postgresql.org/docs/18/transaction-iso.html), §13.2.1
