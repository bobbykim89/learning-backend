---
title: Idempotency keys and exactly-once request handling
phase: 02-data
section: modeling-patterns
status: learning
updated: 2026-12-17
---

## What it is

An idempotency key is a value the client generates once per logical operation
("place this order") and sends with every attempt at it. The server records the
key with the first attempt's outcome and answers later attempts with it instead of
doing the work again, so a retry after a timeout cannot create a second order.

This topic is the storage side: a table of keys, scoped to the client that chose
them (the primary key is `(client_id, key)`), each with a fingerprint of the
request so a key reused for a *different* request is caught, the stored response,
and a timestamp for expiry. What a retry sees while the first attempt is still
running depends on the design:

- **One transaction.** Claim the key, do the work and store the response in one
  transaction. A retry's claim waits on the key's unique index.
- **Claim, then work.** Commit the claim, do the work (often calls to other
  systems), then store the response. A retry finds no response: "in progress".

Both build on `INSERT … ON CONFLICT DO NOTHING RETURNING`
([Upserts and bulk operations](../relational-fundamentals/upserts-and-bulk-operations.md)).
The HTTP contract is [Phase 5 — Idempotency for unsafe methods](../../05-api-design/api-idempotency.md);
message deduplication is [Phase 6 — Idempotent consumers](../../06-async-and-distributed/idempotent-consumers.md).

## Why it exists (what came before)

A client whose request times out cannot tell whether it committed
([ACID](../transactions-and-concurrency/acid.md)): a retry risks a duplicate, no
retry risks losing the operation. Servers used to deduplicate on business data
(same customer and amount within a minute), which rejects real repeat purchases.
Payment APIs, Stripe's most visibly, made the client-supplied key common; an IETF
draft now specifies the header. History from memory, except the draft.

## Smallest example

PostgreSQL 18.7, one fresh database:

```sql
CREATE TABLE orders (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, client_id bigint NOT NULL,
                     sku text NOT NULL, quantity int NOT NULL CHECK (quantity > 0));
CREATE TABLE idempotency_keys (client_id bigint NOT NULL, key text NOT NULL, request_hash bytea NOT NULL,
  response_code int, response_body jsonb,   -- null until the request has finished
  claimed_at timestamptz NOT NULL DEFAULT now(), PRIMARY KEY (client_id, key));
```

**One transaction.** Two sessions at read committed, in this order; S2 is the
client's retry, sent while S1 is still working:

```sql
-- S1
BEGIN;
INSERT INTO idempotency_keys (client_id, key, request_hash)
VALUES (7, 'k1', sha256('{"sku": "A1", "quantity": 2}'::bytea))
ON CONFLICT (client_id, key) DO NOTHING RETURNING 1;               -- 1 row: S1 owns the key
INSERT INTO orders (client_id, sku, quantity) VALUES (7, 'A1', 2) RETURNING id;   -- 1
-- S2: BEGIN, then the same INSERT … ON CONFLICT: it waits (wait_event transactionid)
-- S1
UPDATE idempotency_keys SET response_code = 201, response_body = '{"order_id": 1}'
WHERE client_id = 7 AND key = 'k1';
COMMIT;
-- S2: its INSERT returns 0 rows, then
SELECT request_hash = sha256('{"sku": "A1", "quantity": 2}'::bytea) AS same_request, response_code,
       response_body FROM idempotency_keys WHERE client_id = 7 AND key = 'k1';
--  t | 201 | {"order_id": 1}
COMMIT;
```

The same interleaving with one change, each run from the start:

- **S1 rolls back** after inserting the key: the key goes too; S2's insert
  returned 1 row and S2 created the order.
- **S2 sends a different body** (`"quantity": 5`): it waited, then read
  `same_request = f`. The draft's answer is a 422.
- **S2 at repeatable read** failed with `40001` when S1 committed.
- **S2 with `SET LOCAL lock_timeout = '200ms'`** failed with `55P03` after 200 ms,
  which the handler can answer with "in progress".

