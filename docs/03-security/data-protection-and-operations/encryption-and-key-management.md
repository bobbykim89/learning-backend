---
title: "Encryption at rest vs in transit vs application-level; envelope encryption, KMS, key rotation"
phase: 03-security
section: data-protection-and-operations
status: learning
updated: 2026-12-20
---

## What it is

Encryption protects data only from someone who has the ciphertext and not the key, so the question is
"who holds the key, and who can get the data without it?". How TLS works is
[Phase 0 — TLS](../../00-mental-models/tls-fundamentals.md).

| Layer | Stops someone who has… | Still reads the data |
|---|---|---|
| Disk or volume encryption | a stolen or decommissioned drive, a copied volume without its key | anyone going through the running database: a `pg_dump`, a DBA, an SQL injection, the application |
| Database-level (`pgcrypto` columns; TDE in products that have it) | the database files or file-level backups | superusers and the DBA, who see the key in statements; anyone with the application's database login |
| TLS in transit | the network path | both endpoints |
| Application-level field encryption | a dump, a backup, a replica, the DBA, an SQL injection (it reads ciphertext) | anyone with the service's KMS permissions or code execution in the service |

PostgreSQL 18's encryption options (§18.8) include no transparent data encryption; of `pgcrypto` they
say "The decrypted data and the decryption key are present on the server for a brief time".

**Envelope encryption.** A **data key** encrypts data. A **key encryption key** (KEK) encrypts data
keys and never leaves the KMS: the service stores *wrapped* data keys and asks the KMS to unwrap them.
Vault's transit key `content-kek` stands in for a cloud KMS. OWASP's Cryptographic Storage Cheat
Sheet (read 2026-12-20): "For this to be effective, the KEK must be stored separately from the DEK."

**Rotation** means a new key version takes over encryption while old versions still decrypt; SP 800-57
Pt. 1 Rev. 5 §5.3.5: "The recipient-usage period may extend beyond the originator-usage period."
**Re-encryption** means decrypting under an old key and sealing under a new one. **Rewrapping** is
re-encryption of wrapped data keys only, done inside Vault ("This process does not reveal the
plaintext data").

**The content service's protected data.** The starting schema `users(id bigint, tenant_id bigint,
email text, display_name text, created_at timestamptz)` becomes:

```sql
CREATE TABLE users (
  id bigint PRIMARY KEY, tenant_id bigint NOT NULL,
  email_ciphertext bytea NOT NULL,  -- AES-256-GCM under the user's data key
  email_lookup bytea NOT NULL,      -- blind index
  display_name text NOT NULL,       -- published with articles, so plaintext
  created_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (tenant_id, email_lookup));
CREATE TABLE user_data_keys (       -- each user's data keys, wrapped by content-kek
  user_id bigint NOT NULL REFERENCES users DEFERRABLE INITIALLY DEFERRED,  -- checked at commit: a user's first key row precedes its users row
  version integer NOT NULL, wrapped_key text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(), PRIMARY KEY (user_id, version));
```

`email_lookup` is HMAC-SHA-256 over `tenant_id`, a zero byte and the address after Unicode NFC and
lowercasing, keyed by 32 bytes in KV at `secret/content-service/email-index` (field `key`, base64).

**Data keys are per user**, because erasure applies to a person: deleting a user's key rows makes
every copy of their sealed fields unreadable (crypto-shredding, below). A per-tenant key cannot erase
one user without re-encrypting the tenant; per-row keys add KMS calls and erase nothing more.

**Sealed format, version 1:** `0x01` | data key version (4 bytes, big-endian) | 96-bit random nonce |
ciphertext | 128-bit tag. The associated data is the 5-byte header followed by the context
`users/email_ciphertext/<id>` (table, column, row), so a ciphertext only opens in the place it was
sealed for. A 17-byte address seals to 50 bytes. Per SP 800-38D §8.3, a key used with random nonces
"shall not exceed 2^32" invocations; a per-user key is nowhere near it.

## Why it exists (what came before)

Disk encryption made lost laptops harmless, then was counted as "encryption at rest" for databases
whose real exposures (dumps, backups, replicas, over-privileged logins) it does not touch. `pgcrypto`
needs the key in the query. Envelope encryption with a KMS took the key out of the database and the
configuration: each unwrap is an authorized, logged call that can be revoked.

## Smallest example

Python, cryptography 51.0.1, using `vault()` and `text()` from
[Secrets management](secrets-management.md). `encrypt_field` and `decrypt_field` are methods of
`FieldCipher`, which holds one user's data keys:

```python
import base64, hmac, os, re, struct, unicodedata

