# Authentication

Files are created when the topic is studied — see [CLAUDE.md](../../../CLAUDE.md).

- [Password storage: Argon2id/bcrypt, salting, peppering, work factors, rehashing on login](password-storage.md)
- [Session cookies vs JWTs: the real tradeoffs, and why "stateless" isn't free](sessions-vs-jwts.md)
- [Cookie security: `HttpOnly`, `Secure`, `SameSite`, domain/path scoping](cookie-security.md)
- [JWT correctly: signing algorithms, `alg` confusion, claims validation, key rotation via JWKS](jwt-correctly.md)
- [Refresh tokens: rotation, reuse detection, revocation, token families](refresh-tokens.md)
- [OAuth 2.1 and OIDC: authorization code + PKCE, client credentials, device flow](oauth-and-oidc.md)
- [Identity providers: what you delegate to Auth0/Clerk/Cognito/Keycloak and what stays yours](identity-providers.md)
- [MFA: TOTP, WebAuthn/passkeys, recovery codes](mfa-and-passkeys.md)
- [Account lifecycle security: verification, password reset, enumeration resistance, session invalidation](account-lifecycle-security.md)

> `sessions-vs-jwts.md` covers the security tradeoff (revocation, theft, where authentication state lives); storing session state across instances, and sticky sessions, is [Phase 10 — Session storage and sticky sessions](../../10-scaling/session-storage.md).

> `identity-providers.md` covers what to delegate for identity and what stays yours; evaluating vendors in general is [Phase 11 — Buy vs build, and evaluating vendors and open-source dependencies](../../11-advanced/buy-vs-build.md).

> `cookie-security.md` covers the cookie attributes and their scoping; CSRF, the attack and its defences, of which `SameSite` is one, is [CSRF](../application-vulnerabilities/csrf.md).

> `jwt-correctly.md` covers issuing and validating JWTs; choosing signed JWTs among the ways services authenticate is [Service-to-service auth](../authorization/service-to-service-auth.md).

> `account-lifecycle-security.md` covers enumeration resistance in sign-up, login and reset; throttling guessing and credential stuffing is [Rate limiting and abuse prevention](../data-protection-and-operations/rate-limiting-as-security.md).

> `sessions-vs-jwts.md` covers the choice between them; rotation, reuse detection and revocation are [Refresh tokens](refresh-tokens.md).

> `oauth-and-oidc.md` covers the protocols and flows; choosing who runs them is [Identity providers](identity-providers.md).

> `mfa-and-passkeys.md` covers second factors, and recovery codes for them; verification, reset and session invalidation are [Account lifecycle security](account-lifecycle-security.md).

## Section build

**Build:** Add login to the content service: password accounts, plus sign-in through a local identity provider (Keycloak in a throwaway container). Include a second factor, a password-reset endpoint and an API route that accepts Keycloak access tokens. Record measurements and observed behaviour in a note as you go.

**Exercises:** [Password storage](password-storage.md), [Sessions vs JWTs](sessions-vs-jwts.md), [Cookie security](cookie-security.md), [JWT correctly](jwt-correctly.md), [Refresh tokens](refresh-tokens.md), [OAuth and OIDC](oauth-and-oidc.md), [Identity providers](identity-providers.md), [MFA and passkeys](mfa-and-passkeys.md), [Account lifecycle security](account-lifecycle-security.md)

**Done when:** The password hash's parameters were chosen by measuring hash time on the machine that runs the service, and raising them later rehashes an existing user's password at their next login. Revoking a session or a token is followed by the next request being rejected, and the delay between them is measured. The session cookie is `__Host-` prefixed, and a `sid` cookie set by a sibling `*.localhost` host is ignored. The API rejects a Keycloak access token with a wrong `aud`, an expired `exp` or `alg: none`, and keeps accepting valid tokens through a Keycloak signing-key rotation. A refresh token used twice ends the whole token family, and two tabs refreshing at the same moment do not log the user out. Sign-in through Keycloak uses the authorization code flow with PKCE, and a callback with a wrong `state` or a missing code verifier is rejected. A person with a password account who also signs in through Keycloak ends up as one local user, linked on (`iss`, `sub`) only after proof that the account is theirs. A user can enrol TOTP, sign in with it, and recover with a single-use recovery code that fails on its second use. The password-reset endpoint's responses for an existing and a non-existing email are compared, by body, status and timing over many requests, and the note records the difference before and after hardening.

**Result:** _Not built yet._
