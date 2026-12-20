---
title: "Path traversal, ZIP slip, unrestricted file upload"
phase: 03-security
section: application-vulnerabilities
status: learning
updated: 2026-12-19
---

## What it is

Three attacks that arrive through files: their names, the archives they come in, and their content.

**Path traversal** (CWE-22) is a file name from the request joined onto a base directory, where
`..` segments or an absolute path move the result out of the base. The join itself is the first
surprise, and the two runtimes differ:

| Name | Python `os.path.join(base, name)` | Node `path.join(base, name)` | Node `path.resolve(base, name)` |
|---|---|---|---|
| `/etc/passwd` | `/etc/passwd`: the base is dropped | `/srv/content/attachments/etc/passwd` | `/etc/passwd` |
| `../../etc/passwd` | `…/attachments/../../etc/passwd`, which the OS resolves to `/srv/etc/passwd` | `/srv/etc/passwd` | `/srv/etc/passwd` |
| `..\..\x` | a file literally named `..\..\x` on Linux | the same | the same |

`pathlib.Path(base) / name` behaves like `os.path.join`. No join is a check. The check is: resolve
the joined path, symlinks included, and confirm the result is still inside the resolved base.

**ZIP slip** is the archive version: a member named `../../app/config.py` or `/etc/cron.d/x`, or in
a tar file a symlink member followed by a file written through it, lands outside the extraction
directory when the code uses member names as paths.

