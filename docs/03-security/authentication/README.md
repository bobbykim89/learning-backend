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
