---
title: "Secrets management: Vault, cloud secret managers; never in env files in git"
phase: 03-security
section: data-protection-and-operations
status: learning
updated: 2026-12-20
---

## What it is

A **secret**, in this book, is a value whose possession is enough to act as someone or to read
something: a password, an API key, a token, a private or symmetric key, a database credential, a
bootstrap credential such as an AppRole `secret_id`. Configuration that only varies between deploys is
not a secret; a database URL with a password in it is. Secrets management answers two questions: where
the secret lives, and how it reaches the running process. Parsing it once into typed config is
[Phase 1 — Configuration and the 12-factor app](../../01-architecture/configuration-and-12-factor.md);
secrets used by CI pipelines are [Phase 8 — Secrets in CI, OIDC-based cloud auth](../../08-infrastructure-and-delivery/ci-secrets-and-oidc.md).

**Where a secret can sit, and who can read it there.** Each row was observed in the scratchpad
(Docker 29.10.1, buildx 0.39.0, Python 3.14.8, Node 24.24.0, Vault 2.2.2):

| Place | Who can read it | Observed |
|---|---|---|
| A file committed to git | Everyone who can clone, for as long as the history exists | Deleted in the next commit, it was still printed by `git show HEAD~2:.env`, found by `git log -S`, and present in a fresh clone |
| An image layer or build argument | Anyone who can pull the image | `COPY .env` then `RUN rm` left the file in a layer of `docker save`; a `--build-arg` value appeared in `docker history` on every later `RUN` step; a `RUN --mount=type=secret` value appeared in neither |
| An environment variable | The process, every child it starts, the same OS user through `/proc/<pid>/environ`, anyone who can run `docker inspect`, any crash report that dumps the environment | Children inherited it; `docker inspect` showed it; Node's `process.report.getReport()` included it; after `del os.environ[...]` or `delete process.env...` children no longer got it, but `/proc/<pid>/environ` (mode `0400`, owner only) still held it in both runtimes |
| A file on a `tmpfs` mount | Any process that can open the file: its owner, and root | Not in `docker inspect` (only the mount options), not in `docker export`, not inherited by children; readable by anything running as that user |
| A secret manager | Callers whose identity and policy allow the path; each read can be audited | The `content-service` token got 403 on another service's path; Vault's file audit device logged a KV read with the password as `hmac-sha256:…`, not as plaintext |

**A secret manager** holds secrets behind a policy per caller and an audit log. It stores **static**
secrets, or creates **dynamic** ones on request: Vault's database engine creates a PostgreSQL role per
caller and drops it later. Cloud secret managers (AWS, Google, Azure) are docs-only here. OWASP's
Secrets Management Cheat Sheet (read 2026-12-20, §2.4): "Dynamic secrets significantly reduce the
blast radius of credential theft." Each dynamic credential has a **lease**: an ID, a duration and a
renewable flag. Vault's lease docs: "When a lease is expired, Vault automatically revokes that lease";
its token docs: "When a parent token is revoked, all of its child tokens -- and all of their leases --
are revoked as well."

**The bootstrap problem.** Reading a secret takes a credential for the manager, which is itself a
secret ("secret zero"). With AppRole the process presents a `role_id` (an identifier, in deploy config)
and a `secret_id`, which a trusted deploy step writes to a `tmpfs` file for each start, valid for one
login and ten minutes. Platform identity (cloud IAM, Kubernetes service accounts) removes secret zero:
the platform vouches for the workload (docs-only here).

## Why it exists (what came before)

Credentials first lived in config files in the repository, so read access to the code was production
access. Twelve-factor moved them into environment variables: out of the repository, but, as the table
shows, not out of child processes, crash reports or container metadata. Images became another place
to leak them, since a layer keeps every file written to it. Secret managers took the secret out of the
deploy artifact and added what files and variables lack: an audit trail and credentials that expire.

## Smallest example

The content service's Vault names, fixed for this section (the transit key `content-kek` is used by
[Encryption and key management](encryption-and-key-management.md)). `content_app` is a `NOLOGIN`
PostgreSQL group role holding the grants; `vault_admin` has `CREATEROLE` and `ADMIN OPTION` on it,
which was enough on PostgreSQL 18.7.

