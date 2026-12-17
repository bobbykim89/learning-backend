---
title: What a relational database does for you
phase: 02-data
section: relational-fundamentals
status: learning
updated: 2026-12-17
---

## What it is

Three ideas stacked on each other.

**The relational model.** Data is held in relations: tables whose rows are
tuples of named, typed values. Tables refer to each other by value (an
`author_id` column holding an author's key), not by pointers. Every operation
(filter, project, join, group) takes relations and returns a relation, so
results compose. A relation is a set: its rows have no order. SQL loosens this:
a table without a key, and any query result, can hold duplicate rows unless
`DISTINCT` removes them; it keeps the absence of order.

**Declarative SQL.** A query states which rows are wanted, not how to find them.
The database's planner chooses the access path (which index, which join
algorithm, in which order), and can choose differently tomorrow, when the data
or the indexes have changed, without the query changing.

**The DBMS's job.** A database management system is the program that stands
between every client and the data. What it guarantees is the reason to use one.
For each item, the second half says what you would otherwise build yourself:

1. **Query planning.** It turns a declarative query into an execution plan, using
   statistics about the data. Without it, every program hand-codes its access
   paths and has to be rewritten when the data's shape changes.
2. **Atomic transactions.** A group of writes takes effect entirely or not at
   all. Without it, a crash or an error between two writes leaves half an
   operation behind, and every program writes its own cleanup.
3. **Durability.** Once a commit is acknowledged, it survives a crash of the
   process or the machine. Without it, you write your own log and recovery.
4. **Concurrency control.** Many clients read and write at once, and each
   transaction sees a consistent state, within the rules of its isolation level.
   Without it, you write your own locking, and most of it will be wrong.
5. **Integrity constraints.** Declared rules (keys, references, checks) are
   enforced on every write by every client. Without them, each program enforces
   the rules it remembers.
6. **Data independence.** Indexes, storage layout and even table structure (behind
   views) can change without changing the programs that query them.
7. **Shared, controlled access.** One copy of the data serves many programs, with
   permissions on who can read and write what.

ACID is the usual name for items 2 to 5; what each letter buys, concretely, is
[ACID, concretely](../transactions-and-concurrency/acid.md). How storage, the
write-ahead log and the buffer pool deliver these guarantees is
[Phase 11 — Database internals](../../11-advanced/database-internals.md). When
the guarantees are not worth their cost is
[When a relational DB is the wrong tool](../beyond-relational/when-not-relational.md).

## Why it exists (what came before)

Before the relational model, the dominant databases were navigational. IBM's IMS
stored records in hierarchies, and CODASYL databases in networks of records
linked by pointers. A program found data by walking those links along paths
designed in advance. A question the designers had not anticipated meant a new
program, and sometimes a reorganised database, and a change to the stored
structure broke the programs that walked it.

Edgar Codd's 1970 paper, "A Relational Model of Data for Large Shared Data
Banks", argued that users should be protected from knowing how data is organised
in the machine. He proposed relations manipulated by a high-level language, with
the system choosing the access paths. IBM's System R and Berkeley's Ingres built
working systems on the idea in the 1970s. System R's query language became SQL.

Transactions came from the same era's work on shared systems. Jim Gray's papers
made the transaction the unit of atomicity and recovery, and Haerder and Reuter
named the ACID properties in 1983. Half a century on, the bargain is unchanged.
You describe the data and the rules once, and the DBMS enforces them for every
program, under concurrency and through crashes.

## Smallest example

The planner at work. The query is the same both times; only the database
changed. The setup: PostgreSQL 18.7 with default settings, 100,000 articles
spread over 1,000 authors, and `ANALYZE` run after loading.

```sql
CREATE TABLE articles (
  id        bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  author_id bigint NOT NULL,
  title     text   NOT NULL
);
INSERT INTO articles (author_id, title)
SELECT g % 1000, 'article ' || g FROM generate_series(1, 100000) g;
ANALYZE articles;

EXPLAIN (COSTS OFF) SELECT id, title FROM articles WHERE author_id = 42;
--  Seq Scan on articles
--    Filter: (author_id = 42)

CREATE INDEX articles_author_id_idx ON articles (author_id);

EXPLAIN (COSTS OFF) SELECT id, title FROM articles WHERE author_id = 42;
--  Bitmap Heap Scan on articles
--    Recheck Cond: (author_id = 42)
--    ->  Bitmap Index Scan on articles_author_id_idx
--          Index Cond: (author_id = 42)
```

No application code changed, and none would need to. Which plan wins, and why,
is [Reading `EXPLAIN ANALYZE`](../performance/explain-analyze.md).

