---
title: "What an ORM actually does: identity map, unit of work, change tracking, lazy loading"
phase: 02-data
section: orms-and-access-layers
status: learning
updated: 2026-12-17
---

## What it is

Turning a row into an object is the easy part of an ORM; a function does it. What
makes a full ORM different from a query builder is the state it keeps between
queries, in a session object (SQLAlchemy's `Session`, MikroORM's
`EntityManager`). Four mechanisms live there. Fowler named three of them in
*Patterns of Enterprise Application Architecture* (2002), and the fourth is how one
of them is built.

- **Identity map.** "Ensures that each object gets loaded only once by keeping
  every loaded object in a map. Looks up objects using the map when referring to
  them." Within one session, one row is one object. Two queries that return the
  same row return the same object, so a change made through one reference is seen
  through the other. A lookup by primary key that is already in the map sends no
  SQL. The map belongs to the session, not the process: it is not a shared cache,
  and it does not refresh. A later query that returns the row does not overwrite
  attributes already loaded.
- **Unit of work.** "Maintains a list of objects affected by a business
  transaction and coordinates the writing out of changes and the resolution of
  concurrency problems." New, changed and deleted objects are collected, then
  written at *flush*, inside the session's transaction, as `INSERT`, `UPDATE`
  and `DELETE` statements in an order that satisfies foreign keys. Code changes
  objects; the session decides the SQL. Where that transaction begins and ends
  relative to the service layer is [Transaction scope](../transactions-and-concurrency/transaction-scope.md).
- **Change tracking.** How the unit of work knows what changed. SQLAlchemy
  records each attribute assignment; MikroORM keeps a snapshot of every loaded
  object and diffs it at flush. In both, the `UPDATE` named only the changed
  columns, but that is each tool's choice, not a rule. An ORM that tracks
  assignments does not write a change it did not see.
- **Lazy loading.** "An object that doesn't contain all of the data you need but
  knows how to get it." A relation that was not loaded with its parent is fetched
  the first time it is used. In Python an attribute access can run a query, so
  `article.author.name` just works. A JavaScript property access cannot wait for
  I/O, so TypeScript ORMs make the load an explicit `await`, or hand back a stub.

Lazy loading inside a loop is where the N+1 problem comes from: one query for the
list, one more per item. Detecting it and choosing a loading strategy is
[The N+1 problem](n-plus-one.md).

The identity map and unit of work are characteristic of Fowler's *Data Mapper*
style, where plain domain objects know nothing of the database and a separate
layer moves data between the two. In *Active Record*, each object wraps a row and
saves itself, though such ORMs also track changes and load relations lazily. Which
tools sit where is [ORM landscape](orm-landscape.md).

## Why it exists (what came before)

Before ORMs, data-access code was hand-written: run a query, copy columns into an
object, and later build an `UPDATE` from whichever fields the code remembered to
change. Two parts of the program that loaded the same row held two copies, and the
last one saved won. Object-relational mappers for Smalltalk and Java (TopLink,
then Hibernate) took over that bookkeeping. Fowler's catalogue (2002) named the
pieces, and SQLAlchemy's ORM, first released in 2006, built its session on the
same identity map and unit of work. The cost came with it: the database is reached
through object navigation, so how many queries a piece of code sends is no longer
visible in the code.

## Smallest example

PostgreSQL 18.7, one fresh database:

```sql
CREATE TABLE authors (
  id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text NOT NULL
);
CREATE TABLE articles (
  id        bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  author_id bigint NOT NULL REFERENCES authors,
  title     text   NOT NULL,
  status    text   NOT NULL DEFAULT 'draft'
);
INSERT INTO authors (name) VALUES ('Ana'), ('Ben');
INSERT INTO articles (author_id, title, status) VALUES
  (1, 'Indexes 101', 'published'), (1, 'Why 3NF', 'published'), (2, 'Upserts', 'draft');
```

Python, SQLAlchemy 2.1 ORM:

```python
from sqlalchemy import ForeignKey, create_engine, select
from sqlalchemy.orm import DeclarativeBase, Mapped, Session, mapped_column, relationship


class Base(DeclarativeBase):
    pass


class Author(Base):
    __tablename__ = "authors"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str]
    articles: Mapped[list["Article"]] = relationship(back_populates="author")


class Article(Base):
    __tablename__ = "articles"
    id: Mapped[int] = mapped_column(primary_key=True)
    author_id: Mapped[int] = mapped_column(ForeignKey("authors.id"))
    title: Mapped[str]
    status: Mapped[str] = mapped_column(server_default="draft")
    author: Mapped[Author] = relationship(back_populates="articles")


engine = create_engine("postgresql+psycopg://app@/content")

with Session(engine) as session:
    a = session.get(Article, 1)                     # SELECT articles … WHERE id = 1
    assert a is not None
    b = session.scalars(select(Article).where(Article.title == "Indexes 101")).one()
    assert a is b                                   # a SELECT was sent, but the same object came back
    assert session.get(Article, 1) is a             # no SQL: found in the identity map
    print(a.author.name)                            # lazy load: SELECT authors … WHERE id = 1
    a.title = "Indexes 102"                         # tracked; nothing sent
    session.add(Article(author=a.author, title="Draft on MVCC"))
    session.commit()                                # flush: UPDATE, INSERT … RETURNING; COMMIT
```

With statement echo on, the session sent `BEGIN`, three `SELECT`s, then at commit
`UPDATE articles SET title=… WHERE articles.id = …` (only the changed column) and
`INSERT INTO articles (author_id, title) … RETURNING articles.id, articles.status`,
then `COMMIT`. Two more behaviours, also observed:

- **No refresh.** After another connection changed article 2's title and
  committed, re-selecting article 2 in the same session returned the same object
  with the old title. `execution_options(populate_existing=True)` on the query
  overwrote it.
- **Autoflush.** After `a.status = "archived"`, a `SELECT … WHERE status =
  'archived'` sent the pending `UPDATE` first, so the query found the row.

TypeScript, MikroORM 7, the same four steps:

```typescript
import { MikroORM, defineEntity, p } from "@mikro-orm/postgresql";

const AuthorSchema = defineEntity({
  name: "Author",
  tableName: "authors",
  properties: { id: p.bigint("number").primary(), name: p.string() },
});
export class Author extends AuthorSchema.class {}
AuthorSchema.setClass(Author);

const ArticleSchema = defineEntity({
  name: "Article",
  tableName: "articles",
  properties: {
    id: p.bigint("number").primary(),
    author: () => p.manyToOne(Author),
    title: p.string(),
    status: p.string().default("draft"),
  },
});
export class Article extends ArticleSchema.class {}
ArticleSchema.setClass(Article);

const orm = await MikroORM.init({ entities: [Author, Article], dbName: "content" });
const em = orm.em.fork();                                  // one unit of work
const a = await em.findOneOrFail(Article, 1);
const b = await em.findOneOrFail(Article, { title: "Indexes 101" });
console.log(a === b);                                      // true
console.log(a.author.name);                                // undefined: a stub with only the id
await em.populate(a, ["author"]);                          // select … from authors where id in (1)
console.log(a.author.name);                                // "Ana"
a.title = "Indexes 102";
em.persist(em.create(Article, { author: a.author, title: "Draft on MVCC" }));
await em.flush();                                          // begin; insert …; update …; commit
await orm.close();
```

The flush sent `begin`, `insert into "articles" … returning "id"`, `update
"articles" set "title" = ? where "id" = ?` and `commit`. `a.author.name` is typed
`string` and was `undefined` at runtime. Declaring the relation with `.ref()`
makes it a `Ref<Author>`. Reading `.name` on it is then a compile error, and the
value comes from `await a.author.loadOrFail()`.

### Find the bug

Articles gain a JSONB column for loosely structured settings, and editors can tag
an article. Reading the row under a lock, and refreshing it, stops two editors
overwriting each other.

```sql
ALTER TABLE articles ADD COLUMN meta jsonb NOT NULL DEFAULT '{}';
```

```python
from typing import Any

from sqlalchemy.dialects.postgresql import JSONB

# added to Article:
#     meta: Mapped[dict[str, Any]] = mapped_column(JSONB, server_default="{}")


def add_tag(session: Session, article_id: int, tag: str) -> None:
    article = session.get_one(Article, article_id, with_for_update=True, populate_existing=True)
    tags = article.meta.setdefault("tags", [])
    if tag not in tags:
        tags.append(tag)
    session.commit()
```

