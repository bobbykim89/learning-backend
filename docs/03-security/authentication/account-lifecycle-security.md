---
title: "Account lifecycle security: verification, password reset, enumeration resistance, session invalidation"
phase: 03-security
section: authentication
status: learning
updated: 2026-12-19
---

## What it is

Four processes around sign-in decide who controls an account: confirming its email address, replacing
a forgotten password, answering without revealing which accounts exist, and ending sessions when
credentials change. The first two email a **one-time token**: an opaque token in the sense of
[Session cookies vs JWTs](sessions-vs-jwts.md), checked by lookup, good for one use and one purpose.

**Email verification.** An address proves nothing until the user presents a token sent to it; until
then nothing should rely on it, such as linking accounts ([Identity
providers](identity-providers.md)). NIST SP 800-63B-4 §4.2.1.2 sets the rule for verifying a *recovery
address*: a confirmation code "with the same characteristics as a recovery code", meaning an issued
recovery code, at least six decimal digits' worth of randomness, valid at most "24 hours when sent to
an email address". The account's email becomes a recovery address once it receives reset links;
sign-up verification follows the rule by analogy. Changing the address takes full re-authentication
(OWASP ASVS 5.0 7.5.1), a confirmation at the new address and a notice to the old one (OWASP
Authentication Cheat Sheet, read 2026-12-18).

**Password reset tokens.** The OWASP Forgot Password Cheat Sheet (read 2026-12-18) asks that they be
"Randomly generated using a cryptographically safe algorithm", "Sufficiently long to protect against
brute-force attacks", "Stored securely", and "Single use and expire after an appropriate period".

- **Entropy and storage.** 256 random bits, stored as a SHA-256 digest, so a leaked table holds no
  usable link. A slow salted hash is for guessable secrets: NIST requires one for look-up secrets
  under 112 bits (§3.1.2.2), and [Refresh tokens](refresh-tokens.md) makes the same case.
- **Expiry, single use, one purpose.** NIST's ceiling for an emailed code is 24 hours (the hour below
  is a choice); redeeming deletes the token; an email-verification token cannot reset a password.
- **The link.** It uses HTTPS, and the reset page sends `Referrer-Policy: no-referrer` (OWASP), since
  the token is in its URL.
- **After the reset.** Every other outstanding link dies and every session ends, this topic's
  recommendation (OWASP asks for both after a suspected compromise, and otherwise allows asking the
  user about sessions); the user is notified (NIST §4.2.3; OWASP). The user then signs in normally:
  "Don't automatically log the user in" (OWASP). On an account with a second factor, the link replaces
  only the password; ASVS 6.4.3 requires a reset process "that does not bypass any enabled
  multi-factor authentication mechanisms" ([MFA](mfa-and-passkeys.md)).

**Enumeration resistance.** The OWASP Authentication Cheat Sheet: for login, password reset and
account creation, respond "with a generic error message" whether or not the account exists, for
example "Login failed; Invalid user ID or password." and "A link to activate your account has been
emailed to the address provided.", with the same status code. Sign-up for a taken address emails its
owner instead of saying so on screen. Time leaks too: OWASP's example is the "quick exit", a login
that skips the password check for an unknown user, and the Forgot Password sheet asks for responses
"in a consistent amount of time". Sign-up's gap is probably the widest, though unmeasured here: a
new address pays for a password hash (about 17 ms in the login rows below), a taken one only queues
an email. The taken-address path must cost what creating an account costs: hash the submitted
password anyway, or move both paths into the same background job. Throttling "prevents an attacker
from applying the enumeration at scale" ([Rate limiting and abuse prevention](../data-protection-and-operations/rate-limiting-as-security.md)).

**Ending sessions.** "Every session" means the user's server-side sessions and refresh-token families
(`revoke_user` in [Refresh tokens](refresh-tokens.md)). A self-contained access token keeps working
until its `exp` unless each request checks it ([Session cookies vs JWTs](sessions-vs-jwts.md)).

| Event | Sessions | Also |
|---|---|---|
| Password reset by email | every one | other reset links die; notify; no automatic sign-in |
| Password change while signed in | every other one, or offer it (ASVS 7.4.3); new ID for this one | require the current password (OWASP) |
| Second factor added or removed | every other one, or offer it (ASVS 7.4.3) | full re-authentication first (ASVS 7.5.1); notify (NIST §4.1.2.1) |
| Account disabled or deleted | every one (ASVS 7.4.2) | delete its factors and outstanding tokens |

## Why it exists (what came before)

Reset by email replaced security questions, which ASVS 6.4.2 now excludes, and help-desk calls.
Credential stuffing made a list of valid accounts worth stealing. Apart from ASVS, from memory.

## Smallest example

