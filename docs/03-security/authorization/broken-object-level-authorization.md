---
title: IDOR / broken object-level authorization — the most common real-world API vuln
phase: 03-security
section: authorization
status: learning
updated: 2026-12-19
---

## What it is

Broken object-level authorization (BOLA) is an object ID taken from the request, in the path, query,
a header or the body, and used to read or act on an object with no check that the principal may do
that to that object. The OWASP API Security Top 10 (2023 edition, API1): "Every API endpoint that
receives an ID of an object, and performs any action on the object, should implement object-level
authorization checks." The OWASP Authorization Cheat Sheet files the flaw under CWE-639,
"Authorization Bypass Through User-Controlled Key", and calls it "a form of Insecure Direct Object
Reference (IDOR)", the older name.

The caller is allowed on the endpoint: "it's by design that the user will have access to the
vulnerable API endpoint/function. The violation happens at the object level, by manipulating the ID."
An endpoint the caller should not reach at all is a coarse, function-level check
([Enforcement points](enforcement-points.md)); a field they should not write, on an object they may
use, is [Mass assignment](../application-vulnerabilities/mass-assignment.md).

**Why first.** OWASP rates it exploitability *Easy*, prevalence *Widespread*, detectability *Easy*,
technical impact *Moderate*, and says it is common because "the server component usually does not
fully track the client’s state, and instead, relies more on parameters like object IDs, that are sent
from the client to decide which objects to access." The 2023 edition "is not data-driven, prevalence results from a consensus
among the team members": "most common" is that consensus, not a count.

**An unguessable ID is not a check.** OWASP's prevention list does say "Prefer the use of random and
unpredictable values as GUIDs for records' IDs", and the cheat sheet that randomising IDs "is
generally not sufficient by itself". IDs travel in shared links, logs and other endpoints' responses;
OWASP's first scenario is one endpoint listing every shop name and another serving each shop's revenue
by name. What each ID scheme leaks is [Phase 0 — Identifiers](../../00-mental-models/identifier-strategies.md).

The check is the decision function of [Authorization models](authorization-models.md) run on the
loaded object, on every path that takes an ID, proved by tests with more than one principal. The
status codes are [Authentication vs authorization vs accounting](../foundations/authn-authz-accounting.md).

## Why it exists (what came before)

Server-rendered applications kept the user's position in the session and generated the links a user
could follow. APIs hand the client IDs and accept them back on every call, so every handler that takes
one is a place to forget the check. The OWASP Top 10 of 2007 listed insecure direct object references;
the API list of 2019 put BOLA first (from memory).

## Smallest example

The article rules ([Authorization models](authorization-models.md)) on three kinds of path: a single
read, a search that returns a count, and a bulk publish. One function, `readable`, turns an ID into an
article or a 404, so that an article that does not exist and one the caller cannot read look the
same. Python:

```python
import re
from dataclasses import replace
from typing import Annotated, Callable

from fastapi import Body, Depends, FastAPI, HTTPException

from rules import Article, Principal, abac_can

ID = re.compile(r"[1-9][0-9]{0,17}")

def build_app(articles: dict[int, Article], current_principal: Callable[..., Principal]) -> FastAPI:
    app = FastAPI()
    Who = Annotated[Principal, Depends(current_principal)]
    def readable(who: Principal, raw_id: str) -> Article:
        art = articles.get(int(raw_id)) if ID.fullmatch(raw_id) else None
        if art is None or not abac_can(who, "read", art):
            raise HTTPException(404)
        return art

    @app.get("/articles/{article_id}")
    def get(article_id: str, who: Who) -> dict[str, object]:
        art = readable(who, article_id)
        return {"id": art.id, "status": art.status}

    @app.get("/articles")
    def search(who: Who, author: str | None = None) -> dict[str, object]:
        ids = sorted(a.id for a in articles.values()
                     if abac_can(who, "read", a) and author in (None, a.author_id))
        return {"count": len(ids), "ids": ids}

    @app.post("/articles/publish")
    def publish(ids: Annotated[list[str], Body(embed=True)], who: Who) -> dict[str, list[int]]:
        targets = [readable(who, i) for i in ids]
        if not all(abac_can(who, "publish", a) for a in targets):
            raise HTTPException(403)
        for a in targets:
            articles[a.id] = replace(a, status="published")
        return {"published": [a.id for a in targets]}

    return app
```

TypeScript:

```typescript
import express, { type RequestHandler } from "express";
import { abacCan, type Article, type Principal } from "./rules.js";

const ID = /^[1-9][0-9]{0,14}$/;
class NotFound extends Error {}

export function buildApp(articles: Map<number, Article>, authenticate: RequestHandler) {
  const app = express();
  app.use(express.json(), authenticate);
  const readable = (who: Principal, rawId: unknown): Article => {
    const art = typeof rawId === "string" && ID.test(rawId) ? articles.get(Number(rawId)) : undefined;
    if (art === undefined || !abacCan(who, "read", art)) throw new NotFound();
    return art;
  };
  app.get("/articles/:id", (req, res) => {
    const art = readable(res.locals.principal, req.params.id);
    res.json({ id: art.id, status: art.status });
  });
  app.get("/articles", (req, res) => {
    const last: unknown = [req.query.author].flat().at(-1);
    const author = typeof last === "string" ? last : undefined;
    const ids = [...articles.values()]
      .filter((a) => abacCan(res.locals.principal, "read", a) && (author === undefined || a.authorId === author))
      .map((a) => a.id).sort((x, y) => x - y);
    res.json({ count: ids.length, ids });
  });
  app.post("/articles/publish", (req, res) => {
    const ids: unknown = req.body?.ids;
    if (!Array.isArray(ids) || !ids.every((i) => typeof i === "string")) return void res.status(422).json({ status: 422 });
    const targets = ids.map((i) => readable(res.locals.principal, i));
    if (!targets.every((a) => abacCan(res.locals.principal, "publish", a))) return void res.status(403).json({ status: 403 });
    for (const a of targets) articles.set(a.id, { ...a, status: "published" });
    res.json({ published: targets.map((a) => a.id) });
  });
  app.use(((err, _req, res, next) => {
    if (!(err instanceof NotFound)) return next(err);
    res.status(404).json({ status: 404 });
  }) satisfies express.ErrorRequestHandler);
  return app;
}
```

The tests are one table of (principal, request, expected status, expected IDs), run against a fresh
store for each row. Every object appears with at least two principals, one allowed and one not. Python:

```python
from fastapi import Header
from fastapi.testclient import TestClient

from bola import build_app
from rules import Article, Principal

PRINCIPALS = {p.id: p for p in [Principal("ana", 1, frozenset({"author"})), Principal("ben", 1, frozenset({"author"})),
              Principal("cara", 1, frozenset({"reader"})), Principal("eve", 1, frozenset({"editor"})),
              Principal("zed", 2, frozenset({"admin"}))]}

def store() -> dict[int, Article]:
    return {1: Article(1, 1, "ana", "draft"), 2: Article(2, 1, "ana", "draft", frozenset({"cara"})),
            3: Article(3, 1, "ana", "published"), 4: Article(4, 2, "zed", "published")}

CASES: list[tuple[str, str, str, object, int, list[int] | None]] = [  # who, method, path, body, status, ids
    ("ana", "GET", "/articles/1", None, 200, None), ("ben", "GET", "/articles/1", None, 404, None),
    ("cara", "GET", "/articles/2", None, 200, None), ("zed", "GET", "/articles/1", None, 404, None),
    ("ben", "GET", "/articles/99", None, 404, None), ("ben", "GET", "/articles/1.0", None, 404, None),
    ("ben", "GET", "/articles?author=ana", None, 200, [3]), ("zed", "GET", "/articles?author=ana", None, 200, []),
    ("eve", "GET", "/articles?author=ana", None, 200, [1, 2, 3]),
    ("eve", "POST", "/articles/publish", {"ids": ["1", "2"]}, 200, None),
    ("ana", "POST", "/articles/publish", {"ids": ["1", "2"]}, 403, None),
    ("ben", "POST", "/articles/publish", {"ids": ["1"]}, 404, None),
    ("eve", "POST", "/articles/publish", {"ids": ["1", "4"]}, 404, None),
    ("eve", "POST", "/articles/publish", {"ids": "1"}, 422, None)]

def test_every_case() -> None:
    for who, method, path, body, status, ids in CASES:
        articles = store()
        client = TestClient(build_app(articles, lambda x_user=Header(): PRINCIPALS[x_user]))
        res = client.request(method, path, json=body, headers={"x-user": who})
        assert res.status_code == status, (who, method, path)
        assert ids is None or res.json() == {"count": len(ids), "ids": ids}, (who, path)
        assert status == 200 or articles == store(), (who, path)
```

TypeScript:

