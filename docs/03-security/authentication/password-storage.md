---
title: "Password storage: Argon2id/bcrypt, salting, peppering, work factors, rehashing on login"
phase: 03-security
section: authentication
status: learning
updated: 2026-12-18
---

## What it is

A password store keeps a *verifier*: a value that can check a submitted password but cannot be turned
back into it. The password is the credential presented at login
([Authentication vs authorization vs accounting](../foundations/authn-authz-accounting.md)); what is
stored is built from four parts.

- **A slow password-hashing function.** Each guess against a stolen hash then costs the attacker one
  full computation at the cost the server chose.
- **A salt**: a random value per password, stored next to the hash. Equal passwords get different
  hashes, so a table computed once cannot be reused across accounts. NIST SP 800-63B-4 §3.1.1.2: the
  salt "SHALL be at least 32 bits in length". The libraries below generate it.
- **The algorithm and its parameters, stored with the hash.** `$argon2id$v=19$m=19456,t=2,p=1$<salt>$<hash>`
  (PHC string format) or `$2b$10$…` (bcrypt). NIST: "A reference to the password hashing scheme used,
  including the cost factor, SHOULD be stored for each password to allow migration".
- **Optionally, a pepper**: a secret key held outside the database, combined with the password before
  hashing or used as an HMAC key over the hash after it. NIST "SHOULD perform an additional iteration
  of a keyed hashing or encryption operation using a secret key known only to the verifier", stored
  "separately from the hashed passwords", ideally in a hardware security module.

**The algorithms and their parameters**, quoted from the OWASP Password Storage Cheat Sheet (read
2026-12-18) and RFC 9106:

- **Argon2id** has three costs (RFC 9106 §3.1): memory `m` in KiB, passes `t`, lanes `p`. OWASP's
  minimum configurations, which it says "provide an equal level of defense": m=47104 (46 MiB), t=1;
  m=19456 (19 MiB), t=2; m=12288, t=3; m=9216, t=4; m=7168, t=5; all with p=1. RFC 9106 §4 gives a
  "FIRST RECOMMENDED option" of t=1, p=4, m=2^21 (2 GiB), and a "SECOND RECOMMENDED option" for
  "much less memory": t=3, p=4, m=2^16 (64 MiB), each with a 128-bit salt.
- **bcrypt** has one cost, the base-2 log of its rounds. OWASP: use it only "in legacy systems where
  Argon2 and scrypt are not available", with a work factor "as large as verification server
  performance will allow, with a minimum of 10", and note its "maximum input length of 72 bytes".
- **scrypt** if Argon2id is unavailable, and **PBKDF2** (600,000 iterations of HMAC-SHA-256) where
  FIPS-140 compliance is required; both per OWASP.

**Choosing the cost by measurement.** RFC 9106 §4's procedure fixes the memory each call can afford,
then the time, and raises `t` until the time is used up. OWASP: "Determining the optimal work factor
will require experimentation on the specific server(s)", and hashing "should take less than one
second". That is a ceiling; the floor is the parameters above.

**Rehashing on login.** The server sees the plaintext only when the user submits it, so that is when a
hash made with an old algorithm or old parameters can be replaced. OWASP calls this "the most common
approach to upgrading the work factor". Accounts that never log in keep the old hash.

**NIST SP 800-63B-4 on the password itself** (§3.1.1.1 and §3.1.1.2; the final revision, in the
pages.nist.gov edition dated 2025-08-26):

- At least 15 characters when the password is the only factor, and at least 8 when it is one of
  several. A maximum of at least 64 characters "SHOULD" be permitted.
- Composition rules: "SHALL NOT impose other composition rules (e.g., requiring mixtures of different
  character types)".
- Rotation: "SHALL NOT require subscribers to change passwords periodically", but "SHALL force a change
  if there is evidence that the authenticator has been compromised".
- Blocklist: new passwords "SHALL" be compared against "commonly used, expected, or compromised
  passwords": breach corpuses, dictionary words, and context words such as the service's name. The
  entire password is compared, not its substrings, and the rejection gives a reason.
- Also: password managers and autofill "SHALL" be allowed, the whole password "SHALL" be verified
  ("not truncate it"), Unicode "SHOULD" be NFC-normalized before hashing, and failed attempts "SHALL"
  be rate-limited ([Rate limiting and abuse prevention](../data-protection-and-operations/rate-limiting-as-security.md)).