Atomicity and a constraint together. Ana tries to send Ben more money than she
has:

```sql
CREATE TABLE accounts (
  id            bigint PRIMARY KEY,
  owner         text   NOT NULL,
  balance_cents bigint NOT NULL CHECK (balance_cents >= 0)
);
INSERT INTO accounts VALUES (1, 'ana', 5000), (2, 'ben', 0);

BEGIN;
UPDATE accounts SET balance_cents = balance_cents + 8000 WHERE id = 2;
UPDATE accounts SET balance_cents = balance_cents - 8000 WHERE id = 1;
-- ERROR:  new row for relation "accounts" violates check constraint "accounts_balance_cents_check"
COMMIT;
-- ROLLBACK

SELECT * FROM accounts ORDER BY id;
--  1 | ana | 5000
--  2 | ben |    0
```

The first update succeeded, and Ben was credited. The second broke the rule, so
the whole transaction was abandoned: `COMMIT` reports `ROLLBACK`, and Ben's credit
is gone. Neither the rule nor the undo needed application code. The constraint
also holds for a script, a second service, or someone in `psql`, which is the
argument of [Keys and constraints](keys-and-constraints.md).

### Find the bug

A nightly job copies every article into a search index, one page at a time. It
starts with `$1 = 0`, sends each page to the indexer, and passes the `id` of the
page's last row as `$1` for the next page. It stops at an empty page.

```sql
SELECT id, title
FROM articles
WHERE id > $1
LIMIT 1000;
```

<details><summary>Answer</summary>

There is no `ORDER BY`, so the page's "last row" is whatever row the plan happened
to produce last, not the one with the highest `id`. Any row whose `id` is below
that value but which was not in the page is skipped for good. The job raises no
error. It just indexes fewer articles than exist.

A query result is a relation, and a relation has no order. The PostgreSQL
documentation says so directly: without a sort, "the rows will be returned in an
unspecified order. The actual order in that case will depend on the scan and join
plan types and the order on disk, but it must not be relied on."

Run on PostgreSQL 18.7 against the `articles` table above (100,000 rows loaded in
`id` order, default settings), this loop exported all 100,000 rows. A sequential
scan returns rows in their order on disk, which still matched `id` order. After
`UPDATE articles SET title = title || ' (edited)' WHERE id % 10 = 0`, the same loop
exported between 91,112 and 96,667 rows in three runs, never all of them. An
update in PostgreSQL writes a new version of the row, which can land elsewhere in
the table, so the order on disk no longer followed `id` (see [MVCC in Postgres](../transactions-and-concurrency/mvcc-and-vacuum.md)).
The plan also varied by page: early pages used a sequential scan, and the last
few, with `$1` near the top of the range, used an index scan on the primary key.
A table that has only ever been inserted into usually hides the bug, though not
always: synchronized and parallel sequential scans can also return rows out of
order.

Fix: ask for the order the loop depends on.

```sql
SELECT id, title
FROM articles
WHERE id > $1
ORDER BY id
LIMIT 1000;
```

The same run after the update exported all 100,000 rows in 100 pages, each page
using an index scan on `articles_pkey`. This is keyset pagination; how it compares
with `OFFSET`, and how to expose it in an API, is
[Phase 5 — Pagination](../../05-api-design/pagination.md).

</details>

## Tradeoffs & when it's wrong

The decision this topic bears on is how much to hand to the database: whether it
is the engine that keeps the data correct, or a place to put rows while the
application does the rest.

**The case for leaning on the database.** Items 2 to 5 above are hard to build
and harder to test, and the DBMS has had decades of production use to get its
versions right. Constraints and transactions hold for every writer, not only for
the code paths someone remembered. Set operations run next to the data, so a join
is one round trip instead of one per row
([The N+1 problem](../orms-and-access-layers/n-plus-one.md)). The planner adapts
as the data grows, which hand-written access code does not. A new question about
existing data is a new query, not a new storage layout.

**The case for treating it as storage only.** The database is usually the one
part of the system that cannot be scaled out by adding machines: a stock PostgreSQL
deployment has one primary that takes all writes, and every CPU-second spent
there is spent on the scarcest resource. Logic in the application scales
with the application tier, is tested with the team's usual tools, and moves to
another datastore more easily. Plans can change under you when statistics
change, while application code does what it says. And a team that knows its
language better than SQL makes fewer mistakes in its language.

The two cases agree on more than they appear to. Nothing in the second case
argues for reimplementing atomicity, durability, concurrency control or
uniqueness in the application, where they are both harder and slower. It argues
against heavy computation in the database and against rules that change weekly
living in SQL.

