---
title: Relational modeling and normalization
phase: 02-data
section: relational-fundamentals
status: learning
updated: 2026-12-17
---

## What it is

Relational modeling is deciding which tables exist, which columns each one has,
and which columns form each key. Normalization is the discipline for doing it so
that **each fact is stored in exactly one place**.

The tool is the **functional dependency**. Column B depends on column A when each
value of A determines exactly one value of B: an author's email determines the
author's name, and an article's id determines its title. So the first modeling
job is to say what each column is a fact about. The normal forms then judge the
table by its dependencies:

- **First normal form (1NF).** Each column holds a single value. No `tags` column
  holding `'postgres,performance'`, and no `tag1`, `tag2`, `tag3` columns.
- **Second normal form (2NF).** No non-key column depends on only part of a
  composite key.
- **Third normal form (3NF).** No non-key column depends on another non-key column.

William Kent's 1983 summary covers 2NF and 3NF in one line: every non-key field
must provide "a fact about the key, the whole key, and nothing but the key".
Boyce–Codd normal form (BCNF) tightens 3NF for tables with overlapping candidate
keys. Fourth normal form deals with independent multi-valued facts kept in one
table: an all-key table of (employee, skill, language) is already in BCNF, yet
repeats every skill for every language. Fifth deals with a join dependency that
the candidate keys do not imply: a table equal to the join of three or more of
its projections but not of any two, which it splits into them.

A table that breaks these rules invites **update, insert and delete anomalies**:
a fact changed in some of its copies, a fact that cannot be recorded until an
unrelated one exists, and a fact destroyed along with another in the same row.