```typescript
import assert from "node:assert/strict";
import type { AddressInfo } from "node:net";
import { buildApp } from "./bola.js";
import type { Article, Principal } from "./rules.js";

const p = (id: string, tenantId: number, role: string): Principal => ({ id, tenantId, roles: new Set([role]) });
const PRINCIPALS = new Map([p("ana", 1, "author"), p("ben", 1, "author"), p("cara", 1, "reader"),
  p("eve", 1, "editor"), p("zed", 2, "admin")].map((x) => [x.id, x]));
const a = (id: number, tenantId: number, authorId: string, status: Article["status"], ...co: string[]): Article =>
  ({ id, tenantId, authorId, status, coauthors: new Set(co) });
const store = () => new Map([a(1, 1, "ana", "draft"), a(2, 1, "ana", "draft", "cara"), a(3, 1, "ana", "published"),
  a(4, 2, "zed", "published")].map((x) => [x.id, x]));

const CASES: [string, string, string, unknown, number, number[]?][] = [ // who, method, path, body, status, ids
  ["ana", "GET", "/articles/1", undefined, 200], ["ben", "GET", "/articles/1", undefined, 404],
  ["cara", "GET", "/articles/2", undefined, 200], ["zed", "GET", "/articles/1", undefined, 404],
  ["ben", "GET", "/articles/99", undefined, 404], ["ben", "GET", "/articles/1.0", undefined, 404],
  ["ben", "GET", "/articles?author=ana", undefined, 200, [3]], ["zed", "GET", "/articles?author=ana", undefined, 200, []],
  ["eve", "GET", "/articles?author=ana", undefined, 200, [1, 2, 3]],
  ["eve", "POST", "/articles/publish", { ids: ["1", "2"] }, 200], ["ana", "POST", "/articles/publish", { ids: ["1", "2"] }, 403],
  ["ben", "POST", "/articles/publish", { ids: ["1"] }, 404], ["eve", "POST", "/articles/publish", { ids: ["1", "4"] }, 404],
  ["eve", "POST", "/articles/publish", { ids: "1" }, 422]];

for (const [who, method, path, body, status, ids] of CASES) {
  const articles = store();
  const app = buildApp(articles, (req, res, next) => { res.locals.principal = PRINCIPALS.get(req.get("x-user") ?? ""); next(); });
  const server = app.listen(0, "127.0.0.1");
  await new Promise((r) => server.once("listening", r));
  const res = await fetch(`http://127.0.0.1:${(server.address() as AddressInfo).port}${path}`, { method, redirect: "error",
    headers: { "content-type": "application/json", "x-user": who }, body: body === undefined ? undefined : JSON.stringify(body) });
  server.close();
  assert.equal(res.status, status, `${who} ${method} ${path}`);
  if (ids !== undefined) assert.deepEqual(await res.json(), { count: ids.length, ids });
  if (status !== 200) assert.deepEqual(articles, store());
}
```

Both passed all 14 rows, and agreed on the inputs outside the table: a repeated `author` parameter
uses the last value, `ids: [1]` is a 422, an empty list publishes nothing. A batch with one unreadable
ID is a 404 and writes nothing: no partial publish. Two concurrent identical bulk publishes both
succeeded, with the same final state. The TypeScript `ID` stops at 15 digits so that `Number` is
exact: with Python's 18, `9007199254740993` rounded to 2^53 and opened, then published, article
`9007199254740992`. IDs past 2^53 stay strings or `bigint` in Node.

### Find the bug

Authors get a dashboard of their own drafts, at `/users/{uid}/drafts/{aid}`.

```typescript
import type { Express } from "express";
import type { Article, Principal } from "./rules.js";

const ID = /^[1-9][0-9]{0,14}$/;

export function addDashboardRoutes(app: Express, articles: Map<number, Article>) {
  app.get("/users/:uid/drafts/:aid", (req, res) => {
    const who: Principal = res.locals.principal;
    if (req.params.uid !== who.id || !ID.test(req.params.aid)) return void res.status(404).json({ status: 404 });
    const draft = articles.get(Number(req.params.aid));
    if (draft === undefined || draft.status !== "draft") return void res.status(404).json({ status: 404 });
    res.json({ id: draft.id, authorId: draft.authorId, coauthors: [...draft.coauthors] });
  });
}
```

<details><summary>Answer</summary>

The route checks the user in the path and then loads the draft by its ID alone. Nothing ties draft
`aid` to user `uid`, and nothing checks the draft against the principal, so any author who asks under
their own name gets anyone's draft, in any tenant.

Reproduced against a local Express 5.3.0 server: `ana` got 200 and the body of `/users/ana/drafts/5`,
`ben`'s draft, and of `/users/ana/drafts/6`, a draft in tenant 2. `/users/ben/drafts/5` gave her 404,
which is the check the route does have. With the fix, both of ana's requests gave 404, and ana and
ben still got their own drafts.

Fix: load the object through its parent, and run the decision function on it.

```typescript
    if (draft === undefined || draft.status !== "draft" || draft.authorId !== req.params.uid
        || !abacCan(who, "read", draft)) return void res.status(404).json({ status: 404 });
