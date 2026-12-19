---
title: Authentication vs authorization vs accounting — precise definitions
phase: 03-security
section: foundations
status: learning
updated: 2026-12-18
---

## What it is

Three questions about a request, answered at different places in its path. Phase 3 uses these meanings.

- **Authentication** establishes *who* is making the request. It checks a **credential**, something
  the caller presents to prove an identity: a password at login, then a session cookie or bearer token
  on later requests. The result is a **principal**: a value naming the user or service, carrying what
  later decisions need (ID, roles, tenant). Failure is a 401.
- **Authorization** decides whether *this principal* may perform *this action* on *this resource*,
  sometimes with context such as time or network. Refusal is a 403, or a 404 where existence is hidden.
- **Accounting** records *what a caller did or tried to do*: who (or who they claimed to be), which
  action, on which target, when, and the outcome, denials and failed logins included. It is read later
  to investigate, settle a dispute ("I never deleted that"), or bill. What to record, tamper resistance
  and retention are [Audit logging](../data-protection-and-operations/audit-logging.md).

**Where each happens in a request's path:**

1. **Authentication**, in middleware or a route dependency, before any handler that needs a principal.
   If a gateway does it ([Phase 5 — API gateways](../../05-api-design/api-gateways.md)), the service
   must receive the identity in a form it can verify, or over a path only the gateway can reach, not
   as a plain header any client could set.
2. **Coarse authorization**, which needs no object, on the route: "only editors reach `/admin`".
3. **Object-level authorization**, in the service, where the object is loaded: "may Ana publish
   article 7?" ([Broken object-level authorization](../authorization/broken-object-level-authorization.md);
   choosing the layer is [Enforcement points](../authorization/enforcement-points.md)).
4. **Accounting**, in the service for actions, where target and outcome are both known, and at the
   authentication step for failures, keyed on what is known: the claimed account, the client, and a
   fingerprint of the token, never the token. Throttling those attempts is a separate control,
   [rate limiting](../data-protection-and-operations/rate-limiting-as-security.md).

**The principal is a value passed into the service layer**, as in `publish(who, article_id)`, not
re-read from a header, a cookie or a framework global deep inside it. The signature then shows that
the operation needs an identity, a test builds a `Principal` without a request, and a background job,
which has no request, calls the same function with a service principal.

**401, 403 and 404** (RFC 9110):

- **401**: the request "lacks valid authentication credentials", and the server "MUST send a
  WWW-Authenticate header field … containing at least one challenge" (§15.5.2, §11.6.1). For bearer
  tokens (RFC 6750 §3, §3.1) a request with no credentials gets `Bearer realm="…"` and no error code;
  a token that is "expired, revoked, malformed, or invalid" gets `error="invalid_token"`.
- **403**: the server "understood the request but refuses to fulfill it", and the client "SHOULD NOT
  automatically repeat the request with the same credentials" (§15.5.4). RFC 6750's
  `insufficient_scope` maps here.
- **404** in place of 403: a server "that wishes to 'hide' the current existence of a forbidden target
  resource MAY instead respond with" 404 (§15.5.4).

Next steps for the client: [Phase 1 — Error taxonomy](../../01-architecture/api-error-taxonomy.md);
the codes in general: [Phase 0 — HTTP semantics](../../00-mental-models/http-semantics.md).

## Why it exists (what came before)

"AAA" comes from network access, where a network access server asked a central server to
authenticate a user, authorize the session and account for it. RADIUS accounting (RFC 2866, 2000)
carries "accounting information between a Network Access Server and a shared Accounting Server",
which was billing data. Backends kept the three words.

HTTP muddled them early: the header that carries credentials is `Authorization`, and "not
authenticated" is `401 Unauthorized`. Code inherits the muddle, as an `authorize` middleware that only
parses a token, or a 401 for a permission failure.

## Smallest example

Publishing an article. Drafts are visible only to their author and to editors, and only editors may
publish. A caller who cannot see the draft gets 404, an author who is not an editor gets 403, and
every outcome after authentication is recorded. `verify` and `audit` are ports; verifying a JWT is
[JWT correctly](../authentication/jwt-correctly.md).