**Denormalization** is storing a fact more than once, or storing a value derived
from other facts, on purpose, so that a read gets cheaper. The price is paid on
the write side: every copy must be kept in step with its source, by some
mechanism, on every path that changes the source. Typical forms are a copied
column (the author's name on each article), a stored aggregate (a comment count),
and a precomputed table.

Neighbours own two forms of denormalization. Nesting a document inside a row is
[Documents in a relational database](../modeling-patterns/jsonb-vs-normalized-columns.md).
Precomputed read models (materialized views, rollup tables) as a performance
technique are [Phase 4 — Precomputation](../../04-caching-and-performance/precomputation.md).
How the database enforces the keys chosen here is
[Keys and constraints](keys-and-constraints.md).

## Why it exists (what came before)

Business data before relational databases lived in files of records laid out per
program, often one record per document: an invoice record carried the
customer's name and address and a repeating group of lines. Each program that
needed the customer's address kept its own copy, and the copies drifted.

Codd's 1970 paper introduced normalization as removing nested, repeating groups,
what is now 1NF. His 1971 follow-up defined 2NF and 3NF, and BCNF followed in
1974. The goal was a schema in which the anomalies above cannot happen, because
no fact has a second copy to fall out of step.

Denormalization came back for reads: reporting schemas (Kimball's star schemas)
repeat attributes so analysts join less, and document stores make embedding the
default. Neither repealed the anomalies; both accept them for cheaper reads.

## Smallest example

A flat table for a content service, one row per article and tag:

```sql
CREATE TABLE article_flat (
  article_id   bigint,
  title        text,
  author_email text,
  author_name  text,
  tag          text,
  PRIMARY KEY (article_id, tag)
);
INSERT INTO article_flat VALUES
  (1, 'Indexes 101', 'ana@example.com', 'Ana Souza', 'postgres'),
  (1, 'Indexes 101', 'ana@example.com', 'Ana Souza', 'performance'),
  (2, 'Why 3NF',     'ana@example.com', 'Ana Souza', 'modeling');
```

`title` and `author_email` depend on `article_id` alone, which is part of the key
(a 2NF violation). `author_name` depends on `author_email`, which is not a key (a
3NF violation). All three anomalies follow:

```sql
-- Update anomaly: Ana changes her name; the update reaches article 1 only.
UPDATE article_flat SET author_name = 'Ana Lima' WHERE article_id = 1;
SELECT DISTINCT author_email, author_name FROM article_flat;
--  ana@example.com | Ana Souza
--  ana@example.com | Ana Lima

-- Insert anomaly: an article cannot exist until it has a tag.
INSERT INTO article_flat VALUES (3, 'Draft', 'ana@example.com', 'Ana Lima', NULL);
-- ERROR:  null value in column "tag" of relation "article_flat" violates not-null constraint

-- Delete anomaly: removing article 2's only tag deletes article 2.
DELETE FROM article_flat WHERE article_id = 2 AND tag = 'modeling';
SELECT count(*) FROM article_flat WHERE article_id = 2;
--  0
```

The same data in 3NF. Each fact has one home, and the relationship between
articles and tags gets its own table:

```sql
CREATE TABLE authors (
  id    bigint PRIMARY KEY,
  email text   NOT NULL UNIQUE,
  name  text   NOT NULL
);
CREATE TABLE articles (
  id        bigint PRIMARY KEY,
  author_id bigint NOT NULL REFERENCES authors,
  title     text   NOT NULL
);
CREATE TABLE tags (
  id   bigint PRIMARY KEY,
  name text   NOT NULL UNIQUE
);
CREATE TABLE article_tags (
  article_id bigint REFERENCES articles,
  tag_id     bigint REFERENCES tags,
  PRIMARY KEY (article_id, tag_id)
);
CREATE INDEX article_tags_tag_id_idx ON article_tags (tag_id);
```

Ana's name is now one row, so renaming her is one `UPDATE`, and an article with
no tags is simply an article with no `article_tags` rows. The read that the flat
table gave for free now joins four tables; that is the price normalization
charges on reads, and writing those joins is [SQL beyond CRUD](sql-beyond-crud.md).

A deliberate denormalization: each article stores its comment count, so that a
list page does not count comments for every article it shows. A trigger keeps the
copy in step inside the same transaction as the write:

```sql
ALTER TABLE articles ADD COLUMN comment_count integer NOT NULL DEFAULT 0;

CREATE TABLE comments (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  article_id bigint NOT NULL REFERENCES articles,
  body       text   NOT NULL
);
CREATE INDEX comments_article_id_idx ON comments (article_id);

CREATE FUNCTION sync_comment_count() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  IF TG_OP IN ('UPDATE', 'DELETE') THEN
    UPDATE articles SET comment_count = comment_count - 1 WHERE id = OLD.article_id;
  END IF;
  IF TG_OP IN ('INSERT', 'UPDATE') THEN
    UPDATE articles SET comment_count = comment_count + 1 WHERE id = NEW.article_id;
  END IF;
  RETURN NULL;
END $$;

CREATE TRIGGER comments_sync_count
  AFTER INSERT OR DELETE OR UPDATE OF article_id ON comments
  FOR EACH ROW EXECUTE FUNCTION sync_comment_count();
```

Every comment write now also writes its article's row, and all comments on one
article update the same row. In a test on PostgreSQL 18.7, a second session
inserting a comment waited until a first, still-open session that had inserted
one committed (about 2 s, because the test held it open that long); both counts
landed. Under repeatable read, the waiting insert failed instead with "could not
serialize access due to concurrent update", and has to be retried.

### Find the bug

An order schema for a shop, in 3NF, and the query that prints an order's total
on its invoice.

```sql
CREATE TABLE products (
  id          bigint PRIMARY KEY,
  sku         text   NOT NULL UNIQUE,
  name        text   NOT NULL,
  price_cents bigint NOT NULL CHECK (price_cents >= 0)
);
CREATE TABLE orders (
  id        bigint      PRIMARY KEY,
  placed_at timestamptz NOT NULL DEFAULT now()
);
CREATE TABLE order_lines (
  order_id   bigint  NOT NULL REFERENCES orders,
  product_id bigint  NOT NULL REFERENCES products,
  quantity   integer NOT NULL CHECK (quantity > 0),
  PRIMARY KEY (order_id, product_id)
);
CREATE INDEX order_lines_product_id_idx ON order_lines (product_id);

SELECT o.id, sum(l.quantity * p.price_cents) AS total_cents
FROM orders o
JOIN order_lines l ON l.order_id = o.id
JOIN products p ON p.id = l.product_id
WHERE o.id = $1
GROUP BY o.id;
```

<details><summary>Answer</summary>

The price a customer paid is not stored anywhere. The invoice multiplies each
quantity by the product's *current* price, so every change to a product's price
rewrites the total of every past order that contains it. On PostgreSQL 18.7, an
order of two mugs at 1200 and one T-shirt at 2500 totalled 4900. After
`UPDATE products SET price_cents = 1500 WHERE id = 1` the same order totalled
5500, with no write to the order at all. Product names have the same problem.

Normalization did not catch it, and could not. The schema is in 3NF for the
dependencies it declares. The fault is in which facts were declared: "the price
of this product" and "the price this line was sold at" are different facts. The
second depends on the line, that is on `(order_id, product_id)`, and is frozen
when the order is placed. Modeling it as a reference to the first treats a
historical fact as a live one.

Fix: store the line's own facts on the line, copied from the product when the
line is written.

```sql
CREATE TABLE order_lines (
  order_id         bigint  NOT NULL REFERENCES orders,
  product_id       bigint  NOT NULL REFERENCES products,
  quantity         integer NOT NULL CHECK (quantity > 0),
  unit_price_cents bigint  NOT NULL CHECK (unit_price_cents >= 0),
  product_name     text    NOT NULL,
  PRIMARY KEY (order_id, product_id)
);

INSERT INTO order_lines (order_id, product_id, quantity, unit_price_cents, product_name)
SELECT $1, p.id, $3, p.price_cents, p.name
FROM products p
WHERE p.id = $2;

SELECT o.id, sum(l.quantity * l.unit_price_cents) AS total_cents
FROM orders o
JOIN order_lines l ON l.order_id = o.id
WHERE o.id = $1
GROUP BY o.id;
```

Run the same way, the total stayed 4900 after the price change, and the lines
still read `Mug` and `1200` after the product was renamed. The `INSERT … SELECT`
inserts nothing for an unknown product id, so the caller checks that one row was
inserted. This is not denormalization: `unit_price_cents` is a fact about the
line, and no other place stores it. Nothing has to keep it in step, because it
must never follow the product again.

</details>

## Tradeoffs & when it's wrong

**The case for normalizing.** Each fact has one home, so an update touches one
row and cannot leave two answers behind. The schema can state its rules as
constraints: a foreign key or a unique key needs the fact to live in one place.
New questions are new queries over the same tables. Rows are narrow, so more fit
in memory. The joins it costs are what relational databases are built for, and
with the right indexes a join of a few tables on keys is cheap.

**The case for denormalizing.** Some reads run on every request and join or
aggregate many rows each time: a list page that counts comments for fifty
articles, or a feed that joins five tables. Storing the result turns that work
into reading a column. A copy can also be indexed with the columns it is queried
alongside, which no index can do across two tables: filtering articles by author
name and publication date with one index needs the name on the article row. When
reads outnumber writes a thousand to one, paying on the write is often the
right trade.

**Where a copy is maintained, if you make one.** Application code must remember
it on every write path, and any other writer (a script, a second service) skips
it. A trigger covers every writer inside the transaction, at the cost of hidden
logic, a second write per write, and contention on popular rows. A generated
column only derives from its own row: PostgreSQL 18 rejected a subquery in one.
Out of band, a refresh or rollup keeps writes cheap and the copy stale between
runs; that is [Phase 4 — Precomputation](../../04-caching-and-performance/precomputation.md).

Recommendation, given those cases: normalize to 3NF by default. Denormalize one
named read at a time, when measurement shows that read is too slow with the
normalized schema and appropriate indexes. Pick the maintenance mechanism by how
stale the copy may be. Write down why, because the next person will see a
duplicate column and either "fix" it or copy the pattern.

### What would change the answer

- **Does the copied value change after it is written?** If it must stay as it was
  (the price on an order line, the byline as printed), storing it on the row is
  correct modeling and costs nothing to maintain. If it must follow its source,
  every copy is a write path to keep in step.
- **Is the read measured as slow, with the normalized schema properly indexed?**
  If not, stay normalized. If it is, denormalize that read, and keep the
  measurement in the commit message.
- **Can the read be stale** for seconds or minutes? Then maintain the copy out of
  band (Phase 4 precomputation) and keep the write path cheap. If it must be exact
  at every commit, it needs a same-transaction mechanism, such as a trigger.
- **Are writes to the source frequent and concentrated** (comments on a viral
  article)? Then a trigger-maintained counter serialises every writer on one row;
  prefer counting at read time with an index, or a periodic rollup.
- **Is the data always read whole, by one key, and never queried by its parts?**
  Then nesting it as a document may beat both; see
  [Documents in a relational database](../modeling-patterns/jsonb-vs-normalized-columns.md).

## Failure modes & operational cost

- **Drift.** A copy and its source disagree, through a forgotten write path, a
  bulk load with triggers disabled, or a `TRUNCATE`. On PostgreSQL 18.7,
  `TRUNCATE comments` fired none of the row triggers above and left every
  `comment_count` at its old value. Detect it with a reconciliation query, run on
  a schedule:

  ```sql
  SELECT a.id, a.comment_count, count(c.id) AS actual
  FROM articles a
  LEFT JOIN comments c ON c.article_id = a.id
  GROUP BY a.id
  HAVING a.comment_count <> count(c.id);
  ```

- **Hot rows.** Concurrent inserts queue behind one row lock until its holder
  commits (the wait above); see [Locking and deadlocks](../transactions-and-concurrency/locking-and-deadlocks.md).
- **Historical facts modeled as live references.** The Find the bug. Normalizing
  away a snapshot makes the past change when the present does.
- **Normalizing past usefulness.** A lookup table for every enumerated value, or
  a screen that needs eight joins, costs reading time and query time for little
  integrity gained. Whether a small set of values is an enum, a check constraint
  or a table is [Data types that matter](data-types.md).

Running cost: normalized schemas cost joins on every read. Each denormalized copy
costs a maintenance mechanism, a reconciliation check, and extra writes.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings):

- Every statement above, and the outputs and errors shown (statements with `$n`
  parameters through `PREPARE`/`EXECUTE`).
- The two-session counter test: under read committed the second insert waited
  about 2.0 s and both counts landed; under repeatable read it failed with a
  serialization error and the count stayed correct.
- `TRUNCATE` left `comment_count` stale, and the reconciliation query found it.
- A generation expression containing a subquery was rejected.
- The Find the bug totals (4900, then 5500) and the fix (4900 after the change).
- Kent's wording and citation, from the online copy of his paper. That copy
  reads "us the whole key", a typo, left out of the quotation.

Not checked:

- Codd's 1970 paper was not read in this session. The account of what it and the
  1971 and 1974 papers introduced is from memory, as is the Kimball reference.

Candidate for `practiced`: take one table from a real schema, list its functional
dependencies, find any that break 3NF, and either fix them or write down why the
duplication is deliberate and what keeps it in step.

## Sources

- [William Kent — A Simple Guide to Five Normal Forms in Relational Database Theory, CACM 26(2), 1983](https://www.bkent.net/Doc/simple5.htm)
- [E. F. Codd — A Relational Model of Data for Large Shared Data Banks, CACM 13(6), 1970](https://dl.acm.org/doi/10.1145/362384.362685)
- [PostgreSQL 18 — Trigger functions in PL/pgSQL](https://www.postgresql.org/docs/18/plpgsql-trigger.html)
- [PostgreSQL 18 — Generated columns](https://www.postgresql.org/docs/18/ddl-generated-columns.html)
- Ralph Kimball and Margy Ross, *The Data Warehouse Toolkit*, 3rd ed. (Wiley, 2013)