import psycopg
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

from vault_client import text, vault

FORMAT, NONCE = 1, 12
HEADER = struct.Struct(">BI")  # format byte, data key version
class DecryptError(Exception): ...
def field_context(table: str, column: str, row_id: int) -> bytes:
    return f"{table}/{column}/{row_id}".encode()
class FieldCipher:
    def __init__(self, keys: dict[int, bytes]) -> None:
        self._aead = {version: AESGCM(key) for version, key in keys.items()}
        self._current = max(keys)
    def encrypt_field(self, plaintext: bytes, context: bytes) -> bytes:
        header = HEADER.pack(FORMAT, self._current)
        nonce = os.urandom(NONCE)
        return header + nonce + self._aead[self._current].encrypt(nonce, plaintext, header + context)
    def decrypt_field(self, sealed: bytes, context: bytes) -> bytes:
        if len(sealed) < HEADER.size + NONCE + 16:
            raise DecryptError("too short")
        fmt, version = HEADER.unpack_from(sealed)
        aead = self._aead.get(version)
        if fmt != FORMAT or aead is None:
            raise DecryptError(f"unknown format {fmt} or key version {version}")
        try:
            return aead.decrypt(sealed[5:17], sealed[17:], sealed[:5] + context)
        except InvalidTag:
            raise DecryptError("authentication failed") from None
def key32(b64: str) -> bytes:
    if not re.fullmatch(r"[A-Za-z0-9+/]{43}=", b64):
        raise DecryptError("not a 256-bit key")
    return base64.b64decode(b64)
def new_data_key(conn: psycopg.Connection, token: str, user_id: int, version: int) -> bytes:
    body = vault("POST", "/v1/transit/datakey/plaintext/content-kek", token, {"bits": 256})
    conn.execute("INSERT INTO user_data_keys (user_id, version, wrapped_key) VALUES (%s, %s, %s)",
                 (user_id, version, text(body, "data", "ciphertext")))
    return key32(text(body, "data", "plaintext"))
def load_cipher(conn: psycopg.Connection, token: str, user_id: int) -> FieldCipher:
    rows = conn.execute("SELECT version, wrapped_key FROM user_data_keys WHERE user_id = %s",
                        (user_id,)).fetchall()
    if not rows:
        raise LookupError(f"no data key for user {user_id}")  # never created, or shredded
    keys = {}
    for version, wrapped in rows:
        body = vault("POST", "/v1/transit/decrypt/content-kek", token, {"ciphertext": wrapped})
        keys[version] = key32(text(body, "data", "plaintext"))
    return FieldCipher(keys)
def email_lookup(index_key: bytes, tenant_id: int, email: str) -> bytes:
    normalized = unicodedata.normalize("NFC", email).lower()
    return hmac.digest(index_key, f"{tenant_id}\x00{normalized}".encode(), "sha256")
```

TypeScript, Node 24.24.0's Web Crypto (`subtle` is asynchronous, hence `Promise<Buffer>`). Neither
runtime can guarantee a key is erased: the response bytes, the parsed body and the base64 string hold
it until the garbage collector reclaims them, as do the `CryptoKey` and `AESGCM` objects. The
TypeScript version zeroes its decoded `Buffer`s on every exit path, one copy of several; Python's
`bytes` cannot be zeroed at all:

```typescript
import { createHmac, randomBytes, webcrypto } from "node:crypto";
import type pg from "pg";
import { text, vault } from "./vaultClient.js";

const [FORMAT, NONCE] = [1, 12];
export class DecryptError extends Error {}
export const fieldContext = (table: string, column: string, rowId: bigint): Buffer =>
  Buffer.from(`${table}/${column}/${rowId}`);