```

with `abacCan` imported from the rules. Against a database the same fix is `WHERE id = $1 AND
author_id = $2` plus the check, or row-level security under it
([Enforcement points](enforcement-points.md)).

</details>

## Tradeoffs & when it's wrong

**403 or 404 for an object the caller may not read.** The codes and the general split (404 when
the caller cannot see the object, 403 when they can see it but not do this) are [Authentication vs
authorization vs accounting](../foundations/authn-authz-accounting.md). For BOLA the split has to hold
on every path: nested routes, bulk endpoints and exports included, or the one that answers 403 tells
an attacker which IDs exist.

**Filtering in code or in the query.** Filtering in code, as above, reuses the one decision function
and is trivially consistent with the single read. It also loads every row to discard most of them,
which fails at the first large table: lists, counts and exports become scoped queries or row-level
security ([Enforcement points](enforcement-points.md)), a second encoding of the same rule. The test
table is what keeps the two encodings in step.

**Recommendation.** One decision function; every path that takes an ID calls it on the loaded
object; lists and counts derive from one scoped query; 404 for anything the caller cannot read; and a
test table with at least two principals per object, run against every endpoint.

### What would change the answer

- **Are IDs sequential or otherwise guessable?** Then enumeration costs nothing, so a missed check
  leaks everything quickly; add opaque external IDs to slow scraping. If IDs are random, the check is
  still the only control, since IDs leak through links and logs.
- **Do list, search, count and export read through different code** (a search index, a reporting
  database, an export job)? Then test that every listed ID opens and that no unreadable ID is listed
  or counted. If one scoped query serves them all, one test of it does.
- **Are there bulk endpoints?** Then check every ID before writing any, and choose all-or-nothing or
  per-item results ([Phase 5 — Bulk and batch endpoints](../../05-api-design/bulk-endpoints.md)).
  Without them, the per-request check covers it.
- **Do jobs act on IDs that users submitted?** Then the job carries the requesting principal and
  checks when it runs, since the user's access may have ended. If jobs only act on IDs the system
  chose, a service principal is enough.

## Failure modes & operational cost

The paths where the check usually goes missing, while `GET /articles/{id}` has it:

| Path | How the check goes missing | What covers it |
|---|---|---|
| List, search | the query returns rows the caller cannot read | a scoped query from the same rule |
| Count, export, aggregates | a separate query, written later | derive them from the list's query |
| Bulk (`ids: [...]`) | only the first ID checked, or each after the previous write | check all, then write |
| Nested routes | the parent checked, the child loaded by ID alone | load the child through the parent, then check |
| Writes that move an object | the source checked, not the destination (another tenant, another owner) | check both; keep ownership columns out of the update |
| GraphQL `node(id:)`, nested fields | each resolver loads by ID ([Phase 5 — GraphQL](../../05-api-design/graphql-basics.md)) | every loading resolver calls the check |
| Background jobs | the job runs with service privileges on a user's ID | carry the principal; check when the job runs |

- **Tests with one principal**, which pass with no checks at all. The OWASP Authorization Testing
  Automation Cheat Sheet's "authorization matrix" crosses features and logical roles, with "Data" as
  an optional third dimension; for BOLA, the data dimension is the one that matters.
- **Comparing user IDs.** OWASP: comparing the session's user ID with the ID parameter "isn't a
  sufficient solution to solve Broken Object Level Authorization (BOLA). This approach could address
  only a small subset of cases." Find the bug's route makes exactly that comparison.
- **Existence leaks.** A 403 on one path and a 404 on another, or a count that includes what the list
  hides.
- **Cost.** One more lookup per request where the object is not already loaded, and a test row per
  (principal, endpoint) that grows with both.

## Open questions / to verify

Checked in this session (read 2026-12-19):

- OWASP API Security Top 10 2023, API1 and "API Security Risks", from the project's repository;
  OWASP Authorization Cheat Sheet ("Ensure Lookup IDs are Not Accessible…"); Authorization Testing
  Automation Cheat Sheet ("Context").
- Snippets and tests type-checked (`mypy --strict`, `tsc --strict`) and run: FastAPI 0.168.3, httpx
  0.29.0, Python 3.14.8; Express 5.3.0, Node 24.24.0, TypeScript 7.1.2. Find the bug and the fix
  against a local Express 5.3.0 server with two principals.

Not checked:

- The CWE-639 entry itself; the 2007 and 2019 history in "Why it exists" is from memory.
- GraphQL resolvers and a job queue were not run; their rows in the table are design, not observation.

## Sources

- [OWASP API Security Top 10 (2023) — API1 Broken Object Level Authorization](https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/)
- [OWASP API Security Top 10 (2023) — API Security Risks](https://api-security.owasp.org/editions/2023/en/0x10-api-security-risks/)
- [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP — Authorization Testing Automation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Testing_Automation_Cheat_Sheet.html)
- [CWE-639 — Authorization Bypass Through User-Controlled Key](https://cwe.mitre.org/data/definitions/639.html)
