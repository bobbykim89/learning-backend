---
title: "Service-to-service auth: mTLS, signed JWTs, workload identity"
phase: 03-security
section: authorization
status: learning
updated: 2026-12-19
---

## What it is

When `orders` calls `billing`, billing has to establish which service is calling
([authentication](../foundations/authn-authz-accounting.md)) before it decides what that service may do.
The choice is what the caller presents: its network position, a shared secret, a client certificate, or
a token signed by someone billing trusts. When the call is made for an end user, a second choice is how
billing learns who that user is.

**Network position is not identity.** An IP allow-list or private subnet identifies a place; anything
there passes, from a compromised container to any service that can be made to fetch a URL
([SSRF](../application-vulnerabilities/ssrf.md)), and `orders` looks like `reports`. It is a
layer of defence, not an identity.

**Shared secrets and API keys.** A string both sides know, sent in a header: any client can do it, and
whoever holds it is the caller. The cost is rotation: billing accepts the old and new value at once,
every caller switches, then the old one goes, for each caller and callee pair. Where secrets live is
[Secrets management](../data-protection-and-operations/secrets-management.md).

**mTLS.** The handshake is [Phase 0 — TLS](../../00-mental-models/tls-fundamentals.md). It gives two
separate facts. The chain says a CA billing trusts issued the certificate and it has not expired; the
TLS library checks that. Which service it was issued to is in the subject alternative name, a DNS name
or URI (RFC 5280 §4.2.1.6), and only the application can compare that with who may call this route.
SPIFFE puts the service's ID, `spiffe://trust-domain/path`, in a URI SAN, and its X509-SVID
specification (§2) says "An X.509 SVID MUST contain exactly one URI SAN". Short lifetimes (24 hours here)
limit a stolen key and force issuance and rotation to be automatic; Phase 0 covers that cost.

**Signed tokens.** The caller gets an access token by the client credentials grant
([OAuth and OIDC](../authentication/oauth-and-oidc.md)) and the callee validates it as in
[JWT correctly](../authentication/jwt-correctly.md). The caller can authenticate to the identity
provider with a key: RFC 7523 §2.2 defines a signed JWT as the client assertion, whose subject "MUST be
the "client_id" of the OAuth client" (§3), and the provider holds only the public key. Each token names
one callee in `aud`; otherwise, in the words of SPIFFE's JWT-SVID specification (§7.2), "Tokens sent to
one audience can be replayed to another audience should more than one be present."

**Workload identity** gives each running workload an identity without a deployed secret: SPIFFE IDs
issued by SPIRE after it attests the workload, Kubernetes service account tokens, or a cloud provider
trading a platform-signed token for credentials. None of it was run here; descriptions from memory.

**The end user downstream.** Ana asks `orders` to pay for her order, and orders calls billing. If
orders uses only its own token and billing lets orders charge anyone, a bug in orders' check of Ana's
order lets Ana charge Bob, and billing cannot tell: a confused deputy, a service with more authority
than its caller made to use it for that caller (Hardy, 1988; definition from memory). Three ways out:

- **Forward Ana's token.** Billing checks Ana itself, but must accept a token issued for orders, so
  every service that holds Ana's token can call billing as Ana.
- **Token exchange (RFC 8693).** Orders trades Ana's token and its own credentials for a token meant
  for billing, which can then check the charge against Ana. §1.1 separates "delegation", where A keeps "its own identity separate from B", from
  "impersonation", where A is "indistinguishable from B in that context".
- **Internal signed assertion.** Orders signs `{user, aud, exp}` with its own key. Billing sees both
  identities but takes orders' word for the user, so a compromised orders can name anyone.

## Why it exists (what came before)

Services in a data centre trusted the perimeter: firewalls, IP allow-lists, sometimes Kerberos. Google's
BeyondCorp papers (2014 onwards) argued the internal network deserves no more trust than the internet;
meshes then made mTLS cheap per hop, and SPIFFE gave one identity format. History from memory.

## Smallest example

Billing accepts `POST /charges` only from orders over mTLS. Paths come from configuration; the keys and
certificates were generated for this test with a throwaway CA.

