---
title: The N+1 problem — detecting it, and eager loading strategies
phase: 02-data
section: orms-and-access-layers
status: learning
updated: 2026-12-17
---

## What it is

The N+1 problem is one query for a list of N parents, then one query per parent
for a relation, and another N for each further relation: ten articles with their
comments and tags is 21 queries. Each is fast; the cost is N round trips and N
times the per-statement overhead, so it grows with the list and with the distance
to the database, and hides in development, where both are small. It comes from
loading one parent's relation at a time: lazy loading in a loop
([What an ORM does](what-an-orm-does.md)), a repository call per item, or a
GraphQL resolver that runs once per object.

**Detecting it.**

- **The statement log for one request** repeats one statement with different ids.
- **Counting queries in a test.** Record statements with an engine or driver hook
  and assert an upper bound per endpoint.
- **`pg_stat_statements`.** A relation query whose `calls` is a multiple of the
  list query's, a few `rows` each; set-up and ranking are
  [Finding slow queries](../performance/finding-slow-queries.md).
- **Making lazy loads fail.** Raise on lazy access, so tests catch it.

**Fixing it: eager loading.** Load the relation for all N parents at once:

- **A join.** One query; parent columns repeat per child, and two collections of
  one parent multiply (5 comments and 3 tags is 15 rows for that article).
- **A batched query per relation.** `WHERE article_id = ANY($1)` with the parent
  ids as one array, grouped by parent in code: 1 + R queries for R relations.
- **A correlated subquery or `LATERAL` with JSON aggregation.** One query, one row
  per parent, collections as JSON arrays. The SQL itself is
  [Joins, window functions, CTEs](../relational-fundamentals/sql-beyond-crud.md).

Or nest the data in the parent row: [JSONB vs normalized columns](../modeling-patterns/jsonb-vs-normalized-columns.md).

## Why it exists (what came before)

Hand-written reports had joins. N+1 spread when ORMs made a relation look like a
field: `article.comments` reads like memory access while lazy loading runs a
query. Hibernate's documentation called it the "N+1 selects problem", and ORMs
added per-query fetch plans (join, batch, subselect). GraphQL brought it back,
since each field's resolver runs once per object; DataLoader batches those calls,
the second strategy above ([Phase 5 — GraphQL](../../05-api-design/graphql-basics.md)).

## Smallest example

PostgreSQL 18.7, one fresh database. 100 articles by ten authors, 5 comments and 3
tags per article:

```sql
CREATE TABLE articles (
  id           bigint PRIMARY KEY,
  author_id    bigint NOT NULL,
  title        text NOT NULL,
  published_at timestamptz NOT NULL
);
CREATE TABLE comments (
  id         bigint PRIMARY KEY,
  article_id bigint NOT NULL REFERENCES articles,
  body       text NOT NULL
);
CREATE TABLE article_tags (
  article_id bigint NOT NULL REFERENCES articles,
  tag        text NOT NULL,
  PRIMARY KEY (article_id, tag)
);
CREATE INDEX ON comments (article_id);
INSERT INTO articles
SELECT i, 1 + i % 10, 'article ' || i, timestamptz '2026-01-01' + i * interval '1 hour'
FROM generate_series(1, 100) i;
INSERT INTO comments SELECT i, 1 + i % 100, 'comment ' || i FROM generate_series(1, 500) i;
INSERT INTO article_tags SELECT a, t FROM generate_series(1, 100) a, unnest(ARRAY['postgres', 'sql', 'orm']) t;
```

The page: author 3's articles, newest first, with comments and tags. One join
for both collections returns the product:

```sql
SELECT count(*) AS rows, count(DISTINCT a.id) AS articles,
       count(DISTINCT c.id) AS comments, count(DISTINCT (t.article_id, t.tag)) AS tags
FROM articles a
LEFT JOIN comments c ON c.article_id = a.id
LEFT JOIN article_tags t ON t.article_id = a.id
WHERE a.author_id = 3;
--  rows | articles | comments | tags
--   150 |       10 |       50 |   30
```

