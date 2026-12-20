---
title: "PII handling, data classification, tokenization, log redaction"
phase: 03-security
section: data-protection-and-operations
status: learning
updated: 2026-12-20
---

## What it is

**PII**, in this book, is information that identifies a person, or that can be linked to one with
other information someone could reasonably get. NIST SP 800-122 (April 2010) §2.1 defines it as "any
information about an individual maintained by an agency, including (1) any information that can be
used to distinguish or trace an individual's identity … and (2) any other information that is linked
or linkable to an individual". GDPR's term is **personal data** (Art. 4(1)), and its Recital 30 names
"internet protocol addresses, cookie identifiers" as identifiers that can identify a person; this book
says "personal data" only when it means the law, which [Compliance orientation](compliance-basics.md)
covers. This topic owns what the content service holds about people, how it is classified, and how it
is kept out of places it does not belong. The log pipeline itself is
[Phase 7 — Structured logging, correlation/request IDs, log levels, sampling, cost control](../../07-reliability-and-operations/logging-in-production.md).

**Data classification** gives each field a level, and each level a rule for where the field may be
stored, who may read it, whether it may be logged and how long it is kept. Four levels, with the
content service's fields:

| Level | Content service fields | Stored | Read by | Logged | Kept |
|---|---|---|---|---|---|
| Public | published articles, `display_name` | anywhere | anyone | yes | while published |
| Internal | user, tenant, article and request IDs; error types and stack frames | service databases, logs | the service's engineers | yes | log retention |
| Confidential | email address, `email_lookup`, draft articles, `actor_ref` and `source_addr` in [Audit logging](audit-logging.md) | encrypted (email) or access-controlled columns | the service; people through an audited path | no, except the audit record's two fields | until erasure or the audit retention |
| Restricted | passwords and their hashes, session and reset tokens, keys, every [secret](secrets-management.md) | a secret manager, or hashed | the owning process | never, not even masked | until rotated or expired |

A level describes a field where it sits. `user_id` is Internal, yet one join turns it into an
address, so access to the join is what protects the address.

**Minimization** is the cheapest control: a field that is never collected needs no level, key, redaction
or erasure. The content service asks for no birth date, phone number or postal address. GDPR Art.
5(1)(c) requires data "limited to what is necessary"; SP 800-122 §4.2.1 calls it "a basic privacy
principle".

**Pseudonymization, tokenization, anonymization.** Three terms this book uses in one sense each:

- **Pseudonymization** replaces identifiers so that the data "can no longer be attributed to a specific
  data subject without the use of additional information", kept separately (GDPR Art. 4(5); the CCPA's
  §1798.140(aa) says the same). Pseudonymous data is still personal data: Recital 26 says it "should be
  considered to be information on an identifiable natural person". `email_lookup` is pseudonymous; its
  additional information is the index key in Vault.
- **Tokenization** is pseudonymization by a random substitute: the token is not computed from the value,
  and only the holder of the mapping can reverse it. `actor_ref` is a token; the mapping is
  `audit_actors`. Deleting a mapping row cuts that link in the live database, which a keyed hash
  cannot do while its key exists; backups holding the row, and logs joining `request_id` to
  `user_id`, keep it until they expire.
- **Anonymization** leaves nothing that identifies the person by "all the means reasonably likely to be
  used, such as singling out" (Recital 26), and then the law stops applying. SP 800-122 §4.2.4:
  de-identified data "for which a code or other association for re-identification no longer exists".

## Why it exists (what came before)

