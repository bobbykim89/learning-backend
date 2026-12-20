---
title: "XSS from the backend's perspective: content types, sanitization boundaries, `nosniff`"
phase: 03-security
section: application-vulnerabilities
status: learning
updated: 2026-12-19
---

## What it is

Cross-site scripting (CWE-79, "Improper Neutralization of Input During Web Page Generation") is an
attacker's markup running as script inside a document of your origin. RFC 6454 §8.3 states the cost:
injected scripts "will run with the authority of the document's origin", reading what the page can
read and sending requests that carry the user's cookies. When the front end renders everything, the
DOM is mostly the front end's problem. The backend still decides the type of every response (any URL
can be opened as a page), what HTML it stores and hands out, how its files are served, and how its
templates encode, if it renders any.

**The content type is the first defence.** Responses opened as a top-level navigation in headless
Chromium 159.0.8154.6, with a body of `<img src=x onerror=…>` or one starting with `<script>`:

| `Content-Type` | Without `nosniff` | With `X-Content-Type-Options: nosniff` |
|---|---|---|
| `text/html` | script ran | script ran |
| `application/json` or `text/plain` | shown as text | shown as text |
| none, body starts with `<script>` | sniffed as `text/html`; script ran | shown as `text/plain` |
| none, body starts with `<img` | shown as `text/plain` | shown as `text/plain` |

`nosniff` stops the browser guessing; it cannot help a response that declares itself HTML. The Fetch
Standard (§3.6.1, read 2026-12-19) defines it only for script and style requests, blocking a response
whose type is not JavaScript or CSS: "Only request destinations that are script-like or "style" are
considered". Observed with `<script src>` pointing at the API, from the API's own origin and from
`evil.localhost`: `application/json`, `text/plain`, `text/html` or no type ran as script without
`nosniff` and were blocked with it; `text/javascript` ran either way. The navigation sniffing in the
table belongs to the MIME Sniffing Standard, which was not read: observed only.

**Not only the routes you wrote.** Express 5.3.0's default 404 is `text/html`, with the path left
percent-encoded; its JSON parse error is `text/html`, HTML-escaped, with a stack trace showing file
paths. FastAPI's 404 and 422 are JSON, but its `Response(content=str)` sent no `Content-Type` at all
(`PlainTextResponse` sent `text/plain`). Express's `res.redirect("javascript:alert(1)")` sent
`Location: javascript:alert(1)` with a `text/plain` body; Chromium 159 aborted that navigation
(`ERR_ABORTED`) without rendering the body. A redirect target taken from input is still an open
redirect.

**Encoding depends on the context.** One payload per context, rendered by Jinja2 3.1.6 and Nunjucks
3.2.4 and loaded in Chromium:

| Context | Autoescape on, both engines | Autoescape off |
|---|---|---|
| `<p>{{ v }}</p>` | safe | ran |
| `title="{{ v }}"` | safe | ran |
| `value={{ v }}` (unquoted) | **ran**: `x autofocus onfocus=…` needs no `<` or `"` | ran |
| `href="{{ v }}"` | **ran**: `javascript:…` needs no escaping | ran |
| `"{{ v }}"` inside `<script>` | no script, but the string holds `&lt;` literally | ran |
| JSON inside `<script>` | Jinja2 `tojson`: safe; Nunjucks `dump \| safe`: **ran** | Jinja2 safe; Nunjucks ran |

Escaping HTML covers the first two rows; URLs need a scheme check and attributes need quotes. Jinja2's
`tojson` escapes `<` as `\u003c`; Nunjucks' `dump` does not, and `| safe` turns off the escaping that
would have caught it. A bare Jinja2 `Environment()` has `autoescape` off; Nunjucks escapes by default.

**An API that sends JSON should not encode at all.** It cannot know whether a value becomes text, an
attribute or a URL, and pre-encoded values show up as `&amp;lt;` once the front end encodes again.
The OWASP XSS Prevention Cheat Sheet: "perform output encoding as close to where the data is rendered
as possible", which is the front end, and frameworks that insert text (`textContent`, JSX `{value}`)
already do it.

