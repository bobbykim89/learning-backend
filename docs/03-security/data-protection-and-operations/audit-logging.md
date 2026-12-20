---
title: "Audit logging: what to record, tamper-resistance, retention"
phase: 03-security
section: data-protection-and-operations
status: learning
updated: 2026-12-20
---

## What it is

An **audit record**, in this book, is a row saying who did or tried to do what, to which target, in
which tenant, when, from where and with what outcome, written for people investigating later and
protected against change by the system it describes. It is accounting in the sense of
[Authentication vs authorization vs accounting](../foundations/authn-authz-accounting.md). An
operational log is for running the service and may be sampled or dropped
([Phase 7 — Structured logging, correlation/request IDs, log levels, sampling, cost control](../../07-reliability-and-operations/logging-in-production.md));
a history table keeps versions of data ([Phase 2 — Audit trails, history tables, temporal/bitemporal data](../../02-data/modeling-patterns/audit-trails-and-temporal-data.md)).

**What to record:** every state-changing request, allowed or denied; failed sign-ins, and the first
throttled attempt per limit key and window (the counters in
[Rate limiting](rate-limiting-as-security.md) hold the rest); people reading Confidential data
(support opening a user's address); changes to roles, keys and retention; and reads of the audit log
itself. OWASP's Logging Cheat Sheet (read 2026-12-20): "All access to the logs must be recorded and
monitored". **What not to record:** secrets, tokens, request bodies, email addresses, names or free
text. The actor comes from the authenticated principal, never from the request body.

**The content service's audit record**, fixed for this section:

```sql
CREATE TABLE audit_actors (            -- the only link from a pseudonym to a user
  user_id   bigint PRIMARY KEY,
  actor_ref uuid NOT NULL UNIQUE DEFAULT gen_random_uuid());
CREATE TABLE audit_events (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  occurred_at  timestamptz NOT NULL,   -- set by the service, whole milliseconds
  tenant_id    bigint NOT NULL,
  actor_ref    uuid,                   -- who acted; NULL if no one had authenticated
  on_behalf_of uuid,                   -- the user an operator or a job acted for
  action       text NOT NULL,          -- 'article.publish', 'session.create'
  target_type  text NOT NULL,
  target_id    text NOT NULL,          -- a user is named by its actor_ref
  outcome      text NOT NULL CHECK (outcome IN ('allowed', 'denied')),
  reason       text,                   -- a code: 'not_editor', 'bad_password', 'throttled'
  request_id   text NOT NULL,
  source_addr  text,                   -- the client address, as the service determined it
  prev_mac     bytea NOT NULL,
  mac          bytea NOT NULL);
CREATE INDEX audit_events_tenant_id_idx ON audit_events (tenant_id, id);
CREATE TABLE audit_chain_heads (tenant_id bigint PRIMARY KEY, last_mac bytea NOT NULL);
-- owned by content_owner (NOLOGIN); the service's role content_app gets:
GRANT INSERT ON audit_events TO content_app;
GRANT SELECT, INSERT, UPDATE ON audit_chain_heads TO content_app;
GRANT SELECT, INSERT, DELETE ON audit_actors TO content_app;
REVOKE TEMPORARY ON DATABASE content FROM PUBLIC;
```

**The actor is pseudonymous.** `actor_ref` is a token in the sense of
[PII handling](pii-and-data-classification.md): random, with its only link to a user in
`audit_actors`, and loaded into the principal at sign-in. Erasure deletes the mapping row and leaves
the records, so [Compliance orientation](compliance-basics.md) never rewrites the audit log. Two links
remain until they expire: backups taken before the erasure hold the mapping row, and `request_id`
joins a record to operational log lines that carry `user_id`. A
failed sign-in has `actor_ref` NULL and names the claimed account by its `actor_ref`, or
`target_id = 'unknown'`; never by the address typed.

**`source_addr` is personal data** (GDPR Recital 30 names IP addresses), kept because Recital 49
counts processing "strictly necessary and proportionate for the purposes of ensuring network and
information security" as a legitimate interest.

**Retention: 13 months** from `occurred_at`, then deleted: a year of look-back for an annual review
or a year-long audit period, plus a month to finish an investigation. The deletion job is itself an
audited action.

## Why it exists (what came before)

Accounting began as billing records (RADIUS). Applications then wrote "who did what" into ordinary
log files, which anyone with shell access could edit. SP 800-92 (September
2006) §3.2 described "Log file integrity checking": a digest per file, where "The original message
digests should be protected from alteration through FIPS-approved encryption algorithms, storage on
read-only media, or other suitable means". Schneier and Kelsey's secure audit logs chained entries
with keyed hashes so that a later compromise could not silently rewrite earlier entries.

## Smallest example

As the service's role on PostgreSQL 18.7: `INSERT` into `audit_events` worked without any grant on
its identity sequence; `INSERT … RETURNING id` failed (`RETURNING` needs `SELECT`); `UPDATE`,
`DELETE` and `TRUNCATE` failed with `permission denied for table audit_events`; `ALTER TABLE … DISABLE
TRIGGER` needed the owner. But `CREATE TEMP TABLE audit_events (id int)` succeeded, and the session's
next unqualified `INSERT` went into it: temporary tables are searched first, so a pooled connection
can be made to lose every later record. After the `REVOKE`: `permission denied to create temporary
tables`.

**A hash chain** makes changes detectable by someone who can write the table but lacks the key: each
record's `mac` is HMAC-SHA-256 over the previous record's `mac` and the record's fields, keyed with 32
bytes from KV `secret/content-service/audit-mac` (field `key`, base64, read like the email-index key).
One chain per tenant, so tenants do not wait on each other. Python:

```python
import hmac
import ipaddress
import re
from dataclasses import astuple, dataclass
from datetime import UTC, datetime, timedelta
from typing import Literal

import psycopg

GENESIS, EPOCH = bytes(32), datetime(1970, 1, 1, tzinfo=UTC)
CODE, ID = re.compile(r"[a-z_.]{1,64}"), re.compile(r"[A-Za-z0-9_.:-]{1,128}")
REF = re.compile(r"[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}")
ADDR = re.compile(r"[0-9A-Fa-f.:]{2,45}")  # no IPv6 zone: Python accepts any text after "%"
class AuditError(Exception): ...
@dataclass(frozen=True)
class AuditEvent:
    tenant_id: int
    actor_ref: str | None     # from the authenticated principal, never from the request
    on_behalf_of: str | None  # actor_ref of the user an operator or a job acted for
    action: str               # "article.publish"
    target_type: str
    target_id: str            # a user is named by its actor_ref
    outcome: Literal["allowed", "denied"]
    reason: str | None        # a code such as "not_editor" or "throttled", never free text
    request_id: str
    source_addr: str | None
def is_address(value: str) -> bool:
    try:
        return bool(ADDR.fullmatch(value) and ipaddress.ip_address(value))
    except ValueError:
        return False
def check(e: AuditEvent) -> None:
    ok = (type(e.tenant_id) is int and 0 < e.tenant_id < 2**63 and e.outcome in ("allowed", "denied")
          and all(r is None or REF.fullmatch(r) for r in (e.actor_ref, e.on_behalf_of))
          and all(c is None or CODE.fullmatch(c) for c in (e.action, e.target_type, e.reason))
          and all(ID.fullmatch(i) for i in (e.target_id, e.request_id))
          and (e.source_addr is None or is_address(e.source_addr)))
    if not ok:
        raise AuditError("bad audit field")
def canonical(fields: list[str | None]) -> bytes:  # length-prefixed, so no field can absorb the next
    out = bytearray()
    for field in fields:
        data = b"" if field is None else field.encode()
        out += b"\xff\xff\xff\xff" if field is None else len(data).to_bytes(4, "big") + data
    return bytes(out)
def append(conn: psycopg.Connection, key: bytes, e: AuditEvent) -> None:
    """Call inside the transaction of the change it records."""
    check(e)
    ms = (datetime.now(UTC) - EPOCH) // timedelta(milliseconds=1)
    conn.execute("INSERT INTO audit_chain_heads VALUES (%s, %s) ON CONFLICT DO NOTHING", (e.tenant_id, GENESIS))
    prev = bytes(conn.execute("SELECT last_mac FROM audit_chain_heads WHERE tenant_id = %s FOR UPDATE",
                              (e.tenant_id,)).fetchall()[0][0])
    fields = [str(ms), *(None if v is None else str(v) for v in astuple(e))]
    mac = hmac.digest(key, prev + canonical(fields), "sha256")
    conn.execute("INSERT INTO audit_events (occurred_at, tenant_id, actor_ref, on_behalf_of, action, target_type,"
                 " target_id, outcome, reason, request_id, source_addr, prev_mac, mac)"
                 " VALUES (%s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s, %s)",
                 (EPOCH + timedelta(milliseconds=ms), *astuple(e), prev, mac))
    conn.execute("UPDATE audit_chain_heads SET last_mac = %s WHERE tenant_id = %s", (mac, e.tenant_id))
```

TypeScript, pg 8.23.1 and Node's `crypto`:

```typescript
import { createHmac } from "node:crypto";
import { isIP } from "node:net";
import type pg from "pg";

export const GENESIS = Buffer.alloc(32);
const [CODE, ID] = [/^[a-z_.]{1,64}$/, /^[A-Za-z0-9_.:-]{1,128}$/];
const REF = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/;
const ADDR = /^[0-9A-Fa-f.:]{2,45}$/; // no IPv6 zone: Python accepts any text after "%"
export class AuditError extends Error {}
export type AuditEvent = { // the fields mean what they mean in the Python dataclass
  tenantId: bigint; actorRef: string | null; onBehalfOf: string | null; action: string; targetType: string;
  targetId: string; outcome: "allowed" | "denied"; reason: string | null; requestId: string; sourceAddr: string | null };
function check(e: AuditEvent): void {
  const ok = typeof e.tenantId === "bigint" && e.tenantId > 0n && e.tenantId < 2n ** 63n && ["allowed", "denied"].includes(e.outcome)
    && [e.actorRef, e.onBehalfOf].every((r) => r === null || REF.test(r))
    && [e.action, e.targetType, e.reason].every((c) => c === null || CODE.test(c))
    && [e.targetId, e.requestId].every((i) => ID.test(i))
    && (e.sourceAddr === null || (ADDR.test(e.sourceAddr) && isIP(e.sourceAddr) !== 0));
  if (!ok) throw new AuditError("bad audit field");
}
export function canonical(fields: (string | null)[]): Buffer { // length-prefixed, so no field can absorb the next
  return Buffer.concat(fields.map((field) => {
    if (field === null) return Buffer.from([0xff, 0xff, 0xff, 0xff]);
    const data = Buffer.from(field, "utf8"), length = Buffer.alloc(4);
    length.writeUInt32BE(data.length);
    return Buffer.concat([length, data]);
  }));
}
/** Call inside the transaction of the change it records. */
export async function append(db: pg.ClientBase, key: Buffer, e: AuditEvent): Promise<void> {
  check(e);
  const ms = Date.now(), tenant = e.tenantId.toString();
  await db.query("INSERT INTO audit_chain_heads VALUES ($1, $2) ON CONFLICT DO NOTHING", [tenant, GENESIS]);
  const { rows } = await db.query<{ last_mac: Buffer }>(
    "SELECT last_mac FROM audit_chain_heads WHERE tenant_id = $1 FOR UPDATE", [tenant]);
  const prev = rows[0].last_mac;
  const values = [tenant, e.actorRef, e.onBehalfOf, e.action, e.targetType, e.targetId, e.outcome, e.reason, e.requestId, e.sourceAddr];
  const mac = createHmac("sha256", key).update(Buffer.concat([prev, canonical([String(ms), ...values])])).digest();
  await db.query(`INSERT INTO audit_events (occurred_at, tenant_id, actor_ref, on_behalf_of, action, target_type,
    target_id, outcome, reason, request_id, source_addr, prev_mac, mac)
    VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9, $10, $11, $12, $13)`, [new Date(ms), ...values, prev, mac]);
  await db.query("UPDATE audit_chain_heads SET last_mac = $1 WHERE tenant_id = $2", [mac, tenant]);
}
```

