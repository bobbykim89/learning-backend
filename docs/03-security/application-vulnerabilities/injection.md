---
title: "Injection: SQL, NoSQL, command, template, LDAP — parameterization as the fix"
phase: 03-security
section: application-vulnerabilities
status: learning
updated: 2026-12-19
---

## What it is

Injection is data crossing into an interpreter and being read as code. The OWASP Injection
Prevention Cheat Sheet: "Injection flaws occur when an application sends untrusted data to an
interpreter." The interpreter can be anything that parses a string into instructions: a SQL
server, a MongoDB query document, a shell, a template engine, an LDAP server. The class is
CWE-74; each interpreter has its own entry: SQL CWE-89, OS command CWE-78, LDAP CWE-90, data
queries such as MongoDB CWE-943 ("Improper Neutralization of Special Elements in Data Query
Logic"), templates CWE-1336 ("Improper Neutralization of Special Elements Used in a Template
Engine").

Every case has the same shape. The program builds one string, or one structure, that mixes its own
instructions with a value from outside, and hands it to something that cannot tell them apart. The
fix, in order of preference:

1. **An API that keeps data out of the code.** Query parameters; an argument list instead of a
   shell string; a template compiled from a constant that receives values; a filter object instead
   of a filter string. The interpreter receives the value in a slot that can only hold a value.
2. **An allowlist** where no such API exists: a sort column, a direction, a size, mapped from
   request values to constants in the code.
3. **Escaping for the exact context**, as a last resort: RFC 4515 escaping inside an LDAP filter,
   identifier quoting in SQL. Escaping is correct only for the one context it was written for.

Validation that the value is a string, an integer or a known key belongs to parsing at the boundary
([Phase 1 — Validation at the boundary](../../01-architecture/boundary-validation.md)), and it is
part of the MongoDB fix below. Building SQL in code (placeholders, identifier allowlists, typed
builders) is [Phase 2 — Dropping to raw SQL safely](../../02-data/orms-and-access-layers/raw-sql-safely.md);
this topic shows one SQL case and does not re-teach it.

**Second-order injection** is a value stored safely and used unsafely later. The insert used a
parameter, so the row holds the attacker's text intact; a report job, an export or an admin screen
later pastes that column into a query, a shell line or a template. Data read from your own
database is still data that came from outside.

## Why it exists (what came before)

Most interpreters were designed to be driven by people typing commands, and their first
programmatic interface was a string: `system()` takes a shell line, early database APIs took one
SQL statement, template engines render whatever text they are given. Programs built those strings
by concatenation, then tried to escape the dangerous characters, and each forgotten call or
unknown quoting rule was a hole. The data-separating APIs came later: SQL placeholders over the
wire, `execve`-style argument vectors, compiled templates with a context, filter objects. Injection
persists wherever code still reaches for the string form.

## Smallest example

The content service's search (`GET /articles?q=<text>`), a draft preview link that carries a token
in a JSON body, a thumbnail size, a notice built from an article title, and an author lookup in the
company directory. The thumbnail's `src` and `dst` are paths the server generated, as [Path
traversal and uploads](path-traversal-and-uploads.md) names stored files, never request values.
Python, against PostgreSQL 18.7, MongoDB 9.0.8 and OpenLDAP 2.4.57:

```python
import subprocess
from typing import Any

import psycopg
from jinja2 import Environment
from ldap3 import Connection
from ldap3.utils.conv import escape_filter_chars
from pymongo.collection import Collection


def search_titles(conn: psycopg.Connection, q: str) -> list[tuple[int, str]]:
    return conn.execute(
        "SELECT id, title FROM articles WHERE status = 'published'"
        " AND strpos(lower(title), lower(%s)) > 0 ORDER BY id", (q,)).fetchall()


def draft_for_preview(drafts: Collection[dict[str, Any]], body: dict[str, object]) -> dict[str, Any] | None:
    token = body.get("token")
    if not isinstance(token, str) or not token:
        raise ValueError("token must be a non-empty string")
    return drafts.find_one({"previewToken": token}, {"_id": 0, "title": 1})


def thumbnail(src: str, dst: str, size: int) -> None:
    if not 16 <= size <= 1024:
        raise ValueError("size out of range")
    subprocess.run(["magick", src, "-thumbnail", f"{size}x{size}", dst], check=True, timeout=10)


NOTICE = Environment(autoescape=True).from_string("New article: {{ title }}")


def notice(title: str) -> str:
    return NOTICE.render(title=title)


def find_author(ldap: Connection, uid: str) -> list[str]:
    ldap.search("ou=people,dc=example,dc=org",
                f"(&(uid={escape_filter_chars(uid)})(employeeType=author))", attributes=["cn"])
    return [str(e.cn) for e in ldap.entries]
```

