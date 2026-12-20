---
title: "Rate limiting and abuse prevention as security controls"
phase: 03-security
section: data-protection-and-operations
status: learning
updated: 2026-12-20
---

## What it is

Throttling caps how often something cheap to automate can be tried: a password guess, a reset email,
a text message. OWASP's Credential Stuffing Prevention Cheat Sheet (read 2026-12-20) names the
attacks: brute force ("Testing multiple passwords … against a single account"), credential stuffing
(pairs "obtained from the breach of another site") and spraying ("a single weak password against a
large number of different accounts"). Enumeration's generic answers are [Account lifecycle
security](../authentication/account-lifecycle-security.md)'s, resource limits [OWASP API Top
10](../application-vulnerabilities/owasp-api-top-10.md)'s (API4), counting algorithms [Phase 10 —
Rate limiting algorithms](../../10-scaling/rate-limiting-algorithms.md)'s, coordination across
instances [Phase 10 — Distributed rate limiting](../../10-scaling/distributed-rate-limiting.md)'s.

**Every limit has a key,** and each key misses something:

| Key | Stops | Misses, or costs |
|---|---|---|
| Account (the email typed) | brute force on one account, from any number of addresses | spraying; anyone can spend the account's budget |
| Client address | spraying from one address | stuffing from many addresses; users behind one NAT share a budget |
| Address range (IPv6 /64, as the snippets key it; IPv4 /24) | one host rotating addresses in its block | residential botnets; neighbours in the range (/24 not run here) |
| Device (a cookie from a past sign-in) | lets known devices past a hot account key | new devices, cleared cookies (not run here) |
| Tenant | one customer's users exhausting a shared resource | attacks inside the tenant; one tenant's attack blocks its own users |

**The client address behind a proxy.** A client may send `X-Forwarded-For: 198.51.100.9`; the proxy
appends the address it saw, giving `198.51.100.9, 203.0.113.7`. Entries appended by proxies you run
are facts; the left-most is whatever the client wrote. RFC 7239 §8.1, of the standard `Forwarded`
field: "the chain of IP addresses listed before the request came to the proxy cannot be trusted".
Express's `trust proxy` defaults to `false`, the socket address; `true` takes "the left-most entry";
a number trusts that many hops from whoever connects ("Express behind proxies", read 2026-12-20).
Uvicorn trusts 127.0.0.1 and ::1 by default and takes the right-most untrusted entry: from
127.0.0.1, that header set the address in Uvicorn 0.58.0, not in Express 5.3.0, so both snippets
name the proxy.

## Why it exists (what came before)

Guessing was once one attacker on one account, answered by a lockout. Breach corpuses and proxy
networks changed that: toolkits "distribute requests across a large volume of unique IP addresses",
which "may defeat both IP block-lists and rate limiting" (the cheat sheet). NIST SP 800-63B-4 §3.2.2
(final, edition of 2025-08-26) still caps guessing, at "no more than 100" consecutive failures for
one authenticator on one account, "by disabling that authenticator".

## Smallest example

Sign-in, `POST /tenants/{tenant_id}/session`, counts every attempt before hashing, in one fixed
window, under the client address and under the email typed (as its `email_lookup`: no email in the
table, and case variants share a key), with one PostgreSQL 18.7 statement. The first refusal per key
per window is an [Audit logging](audit-logging.md) record; later ones only count, so a flood of
refusals is not a flood of audit writes:

```sql
CREATE TABLE throttle_counters (       -- owned by content_owner, like the audit tables
  key          text NOT NULL,          -- 'addr:203.0.113.7', or 'acct:' and the email_lookup in hex
  window_start timestamptz NOT NULL,
  attempts     integer NOT NULL,
  PRIMARY KEY (key, window_start));
GRANT SELECT, INSERT, UPDATE, DELETE ON throttle_counters TO content_app;
-- hourly: DELETE FROM throttle_counters WHERE window_start < now() - interval '1 hour';
```

Python (FastAPI 0.168.3, Uvicorn 0.58.0, psycopg 3.3.10, psycopg-pool 3.3.4, Pydantic 2.14.4):

