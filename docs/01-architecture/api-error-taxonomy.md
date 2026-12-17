---
title: Error taxonomy for APIs
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

An API's error response is read by programs before people: SDKs, retry layers,
service meshes, dashboards. Each needs two answers, given truthfully:

- **Whose fault is it?** The client's (the request was wrong or not allowed: 4xx)
  or the server's (the request was fine and the service or something behind it
  failed: 5xx). Alerting, SLOs and on-call follow this line. A server fault
  reported as a 4xx is an outage nobody is paged for.
- **Can trying again help, and under what condition?** Never (terminal), after a
  delay, after re-authenticating, or after re-reading the current state and
  deciding again.

Clients that branch on *which* failure it was also need **a stable identifier
for the problem type**, so that code does not parse English messages. RFC 9457,
*Problem Details for HTTP APIs*, standardises a body that carries one.

What each code means in HTTP is
[Phase 0 — HTTP semantics in depth](../00-mental-models/http-semantics.md). This
table is about what a client can do next:

| Failure | Status | Fault | What the client can do |
|---|---|---|---|
| Malformed or invalid request | 400, 422 | client | Fix the request; the same one will fail again |
| Not authenticated | 401 | client | Re-authenticate, then retry |
| Not found, or not allowed to know | 404, 403 | client | Stop |
| Rejected by a business rule | 422 (some teams 403 or 409) | client | Stop; show the user why |
| Conflict with current state | 409, 412 | client | Re-read, decide again; a blind retry repeats the conflict |
| Rate limited | 429 | client | Wait for `Retry-After`, then retry |
| Dependency failed or overloaded | 502, 503, 504 | server | Retry with backoff, if the request is idempotent |
| Bug in this service | 500 | server | Retry at most a few times, if idempotent; it may fail the same way |
| Outcome unknown (timeout mid-write) | 500, 504, or no response | server | Retry only with an idempotency key |

The last row is the dangerous one. A write that timed out may or may not have
happened, and only an idempotency key makes a retry safe; see
[Phase 5 — Idempotency for unsafe methods](../05-api-design/api-idempotency.md).
How long to wait, with what jitter and how many times, is
[Phase 6 — Retries](../06-async-and-distributed/retries-and-backoff.md).

**The problem-details body.** RFC 9457 defines a JSON object served as
`application/problem+json`, with five members, all optional:

- `type`: "a JSON string containing a URI reference" identifying the problem
  type, and the member consumers "MUST use ... as the problem type's primary
  identifier". It defaults to `"about:blank"`: no "additional semantics beyond
  that of the HTTP status code". The URI need not resolve.
- `title`: "a short, human-readable summary of the problem type". It "SHOULD NOT
  change from occurrence to occurrence of the problem, except for localization".
- `status`: the HTTP status code, "only advisory". The server "MUST use the same
  status code in the actual HTTP response".
- `detail`: "a human-readable explanation specific to this occurrence of the
  problem". It "ought to focus on helping the client correct the problem, rather
  than giving debugging information".
- `instance`: "a URI reference that identifies the specific occurrence of the problem".

Anything else is an **extension member**. Clients "MUST ignore any such
extensions that they don't recognize", so adding one is not a breaking change.
Several validation problems go in one extension, which the RFC's example calls
`errors`, each entry with a `detail` and a `pointer` (a JSON Pointer such as
`"#/age"`). RFC 9457 replaced RFC 7807 in July 2023.

This topic owns what crosses the wire. Designing the failures inside the process,
exceptions or result types, is [Error design](error-design.md). Parsing the
request, which produces the validation errors, is
[Validation at the boundary](boundary-validation.md).

## Why it exists (what came before)

Before RFC 7807 (2016), every API invented its own error envelope
(`{"error": "..."}`, `{"errors": [{"code": 1234}]}`), so clients wrote a parser
per provider and generic tooling could read only the status code.

The status code alone is too coarse to act on. "422" does not say whether the
card is unknown or the balance too low, which a checkout page must tell apart, so
teams parsed message strings, which then could never be reworded. Problem
details gives the distinction a home (`type`) that is stable by contract, and
leaves `title` and `detail` free for humans. RFC 9457 keeps the format and adds a
registry of common problem types and guidance for several problems at once.

## Smallest example

