---
title: Query result mapping and avoiding over-fetching
phase: 02-data
section: orms-and-access-layers
status: learning
updated: 2026-12-17
---

## What it is

Over-fetching is reading more from the database than the caller uses. It comes in
three forms:

- **Wide rows.** `SELECT *`, Kysely's `selectAll()`, or SQLAlchemy's
  `select(Article)` return every column, including a 20 KB `body` and a JSONB
  `meta` that a list page never shows. Postgres stores large values out of line
  (TOAST) and reads them only when the column is asked for, so their cost appears
  exactly when they are selected: TOAST pages read, values decompressed,
  serialized, sent, parsed by the driver, held in memory.
- **A whole entity to read one field.** `session.get(Article, 7).title` sent a
  `SELECT` of all six columns to use one.
- **Rows to answer a question about rows.** Loading comments to take `len()`, or
  an entity to check that it exists, where `count(*)` or `EXISTS` returns one value.

Result mapping is turning the rows into the shape the caller needs. Doing it
efficiently means three things. Select the columns of that shape, and let the
database compute what it can (`left(body, 200)`, `count(*)`, `meta->>'reading_minutes'`).
For read-only lists, map plain rows to the result type instead of building tracked
entities. And name every column, because rows keyed by column name keep only one
value per name.

Why the API shape, the domain model and the row stay separate types is
[Phase 1 — DTOs vs domain models vs DB rows](../../01-architecture/dtos-vs-domain-models.md);
this topic is what the query fetches to fill them. GraphQL lets clients choose
fields, and resolvers must turn that choice into columns or over-fetch anyway
([Phase 5 — GraphQL](../../05-api-design/graphql-basics.md)). Loading too many
*rows of related tables* is [The N+1 problem](n-plus-one.md).

## Why it exists (what came before)

Hand-written SQL named its columns, because someone typed each one. `SELECT *`
appeared in code because it is short and survives schema changes, and ORMs made
the whole row the default unit: an entity is all its mapped columns. Large values
moved into the same rows as JSON and text columns became common, and Postgres's
TOAST kept the table scan cheap by storing them elsewhere, which also hid their
cost until a query asked for them. ORMs then added projections and deferred
columns (`load_only`, `deferred`, Prisma's `select` and `omit`, Drizzle's
`columns`) to narrow what an entity load fetches.

## Smallest example

PostgreSQL 18.7, one fresh database. 2,000 articles, each with a body of about
20 KB that does not compress and a JSONB `meta` with 30 revision notes:

```sql
CREATE TABLE articles (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  author_id    bigint NOT NULL,
  title        text NOT NULL,
  published_at timestamptz NOT NULL,
  body         text NOT NULL,
  meta         jsonb NOT NULL
);
CREATE INDEX ON articles (published_at);
INSERT INTO articles (author_id, title, published_at, body, meta)
SELECT 1 + i % 50, 'Article ' || i, timestamptz '2026-01-01' + i * interval '1 hour',
       (SELECT string_agg(md5(i::text || ':' || n), ' ') FROM generate_series(1, 600) n),
       jsonb_build_object('reading_minutes', 1 + i % 15,
         'revisions', (SELECT jsonb_agg(jsonb_build_object('at', n, 'note', md5(n::text || i))) FROM generate_series(1, 30) n))
FROM generate_series(1, 2000) i;
ANALYZE articles;
SELECT avg(pg_column_size(body))::int AS body_stored, avg(pg_column_size(meta))::int AS meta_stored,
       pg_size_pretty(pg_relation_size('articles')) AS heap,
       pg_size_pretty(pg_relation_size(reltoastrelid)) AS toast
FROM articles, pg_class WHERE pg_class.oid = 'articles'::regclass
GROUP BY reltoastrelid;
--  body_stored | meta_stored |  heap   | toast
--        19799 |        1316 | 3200 kB | 39 MB
```

The list page, the newest 50, all columns and then only the three it shows.
`SERIALIZE` makes `EXPLAIN ANALYZE` also convert the rows for sending, which is
where TOASTed values are read:

```sql
EXPLAIN (ANALYZE, BUFFERS, SERIALIZE, COSTS OFF)
SELECT * FROM articles ORDER BY published_at DESC LIMIT 50;
--  Index Scan Backward using articles_published_at_idx … rows=50.00   Buffers: shared hit=12
--  Serialization: time=0.754 ms  output=1054kB  format=text
--    Buffers: shared hit=278
--  Execution Time: 0.876 ms

EXPLAIN (ANALYZE, BUFFERS, SERIALIZE, COSTS OFF)
SELECT id, title, published_at FROM articles ORDER BY published_at DESC LIMIT 50;
--  Index Scan Backward using articles_published_at_idx … rows=50.00   Buffers: shared hit=12
--  Serialization: time=0.010 ms  output=3kB  format=text
--  Execution Time: 0.042 ms
```

The scan is the same 12 buffers both times; the difference is 278 TOAST buffers
and 1054 kB against 3 kB of output. Without `SERIALIZE`, the plan nodes look
identical and the cost is invisible.

Python, SQLAlchemy 2.1: the entity stays mapped for write paths, and the list
selects the three columns it returns:

```python
from datetime import datetime
from typing import Any, TypedDict

from sqlalchemy import create_engine, select
from sqlalchemy.dialects.postgresql import JSONB
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column


class Base(DeclarativeBase):
    pass


class Article(Base):
    __tablename__ = "articles"
    id: Mapped[int] = mapped_column(primary_key=True)
    author_id: Mapped[int]
    title: Mapped[str]
    published_at: Mapped[datetime]
    body: Mapped[str]
    meta: Mapped[dict[str, Any]] = mapped_column(JSONB)


class ListItem(TypedDict):
    id: int
    title: str
    published_at: datetime


def latest(session: Session, limit: int) -> list[ListItem]:
    stmt = select(Article.id, Article.title, Article.published_at).order_by(Article.published_at.desc()).limit(limit)
    return [{"id": r.id, "title": r.title, "published_at": r.published_at} for r in session.execute(stmt)]


engine = create_engine("postgresql+psycopg://app@/content")
with Session(engine) as session:
    print(latest(session, 50)[0])
```

TypeScript, Kysely: the result type follows the select list, so `r.body` in the
mapping would not compile:

```typescript
import { Kysely, PostgresDialect } from "kysely";
import pg from "pg";

interface DB {
  articles: { id: string; author_id: string; title: string; published_at: Date; body: string; meta: unknown };
}

export interface ListItem {
  id: string;
  title: string;
  publishedAt: Date;
}

export const db = new Kysely<DB>({ dialect: new PostgresDialect({ pool: new pg.Pool({ database: "content" }) }) });

export async function latest(limit: number): Promise<ListItem[]> {
  const rows = await db
    .selectFrom("articles")
    .select(["id", "title", "published_at"])
    .orderBy("published_at", "desc")
    .limit(limit)
    .execute();
  return rows.map((r) => ({ id: r.id, title: r.title, publishedAt: r.published_at }));
}

console.log((await latest(50))[0]);
await db.destroy();
```

Both returned article 2000 first. Timed against the same page built from whole
rows (`select(Article)` and `selectAll()`, mapped to the same items), over a Unix
socket on one machine with statement logging off, best and worst of five runs of
200 pages:

| 50 rows per page | Narrow select | Whole rows |
|---|---|---|
| SQLAlchemy ORM | 0.39–0.44 ms | 3.1–3.4 ms (entities) |
| Kysely | 0.19–0.29 ms | 1.1–1.3 ms |

Over a network, the 1 MB per page also crosses the wire. Building entities costs
something even for narrow columns: 2,000 rows of the three columns took 4.7–5.3 ms
as SQLAlchemy rows and 13.5–14.2 ms as entities loaded with `load_only`.

Narrowing an entity load instead of selecting columns: SQLAlchemy's `load_only`,
Prisma's `select` and Drizzle's `columns` each sent only the named columns, and
Prisma's `omit` every column except the named ones. `session.get(Article, 7).title` sent all six columns; `select(Article.title)`
sent one.

### Find the bug

Moderators see flagged comments with the commenter's name, and remove the ones
that are spam. Using the `db` above, with the two tables added to its `DB`:

```sql
CREATE TABLE users (id bigint PRIMARY KEY, name text NOT NULL);
CREATE TABLE comments (
  id         bigint PRIMARY KEY,
  article_id bigint NOT NULL REFERENCES articles,
  user_id    bigint NOT NULL REFERENCES users,
  body       text NOT NULL,
  flagged    boolean NOT NULL DEFAULT false
);
INSERT INTO users VALUES (1, 'Ana'), (2, 'Ben'), (3, 'Chen');
INSERT INTO comments VALUES
  (1, 1, 1, 'Great read', false),
  (2, 1, 3, 'Cheap watches, click here', true),
  (3, 2, 2, 'Thanks, this fixed my index', false);
```

```typescript
export async function flaggedComments(): Promise<{ id: string; body: string; author: string }[]> {
  const rows = await db
    .selectFrom("comments as c")
    .innerJoin("users as u", "u.id", "c.user_id")
    .selectAll()
    .where("c.flagged", "=", true)
    .orderBy("c.id")
    .execute();
  return rows.map((r) => ({ id: r.id, body: r.body, author: r.name }));
}

export async function removeComment(id: string): Promise<void> {
  await db.deleteFrom("comments").where("id", "=", id).execute();
}
```

<details><summary>Answer</summary>

`selectAll()` across the join sent `select * from "comments" as "c" inner join
"users" as "u" …`, whose result has two columns named `id`: the comment's, then
the user's. node-postgres builds each row as an object keyed by column name, so
the second `id` overwrote the first. `flaggedComments()` returned
`{ id: '3', body: 'Cheap watches, click here', author: 'Chen' }`: Chen's user id.
Removing it deleted comment 3, the innocent "Thanks, this fixed my index", and the
spam stayed. Kysely typed `r.id` as `string`, which both columns are, so nothing
failed to compile, and in test data where a comment and its author happen to share
an id, the bug does not show.

Fix: select the result shape's columns, by name.

```typescript
export async function flaggedComments(): Promise<{ id: string; body: string; author: string }[]> {
  return db
    .selectFrom("comments as c")
    .innerJoin("users as u", "u.id", "c.user_id")
    .select(["c.id", "c.body", "u.name as author"])
    .where("c.flagged", "=", true)
    .orderBy("c.id")
    .execute();
}
```

It returned id `'2'`, and removing it deleted the spam. The same collision
happened in psycopg with `dict_row`; psycopg's default tuples kept both values,
and SQLAlchemy Core's `select(comments, users)` labelled the second one `id_1`.

</details>

## Tradeoffs & when it's wrong

**The case for loading whole rows.** One query shape and one mapping per entity,
reused everywhere; adding a field to a page needs no query change; the ORM's
identity map and unit of work work on full entities, which write paths need
anyway. For a narrow table, the extra columns cost close to nothing, and a list of
named columns per call site is more code to keep in step with the schema.

**The case for selecting what the caller uses.** The cost of a wide row is in
exactly the columns nobody reads: here 1 MB and 278 TOAST buffers per page, and a
page seven to nine times slower through the ORM. A narrow select can be served by a covering
index without touching the table
([Composite, partial and covering indexes](../performance/composite-and-partial-indexes.md)).
A column added to the table later does not flow into the result, and with it into
memory, caches or a response. Every name in the result is chosen, so a collision
shows in the select list, where it can be aliased.

Recommendation, given those cases: select columns for lists, feeds, exports and
anything on a hot path; load entities where a use case edits and saves them. Mark
large columns deferred in the mapping, with loads that raise rather than query,
so an entity load does not drag them along by accident. With SQLAlchemy 2.1.10,
`mapped_column(deferred=True, deferred_raiseload=True)` on `body` and `meta` made
`select(Article)` send only the other four columns, reading `body` raised
`InvalidRequestError`, and `.options(undefer(Article.body))` loaded it in the same
query. Never `SELECT *` across a join.

### What would change the answer

- **Does the table hold large `text`, `bytea` or JSONB columns?** Then select
  columns, or defer those columns in the mapping; with only small columns, whole
  rows cost little.