TypeScript. Node has no maintained default LDAP client: `ldapjs` is marked decommissioned on npm,
so this uses `ldapts`, whose filter objects escape their values. Nunjucks 3.2.4 escapes by default;
`autoescape: true` is set explicitly so both runtimes say it, because Jinja2's default is off:

```typescript
import { execFile } from "node:child_process";
import { promisify } from "node:util";
import { AndFilter, Client, EqualityFilter } from "ldapts";
import type { Collection } from "mongodb";
import nunjucks from "nunjucks";
import type pg from "pg";

const run = promisify(execFile);

export async function searchTitles(pool: pg.Pool, q: string) {
  const { rows } = await pool.query<{ id: string; title: string }>(
    `SELECT id, title FROM articles WHERE status = 'published'
     AND strpos(lower(title), lower($1)) > 0 ORDER BY id`, [q]);
  return rows;
}

export async function draftForPreview(drafts: Collection<{ title: string; previewToken: string }>, body: unknown) {
  const token: unknown = (body as { token?: unknown } | null)?.token;
  if (typeof token !== "string" || token === "") throw new TypeError("token must be a non-empty string");
  return drafts.findOne({ previewToken: token }, { projection: { _id: 0, title: 1 } });
}

export async function thumbnail(src: string, dst: string, size: number) {
  if (!Number.isInteger(size) || size < 16 || size > 1024) throw new RangeError("size out of range");
  await run("magick", [src, "-thumbnail", `${size}x${size}`, dst], { timeout: 10_000 });
}

const templates = new nunjucks.Environment(null, { autoescape: true });
const NOTICE = nunjucks.compile("New article: {{ title }}", templates);

export function notice(title: string): string {
  return NOTICE.render({ title });
}

export async function findAuthor(ldap: Client, uid: string): Promise<string[]> {
  const filter = new AndFilter({ filters: [
    new EqualityFilter({ attribute: "uid", value: uid }),
    new EqualityFilter({ attribute: "employeeType", value: "author" })] });
  const { searchEntries } = await ldap.search("ou=people,dc=example,dc=org", { filter, attributes: ["cn"] });
  return searchEntries.map((e) => String(e.cn));
}
```

The unsafe twin of each, as it is usually written (Python; the TypeScript twins are the same
strings built with template literals, `exec` instead of `execFile`, and `renderString`):

```python
conn.execute(f"SELECT id, title FROM articles WHERE status = 'published' AND strpos(lower(title), lower('{q}')) > 0 ORDER BY id")
drafts.find_one({"previewToken": body["token"]}, {"_id": 0, "title": 1})
subprocess.run(f"magick {src} -thumbnail {size}x{size} {dst}", shell=True)
Environment(autoescape=True).from_string(f"New article: {title}").render()
ldap.search("ou=people,dc=example,dc=org", f"(&(uid={uid})(employeeType=author))", attributes=["cn"])
```

Each twin and each safe function, run with the same input in both runtimes:

| Interpreter | Input | Unsafe twin | Safe version |
|---|---|---|---|
| SQL | `q = ')) > 0 OR status = 'draft' --` | all four rows, the draft included | no rows; `index` still finds one |
| MongoDB | body `{"token": {"$ne": null}}`, also `$regex: "^"`, `$gt: ""` | the embargoed draft | rejected: not a string |
| Shell | size `64; mkdir <marker>` | marker directory created | rejected as not an integer |
| Jinja2, Nunjucks | title `{{ 7*7 }}` | `New article: 49` | `New article: {{ 7*7 }}` |
| Jinja2 | `{{ lipsum.__globals__.os.mkdir('<marker>') }}` | marker created | printed as text, escaped |
| Nunjucks | `{{ range.constructor("return process.getBuiltinModule('fs').mkdirSync('<marker>')")() }}` | marker created | printed as text, escaped |
| LDAP | uid `*` | both authors | nothing |
| LDAP | uid `ana)(mobile=555*` | Ana: the filter now tests her hidden phone number | nothing |

