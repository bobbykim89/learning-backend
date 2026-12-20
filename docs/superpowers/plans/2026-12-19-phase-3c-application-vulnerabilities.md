# Phase 3, Part C — Application vulnerabilities: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write the Application vulnerabilities section of Phase 3 as handbook content: ten topics, their decision-index entries and the section build.

**Architecture:**
- Part A already added every Phase 3 scope note, so this part writes topics only.
- Tasks 1–3 write the ten topics in three batches, grouped by how they are verified rather than in curriculum order:
  - Task 1: input that reaches an interpreter or the file system;
  - Task 2: what the browser enforces;
  - Task 3: the rest, then the OWASP survey, which links all the others.
- Task 4 adds the decision entries and the section build, then verifies the tree.

**Tech Stack:**
- The repository is Markdown only. Checks use `grep`, `awk`, `find`, `diff` and `git`.
- Application snippets are type-checked and run in the scratchpad against libraries installed there (a Python venv, an npm folder).
- Database behaviour is checked against throwaway local containers (`CONTAINER`): PostgreSQL, MongoDB, and an LDAP server if one starts.
- Browser behaviour is checked in headless Chromium with a throwaway profile (`BROWSER`).
- Every attack runs against a local target the task started (`ATTACK`). Nothing touches a third-party host, a real cloud metadata endpoint or public DNS.
- No scripts or toolchain files are added to the repository.

**Spec:** [docs/superpowers/specs/2026-12-18-phase-3-security-design.md](../specs/2026-12-18-phase-3-security-design.md). It builds on CLAUDE.md, [the decision handbook design](../specs/2026-12-16-decision-handbook-design.md), the [Part A plan](2026-12-18-phase-3a-foundations-and-authentication.md) and the [Part B plan](2026-12-19-phase-3b-authorization.md), whose checks and constraints this plan carries over, adjusted for this section and for what Part B's reviews found.

## Testing Adaptation

Each task runs its checks first and sees them fail. It then makes the change, re-runs the checks and sees them pass, and commits. Run every command from `/mnt/projects/learn-backend`.

**`BULLETCHECK`:** unchanged. Expected output: `269`, `MATCH`.

```bash
S=<scratchpad>/bulletcheck; mkdir -p $S
awk '/^## Phase 0/,/^## Capstone Projects/' README.md | grep '^- ' | sed 's/^- //' | sort > $S/b
find docs -name README.md -not -path 'docs/superpowers/*' -not -path docs/README.md \
  -exec grep -ohP '^- \[\K.*(?=\]\([a-z0-9-]+\.md\))' {} + | sort > $S/l
wc -l < $S/b; diff $S/b $S/l && echo MATCH
```

**`LINKCHECK`:** unchanged from Part B. Expected output: `CLEAN`.

```bash
{ find docs -name README.md -not -path 'docs/superpowers/*'; ls docs/decisions.md docs/01-architecture/[a-z]*.md docs/02-data/*/[a-z]*.md docs/03-security/*/[a-z]*.md 2>/dev/null; } \
| while read r; do d=$(dirname "$r"); grep -oP '\]\(\K[^)#]+(?=\))' "$r" | grep -v '^https\?:' \
| while read l; do t=$(realpath -m --relative-to=. "$d/$l"); [ -e "$t" ] \
|| grep -qF "]($(basename "$t"))" "$(dirname "$t")/README.md" 2>/dev/null \
|| echo "BROKEN $r -> $l"; done; done | grep . || echo CLEAN
```

**`topiccheck FILES…`:** Part B's check, with one change: a `yaml` or `html` block counts with `sql`, `json`, `rego` and `cedar`. Every topic still needs Python and TypeScript, or one of those blocks, and the check still flags a topic that has only one of the two runtimes. Expected output: `CHECKED` and nothing else.

```bash
topiccheck(){ for f in "$@"; do
  [ -f "$f" ] || { echo "MISSING $f"; continue; }
  fm=$(awk 'NR==1&&/^---$/{i=1;next} i&&/^---$/{exit} i' "$f")
  echo "$fm" | grep -q '^title: .\+' || echo "NO-TITLE $f"
  echo "$fm" | grep -qx 'phase: 03-security' || echo "BAD-PHASE $f"
  echo "$fm" | grep -qx "section: $(basename "$(dirname "$f")")" || echo "BAD-SECTION $f"
  echo "$fm" | grep -qx 'status: learning' || echo "BAD-STATUS $f"
  echo "$fm" | grep -qx 'updated: [0-9]\{4\}-[0-9]\{2\}-[0-9]\{2\}' || echo "BAD-UPDATED $f"
  secs=$(grep -xF -e '## What it is' -e '## Why it exists (what came before)' -e '## Smallest example' \
    -e "## Tradeoffs & when it's wrong" -e '## Failure modes & operational cost' \
    -e '## Open questions / to verify' -e '## Sources' "$f" | tr '\n' '|')
  [ "$secs" = "## What it is|## Why it exists (what came before)|## Smallest example|## Tradeoffs & when it's wrong|## Failure modes & operational cost|## Open questions / to verify|## Sources|" ] || echo "SECTIONS $f"
  h=$(grep -c '^### What would change the answer$' "$f")
  inside=$(awk '/^## Tradeoffs/{t=1} /^## Failure/{t=0} t && /^### What would change the answer$/' "$f" | wc -l)
  last=$(awk '/^## Tradeoffs/{t=1;next} /^## Failure/{t=0} t && /^###? /{l=$0} END{print l}' "$f")
  stray=$(awk '/^### What would change the answer$/{s=1} /^## Failure/{s=0} !s && /What would change/' "$f" | wc -l)
  n=$(awk '/^### What would change the answer$/{s=1;next} /^##/{s=0} s && /^- /' "$f" | wc -l)
  { [ $h -le 1 ] && [ $h -eq $inside ] && [ $stray -eq 0 ] && { [ $h -eq 0 ] || { [ $n -ge 3 ] && [ $n -le 6 ] && [ "$last" = "### What would change the answer" ]; }; }; } || echo "DECISION $f h=$h stray=$stray bullets=$n"
  b=$(grep -c '^### Find the bug$' "$f")
  if [ $b -gt 0 ]; then
    bin=$(awk '/^## Smallest example/{t=1} /^## Tradeoffs/{t=0} t && /^### Find the bug$/' "$f" | wc -l)
    det=$(awk '/^### Find the bug$/{s=1} /^## /{s=0} s && /<details><summary>Answer<\/summary>/' "$f" | wc -l)
    [ $b -eq 1 ] && [ $bin -eq 1 ] && [ $det -eq 1 ] || echo "FINDBUG $f count=$b inside=$bin details=$det"
  fi
  py=$(grep -c '^```python' "$f"); ts=$(grep -cE '^```(typescript|ts|javascript|js)' "$f"); db=$(grep -cE '^```(sql|json|rego|cedar|yaml|html)' "$f")
  { [ $db -gt 0 ] || { [ $py -gt 0 ] && [ $ts -gt 0 ]; }; } || echo "NO-SNIPPET $f"
  { [ $py -gt 0 ] && [ $ts -eq 0 ]; } && echo "PY-ONLY $f"
  { [ $ts -gt 0 ] && [ $py -eq 0 ]; } && echo "TS-ONLY $f"
  [ $(wc -l < "$f") -le 370 ] || echo "TOO-LONG $f"
  awk '/^## Sources/{s=1} s' "$f" | grep -q 'https\?://' || echo "NO-SOURCES $f"
