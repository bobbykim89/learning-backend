---
title: "SQLAlchemy 2.0 (Core vs ORM), Prisma vs Drizzle vs Kysely vs TypeORM — tradeoffs"
phase: 02-data
section: orms-and-access-layers
status: learning
updated: 2026-12-17
---

## What it is

How to choose an ORM or query builder. The tools sort into three kinds:

- **Stateful ORMs.** A session holds an identity map and a unit of work
  ([What an ORM does](what-an-orm-does.md)): SQLAlchemy's ORM, MikroORM.
- **Stateless ORM-style APIs.** A schema with relations and calls like
  `findMany({ include })` returning plain objects; nothing is tracked. Prisma,
  Drizzle's relational queries, TypeORM's repositories (entities and `save`, but
  no identity map).
- **Query builders.** SQL as typed method chains, rows out: SQLAlchemy Core,
  Kysely, Drizzle's SQL-like API.

**SQLAlchemy 2.0, Core vs ORM.** Core is the SQL expression language: `Table`
objects, `select()`, a connection, rows back. The ORM is built on Core, adds
mapped classes and a `Session`, and takes the same `select()`, returning objects.
One project can use both: the ORM where use cases edit objects, Core for reports.

**The properties that actually differ:**

1. **Where the schema is defined.** Python classes or `Table` objects
   (SQLAlchemy); a schema file that a `generate` step turns into a client
   (Prisma); TypeScript table objects (Drizzle); a TypeScript interface describing
   the database, hand-written or generated (Kysely); decorated classes (TypeORM)
   or `defineEntity` (MikroORM).
2. **Identity map and unit of work.** Only SQLAlchemy's ORM and MikroORM. Two
   loads of one row by id gave two objects in Prisma, Drizzle and TypeORM, one in
   MikroORM.
3. **How typed the queries are.** Kysely and Drizzle infer results from the
   select list; Prisma generates types from the schema, including `include`
   shapes. mypy saw SQLAlchemy ORM rows as typed through `Mapped[]`, Core over
   plain `Table` objects as `Row[Any, Any]`. TypeORM's raw `query()` returns `any`.
4. **How relations load.** A join, a batched query, or JSON aggregation, and
   whether you choose per query ([The N+1 problem](n-plus-one.md)).
5. **The raw-SQL escape hatch.** `text()`, `$queryRaw`, ``sql`…` `` (Drizzle,
   Kysely), `query()`. What differs is whether results are typed, and whether the
   type is checked or asserted; safe parameters are
   [Dropping to raw SQL safely](raw-sql-safely.md).
6. **Migration tooling.** Alembic, `prisma migrate`, `drizzle-kit`, Kysely's
   `Migrator`, TypeORM's migrations; choosing one is
   [Migration tooling](../schema-evolution/migration-tooling.md).
7. **Runtime constraints.** A code-generation step, native or WebAssembly parts,
   install and bundle size, supported drivers and runtimes.

Whether to wrap any of them in a repository is [The repository pattern](repository-pattern.md).

## Why it exists (what came before)

Full ORMs (Hibernate, Rails' Active Record, SQLAlchemy's ORM) set the pattern in
the 2000s: object graphs and generated SQL, followed by complaints about hidden
queries. TypeScript's type system later made another point practical: a query
builder whose result type follows the columns selected, so SQL stays visible and
type-checks (Kysely, Drizzle). Prisma took a third route, its own schema language
and a generated client. Defaults and loading modes change between major versions,
so every claim here is tied to an installed version.

## Smallest example

PostgreSQL 18.7, one fresh database. Each tool answers the same request: author
1's articles, newest first, with their comments.

```sql
CREATE TABLE authors (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text NOT NULL);
CREATE TABLE articles (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  author_id    bigint NOT NULL REFERENCES authors,
  title        text NOT NULL,
  published_at timestamptz NOT NULL
);
CREATE TABLE comments (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  article_id bigint NOT NULL REFERENCES articles,
  body       text NOT NULL
);
CREATE INDEX ON comments (article_id);
INSERT INTO authors (name) VALUES ('Ana'), ('Ben');
INSERT INTO articles (author_id, title, published_at) VALUES
  (1, 'Indexes 101', '2026-03-01'), (1, 'Why 3NF', '2026-03-02'), (2, 'Upserts', '2026-03-03');
INSERT INTO comments (article_id, body) VALUES (1, 'Nice'), (1, 'Typo'), (2, 'Thanks'), (3, 'When?');
```

