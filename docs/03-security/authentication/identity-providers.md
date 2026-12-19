---
title: "Identity providers: what you delegate to Auth0/Clerk/Cognito/Keycloak and what stays yours"
phase: 03-security
section: authentication
status: learning
updated: 2026-12-18
---

## What it is

An identity provider runs sign-in for your app and tells it who signed in, through OpenID Connect
or SAML; the protocols are [OAuth 2.1 and OIDC](oauth-and-oidc.md). Choosing one is choosing which
of these jobs you stop doing:

| Delegated to the provider | Stays yours |
|---|---|
| Credential storage: password hashes, passkeys ([Password storage](password-storage.md)) | Authorization: roles, tenants, object-level checks ([BOLA](../authorization/broken-object-level-authorization.md)) |
| Second factors ([MFA](mfa-and-passkeys.md)) | Your user model: profile, tenant, billing, preferences |
| Recovery, verification, reset ([Account lifecycle security](account-lifecycle-security.md)) | The link from the provider's account to your user row |
| Federation: social sign-in, customers' own SAML or OIDC providers | Your app's session, and ending it ([Session cookies vs JWTs](sessions-vs-jwts.md)) |
| The sign-in and sign-up pages, throttling of guesses | Export and deletion of your users' data |

The provider identifies each account by its issuer (`iss`) and subject (`sub`). Your app keeps its
own user ID and a table from (`iss`, `sub`) to it; roles and data hang off your ID.

**The properties that actually differ** between providers:

- **Who runs it.** Self-run (Keycloak, open source) means your servers, database, upgrades and on-call;
  hosted (Auth0, Clerk, Cognito) means the vendor's, and their outage is yours.
- **Getting users in and out.** Whether password hashes can be exported, and which hash formats the
  next system can import. Without both, leaving means every user resets a password, or the old
  system keeps checking passwords at sign-in until each user has moved.
- **Federation.** Which protocols, and whether each business customer can bring its own provider.
- **The sign-in UI.** A hosted page you theme, or components inside your app.
- **Extension points.** Code that runs during sign-in (to add claims, block a sign-up, migrate a user).
- **Pricing unit.** Named, not priced: monthly active users, enterprise connections, machine-to-machine
  tokens, SMS messages; for self-run, servers, a database and people's time.
- **Where data lives**, for regulated data.

**Getting hashes out and in**, from the vendors' documentation, read 2026-12-18 (none was used):

- Auth0: password hashes are "not available through the API"; "You can still request this
  information by opening a support ticket", and "This operation is not available for our Free
  subscription tier".
- Cognito: a CSV import without hashes leaves users in `RESET_REQUIRED`. With hashes it accepts
  `BCRYPT`, `SCRYPT`, `ARGON2ID` and `PBKDF2_SHA256`, up to stated limits (bcrypt cost 12; Argon2id
  m = 19456, t = 2, p = 1; 600,000 PBKDF2 iterations); others reset, or move at sign-in through a
  migration Lambda. "password-reset operations do generate MAUs".
- Clerk's migration overview: "Auth0 and WorkOS release hashes only through a support request", and
  users copied with `clerk migrate export clerk` "reset their password or sign in another way".

**Keycloak 26.8.3**, observed in a local container: it stores new passwords as Argon2id (t = 5,
m = 7168 KiB, p = 1). Users imported through its admin API with a PBKDF2-SHA256 hash (600,000
iterations) or an Argon2id hash from argon2-cffi 25.1.0 (m = 65536, t = 3, p = 4) signed in, and
Keycloak rehashed each to its own parameters at that sign-in. A bcrypt hash was accepted at import,
then every sign-in failed as `invalid_user_credentials`, with nothing else in the log; why
(presumably no bcrypt support in the image) was not checked. `kc.sh export --users realm_file`, run with the server stopped as Keycloak's guide
recommends, wrote the hashes out.

## Why it exists (what came before)

Each application once kept its own users table and login form. Single sign-on servers inside
companies, then SAML (2005) between organizations, moved sign-in to a shared service; OpenID Connect
(2014) made the same move ordinary for web and mobile apps, and hosted identity services sold it per
user.

## Smallest example

After each sign-in the callback from [OAuth 2.1 and OIDC](oauth-and-oidc.md) passes the validated ID
token's claims to `user_for`, which finds or creates your user, and stores that user's ID in the
session. Tables are in memory here.