```python
import asyncio
import os
import ssl
from typing import Annotated, Callable

import httpx
import uvicorn
from fastapi import Depends, FastAPI, HTTPException, Request
from uvicorn.protocols.http.h11_impl import H11Protocol

class PeerCertProtocol(H11Protocol):  # uvicorn does not hand the client certificate to the app
    def connection_made(self, transport: asyncio.Transport) -> None:  # type: ignore[override]
        super().connection_made(transport)
        self.app_state = {**self.app_state, "peer_cert": transport.get_extra_info("peercert")}

def service_in(*allowed: str) -> Callable[[Request], str]:
    def calling_service(request: Request) -> str:
        cert = request.state.peer_cert or {}
        uris: list[str] = [value for kind, value in cert.get("subjectAltName", ()) if kind == "URI"]
        if len(uris) != 1 or uris[0] not in allowed:
            raise HTTPException(403)
        return uris[0]
    return calling_service

app = FastAPI()

@app.post("/charges")
def charge(caller: Annotated[str, Depends(service_in("spiffe://example.test/orders"))]) -> dict[str, str]:
    return {"charged_for": caller}

def serve(port: int) -> None:
    uvicorn.run(app, host="127.0.0.1", port=port, http=PeerCertProtocol,
                ssl_certfile=os.environ["TLS_CERT"], ssl_keyfile=os.environ["TLS_KEY"],
                ssl_ca_certs=os.environ["TLS_CA"], ssl_cert_reqs=ssl.CERT_REQUIRED)

async def call_billing(url: str) -> httpx.Response:
    tls = ssl.create_default_context(cafile=os.environ["TLS_CA"])  # checks billing's chain and name
    tls.load_cert_chain(os.environ["TLS_CERT"], os.environ["TLS_KEY"])
    async with httpx.AsyncClient(verify=tls, timeout=2.0, follow_redirects=False) as client:
        return await client.post(url, extensions={"sni_hostname": "billing.internal"})
```

```typescript
import { readFileSync } from "node:fs";
import https from "node:https";
import type { TLSSocket } from "node:tls";
import express, { type RequestHandler } from "express";

const tlsFiles = () => ({ ca: readFileSync(process.env.TLS_CA!), cert: readFileSync(process.env.TLS_CERT!),
  key: readFileSync(process.env.TLS_KEY!) });

export const serviceIn = (...allowed: string[]): RequestHandler => (req, res, next) => {
  const san = (req.socket as TLSSocket).getPeerCertificate().subjectaltname ?? "";
  const uris = san.split(", ").filter((s) => s.startsWith("URI:")).map((s) => s.slice(4));
  if (uris.length !== 1 || !allowed.includes(uris[0])) return void res.status(403).json({ status: 403 });
  res.locals.caller = uris[0];
  next();
};

export function serve(port: number) {
  const app = express();
  app.post("/charges", serviceIn("spiffe://example.test/orders"), (_req, res) => {
    res.json({ charged_for: res.locals.caller });
  });
  return https.createServer({ ...tlsFiles(), requestCert: true, rejectUnauthorized: true }, app)
    .listen(port, "127.0.0.1");
}

export const callBilling = (url: string) => new Promise<{ status: number; body: string }>((resolve, reject) => {
  const req = https.request(url, { ...tlsFiles(), method: "POST", servername: "billing.internal",
    rejectUnauthorized: true, timeout: 2000 }, (res) => {
    let body = "";
    res.setEncoding("utf8").on("data", (c: string) => { body += c; }).on("end", () => resolve({ status: res.statusCode ?? 0, body }));
  });
  req.on("timeout", () => req.destroy(new Error("timeout"))).on("error", reject).end();
});
```

Each client called each server (Python 3.14.8, uvicorn 0.58.0; Node 24.24.0, Express 5.3.0); both
servers answered alike. The chain-only route is the same server without the `service_in` check.

| Client certificate | `/charges` | Chain-only route |
|---|---|---|
| orders, from billing's CA | 200, `charged_for` orders | 200 |
| reports, from the same CA | 403 | 200 |
| orders' SPIFFE ID, from another CA, self-signed, or expired | handshake aborted | handshake aborted |
| none | handshake aborted (the Node server sent `certificate_required`) | — |
| orders, but the client dialled `ledger.internal` | the client refused: hostname mismatch | — |

The chain-only row is the attack: any service with a certificate from the CA could charge. On Python
3.14.8, `ssl.create_default_context` first rejected certificates without an Authority Key Identifier;
the Python docs say 3.13 added `VERIFY_X509_STRICT` to its defaults, so a CA that omits it breaks every
Python caller that upgrades. uvicorn 0.58.0 lacks the ASGI TLS extension, hence the subclass.