Batched loading fetches the same 10 + 50 + 30 rows in three queries, one per table
(the code below does it for comments). Nested as JSON, comments shown (tags work the same
way), 10 rows in one query:

```sql
SELECT a.id, a.title, c.comments
FROM articles a
CROSS JOIN LATERAL (
  SELECT coalesce(json_agg(json_build_object('id', id, 'body', body) ORDER BY id), '[]') AS comments
  FROM comments WHERE article_id = a.id
) c
WHERE a.author_id = 3
ORDER BY a.published_at DESC;
--  92 | article 92 | [{"id" : 91, "body" : "comment 91"}, …4 more]   (first of 10 rows)
```

Python, SQLAlchemy 2.1, loading comments; the strategy is a query option, and a
test counts what the page sends:

```python
from datetime import datetime
from typing import Any

from sqlalchemy import ForeignKey, create_engine, event, select
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column, relationship, selectinload
from sqlalchemy.sql.base import ExecutableOption


class Base(DeclarativeBase):
    pass


class Article(Base):
    __tablename__ = "articles"
    id: Mapped[int] = mapped_column(primary_key=True)
    author_id: Mapped[int]
    title: Mapped[str]
    published_at: Mapped[datetime]
    comments: Mapped[list["Comment"]] = relationship(order_by="Comment.id")


class Comment(Base):
    __tablename__ = "comments"
    id: Mapped[int] = mapped_column(primary_key=True)
    article_id: Mapped[int] = mapped_column(ForeignKey("articles.id"))
    body: Mapped[str]


def author_page(session: Session, author_id: int, *options: ExecutableOption) -> list[dict[str, object]]:
    stmt = (
        select(Article)
        .where(Article.author_id == author_id)
        .order_by(Article.published_at.desc())
        .options(*options)
    )
    return [{"title": a.title, "comments": [c.body for c in a.comments]} for a in session.scalars(stmt).unique()]


engine = create_engine("postgresql+psycopg://app@/content")
statements: list[str] = []


@event.listens_for(engine, "before_cursor_execute")
def record(conn: Any, cursor: Any, statement: str, params: Any, context: Any, executemany: bool) -> None:
    statements.append(statement)


def test_author_page_query_count() -> None:
    with Session(engine) as session:
        statements.clear()
        author_page(session, 3, selectinload(Article.comments))
        assert len(statements) <= 2
```

For author 3 the hook counted: lazy loading 11 (60 rows), `selectinload` 2
(`WHERE article_id IN (…)`), `joinedload` 1 (`LEFT OUTER JOIN`, 50 rows),
`subqueryload` 2 (the parent query as a subquery); all the same page. In a separate run with a `tags`
relationship also mapped and loaded, lazy loading sent 21 and `joinedload` fetched
150 rows. `joinedload` on a collection needs `.unique()`, or SQLAlchemy raises.

After one lazy page view with comments and tags, `pg_stat_statements` (reset first)
listed comments and tags at 10 calls each (50, 30 rows), articles at 1 (10 rows).

TypeScript, Kysely, batched, with the same kind of test:

```typescript
import assert from "node:assert/strict";
import { Kysely, PostgresDialect } from "kysely";
import pg from "pg";

interface DB {
  articles: { id: string; author_id: string; title: string; published_at: Date };
  comments: { id: string; article_id: string; body: string };
}

export const queries: string[] = [];
export const db = new Kysely<DB>({
  dialect: new PostgresDialect({ pool: new pg.Pool({ database: "content" }) }),
  log: (event) => {
    if (event.level === "query") queries.push(event.query.sql);
  },
});

export async function withComments(articles: { id: string; title: string }[]) {
  const comments = await db
    .selectFrom("comments")
    .select(["article_id", "body"])
    .where((eb) => eb("article_id", "=", eb.fn.any(eb.val(articles.map((a) => a.id)))))
    .orderBy("id")
    .execute();
  const page = new Map(articles.map((a) => [a.id, { ...a, comments: [] as string[] }]));
  for (const c of comments) page.get(c.article_id)?.comments.push(c.body);
  return [...page.values()];
}

export async function authorPage(authorId: string) {
  const articles = await db
    .selectFrom("articles")
    .select(["id", "title"])
    .where("author_id", "=", authorId)
    .orderBy("published_at", "desc")
    .execute();
  return withComments(articles);
}

export async function testAuthorPageQueryCount(): Promise<void> {
  queries.length = 0;
  await authorPage("3");
  assert.ok(queries.length <= 2);
}
```