export class FieldCipher {
  private constructor(private readonly keys: Map<number, webcrypto.CryptoKey>, private readonly current: number) {}
  static async fromRaw(raw: Map<number, Buffer>): Promise<FieldCipher> {
    try {
      const keys = new Map<number, webcrypto.CryptoKey>();
      for (const [version, key] of raw) {
        keys.set(version, await webcrypto.subtle.importKey("raw", key, "AES-GCM", false, ["encrypt", "decrypt"]));
      }
      return new FieldCipher(keys, Math.max(...raw.keys()));
    } finally {
      for (const key of raw.values()) key.fill(0);
    }
  }
  async encryptField(plaintext: Buffer, context: Buffer): Promise<Buffer> {
    const header = Buffer.from([FORMAT, 0, 0, 0, 0]);
    header.writeUInt32BE(this.current, 1);
    const nonce = randomBytes(NONCE);
    const body = await webcrypto.subtle.encrypt({ name: "AES-GCM", iv: nonce, additionalData: Buffer.concat([header, context]) },
      this.keys.get(this.current)!, plaintext);
    return Buffer.concat([header, nonce, Buffer.from(body)]);
  }
  async decryptField(sealed: Buffer, context: Buffer): Promise<Buffer> {
    if (sealed.length < 5 + NONCE + 16) throw new DecryptError("too short");
    const [format, version] = [sealed.readUInt8(0), sealed.readUInt32BE(1)];
    const key = this.keys.get(version);
    if (format !== FORMAT || key === undefined) throw new DecryptError(`unknown format ${format} or key version ${version}`);
    const plain = await webcrypto.subtle.decrypt(
      { name: "AES-GCM", iv: sealed.subarray(5, 17), additionalData: Buffer.concat([sealed.subarray(0, 5), context]) },
      key, sealed.subarray(17)).catch(() => { throw new DecryptError("authentication failed"); });
    return Buffer.from(plain);
  }
}
function key32(b64: string): Buffer {
  if (!/^[A-Za-z0-9+/]{43}=$/.test(b64)) throw new DecryptError("not a 256-bit key");
  return Buffer.from(b64, "base64");
}
export async function newDataKey(db: pg.ClientBase, token: string, userId: bigint, version: number): Promise<Buffer> {
  const body = await vault("POST", "/v1/transit/datakey/plaintext/content-kek", token, { bits: 256 });
  await db.query("INSERT INTO user_data_keys (user_id, version, wrapped_key) VALUES ($1, $2, $3)",
    [userId.toString(), version, text(body, "data", "ciphertext")]);
  return key32(text(body, "data", "plaintext"));
}
export async function loadCipher(db: pg.ClientBase | pg.Pool, token: string, userId: bigint): Promise<FieldCipher> {
  const { rows } = await db.query<{ version: number; wrapped_key: string }>(
    "SELECT version, wrapped_key FROM user_data_keys WHERE user_id = $1", [userId.toString()]);
  if (rows.length === 0) throw new RangeError(`no data key for user ${userId}`); // never created, or shredded
  const keys = new Map<number, Buffer>();
  try {
    for (const { version, wrapped_key } of rows) {
      const body = await vault("POST", "/v1/transit/decrypt/content-kek", token, { ciphertext: wrapped_key });
      keys.set(version, key32(text(body, "data", "plaintext")));
    }
    return await FieldCipher.fromRaw(keys);
  } finally {
    for (const key of keys.values()) key.fill(0);
  }
}
export function emailLookup(indexKey: Buffer, tenantId: bigint, email: string): Buffer {
  if (!email.isWellFormed()) throw new RangeError("email is not well-formed UTF-16");
  const normalized = email.normalize("NFC").toLowerCase();
  return createHmac("sha256", indexKey).update(`${tenantId}\x00${normalized}`).digest();
}
```

Run against Vault 2.2.2 and PostgreSQL 18.7 (`ATTACK`, the same inputs to both runtimes; values
sealed by either runtime opened in the other):

- **Moved ciphertext.** User 1's sealed email in user 2's row, in another row id or another column
  under the same key, a flipped bit in the nonce or tag: `DecryptError("authentication failed")` in
  both. Truncated or empty: `too short`; version 7 or format 2: `unknown format…`. Sealed with an empty
  context instead, the moved ciphertext decrypted.
- **Who reads it.** As the PostgreSQL superuser, `SELECT` showed only bytes and `pg_dump` contained no
  address. With the service's AppRole token, `load_cipher` unwrapped any user's key.
- **Blind index.** Both runtimes gave the same value for 15 inputs (`ALICE@EXAMPLE.COM`, `İnci`, final
  sigma, `straße`, decomposed `é`, the Kelvin sign, which matched `k@`) and both rejected a lone
  surrogate. The same address in two tenants got different values.

**What a blind index leaks.** Equality, and to anyone with the index key and a dump, every address in
a dictionary of guesses: the key is as sensitive as the addresses (HMAC is RFC 2104). It supports exact
match only, and rotating its key means recomputing every value from decrypted addresses.

**`pgcrypto` with the key in the statement**, PostgreSQL 18.7, default logging: a failing statement (a
wrong key, or a cast error after a correct decrypt) was logged with its literal key as `STATEMENT:`; a
bound key appeared as `$1`; `pg_stat_activity` showed the literal key while the query ran;
`pg_stat_statements` stored `$1`. With `log_statement=all`, every key, literal or bound, was logged.

**Rotation while writes continue (`RACE`).** KEK: `transit/keys/content-kek/rotate`, rewrap every key
not at the new version, raise `min_decryption_version`. Two writers kept creating data keys; a third
got one before the rotation and inserted it after the rewrap scan. Raising the minimum after one pass
left that key unreadable (`ciphertext or signature version is disallowed by policy (too old)`);
repeating the pass until empty (1, then 0) left all 139 readable. The last pass must wait out the
longest transaction that began before the rotation. Data keys: add a version for the user, then
re-encrypt each field with a compare-and-set:

```sql
UPDATE users SET email_ciphertext = $1  -- re-sealed under the user's newest data key
WHERE id = $2 AND email_ciphertext = $3; -- the bytes that were decrypted; 0 rows: read again
```

Without the `AND`, a backfill that read the address before the user changed it wrote the old one back,
with `email_lookup` still on the new one; with it, 0 rows were updated and the change survived.
Delete an old data-key version only after a scan finds no field sealed under it and every process
caching the user's keys has reloaded them (this topic's rule, not run here).

**Crypto-shredding.** Deleting user 2's key rows made `load_cipher` raise `LookupError`, ciphertext in
place. Restoring the rows from an earlier backup made the address readable again: keys in the same
database survive in every backup until it expires. When the law requires data gone is
[Compliance orientation](compliance-basics.md).

### Find the bug

Profile saves rewrite every column, and each save produced new email ciphertext even when the address
had not changed, so the change-data-capture feed reported an email change on every save. A teammate
makes sealing reproducible for a given row:

```python
import hashlib