```python
import os
import re
from ipaddress import IPv6Address, ip_address, ip_network
from typing import Annotated
from uuid import uuid4
import uvicorn
from fastapi import Depends, FastAPI, Path, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse, Response
from psycopg_pool import ConnectionPool
from pydantic import BaseModel, ConfigDict, Field
from accounts import find_account, verify_password  # Password storage; hashes for unknown accounts too
from audit import AuditEvent, append  # Audit logging
from field_crypto import email_lookup  # Encryption and key management
from keys import AUDIT_KEY, INDEX_KEY  # loaded from Vault at startup

TRUSTED_PROXY = os.environ["TRUSTED_PROXY"]  # the reverse proxy's address or subnet
LIMITS = {"addr": 50, "acct": 20}  # sign-in attempts per 15-minute window
HIT = """INSERT INTO throttle_counters AS c VALUES (%s, date_bin('15 min', now(), '2000-01-01'), 1)
  ON CONFLICT (key, window_start) DO UPDATE SET attempts = c.attempts + 1
  RETURNING attempts, ceil(extract(epoch FROM c.window_start + interval '15 min' - now()))::int"""
TenantId = Annotated[str, Path(pattern=r"^[1-9][0-9]{0,17}$")]
app = FastAPI(max_body_size=100 * 1024)
pool = ConnectionPool(os.environ["DATABASE_URL"], min_size=10, max_size=10, timeout=5, open=True)  # host and database only; the credential is Secrets management's
class Email(BaseModel):  # Pydantic itself refuses a lone surrogate ("string_unicode")
    model_config = ConfigDict(extra="forbid")
    email: str = Field(min_length=3, max_length=254)
class Login(Email):
    password: str = Field(min_length=1, max_length=1024)
@app.exception_handler(RequestValidationError)  # the default echoes the input: the password, or a 500
async def invalid(_request: Request, _exc: RequestValidationError) -> JSONResponse:
    return JSONResponse({"detail": "invalid request"}, 422)
async def login_body(request: Request) -> Login:  # JSON as Express reads it (FastAPI's own takes UTF-16)
    media, _, charset = request.headers.get("content-type", "").lower().replace(" ", "").replace('"', "").partition(";")
    try:
        if media != "application/json" or charset not in ("", "charset=utf-8"):
            raise ValueError("content type")
        return Login.model_validate_json((await request.body()).decode("utf-8-sig"))  # BOM dropped, as Express does
    except ValueError:  # UnicodeDecodeError and Pydantic's ValidationError are both ValueErrors
        raise RequestValidationError([]) from None
def client_addr(raw: str | None) -> tuple[str | None, str]:
    """(source_addr, limiter key): port and zone dropped, IPv4-mapped unmapped, IPv6 keyed by its /64."""
    text = re.sub(r"^\[(.*)\]$|^\[(.*)\]:\d+$|^([\d.]+):\d+$", r"\1\2\3", (raw or "").strip()).partition("%")[0]
    try:
        ip = ip_address(text)
    except ValueError:
        return None, "-"
    ip = ip.ipv4_mapped if isinstance(ip, IPv6Address) and ip.ipv4_mapped else ip
    return str(ip), str(ip) if ip.version == 4 else str(ip_network(f"{ip}/64", strict=False))
def over_limit(keys: dict[str, str], limits: dict[str, int]) -> tuple[bool, bool, int]:
    """Counts this attempt under every key: (refused, first refusal in the window, seconds left)."""
    with pool.connection() as conn:
        hits = [(limits[name], conn.execute(HIT, (key,)).fetchone() or (0, 0)) for name, key in keys.items()]
    return (any(n > limit for limit, (n, _) in hits), any(n == limit + 1 for limit, (n, _) in hits),
            max(left for _, (_, left) in hits))
def record(action: str, tenant: int, actor: str | None, target: str | None, reason: str | None, addr: str | None) -> None:
    with pool.connection() as conn:  # one transaction, committed when the block ends
        append(conn, AUDIT_KEY, AuditEvent(tenant, actor, None, action, "user", target or "unknown",
                                           "denied" if reason else "allowed", reason, str(uuid4()), addr))
@app.post("/tenants/{tenant_id}/session")
def sign_in(tenant_id: TenantId, body: Annotated[Login, Depends(login_body)], request: Request) -> Response:
    tenant, (addr, where) = int(tenant_id), client_addr(request.client.host if request.client else None)
    lookup = email_lookup(INDEX_KEY, tenant, body.email)
    refused, first, left = over_limit({"addr": f"addr:{where}", "acct": f"acct:{lookup.hex()}"}, LIMITS)
    with pool.connection() as conn:
        account = find_account(conn, tenant, lookup)
    target = account and account[0]
    if refused:
        if first:
            record("session.create", tenant, None, target, "throttled", addr)
        return JSONResponse({"detail": "too many attempts"}, 429, {"Retry-After": str(left)})
    ok = verify_password(account, body.password)  # no connection held while hashing
    record("session.create", tenant, target if ok else None, target, None if ok else "bad_password", addr)
    if not ok:
        return JSONResponse({"detail": "invalid email or password"}, 401)
    return Response(status_code=204)  # write the session (Session cookies vs JWTs) in its audit record's transaction
if __name__ == "__main__":
    uvicorn.run(app, host=os.environ["LISTEN_HOST"], port=8001, proxy_headers=True, forwarded_allow_ips=TRUSTED_PROXY)
```