**Claim, then work.** The claim commits on its own, so a retry does not wait:

```sql
INSERT INTO idempotency_keys (client_id, key, request_hash)
VALUES (7, 'k2', sha256('{"sku": "B2", "quantity": 1}'::bytea))
ON CONFLICT (client_id, key) DO NOTHING RETURNING claimed_at::text AS lease \gset
-- 1 row, committed; psql's \gset keeps the lease in :lease. A retry's INSERT: 0 rows at once, then
SELECT request_hash = sha256('{"sku": "B2", "quantity": 1}'::bytea) AS same_request, response_code
FROM idempotency_keys WHERE client_id = 7 AND key = 'k2';   -- t, null: in progress (f: key reused)
-- if the owner died, a retry of the same request may take the key over:
UPDATE idempotency_keys SET claimed_at = now() WHERE client_id = 7 AND key = 'k2'
  AND request_hash = sha256('{"sku": "B2", "quantity": 1}'::bytea)
  AND response_code IS NULL AND claimed_at < now() - interval '1 minute'
RETURNING claimed_at::text;                   -- 0 rows now; 1 row once the claim is a minute old
-- whoever holds the claim: the work's writes and a fenced store, in one transaction
BEGIN;
INSERT INTO orders (client_id, sku, quantity) VALUES (7, 'B2', 1);
UPDATE idempotency_keys SET response_code = 201, response_body = jsonb_build_object('order_id', currval('orders_id_seq'))
WHERE client_id = 7 AND key = 'k2' AND claimed_at = :'lease';   -- 1 row here; 0 rows: ROLLBACK
COMMIT;
```

The draft's answer to "in progress" is a 409, and to a reused key a 422. The
claim's `claimed_at` is a [lease](../../06-async-and-distributed/distributed-locks.md), the owner's right to finish, which a takeover
ends by replacing it. It travels as text: node-postgres turns a `timestamptz` into
a JS `Date`, which keeps milliseconds, and a fence on that `Date` updated 0 rows
for the rightful owner (psycopg keeps microseconds). Two sessions in this order,
the owner's claim inserted two minutes old: the owner began and inserted order 1;
a retry with another body took over 0 rows; one with the same body took over and
committed order 2; the owner's fenced store updated 0 rows, it rolled back, and
the key replays order 2. An owner that committed its order before the store left
two orders. Of two racing takeovers, the second waited for the first's commit and
updated 0 rows. What an owner did outside the database stays done. Expiry is a
scheduled `DELETE … WHERE claimed_at < now() - interval '24 hours'`, with an index
on `claimed_at` once the table is large.

The one-transaction design in Python, with psycopg 3:

```python
import hashlib
import json
from typing import Any

import psycopg
from psycopg.types.json import Jsonb

class KeyReused(Exception):
    pass

def create_order(conn: psycopg.Connection, client_id: int, key: str, body: bytes) -> tuple[int, Any]:
    fingerprint = hashlib.sha256(body).digest()
    with conn.transaction():
        claimed = conn.execute(
            "INSERT INTO idempotency_keys (client_id, key, request_hash) VALUES (%s, %s, %s)"
            " ON CONFLICT (client_id, key) DO NOTHING RETURNING 1", (client_id, key, fingerprint),
        ).fetchone()
        if claimed is None:
            stored = conn.execute(
                "SELECT request_hash, response_code, response_body FROM idempotency_keys"
                " WHERE client_id = %s AND key = %s", (client_id, key),
            ).fetchone()
            assert stored is not None
            if stored[0] != fingerprint:
                raise KeyReused(key)
            return stored[1], stored[2]
        order = json.loads(body)
        created = conn.execute(
            "INSERT INTO orders (client_id, sku, quantity) VALUES (%s, %s, %s) RETURNING id",
            (client_id, order["sku"], order["quantity"]),
        ).fetchone()
        assert created is not None
        response = {"order_id": created[0]}
        conn.execute("UPDATE idempotency_keys SET response_code = 201, response_body = %s"
                     " WHERE client_id = %s AND key = %s", (Jsonb(response), client_id, key))
    return 201, response
```

