---
title: Connection pooling
phase: 02-data
section: performance
status: learning
updated: 2026-12-17
---

## What it is

A PostgreSQL connection is a server process of its own, started for that client
and ended when it disconnects. Opening one costs a process start,
authentication and, over a network, a TLS handshake. The server accepts at most
`max_connections` (100 by default), of which `superuser_reserved_connections` (3)
are kept for superusers.

A **pool** keeps connections open and lends them out: a request borrows one for
a query or a transaction and returns it.

- **An application pool** lives inside one process (`pg.Pool`, `psycopg_pool`).
  Its settings are a maximum size, how long a borrower may wait (the acquire
  timeout), and how long idle connections are kept. Every process has its own,
  so the totals multiply: how many processes run per host is [Phase 0 — WSGI vs
  ASGI and Node clustering](../../00-mental-models/wsgi-asgi-and-clustering.md),
  and creating and closing the pool once per process is [Phase 1 — Manual
  DI](../../01-architecture/manual-di.md).
- **An external pooler** is a proxy between many client connections and a few
  server connections. PgBouncer is the common example; its `pool_mode` decides
  when a server connection goes back to the pool: `session`, when the client
  disconnects (the default); `transaction`, when each transaction ends;
  `statement`, after each statement, refusing multi-statement transactions.

**What transaction mode breaks.** Consecutive transactions from one client may
run on different server connections, so anything that outlives a transaction
does not follow the client. PgBouncer's feature table lists as unsupported in
transaction mode: `SET`/`RESET`, `LISTEN`, `WITH HOLD` cursors, SQL-level
`PREPARE`/`DEALLOCATE`, session-level advisory locks, temporary tables that
outlive a transaction, and `LOAD`. Protocol-level prepared statements, which
many drivers use, are supported when `max_prepared_statements` is non-zero; which
versions do that, and by default, is under Open questions.

**Sizing math.** Three numbers:

1. **Demand.** By Little's law, connections in use on average = transactions per
   second × the time each holds a connection. 400 transactions/s holding one for
   5 ms keep 2 busy on average; bursts need a multiple of that.
2. **What the database can use.** Past a small multiple of its core count of
   active queries, more connections add queueing inside the database, not
   throughput, as the measurement below shows.
3. **The budget.** The sum of every process's pool maximum must stay under
   `max_connections`, minus reserved slots, minus headroom for migrations, admin
   sessions, replication and cron jobs, at the peak process count. During a
   rolling deploy that peak includes old and new processes at once.

**Symptoms of exhaustion.** Requests wait for a connection while the database is
not busy; acquire timeouts in the application; new connections refused by the
server; sessions piling up `idle in transaction` in `pg_stat_activity`.

## Why it exists (what came before)

PostgreSQL's one process per connection fits a few long-lived clients. CGI and
early PHP opened a connection per request; application servers answered with
in-process pools, now in every driver. Containers and serverless functions
multiplied those pools past `max_connections`, and external poolers put one
shared pool in front of the server.

## Smallest example