TypeScript (Express 5.3.0, pg 8.23.1, Zod 4.6.7, Node 24.24.0):

```typescript
import { randomUUID } from "node:crypto";
import { isIP } from "node:net";
import express, { type NextFunction, type Request, type Response } from "express";
import pg from "pg";
import { z } from "zod";
import { findAccount, verifyPassword } from "./accounts.js"; // Password storage; hashes for unknown accounts too
import { append } from "./audit.js"; // Audit logging
import { emailLookup } from "./fieldCrypto.js"; // Encryption and key management
import { AUDIT_KEY, INDEX_KEY } from "./keys.js"; // loaded from Vault at startup

const env = (name: string): string => process.env[name] || (() => { throw new Error(`${name} is not set`); })();
const LIMITS = { addr: 50, acct: 20 }; // sign-in attempts per 15-minute window
const HIT = `INSERT INTO throttle_counters AS c VALUES ($1, date_bin('15 min', now(), '2000-01-01'), 1)
  ON CONFLICT (key, window_start) DO UPDATE SET attempts = c.attempts + 1
  RETURNING attempts, ceil(extract(epoch FROM c.window_start + interval '15 min' - now()))::int AS left`;
const TENANT = /^[1-9][0-9]{0,17}$/;
const text = (min: number, max: number) => z.string().refine((s) => s.isWellFormed() && [...s].length >= min
  && [...s].length <= max);
const Login = z.strictObject({ email: text(3, 254), password: text(1, 1024) });
const pool = new pg.Pool({ connectionString: env("DATABASE_URL"), max: 10, connectionTimeoutMillis: 5000 }); // host and database only; the credential is Secrets management's
export const app = express();
app.set("trust proxy", env("TRUSTED_PROXY")); // the reverse proxy's address or subnet; the default trusts none
app.use(express.json({ type: "application/json", limit: "100kb", verify: (_req, _res, buf, charset) => {
  if (charset !== "utf-8") throw new Error("charset"); // body-parser would decode any "utf-*"
  new TextDecoder("utf-8", { fatal: true }).decode(buf); } })); // and refuse bytes that are not UTF-8
const canon = (v6: string) => new URL(`http://[${v6}]`).hostname.slice(1, -1); // RFC 5952, as Python prints
const hextets = (v6: string) => { const [head, tail] = v6.split("::").map((p) => (p ? p.split(":") : []));
  return tail ? [...head, ...Array<string>(8 - head.length - tail.length).fill("0"), ...tail] : head; };