TypeScript, with node-postgres:

```typescript
import { createHash } from "node:crypto";
import pg from "pg";

export class KeyReused extends Error {}
export interface Reply { status: number; body: unknown }
interface StoredKey { request_hash: Buffer; response_code: number; response_body: unknown }

export async function inTransaction<T>(pool: pg.Pool, work: (client: pg.PoolClient) => Promise<T>): Promise<T> {
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    const result = await work(client);
    await client.query("COMMIT");
    return result;
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
}

export function createOrder(pool: pg.Pool, clientId: string, key: string, body: Buffer): Promise<Reply> {
  const fingerprint = createHash("sha256").update(body).digest();
  return inTransaction(pool, async (client) => {
    const claimed = await client.query(
      `INSERT INTO idempotency_keys (client_id, key, request_hash) VALUES ($1, $2, $3)
       ON CONFLICT (client_id, key) DO NOTHING RETURNING 1`, [clientId, key, fingerprint]);
    if (claimed.rowCount === 0) {
      const { rows: [stored] } = await client.query<StoredKey>(
        `SELECT request_hash, response_code, response_body FROM idempotency_keys
         WHERE client_id = $1 AND key = $2`, [clientId, key]);
      if (!stored.request_hash.equals(fingerprint)) throw new KeyReused(key);
      return { status: stored.response_code, body: stored.response_body };
    }
    const order = JSON.parse(body.toString()) as { sku: string; quantity: number };
    const { rows: [created] } = await client.query<{ id: string }>(
      "INSERT INTO orders (client_id, sku, quantity) VALUES ($1, $2, $3) RETURNING id",
      [clientId, order.sku, order.quantity]);
    const reply = { status: 201, body: { order_id: created.id } };
    await client.query(`UPDATE idempotency_keys SET response_code = 201, response_body = $1
                        WHERE client_id = $2 AND key = $3`, [reply.body, clientId, key]);
    return reply;
  });
}
```

Twenty concurrent calls with one key, in each runtime, pools of 20 and of 10: one
order and twenty identical replies every time; in a separate Node run (pool of 20,
20 repetitions) a monitor saw up to 19 sessions waiting on `transactionid` at
once. A different body raised `KeyReused`, and so did the same JSON with its keys
reordered, since the fingerprint hashes the bytes. The stored `order_id` is a
number from Python and a string from TypeScript.

**What "exactly once" can mean.** The writes in the key's transaction happen at
most once per key, and retries within the retention period get the first response.
Nothing else is covered. A handler variant that sent a confirmation email after
inserting the order, then crashed before `COMMIT`: the retry sent another, so the
customer got one email for order 1, rolled back, and one for order 2. Sent after
commit, the email is lost if the process dies in between. To send it at least
once, and only for committed orders, write it to an outbox in the same transaction
for a relay to send ([Phase 6 — Transactional outbox](../../06-async-and-distributed/transactional-outbox.md),
[Phase 6 — Delivery semantics](../../06-async-and-distributed/delivery-semantics.md)).

### Find the bug

A shorter handler that avoids a transaction for replays. Same tables,
`KeyReused`, `Reply`, `StoredKey` and `inTransaction`:

```typescript
export async function createOrder(pool: pg.Pool, clientId: string, key: string, body: Buffer): Promise<Reply> {
  const fingerprint = createHash("sha256").update(body).digest();
  const { rows: [stored] } = await pool.query<StoredKey>(
    "SELECT request_hash, response_code, response_body FROM idempotency_keys WHERE client_id = $1 AND key = $2",
    [clientId, key]);
  if (stored) {
    if (!stored.request_hash.equals(fingerprint)) throw new KeyReused(key);
    return { status: stored.response_code, body: stored.response_body };
  }
  const order = JSON.parse(body.toString()) as { sku: string; quantity: number };
  return inTransaction(pool, async (client) => {
    const { rows: [created] } = await client.query<{ id: string }>(
      "INSERT INTO orders (client_id, sku, quantity) VALUES ($1, $2, $3) RETURNING id",
      [clientId, order.sku, order.quantity]);
    const reply = { status: 201, body: { order_id: created.id } };
    await client.query(
      `INSERT INTO idempotency_keys (client_id, key, request_hash, response_code, response_body)
       VALUES ($1, $2, $3, 201, $4) ON CONFLICT (client_id, key) DO NOTHING`,
      [clientId, key, fingerprint, reply.body]);
    return reply;
  });
}
```

<details><summary>Answer</summary>

It checks, then acts. A retry that arrives while the first attempt is running
finds no key, because the first has not committed, and creates its own order; the
key insert, written last, does nothing. In repeated runs of twenty concurrent
calls (node-postgres 8.23.1, pools of 20 and 10), every run created 20 orders,
except the first on a fresh pool, while its connections were opening: 1 to 15. A
test that sends a request and then its retry passes. Without `ON CONFLICT DO
NOTHING`: one order per run, and up to 19 calls failed with `23505`, a 500 for a
request that succeeded.

Fix: claim the key first, inside the transaction, so the unique index makes a
concurrent retry wait for the outcome, and store the reply by updating the
claimed row. With `createOrder` above, every run created one order. Its changed start:

```typescript
  return inTransaction(pool, async (client) => {
    const claimed = await client.query(
      `INSERT INTO idempotency_keys (client_id, key, request_hash) VALUES ($1, $2, $3)
       ON CONFLICT (client_id, key) DO NOTHING RETURNING 1`, [clientId, key, fingerprint]);
    if (claimed.rowCount === 0) { /* the lookup and replay, moved here, on client */ }
    // insert the order, then UPDATE idempotency_keys SET response_code = 201, …
```

</details>

## Tradeoffs & when it's wrong

**The case for one transaction.** The database coordinates: a retry waits and
replays, a failed attempt leaves no key, and no in-progress state needs expiring.
**Against:** the guarantee stops at the first call to another system. A waiting
retry holds a pooled connection, the transaction lasts as long as the request
([Long transactions](../transactions-and-concurrency/long-transactions.md),
[Transaction scope](../transactions-and-concurrency/transaction-scope.md)), and
at repeatable read the waiting retry fails with `40001`. A failure rolls the key
back, so a retry runs again, unless the handler stores the error (below).

**The case for claim, then work.** A request that calls a payment provider should
not hold a transaction across the call. The claim commits first, retries get "in
progress" at once, and progress can be recorded step by step. **Against:** a claim
with no response is a slow request or a dead one, and the table cannot tell which.
Taking over runs the work twice if the owner was merely slow; never taking over
strands the key. Each downstream call needs its own key, or a takeover repeats it.

**The case for a unique business key instead.** If the operation carries a
client-chosen identity, `UNIQUE (client_id, client_order_ref)` on `orders` needs
no second table: a retry's insert conflicts (`INSERT 0 0`) and the handler reads
the existing order. **Against:** only where each operation creates one such row;
no stored response, and no changed-body check unless the handler compares fields.

Recommendation, given those cases: a unique business key where one exists; one
transaction when every effect is in this database and requests are short;
claim-then-work, with a lease, a fenced store committed with the work's writes,
and downstream keys, when the request calls other systems.

### What would change the answer

- **Are all of the request's effects writes to this database?** Then one
  transaction gives one outcome per key. If it charges a card or sends mail:
  claim-then-work, an outbox, and keys on the downstream calls.
- **How long does the work take?** Milliseconds: let a retry wait on the index.
  Seconds or more: claim-then-work or a short `lock_timeout`, so retries get a 409.
