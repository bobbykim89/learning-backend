---
title: "`stale-while-revalidate` / `stale-if-error`; CDN cache keys and purging"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-21
---

## What it is

A CDN is a [shared cache](http-caching.md) run as many caches close to clients, in front of one origin.
[HTTP caching](http-caching.md) covers which responses it may store and for how long. Three further
questions decide how useful it is, and they are this topic: what it serves once a response is stale,
which requests count as the same object, and how objects are removed before they expire. Varnish stands
in for the edge here: it shows the HTTP semantics, not any vendor's behaviour.

**Stale serving** is answering from a stale stored response, within a window, either while the cache
revalidates it in the background or while the origin fails. RFC 5861 gives the origin two directives
for it:

- `stale-while-revalidate=N`: "caches MAY serve the response in which it appears after it becomes stale,
  up to the indicated number of seconds", and "SHOULD attempt to revalidate it while still serving stale
  responses (i.e., without blocking)".
- `stale-if-error=N`: "when an error is encountered, a cached stale response MAY be used to satisfy the
  request, regardless of other freshness information", where an error is a 500, 502, 503 or 504.

Varnish calls its stale window **grace**. Observed in 9.1.1 with its built-in VCL: grace is the
response's `stale-while-revalidate` if present, else 10 s (`default_grace`), for every response;
`stale-if-error` and `must-revalidate` are ignored. A request for an object in grace gets the stale
copy (here marked `STALE`) and starts a background fetch that sends the stored validators.

Varnish's built-in VCL looks a request up by its URL and `Host` header, and `Vary` adds the named
request headers; together they are its [cache key](cache-key-design.md). So `/articles/7?utm_source=mail`
and `/articles/7` are two objects, as are `?a=1&b=2` and `?b=2&a=1`, though the origin returns the same
body for all of them. Normalising the URL before lookup (dropping parameters the origin ignores,
sorting the rest) merges them.

**Purge** is removing stored responses from a shared cache before they expire. It comes at three
granularities:

- **By URL:** one key. In Varnish, `return (purge)` for a request removes the object stored under
  that request's key.
- **By ban:** an expression tested against stored objects, such as a URL pattern. Varnish keeps each
  ban on a list (`varnishadm ban.list`) and objects that match it are no longer served.
- **By tag:** the origin labels each response, and one request removes everything with that label.
  Varnish's `xkey` module does it; the vendor forms are Fastly's `Surrogate-Key` and Cloudflare's
  `Cache-Tag` response headers (vendor documentation, not tested here).

When to purge and when to let entries expire is [invalidation strategy](cache-invalidation.md).

**Origin shielding and tiered caching** put one cache layer between the edge caches and the origin, so
a miss at many edge locations becomes at most one request to the origin. AWS: with Origin Shield "all
requests from all of the CloudFront caching layers to your origin go through Origin Shield". Cloudflare:
in Tiered Cache "only the upper-tier can ask the origin for content". Both are vendor documentation,
not tested here. Running code at the edge, as opposed to caching there, is [Phase 10 — Edge compute
and CDN-level logic](../10-scaling/edge-compute.md).

**GraphQL.** Queries sent as `POST` cannot be served from any HTTP cache ([HTTP
caching](http-caching.md)). A persisted query sent as `GET`, the query's identifier and its variables in
the URL, is an ordinary `GET`: a CDN can store it, keyed by that URL, so the variables' order and
encoding split the key just as query parameters do below. Persisted queries themselves are [Phase 5 —
GraphQL in production](../05-api-design/graphql-in-production.md).

## Why it exists (what came before)

Before CDNs, the shared caches a site controlled were its own reverse proxies, next to the origin and
far from most users. CDNs put caches the site controls near users, and with control came purging.
RFC 2616 already let a cache return a stale response in carefully considered circumstances (as RFC
5861, section 1, quotes it); RFC 5861 (2010) let the origin name the circumstances and the window.
Purging by tag exists because one change to the data invalidates many URLs, and only the origin knows
which.

