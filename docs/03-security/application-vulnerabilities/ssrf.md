---
title: "SSRF: metadata endpoint attacks, allowlists, DNS rebinding"
phase: 03-security
section: application-vulnerabilities
status: learning
updated: 2026-12-19
---

## What it is

Server-side request forgery (SSRF) is a server fetching a URL that a user chose, and so sending a
request from inside the network to a place the user could never reach. The OWASP API Security Top
10 (2023 edition) lists it as API7: "Server-Side Request Forgery (SSRF) flaws occur when an API is
fetching a remote resource" without validating the URL the user supplied. CWE-918.

The feature is ordinary: import an image from a link, fetch a link preview, deliver a webhook,
convert a remote document. In the content service it is `POST /articles/import` with
`{"url": …}`, which downloads an image for an article.

**What the server can reach that the user cannot.**

- **The cloud metadata service.** On AWS, GCP and Azure an instance can ask `169.254.169.254` for
  its identity and, on AWS, for the temporary credentials of its role. The OWASP SSRF Prevention
  Cheat Sheet: "In cloud environments SSRF is often used to access and steal credentials and access
  tokens from metadata services." One `GET` through the import feature returns keys that act as the
  service anywhere the role is allowed.
- **Admin ports on localhost**: a database's HTTP interface, a debug endpoint, a sidecar's admin
  API, all bound to `127.0.0.1` because "only local processes can reach it".
- **Internal services** that trust the network: anything that skips authentication for callers on
  the private range.

AWS's own defence is IMDSv2: a session token obtained with a `PUT` to `/latest/api/token`, required
as the `X-aws-ec2-metadata-token` header on later requests, and a default response hop limit of 1.
A server that only follows user-supplied `GET` URLs cannot obtain the token. The cheat sheet calls
IMDSv2 "an additional defense-in-depth mechanism"; it covers AWS's metadata only, not localhost or
other services. (Docs-only here: no cloud instance was used.)

**Allowlist of hosts, or blocklist of addresses.** If the feature only needs a few known hosts
(your CDN, one partner), allow those hosts by exact name and nothing else. If it must accept any
public URL, the OWASP cheat sheet's "Case 2" applies: "Allow lists cannot be used here … Despite
knowing that the block-list approach is not an impenetrable wall, it is the best solution in this
scenario." The block then has to be on addresses, not names, and it has to be applied to **the
address the connection actually uses**, because four things change between the URL a check reads
and the socket the client opens:

- **Encodings.** `127.1`, `0x7f000001`, `2130706433`, `017700000001`, `0`, `localhost.` and
  `[::ffff:127.0.0.1]` all reach `127.0.0.1` (or `0.0.0.0`, which on Linux 7.0 also reached a
  listener on `127.0.0.1`). A string comparison on the host name catches none of them.
- **IPv6 forms** that embed an IPv4 address: mapped (`::ffff:a9fe:a9fe`), NAT64 (`64:ff9b::/96`),
  6to4 (`2002::/16`).
- **Redirects.** The checked URL answers `302` to an internal one, and a client that follows
  redirects fetches it.
- **DNS rebinding.** A name the attacker controls resolves to a public address when checked and to
  an internal one a moment later when the client resolves it again to connect.

The fix that survives all four: resolve the name once, reject the request if any resolved address
is internal, connect to that same address, and do it in the HTTP client's connection step so that
it runs again for every redirect hop. [Phase 5 — Webhooks you send](../../05-api-design/sending-webhooks.md)
and [Phase 8 — Networking](../../08-infrastructure-and-delivery/cloud-networking.md) (egress
control) apply the same rule to their own traffic.

**Blind SSRF** returns nothing to the attacker, but the request still happens. A `GET` to an
internal endpoint that acts on `GET` (purge a cache, trigger a job) has its effect; differences in
error messages or timing tell the attacker which internal ports are open.

## Why it exists (what came before)

Servers have always fetched URLs for users (proxies, feed readers, image resizers), and on a flat
office network the worst outcome was reaching an intranet page. Cloud instances changed the stakes:
every machine has a link-local metadata endpoint that hands out credentials to anyone on the
machine who asks, and services increasingly listen on localhost or a private network on the
assumption that only peers can reach them. SSRF became a credential-theft path, and OWASP added it
to the web Top 10 in 2021 and the API list in 2023 (the 2021 date is from memory).

