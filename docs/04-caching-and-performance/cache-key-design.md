---
title: "Cache key design, namespacing, and versioned keys for bulk invalidation"
phase: 04-caching-and-performance
status: learning
updated: 2026-12-22
---

## What it is

A cache answers a request with whatever it holds under the key the request computes, so the key decides
which requests share an answer. Three terms, used with these meanings throughout Phase 4:

- **Cache key:** the string a cache stores and looks up a value by. It must differ whenever the response
  would differ, and only then.
- **Namespace:** the prefix shared by every key of one kind, here `blog:article:`. It keeps two
  applications, or two kinds of data, in one Redis from colliding, and gives one pattern
  (`blog:article:*`) that finds them all. Redis has none of its own: "Redis doesn't support namespaces or
  other categories for keys", and the colon convention is how keys are grouped (Redis keys page).
- **Versioned key:** a key that contains a counter kept in Redis (`blog:article:g7:26568:v1`, counter
  `blog:article:gen`). Incrementing the counter makes every key of the namespace unreachable at once;
  the old entries stay in memory until their TTL or eviction removes them.

The key this phase uses, and its four parts:

| Part | Here | Why it is there |
|---|---|---|
| namespace | `blog` | the application: another one sharing the server cannot collide |
| entity | `article` | the kind of value: authors or search results get their own |
| canonical ID | `26568` | the ID as the database has it, never as the URL spelled it |
| variant | `v1` | the body's format version; a locale or a user would go here too |

```python
def article_key(article_id: int) -> str:
    return f"blog:article:{article_id}:v{BODY_VERSION}"
```

```typescript
function articleKey(articleId: bigint): string {
  return `blog:article:${articleId}:v${BODY_VERSION}`;
}
```

Both return `blog:article:26568:v1` for article 26568. When entries die, and who removes them, is
[Invalidation strategies](cache-invalidation.md); this topic is what goes into the name.

## Why it exists (what came before)

An HTTP cache keys on what it can see, the URL, the `Host` header and the headers `Vary` names
([CDN caching](cdn-caching.md)). An application cache has no such default: the code that calls `SET`
chooses the string, so every input the response depends on has to be put there by hand, and every
input it does not depend on left out. Redis's keys page gives the conventions: "stick with a schema"
such as `object-type:id`; very long keys are "not a good idea", and hashing a long value "(for example
with SHA1) is a better idea"; the maximum key size is 512 MB.

## Smallest example

