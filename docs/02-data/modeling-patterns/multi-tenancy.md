---
title: "Multi-tenancy: shared schema vs schema-per-tenant vs DB-per-tenant, and row-level security"
phase: 02-data
section: modeling-patterns
status: learning
updated: 2026-12-17
---

## What it is

A multi-tenant application serves many customers (tenants) from one deployment,
and each tenant may see only its own rows. The boundary between tenants can sit in
three places:

| | Shared schema | Schema per tenant | Database per tenant |
|---|---|---|---|
| Layout | one set of tables, a `tenant_id` column in each | the same tables repeated in schema `tenant_42` | the same tables in database `tenant_42` |
| What scopes a query | a predicate on every query | `search_path` or qualified names | which connection is used |
| Migrations | run once | run once per schema | run once per database |
| Connections | one pool | one pool, `search_path` set per use | at least one pool per database |
| Delete or export one tenant | a `DELETE` in every table | `DROP SCHEMA` / dump one schema | drop / dump one database |
| Query across tenants | a plain query | a `UNION` over schemas | another system (a warehouse) |

**Row-level security (RLS)** makes the shared-schema predicate the database's job.
Once a table has `ENABLE ROW LEVEL SECURITY`, a policy decides which rows each
command may touch: `USING` filters the rows a query reads, updates or deletes,
and `WITH CHECK` rejects rows an `INSERT` or `UPDATE` would write. With RLS
enabled and no policy, no row is visible or writable; two permissive policies (the
default kind) combine with `OR`.

RLS does not apply to everyone. Per the docs, and checked below: **superusers**
and **roles with `BYPASSRLS`** always bypass it; **the table owner** bypasses it
unless the table also has `FORCE ROW LEVEL SECURITY`, which changes nothing for
the other two. **Views and `SECURITY DEFINER` functions** run their query with
their owner's rights, so a view bypasses the policy if its owner would, unless it
is created `WITH (security_invoker = true)`.

**The tenant context.** A policy cannot see the application's user, so the
application tells the database which tenant a unit of work belongs to, usually
through a custom setting that the policy reads with `current_setting('app.tenant_id',
true)`. The second argument, `missing_ok`, returns null instead of an error when
the setting was never set. `set_config(name, value, is_local)` writes the setting:
with `is_local` true it lasts until the current transaction ends (the same as `SET
LOCAL`); with false, until the session ends or it is reset (the same as `SET`).
`SET` takes no bind parameter, which is why drivers use `set_config`
([Raw SQL, safely](../orms-and-access-layers/raw-sql-safely.md)).

Where authorization is enforced in general (middleware, service layer, database)
is [Phase 3 — Enforcement points](../../03-security/authorization/enforcement-points.md).
Noisy neighbours and fair sharing of one database are [Phase 10 — Noisy neighbors,
per-tenant isolation, fairness](../../10-scaling/tenant-isolation-and-fairness.md).

## Why it exists (what came before)

Hosted software was first installed once per customer, a database each. Software
as a service made that copy the main cost, so tenants moved into shared tables and
isolation into application code, as a `WHERE tenant_id = ?` every query had to
remember. Row-level security moves the predicate into the database. This history
is from memory.

## Smallest example

PostgreSQL 18.7, one fresh database, run as a superuser. Three roles: `owner` owns
the tables and runs migrations; `app` is what the service connects as;
`reporting` reads across tenants.

```sql
CREATE ROLE owner LOGIN;
CREATE ROLE app LOGIN;
CREATE ROLE reporting LOGIN BYPASSRLS;
GRANT CREATE ON SCHEMA public TO owner;
SET ROLE owner;
CREATE TABLE tenants (id bigint PRIMARY KEY, name text NOT NULL);
CREATE TABLE invoices (
  id        bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  tenant_id bigint NOT NULL REFERENCES tenants,
  number    text   NOT NULL,
  total     numeric(12,2) NOT NULL,
  UNIQUE (tenant_id, number)
);
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON invoices
  USING      (tenant_id = nullif(current_setting('app.tenant_id', true), '')::bigint)
  WITH CHECK (tenant_id = nullif(current_setting('app.tenant_id', true), '')::bigint);
GRANT SELECT, INSERT, UPDATE, DELETE ON invoices TO app;
GRANT SELECT ON tenants TO app;
GRANT SELECT ON invoices, tenants TO reporting;
INSERT INTO tenants VALUES (1, 'Acme'), (2, 'Globex');
INSERT INTO invoices (tenant_id, number, total) VALUES (1, 'A-1', 100), (1, 'A-2', 250), (2, 'G-1', 990);
RESET ROLE;
```