**A breached-password check** can run against a downloaded corpus or a service. Have I Been Pwned's
Pwned Passwords API (API v3 documentation, read 2026-12-18; not called here) takes "the first 5
characters" of the password's SHA-1 hash and returns every hash suffix in that range with a count. The
client compares locally, so the service never sees the full hash. An `Add-Padding: true` header pads
each response to 800–1,000 entries, so response sizes look alike whatever the prefix.

## Why it exists (what came before)

Plaintext storage meant one database leak exposed every password, and through reuse, accounts on
other sites. Unsalted fast hashes (MD5, SHA-1) hid the text, but equal passwords had equal hashes and
precomputed tables cracked them in bulk. Salting removed the shared work, but each guess still cost one
fast hash: 0.55 µs per SHA-256 call measured below, against 15 ms for the OWASP Argon2id minimum. NIST
SP 800-63B-4 Appendix A describes attackers who "compute many billions of hashes per second" offline.
Adaptive functions let the defender set the cost: bcrypt, then the memory-hard scrypt, then Argon2,
which OWASP notes won the 2015 Password Hashing Competition. Memory hardness raises the price of
guessing on hardware with many cores and little memory per core.

## Smallest example

Hash with Argon2id at OWASP's m=19456, t=2, p=1. Accounts migrated from an older system still hold
bcrypt hashes, and `verify_password` accepts both. `needs_upgrade` reports a hash that is bcrypt or uses
other Argon2id parameters.

```python
import unicodedata

import bcrypt
from argon2 import PasswordHasher
from argon2.exceptions import VerificationError

ph = PasswordHasher(time_cost=2, memory_cost=19456, parallelism=1)

def hash_password(password: str) -> str:
    return ph.hash(unicodedata.normalize("NFC", password))

def verify_password(stored: str, password: str) -> bool:
    password = unicodedata.normalize("NFC", password)
    if stored.startswith("$2"):  # bcrypt, from the previous system
        candidate = password.encode()
        return len(candidate) <= 72 and bcrypt.checkpw(candidate, stored.encode())
    try:
        return ph.verify(stored, password)
    except VerificationError:
        return False

def needs_upgrade(stored: str) -> bool:
    return stored.startswith("$2") or ph.check_needs_rehash(stored)
```

```typescript
import * as argon2 from "argon2";
import bcrypt from "bcrypt";

const params = { type: argon2.argon2id, memoryCost: 19456, timeCost: 2, parallelism: 1 } as const;

export function hashPassword(password: string): Promise<string> {
  return argon2.hash(password.normalize("NFC"), params);
}

export async function verifyPassword(stored: string, password: string): Promise<boolean> {
  password = password.normalize("NFC");
  if (stored.startsWith("$2")) { // bcrypt, from the previous system
    return Buffer.byteLength(password) <= 72 && bcrypt.compare(password, stored);
  }
  return argon2.verify(stored, password);
}

export function needsUpgrade(stored: string): boolean {
  return stored.startsWith("$2") || argon2.needsRehash(stored, params);
}
```

Both gave the same results: right and wrong passwords told apart for both formats, `needs_upgrade`
true for bcrypt and for an Argon2id hash at m=8192, t=1, and false for a fresh hash. A bcrypt password
over 72 bytes is refused rather than checked on its first 72 bytes only, so its owner must reset it
(see Failure modes).

**Measuring the cost.** Median time to hash one password at several settings:

```python
import hashlib
import statistics
import time
from typing import Callable

import bcrypt
from argon2 import PasswordHasher

def median_ms(fn: Callable[[], object], runs: int) -> float:
    times = []
    for _ in range(runs):
        start = time.perf_counter()
        fn()
        times.append((time.perf_counter() - start) * 1000)
    return statistics.median(times)

pw = "example-only-correct-horse"
print("sha256 µs", median_ms(lambda: hashlib.sha256(pw.encode()).digest(), 1001) * 1000)
for m, t, p in [(19456, 2, 1), (47104, 1, 1), (65536, 3, 4), (2**21, 1, 4)]:
    hasher = PasswordHasher(time_cost=t, memory_cost=m, parallelism=p)
    print("argon2id", m, t, p, median_ms(lambda: hasher.hash(pw), 21))
for cost in (10, 12):
    salt = bcrypt.gensalt(cost)
    print("bcrypt", cost, median_ms(lambda: bcrypt.hashpw(pw.encode(), salt), 21))
```