**The sanitization boundary.** When users write formatting (bold, lists, links), encoding would show
the tags. The HTML passes instead through a sanitizer, an allowlist of tags, attributes and URL
schemes, before it reaches anything that inserts it as HTML; whatever touches it afterwards is past
the boundary. The cheat sheet: "If you sanitize content and then modify it afterwards, you can easily
void your security efforts."

**Files are documents too.** An SVG served from the API's origin as `image/svg+xml` and opened
directly ran its script on `api.shop.localhost`. With `Content-Disposition: attachment`, or as
`application/octet-stream`, it downloaded; labelled `image/png`, no script. Embedded with `<img>`
from `evil.localhost`, an SVG and a PNG served with `attachment` and `nosniff` both displayed, and the
SVG ran no script. So `attachment` stops a file being opened as a document, not being shown as an
image, which answers a question left open in [Path traversal and uploads](path-traversal-and-uploads.md).

**`HttpOnly` limits what XSS steals, not what it does**: script on the page cannot read the cookie,
but its requests carry it. Where credentials live is [Cookie security](../authentication/cookie-security.md)
and [Sessions vs JWTs](../authentication/sessions-vs-jwts.md); Content Security Policy, the
browser-side backstop, is [Security headers](../data-protection-and-operations/security-headers.md).

## Why it exists (what came before)

Early web applications built HTML by joining strings, so every value was a possible injection; the
name "cross-site scripting" came from a CERT advisory around 2000 (from memory, not checked).
Templates that escape by default made the HTML body safe without effort, and single-page applications
moved rendering into the browser, handing most of the remaining risk to the front end. The backend
kept the parts above: response types, stored HTML and files.

## Smallest example

Reviews may use bold, italics, lists and `https:` links. The API sanitizes on input and stores the
result, with nh3 0.3.8 (Python bindings to the Rust `ammonia` crate) and sanitize-html 2.19.0, given
the same allowlist in full because their defaults differ.

```python
from collections.abc import Awaitable, Callable

import nh3
from fastapi import FastAPI, Request, Response
from pydantic import BaseModel, Field, field_validator

TAGS = {"p", "b", "i", "ul", "li", "a"}
DROP_WITH_CONTENT = {"script", "style", "textarea", "option", "noscript"}

app = FastAPI(max_body_size=100 * 1024)  # 413 past 100 KiB, as express.json's limit
reviews: list[str] = []


@app.middleware("http")
async def nosniff(request: Request, call_next: Callable[[Request], Awaitable[Response]]) -> Response:
    response = await call_next(request)
    response.headers["X-Content-Type-Options"] = "nosniff"
    return response


class Review(BaseModel):
    body: str = Field(max_length=5000)

    @field_validator("body", mode="before")
    @classmethod
    def well_formed(cls, body: object) -> object:  # a lone surrogate becomes U+FFFD, as toWellFormed() does
        return body.encode("utf-16", "surrogatepass").decode("utf-16", "replace") if isinstance(body, str) else body


def clean(html: str) -> str:
    return nh3.clean(html, tags=TAGS, clean_content_tags=DROP_WITH_CONTENT, attributes={"a": {"href"}, "*": set()},
                     url_schemes={"https"}, link_rel=None, strip_comments=True)


@app.post("/reviews", status_code=201)
def add_review(review: Review) -> dict[str, str]:
    body = clean(review.body)
    reviews.append(body)
    return {"body": body}


@app.get("/reviews")
def list_reviews() -> dict[str, list[str]]:
    return {"reviews": reviews}
```

