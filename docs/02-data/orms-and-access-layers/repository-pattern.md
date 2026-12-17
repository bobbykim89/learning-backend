---
title: "The repository pattern: value, cost, and when it becomes an anti-pattern"
phase: 02-data
section: orms-and-access-layers
status: learning
updated: 2026-12-17
---

## What it is

Fowler's definition: a repository "mediates between the domain and data mapping
layers using a collection-like interface for accessing domain objects." Services
ask it for domain objects in domain terms (`published_by(author)`, `get(id)`,
`add(article)`) and never see SQL, a session or a query builder. Three shapes go by
the name, and they differ in cost:

- **A domain repository.** One per aggregate (an article with its tags), with one
  method per question the use cases actually ask. It returns domain objects or read
  models, not ORM entities.
- **A generic repository.** `Repository[T]` with `get`, `find(filters)`, `add` and
  `remove` for every entity: the ORM's session API under another name.
- **A per-table gateway.** One class per table with row-level CRUD (Fowler's Table
  Data Gateway), which services then combine.

What a repository can buy:

- **A seam for tests.** The service depends on an interface, so a business rule can
  be tested with an in-memory stand-in and no database. How to write that stand-in
  is [Phase 9 — Test doubles](../../09-testing-and-quality/test-doubles.md).
- **A query vocabulary.** Each query has a name and one home, so it is reviewed,
  indexed and tuned in one place.
- **One home for persistence rules.** A filter every query must apply (a tenant
  id, [soft-deleted rows](../modeling-patterns/soft-deletes.md)) is written once.
- **Hiding the ORM.** Services import no SQLAlchemy or Kysely, so the data-access
  technology can change behind the interface.

Where the repository sits, and which way its dependencies point, is
[Phase 1 — Layered architecture](../../01-architecture/layered-architecture.md) and
[Phase 1 — Ports and adapters](../../01-architecture/ports-and-adapters.md). This
topic is whether it earns its cost over calling the ORM directly.

## Why it exists (what came before)

Before ORMs, SQL sat inside business logic or in one gateway class per table.
Fowler's *Patterns of Enterprise Application Architecture* (2002) put Repository on
top of a Data Mapper, so domain code could treat stored objects as an in-memory
collection; Evans's *Domain-Driven Design* (2003) gave each aggregate one. Once the
ORM session itself offered get, add and query with a unit of work behind it
([What an ORM does](what-an-orm-does.md)), a repository on top began to look like
duplication, and the case for it narrowed to the four arguments above.

## Smallest example

PostgreSQL 18.7, one fresh database. Article 3 is soft-deleted:

```sql
CREATE TABLE articles (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  author_id    bigint NOT NULL,
  title        text NOT NULL,
  status       text NOT NULL DEFAULT 'draft',
  published_at timestamptz,
  deleted_at   timestamptz
);
CREATE TABLE article_tags (
  article_id bigint NOT NULL REFERENCES articles,
  tag        text NOT NULL,
  PRIMARY KEY (article_id, tag)
);
INSERT INTO articles (author_id, title, status, published_at, deleted_at) VALUES
  (1, 'Indexes 101', 'published', '2026-03-01', NULL),
  (1, 'Why 3NF', 'published', '2026-03-02', NULL),
  (1, 'Old upsert notes', 'published', '2026-01-10', '2026-04-01'),
  (2, 'Draft on MVCC', 'draft', NULL, NULL);
INSERT INTO article_tags VALUES (1, 'postgres'), (1, 'indexes'), (2, 'modeling'), (3, 'postgres');
```

A domain repository in Python over the SQLAlchemy 2.1 ORM. The service sees the
`Articles` protocol and the `Article` dataclass; the session comes from the caller:

