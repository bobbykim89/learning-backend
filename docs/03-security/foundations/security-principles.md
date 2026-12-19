---
title: Defense in depth, least privilege, fail-closed, secure defaults
phase: 03-security
section: foundations
status: learning
updated: 2026-12-18
---

## What it is

Four design rules that most security mitigations apply. Three of them rest on two principles from
Saltzer and Schroeder's 1975 paper "The Protection of Information in Computer Systems" (section
I-A-3, "Design Principles"). Each costs something, and the cost is the reason teams skip them.
Designing degraded operation in general is [Phase 7 — Degraded modes and
fallbacks](../../07-reliability-and-operations/degraded-modes.md); this topic marks where security
forbids the open fallback.

**Least privilege.** Saltzer and Schroeder: "Every program and every user of the system should operate
using the least set of privileges necessary to complete the job." The reason they give is that it
"limits the damage that can result from an accident or error".

- *Backend example:* the API's database role can read and write its own tables. It cannot run DDL,
  and it cannot read the audit table. Migrations run as a different role. The image worker's storage
  credential reaches one bucket prefix and nothing else.
- *Cost:* more roles and credentials to issue and rotate. Grants must change with every new table, and
  the first sign of a missed grant is "permission denied" in production.

**Fail-closed** is what Saltzer and Schroeder call *fail-safe defaults*: "Base access decisions on
permission rather than exclusion." The default is "lack of access", and the mechanism names the
conditions under which access is allowed. Their argument is about how mistakes show up. A mistake in
a mechanism that grants permission "tends to fail by refusing permission, a safe situation, since it
will be quickly detected". A mistake in one that excludes "tends to fail by allowing access, a failure
which may go unnoticed in normal use".

- *Backend example:* when the authorization check cannot complete, because its dependency is down,
  slow or returns something unexpected, the request is denied.
- *Cost:* availability. Every protected route is now only as available as the authorization
  dependency, so that dependency needs the same care as the database.

**Secure defaults** is not one of their principles by name; it applies fail-safe defaults to
configuration. The default state of a new route, field, deployment or flag is the safe one, and
opting into risk takes an explicit, visible act.

- *Backend example:* a router where every route requires authentication unless it is marked public;
  response models that serialise only listed fields; CORS off until configured; debug endpoints absent
  from production builds rather than disabled by a flag.
- *Cost:* friction. Each public route needs a marker, and someone eventually asks for a global switch
  to turn the default off.

**Defence in depth** is not one of Saltzer and Schroeder's principles. NIST's glossary (SP 800-53
Rev. 5) defines it as establishing "variable barriers across multiple layers"; the ISA/IEC 62443
definition quoted there adds the purpose: "attacks missed by one technology are caught by another".
Their *separation of privilege*, needing two keys rather than one, is the nearest of their eight.

- *Backend example:* the service checks that an article belongs to the caller's tenant, and PostgreSQL
  row-level security scopes every query to that tenant as well ([Phase 2 —
  Multi-tenancy](../../02-data/modeling-patterns/multi-tenancy.md)).
- *Cost:* two places to change when the rule changes. Each extra layer brings its own failure mode, and
  a denial is harder to debug because it is not obvious which layer refused.
- *The condition that makes it work:* the layers must fail independently. Two checks that both trust
  the same header are one layer written twice.

Under all four sits *complete mediation*: "Every access to every object must be checked for
authority", with any gain from "remembering the result of an authority check" to "be examined
skeptically". That is the tension in caching authorization decisions (see Tradeoffs).

## Why it exists (what came before)

Saltzer and Schroeder wrote about time-sharing systems such as Multics, where many users shared one
machine and its files. The principles outlived that setting because a backend's problem has the same
shape: many callers, shared data, and code with bugs in it. They offered the principles as experience,
not proof: a system that "actually does prevent all such unauthorized acts has proved to be extremely
difficult" to build. Defence in depth came into computing from military doctrine (from memory).

## Smallest example

Fail-closed around a remote authorization check. A policy service answers `POST /decide` with
`{"allow": true}` or `{"allow": false}`. The route publishes an article only on an explicit `true`.
Any failure to get one becomes a 503: a timeout (200 ms in total), a refused connection, a non-2xx
status (a redirect included), or a body that is not JSON. A 503 is a denial that tells the client it is
retryable and is not about them ([Phase 1 — Error taxonomy](../../01-architecture/api-error-taxonomy.md)).
`current_principal` is the authentication dependency from
[Authentication vs authorization vs accounting](authn-authz-accounting.md).