Setup as in [Caching patterns](caching-patterns.md): the [reference
workload](load-testing.md#the-reference-workload) plus its `PUT /articles/{id}`, Redis 8.12.2
(`redis:8.12.2`, persistence off, in the Docker Desktop VM), redis-py 8.2.1 on CPython 3.14.8, node-redis
6.4.0 on Node 24.24.0, AMD Ryzen 7 5800X (16 logical CPUs). Switches select the faulty keys below, the
same in both services; every result was identical in Python and Node unless stated.

**The canonical ID.** Both services answer `/articles/26568`, `/articles/026568` and
`/articles/%32%36%35%36%38` with article 26568. With the key cut from the URL's last path segment, as a
page cache keyed by URL would do, the three requests made three keys, all `MISS`:
`blog:article:26568:v1`, `blog:article:026568:v1` and `blog:article:%32%36%35%36%38:v1`. A write-through
`PUT /articles/26568` then set the first; the other two kept serving the old title, while the database
held the new one. With `article_key`, the second and third requests were `HIT`s on one key, and all three
returned the new title after the write. The ID is parsed to an integer before anything else sees it,
and every key and purge tag is built from that integer, as [CDN caching](cdn-caching.md)'s tag is built
from the row.

**Every input that changes the response.** Version 2 of the service changes `author` from a string to
an object `{"id", "name"}`. During a rolling deploy both versions run: an instance on version 1 and one
on version 2 shared one Redis and took alternate requests from the stream (4,000 requests, TTL 60 s):

```text
                          v1 clients given a v2 body   v2 clients given a v1 body   keys    used_memory
key without the version   507 of 2,000                 465 of 2,000                 2,011   15.3 MB
key with the version      0 of 2,000                   0 of 2,000                   2,224   16.8 MB
```

Without the version, whichever instance filled a key first decided what the other's clients got: a
quarter of each side's responses had the wrong shape. With it, the 213 articles both instances read were
stored twice, 9.8% more memory for the deploy's duration. After the version 1 instance stopped, its
1,106 keys stayed until their TTL ran out, about 60 s after each was filled; nothing else would have
removed them. A locale, a currency or the user, when the response depends on it, is the same case.

**Parameter objects.** `GET /search?author=5&limit=10` was cached under the JSON of its parameters, in
the order the URL gave them. 2,000 searches over 100 authors, each with its parameters in a random order,
made 200 keys and a hit ratio of 0.90; with the keys sorted before encoding, 100 keys and 0.95. Every
query was stored twice, and a write that removed one spelling would leave the other. Sort, encode
compactly, and hash what is long:

```python
def params_key(prefix: str, params: dict[str, int | str]) -> str:
    text = json.dumps(params, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
    if len(text.encode()) > 64:
        text = "sha256:" + hashlib.sha256(text.encode()).hexdigest()
    return f"{prefix}:{text}"
```

```typescript
function paramsKey(prefix: string, params: Record<string, number | string>): string {
  const sorted = Object.keys(params).sort().map((k) => [k, params[k]]);
  let text = JSON.stringify(Object.fromEntries(sorted));
  if (Buffer.byteLength(text) > 64) text = "sha256:" + createHash("sha256").update(text).digest("hex");
  return `${prefix}:${text}`;
}
```

Both gave `blog:search:{"author":5,"limit":3}` for either order, and the same `sha256:1f232a1f…` key for
a parameter object over 64 bytes. The parameters must already be validated and parsed: `"05"` and `5`
are different JSON.

**Key length against memory.** 100,000 keys, each with a 100-byte value and `EX 3600`, into an empty
Redis; the change in `used_memory` over 100,000. Three runs each; min and max were within 0.3 bytes:

```text
key form                                      key length   bytes per entry
blog:article:26568:v1                         20.9         190.6
the URL with its query string (blog:page:...) 170.9        366.5
blog:page: + SHA-256 of the URL, hex          74.0         254.6
blog:page: + SHA-256 of the URL, base64url    53.0         238.6
```

Each byte of key cost about 1.2 bytes of memory: 150 more bytes of key, 176 more per entry. Against this
workload's article bodies (6,855 bytes per entry in [Redis fundamentals](redis-fundamentals.md), Part B
session) that is 2.6%; against the 100-byte value here it nearly doubled the entry. A hash makes
the key unreadable and cannot be matched by a pattern, so it hashes only the variable part, after a
readable namespace.

**Deleting a namespace.** Redis held 100,000 `blog:article:*` keys and 100,000 `blog:author:*` keys
(1,000-byte values). `SCAN` with `MATCH` and `COUNT 1000`, unlinking each page:

```python
async def delete_namespace(cache: Redis, pattern: str) -> int:
    deleted, cursor = 0, 0
    while True:
        cursor, keys = await cache.scan(cursor, match=pattern, count=1000)
        if keys:
            deleted += await cache.unlink(*keys)
        if cursor == 0:
            return deleted
```

```typescript
async function deleteNamespace(cache: Client, pattern: string): Promise<number> {
  let deleted = 0;
  let cursor = "0";
  do {
    const reply = await cache.scan(cursor, { MATCH: pattern, COUNT: 1000 });
    cursor = reply.cursor;
    if (reply.keys.length > 0) deleted += await cache.unlink(reply.keys);
  } while (cursor !== "0");
  return deleted;
}
```

Three runs from a synchronous Python client: 200 `SCAN` calls walked all 200,000 keys to find the
100,000, in 0.47–0.53 s, using 0.14–0.17 s of Redis CPU, and freed 108 MB. A second client reading one
key every 2.5 ms (median interval) saw at most 1.54, 2.29 and 2.11 ms during the walk, against 0.55, 1.60
and 0.72 ms in the second before (its first request, which opens the connection, left out): the walk
raised the worst read to about 2 ms, with no multi-millisecond stall. Both snippets deleted 2,500 of
5,000 keys in a smaller check. The cost grows with every key in the database,
not only the namespace's, because `SCAN` visits them all.

The versioned key replaces that walk with one command:

```python
async def versioned_key(cache: Redis, article_id: int) -> str:
    generation = int(await cache.get("blog:article:gen") or 0)
    return f"blog:article:g{generation}:{article_id}:v{BODY_VERSION}"
```