## Smallest example

Setup: the [reference workload](load-testing.md#the-reference-workload) on an AMD Ryzen 7 5800X, 16
logical CPUs; the Python service (CPython 3.14.8, FastAPI 0.168.3) with the headers from [HTTP
caching](http-caching.md), on CPUs 0,1,8,9; Varnish 9.1.1 (`varnish:9.1.1`) with its built-in VCL,
1 GB of storage and PostgreSQL 18.7 on VM vCPUs 2,3,10,11 of Docker Desktop; k6 v2.4.0, open model, on
4–7,12–15, replaying the stream through Varnish at 220 req/s, 50% of Python's saturation reference
value (440 req/s, a clean-run threshold from one session, not a ceiling). Every run starts with an
empty cache and is 10 s of warm-up from the same stream, discarded, then 30 s measured; three runs per
condition, interleaved: median [min–max]. No run dropped an iteration.

**The origin stopped mid-run.** Each response is fresh for 5 s. The origin was stopped 19.1 s into the
run and was answering again 15.65 s later; 3,442–3,444 requests were answered meanwhile. Varnish's own
`cache_hit_grace` equalled the client's `STALE` count in every run.

```text
Cache-Control                          grace   503s while down                largest Age served
public, max-age=5                      10 s    2,069 [2,068–2,074]   60.1%    14 s
  ..., stale-while-revalidate=60       60 s    1,447 [1,447–1,451]   42.0%    33 s
  ..., stale-if-error=60               10 s    2,070 [2,066–2,073]   60.1%    14 s

503s per second, run 1, at +0 s / +5 s / +10 s / +14 s after the stop:
  max-age=5 only                       89 / 115 / 134 / 211
  stale-while-revalidate=60            86 /  95 /  95 /  94
```

In every run the first `503` came within 0.1 s of the stop and the last 15.5–15.6 s after it, when the
origin returned. With the default 10 s of grace, the errors climbed as each stored object passed 5 + 10
s since its fetch. A model of grace (an object is fresh for its TTL, served stale for its grace while a
background fetch can succeed, never refreshed while the origin is down, and a key never fetched always
fails) predicted 2,097–2,101 and 1,460–1,461 errors against the 2,068–2,074 and 1,447–1,451 measured.
`stale-if-error=60` changed nothing, because Varnish ignored it.

Sixty seconds of stale serving still left 42% of requests failing: they were for IDs the cache had
never stored. This cache was 19 s old, and a Zipf stream keeps asking for IDs it has not seen. Stale
serving protects what is stored, not the long tail. Honouring `stale-if-error` took one override, a
grace taken from the directive:

```text
sub vcl_backend_response {
    if (beresp.http.Cache-Control ~ "(?i)stale-if-error=[0-9]+") {
        set beresp.grace = std.duration(regsub(beresp.http.Cache-Control,
            "(?i)^.*stale-if-error=([0-9]+).*$", "\1s"), beresp.grace);
    }
}
```

With `public, max-age=2, stale-if-error=30` and the origin stopped, a request 14 s later got `503` with
the built-in VCL and the stale `200` (`Age: 14`) with the override; at age 28 still stale, at age 32 a
`503`. Varnish's grace does not tell revalidation from failure, so this also serves one stale response
per expiry while the origin is healthy.

**Query strings in the key.** Half the requests carried `?utm_source=v1` to `v10` (seed 19), which the
origin ignores. The k6 script adds them per stream position:

```javascript
  let url = `${BASE}/articles/${id}`;
  if (MODE === "qs" && variants[i] > 0) url += `?utm_source=v${variants[i]}`;
```

The same runs with the URL normalised in `vcl_recv` before lookup (`import std;` at the top):

```text
set req.url = regsuball(req.url, "(?<=[?&])utm_[^&]*(&|$)", "");
set req.url = std.querysort(regsub(req.url, "[?&]$", ""));
```

The model from [HTTP caching](http-caching.md) predicts both: a request hits if its key was requested
earlier in the run.

```text
                 predicted   Varnish counters          client X-Cache            origin CPU per request
raw URL key      0.4430      0.4433 [0.4432–0.4435]    0.4433 [0.4431–0.4433]    1.20 ms [1.20–1.23]
normalised       0.5950      0.5950 [0.5950–0.5951]    0.5951 [0.5951–0.5952]    0.87 ms [0.87–0.87]
```

Unnormalised keys lost 15 points of hit ratio and sent 38% more requests to the origin (3,664
[3,657–3,664] misses against 2,663 [2,662–2,665]); the edge's median was 3.08 [3.08–3.09] ms against
0.61 [0.61–0.61]. The normalised run matched the run with no query strings at all. The counters' window
is the 1 s samples nearest the measured window's edges; over whole runs Varnish's hit and miss totals
equalled the client's exactly. A probe confirmed the rewrite: `?b=2&a=1` and `?a=1&utm_campaign=z&b=2`
shared one object with `?a=1&b=2`.

**Purging.** One VCL, allowed only from private addresses, accepts three purge requests: `PURGE` for
a URL, `BAN` with an `X-Ban-Path` header, and `XKEY-PURGE` with an `X-Key` tag.

### Find the bug

The editor's save path updates the article, then purges it from the cache so readers see the change
before its `max-age` runs out.

```python
import os
import urllib.request

import psycopg

EDGE = os.environ["EDGE_URL"]  # the shared cache in front of the article service


def purge_article(article_id: int) -> None:
    req = urllib.request.Request(f"{EDGE}/articles/{article_id}", method="PURGE")
    with urllib.request.urlopen(req, timeout=2) as resp:
        resp.read()


def save_body(conn: psycopg.Connection, article_id: int, body_md: str) -> None:
    with conn.transaction():
        conn.execute(
            "UPDATE articles SET body_md = %s, updated_at = now() WHERE id = %s",
            (body_md, article_id),
        )
    purge_article(article_id)
```

<details><summary>Answer</summary>

A purge by URL removes one cache key, and the article is stored under many: every query string a
reader arrived with is another object, and so is every spelling of the ID the service accepts. Both
services answered `/articles/026568` and `/articles/%32%36%35%36%38` with article 26568. Against Varnish
with 14 stored variants (bare, `?utm_source=v1` to `v10`, two zero-padded, one percent-encoded),
`save_body` left 13 of the 14 serving the old `ETag` until their `max-age` ran out; only the bare URL
was refetched. Normalising the key merges the variants the origin ignores, but not ones it reads. Fix:
purge by tag, so every stored variant of the article goes, whatever its URL. The origin sends the tag
(`xkey`, read by Varnish's `xkey` module) from the row it loaded, not from the URL:

```python
    headers = cache_headers(ARTICLE_CC) | {
        "ETag": etag, "Last-Modified": formatdate(epoch, usegmt=True),
        "xkey": f"article-{id_}"}  # from the row, whatever spelling of the ID was asked for
```

```typescript
  res.set({
    ...cacheHeaders(ARTICLE_CC),
    ETag: etag,
    "Last-Modified": new Date(Number(row.epoch) * 1000).toUTCString(),
    xkey: `article-${row.id}`, // from the row, whatever spelling of the ID was asked for
  });
```

A tag cut from the URL in VCL instead (`regsub` on `bereq.url`) gave the zero-padded copies
`article-026568` and `article-0026568`, and the percent-encoded one no ID at all, so 3 of 14 kept the
old version after the tag purge. With the origin's tag and the tag purge below substituted, 0 of 14
served the old version, in Python and in TypeScript, against either service:

```python
def purge_article(article_id: int) -> None:
    # Every cached variant of the article carries the tag, whatever its query string.
    req = urllib.request.Request(
        f"{EDGE}/", method="XKEY-PURGE", headers={"X-Key": f"article-{article_id}"}
    )
    with urllib.request.urlopen(req, timeout=2) as resp:
        resp.read()
```

```typescript
export async function purgeArticle(articleId: number): Promise<void> {
  // Every cached variant of the article carries the tag, whatever its query string.
  const res = await fetch(`${EDGE}/`, {
    method: "XKEY-PURGE",
    headers: { "X-Key": `article-${articleId}` },
    signal: AbortSignal.timeout(2000),
  });
  await res.text();
  if (!res.ok) throw new Error(`purge answered ${res.status}`);
}
```

Both raised on an error status, and after 2.0 s against a server that never answered. A ban on the
path is matched against the stored URL with or without a query string: a ban for `/articles/26568`
turned the bare and `?utm_source=v1` copies into misses, but left `/articles/026568`, the
percent-encoded copy and `/articles/265680` hits. Like a URL purge, it sees spellings, not articles. On
a CDN the tag is the vendor's surrogate-key header, sent by the origin in the same way. The tag purge
does not close the race in which a purge competes with a refill (Failure modes, below); that is
[invalidation strategy](cache-invalidation.md)'s problem.

</details>

## Tradeoffs & when it's wrong

**Caching at the edge, or only at the origin.** For the edge: hits never cross to the origin, so the
origin is sized for misses (59.5% of requests never reached it here, in a cache at most 40 s old),
clients get answers from nearby, and stale serving keeps known objects answering through an outage (58%
of requests answered while the origin was down with `stale-while-revalidate=60`, 40% with the default 10
s grace, against none without a cache). Against: it is a second copy keyed by URL, which the origin's
code does not control, so every write needs a purge that reaches every variant and every location; stale
serving shows old data by design; a personalised response stored there leaks; and what a request saw
depends on which location and object age, which is harder to debug. For origin-only caching
([Redis](redis-fundamentals.md), [in-process](in-process-caching.md)): keys are the code's own, and Redis
is invalidated in one place, where an in-process cache must be reached instance by instance ([In-process
caching](in-process-caching.md)). Against: every request still makes the network trip and needs the
origin up.

**A long stale window, or a short one.** Long: outages and slow revalidations are hidden for what is
stored. Short: readers see current data or an error, never a version minutes old. RFC 5861 puts it
plainly: with `max-age` and `stale-while-revalidate` both 600, "the server must be able to tolerate the
response being served from cache for up to 20 minutes". The tolerance is [Consistency
implications](cache-consistency.md)'s staleness budget.

**Purge on write, or a short lifetime.** Purging keeps a long lifetime and fresh data together, at the
cost of a purge path that must cover every key; a short lifetime needs no purge but sends a share of
reads back to the origin every few seconds. The full comparison is [invalidation
strategy](cache-invalidation.md).

### What would change the answer

- **Is the response the same for every user?** If yes, the edge can hold it; if it depends on who asks,
  keep it at the origin, or the CDN's only safe answer is to pass it through.
- **How stale may a reader's view be?** Minutes: a long `stale-while-revalidate` and `stale-if-error`
  hide outages. Seconds, or never: a short window, purge on write, and accept errors in an outage.
- **Does one write change many URLs?** If yes (an article on lists, feeds and query variants), tag
  responses and purge by tag; if each change maps to one URL, a purge by URL is enough.
- **Do requests carry parameters the origin ignores?** If yes (tracking parameters, reordered
  variables), normalise the key at the edge; 15 points of hit ratio were lost to them here. If the
  origin reads every parameter, leave the URL alone.
- **How much traffic goes to keys the cache has not stored?** A long tail (Zipf, a young cache): stale
  serving cannot cover it, so the origin's availability still matters. A small hot set: stale serving
  covers nearly everything.
- **How many edge locations miss at once?** Many: a shield or upper tier collapses their misses into
  one request; one location or a single reverse proxy gains nothing from it.

## Failure modes & operational cost

- **Errors that do not look like errors.** In grace, an outage returns `200`s with a growing `Age`.
  Monitor the cache's `cache_hit_grace` and backend failures (3,203–3,211 failed fetches per outage run
  here), not only client status codes.