```python
import secrets
from dataclasses import dataclass
from typing import Any

@dataclass
class User:
    id: str
    email: str
    name: str

users: dict[str, User] = {}  # your users table, keyed by your own ID
identities: dict[tuple[str, str], str] = {}  # (iss, sub) -> users.id

def user_for(claims: dict[str, Any]) -> User:
    """Called after each sign-in with the claims of the validated ID token."""
    key = (claims["iss"], claims["sub"])
    user_id = identities.get(key)
    if user_id is None:  # first sign-in with this account: provision a local user
        user = User(secrets.token_hex(8), claims.get("email", ""), claims.get("name", ""))
        users[user.id] = user
        identities[key] = user.id
        return user
    user = users[user_id]
    user.email, user.name = claims.get("email", user.email), claims.get("name", user.name)
    return user
```

```typescript
import { randomBytes } from "node:crypto";
import type { IDToken } from "openid-client";

export type User = { id: string; email: string; name: string };
export const users = new Map<string, User>(); // your users table, keyed by your own ID
const identities = new Map<string, string>(); // JSON [iss, sub] -> users.id

// Called after each sign-in with the claims of the validated ID token.
export function userFor(claims: IDToken): User {
  const key = JSON.stringify([claims.iss, claims.sub]);
  const userId = identities.get(key);
  if (userId === undefined) { // first sign-in with this account: provision a local user
    const user = { id: randomBytes(8).toString("hex"), email: String(claims.email ?? ""),
      name: String(claims.name ?? "") };
    users.set(user.id, user);
    identities.set(key, user.id);
    return user;
  }
  const user = users.get(userId)!;
  user.email = String(claims.email ?? user.email);
  user.name = String(claims.name ?? user.name);
  return user;
}
```

Run behind the FastAPI app of [OAuth 2.1 and OIDC](oauth-and-oidc.md) and an Express app with the
same flow, against Keycloak 26.8.3, in headless Chromium 161.0.8219.4, with the same results in both:

| In Keycloak | Next sign-in in the app |
|---|---|
| `alice` signs in for the first time | new local user |
| `alice` signs in again | the same user |
| An admin changes `alice`'s email | the same user, email copied |
| An admin deletes `alice` and creates her again, same username, email and password | **a new, empty local user**: the new account has a new `sub` |

The last row is what a move between providers looks like: the same person arrives with a new `sub`
and needs her old row linked, which is the next part.

### Find the bug

The shop is moving its existing password accounts to its own Keycloak realm. Nobody is copied over:
a customer registers on the realm's sign-up page with the email of their shop account, and the first
sign-in links the two. Sign-up is open to anyone, and a new account can sign in at once. Emails in
`users` were confirmed when those accounts were made, a shop account can be recovered by a link sent
to its email, and emails are lower case on both sides (Keycloak 26.8.3 lowercased a mixed-case one).

```python
import secrets
from typing import Any

from idp_link import User, identities, users

def user_for(claims: dict[str, Any]) -> User:
    key = (claims["iss"], claims["sub"])
    user_id = identities.get(key)
    if user_id is not None:
        return users[user_id]
    user = next((u for u in users.values() if u.email == claims["email"]), None)
    if user is None:
        user = User(secrets.token_hex(8), claims["email"], claims.get("name", ""))
        users[user.id] = user
    identities[key] = user.id
    return user
```

<details><summary>Answer</summary>

An existing row is linked on `email` alone, and the claim only says what the account's owner typed.
Mallory registers on the realm with carol's email and signs in at once; the ID token carries
`"email": "carol@example.test"` with `"email_verified": false`; `user_for` finds carol's row and links
Mallory's (`iss`, `sub`) to it for good. OIDC Core 1.0 §5.7: claims such as `email` "MUST NOT be used
as unique identifiers for the End-User"; §5.1: `email_verified` true "means that the OP took
affirmative steps to ensure that this e-mail address was controlled by the End-User".

Reproduced on Keycloak 26.8.3 with sign-up turned on and `verifyEmail` at its default, off, the
attacker registering through the realm's sign-up page in headless Chromium 161.0.8219.4:

| Sign-in | Faulty | Fixed |
|---|---|---|
| `mallory2` registers with `carol@example.test` (`emailVerified` false in Keycloak) | signed in as `local-carol` | `PermissionError` (403 in the run), nothing linked |
| `dave`, whose provider account has a verified email | linked to `local-dave` | linked to `local-dave` |

Fix: link an existing row only on a verified email, and refuse otherwise. The `next(...)` line becomes:

```python
    user = next((u for u in users.values() if u.email == claims["email"]), None)
    if user is not None and claims.get("email_verified") is not True:
        raise PermissionError("confirm your email address with the identity provider first")
```

