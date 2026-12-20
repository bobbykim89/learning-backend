---
title: "Mass assignment / over-posting; explicit allowlists"
phase: 03-security
section: application-vulnerabilities
status: learning
updated: 2026-12-19
---

## What it is

Mass assignment, or over-posting, is copying a request's fields onto an object or into an update
without a list of the fields this caller may set. The OWASP Mass Assignment Cheat Sheet: "Software
frameworks sometimes allow developers to automatically bind HTTP request parameters into program code
variables or objects to make using that framework easier on developers. This can sometimes cause
harm." CWE-915, "Improperly Controlled Modification of Dynamically-Determined Object Attributes".

The OWASP API Security Top 10 (2023 edition) files it under API3, Broken Object Property Level
Authorization, which "combines API3:2019 Excessive Data Exposure and API6:2019 - Mass Assignment,
focusing on the root cause: the lack of or improper authorization validation at the object property
level." OWASP's "object property" is what this topic calls a *field*: a JSON key, a column. On
**write**, the caller sets a field they may not: `status`, `tenant_id`, `author_id`, a role, a price,
or a nested object or array (`settings` replaced whole, a `coauthors` array that grants access). On
**read**, the response carries fields the caller may not see because the handler returned the whole
row: CWE-213, "Exposure of Sensitive Information Due to Incompatible Policies".

[Broken object-level authorization](../authorization/broken-object-level-authorization.md) asks
whether this principal may act on this object; this topic asks, given that they may, which fields.
Both use the decision function of [Authorization models](../authorization/authorization-models.md),
whose article rules decide the fields here: an author may edit their own draft's title, but only an
editor may set `status`.

The usual shapes: a generic update that turns body keys into columns; an ORM-style load, assign every
key, save every column (`Object.assign`, a spread, `setattr` in a loop); a free-form nested object
merged into stored state; the whole row, or `RETURNING *`, sent back. The defence is three explicit
lists: an **input type per operation** with only the fields that operation can change; a
**field-to-action map**, checked against the decision function, for fields whose permission depends
on the caller; and an **output type per audience**. Parsing into typed values is [Phase 1 —
Validation at the boundary](../../01-architecture/boundary-validation.md), and why wire, domain and
storage shapes differ is [Phase 1 — DTOs vs domain models](../../01-architecture/dtos-vs-domain-models.md).

## Why it exists (what came before)