| Setting | Source | Median |
|---|---|---|
| SHA-256, one call | the fast hash | 0.55 µs |
| Argon2id m=19456, t=2, p=1 | OWASP minimum | 15 ms |
| Argon2id m=47104, t=1, p=1 | OWASP minimum | 44 ms |
| Argon2id m=65536, t=3, p=4 | RFC 9106 second option | 42 ms |
| Argon2id m=2097152, t=1, p=4 | RFC 9106 first option | 789 ms |
| bcrypt cost 10 | OWASP minimum | 53 ms |
| bcrypt cost 12 | | 209 ms |

Setup: AMD Ryzen 7 5800X (8 cores, 16 threads, 32 MiB L3), Linux, a shared desktop (load average 2 to
9); Python 3.14.8, argon2-cffi 25.1.0, bcrypt 5.1.0. Three earlier runs of the same loops agreed
within 3%. These numbers describe this machine only. Two things in them matter for choosing:

- OWASP's two "equal" Argon2id settings were not equal in time here: 15 ms against 44 ms.
- The 2 GiB option holds 2 GiB for each login in progress; four concurrent logins need 8 GiB.

### Find the bug

The login route looks up the account by email, then calls `check_password`. The team wants the
migrated bcrypt hashes gone, so the check upgrades them.

```python
from dataclasses import dataclass
from typing import Protocol

@dataclass
class User:
    id: int
    password_hash: str

class Users(Protocol):
    def save_password_hash(self, user_id: int, password_hash: str) -> None: ...

def check_password(users: Users, user: User, password: str) -> bool:
    if needs_upgrade(user.password_hash):
        user.password_hash = hash_password(password)
        users.save_password_hash(user.id, user.password_hash)
    return verify_password(user.password_hash, password)
```

<details><summary>Answer</summary>

The upgrade runs before the password is verified, so it hashes whatever was submitted. For any account
whose hash needs upgrading, any password is accepted and becomes the account's password: the attacker
is signed in and the owner is locked out. That is every migrated bcrypt account, and, after any
increase in parameters, every account that has not logged in since.

Reproduced on Python 3.14.8 (argon2-cffi 25.1.0, bcrypt 5.1.0) by calling `check_password` with
`example-only-attacker-guess`. For a bcrypt hash, and for an Argon2id hash at m=8192, t=1, it returned
`True` and replaced the stored hash, after which the owner's real password failed. For a hash at the
current parameters it returned `False`. With the fix, all three refused the wrong password and kept the
hash, and the owner's own login upgraded it.

Fix: upgrade only after the password has verified against the hash it is replacing.

```python
def check_password(users: Users, user: User, password: str) -> bool:
    if not verify_password(user.password_hash, password):
        return False
    if needs_upgrade(user.password_hash):
        user.password_hash = hash_password(password)
        users.save_password_hash(user.id, user.password_hash)
    return True
```

</details>

## Tradeoffs & when it's wrong

**Argon2id or bcrypt.** The case for bcrypt: more than two decades in production, a binding for every
runtime, one parameter, and a small fixed memory use per hash, so a burst of logins costs CPU but not
memory. The case for Argon2id: it is memory-hard, so the attacker pays in memory as well as time; it
accepts passwords up to 2^32-1 bytes (RFC 9106 §3.1), not 72; it is specified in an RFC; and OWASP
lists it first. Recommendation: Argon2id for new systems, at a setting at or above an OWASP minimum,
measured on the machines that will run login. Keep bcrypt where it exists, at cost 10 or more, and
migrate on login.

**Pepper or not.** For a pepper: a leak of the database alone (an SQL injection, a stolen backup)
yields hashes that cannot be tested without the key, and NIST recommends it. Against: the key needs a
home outside the database, and a key in the same environment file or backup as the database adds
nothing. Changing it, OWASP notes, means "forcing all users whose passwords were protected by the
previous pepper to reset their passwords", and losing it does the same to everyone. An attacker who
controls the application server can use the key, wherever it is kept. Recommendation: pepper when
the key can live in a KMS or HSM ([Secrets management](../data-protection-and-operations/secrets-management.md));
skip it when the key would sit next to the data.

**Composition rules and rotation.** For them: they feel like control, and some auditors still ask for
them. Against: NIST now says "SHALL NOT" to both. Its Appendix A reports that users meet composition
rules predictably ("Password1!"), and that other mitigations, such as blocklists, hashed storage and
rate limiting, "are more effective at preventing modern brute-force attacks". Rotation remains only for
evidence of compromise.