```python
from dataclasses import dataclass
from datetime import datetime
from typing import Protocol

from sqlalchemy import ForeignKey, Select, create_engine, select
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column, relationship, selectinload


class Base(DeclarativeBase):
    pass


class ArticleRow(Base):
    __tablename__ = "articles"
    id: Mapped[int] = mapped_column(primary_key=True)
    author_id: Mapped[int]
    title: Mapped[str]
    status: Mapped[str]
    published_at: Mapped[datetime | None]
    deleted_at: Mapped[datetime | None]
    tags: Mapped[list["TagRow"]] = relationship(order_by="TagRow.tag")


class TagRow(Base):
    __tablename__ = "article_tags"
    article_id: Mapped[int] = mapped_column(ForeignKey("articles.id"), primary_key=True)
    tag: Mapped[str] = mapped_column(primary_key=True)


@dataclass(frozen=True)
class Article:
    id: int
    title: str
    published_at: datetime | None
    tags: list[str]


class Articles(Protocol):
    def published_by(self, author_id: int) -> list[Article]: ...


class SqlArticles:
    def __init__(self, session: Session) -> None:
        self._session = session

    def _live(self) -> Select[ArticleRow]:
        return select(ArticleRow).where(ArticleRow.deleted_at.is_(None)).options(selectinload(ArticleRow.tags))

    def published_by(self, author_id: int) -> list[Article]:
        stmt = self._live().where(ArticleRow.author_id == author_id, ArticleRow.status == "published")
        return [to_article(r) for r in self._session.scalars(stmt.order_by(ArticleRow.published_at.desc()))]


def to_article(row: ArticleRow) -> Article:
    return Article(row.id, row.title, row.published_at, [t.tag for t in row.tags])


def author_page(articles: Articles, author_id: int) -> list[str]:
    return [f"{a.title} ({', '.join(a.tags)})" for a in articles.published_by(author_id)]


engine = create_engine("postgresql+psycopg://app@/content")
with Session(engine) as session:
    print(author_page(SqlArticles(session), 1))
```

The same in TypeScript over Kysely. The constructor takes a `Kysely<DB>`, and a
`Transaction<DB>` is one, so the caller decides the transaction:

```typescript
import { Kysely, PostgresDialect, type Generated } from "kysely";
import pg from "pg";

interface DB {
  articles: {
    id: Generated<string>; author_id: string; title: string; status: string;
    published_at: Date | null; deleted_at: Date | null;
  };
  article_tags: { article_id: string; tag: string };
}

export interface Article { id: string; title: string; publishedAt: Date | null; tags: string[] }

export interface Articles {
  publishedBy(authorId: string): Promise<Article[]>;
}

export class KyselyArticles implements Articles {
  constructor(private readonly db: Kysely<DB>) {}

  private live() {
    return this.db.selectFrom("articles").where("deleted_at", "is", null);
  }

  async publishedBy(authorId: string): Promise<Article[]> {
    const rows = await this.live()
      .select(["id", "title", "published_at"])
      .where("author_id", "=", authorId)
      .where("status", "=", "published")
      .orderBy("published_at", "desc")
      .execute();
    const tags = await this.db
      .selectFrom("article_tags")
      .select(["article_id", "tag"])
      .where((eb) => eb("article_id", "=", eb.fn.any(eb.val(rows.map((r) => r.id)))))
      .orderBy("tag")
      .execute();
    return rows.map((r) => ({
      id: r.id,
      title: r.title,
      publishedAt: r.published_at,
      tags: tags.filter((t) => t.article_id === r.id).map((t) => t.tag),
    }));
  }
}

export async function authorPage(articles: Articles, authorId: string): Promise<string[]> {
  return (await articles.publishedBy(authorId)).map((a) => `${a.title} (${a.tags.join(", ")})`);
}

const db = new Kysely<DB>({ dialect: new PostgresDialect({ pool: new pg.Pool({ database: "content" }) }) });
console.log(await db.transaction().execute((trx) => authorPage(new KyselyArticles(trx), "1")));
await db.destroy();
```