```typescript
import express, { type NextFunction, type Request, type Response } from "express";
import sanitizeHtml from "sanitize-html";
import { z } from "zod";

const OPTIONS: sanitizeHtml.IOptions = {
  allowedTags: ["p", "b", "i", "ul", "li", "a"],
  nonTextTags: ["script", "style", "textarea", "option", "noscript"],
  allowedAttributes: { a: ["href"] },
  allowedSchemes: ["https"],
  allowedSchemesAppliedToAttributes: ["href"],
  allowProtocolRelative: true,
  disallowedTagsMode: "discard",
};

export const app = express();
const reviews: string[] = [];
app.use((_req, res, next) => {
  res.set("X-Content-Type-Options", "nosniff");
  next();
});
app.use(express.json({ type: "application/json", limit: "100kb" }), express.raw({ type: () => true, limit: "100kb" }));

const Review = z.object({ body: z.string().transform((s) => s.toWellFormed()).refine((s) => [...s].length <= 5000) });

app.post("/reviews", (req, res) => {
  const review = Review.safeParse(req.body);
  if (!review.success) return void res.status(422).json({ detail: review.error.issues });
  const body = sanitizeHtml(review.data.body, OPTIONS);
  reviews.push(body);
  res.status(201).json({ body });
});

app.get("/reviews", (_req, res) => void res.json({ reviews }));

app.use((err: Error & { status?: number }, _req: Request, res: Response, _next: NextFunction) => {
  const status = err instanceof SyntaxError ? 422 : (err.status ?? 500); // invalid JSON: 422, as FastAPI
  res.status(status).json({ detail: status === 500 ? "Internal Server Error" : "invalid request body" });
});
```

**The test.** 24 payloads went through both apps (FastAPI 0.168.3; Express 5.3.0 with Zod 4.6.7):
`<script>`, event handlers, `<iframe>`, `javascript:` in five spellings (mixed case, a leading space,
`&#x09;` inside, a numeric entity), a `data:` URL, `<svg><script>`, and nesting tricks with `<math>`,
`<style>`, `<noscript>`, `<textarea>` and comments that aim at parser differences. Each output was
inserted with `innerHTML` into a page on the API's origin in headless Chromium 159.0.8154.6, and any
surviving non-`http(s)` link was clicked. No script ran. 23 of 24 outputs were identical byte for
byte; for the `<noscript>` payload nh3 kept the text `"&gt;` and sanitize-html returned nothing, both
harmless. Allowed links kept their `href`, and so did `//evil.example/p` and `/relative`, which have no
scheme to refuse (sanitize-html because `allowProtocolRelative: true` was set to match nh3). `title`
and `target` were dropped; `x < y` came back as `x &lt; y`.

**Malformed input.** 17 requests got the same status from both apps: a lone surrogate (`"\ud800"`)
201, stored as U+FFFD; 5001 characters, a number, an array or a missing field, 422; 5000 emoji 201,
since both count code points; invalid JSON 422; a body over 100 KiB 413, sent with a length or
chunked, as JSON, `text/plain` or on a `GET`. Each matching line is deliberate: `express.raw` reads
other types so the limit covers them as FastAPI's does, and the error handler turns Express's 400 for
invalid JSON into FastAPI's 422. Without the `well_formed` validator, nh3 raised `UnicodeEncodeError`
on the lone surrogate and FastAPI answered 500, also when its own 422 tried to echo one.

### Find the bug

The reviews API gains a product lookup for the catalogue page, which calls it with `fetch`:

```typescript
import { app } from "./reviews.js";

const products = new Map([["cast-iron-pan", { name: "Cast-iron pan", price: 4900 }]]);

app.get("/products/:slug", (req, res) => {
  const product = products.get(req.params.slug);
  if (product === undefined) return void res.status(404).send(`No product called ${req.params.slug}`);
  res.json(product);
});
```

<details><summary>Answer</summary>

The 404 is HTML. Given a string and no type already set, `res.send` sets
`Content-Type: text/html; charset=utf-8`. Express also percent-decodes `req.params.slug`. So this link
reflects markup into an HTML page on the API's origin:

```
http://api.shop.localhost:8043/products/%3Cimg%20src%3Dx%20onerror%3D…%3E
```

