---
title: Timing attacks and constant-time comparison
phase: 03-security
section: application-vulnerabilities
status: learning
updated: 2026-12-19
---

## What it is

A timing attack learns a secret from how long a check takes to fail. A comparison that stops at the
first byte that differs takes a little longer for each leading byte the guess has right, so an
attacker who can see that difference recovers the secret one byte at a time: for a 64-character hex
token, at most 16 guesses per position, 1,024 in all, instead of 16⁶⁴. CWE-208,
"Observable Timing Discrepancy", a child of CWE-203, "Observable Discrepancy".

A **constant-time comparison** takes the same time whatever the content of its inputs. Python's
`hmac.compare_digest` "uses an approach designed to prevent timing analysis by avoiding
content-based short circuiting behaviour" (Python 3.14 docs); Node's `crypto.timingSafeEqual` "does
not leak timing information that would allow an attacker to guess one of the values" (Node 24 docs).
Neither is constant-time in the *length*, and the two handle unequal lengths differently:

- `compare_digest` returns `False`. Its docs: "If a and b are of different lengths, or if an error
  occurs, a timing attack could theoretically reveal information about the types and lengths of a and
  b—but not their values." It raised `TypeError` on a `str` with non-ASCII characters and on a `str`
  against `bytes` (observed, Python 3.14.8).
- `timingSafeEqual` throws `RangeError` `ERR_CRYPTO_TIMING_SAFE_EQUAL_LENGTH` (observed, Node
  24.24.0). An unhandled throw is a 500, and a 500 for "wrong length" against a 401 for "wrong
  content" tells the caller the length. The docs add: "Use of `crypto.timingSafeEqual` does not
  guarantee that the *surrounding* code is timing-safe."

So the length is settled before the comparison: by a format check that only one length passes (a
digest, a token of fixed shape), or by comparing **fixed-length digests**: an HMAC, or a SHA-256 of
each side, so that values of any length compare as 32 bytes.

**Where it matters:** any check of a secret the caller supplies. API keys; webhook signatures
(verification end to end, with timestamps and replay windows, is [Phase 5 — Webhooks you
receive](../../05-api-design/receiving-webhooks.md)); password-reset and email-verification tokens
([Account lifecycle security](../authentication/account-lifecycle-security.md)); CSRF tokens
([CSRF](csrf.md) compares them with these functions); TOTP codes ([MFA and
passkeys](../authentication/mfa-and-passkeys.md)). A secret **looked up by its value** in a database
index (`WHERE key = $1`) is compared inside the index by the database, early exit included, before
the application sees anything. The fix is to look the record up by something public, or by a hash of
the secret, and compare the secret, or its hash, in the application.

**What it does not fix.** Different work on different paths: a login that skips the password hash for
an unknown user, a reset that sends email only for a known address. Those leak which accounts exist
through timing that has nothing to do with the comparison; they are [Account lifecycle
security](../authentication/account-lifecycle-security.md)'s, measured there at about 17 ms against
0.9 ms.

## Why it exists (what came before)

