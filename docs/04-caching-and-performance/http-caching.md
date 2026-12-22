---
title: "HTTP caching: `Cache-Control` directives, `ETag`, conditional requests, `Vary`"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-21
---

## What it is

The rules by which a response to a `GET` is stored and reused without asking the origin, and by which
a stored copy is checked cheaply instead of fetched again. RFC 9111 defines them; RFC 9110 defines the
validators and conditional requests they rely on. Terms used with these meanings throughout Phase 4:

- **Private cache:** one client's store, a browser's. **Shared cache:** one store serving many
  clients: a reverse proxy, a CDN. What may live in each differs, and shared caches at the edge are
  [CDN caching](cdn-caching.md).
- **Fresh:** a stored response whose age is below its freshness lifetime; a cache may reuse it without
  contacting the origin. **Stale:** past that lifetime; reusing it needs revalidation, unless a
  directive allows serving it stale.
- **Validator:** a value the origin attaches to a representation so a cache can ask "is this still
  current?": an `ETag`, or `Last-Modified`. **Revalidation:** that question, a conditional request
  carrying the validator (`If-None-Match`, `If-Modified-Since`). The origin answers `304 Not Modified`
  with no body, or `200` with the new representation.

**Freshness** comes from `Cache-Control: max-age=N` (`s-maxage=N` overrides it in shared caches),
else from `Expires`, else a cache may guess: RFC 9111 allows "a heuristic expiration value that is no
more than some fraction of the interval since" `Last-Modified`; "A typical setting of this fraction
might be 10%." A response with no `Cache-Control` is therefore not uncached; it is cached for a time
the cache picks.

**The directives** (response side):

| Directive | Means |
|---|---|
| `max-age=N` | fresh for N seconds in any cache |
| `s-maxage=N` | in a shared cache, replaces `max-age`, and a stale copy must be revalidated before reuse |
| `public` | a shared cache may store it even where it otherwise could not (a request with `Authorization`) |
| `private` | only a private cache may store it |
| `no-cache` | may be stored, but "MUST NOT be used to satisfy any other request without forwarding it for validation" |
| `no-store` | "MUST NOT store any part of either the immediate request or the response" |
| `must-revalidate` | once stale, never reused without successful revalidation, even if the origin is down |
| `immutable` | RFC 8246: during freshness, do not revalidate even on reload |

**Validators.** A strong validator "changes value whenever a change occurs to the representation data
that would be observable in the content of a 200 (OK) response" (RFC 9110). A weak one, `W/"…"`, may
stay the same across changes the server deems insignificant. `If-None-Match` uses the weak comparison
(a `W/` prefix is ignored, `*` matches anything), and a recipient "MUST ignore If-Modified-Since if the
request contains an If-None-Match header field". The same `ETag` sent back in `If-Match` is a
concurrency token for writes; that is [Phase 2 — Optimistic vs pessimistic concurrency
control](../02-data/transactions-and-concurrency/optimistic-vs-pessimistic-locking.md).

**`Vary`** lists request headers that select the representation. A cache adds their values to the key:
a stored response is reused only for a request with matching values for every header named.

**Not `POST`.** A GraphQL API usually sends every query as a `POST` to one URL, and RFC 9110 says "a
POST request cannot be satisfied by a cached POST response". None of the above applies to those
queries; Varnish passes every method but `GET` and `HEAD` to the origin. What a CDN can cache of
GraphQL is in [CDN caching](cdn-caching.md); the problem in full is [Phase 5 — GraphQL in
production](../05-api-design/graphql-in-production.md).

## Why it exists (what came before)

HTTP/1.0 had `Expires`, `Last-Modified` and `If-Modified-Since`: a date to keep until, and a date to
compare, both at one-second resolution and both dependent on clocks. HTTP/1.1 (RFC 2068, 1997, then
RFC 2616) added `Cache-Control` with relative lifetimes, entity tags that need no clock, `Vary` for
negotiated content, and the shared/private distinction for proxies. The caching rules were split out as
RFC 7234 (2014) and revised as RFC 9111 (2022); `stale-while-revalidate`, `stale-if-error` (RFC 5861)
and `immutable` (RFC 8246) are extensions. The [cache hierarchy](cache-hierarchy.md) places the
browser and the edge among the other layers.