The test passed: 2 queries, the second `"article_id" = any($1)`; a per-article loop
sent 11. A separate run also loaded tags: batched 3 queries (tags in parallel with
comments, so two round trips in sequence), the loop 21, and Kysely's
`jsonArrayFrom` 1 (a correlated `json_agg` per collection), where a comment `id`
typed `string` arrived as the number `91`. That run, timed over 500 page loads
(Node 24, Unix socket, logging off): loop 2.3–2.6 ms, batched 0.32–0.39 ms, JSON
0.48–0.49 ms, about 0.1 ms per round trip. At 1 ms per round trip the loop would
add about 21 ms and batched about 2 ms: arithmetic, not a measurement.

### Find the bug

The home page shows the newest articles, each with its comments. To avoid one
query per article, it loads everything in one go. Using the `db` from above:

```typescript
export async function homePage(limit: number) {
  const rows = await db
    .selectFrom("articles as a")
    .leftJoin("comments as c", "c.article_id", "a.id")
    .select(["a.id", "a.title", "c.body"])
    .orderBy("a.published_at", "desc")
    .orderBy("c.id")
    .limit(limit)
    .execute();
  const page = new Map<string, { id: string; title: string; comments: string[] }>();
  for (const r of rows) {
    const article = page.get(r.id) ?? { id: r.id, title: r.title, comments: [] };
    if (r.body !== null) article.comments.push(r.body);
    page.set(r.id, article);
  }
  return [...page.values()];
}
```

<details><summary>Answer</summary>

`LIMIT` counts rows of the join, not articles, and each article contributes a row
per comment. `homePage(20)` returned 4 articles with 5 comments each; after an
article with no comments was published, 5 articles, the last with 4 of its 5
comments. Page size depends on comment counts, and the last article is silently
truncated.

Fix: limit the articles, then batch-load their comments with `withComments`.

```typescript
export async function homePage(limit: number) {
  const articles = await db
    .selectFrom("articles")
    .select(["id", "title"])
    .orderBy("published_at", "desc")
    .limit(limit)
    .execute();
  return withComments(articles);
}
```

Two queries; 20 complete articles before and after the new one.

</details>

## Tradeoffs & when it's wrong