```python
import asyncio
from dataclasses import dataclass
from typing import Annotated, Awaitable, Callable

import httpx
from fastapi import Depends, FastAPI, HTTPException


@dataclass(frozen=True)
class Principal:
    id: str


class PolicyUnavailable(Exception): ...


async def is_allowed(policy: httpx.AsyncClient, who: Principal, action: str, resource: str) -> bool:
    try:
        async with asyncio.timeout(0.2):
            res = await policy.post("/decide", json={"subject": who.id, "action": action,
                                                     "resource": resource})
        res.raise_for_status()
        body = res.json()
        return isinstance(body, dict) and body.get("allow") is True
    except (TimeoutError, httpx.HTTPError, ValueError) as exc:
        raise PolicyUnavailable() from exc


def build_app(policy: httpx.AsyncClient,
              current_principal: Callable[..., Awaitable[Principal]]) -> FastAPI:
    app = FastAPI()
    Who = Annotated[Principal, Depends(current_principal)]

    def require(action: str) -> Callable[[str, Principal], Awaitable[None]]:
        async def check(article_id: str, who: Who) -> None:
            try:
                allowed = await is_allowed(policy, who, action, f"article:{article_id}")
            except PolicyUnavailable:
                raise HTTPException(503, "Authorization unavailable", {"Retry-After": "1"})
            if not allowed:
                raise HTTPException(403)
        return check

    @app.post("/articles/{article_id}/publish", dependencies=[Depends(require("publish"))])
    async def publish(article_id: str) -> dict[str, str]:
        return {"id": article_id, "status": "published"}

    return app
```

```typescript
import express, { type RequestHandler } from "express";

export type Principal = { id: string };
export class PolicyUnavailable extends Error {}

export async function isAllowed(policyUrl: string, who: Principal, action: string,
                                resource: string): Promise<boolean> {
  try {
    const res = await fetch(`${policyUrl}/decide`, {
      method: "POST", headers: { "content-type": "application/json" },
      body: JSON.stringify({ subject: who.id, action, resource }),
      redirect: "error", signal: AbortSignal.timeout(200),
    });
    if (!res.ok) throw new Error(`policy service answered ${res.status}`);
    const body: unknown = await res.json();
    return typeof body === "object" && body !== null && "allow" in body && body.allow === true;
  } catch (err) {
    throw new PolicyUnavailable("authorization unavailable", { cause: err });
  }
}

export function requireAction(policyUrl: string, action: string): RequestHandler<{ id: string }> {
  return async (req, res, next) => {
    let allowed: boolean;
    try {
      allowed = await isAllowed(policyUrl, res.locals.principal, action, `article:${req.params.id}`);
    } catch (err) {
      if (!(err instanceof PolicyUnavailable)) throw err;
      res.status(503).set("Retry-After", "1").json({ detail: "Authorization unavailable" });
      return;
    }
    if (!allowed) {
      res.status(403).json({ detail: "Forbidden" });
      return;
    }
    next();
  };
}

export function buildApp(policyUrl: string, authenticate: RequestHandler) {
  const app = express();
  app.use(authenticate);
  app.post("/articles/:id/publish", requireAction(policyUrl, "publish"), (req, res) => {
    res.json({ id: req.params.id, status: "published" });
  });
  return app;
}
```

Both were run against a local fake policy service, with the same results:

| Policy service | Response |
|---|---|
| `{"allow": true}` | 200 |
| `{"allow": false}`, `{"result": "ok"}`, `{"allow": "true"}`, `[true]` | 403 |
| 500; a 302 to a URL that allows; answers after 2 s; HTML with status 200; port closed | 503, `Retry-After: 1` |

An exception that nobody catches also denies, as a 500, in both frameworks. The danger is code that
catches too much and carries on.

### Find the bug

A moderation page lists recent drafts the caller may read. One failed check should drop that draft
from the page rather than fail the whole page. `isAllowed` is the function above.

```typescript
import type { RequestHandler } from "express";
import { isAllowed, type Principal } from "./policy.js";

export type Draft = { id: number; title: string };
export type Drafts = { recent(limit: number): Promise<Draft[]> };

export function listDrafts(policyUrl: string, drafts: Drafts): RequestHandler {
  return async (_req, res) => {
    const who: Principal = res.locals.principal;
    const candidates = await drafts.recent(20);
    const checks = await Promise.allSettled(
      candidates.map((d) => isAllowed(policyUrl, who, "read", `article:${d.id}`)));
    const readable = candidates.filter((_, i) => checks[i]?.status === "fulfilled");
    res.json(readable.map((d) => ({ id: d.id, title: d.title })));
  };
}
```

<details><summary>Answer</summary>

The filter keeps every draft whose check *completed*, not every draft whose check *allowed*. A denial
is a completed check: `isAllowed` resolves to `false`, `allSettled` reports
`{ status: "fulfilled", value: false }`, and the draft is kept. Errors were handled carefully, since a
rejected check drops the draft, but denials pass. Any signed-in user sees the title of every recent
draft.

Against a local policy service that allows `read` only to an article's author, `mallory` (author of
nothing) got all three drafts. With the fix she got `[]`, and the author got her own two.

This is Saltzer and Schroeder's fail-safe default in miniature. The code asked "did anything go
wrong?", which is exclusion, instead of "was permission granted?". Fix: keep a draft only on an
explicit `true`.

```typescript
    const readable = candidates.filter((_, i) => {
      const check = checks[i];
      return check?.status === "fulfilled" && check.value === true;
    });
```