Both runtimes appended to one chain and the result verified; both rejected the same 10 malformed
events (an upper-case or non-UUID `actor_ref`, `Article.Publish`, a trailing newline, `1 OR 1=1`, a
129-character request ID, free-text reason, outcome `ok`, a tenant of the wrong type or 2^63) and gave
the same verdict on 27 address strings (accepting `::ffff:198.51.100.2` and `::`, rejecting
`fe80::1%eth0`, `01.2.3.4`, ` 1.2.3.4`, `[::1]`, `1.2.3.4/32`). Without the character check, Python
accepted any text after `%` (`fe80::1%ü`, a newline) and Node did not. Every field is ASCII after
these checks, so the two encodings agree.

**In the change's transaction, or after it (`RACE`).** 200 publishes, each recorded, while the process
was killed at random 17 or 18 times. Recording after the commit, in a second transaction: 200
published, 185 records, 15 publishes with no record. Recording inside the transaction: 200 and 200,
none missing. The price is that a failed audit write fails the change, and denials need a transaction
of their own, as Part A's exercise shows.

**Two appends at once (`RACE`).** 8 connections × 100 appends to one tenant, three runs. With a plain
`SELECT` of the head, 166 to 197 `prev_mac` values were shared by two or more records (348 to 415
records) and the result failed verification. With `FOR UPDATE`: 0, and the chain verified; also
with 4 Python and 4 Node writers mixed. The lock is held until the change commits, so one tenant's
audited writes commit one at a time.