```typescript
async function versionedKey(cache: Client, articleId: bigint): Promise<string> {
  const generation = Number((await cache.get("blog:article:gen")) ?? "0");
  return `blog:article:g${generation}:${articleId}:v${BODY_VERSION}`;
}
```

`INCR blog:article:gen` (0.46–0.50 ms) put all 100,000 keys out of `versioned_key`'s reach at once.
Nothing was freed: in three runs `used_memory` stayed at 112.8 MB for 27 s after the `INCR`, which ran
once the fill had finished and memory had settled, and the old generation was gone 28 to 30 s after it,
as each key's 30 s TTL, counted from its own write, ran out. Without a TTL it would stay
until eviction made room ([Redis fundamentals](redis-fundamentals.md)). Every read now costs two round
trips: one `GET` took a median 0.32 ms [0.32–0.32], the counter and then the key 0.64 ms [0.63–0.64]
(10,000 each, three runs). Keeping the counter in the process for a second saves the trip and lets
that process miss a bump for up to a second. Even without that, the counter and the value are two
reads: one that fetched the counter just before an `INCR` still reads the old generation's entry, once.
A Redis Function or script that reads both in one call would close that gap; none was run here.

**A GraphQL response.** One URL answers every query, so a response cache keys on what the request
carries: the query normalised (whitespace and field order cannot split it, which needs a parser, not
string handling), its variables encoded as above, and the caller's scope, the user or role whose
permissions shaped the response. Leave the scope out and one user's data is served to another. What a
GraphQL server can cache, and persisted queries, is [Phase 5 — GraphQL in
production](../05-api-design/graphql-in-production.md); none of it was run here.

### Find the bug

A Node route of the same service. `ID` is `/^[0-9]{1,19}$/`, `MAX_BIGINT` is 2^63 − 1, `getAside` is
Part B's read path (`GET`; on a miss, load and `SET` with the TTL), and `BODY_VERSION` is 1.

```typescript
function cacheKey(raw: string): string {
  return `blog:article:${Number(raw)}:v${BODY_VERSION}`;
}

app.get("/articles/:id", async (req, res) => {
  const raw = req.params.id;
  if (!ID.test(raw) || BigInt(raw) < 1n || BigInt(raw) > MAX_BIGINT) return notFound(res);
  return getAside(cacheKey(raw), BigInt(raw), res);
});
```

<details><summary>Answer</summary>

`Number` turns the ID into a double, which holds every integer only up to 2^53 − 1
(`Number.MAX_SAFE_INTEGER`, 9,007,199,254,740,991). Above it, neighbouring IDs round to one value:
`Number("9007199254740993")` is 9007199254740992, and both articles share the key
`blog:article:9007199254740992:v1`. Both are valid `bigint` IDs, which `^[0-9]{1,19}$` and the range
check accept. With two such rows added and the service's key built this way (its `KEY_FROM=number`
switch; the route above is that code path written out), 1,000 requests alternating between them returned
the other article's body to 500: every request for the second one after the first had filled the key. The
Python service, with the same key cut from `int`, gave 0 of 1,000. Fix: build the key from the `bigint`,
`articleKey(BigInt(raw))` above; 0 of 1,000. The same rounding reaches the body: the service renders `id`
through `Number`, so both rows came back with `"id":9007199254740992` even with the right key (Open
questions).

</details>

## Tradeoffs & when it's wrong

**Versioned keys or deleting the keys.** For a version counter: one command empties a namespace of any
size, at once, on every instance that reads the counter, with no walk over the keyspace and no window in
which half the keys are gone. Against: every read pays the counter (0.32 ms more here, or a second of
lag if the process keeps it), and nothing is freed: the old generation held all 112.8 MB until its TTL,
so a namespace bumped often needs a short TTL or memory for several generations. For deleting by
`SCAN`: memory comes back at once (108 MB here) and reads stay one round trip. Against: it walks every
key in the database (200 calls for 200,000 keys), entries are removed one page at a time while readers
refill them (`SCAN` may or may not return a key refilled during the walk), and on a cluster it has to
run on every node (Open questions). Bump a version when the format or the meaning of a whole namespace
changes; delete keys when a few known entries change.

**Readable keys or hashed keys.** Readable keys can be matched by a pattern, inspected with `KEYS` or
`SCAN` while debugging, and deleted by prefix. Hashed keys have a fixed length (64 or 43 characters
here) whatever the input, which pays when the input is long or unbounded (query strings, GraphQL
documents); against kilobyte bodies the length matters little (2.6% for 171 bytes). Hash only the
variable tail.