done; echo CHECKED; }
```

**`ATTACK`:** how a security claim about code is verified.
- An attack, or a fault that an attack exploits, is reproduced against a local target the task started: a server bound to `127.0.0.1`, or the code called directly.
- The report records the request or input that succeeded against the faulty code, and the same request failing against the fixed code.
- A defence is tried with the variants an attacker would try, not only the textbook payload (Review Focus 1). The report lists the variants tried and the result of each.
- A payload that executes code does something harmless and local: it writes a marker file in the scratchpad or returns a value. It never opens a shell, a network connection or a file outside the scratchpad.
- Nothing is sent to a third-party host. No port scan, brute force or payload goes anywhere but the task's own local target. Public DNS rebinding services and wildcard DNS names (such as `nip.io` or `sslip.io`) are never used.
- A claim that cannot be reproduced this way is docs-only and goes in **Open questions / to verify** with the document it rests on.

**`RACE`:** how a check-then-use is verified. Part A and Part B shipped faults that only concurrency or a second input exposed.
- Any snippet that checks something and then uses it, with a second lookup, an `await`, a thread or a second request in between, is run with the state changing between the two, as well as without.
- Typical places in this section: a URL whose name resolves to one address when checked and another when fetched (DNS rebinding); a path checked and then opened while a symlink changes; an uploaded file whose type is checked and then stored; a CSRF token rotated while a request is in flight.
- The report states the interleaving and both results. A race the snippet accepts on purpose is named in the prose, with what it costs.

**`CONTAINER`:** how database behaviour is verified.

Where to run:
- Run a throwaway local Docker container named `lb3c-<task>-<service>`, started with `--rm`.
- Publish ports on `127.0.0.1` only (`-p 127.0.0.1::<port>`).
- Give it no volume outside the scratchpad.

What to use:
- PostgreSQL: `postgres:18.7`, already in the local image store.
- MongoDB: `mongo:9.0.8`, already in the local image store. The owner runs a MongoDB container of their own (`manguito-page-v2-local-db-1`): never connect to it, stop it or reuse it.
- LDAP, only for `injection`: one pinned OpenLDAP image of the implementer's choice, pulled if needed. If none starts in a few minutes, show the filter construction in code and mark the server behaviour docs-only.
- For every image, record the tag, the digest (`docker image inspect --format '{{index .RepoDigests 0}}'`) and the version it reports.
- Every credential is a throwaway value made up for the container and never reused.

Cleanup:
- Stop and remove the task's containers when the task ends.
- Never stop, remove or prune any container, image or volume the task did not create. The Docker host also holds the owner's other containers and images, including the PostgreSQL and MongoDB images this part reuses and leaves in place.
- If a pull fails or a service won't start, mark the affected claims docs-only in **Open questions / to verify**, and say so in the report.

**`BROWSER`:** how browser behaviour is verified (`SameSite`, CSRF, CORS, content sniffing, script execution).
- Use headless Chromium driven by Playwright from the scratchpad. A Playwright Chromium build is already in `~/.cache/ms-playwright`; installing the Playwright package in the scratchpad is fine.
- Always launch with a fresh temporary profile directory inside the scratchpad. Never use, read or copy the owner's browser profiles, cookies or saved passwords.
- Point the browser only at local servers the task started. For cross-origin and cross-site behaviour, use local host names that resolve to `127.0.0.1` (`localhost`, `127.0.0.1`, `*.localhost` names), and say which pairs the topic used and whether each pair is cross-origin, cross-site, or both.
- A result is written as "in headless Chromium <version>". Behaviour in other browsers is docs-only.

**`FAKEMETA`:** how SSRF against cloud metadata is verified.
- A fake metadata server, written in the scratchpad, listens on `127.0.0.1` and answers the metadata paths the topic uses with visibly fake values (`example-only-…`).
- The real link-local metadata address is never contacted. Where a defence depends on that address (blocking `169.254.169.254` and its encodings), test the address check itself with inputs, and test the fetch against the fake server.
- Name resolution in the DNS rebinding test is controlled by the test: a patched resolver (`socket.getaddrinfo`) in Python, a custom `lookup` function in Node. No public DNS is queried.

## Global Constraints

- **Docs only.** No `package.json`, `pyproject.toml`, lockfile, `Makefile`, `docker-compose.yml` or script file goes in the repository.
- **Frontmatter.** Every topic follows the CLAUDE.md template:
  - `phase: 03-security`
  - `section: application-vulnerabilities`
  - `status: learning`, never `practiced`
  - `updated:` the date the topic is written
- **What would change the answer.** This is the last item in `## Tradeoffs & when it's wrong`.
  - It has 3–6 bullets.
  - Each bullet states a fact about the reader's system and the direction it points, for both answers to the question it asks. A bullet whose "no" branch has no direction is not allowed.
  - These six topics carry it: `ssrf`, `csrf`, `cors`, `xss-backend-perspective`, `mass-assignment`, `path-traversal-and-uploads`. The other four (`owasp-api-top-10`, `injection`, `insecure-deserialization`, `timing-attacks`) leave it out unless the implementer finds a decision the topic really bears on. A topic that adds it must say which decision-index entry should link it, and Task 4 links it.