class FieldCipher:  # __init__ and decrypt_field unchanged
    def encrypt_field(self, plaintext: bytes, context: bytes) -> bytes:
        header = HEADER.pack(FORMAT, self._current)
        nonce = hashlib.sha256(header + context).digest()[:NONCE]
        return header + nonce + self._aead[self._current].encrypt(nonce, plaintext, header + context)
```

<details><summary>Answer</summary>

The nonce depends only on the header and context, so every value sealed for one row under one data
key version reuses the same (key, nonce) pair. SP 800-38D §8: the probability of the same IV and key
on "two (or more) distinct sets of input data shall be no greater than 2^-32". Here it is certain
once a user changes their address (CWE-323).

GCM encrypts by XOR with a keystream fixed by key and nonce, so two such ciphertexts XOR to the XOR of
their plaintexts. From the old ciphertext (a backup), the new one and the old address (an earlier
leak), the attacker recovered `alice.w@corp.exam`, the first 17 bytes of the new address, without the
key; with the random nonce, noise. Appendix A: a repeated IV likely lets an adversary "determine the
hash subkey" and "easily construct a ciphertext forgery" (not run here).

Fix: keep `os.urandom(NONCE)`, and stop the churn by not re-sealing an unchanged value:

```python
def reseal_if_changed(cipher: FieldCipher, sealed: bytes, email: bytes, context: bytes) -> bytes:
    if cipher.decrypt_field(sealed, context) == email:
        return sealed  # unchanged: same bytes, no change event
    return cipher.encrypt_field(email, context)