- **Is it a list or a hot path, or one row on a write path?** Lists and hot paths
  point to projections; a use case that edits the entity points to loading it
  whole.
- **Is the database a network hop away?** Then bytes per page matter more than
  they did on this local socket.
- **Do clients choose the fields** (GraphQL, sparse fieldsets)? Then map the
  requested fields to columns, or every request pays for the widest one.
- **Does the query join tables with shared column names** (`id`, `created_at`,
  `status`)? Then name and alias every column; object-shaped rows keep one value
  per name.

## Failure modes & operational cost

- **Collisions across a join.** The Find the bug: `*` across tables with the same
  column name, and a row keyed by name keeps the last one.
- **Deferred columns loaded one by one.** Ten entities loaded with
  `load_only(id, title)`, then each `body` touched, sent 11 statements.
  `load_only(…, raiseload=True)` raised `InvalidRequestError` instead.
- **New columns leaking through `*`.** A column added to the table appears in
  every `SELECT *` result, and in any response built by spreading the row
  ([Phase 1 — DTOs vs domain models](../../01-architecture/dtos-vs-domain-models.md)).
- **Counting by loading.** Loading every comment to take the length of the list,
  where `count(*)` returns one number.
- **Invisible in plans.** `EXPLAIN ANALYZE` without `SERIALIZE` shows the same
  scan for both pages, and `pg_stat_statements` has times, rows and block counts
  but no column for bytes sent.

Running cost: a projection per read shape, kept in step with the schema, and in
TypeScript a result type per projection, which a typed builder infers. In
exchange: database I/O, network transfer, driver parsing and memory, all
proportional to the columns fetched.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster), SQLAlchemy 2.1.10 with psycopg 3.3.10 (`mypy --strict`), Kysely 0.29.10 with node-postgres 8.23.1, Prisma 7.10.1, Drizzle 0.45.4 (TypeScript 7.0.2 `--strict`, Node 24):

- Every SQL block in order, its output and the `EXPLAIN (ANALYZE, BUFFERS, SERIALIZE)` lines; both snippets, the timings (setup as stated) and the Kysely result type rejecting `body`.
- `pg_stat_statements` (1.12 on 18.7) having no bytes-sent column; `session.get` sending all columns; `load_only`, `raiseload=True` and the 11 statements; `mapped_column(deferred=True, deferred_raiseload=True)` with `undefer`; the SQL sent by Prisma `select`/`omit` and Drizzle `columns`.
- The Find the bug (the received `select *`, the row, the wrong deletion), its fix, and the psycopg `dict_row`, tuple and SQLAlchemy Core behaviour.

Not checked:

- `EXPLAIN (SERIALIZE)` is new in PostgreSQL 17, as I understand it; it was run only on 18.7.
- Whether Postgres can read only a prefix of a compressed TOASTed value for `left(body, 200)`; the bodies here did not compress.
- The timings depend on the data, the machine and the socket; over a network the gap would grow, by an amount not measured. The history (TOAST's origin) is from memory.

Candidate for `practiced`: add a `pg_stat_statements` and payload-size check to a
real list endpoint, replace its whole-row load with a projection, and record bytes
and latency before and after over a real network.

## Sources

- [PostgreSQL 18 — TOAST](https://www.postgresql.org/docs/18/storage-toast.html)
- [PostgreSQL 18 — EXPLAIN (`SERIALIZE`)](https://www.postgresql.org/docs/18/sql-explain.html)
- [SQLAlchemy 2.1 — Column loading options (`load_only`, `defer`, `raiseload`)](https://docs.sqlalchemy.org/en/21/orm/queryguide/columns.html)
- [Kysely — Select (`select`, `selectAll`)](https://kysely.dev/docs/category/select)
- [node-postgres — Queries (row mode)](https://node-postgres.com/features/queries)
- [psycopg 3 — Row factories](https://www.psycopg.org/psycopg3/docs/advanced/rows.html)
- [Prisma — Select fields](https://www.prisma.io/docs/orm/prisma-client/queries/select-fields)
- [Drizzle — Relational queries (`columns`)](https://orm.drizzle.team/docs/rqb)