- **Find the bug.** `### Find the bug` is last inside `## Smallest example`, and appears only where a realistic implementation carries a subtle fault.
  - The snippet has no comment, name or heading that points at the fault.
  - The prose before it, anywhere in the topic, does not explain the fault's mechanism.
  - It has exactly one intended fault, also when checked against the topic's own stated rules and against inputs the snippet's own validation accepts.
  - It is followed by one `<details><summary>Answer</summary>` block that names the fault, explains why it is wrong, and shows the fix.
  - The fixed code works when substituted into the snippet.
  - The fault and the fix are reproduced with `ATTACK`.
- **Find-the-bug balance.** Within each batch, at least as many exercises are in TypeScript as in Python. Across Part C, at least two exercises are in Python. An exercise written only in SQL, YAML or HTML counts as neither.
- **Snippets.** Application code comes in both Python and TypeScript. The two versions do the same thing, including:
  - on malformed or unexpected input (a missing field, a wrong type, an over-long value, a duplicate key or parameter);
  - where a library default differs between the runtimes (redirects, parsers, timeouts, autoescaping): set it explicitly in both;
  - on the full range of values the validation accepts (Part B shipped a TypeScript ID that lost precision past 2^53);
  - any test, with its assertion.

  HTTP code uses FastAPI and Express, as Phases 1 and 2 did. Default libraries, unless a topic needs another (name it in the report):
  - database: `psycopg` (3) and `pymongo`; `pg` and `mongodb`
  - HTTP clients: `httpx`; `fetch`
  - validation: Pydantic; Zod, as in Phase 1's `boundary-validation`
  - YAML: PyYAML; `js-yaml`
  - templates: Jinja2; one maintained Node engine of the implementer's choice
  - HTML sanitizing: `nh3`; `sanitize-html` or DOMPurify with `jsdom`
  - uploads and archives: FastAPI's `UploadFile`, `zipfile` and `tarfile`; `multer` or `busboy`, and one maintained ZIP library
  - LDAP: `ldap3`; Node has no default. `ldapjs` was decommissioned; check its status before using it, and show the Node side as filter escaping in code if no maintained client fits.
- **No real secrets.** No private key, certificate, API key, token or metadata credential that looks real goes in a doc. Example values are visibly fake (`example-only-…`).
- **Verified libraries.** Snippets are type-checked (`mypy --strict`, `tsc --strict`) and run against the versions installed in the scratchpad. The report names each library and its installed version. An API or behaviour not checked this way, including one named only in prose, goes in **Open questions / to verify**.
- **Verified browser and database behaviour.** Every claim about what Chromium, PostgreSQL, MongoDB or an LDAP server does is checked with `BROWSER` or `CONTAINER`, or is docs-only and flagged. An observed behaviour is written as `on <product> <version>` or "in headless Chromium <version>", and is not presented as universal.
- **Standards and guidance, cited precisely.** A claim about a standard or guideline cites the document and section, and the revision read: the OWASP API Security Top 10 (2023 edition) by category ID, an OWASP cheat sheet with the date read, the Fetch Standard by section and the date read, RFC 6265bis by draft number, RFC 9110 by section, a CWE by number. A quotation is verbatim and attributed to the document that says it; a recommendation that is the topic's own is written as the topic's own.
- **Observed numbers.** Every timing or count matches an observed run, and the code shown is the code that produced it. A timing states the machine (CPU model, core count), the runtime version, the sample count and the statistic (median, percentiles). Nothing is presented as universal, and a difference too small to measure is reported as such, not rounded into a claim.
- **One meaning per term.** Part A's topics own "authentication", "authorization", "principal", "origin" against "site" as `cookie-security` uses them, and "`SameSite`". `authorization-models` owns "role", "permission" and "policy". Before writing, read the neighbouring topics already written and use their definitions; where a library or standard uses a word differently (the Fetch Standard's "CORS-safelisted", OWASP's "object property"), say so once.
- **Argue both sides before recommending.** `## Tradeoffs` makes the strongest case for each option before any recommendation: for a blocklist as well as an allowlist, for tokens as well as `SameSite` and origin checks, for sanitizing input as well as encoding output, for rejecting unknown fields as well as ignoring them, for storing uploads in object storage as well as on the local file system. No library or pattern is endorsed without its operating cost and failure modes.
- **Version-specific claims.** Library defaults and behaviour that changed between versions (PyYAML's `load` signature, `tarfile`'s extraction filter by Python version, `js-yaml` 3 against 4, Express's query parser between 4 and 5, Chromium's `SameSite` default and its exceptions) go in **Open questions / to verify** unless they were checked this session, and then are written with the version.
- **Cross-link, don't duplicate.** A concept owned by another topic gets a link and at most one sentence. Ownership follows the bullets, the scope notes in `docs/03-security/application-vulnerabilities/README.md`, and the batch notes below. In particular:
  - Building SQL in code (parameters, typed builders, identifier allowlists) is Phase 2's `raw-sql-safely`.
  - Parsing input into typed values is Phase 1's `boundary-validation`; DTOs against domain models is Phase 1's `dtos-vs-domain-models`.
  - Cookie attributes, prefixes and `SameSite` semantics are `cookie-security`; its observed `SameSite` results are linked, not re-run.
  - Object-level authorization is `broken-object-level-authorization`; where checks live is `enforcement-points`.
  - Enumeration through timing on login and reset is `account-lifecycle-security`.
  - Formats and their compatibility are Phase 0's `serialization-formats`.
  - The security header set (CSP, HSTS) is `security-headers`, and throttling is `rate-limiting-as-security`, both Part D.
  - Webhooks, file upload API design and GraphQL limits are Phase 5's `sending-webhooks`, `receiving-webhooks`, `file-uploads-and-downloads` and `graphql-in-production`; egress control in the network is Phase 8's `cloud-networking`.