```

</details>

## Tradeoffs & when it's wrong

**For disk and database-level encryption:** no application change, every column covered, and the
database still sorts, searches and indexes. **Against:** it stops only someone holding files without
the running server; dumps, replicas, DBAs and injections read plaintext, and `pgcrypto` shows the key
to the DBA and the logs. **For application-level encryption:** the database, backups, replicas and
operators hold only ciphertext, and the key holder is a separate system with its own audit log.
**Against:** no sorting, ranges or search beyond exact match; every read needs the KMS, so its latency
and outages become yours; reports and support tools need decrypting code; and a bug in the scheme is
silent. **Per-user against per-tenant keys:** per-user keys make one person erasable; per-tenant keys
cut unwraps by the tenant's user count and offboard a tenant by deleting one key.

Recommendation, given those cases: disk encryption everywhere, because it is nearly free; TLS on every
connection; application-level encryption for the few columns whose exposure in a dump would be a
breach (contact details, government IDs, tokens), with per-person keys where erasure matters. No
column encryption with keys in SQL.

### What would change the answer

- **Can people outside the service's trust boundary read dumps, backups or replicas** (DBAs of a shared
  cluster, a backup vendor, analysts)? If yes, encrypt sensitive columns in the application. If no, disk
  encryption and database access control may be enough.
- **Must the column be sorted, range-queried or pattern-matched in SQL?** If yes, application-level
  encryption breaks that query: keep the column plaintext under access control, or move the query. If
  exact match suffices, a blind index keeps it.
- **Must one person's data become unreadable everywhere, backups included, by a deadline?** If yes,
  per-person data keys in a key store whose backups expire before that deadline. If no, per-tenant or
  per-table keys cost fewer KMS calls.
- **Is the threat someone with the service's credentials or code execution?** If yes, no layer here
  stops them; narrow the service's KMS permissions and alert on unusual unwrap volume. If no,
  application-level encryption covers dumps and operators.
- **Can reads tolerate the KMS being slow or down?** If no, cache unwrapped data keys in memory for a
  bounded time and accept keys in process memory. If yes, unwrap per request and keep nothing.

## Failure modes & operational cost

- **Silent failures:** nonce reuse still decrypts, so tests pass; rotation steps out of order (above).
- **Shredding undone by a restore.** Re-apply a list of shredded users after any restore, or keep keys
  where backups expire before the erasure deadline.
- **Cost:** a KMS call per user whose keys are not cached, ciphertext about 33 bytes larger than each
  value, a blind index per searchable column, and backfills for every data key rotation.

## Open questions / to verify

Checked in this session (Python 3.14.8, cryptography 51.0.1, psycopg 3.3.10, mypy 2.5.0 `--strict`;
Node 24.24.0, pg 8.23.1, TypeScript 7.1.2 `--strict`; Vault 2.2.2; PostgreSQL 18.7): every result
above, the Find the bug and its fix. Read 2026-12-20: SP 800-38D (November 2007) §8, §8.2.2, §8.3,
Appendix A; SP 800-57 Pt. 1 Rev. 5 §5.3.5; PostgreSQL 18 §18.8, F.26.8.3; Vault transit docs; OWASP
Cryptographic Storage Cheat Sheet. Not checked:

- Cloud KMS services, HSMs and their limits; TDE in other databases.
- The GCM forgery from a repeated nonce (cited, not run); RFC 2104 and CWE-323 were not re-read.
- Whether a tenant-aware login needs a lookup across tenants, which this index does not support.

## Sources

- [NIST SP 800-38D — GCM and GMAC](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-38d.pdf)
- [NIST SP 800-57 Part 1 Rev. 5 — Recommendation for Key Management](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf)
- [OWASP — Cryptographic Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html)
- [Vault — Transit secrets engine](https://developer.hashicorp.com/vault/docs/secrets/transit)
- [PostgreSQL 18 — Encryption Options](https://www.postgresql.org/docs/18/encryption-options.html)
- [PostgreSQL 18 — pgcrypto](https://www.postgresql.org/docs/18/pgcrypto.html)
- [PostgreSQL 18 — Error Reporting and Logging](https://www.postgresql.org/docs/18/runtime-config-logging.html)
- [RFC 2104 — HMAC](https://www.rfc-editor.org/rfc/rfc2104)
- [CWE-323 — Reusing a Nonce, Key Pair in Encryption](https://cwe.mitre.org/data/definitions/323.html)
- [cryptography — AESGCM](https://cryptography.io/en/latest/hazmat/primitives/aead/)
- [Node.js — Web Crypto API](https://nodejs.org/api/webcrypto.html)