**Unrestricted upload** (CWE-434, "Unrestricted Upload of File with Dangerous Type") is what the
content does once stored: a stored name taken from the user (collisions, overwrites, an extension
the server acts on); content unlike the `Content-Type` and extension the client chose; HTML or SVG
served inline from the API's origin, running scripts with the site's cookies (stored XSS,
[XSS from the backend's perspective](xss-backend-perspective.md)); and size, where a limit checked
after buffering has already paid, and **decompression bombs** (CWE-409) such as a 58 KB ZIP that
expands to 60 MB.

The defence for all three is one idea: user-supplied names never become paths. The server generates
the stored name, decides the type from the bytes, stores the file away from code, and serves it
with a fixed type, `Content-Disposition: attachment` and `X-Content-Type-Options: nosniff` (the
header set as a whole is [Security headers](../data-protection-and-operations/security-headers.md)).
The upload and download API itself (multipart against presigned URLs, resumable uploads) is
[Phase 5 — File handling](../../05-api-design/file-uploads-and-downloads.md).

## Why it exists (what came before)

Early web servers mapped URL paths straight onto a document directory, and CGI scripts did the same
with parameters, so `../` was the first attack on both. Upload handlers inherited the habit of
saving a file under the name the browser sent, into a directory the web server also executed or
served. Archive libraries were written to restore backups faithfully, links and absolute paths
included, long before they were pointed at strangers' uploads.

## Smallest example

Sent as raw HTTP, `/x/..%2f..%2fetc%2fpasswd` reached Express 5.3.0's single-segment `:name` as
`../../etc/passwd` and `/x/%2fetc%2fpasswd` as `/etc/passwd`; FastAPI 0.168.3's `{name}` matched
neither (404), but its `{path:path}` received both, and `Path(base) / name` uses the absolute one as
is. `%2e%2e` arrived as `..`, and `%5c` and `%00` as a backslash and a NUL, in all four route forms.

Resolving and checking, for code that must accept names (an extracted bundle, a tree of user
files). Python:

```python
from pathlib import Path

def inside(base: Path, name: str) -> Path:
    root = base.resolve(strict=True)
    target = (root / name).resolve(strict=True)
    if not target.is_relative_to(root):
        raise PermissionError(name)
    return target
```

TypeScript:

```typescript
import { realpath } from "node:fs/promises";
import path from "node:path";

export async function inside(base: string, name: string): Promise<string> {
  const root = await realpath(base);
  const target = await realpath(path.resolve(root, name));
  const rel = path.relative(root, target);
  if (rel === ".." || rel.startsWith(`..${path.sep}`) || path.isAbsolute(rel)) throw new Error(`outside: ${name}`);
  return target;
}
```

Both refused `../outside/file.png`, `/etc/passwd`, `..`, a sibling `../base-private/q3.pdf` and a
symlink inside the base pointing out; both failed on a missing file and on an embedded NUL. **The
check and the open are two steps (`RACE`).** A second process swapped `base/real` between a
directory and a symlink to an outside directory while each version looped `inside()` and then
opened the returned path, 20,000 times: Python read the outside file 2,105 times, Node 180 times
(Linux 7.0, Python 3.14.8, Node 24.24.0). Opening first and then checking where the descriptor
points (`/proc/self/fd/N`, Linux only) read it 0 times in both. `O_NOFOLLOW` does not help here: it
refuses a symlink only as the last path component, and Python's `inside()` followed by an
`O_NOFOLLOW` open still read the outside file 1,368 times. So `inside()` is enough only where
nothing an attacker controls can create or rename entries under the base.

The content service's own uploads avoid the question: `POST /articles/{id}/attachments` takes one
file as the raw body, and `GET /attachments/{name}` serves it. Names are generated, the directory is
flat, and the file is opened with `O_NOFOLLOW`, which refuses the file itself being a symlink;
with no subdirectories, no component under the store can be swapped. The check that the caller
may attach to or read the article is omitted. Python:

```python
import os
import re
import secrets
from pathlib import Path

from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import Response

STORE = Path("/srv/content/attachments")
MAX_UPLOAD = 10_000_000
NAME = re.compile(r"[0-9a-f]{32}\.(png|jpg|pdf)")
MAGIC = {b"\x89PNG\r\n\x1a\n": "png", b"\xff\xd8\xff": "jpg", b"%PDF-": "pdf"}
TYPES = {"png": "image/png", "jpg": "image/jpeg", "pdf": "application/pdf"}

app = FastAPI()

def kind(data: bytes) -> str | None:
    return next((ext for magic, ext in MAGIC.items() if data.startswith(magic)), None)

@app.post("/articles/{article_id}/attachments", status_code=201)
async def upload(article_id: int, request: Request) -> dict[str, str]:
    body = bytearray()
    async for chunk in request.stream():
        body += chunk
        if len(body) > MAX_UPLOAD:
            raise HTTPException(413, "too large")
    ext = kind(bytes(body))
    if ext is None:
        raise HTTPException(415, "only PNG, JPEG or PDF")
    name = f"{secrets.token_hex(16)}.{ext}"
    with open(STORE / name, "xb") as f:
        f.write(body)
    return {"name": name}

@app.get("/attachments/{name}")
def download(name: str) -> Response:
    if not NAME.fullmatch(name):
        raise HTTPException(404)
    try:
        fd = os.open(STORE / name, os.O_RDONLY | os.O_NOFOLLOW)
    except OSError:
        raise HTTPException(404)
    with os.fdopen(fd, "rb") as f:
        data = f.read()
    return Response(data, media_type=TYPES[name[-3:]],
                    headers={"Content-Disposition": "attachment", "X-Content-Type-Options": "nosniff"})
```

TypeScript. `express.raw` stops reading at the limit, and the Python loop counts `request.stream()`
for the same reason: Starlette 1.11.2's multipart parser spools file parts to disk with no size
limit (its `max_part_size` applies to form fields), and multer's `limits.fileSize` would be the Node
equivalent for multipart:

```typescript
import { randomBytes } from "node:crypto";
import { constants } from "node:fs";
import { open, writeFile } from "node:fs/promises";
import path from "node:path";
import express from "express";

const STORE = "/srv/content/attachments";
const MAX_UPLOAD = 10_000_000;
const NAME = /^[0-9a-f]{32}\.(png|jpg|pdf)$/;
const MAGIC: [Buffer, string][] = [[Buffer.from("89504e470d0a1a0a", "hex"), "png"],
  [Buffer.from("ffd8ff", "hex"), "jpg"], [Buffer.from("%PDF-"), "pdf"]];
const TYPES = new Map([["png", "image/png"], ["jpg", "image/jpeg"], ["pdf", "application/pdf"]]);

function kind(data: Buffer): string | undefined {
  return MAGIC.find(([magic]) => data.subarray(0, magic.length).equals(magic))?.[1];
}

export const app = express();

app.post("/articles/:articleId/attachments", express.raw({ type: () => true, limit: MAX_UPLOAD, inflate: false }), async (req, res) => {
  const body: Buffer = Buffer.isBuffer(req.body) ? req.body : Buffer.alloc(0);
  const ext = kind(body);
  if (ext === undefined) return void res.status(415).json({ detail: "only PNG, JPEG or PDF" });
  const name = `${randomBytes(16).toString("hex")}.${ext}`;
  await writeFile(path.join(STORE, name), body, { flag: "wx" });
  res.status(201).json({ name });
});

app.get("/attachments/:name", async (req, res) => {
  if (!NAME.test(req.params.name)) return void res.status(404).end();
  const file = await open(path.join(STORE, req.params.name), constants.O_RDONLY | constants.O_NOFOLLOW).catch(() => null);
  if (file === null) return void res.status(404).end();
  try {
    res.set({ "Content-Type": TYPES.get(req.params.name.slice(-3)), "Content-Disposition": "attachment",
      "X-Content-Type-Options": "nosniff" }).send(await file.readFile());
  } finally { await file.close(); }
});
```

Both servers gave the same status codes (the 413, 404 and encoded-body 415 bodies differ). 201 for a
PNG, a PDF, and a PNG followed by `<script>`, which is a PNG by its first bytes and came back as
`image/png`, as an attachment, with `nosniff`. 415 for HTML, SVG, an empty body and every ZIP, the
bomb and the slip archive below included, and a gzip- or deflate-encoded PNG (Express 5.3.0 inflates
by default, and then stored it: hence `inflate: false`; FastAPI's handler sees the raw bytes); 413
for 11 MB. Downloads returned the file with the three headers for a generated name, and 404 for a
valid-looking name that was a symlink out of the store (`O_NOFOLLOW`),
`..%2f..%2foutside%2fsecret.png`, the name in upper case or plus `%0a`, `%2e%2e`, and a missing
name.

Archives, where they must be accepted. Python 3.14.8's `zipfile.extractall` wrote the slip
members `../../evil.png`, `/abs.png` and `..\win.png` inside the destination, stripping `/` and `..`.
A hand-written `open(os.path.join(dest, info.filename), "wb")` loop wrote `../../evil.png` two
directories up and tried `/abs.png` at the file system root, stopped only by permissions. yauzl
3.4.0 with default options refused the archive (`invalid relative path`). The bomb's header declared
its real 60,000,024 bytes, but headers are the attacker's: a member declaring 100 bytes for 2 MB of
data raised `BadZipFile` ("Bad CRC-32") on read. Count while reading instead. `tarfile` on Python
3.14.8 with no `filter` argument, which since 3.14 means `filter="data"`:

| Member | Default (`data`) in 3.14.8 | `filter="fully_trusted"` |
|---|---|---|
| `../escape.txt` | `OutsideDestinationError` | written outside |
| absolute name | leading `/` stripped, written inside | written at the absolute path |
| symlink `link -> ..`, then `link/escape.txt` | `LinkOutsideDestinationError` | written outside through the link |
| symlink to `/etc`, hard link to an absolute path | `AbsoluteLinkError` | created |
| file with mode `4755` | extracted as `0755` | `4755` kept |

### Find the bug

An older version kept attachments under their original names, one folder per article, and served
them by path. The files under `ATTACHMENTS` are written only by this service, and all attachments
are public.

```python
from pathlib import Path

from fastapi import FastAPI, HTTPException
from fastapi.responses import FileResponse

ATTACHMENTS = Path("/srv/content/attachments").resolve()

app = FastAPI()


@app.get("/attachments/{path:path}")
def download(path: str) -> FileResponse:
    target = (ATTACHMENTS / path).resolve()
    if not str(target).startswith(str(ATTACHMENTS)) or not target.is_file():
        raise HTTPException(404)
    return FileResponse(target, media_type="application/octet-stream",
                        headers={"Content-Disposition": "attachment", "X-Content-Type-Options": "nosniff"})
```

<details><summary>Answer</summary>

`startswith` compares strings, not paths. `/srv/content/attachments-quarantine/9/invoice.pdf`
starts with the string `/srv/content/attachments`, so any sibling directory whose name begins with
`attachments` passes. Against a local uvicorn server, `GET
/attachments/../attachments-quarantine/9/invoice.pdf` (sent raw), and the same with `%2e%2e/` or
`..%2f…%2f`, returned the quarantined, unscanned upload with 200. `../../../../etc/hostname` and
`%2fetc%2fhostname` were refused, which is why the check looks like it works.

Fix: compare path components.

```python
    if not target.is_relative_to(ATTACHMENTS) or not target.is_file():
```

With it, all three sibling requests returned 404, and `7/agenda.pdf` and `7/../7/agenda.pdf` still
returned the file. In TypeScript the same mistake is `target.startsWith(root)`; the `inside()`
helper above compares `path.relative` instead.

</details>

## Tradeoffs & when it's wrong

**Object storage, or the local file system.** For object storage (S3 and similar): uploads live off
the application host, keys are not paths so `..` means nothing, there is no symlink, durability and
size are someone else's problem, and downloads can be served from a separate domain or as presigned
URLs, which takes stored XSS off the API's origin. Against it: a second system to secure (bucket
policies, public-access settings), latency and cost per request, and keys built from user names
bring collisions back. For the local file system: simpler, fast, fine for one host. Against it: it
shares a disk and a namespace with the application, so every rule above has to hold.
[Phase 2 — Object storage](../../02-data/beyond-relational/object-storage.md) covers the storage side.

**Type by bytes, or by extension and header.** Magic bytes cannot be set by renaming a file, and
they decide what the server stores. They are not proof: the PNG-plus-script file passed. The OWASP
File Upload Cheat Sheet says signature validation "should not be used on its own". What makes the
polyglot harmless is serving it with a fixed type, as an attachment, with `nosniff`. Re-encoding
images removes trailing content, at a CPU cost and with an image library's attack surface; that
belongs in an isolated worker ([Threat modeling](../foundations/threat-modeling.md), row 4).

**Accepting archives at all.** The cheat sheet advises against ZIP uploads. Accepting them buys
bulk upload; it costs counted decompression, entry limits and a type check per member.

**Recommendation.** Generate names; store outside the code and the served tree, in object storage
when there is more than one host; type by bytes against a short allowlist; serve with a fixed type,
`attachment` and `nosniff`, from a separate site (its own registrable domain, which no session cookie
reaches) if files must open as documents rather than only show in `<img>`; count bytes while
reading, for the body and for every archive member.

### What would change the answer

- **Must users' file names or folder structure be preserved?** If yes, keep them as metadata, and
  where a tree must exist on disk, resolve and check every path and open before checking. If no,
  generated names in a flat store remove traversal entirely.
- **Do files have to be shown inline in pages** (images in articles, PDFs in a viewer)? If yes,
  `<img>` still shows an `attachment` from the API's origin, but anything opened as a document (a PDF
  in the viewer, HTML, SVG) belongs on a separate site, never the API's or a sibling host
  ([XSS from the backend's perspective](xss-backend-perspective.md)). If they are only downloaded,
  `attachment` and `nosniff` on the API origin are enough.
- **Is there more than one application host, or are files large?** If yes, object storage and
  presigned URLs ([Phase 5 — File handling](../../05-api-design/file-uploads-and-downloads.md)). If
  one host and small files, the local store above.
- **Can anything untrusted create or rename entries under the storage directory** (a shared volume,
  another service, extraction of user archives)? If yes, a flat store opened with `O_NOFOLLOW`
  holds, but a tree does not: there, open and then verify the descriptor, because the
  check-then-open race was won thousands of times, `O_NOFOLLOW` or not. If only this service writes
  there, resolve-and-check is enough.
- **Are archives accepted?** If yes, never extract by member name; count expanded bytes and entries
  while reading, and on Python before 3.14 pass `filter="data"` to `tarfile`. If no, reject them by
  their bytes, as the allowlist above does.

## Failure modes & operational cost

- **Checks before decoding.** A filter on the raw URL misses `%2e%2e` and `%2f`, which the framework
  decodes afterwards (Express decodes `%2F` inside `:name`).
- **Limits after the fact.** A size check on an `UploadFile` runs after Starlette has spooled the
  whole part to disk; a check on a ZIP header's declared size trusts the attacker.
- **The same bytes served as something else**: an extension or `Content-Type` stored from the
  upload and replayed on download.
- **Cost:** a metadata table mapping generated names to articles and original names, a byte
  counter per stream, and per-request work for any archive accepted.

## Open questions / to verify

Checked in this session (Python 3.14.8, mypy 2.5.0 `--strict`, FastAPI 0.168.3, Starlette 1.11.2,
uvicorn 0.58.0; Node 24.24.0, TypeScript 7.1.2 `--strict`, Express 5.3.0, yauzl 3.4.0; Linux 7.0):
every join, route, `inside()`, `RACE`, upload, download, archive and `tarfile` result above, and the
Find the bug. Read 2026-12-19: Python 3.14 `tarfile` docs ("Changed in version 3.14: Set the default
extraction filter to `data`… Previously, the filter strategy was equivalent to `fully_trusted`"),
`zipfile` docs, OWASP File Upload Cheat Sheet. Not checked:

- Starlette's multipart limits were read in its source, not exercised; multer was not run.
- Python 3.12 and 3.13 `tarfile` defaults: docs-only, `fully_trusted` with no `filter`.
- How browsers treat `Content-Disposition: attachment` for `<img>`, and what `nosniff` blocks:
  [XSS from the backend's perspective](xss-backend-perspective.md) checks browser behaviour.
- `openat2(RESOLVE_BENEATH)` would close the race without `/proc`; neither standard library
  exposes it, and it was not tried.
- Windows paths: `..\` was only tested on Linux, where it is an ordinary file name.
- CWE-22, -434 and -409 entries were not re-read.

## Sources

- [OWASP — File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [OWASP — Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)
- [CWE-22 — Path Traversal](https://cwe.mitre.org/data/definitions/22.html)
- [CWE-434 — Unrestricted Upload of File with Dangerous Type](https://cwe.mitre.org/data/definitions/434.html)
- [CWE-409 — Improper Handling of Highly Compressed Data](https://cwe.mitre.org/data/definitions/409.html)
- [Python 3.14 — `tarfile`, extraction filters](https://docs.python.org/3.14/library/tarfile.html#tarfile-extraction-filter)
- [Python 3.14 — `zipfile`, `ZipFile.extract`](https://docs.python.org/3.14/library/zipfile.html#zipfile.ZipFile.extract)
- [Python — `pathlib.PurePath.is_relative_to`](https://docs.python.org/3.14/library/pathlib.html#pathlib.PurePath.is_relative_to)
- [Node.js — `path.join` and `path.resolve`](https://nodejs.org/api/path.html)
- [Linux man-pages — `open(2)`, `O_NOFOLLOW`](https://man7.org/linux/man-pages/man2/open.2.html)
- [yauzl — README (`validateFileName`, `decodeStrings`)](https://github.com/thejoshwolfe/yauzl)