Python, SQLAlchemy Core: tables, one join, rows of `(title, body)`:

```python
from sqlalchemy import BigInteger, Column, DateTime, ForeignKey, MetaData, Table, Text, create_engine, select

metadata = MetaData()
articles = Table(
    "articles", metadata,
    Column("id", BigInteger, primary_key=True),
    Column("author_id", BigInteger, nullable=False),
    Column("title", Text, nullable=False),
    Column("published_at", DateTime(timezone=True), nullable=False),
)
comments = Table(
    "comments", metadata,
    Column("id", BigInteger, primary_key=True),
    Column("article_id", ForeignKey("articles.id"), nullable=False),
    Column("body", Text, nullable=False),
)

engine = create_engine("postgresql+psycopg://app@/content")
with engine.connect() as conn:
    stmt = (
        select(articles.c.title, comments.c.body)
        .join_from(articles, comments, isouter=True)
        .where(articles.c.author_id == 1)
        .order_by(articles.c.published_at.desc(), comments.c.id)
    )
    for title, body in conn.execute(stmt):
        print(title, body)
```

The same request through the ORM, as objects with a batched relation load:

```python
from datetime import datetime

from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column, relationship, selectinload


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


with Session(engine) as session:
    query = (
        select(Article)
        .where(Article.author_id == 1)
        .order_by(Article.published_at.desc())
        .options(selectinload(Article.comments))
    )
    for article in session.scalars(query):
        print(article.title, [c.body for c in article.comments])
```

TypeScript, Prisma. The schema file is the source of truth; `prisma generate`
writes the client:

```prisma
model Article {
  id          BigInt    @id @default(autoincrement())
  authorId    BigInt    @map("author_id")
  title       String
  publishedAt DateTime  @map("published_at") @db.Timestamptz
  comments    Comment[]
  @@map("articles")
}

model Comment {
  id        BigInt  @id @default(autoincrement())
  articleId BigInt  @map("article_id")
  body      String
  article   Article @relation(fields: [articleId], references: [id])
  @@map("comments")
}
```

```typescript
import { PrismaPg } from "@prisma/adapter-pg";
import { PrismaClient } from "./generated/prisma/client.js";

const prisma = new PrismaClient({ adapter: new PrismaPg({ database: "content" }) });
const page = await prisma.article.findMany({
  where: { authorId: 1n },
  orderBy: { publishedAt: "desc" },
  include: { comments: { orderBy: { id: "asc" } } },
});
```

Drizzle. Tables and relations are TypeScript values:

```typescript
import { relations } from "drizzle-orm";
import { drizzle } from "drizzle-orm/node-postgres";
import { bigint, pgTable, text, timestamp } from "drizzle-orm/pg-core";

const articles = pgTable("articles", {
  id: bigint("id", { mode: "number" }).primaryKey().generatedAlwaysAsIdentity(),
  authorId: bigint("author_id", { mode: "number" }).notNull(),
  title: text("title").notNull(),
  publishedAt: timestamp("published_at", { withTimezone: true }).notNull(),
});
const comments = pgTable("comments", {
  id: bigint("id", { mode: "number" }).primaryKey().generatedAlwaysAsIdentity(),
  articleId: bigint("article_id", { mode: "number" }).notNull().references(() => articles.id),
  body: text("body").notNull(),
});
const articlesRelations = relations(articles, ({ many }) => ({ comments: many(comments) }));
const commentsRelations = relations(comments, ({ one }) => ({
  article: one(articles, { fields: [comments.articleId], references: [articles.id] }),
}));

const db = drizzle({
  connection: { database: "content" },
  schema: { articles, comments, articlesRelations, commentsRelations },
});
const page = await db.query.articles.findMany({
  where: (a, { eq }) => eq(a.authorId, 1),
  orderBy: (a, { desc }) => [desc(a.publishedAt)],
  with: { comments: { orderBy: (c, { asc }) => [asc(c.id)] } },
});
```

TypeORM's version used decorated entity classes (`@Entity`, `@OneToMany`, and a
`@JoinColumn({ name: "article_id" })` to match the column) and
`getRepository(Article).find({ where, order, relations: { comments: true } })`.
Kysely's version, batched and as JSON, is in [The N+1 problem](n-plus-one.md).
What each sent, from its query log and Postgres's statement log, and whether two
loads of article 1 by id returned the same object:

| Tool (version) | Call | Statements | Shape | Same object |
|---|---|---|---|---|
| SQLAlchemy Core 2.1.10 | `select().join_from()` | 1 | `LEFT OUTER JOIN`; 3 rows | rows, not objects |
| SQLAlchemy ORM 2.1.10 | `selectinload` | 2 | parents, then `IN (…)` | yes |
| Prisma 7.10.1 | `include` | 2 | parents, then `IN ($1,$2)` | no |
| Prisma 7.10.1, `relationJoins` preview | `relationLoadStrategy: "join"` | 1 | `LEFT JOIN LATERAL` with `JSONB_AGG`, ids cast to text | no |
| Drizzle 0.45.4 | `db.query…with` | 1 | `left join lateral` with `json_agg` | no |
| Kysely 0.29.10 | `jsonArrayFrom` / `= any` | 1 / 1 + R | as written | plain rows |
| TypeORM 1.1.4 | `relations` | 1 | `LEFT JOIN` | no |
| TypeORM 1.1.4 | `relations`, `relationLoadStrategy: "query"` | 3 | parents, then `IN ($1, $2)` | no |

All returned "Why 3NF: Thanks" and "Indexes 101: Nice, Typo". Without the preview
flag, `relationLoadStrategy` did not type-check. TypeORM's `find` with `take: 2`
and a joined relation sent a `DISTINCT` id query, then the join, and returned two
whole articles. Drizzle's `many()` without the reverse `one()` type-checked, then
threw at runtime ("not enough information to infer relation"). Prisma's
`$queryRaw` returned `count(*)` as a `bigint`, typed by whatever the caller writes
in `$queryRaw<T>`. The other escape hatches, asked for the same `count(*)`:
SQLAlchemy's `text()` result was `Any` to mypy, and Kysely's
``sql<{ n: number }>`…` `` and Drizzle's ``sql<number>`count(*)` `` both
type-checked as `number` and returned the string `"2"`. Prisma 7.10.1 installed no
native engine binary: its query compiler is WebAssembly, and queries ran through
`@prisma/adapter-pg`.

## Tradeoffs & when it's wrong

**The case for a stateful ORM** (SQLAlchemy ORM, MikroORM). Logic that edits
several related objects in one transaction is plain code; the unit of work writes
minimal, ordered SQL, and the identity map keeps one copy of each row. SQLAlchemy
ships Core in the same library, so the escape route is short. **Against:** hidden
queries, flush timing, stale objects, and the most to learn.

**The case for a schema-first generated client** (Prisma). One schema file drives
types and client; the API is small and hard to misuse, result types follow
`include` and `select`, and a team that avoids SQL is productive at once.
**Against:** a generate step to keep in sync, a query language narrower than SQL
(reports go to `$queryRaw`, typed by assertion), loading behaviour tied to version
and preview flags, and the largest install here.

**The case for a typed query builder** (Kysely, Drizzle, SQLAlchemy Core). SQL is
visible and nearly all of it reachable, results are typed from the select list,
and there is no session state. Drizzle adds a TypeScript schema and a relational
API that loads nesting in one statement. **Against:** the team must know SQL, no
unit of work, and relations are code you write (Kysely) or a shape you accept
(Drizzle).

**TypeORM** sits between: entities and repositories without an identity map, a
single join for relations by default here, `any` from raw `query()`, and
decorators that need compiler flags.

Recommendation, given those cases: in Python, SQLAlchemy, the ORM where use cases
edit objects and Core for read-heavy paths. In TypeScript, for a read-heavy API
such as a GraphQL content service, a typed builder (Kysely, or Drizzle for a
TypeScript schema and its migration kit) with batched loading; Prisma when a
schema-first workflow matters more than reach into SQL; MikroORM when the domain
needs a real unit of work.

### What would change the answer

- **Do use cases edit graphs of related objects in one transaction?** Then a
  stateful ORM (SQLAlchemy ORM, MikroORM) earns its complexity; if writes are
  mostly single statements, a builder is simpler.
- **Does the team read and write SQL comfortably, and want it visible in review?**
  Then a typed builder (Kysely, Drizzle, Core). If not, Prisma's API, with raw SQL
  for what it cannot express.
- **How much of the workload is reporting SQL** (CTEs, windows, `LATERAL`)? The
  more there is, the more a builder that covers SQL closely pays off over an API
  that sends you to untyped raw queries.
- **Where should the schema's source of truth live?** In the database and its
  migrations points to Kysely with generated types; in a schema file, to Prisma;
  in application code, to Drizzle or SQLAlchemy with their migration tools.