Logs were for whoever ran the server, and they printed whatever helped: request bodies, headers,
exception messages. Then logs went to shared platforms and vendors with long retention, and every
field in them became a copy of personal data outside the database's access control. Classification
schemes came from government records (NIST's impact levels in SP 800-122 §3) and payment cards;
privacy law made minimization and the distinction between pseudonymous and anonymous data a legal
matter rather than a style choice.

## Smallest example

**A hashed email is pseudonymous, not anonymous.** An analytics export replaced each address with
`sha256(email.lower())`. Reversing it needs only a list of candidate addresses:

```python
import hashlib
from collections.abc import Iterable

def reverse(hashes: set[str], candidates: Iterable[str]) -> dict[str, str]:
    found = {}
    for candidate in candidates:
        digest = hashlib.sha256(candidate.encode()).hexdigest()
        if digest in hashes:
            found[digest] = candidate
    return found
```

```typescript
import { createHash } from "node:crypto";

export function reverse(hashes: Set<string>, candidates: Iterable<string>): Map<string, string> {
  const found = new Map<string, string>();
  for (const candidate of candidates) {
    const digest = createHash("sha256").update(candidate, "utf8").digest("hex");
    if (hashes.has(digest)) found.set(digest, candidate);
  }
  return found;
}
```

1,000 hashed addresses, 270,000 made-up candidates (`first.last@example.com` and variants), AMD Ryzen
7 5800X (8 cores, 16 threads), one thread, median of 5 runs: all 1,000 recovered, in 0.138 s on Python
3.14.8 and 0.228 s on Node 24.24.0. With HMAC-SHA-256 under a key the attacker lacks, 0 recovered;
with the key, 1,000. A keyed hash moves the risk to the key, as `email_lookup` does in
[Encryption and key management](encryption-and-key-management.md).

**Allowlist logging.** Each log line carries an event name and only the fields listed, each of an
expected type, so nothing reaches the log because someone forgot to list it. An exception contributes
its type and stack frames, never its message. Python, standard `logging`:

```python
import json
import logging
import re
import traceback
from datetime import UTC, datetime

import psycopg

FIELDS: dict[str, type] = {"request_id": str, "tenant_id": int, "user_id": int, "status": int, "duration_ms": int}
EVENT, REQUEST_ID = re.compile(r"[a-z_.]{1,64}"), re.compile(r"[0-9a-f-]{36}")
class AllowlistFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        msg = record.msg if isinstance(record.msg, str) and not record.args else ""
        out: dict[str, object] = {
            "time": datetime.fromtimestamp(record.created, UTC).isoformat(timespec="milliseconds").replace("+00:00", "Z"),
            "level": record.levelname.lower().replace("warning", "warn"),
            "event": msg if EVENT.fullmatch(msg) else "invalid_event"}
        for name, kind in FIELDS.items():
            value = record.__dict__.get(name)
            if type(value) is kind and (name != "request_id" or REQUEST_ID.fullmatch(str(value))):
                out[name] = value
        exc = record.exc_info[1] if record.exc_info else None
        if exc is not None:  # the type and where it was raised; never its message or arguments
            out["error"] = type(exc).__name__
            out["frames"] = [f"{f.name}:{f.lineno}" for f in traceback.extract_tb(exc.__traceback__)]
            if isinstance(exc, psycopg.Error):
                out["sqlstate"], out["constraint"] = exc.sqlstate, exc.diag.constraint_name
        return json.dumps(out)
handler = logging.StreamHandler()
handler.setFormatter(AllowlistFormatter())
logging.basicConfig(level=logging.INFO, handlers=[handler], force=True)
```

TypeScript, pino 10.4.0. A stack trace in Node begins with the error's message, so the frames are taken
only after it. A child logger's bindings (`log.child`, pino-http's `req.log`) are serialized when the
child is made and never pass through `formatters.log`; pino resets `formatters.bindings` for children,
so the last lines put them through `allow` too:

