---
title: "JWT correctly: signing algorithms, `alg` confusion, claims validation, key rotation via JWKS"
phase: 03-security
section: authentication
status: learning
updated: 2026-12-18
---

## What it is

A JWT (RFC 7519) is a set of claims in JSON, carried as a self-contained token
([Session cookies vs JWTs](sessions-vs-jwts.md) owns that term and when to choose one). Two
containers exist:

- **JWS** (RFC 7515), *signed*: `header.payload.signature`, each part base64url (§7.1). Anyone holding
  it can read the claims; only the signature stops them being changed.
- **JWE** (RFC 7516), *encrypted*: five parts (§7.1). It hides the claims but, with a public-key
  `alg`, "anyone holding the recipient's public key can produce a token that decrypts successfully"
  (OWASP JWT Cheat Sheet, commit of 2026-12-14, read 2026-12-18). For both, RFC 7519 §11.2: "sign the
  message and then encrypt the result".

**Who holds which key.**

| Family | `alg` values | Signs | Verifies |
|---|---|---|---|
| HMAC (a MAC, not a signature) | `HS256`, `HS384`, `HS512` | the shared secret | the same secret, so every verifier can also mint tokens |
| RSA, ECDSA, EdDSA (RFC 8037) | `RS256`, `PS256`, `ES384`, `EdDSA`… | the issuer's private key | anyone with the public key |

For HMAC, OWASP: "A different secret must be used for each (issuer, audience) pair", at least as long
as the hash output (256 bits for `HS256`), never a password (RFC 8725 §3.5).

**Which algorithm** is a moving target, and the reasons differ by row. RFC 7518 §3.1 (2015) marked
`HS256` Required, `RS256` Recommended and `ES256` "Recommended+"; RFC 8725 calls none of them broken.
The OWASP cheat sheet now marks them differently, each on its own ground:

- `ES256` "Not recommended. P-256 is treated as broken; replace now." OWASP's Post-Quantum
  Cryptography Cheat Sheet (same series, read 2026-12-18) rests this on a reported, unconfirmed
  weakness: Bruce Schneier "reports hearing from a source that P-256 is weaker than expected. The
  practical impact is unknown."
- EdDSA "Not recommended", "Deprecated by this series": OWASP's own position, resting on Filippo
  Valsorda's inference of a classical weakness that "might also affect Curve25519". No break is cited.
- `RS256` "Not recommended", with no reason given; `PS256`–`PS512`, the same RSA keys with PSS
  padding, remain a "Classical fallback". HMAC stays "Recommended".
- Every classical signature, `ES384` and `PS256` included, is quantum-vulnerable: OWASP cites NIST IR
  8547 as deprecating them "after 2030" and disallowing them "after 2035". The way off is ML-DSA
  (RFC 9964, May 2026), usable only where every verifier supports it.

The snippets use `ES384`, which OWASP prefers "where classical interoperability is required"; it is
no more quantum-safe than `ES256`. Often the choice is not the verifier's: OpenID Connect Core §15.1
says "OPs MUST support signing ID Tokens with the RSA SHA-256 algorithm", and §3.1.3.7 calls `RS256`
"the default". RFC 8725 §3.2: "Applications MUST therefore be designed to enable cryptographic agility."

**`alg: none` and `alg` confusion** (RFC 8725 §2.1). The token's author writes the header, `alg`
included. An attacker sets `"alg": "none"` and drops the signature, or switches `RS256` to `HS256` and
computes an HMAC keyed with the issuer's *public* key, which a verifier trusting the header then uses
as the HMAC secret. RFC 8725 §3.1: libraries "MUST enable the caller to specify a supported set of
algorithms and MUST NOT use any other algorithms", and "each key MUST be used with exactly one
algorithm". *Observed:* jose 6.3.1's `jwtVerify`, given the public key as PEM bytes and no `algorithms`
option, accepted an `HS256` token forged that way, and rejected it with `algorithms: ["ES384"]`.
PyJWT 2.15.1 refused it even with `HS256` allowed: it detects PEM and JWK keys used as HMAC secrets.

**Claims to validate.** The signature says who made the token; the claims say whether this service
should accept it now.