Frameworks of the 2000s sold binding as a feature: a form became a model in one call (Rails'
`update_attributes(params)`, Spring's data binding), and the model was the row. Denylists of protected
fields came first and failed open when a column was added; per-action allowlists followed (history
from memory). The cheat sheet today: "Do not rely on a block-list as the sole protection: a new or
overlooked sensitive field remains bindable."

## Smallest example

`PATCH /articles/{id}` in the content service. The `articles` table has the fields of
[Authorization models](../authorization/authorization-models.md) (`id`, `tenant_id`, `author_id`,
`title`, `body`, `status`, `coauthors`) plus `settings jsonb` (default `{"comments": true,
"featured": false}`; featuring is an editor's separate operation) and `review_note`, an editor's note
that only principals who may publish should see or set. The unsafe twin checks that the caller may
read the article and update or publish it, then turns each body key into `{key} = %s`, quoted with
`sql.Identifier` (TypeScript: `pg.escapeIdentifier`), and returns `RETURNING *`. Quoting stops SQL
injection; every column is writable instead. On PostgreSQL 18.7, in both runtimes:

| Caller, body | Unsafe twin | Version below |
|---|---|---|
| ana, author of draft 1: `{"title": "t", "status": "published"}` | published, no editor involved | 403 |
| ana: `{"tenant_id": 2}` | the draft moved to another tenant | 422 |
| cara, co-author: `{"author_id": "cara"}` | cara owns the article | 422 |
| cara: `{"coauthors": ["cara", "mallory"]}` | mallory added as a co-author | 422 |
| ana: `{"settings": {"comments": true, "featured": true}}` | `featured` set to `true` | 422 |
| ana: `{"settings": {"comments": false}}` | `featured` key gone: the object was replaced | merged; `featured` kept |
| ana: `{"review_note": "approved"}` | the editor's note overwritten | 403 |
| eve, editor: `{"title": "x"}` | title changed, though editors publish and do not edit | 403 |
| ana, any accepted update | response includes `review_note`, `coauthors`, `tenant_id` | neither `review_note`, `coauthors` nor `tenant_id` |
| ana: `{"__proto__": {…}, "title": "p"}`, or `{}` | 500 from the database | 422; `{}` changes nothing |

The version below. Python, Pydantic 2.14.4 and psycopg 3.3.10; `can` is `abac_can` from
[Authorization models](../authorization/authorization-models.md):

```python
import re
from typing import Annotated, Any, Literal, TypedDict

import psycopg
from psycopg.types.json import Jsonb
from pydantic import StringConstraints, TypeAdapter, with_config

from authz import Article, Principal, abac_can as can

class NotFound(Exception): ...
class Forbidden(Exception): ...

@with_config(extra="forbid", strict=True)
class SettingsPatch(TypedDict):
    comments: bool

@with_config(extra="forbid", strict=True)
class ArticlePatch(TypedDict, total=False):
    title: Annotated[str, StringConstraints(min_length=1, max_length=200)]
    body: Annotated[str, StringConstraints(max_length=100_000)]
    settings: SettingsPatch
    status: Literal["draft", "published"]
    review_note: Annotated[str, StringConstraints(max_length=2_000)]

PATCH = TypeAdapter(ArticlePatch)
ACTION = {"title": "update", "body": "update", "settings": "update", "status": "publish", "review_note": "publish"}
ID = re.compile(r"[1-9][0-9]{0,14}")
COLUMNS = "id::text, tenant_id, author_id, title, body, status, coauthors, settings, review_note"

def view(who: Principal, row: dict[str, Any]) -> dict[str, Any]:
    out = {k: row[k] for k in ("id", "title", "body", "status", "author_id", "settings")}
    if can(who, "publish", to_article(row)):
        out["review_note"] = row["review_note"]
    return out

def to_article(row: dict[str, Any]) -> Article:
    return Article(int(row["id"]), row["tenant_id"], row["author_id"], row["status"], frozenset(row["coauthors"]))

def update_article(conn: psycopg.Connection[dict[str, Any]], who: Principal, article_id: str, body: object) -> dict[str, Any]:
    if not ID.fullmatch(article_id):
        raise NotFound
    patch = PATCH.validate_python(body)  # ValidationError: 422
    with conn.transaction():
        row = conn.execute(f"SELECT {COLUMNS} FROM articles WHERE id = %s AND tenant_id = %s FOR UPDATE",
                           (int(article_id), who.tenant_id)).fetchone()
        if row is None or not can(who, "read", to_article(row)):
            raise NotFound
        if any(not can(who, ACTION[field], to_article(row)) for field in patch):
            raise Forbidden
        row = conn.execute(f"""UPDATE articles SET title = coalesce(%(title)s, title), body = coalesce(%(body)s, body),
            settings = settings || coalesce(%(settings)s::jsonb, '{{}}'), status = coalesce(%(status)s, status),
            review_note = coalesce(%(review_note)s, review_note) WHERE id = %(id)s RETURNING {COLUMNS}""",
            {**dict.fromkeys(ACTION), **patch, "settings": Jsonb(patch["settings"]) if "settings" in patch else None,
             "id": int(article_id)}).fetchone()
    assert row is not None
    return view(who, row)
```

TypeScript, Zod 4.6.7 and pg 8.23.1; `can` is `abacCan`:

```typescript
import type pg from "pg";
import { z } from "zod";
import { abacCan as can, type Article, type Principal } from "./authz.js";

export class NotFound extends Error {}
export class Forbidden extends Error {}

const text = (min: number, max: number) => // Pydantic refuses lone surrogates; Zod needs telling
  z.string().min(min).max(max).refine((s) => s.isWellFormed(), "lone surrogate");

const ArticlePatch = z.strictObject({
  title: text(1, 200).optional(),
  body: text(0, 100_000).optional(),
  settings: z.strictObject({ comments: z.boolean() }).optional(),
  status: z.enum(["draft", "published"]).optional(),
  review_note: text(0, 2_000).optional(),
});
const ACTION = { title: "update", body: "update", settings: "update", status: "publish", review_note: "publish" } as const;
const ID = /^[1-9][0-9]{0,14}$/;
const COLUMNS = "id::text, tenant_id, author_id, title, body, status, coauthors, settings, review_note";
type Row = { id: string; tenant_id: number; author_id: string; title: string; body: string;
  status: "draft" | "published"; coauthors: string[]; settings: object; review_note: string };

const toArticle = (row: Row): Article => ({ id: Number(row.id), tenantId: row.tenant_id,
  authorId: row.author_id, status: row.status, coauthors: new Set(row.coauthors) });

function view(who: Principal, row: Row) {
  const { id, title, body, status, author_id, settings, review_note } = row;
  const out = { id, title, body, status, author_id, settings };
  return can(who, "publish", toArticle(row)) ? { ...out, review_note } : out;
}

export async function updateArticle(pool: pg.Pool, who: Principal, articleId: string, body: unknown) {
  if (!ID.test(articleId)) throw new NotFound();
  const patch = ArticlePatch.parse(body); // ZodError: 422
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    const { rows: [row] } = await client.query<Row>(
      `SELECT ${COLUMNS} FROM articles WHERE id = $1 AND tenant_id = $2 FOR UPDATE`, [articleId, who.tenantId]);
    if (!row || !can(who, "read", toArticle(row))) throw new NotFound();
    if (Object.keys(patch).some((f) => !can(who, ACTION[f as keyof typeof ACTION], toArticle(row)))) throw new Forbidden();
    const { rows: [updated] } = await client.query<Row>(`UPDATE articles SET title = coalesce($2, title),
      body = coalesce($3, body), settings = settings || coalesce($4::jsonb, '{}'), status = coalesce($5, status),
      review_note = coalesce($6, review_note) WHERE id = $1 RETURNING ${COLUMNS}`, [articleId, patch.title ?? null,
      patch.body ?? null, patch.settings ? JSON.stringify(patch.settings) : null, patch.status ?? null, patch.review_note ?? null]);
    await client.query("COMMIT");
    return view(who, updated);
  } catch (e) {
    await client.query("ROLLBACK");
    throw e;
  } finally {
    client.release();
  }
}
```

The SQL names its columns, so a column added later is neither writable nor returned until it is
added here. A 403 means nothing changed: ana's title-and-status request left the title alone. The ID
pattern stops at 15 digits so that `Number(row.id)` stays exact.

Both versions returned the same status, body and stored rows for all 40 inputs: the attacks above,
roles against fields, another tenant's article (404), and malformed input: `null`, `5` or `"true"`
where a string or boolean belongs, an empty title, 200 and 201 characters or emoji (both libraries
counted code points), a lone surrogate (Zod passed it until the `refine`), a duplicate key (the last
won in both), `__proto__`, an array, `null` or string body, and IDs `0`, `01`, `+1`, `1\n`, 16 digits.

**`RACE`:** the check reads `status`, then the update writes. An editor's publish, a plain `UPDATE`
on a second connection, was injected between ana's check and her update. As shown, it waited for her
commit, so she edited a draft that was then published. With `FOR UPDATE` removed, the publish
committed first and her response came back `status: published` with her new title: an author had
edited a published article. The same in both runtimes.

### Find the bug

The read route serves `ArticleOut` to everyone who may read the article; editors read notes elsewhere.
`current_principal` and `db` are the service's dependencies, not shown.

```python
from typing import Annotated, Any, Literal

import psycopg
from fastapi import Depends, FastAPI, HTTPException, Path
from fastapi.responses import JSONResponse
from pydantic import BaseModel

from articles import COLUMNS, to_article
from authz import Principal, abac_can as can
from deps import current_principal, db

app = FastAPI()

class ArticleOut(BaseModel):
    id: str
    title: str
    body: str
    status: Literal["draft", "published"]
    author_id: str

@app.get("/articles/{article_id}", response_model=ArticleOut)
def read_article(article_id: Annotated[str, Path(pattern=r"^[1-9][0-9]{0,14}$")],
                 who: Annotated[Principal, Depends(current_principal)],
                 conn: Annotated[psycopg.Connection[dict[str, Any]], Depends(db)]) -> Any:
    row = conn.execute(f"SELECT {COLUMNS} FROM articles WHERE id = %s AND tenant_id = %s",
                       (int(article_id), who.tenant_id)).fetchone()
    if row is None or not can(who, "read", to_article(row)):
        raise HTTPException(404)
    return JSONResponse(row, headers={"Cache-Control": "private, no-store"})
```

<details><summary>Answer</summary>

`response_model` filters only what FastAPI serializes, and a returned `Response` is not serialized.
FastAPI's docs: "when you return a `Response`, **FastAPI** will pass it directly. It won't do any data
conversion with Pydantic models". Ray, a reader, sent `GET /articles/2` to a local FastAPI 0.168.3
server and got all nine columns, `"review_note": "legal checked"`, `tenant_id` and `coauthors`
included. The docs say the same of any `Response` subclass.

Fix: return the row and set the header on the `Response` FastAPI injects.

```python
from fastapi import Depends, FastAPI, HTTPException, Path, Response
...
                 conn: Annotated[psycopg.Connection[dict[str, Any]], Depends(db)], response: Response) -> Any:
    ...
    response.headers["Cache-Control"] = "private, no-store"
    return row
```

With the fix, the same request returned the five `ArticleOut` fields and the header; Ana and Eve got
the same five for the draft; the 404s (Ray on the draft, Ana on another tenant) and 422s stayed.

</details>

## Tradeoffs & when it's wrong

**Reject unknown fields, or ignore them.** For rejecting: every probe for a hidden field gets a 422,
and a client that believes it set a field learns at once that it did not. For ignoring: clients built
against a newer API version keep working against an older server, and the parsed value holds only
declared fields, so ignoring is safe *as long as the parsed value is what reaches the update*. The
general choice is [Phase 1 — Validation at the boundary](../../01-architecture/boundary-validation.md)'s.
Security adds one rule either way: a *known* field the caller may not set is a 403, never silently
dropped, or a client believes an author published. (A 403 does confirm the field exists; for an
internal field no client should know of, 422 hides it.)

**One input type per caller, or one per operation plus a field-to-action map.** Separate types
(`AuthorPatch`, `EditorPatch`) make each list obvious, but the role is not enough: whether ana may set
`title` depends on the article (her own draft, or one she co-authors). The map, checked with the
decision function on the locked row, follows the article rules exactly, one entry per field.

**Explicit output mapping, or a serializer that filters.** Mapping by hand is visible in review and
cannot be bypassed, but it is a second list to maintain. Framework filtering (`response_model`,
serializer field lists) is less code, and the Find the bug shows how quietly a return path skips it.
Generic update helpers are the write-side twin: no repetition, no injection with quoted identifiers,
and an open column list.

### What would change the answer

- **Do clients upgrade on their own schedule** (mobile apps, partners)? Then ignore unknown fields
  but log them, and still return 403 for a known field the caller may not set. If clients deploy
  with the server, reject unknown fields with 422.
- **Does permission for a field depend on the caller or on the object's state** (editor against
  author, draft against published)? Then keep a field-to-action map checked on the row locked in the
  same transaction as the write. If every caller of an operation may set the same fields, the input
  type alone is the allowlist.
- **Do several audiences read the same resource?** Then choose an output type per audience with the
  decision function. If one audience reads it, one explicit output type, never the row.
- **Does the resource hold nested objects or arrays** (JSON settings, a list of grants)? Then give
  each nested object its own strict type, merge rather than replace, and move grants such as
  co-authors to their own operation. If the resource is flat, the top-level type is the whole list.

## Failure modes & operational cost

- **Default-open helpers.** A generic update, an ORM that saves every field of a loaded object, or
  `SELECT *` publishes each new column, for writing and reading, the day it is added.
- **Check and write apart.** The `RACE` above. Lock the row, or put the rule in the `UPDATE`'s `WHERE`.
- **Nested replacement and free-form fields.** `settings = %s` deletes keys the caller never saw; a
  `dict` or `z.record` field accepts every key, editor-only ones included. A nested `z.object` inside
  `z.strictObject` strips unknown keys rather than rejecting them (Zod 4.6.7): each level needs its own
  strictness.
- **Errors that name the schema.** The twin's 500 for `__proto__` was the database's "column does not
  exist"; a handler that passes the message on lists the columns.
- **Field selection** (GraphQL): each field resolver needs the audience check; see
  [Phase 5 — GraphQL in production](../../05-api-design/graphql-in-production.md).

Running cost: one input type per operation, one output type per audience, the field-to-action map,
and a test per role per field. Adding a writable field takes three edits.

## Open questions / to verify

Checked (Python 3.14.8, Node 24.24.0, mypy 2.5.0 and TypeScript 7.1.2 `--strict`; Pydantic 2.14.4,
psycopg 3.3.10, FastAPI 0.168.3, uvicorn 0.58.0, Zod 4.6.7, pg 8.23.1; PostgreSQL 18.7 in a throwaway
container): every row of the table, the parity and `RACE` runs in both runtimes, the Find the bug and
its fix against a local server, and the Zod and Pydantic behaviours named above. Read 2026-12-19:
OWASP API3:2023 and the Mass Assignment Cheat Sheet (source commit 2026-10-04), CWE-915 and CWE-213
(CWE 5.1), FastAPI "Return a Response Directly".

Not checked: ORM field lists and save-all defaults (SQLAlchemy, Prisma, TypeORM, Mongoose); the Rails
and Spring history; field-level authorization in GraphQL servers.

## Sources

- [OWASP API Security Top 10 (2023) — API3 Broken Object Property Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa3-broken-object-property-level-authorization/)
- [OWASP — Mass Assignment Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Mass_Assignment_Cheat_Sheet.html)
- [CWE-915 — Improperly Controlled Modification of Dynamically-Determined Object Attributes](https://cwe.mitre.org/data/definitions/915.html)
- [CWE-213 — Exposure of Sensitive Information Due to Incompatible Policies](https://cwe.mitre.org/data/definitions/213.html)
- [FastAPI — Return a Response Directly](https://fastapi.tiangolo.com/advanced/response-directly/)
- [FastAPI — Response Model](https://fastapi.tiangolo.com/tutorial/response-model/)
- [Pydantic — Configuration (`with_config`)](https://docs.pydantic.dev/latest/api/config/)
- [Zod — Objects (`z.strictObject`)](https://zod.dev/api#objects)