```typescript
import { pino } from "pino";

const FIELDS: Record<string, "string" | "number"> = { request_id: "string", tenant_id: "number", user_id: "number", status: "number", duration_ms: "number" };
const [EVENT, REQUEST_ID] = [/^[a-z_.]{1,64}$/, /^[0-9a-f-]{36}$/];
function allow(obj: Record<string, unknown>): Record<string, unknown> {
  const out: Record<string, unknown> = {};
  for (const [name, kind] of Object.entries(FIELDS)) {
    const value = obj[name];
    if (typeof value === kind && (name !== "request_id" || REQUEST_ID.test(String(value)))) out[name] = value;
  }
  const err = obj.err;
  if (err instanceof Error) { // the type and where it was raised; never its message or properties
    out.error = err.constructor.name;
    const [stack, head] = [err.stack ?? "", `${err.name}: ${err.message}`];
    out.frames = stack.startsWith(head) ? stack.slice(head.length).split("\n").filter((l) => l.startsWith("    at ")).map((l) => l.trim()) : [];
    const pgErr = err as Error & { code?: unknown; constraint?: unknown };
    if (typeof pgErr.code === "string" && "constraint" in pgErr) [out.sqlstate, out.constraint] = [pgErr.code, pgErr.constraint];
  }
  return out;
}
export const log = pino({
  base: null, messageKey: "event", timestamp: pino.stdTimeFunctions.isoTime,
  serializers: { err: (e: unknown) => e }, // keep the Error itself; allow() picks from it
  formatters: { level: (label) => ({ level: label }), log: allow },
  hooks: {
    logMethod(args, method) {
      const [first, ...rest] = args as unknown[];
      const [obj, msg, extra] = typeof first === "object" && first !== null ? [first, rest[0], rest.slice(1)] : [{}, first, rest];
      const err = obj instanceof Error ? { err: obj } : obj;
      method.apply(this, [err, typeof msg === "string" && extra.length === 0 && EVENT.test(msg) ? msg : "invalid_event"]);
    },
  },
});
const makeChild = log.child; // a child's bindings never reach formatters.log, so they are filtered here
log.child = function (this: unknown, bindings: Record<string, unknown>, options?: object) {
  return Reflect.apply(makeChild, this, [allow(bindings), options]); // the same allowlist as each call
} as typeof log.child;
```

Each framework also logs unhandled errors itself, so both are routed through these loggers:

```python
import logging

import uvicorn
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

app = FastAPI()
@app.exception_handler(Exception)
async def unhandled(request: Request, exc: Exception) -> JSONResponse:
    logging.getLogger("content").error("http.unhandled", exc_info=exc)
    return JSONResponse({"title": "Internal Server Error", "status": 500}, 500)
if __name__ == "__main__":
    uvicorn.run(app, host="127.0.0.1", port=8000, log_config=None)  # uvicorn's loggers reach the root handler
```

```typescript
import type { ErrorRequestHandler } from "express";
import { log } from "./safeLog.js";

export const unhandled: ErrorRequestHandler = (err, _req, res, _next) => { // registered last
  log.error(err instanceof Error ? err : new Error("non-error thrown"), "http.unhandled");
  const status = typeof err?.status === "number" && err.status >= 400 && err.status < 500 ? err.status : 500;
  res.status(status).type("application/problem+json").json({ status });
};
```

What each version wrote, from the same inputs (an address `alice.w@example.com`, a password, a bearer
token; FastAPI 0.168.3 and uvicorn 0.58.0, Express 5.3.0, PostgreSQL 18.7). No line from either logger
contained any of them:

| Input | Without the allowlist | With it, both runtimes |
|---|---|---|
| A second sign-up with a taken address, starting schema (`email text`, `UNIQUE (tenant_id, email)`) | psycopg's `str(e)`, the default `logging.exception` and uvicorn's own traceback included `DETAIL: Key (tenant_id, email)=(1, alice.w@example.com) already exists.`; pg's `err.detail`, which pino's default serializer logs | `UniqueViolation` / `DatabaseError`, frames, `sqlstate` `23505`, the constraint name |
| The same, encrypted schema | the DETAIL quoted `email_lookup` as `\xd8c4…`, reversible with the index key | the same as above |
| `"signup %s"` with the address; an f-string or template | message logged as written | `invalid_event` |
| Fields `email`, `user_id` holding the address, nested `body.user.password`, `headers.Authorization`, `Cookie`, `Set-Cookie` | logged | dropped |
| The address and a `Cookie` header bound to a child logger (`log.child`, Python's `LoggerAdapter`) | pino wrote both, past `formatters.log` | dropped |
| Malformed JSON body | Express's default handler printed the error with the raw `body` property; Node's `JSON.parse` message quoted the input (`"alice.w@example.com" is not valid JSON`), Python's did not | `SyntaxError` and frames |
| `Error("lookup failed\n    at alice.w@…")` | a filter keeping the `    at ` lines of `err.stack` kept the address as a frame | frames only (cut after the message) |
| An exception chained to another (`from` / `cause`) | pino's default joined both messages | the outer type only |

The server logs too: at default settings PostgreSQL 18.7 wrote the same `DETAIL` line, and the
statement with `$1` placeholders, to its own log. Its log is Confidential wherever the schema holds
an address in a unique key.

**Denylist redaction, tried on the same inputs.** pino's `redact` with paths including `email`, `*.email`,
`*.password`, `req.headers.authorization` and `req.headers.cookie` replaced the address at the top level
and one level down, and missed `body.user.email`, `users[0].email`, headers built as `Authorization`
or `Cookie`, a response's `set-cookie`, the keys `Email` and `contact`, the message text and the error
message. A recursive, case-insensitive key filter in Python (`authorization`, `cookie` among its keys)
caught the nesting, the array, both cookie spellings and the capitalized keys, and still missed
`Set-Cookie`, `contact`, the message and the exception text.

### Find the bug

The allowlist gains two fields, and a middleware writes one line per request:

```typescript
const FIELDS: Record<string, "string" | "number"> = { request_id: "string", tenant_id: "number", user_id: "number", status: "number", duration_ms: "number",
  method: "string", path: "string" };
```

```typescript
import { randomUUID } from "node:crypto";
import type { RequestHandler } from "express";
import { log } from "./safeLog.js";

export const accessLog: RequestHandler = (req, res, next) => {
  const [requestId, started] = [randomUUID(), performance.now()];
  res.locals.requestId = requestId;
  res.on("close", () => {
    log.info({ request_id: requestId, method: req.method, path: req.originalUrl, status: res.statusCode,
      duration_ms: Math.round(performance.now() - started) }, "http.request");
  });
  next();
};
```

<details><summary>Answer</summary>

`req.originalUrl` is the path **and the query string**. The password-reset link from
[Account lifecycle security](../authentication/account-lifecycle-security.md) carries its one-time
token in the query, so every opened link was logged with a live token. That topic stores only a
SHA-256 digest of each token so that a leaked table holds no usable link; the log now holds the link.
The OWASP Logging Cheat Sheet (read 2026-12-20, "Data to exclude") lists "sensitive query parameter
values" among what should not be recorded.

`ATTACK`, against a local Express 5.3.0 server: the victim opened `/password-reset?token=…`; searching
the log file for `token=` gave 3 tokens, and redeeming the first changed the password
(`200 {"detail": "password changed"}`). The token was in the log for `?token=`, `/?token=`,
`?utm=x&token=`, `?%74oken=` and a route of the form `/password-reset/:token`. With `req.path`, the
query variants were gone but the path-parameter one stayed. With the route pattern, none of the five
was logged, and 0 tokens could be extracted:

```typescript
    log.info({ request_id: requestId, method: req.method, path: req.route ? req.baseUrl + String(req.route.path) : "(unmatched)",
      status: res.statusCode, duration_ms: Math.round(performance.now() - started) }, "http.request");
```

The same leak exists in Python: uvicorn 0.58.0's default access log wrote
`"GET /password-reset?token=… HTTP/1.1"`. With `log_config=None`, as above, its access lines reach the
allowlist and become `invalid_event`, so the service writes its own request line, from the route.

</details>

## Tradeoffs & when it's wrong

**For denylist redaction:** it is one configuration line, every existing log call keeps working, and
the logs keep the context that makes an incident debuggable. A recursive, case-insensitive filter
catches a listed key wherever it sits. **Against:** it removes only what someone named, in the shape
they expected. The runs above missed a two-level path, an array, a key spelled differently, message
text and exception text, and each new field is logged until someone notices.

**For allowlist logging:** a field nobody reviewed is missing, not leaked; a mistake costs a debugging
session rather than a disclosure. **Against:** events become constants and fields need a review, the
logs say less during an incident, and engineers route around it with `print`, a second logger or a
library that configures its own handler (uvicorn and Express both did).

**Tokenization or a keyed hash.** A token can be cut from the person by deleting one row, and the token
service sees every lookup; it is one more service on the request path. A keyed hash needs no lookup
and joins across datasets, but anyone with the key reverses it from a candidate list.

Recommendation, given those cases: classify fields first and collect fewer; log by allowlist in any
service whose logs leave its owners' hands; keep a denylist scan of stored logs as a second check
rather than as the control; issue random tokens for identifiers that must outlive the person's link
to them, and treat every hash of a small space (emails, phone numbers) as the value itself.

### What would change the answer

- **Do logs leave the service's owners** (a vendor, a shared platform, support staff)? If yes, log by
  allowlist, since every miss is a disclosure to someone else. If no, and retention is short, denylist
  redaction plus a scan of stored logs costs less in lost context.
- **Must records about one person be joined across datasets** (analytics, fraud)? If yes, pseudonymize
  with a keyed hash or a token, keep the key or mapping apart, and treat the result as personal data.
  If no, drop the identifier or aggregate.
- **Is the identifier drawn from a small or guessable space** (emails, phone numbers, national IDs)? If
  yes, an unkeyed hash is reversible: use a key or a random token. If it is a random ID you issued, it
  is already pseudonymous and hashing adds nothing.
- **Will a dataset be released or kept as anonymous**, outside the law's reach? If yes, test it against
  linking and singling out before calling it that. If no, keep it under the same controls as
  pseudonymous data.
- **Do engineers need request bodies to debug?** If yes, capture sampled bodies to a separate store with
  its own access control and short retention. If no, never log bodies.

## Failure modes & operational cost

- **A path around the formatter:** `print`, a library's own handler, an error tracker that captures
  local variables or request bodies (docs-only), a crash dump.
- **The database's own log** keeps `DETAIL` lines and slow-query text outside the service's logging
  rules.
- **Classification drift:** a new column, a new event field or a new export without a level.
- **Pseudonymous data treated as anonymous:** hashed emails shared with a partner.
- **Cost:** a review for each new log field, less context during incidents, a scan of stored logs, and
  a token service or key to run.

## Open questions / to verify

Checked in this session (Python 3.14.8, psycopg 3.3.10, FastAPI 0.168.3, uvicorn 0.58.0, mypy 2.5.0
`--strict`; Node 24.24.0, pino 10.4.0, Express 5.3.0, pg 8.23.1, TypeScript 7.1.2 `--strict`;
PostgreSQL 18.7): the reversal, both loggers and the table, the denylist runs, the Find the bug and
its fixes (`ATTACK`). Read 2026-12-20: SP 800-122 §2.1, §3, §4.2.1, §4.2.3, §4.2.4; GDPR Art. 4(1),
4(5), 5(1)(c), Recitals 26 and 30; CCPA §1798.140(aa) in the CPPA's January 2025 text; OWASP Logging
Cheat Sheet. Not checked:

- Error trackers and APM agents: what they capture by default (locals, bodies, headers).
- Log lines from proxies and load balancers in front of the service, which see the full URL.
- k-anonymity, differential privacy and other release techniques, which this topic does not cover.

## Sources

- [NIST SP 800-122 — Guide to Protecting the Confidentiality of PII](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-122.pdf)
- [Regulation (EU) 2016/679 (GDPR) — EUR-Lex](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679)
- [California Consumer Privacy Act, statute text — CPPA](https://cppa.ca.gov/regulations/pdf/ccpa_statute.pdf)
- [OWASP — Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [pino — Redaction](https://github.com/pinojs/pino/blob/main/docs/redaction.md)
- [Express — Error handling](https://expressjs.com/en/guide/error-handling.html)
- [uvicorn — Settings, logging](https://www.uvicorn.org/settings/#logging)
- [PostgreSQL 18 — Error Reporting and Logging](https://www.postgresql.org/docs/18/runtime-config-logging.html)