One-time tokens, password reset and login. `users_by_email` maps a lower-cased address to a
`User(id, email, password_hash)`; the hashing functions are from [Password storage](password-storage.md).
`send_email` is the email port, whose template turns a token into a link. `end_sessions` deletes the
user's server-side sessions and revokes their refresh-token families.

```python
import asyncio
import hashlib
import secrets
import time
from collections.abc import Coroutine
from dataclasses import dataclass

from passwords import hash_password, verify_password
from ports import end_sessions, send_email
from users import User, users_by_email

RESET_TTL = 3600
GENERIC = {"detail": "If an account uses that address, we have emailed it a reset link."}
DUMMY_HASH = hash_password("example-only-not-a-password")

@dataclass
class OneTimeToken:
    user_id: str
    purpose: str  # "verify-email" or "reset-password"
    expires_at: float

tokens: dict[str, OneTimeToken] = {}  # keyed by SHA-256 of the token, never the token
background: set[asyncio.Task[None]] = set()

def digest(token: str) -> str:
    return hashlib.sha256(token.encode()).hexdigest()

def issue(user_id: str, purpose: str, ttl: float) -> str:
    token = secrets.token_urlsafe(32)
    tokens[digest(token)] = OneTimeToken(user_id, purpose, time.time() + ttl)
    return token

def redeem(token: str, purpose: str) -> str | None:
    record = tokens.pop(digest(token), None)  # single use, valid or not
    if record is None or record.purpose != purpose or record.expires_at <= time.time():
        return None
    return record.user_id

def in_background(job: Coroutine[None, None, None]) -> None:
    task = asyncio.create_task(job)  # runs after the handler returns; not awaited
    background.add(task)
    task.add_done_callback(background.discard)

async def request_reset(email: str) -> dict[str, str]:
    in_background(send_reset_link(email))  # the same work for every address
    return GENERIC

async def send_reset_link(email: str) -> None:
    user = users_by_email.get(email.strip().lower())
    if user is not None:
        await send_email("reset-link", user.email, issue(user.id, "reset-password", RESET_TTL))

async def reset_password(token: str, new_password: str) -> bool:
    user_id = redeem(token, "reset-password")
    user = next((u for u in users_by_email.values() if u.id == user_id), None)
    if user is None:
        return False
    for d in [d for d, t in tokens.items() if t.user_id == user.id]:
        del tokens[d]  # every other link for this user, before the first await
    user.password_hash = await asyncio.to_thread(hash_password, new_password)
    end_sessions(user.id)
    in_background(send_email("password-changed", user.email, ""))  # the notice
    return True

async def login(email: str, password: str) -> User | None:
    user = users_by_email.get(email.strip().lower())
    stored = user.password_hash if user else DUMMY_HASH
    ok = await asyncio.to_thread(verify_password, stored, password)
    return user if user and ok else None
```

```typescript
import { createHash, randomBytes } from "node:crypto";
import { hashPassword, verifyPassword } from "./passwords.js";
import { endSessions, sendEmail } from "./ports.js";
import { usersByEmail, type User } from "./users.js";

const RESET_TTL_MS = 3600_000;
export const GENERIC = { detail: "If an account uses that address, we have emailed it a reset link." };
const DUMMY_HASH = await hashPassword("example-only-not-a-password");

type Purpose = "verify-email" | "reset-password";
type OneTimeToken = { userId: string; purpose: Purpose; expiresAt: number };
const tokens = new Map<string, OneTimeToken>(); // keyed by SHA-256 of the token, never the token

const digest = (token: string) => createHash("sha256").update(token).digest("hex");

export function issue(userId: string, purpose: Purpose, ttlMs: number): string {
  const token = randomBytes(32).toString("base64url");
  tokens.set(digest(token), { userId, purpose, expiresAt: Date.now() + ttlMs });
  return token;
}

export function redeem(token: string, purpose: Purpose): string | undefined {
  const record = tokens.get(digest(token));
  tokens.delete(digest(token)); // single use, valid or not
  if (!record || record.purpose !== purpose || record.expiresAt <= Date.now()) return undefined;
  return record.userId;
}

function inBackground(job: () => Promise<void>): void {
  setImmediate(() => job().catch((err) => console.error("background job failed", err)));
}

export async function requestReset(email: string) {
  inBackground(() => sendResetLink(email)); // the same work for every address
  return GENERIC;
}

async function sendResetLink(email: string): Promise<void> {
  const user = usersByEmail.get(email.trim().toLowerCase());
  if (user) await sendEmail("reset-link", user.email, issue(user.id, "reset-password", RESET_TTL_MS));
}

export async function resetPassword(token: string, newPassword: string): Promise<boolean> {
  const userId = redeem(token, "reset-password");
  const user = [...usersByEmail.values()].find((u) => u.id === userId);
  if (!user) return false;
  for (const [d, t] of tokens) if (t.userId === user.id) tokens.delete(d); // other links, pre-await
  user.passwordHash = await hashPassword(newPassword);
  endSessions(user.id);
  inBackground(() => sendEmail("password-changed", user.email, ""));
  return true;
}

export async function login(email: string, password: string): Promise<User | undefined> {
  const user = usersByEmail.get(email.trim().toLowerCase());
  const ok = await verifyPassword(user?.passwordHash ?? DUMMY_HASH, password);
  return user && ok ? user : undefined;
}
```