Both printed `Why 3NF (modeling)` and `Indexes 101 (indexes, postgres)`, without
the deleted article, and each sent two queries: the articles, then their tags with
`article_id IN (…)` (SQLAlchemy) or `= any($1)` (Kysely). `author_page` and
`authorPage` accept anything with the one method, which is the test seam.

The interface hides less than it seems to. A variant whose method returned the
`ArticleRow` entities instead of `Article` let a caller upper-case titles "for
display"; at `session.commit()` SQLAlchemy sent two `UPDATE articles SET title=…`
statements, one per returned row, though nothing called the repository to save. The Kysely version returns plain objects, and changing them writes nothing. One
interface, two persistence semantics: a repository hides the ORM only if it
returns objects the ORM does not track.

### Find the bug

`SqlArticles` grows two methods, next to `_live` and `published_by`: tag pages
list published articles with a tag, and the editor opens any article, draft or
published, by id.

```python
class ArticleNotFound(Exception):
    pass


class SqlArticles:
    # __init__, _live and published_by as above

    def tagged(self, tag: str) -> list[Article]:
        stmt = self._live().join(ArticleRow.tags).where(TagRow.tag == tag, ArticleRow.status == "published")
        return [to_article(r) for r in self._session.scalars(stmt.order_by(ArticleRow.published_at.desc()))]

    def get(self, article_id: int) -> Article:
        row = self._session.get(ArticleRow, article_id)
        if row is None:
            raise ArticleNotFound(article_id)
        return to_article(row)
```

<details><summary>Answer</summary>

`get` returns soft-deleted articles. `Session.get` looks the row up by primary
key and never passes through `_live()`, so the one place that holds the
soft-delete rule is skipped by the one method that most often serves a URL. With
SQLAlchemy 2.1.10, `tagged("postgres")` returned only `Indexes 101`, and `get(3)`
returned `Old upsert notes`, deleted on 1 April.

Fix: route `get` through `_live()` like every other method.

```python
    def get(self, article_id: int) -> Article:
        row = self._session.scalars(self._live().where(ArticleRow.id == article_id)).one_or_none()
        if row is None:
            raise ArticleNotFound(article_id)
        return to_article(row)
```

`get(3)` then raised `ArticleNotFound`, while `get(1)` and the draft `get(4)` still
returned their articles.

Moving the rule into the session instead (a `do_orm_execute` hook adding
`with_loader_criteria(ArticleRow, ArticleRow.deleted_at.is_(None))`) made the
original `get(3)` raise too, but only while article 3 was not already in the
session. After a query with an opt-out flag had loaded it, `session.get(ArticleRow, 3)`
returned it from the identity map without sending SQL, so no filter ran.

</details>

## Tradeoffs & when it's wrong

**The case for a repository.** Business rules are unit-tested against an
in-memory stand-in, fast and without a database. A reviewer finds the soft-delete
filter, the tenant check and the loading strategy of every query in one class, and
can match an index to a method. A second store, a cache in front of a query, or a
new ORM touches one adapter. For a domain with real rules and several entry
points, this is where persistence policy belongs.

**The case against it.** Over an ORM session, a generic repository adds a layer
that forwards every call. It exposes less than the session does: no loader
options, no joins, no locking clauses. So callers either work around it or grow it
into the session again, and Phase 1 calls that layer a sinkhole. Per-table
repositories make every cross-table read a loop in the service: articles from
one repository, then an author and tags per article from two more, which is
[The N+1 problem](n-plus-one.md) built into the architecture. A repository that
commits inside `add`, or opens its own session, takes the transaction boundary
away from the use case ([Transaction scope](../transactions-and-concurrency/transaction-scope.md)).
The hiding is partial: returning entities leaks the unit of work, as shown above,
and a stand-in does not enforce constraints, collations or ordering, so tests
against Postgres are still needed. "We might change ORMs" pays only if it happens.

Recommendation, given those cases: write domain repositories per aggregate, with a
method per real query. Have them return domain objects or read models, never
tracked entities, and take the transaction from the caller. Do not wrap an ORM in a
generic repository. For read paths without rules (lists, reports), a query
function that returns a read model and is tested against a real database does the
job with one layer less.

