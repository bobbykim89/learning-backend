---
title: Keys and constraints
phase: 02-data
section: relational-fundamentals
status: learning
updated: 2026-12-17
---

## What it is

A constraint is a rule the database checks on every write, from every client,
inside the writing transaction. A write that breaks it fails with an error and
changes nothing. Application code that forgets the rule, a migration script, a
second service and someone typing in `psql` all meet the same check.

The kinds, in PostgreSQL:

- **`NOT NULL`**: the column must have a value.
- **`CHECK (expr)`**: a boolean expression over the row's own columns. It passes
  when the expression is true *or null*, so `CHECK (price > 0)` accepts a null
  price unless the column is also `NOT NULL`. It cannot look at other rows or
  other tables.
- **`UNIQUE`**: no two rows share the value, or combination of values. Nulls count
  as distinct by default, so a nullable unique column accepts any number of
  nulls; `UNIQUE NULLS NOT DISTINCT` treats them as equal.
- **`PRIMARY KEY`**: unique and not null, one per table. Which ID scheme fills it
  is [Phase 0 — Identifiers](../../00-mental-models/identifier-strategies.md).
- **`FOREIGN KEY` (`REFERENCES`)**: the value must exist as a key in the
  referenced table.
- **`EXCLUDE`**: a generalised uniqueness, such as "no two bookings for one room
  overlap in time".

Two kinds of **unique index** work as constraints too, though PostgreSQL treats
them as indexes. A unique **expression index** on `lower(email)` makes
uniqueness case-insensitive. A **partial index** with a `WHERE` clause enforces
uniqueness among some rows only: one live slug among rows not soft-deleted, one
open invoice per customer. Because they are indexes, they cannot be deferred, and
PostgreSQL 18 refused a foreign key that pointed at a column covered only by a
partial unique index. Their performance side (columns, order, coverage) is
[Composite and partial indexes](../performance/composite-and-partial-indexes.md).

**`ON DELETE` choices** say what a foreign key does when its referenced row goes:

- **`NO ACTION`** (the default): the delete fails if referencing rows remain. If
  the foreign key is deferrable and deferred, the check moves to commit, and a
  transaction may delete the parent before its children.
- **`RESTRICT`**: the delete fails if referencing rows exist, checked immediately
  and never deferred.
- **`CASCADE`**: referencing rows are deleted too.
- **`SET NULL`** / **`SET DEFAULT`**: the referencing column is cleared or reset.

**Deferrable constraints.** `UNIQUE`, `PRIMARY KEY`, `EXCLUDE` and foreign keys
can be declared `DEFERRABLE`; `NOT NULL` and `CHECK` cannot. PostgreSQL checks a
non-deferrable unique constraint "immediately whenever a row is inserted or
modified", not at the end of the statement as the SQL standard says. On
PostgreSQL 18.7, on a `collection_items` table (not shown below) with `UNIQUE
(collection_id, position)` and positions 1 to 3 inserted in order, `UPDATE
collection_items SET position = position + 1` failed with a duplicate key error,
though no duplicate remained once the statement ended. Whether it fails depends
on the order rows are visited: inserted 3, 2, 1, it passed. Declared `DEFERRABLE
INITIALLY IMMEDIATE`, the check moved to the end of the statement and the update
passed; the docs warn this "can be significantly slower". Inside a transaction,
`SET CONSTRAINTS … DEFERRED` moves the check to commit, so a swap done in two
statements passes.

Boundaries: rejecting bad input with a useful message at the edge, which
complements constraints, is [Phase 1 — Validation at the boundary](../../01-architecture/boundary-validation.md).
Enum type, check constraint or lookup table for a set of values is
[Data types that matter](data-types.md).

## Why it exists (what came before)

The relational model has integrity rules (no null primary keys, no dangling
references), but early SQL products enforced little of them, and programs grew up
checking rules themselves. Web frameworks kept the habit: model validations are
easy to write, and database constraints easy to forget.

Application checks of a cross-row rule fail under concurrency, and the frameworks
say so. Rails' guide warns that its uniqueness validation "does not create a
uniqueness constraint in the database, so a scenario can occur whereby two
different database connections create two records with the same value for a
column that you intended to be unique". Both check, both see no duplicate, both
insert. A unique constraint closes the race, because the database checks at the
moment of the write. Existence is the same: a check that the author exists can
be overtaken by a concurrent delete before the insert; a foreign key cannot.