| Check | Rule |
|---|---|
| `exp`, `nbf` | Reject on or after `exp`, and before `nbf`. RFC 7519 §4.1.4–§4.1.5 allow "some small leeway, usually no more than a few minutes, to account for clock skew" |
| `iat` | Optional (§4.1.6). Libraries differ: see the run below |
| `iss` | Exactly the issuer this service trusts, compared as a whole case-sensitive string (OWASP) |
| `aud` | Contains this service's identifier. RFC 8725 §3.9: if an issuer issues JWTs for more than one relying party, "it MUST reject the JWT" whose audience is "not present or not associated with the recipient" |
| `sub` | Present: the user the token speaks for |
| `typ` | Explicit typing (RFC 8725 §3.11), so an ID token or a reset-link JWT from the same issuer is not taken as an access token. RFC 9068 §4: access tokens carry `at+jwt`, and a resource server "MUST verify that the 'typ' header value is 'at+jwt' or 'application/at+jwt'" |

**Key rotation via JWKS.** The issuer publishes its public keys as a JSON Web Key Set (RFC 7517) at a
configured URL, and puts a `kid` in each header, "a hint indicating which key was used" (RFC 7515
§4.1.4). OpenID Connect Core 1.0 (errata set 2) §10.1.1 describes rotation: add the new key to the set,
start signing with its `kid`, and the verifier "knows to go back to the jwks_uri location to
re-retrieve the keys when it sees an unfamiliar kid value". The set "SHOULD
retain recently decommissioned signing keys for a reasonable period of time". Verifiers cache the set:
PyJWT 2.15.1's `PyJWKClient` for 300 s by default (`lifespan`), jose 6.3.1's `createRemoteJWKSet` for
600 s (`cacheMaxAge`). Both refetch when a token names an unknown `kid`, but not within 30 s of the last
fetch (`cooldown_duration`, `cooldownDuration`).

## Why it exists (what came before)

RFCs 7515–7519 (May 2015) came from the JOSE and OAuth working groups; after libraries that trusted
the header's `alg` fell to the attacks above (RFC 8725 §2.1 cites CVE-2015-9235), RFC 8725 (February
2020) collected the fixes.

## Smallest example

An issuer that signs `ES384` access tokens and publishes its JWKS, and a verifier that fetches the
JWKS and checks algorithm, signature, `iss`, `aud`, times and `typ`. In practice they are separate
services, and the verifier never sees the private key.

```python
import time
from typing import Any

import jwt
from cryptography.hazmat.primitives.asymmetric import ec

ISSUER = "https://auth.example.test"
AUDIENCE = "https://api.example.test"

# Issuer: holds the private key, publishes the public half as a JWKS.
signing_key = ec.generate_private_key(ec.SECP384R1())
KID = "example-only-2026-12"

def jwks_document() -> dict[str, Any]:
    public = jwt.algorithms.ECAlgorithm.to_jwk(signing_key.public_key(), as_dict=True)
    return {"keys": [{**public, "kid": KID, "alg": "ES384", "use": "sig"}]}

def issue_access_token(user_id: str, ttl: int = 300) -> str:
    now = int(time.time())
    claims = {"iss": ISSUER, "aud": AUDIENCE, "sub": user_id, "iat": now, "exp": now + ttl}
    return jwt.encode(claims, signing_key, algorithm="ES384",
                      headers={"kid": KID, "typ": "at+jwt"})

# Verifier: knows the issuer, its JWKS URL and the one algorithm it uses.
jwks = jwt.PyJWKClient(f"{ISSUER}/.well-known/jwks.json", lifespan=600)

def verify_access_token(token: str) -> dict[str, Any]:
    key = jwks.get_signing_key_from_jwt(token)
    verified = jwt.decode_complete(
        token, key, algorithms=["ES384"], issuer=ISSUER, audience=AUDIENCE,
        leeway=30, options={"require": ["iss", "aud", "sub", "iat", "exp"]})
    if str(verified["header"].get("typ")).lower() not in ("at+jwt", "application/at+jwt"):
        raise jwt.InvalidTokenError("not an access token")
    payload: dict[str, Any] = verified["payload"]
    return payload
```