The server side in Python: one table from the domain exceptions of
[Error design](error-design.md) to problem types, and one function that the
transport's error handler calls for every exception. Anything not in the table
is a bug or an outage, and gets a generic 500 with no detail. For
`InsufficientBalance(3000, 5000)` the body carries the five members plus a
`balanceCents` extension.

```python
from uuid import uuid4

from app.giftcards.errors import InsufficientBalance, UnknownGiftCard

PROBLEM_BASE = "https://api.example.com/problems"

PROBLEM_TYPES: dict[type, tuple[str, str, int]] = {  # slug, title, status
    UnknownGiftCard: ("unknown-gift-card", "Unknown gift card", 422),
    InsufficientBalance: ("insufficient-balance", "Insufficient gift card balance", 422),
}

def to_problem(exc: Exception) -> dict[str, object]:
    instance = f"urn:uuid:{uuid4()}"
    known = next((PROBLEM_TYPES[t] for t in type(exc).__mro__ if t in PROBLEM_TYPES), None)
    if known is None:
        return {"type": "about:blank", "title": "Internal Server Error",
                "status": 500, "instance": instance}
    slug, title, status = known
    problem: dict[str, object] = {
        "type": f"{PROBLEM_BASE}/{slug}", "title": title, "status": status,
        "detail": str(exc), "instance": instance,
    }
    if isinstance(exc, InsufficientBalance):
        problem["balanceCents"] = exc.balance_cents
    return problem
```

The handler sends `problem["status"]` as the status with `Content-Type:
application/problem+json`, and for a 500 logs the exception with the `instance`
value, so a user's error reference matches one log line while the response
reveals nothing. Looking types up along `__mro__` maps subclasses without their
own entries. The domain exceptions' messages are written for clients, which is
what makes `str(exc)` acceptable as `detail` here and nowhere else.

The client side in TypeScript: deciding what to do next from the status alone,
which is all a generic client can rely on. Code that knows this API also
switches on `problem.type` for terminal failures.

```typescript
export type Problem = {
  type: string; title: string; status: number; detail?: string; instance?: string;
  [extension: string]: unknown;
};

export type NextStep =
  | { kind: "retry"; afterMs: number }
  | { kind: "reauthenticate" }
  | { kind: "refresh-and-decide" }
  | { kind: "outcome-unknown" }
  | { kind: "give-up" };

const RETRYABLE = new Set([408, 429, 500, 502, 503, 504]);

export function nextStep(res: Response, attempt: number, idempotent: boolean): NextStep {
  if (res.status === 401) return { kind: "reauthenticate" };
  if (res.status === 409 || res.status === 412) return { kind: "refresh-and-decide" };
  if (RETRYABLE.has(res.status)) {
    if (!idempotent) return { kind: "outcome-unknown" };
    const backoffMs = Math.random() * Math.min(30_000, 250 * 2 ** attempt);
    return { kind: "retry", afterMs: retryAfterMs(res) ?? backoffMs };
  }
  return { kind: "give-up" };
}

function retryAfterMs(res: Response): number | undefined {
  const value = res.headers.get("retry-after");
  if (value === null) return undefined;
  if (/^\d+$/.test(value)) return Number(value) * 1000;
  const at = Date.parse(value);
  return Number.isNaN(at) ? undefined : Math.max(0, at - Date.now());
}
```

`Retry-After` is either a number of seconds or an HTTP date (RFC 9110), so both
are handled. `idempotent` is true for idempotent methods and for writes that
carry an idempotency key. A 429 or 503 usually means nothing was done, but HTTP
does not guarantee it, so a non-idempotent request gets "outcome unknown" there
too. The caller caps the number of attempts.

### Find the bug

An Express service's error handler, which every route's `next(err)` reaches.
Route handlers throw `HttpError` for request-level failures, for example
`throw new HttpError(400, "malformed cursor")`. Malformed JSON never reaches this
handler; the body parser's errors are handled by a middleware mounted earlier.
`Problem` is the type above.