## Smallest example

A content schema whose rules live in the database. Constraints are named, so
errors are readable and code can match on them:

```sql
CREATE TABLE authors (
  id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email text   NOT NULL,
  name  text   NOT NULL,
  CONSTRAINT authors_name_length CHECK (char_length(name) BETWEEN 1 AND 100)
);
CREATE UNIQUE INDEX authors_email_key ON authors (lower(email));
CREATE TABLE articles (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  author_id    bigint NOT NULL REFERENCES authors ON DELETE RESTRICT,
  slug         text   NOT NULL,
  status       text   NOT NULL DEFAULT 'draft',
  published_at timestamptz,
  CONSTRAINT articles_slug_key UNIQUE (slug),
  CONSTRAINT articles_slug_format CHECK (slug ~ '^[a-z0-9]+(-[a-z0-9]+)*$'),
  CONSTRAINT articles_status_valid CHECK (status IN ('draft', 'published')),
  CONSTRAINT articles_published_at_matches_status
    CHECK ((status = 'published') = (published_at IS NOT NULL))
);
CREATE TABLE tags (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text NOT NULL UNIQUE);
CREATE TABLE article_tags (
  article_id bigint NOT NULL REFERENCES articles ON DELETE CASCADE,
  tag_id     bigint NOT NULL REFERENCES tags ON DELETE RESTRICT,
  PRIMARY KEY (article_id, tag_id)
);
CREATE INDEX article_tags_tag_id_idx ON article_tags (tag_id);

INSERT INTO authors (email, name) VALUES ('ana@example.com', 'Ana');
INSERT INTO articles (author_id, slug) VALUES (1, 'why-3nf');
INSERT INTO tags (name) VALUES ('modeling');
INSERT INTO article_tags VALUES (1, 1);
```

A tagging means nothing without its article, so it cascades; deleting an author
with articles, or a tag in use, is a decision for a person, so both are
restricted. `char_length` counts characters: in the UTF-8 scratch database it gave
4 for `'José'`, where `octet_length` gave 5. PostgreSQL does not index the
referencing side of a foreign key itself, hence `article_tags_tag_id_idx`; the
primary key already starts with `article_id`.

Each of these writes fails, and each error names its rule (output abbreviated):

```sql
INSERT INTO authors (email, name) VALUES ('Ana@Example.com', 'Ana Again');
-- ERROR:  duplicate key value violates unique constraint "authors_email_key"
INSERT INTO articles (author_id, slug) VALUES (99, 'orphan');
-- ERROR:  insert or update on table "articles" violates foreign key constraint "articles_author_id_fkey"
UPDATE articles SET status = 'published' WHERE slug = 'why-3nf';
-- ERROR:  new row for relation "articles" violates check constraint "articles_published_at_matches_status"
DELETE FROM tags WHERE name = 'modeling';
-- ERROR:  update or delete on table "tags" violates RESTRICT setting of foreign key constraint "article_tags_tag_id_fkey" on table "article_tags"
DELETE FROM articles WHERE slug = 'why-3nf';
-- DELETE 1   (its article_tags row went with it)
```

The application lets the insert run and translates the one violation it has a
meaning for, matching on the constraint's name. Python, with psycopg 3:

```python
import psycopg
from psycopg import errors

class SlugTaken(Exception):
    pass

def create_article(conn: psycopg.Connection, author_id: int, slug: str) -> int:
    try:
        with conn.transaction():
            row = conn.execute(
                "INSERT INTO articles (author_id, slug) VALUES (%s, %s) RETURNING id",
                (author_id, slug),
            ).fetchone()
    except errors.UniqueViolation as e:
        if e.diag.constraint_name == "articles_slug_key":
            raise SlugTaken(slug) from e
        raise
    assert row is not None
    return int(row[0])
```

TypeScript, with node-postgres. `23505` is the SQLSTATE for a unique violation:

```typescript
import pg from "pg";

export class SlugTaken extends Error {}

export async function createArticle(pool: pg.Pool, authorId: number, slug: string): Promise<string> {
  try {
    const { rows } = await pool.query<{ id: string }>(
      "INSERT INTO articles (author_id, slug) VALUES ($1, $2) RETURNING id",
      [authorId, slug],
    );
    return rows[0].id;
  } catch (err) {
    if (err instanceof pg.DatabaseError && err.code === "23505" && err.constraint === "articles_slug_key") {
      throw new SlugTaken(slug, { cause: err });
    }
    throw err;
  }
}
```