## Smallest example

Both versions resolve once, refuse if any address is in the blocklist, and connect to the address
they checked; IPv4-mapped IPv6 addresses are checked as their IPv4 address. Redirects are not
followed, and timeouts and a size cap are set explicitly because the two clients' defaults differ.
The `Content-Type` check is only an early exit: the import endpoint stores the bytes through the
same byte allowlist (`kind()`) and generated name as an upload ([Path traversal and
uploads](path-traversal-and-uploads.md)), so an `image/svg+xml` answer is refused there. Python,
httpx 0.29.0:

```python
import socket
from ipaddress import IPv4Address, IPv6Address, ip_address, ip_network

import httpx

BLOCKED = [ip_network(n) for n in (
    "0.0.0.0/8", "10.0.0.0/8", "100.64.0.0/10", "127.0.0.0/8", "169.254.0.0/16", "172.16.0.0/12",
    "192.0.0.0/24", "192.168.0.0/16", "198.18.0.0/15", "224.0.0.0/3",
    "::/96", "64:ff9b::/96", "64:ff9b:1::/48", "100::/64", "2001::/32", "2002::/16",
    "fc00::/7", "fe80::/10", "fec0::/10", "ff00::/8")]
MAX_BYTES = 5_000_000

class BlockedAddress(Exception):
    pass

def blocked(address: IPv4Address | IPv6Address) -> bool:
    if isinstance(address, IPv6Address) and address.ipv4_mapped:
        address = address.ipv4_mapped
    return any(address in net for net in BLOCKED)

def public_address(host: str, port: int) -> str:
    infos = socket.getaddrinfo(host, port, type=socket.SOCK_STREAM)
    addresses = [ip_address(info[4][0]) for info in infos]
    if not addresses or any(blocked(a) for a in addresses):
        raise BlockedAddress(host)
    return str(addresses[0])

class PublicOnlyTransport(httpx.HTTPTransport):
    def handle_request(self, request: httpx.Request) -> httpx.Response:
        url = request.url
        address = public_address(url.host, url.port or (443 if url.scheme == "https" else 80))
        request.url = url.copy_with(host=address)
        request.extensions = {**request.extensions, "sni_hostname": url.host}
        return super().handle_request(request)

def fetch_image(url: str) -> bytes:
    target = httpx.URL(url)
    if target.scheme not in ("http", "https") or target.userinfo:
        raise ValueError("http or https only, without credentials")
    with httpx.Client(transport=PublicOnlyTransport(), follow_redirects=False, timeout=5.0) as client:
        with client.stream("GET", target) as response:
            if response.status_code != 200 or not response.headers.get("content-type", "").startswith("image/"):
                raise ValueError("not an image")
            body = bytearray()
            for chunk in response.iter_bytes():
                body += chunk
                if len(body) > MAX_BYTES:
                    raise ValueError("too large")
            return bytes(body)
```

TypeScript, `fetch` from undici 8.14.1 with a custom connector. `net.BlockList` on Node 24.24.0
matched `::ffff:7f00:1` against the IPv4 rule `127.0.0.0/8` by itself. Credentials in the URL are
refused in both because undici's `fetch` refuses them anyway ("Request cannot be constructed from a
URL that includes credentials") and httpx would send them as a `Basic` header:

