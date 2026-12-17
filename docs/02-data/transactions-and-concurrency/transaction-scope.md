---
title: "Transaction scope: where to begin/commit relative to your service layer"
phase: 02-data
section: transactions-and-concurrency
status: learning
updated: 2026-12-17
---

## What it is

Transaction scope is the choice of which code sends `BEGIN` and `COMMIT`. It
decides which writes are all-or-nothing together, and how long locks, a snapshot
and a pooled connection are held. Three common scopes:

- **Per statement.** No explicit transaction; each statement commits on its own.
  node-postgres's `pool.query` works this way, and so does a psycopg connection
  opened with `autocommit=True`. Two repository calls are two transactions.
- **Per use case.** The service method that implements one operation (*publish
  article*, *redeem voucher*) begins the transaction, calls the repositories, and
  commits. Repositories run statements on the transaction they are given and never
  commit. The use case is the unit that must happen entirely or not at all, which
  is why it owns the boundary; which layer that is comes from
  [Phase 1 — Layered architecture](../../01-architecture/layered-architecture.md).
- **Per request.** Middleware opens a transaction when the HTTP request arrives and
  commits when the handler returns. Everything the handler touches is atomic,
  including work that did not need to be.

**Getting the transaction to the repositories.** Repositories must run on the
connection that holds the transaction, so something has to carry it:

- **An explicit parameter.** Every repository method takes the connection or
  client. Visible in every signature, and a repository cannot run outside the
  caller's transaction by accident.
- **A unit of work.** An application-level object created per transaction that
  holds the connection and hands out repositories bound to it: the unit-of-work
  port of [Phase 1 — Ports and adapters](../../01-architecture/ports-and-adapters.md).
  Fowler's Unit of Work, which ORM sessions implement, is a different thing: it
  tracks changed objects and writes them at flush ([What an ORM does](../orms-and-access-layers/what-an-orm-does.md)).
  An ORM session can play both roles.
- **An implicit context.** The current transaction stored in a `contextvars`
  variable (Python) or `AsyncLocalStorage` (Node), which repositories look up.
  Signatures stay clean; a repository called where no transaction is set silently
  runs per statement.

**Nesting.** When one use case calls another, the inner one should run inside the
outer one's transaction. If the inner step may fail without aborting the outer, it
runs inside a `SAVEPOINT`: on error, `ROLLBACK TO SAVEPOINT` undoes just that step,
and the transaction carries on. In psycopg 3, a `conn.transaction()` block inside
another one is a savepoint; in node-postgres you send the statements yourself.

**Keep network calls out.** A call to a payment provider, an email service or
another of your services, made between `BEGIN` and `COMMIT`, holds every lock the
transaction has taken and its pooled connection for the length of the call. And it
cannot be rolled back: if the transaction later fails, the email has still been
sent. Make the call before the transaction when the transaction needs its result,
and after `COMMIT` when it reports what happened. Publishing that report reliably
is [Phase 6 — The transactional outbox](../../06-async-and-distributed/transactional-outbox.md).

## Why it exists (what came before)