Dropping a draft whose check failed is still silent; return a `partial: true` flag if moderators
must know. Twenty checks are also twenty calls: a batch decision, where the engine offers one, is
faster ([Policy engines](../authorization/policy-engines.md)).

</details>

## Tradeoffs & when it's wrong

The decision that recurs is **fail open or fail closed when a security dependency is down**.

**The case for failing open.** Availability is a security property too. If the policy service is down
for ten minutes and every protected route denies, every user is locked out, including those who would
have been allowed. For low-sensitivity reads (a public-ish catalogue behind login) ten minutes of
unchecked reads can do less harm than an outage.

**The case for failing closed.** An outage is visible, bounded and recoverable. Data disclosed during
it is not, and nobody may notice it happened. And if failure opens the door, an attacker only has to
cause the failure: overloading or slowing the policy service is often easier than defeating it.

**Recommendation.** For anything that is itself an access decision, fail closed. That covers
authorization, verifying a credential, checking whether a token is revoked, and a malware or
content scan that gates publishing. Spend the effort on making the dependency available instead:

- evaluate policy in-process from a bundle the service refreshes, rather than calling across the
  network per request ([Policy engines](../authorization/policy-engines.md));
- cache decisions with a stated maximum staleness, accepting the complete-mediation cost that a
  revoked permission keeps working until the entry expires;
- design a *break-glass* path for real emergencies: explicit, time-limited, and audited.

Fail open only for a control that is an *extra* layer rather than the decision itself, and only with
the outage recorded and alerted. A risk score that adds a CAPTCHA is an example. Throttling login
attempts is a judgment of its own, in
[Rate limiting and abuse prevention](../data-protection-and-operations/rate-limiting-as-security.md).

### What would change the answer

- **Is the failing dependency the access decision itself** (authorization, token verification,
  revocation)? Then fail closed. If it only adds friction on top of a decision made elsewhere, failing
  open with an alert is defensible.
- **Must a revoked permission stop working within seconds?** Then no cached decisions, and an outage
  means denial. If minutes of staleness are acceptable, a decision cache with that lifetime keeps
  protected routes up through short outages.
- **Is there a legitimate need to act during an outage** (clinical access to records, incident
  response)? Then build an audited break-glass path. If not, plain denial is simpler and safer.
- **Would one control's failure expose another customer's data?** Then add a second, independent layer
  (row-level security under the service check). If a failure's reach is one user's own data, one
  well-tested layer may be worth more than two partly maintained ones.
- **Does the application create schemas or tables at runtime** (per-tenant schemas)? Then that
  privilege lives in a separate service or role with nothing else. If not, the runtime role gets no
  DDL at all.

## Failure modes & operational cost

- **Catch-all handlers that carry on.** `except Exception: return True`, or an Express error handler
  that calls `next()` instead of `next(err)`, which resumes routing to the next matching route. The
  fail-open path usually sits in error handling nobody tests.
- **Denial expressed by exclusion.** `if status == 403: deny`, which lets a 500 or a timeout through.
- **A cache that stores failures as answers.** A decision cache that stores a timeout as "allowed", or
  stores "allowed" with no expiry, keeps the gate open after the dependency recovers.
- **The bypass flag that stays on.** A fail-closed outage leads to an `AUTHZ_DISABLED=true` hotfix,
  which is still set a year later. Secure defaults apply to emergency switches too: they should expire.
- **Privilege creep.** Roles gain grants for one-off tasks and never lose them. Least privilege decays
  unless grants are reviewed against use.
- **Layers that share an input.** Service check and row-level security both reading a tenant ID the
  client supplied are one layer, not two.

## Open questions / to verify

Checked in this session:

- Saltzer and Schroeder, section I-A-3: the quotations on least privilege, fail-safe defaults,
  complete mediation and separation of privilege (web edition of the 1975 paper).
- NIST CSRC glossary, "defense-in-depth": the SP 800-53 Rev. 5 and ISA/IEC 62443 definitions.
- Snippets type-checked (`mypy --strict`, `tsc --strict`) and run against a local fake policy service:
  FastAPI 0.168.3, httpx 0.29.0, Python 3.14.8; Express 5.3.0, Node 24.24.0. Results as in the table.
- Express 5.3.0, by running: an uncaught async throw gives 500; `next()` in an error handler resumes
  routing. Find the bug reproduced there, and the fix stops it.

Not checked:

- The Proceedings of the IEEE citation details (63(9), September 1975) are from memory; the web
  edition states 1975 and the earlier CACM version.
- Defence in depth's military origin.

## Sources

- [Saltzer and Schroeder — The Protection of Information in Computer Systems (1975), web edition](https://www.cs.virginia.edu/~evans/cs551/saltzer/), section I-A-3
- [NIST CSRC glossary — defense-in-depth](https://csrc.nist.gov/glossary/term/defense_in_depth)
- [MDN — `Promise.allSettled()`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise/allSettled)
- [MDN — `AbortSignal.timeout()`](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/timeout_static)