- **Sources.** Prefer primary sources:
  - the OWASP API Security Top 10 (2023 edition) and the OWASP cheat sheets for each topic (Injection Prevention, SQL Injection Prevention, LDAP Injection Prevention, OS Command Injection Defense, SSRF Prevention, CSRF Prevention, XSS Prevention, Deserialization, Mass Assignment, File Upload, Prototype Pollution Prevention, REST Security);
  - the WHATWG Fetch Standard (CORS protocol, CORS-safelisted requests, `X-Content-Type-Options`), RFC 6454 (origin), RFC 6265bis (draft, cookies), RFC 9110 (HTTP semantics), RFC 4515 (LDAP filters);
  - the CWE entries for each class;
  - the Python, PyYAML, Jinja2 and Node documentation for the behaviours the topics use.

  Use blog posts only when no primary source covers the point.
- **Length.** Roughly 180–300 lines per topic, with a hard ceiling of 370 lines. Aim for at most 330, so that review fixes have room. Prose is plain and specific. Open questions holds no padding, and "checked" notes take one line per item.
- **README order.** No folder README changes in Tasks 1–3. Task 4 adds the section build last in the section README, after the scope notes.
- **No new list items.** No new `- ` items in the root README, and no new `- [` items in any folder README.

## Review Focus

1. **A defence tested only against the textbook payload.** An SSRF address check that stops `127.0.0.1` but not `127.1`, `0x7f000001`, `[::ffff:127.0.0.1]`, `localhost.`, a redirect, or a name that resolves differently at fetch time. A path check that stops `../` but not an absolute path, `..%2f` after a decode, a symlink, or `..\` where it matters. A CORS origin check written with `endsWith` or an unanchored regex. A blocklisted template or YAML tag reached another way. Reviewers try the variants against every defence the topics show.
2. **Browser behaviour stated from memory.** Which requests trigger a preflight, what `Access-Control-Allow-Origin: *` does with credentials, the `null` origin, what `nosniff` blocks, which cookies a cross-site `POST` carries under each `SameSite` value, and Chromium's defaults and their exceptions. Each is checked with `BROWSER` and the Chromium version, or cited as docs-only.
3. **Library defaults that differ between runtimes or versions.** `httpx` does not follow redirects by default and `fetch` does; PyYAML's `load` and `js-yaml`'s `load` differ in what they construct; `tarfile`'s extraction filter default depends on the Python version; Express 4 and 5 parse query strings differently, which decides whether `?a[__proto__][x]=1` reaches an object; Jinja2 does not autoescape unless configured; `crypto.timingSafeEqual` throws on unequal lengths. Each snippet sets the behaviour it relies on explicitly in both runtimes.
4. **A fix that moves the hole instead of closing it.** Values parameterized while a sort column is concatenated; HTML-escaping a value that lands in a script, attribute or URL context; a CSRF check applied only to form posts, or skipped for one content type; a URL validated after one parser and fetched after another; a constant-time comparison preceded by an early return on length that leaks the length; an upload's extension checked while its content is served as something else. Reviewers check each fix against the inputs its own validation still accepts.
5. **Duplication, contradiction and directionless decisions.** The likely places are `owasp-api-top-10` against every other topic (each category gets one line and a link where another topic owns it), `csrf` against `cookie-security` and `cors`, `xss-backend-perspective` against Part D's `security-headers`, `injection` against Phase 2's `raw-sql-safely`, `mass-assignment` against Phase 1's `boundary-validation` and `dtos-vs-domain-models`, `path-traversal-and-uploads` against Phase 5's `file-uploads-and-downloads`, and `timing-attacks` against `account-lifecycle-security`. Each concept has one owner, and a term means the same thing everywhere. Decision bullets name facts about the reader's system (whether the credential is a cookie, whether a browser on another origin calls the API, whether the server fetches URLs users supply, whether files come from users and how they are served back) and the direction each answer points.

---

### Task 1: Input that reaches an interpreter or the file system

**Files:** create, in `docs/03-security/application-vulnerabilities/`: `injection.md`, `ssrf.md`, `insecure-deserialization.md` and `path-traversal-and-uploads.md`.

**Interfaces:**
- Consumes: Phase 2's `raw-sql-safely` (SQL building), Phase 0's `serialization-formats`, Phase 1's `boundary-validation`, Part A's `threat-modeling` and `security-principles`.
- Produces: the **content service's untrusted inputs**, which Task 3's `owasp-api-top-10` and the section build refer to. They are fixed here so that the tasks agree:
  - `GET /articles?sort=<column>&q=<text>`: a list with a user-chosen sort column and a search string;
  - `POST /articles/import` with `{"url": …}`: fetch an image from a URL the user supplies;
  - `POST /articles/{id}/attachments`: upload a file, or a ZIP of files, to an article;
  - `GET /attachments/{name}`: download an attachment.

  Each topic uses the endpoints that fit it and need not use all four.

- [ ] **Step 1:** Run `topiccheck <the four files>`. Expected output: four `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read:
  - Phase 2's `raw-sql-safely`, Phase 0's `serialization-formats` and `http-semantics`, Phase 1's `boundary-validation`;
  - Part A's `threat-modeling` and `security-principles`;
  - Phase 5's `sending-webhooks` and `file-uploads-and-downloads`, and Phase 8's `cloud-networking`, where they exist;
  - the scope notes in `docs/03-security/application-vulnerabilities/README.md`.