Recommendation, given those cases: let the database do what only it can do
correctly (transactions, constraints, isolation) without exception. Let it do set
work (joins, filters, aggregates) unless measurement shows the database is the
bottleneck. Keep fast-changing business policy and computation unrelated to the
data in the application.

### What would change the answer

- **Is the database measured as the bottleneck** (the primary's CPU saturated by
  queries, not waiting on locks or I/O)? Then move computation and heavy set work
  out of it: precompute, cache, or compute in the application tier. Transactions
  and constraints stay.
- **Must several rows change together or not at all** (an article and its
  revision, an order and its stock), **or must rules hold across rows** (unique
  slugs)? Then hand those to the database's transactions and constraints.
  Reimplemented in application code, both are harder and usually incomplete.
- **Does the rule change with business policy, weekly rather than yearly** (a
  discount rule, a plan's limits)? Then keep it in application code, where a
  change is a deploy and a test, not a migration.
- **Do several programs write the same data** (services, scripts, admin tools,
  migrations)? Then central enforcement is worth more, and rules belong in the
  database rather than in any one program.
- **Is the team's SQL weak and the logic heavy** (multi-step pricing, scoring)?
  Then keep that computation in the application, where it is tested with the
  team's usual tools. Transactions and constraints still stay in the database.

Whether the data belongs in a relational database at all is a separate decision:
[When a relational DB is the wrong tool](../beyond-relational/when-not-relational.md).

## Failure modes & operational cost

- **Depending on behaviour the model does not promise.** The Find the bug: row
  order without `ORDER BY`. It works in tests and breaks after updates, a plan
  change or a version upgrade.
- **Not using the guarantee you rely on.** Statements sent outside one
  transaction are not atomic together. With a connection pool, a `BEGIN` sent on
  one connection does not cover statements sent on another; see
  [Transaction scope](../transactions-and-concurrency/transaction-scope.md).
- **One primary for all writes.** Write capacity grows by buying a bigger machine,
  then by the techniques of [Phase 10](../../10-scaling/README.md). Read replicas
  help reads only.
- **Connections are scarce.** The scratch PostgreSQL 18 cluster used here allowed
  100 (`max_connections`). Many application instances, each with its own pool,
  can exhaust that; see [Connection pooling](../performance/connection-pooling.md).
- **Plan changes.** A query that was fast can become slow when the statistics
  change, with no deploy; see
  [Query planner statistics](../performance/query-planner-statistics.md).

Running cost: someone has to own backups and restore drills, version upgrades,
vacuum and bloat, schema migrations, and monitoring. A managed service takes some
of that off you, for money; see
[Phase 8 — Managed relational databases](../../08-infrastructure-and-delivery/managed-databases.md).

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings):

- Both `EXPLAIN` outputs, with the setup stated above.
- The `accounts` transaction: the check violation, `COMMIT` reporting `ROLLBACK`,
  and the unchanged balances.
- The Find the bug: 100,000 rows exported before the update and 91,112, 95,556
  and 96,667 after it in three runs, using the exact query in a psycopg 3.3.10
  client loop. The plans quoted were observed. The count depends on where new
  row versions land.
- The fix exported 100,000 rows in 100 pages.
- The quotation on unspecified row order, from the PostgreSQL 18 docs.

Not checked:

- Codd's paper was not read in this session; the summary of its argument is from
  memory.
- The history (IMS, CODASYL, System R, Ingres, Gray, Haerder and Reuter 1983) is
  from memory.
- That synchronized sequential scans (`synchronize_seqscans`, on large tables) and
  parallel sequential scans can return an insert-only table out of `id` order was
  not reproduced here.

Candidate for `practiced`: take one invariant in a real service that is enforced
only in application code, write it as a constraint, and record what existing
rows violated it.

## Sources

- [E. F. Codd — A Relational Model of Data for Large Shared Data Banks, CACM 13(6), 1970](https://dl.acm.org/doi/10.1145/362384.362685)
- [PostgreSQL 18 — Sorting rows (`ORDER BY`)](https://www.postgresql.org/docs/18/queries-order.html)
- [PostgreSQL 18 — Concurrency control](https://www.postgresql.org/docs/18/mvcc.html)
- [PostgreSQL 18 — Reliability and the write-ahead log](https://www.postgresql.org/docs/18/wal.html)
- [PostgreSQL 18 — Constraints](https://www.postgresql.org/docs/18/ddl-constraints.html)
- Jim Gray, "The Transaction Concept: Virtues and Limitations", VLDB 1981
- Theo Haerder and Andreas Reuter, "Principles of Transaction-Oriented Database Recovery", ACM Computing Surveys 15(4), 1983