Early web applications either ran every statement in autocommit, so a failure
halfway through a request left half its writes, or wrapped each whole request in a
transaction, easy to install in one place. Application servers moved the boundary
to service methods, declared rather than coded (container-managed transactions in
Enterprise JavaBeans, later Spring's `@Transactional`), with propagation rules for
nested calls: join the caller's transaction, start a new one, or use a savepoint.
Fowler's *Patterns of Enterprise Application Architecture* (2002) named the
Service Layer, whose operations are the natural transaction boundaries, and the
Unit of Work, which collects a business transaction's changes and writes them in
one go.

## Smallest example

PostgreSQL 18.7. An editor publishes an article; the event is recorded with it,
and suggested tags are attached if they exist:

```sql
CREATE TABLE articles (id bigint PRIMARY KEY, status text NOT NULL);
CREATE TABLE article_events (article_id bigint NOT NULL REFERENCES articles, kind text NOT NULL);
CREATE TABLE tags (name text PRIMARY KEY);
CREATE TABLE article_tags (article_id bigint NOT NULL REFERENCES articles,
  tag text NOT NULL REFERENCES tags, PRIMARY KEY (article_id, tag));
INSERT INTO articles VALUES (1, 'draft'), (2, 'draft');
INSERT INTO tags VALUES ('postgres'), ('mvcc');
```

The use case owns the transaction; each repository takes the connection. An unknown
tag is skipped through a savepoint. Python, psycopg 3 with `psycopg_pool`:

```python
import psycopg
from psycopg import errors
from psycopg_pool import ConnectionPool


class NotADraft(Exception):
    pass


class Articles:
    def publish(self, conn: psycopg.Connection, article_id: int) -> bool:
        cur = conn.execute(
            "UPDATE articles SET status = 'published' WHERE id = %s AND status = 'draft'",
            (article_id,),
        )
        return cur.rowcount == 1

    def record_event(self, conn: psycopg.Connection, article_id: int, kind: str) -> None:
        conn.execute("INSERT INTO article_events (article_id, kind) VALUES (%s, %s)", (article_id, kind))

    def attach_tag(self, conn: psycopg.Connection, article_id: int, tag: str) -> None:
        conn.execute("INSERT INTO article_tags (article_id, tag) VALUES (%s, %s)", (article_id, tag))


class PublishArticle:
    def __init__(self, pool: ConnectionPool, articles: Articles) -> None:
        self._pool = pool
        self._articles = articles

    def __call__(self, article_id: int, tags: list[str]) -> None:
        with self._pool.connection() as conn, conn.transaction():
            if not self._articles.publish(conn, article_id):
                raise NotADraft(article_id)
            self._articles.record_event(conn, article_id, "published")
            for tag in tags:
                try:
                    with conn.transaction():
                        self._articles.attach_tag(conn, article_id, tag)
                except errors.ForeignKeyViolation:
                    pass
```

`PublishArticle(pool, Articles())(1, ["postgres", "nosuchtag", "mvcc"])` committed
article 1 as published, one event, and the tags `postgres` and `mvcc`. With
statement logging on, the inner block sent `SAVEPOINT` and, for the unknown tag,
`ROLLBACK TO SAVEPOINT`. Publishing article 1 again raised `NotADraft` and wrote
nothing.

TypeScript, node-postgres, with a helper that owns `BEGIN`, `COMMIT` and
`ROLLBACK`:

```typescript
import pg from "pg";

export async function inTransaction<T>(pool: pg.Pool, work: (tx: pg.PoolClient) => Promise<T>): Promise<T> {
  const tx = await pool.connect();
  try {
    await tx.query("BEGIN");
    const result = await work(tx);
    await tx.query("COMMIT");
    return result;
  } catch (err) {
    await tx.query("ROLLBACK");
    throw err;
  } finally {
    tx.release();
  }
}

export class NotADraft extends Error {}

export async function publishArticle(pool: pg.Pool, articleId: number, tags: string[]): Promise<void> {
  await inTransaction(pool, async (tx) => {
    const res = await tx.query("UPDATE articles SET status = 'published' WHERE id = $1 AND status = 'draft'", [articleId]);
    if (res.rowCount !== 1) throw new NotADraft(`article ${articleId}`);
    await tx.query("INSERT INTO article_events (article_id, kind) VALUES ($1, 'published')", [articleId]);
    for (const tag of tags) {
      await tx.query("SAVEPOINT attach_tag");
      try {
        await tx.query("INSERT INTO article_tags (article_id, tag) VALUES ($1, $2)", [articleId, tag]);
        await tx.query("RELEASE SAVEPOINT attach_tag");
      } catch (err) {
        if (!(err instanceof pg.DatabaseError && err.code === "23503")) throw err;
        await tx.query("ROLLBACK TO SAVEPOINT attach_tag");
      }
    }
  });
}
```

The same call for article 2 left the same rows. Without the savepoint, the unknown
tag's error aborted the transaction, and the next statement failed with `25P02`.

### Find the bug

Customers redeem voucher codes for account credit, at most one voucher per
campaign per account. Crediting an account is also used on its own (refunds,
goodwill), so it lives in a `Credits` class. Using `inTransaction` from above:

```sql
CREATE TABLE accounts (id bigint PRIMARY KEY, balance_cents bigint NOT NULL DEFAULT 0);
CREATE TABLE ledger (account_id bigint NOT NULL REFERENCES accounts, cents bigint NOT NULL, reason text NOT NULL);
CREATE TABLE vouchers (code text PRIMARY KEY, campaign text NOT NULL, cents bigint NOT NULL);
CREATE TABLE redemptions (code text PRIMARY KEY REFERENCES vouchers,
  account_id bigint NOT NULL REFERENCES accounts, campaign text NOT NULL, UNIQUE (account_id, campaign));
INSERT INTO accounts (id) VALUES (1);
INSERT INTO vouchers VALUES ('WELCOME-1', 'welcome', 500), ('WELCOME-2', 'welcome', 500);
```

```typescript
export class UnknownVoucher extends Error {}

export class Credits {
  constructor(private readonly pool: pg.Pool) {}

  grant(accountId: number, cents: number, reason: string): Promise<void> {
    return inTransaction(this.pool, async (tx) => {
      await tx.query("UPDATE accounts SET balance_cents = balance_cents + $1 WHERE id = $2", [cents, accountId]);
      await tx.query("INSERT INTO ledger (account_id, cents, reason) VALUES ($1, $2, $3)", [accountId, cents, reason]);
    });
  }
}

export class RedeemVoucher {
  constructor(
    private readonly pool: pg.Pool,
    private readonly credits: Credits,
  ) {}

  run(accountId: number, code: string): Promise<void> {
    return inTransaction(this.pool, async (tx) => {
      const v = await tx.query<{ campaign: string; cents: string }>(
        "SELECT campaign, cents FROM vouchers WHERE code = $1",
        [code],
      );
      if (v.rowCount !== 1) throw new UnknownVoucher(code);
      const { campaign, cents } = v.rows[0];
      await this.credits.grant(accountId, Number(cents), `voucher ${code}`);
      await tx.query("INSERT INTO redemptions (code, account_id, campaign) VALUES ($1, $2, $3)", [code, accountId, campaign]);
    });
  }
}
```

<details><summary>Answer</summary>

`Credits.grant` opens its own transaction on another pooled connection, so the
credit commits on its own, before `RedeemVoucher` has recorded the redemption.
When the redemption insert then fails, the outer transaction rolls back and the
credit stays. A second voucher from the same campaign raises the unique violation
and still pays out; so did two concurrent redemptions of one code.

Reproduced with node-postgres 8.23.1 on PostgreSQL 18.7: redeeming `WELCOME-1`
left a balance of 500. Redeeming `WELCOME-2` threw `23505` (duplicate key on
`(account_id, campaign)`), and the balance was 1000 with two ledger rows and one
redemption. Each call also held two pooled connections at once, so a pool of
`max: 1` would wait on itself.

Fix: `grant` runs on the transaction it is given. Code that grants credit on its
own (a refund) wraps the call in `inTransaction` itself.

```typescript
export class Credits {
  async grant(tx: pg.ClientBase, accountId: number, cents: number, reason: string): Promise<void> {
    await tx.query("UPDATE accounts SET balance_cents = balance_cents + $1 WHERE id = $2", [cents, accountId]);
    await tx.query("INSERT INTO ledger (account_id, cents, reason) VALUES ($1, $2, $3)", [accountId, cents, reason]);
  }
}
```

`RedeemVoucher` calls `this.credits.grant(tx, accountId, Number(cents), …)` and no
longer needs the pool for crediting. The same sequence then left a balance of 500,
one ledger row, one redemption, and `WELCOME-2` raising `23505`.

</details>

## Tradeoffs & when it's wrong

**The case for per-request transactions.** One place to install, nothing to
forget: every handler is atomic, and a repository cannot escape the transaction.
For a small application whose requests do a few quick queries, the cost is small.

**The case against them.** The transaction lasts as long as the slowest thing the
request does: rendering, serialization, calls to other services. Locks and the
connection are held throughout, and read-only requests pay for a transaction they
do not need. In this session, a transaction updated an article and then waited
2 s on a simulated provider call. Another session's update of that article, sent
0.2 s into the call, waited 1.8 s, until the call ended; with the call moved after
`COMMIT`, the update went through at once.

**The case for per-use-case transactions.** The boundary matches the unit that must
be atomic, so the transaction is as short as the operation and the network calls
sit outside it. The cost is plumbing: every repository takes a transaction or is
bound to one, and every use case must remember to open one.

**Explicit versus implicit passing.** An explicit parameter puts the connection in
every signature and at every call site, and forgetting to pass one is a type
error. It does not prove a transaction is open: a `pg.ClientBase` or
`psycopg.Connection` with no `BEGIN` type-checks and runs per statement. Only a
transaction-only type, such as a wrapper that only `inTransaction` can create,
would make that a type error. The price is an extra argument everywhere. An
implicit context keeps signatures clean and makes nested use cases join
automatically, at the price of behaviour that depends on where a function is
called from.

Recommendation, given those cases: one transaction per use case, begun and
committed in the service layer, with the transaction passed explicitly to
repositories so every call shows which connection it runs on; network calls before
or after it, never inside.

### What would change the answer

- **Must several writes succeed or fail together?** Then they belong to one use
  case and one transaction; per-statement scope cannot give that.
- **Does the operation call something over the network** (payment, email, another
  service)? Then end the transaction before the call, or start it after, and
  record what must be sent in an outbox; a per-request transaction is ruled out.
- **Does one use case call another?** Then pass the transaction down so the inner
  one joins it, and give the inner step a savepoint if its failure should not
  abort the outer.
- **Is the request read-only?** Then it needs no transaction, unless several queries
  must agree with each other, when a read-only repeatable-read transaction gives
  them one snapshot ([Isolation levels](isolation-levels.md)).
- **Are repositories also called from scripts and jobs?** Then explicit passing
  forces each caller to choose a scope; with an implicit context, those callers
  silently get per-statement behaviour.

## Failure modes & operational cost

- **A nested use case on its own connection.** The Find the bug: part of the work
  commits independently, and each call holds two connections, which can exhaust a
  small pool.
- **A network call inside the transaction.** Locks and a connection held for the
  call's duration; the call's effect survives a rollback.
- **A transaction left open.** A path that neither commits nor rolls back leaves the
  connection idle in transaction ([Long transactions](long-transactions.md)).
- **Swallowing an error without a savepoint.** Catching a database error inside a
  transaction and carrying on fails every later statement with `25P02`.

Running cost: a transaction holds a connection from `BEGIN` to `COMMIT`, so its
length multiplies into pool size ([Connection pooling](../performance/connection-pooling.md));
each savepoint costs extra round trips: psycopg sent `SAVEPOINT` and `RELEASE`
per nested block, plus `ROLLBACK TO` when it failed.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster), psycopg 3.3.10 and psycopg_pool 3.3.4 (`mypy --strict`), node-postgres 8.23.1 (TypeScript 7.0.2 `--strict`, Node 24):