The owner's insert of both tenants' rows succeeded: RLS was enabled, but not
forced. As `app`, in a new session (`SET ROLE` stands in for logging in):

```sql
SET ROLE app;
SELECT count(*) FROM invoices;                           -- 0: no tenant set, setting is null
BEGIN;
SELECT set_config('app.tenant_id', '1', true);
SELECT number FROM invoices ORDER BY number;              -- A-1, A-2
INSERT INTO invoices (tenant_id, number, total) VALUES (2, 'G-2', 5);
-- ERROR:  new row violates row-level security policy for table "invoices"
ROLLBACK;
SELECT current_setting('app.tenant_id', true) = '';      -- true: '' now, not null
SELECT count(*) FROM invoices;                           -- 0
SET app.tenant_id = '2';
BEGIN;
SELECT set_config('app.tenant_id', '1', true);
SELECT number FROM invoices ORDER BY number;              -- A-1, A-2
COMMIT;
SELECT number FROM invoices ORDER BY number;              -- G-1: back to the session value
RESET app.tenant_id;
RESET ROLE;
```

A missing tenant is the case to design for. `current_setting('app.tenant_id',
true)` returned null on a connection that never set it, and `''` once a transaction
had set it locally. `nullif` maps both to null, which matches nothing. Without
`nullif`, the policy failed after the first transaction with `invalid input syntax
for type bigint: ""`; without `missing_ok`, on a fresh connection with
`unrecognized configuration parameter "app.tenant_id"`.

Who bypasses the policy, before and after `FORCE`:

```sql
SET ROLE owner;     SELECT row_security_active('invoices'), count(*) FROM invoices; RESET ROLE; -- f, 3
SET ROLE reporting; SELECT row_security_active('invoices'), count(*) FROM invoices; RESET ROLE; -- f, 3
SELECT row_security_active('invoices'), count(*) FROM invoices;                                -- f, 3 (superuser)
ALTER TABLE invoices FORCE ROW LEVEL SECURITY;
SET ROLE owner;     SELECT row_security_active('invoices'), count(*) FROM invoices; RESET ROLE; -- t, 0
SET ROLE reporting; SELECT row_security_active('invoices'), count(*) FROM invoices; RESET ROLE; -- f, 3
SELECT row_security_active('invoices'), count(*) FROM invoices;                                -- f, 3 (superuser)
```

Views and functions, with `FORCE` on, as `app` with tenant 1 set:

```sql
SET ROLE owner;
CREATE VIEW invoice_totals AS SELECT tenant_id, sum(total) AS total FROM invoices GROUP BY tenant_id;
GRANT SELECT ON invoice_totals TO app;
RESET ROLE;
CREATE VIEW invoice_totals_su AS SELECT tenant_id, sum(total) AS total FROM invoices GROUP BY tenant_id;
CREATE VIEW invoice_totals_inv WITH (security_invoker = true) AS
  SELECT tenant_id, sum(total) AS total FROM invoices GROUP BY tenant_id;
CREATE FUNCTION invoice_count() RETURNS bigint LANGUAGE sql SECURITY DEFINER AS 'SELECT count(*) FROM invoices';
GRANT SELECT ON invoice_totals_su, invoice_totals_inv TO app;
SET ROLE app;
BEGIN;
SELECT set_config('app.tenant_id', '1', true);
SELECT * FROM invoice_totals;       -- tenant 1 only: owner, and FORCE is on
SELECT * FROM invoice_totals_su;    -- tenants 1 and 2: owned by the superuser
SELECT * FROM invoice_totals_inv;   -- tenant 1 only: checked as app
SELECT invoice_count();             -- 3: runs as the superuser that created it
COMMIT;
RESET ROLE;
```

With `FORCE` turned off again, `invoice_totals` returned both tenants too.

The service can refuse to start when the policy would not apply to it:
`row_security_active` is false for a superuser, a `BYPASSRLS` role, an owner
without `FORCE`, and a table without RLS. Python, with psycopg 3:

```python
import psycopg

TENANT_TABLES = ["invoices"]


def check_rls_applies(conn: psycopg.Connection) -> None:
    rows = conn.execute(
        "SELECT current_user, t FROM unnest(%s::text[]) AS t WHERE NOT row_security_active(t::regclass)",
        (TENANT_TABLES,),
    ).fetchall()
    conn.rollback()
    if rows:
        raise RuntimeError(f"row-level security does not apply to {rows[0][0]} on {[r[1] for r in rows]}")
```