<details><summary>Answer</summary>

`setdefault` and `append` change the dict that `article.meta` already holds; they
never assign to the attribute. SQLAlchemy's change tracking records assignments,
so at commit the article was not dirty and the flush sent nothing. With SQLAlchemy
2.1.10, `add_tag(session, 1, "postgres")` sent one `SELECT … FOR UPDATE` and
`COMMIT`, and `meta` in the database was still `{}`. Within the session, before
commit, `article.meta` showed the tag, so a test that checks the object instead of
the row passes.

Fix: assign a new value, so the change is seen.

```python
def add_tag(session: Session, article_id: int, tag: str) -> None:
    article = session.get_one(Article, article_id, with_for_update=True, populate_existing=True)
    tags = article.meta.get("tags", [])
    if tag not in tags:
        article.meta = {**article.meta, "tags": [*tags, tag]}
    session.commit()
```

It sent the `SELECT … FOR UPDATE` and an `UPDATE`, and the row held
`{"tags": ["postgres"]}`; a second call for the same tag sent no `UPDATE`.
`flag_modified(article, "meta")` after the mutation also worked. Wrapping the
column type in `MutableDict.as_mutable(JSONB)` is not enough here: it tracked a
top-level `setdefault`, but an `append` to the nested list sent no `UPDATE`.

The lock and the refresh do their job in both versions. Two fixed `add_tag` calls
on one article, each in a fresh session, the second starting 0.2 s after the first
and the first holding the row for 1 s: the second waited until the first
committed, read `{"tags": ["a"]}`, and the row ended as `["a", "b"]`. Without
`with_for_update`, both read `{}`, and the row ended as `["a"]`. Without
`populate_existing`, a session that had read the article before another editor
added `"a"` kept its old `meta` under the lock, and the row ended as `["b"]`.

</details>

## Tradeoffs & when it's wrong

**The case for the session.** Code edits objects and the ORM works out the SQL:
inserts ordered for foreign keys, updates of the changed columns (in both tools
run here), all in one transaction. A
rule that touches several related objects reads as plain code. The identity map
keeps one copy of each row per session, so two parts of a request cannot disagree
about it, and repeated lookups by key are free. For a rich domain model edited in
one transaction ([Phase 1 — Transaction script vs domain model](../../01-architecture/transaction-script-vs-domain-model.md)),
this is most of the code you would otherwise write by hand.

**The case against it.** The SQL is no longer in the code. An attribute access may
run a query, a `SELECT` may first send an `UPDATE` (autoflush), and a commit may
write nothing because a change was invisible. The identity map serves stale
attributes when another writer changed the row, and it never sees writes made
with raw SQL on the same connection. For read paths, which are most of a content
API, none of the write machinery helps. A query builder returning plain rows
does the same job with every query visible.

Recommendation, given those cases: use the session where a transaction edits a
graph of objects, and keep it short, one per request or use case. For read paths,
make loading explicit: set relations to raise on lazy access (SQLAlchemy
`lazy="raise"` or `raiseload("*")`) or make an unloaded relation a compile error
(MikroORM `.ref()`), and state in each query what it loads.

### What would change the answer

- **Do the use cases edit several related objects in one transaction?** If so,
  the unit of work and identity map earn their keep. If most writes are one
  `UPDATE` each, plain statements are simpler.
- **Does the code render lists of objects with their relations** (a feed, a
  GraphQL list field)? Then lazy loading should raise instead of query, so every
  load is chosen per query.
- **Do other processes write the same rows while a session is open?** Then the
  identity map shows stale data. Keep sessions short, or refresh explicitly before
  deciding anything on a value.
- **Is raw SQL mixed with ORM writes in one session?** Then the session cannot see
  those writes. Expire or refresh affected objects, or keep the raw SQL in its own
  transaction.
- **Does a session process a large batch?** In SQLAlchemy, unmodified objects
  drop out of the identity map when unreferenced, but pending and changed ones
  stay until flush. Flush and commit in chunks.

## Failure modes & operational cost

