---
title: "Enforcement points: middleware vs service layer vs database (RLS)"
phase: 03-security
section: authorization
status: learning
updated: 2026-12-19
---

## What it is

The places in a request's path where an authorization decision can be enforced, and what each can
see. The decision itself (roles, attributes, relationships) is
[Authorization models](authorization-models.md); the order of the steps in a request is
[Authentication vs authorization vs accounting](../foundations/authn-authz-accounting.md).

| Layer | Sees | Cannot see | Fit for |
|---|---|---|---|
| Gateway ([Phase 5 — API gateways](../../05-api-design/api-gateways.md)) | credential, host, path, headers | the object, the business rule | authentication, coarse checks |
| Middleware or route dependency | principal, method, route | the object | coarse checks: "only authors create" |
| Service layer | principal, object, action, rule | rows other code paths read | object-level checks, by default |
| Database: scoped query | rows, the predicate the query states | anything the query forgot | the list and write paths |
| Database: row-level security | rows, the command, session settings | the action ("edit" and "publish" are both `UPDATE`) | a second layer when a query forgets |

**Middleware** sees a route, not an object: loading the object there means loading it twice, or
passing it through request state ([Phase 1 — Middleware/interceptor
pipelines](../../01-architecture/middleware-pipelines.md)). **The service layer** loads the object
and knows the action, so object-level checks belong there by default, as calls to one decision
function that every entry point shares. **The database** enforces through *scoped queries*, whose
`WHERE` states the rule, and *row-level security* (RLS), a policy on the table that holds when a
query forgets its filter. Enabling and forcing RLS, who bypasses it, and `set_config` are [Phase 2 —
Multi-tenancy](../../02-data/modeling-patterns/multi-tenancy.md); this topic adds a per-user predicate.

**Side doors** reach the data without the route that carries the check: GraphQL resolvers reached
through a nested field ([Phase 5 — GraphQL](../../05-api-design/graphql-basics.md)), background jobs,
admin scripts, reporting connections. Each calls the same service function with a principal (a
service principal for a job), or connects as a role that RLS applies to.

## Why it exists (what came before)

Pages once checked access one by one, and missed some. Frameworks moved checks into middleware, which
sees every request but no object; APIs that expose object IDs moved object checks back into services;
databases added row policies so that a shared schema need not trust every query (from memory).

## Smallest example