TypeScript, with node-postgres:

```typescript
import pg from "pg";

const TENANT_TABLES = ["invoices"];

export async function checkRlsApplies(client: pg.ClientBase): Promise<void> {
  const { rows } = await client.query<{ who: string; t: string }>(
    "SELECT current_user AS who, t FROM unnest($1::text[]) AS t WHERE NOT row_security_active(t::regclass)",
    [TENANT_TABLES],
  );
  if (rows.length > 0) {
    throw new Error(`row-level security does not apply to ${rows[0].who} on ${rows.map((r) => r.t).join(", ")}`);
  }
}
```

Both passed as `app`, and refused `reporting` and the superuser. They refused
`owner` while `FORCE` was off and passed it once `FORCE` was on.

### Find the bug

Every route handler that touches tenant data runs its queries through this helper,
as in `withTenant(pool, "1", (db) => db.query("SELECT number FROM invoices"))`.
The service connects as `app`, and `FORCE` is on.

```typescript
import pg from "pg";

export async function withTenant<T>(
  pool: pg.Pool,
  tenantId: string,
  work: (db: pg.PoolClient) => Promise<T>,
): Promise<T> {
  const client = await pool.connect();
  try {
    await client.query("SELECT set_config('app.tenant_id', $1, false)", [tenantId]);
    return await work(client);
  } finally {
    client.release();
  }
}
```

<details><summary>Answer</summary>

The setting is session-scoped, and a pooled connection's session outlives the
request. `client.release()` returns the connection with `app.tenant_id` still
set, and the next code to borrow it runs as that tenant. Every borrower that goes
through `withTenant` overwrites it first, so tests of the handlers pass. Any
borrower that does not, such as a `pool.query` in a job, a health check, or a
library sharing the pool, sees the previous tenant's rows instead of none.

With node-postgres 8.23.1 and `max: 2`, after that handler ran for tenant 1 and
then tenant 2, a plain `pool.query("SELECT number FROM invoices")` returned `G-1`,
tenant 2's invoice: all three had run on the same pooled connection. psycopg_pool
3.3.4 behaved the same: the next borrower of the same backend saw tenant 1's rows,
and `current_setting` still returned `'1'`.

Fix: scope the setting to a transaction, and end the transaction on every path.

```typescript
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    await client.query("SELECT set_config('app.tenant_id', $1, true)", [tenantId]);
    const result = await work(client);
    await client.query("COMMIT");
    return result;
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
```

With it, both tenants got their own rows, and the plain `pool.query`, and each
connection borrowed afterwards, saw none. As a second line of defence,
psycopg_pool's `reset` callback can clean a connection on return: one that ran
`RESET ALL` and committed left the next borrower with `''` and no rows.

</details>

## Tradeoffs & when it's wrong

**The case for a shared schema.** One schema, one migration, one pool; a
cross-tenant report is a query, and thousands of small tenants cost little each.
Against: isolation is a predicate, so one missing `WHERE` or one role that bypasses
the policy exposes every tenant; a large tenant shares its neighbours' caches,
locks and vacuum; deleting a tenant touches every table.

**The case for a schema per tenant.** Names isolate tenants without a predicate,
and a tenant is dumped, restored or dropped alone. Against: every migration runs
once per schema and can stop halfway, leaving tenants on two schema versions;
`search_path` is connection state, scoped exactly like `app.tenant_id`; the
catalog grows with tenants × tables.

**The case for a database per tenant.** No predicate to forget; per-tenant
backups, versions, keys and regions; a noisy tenant can be moved. Against:
migrations, monitoring and upgrades × N, and a pool per database in every process.
200 tenants with a pool of 2 is 400 connections per process, against the budget in
[Connection pooling](../performance/connection-pooling.md).

**RLS, for and against.** For: the policy holds for every query as `app`,
including ones written later and raw SQL. On 200,000 rows across 1,000 tenants
with a unique index on `(tenant_id, number)`, its predicate became the index
condition. Against: it protects only roles it applies to; views and definer
functions need care; a missing tenant gives empty results, not an error; and every
transaction must set the tenant. It backs up a `tenant_id` filter in application
code; it does not replace it.

