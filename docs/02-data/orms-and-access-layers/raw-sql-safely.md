---
title: "Dropping to raw SQL safely: parameterization, typed query builders"
phase: 02-data
section: orms-and-access-layers
status: learning
updated: 2026-12-17
---

## What it is

A parameterized query sends the SQL text and the values separately. With `$1` in
the text, the driver uses Postgres's extended protocol: the server parses the
statement first and receives the values afterwards, so no value can change what the
statement does. A title of `x' OR '1'='1` is a 12-character string, never SQL.
psycopg 3 turns `%s` into `$1` and binds on the server; node-postgres takes `$1`
directly. Without parameters, both drivers sent the text through the simple
protocol, which accepts several statements separated by `;`. With parameters,
Postgres refused a second statement ("cannot insert multiple commands into a
prepared statement").

A parameter stands where a value can stand, and nowhere else:

| Part of the query | As a parameter | What to do instead |
|---|---|---|
| A value in `WHERE`, `VALUES`, `UPDATE … SET` | works | a placeholder |
| A list for membership | `IN ($1)` with an array fails | `= ANY($1)` with one array; an empty array matches nothing |
| `LIMIT`, `OFFSET` | works in Postgres | a placeholder |
| A table or column name | `FROM $1` is a syntax error; `ORDER BY $1` parses and sorts by a constant | an allowlist mapping input to a fixed identifier |
| `ASC`/`DESC`, other keywords | syntax error | an allowlist mapping input to the keyword |
| A setting: `SET statement_timeout = $1` | syntax error | `SELECT set_config('statement_timeout', $1, false)` |

Everything in the right-hand column that is not a placeholder ends up as text in
the statement, so it must come from the code, not from the request. An allowlist
maps request values to constants: `{"views": "views"}`, or a two-way choice such as
`direction === "asc" ? "ASC" : "DESC"`. Quoting an identifier (`sql.Identifier`,
`pg.escapeIdentifier`) stops input breaking out of the name, but still lets the
client pick any column, including unindexed and private ones.

**Tagged templates and their unsafe twins.** Several libraries let you write
``sql`… ${value}` `` and turn each `${…}` into a parameter. The tag sees the
literal parts and the values separately; an ordinary template literal or f-string
joins them into one string before any library sees it. Each such helper has an
escape hatch that takes a finished string, and that hatch is the injection risk.
**Typed query builders** (Kysely, Drizzle's SQL-like API, SQLAlchemy Core) build the
statement from method calls, so values are always parameters and identifiers come
from the schema. Where you write raw SQL is a property of the tool
([ORM landscape](orm-landscape.md)); the injection attack class itself is
[Phase 3 — Injection](../../03-security/application-vulnerabilities/injection.md).

## Why it exists (what came before)

Early database APIs took one string, so programs built queries by concatenation
and escaped quotes by hand, which failed with every forgotten call and every
character set or quoting rule the escaper did not know. Postgres's version 3 wire
protocol added `Parse` and `Bind` messages, which carry the values apart from the
text. Drivers then offered placeholders everywhere, and the remaining
holes are the parts of a query that cannot be values: names, keywords and lists.
Tagged templates in JavaScript (ES2015) and template strings in Python 3.14 made
the safe form as short to type as the unsafe one.

## Smallest example

PostgreSQL 18.7, one fresh database. The draft must never leave the database
through the public list:

```sql
CREATE TABLE articles (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  author_id    bigint NOT NULL,
  title        text NOT NULL,
  status       text NOT NULL,
  published_at timestamptz NOT NULL,
  views        bigint NOT NULL DEFAULT 0
);
INSERT INTO articles (author_id, title, status, published_at, views) VALUES
  (1, 'Indexes 101', 'published', '2026-03-01', 120),
  (1, 'Why 3NF', 'published', '2026-03-02', 80),
  (2, 'Upserts', 'published', '2026-03-03', 300),
  (2, 'Embargoed: Q3 results', 'draft', '2026-09-30', 0);
```

`PREPARE` shows what the server does with a parameter:

```sql
PREPARE by_title(text) AS
  SELECT id, title FROM articles WHERE status = 'published' AND title = $1;
EXECUTE by_title('x'' OR ''1''=''1');                -- 0 rows: one text value
PREPARE by_authors(bigint[]) AS
  SELECT id, title FROM articles WHERE status = 'published' AND author_id = ANY($1) ORDER BY id;
EXECUTE by_authors('{2}');                           -- 3 | Upserts
EXECUTE by_authors('{}');                            -- 0 rows, no error
PREPARE sorted(text) AS SELECT id, title FROM articles WHERE status = 'published' ORDER BY $1 DESC;
EXECUTE sorted('views');                             -- ids 1, 2, 3: not by views
PREPARE from_table(text) AS SELECT id FROM $1;       -- ERROR: syntax error at or near "$1"
```

Python, psycopg 3: list published articles by some authors, sorted by a column
the client names. Values go in as parameters; the column and direction come from
allowlists:

```python
import psycopg
from psycopg import sql

SORT_COLUMNS = {"published": sql.Identifier("published_at"), "views": sql.Identifier("views")}
DIRECTIONS = {"asc": sql.SQL("ASC"), "desc": sql.SQL("DESC")}


def list_articles(
    conn: psycopg.Connection, author_ids: list[int], sort: str, direction: str, limit: int
) -> list[tuple[int, str]]:
    column, dir_ = SORT_COLUMNS.get(sort), DIRECTIONS.get(direction)
    if column is None or dir_ is None:
        raise ValueError(f"cannot sort by {sort!r} {direction!r}")
    query = sql.SQL(
        "SELECT id, title FROM articles WHERE status = 'published' AND author_id = ANY(%s)"
        " ORDER BY {column} {dir}, id LIMIT %s"
    ).format(column=column, dir=dir_)
    return conn.execute(query, (author_ids, limit)).fetchall()


with psycopg.connect("dbname=content user=app") as conn:
    print(list_articles(conn, [1, 2], "views", "desc", 2))
```

TypeScript, node-postgres. A `Map`, because a lookup on a plain object also finds
inherited keys: on `{ views: "views" }`, the key `"constructor"` returned
`function Object() { [native code] }`.

```typescript
import pg from "pg";

const SORT_COLUMNS = new Map([["published", "published_at"], ["views", "views"]]);
const DIRECTIONS = new Map([["asc", "ASC"], ["desc", "DESC"]]);

export async function listArticles(pool: pg.Pool, authorIds: number[], sort: string, direction: string, limit: number) {
  const column = SORT_COLUMNS.get(sort);
  const dir = DIRECTIONS.get(direction);
  if (column === undefined || dir === undefined) throw new RangeError(`cannot sort by ${sort} ${direction}`);
  const { rows } = await pool.query<{ id: string; title: string }>(
    `SELECT id, title FROM articles WHERE status = 'published' AND author_id = ANY($1)
     ORDER BY ${column} ${dir}, id LIMIT $2`,
    [authorIds, limit],
  );
  return rows;
}

const pool = new pg.Pool({ database: "content" });
console.log(await listArticles(pool, [1, 2], "views", "desc", 2));
await pool.end();
```

Both returned Upserts, then Indexes 101. With `log_statement = 'all'`, the server
logged `… author_id = ANY($1) ORDER BY "views" DESC, id LIMIT $2` (unquoted `views`
from node-postgres) and, separately, `Parameters: $1 = '{1,2}', $2 = '2'`. Sorting
by `title`, a direction of `desc; drop`, or a sort key of `__class__` (Python) or
`constructor` (TypeScript) raised before any SQL was sent; an empty author list
returned no rows.

The tag and its twin, a character apart: Python 3.14 template strings with
psycopg 3.3 on the `conn` above, and Kysely's `sql` on a `Kysely` instance `db`:

```python
title = "x' OR '1'='1"
conn.execute(t"SELECT id FROM articles WHERE status = 'published' AND title = {title}")    # 0 rows
conn.execute(f"SELECT id FROM articles WHERE status = 'published' AND title = '{title}'")  # 4 rows
```

```typescript
const title = "x' OR '1'='1";
await sql`SELECT id FROM articles WHERE status = 'published' AND title = ${title}`.execute(db);         // 0 rows
await sql.raw(`SELECT id FROM articles WHERE status = 'published' AND title = '${title}'`).execute(db); // 4 rows
```

The safe lines reached the server as `… title = $1` with the value as a parameter.
The unsafe ones arrived as `… AND title = 'x' OR '1'='1'`, which `AND` binds before
`OR`, so every row matched, draft included. The other libraries here, run with the
same input:

| Library | Parameterized | Unsafe twin (string in, SQL out) | Identifiers |
|---|---|---|---|
| psycopg 3.3 | `%s`; `t"…{v}"` | f-string or `+` into `execute` | `sql.Identifier`, `t"{name:i}"` |
| SQLAlchemy 2.1 | `text("… :v")` with params | `text(f"…")` | mapped columns |
| Kysely 0.29 | ``sql`…${v}` ``, builder | `sql.raw` | `sql.ref`, `sql.id` (quoted; allowlist first: Kysely documents them as unsafe with unchecked input) |
| Drizzle 0.45 | ``sql`…${v}` ``, builder | `sql.raw` | `sql.identifier` |
| Prisma 7.10 | ``$queryRaw`…${v}` `` | `$queryRawUnsafe`, `Prisma.raw` | none |

Lists: Drizzle expanded a JS array in its `sql` template to `IN ($1, $2)`, and an
empty array to `IN ()`, which failed with `42601 syntax error`. With
``= ANY(${sql.param(ids)})`` it sent one array parameter and returned no rows for
`[]`; its builder's `inArray(col, [])` sent `where false`. Prisma needs
`Prisma.join`, and SQLAlchemy's `bindparam("ids", expanding=True)` rendered an
empty list as a subquery that matches nothing.

### Find the bug

Readers sort the public list by clicking a column header, which sends that
column's name. New columns should be sortable without a code change.

```typescript
import pg from "pg";

const quoted = (name: string) => `"${name}"`;

export async function articleList(pool: pg.Pool, sort: string, direction: string, limit: number) {
  const dir = direction === "asc" ? "ASC" : "DESC";
  const { rows } = await pool.query<{ id: string; title: string }>(
    `SELECT id, title FROM articles WHERE status = 'published' ORDER BY ${quoted(sort)} ${dir}, id LIMIT $1`,
    [limit],
  );
  return rows;
}
```

<details><summary>Answer</summary>

`sort` is request input placed in the SQL text, and the double quotes do not
contain it: a `"` inside `sort` closes the identifier and whatever follows is SQL.
With `sort` set to `title", CAST((SELECT title FROM articles WHERE status = 'draft'
LIMIT 1) AS int), "id`, the server received:

```
SELECT id, title FROM articles WHERE status = 'published'
ORDER BY "title", CAST((SELECT title FROM articles WHERE status = 'draft' LIMIT 1) AS int), "id" ASC, id LIMIT $1
```

and failed with `22P02 invalid input syntax for type integer: "Embargoed: Q3
results"`. An API that passes database errors through has just published the
draft's title. The `LIMIT $1` parameter did not help: parameters protect values,
and this is a name.

Fix: map the input to a fixed set of columns.

```typescript
const SORT_COLUMNS = new Map([["published_at", "published_at"], ["views", "views"], ["title", "title"]]);

export async function articleList(pool: pg.Pool, sort: string, direction: string, limit: number) {
  const column = SORT_COLUMNS.get(sort);
  if (column === undefined) throw new RangeError(`cannot sort by ${sort}`);
  const dir = direction === "asc" ? "ASC" : "DESC";
  const { rows } = await pool.query<{ id: string; title: string }>(
    `SELECT id, title FROM articles WHERE status = 'published' ORDER BY ${column} ${dir}, id LIMIT $1`,
    [limit],
  );
  return rows;
}
```

The three columns sorted as before, and the payload raised `RangeError` without a
query. Replacing `quoted` with `pg.escapeIdentifier`, which doubles embedded quotes,
also stopped the breakout (`42703`, no such column), but any column of the table
stays sortable, indexed or not; a new sortable column is one line in the map.

</details>

## Tradeoffs & when it's wrong

**The case for raw SQL with placeholders.** All of SQL is available (CTEs,
`LATERAL`, `MERGE`, `FOR UPDATE SKIP LOCKED`), the statement in the code is the
statement in `pg_stat_statements`, and a reviewer needs to know SQL, not a library.
Parameters cover nearly every value, and the rest is a short allowlist.

**The case for a typed builder.** Dynamic queries (optional filters, a chosen sort)
are assembled from method calls instead of string pieces, so the unsafe shape is
hard to write. Kysely's `orderBy` threw `Invalid order by direction` for anything
but `"asc"` or `"desc"`, at runtime, even when the type was cast away.
SQLAlchemy's `order_by("views")` resolved to the column, and
`order_by("views; drop")` raised `CompileError`. Prisma's `$queryRaw`, Kysely's
`sql` and Drizzle's `sql` called with a plain string instead of a template were
compile errors. **Against:** the builder covers less than SQL, and the queries it
cannot express go to its raw hatch anyway, which is where the twins live.

Python's types can catch the f-string: psycopg types `execute`'s query as
`LiteralString` (or `sql.SQL`, or a template). Pyright 1.1.414 rejected
`conn.execute(f"… '{title}'")`; mypy 2.5.0 `--strict` accepted it, because mypy does
not enforce `LiteralString`.

Recommendation, given those cases: use the builder for queries assembled at
runtime, and raw SQL with placeholders for fixed statements the builder cannot
express. Allowlist every identifier and keyword that depends on input, and make
string-in helpers (`sql.raw`, `$queryRawUnsafe`, `text(f"…")`) something review
looks for.

### What would change the answer

- **Do queries change shape at runtime** (optional filters, client-chosen sort
  and columns)? Then a builder, or a small allowlist-based composer
  (`psycopg.sql`), beats string assembly.
- **Is much of the SQL beyond the builder** (reporting, `LATERAL`, locking
  clauses)? Then raw SQL with placeholders is the main tool, and the review rule
  is "no request data outside a placeholder or an allowlist".
- **Does the Python project run pyright, or only mypy?** Under pyright,
  psycopg's `LiteralString` typing rejects f-strings in `execute`; under mypy,
  add a lint rule or rely on review.
- **Does the code set session options from input** (`statement_timeout`,
  `search_path`)? Then `set_config()` with a parameter, since `SET` cannot take
  one, and allowlist the value too: a parameterized `search_path` still lets the
  input choose which schema's tables the queries read, which in a schema-per-tenant
  design is another tenant's data.

## Failure modes & operational cost

- **An identifier from the request.** The Find the bug: quoting by hand, or
  interpolating a sort key, reopens injection inside an otherwise parameterized
  query.
- **A parameter where a name belongs.** `ORDER BY $1` sorts by a constant; no
  error, and the list comes back in whatever order the scan produced.
- **Hand-built `IN` lists.** One placeholder per item, `IN ()` on an empty list,
  and placeholder numbering bugs; `= ANY($1)` has none of these.
- **Wildcards in parameters.** A parameter to `LIKE` or `ILIKE` is still a
  pattern: a search for `%_%` matched all four titles. Escape `%`, `_` and `\` in
  the value.
- **Parameters in logs.** With `log_statement = 'all'`, the server log recorded
  every parameter value, which includes whatever secrets the queries carry.

Running cost: an allowlist per dynamic identifier and a review rule for the
string-in helpers.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, `log_statement = 'all'` to see what the server received), psycopg 3.3.10 (Python 3.13, and 3.14 for template strings), SQLAlchemy 2.1.10, mypy 2.5.0 `--strict`, pyright 1.1.414; node-postgres 8.23.1, Kysely 0.29.10, Drizzle 0.45.4, Prisma 7.10.1 with `@prisma/adapter-pg` (TypeScript 7.0.2 `--strict`, Node 24):

- Every SQL block in order; `IN ($1)` with an array (`operator does not exist` under `PREPARE`, `22P02` from node-postgres); `SET … = $1` and `set_config`; single versus multiple statements with and without parameters, in both drivers.
- Both `list_articles` versions and their rejected inputs; the object-literal `"constructor"` lookup; the template-string, f-string, `sql` and `sql.raw` lines; every row of the twins table, including `sql.ref`/`sql.id` and `sql.identifier` doubling an embedded `"`; list expansion in Drizzle (including `IN ()` failing on an empty array, `= ANY(${sql.param(ids)})` and `inArray` returning no rows), `Prisma.join` and SQLAlchemy's expanding `bindparam`.
- Kysely's runtime direction check, SQLAlchemy's string `order_by`, the compile errors for plain-string calls, and pyright versus mypy on `LiteralString`.
- The Find the bug, the statement received and its error; the fix; the `pg.escapeIdentifier` variant.

Not checked:

- `LIMIT` placeholders in other databases' drivers (MySQL with emulated prepared statements is said to quote them as strings).
- Kysely documents `sql.ref`, `sql.id` and `sql.lit` as unsafe with unchecked input, though they quoted the test input correctly; I have not read why.
- The history (protocol version 3 arriving with Postgres 7.4, tagged templates in ES2015) is from memory.
- Prisma's generated namespace exports `sql`, `join`, `raw` and `empty`, and no identifier helper; I did not look further.

Candidate for `practiced`: grep a real codebase for every string-in helper and every
interpolated identifier, and replace each with a parameter or an allowlist.

## Sources

- [PostgreSQL 18 — Frontend/backend protocol: extended query](https://www.postgresql.org/docs/18/protocol-flow.html#PROTOCOL-FLOW-EXT-QUERY)
- [PostgreSQL 18 — PREPARE](https://www.postgresql.org/docs/18/sql-prepare.html)
- [PostgreSQL 18 — Row and array comparisons (`ANY`)](https://www.postgresql.org/docs/18/functions-comparisons.html)
- [PostgreSQL 18 — `set_config`](https://www.postgresql.org/docs/18/functions-admin.html#FUNCTIONS-ADMIN-SET)
- [psycopg 3 — Passing parameters to SQL queries](https://www.psycopg.org/psycopg3/docs/basic/params.html)
- [psycopg 3 — `psycopg.sql`: SQL string composition](https://www.psycopg.org/psycopg3/docs/api/sql.html)
- [psycopg 3 — Template string queries](https://www.psycopg.org/psycopg3/docs/basic/tstrings.html)
- [node-postgres — Queries (parameterized queries)](https://node-postgres.com/features/queries)
- [Kysely — Raw SQL (`sql` template tag)](https://kysely.dev/docs/recipes/raw-sql)
- [Drizzle — Magic `sql` operator](https://orm.drizzle.team/docs/sql)
- [Prisma — Raw queries](https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/raw-queries)
- [PEP 675 — Arbitrary literal string type](https://peps.python.org/pep-0675/)
- [PEP 750 — Template strings](https://peps.python.org/pep-0750/)
- [OWASP — Query parameterization cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html)