/** Audit address and limiter key: port and zone dropped, IPv4-mapped unmapped, IPv6 keyed by its /64. */
function clientAddr(raw: string | undefined): { addr: string | null; key: string } {
  const text = (raw ?? "").trim().replace(/^\[(.*)\]$|^\[(.*)\]:\d+$|^([\d.]+):\d+$/, "$1$2$3").split("%")[0];
  if (isIP(text) === 4) return { addr: text, key: text };
  if (isIP(text) !== 6) return { addr: null, key: "-" };
  const h = hextets(canon(text));
  if (h.slice(0, 5).every((g) => g === "0") && h[5] === "ffff") {
    const v4 = h.slice(6).flatMap((g) => [parseInt(g, 16) >> 8, parseInt(g, 16) & 255]).join(".");
    return { addr: v4, key: v4 };
  }
  return { addr: canon(text), key: `${canon(`${h.slice(0, 4).join(":")}::`)}/64` };
}
/** Counts this attempt under every key: refused, first refusal in the window, seconds left. */
async function overLimit(keys: Record<string, string>, limits: Record<string, number>) {
  let [refused, first, left] = [false, false, 0];
  for (const [name, key] of Object.entries(keys)) {
    const { attempts, left: l } = (await pool.query<{ attempts: number; left: number }>(HIT, [key])).rows[0];
    [refused, first] = [refused || attempts > limits[name], first || attempts === limits[name] + 1];
    left = Math.max(left, l);
  }
  return { refused, first, left };
}
async function record(action: string, tenant: bigint, actor: string | null, target: string | null,
  reason: string | null, addr: string | null): Promise<void> {
  const db = await pool.connect();
  try {
    await db.query("BEGIN");
    await append(db, AUDIT_KEY, { tenantId: tenant, actorRef: actor, onBehalfOf: null, action, targetType: "user",
      targetId: target ?? "unknown", outcome: reason ? "denied" : "allowed", reason, requestId: randomUUID(),
      sourceAddr: addr });
    await db.query("COMMIT");
  } catch (err) { await db.query("ROLLBACK"); throw err; } finally { db.release(); }
}
app.post("/tenants/:tenantId/session", async (req, res) => {
  const body = Login.safeParse(req.body);
  if (!TENANT.test(req.params.tenantId) || !body.success) return void res.status(422).json({ detail: "invalid request" });
  const tenant = BigInt(req.params.tenantId), { addr, key: where } = clientAddr(req.ip); // after the proxy step
  const lookup = emailLookup(INDEX_KEY, tenant, body.data.email);
  const keys = { addr: `addr:${where}`, acct: `acct:${lookup.toString("hex")}` };
  const { refused, first, left } = await overLimit(keys, LIMITS);
  const account = await findAccount(pool, tenant, lookup), target = account?.actorRef ?? null;
  if (refused) {
    if (first) await record("session.create", tenant, null, target, "throttled", addr);
    return void res.status(429).set("Retry-After", String(left)).json({ detail: "too many attempts" });
  }
  const ok = await verifyPassword(account, body.data.password);
  await record("session.create", tenant, ok ? target : null, target, ok ? null : "bad_password", addr);
  if (!ok) return void res.status(401).json({ detail: "invalid email or password" });
  res.status(204).end(); // write the session (Session cookies vs JWTs) in its audit record's transaction
});
app.use((err: { status?: number }, _req: Request, res: Response, _next: NextFunction) => {
  const status = err.status === 413 ? 413 : err.status !== undefined && err.status < 500 ? 422 : 500;
  res.status(status).json({ detail: status === 500 ? "internal error" : "invalid request" });
});
if (import.meta.main) app.listen(8002, env("LISTEN_HOST"));
```

**What each key stopped** (`ATTACK`), identical in both runtimes, behind a stand-in proxy that
appends the peer as nginx's `$proxy_add_x_forwarded_for` does, clients on distinct loopback
addresses. Thirty guesses at one account, from one address or 30: 20 × 401, then 429. One address
spraying 60 accounts: 50 × 401, then 429. Stuffing 200 accounts once each from 200 addresses:
200 × 401, no key fired. Twenty guesses at `ana`, then her right password from elsewhere: 429,
locked out for the window. Guesses cycling `ana@`, `ANA@`, `Ana@Example.com`: one key. An address
sent as `ip:port`, `[v6]:port` or `::ffff:`-mapped got the bare address's key and `source_addr`; 60
addresses in one IPv6 /64 got 50 × 401, then 429, each full address recorded. Malformed input (bad
fields or tenant IDs, over-long values, lone surrogates, invalid UTF-8, another charset, non-JSON,
over 100 KiB) got the same status in both and was never counted.

**Proxy trust** (`ATTACK`): 60 sign-ins on 60 accounts from one client, each with a spoofed
`X-Forwarded-For` (one value, two, or two header lines). With the proxy's address trusted, as in the
snippets: 50 × 401, then 429, every `source_addr` the real client. With Uvicorn `"*"`, Express
`true`, or Express `1` and the client connecting directly: 60 × 401 and 60 `source_addr` values of
the client's choosing. With the proxy untrusted, all are keyed as the proxy: after one client's 50,
another's right password got 429. Neither read `Forwarded` or `X-Real-IP`.

**The counter under a burst** (`RACE`). 100 concurrent wrong guesses at one account from 100
addresses, three runs per runtime: each time exactly 20 reached the password check and one
`throttled` record was written. Reading the count, deciding, then running the same upsert let
through 27, 22 and 22 in Python and 33, 58 and 84 in Node, with up to nine `throttled` records.

### Find the bug

A reset request may send an email, so it is throttled per client and per account:

```python
from mail import enqueue_reset_link  # in the module above; Account lifecycle security's worker
RESET_LIMITS = {"addr": 10, "acct": 3}  # reset requests per 15-minute window
GENERIC = {"detail": "If an account uses that address, we have emailed it a reset link."}
@app.post("/tenants/{tenant_id}/password-reset")
def request_reset(tenant_id: TenantId, body: Email, request: Request) -> JSONResponse:
    tenant, (addr, where) = int(tenant_id), client_addr(request.client.host if request.client else None)
    lookup = email_lookup(INDEX_KEY, tenant, body.email)
    with pool.connection() as conn:
        account = find_account(conn, tenant, lookup)
    target = account and account[0]
    keys = {"addr": f"reset-addr:{where}"} | ({"acct": f"reset-acct:{target}"} if target else {})
    refused, first, left = over_limit(keys, RESET_LIMITS)
    if refused:
        if first:
            record("password_reset.request", tenant, None, target, "throttled", addr)
        return JSONResponse({"detail": "too many requests"}, 429, {"Retry-After": str(left)})
    record("password_reset.request", tenant, None, target, None, addr)
    enqueue_reset_link(tenant, lookup)
    return JSONResponse(GENERIC, 202)