```typescript
import { SignJWT, createRemoteJWKSet, exportJWK, generateKeyPair, jwtVerify } from "jose";

const ISSUER = "https://auth.example.test";
const AUDIENCE = "https://api.example.test";

// Issuer: holds the private key, publishes the public half as a JWKS.
const { publicKey, privateKey } = await generateKeyPair("ES384");
const KID = "example-only-2026-12";

export async function jwksDocument() {
  return { keys: [{ ...(await exportJWK(publicKey)), kid: KID, alg: "ES384", use: "sig" }] };
}

export function issueAccessToken(userId: string, ttlSeconds = 300): Promise<string> {
  const now = Math.floor(Date.now() / 1000);
  return new SignJWT().setProtectedHeader({ alg: "ES384", kid: KID, typ: "at+jwt" })
    .setIssuer(ISSUER).setAudience(AUDIENCE).setSubject(userId)
    .setIssuedAt(now).setExpirationTime(now + ttlSeconds).sign(privateKey);
}

// Verifier: knows the issuer, its JWKS URL and the one algorithm it uses.
const jwks = createRemoteJWKSet(new URL(`${ISSUER}/.well-known/jwks.json`), {
  cacheMaxAge: 600_000,
});

export async function verifyAccessToken(token: string) {
  const { payload } = await jwtVerify(token, jwks, {
    algorithms: ["ES384"], issuer: ISSUER, audience: AUDIENCE, typ: "at+jwt",
    clockTolerance: 30, requiredClaims: ["sub", "iat", "exp"],
  });
  return payload;
}
```

Run with PyJWT 2.15.1 (cryptography 51.0.1) on Python 3.14.8 and jose 6.3.1 on Node 24.24.0, the
JWKS served from 127.0.0.1. The 30 s leeway and 300 s lifetime are examples; lifetimes are in
[Refresh tokens](refresh-tokens.md). jose checks `iat` only when `maxTokenAge` is set:

| Token presented | PyJWT | jose |
|---|---|---|
| Issued by `issue_access_token` | accepted | accepted |
| `alg: none`, no signature | rejected | rejected |
| `HS256`, HMAC keyed with the issuer's public key (PEM or JWK) | rejected | rejected |
| Signed by another `ES384` key, with the issuer's `kid` | rejected | rejected |
| `aud` of another API, `iss` of another issuer, or `aud`/`sub` missing | rejected | rejected |
| `exp` 20 s ago / 40 s ago | accepted / rejected | accepted / rejected |
| `nbf` 20 s ahead / 60 s ahead | accepted / rejected | accepted / rejected |
| `iat` 60 s ahead | rejected | **accepted** |
| `typ` `JWT` (as an ID token might carry), or no `typ` | rejected | rejected |
| `typ` `application/at+jwt` or `AT+JWT` | accepted | accepted |

Then the issuer rotated badly: it replaced its key in the JWKS and signed with the new `kid` at once,
a second after the verifier's last fetch. In both libraries, 1 s later a new token was rejected
(unknown `kid`, refetch held back by the cooldown) and an old one accepted from the cache. At 32 s the
verifier refetched: new tokens passed, and old tokens still before their `exp` were rejected.

### Find the bug

A B2B app lets each customer company, a tenant, sign its staff in through the company's own identity
provider. When a tenant is set up, it registers an issuer URL and a JWKS URL; a token from that issuer
gives access to that tenant's data only. JWKS URLs are checked at registration: HTTPS, on the
tenant's verified domain, resolving to a public address. Tenants run their identity providers
themselves. A scheduled job calls `refreshKeys` every five minutes, and tenants publish a new key a day
before they sign with it. Every route calls `tenantUser`.

```typescript
import { createLocalJWKSet, jwtVerify, type JSONWebKeySet } from "jose";

export type Tenant = { id: string; issuer: string; jwksUrl: string };
const AUDIENCE = "https://api.example.test";
let keys = createLocalJWKSet({ keys: [] });

export async function refreshKeys(tenants: Tenant[]): Promise<void> {
  const sets = await Promise.all(tenants.map(async (tenant) => {
    const res = await fetch(tenant.jwksUrl);
    return (await res.json()) as JSONWebKeySet;
  }));
  keys = createLocalJWKSet({ keys: sets.flatMap((set) => set.keys) });
}

export async function tenantUser(token: string, tenants: Tenant[]) {
  const { payload } = await jwtVerify(token, keys, {
    algorithms: ["ES384"], audience: AUDIENCE, typ: "at+jwt", clockTolerance: 30,
    requiredClaims: ["iss", "sub", "iat", "exp"],
  });
  const tenant = tenants.find((t) => t.issuer === payload.iss);
  if (!tenant) throw new Error("unknown issuer");
  return { tenantId: tenant.id, userId: String(payload.sub) };
}
```

<details><summary>Answer</summary>