- [ ] **Step 3:** Verify everything the topics claim, and record exactly what you ran, with versions, in the report:
  - Every application snippet, and every answer's fixed code substituted into its snippet, type-checked and run.
  - Every Find-the-bug fault and fix, and every defence shown, with `ATTACK`, including the variants in Review Focus 1.
  - Every check-then-use with `RACE`: DNS rebinding in `ssrf`, a symlink swapped between check and open in `path-traversal-and-uploads`.
  - Every SQL, MongoDB and LDAP claim with `CONTAINER`; every SSRF claim with `FAKEMETA`.
  - Every claim about a standard or guideline, against the cited section.
- [ ] **Step 4:** Run `topiccheck <the four files>`. Expected output: only `CHECKED`. Then run LINKCHECK. Expected output: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list:
  - every claim about a standard or guideline, with the document, section and revision;
  - every database and library behaviour, and whether it was observed (and on which version) or is docs-only;
  - for each defence, the variants tried and the result of each;
  - the batch's Find-the-bug exercises by runtime, with the `ATTACK` evidence for each, and every `RACE` run;
  - every container started and removed.
- [ ] **Step 6: Commit** with the message `docs(03-security): add injection, SSRF, insecure deserialization, path traversal and uploads`.

**Batch notes.**
- **`injection`** owns the attack class across interpreters: data crossing into a language (SQL, a MongoDB query document, a shell, a template, an LDAP filter) and being read as code.
  - The fix, in order of preference: an API that keeps data out of the code (parameters, an argument list instead of a shell string, a template that receives values rather than being built from them); an allowlist where no such API exists; escaping for the exact context as a last resort.
  - One concrete case per interpreter, each run: SQL on `CONTAINER` PostgreSQL; MongoDB operator injection (`{"$ne": null}` reaching a query from a JSON body) on `CONTAINER` MongoDB; command injection through a shell string against an argument list; server-side template injection by rendering user input as a template; LDAP filter injection per RFC 4515's escaping.
  - Second-order injection: a value stored safely and used unsafely later.
  - Building SQL in code (parameters, identifier allowlists, typed builders) is Phase 2's `raw-sql-safely`; link it and do not re-teach it. Input validation as parsing is Phase 1's `boundary-validation`.
- **`ssrf`** owns making any server-side fetch of a user-supplied URL safe. It covers:
  - what the server can reach that the user cannot: the metadata service, admin ports on localhost, internal services; why the metadata service is the common prize, with the provider's defence (IMDSv2's session token on AWS) docs-only;
  - allowlists of hosts against blocklists of addresses, and why the decision has to be made on the address actually connected to: encodings of an address, IPv6-mapped addresses, redirects, and DNS rebinding;
  - the fix that checks the address the connection uses (resolve once, check, connect to that address), in both runtimes, with redirects disabled or each hop re-checked;
  - blind SSRF, where the response is not returned but the request still has effects.

  Reproduce with `FAKEMETA` and `ATTACK`, and the rebinding case with `RACE`. Webhook delivery (signing, retries) is Phase 5's `sending-webhooks`, and network egress control is Phase 8's `cloud-networking`; link them.
- **`insecure-deserialization`** owns formats whose loading runs code or changes objects it was not asked to change. It covers:
  - Python's `pickle` and PyYAML's unsafe loaders (a harmless, local payload per `ATTACK`), against `json` and `yaml.safe_load`;
  - prototype pollution in JavaScript: a recursive merge or a query parser that writes `__proto__`, `constructor` or `prototype`, and what it changes for every other object; the defences (null-prototype objects, `Map`, key rejection, `Object.freeze(Object.prototype)` and its cost);
  - why signing serialized data is not a fix for a format that runs code, and what it does fix.

  Formats and their compatibility are Phase 0's `serialization-formats`; link it.