```

<details><summary>Answer</summary>

`keys` gets its `acct` entry only when `find_account` returns a row, so a fourth request for a
registered address is refused and one for an unknown address never is: the 429 answers what
`GENERIC` hides. Observed (`ATTACK`, Python): `ana@example.com`, `ANA@Example.COM` and
`user007@example.net` got 202, 202, 202, 429, `nobody@example.com` four 202s, and over ten
candidates, each request from a fresh address, the fourth answer picked out the three registered
ones. The extra statement is also a timing signal (not measured). Keyed on what was typed, as below,
all ten were refused on the fourth request; both versions queued 21 jobs for real accounts, and
after three requests for bo, bo's own got a 429:

```python
    keys = {"addr": f"reset-addr:{where}", "acct": f"reset-acct:{lookup.hex()}"}
```

</details>

## Tradeoffs & when it's wrong

**Lockout, throttling or a challenge.** For lockout: only it caps an account's total, as NIST's
100-failure rule does. Against: OWASP's Authentication Cheat Sheet warns it can be used "to cause a
denial of service by locking out other users' accounts", as 20 requests did to `ana`. For
throttling: damage is bounded and the account recovers alone. Against: 20 per 15 minutes is 1,920
guesses a day, far past NIST's 100, and the account key is still a short lockout anyone can trigger.
For a challenge (a CAPTCHA, or MFA when an attempt looks unusual): nobody is locked out. Against:
CAPTCHAs fall to "tools or services" (the Credential Stuffing sheet), and all users pay friction.
Recommendation, this topic's own: throttle as shown; at NIST's cap of consecutive failures require a
reset, as OWASP suggests; challenge rather than refuse while the account key is hot.

**What the response reveals.** RFC 6585 §4: a 429 "MAY include a Retry-After header" and "MUST NOT be
stored by a cache"; RFC 9110 §10.2.3 allows a date or `delay-seconds` (here, the seconds left). It
tells the attacker the limit, so they pace under it. A silent refusal (401 without checking) hides it
and tells the owner their right password is wrong; NIST §8.1.1: "inform users how long they have to wait".

**Where the counter lives.** PostgreSQL: no new service, at one write per attempt. Process memory:
free, but four instances allow four times the limit. Redis or the edge: [Phase 10 — Distributed rate
limiting](../../10-scaling/distributed-rate-limiting.md). Sign-in here fails closed with its database;
a separate store forces the choice in [Security principles](../foundations/security-principles.md).

### What would change the answer

- **Is the service reachable only through proxies you run?** Then trust exactly their addresses in
  both frameworks. If clients can also connect directly, never a hop count; with no proxy, trust none.
- **Do most accounts have a second factor or a passkey?** Then a stuffed password gets nothing and the
  account limit can be generous. If not, stuffing passes every key: add breached-password checks.
- **Can a throttled owner recover alone, through a reset email?** Then a strict account limit and
  NIST's cap cost little. If not, challenge instead of refusing, since anyone can spend the budget.
- **Do many real users share one address (offices, schools, carrier NAT)?** Then loosen the address
  limit or score rather than refuse. If not, a tight address limit stops spraying cheaply.
- **Does the flow cost money or reach a person (SMS, email)?** Then key it on the recipient too and
  cap the day's spend (API4). If not, the address and account keys are enough.

## Failure modes & operational cost

- **Trusting the client's header** (`true`, `"*"`, a hop count clients can reach): a fresh budget per
  request, audit addresses the attacker chose. Trusting nobody behind a proxy: one shared budget.
- **Address formats.** Before `client_addr`, Express kept a proxy's port (a new key per connection,
  and a 500 when the audit record refused it) and, listening on `::ffff:127.0.0.1`, recorded
  `::ffff:127.0.0.41` where Uvicorn said `127.0.0.41`. A full IPv6 key gives one host 2^64 budgets.
- **One door limited:** the password route throttled, and the MFA code check, the reset-token
  redemption, the mobile login or an older API version not ([MFA](../authentication/mfa-and-passkeys.md)).
- **Cost:** one upsert per attempt, a cleanup job, and someone watching 429 and `throttled` counts.

## Open questions / to verify

Checked in this session: every result above, with the versions named, `mypy --strict` 2.5.0 and `tsc
--strict` 7.1.2. Not checked:

- How nginx, load balancers and CDNs build `X-Forwarded-For`; the stand-in proxy only imitates
  `$proxy_add_x_forwarded_for`. Gunicorn's and Hypercorn's proxy settings.
- Express on `::`, Node's default host; IPv6 clients on real sockets; IPv4 /24, device and tenant keys.
- How well CAPTCHAs and IP reputation work; the counter's write load at real sign-in volume.

## Sources

- [OWASP Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html) (read 2026-12-20)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html), "Account Lockout", "CAPTCHA" (read 2026-12-20)
- [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html), §3.2.2, §8.1.1
- [RFC 6585 — Additional HTTP Status Codes](https://www.rfc-editor.org/rfc/rfc6585), §4
- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110), §10.2.3
- [RFC 7239 — Forwarded HTTP Extension](https://www.rfc-editor.org/rfc/rfc7239), §8.1
- [Express — Express behind proxies](https://expressjs.com/en/guide/behind-proxies.html) (read 2026-12-20)
- [Uvicorn — Settings](https://www.uvicorn.org/settings/) and [Deployment: Proxies and Forwarded Headers](https://www.uvicorn.org/deployment/#proxies-and-forwarded-headers) (read 2026-12-20)
- [PostgreSQL 18 — INSERT, ON CONFLICT](https://www.postgresql.org/docs/18/sql-insert.html#SQL-ON-CONFLICT)