```typescript
// lib/httpError.ts
export class HttpError extends Error {
  constructor(readonly status: number, message: string) {
    super(message);
  }
}

// lib/fetchJson.ts: shared by the outbound clients (tax, fraud, shipping)
import { HttpError } from "./httpError.js";

export async function fetchJson<T>(url: string, init: RequestInit = {}): Promise<T> {
  const res = await fetch(url, { ...init, signal: AbortSignal.timeout(3_000) });
  if (!res.ok) throw new HttpError(res.status, `${init.method ?? "GET"} ${url} returned ${res.status}`);
  return (await res.json()) as T;
}

// http/problems.ts
import { randomUUID } from "node:crypto";
import { STATUS_CODES } from "node:http";
import type { ErrorRequestHandler } from "express";
import { InsufficientBalance, UnknownGiftCard } from "../giftcards/errors.js";
import { HttpError } from "../lib/httpError.js";
import { logger } from "../lib/logger.js";
import type { Problem } from "./problem.js";

const BASE = "https://api.example.com/problems";

function toProblem(err: unknown, instance: string): Problem {
  if (err instanceof UnknownGiftCard) {
    return { type: `${BASE}/unknown-gift-card`, title: "Unknown gift card", status: 422,
             detail: err.message, instance };
  }
  if (err instanceof InsufficientBalance) {
    return { type: `${BASE}/insufficient-balance`, title: "Insufficient gift card balance",
             status: 422, detail: err.message, instance, balanceCents: err.balanceCents };
  }
  if (err instanceof HttpError) {
    return { type: "about:blank", title: STATUS_CODES[err.status] ?? "Error", status: err.status,
             instance };
  }
  return { type: "about:blank", title: "Internal Server Error", status: 500, instance };
}

export const problemHandler: ErrorRequestHandler = (err, _req, res, _next) => {
  const instance = `urn:uuid:${randomUUID()}`;
  const problem = toProblem(err, instance);
  if (problem.status >= 500) logger.error({ err, instance }, "request failed");
  res.status(problem.status).type("application/problem+json").json(problem);
};
```

<details><summary>Answer</summary>

One class, `HttpError`, is used for two different things: "answer *my* client with
this status" in the route handlers, and "*another service* answered *me* with this
status" in `fetchJson`. The error handler cannot tell them apart, so an upstream
service's status code is passed straight through to this API's clients.

The tax provider's credentials expire and it answers 401: every checkout returns
401, which the browser reads as "your session expired", so it logs the user out,
and logging back in changes nothing. The shipping provider rate-limits *this
service's* account with a 429, and clients are told *they* are sending too much.
Each is a server-side failure reported as a client error. The handler logs only
5xx, and a 5xx-based alert or SLO sees a healthy service while checkout is down.

A status code describes one HTTP exchange. It is never forwarded across a hop
without being reclassified. Fix: give upstream failures their own class, and map
them by what they mean to *this* API's client, which is "a dependency failed".

```typescript
// lib/fetchJson.ts
export class UpstreamError extends Error {
  constructor(readonly upstreamStatus: number, message: string) {
    super(message);
  }
}

export async function fetchJson<T>(url: string, init: RequestInit = {}): Promise<T> {
  const res = await fetch(url, { ...init, signal: AbortSignal.timeout(3_000) });
  if (!res.ok) throw new UpstreamError(res.status, `${init.method ?? "GET"} ${url} returned ${res.status}`);
  return (await res.json()) as T;
}

// http/problems.ts: import UpstreamError, then in toProblem, before the HttpError branch
  if (err instanceof UpstreamError) {
    return { type: "about:blank", title: "Bad Gateway", status: 502, instance };
  }
```

`HttpError` stays, for the transport only. Upstream failures now answer 502, are
logged with the upstream status in the message, and count against the error
budget. A timeout from `AbortSignal.timeout` already falls through to a logged
500; wrapping it the same way would make it a 504. Better still, each outbound
client translates `UpstreamError` into its own port's failure, so the core never
sees an HTTP status at all; see [Ports and adapters](ports-and-adapters.md).

</details>

## Tradeoffs & when it's wrong

**How fine-grained the problem types should be.** The case for many specific
`type` URIs: clients can react precisely (offer a top-up for
`insufficient-balance`, ask for another code for `unknown-gift-card`), and the
types document the API's failure surface. The case for few: every published type
is a contract that cannot be renamed or merged without breaking someone, and most
clients only display the message. The RFC itself says generic conditions "are
usually better expressed as plain status codes". A type earns its place when a
client will branch on it.

**Problem details versus your own envelope.** The case for RFC 9457: one format
that generic tooling, other teams and third parties already understand, a
registry of common types, and a defined way to add fields. The case for an
established in-house envelope: every existing client already parses it, and
switching is a breaking change for all of them for little gain. The RFC concedes
this in its Section 4. New APIs have little reason not to use problem details; old ones need
a versioning plan to move
([Phase 5 — Versioning strategies](../05-api-design/api-versioning.md)).

