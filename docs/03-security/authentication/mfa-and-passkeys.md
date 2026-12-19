---
title: "MFA: TOTP, WebAuthn/passkeys, recovery codes"
phase: 03-security
section: authentication
status: learning
updated: 2026-12-19
---

## What it is

A **factor** is a kind of evidence. NIST SP 800-63B-4 (glossary): "The three types of authentication
factors are something you know, something you have, and something you are." Multi-factor
authentication asks for two different kinds; a password plus a security question is one factor twice.
NIST calls the device or secret that supplies a factor an *authenticator*; a *second factor* here
means an authenticator of a different kind from the first.

| Second factor | What the server keeps | Phishing-resistant | NIST SP 800-63B-4 |
|---|---|---|---|
| Code by SMS or voice call | the phone number | no | "restricted" (§3.1.3.3, §3.2.9) |
| TOTP app | a shared secret it can read back | no | single-factor OTP (§3.1.4) |
| Security key or passkey (WebAuthn) | a public key | yes | cryptographic (§3.1.6, §3.1.7) |

**Why SMS is the weakest.** The phone network is NIST's one restricted authenticator: a service using
it must offer "at least one alternative authenticator that is not restricted". The OWASP Multifactor
Authentication Cheat Sheet (read 2026-12-18) cites "SS7 interception, SIM-swap, and number-porting
attacks". And a typed code can be phished: NIST §3.2.5, manual entry "SHALL NOT be considered
phishing-resistant" because "an impostor verifier could relay an authenticator output".

**TOTP** (RFC 6238 §4) is `HOTP(K, T)`: an HMAC of the shared secret K and the number T of 30-second
steps since the Unix epoch, truncated to six or eight digits (HOTP is RFC 4226).

- **The shared secret.** RFC 4226 R6: at least 128 bits, 160 recommended. The server computes codes
  too, so it cannot hash the secret; RFC 6238 §5.1 recommends encrypting it, OWASP with a KMS or HSM.
- **The window.** RFC 6238 §5.2: "We RECOMMEND that at most one time step is allowed as the network
  delay." Clock drift is handled per token (§6): record the offset seen at a successful login rather
  than widen the window for everyone, as OWASP puts it.
- **Replay within a step.** RFC 6238 §5.2: the verifier "MUST NOT accept the second attempt of the OTP
  after the successful validation has been issued for the first OTP" (NIST §3.1.4.2 agrees). Keep the
  last accepted step per user. A phishing proxy that relays the code first still gets through.
- **Guessing.** Six digits are a million values; NIST §3.1.4.2 requires rate limiting, which is
  [Rate limiting and abuse prevention](../data-protection-and-operations/rate-limiting-as-security.md).

**WebAuthn** (W3C Web Authentication Level 3, Recommendation of 25 August 2026) uses a key pair made
for one site, its *RP ID* (a domain). Its *credential*, the spec's term, is that key pair and the
server's record of it, not something presented as in
[Authentication vs authorization vs accounting](../foundations/authn-authz-accounting.md).

- **Registration.** The server sends a random challenge, the RP ID and a user handle, which "MUST NOT
  contain personally identifying information" (§14.6.1). The authenticator makes a key pair for that
  RP ID; the server checks the returned challenge, origin and RP ID, and stores the public key.
- **Authentication.** The authenticator signs its data (RP ID hash, flags, a counter) and the
  browser's client data (challenge, origin). The server checks both and verifies the signature with
  the public key it stored.
- **Origin binding.** The browser refuses an RP ID that is not the page's domain or a registrable
  suffix of it, unless that RP ID's site lists the page's origin at `/.well-known/webauthn` (related
  origins, §5.11), and the server "MUST NOT accept unexpected values of origin" (§13.4.9). A
  look-alike site cannot use the real site's key, nor edit its list; NIST §3.2.5.2 calls this
  verifier name binding.