### Find the bug

A nightly job checks each tenant's chain. `anchor` is the `(id, mac)` an hourly job copied out of the
database; `start` is the `prev_mac` of the oldest record kept, which the retention job copies out of
the database when it deletes older records.

```python
import hmac
from datetime import timedelta

import psycopg

from audit import EPOCH, canonical

def verify(conn: psycopg.Connection, key: bytes, tenant_id: int, start: bytes, anchor: tuple[int, bytes]) -> str:
    rows = conn.execute(
        "SELECT id, occurred_at, tenant_id::text, actor_ref::text, on_behalf_of::text, action, target_type,"
        " target_id, outcome, reason, request_id, source_addr, prev_mac, mac"
        " FROM audit_events WHERE tenant_id = %s ORDER BY id", (tenant_id,))
    last, anchored = start, False
    for record_id, at, *fields, prev, mac in rows:
        ms = (at - EPOCH) // timedelta(milliseconds=1)
        expected = hmac.digest(key, bytes(prev) + canonical([str(ms), *fields]), "sha256")
        if not hmac.compare_digest(expected, bytes(mac)):
            return f"record {record_id} was altered"
        last = bytes(mac)
        anchored = anchored or (record_id == anchor[0] and hmac.compare_digest(last, anchor[1]))
    return "ok" if anchored else "the anchored record is missing"
```