The LDAP probe returns Ana when the guessed prefix is right and nothing when it is wrong, so the
attacker reads an attribute the endpoint never returns, one character at a time. Breaking out of
the `&` entirely (`root-admin)(|(employeeType=*`) was rejected client-side by both libraries
(ldap3: `invalid filter`; ldapts: `Unbalanced parens`), because they parse the filter string into
BER before sending it. `escape_filter_chars` turned that input into
`root-admin\29\28|\28employeeType=\2a`, RFC 4515's `\` plus two hex digits.

Second-order, on PostgreSQL 18.7: an author name `x' OR '1'='1` stored with a parameter came back
intact, and a report query that pasted it into `WHERE author_name = '{name}'` returned all four
articles; the parameterized report returned one.

### Find the bug

Article revisions live in a git repository, and editors compare two of them. The route sits
behind the article's read check (not shown).

```typescript
import { execFile } from "node:child_process";
import { promisify } from "node:util";
import type { Express } from "express";

const run = promisify(execFile);
const REPO = "/srv/content/revisions";

export function addDiffRoute(app: Express) {
  app.get("/articles/:id/diff", async (req, res) => {
    if (!/^[1-9][0-9]{0,14}$/.test(req.params.id)) return void res.status(404).end();
    const from = typeof req.query.from === "string" ? req.query.from : "HEAD~1";
    const to = typeof req.query.to === "string" ? req.query.to : "HEAD";
    const { stdout } = await run("git", ["-C", REPO, "diff", from, to, "--", `articles/${req.params.id}.md`],
      { timeout: 5_000, maxBuffer: 1 << 20 });
    res.type("text/plain").send(stdout);
  });
}
```

<details><summary>Answer</summary>

No shell is involved, so `;` and `$(…)` do nothing, but git still parses its own arguments, and an
argument that starts with `-` is an option. `?from=--output=/srv/content/app/config.json` ran
`git diff --output=/srv/content/app/config.json HEAD -- articles/7.md`. Against a local Express
5.3.0 server and git 2.53.0, a 20-byte file at that path was truncated to 0 bytes and the response
was an empty 200. `?from=-p` and other options were accepted the same way. This is argument
injection, CWE-88 ("Improper Neutralization of Argument Delimiters in a Command"). The OWASP OS
Command Injection Defense Cheat Sheet: "Every OS Command Injection is also an Argument Injection."

`--` does not help here, because for `git diff` it already means "paths follow". Fix: allow only
the revision shapes the feature needs, and end option parsing before them with
`--end-of-options`, which gitcli documents for commands where `--` separates revisions from paths:

```typescript
    const REV = /^(HEAD(~[1-9][0-9]{0,3})?|[0-9a-f]{40})$/;
    if (!REV.test(from) || !REV.test(to)) return void res.status(400).end();
    const { stdout } = await run("git", ["-C", REPO, "diff", "--end-of-options", from, to, "--", `articles/${req.params.id}.md`],
      { timeout: 5_000, maxBuffer: 1 << 20 });
```

With the fix, `--output=…`, `-p`, `--no-index`, `HEAD; ls` and an upper-case hash returned 400,
the file was untouched, and the default and two full hashes still returned the diff. With
`--end-of-options` alone, git rejected `--output=x` as `bad revision`. A repository using SHA-256
object names needs 64 hex digits in `REV`.

</details>

## Tradeoffs & when it's wrong

**The case for escaping.** It works on code that already builds strings, needs no new API, and is
sometimes the only tool: LDAP filter strings, a shell pipeline that must stay a pipeline, a search
syntax the backend passes through. Done exactly once, at the point where the string is assembled,
for exactly that context, it is correct.

**The case for data-separating APIs.** They make the safe form the default form, so correctness does
not depend on remembering a call per value or knowing every quoting rule of the target. Escaping
has failed at each of those: a missed call, the wrong function for the context (HTML escaping in
SQL), a character set the escaper did not know, a second decode after escaping. Parameters and
argument lists have no such per-call failure.

**Recommendation.** Use the data-separating API for every interpreter that has one, an allowlist
for the parts that cannot be data (identifiers, keywords, options, sizes), and escaping only where
neither exists, inside one function per context. Treat anything that turns a string into an
instruction as an interpreter, including `eval`, `new Function`, a template engine's
`from_string` or `renderString`, a shell, and an expression language in a rules engine.

Validating the value's type is part of the fix for MongoDB, not a separate layer: a query document
is the API that keeps data apart, but only if every value is a value. `{"$ne": null}` arrived as
an object where a string belonged.