- **Lazy loading in a loop.** One query per item; see [The N+1 problem](n-plus-one.md).
- **Lazy loading after the session closed.** SQLAlchemy raised
  `DetachedInstanceError` when a relation was touched outside its session, for
  example in a serializer that ran after the request's session ended. In MikroORM
  an unloaded relation is a stub, and its fields read as `undefined`.
- **Stale identity map.** A long session decides on a value another writer has
  since changed. A version column or row lock is the real defence ([Optimistic vs pessimistic locking](../transactions-and-concurrency/optimistic-vs-pessimistic-locking.md)).
- **Autoflush in surprising places.** A constraint violation from a pending
  change surfaces on an unrelated `SELECT`, and the stack trace points at the
  query, not at the assignment.
- **Untracked changes.** The Find the bug: in an ORM that tracks assignments,
  such as SQLAlchemy, in-place mutation of a JSON, array or other mutable value is
  lost without an error. MikroORM's snapshot diff wrote a nested push.
- **Changes written by accident.** A modified object is written at the next flush
  even if the code only meant to change it for display.

Running cost: memory for the identity map and snapshots, proportional to what a
session holds. CPU at flush for change detection, and a flush before queries
under autoflush. The larger cost is review time: understanding what a function
sends means knowing the session's state and loader settings.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster), SQLAlchemy 2.1.10 with psycopg 3.3.10 (`mypy --strict`), MikroORM 7.2.15 (`@mikro-orm/postgresql`, TypeScript 7.0.2 `--strict`, Node 24):

- The SQL block, both examples and the statements each sent (SQLAlchemy echo, MikroORM `debug: ["query"]`), including the identity-map hits, the stale read and `populate_existing`, autoflush, and MikroORM's `undefined` stub versus the `.ref()` compile error.
- The Find the bug and its fix, `flag_modified`, `MutableDict` missing a nested `append`, and the two-session interleavings (read committed, a fresh session per call): with and without `with_for_update`, and a session already holding the article with and without `populate_existing`.
- `DetachedInstanceError` on a lazy load after the session closed; the identity map dropping 500 unreferenced unmodified objects.
- Reviewer's Run 1 (MikroORM 7.2.15): with a `p.json()` property, `(a.meta.tags ??= []).push("postgres")` then `flush()` sent `update "articles" set "meta" = ?`; a second fork's nested push was written too; the row ended `{"tags": ["postgres", "mvcc"]}`.

Not checked:

- Whether MikroORM's identity map holds strong references (so a long-lived `EntityManager` grows) and what its docs recommend for request scoping.
- SQLAlchemy's `expire_on_commit` and `autoflush` defaults in older versions; the flush ordering rules beyond the case shown.
- The history (TopLink, Hibernate, SQLAlchemy's first release in 2006) is from memory.
- Which other ORMs update only changed columns by default, and how Active Record ORMs track changes, are from memory.

Candidate for `practiced`: build one use case that edits an article, its tags and
an author with the session, then the same with plain statements, and count the
statements each sends and the lines each takes.

## Sources

- [Martin Fowler — Identity Map](https://martinfowler.com/eaaCatalog/identityMap.html)
- [Martin Fowler — Unit of Work](https://martinfowler.com/eaaCatalog/unitOfWork.html)
- [Martin Fowler — Lazy Load](https://martinfowler.com/eaaCatalog/lazyLoad.html)
- [Martin Fowler — Data Mapper](https://martinfowler.com/eaaCatalog/dataMapper.html)
- [Martin Fowler — Active Record](https://martinfowler.com/eaaCatalog/activeRecord.html)
- [SQLAlchemy 2.1 — Session basics](https://docs.sqlalchemy.org/en/21/orm/session_basics.html)
- [SQLAlchemy 2.1 — Mutation tracking](https://docs.sqlalchemy.org/en/21/orm/extensions/mutable.html)
- [SQLAlchemy 2.1 — Relationship loading techniques](https://docs.sqlalchemy.org/en/21/orm/queryguide/relationships.html)
- [MikroORM — Identity Map](https://mikro-orm.io/docs/identity-map)
- [MikroORM — Unit of Work](https://mikro-orm.io/docs/unit-of-work)
- [MikroORM — Entity references](https://mikro-orm.io/docs/entity-references)