Comparing with `==`, `memcmp` or `strcmp` is correct and fast, and fast means stopping early. Remote
timing attacks on cryptographic code were shown in the 1990s and 2000s, and HMAC verification bugs in
web frameworks followed, after which languages added comparison functions for secrets (Python's in
3.3, Node's in 6.6.0, per their docs). The history beyond those two dates is from memory.

## Smallest example

**How far an early exit leaks.** Each comparison was timed with a guess wrong at the first character
and one wrong only at the last. In process: 2,000 interleaved batches of 1,000 calls per guess, median
nanoseconds per call (10th–90th percentile in the logs):

| Comparison | Python 3.14.8, first / last | Node 24.24.0, first / last |
|---|---|---|
| 64 characters: `==` on `str`, `===` | 38.7 / 39.0 | 1.2 / 1.2 |
| 64: `==` on `bytes`, `Buffer.equals` | 40.4 / 42.1 | 41.9 / 42.1 |
| 64: `compare_digest`, `timingSafeEqual` | 59.3 / 59.3 | 71.0 / 71.0 |
| 64: a character-by-character loop | 293.7 / 1517.3 | 7.9 / 184.3 |
| 4,096 characters: `==` on `str`, `===` | 43.0 / 79.5 | 8.1 / 137.9 |
| 4,096: `compare_digest`, `timingSafeEqual` | 2052.1 / 2052.5 | 2181.7 / 2181.1 |

At 64 characters, the medians differed by 0.3 ns for `str ==` and 0.0 ns for `===`, with overlapping
percentile ranges: too small to distinguish here; `bytes ==` differed by 1.7 ns with ranges that did
not overlap. Over 127.0.0.1, a server compared an `X-API-Key` header with a 64-character key; a
client sent 20,000 requests per guess, shuffled, on one keep-alive connection, after about 1,000
warm-ups. Medians were 396–408 µs per request for FastAPI and 110–115 µs for Express. Difference of
medians, last-wrong minus first-wrong, in three runs; an asterisk marks a bootstrap 95% interval
(1,000 resamples) that excluded zero:

| Server compares with | FastAPI 0.168.3, uvicorn 0.58.0 (µs) | Express 5.3.0 (µs) |
|---|---|---|
| `==`, `===` | +0.29, 0.00, −0.27 | +0.14\*, −0.13, +0.10 |
| a character loop | +2.07\*, +1.80\*, +1.61\* | +0.24\*, +0.22\*, +0.31\* |
| `compare_digest`, `timingSafeEqual` | +0.34, −0.03, −0.71\* | +0.13, +0.06, +0.03 |
| control: two guesses both wrong at the first character (runs 2–3) | `==`: +0.11, −0.47\*; loop: +0.26, −0.33; constant-time: −0.15, −0.62\* | `===`: −0.07, −0.05; loop: 0.00, +0.13; constant-time: −0.10, +0.01 |

Setup: AMD Ryzen 7 5800X (8 cores, 16 threads), Linux, a shared desktop (load average 0.9 to 1.7),
one uvicorn worker, client and servers on the same machine. Only the character loop moved the same
way in every run; it was visible over loopback at 0.22–0.31 µs in Node, about the 176 ns it
cost in process. The built-in comparisons on 64 characters were not distinguishable here, and the control pair
shows that single runs produce "significant" differences of up to 0.7 µs from noise. That is this
machine, loopback and 20,000 samples, not a proof of safety: an attacker with more samples, a
co-located host or a longer secret sees more, and the constant-time function costs one call.

**The checks**, for an API key `ak_<16 hex id>_<43-character secret>` whose database row holds only a
SHA-256 of the secret, and a webhook signed with HMAC-SHA256. Python:

```python
import hashlib
import hmac
import re
from collections.abc import Mapping
from dataclasses import dataclass

API_KEY = re.compile(r"ak_([0-9a-f]{16})_([A-Za-z0-9_-]{43})")
SIGNATURE = re.compile(r"sha256=([0-9a-f]{64})")
WEBHOOK_KEY = b"example-only-webhook-signing-key"  # from the secret store

@dataclass(frozen=True)
class StoredKey:
    client_id: str
    secret_sha256: bytes  # the database keeps only this hash

def single(values: list[str]) -> str | None:  # values = request.headers.getlist("x-api-key")
    return values[0] if len(values) == 1 else None

def client_for(header: str | None, keys: Mapping[str, StoredKey]) -> str | None:
    match = API_KEY.fullmatch(header or "")
    if match is None:
        return None
    stored = keys.get(match[1])  # found by the public half, never by the secret
    digest = hashlib.sha256(match[2].encode()).digest()
    if stored is None or not hmac.compare_digest(digest, stored.secret_sha256):
        return None
    return stored.client_id

def valid_signature(raw_body: bytes, header: str | None) -> bool:
    match = SIGNATURE.fullmatch(header or "")
    expected = hmac.new(WEBHOOK_KEY, raw_body, hashlib.sha256).hexdigest()
    return match is not None and hmac.compare_digest(match[1], expected)
```

TypeScript:

```typescript
import { createHash, createHmac, timingSafeEqual } from "node:crypto";

const API_KEY = /^ak_([0-9a-f]{16})_([A-Za-z0-9_-]{43})$/;
const SIGNATURE = /^sha256=([0-9a-f]{64})$/;
const WEBHOOK_KEY = Buffer.from("example-only-webhook-signing-key"); // from the secret store

export type StoredKey = { clientId: string; secretSha256: Buffer }; // the database keeps only this hash

export const single = (values: string[] | undefined) => // values = req.headersDistinct["x-api-key"]
  (values?.length === 1 ? values[0] : undefined);

export function clientFor(header: string | undefined, keys: ReadonlyMap<string, StoredKey>): string | undefined {
  const match = API_KEY.exec(header ?? "");
  if (match === null) return undefined;
  const stored = keys.get(match[1]); // found by the public half, never by the secret
  const digest = createHash("sha256").update(match[2]).digest();
  if (stored === undefined || !timingSafeEqual(digest, stored.secretSha256)) return undefined;
  return stored.clientId;
}

export function validSignature(rawBody: Buffer, header: string | undefined): boolean {
  const match = SIGNATURE.exec(header ?? "");
  const expected = createHmac("sha256", WEBHOOK_KEY).update(rawBody).digest();
  return match !== null && timingSafeEqual(Buffer.from(match[1], "hex"), expected);
}
```

The pattern runs first, so every comparison sees equal lengths and ASCII, and neither function can
throw. The key's lookup uses the public id; the secret half never reaches an index. An unknown id
returns sooner than a wrong secret; the id is not secret, so that leaks nothing worth having.
`single` exists because the frameworks disagree on a repeated header: given two `X-API-Key` headers,
Starlette's `headers.get` returned the first and Express's `req.get` joined them as `first, second`.

Both versions gave the same answer for 28 inputs: a valid key and signature; a wrong last character
of either; an unknown id; upper-case hex; one character short or long; a trailing newline; a leading
space; non-ASCII; empty, absent or repeated headers; two values joined with `, `; `sha256=` and
`sha256=zz`; a signature without its prefix; and a valid signature over a different body.

### Find the bug

A payment provider signs each delivery with HMAC-SHA256 over the raw body and sends
`X-Signature: sha256=<hex>`. Replay protection is left to [Phase 5 — Webhooks you
receive](../../05-api-design/receiving-webhooks.md).

```typescript
import { createHmac, timingSafeEqual } from "node:crypto";
import express, { type Express } from "express";

export function addPaymentWebhook(app: Express, key: Buffer, handle: (event: unknown) => Promise<void>) {
  app.post("/webhooks/payments", express.raw({ type: "application/json", limit: "1mb" }), async (req, res) => {
    if (!Buffer.isBuffer(req.body)) return void res.status(415).end();
    const given = Buffer.from((req.get("x-signature") ?? "").replace(/^sha256=/, ""), "hex");
    const expected = createHmac("sha256", key).update(req.body).digest();
    if (!timingSafeEqual(given, expected.subarray(0, given.length))) return void res.status(401).end();
    await handle(JSON.parse(req.body.toString("utf8")));
    res.status(204).end();
  });
}
```

<details><summary>Answer</summary>

The comparison length comes from the attacker. `expected.subarray(0, given.length)` avoids the
`RangeError`, but it compares only as many bytes as were sent, and `Buffer.from(…, "hex")` stops at
the first character that is not hex (`"zz"` decoded to zero bytes, `"abzz"` to one). Against a local
Express 5.3.0 server, a forged delivery was handled with no `X-Signature` header, with `sha256=`, and
with `sha256=zz`: `timingSafeEqual` of two empty buffers returned `true`. A one-byte signature
matched on the 32nd try of 256. Four forged deliveries, made without the key, reached `handle`.

Fix: accept exactly 64 hex digits, then compare all 32 bytes.

```typescript
    const match = /^sha256=([0-9a-f]{64})$/.exec(req.get("x-signature") ?? "");
    const expected = createHmac("sha256", key).update(req.body).digest();
    if (match === null || !timingSafeEqual(Buffer.from(match[1], "hex"), expected)) return void res.status(401).end();
```

With the fix, each of those, an odd-length signature, a wrong 64-digit one, another body's signature,
trailing characters and a repeated header returned 401, none of the 256 one-byte guesses passed, and
the genuine delivery still returned 204. An upper-case signature is now refused too; a provider that
sends one needs `[0-9a-fA-F]` in the pattern.

</details>

## Tradeoffs & when it's wrong

**For a plain `==`.** It is what everyone reads correctly, and on this machine a 64-character
comparison with `==` or `===` was not distinguishable over loopback with 20,000 samples per guess. A
high-entropy, throttled secret gives an attacker few samples to average.

**For a constant-time function.** It costs one call and tens of nanoseconds, it removes the need to
argue about the attacker's network position, sample budget and the secret's length, and it is what
every reviewer will expect. The measurements do not show `==` is safe; they show the leak is below
what this setup resolved, and the character loop shows that differences of a few hundred nanoseconds
already were resolved.

**A format check or a digest of both sides.** A format check rejects malformed input before any
comparison, gives the same answer in both runtimes and keeps the length public by design. Hashing
both sides needs no format, but a wrong-format input is then only "wrong", not "malformed", and the
two digests cost a hash each.

**Random delays.** Adding noise raises the samples needed and does not remove the signal: in the runs
above, the loop's difference was 36 to 61 times smaller than the 10th–90th percentile spread on
FastAPI and 52 to 176 times smaller on Express, and was still found. It also slows every honest
request.

## Failure modes & operational cost

- **A throw that leaks.** `timingSafeEqual` on unequal lengths, or `compare_digest` on non-ASCII
  `str`, turns a wrong length or a stray character into a 500.
- **Decoding before comparing.** Hex or base64 decoders that skip or stop at bad characters, as in the
  Find the bug: compare the decoded length with the expected one, or check the text first.
- **Lookup by the secret.** `WHERE token = $1` puts the secret in an index comparison; store a hash
  and look up by it, or split the credential into a public id and a secret.
- **Different paths, different work.** An early return for an unknown account, or an email sent only
  for a known one: [Account lifecycle security](../authentication/account-lifecycle-security.md).
- **Short secrets.** A six-digit code compared in constant time is still guessed in a million tries;
  throttling is [Rate limiting and abuse prevention](../data-protection-and-operations/rate-limiting-as-security.md).

Running cost: none measurable per request (a 64-byte constant-time comparison took 59–71 ns here);
the cost is review, to find each comparison of a caller-supplied secret.

## Open questions / to verify

Checked (Python 3.14.8, Node 24.24.0, mypy 2.5.0 and TypeScript 7.1.2 `--strict`, FastAPI 0.168.3,
uvicorn 0.58.0, Express 5.3.0): both timing tables, the 28-input parity run, the length and type
errors of both functions, `Buffer.from` hex truncation, repeated-header handling, and the Find the bug
and its fix against local servers. Read 2026-12-19: Python 3.14 `hmac` docs, Node 24 `crypto` docs
(quoted), CWE-208 and CWE-203 (CWE 5.1).

Not checked:

- Timing over a real network, under load, or on another CPU; the per-byte step of an attack.
- Whether PostgreSQL's B-tree comparison of a looked-up secret is measurable through an API.
- Whether V8 or CPython change string comparison between versions (the 64-character `===` result may
  depend on V8 internals).
- The history paragraph beyond the two documented version numbers.

## Sources

- [Python 3.14 — `hmac.compare_digest`](https://docs.python.org/3.14/library/hmac.html#hmac.compare_digest)
- [Node.js 24 — `crypto.timingSafeEqual`](https://nodejs.org/docs/latest-v24.x/api/crypto.html#cryptotimingsafeequala-b)
- [CWE-208 — Observable Timing Discrepancy](https://cwe.mitre.org/data/definitions/208.html)
- [CWE-203 — Observable Discrepancy](https://cwe.mitre.org/data/definitions/203.html)
- [Node.js 24 — `message.headersDistinct`](https://nodejs.org/docs/latest-v24.x/api/http.html#messageheadersdistinct)