- Every SQL block above, in order; both `publishArticle` versions with an unknown tag, the `NotADraft` path, and `25P02` without the savepoint; node-postgres `pool.query` left an `UPDATE` committed when the next `pool.query` failed.
- With `log_statement = 'all'`, psycopg's nested `conn.transaction()` sent `SAVEPOINT`, `RELEASE`, and `ROLLBACK TO` on failure; a psycopg connection without `autocommit` was in a transaction after its first `SELECT`.
- The Find the bug and its fix, as described, including the concurrent double redemption (buggy: one `23505`, balance 1000; fixed: 500) and a `max: 1` pool timing out on the nested `connect`; the 1.8 s lock wait behind a simulated network call, and none with the call after `COMMIT`.

Not checked:

- Framework request-wide transaction settings (such as Django's `ATOMIC_REQUESTS`) and declarative ones (Spring's `@Transactional` propagation modes) were not run.
- How ORM sessions scope transactions; see the ORMs section.
- The history (EJB container-managed transactions, Fowler's patterns) is from memory.

Candidate for `practiced`: build one use case three ways (per statement, per use
case, per request), inject a failure between its writes and a slow call inside it,
and compare what is left in the database and how long other writers wait.

## Sources

- [PostgreSQL 18 — SAVEPOINT](https://www.postgresql.org/docs/18/sql-savepoint.html)
- [PostgreSQL 18 — Transactions (tutorial)](https://www.postgresql.org/docs/18/tutorial-transactions.html)
- [psycopg 3 — Transactions management](https://www.psycopg.org/psycopg3/docs/basic/transactions.html)
- [psycopg_pool — Connection pools](https://www.psycopg.org/psycopg3/docs/advanced/pool.html)
- [node-postgres — Transactions](https://node-postgres.com/features/transactions)
- [Martin Fowler — Unit of Work (PoEAA catalog)](https://martinfowler.com/eaaCatalog/unitOfWork.html)
- [Martin Fowler — Service Layer (PoEAA catalog)](https://martinfowler.com/eaaCatalog/serviceLayer.html)
- [Python — `contextvars`](https://docs.python.org/3/library/contextvars.html)
- [Node.js — `AsyncLocalStorage`](https://nodejs.org/api/async_context.html)