```bash
vault secrets enable database && vault secrets enable transit && vault auth enable approle
vault write database/config/content-db plugin_name=postgresql-database-plugin \
  connection_url='postgresql://{{username}}:{{password}}@db.internal:5432/content' \
  username=vault_admin password=example-only-vault-admin allowed_roles=content-app
vault write database/roles/content-app db_name=content-db default_ttl=1h max_ttl=24h \
  creation_statements="CREATE ROLE \"{{name}}\" WITH LOGIN PASSWORD '{{password}}' VALID UNTIL '{{expiration}}' IN ROLE content_app;" \
  revocation_statements="REVOKE content_app FROM \"{{name}}\"; DROP ROLE IF EXISTS \"{{name}}\";"
# policy content-service: read secret/data/content-service/* and database/creds/content-app;
#                         update transit/datakey/plaintext/content-kek and transit/decrypt/content-kek
vault write auth/approle/role/content-service token_policies=content-service token_period=1h \
  secret_id_num_uses=1 secret_id_ttl=10m
vault kv put secret/content-service/database username=content_static password=example-only-static-db-password
```

KV `secret/content-service/database` holds a static credential; the code uses the dynamic one.
Python, httpx 0.29.0 and psycopg_pool 3.3.4:

```python
import json
import os
from dataclasses import dataclass, field
from pathlib import Path

import httpx
from psycopg_pool import ConnectionPool

VAULT_ADDR, PGHOST = os.environ.get("VAULT_ADDR", ""), os.environ.get("PGHOST", "")
if not VAULT_ADDR or not PGHOST:
    raise RuntimeError("VAULT_ADDR and PGHOST are required")  # the full loader is Phase 1's
VAULT = httpx.Client(base_url=VAULT_ADDR, timeout=5.0)
class VaultError(Exception): ...
def vault(method: str, path: str, token: str | None = None, body: object = None) -> object:
    res = VAULT.request(method, path, json=body, headers={"X-Vault-Token": token} if token else {})
    if res.status_code >= 400:
        raise VaultError(f"{method} {path}: HTTP {res.status_code}")  # never the body
    try:  # strict UTF-8 (a BOM allowed), as in the TypeScript version; bad bytes raise ValueError
        return json.loads(res.content.decode("utf-8-sig")) if res.content else {}
    except ValueError:
        raise VaultError(f"{method} {path}: not JSON") from None
def pick(body: object, *path: str) -> object:
    for key in path:
        if not isinstance(body, dict) or key not in body:
            raise VaultError(f"missing {'/'.join(path)}")
        body = body[key]
    return body
def text(body: object, *path: str) -> str:
    value = pick(body, *path)
    if not isinstance(value, str) or not value:
        raise VaultError(f"bad {'/'.join(path)}")
    return value
def seconds(body: object, *path: str) -> int:
    value = pick(body, *path)
    if isinstance(value, float) and value.is_integer():
        value = int(value)  # JSON 10.0 parses as 10 in TypeScript
    if type(value) is not int or not 0 < value <= 31 * 86400:
        raise VaultError(f"bad {'/'.join(path)}")
    return value
@dataclass(frozen=True)
class DbCredentials:
    username: str
    password: str = field(repr=False)
    lease_id: str
    lease_seconds: int
def login(role_id: str, secret_id_file: Path) -> str:
    secret_id = secret_id_file.read_text().strip()
    body = vault("POST", "/v1/auth/approle/login", body={"role_id": role_id, "secret_id": secret_id})
    return text(body, "auth", "client_token")
def issue_db_credentials(token: str) -> DbCredentials:
    body = vault("GET", "/v1/database/creds/content-app", token)
    return DbCredentials(text(body, "data", "username"), text(body, "data", "password"),
                         text(body, "lease_id"), seconds(body, "lease_duration"))
def open_pool(creds: DbCredentials) -> ConnectionPool:
    return ConnectionPool(kwargs={"host": PGHOST, "dbname": "content", "user": creds.username,
                                  "password": creds.password}, min_size=1, max_size=5, open=True)
def shutdown(token: str, pool: ConnectionPool) -> None:
    pool.close()
    vault("POST", "/v1/auth/token/revoke-self", token)  # also revokes the leases it created
```