**A finer key or a coarser one.** Each dimension in the key (format, locale, user) makes every response
correct for its readers and divides the hit ratio by the number of values it takes: a per-user key
turns a shared app cache into one private cache per user. Leaving a dimension out raises the hit ratio and
serves some readers someone else's response.

### What would change the answer

- **Does any input other than the ID change the response (format version, locale, user, permissions)?**
  If so, it goes into the key, or one reader gets another's response; if not, adding it only splits the
  cache.
- **Do two versions of the service run at once during a deploy?** If so, put the format version in the
  key and budget memory for both generations until the old one's TTL; if deploys stop the old version
  first, a version in the key is still the cheapest way to start cold on purpose.
- **How many keys does a bulk change touch, against the whole keyspace?** A few known keys: delete them.
  A namespace among millions of other keys: a version counter, which costs one command instead of a walk.
- **Must memory come back as soon as the data is dropped?** If so, delete; a version bump frees nothing
  until TTL or eviction. If memory has headroom for two generations, the bump is simpler.
- **Can IDs exceed 2^53, or arrive in more than one spelling?** If so, build the key from a parsed
  integer of the right width (`int`, `bigint`), never from the URL's text or from `Number`; if IDs stay
  below 2^53 and have one spelling, any parse gives the same key and the choice does not matter.
- **Are values small?** Under about 200 bytes (a threshold not measured here: only 100-byte values were,
  where a 171-byte key nearly doubled the entry), key length is most of each entry: keep keys short or
  hash the long part; with kilobyte bodies, length barely matters.

## Failure modes & operational cost

- **A key from the URL:** every spelling of an ID and every ignored query parameter is another entry,
  and a write or purge reaches only the one spelled as it spelled it (two of three kept the old title).
- **A missing dimension:** wrong responses, not misses: 507 and 465 of 2,000 during one deploy.
- **Unordered parameter objects:** each query stored once per order (200 keys for 100 queries).
- **Rounded IDs:** two articles behind one key (the Find the bug).
- **Old generations:** a version bump or a format change leaves the old keys in memory until TTL or
  eviction, 1,106 keys here for a minute; with no TTL and no memory pressure, indefinitely.
- **Walking the keyspace:** `SCAN` deletion scales with the whole database; `KEYS` blocks the server
  while it runs ([Redis fundamentals](redis-fundamentals.md)).
- **Cost to run:** a written key schema for each namespace, the counter for each versioned one, and
  `SCAN` jobs or TTLs to reclaim old keys.

## Open questions / to verify

Checked in this session: every snippet (mypy 2.5.0 and TypeScript 7.1.2, strict) and number above; the
Redis keys, `SCAN` and `UNLINK` pages. Not checked:

- `SCAN` and `KEYS` on Redis Cluster: they cover one node, so deleting a namespace means running the walk
  on every primary; slot migration during the walk was not run. Hash tags (`{...}`) keep related keys in
  one slot, per the keys page, not tried.
- JSON numbers above 2^53: the Node service renders `id` through `Number`; sending IDs as strings, or a
  `bigint`-aware encoder, would fix the body and changes the API. Not done here.
- GraphQL normalisation: what a parser such as graphql-js or graphql-core treats as equal (aliases,
  fragments, argument order) was not tested.
- Client-side caching (`CLIENT TRACKING`) with versioned keys, and how managed Redis services limit
  `SCAN`: neither run.
- Memory per key at other value sizes and encodings: only 100-byte strings were measured.

## Sources

- [Redis documentation: Keys and values](https://redis.io/docs/latest/develop/using-commands/keyspace/), sections "Content of keys", "Logical databases", "Scan" and "Keys" (read 2026-12-22)
- [Redis documentation: `SCAN`](https://redis.io/docs/latest/commands/scan/), sections "Scan guarantees", "The COUNT option" and "The MATCH option" (read 2026-12-22)
- [Redis documentation: `UNLINK`](https://redis.io/docs/latest/commands/unlink/): removes keys at once, reclaims memory in another thread (read 2026-12-22)
- [MDN: `Number.MAX_SAFE_INTEGER`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER) (read 2026-12-22; the rounding was also observed on Node 24.24.0)