**Which 4xx for a business-rule rejection.** 422, 409 and 403 all have defenders,
and the RFC's own out-of-credit example uses 403. What matters more than which is
that it is a 4xx, so the failure is classed as the client's and not retried, and
that the choice is consistent across the API. Clients that need to know *which*
rule read `type`.

Recommendation, given those cases: classify every failure on both axes
deliberately, in one mapping at the edge; use problem details for new APIs; mint a
`type` only for failures a client will branch on; and treat anything unmapped as a
500 that is logged and alerts.

### What would change the answer

- **Are the clients programs that retry automatically** (SDKs, a service mesh,
  queue workers)? Then retryability must be carried by the status code and
  `Retry-After`, because generic retry layers read nothing else. A `retryable`
  flag in the body only helps clients written for this API.
- **Do clients need to tell specific failures apart** (insufficient balance
  versus unknown code)? Then give each a stable `type` URI and document it. If
  all they do is show a message, `about:blank` with the right status is enough.
- **Does the API already have an error envelope that every client parses?** Then
  keep it until a breaking version is planned anyway; switching to problem
  details alone does not justify one.
- **Can a write time out with its outcome unknown?** Then the client needs an
  idempotency key to retry it at all, and the error must not claim the write
  failed when it may have succeeded.
- **Do alerts and SLOs count only 5xx responses?** Then a server-side failure
  classified as 4xx is invisible to them, so dependency failures must map to
  5xx even when the dependency itself answered with a 4xx.

## Failure modes & operational cost

- **Forwarded status codes.** The Find the bug. An upstream 401, 404 or 429
  surfaces as this API's own, blaming the client for a server fault.
- **Clients parsing `detail`.** Once a client matches on message text, the text is
  a contract. Give it a `type`, and keep `detail` for humans.
- **Body and status disagree.** Consumers cannot tell which is right; the RFC
  notes a mismatch may mean an intermediary changed the status. Set both from
  one value.
- **Leaky details.** Messages from unknown errors, ORM errors with table names,
  or different messages for "no such user" and "wrong password" that let callers
  enumerate accounts. The RFC asks generators to avoid "making implementation
  details such as a stack dump available through the HTTP interface".
- **Retry storms.** A 503 without `Retry-After`, sent to clients that retry at
  once, multiplies load on a failing service; see
  [Phase 6 — Retries](../06-async-and-distributed/retries-and-backoff.md).

Running cost: one mapping table that every new domain failure is added to, and
documentation for each `type`, treated as a versioned contract. `instance`
identifiers help only if they are logged and searchable.

## Open questions / to verify

Checked in this session:

- RFC 9457, read at rfc-editor.org: the member names, every quoted requirement,
  `about:blank`, the media type, the date and the obsoleting of RFC 7807, the
  out-of-credit example's 403, and the validation example's `errors` / `pointer`.
  RFC 9110 §10.2.3 for the two `Retry-After` forms.
- The Python mapping passes `mypy --strict` (mypy 2.5.0, Python 3.13) and was run;
  an unmapped `KeyError` produced the bare 500 body.
- The TypeScript client and the Find the bug, before and after the fix, compile
  under TypeScript 5.9.3 `--strict` with `@types/express` 5.0.6, and were run on
  Node 24 with Express 5.3.0 against a fake upstream answering 401: 401 and no
  log line before the fix, 502 and one log line after. `res.json` kept the
  `application/problem+json` type (Express appended `; charset=utf-8`).

Not checked: which status codes common HTTP clients and service meshes retry by
default, and whether they honour `Retry-After`; the current IANA problem-types
registry. `logger.error(obj, msg)` assumes a pino-style logger, and the
`giftcards/errors` module and outbound clients are illustrative.

Candidate for `practiced`: put a fake dependency behind a real service, make it
answer 401, 404, 429 and time out in turn, and record what status, body and log
line this API produces for each.

## Sources

- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
- [RFC 9110 — HTTP Semantics, §15 Status Codes and §10.2.3 Retry-After](https://www.rfc-editor.org/rfc/rfc9110.html)
- [RFC 6901 — JSON Pointer](https://www.rfc-editor.org/rfc/rfc6901.html)
- [IANA — HTTP Problem Types registry](https://www.iana.org/assignments/http-problem-types/)