Setup: PostgreSQL 18.7 on 16 cores, default settings, UTC, Unix socket, `trust`
authentication. Starting state: the tables from [Reading `EXPLAIN
ANALYZE`](explain-analyze.md#smallest-example) (setup block).

**The cost a pool saves.** `pgbench` running a primary-key lookup from one
client: about 0.05 ms per lookup on an open connection, about 2.4 ms when it
connected for each one (`-C`), 1.8 ms of it the connection. TLS over a network
would add more; that was not measured.

**Where the budget goes:**

```sql
SHOW max_connections;                    -- 100
SHOW superuser_reserved_connections;     -- 3
SELECT state, count(*) FROM pg_stat_activity
WHERE backend_type = 'client backend' GROUP BY state;
```

A worked budget for the reader's GraphQL API: 6 pods × 4 Node processes × the
default `pg.Pool` maximum of 10 is 240 connections, against 97 a non-superuser can
get. A rolling deploy with one extra pod makes 28 processes. Keeping 10 slots for
migrations and admin, 87 / 28 leaves 3 per process. Whether 3 is enough is the
demand side: 3 connections held 5 ms each serve up to 600 transactions/s.

**What extra connections buy.** The same lookup from more clients, 10 s each,
`max_connections` raised to 300, `pgbench` on the same machine:

```
clients    tps        mean latency
      4     73,000     0.055 ms
     16    164,000     0.097 ms
     64    206,000     0.311 ms
    256    188,000     1.360 ms
```

From 16 to 64 clients throughput rose 25%; at 256 it fell back, and latency was
14 times the 16-client figure. `pgbench` shared the server's 16 cores and every
read was cached, so this knee belongs to this setup: with a separate client
machine, or with queries that wait on I/O, it moves.

**Exhaustion in an application pool.** A pool of 2, three requests each holding a
connection for 2 s, a 1 s acquire timeout. Python, with `psycopg_pool`:

```python
import asyncio
import os
import time

from psycopg_pool import AsyncConnectionPool, PoolTimeout


async def hold(pool: AsyncConnectionPool, n: int) -> str:
    start = time.monotonic()
    try:
        async with pool.connection() as conn:
            await conn.execute("SELECT pg_sleep(2)")
        return f"{n}: done after {time.monotonic() - start:.1f} s"
    except PoolTimeout:
        return f"{n}: no connection after {time.monotonic() - start:.1f} s"


async def main() -> None:
    async with AsyncConnectionPool(
        os.environ["DATABASE_URL"], min_size=2, max_size=2, timeout=1.0, open=False
    ) as pool:
        print(await asyncio.gather(*(hold(pool, n) for n in (1, 2, 3))))


asyncio.run(main())
# ['1: done after 2.0 s', '2: done after 2.0 s', '3: no connection after 1.0 s']
```

TypeScript, with node-postgres:

```typescript
import pg from "pg";

const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
  max: 2,
  connectionTimeoutMillis: 1000,
});

async function hold(n: number): Promise<string> {
  const start = performance.now();
  const secs = () => ((performance.now() - start) / 1000).toFixed(1);
  try {
    await pool.query("SELECT pg_sleep(2)");
    return `${n}: done after ${secs()} s`;
  } catch (err) {
    return `${n}: ${(err as Error).message} after ${secs()} s`;
  }
}

console.log(await Promise.all([1, 2, 3].map(hold)));
await pool.end();
// [ '1: done after 2.0 s', '2: done after 2.0 s',
//   '3: timeout exceeded when trying to connect after 1.0 s' ]
```

Without an acquire timeout the third request waits until a connection comes
back: `pg.Pool`'s `connectionTimeoutMillis` defaults to 0, no limit, and
psycopg_pool's `timeout` to 30 s.

**Exhaustion at the server.** With `max_connections = 6`, a non-superuser's
fourth connection got `remaining connection slots are reserved for roles with the
SUPERUSER attribute`, the message an application sees; a superuser's seventh got
`sorry, too many clients already`.

### Find the bug

An editor publishes a draft, and the event is recorded in the same transaction.
The API process shares one `pg.Pool`. Starting state as above, plus:

```sql
CREATE TABLE article_events (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, article_id bigint NOT NULL REFERENCES articles,
  editor_id bigint NOT NULL, kind text NOT NULL, at timestamptz NOT NULL DEFAULT now());
```

```typescript
import pg from "pg";

export async function publishArticle(pool: pg.Pool, articleId: string, editorId: string): Promise<void> {
  const client = await pool.connect();
  await client.query("BEGIN");
  const { rowCount } = await client.query(
    "UPDATE articles SET status = 'published' WHERE id = $1 AND status = 'draft'",
    [articleId],
  );
  if (rowCount !== 1) throw new Error(`article ${articleId} is not a draft`);
  await client.query(
    "INSERT INTO article_events (article_id, editor_id, kind) VALUES ($1, $2, 'published')",
    [articleId, editorId],
  );
  await client.query("COMMIT");
  client.release();
}
```

<details><summary>Answer</summary>

Nothing returns the connection when anything after `pool.connect()` throws: the
not-a-draft error, a failed insert, a dropped connection. The client stays checked
out, inside an open transaction, for the life of the process. Each such error
takes one connection from the pool for good; once `max` are gone, every request
waits, forever under the default `connectionTimeoutMillis` of 0. A double click
on "publish" is enough. Tests that only publish drafts pass.

On 18.7 with node-postgres 8.23.1 and a pool of `max: 2` with a 1 s acquire
timeout, publishing article 11 (already published) twice threw "is not a draft"
both times and left `total=2 idle=0`. Publishing draft 10 then failed with
"timeout exceeded when trying to connect", and `pg_stat_activity` showed two
sessions `idle in transaction`. With no acquire timeout, the third call was
still waiting after 5 s.

Fix: roll back on any error and release in `finally`. The statements between
`BEGIN` and `COMMIT` are unchanged.

```typescript
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    // … the UPDATE, the not-a-draft check and the INSERT, as above …
    await client.query("COMMIT");
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
```

The same sequence then threw twice and published draft 20, with the pool at
`total=1 idle=1` after each call. In Python, psycopg_pool's `async with
pool.connection()` does this itself: an exception inside the block rolled back
the update and returned the connection.

</details>

## Tradeoffs & when it's wrong

The decisions: how big each application pool is, and whether to add an external
pooler.

**Small pools, for.** Waiting moves into the application, where it is cheap and
shows as acquire time, and the database runs no more queries than it can use.
**Large pools, for.** No request waits while slow ones hold connections during
slow I/O. **Against:** they spend the shared budget and, under load, become
queueing inside the database, as in the table above.

**Application pools only, for.** No extra component or hop, and every session
feature works. **Against:** the total grows with the process count, and
processes cannot share idle connections.

**An external pooler in transaction mode, for.** Thousands of client connections
share tens of server connections; the cap lives in one place and absorbs deploy
surges and short-lived processes. **Against:** a component to run, monitor,
secure and make highly available, or it becomes a single point of failure; an
extra network hop on every query (not measured here); and the session features
above stop working, some silently. Per its config docs, PgBouncer's reset query
runs only in session mode unless `server_reset_query_always` is set, so a stray
`SET` can reach the next client of that server connection.

**Choosing an external pooler.** The properties that differ between them:

- **Process model.** PgBouncer is single-threaded, one core per instance, per its
  config docs, and scales by running several instances on one port with
  `so_reuseport`. Multithreaded poolers (Odyssey and PgCat are current examples)
  spread one instance over many cores.
- **Prepared statements in transaction mode.** PgBouncer's FAQ says it tracks
  them since 1.21.0; check any other candidate against your driver.
- **What else it does.** Some also route reads to replicas or balance load
  (pgpool-II, PgCat): more to configure, and one more place for routing logic.
- **Who runs it.** A service or sidecar you operate, or a proxy your cloud or
  managed database provides (Amazon RDS Proxy is one), which removes the
  operating work and limits what you can configure.

The questions that decide: will one core carry the peak connection and query
rate, does the driver depend on prepared statements, and is the database
already managed by a provider that offers a pooler?

Recommendation, given those cases: start with application pools sized from
demand, with an acquire timeout, and keep their sum under the budget at peak. Add
an external pooler in transaction mode when processes × the smallest useful pool
no longer fits, after auditing the code for session state.

### What would change the answer

- **How many processes connect at peak, deploys included?** If processes × a
  useful pool fits under `max_connections` with headroom, application pools are
  enough. If not, add an external pooler.
- **Does the application rely on session state** (`SET` without `LOCAL`,
  `LISTEN`, session-level advisory locks, temporary tables, SQL `PREPARE`)? Then
  transaction mode breaks it: use session mode, or remove the dependency first.
- **Do requests hold a connection while doing other work** (an HTTP call inside a
  transaction)? Then hold time dominates demand; shorten it before raising the
  pool size.
- **Is the database CPU-bound under load?** Then keep pools small and let
  requests queue in the application; a bigger pool only adds latency.
- **Are processes short-lived** (serverless functions, CLI jobs)? Then each pays
  the connection setup: put a pooler in front.

## Failure modes & operational cost

- **Leaked connections**, as in the Find the bug: the pool drains one error at a
  time, and the leaked sessions keep any locks they took.
- **No acquire timeout.** Requests hang instead of failing; health checks pass
  while traffic stalls.
- **Session state across borrowers.** A plain `SET` on a pooled connection stays
  for the next borrower in an application pool too; use `SET LOCAL` inside a
  transaction.

Running cost: a server process and its memory per open connection; for an
external pooler, its hosts, failover, monitoring, and configuration kept in step
with the database's users.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster), psycopg 3.3.10,
psycopg_pool 3.3.4, node-postgres 8.23.1 (pg-pool 3.14.0); code passed `mypy
--strict` and `tsc --strict`:

- `pgbench -C` (one of five runs, on a busy machine, took 9.5 ms); the client table; defaults 100 and 3.
- Both exhaustion programs; both refusal messages; the plain `SET` seen by the next borrower.
- The Find the bug, the 5 s wait without a timeout, the fix; psycopg_pool rolling back on exception.
- In the installed code: `pg.Pool` `max` (10), `connectionTimeoutMillis` (0; pg-pool also applies it to
  waiting for a busy pool); `AsyncConnectionPool` `min_size`, `max_size`, `timeout` (30 s), `open`.

Docs-checked, not run (PgBouncer is not installed here):

- Pool modes, the transaction-mode feature table, `server_reset_query` (`DISCARD ALL`)
  and `server_reset_query_always` (0); single-threaded, `so_reuseport` (config docs).
- Prepared statements: the changelog says protocol-level named prepared
  statements arrived in 1.21.0, and 1.24.0 set `max_prepared_statements` to 200
  by default; the features page footnote still says it must be made non-zero.
  Check the version you run.

Not checked:

- The latency added by a pooler hop.
- The features attributed to Odyssey, PgCat, pgpool-II and RDS Proxy, named only
  as examples, were not checked this session.
- The history in "Why it exists" is from memory.

Candidate for `practiced`: the section build, causing pool exhaustion on purpose
and reading its symptoms.

## Sources

- [PostgreSQL 18 — Connections and authentication (`max_connections`)](https://www.postgresql.org/docs/18/runtime-config-connection.html)
- [PostgreSQL 18 — `pg_stat_activity`](https://www.postgresql.org/docs/18/monitoring-stats.html)
- [PgBouncer — Features (pool modes, SQL feature map)](https://www.pgbouncer.org/features.html)
- [PgBouncer — Configuration](https://www.pgbouncer.org/config.html)
- [PgBouncer — Changelog](https://www.pgbouncer.org/changelog.html)
- [node-postgres — Pool](https://node-postgres.com/apis/pool)
- [psycopg — Connection pools](https://www.psycopg.org/psycopg3/docs/advanced/pool.html)
- [Little, "A proof for the queuing formula L = λW", Operations Research, 1961](https://doi.org/10.1287/opre.9.3.383)