`create_task` starts the job once the handler yields; Node needs `setImmediate`, as an async function
runs synchronously up to its first `await`. Called directly, both gave the same results: a reset link
worked once; a second use, an expired token, a verification token and an older reset link all failed;
the sessions and the old password were gone. An unknown address got the same response and no email.
Two links redeemed at once: one reset, one failure, as the other links die before the hash's `await`.
A shared store needs that deletion in the redeeming transaction, or a reset version checked on write.

**Measured timing.** The naive handlers, not shown, differ from the code above only here: the naive
reset looks the user up and awaits `send_email` in the handler when the account exists; the naive
login returns before hashing for an unknown email. Each server ran alone on 127.0.0.1, its email port
posting to a stub mail API on 127.0.0.1 that answered 202 at once. A client sent 1,000 requests each
for an existing and an unknown address, shuffled, one at a time on one connection, after 50 warm-ups.
Medians in milliseconds, 10th–90th percentile:

| Handler | Python, existing | Python, unknown | Node, existing | Node, unknown |
|---|---|---|---|---|
| Reset, naive | 1.83 (1.72–2.03) | 0.80 (0.73–0.93) | 0.91 (0.76–1.20) | 0.60 (0.53–0.74) |
| Reset, above | 0.94 (0.77–1.41) | 0.93 (0.77–1.39) | 0.54 (0.50–0.71) | 0.54 (0.50–0.70) |
| Login, naive | 17.28 (16.72–18.27) | 0.92 (0.76–1.10) | 16.92 (16.49–18.35) | 0.69 (0.55–0.86) |
| Login, above | 17.44 (17.22–18.46) | 17.44 (17.21–18.43) | 17.14 (16.72–18.23) | 17.13 (16.72–18.28) |

Setup: AMD Ryzen 7 5800X (8 cores, 16 threads), Linux, a shared desktop (load average 1.3 to 4.5; one
Python run disturbed by other load was repeated); Python 3.14.8 with FastAPI 0.168.3, uvicorn 0.58.0
(one worker) and httpx 0.29.0 for the port; Node 24.24.0 with Express 5.3.0 and the built-in `fetch`;
Argon2id at m=19456, t=2 (argon2-cffi 25.1.0, argon2 0.45.3). A real mail provider is farther away
than a local stub, so the naive gap is a floor. A first fix that stopped awaiting the send but kept the
lookup in the handler still left 0.12 ms in Express (n=400).

In Python the job above is a partial fix. It leaves the reset response flat, but it runs on the same
event loop, and the next request pays for it: sent right after a reset for an existing address, a
request took 1.14 ms (p90 1.37), against 0.78 ms (p90 0.98) after an unknown one (n=999 and 1,000), a
third of the naive gap. An attacker chooses when to send, so pairing each reset with an immediate
follow-up reads it. Node showed no such gap here (0.56 against 0.55 ms). A separate worker ([Phase 6 —
Task queues in practice](../../06-async-and-distributed/task-queue-libraries.md)) takes the work out
of the process; not measured.

### Find the bug

The shop now answers at `shop.example` and `shop.example.de` from one deployment, and a reset email
should link back to the site the user asked from, so the handler builds the link and the email
template takes it whole. One load balancer forwards everything arriving on port 443 to the app. The
reset page is as above.

```python
from fastapi import FastAPI, Request
from pydantic import BaseModel

from lifecycle import GENERIC, RESET_TTL, in_background, issue
from ports import send_email
from users import users_by_email

app = FastAPI()

class ResetRequest(BaseModel):
    email: str

async def send_reset_link(email: str, site: str) -> None:
    user = users_by_email.get(email.strip().lower())
    if user is not None:
        token = issue(user.id, "reset-password", RESET_TTL)
        await send_email("reset-link", user.email, f"https://{site}/reset?token={token}")

@app.post("/password-reset", status_code=202)
async def request_reset(body: ResetRequest, request: Request) -> dict[str, str]:
    in_background(send_reset_link(body.email, request.url.hostname or "shop.example"))
    return GENERIC
```

<details><summary>Answer</summary>