### What would change the answer

- **Is FIPS-140 validation required?** Then PBKDF2-HMAC-SHA-256 at 600,000 or more iterations. If not,
  Argon2id.
- **How much memory can one login use at your peak login rate?** If little (small containers, many
  concurrent logins), take a low-memory OWASP point such as m=9216, t=4. If plenty, raise `m` and
  measure again.
- **Do you already hold bcrypt or weaker hashes?** Then verify both formats and upgrade on login, and
  set a date after which dormant accounts must reset. If not, store Argon2id only.
- **Can the pepper key live in a KMS or HSM, apart from the database and its backups?** Then add one.
  If it would share their storage, leave it out.
- **Does the product need its own passwords at all?** If an identity provider or passkeys can carry
  login ([Identity providers](identity-providers.md), [MFA](mfa-and-passkeys.md)), this storage
  problem moves to them. If customers expect a password with you, it stays yours.

## Failure modes & operational cost

- **bcrypt's 72 bytes, handled differently.** Node `bcrypt` 6.0.0 silently ignored bytes after the 72nd:
  a hash of 72 `a`s plus `X` verified against 72 `a`s plus `Y`. Python `bcrypt` 5.1.0 raised
  `ValueError: password cannot be longer than 72 bytes`, a 500 if login does not catch it. NIST requires
  the whole password to be verified. For legacy hashes, refuse input over 72 bytes, as the example
  does. If bcrypt stores new passwords, a 72-byte cap conflicts with NIST's SHOULD to permit 64
  characters (64 multi-byte characters exceed 72 bytes), so pre-hash as OWASP describes:
  `bcrypt(base64(hmac-sha384(data:$password, key:$pepper)), $salt, $cost)`.
- **Login as a denial-of-service lever.** OWASP: a high work factor lets an attacker exhaust "the
  server's CPU with a large number of login attempts". With Argon2id each login in progress also holds
  `m` KiB. Throttle before hashing.
- **Parameters measured on one machine, run on another.** A laptop benchmark deployed to a
  quarter-core container multiplies login latency, and a large `m` meets its memory limit.
- **Pepper lost or leaked.** Lost, every password stops verifying. Leaked, it protects nothing and
  cannot be changed without resets.

## Open questions / to verify

Checked in this session:

- OWASP Password Storage Cheat Sheet, GitHub source (last commit 2026-12-17), read 2026-12-18: the
  parameters, bcrypt limit, pepper, work-factor and upgrade passages quoted above.
- RFC 9106 §1, §3.1, §4. NIST SP 800-63B-4 (pages.nist.gov, final) §3.1.1.1, §3.1.1.2, Appendix A.
- HIBP API v3 documentation, Pwned Passwords range and padding sections, read 2026-12-18; not called.
- Snippets type-checked (`mypy --strict`, `tsc --strict`) and run, with the versions in the setup
  above. Library defaults seen: argon2-cffi and node `argon2` both default to m=65536, t=3, p=4.

Not checked:

- bcrypt's and scrypt's origins, and Argon2's competition win, are from OWASP's text and memory.
- bcrypt's small fixed memory use per hash (about 4 KiB) is from memory, not measured.
- That Argon2id costs a GPU or ASIC attacker more than bcrypt at equal login time: a design claim of
  RFC 9106, not measured.
- Why m=47104, t=1 was three times slower than m=19456, t=2 here. A guess: 19 MiB fits the 32 MiB L3
  cache and 46 MiB does not.
- HIBP's availability, rate limits and corpus coverage.

## Sources

- [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) (read 2026-12-18)
- [RFC 9106 — Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications](https://www.rfc-editor.org/rfc/rfc9106), §3.1, §4
- [NIST SP 800-63B-4 — Digital Identity Guidelines: Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html), §3.1.1, Appendix A
- [PHC string format](https://github.com/P-H-C/phc-string-format/blob/master/phc-sf-spec.md)
- [Have I Been Pwned API v3 — Pwned Passwords](https://haveibeenpwned.com/API/v3#PwnedPasswords) (read 2026-12-18)
- [argon2-cffi documentation](https://argon2-cffi.readthedocs.io/)
- [node-argon2](https://github.com/ranisalt/node-argon2)