```typescript
import { promises as dns } from "node:dns";
import { BlockList, isIP } from "node:net";
import { Agent, buildConnector, fetch } from "undici";

const BLOCKED = new BlockList();
for (const net of ["0.0.0.0/8", "10.0.0.0/8", "100.64.0.0/10", "127.0.0.0/8", "169.254.0.0/16", "172.16.0.0/12",
  "192.0.0.0/24", "192.168.0.0/16", "198.18.0.0/15", "224.0.0.0/3",
  "::/96", "64:ff9b::/96", "64:ff9b:1::/48", "100::/64", "2001::/32", "2002::/16",
  "fc00::/7", "fe80::/10", "fec0::/10", "ff00::/8"]) {
  const [address = "", prefix] = net.split("/");
  BLOCKED.addSubnet(address, Number(prefix), isIP(address) === 6 ? "ipv6" : "ipv4");
}
const MAX_BYTES = 5_000_000;

export class BlockedAddress extends Error {}

export function blocked(address: string): boolean {
  return BLOCKED.check(address, isIP(address) === 6 ? "ipv6" : "ipv4");
}

export async function publicAddress(host: string): Promise<string> {
  const bare = host.replace(/^\[(.*)\]$/, "$1");
  const addresses = isIP(bare) ? [bare] : (await dns.lookup(bare, { all: true })).map((a) => a.address);
  if (addresses.length === 0 || addresses.some(blocked)) throw new BlockedAddress(host);
  return addresses[0]!;
}

const connect = buildConnector({ timeout: 5_000 });
const publicOnly = new Agent({
  headersTimeout: 5_000,
  bodyTimeout: 5_000,
  connect(options, callback) {
    publicAddress(options.hostname).then(
      (address) => connect({ ...options, hostname: address, servername: options.servername ?? options.hostname }, callback),
      (error: Error) => callback(error, null));
  },
});

export async function fetchImage(url: string): Promise<Buffer> {
  const target = new URL(url);
  if ((target.protocol !== "http:" && target.protocol !== "https:") || target.username || target.password) {
    throw new TypeError("http or https only, without credentials");
  }
  const response = await fetch(target, { dispatcher: publicOnly, redirect: "manual" });
  if (response.status !== 200 || !response.headers.get("content-type")?.startsWith("image/") || !response.body) {
    await response.body?.cancel();
    throw new TypeError("not an image");
  }
  const chunks: Uint8Array[] = [];
  let size = 0;
  for await (const chunk of response.body) {
    size += chunk.byteLength;
    if (size > MAX_BYTES) throw new RangeError("too large");
    chunks.push(chunk);
  }
  return Buffer.concat(chunks);
}
```

The test setup: a fake metadata server on `127.0.0.1` answering
`/latest/meta-data/iam/security-credentials/content-role` with `example-only-…` keys, an image
server on `127.0.0.2` standing in for a public host, name resolution supplied by the test (a
patched `socket.getaddrinfo`, a replaced `dns.promises.lookup`), and a guard that refused any
connection outside `127.0.0.0/8`, so no metadata address was ever contacted. The same requests
went to both versions and to a naive check that compares the host name against
`localhost`, `127.0.0.1`, `169.254.169.254`, `::1` and `0.0.0.0` and then fetches:

| URL host | Naive, Python | Naive, Node | Safe, both |
|---|---|---|---|
| `127.1`, `0x7f000001`, `2130706433`, `017700000001` | fetched the fake credentials | refused: WHATWG `URL` had already rewritten them to `127.0.0.1` | blocked |
| `[::ffff:127.0.0.1]`, `[::ffff:7f00:1]`, `localhost.` | fetched the credentials | fetched the credentials | blocked |
| `2852039166`, `[::ffff:a9fe:a9fe]`, `[fd00:ec2::254]`, `[64:ff9b::a9fe:a9fe]`, `[2002:a9fe:a9fe::1]` | connected (refused by the guard) | Node: the IPv6 forms connected | blocked before connecting |
| a name that resolves to `127.0.0.1` | fetched the credentials | fetched the credentials | blocked |
| a name with one public and one internal address | — | — | blocked |
| `file:`, `gopher:`, `data:` URLs; `user@host` | — | — | refused before resolving |

Redirect and rebinding, with `127.0.0.2` treated as public for the test:

- **Redirect.** The image server answered `302` to the metadata URL. Checking only the first URL and
  then following redirects fetched the credentials in both runtimes. The safe versions returned
  "not an image". With redirects switched on (`follow_redirects=True`, `redirect: "follow"`) the
  second hop still went through the transport or connector and was blocked, so each hop is
  re-checked even if someone enables redirects later.
- **Rebinding (`RACE`).** The test resolver answered `127.0.0.2` first and `127.0.0.1` after. A
  check that resolved the name and then let the client fetch made two lookups and fetched the
  credentials, in both runtimes. The safe versions made one lookup, connected to `127.0.0.2`, and
  got a 404 from the image server. With the internal answer first they blocked.