Both raise `SlugTaken` for a duplicate slug and pass every other error through,
including the check violation for a malformed slug. One difference: node-postgres
returns a `bigint` as a string, to avoid losing precision above 2^53, while
psycopg returns an `int`. The service maps `SlugTaken` to a 409.

### Find the bug

Authors may now have several email addresses, and mark at most one as primary,
which is where notifications go. The email column moves out of `authors`. After
checking that the address belongs to the author, the application changes an
author's primary address with a two-statement transaction.

```sql
CREATE TABLE author_emails (
  id         bigint  GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  author_id  bigint  NOT NULL REFERENCES authors ON DELETE CASCADE,
  email      text    NOT NULL,
  is_primary boolean NOT NULL DEFAULT false,
  CONSTRAINT author_emails_one_primary UNIQUE (author_id, is_primary)
);
CREATE UNIQUE INDEX author_emails_email_key ON author_emails (lower(email));

INSERT INTO author_emails (author_id, email, is_primary)
SELECT id, email, true FROM authors;
ALTER TABLE authors DROP COLUMN email;

-- make address $2 the primary one for author $1
BEGIN;
UPDATE author_emails SET is_primary = false WHERE author_id = $1 AND is_primary;
UPDATE author_emails SET is_primary = true  WHERE author_id = $1 AND id = $2;
COMMIT;
```

<details><summary>Answer</summary>

`UNIQUE (author_id, is_primary)` allows one row per author with `is_primary =
true`, the goal, and also only one with `is_primary = false`, which nobody meant.
An author can have a primary address and one other, no more, and the switch
fails as soon as there is one other: its first `UPDATE` makes a second
non-primary row. On PostgreSQL 18.7 it failed with `duplicate key value violates
unique constraint "author_emails_one_primary"`, `Key (author_id, is_primary)=(1,
f)`, and so did adding a third address. A test that adds one secondary address
and never switches passes.

The rule is about a subset of rows (the primary ones), so the constraint has to
cover only that subset. Fix: replace the table constraint with a partial unique
index, and give the foreign key its own index, which the old constraint's index
used to provide.

```sql
CREATE TABLE author_emails (
  id         bigint  GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  author_id  bigint  NOT NULL REFERENCES authors ON DELETE CASCADE,
  email      text    NOT NULL,
  is_primary boolean NOT NULL DEFAULT false
);
CREATE UNIQUE INDEX author_emails_one_primary ON author_emails (author_id) WHERE is_primary;
CREATE INDEX author_emails_author_id_idx ON author_emails (author_id);
CREATE UNIQUE INDEX author_emails_email_key ON author_emails (lower(email));
```

With it, the same author held three addresses, a second primary was rejected,
and the switch succeeded. Keep its two statements in that order: a partial unique
index is checked row by row and cannot be deferred, and a single `UPDATE … SET
is_primary = (id = $2)` failed in one direction on PostgreSQL 18.7. "At least one
primary" is a rule about a row existing, which no unique index can express; it
needs the application or a trigger.

</details>

## Tradeoffs & when it's wrong

The decision is which invariants the database enforces and which the
application does.

**The case for the database.** It is the one place every writer passes through.
Its checks run at the moment of the write, inside the transaction, so uniqueness
and existence hold under concurrency, where an application check races. A
constraint is cheap, documents the rule in the schema, and spares every reader
defensive code.