```python
from dataclasses import dataclass
from typing import Annotated, Awaitable, Callable

from fastapi import Depends, FastAPI, Request
from fastapi.responses import JSONResponse

@dataclass(frozen=True)
class Principal:
    id: str
    roles: frozenset[str]

@dataclass
class Article:
    id: int
    author_id: str
    status: str = "draft"

class Unauthenticated(Exception): ...
class NotFound(Exception): ...
class Forbidden(Exception): ...

Verify = Callable[[str], Awaitable[Principal | None]]
Audit = Callable[[str, str, str, str], None]  # who, action, target, outcome

class Articles:
    def __init__(self, rows: dict[int, Article], audit: Audit) -> None:
        self.rows, self.audit = rows, audit

    def publish(self, who: Principal, article_id: int) -> Article:
        target = f"article:{article_id}"
        article = self.rows.get(article_id)
        if article is None or (article.author_id != who.id and "editor" not in who.roles):
            self.audit(who.id, "publish", target, "denied: not visible")
            raise NotFound()
        if "editor" not in who.roles:
            self.audit(who.id, "publish", target, "denied: not an editor")
            raise Forbidden()
        article.status = "published"
        self.audit(who.id, "publish", target, "allowed")
        return article

def build_app(verify: Verify, articles: Articles) -> FastAPI:
    app = FastAPI()

    async def current_principal(request: Request) -> Principal:
        scheme, _, token = request.headers.get("authorization", "").partition(" ")
        if scheme.lower() != "bearer" or not token:
            raise Unauthenticated()
        principal = await verify(token)
        if principal is None:
            raise Unauthenticated("invalid_token")
        return principal

    def problem(status: int, title: str, headers: dict[str, str] | None = None) -> JSONResponse:
        return JSONResponse({"title": title, "status": status}, status, headers,
                            media_type="application/problem+json")

    @app.exception_handler(Unauthenticated)
    async def unauthenticated(request: Request, exc: Unauthenticated) -> JSONResponse:
        challenge = 'Bearer realm="articles"' + (f', error="{exc.args[0]}"' if exc.args else "")
        return problem(401, "Unauthorized", {"WWW-Authenticate": challenge})

    @app.exception_handler(NotFound)
    @app.exception_handler(Forbidden)
    async def denied(request: Request, exc: Exception) -> JSONResponse:
        return problem(404, "Not Found") if isinstance(exc, NotFound) else problem(403, "Forbidden")

    @app.post("/articles/{article_id}/publish")
    async def publish(article_id: int,
                      who: Annotated[Principal, Depends(current_principal)]) -> dict[str, str]:
        article = articles.publish(who, article_id)
        return {"id": str(article.id), "status": article.status}

    return app
```

```typescript
import express, { type ErrorRequestHandler, type RequestHandler, type Response } from "express";

export type Principal = { id: string; roles: ReadonlySet<string> };
export type Article = { id: number; authorId: string; status: "draft" | "published" };
export class NotFound extends Error {}
export class Forbidden extends Error {}
export type Verify = (token: string) => Promise<Principal | undefined>;
export type Audit = (who: string, action: string, target: string, outcome: string) => void;

export class Articles {
  constructor(private rows: Map<number, Article>, private audit: Audit) {}

  publish(who: Principal, articleId: number): Article {
    const target = `article:${articleId}`;
    const article = this.rows.get(articleId);
    if (!article || (article.authorId !== who.id && !who.roles.has("editor"))) {
      this.audit(who.id, "publish", target, "denied: not visible");
      throw new NotFound();
    }
    if (!who.roles.has("editor")) {
      this.audit(who.id, "publish", target, "denied: not an editor");
      throw new Forbidden();
    }
    article.status = "published";
    this.audit(who.id, "publish", target, "allowed");
    return article;
  }
}

function problem(res: Response, status: number, title: string) {
  res.status(status).type("application/problem+json").json({ title, status });
}

export function authenticate(verify: Verify): RequestHandler {
  return async (req, res, next) => {
    const [scheme = "", token = ""] = (req.get("authorization") ?? "").split(" ", 2);
    const bearer = scheme.toLowerCase() === "bearer" && token !== "";
    const principal = bearer ? await verify(token) : undefined;
    if (!principal) {
      res.set("WWW-Authenticate", `Bearer realm="articles"${bearer ? ', error="invalid_token"' : ""}`);
      return problem(res, 401, "Unauthorized");
    }
    res.locals.principal = principal;
    next();
  };
}

const denials: ErrorRequestHandler = (err, _req, res, next) => {
  if (err instanceof NotFound) return problem(res, 404, "Not Found");
  if (err instanceof Forbidden) return problem(res, 403, "Forbidden");
  next(err);
};

export function buildApp(verify: Verify, articles: Articles) {
  const app = express();
  app.use(authenticate(verify));
  app.post("/articles/:id/publish", (req, res) => {
    const article = articles.publish(res.locals.principal, Number(req.params.id));
    res.json({ id: String(article.id), status: article.status });
  });
  app.use(denials);
  return app;
}
```