Signed tokens, against Keycloak 26.8.3 in development mode. Each callee has a client scope whose
audience mapper puts its name in `aud`; orders may request `billing` and `ledger`, `reports-job` only
`ledger`, so who may call whom is set at the identity provider. Keycloak holds orders' public key.

```python
import os
import time
import uuid
from pathlib import Path

import httpx
import jwt

TOKEN_URL = os.environ["TOKEN_URL"]  # from the identity provider's discovery document

async def service_token(callee: str) -> str:
    now = int(time.time())
    assertion = jwt.encode(  # RFC 7523: the client authenticates with a JWT signed by its own key
        {"iss": "orders", "sub": "orders", "aud": TOKEN_URL, "jti": str(uuid.uuid4()), "iat": now, "exp": now + 60},
        Path(os.environ["CLIENT_KEY"]).read_text(), algorithm="ES256", headers={"kid": os.environ["CLIENT_KID"]})
    async with httpx.AsyncClient(timeout=2.0, follow_redirects=False) as client:
        res = await client.post(TOKEN_URL, data={
            "grant_type": "client_credentials", "scope": callee,
            "client_assertion_type": "urn:ietf:params:oauth:client-assertion-type:jwt-bearer",
            "client_assertion": assertion})
    res.raise_for_status()
    body = res.json()
    token = body.get("access_token") if isinstance(body, dict) else None
    if not isinstance(token, str):
        raise ValueError("no access token in the response")
    return token
```

```typescript
import { randomUUID } from "node:crypto";
import { readFileSync } from "node:fs";
import { SignJWT, importPKCS8 } from "jose";

const TOKEN_URL = process.env.TOKEN_URL!; // from the identity provider's discovery document

export async function serviceToken(callee: string): Promise<string> {
  const key = await importPKCS8(readFileSync(process.env.CLIENT_KEY!, "utf8"), "ES256");
  const assertion = await new SignJWT() // RFC 7523: the client authenticates with a JWT signed by its own key
    .setProtectedHeader({ alg: "ES256", kid: process.env.CLIENT_KID! })
    .setIssuer("orders").setSubject("orders").setAudience(TOKEN_URL).setJti(randomUUID())
    .setIssuedAt().setExpirationTime("60s").sign(key);
  const res = await fetch(TOKEN_URL, { method: "POST", redirect: "error", signal: AbortSignal.timeout(2000),
    body: new URLSearchParams({ grant_type: "client_credentials", scope: callee,
      client_assertion_type: "urn:ietf:params:oauth:client-assertion-type:jwt-bearer", client_assertion: assertion }) });
  if (!res.ok) throw new Error(`token endpoint answered ${res.status}`);
  const body: unknown = await res.json();
  if (typeof body !== "object" || body === null || !("access_token" in body) || typeof body.access_token !== "string")
    throw new Error("no access token in the response");
  return body.access_token;
}
```

The snippets fetch a token per call; a real caller keeps it until shortly before it expires (300 s
here). Billing and ledger validated with PyJWT and jose, each requiring its own name as `aud`. Keycloak
puts header `typ` `JWT` on access and ID tokens alike, so the `typ` check from JWT correctly cannot run
([OAuth and OIDC](../authentication/oauth-and-oidc.md)), and an ID token whose `aud` is billing would
pass: with a password grant switched on for the `billing` client, PyJWT's check accepted its ID
token. Two things stand in for `typ`: callee clients have every flow off, as in these runs, so no ID
token names them, and the callee accepts only `azp` values on its caller list (`orders`), which
rejected that ID token. A third is Keycloak's own, non-standard: a payload `typ` claim, `Bearer` in
the access token and `ID` in the ID token.

| Run on Keycloak 26.8.3 | Result |
|---|---|
| Tokens for `billing` and for `ledger` | `aud` `["billing", "account"]` or `["ledger", "account"]`, `azp` `orders`; each accepted only by its callee |
| No scope requested | `aud` `account` only; billing rejected it |
| `reports-job` asks for `billing` | 400 `invalid_scope` |
| Same assertion sent twice; `aud` another URL; signed by another key | 400 `invalid_client`: "Token reuse detected", "Invalid token audience", signature failed |
| Ana's token (`aud` orders) forwarded by orders to billing | billing rejected it |
| Orders exchanges Ana's token with `audience` and `scope` `billing` | 200: `aud` `billing`, `sub` Ana, `azp` `orders`, no `act` claim; billing accepted, ledger rejected |
| The same exchange with `audience` only, or by `reports-job` | 400 |