The article rules ([Authorization models](authorization-models.md)) enforced at three layers. The
schema on PostgreSQL 18.7, created by Phase 2's `owner` role, with `app` as the service's role
(database login roles, not roles in the article rules' sense). PostgreSQL calls each row rule a
*policy*; each is one piece of the policy that Authorization models defines.

```sql
CREATE TABLE articles (
  id        bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  tenant_id bigint NOT NULL,
  author_id text   NOT NULL,
  status    text   NOT NULL CHECK (status IN ('draft', 'published')),
  title     text   NOT NULL
);
CREATE TABLE coauthors (article_id bigint NOT NULL REFERENCES articles, user_id text NOT NULL,
                        PRIMARY KEY (article_id, user_id));
CREATE INDEX ON articles (tenant_id, id);
CREATE INDEX ON coauthors (user_id);
ALTER TABLE articles ENABLE ROW LEVEL SECURITY;
ALTER TABLE articles FORCE ROW LEVEL SECURITY;
CREATE POLICY same_tenant ON articles AS RESTRICTIVE
  USING      (tenant_id = nullif(current_setting('app.tenant_id', true), '')::bigint)
  WITH CHECK (tenant_id = nullif(current_setting('app.tenant_id', true), '')::bigint);
CREATE POLICY published ON articles FOR SELECT USING (status = 'published');
CREATE POLICY staff ON articles USING (current_setting('app.staff', true) = 'on');
CREATE POLICY own_or_shared ON articles
  USING (author_id = current_setting('app.user_id', true)
         OR id IN (SELECT article_id FROM coauthors WHERE user_id = current_setting('app.user_id', true)));
GRANT SELECT, INSERT, UPDATE (title, status) ON articles TO app;
GRANT SELECT ON coauthors TO app;
```

Permissive policies combine with `OR`; a `RESTRICTIVE` one is `AND`ed with them, so no policy can
reach another tenant. The policy cannot tell editing from publishing, and lets an author update a
published article of theirs: that is the service's rule. The column grant keeps `author_id` and
`tenant_id` out of reach of every `UPDATE`. Python, where `abac_can` is the attribute-based function
from Authorization models:

```python
import re
from collections.abc import Iterator
from contextlib import contextmanager
from typing import Annotated, Callable

import psycopg
from fastapi import Body, Depends, FastAPI, HTTPException, Request
from fastapi.responses import JSONResponse
from psycopg_pool import ConnectionPool

from rules import Article, Principal, abac_can

class NotFound(Exception): ...
class Forbidden(Exception): ...
class Conflict(Exception): ...

def require_any_role(current_principal: Callable[..., Principal], *roles: str) -> Callable[..., Principal]:
    def dependency(who: Annotated[Principal, Depends(current_principal)]) -> Principal:
        if who.roles.isdisjoint(roles):
            raise HTTPException(403)
        return who
    return dependency

@contextmanager
def as_principal(pool: ConnectionPool, who: Principal) -> Iterator[psycopg.Connection]:
    staff = "on" if not who.roles.isdisjoint({"editor", "admin"}) else "off"
    with pool.connection() as conn, conn.transaction():
        conn.execute("SELECT set_config('app.tenant_id', %s, true), set_config('app.user_id', %s, true),"
                     " set_config('app.staff', %s, true)", (str(who.tenant_id), who.id, staff))
        yield conn

ID = re.compile(r"[1-9][0-9]{0,17}")

def update_title(pool: ConnectionPool, who: Principal, article_id: str, title: str) -> None:
    if not ID.fullmatch(article_id):
        raise NotFound()
    with as_principal(pool, who) as conn:
        row = conn.execute("SELECT id, tenant_id, author_id, status, array(SELECT user_id FROM coauthors"
                           " WHERE article_id = a.id) FROM articles a WHERE id = %s", (int(article_id),)).fetchone()
        if row is None:
            raise NotFound()
        art = Article(row[0], row[1], row[2], row[3], frozenset(row[4]))
        if not abac_can(who, "read", art):
            raise NotFound()
        if not abac_can(who, "update", art):
            raise Forbidden()
        cur = conn.execute("UPDATE articles SET title = %s WHERE id = %s AND status = %s",
                           (title, art.id, art.status))
        if cur.rowcount != 1:
            raise Conflict()

def build_app(pool: ConnectionPool, current_principal: Callable[..., Principal]) -> FastAPI:
    app = FastAPI()
    Who = Annotated[Principal, Depends(current_principal)]
    Author = Annotated[Principal, Depends(require_any_role(current_principal, "author", "admin"))]
    Title = Annotated[str, Body(embed=True)]

    @app.exception_handler(NotFound)
    @app.exception_handler(Forbidden)
    @app.exception_handler(Conflict)
    async def denied(request: Request, exc: Exception) -> JSONResponse:
        status = {NotFound: 404, Forbidden: 403, Conflict: 409}[type(exc)]
        return JSONResponse({"status": status}, status)

    @app.post("/articles", status_code=201)
    def create(title: Title, who: Author) -> dict[str, int]:
        with as_principal(pool, who) as conn:
            rows = conn.execute("INSERT INTO articles (tenant_id, author_id, status, title) VALUES"
                                " (%s, %s, 'draft', %s) RETURNING id", (who.tenant_id, who.id, title)).fetchall()
        return {"id": rows[0][0]}

    @app.patch("/articles/{article_id}", status_code=204)
    def patch(article_id: str, title: Title, who: Who) -> None:
        update_title(pool, who, article_id, title)

    return app
```

TypeScript, the same three layers:

```typescript
import express, { type ErrorRequestHandler, type RequestHandler } from "express";
import pg from "pg";
import { abacCan, type Article, type Principal } from "./rules.js";

export class NotFound extends Error {}
export class Forbidden extends Error {}
export class Conflict extends Error {}

export const requireAnyRole = (...roles: string[]): RequestHandler => (_req, res, next) => {
  const who: Principal = res.locals.principal;
  if (roles.some((r) => who.roles.has(r))) return next();
  res.status(403).json({ status: 403 });
};

export async function asPrincipal<T>(pool: pg.Pool, who: Principal, work: (db: pg.PoolClient) => Promise<T>): Promise<T> {
  const staff = who.roles.has("editor") || who.roles.has("admin") ? "on" : "off";
  const db = await pool.connect();
  try {
    await db.query("BEGIN");
    await db.query("SELECT set_config('app.tenant_id', $1, true), set_config('app.user_id', $2, true),"
      + " set_config('app.staff', $3, true)", [String(who.tenantId), who.id, staff]);
    const result = await work(db);
    await db.query("COMMIT");
    return result;
  } catch (err) {
    await db.query("ROLLBACK");
    throw err;
  } finally { db.release(); }
}

const ID = /^[1-9][0-9]{0,17}$/;

export async function updateTitle(pool: pg.Pool, who: Principal, articleId: string, title: string): Promise<void> {
  if (!ID.test(articleId)) throw new NotFound();
  await asPrincipal(pool, who, async (db) => {
    type Row = { id: string; tenant_id: string; author_id: string; status: Article["status"]; coauthors: string[] };
    const { rows } = await db.query<Row>(
      "SELECT id, tenant_id, author_id, status, array(SELECT user_id FROM coauthors"
      + " WHERE article_id = a.id) AS coauthors FROM articles a WHERE id = $1", [articleId]);
    if (rows.length === 0) throw new NotFound();
    const r = rows[0];
    const art: Article = { id: Number(r.id), tenantId: Number(r.tenant_id), authorId: r.author_id,
      status: r.status, coauthors: new Set(r.coauthors) };
    if (!abacCan(who, "read", art)) throw new NotFound();
    if (!abacCan(who, "update", art)) throw new Forbidden();
    const result = await db.query("UPDATE articles SET title = $1 WHERE id = $2 AND status = $3",
      [title, articleId, art.status]);
    if (result.rowCount !== 1) throw new Conflict();
  });
}

const denials: ErrorRequestHandler = (err, _req, res, next) => {
  const status = err instanceof NotFound ? 404 : err instanceof Forbidden ? 403 : err instanceof Conflict ? 409 : 0;
  if (status === 0) return next(err);
  res.status(status).json({ status });
};

const titleOf = (body: unknown): string | undefined =>
  typeof body === "object" && body !== null && "title" in body && typeof body.title === "string" ? body.title : undefined;

export function buildApp(pool: pg.Pool, authenticate: RequestHandler) {
  const app = express();
  app.use(express.json(), authenticate);
  app.post("/articles", requireAnyRole("author", "admin"), async (req, res) => {
    const who: Principal = res.locals.principal, title = titleOf(req.body);
    if (title === undefined) return void res.status(422).json({ status: 422 });
    const id = await asPrincipal(pool, who, async (db) => (await db.query<{ id: string }>(
      "INSERT INTO articles (tenant_id, author_id, status, title) VALUES ($1, $2, 'draft', $3) RETURNING id",
      [who.tenantId, who.id, title])).rows[0].id);
    res.status(201).json({ id: Number(id) });
  });
  app.patch("/articles/:id", async (req, res) => {
    const title = titleOf(req.body);
    if (title === undefined) return void res.status(422).json({ status: 422 });
    await updateTitle(pool, res.locals.principal, req.params.id, title);
    res.status(204).end();
  });
  app.use(denials);
  return app;
}
```

Both ran as `app` against PostgreSQL 18.7, with the same 22 requests and results:

| Request | Status |
|---|---|
| `POST /articles` as an author; as a reader or an editor | 201; 403 at the route |
| `PATCH` of an own draft, a shared draft, or by an admin | 204 |
| `PATCH` of a published article by a reader or its author; of any article by an editor | 403 |
| `PATCH` of a draft the caller cannot see, of a tenant-1 article shared with a tenant-2 user, or of `abc`, `0`, `1.0`, `+1`, a 20-digit ID | 404 |
| title missing, or not a string | 422 |

Each connection returned to the pool with no settings: the next borrower read no rows.

The `UPDATE` repeats the status the decision read. Run with an editor publishing ana's draft between
her check and her write, in both runtimes: without `AND status = …` the edit landed on the published
article; with it, the update matched no row and ana got 409. Revoking cara's share in the same gap
gave 409 even without it, because the `UPDATE` evaluates the RLS policy again: connected as a
superuser, which RLS skips, that write landed. The second layer caught a race the first left open.

As `app`, with no help from the service, the database refused `UPDATE articles SET author_id`
(`permission denied for table articles`) and an insert naming another author (`new row violates
row-level security policy`).

**The predicate's cost**, on 1,000,000 articles with one tenant of 500,000 and 200,000 co-author
rows, as a reader in that tenant. AMD Ryzen 7 5800X (8 cores), PostgreSQL 18.7 in Docker with
default settings, `EXPLAIN (ANALYZE)`, three runs each:

| Query | Plan | Time |
|---|---|---|
| By primary key | index scan, policy as a filter on one row | 0.03–0.06 ms |
| First 20 by `id DESC` | backward scan of `(tenant_id, id)`; 21 rows filtered out | 0.14–0.17 ms |
| The same, without that index | backward scan of the primary key; 500,021 rows filtered out | 101–104 ms |
| `count(*)` | parallel sequential scan, policy on every row | 79–85 ms |

In the index scans the tenant policy became the index condition; the permissive part filtered every
row read, its co-author subquery run once as a hashed subplan. The policy costs little by key or by
page, and a pass over the tenant for counts and exports.

## Tradeoffs & when it's wrong

**The case for the service layer.** It sees the action and the whole rule (publish is not edit),
distinguishes 404, 403 and 409, is tested without a database, and works the same over every store the
service reads: the database, a search index, a cache.

**The case for the database.** RLS holds for every query run as `app`, including the ones written
next year, the report someone runs as `app`, and the race above, where the write re-checked the share
at the moment it ran. A missing `WHERE` returns nothing instead of every tenant. Against it: it sees
commands, not actions; the principal arrives as settings that any SQL running as `app` can change;
policies live in migrations, where they are harder to test; and it covers no other store.

**Middleware and gateways** see every request cheaply and nothing of the object: fit for
authentication and role checks attached to the router, not for object-level rules.

**Recommendation.** Object-level checks in the service, through one decision function that every
entry point calls; scoped queries for lists; RLS as a second, independent layer where a missed check
would expose another tenant's or user's rows; coarse checks on the router; the gateway for
authentication and coarse checks, at most.

### What would change the answer

- **Does anything besides the service query the database** (reports, scripts, a second service)? Then
  put RLS on the shared tables, since those paths skip the service. If only the service connects,
  service checks and scoped queries carry it.
- **Does the rule depend on the action, not the row** (publish against edit, refunds over a limit)?
  Then the service decides, and RLS backs up only the row part. If access is purely "whose row",
  RLS can carry most of it.
- **Is there more than one entry point** (HTTP, GraphQL, jobs, consumers)? Then the check lives in
  the service function they share. With HTTP routes only, route dependencies can carry coarse checks.
- **Would one missed check expose another tenant's or user's data?** Then two independent layers. If
  the reach is the caller's own data, one well-tested layer.
- **Do hot queries read whole tenants** (counts, exports)? Then the per-row policy filter is a cost
  to measure with `EXPLAIN (ANALYZE)`, and an index leading with the policy's column is required. If
  queries go by key or by page, the cost is negligible.

## Failure modes & operational cost

- **Path checks that disagree with the router.** On Express 5.3.0, middleware guarding admin pages by
  `req.path === "/admin" || req.path.startsWith("/admin/")` answered a reader 403 for `/admin/members`
  and 200 for `/ADMIN/members`: Express ignores case in routing unless `case sensitive routing` is set. Attaching
  the check to the mount, `app.use("/admin", requireAnyRole("admin"), adminRouter)`, refused both.
- **Side doors**: a resolver or a job that loads by ID with no principal.
- **RLS that does not apply**: owner without `FORCE`, `BYPASSRLS`, a superuser; and settings that
  outlive a request on a pooled connection. Both are in Phase 2's Multi-tenancy.
- **A setting nobody set**: the policy matches nothing, and the caller sees an empty account.
- **Locking reads.** As a reader, `SELECT … FOR UPDATE` and `FOR SHARE` returned no rows, not even
  published ones: under RLS a locking read sees only rows the `UPDATE` policies allow, so a service
  that locks first answers 404 where 403 was meant.
- **Silent no-ops.** An `UPDATE` of a row the policy hides reports `UPDATE 0`, not an error; a service
  that ignores the row count reports success.
- **Cost.** Settings on every transaction, policies in every migration, and an `EXPLAIN` habit.

## Open questions / to verify

Checked in this session, on PostgreSQL 18.7 (`postgres:18.7`, Docker, default settings):

- The SQL block as written, on a fresh database; every behaviour in the results, the race and the
  failure modes, as `app` logged in with a password. `CREATE POLICY`'s docs: an `UPDATE` policy also
  applies to `SELECT FOR UPDATE` and `FOR SHARE`.
- Snippets type-checked (`mypy --strict`, `tsc --strict`) and run: FastAPI 0.168.3, psycopg 3.3.10,
  psycopg_pool 3.3.4, Python 3.14.8; Express 5.3.0, node-postgres 8.23.1, Node 24.24.0, TypeScript
  7.1.2. The path-check bypass and its fix against a local Express 5.3.0 server.

Not checked:

- Which PostgreSQL version introduced RLS and restrictive policies.
- How a gateway product matches paths; whether a proxy in front normalises case.
- GraphQL resolvers were not run: no GraphQL library was installed.
- A share revoked after the `UPDATE` statement began; not run. The row security docs describe a race
  of this kind for a policy that reads another table under READ COMMITTED, as `own_or_shared` does.

## Sources

- [PostgreSQL 18 — Row security policies](https://www.postgresql.org/docs/18/ddl-rowsecurity.html)
- [PostgreSQL 18 — `CREATE POLICY`](https://www.postgresql.org/docs/18/sql-createpolicy.html)
- [PostgreSQL 18 — `GRANT` (column privileges)](https://www.postgresql.org/docs/18/sql-grant.html)
- [Express 5 — Application settings](https://expressjs.com/en/5x/api/application/)