Both runtimes gave the same results. `audit` recorded every row but the 401s, whose record this
example leaves to the authentication step (item 4 above) for brevity.

| Request to publish draft 1 | Status | `WWW-Authenticate` |
|---|---|---|
| No `Authorization` header, or `Basic …` | 401 | `Bearer realm="articles"` |
| Unknown bearer token | 401 | `Bearer realm="articles", error="invalid_token"` |
| `mallory`, no roles, for draft 1 or a missing draft 99 | 404, identical bodies | none |
| `ana`, the author, not an editor | 403 | none |
| `eve`, an editor | 200 | none |

### Find the bug

The same service, moved onto SQLite, so that a publish and its audit row commit together.

```python
import sqlite3
from datetime import UTC, datetime

def record(db: sqlite3.Connection, who: Principal, target: str, outcome: str) -> None:
    db.execute("INSERT INTO audit (at, who, action, target, outcome) VALUES (?, ?, 'publish', ?, ?)",
               (datetime.now(UTC).isoformat(), who.id, target, outcome))

def publish(db: sqlite3.Connection, who: Principal, article_id: int) -> None:
    target = f"article:{article_id}"
    with db:
        row = db.execute("SELECT author_id FROM articles WHERE id = ?", (article_id,)).fetchone()
        if row is None or (row[0] != who.id and "editor" not in who.roles):
            record(db, who, target, "denied: not visible")
            raise NotFound()
        if "editor" not in who.roles:
            record(db, who, target, "denied: not an editor")
            raise Forbidden()
        db.execute("UPDATE articles SET status = 'published' WHERE id = ?", (article_id,))
        record(db, who, target, "allowed")
```

<details><summary>Answer</summary>

Denials are never recorded. `with db:` commits if the block finishes and rolls back if it raises. The
denial branches write their audit row and then raise, so the rollback removes the row they just wrote.
An attacker probing IDs leaves no trace: the R in STRIDE ([Threat modeling](threat-modeling.md)), and
the record an investigation needs most.

Reproduced on Python 3.14.8 with SQLite 3.46.1 in the default transaction mode: `mallory` tried to
publish articles 1 to 20, all refused, and `ana` was refused once. The audit table held one row, the
editor's publish. With the fix it held all 22.

Fix: keep a publish and its record in one transaction, and write a denial's record in its own
transaction after the rollback:

```python
def publish(db: sqlite3.Connection, who: Principal, article_id: int) -> None:
    target = f"article:{article_id}"
    try:
        with db:
            row = db.execute("SELECT author_id FROM articles WHERE id = ?", (article_id,)).fetchone()
            if row is None or (row[0] != who.id and "editor" not in who.roles):
                raise NotFound("denied: not visible")
            if "editor" not in who.roles:
                raise Forbidden("denied: not an editor")
            db.execute("UPDATE articles SET status = 'published' WHERE id = ?", (article_id,))
            record(db, who, target, "allowed")
    except (NotFound, Forbidden) as denial:
        with db:
            record(db, who, target, str(denial))
        raise
```