The `nosniff` middleware does not help, because nothing is sniffed: the response says it is HTML.

Reproduced in headless Chromium 159.0.8154.6 on Express 5.3.0. A page on `evil.localhost` navigated
the victim to the link. With `<img onerror>`, `<script>` or `<svg onload>`, the script ran on
`api.shop.localhost`. `document.cookie` was empty, since the session cookie is `HttpOnly`, but the
script read an `example-only-token` from that origin's `localStorage`, and its `fetch("/whoami")`
carried the cookie and returned `{"user":"ana"}`.

Fix: answer in the type the client expects.

```typescript
  if (product === undefined) return void res.status(404).json({ detail: `No product called ${req.params.slug}` });
```

With it, the same three links were served as `application/json` and no script ran. FastAPI's
`HTTPException` answers JSON; the Python form of this bug is an `HTMLResponse` built from input.

</details>

## Tradeoffs & when it's wrong

**Sanitize on input, or on output.** For input, as above: paid once per write, every reader gets safe
HTML, and a cache can serve it as is. Against: the original is lost, and a sanitizer fix (bypasses are
found and patched) does not reach HTML stored under the old version, so a policy change means
re-sanitizing stored data. For output: the newest policy always applies and the original is kept.
Against: every reader must remember (mobile clients, emails, exports), and every read pays. A middle
path keeps the raw text and a sanitized copy, re-derived when the policy changes.

**Sanitize on the server, or in the browser.** OWASP's cheat sheet recommends DOMPurify, which runs in
the browser and parses with the parser that will render the result. A server sanitizer parses with
its own (html5ever in nh3, htmlparser2 in sanitize-html, from their docs), and mutation XSS lives in
the gap between two parsers; the payloads above probed it without finding one. But the server is the
only boundary every client passes through. Server when HTML goes to more than the web front end; add
DOMPurify in the front end when it is the only consumer.

**Formatting without HTML.** Markdown or a structured document (a list of typed nodes) lets the front
end build the DOM from data, with no sanitizer. Against: rich text editors produce HTML, and Markdown
renderers allow raw HTML unless configured not to.

**Where user files are served from.** Images embedded with `<img>` can come from the API's origin
with a fixed type, `attachment` and `nosniff`: they displayed, and the SVG opened directly downloaded
instead of running. Files that must open or be framed as documents (a PDF in the browser's viewer,
HTML, an SVG opened directly) cannot be attachments, so they belong on a separate site with no session
cookies, where a script has no session to use (not run here). A site, not just an origin: a sibling
host under the same registrable domain received `Strict` and `Lax` cookies (the host table in
[CSRF](csrf.md)), so script there sends cookie-bearing requests that only an exact `Origin` check
stops. The cost is a domain, TLS and a second set of headers.

Recommendation, this topic's own: JSON with `nosniff` from every API route, error handlers included;
a server-side allowlist sanitizer only where users author HTML, on input, keeping the raw text; and
uploads as attachments, which `<img>` still shows, and a separate site only for files opened as
documents.

### What would change the answer

- **Can any response carry input in a type other than JSON?** Error pages, redirects and text
  responses count. If yes, fix the type per route and send `nosniff` everywhere: a declared
  `text/html` ran despite `nosniff`. If every response is JSON with `nosniff`, a navigation only
  shows text.
- **Must users author formatted text?** If no, store plain text and let the front end insert it as
  text; no sanitizer is needed. If yes, sanitize with an allowlist, or store Markdown or structured
  nodes instead.
- **Is the stored HTML read by more than one web front end?** If yes, sanitize on the server so every
  reader gets the same safe value. If the web front end is the only reader, sanitizing there with
  DOMPurify, against the browser's own parser, is also an option.
- **Must uploaded files open as documents** (a PDF viewer, HTML, an SVG opened directly), not only
  show through `<img>`? If no, serve them from the API's origin as attachments with a fixed type and
  `nosniff`: images still displayed, and the SVG opened directly downloaded. If yes, serve those from
  a separate site with its own registrable domain, which no session cookie reaches (not run here).