Recommendation, given those cases: a shared schema with `tenant_id` on every
tenant-owned table, leading every index, enforced by RLS with `FORCE`. The
service connects as a role that is neither the owner nor `BYPASSRLS`, checked at
startup. The tenant is set per transaction. Give a database of its own to the few
tenants whose contract, region or size requires it.

### What would change the answer

- **Does a contract, regulator or customer require separate storage, its own
  keys, or a region?** Then those tenants get their own database, or server. If
  not, a shared schema carries them at the lowest cost.
- **Are there thousands of tenants, most of them small?** Then a shared schema:
  per-tenant schemas and databases multiply migrations and connections. With tens
  of large tenants, or one tenant carrying much of the load, a database each
  becomes affordable (fair sharing until then is Phase 10).
- **Must one tenant be restored, exported or deleted alone, routinely?** Then a
  schema or a database per tenant makes it one command. In a shared schema it is
  a `DELETE` or `COPY` per table.
- **Do staff or reports query across tenants routinely?** Then that favours a
  shared schema, read through a separate `BYPASSRLS` role; across databases it
  needs a warehouse first. If rarely, separate databases lose little here.
- **Do connections pass between tenants** (a shared pool, a transaction-mode
  pooler)? Then the tenant must be set per transaction. A connection pinned to one
  tenant, as with a pool per tenant database, can hold it for the session.

## Failure modes & operational cost

- **A role that bypasses the policy.** The service connected as the owner (the
  migration role), a superuser, or a `BYPASSRLS` role sees every tenant, with no
  error. `FORCE` covers only the owner.
- **Views and definer functions** created by a superuser, or by an owner without
  `FORCE` (a migration run as either), return every tenant.
- **A missing tenant looks like an empty account**: "no invoices", not an error.
  Assert in the application that the tenant is set.
- **Constraints see every tenant**, which the docs call a covert channel. With a
  globally unique `email` under this kind of policy, inserting tenant 1's address
  as tenant 2 failed with `duplicate key value violates unique constraint`: no key
  value in the error, but proof the address exists. Scope uniques with `tenant_id`.

Running cost: `tenant_id` on every table and index, a policy per table, a checked
role setup, and outside a shared schema, every operation times the tenant count.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings):

- Every SQL block in order, with the results shown; default deny and two permissive policies combining with `OR`.
- Null versus `''` from `current_setting(…, true)`; both errors without `nullif` or `missing_ok`; `set_config('search_path', …, true)` reverting at commit; the duplicate-key error across tenants.
- Index use by the policy predicate: 200,000 rows, 1,000 tenants, bitmap index scan on `(tenant_id, number)`.
- The startup check, psycopg 3.3.10 (`mypy --strict`) and node-postgres 8.23.1 (TypeScript 7.0.2 `--strict`, Node 24), as four roles.
- The Find the bug and its fix with node-postgres 8.23.1 `pg.Pool`; the same leak with psycopg_pool 3.3.4, and its `reset` callback.

Not checked:

- PgBouncer is not installed here, so its transaction mode was not run. Its docs
  list `SET` as unsupported there, and its reset query does not run there by
  default ([Connection pooling](../performance/connection-pooling.md)).
- Policy performance with functions or operators that are not `LEAKPROOF`.
- Catalog size and planning cost with thousands of schemas.
- Which PostgreSQL version introduced RLS, `FORCE` and `security_invoker`.

Candidate for `practiced`: two tenants under concurrent load, failing if any response
holds the other's rows, with the session-scoped helper and then the fix.

## Sources

- [PostgreSQL 18 — Row security policies](https://www.postgresql.org/docs/18/ddl-rowsecurity.html)
- [PostgreSQL 18 — `CREATE VIEW` (`security_invoker`)](https://www.postgresql.org/docs/18/sql-createview.html)
- [PostgreSQL 18 — `set_config` and `current_setting`](https://www.postgresql.org/docs/18/functions-admin.html#FUNCTIONS-ADMIN-SET)
- [PostgreSQL 18 — `row_security_active`](https://www.postgresql.org/docs/18/functions-info.html)
- [node-postgres — Pool](https://node-postgres.com/apis/pool)
- [psycopg — Connection pools](https://www.psycopg.org/psycopg3/docs/advanced/pool.html)
- [PgBouncer — Features (SQL feature map for pooling modes)](https://www.pgbouncer.org/features.html)
- [Microsoft — Multi-tenant SaaS database tenancy patterns](https://learn.microsoft.com/en-us/azure/azure-sql/database/saas-tenancy-app-design-patterns)