<details><summary>Answer</summary>

It checks that each record's MAC matches its own `prev_mac`, never that `prev_mac` is the previous
record's `mac`. Each record is authentic, but nothing ties it to its neighbours, so records can be
deleted or copied without a key. `last` is assigned and never compared.

`ATTACK`, as the PostgreSQL superuser against 18 records of tenant 1 (plus 4 of tenant 2), both
versions run:

| Tampering | This version | Fixed |
|---|---|---|
| `outcome` denied → allowed; another user's `actor_ref`; `occurred_at` + 1 ms | altered | altered |
| Delete record 7; delete 7–9; delete the oldest | **ok** | chain broken |
| Copy record 6 to the end | **ok** | chain broken |
| Insert a record with a random MAC | altered | altered |
| Move a tenant-2 record into tenant 1 | altered | chain broken |
| Delete the anchored newest record | anchor missing | anchor missing |
| Delete record 18 when the anchor is at 17 | ok | **ok** |

Fix: inside the loop, before the MAC check:

```python
        if not hmac.compare_digest(bytes(prev), last):
            return f"chain broken before record {record_id}"
```

Two limits remain, fixed or not: records written after the last anchor can be removed unseen, and
anyone with the key can rewrite the whole chain.

</details>

## Tradeoffs & when it's wrong