**The case for a join.** One round trip, plain SQL, typed columns, one plan;
usually cheapest for a to-one relation (each article's author) or one small
collection. **Against:** parent columns repeat per child, two collections multiply
(150 rows for 90 rows of data here; 20 comments and 20 tags is 400 rows per
article), and a `LIMIT` limits rows, not parents.

**The case for batched queries.** Each row once, typed columns, simple indexed
queries, 1 + R queries regardless of N; the shape DataLoader produces, so GraphQL
and REST can share it. **Against:** a round trip per level of nesting, and
grouping code.

**The case for JSON aggregation.** One round trip, one row per parent at any
depth. **Against:** the database builds JSON and the application parses it;
`bigint`, `numeric` and timestamps arrive as JSON numbers and strings whatever the
static types claim (a `bigint` above 2^53 loses precision); ORM support is uneven
([ORM landscape](orm-landscape.md)).

**The case for leaving N+1 alone.** N is small and fixed (a detail page with three
sections), the rows come from a cache, or it is a background job. A query-count
test still catches the day N grows.

Recommendation, given those cases: a join for to-one relations; a batched query
per collection, which keeps types and survives pagination; JSON aggregation where
round trips dominate (deep nesting, a distant database) and JSON types will do.

### What would change the answer

- **Do GraphQL clients select nested collections on list fields** (articles →
  comments → author)? Then batch per level (DataLoader or the ORM's batched
  loader), one query per relation per request; joins across levels multiply rows.
- **Does one parent load two or more collections side by side?** Then not a
  join: a batched query per collection, or JSON aggregation.
- **Is the parent list paginated?** Then page the parents first, and load their
  children in a second query or over a subquery.
- **Are the children always read and written with the parent, and bounded?** Then
  JSONB in the parent row may beat every loading strategy ([JSONB vs normalized columns](../modeling-patterns/jsonb-vs-normalized-columns.md)).
- **Is the database a network hop away?** Each extra query costs a round trip, so
  N+1 shows at small N; on a local socket it barely shows: count, don't time.
- **Must children keep exact types** (`bigint` ids, `numeric` money)? Then batched
  queries over JSON aggregation, or cast to text inside the JSON.

## Failure modes & operational cost

- **N+1 returning after a change.** A new field touches a relation nobody
  preloaded; query-count tests and raise-on-lazy catch it, reviews rarely do.
- **Join explosion.** Joined eager loading of two collections, or of nested
  collections, grows memory and transfer with the product; with `LIMIT`, pages
  come up short and children truncated.
- **Long `IN` lists.** `IN (…)` with one bind parameter per id (what SQLAlchemy's
  `selectinload` and Kysely's `in` sent) grows with N; `= ANY($1)` is one array.

Running cost: eager loading spends memory on everything it loads, used or not
([Query result mapping and avoiding over-fetching](result-mapping-and-overfetching.md));
detection costs one test helper per runtime.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster), SQLAlchemy 2.1.10 with psycopg 3.3.10 (`mypy --strict`), Kysely 0.29.10 with node-postgres 8.23.1 (TypeScript 7.0.2 `--strict`, Node 24):

- Every SQL block in order with its output; the `pg_stat_statements` counts after one lazy page view.
- SQLAlchemy statement and row counts per option, with and without tags; `.unique()` being required; `raiseload("*")` raising.
- The Kysely query-count test; query counts (loop, batched, `jsonArrayFrom`, with and without tags), the SQL sent, `in` expanding per id, the JSON `bigint` id; the timings, setup as stated.
- The Find the bug (4 articles, then 5 with the last truncated) and its fix (20 complete articles, 2 queries).

Not checked:

- Postgres's limit on bind parameters per statement (65,535 in the wire protocol, as I understand it) and driver behaviour near it.
- DataLoader's batching (per-object loads collected into one batched query, as claimed above) was not run; see Phase 5. The Hibernate terminology and fetch-mode history is from memory.

Candidate for `practiced`: query-count tests on every list endpoint of a small content API; add a nested field.

## Sources

- [SQLAlchemy 2.1 — Relationship loading techniques](https://docs.sqlalchemy.org/en/21/orm/queryguide/relationships.html)
- [SQLAlchemy 2.1 — Core events (`before_cursor_execute`)](https://docs.sqlalchemy.org/en/21/core/events.html)
- [Kysely — Relations (`jsonArrayFrom`)](https://kysely.dev/docs/recipes/relations)
- [Kysely — Logging](https://kysely.dev/docs/recipes/logging)
- [PostgreSQL 18 — `pg_stat_statements`](https://www.postgresql.org/docs/18/pgstatstatements.html)
- [PostgreSQL 18 — Row and array comparisons (`ANY`)](https://www.postgresql.org/docs/18/functions-comparisons.html)
- [PostgreSQL 18 — Aggregate functions (`json_agg`, `array_agg`)](https://www.postgresql.org/docs/18/functions-aggregate.html)
- [graphql/dataloader](https://github.com/graphql/dataloader)