The exchanged token names Ana in `sub` and orders only in `azp`; Keycloak's documentation says it
supports impersonation, and delegation (the `act` claim) only as a preview feature (read 2026-12-19).
The `account` audience Keycloak added to the client-credentials and user tokens here is what
JWT-SVID §7.2 warns about. On Keycloak 26.8.3, removing the `roles` default client scope from
`orders`, or the realm's default role from its service account, dropped it from orders' tokens, and
their role claims with it.

### Find the bug

Billing's team wants a caller that forgot its certificate to get a JSON 401 it can log, not a reset
connection. They change the middleware and the server options:

```typescript
export const serviceIn = (...allowed: string[]): RequestHandler => (req, res, next) => {
  const peer = (req.socket as TLSSocket).getPeerCertificate();
  if (!peer.subjectaltname) return void res.status(401).json({ error: "client certificate required" });
  const uris = peer.subjectaltname.split(", ").filter((s) => s.startsWith("URI:")).map((s) => s.slice(4));
  if (uris.length !== 1 || !allowed.includes(uris[0])) return void res.status(403).json({ status: 403 });
  res.locals.caller = uris[0];
  next();
};

// in serve():
  return https.createServer({ ...tlsFiles(), requestCert: true, rejectUnauthorized: false }, app)
    .listen(port, "127.0.0.1");
```

<details><summary>Answer</summary>

With `rejectUnauthorized: false` the handshake completes for any certificate, and
`getPeerCertificate()` returns it whether or not it chained to billing's CA, so the middleware reads
the SAN of a certificate nobody verified. RFC 8446 §4.4.2.4 lets a server "continue the handshake
(considering the client unauthenticated)"; this code continues and treats the client as authenticated.
On Node 24.24.0, self-signed, other-CA and expired certificates naming orders' SPIFFE ID each got 200.

The fix keeps the JSON 401 and checks the verification result first:

```typescript
  const socket = req.socket as TLSSocket, peer = socket.getPeerCertificate();
  if (!socket.authorized) return void res.status(401).json({ error: "valid client certificate required" });
  const uris = (peer.subjectaltname ?? "").split(", ").filter((s) => s.startsWith("URI:")).map((s) => s.slice(4));
```

After it, those three got 401, orders 200 and reports 403. Per its docs, Python's `ssl` has no such
switch: under `CERT_OPTIONAL` a certificate the client sends "is verified".

</details>

## Tradeoffs & when it's wrong

**For mTLS.** A key that never leaves the caller proves the identity on every connection, encryption
comes with it, and with a mesh issuing certificates the application holds no secret
([Phase 8 — Load balancers, reverse proxies, service mesh overview](../../08-infrastructure-and-delivery/load-balancers-and-proxies.md)).
**Against:** a CA and automated rotation for every workload, or outages on expiry; a mesh puts its
proxies on every request path. A proxy that terminates TLS hides the client certificate from the callee
(RFC 8705 §6.5 leaves that case out of scope), and the identity is the service's, never the user's.

**For signed tokens.** They pass through proxies, carry audience, scopes and, after an exchange, the
end user, and use an identity provider the system often already runs; with RFC 7523 the caller holds a
key, not a secret. **Against:** the provider is on the path of every token refresh, a bearer token
works for whoever holds it until it expires, and one callee that skips the `aud` check accepts every
token in the system.

**For shared secrets.** Nothing to run, and for two services owned by one team it may be enough.
**Against:** whoever has the string is the caller, and rotations grow with the number of pairs.