### What would change the answer

- **Must business rules be tested without a database?** Then the service needs a
  seam, and a domain repository is the cheapest one. If tests run against a real
  Postgres quickly, the seam buys less and the layer can go.
- **Is there a rule every query must apply** (soft delete, tenant scoping)? Then
  keep queries behind one repository or one session-wide hook. A by-id
  `Session.get` skips a repository's query filter, and an identity-map hit skips
  a session hook.
- **Do reads span several tables** (feeds, pages with relations)? Then write
  methods per use case that load across tables, not per-table repositories that
  the service combines.
- **Is the data layer already an ORM session** (SQLAlchemy ORM, MikroORM)? Then a
  generic repository duplicates it; keep only methods that name a query or carry a
  rule.
- **Is a second store or an external API behind the same data likely** (a search
  index, a cache, a partner service)? Then the interface pays for itself; an ORM
  swap alone rarely does.

## Failure modes & operational cost

- **A rule bypassed by one method.** The Find the bug: `Session.get` skips the
  filter every other method applies.
- **Method explosion.** `find_by_author_and_status_and_tag`, one per screen; a
  specification object instead is the ORM's query API again.
- **N+1 by composition.** Per-table repositories called in a loop.
- **Commits inside the repository.** Two calls in one use case become two
  transactions; a failure between them leaves half the work.
- **Accidental writes through returned entities.** An edit for display is stored
  at the next commit.
- **Stand-in drift.** An in-memory stand-in has no unique constraint, so a test of
  a duplicate passes that Postgres would reject.

Running cost: an interface, an implementation, a mapping and a stand-in per
aggregate, and two files to change for each new query. Runtime overhead is the
mapping, small next to the queries.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster), SQLAlchemy 2.1.10 with psycopg 3.3.10 (`mypy --strict`), Kysely 0.29.10 with node-postgres 8.23.1 (TypeScript 7.0.2 `--strict`, Node 24):

- The SQL block, both repositories and the statements each sent; Kysely's `db.transaction().execute()` passing a transaction to the repository constructor.
- Returned entities written at commit without a save (two `UPDATE`s for author 1's two articles); the Find the bug, its fix (`get(1)`, `get(4)`, `get(3)` raising) and the `do_orm_execute` + `with_loader_criteria` hook, including the identity-map hit that skipped it.

Not checked:

- The history (Evans's per-aggregate rule, frameworks generating generic repositories) is from memory; only Fowler's catalogue entry was read.
- How Spring Data, Entity Framework or Django managers position their own repository-like APIs.

Candidate for `practiced`: build one use case with a rule (feature an article) both
ways, through a domain repository with an in-memory stand-in and calling the ORM
directly with tests against Postgres, and compare lines, test speed, and what each
test suite missed.

## Sources

- [Martin Fowler — Repository (PoEAA catalog)](https://martinfowler.com/eaaCatalog/repository.html)
- [Martin Fowler — Table Data Gateway](https://martinfowler.com/eaaCatalog/tableDataGateway.html)
- [Martin Fowler — Data Mapper](https://martinfowler.com/eaaCatalog/dataMapper.html)
- Eric Evans, *Domain-Driven Design* (Addison-Wesley, 2003), chapter 6, Repositories
- [SQLAlchemy 2.1 — Session basics (`Session.get`)](https://docs.sqlalchemy.org/en/21/orm/session_basics.html)
- [SQLAlchemy 2.1 — ORM querying guide: `with_loader_criteria`](https://docs.sqlalchemy.org/en/21/orm/queryguide/api.html)
- [SQLAlchemy 2.1 — ORM events (`do_orm_execute`)](https://docs.sqlalchemy.org/en/21/orm/session_events.html)
- [Kysely — Transactions](https://kysely.dev/docs/examples/transactions/simple-transaction)