**The case for the application.** Users need messages, and a database stops at
the first violation with an error meant for developers; an edge schema reports
every field at once. Some rules cannot be constraints at all: anything that reads
another table beyond existence (a plan's seat limit), calls another service, or
depends on the time. Rules that follow business policy change more cheaply in
code than in a migration that rechecks every row, and they test without a
database.

The two are not exclusive. The usual answer is both: the edge validates for
messages, the database enforces invariants, and the application translates the
database's errors by constraint name, as above.

Recommendation, given those cases: every invariant whose violation would corrupt
data goes in the database (keys, references, uniqueness including partial, row
checks). Rules that need other data or change often stay in the application, and
the edge validates for the user's sake. `ON DELETE` follows what the child means
without its parent.

### What would change the answer

- **Does anything besides this application write the table** (another service, a
  migration, a backfill, an admin in `psql`)? Then a rule held only in application
  code will be broken eventually; declare it in the database.
- **Is the rule about uniqueness or existence across rows?** Then it must be a
  unique constraint, unique index or foreign key: an application check before the
  write races with concurrent writers.
- **Does the rule need other tables' contents, or change with business policy?**
  Then keep it in the application (under a lock if it must not race), because a
  `CHECK` can see only its own row.
- **Is the child meaningless without its parent** (a tagging, a line item)? Then
  `ON DELETE CASCADE`. If it is a record that must survive or be dealt with
  deliberately (an invoice, a published article), `RESTRICT` or `NO ACTION`. If
  the link is optional (an article's editor who left), `SET NULL`.
- **Must the rule be broken briefly inside a transaction** (reordering, swapping,
  mutual references)? Then make that constraint `DEFERRABLE`, and accept that it
  can no longer be the arbiter of an `ON CONFLICT` upsert.

## Failure modes & operational cost

- **Unindexed foreign keys.** PostgreSQL 18.7 created no index on a referencing
  column. With 2,000,000 child rows and none on the column, deleting one parent
  row took 69 ms; with an index, 0.3 ms. Every delete of a parent pays that scan.
- **Nulls slipping through.** A `CHECK` passes on null, and a plain `UNIQUE`
  accepts many nulls; both were confirmed on PostgreSQL 18.7. Add `NOT NULL`, or
  use `NULLS NOT DISTINCT` where null means one specific value.
- **Cascades that reach too far.** One `DELETE` removes rows in every table that
  cascades from it, and chains of `CASCADE` turn a mistaken delete into a large
  loss. Prefer `RESTRICT` where a person should decide.
- **Errors at commit.** A deferred constraint fails at `COMMIT`, not at the
  statement that broke it, so code must handle constraint errors there too.
- **Adding a constraint later.** Checking existing rows reads the whole table, and
  violating rows must be fixed first; adding one without blocking writes is
  [Dangerous migrations](../schema-evolution/dangerous-migrations.md).

Running cost: each unique index adds work to every write, and each foreign key a
lookup per insert and a check per parent delete. Every change of a rule is a
migration.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings):

- The schema, every failing write and error shown, and the cascade.
- Null behaviour of `CHECK`, `UNIQUE` and `UNIQUE NULLS NOT DISTINCT`;
  `char_length` and `octet_length` of `'José'`.
- No index on a referencing column; the 69 ms and 0.3 ms deletes; a foreign key
  to a partially unique column refused; a unique index refused `DEFERRABLE`.
- Deferral: the shift, a two-statement swap, a failure at `COMMIT`, `ON
  CONFLICT` refusing a deferrable arbiter, parent-first deletes passing under a
  deferred `NO ACTION` key and failing at once under a deferred `RESTRICT` key.
- The Find the bug, its fix, and the single-statement switch failing.
- The PostgreSQL 18 docs and the Rails guide passages quoted.
- psycopg 3.3.10 (`mypy --strict`) and node-postgres 8.23.1 (TypeScript 7.0.2
  `--strict`, Node 24): both functions raised `SlugTaken` only for the duplicate.

Not checked:

- Which PostgreSQL version introduced `UNIQUE NULLS NOT DISTINCT`.
- The history of integrity enforcement in early SQL products is from memory.

Candidate for `practiced`: the section build's script of deliberately invalid
writes, where every write fails with an error that names its constraint.

## Sources

- [PostgreSQL 18 — Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html)
- [PostgreSQL 18 — CREATE TABLE (deferrable constraints, referential actions, compatibility)](https://www.postgresql.org/docs/18/sql-createtable.html)
- [PostgreSQL 18 — Partial indexes](https://www.postgresql.org/docs/18/indexes-partial.html)
- [PostgreSQL 18 — Error codes (SQLSTATE)](https://www.postgresql.org/docs/18/errcodes-appendix.html)
- [Ruby on Rails Guides — Active Record Validations: uniqueness](https://guides.rubyonrails.org/active_record_validations.html)
- [psycopg 3 — Errors and diagnostics](https://www.psycopg.org/psycopg3/docs/api/errors.html)
- [node-postgres — documentation](https://node-postgres.com/)