TypeScript, Node's `fetch` and pg 8.23.1. A private class field keeps the password out of
`util.inspect` and `JSON.stringify`, as `repr=False` does in Python:

```typescript
import { readFile } from "node:fs/promises";
import pg from "pg";

const { VAULT_ADDR, PGHOST } = process.env;
if (!VAULT_ADDR || !PGHOST) throw new Error("VAULT_ADDR and PGHOST are required"); // the full loader is Phase 1's
export class VaultError extends Error {}
export async function vault(method: string, path: string, token?: string, body?: object): Promise<unknown> {
  const res = await fetch(VAULT_ADDR + path, { method, headers: token ? { "X-Vault-Token": token } : {},
    body: body === undefined ? undefined : JSON.stringify(body), signal: AbortSignal.timeout(5_000) });
  if (res.status >= 400) {
    await res.body?.cancel();
    throw new VaultError(`${method} ${path}: HTTP ${res.status}`); // never the body
  }
  const bytes = await res.arrayBuffer();
  try { // res.text() would turn bad UTF-8 into U+FFFD; fatal mode throws instead
    const raw = new TextDecoder("utf-8", { fatal: true }).decode(bytes);
    return raw ? JSON.parse(raw) : {};
  } catch { throw new VaultError(`${method} ${path}: not JSON`); }
}
function pick(body: unknown, path: string[]): unknown {
  for (const key of path) {
    if (typeof body !== "object" || body === null || Array.isArray(body) || !Object.hasOwn(body, key)) {
      throw new VaultError(`missing ${path.join("/")}`);
    }
    body = (body as Record<string, unknown>)[key];
  }
  return body;
}
export function text(body: unknown, ...path: string[]): string {
  const value = pick(body, path);
  if (typeof value !== "string" || !value) throw new VaultError(`bad ${path.join("/")}`);
  return value;
}
export function seconds(body: unknown, ...path: string[]): number {
  const value = pick(body, path);
  if (typeof value === "number" && Number.isInteger(value) && value > 0 && value <= 31 * 86400) return value;
  throw new VaultError(`bad ${path.join("/")}`);
}
export class DbCredentials {
  readonly #password: string;
  constructor(readonly username: string, password: string, readonly leaseId: string, readonly leaseSeconds: number) {
    this.#password = password;
  }
  get password(): string { return this.#password; }
}
export async function login(roleId: string, secretIdFile: string): Promise<string> {
  const secretId = (await readFile(secretIdFile, "utf8")).trim();
  const body = await vault("POST", "/v1/auth/approle/login", undefined, { role_id: roleId, secret_id: secretId });
  return text(body, "auth", "client_token");
}
export async function issueDbCredentials(token: string): Promise<DbCredentials> {
  const body = await vault("GET", "/v1/database/creds/content-app", token);
  return new DbCredentials(text(body, "data", "username"), text(body, "data", "password"),
    text(body, "lease_id"), seconds(body, "lease_duration"));
}
export const openPool = (creds: DbCredentials): pg.Pool =>
  new pg.Pool({ host: PGHOST, database: "content", user: creds.username, password: creds.password, max: 5 });
export async function shutdown(token: string, pool: pg.Pool): Promise<void> {
  await pool.end();
  await vault("POST", "/v1/auth/token/revoke-self", token); // also revokes the leases it created
}
```

Both versions, against Vault 2.2.2 (dev mode) and PostgreSQL 18.7: a second login with the same
`secret_id` got HTTP 400; the password was absent from `repr`, `str`, `util.inspect`, `JSON.stringify`
and the pool objects' printed forms; after `shutdown` the PostgreSQL role was gone. Missing fields,
`"10"`, `true`, `10.5`, `0`, `10**12`, `null`, an array, `""`, a non-JSON body, invalid or overlong
UTF-8, UTF-8-encoded surrogates and a UTF-16 body raised `VaultError` in both, and a UTF-8 BOM was
accepted by both; `10.0` was 10 in both; a duplicated key took the last value in both. At lease expiry
(a 10 s role, no renewal) Vault ran the revocation statements: the open connection stayed up but every
query on it failed with `permission denied for table users`, and a new login failed.

### Find the bug

Handlers query through `db.pool`. A teammate adds a timer so that the credential and the token never
expire while the service runs.