- **The long tail fails first.** 42% of requests failed during the outage even with a 60 s window,
  because the cache had never stored them.
- **A directive the cache ignores.** Varnish 9.1.1's built-in VCL ignored `stale-if-error`,
  `must-revalidate` and the revalidation `s-maxage` requires; each policy has to be checked against the
  cache actually deployed.
- **A purge that misses variants.** The Find the bug above: a URL purge reached 1 of 14 stored copies,
  and a tag cut from the URL missed the 3 that spelled the ID differently.
- **An open purge endpoint.** Anyone who can purge can empty the cache and send the full load to the
  origin. Restrict it (an ACL here, an API token at a CDN). The ban here also splices a request header
  into a regular expression, so a caller choosing the header chooses what is banned.
- **A purge racing a refill.** A request that read the old row just before the commit can store it
  again just after the purge. Purge-on-write narrows the stale window; closing it is
  [invalidation strategy](cache-invalidation.md)'s problem.
- **Normalising too much.** Dropping a parameter the origin does read serves one variant to all; only
  parameters known to be ignored may be removed.
- **Cost.** A CDN is a bill and a vendor API with its own limits (tag counts and sizes, purge rates);
  a self-run Varnish costs memory (1 GB here) and an operator.

## Open questions / to verify

Checked in this session: every snippet and number above (mypy 2.5.0 and TypeScript 7.1.2, strict);
Varnish 9.1.1's handling of `stale-while-revalidate`, `stale-if-error`, `must-revalidate`, `s-maxage`
and grace, by request; RFC 5861's wording. Not checked:

- Vendor behaviour, from vendor documentation read 2026-12-21 and not tested: Cloudflare honours
  `stale-while-revalidate` and `stale-if-error` (ignored with Always Online), treats `s-maxage` as
  implying `proxy-revalidate` and disabling `stale-while-revalidate`, and allows 1,000 `Cache-Tag`
  tags per resource of 1–1,024 bytes, stripped before the client; Fastly limits `Surrogate-Key` tokens
  to 1 KB and the header to 16 KB.
- Varnish's own grace documentation (the page could not be fetched), `keep`, and serving a short grace
  while the backend is healthy and a long one while a health probe marks it sick.
- How Varnish retires bans, and what a long ban list costs per lookup.
- Soft purge (marking stale rather than removing) at any vendor.
- How much a shield or tier raises the hit ratio for this stream across several locations.

## Sources

- [RFC 5861, HTTP Cache-Control Extensions for Stale Content](https://www.rfc-editor.org/rfc/rfc5861) (read 2026-12-21)
- [RFC 9111, HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111) (read 2026-12-21)
- Varnish 9.1.1's built-in VCL, printed by `varnishd -x builtin` from the `varnish:9.1.1` image; [Varnish documentation](https://varnish-cache.org/docs/) (not read here)
- Vendor documentation, labelled as vendor behaviour and not tested: [Cloudflare, Cache-Control](https://developers.cloudflare.com/cache/concepts/cache-control/), [Cloudflare, purge by cache tags](https://developers.cloudflare.com/cache/how-to/purge-cache/purge-by-tags/), [Cloudflare, Tiered Cache](https://developers.cloudflare.com/cache/how-to/tiered-cache/), [Fastly, working with surrogate keys](https://www.fastly.com/documentation/guides/full-site-delivery/purging/working-with-surrogate-keys/), [AWS, CloudFront Origin Shield](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/origin-shield.html) (all read 2026-12-21)