**In the database, in the change's transaction:** the record exists exactly when the change does, and
the role can be made insert-only. **Against:** it shares the database's administrators and backups,
and per-tenant serialization caps a tenant's write rate. **A queue or an external log service:**
writes never block the change and the store can sit in another account. **Against:** after the commit
is the 15-in-200 gap above, unless a [transactional outbox](../../06-async-and-distributed/transactional-outbox.md)
carries it. **Write-once storage in a separate account** (object lock) stops a database administrator
from deleting anything (docs-only here).

**For a keyed hash chain:** detects edits, deletions and copies by anyone without the key, with no
extra service. **Against:** the service holds the key, so an attacker inside the service writes valid
records (Schneier and Kelsey: "no security measure can protect the audit log entries written after an
attacker has gained control"); records newer than the last anchor can vanish unseen; and every append
in a tenant waits for the one before. Vault's transit engine can compute the HMAC so the key never
leaves Vault, at one network call per append while the head is locked (not measured here).

**For 13 months:** covers an annual review and a late-found incident. **Against longer:** more
personal data (`source_addr`) held, against GDPR Art. 5(1)(e). **Against shorter:** an intrusion found
late can only be traced through records that still exist.

Recommendation, given those cases: audit records in the same transaction, an insert-only role, a
per-tenant chain with the key outside the database, hourly anchors copied to storage the database's
administrators cannot write, and 13 months.

### What would change the answer

- **Can the people who administer the database also be the subject of an investigation?** If yes,
  anchor the chain (or copy the records) to storage they cannot write. If no, an insert-only role and
  the chain may be enough.
- **Must every change have a record, with no gap after a crash?** If yes, write it in the change's
  transaction or through an outbox. If no, an asynchronous log service is simpler.
- **Does one tenant need more audited writes per second than one lock allows?** If yes, chain per
  shard of the tenant or seal records in batches afterwards. If no, one chain per tenant.
- **Does a law or contract set how long records are kept?** If yes, use its period, and no longer for
  `source_addr`. If no, 13 months.
- **Could someone with the service's own access be the attacker?** If yes, keep the HMAC key in a KMS
  and alert on unusual audit volume, since the chain cannot stop them. If no, a key in the secret
  manager suffices.

## Failure modes & operational cost

- **Records quietly not written:** a temporary table named `audit_events`; a code path that skips
  `append`; denials rolled back with their transaction.
- **False alarms:** a field encoded differently on write and on verify (timestamps beyond
  milliseconds, upper-case UUIDs), which is why both are fixed above.
- **The migration role owns the table:** the service then can `UPDATE` and `DELETE` its own records.
- **Cost:** two extra statements and a lock per audited write, a key, anchoring and verification jobs,
  and storage for 13 months of every write and denial.

## Open questions / to verify

Checked in this session (PostgreSQL 18.7; Python 3.14.8, psycopg 3.3.10, mypy 2.5.0 `--strict`; Node
24.24.0, pg 8.23.1, TypeScript 7.1.2 `--strict`; Vault 2.2.2 for the key): the privileges, temporary
table and `REVOKE`; both snippets and their parity; both `RACE`s; the Find the bug and its fix
(`ATTACK`). Read 2026-12-20: SP 800-92 §3.2; GDPR Recitals 30, 49, Art. 5(1)(e); OWASP Logging Cheat
Sheet; Schneier and Kelsey. Not checked:

- Object-lock storage, managed audit services and cloud audit logs: docs-only.
- Vault transit HMAC as the chain's key holder: latency not measured.
- SP 800-92 Rev. 1 (a 2023 draft) was not read; SOC 2's audit period is from secondary sources.

## Sources

- [NIST SP 800-92 — Guide to Computer Security Log Management](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-92.pdf)
- [Schneier and Kelsey — Secure Audit Logs to Support Computer Forensics](https://www.schneier.com/wp-content/uploads/2016/02/paper-auditlogs.pdf)
- [OWASP — Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Regulation (EU) 2016/679 (GDPR) — EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679)
- [PostgreSQL 18 — Privileges](https://www.postgresql.org/docs/18/ddl-priv.html)
- [PostgreSQL 18 — `INSERT` (`RETURNING`)](https://www.postgresql.org/docs/18/sql-insert.html)
- [Vault — Transit secrets engine](https://developer.hashicorp.com/vault/docs/secrets/transit)
- [RFC 2104 — HMAC](https://www.rfc-editor.org/rfc/rfc2104)