```typescript
import type pg from "pg";
import { type DbCredentials, issueDbCredentials, openPool, vault } from "./vaultClient.js";

export type Db = { creds: DbCredentials; pool: pg.Pool };
export async function connect(token: string): Promise<Db> {
  const creds = await issueDbCredentials(token);
  return { creds, pool: openPool(creds) };
}
export function keepAlive(token: string, db: Db): NodeJS.Timeout {
  return setInterval(() => {
    Promise.all([
      vault("POST", "/v1/auth/token/renew-self", token, {}),
      vault("PUT", "/v1/sys/leases/renew", token, { lease_id: db.creds.leaseId, increment: db.creds.leaseSeconds }),
    ]).catch((err: unknown) => console.warn(`vault renewal failed: ${String(err)}`));
  }, (db.creds.leaseSeconds * 1000) / 2);
}
```

<details><summary>Answer</summary>

A successful renewal is not an extension. No renewal takes a lease past the role's `max_ttl`: near the
end Vault still answers HTTP 200, with a shorter `lease_duration` and a warning (`TTL of "10s" exceeded
the effective max_ttl of "5s"; TTL value is capped accordingly`), then revokes the lease. `keepAlive`
ignores the answer and keeps a pool whose role is about to be dropped.

`RACE`, with `default_ttl=10s`, `max_ttl=30s`, a query every 250 ms and a 2-second query every second
for 70 s: the first error came at 30.0 s; 160 short and 40 long queries failed (3 `permission denied`,
197 `password authentication failed`) while renewals logged `HTTP 400`. With the fix: three credentials
(two swaps), 0 failures in 279 short and 69 long queries, including 2-second queries in flight at each
swap. With
`max_ttl=24h` the outage comes a day after each start.

Fix: when the granted duration is shorter than asked for, or renewal fails, issue a new credential,
swap the pool and drain the old one before its lease runs out.

```typescript
import { seconds } from "./vaultClient.js";

export function keepAlive(token: string, db: Db): NodeJS.Timeout {
  return setInterval(() => {
    refresh(token, db).catch((err: unknown) => console.warn(`vault renewal failed: ${String(err)}`));
  }, (db.creds.leaseSeconds * 1000) / 2);
}
async function refresh(token: string, db: Db): Promise<void> {
  await vault("POST", "/v1/auth/token/renew-self", token, {});
  const renewal = { lease_id: db.creds.leaseId, increment: db.creds.leaseSeconds };
  const granted = await vault("PUT", "/v1/sys/leases/renew", token, renewal).then((b) => seconds(b, "lease_duration"), () => 0);
  if (granted >= db.creds.leaseSeconds) return;
  const old = db.pool;
  db.creds = await issueDbCredentials(token);
  db.pool = openPool(db.creds);
  await old.end(); // waits for checked-out clients; the old lease then runs out unused
}
```

</details>

## Tradeoffs & when it's wrong

**For environment variables:** every platform supports them and nothing extra runs; for a low-value
secret on hosts only its owners reach, that may be enough. **Against:** every leak path in the table;
the cheat sheet (§5.1): "Using environment variables is therefore not recommended unless the other
methods are not possible." **For mounted files:** no inheritance, `docker inspect` or crash-report
dump, and the platform can replace the file to rotate. **Against:** the same user reads it, something
must write it, and the application must re-read it after a rotation.

**For a secret manager:** a policy per caller, an audit trail, rotation in one place, and dynamic
credentials that expire on their own. **Against:** it sits on the startup and renewal paths, so its
outage becomes yours; secret zero still has to arrive; and Vault has to be run (unsealing, high
availability, backups, upgrades), or a cloud manager paid for. Files and managers stop someone who
reads a repository, an image or container metadata; none of the three stops code running inside the
service, which can read the file or ask the manager as the service does.

Recommendation, given those cases: no secret in git or an image, ever, enforced by a scanner; deliver
secrets as files or fetch them at startup rather than through the environment; use dynamic credentials
where the backend supports them, and platform identity for the first login where the platform has it.

### What would change the answer

- **Can anyone besides the service's owners read process environments, `docker inspect` or crash
  reports on its hosts?** If yes, keep secrets out of environment variables: mounted files or a fetch at
  startup. If no, environment variables set by the orchestrator are acceptable for low-value secrets.