`request.url.hostname` comes from the request's `Host` header, which the client chooses. Mallory
asks for a reset of `ana@example.test` with `Host: evil.example`; the load balancer forwards it, and
the shop sends Ana a genuine email linking to `https://evil.example/reset?token=…`. If Ana clicks,
Mallory's server receives the token, and Mallory resets Ana's password on the real site. OWASP Forgot
Password Cheat Sheet: "Don't rely on the Host header while creating the reset URLs"; "The URL should
either be hard-coded, or validated against a list of trusted domains."

Reproduced with curl against uvicorn on 127.0.0.1: with `Host: evil.example` the email held
`https://evil.example/reset?token=…`, and that token reset Ana's password. With the fix, the same
request linked to `https://shop.example`, and `Host: shop.example.de` still to `shop.example.de`.

Fix: choose the site from a configured list. Add `SITES = {"shop.example", "shop.example.de"}`, and
the handler's first line becomes:

```python
    host = request.url.hostname
    in_background(send_reset_link(body.email, host if host in SITES else "shop.example"))
```

</details>

## Tradeoffs & when it's wrong

**Generic answers or helpful ones.** For helpful: "no account with that address" spares a user who
mistyped a support ticket, and "already registered, sign in" keeps sign-up moving; OWASP: generic
messages are "a User Experience (UX) matter". For generic: nobody can list your users for credential
stuffing or targeted phishing, and membership alone can be sensitive. Recommendation: generic for
login and reset, where it costs little; generic sign-up, emailing the existing owner, where membership
is sensitive; elsewhere accept the sign-up leak and throttle it.

**End sessions automatically or ask.** For automatic: the session of whoever prompted the reset dies
even if the user never thinks of it. For asking: a password changed on a laptop need not sign out the
phone. OWASP allows both. Recommendation: a reset ends every session, since resets often follow a
compromise; a signed-in change ends the others or offers to.

### What would change the answer

- **Is membership itself sensitive (health, dating, a business's customer list)?** Then generic
  sign-up too, with an email to the existing owner, and accept the support cost. If membership is
  public anyway (public profiles, usernames on posts), generic messages buy little: throttle instead.
- **Does the reset handler call something slow only when the account exists?** If the signal matters,
  move the job, lookup included, out of the process to a queue; out of the handler alone was enough in
  Node here, not in Python. If it already does the same work for every address, measure first.
- **Is every session server-side state?** Then a reset ends them by the next request. If access tokens
  are JWTs checked without a lookup, they live until `exp`: keep them short or add a per-request check.
- **Does the account have a second factor?** Then the emailed link replaces only the password, and the
  next login still asks for the factor. If not, whoever reads the mailbox owns the account: keep the
  link's lifetime short and urge the user to add a second factor.
- **Is the app served under several host names?** Then links come from a configured list. If under
  one, hard-code it.

## Failure modes & operational cost

- **Raw tokens in the table.** A leak or a backup becomes a set of working reset links.
- **A reset that leaves sessions alive.** An attacker already signed in stays signed in.
- **Enumeration through another door.** A different status code, an API error, or a sign-up form
  gives away what the login hides (OWASP).
- **A dummy hash cheaper than a real one.** `DUMMY_HASH` must cost what the slowest format on file
  costs: if legacy hashes awaiting migration ([Password storage](password-storage.md)) verify more
  slowly than the dummy, a slow failure says the account exists.
- **Jobs lost with the process.** An in-process task dies on restart, and the email never comes; a
  durable queue retries, at the cost of running one.

## Open questions / to verify

Checked in this session:

- OWASP Forgot Password (GitHub source, last commit 2026-11-16), Authentication (2026-12-05) and
  Session Management (2026-12-09) Cheat Sheets; OWASP ASVS 5.0 (GitHub master) 6.4.2, 6.4.3, 7.4.2,
  7.4.3, 7.5.1; NIST SP 800-63B-4 (final) §3.1.2.2, §4.1.2.1, §4.2.1.2, §4.2.2.2, §4.2.3.
- Snippets type-checked (`mypy --strict`, `tsc --strict`) and run with the versions above; Find the
  bug reproduced and the fix shown to stop it; Starlette's `request.url.hostname` followed `Host`.

Not checked:

- Timing over a network, under concurrent load, with a real mail provider, or with a separate worker.
- Sign-up timing for a new against a taken address: unmeasured; there is no sign-up snippet here.
- `Referrer-Policy` on the reset page, in a browser; how identity providers handle all of this.

## Sources

- [OWASP Forgot Password Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html) (read 2026-12-18)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) (read 2026-12-18)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) (read 2026-12-18)
- [OWASP ASVS 5.0 — V6 Authentication, V7 Session Management](https://github.com/OWASP/ASVS/tree/master/5.0/en) (read 2026-12-18)
- [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html), §4.1.2.1, §4.2
- [Starlette — Requests](https://www.starlette.io/requests/)