- **Does each operation create one row the client names** (an order reference)?
  Then a unique constraint on that row is the key; otherwise a key table.
- **How long can a client keep retrying** (an offline mobile queue)? Retention must
  outlast it, or a late retry is a new request; for retries within seconds, a day is generous.
- **Should a retry of a failed request run again, or get the same error?** Again:
  let the key roll back with the failure. Same error: `SAVEPOINT` after the claim,
  `ROLLBACK TO SAVEPOINT` when the work fails, store the error, commit. A retry
  waiting on the claim then replayed the stored 422 here, in one transaction.

## Failure modes & operational cost

- **Check, then insert**: duplicates under concurrent retries only (Find the bug).
- **Keys not scoped to the client**: one client's key returns another's response, a data leak.
- **No fingerprint** replays an unrelated response. **Hashing raw bytes**, the
  choice here, rejects a client that re-serializes the body between attempts;
  hashing a canonical form accepts it. Hashing per-attempt headers rejects all.
- **Side effects outside the transaction**, sent twice or never.
- **Takeover age** too long strands keys; too short runs slow requests twice.
- **Expiry shorter than the retry window**: the late retry creates a second order.

Running cost: a row per request with its response body, an insert and an update per
request, a purge job and its index, and pool connections held by waiting retries.

## Open questions / to verify

Checked in this session on PostgreSQL 18.7 (scratch cluster, default settings,
read committed unless stated):

- Every SQL block in order; the interleavings via psycopg 3.3.10, one connection per session: wait on `transactionid` then replay, rollback then claim, different body, repeatable read `40001`, `lock_timeout` `55P03`.
- Claim-then-work: the retry's 0 rows and null response; the takeover at two minutes; two racing takeovers (one waited, then 0 rows); the business-key alternative (`INSERT 0 0`). Re-run on a second fresh cluster, two psycopg sessions in a fixed order: a different-body takeover (0 rows) and a same-body one; the owner's fenced store (0 rows), rollback, one order; with the owner's order committed first, two; with the owner storing first, the takeover waited, then 0 rows. Third fresh cluster: the claim-then-work block verbatim in psql (fenced store 1 row); in node-postgres 8.23.1, a fence on the returned `Date` updated 0 rows (stored `…44.573464-07`, got `…44.573Z`), the `::text` lease 1 row, and after a takeover the owner's 0 rows, one order; in psycopg, the `::text` lease the same.
- The savepoint variant: a `quantity` of 0 failed the check, `ROLLBACK TO SAVEPOINT`, 422 stored and committed; the waiting retry's claim returned 0 rows and read the 422; no order.
- `create_order` (`mypy --strict`, Python 3.13, psycopg_pool 3.3.4 for the concurrent test) and `createOrder` (TypeScript 7.0.2 `--strict`, Node 24, node-postgres 8.23.1): 20 concurrent calls, pools of 20 and 10; `KeyReused`; the sequential retry.
- The Find the bug and its fix, counts as stated; without `ON CONFLICT`, up to 19 × `23505` per run; reordered JSON keys raising `KeyReused`.
- The email case, with a Python list standing in for the mail API.
- 409 and 422 as written in draft-ietf-httpapi-idempotency-key-header-09.

Not checked:

- Whether the draft's codes change before publication; Stripe's behaviour and retention.
- How a pooler in transaction mode (PgBouncer) affects the waiting retry; the history in "Why it exists".

Candidate for `practiced`: the section build's order endpoint, with the 20-call test kept.

## Sources

- [IETF draft — The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- [PostgreSQL 18 — `INSERT` (`ON CONFLICT`)](https://www.postgresql.org/docs/18/sql-insert.html)
- [PostgreSQL 18 — Transaction isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
- [PostgreSQL 18 — Client connection defaults (`lock_timeout`)](https://www.postgresql.org/docs/18/runtime-config-client.html)
- [Brandur Leach — Implementing Stripe-like idempotency keys in Postgres](https://brandur.org/idempotency-keys)