- **Can the backend issue a credential per instance** (PostgreSQL, MySQL, cloud IAM)? If yes, dynamic
  credentials bound a leak to the lease's `max_ttl`. If no, store a static secret in a manager and
  rotate it with a window that accepts both values.
- **Does the platform give workloads an identity** (an instance role, a Kubernetes service account)?
  If yes, authenticate to the manager with it and there is no secret zero. If no, deliver a single-use,
  short-lived `secret_id` from the deploy step.
- **Must the service keep serving while the secret manager is down?** If yes, it needs credentials that
  outlive an outage (long leases, a local agent with a cache) and accepts that a leak lives longer. If
  no, fetch at startup and fail closed.
- **How many teams share secrets?** One team with a handful of secrets can live with its platform's
  secret store. Many teams need one manager with per-service policy and an audit log.

## Failure modes & operational cost

- **A leak, with and without rotation.** A leaked static password works until someone notices and
  rotates it in every consumer. A leaked dynamic credential works until its lease ends (`max_ttl`, 24 h
  here) or is revoked; a leaked `secret_id` is dead after one login or ten minutes.
- **The token expires.** Stop renewing a `token_period=1h` token for an hour and, per Vault's token
  docs, it and every lease it created are revoked; logging in again needs a new `secret_id`.
- **Revocation that fails.** Without `revocation_statements`, Vault 2.2.2 first ran `REVOKE ALL
  PRIVILEGES ON ALL TABLES IN SCHEMA public FROM …`; one table `vault_admin` had no rights on made it
  fail, Vault logged `failed to revoke lease` and retried, and an open session kept reading `users` 25 s
  into a 10 s lease. With the statements above it lost access at expiry. Alert on failed revocations.
- **Deleting the variable after reading it.** It stops inheritance, not the `/proc/<pid>/environ` copy.
- **Secrets in error output.** `vault()` errors carry method, path and status, never the body; an error
  tracker that captures local variables would still see them (docs-only).
- **Scanners miss and skip.** gitleaks 8.30.1, on a throwaway repository with random values, found an
  `AKIA…` key ID and its secret, a session secret, a `ghp_` token and a password in a `.ts` file in
  history, and exited 1 on a staged token (`git --pre-commit --staged`). It missed a PostgreSQL URL with
  a password and ignores `…EXAMPLE` and `example-only-…` values. Scanning lowers the rate; rotation ends a leak.
- **Cost:** running Vault, a dependency on startup and renewal, a deploy step that mints `secret_id`s,
  and a rarely exercised pool swap that must be tested.

## Open questions / to verify

Checked in this session: the table; both snippets (mypy 2.5.0 `--strict`, TypeScript 7.1.2 `--strict`)
run against Vault 2.2.2 (dev mode: in-memory storage, unsealed, KV v2 at `secret/`, TLS off) and
PostgreSQL 18.7; revocation and its effect on connections; the renewal cap; the Find the bug and fix
(`RACE`); gitleaks 8.30.1. Read 2026-12-20: OWASP Secrets Management Cheat Sheet §2.4, §5.1; Vault
lease, token, AppRole and database engine docs. Not checked:

- Cloud secret managers, Kubernetes secret volumes, platform-identity auth to Vault, response
  wrapping of `secret_id`s and Vault Agent are docs-only.
- Whether error trackers capture environment or local variables by default; other scanners
  (TruffleHog, GitHub push protection); CWE pages not re-read.

## Sources

- [OWASP — Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)
- [Vault — Database secrets engine](https://developer.hashicorp.com/vault/docs/secrets/databases)
- [Vault — Lease, renew, and revoke](https://developer.hashicorp.com/vault/docs/concepts/lease)
- [Vault — Tokens](https://developer.hashicorp.com/vault/docs/concepts/tokens)
- [Vault — AppRole auth method](https://developer.hashicorp.com/vault/docs/auth/approle)
- [Docker — Build secrets](https://docs.docker.com/build/building/secrets/)
- [Gitleaks](https://github.com/gitleaks/gitleaks)
- [CWE-526 — Cleartext Storage of Sensitive Information in an Environment Variable](https://cwe.mitre.org/data/definitions/526.html)
- [CWE-798 — Use of Hard-coded Credentials](https://cwe.mitre.org/data/definitions/798.html)