The key stays (`iss`, `sub`); a verified email only finds the row at the first link, and gives Mallory
nothing she did not have: by the setup, carol's shop account already belongs to whoever controls that
mailbox. Also require verification at sign-up: with the realm's `verifyEmail` on, Keycloak 26.8.3
stopped a new sign-up at its own page until the emailed link was followed (here, with no mail server,
"Failed to send email"). One cost remains: Mallory's account holds carol's email, and Keycloak refused
carol's own sign-up ("This email is already associated with an existing account") until an admin
removes it.

</details>

## Tradeoffs & when it's wrong

**Build sign-in, or delegate it.** For building: no per-user fees, no vendor outage between your users
and your app, your data and UI, and for email and password alone it is a modest amount of code.
Against: you then own password storage, second factors, recovery, enumeration resistance, throttling
and federation, and keep them correct as advice changes. For delegating: those come built and staffed,
and enterprise federation becomes configuration. Against: lock-in (above), cost that grows with users,
and an outage that stops every sign-in. Recommendation: delegate once you need MFA, recovery and
federation done well and nobody on the team owns them; build when sign-in is email and password and
the team can keep it current. Evaluating vendors in general is
[Phase 11 — Buy vs build](../../11-advanced/buy-vs-build.md).

**Self-run (Keycloak) or hosted.** For self-run: no per-user price, data in your infrastructure, and
hashes you can export (observed). Against: a stateful, security-critical service to upgrade, back up
and keep available, and defaults to review: on Keycloak 26.8.3 a new realm had brute-force detection
off and `verifyEmail` off. For hosted: the vendor runs, patches and scales it. Against: per-user and
per-feature pricing, export on the vendor's terms (Auth0: support ticket), and its region and limits.
Recommendation: hosted unless the team can run Keycloak like a database it is on call for, or data
must stay in its own infrastructure.

### What would change the answer

- **Do business customers need to sign in through their own SAML or OIDC provider?** Then a provider
  with per-customer federation, hosted or Keycloak. If not, the plainest option that covers MFA and
  recovery, or your own login.
- **Can the team run a stateful service with upgrades, backups and on-call?** If yes, self-run
  Keycloak is an option. If not, hosted.
- **Must identity data stay in your infrastructure or a given region?** Then self-run, or a vendor
  with that region in its contract. If not, any.
- **How likely is a move off the provider within the product's life?** Likely: before signing, get
  hash export in writing and test an import, as the bcrypt row shows. Unlikely: weigh it less.
- **Many low-value users, or few high-value ones?** Many (consumer, free tier): per-user pricing
  dominates, so self-run or your own login. Few (B2B): a hosted bill is small against revenue.
- **Do you already have password users?** Then prefer a provider that imports your hash format or
  migrates at sign-in, or link on proof as in the fix. With none, import support does not matter.

## Failure modes & operational cost

- **The provider is down.** Nobody signs in; sessions your app already issued keep working until they
  end, which argues for your own session rather than the provider's tokens on every request.
- **A silent import failure.** Keycloak accepted bcrypt hashes and then refused every sign-in; test
  one sign-in per hash format before cutting over.
- **A new `sub` for an old person.** Re-created accounts (the run above), a new provider, a switch to
  pairwise subject identifiers, or a new client in another sector (OIDC Core §8) orphan rows unless
  they are linked.
- **Configuration as security.** Redirect URIs, PKCE, sign-up, email verification and brute-force
  settings live in the provider; review them like code ([OAuth 2.1 and OIDC](oauth-and-oidc.md)).
- **Signing keys rotate.** Verifiers must refetch the provider's keys ([JWT correctly](jwt-correctly.md)).

## Open questions / to verify

Checked in this session:

- OIDC Core 1.0 errata set 2 §5.1, §5.7, §8; vendor pages below, read 2026-12-18.
- Snippets type-checked (`mypy --strict`, `tsc --strict`) and run against Keycloak 26.8.3; hash
  import, rehashing and export, realm defaults (made through the admin API) and the exercise observed.

Not checked:

- Every hosted-vendor statement is docs-only: no vendor was signed up for or called. Prices, limits
  and features change; read the current pages before deciding.
- Keycloak bcrypt support through third-party extensions; Keycloak in production mode.
- The history in "Why it exists" is from memory.

## Sources

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html), §5.1, §5.7, §8
- [Keycloak Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/)
- [Keycloak — Importing and exporting realms](https://www.keycloak.org/server/importExport)
- [Auth0 — Export data](https://auth0.com/docs/troubleshoot/customer-support/manage-subscriptions/export-data) (read 2026-12-18)
- [Amazon Cognito — Importing users from a CSV file](https://docs.aws.amazon.com/cognito/latest/developerguide/cognito-user-pools-using-import-tool.html) (read 2026-12-18)
- [Clerk — Migration overview](https://clerk.com/docs/guides/development/migrating/overview) (read 2026-12-18)