If the denial's record cannot be written, that error replaces the denial, so the request still fails.
The same trap exists wherever a unit of work rolls back on exception, such as a request-scoped ORM
session ([Phase 2 — Transaction scope](../../02-data/transactions-and-concurrency/transaction-scope.md)).

</details>

## Tradeoffs & when it's wrong

**403 or 404 for a resource the caller may not see.** For 403: it is honest. A user sent a link to a
draft learns it exists and can ask for access, and support can tell "no permission" from "wrong link".
For 404: an attacker walking IDs learns nothing, and private things stay unconfirmed. The cost is that
legitimate users and support see "not found" for things that exist, and the hiding must hold on every
method and response, or it hides nothing. The split used above: 404 when the caller cannot see the
resource at all, 403 when they can see it but not do this to it.

**Explicit principal or ambient context.** For ambient context (Python `contextvars`, Node
`AsyncLocalStorage`): no parameter threaded through every call, and logging can read the principal
anywhere. For the parameter: the type checker and the reader see which operations need an identity,
tests need no request, and jobs call the same code without faking a request context. Ambient context
fails quietly: code running where no request set it gets nothing, or a stale value, rather than a type
error. Recommendation: pass the principal into the service layer; keep an ambient copy for logging only.

### What would change the answer

- **Is the existence of the resource itself sensitive** (private drafts, accounts found by email)?
  Then answer missing and forbidden alike with 404, on every method. If not, 403 serves users better.
- **Does service code run outside HTTP requests** (jobs, queue consumers, scripts)? Then the principal
  must be a parameter. If only request handlers call the service, ambient context is workable.
- **Does a gateway authenticate before your service?** Then the service accepts identity only in a form
  it verifies (a signed token), or over a path only the gateway can reach. If nothing sits in front,
  the service's own middleware authenticates.
- **Must you prove later who did what, for regulation or disputes?** Then record denials as well as
  successes, in a store the application cannot rewrite ([Audit
  logging](../data-protection-and-operations/audit-logging.md)). If not, operational logs may do.

## Failure modes & operational cost

- **401 and 403 swapped.** A 403 for an expired token, and a client that refreshes on 401 never does.
  A 401 for a permission failure, and the client refreshes and retries in a loop, or signs the user out.
- **401 without `WWW-Authenticate`.** Against RFC 9110's MUST; a client has no scheme or error to read.
- **Hiding that leaks.** 404 on `GET` but 403 on `PATCH` for the same hidden draft, or a timing
  difference, and existence leaks anyway.
- **Identity read from a header deep inside.** A service that trusts `X-User-Id` from a gateway accepts
  it from any client that can reach the service directly.
- **Cost.** One more insert per protected action, denials included. Under attack denials can outnumber
  successes, and the audit store needs capacity for that.

## Open questions / to verify

Checked in this session:

- RFC 9110 §11.6.1, §15.5.2, §15.5.4, §15.5.5; RFC 6750 §3, §3.1; RFC 2866 abstract.
- Smallest example type-checked (`mypy --strict`, `tsc --strict`) and run: FastAPI 0.168.3, Python
  3.14.8; Express 5.3.0, Node 24.24.0. Find the bug and fix: SQLite 3.46.1, default transaction mode.

Not checked:

- How particular clients react to 401 and 403 (refresh, retry, login dialogs): a risk, not observed.
- RFC 2865 (RADIUS authentication and authorization); only RFC 2866 was read.

## Sources

- [RFC 9110 — HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110), §11.6.1, §15.5.2, §15.5.4, §15.5.5
- [RFC 6750 — OAuth 2.0 Bearer Token Usage](https://www.rfc-editor.org/rfc/rfc6750), §3, §3.1
- [RFC 2866 — RADIUS Accounting](https://www.rfc-editor.org/rfc/rfc2866)
- [Python — `sqlite3`, transaction control](https://docs.python.org/3/library/sqlite3.html#transaction-control)