Recommendation (this topic's own): authenticate services with signed tokens with one audience per
callee, or with mTLS where a mesh or SPIRE already issues certificates, and in both cases authorize on
the caller's identity per route, not on the chain or the signature alone. For end-user context, use
token exchange, and have the callee check both `sub` and `azp`.

### What would change the answer

- **Does something already issue and rotate workload certificates (a mesh, SPIRE, a platform CA)?** If
  so, mTLS gives service identity for little more effort, and the application still compares the SPIFFE
  ID with an allow-list. If not, start with signed tokens from the identity provider you run; a CA built
  only for this is the larger project.
- **Does a proxy terminate TLS between the services?** If so, the callee never sees the client
  certificate: use a token, or trust a header the proxy sets only when nothing else can reach the
  callee, which is network position again. If not, mTLS can run end to end.
- **Does the callee need to know the end user, not only the calling service?** If not, the caller's own
  token is enough, and the callee's rules say what that service may do for anyone. If it does, use token
  exchange, or a signed internal assertion where the provider cannot exchange; forward the user's token
  only to a callee named in its audience.
- **How many services and teams are there?** Two or three services under one team can run on shared
  secrets with a rotation that accepts two values. Beyond that, the secrets and their coordinated
  rotations grow with the number of pairs; move to an identity provider or workload identity.

## Failure modes & operational cost

- **Authorizing on the chain.** Every service with a certificate from the CA reaches every route that
  checks only the chain, as shown above; likewise every token where `aud` goes unchecked.
- **Too many trust anchors.** A certificate with the right name from another CA the server also trusts
  passes. RFC 8705 §7.4: the authorization server "SHOULD only accept, as trust anchors, a limited
  number of CAs"; billing should do the same. One CA shared by staging and production makes staging's
  orders a production caller.
- **Expiry.** An expired certificate aborted the handshake in both runtimes, with no degraded mode;
  alert on `notAfter` well before it ([Phase 0 — TLS](../../00-mental-models/tls-fundamentals.md)).
- **Identity provider outage.** Callers cannot get new tokens; tokens already issued keep working until
  they expire, so the expiry sets how long callers survive an outage and how long a leaked token is
  useful. RFC 8705 §3 binds a token to the client certificate; not checked here.
- **Lost attribution.** After an exchange, `sub` is the user. Logs that record only `sub` cannot say
  which service acted; record `azp` or the SPIFFE ID too ([accounting](../foundations/authn-authz-accounting.md)).

## Open questions / to verify

Checked this session: mTLS and the `rejectUnauthorized` fault (Python 3.14.8, uvicorn 0.58.0, httpx
0.29.0; Node 24.24.0, Express 5.3.0); on Keycloak 26.8.3, client credentials, `private_key_jwt` and
audiences (PyJWT 2.15.1, jose 6.3.1); `jti` reuse, token exchange, dropping `account` (Python only).

Not checked, docs or memory only: SPIRE attestation, Kubernetes service account token audiences and
lifetimes, cloud workload identity; how a mesh (Istio, Linkerd) exposes the caller's identity to the
application, and Envoy's `x-forwarded-client-cert` header; certificate revocation (CRL, OCSP) in Node's
and Python's TLS stacks; Python's `CERT_OPTIONAL` (read in its docs, not run); Keycloak's delegation
(`act` claim), read in its latest docs and not run; token exchange in other Keycloak versions.

## Sources

- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446) §4.4.2.4
- [RFC 5280 — X.509 PKI certificate profile](https://www.rfc-editor.org/rfc/rfc5280) §4.2.1.6
- [RFC 8705 — OAuth 2.0 mutual-TLS client authentication and certificate-bound access tokens](https://www.rfc-editor.org/rfc/rfc8705) §3, §6.5, §7.4
- [RFC 7523 — JWT profile for OAuth 2.0 client authentication and authorization grants](https://www.rfc-editor.org/rfc/rfc7523) §2.2, §3
- [RFC 8693 — OAuth 2.0 token exchange](https://www.rfc-editor.org/rfc/rfc8693) §1.1, §4.1
- [SPIFFE ID](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE-ID.md), [X509-SVID](https://github.com/spiffe/spiffe/blob/main/standards/X509-SVID.md) §2, [JWT-SVID](https://github.com/spiffe/spiffe/blob/main/standards/JWT-SVID.md) §7.2 (read 2026-12-19)
- [ASGI TLS extension](https://asgi.readthedocs.io/en/latest/specs/tls.html) (read 2026-12-19)
- [Python `ssl` module](https://docs.python.org/3/library/ssl.html) (read 2026-12-19)
- [Keycloak — Configuring and using token exchange](https://www.keycloak.org/securing-apps/token-exchange) (read 2026-12-19)
- [Hardy — The Confused Deputy (1988)](https://dl.acm.org/doi/10.1145/54289.871709)