## Smallest example

Setup: the [reference workload](load-testing.md#the-reference-workload) on an AMD Ryzen 7 5800X, 16
logical CPUs. Services (CPython 3.14.8 with FastAPI 0.168.3; Node 24.24.0 with Express 5.3.0) on CPUs
0,1,8,9; k6 v2.4.0, open model, on 4–7,12–15; PostgreSQL 18.7 and Varnish 9.1.1 on VM vCPUs 2,3,10,11
of Docker Desktop. Each point is three runs, 10 s warm-up discarded and 30 s measured, interleaved in
one session per runtime: median [min–max]. No run dropped an iteration or failed a request, and no
run's p99 or in-flight count rose across its window. Rates are fractions of the saturation reference
values (Python 440 req/s, Node 3,000 req/s: clean-run thresholds from one session, not ceilings).

Both services gained `Cache-Control` per route, an `ETag` in strong form (no `W/`) from the ID and
`updated_at`, `Last-Modified`, and a `304` when the validator matches. Express's own `ETag` is off:
Express 5.3.0 adds a weak one hashed from the body (`W/"11-…"`, observed), FastAPI none. Both answered
14,653 requests identically, `404`s, malformed dates and every `If-None-Match` form included. What
changed:

```python
ARTICLE_CC = os.environ.get("ARTICLE_CC", "public, max-age=60")
IMF_DATE = re.compile(r"(Mon|Tue|Wed|Thu|Fri|Sat|Sun), [0-9]{2} "
                      r"(Jan|Feb|Mar|Apr|May|Jun|Jul|Aug|Sep|Oct|Nov|Dec) [0-9]{4} ([01][0-9]|2[0-3]):[0-5][0-9]:[0-5][0-9] GMT")


def not_modified(if_none_match: str | None, if_modified_since: str | None,
                 etag: str, modified: int) -> bool:
    if if_none_match is not None:
        return if_none_match.strip() == "*" or any(
            tag.strip().removeprefix("W/") == etag for tag in if_none_match.split(","))
    if if_modified_since is None or not IMF_DATE.fullmatch(if_modified_since.strip()):
        return False
    try:
        since = calendar.timegm(time.strptime(if_modified_since.strip(), "%a, %d %b %Y %H:%M:%S GMT"))
    except ValueError:
        return False
    return modified <= since

# in get_article, after the row is read (the query adds extract(epoch FROM a.updated_at)::bigint):
    id_, slug, title, author, body_md, updated_at, epoch = row
    etag = f'"{id_}-{epoch}"'
    headers = cache_headers(ARTICLE_CC) | {
        "ETag": etag, "Last-Modified": formatdate(epoch, usegmt=True)}
    if not_modified(request.headers.get("if-none-match"),
                    request.headers.get("if-modified-since"), etag, epoch):
        return Response(status_code=304, headers=headers)
    return JSONResponse({"id": id_, "slug": slug, "title": title, "author": author,
                         "html": md.render(body_md), "updated_at": updated_at}, headers=headers)
```

```typescript
app.set("etag", false); // Express would add a weak ETag hashed from the body; FastAPI adds none

// notModified() is the same rule: If-None-Match decides when present; else a valid IMF-fixdate
// in If-Modified-Since, parsed with Date.UTC and rejected if the day does not round-trip.
  const etag = `"${row.id}-${row.epoch}"`;
  res.set({
    ...cacheHeaders(ARTICLE_CC),
    ETag: etag,
    "Last-Modified": new Date(Number(row.epoch) * 1000).toUTCString(),
  });
  if (notModified(req.get("If-None-Match"), req.get("If-Modified-Since"), etag, Number(row.epoch))) {
    res.status(304).end();
    return;
  }
  // res.json() would pass through res.send(), which answers 304 by itself from these headers with
  // Express's own date parsing; end() sends exactly what the rule above decided.
  res.type("json").end(JSON.stringify({
    id: Number(row.id),
    slug: row.slug,
    title: row.title,
    author: row.display_name,
    html: md.render(row.body_md),
    updated_at: row.updated_at,
  }));
```

**What a `304` saves.** k6 replayed the stream straight at each service, at 50% of saturation, once
without a validator and once sending each article's current `ETag` in `If-None-Match` (every answer a
`304`). No cache in between. Bytes are per response, headers included; CPU is the service's:

```text
                       mean ms             p99 ms              bytes    CPU per request
Python 220 req/s  200  3.15 [3.14–3.15]    4.42 [4.33–4.52]    6,430    2.158 ms [2.150–2.159]
                  304  1.60 [1.59–1.60]    1.87 [1.87–1.91]      190    0.608 ms [0.603–0.608]
Node 1,500 req/s  200  0.97 [0.97–1.01]    1.83 [1.81–1.97]    6,558    0.289 ms [0.287–0.295]
                  304  0.68 [0.67–0.69]    1.20 [1.17–1.39]      243    0.128 ms [0.126–0.128]
```

The `304` saved 96–97% of the bytes and 72% (Python) or 56% (Node) of the CPU, not all of it: the query
still ran, because the validator comes from the row. A revalidation is still a round trip to the
origin; it is cheaper, not free.

**Who stores what.** Each policy, two requests for `/articles/26568`: in Chrome 159.0.8154.58
(headless, a new empty profile, two `fetch()` calls 1 s apart from a page on the service's origin),
and through Varnish 9.1.1 running its built-in VCL. Observed:

| `Cache-Control` | Chrome, second request | Varnish |
|---|---|---|
| `public, max-age=60` | not sent: disk cache | stored, TTL 60 s, `HIT` |
| `private, max-age=60` | not sent: disk cache | not stored: every request to the origin |
| `no-cache` | sent with `If-None-Match` and `If-Modified-Since`; `304`; page saw `200` | not stored: every request a full `200` from the origin |
| `no-store` | sent without validators; `200` | not stored |
| none (`Last-Modified` 15 months old) | not sent: disk cache (heuristic freshness) | stored for its `default_ttl`, 120 s |
| `max-age=0, s-maxage=N` | N=60: sent conditionally; `304` | N=30: stored, TTL 30 s, `HIT` |
| `public, max-age=2`, 3 s apart | sent conditionally; `304` | served stale at age 3 while it revalidated in the background (`304`) |

The browser stored `no-cache` and asked before each use, as the RFC says; Varnish's built-in VCL marks
any response whose `Cache-Control` matches `no-cache`, `no-store` or `private` uncacheable, so a shared
cache in front of a `no-cache` API saved nothing. A request carrying `Authorization` or `Cookie` went
past Varnish to the origin even for a `public` response, and `immutable` changed nothing in it.
Varnish also served a `must-revalidate` response stale, and gave an `s-maxage` one 10 s of grace
(its TTL record), though both forbid that; this is [stale serving](cdn-caching.md).

**`Vary` in a shared cache.** The origin sent `Vary: User-Agent`, and the client sent one of 20
`User-Agent` values per request, uniformly (seed 17). k6 replayed the stream through a cold Varnish at
220 req/s (50% of Python's saturation value, Python origin, `max-age=60`); the 10 s warm-up filled the
cache from the same stream and the hit ratio counts the 6,600 measured requests. A model predicts it:
nothing expires or is evicted within 40 s, so a request hits if its key was requested earlier in the
run.

```text
                    predicted   Varnish counters          client X-Cache            origin CPU per request
no Vary             0.5950      0.5950 [0.5950–0.5950]    0.5951 [0.5951–0.5952]    0.89 ms [0.87–0.95]
Vary: User-Agent    0.3492      0.3490 [0.3490–0.3492]    0.3494 [0.3494–0.3495]    1.39 ms [1.38–1.45]
```

Twenty variants cut the hit ratio by 25 points and sent 61% more requests to the origin (2,665 misses
against 4,283 [4,283–4,289] in the counters). The origin's CPU per request is close to the miss ratio
times the 2.158 ms a `200` cost above (0.87 and 1.40 ms). The edge's median went from 0.61
[0.60–0.65] ms to 3.36 [3.34–3.49] ms because the median request became a miss. The counters' window is the 1 s samples
nearest the measured window's edges; over whole runs Varnish's hit and miss totals equalled the
client's exactly. The model departs from Varnish in one way that did not show here: it ignores eviction.

**A cached `404`.** With `public, max-age=10` on `404`s, an article inserted right after its ID was
requested stayed a `404` for 11 s: the request at 11.1 s got the stale `404` while Varnish fetched again,
and the next got the article. Sent with the success lifetime, 60 s, the `404` was still served at 31 s.
A `503` sent as `public, max-age=30` was not stored at all: Varnish gave it a TTL of −1.

### Find the bug

Another version of the Node route, with the same validator as the example above.

```typescript
  const body = JSON.stringify({
    id: Number(row.id),
    slug: row.slug,
    title: row.title,
    author: row.display_name,
    html: md.render(row.body_md),
    updated_at: row.updated_at,
  });
  const etag = `"${row.id}-${row.epoch}"`;
  res.set({
    ...cacheHeaders(ARTICLE_CC),
    ETag: etag,
    "Last-Modified": new Date(Number(row.epoch) * 1000).toUTCString(),
  });
  if (notModified(req.get("If-None-Match"), req.get("If-Modified-Since"), etag, Number(row.epoch))) {
    res.status(304).end();
    return;
  }
  // res.json() would pass through res.send(), which answers 304 by itself from these headers with
  // Express's own date parsing; end() sends exactly what the rule above decided.
  res.type("json").end(body);
```

<details><summary>Answer</summary>

The Markdown is rendered and the JSON serialised before the validator is checked, so a `304` does all
the work of a `200` and then throws it away. On the wire nothing looks wrong: same status, same 243
bytes. Measured as above (Node, 1,500 req/s, every request a `304`), this route used 0.286 ms
[0.283–0.306] of CPU per request, the same as a full `200` (0.289 [0.287–0.295]) and more than twice the
correct route's 0.128 [0.126–0.128]; mean latency 0.96 [0.95–1.10] ms against 0.68 [0.67–0.69]. Fix:
decide the `304` first and build the body after it, as the example above does. (Express's default
`ETag`, a hash of the finished body, saves no rendering for the same reason.) The validator's input
gaps (author renames, one-second resolution) are a separate matter, covered in Failure modes.

</details>

## Tradeoffs & when it's wrong

**A long `max-age`, or `no-cache` with a validator.** For a long lifetime: a fresh hit costs the origin
nothing, not even the query a `304` still needs; the browser does not even send a request; it keeps
working when the origin is slow. Against: no one can take it back. A purge reaches a CDN, but nothing
reaches a browser's private cache, so a wrong page or a leaked field stays for the full lifetime.
For `no-cache` with a validator: every read is current, and the saving is still large where producing
the body is the cost (96–97% of bytes and 56–72% of CPU here). Against: every read is a round trip and a
lookup at the origin, so the origin must be up and sized for all reads, and in Varnish's built-in VCL
`no-cache` means "do not store", so a shared cache saves nothing. Between them sit a short `max-age`
with a validator, or a long `s-maxage` with a short `max-age`, where only the shared cache, which can be
purged, holds it long ([CDN caching](cdn-caching.md)).

**`public` or `private`.** `public` lets every client share one copy; one personalised response stored
as `public` is served to everyone. `private` is always safe for the shared cache and costs its hit ratio.
`Vary: Cookie` keeps per-user copies apart, at one variant per user: `private` with extra memory.

**What to `Vary` on.** Vary on a header that truly selects the body (`Accept-Encoding`, `Accept`), with
few values after normalisation. A header with many values multiplies the keys: 20 values cost 25 points
of hit ratio above. Normalising the header to a few classes before the cache keys on it is [cache key
design](cache-key-design.md).

### What would change the answer

- **Is the response the same for everyone allowed to see it?** If so, `public` and let shared caches
  hold it. If it depends on the cookie or token, `private`, or `no-store` if it must not persist on
  the device; do not rely on a shared cache's default for `Authorization`.
- **How old a version may a reader see?** Minutes or more: a `max-age` of that length, and the origin
  sees nothing within it. Seconds or none: `no-cache` with a validator; every read reaches the origin
  and only the body is saved.
- **Does the URL change when the content does?** Fingerprinted assets: a year's `max-age` with
  `immutable` is safe. A stable URL like `/articles/26568`: keep `max-age` short, because a browser's
  copy cannot be recalled.
- **Is the cost in producing the body or in finding out whether it changed?** Body (rendering, as here):
  a `304` saves most of it. Lookup: a validator saves bytes but not the work; cache the answer in a
  layer that skips the lookup.
- **How many values does the `Vary` header take?** Two or three after normalisation (`Accept-Encoding`):
  little cost. Tens or per-client (`User-Agent`, `Cookie`): the hit ratio falls with each; normalise
  first or do not vary.
- **Can a missing ID start to exist soon?** If IDs are created and requested at once, give `404` a
  lifetime of seconds; if a `404` is final (a deleted slug), it can live as long as a `200`.

## Failure modes & operational cost

- **A personal response cached as shared.** `public` on a response built from a cookie, or a shared
  cache configured to ignore `Cookie`, serves one user's page to the next. Varnish's built-in VCL passes
  requests with `Cookie` or `Authorization`, which is why custom VCL that strips them is the risky edit.
- **`no-cache` read as "do not store".** Browsers store and revalidate it; Varnish's built-in VCL does
  not store it. Both readings were observed above, so a policy has to be checked against each cache in
  the path.
- **Heuristic freshness.** A response with a `Last-Modified` and no `Cache-Control` was served from
  Chrome's disk cache without a request; the same response sat in Varnish for 120 s. Always send
  `Cache-Control`, even if it is `no-cache`.
- **A validator that misses an input.** The `ETag` here comes from the article's `id` and `updated_at`,
  but `author` is the joined display name: rename an author and the body changes while the `ETag` and
  `Last-Modified` do not, so every cache keeps answering `304`. It also has one-second resolution: two
  writes within a second share an `ETag`. A version column ([Phase 2 — Optimistic vs pessimistic
  concurrency control](../02-data/transactions-and-concurrency/optimistic-vs-pessimistic-locking.md))
  that every input bumps fixes both.
- **A cached `404` or error.** A `404` lived its full lifetime after the article existed (60 s above,
  plus one stale answer). Varnish did not store a `503`, but send errors `no-store` rather than rely
  on that. Operationally, a validator costs a column read per request, and `Vary` costs memory and
  hit ratio in every shared cache on the path.
- **Two frameworks, two rules.** Express's `res.send()` answers `304` by itself when the request's
  validators match the headers set; FastAPI never does. They disagreed on 3,870 malformed
  `If-Modified-Since` requests until `end()` replaced `res.json()`, the only change between two runs.

## Open questions / to verify

Checked in this session: every snippet and number above (mypy 2.5.0 and TypeScript 7.1.2, strict); the
Chrome and Varnish rows, with the versions named; RFC 9111, 9110 and 8246 wording. Not checked:

- Chrome's heuristic fraction. It cached a 15-month-old `Last-Modified` for at least 1 s; the fraction
  and any cap were not measured.
- `immutable` on reload in Chrome or any other browser: only `fetch()` was run, not a reload.
- Firefox and Safari; other shared caches' reading of `no-cache`, `private` and `s-maxage` (vendors: [CDN caching](cdn-caching.md)).
- Whether, and into what, each cache normalises `Accept-Encoding` and `Accept` before keying on them:
  not checked for Varnish 9.1.1, Chrome or any CDN. "Few values" above assumes it does.

## Sources

- [RFC 9111, HTTP Caching](https://www.rfc-editor.org/rfc/rfc9111) (read 2026-12-21)
- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110), sections 8.8 (validators), 9.3.3 (`POST`), 13 (conditional requests), 15 (heuristically cacheable status codes) (read 2026-12-21)
- [RFC 8246, HTTP Immutable Responses](https://www.rfc-editor.org/rfc/rfc8246) (read 2026-12-21)
- [RFC 5861, HTTP Cache-Control Extensions for Stale Content](https://www.rfc-editor.org/rfc/rfc5861) (read 2026-12-21)
- Varnish 9.1.1's built-in VCL, printed by `varnishd -x builtin` from the `varnish:9.1.1` image; [Varnish documentation](https://varnish-cache.org/docs/) (not read here)
- [Express 5 API reference: `app.set("etag")` and `res.send`](https://expressjs.com/en/5x/api.html) (not read here; behaviour observed with 5.3.0)