## Failure modes & operational cost

- **The string form kept for one case.** A codebase that parameterizes values and then concatenates
  a sort column, a `LIKE` pattern, or a raw-SQL escape hatch
  ([Phase 2 — Dropping to raw SQL safely](../../02-data/orms-and-access-layers/raw-sql-safely.md)).
- **Options in an argument list.** The Find the bug: an argument vector stops the shell, not the
  program's own option parser. Any request value that reaches `argv` needs an allowlist or a
  position after the program's end-of-options marker.
- **Operator objects from JSON or extended query parsers.** MongoDB filters built from a parsed
  body pass `$ne`, `$gt`, `$regex` and `$where` through unless each value is checked to be a scalar.
  `$regex` also lets an attacker probe a hidden field one prefix at a time, as the LDAP probe did.
- **Templates built from input.** Rendering a string that contains user text as a template is code
  execution in Jinja2 and Nunjucks; both ran a marker-writing payload. Jinja2's
  `SandboxedEnvironment` refused the `__globals__` lookup (`SecurityError`), which makes it a second
  layer, not a reason to compile user text.
- **Second-order paths.** Batch jobs, exports and admin tools read "trusted" columns written by
  users. Review them with the same rule as request handlers.
- **Error messages.** An injection that only produces an error still leaks: the database or
  directory error text, returned to the client, can carry the data the query touched.

Running cost: one review rule per interpreter (no request value outside a parameter, an argument
after the end of options, or an allowlist), and a type check on every value that reaches a
document query.

## Open questions / to verify

Checked in this session (Python 3.14.8, Node 24.24.0, TypeScript 7.1.2 `--strict`, mypy 2.5.0
`--strict`), with psycopg 3.3.10, pymongo 4.20.3, Jinja2 3.1.6, ldap3 2.9.1; pg 8.23.1, mongodb
7.10.1, Nunjucks 3.2.4, ldapts 9.3.6, Express 5.3.0; PostgreSQL 18.7, MongoDB 9.0.8 and OpenLDAP
2.4.57 (`osixia/openldap:1.5.0`) in throwaway containers; ImageMagick 7.1.2-18; git 2.53.0:

- Every row of the table in both runtimes, the second-order case, and the sandbox's refusal.
- The Find the bug, its fix and the `--end-of-options`-only variant, against a local server.
- `ldapjs`'s npm deprecation notice ("This package has been decomissioned").

Read 2026-12-19: OWASP Injection Prevention and OS Command Injection Defense cheat sheets (quoted);
RFC 4515 §3 (escaping); gitcli (`--end-of-options`); CWE-88, CWE-943 and CWE-1336 titles.

Not checked:

- CWE-74, -78, -89 and -90 entries were not re-read; their numbers are from memory.
- Nunjucks 3.2.4 is the latest release on npm but has not had one for some time; whether it is
  still maintained was not established.
- `$where` and server-side JavaScript in MongoDB 9 were not tested.
- Other LDAP servers (Active Directory) were not tested; their filter parsing may differ.

## Sources

- [OWASP — Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Injection_Prevention_Cheat_Sheet.html)
- [OWASP — OS Command Injection Defense Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/OS_Command_Injection_Defense_Cheat_Sheet.html)
- [OWASP — LDAP Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/LDAP_Injection_Prevention_Cheat_Sheet.html)
- [OWASP — SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [RFC 4515 — LDAP: String Representation of Search Filters, §3](https://www.rfc-editor.org/rfc/rfc4515#section-3)
- [CWE-74 — Injection](https://cwe.mitre.org/data/definitions/74.html)
- [CWE-88 — Argument Injection](https://cwe.mitre.org/data/definitions/88.html)
- [CWE-943 — Improper Neutralization of Special Elements in Data Query Logic](https://cwe.mitre.org/data/definitions/943.html)
- [CWE-1336 — Improper Neutralization of Special Elements Used in a Template Engine](https://cwe.mitre.org/data/definitions/1336.html)
- [git — gitcli, `--end-of-options`](https://git-scm.com/docs/gitcli)
- [Jinja — Sandbox](https://jinja.palletsprojects.com/en/stable/sandbox/)
- [MongoDB — Query and projection operators](https://www.mongodb.com/docs/manual/reference/operator/query/)
- [ldap3 — Searches (escaping)](https://ldap3.readthedocs.io/en/latest/searches.html)