- **Is the runtime constrained** (serverless cold starts, edge, bundle size, a
  build without a code-generation step)? Then thin builders over a driver; check
  the current Prisma runtime requirements for the target.
- **Python or TypeScript?** In Python, SQLAlchemy covers both ends, and the first
  bullet picks Core or ORM; in TypeScript the runtime narrows nothing, and the
  bullets above decide between the tools.

## Failure modes & operational cost

- **Generated types out of date.** The schema or database changed and the Prisma
  client or Kysely types were not regenerated; the types lie until they are.
- **Typed by assertion.** Raw queries (`$queryRaw<T>`, ``sql<T>`…` ``) and JSON
  carry whatever type the caller wrote; a `bigint` arriving as a number does not
  raise.
- **Loading behaviour changing on upgrade.** Strategies and defaults are
  version-specific (Prisma's preview joins, Drizzle's relational API before
  1.0); query counts can change with no code change. Query-count tests catch it.
- **Outgrowing the query API.** Every query it cannot express becomes untyped raw
  SQL; half raw queries means paying for the ORM without its benefits.
- **Migration coupling.** Switching ORMs often means switching migration tools.

Running cost: install size and build steps. Here `node_modules` held 41 MB for
`prisma` plus 167 MB under `@prisma`, 30 MB for TypeORM, 17 MB for Drizzle, 11 MB
for MikroORM and 3.5 MB for Kysely, mostly tooling; deployed size depends on
bundling.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster), with SQLAlchemy 2.1.10 and psycopg 3.3.10 (`mypy --strict`); Prisma 7.10.1 with `@prisma/adapter-pg` 7.10.1, Drizzle 0.45.4, Kysely 0.29.10, TypeORM 1.1.4, MikroORM 7.2.15, node-postgres 8.23.1 (TypeScript 7.0.2 `--strict`, Node 24):

- The SQL block; every snippet above, run against it, and the statements and identity-map results in the table; `prisma generate` with and without the `relationJoins` preview; mypy's revealed row types for Core and ORM.
- TypeORM `find` with `take`; `save()` sending a `SELECT`, then an `UPDATE` of the changed column in its own transaction; `query()` typed `any`; Drizzle's runtime error without `one()`; Prisma `$queryRaw` returning `bigint`; SQLAlchemy `text()`, Kysely `sql<T>` and Drizzle `sql<T>` (in `select()` and `execute()`) on `count(*)`; Drizzle's SQL-like `select().from().leftJoin()`; no native engine binary in Prisma 7.10.1; install sizes.

Not checked:

- Migration tools (Alembic, `prisma migrate`, `drizzle-kit`, Kysely `Migrator`, TypeORM migrations): none were run.
- Kysely type generation from a database (such as `kysely-codegen`), Prisma TypedSQL, Drizzle's relational query API in its 1.0 releases, TypeORM's lazy relations, SQLAlchemy's asyncio extension.
- Serverless and edge support for each tool, and Prisma's runtime requirements outside Node.
- Prisma 8 (a release candidate on npm's `latest` tag at review time) was not checked.
- The history (dates of Kysely, Drizzle and Prisma's approaches) is from memory.

Candidate for `practiced`: implement one GraphQL list field with nested comments
in two TypeScript tools, and record query counts, lines of code, and what a schema
change cost in each.

## Sources

- [SQLAlchemy 2.1 — Unified tutorial (Core and ORM)](https://docs.sqlalchemy.org/en/21/tutorial/index.html)
- [SQLAlchemy 2.1 — Relationship loading techniques](https://docs.sqlalchemy.org/en/21/orm/queryguide/relationships.html)
- [Prisma — Relation queries (`include`, `relationLoadStrategy`)](https://www.prisma.io/docs/orm/prisma-client/queries/relation-queries)
- [Prisma — Raw queries](https://www.prisma.io/docs/orm/prisma-client/using-raw-sql/raw-queries)
- [Drizzle — Relational queries](https://orm.drizzle.team/docs/rqb)
- [Kysely — Documentation](https://kysely.dev/docs/intro)
- [TypeORM — Find options](https://typeorm.io/docs/working-with-entity-manager/find-options/)
- [MikroORM — Unit of Work](https://mikro-orm.io/docs/unit-of-work)
- [Martin Fowler — Data Mapper](https://martinfowler.com/eaaCatalog/dataMapper.html)