- **TLS.** Connecting to the checked address does not lose certificate checking: with a test CA,
  `https://images.example.test` succeeded, and another name pointed at the same address failed with
  a hostname mismatch in both runtimes (the SNI and verification name stay the URL's host).
- **Size.** A 6 MB body was cut off at 5 MB in both.

Blind SSRF, against the naive version: `http://127.0.0.1:18080/admin/purge-cache` answered "not an
image", and the fake service's log showed the `GET` had arrived; a closed port answered "could not
connect" instead, which is a port scanner. The endpoint around `fetch_image` should map every
failure to one response ("could not import that image"); with that, the purge, the closed port and
an unresolvable name were indistinguishable, and nothing reached the fake service.

### Find the bug

A teammate replaces the hand-written `BLOCKED` list with the standard library's address
classification, so that the list never goes stale. Everything else in the Python version stays.

```python
from ipaddress import IPv4Address, IPv6Address

def blocked(address: IPv4Address | IPv6Address) -> bool:
    if isinstance(address, IPv6Address) and address.ipv4_mapped:
        address = address.ipv4_mapped
    return (address.is_private or address.is_loopback or address.is_link_local
            or address.is_multicast or address.is_reserved or address.is_unspecified)
```

<details><summary>Answer</summary>

`is_private` does not cover `100.64.0.0/10`, the shared address space (RFC 6598) used for
carrier-grade NAT and inside some cloud and overlay networks. On Python 3.14.8,
`ip_address("100.100.100.200")` has `is_private`, `is_loopback`, `is_link_local`, `is_reserved`,
`is_multicast` and `is_unspecified` all `False`, so the function lets it through. Alibaba Cloud's
metadata service answers at `100.100.100.200`.

With this function, `http://100.100.100.200/latest/meta-data/` and a test name resolving to that
address both went on to open a connection to `100.100.100.200` (stopped by the test's guard).
With the original list, both raised `BlockedAddress` before any connection.

Fix: keep the explicit list. `not address.is_global` also blocks `100.64.0.0/10`, but on Python
3.14.8 it reports `64:ff9b::a9fe:a9fe` (NAT64 of `169.254.169.254`), `::7f00:1` and `224.0.0.1` as
global, so the list is still needed for those; and an explicit list is the one thing the Python and
TypeScript versions can share.

</details>

## Tradeoffs & when it's wrong

**The case for a host allowlist.** It is short, reviewable, and immune to encodings and rebinding,
because nothing outside the list is fetched at all. The cheat sheet's own advice: "Deny-lists are
bypass-prone. Prefer allow-lists." **Against:** it only fits when the set of hosts is known. An
image import that accepts any website cannot use one, and an allowlisted host that redirects, or
that serves user content, carries the attacker along with it.

**The case for an address blocklist.** It is the only control that works for "any public URL", and
applied at connection time it covers every encoding, redirect and resolution. **Against:** it is a
list, and lists miss things: a network you did not know about, an internal service on a public
address, an IPv6 transition prefix. It also does nothing about what a public URL can do to you
(a slow drip of bytes, a huge body), which is what the timeouts and the size cap are for.

**Recommendation.** Use an allowlist of hosts when the destinations are known. Otherwise, apply
the address check inside the client's connection step, refuse redirects, cap size and time, and
return one error for every failure. In both cases, run the fetcher with network egress rules and
cloud credentials that limit what a mistake can reach (IMDSv2 on AWS,
[Phase 8 — Networking](../../08-infrastructure-and-delivery/cloud-networking.md)).

### What would change the answer

- **Does the server fetch URLs that users supply** (imports, previews, webhooks, document
  converters)? If yes, it needs this control on every such path. If no, the risk is limited to URLs
  built from your own configuration.
- **Is the set of destinations known in advance?** If yes, an exact host allowlist, and the address
  check becomes a second layer. If no, the address check at connection time is the main control.
- **Does the instance carry cloud credentials in a metadata service?** If yes, enforce IMDSv2 (or the
  provider's equivalent) and give the role the least it needs. If no, the prize is internal services,
  and network egress rules matter more.
- **Do internal services trust callers by network position?** If yes, one SSRF reaches all of them, so
  add authentication there too
  ([Service-to-service auth](../authorization/service-to-service-auth.md)). If they authenticate every
  caller, SSRF reaches only unauthenticated endpoints.
- **Is the response returned to the user?** If yes, a successful SSRF reads data directly. If no, it is
  blind, and the remaining risks are side effects of the request and error or timing differences,
  so return one error and one status for every failure.

## Failure modes & operational cost

- **Checking the name, not the address.** Every encoding row in the table.
- **Checking, then resolving again.** The rebinding row: a `public_address()` call before a plain
  `httpx.get(url)` is two resolutions.
- **Checking one hop.** The redirect row.
- **IP literals skipping the check.** Node's `net.connect` does not call a custom `lookup` for an IP
  literal, so a check placed only in `lookup` misses `http://127.0.0.1/`. The connector above checks
  literals itself.
- **Two parsers.** `http://127.0.0.1\@images.example.com/` has host `images.example.com` for
  Python's `urlsplit` and httpx, and `127.0.0.1` for WHATWG `URL`. Validate with the same parser
  that fetches.
- **Timeouts that are per step.** httpx's `timeout=5.0` and undici's `headersTimeout` and
  `bodyTimeout` limit each wait, not the whole request; a body trickling one chunk every four seconds
  holds a worker until the size cap. Add a total deadline if that matters.
- **Rejecting without releasing.** Without the `cancel()` line, each early rejection (a redirect, a
  404, a non-image type) left its connection open: 20 of 20 against a server that keeps trickling,
  still open after 8 s. With it, 0. Python's `with` blocks close the connection on every exit, and
  the size-cap `throw` in Node already cancels the stream by leaving the `for await` loop.
- **Cost:** a blocklist to maintain as networks are added, one more DNS lookup per fetch that cannot
  be shared with the client's cache, and a test suite of encodings and a rebinding resolver.

## Open questions / to verify

Checked in this session (Python 3.14.8, httpx 0.29.0, mypy 2.5.0 `--strict`; Node 24.24.0,
undici 8.14.1, TypeScript 7.1.2 `--strict`; Linux 7.0), against a fake metadata server and image
server on loopback with test-controlled resolution: every row of the variant table, the redirect,
rebinding, TLS, size and blind-SSRF runs in both runtimes, and Python's `ipaddress` flags in the Find
the bug. Read 2026-12-19: OWASP SSRF Prevention Cheat Sheet ("Case 2", deny lists, DNS, redirects,
IMDSv2, quoted); OWASP API Security Top 10 2023, API7; AWS EC2 documentation on IMDSv2; Alibaba
Cloud ECS documentation on `100.100.100.200`. Not checked:

- Real metadata services: IMDSv2's behaviour, GCP's `Metadata-Flavor` header and Azure's
  `Metadata: true` header are docs-only or from memory.
- Whether `::7f00:1` or NAT64 addresses reach anything on a real network; they were only classified.
- Node's bundled `fetch` (undici 7.30.4 in Node 24.24.0) with this npm `Agent` was not tested; the
  snippet imports `fetch` from the npm package.
- OWASP's 2021 web Top 10 date is from memory; CWE-918 was not re-read.

## Sources

- [OWASP API Security Top 10 (2023) — API7 Server Side Request Forgery](https://api-security.owasp.org/editions/2023/en/0xa7-server-side-request-forgery/)
- [OWASP — Server-Side Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)
- [CWE-918 — Server-Side Request Forgery](https://cwe.mitre.org/data/definitions/918.html)
- [AWS — Use the Instance Metadata Service (IMDSv2)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [Alibaba Cloud — View instance metadata](https://www.alibabacloud.com/help/en/ecs/user-guide/view-instance-metadata)
- [IANA — IPv4 Special-Purpose Address Registry](https://www.iana.org/assignments/iana-ipv4-special-registry/)
- [IANA — IPv6 Special-Purpose Address Registry](https://www.iana.org/assignments/iana-ipv6-special-registry/)
- [RFC 6598 — Shared Address Space (100.64.0.0/10)](https://www.rfc-editor.org/rfc/rfc6598)
- [Python — `ipaddress`](https://docs.python.org/3.14/library/ipaddress.html)
- [Node.js — `net.BlockList`](https://nodejs.org/api/net.html#class-netblocklist)
- [undici — `Agent` and `buildConnector`](https://undici.nodejs.org/#/docs/api/Connector)