- **`path-traversal-and-uploads`** owns attacks through file names, archives and file content. It covers:
  - path traversal: joining a user-supplied name, why `os.path.join` and `path.join` drop the base when given an absolute path, and the fix that resolves the path and checks it is inside the base, including symlinks (with `RACE`);
  - ZIP slip and its `tar` counterparts (absolute names, `..`, links), with `tarfile`'s extraction filters by Python version as a version-specific claim;
  - unrestricted upload: a stored name derived from the user's, content that does not match its extension, files served back inline from the API's origin (HTML and SVG as stored XSS), size and count limits enforced while streaming, and decompression bombs;
  - storing uploads away from code and serving them with a fixed content type, `Content-Disposition: attachment` and `nosniff` (the header set as a whole is Part D's `security-headers`).

  The upload and download API itself (multipart against presigned URLs, resumable uploads) is Phase 5's `file-uploads-and-downloads`; link it.

---

### Task 2: What the browser enforces

**Files:** create, in `docs/03-security/application-vulnerabilities/`: `csrf.md`, `cors.md` and `xss-backend-perspective.md`.

**Interfaces:**
- Consumes: Part A's `cookie-security` (cookie attributes, `SameSite`, its observed results and the host-name pairs it used) and `sessions-vs-jwts`, Task 1's `path-traversal-and-uploads` (files served back from the API's origin).
- Produces: the **browser setup** that the section build refers to: the API on one local origin, a front end that calls it with cookies on a second origin of the same site, and an attacker page on a third host that is cross-site. `csrf` fixes the host names and states which pairs are same-site; `cors` and `xss-backend-perspective` reuse them.

- [ ] **Step 1:** Run `topiccheck <the three files>`. Expected output: three `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read:
  - Part A's `cookie-security`, `sessions-vs-jwts` and `threat-modeling`;
  - Task 1's `path-traversal-and-uploads`;
  - Phase 0's `http-semantics`, and Part D's `security-headers` where it exists;
  - the scope notes in `docs/03-security/application-vulnerabilities/README.md`.
- [ ] **Step 3:** Verify everything the topics claim, and record exactly what you ran, with versions, in the report:
  - Every application snippet, and every answer's fixed code substituted into its snippet, type-checked and run.
  - Every browser claim with `BROWSER`, and every Find-the-bug fault and fix with `ATTACK` driven through `BROWSER`.
  - Every check-then-use with `RACE`, including a CSRF token rotated while a request is in flight, if the topic rotates tokens.
  - Every claim about a standard or guideline, against the cited section.
- [ ] **Step 4:** Run `topiccheck <the three files>`. Expected output: only `CHECKED`. Then run LINKCHECK. Expected output: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list:
  - every claim about a standard or guideline, with the document, section and revision;
  - every browser behaviour, with the Chromium version and the host-name pair, or marked docs-only;
  - every library behaviour the topics use;
  - for each defence, the variants tried and the result of each;
  - the batch's Find-the-bug exercises by runtime, with the `ATTACK` evidence for each, and any `RACE` run.
- [ ] **Step 6: Commit** with the message `docs(03-security): add CSRF, CORS, XSS from the backend's perspective`.

**Batch notes.**
- **`csrf`** owns the forged state-changing request and its defences. It covers:
  - when an API is exposed: the credential is sent automatically (cookies, HTTP authentication, client certificates), so an API that takes a bearer token from JavaScript is not, and one that accepts cookies is;
  - the requests another site can send without a preflight (forms, CORS-safelisted content types), and why a JSON-only endpoint that also accepts `text/plain` or form encodings is exposed;
  - the defences, each argued: `SameSite` (linking `cookie-security` for its observed results, not re-running them), checking `Origin` or `Sec-Fetch-Site`, synchronizer tokens, double-submit cookies (signed, and bound to the session) and why naive double-submit fails to a cookie set from a sibling subdomain, and custom request headers that force a preflight;
  - login CSRF, and `GET` requests that change state.

  CORS is no CSRF defence; link `cors` for what it does control.
- **`cors`** owns what a browser lets another origin read, and the policy an API needs. It covers:
  - the same-origin policy as the default, and CORS as a relaxation of reading, not of sending;
  - simple against preflighted requests, per the Fetch Standard; preflight caching (`Access-Control-Max-Age`) and why `Vary: Origin` matters when the origin is reflected;
  - credentials: why `*` is refused with them, and why reflecting any `Origin` with credentials is the misconfiguration that matters;
  - common misconfigurations, each run: reflected origin, the `null` origin, suffix and unanchored-regex matches, trusting all subdomains, private network access as a docs-only, version-specific claim;
  - where the policy belongs (the application, a gateway, a CDN) and what each place can see.
- **`xss-backend-perspective`** owns what the backend controls in cross-site scripting. It covers:
  - the content type as the backend's first defence: JSON served as `application/json`, never as `text/html`; an error page or redirect that reflects input; `X-Content-Type-Options: nosniff` and what it does, observed in `BROWSER`;
  - the sanitization boundary: encoding on output for the context the value lands in (HTML body, attribute, script, URL) against sanitizing HTML on input when users are meant to submit markup, with `nh3` and one Node sanitizer; who owns encoding when the backend sends JSON to a front-end framework;
  - stored XSS through files served from the API's origin, linking Task 1's `path-traversal-and-uploads`;
  - what the backend's credential choices change when XSS does happen (an `HttpOnly` cookie against a token in storage), linking `cookie-security` and `sessions-vs-jwts`.

  CSP and the header set as a whole are Part D's `security-headers`; link it.

---

### Task 3: Over-posting, timing and the OWASP API Top 10

**Files:** create, in `docs/03-security/application-vulnerabilities/`: `mass-assignment.md`, `timing-attacks.md` and `owasp-api-top-10.md`.

**Interfaces:**
- Consumes: Task 1's untrusted inputs and topics, Task 2's topics, Part B's `broken-object-level-authorization`, `enforcement-points` and the article rules in `authorization-models`, Part A's `account-lifecycle-security`, Phase 1's `boundary-validation` and `dtos-vs-domain-models`.
- Produces: nothing a later task consumes beyond the topics themselves. `owasp-api-top-10` is written last, because it links every other topic in the section.

- [ ] **Step 1:** Run `topiccheck <the three files>`. Expected output: three `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read:
  - Tasks 1 and 2's seven topics;
  - Part B's `broken-object-level-authorization`, `enforcement-points` and `authorization-models`;
  - Part A's `account-lifecycle-security` and `password-storage`;
  - Phase 1's `boundary-validation` and `dtos-vs-domain-models`;
  - Phase 5's `receiving-webhooks`, `graphql-in-production` and Part D's `rate-limiting-as-security`, where they exist;
  - the scope notes in `docs/03-security/application-vulnerabilities/README.md`.
- [ ] **Step 3:** Verify everything the topics claim, and record exactly what you ran, with versions, in the report:
  - Every application snippet, and every answer's fixed code substituted into its snippet, type-checked and run.
  - Every Find-the-bug fault and fix with `ATTACK`, and every check-then-use with `RACE`.
  - Every SQL claim with `CONTAINER`.
  - Every timing claim measured as **Observed numbers** requires, against a local target.
  - Every claim about a standard or guideline, against the cited section.
- [ ] **Step 4:** Run `topiccheck <the three files>`. Expected output: only `CHECKED`. Then run LINKCHECK. Expected output: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list:
  - every claim about a standard or guideline, with the document, section and revision;
  - every library behaviour the topics use, observed or docs-only;
  - every timing figure with its setup;
  - for `owasp-api-top-10`, each category with the topic that owns it, or the example this topic runs;
  - the batch's Find-the-bug exercises by runtime, with the `ATTACK` evidence for each, and any `RACE` run.
- [ ] **Step 6: Commit** with the message `docs(03-security): add mass assignment, timing attacks, OWASP API Top 10`.

**Batch notes.**
- **`mass-assignment`** owns over-posting and property-level authorization (OWASP API3:2023, Broken Object Property Level Authorization), on writes and on reads. It covers:
  - the fault: a request body bound to a model or spread into an update, so that a field the caller may not set (`tenant_id`, `author_id`, `status`, a role) is set; nested objects and arrays included;
  - the read side: returning a whole row, so that fields the caller may not see leave the API;
  - the defences: an explicit input type per operation with only the fields the caller may set, and an explicit output type per audience; rejecting unknown fields against ignoring them, argued both ways; fields whose permission depends on the caller (an editor may set `status`, an author may not), which ties to the article rules in `authorization-models`;
  - both runtimes with an ORM-style update or a spread, run against `CONTAINER` PostgreSQL or in memory.

  Parsing input into types is Phase 1's `boundary-validation`, and DTOs against domain models is Phase 1's `dtos-vs-domain-models`; link them and do not re-teach them.
- **`timing-attacks`** owns comparing secrets in constant time. It covers:
  - why an early-exit comparison leaks, and how far: measure it in both runtimes, in process and over `127.0.0.1`, and report what was and was not distinguishable;
  - `hmac.compare_digest` and `crypto.timingSafeEqual`, including the length handling of each, and comparing fixed-length digests (an HMAC, or a hash of both values) so that length leaks nothing;
  - where it matters: API keys, webhook signatures, password-reset and CSRF tokens, and looking a secret up by its value in a database index;
  - what constant-time comparison does not fix: enumeration through different work on different paths, which is `account-lifecycle-security`.

  Verifying a webhook end to end is Phase 5's `receiving-webhooks`; link it.
- **`owasp-api-top-10`** is the section's survey of the OWASP API Security Top 10 (2023 edition), one entry per category, each with a concrete example from the content service:
  - categories another topic owns (API1 to `broken-object-level-authorization`, API2 to Part A's authentication topics, API3 to `mass-assignment`, API5 to `enforcement-points`, API7 to `ssrf`, and the parts of API8 owned by `cors` and Part D's `security-headers`) get one or two lines and a link;
  - categories no other topic owns get the depth: API4 (Unrestricted Resource Consumption: page size, body size, upload size, query cost, and requests that trigger paid work), API6 (Unrestricted Access to Sensitive Business Flows), API8's remaining misconfigurations (verbose errors, debug endpoints, permissive defaults), API9 (Improper Inventory Management: old versions and forgotten hosts), and API10 (Unsafe Consumption of APIs: trusting a third party's response as if it were validated);
  - each owned category has an example in both runtimes that is run, or an example marked as illustration only.

  GraphQL depth and complexity limits are Phase 5's `graphql-in-production`, and throttling is Part D's `rate-limiting-as-security`; link them. A Find-the-bug here is optional.

---

### Task 4: Decision index, section build, verification

**Files:** `docs/decisions.md`, `docs/03-security/application-vulnerabilities/README.md`.

**Decision entries.** Each entry is one line, and the question text below is verbatim. Each entry links at least the listed topics. Follow the CLAUDE.md index rules and match the existing link-text style, which uses the topic's short title and no `Phase N —` prefix. All go under `## Security and identity`, after the existing entries.

- `**Does this API need CSRF protection?**`: `csrf`, `cookie-security`, `cors`
- `**What CORS policy does this API need?**`: `cors`, `csrf`
- `**How is a server-side fetch of a user-supplied URL made safe?**`: `ssrf`, Phase 5 `sending-webhooks`, Phase 8 `cloud-networking`
- `**How are user files accepted and stored safely?**`: `path-traversal-and-uploads`, Phase 5 `file-uploads-and-downloads`

Existing entries that already link this section's topics (`Where does the browser keep the credential…` links `csrf` and `xss-backend-perspective`; `Where does input validation happen?` links `mass-assignment`) stay as they are. A Task 1–3 topic that added a decision subsection outside the six named in Global Constraints is linked by extending the existing entry its report named.

**Section build.** Use the CLAUDE.md format: four bold-labelled paragraphs, with Done when written as one paragraph like the earlier builds, and `**Result:** _Not built yet._`.
- The Build text must not give away what the build is meant to teach. State the constraints and the checkable outcomes, and let the reader find the surprises.
- Size the build to a weekend.
- Exercises lists the ten topics, and every one of them is exercised by at least one Done-when item.

**Build:** Add to the content service a sortable, searchable article list; import of an image from a URL; attachments uploaded singly or as a ZIP, and downloaded; and a browser front end on a second local origin that uses the API with cookies. Attack each from a third, cross-site local origin and from a script, and record what got through, what stopped it, and measurements, in a note as you go.

**Done when:**
- Every string and sort parameter of the list endpoint is tried with injection payloads, none produces a database error or a changed query, and the note records how the sort column reaches the SQL.
- The import endpoint refuses a fake metadata server on `127.0.0.1` reached directly, through a redirect, through another encoding of its address, and through a name the test's resolver answers first with an allowed address and then with the loopback one.
- No input reaches `pickle`, an unsafe YAML loader or a recursive merge, and a JSON body or query string containing `__proto__` changes no other object.
- An attachment named with `../`, an absolute path or a ZIP entry that leaves the target folder is refused; an uploaded HTML or SVG file, downloaded in headless Chromium, runs no script; an upload over the size limit is rejected before it is fully read.
- A form on the cross-site origin cannot change an article with the user's cookie, and the note records which defence stopped it and what happens with that defence removed.
- The front end reads the API's responses with credentials, the cross-site origin cannot, and a request from an origin the policy rejects receives no CORS headers that allow it.
- An article body containing a script tag, returned by every endpoint that returns it, runs no script in headless Chromium, and every JSON response carries its content type and `nosniff`.
- A request that sets `tenant_id`, `author_id` or `status` beyond the caller's rights leaves the stored row unchanged, and no response returns a field the caller may not read.
- API keys or webhook signatures are compared in constant time, and the note records the timing difference measured, before and after, between a key wrong in its first byte and one wrong in its last.
- The note walks the OWASP API Security Top 10 (2023 edition) category by category against the service, naming the endpoint checked and the result, with the page-size and body-size limits observed to hold.

- [ ] **Step 1: Run the checks and see them fail**

```bash
for q in 'Does this API need CSRF protection' 'What CORS policy does this API need' 'How is a server-side fetch of a user-supplied URL made safe' 'How are user files accepted and stored safely'; do grep -qF "$q" docs/decisions.md || echo "NO-ENTRY: $q"; done
for t in docs/03-security/application-vulnerabilities/[a-z]*.md; do grep -q "### What would change the answer" "$t" && { grep -q "$(basename $t)" docs/decisions.md || echo "UNINDEXED $(basename $t)"; }; done
grep '^- ' docs/decisions.md | grep -v '^- \*\*[^*]*?\*\* — \[' && echo BAD-ENTRY-FORMAT
awk '/^## Section build/{c=1} c' docs/03-security/application-vulnerabilities/README.md | grep -c '^\*\*\(Build\|Exercises\|Done when\|Result\):\*\*'
```

Expected output:
- 4 `NO-ENTRY` lines.
- `UNINDEXED cors.md`, `UNINDEXED ssrf.md` and `UNINDEXED path-traversal-and-uploads.md`, plus one line for any topic that added the subsection outside the six. `csrf.md`, `xss-backend-perspective.md` and `mass-assignment.md` are already linked from existing entries, so they do not appear.
- No `BAD-ENTRY-FORMAT`.
- `0`.

- [ ] **Step 2:** Add the four entries, and extend existing entries for any topic Step 1 still lists. Every topic in the section that has the decision subsection must be linked from at least one entry.
- [ ] **Step 3:** Append `## Section build` to `docs/03-security/application-vulnerabilities/README.md`, as the last section after the scope notes.
- [ ] **Step 4: Verify.**
  - Re-run Step 1. Expected output: no `NO-ENTRY`, no `UNINDEXED`, no `BAD-ENTRY-FORMAT`, then `4`.
  - `topiccheck docs/03-security/application-vulnerabilities/[a-z]*.md`: only `CHECKED`.
  - BULLETCHECK: `269`, `MATCH`.
  - LINKCHECK: `CLEAN`.
  - The slug and count checks below.

```bash
find docs -name README.md -not -path 'docs/superpowers/*' -exec grep -hoP '^- \[.*\]\(\K[a-z0-9-]+\.md(?=\))' {} + | sort | uniq -d | grep . || echo UNIQUE
ls docs/03-security/application-vulnerabilities/[a-z]*.md | wc -l    # 10
awk '/^## Section build/{c=1} c' docs/03-security/application-vulnerabilities/README.md | grep -oP '\]\(\K[a-z0-9-]+\.md' | sort -u | wc -l    # 10
```

- [ ] **Step 5: Commit** with the message `docs(03-security): decision index entries and section build for application vulnerabilities`.

---

## Self-Review

| Requirement (spec) | Task |
|---|---|
| 10 Application vulnerabilities topics, application code in both runtimes | 1, 2, 3 |
| Attacks reproduced locally; nothing sent to a third-party host | 1–3 (`ATTACK`) |
| SSRF against a fake metadata server, never a real one | 1 (`FAKEMETA`) |
| Browser behaviour (`SameSite`, CORS) in headless Chromium, labelled with the version | 2 (`BROWSER`) |
| Standards cited by section and revision; drafts said to be drafts | 1–3 |
| Decision index entries for the four Application vulnerabilities decisions in the spec | 4 |
| Section build | 4 |
| Link and slug integrity; no new topics; no change to Phase 0–2 topics | 1–4 (BULLETCHECK, LINKCHECK, slug check) |

The spec's four decisions for this section ("Does this API need CSRF protection?", "What CORS policy does this API need?", "How is a server-side fetch of a user-supplied URL made safe?", "How are user files accepted and stored safely?") each get an entry in Task 4. The spec's "Where does the browser keep the credential?" decision was indexed in Part A with `csrf` and `xss-backend-perspective` already linked. The scope notes were added in Part A, so no README changes before Task 4. Three Part B lessons are carried in: runtime parity across the full range of accepted values, after a TypeScript ID lost precision; defences tried against variants, after a tenant check held for one input shape and not another; and the `RACE` check widened from concurrent writes to any check-then-use.