The verifying key is picked by `kid` from all tenants' keys together, and `iss` is checked only
afterwards: nothing ties the key to the issuer. Any tenant's admin can have their own identity provider
sign a token with another tenant's `iss` and any `sub`; it verifies against the attacker's published
key, and the API serves the other tenant's data. RFC 8725 §3.8: the application "MUST validate that the
cryptographic keys used for the cryptographic operations in the JWT belong to the issuer". OWASP calls
this issuer confusion: "never verify against a union of keys from several issuers".

Reproduced with jose 6.3.1 and two tenants' JWKS on 127.0.0.1: a token signed with `mallory`'s key
and `kid`, claiming `acme`'s `iss` and `"sub": "acme-alice"`, gave `{"tenantId":"acme","userId":
"acme-alice"}`. With the fix it was rejected (`ERR_JWKS_NO_MATCHING_KEY`), each tenant's own tokens
still worked, and forgeries reusing `acme`'s `kid`, or with none, failed signature verification.

Fix: keep one key set per issuer, choose it by the token's unverified `iss`, which only selects among
registered tenants, then verify with that set and that issuer.

```typescript
import { createLocalJWKSet, decodeJwt, jwtVerify, type JSONWebKeySet } from "jose";

let keysByIssuer = new Map<string, ReturnType<typeof createLocalJWKSet>>();

export async function refreshKeys(tenants: Tenant[]): Promise<void> {
  keysByIssuer = new Map(await Promise.all(tenants.map(async (tenant) => {
    const res = await fetch(tenant.jwksUrl);
    return [tenant.issuer, createLocalJWKSet((await res.json()) as JSONWebKeySet)] as const;
  })));
}