- **Flags.** UP: someone touched the authenticator. UV: it checked a PIN or biometric, making the key
  two factors at once, so a **passkey** (WebAuthn §4: a discoverable credential) with UV can sign in
  without a password; a key used after a password needs only UP. BE (backup eligible) marks a
  **synced passkey**, copied through a sync fabric such as a platform account; without it the key is
  **device-bound** (§6.1.3).
- **Synced or device-bound.** NIST Appendix B allows synced keys at AAL2 but not AAL3: "syncing
  violates the non-exportability requirements of AAL3". A device-bound key dies with its device, so
  relying parties "SHOULD ensure that each user account has additional authenticators registered
  and/or an account recovery process in place" (WebAuthn §6.1.3).

**Recovery codes** stand in for a lost authenticator. NIST §4.2.1.1: at least 64 random bits,
"stored in the subscriber account in hashed form" under the password-hashing rules of §3.1.1.2
([Password storage](password-storage.md)); after use, "invalidate that recovery code and ... issue a
new saved recovery code"; and a notification for every recovery (§4.2.3). OWASP also lists "a number
of single-use recovery codes". Recovery at AAL2 takes two recovery codes from different methods, or
one plus a remaining authenticator such as the password (§4.2.2.2); adding an authenticator takes
authentication at the account's highest level and a notification (§4.1.2.1). Which sessions end when
authenticators change is [Account lifecycle security](account-lifecycle-security.md).

## Why it exists (what came before)

Passwords are phished, guessed and reused. SMS codes spread first because every phone gets them; TOTP
(RFC 6238, May 2011) needed no network; U2F, then WebAuthn (Level 1, March 2019), bound keys to the
origin; synced passkeys answered lost devices. Apart from the dates, from memory.

## Smallest example

TOTP with a one-step window and a replay guard; enrollment shows the secret as an `otpauth://` URI in
a QR code.

```python
import hmac
import time
from dataclasses import dataclass

import pyotp

@dataclass
class SecondFactor:
    totp_secret: str  # base32, 160 bits from pyotp.random_base32(); encrypt it at rest
    last_step: int = 0  # the last time step accepted

def check_totp(f: SecondFactor, code: str, now: float | None = None) -> bool:
    if not (len(code) == 6 and code.isascii() and code.isdigit()):
        return False  # compare_digest raises TypeError on non-ASCII text
    totp = pyotp.TOTP(f.totp_secret)
    current = int((time.time() if now is None else now) // 30)
    for step in (current - 1, current):  # one step back for delay (RFC 6238 §5.2)
        if step > f.last_step and hmac.compare_digest(totp.generate_otp(step), code):
            f.last_step = step
            return True
    return False
```

```typescript
import { verify } from "otplib";

export type SecondFactor = {
  totpSecret: string; // base32, 160 bits from otplib's generateSecret(); encrypt it at rest
  lastStep: number; // the last time step accepted
};

export async function checkTotp(f: SecondFactor, code: string, now = Date.now() / 1000) {
  if (!/^[0-9]{6}$/.test(code)) return false; // otplib throws on a malformed code
  const result = await verify({
    secret: f.totpSecret, token: code, epoch: now,
    epochTolerance: [30, 0], // one step back for delay (RFC 6238 §5.2)
    afterTimeStep: f.lastStep,
  });
  if (!result.valid || !("timeStep" in result)) return false;
  if (result.timeStep <= f.lastStep) return false; // another call took this step during the await
  f.lastStep = result.timeStep;
  return true;
}
```

pyotp's `verify(valid_window=1)` has a window, but a symmetric one that also accepts T+1, and leaves
storing the last step to the caller (`verify_and_get_timecode` returns the matched step for that), so
the Python loops over T−1 and T itself. otplib takes a one-sided window and the last step; the `in`
check narrows its result type. pyotp 2.12.5 (Python 3.14.8) and otplib 13.6.0 (Node 24.24.0) both
reproduced the 18 vectors of RFC 6238 Appendix B (SHA-256 and SHA-512 need the 32- and 64-byte seeds
of its Appendix A code), and gave the same results for a code entered mid-step T:

| Code from step | Accepted? |
|---|---|
| T, then the same code again 5 s or 31 s later | yes, then no |
| T−1, then T, then T−1 again | yes, yes, no |
| T+1 (phone clock ahead), or T−2 | no |
| `12345٠` (Arabic-Indic zero), `abcdef`, or five digits | no |

**Registering a passkey.** A signed-in user's browser gets options from `generate_registration_options`
(resident key and user verification required; the challenge kept in the user's server-side session),
calls `navigator.credentials.create()`, and posts the result to `finish_registration`.

```python
from dataclasses import dataclass

from webauthn import verify_registration_response
from webauthn.helpers.structs import CredentialDeviceType

RP_ID, ORIGIN = "shop.example", "https://shop.example"

@dataclass
class Credential:
    user_id: str
    public_key: bytes
    sign_count: int
    backup_eligible: bool  # True: a passkey that can sync; False: bound to one device

credentials: dict[bytes, Credential] = {}  # keyed by credential ID

def finish_registration(session: dict[str, bytes], user_id: str, response: str) -> None:
    reg = verify_registration_response(
        credential=response, expected_challenge=session.pop("challenge"),
        expected_rp_id=RP_ID, expected_origin=ORIGIN, require_user_verification=True)
    if reg.credential_id in credentials:  # never replace a key on file (WebAuthn L3 §7.1)
        raise ValueError("credential ID already registered")
    credentials[reg.credential_id] = Credential(
        user_id, reg.credential_public_key, reg.sign_count,
        reg.credential_device_type == CredentialDeviceType.MULTI_DEVICE)
```

```typescript
import { verifyRegistrationResponse, type RegistrationResponseJSON } from "@simplewebauthn/server";

export const RP_ID = "shop.example", ORIGIN = "https://shop.example";

export type Credential = {
  userId: string;
  publicKey: Uint8Array<ArrayBuffer>;
  counter: number;
  backupEligible: boolean; // true: a passkey that can sync; false: bound to one device
};
export const credentials = new Map<string, Credential>(); // keyed by credential ID (base64url)

export async function finishRegistration(session: { challenge?: string }, userId: string,
                                         response: RegistrationResponseJSON): Promise<void> {
  const expectedChallenge = session.challenge;
  delete session.challenge;
  if (!expectedChallenge) throw new Error("no registration in progress");
  const { verified, registrationInfo } = await verifyRegistrationResponse({
    response, expectedChallenge, expectedOrigin: ORIGIN, expectedRPID: RP_ID,
    requireUserVerification: true,
  });
  if (!verified) throw new Error("registration failed");
  const { credential, credentialDeviceType } = registrationInfo;
  if (credentials.has(credential.id)) throw new Error("credential ID already registered"); // §7.1
  credentials.set(credential.id, { userId, publicKey: credential.publicKey,
    counter: credential.counter, backupEligible: credentialDeviceType === "multiDevice" });
}
```

§7.1 asks for the ID check whatever the attestation: "none" signs nothing, and self attestation is
signed only by the new key, so anyone who learns a credential ID can send it with their own public
key, and an unconditional write hands them that record. Run behind FastAPI 0.168.3 (webauthn 3.1.0)
and Express 5.3.0 (@simplewebauthn/server 14.2.1) with RP ID `shop.localhost` and origin
`http://shop.localhost:<port>` (localhost names are secure contexts), in headless Chromium
161.0.8219.4 with CDP virtual authenticators, both runtimes agreed. An authenticator set to back keys
up registered with `backup_eligible` true, one that does not with false; a server expecting another
origin answered 400 and stored nothing; a page on `shop-login.localhost` asking for RP ID
`shop.localhost` got `SecurityError` from the browser, and `NotAllowedError` (no key for that site)
for its own. A key sent under another user's credential ID was refused with 400; without the check,
the record became the sender's.

### Find the bug

Password accounts can now add a security key as a second factor, registered as above. `POST /login`
checks the password; for an account with a key it stores `pendingUserId` in a new session instead of
signing in. `completeSignIn` replaces that session with a signed-in one under a new ID
([Session cookies vs JWTs](sessions-vs-jwts.md)). The key follows a password, so presence is enough
and user verification is not required. Anyone can create an account and register keys.

```typescript
import { generateAuthenticationOptions, verifyAuthenticationResponse } from "@simplewebauthn/server";
import { Router } from "express";
import { credentials, ORIGIN, RP_ID } from "./passkeys.js";
import { completeSignIn, sessionOf } from "./sessions.js";

export const secondStep = Router();

secondStep.post("/login/key/options", async (req, res) => {
  const session = sessionOf(req);
  if (!session?.pendingUserId) return res.sendStatus(401);
  const allowCredentials = [...credentials]
    .filter(([, c]) => c.userId === session.pendingUserId).map(([id]) => ({ id }));
  const options = await generateAuthenticationOptions({ rpID: RP_ID, allowCredentials });
  session.challenge = options.challenge;
  res.json(options);
});

secondStep.post("/login/key", async (req, res) => {
  const session = sessionOf(req);
  const expectedChallenge = session?.challenge;
  const credential = credentials.get(req.body.id);
  if (!session?.pendingUserId || !expectedChallenge || !credential) return res.sendStatus(401);
  delete session.challenge;
  try {
    const { verified, authenticationInfo } = await verifyAuthenticationResponse({
      response: req.body, expectedChallenge, expectedOrigin: ORIGIN, expectedRPID: RP_ID,
      credential: { id: req.body.id, publicKey: credential.publicKey, counter: credential.counter },
      requireUserVerification: false,
    });
    if (!verified) return res.sendStatus(401);
    credential.counter = authenticationInfo.newCounter;
  } catch {
    return res.sendStatus(401);
  }
  completeSignIn(req, res, session.pendingUserId);
  res.sendStatus(204);
});
```

<details><summary>Answer</summary>

`credentials.get(req.body.id)` finds whichever registered key the response names, and nothing checks
that it belongs to `pendingUserId`. Mallory, who has Ana's password, registers a key on her own
account, passes Ana's password step and signs the challenge with her own key, which verifies; the
session becomes Ana's. `allowCredentials` is a hint to the browser, and Mallory's script empties it.
WebAuthn Level 3 §7.2: if the user was identified before the ceremony, "verify that the identified
user account contains a credential record whose id equals credential.rawId"; and if `allowCredentials`
is not empty, "verify that credential.id identifies one of the public key credentials listed".

Reproduced in headless Chromium 161.0.8219.4 (a fresh profile and virtual authenticator per person,
presence only at the key step) against Express 5.3.0 on 127.0.0.1: Mallory's key step returned 204
and her `GET /me` returned `ana@example.test`; with the fix, both 401. Ana's own sign-in worked in
both versions.

Fix: accept only a key registered to the account whose password was checked. The lookup becomes:

```typescript
  const found = credentials.get(req.body.id);
  const credential = found?.userId === session?.pendingUserId ? found : undefined;
```

</details>

## Tradeoffs & when it's wrong

**TOTP or WebAuthn.** For TOTP: any phone runs an authenticator app, any client (CLI, native app) can
take a typed code, and it costs nothing per login. Against: a secret the server must keep readable,
codes a phishing page can relay, and window and replay state to get right. For WebAuthn: phishing
resistance by construction, nothing on the server worth stealing. Against: ceremonies on both sides,
platform APIs outside browsers, and a lost device-bound key takes the second factor with it.
Recommendation: offer WebAuthn, since NIST §2.2.2 requires "at least one phishing-resistant
authentication option" at AAL2 and for a web app that means WebAuthn; keep TOTP for those who cannot.

**Synced or device-bound.** For synced passkeys: a lost phone loses nothing, which removes most
recovery work. Against: the key is as safe as the platform account and its sharing, and stops at
AAL2. For device-bound keys: the key never leaves the hardware, so AAL3 is possible. Against: each
user needs two, and losses become support tickets.

**SMS or not.** For it: the only second factor some users can operate, and better than a password
alone. Against: restricted by NIST, interceptable in the phone network, and a per-message cost an
attacker can run up. If offered, it sits beside an unrestricted option.

### What would change the answer

- **Are your users phished, or only credential-stuffed?** Phished (admins, finance, a targeted
  brand): WebAuthn, at least for those accounts. If the threat is reused passwords, TOTP defeats it.
- **Must some accounts reach AAL3, or keep keys on managed hardware?** Then device-bound keys, refusing
  credentials with BE set. If AAL2 suffices, accept synced passkeys.
- **Can every client run a WebAuthn ceremony?** If some are CLIs, TVs or old devices, keep TOTP beside
  it. If all are current browsers and mobile apps, passkeys can be the default.
- **Can support verify identity when every authenticator is lost?** If not, require recovery codes or
  a second registered key before MFA turns on. If it can, support-led recovery with a waiting period
  can back them up.
- **Is login delegated to an identity provider?** Then second factors and recovery are its settings
  ([Identity providers](identity-providers.md)). If not, all of this is yours to build.

## Failure modes & operational cost

- **TOTP secrets in a plain column.** A database leak hands over every second factor until users
  re-enroll; a password change does not replace the secret (OWASP).
- **Replay state checked, then written.** Two requests with one code race between the check and the
  write, across instances, threads or an `await` (hence the TypeScript's re-check). Shared state needs
  a conditional update (`... WHERE last_step < $1`): the race in [Refresh tokens](refresh-tokens.md).
- **MFA on one door only.** "A common area that is missed" (OWASP): a separate API or mobile login.
- **A recovery path weaker than the second factor.** If an emailed link turns MFA off, the mailbox
  is the real second factor.
- **Approve-or-deny push prompts.** NIST no longer accepts them, after "authentication fatigue"
  attacks (§3.1.3).

## Open questions / to verify

Checked in this session:

- NIST SP 800-63B-4 (final) §2.2.2, §3.1.3, §3.1.3.3, §3.1.4.2, §3.2.5, §3.2.9, §4.1.2.1, §4.2.1.1,
  §4.2.2.2, §4.2.3, Appendix B, glossary; RFC 6238 §4–§6, Appendices A, B; RFC 4226 R6; WebAuthn L3
  §4, §5.11, §6.1.3, §7.1, §7.2, §13.4.9, §14.6.1; OWASP MFA Cheat Sheet (GitHub source, last commit
  2026-12-05).
- Snippets type-checked (`mypy --strict`, `tsc --strict`) and run with the versions above; Find the
  bug reproduced in the browser and the fix shown to stop it.

Not checked:

- Hardware keys, platform authenticators and real synced passkeys: only virtual authenticators were
  used. Sync, sharing and backup-state behaviour of real platforms is docs-only.
- Other browsers. Chromium's error for the refused RP ID reports an attempted fetch of
  `/.well-known/webauthn` (related origins, §5.11), which was not explored.
- Attestation; signature counters of synced passkeys; the `otpauth://` URI format, a vendor
  convention rather than an RFC.

## Sources

- [NIST SP 800-63B-4 — Authentication and Authenticator Management](https://pages.nist.gov/800-63-4/sp800-63b.html), §2.2.2, §3.1.3–§3.1.4, §3.2.5, §3.2.9, §4.1.2, §4.2, §4.6, Appendix B
- [RFC 6238 — TOTP: Time-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc6238), §4–§6, Appendices A and B
- [RFC 4226 — HOTP: An HMAC-Based One-Time Password Algorithm](https://www.rfc-editor.org/rfc/rfc4226), §4
- [W3C Web Authentication Level 3](https://www.w3.org/TR/webauthn-3/), §4, §5.11, §6.1.3, §7.1, §7.2, §13.4.9, §14.6.1
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html) (read 2026-12-18)
- [pyotp](https://pyauth.github.io/pyotp/), [otplib](https://otplib.yeojz.dev/), [py_webauthn](https://github.com/duo-labs/py_webauthn), [SimpleWebAuthn](https://simplewebauthn.dev/)