- **Does the backend render templates?** If yes, autoescape must be on (a bare Jinja2 `Environment()`
  has it off), attributes quoted, URLs checked for scheme, and data passed to scripts as `tojson`.
  If it only sends JSON, encoding is the front end's job.

## Failure modes & operational cost

- **Defaulted content types.** `res.send(string)` sends HTML, `Response(str)` sends no type; both are
  invisible to a JSON-only test suite.
- **Framework error pages:** HTML, and with Express's default handler a stack trace with file paths.
- **Escape hatches:** `| safe`, `Markup`, `dump | safe`, `dangerouslySetInnerHTML`. Each declares a
  value safe; the surrounding code has to make it true.
- **Autoescape off** in a template environment built by hand.
- **Double encoding** when an API HTML-escapes JSON: `&amp;lt;` in the UI, then "fixed" by removing
  escaping in the wrong place.
- **Sanitizer drift.** Bypasses are patched in releases; HTML stored under an old version stays as it
  was, and the two libraries here already differ on one payload.
- **Links that survive sanitizing** still go to other sites (`//evil.example`): phishing, not XSS.
- **Cost:** a sanitizer call per write and a policy to maintain; a user-content domain adds DNS, TLS
  and headers kept in step with the main site.

## Open questions / to verify

Checked in this session: every observed result above, in headless Chromium 159.0.8154.6 (Playwright
1.66.1, fresh profile per run, local servers only); Python 3.14.8, FastAPI 0.168.3, Starlette 1.11.2,
nh3 0.3.8, Jinja2 3.1.6; Node 24.24.0, Express 5.3.0, sanitize-html 2.19.0, Zod 4.6.7, Nunjucks 3.2.4;
snippets checked with `mypy --strict` 2.5.0 and `tsc --strict` 7.1.2. Read 2026-12-19: Fetch Standard
§3.6 (Living Standard, 19 December 2026); RFC 6454 §8.3; OWASP XSS Prevention Cheat Sheet (source
commit 2026-12-09). Not checked:

- The MIME Sniffing Standard's rules, and Firefox's and Safari's sniffing; the navigation table is
  Chromium-only.
- Whether `nosniff` changes `<img>` loading for a non-image type (Fetch §3.6.1 says images are not
  considered).
- Whether Starlette's `Jinja2Templates` turns autoescape on (from memory). Express 5.3.0 hiding the
  stack under `NODE_ENV=production` was observed in [OWASP API Top 10](owasp-api-top-10.md)'s API8.
- Mutation XSS against nh3 and sanitize-html beyond the payloads above; their parsers.
- Trusted Types and CSP: [Security headers](../data-protection-and-operations/security-headers.md).
- The separate-site defence for uploads was not exercised.

## Sources

- [OWASP — Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) (read 2026-12-19)
- [WHATWG Fetch Standard — `X-Content-Type-Options`](https://fetch.spec.whatwg.org/#x-content-type-options-header), §3.6, §3.6.1 (read 2026-12-19)
- [RFC 6454 — The Web Origin Concept](https://www.rfc-editor.org/rfc/rfc6454), §8.3 Ambient Authority
- [CWE-79 — Improper Neutralization of Input During Web Page Generation](https://cwe.mitre.org/data/definitions/79.html)
- [CWE-116 — Improper Encoding or Escaping of Output](https://cwe.mitre.org/data/definitions/116.html)
- [nh3 — documentation](https://nh3.readthedocs.io/)
- [sanitize-html — README](https://github.com/apostrophecms/sanitize-html)
- [Jinja2 — Autoescaping](https://jinja.palletsprojects.com/en/stable/api/#autoescaping)
- [Nunjucks — Autoescaping](https://mozilla.github.io/nunjucks/api.html#autoescaping)
- [DOMPurify](https://github.com/cure53/DOMPurify)