export async function tenantUser(token: string, tenants: Tenant[]) {
  const tenant = tenants.find((t) => t.issuer === decodeJwt(token).iss);
  const keys = tenant && keysByIssuer.get(tenant.issuer);
  if (!tenant || !keys) throw new Error("unknown issuer");
  const { payload } = await jwtVerify(token, keys, {
    algorithms: ["ES384"], issuer: tenant.issuer, audience: AUDIENCE, typ: "at+jwt",
    clockTolerance: 30, requiredClaims: ["sub", "iat", "exp"],
  });
  return { tenantId: tenant.id, userId: String(payload.sub) };
}
```

</details>

## Tradeoffs & when it's wrong

**HMAC or a public-key signature.** For HMAC: one secret, the smallest tokens and code, and no key set
to publish; it fits when the issuer is the only verifier, as in
[Session cookies vs JWTs](sessions-vs-jwts.md). Against: every holder of the secret can mint tokens, and
secrets must be distributed and rotated in private. For public keys: verifiers hold nothing secret, one
JWKS serves any number of them, and rotation is a `kid` change. Against: a JWKS endpoint every verifier
depends on, key pairs to manage, larger tokens, and shifting algorithm advice (OWASP, above).
Recommendation: HMAC only when issuer and verifier are one service; otherwise public keys, with the
allowed algorithms pinned per issuer. Which public-key algorithm depends on what the issuer can sign
with and every verifier can check; plan the move to ML-DSA as a migration timed by NIST IR 8547.

**JWS or JWE.** JWE hides claims from the client and intermediaries, at the cost of a decryption key at
each recipient and nested processing. OWASP: use it "only when the claims must travel with the token
to a party that cannot resolve them with the issuer"; otherwise an opaque token hides them for less.

**Leeway** tolerates clock drift between issuer and verifier, and extends every token past `exp` by
as much; how well the clocks are synchronized sets it. **JWKS cache lifetime:** long means fewer
fetches and riding out JWKS outages; short means a withdrawn key stops verifying sooner.

### What would change the answer

- **Is the issuer the only service that verifies the token?** Then HMAC with a random 256-bit secret
  is the simplest correct choice. If other services or other companies verify it, a public-key
  algorithm, so that no verifier can mint tokens.
- **Must the claims be hidden from the client or intermediaries?** Then an opaque token, or JWE
  (signed, then encrypted) when the recipient cannot call the issuer. If the claims reveal nothing
  sensitive, a plain JWS.
- **Does the issuer mint several kinds of JWT (ID tokens, access tokens, reset links), or tokens for
  several APIs?** Then distinct `typ` and `aud` values per kind and per API, checked by every verifier
  (RFC 8725 §3.12). If it mints one kind for one API, no token from it can be mistaken for another.
- **Do verifiers accept tokens from more than one issuer?** Then one key set per issuer, selected by
  `iss` before verification, as in the fix. With a single issuer, one configured JWKS URL is enough.
- **Do you choose the signing algorithm, or does an identity provider?** If the provider does, pin
  what it signs with (often `RS256`, the OpenID Connect default) and track its migration. If you do,
  `ES384` or `PS256` today, and ML-DSA once every verifier supports it.
- **Must a leaked signing key stop verifying within minutes?** Then short JWKS cache and token
  lifetimes, paid for in fetches. If hours are acceptable, a longer cache rides out JWKS outages.

## Failure modes & operational cost

- **Signing with a new key before verifiers have it.** New tokens failed for 30 s in the run. Publish
  the new key, sign with it once every verifier's cache has turned over (600 s in the snippets), and
  keep the old key published until the last token it signed has expired.
- **Withdrawing a compromised key.** Verifiers kept accepting its tokens from their cached JWKS: still
  at 305 s after removal, rejected at 601 s, with a 600 s cache, in both libraries. With PyJWT's
  `cache_keys=True` (an LRU of keys with no expiry) it was still accepted at 601 s.
- **Header fields as trust.** `jku`, `x5u` and `jwk` name or carry a key the token's author chose;
  trusting them lets anyone sign (OWASP), and fetching `jku` or `x5u` invites server-side request
  forgery. A `kid` used in a query invites SQL or LDAP injection (RFC 8725 §3.10).
- **A weak HMAC secret.** One captured token allows an offline guess at the secret (RFC 8725 §2.2);
  once found, the attacker mints tokens.
- **A JWKS outage.** Once caches expire, a verifier that cannot get keys must reject tokens, not skip
  the check ([Defense in depth, least privilege, fail-closed](../foundations/security-principles.md)).

## Open questions / to verify

Checked in this session:

- RFC 7515 §4.1.4, §7.1; RFC 7516 §7.1; RFC 7518 §3.1; RFC 7519 §4.1.3–§4.1.6, §11.2; RFC 8037; RFC
  8725 §2.1, §2.2, §3.1, §3.2, §3.5, §3.8–§3.12; RFC 9068 §4; RFC 9964's title and date; OpenID Connect
  Core 1.0 errata set 2 §3.1.3.7, §10.1.1, §15.1; OWASP JWT Cheat Sheet (GitHub source, last commit
  2026-12-14) and Post-Quantum Cryptography Cheat Sheet, Stage 2 (read 2026-12-18).
- Snippets type-checked (`mypy --strict`, `tsc --strict`) and run; rotation and withdrawal run in real
  time; library defaults read in source and confirmed by counting JWKS fetches; Find the bug reproduced
  and the fix shown to stop it.

Not checked:

- draft-ietf-oauth-rfc8725bis-10 would obsolete RFC 8725 if approved; only §2.11, §3.8, §3.11 read.
- NIST IR 8547, which OWASP cites for the 2030 and 2035 dates; the Schneier and Valsorda posts and the
  NSA advisory OWASP cites for P-256. ML-DSA support in PyJWT and jose.
- What an identity provider such as Keycloak does with `typ`, key rotation and JWKS caching headers.
- The history in "Why it exists" is from memory, apart from the RFC dates and the CVE RFC 8725 cites.

## Sources

- [RFC 7515 — JSON Web Signature](https://www.rfc-editor.org/rfc/rfc7515), §4.1.4, §4.1.9, §7.1
- [RFC 7516 — JSON Web Encryption](https://www.rfc-editor.org/rfc/rfc7516), §7.1
- [RFC 7517 — JSON Web Key](https://www.rfc-editor.org/rfc/rfc7517)
- [RFC 7518 — JSON Web Algorithms](https://www.rfc-editor.org/rfc/rfc7518), §3.1
- [RFC 7519 — JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519), §4.1, §11.2
- [RFC 8725 — JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725)
- [RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens](https://www.rfc-editor.org/rfc/rfc9068), §4
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html), §3.1.3.7, §10.1.1, §15.1
- [OWASP Post-Quantum Cryptography Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Post_Quantum_Cryptography_Cheat_Sheet.html), Stage 2 (read 2026-12-18)
- [OWASP JSON Web Token Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html) (read 2026-12-18)
- [draft-ietf-oauth-rfc8725bis-10](https://datatracker.ietf.org/doc/draft-ietf-oauth-rfc8725bis/)
- [PyJWT documentation](https://pyjwt.readthedocs.io/)
- [jose (panva)](https://github.com/panva/jose)
