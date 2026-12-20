# Phase 3, Part D — Data protection and operations: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write the Data protection and operations section of Phase 3 as handbook content: ten topics, their decision-index entries and the section build.

**Architecture:**
- Part A already added every Phase 3 scope note, so this part writes topics only.
- Tasks 1–4 write the ten topics in four batches, grouped by how they are verified rather than in curriculum order:
  - Task 1: what the process holds and where it runs (secrets, keys, the container);
  - Task 2: data about people (PII, the audit log, compliance);
  - Task 3: controls at the HTTP edge (rate limiting, security headers);
  - Task 4: the dependencies and the process that patches them.
- Task 5 adds the decision entries and the section build, then verifies the tree.

**Tech Stack:**
- The repository is Markdown only. Checks use `grep`, `awk`, `find`, `diff` and `git`.
- Application snippets are type-checked and run in the scratchpad against libraries installed there (a Python venv, an npm folder).
- Services are throwaway local containers (`CONTAINER`): PostgreSQL, Vault in dev mode, Redis if a topic needs a shared counter, and images the task builds itself.
- Browser behaviour is checked in headless Chromium with a throwaway profile (`BROWSER`).
- Every attack runs against a local target the task started (`ATTACK`). Calls to public advisory services follow `OUTWARD`.
- No scripts or toolchain files are added to the repository.

**Spec:** [docs/superpowers/specs/2026-12-18-phase-3-security-design.md](../specs/2026-12-18-phase-3-security-design.md). It builds on CLAUDE.md, [the decision handbook design](../specs/2026-12-16-decision-handbook-design.md) and the [Part A](2026-12-18-phase-3a-foundations-and-authentication.md), [Part B](2026-12-19-phase-3b-authorization.md) and [Part C](2026-12-19-phase-3c-application-vulnerabilities.md) plans, whose checks and constraints this plan carries over, adjusted for this section and for what Part C's reviews found.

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

**`LINKCHECK`:** unchanged from Part C. Expected output: `CLEAN`.

```bash
{ find docs -name README.md -not -path 'docs/superpowers/*'; ls docs/decisions.md docs/01-architecture/[a-z]*.md docs/02-data/*/[a-z]*.md docs/03-security/*/[a-z]*.md 2>/dev/null; } \
| while read r; do d=$(dirname "$r"); grep -oP '\]\(\K[^)#]+(?=\))' "$r" | grep -v '^https\?:' \
| while read l; do t=$(realpath -m --relative-to=. "$d/$l"); [ -e "$t" ] \
|| grep -qF "]($(basename "$t"))" "$(dirname "$t")/README.md" 2>/dev/null \
|| echo "BROKEN $r -> $l"; done; done | grep . || echo CLEAN
```

**`topiccheck FILES…`:** Part C's check, with one change: a `dockerfile` block counts with `sql`, `json`, `rego`, `cedar`, `yaml` and `html`. Every topic still needs Python and TypeScript, or one of those blocks, and the check still flags a topic that has only one of the two runtimes. Expected output: `CHECKED` and nothing else.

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
  py=$(grep -c '^```python' "$f"); ts=$(grep -cE '^```(typescript|ts|javascript|js)' "$f"); db=$(grep -cE '^```(sql|json|rego|cedar|yaml|html|dockerfile)' "$f")
  { [ $db -gt 0 ] || { [ $py -gt 0 ] && [ $ts -gt 0 ]; }; } || echo "NO-SNIPPET $f"
  { [ $py -gt 0 ] && [ $ts -eq 0 ]; } && echo "PY-ONLY $f"
  { [ $ts -gt 0 ] && [ $py -eq 0 ]; } && echo "TS-ONLY $f"
  [ $(wc -l < "$f") -le 370 ] || echo "TOO-LONG $f"
  awk '/^## Sources/{s=1} s' "$f" | grep -q 'https\?://' || echo "NO-SOURCES $f"
done; echo CHECKED; }
```

**`ATTACK`:** how a security claim about code or configuration is verified.
- An attack, or a fault that an attack exploits, is reproduced against a local target the task started: a server bound to `127.0.0.1`, a container the task started, or the code called directly.
- The report records the request or input that succeeded against the faulty version, and the same input failing against the fixed one.
- A defence is tried with the variants an attacker would try, not only the textbook one (Review Focus 1, 3). The report lists the variants tried and the result of each.
- A payload that executes code does something harmless and local: it writes a marker file in the scratchpad or returns a value. It never opens a shell, a network connection or a file outside the scratchpad.
- Nothing is sent to a third-party host, except as `OUTWARD` allows. No port scan, brute force or payload goes anywhere but the task's own local target.
- A claim that cannot be reproduced this way is docs-only and goes in **Open questions / to verify** with the document it rests on.

**`RACE`:** how a check-then-use, or two steps that must stay together, is verified.
- Any snippet that checks something and then acts on it, or writes two things that must agree, is run with the state changing in between (a second request, a concurrent writer, a failure between the two steps), as well as without.
- Typical places in this section: a rate limit read and then incremented by concurrent requests; an audit record and the change it records written in separate transactions, with a failure between them; two writers appending to a hash chain at once; a key rotated or a data key rewrapped while writes continue; a dynamic database credential expiring while connections are open.
- The report states the interleaving and both results. A race the snippet accepts on purpose is named in the prose, with what it costs.

**`CONTAINER`:** how service and runtime behaviour is verified.

Where to run:
- Run a throwaway local Docker container named `lb3d-<task>-<service>`, started with `--rm`.
- Publish ports on `127.0.0.1` only (`-p 127.0.0.1::<port>`).
- Give it no volume or bind mount outside the scratchpad. Never mount the Docker socket, never run `--privileged`, never use `--pid=host`, `--network=host` or `--userns=host`. Dangers those options create are docs-only.

What to use:
- PostgreSQL: `postgres:18.7`, already in the local image store.
- Vault in dev mode: one pinned `hashicorp/vault` image, pulled if needed, started with a made-up root token (`-dev-root-token-id=example-only-root`). Its KV, transit and database secrets engines stand in for a cloud secret manager and KMS; the cloud services themselves are docs-only.
- Redis, only if a topic shows a shared counter: one pinned `redis` image, pulled if needed.
- Base images for `container-hardening`: `python:3.12-slim` and `node:24-alpine` are in the local image store; one pinned distroless or similarly minimal image may be pulled. Images the task builds are tagged `lb3d-<task>-<name>`.
- For every image, record the tag, the digest (`docker image inspect --format '{{index .RepoDigests 0}}'`, or the image ID for one built locally) and the version it reports.
- Every credential is a throwaway value made up for the container and never reused.

Cleanup:
- Stop and remove the task's containers, and remove the images the task built, when the task ends.
- Never stop, remove or prune any container, image or volume the task did not create. The Docker host also holds the owner's containers and images, including the PostgreSQL, Python and Node images this part reuses and leaves in place, and images of the owner's own projects (never run, inspect or reuse them).
- If a pull fails or a service won't start, mark the affected claims docs-only in **Open questions / to verify**, and say so in the report.

**`BROWSER`:** how browser behaviour is verified (CSP, framing, `Referrer-Policy`, HSTS, HTTPS redirects).
- Use headless Chromium driven by Playwright from the scratchpad. A Playwright Chromium build is already in `~/.cache/ms-playwright`; installing the Playwright package in the scratchpad is fine.
- Always launch with a fresh temporary profile directory inside the scratchpad. Never use, read or copy the owner's browser profiles, cookies, saved passwords or certificate stores.
- Point the browser only at local servers the task started, using local host names (`localhost`, `127.0.0.1`, `*.localhost`), and say which pairs the topic used and whether each pair is cross-origin, cross-site, or both. Reuse `csrf`'s host names where they fit.
- TLS for HSTS and HTTPS checks uses a self-signed certificate made with `openssl` in the scratchpad, trusted only through launch flags of that browser instance (for example `--ignore-certificate-errors-spki-list`). Never add a certificate to a system or user trust store, and never request one from a public CA. If Chromium does not record HSTS under that setup, the HSTS behaviour is docs-only.
- A result is written as "in headless Chromium <version>". Behaviour in other browsers is docs-only.

**`OUTWARD`:** the only calls that may leave the machine, besides installing packages and pulling images.
- `pip-audit`, `npm audit`, `npm audit signatures` and an OSV query run only on scratch projects that list public packages named in the topic. They send that package list to public advisory services (the spec allows this for scratch projects only). Never run them on this repository or on any project of the owner's.
- Never publish a package, never install a package from a public registry by a misspelled or look-alike name, and never submit anything to a public service (an HSTS preload list, a CVE request, a bug bounty). Typosquatting and dependency confusion are shown against local package indexes or registries in the scratchpad.
- Secret scanners run only on throwaway repositories in the scratchpad, never on the owner's repositories or home directory.
- The report lists every `OUTWARD` call: the tool, the scratch project and what it sent.

## Global Constraints

- **Docs only.** No `package.json`, `pyproject.toml`, lockfile, `Dockerfile`, `Makefile`, `docker-compose.yml`, `.github/` file or script goes in the repository. Configuration shown in a topic stays inside a fenced block.
- **Frontmatter.** Every topic follows the CLAUDE.md template:
  - `phase: 03-security`
  - `section: data-protection-and-operations`
  - `status: learning`, never `practiced`
  - `updated:` the date the topic is written
- **What would change the answer.** This is the last item in `## Tradeoffs & when it's wrong`.
  - It has 3–6 bullets.
  - Each bullet states a fact about the reader's system and the direction it points, for both answers to the question it asks. A bullet whose "no" branch has no direction is not allowed.
  - These eight topics carry it: `secrets-management`, `encryption-and-key-management`, `pii-and-data-classification`, `rate-limiting-as-security`, `supply-chain-security`, `audit-logging`, `compliance-basics`, `disclosure-and-patch-cadence`. The other two (`container-hardening`, `security-headers`) leave it out unless the implementer finds a decision the topic really bears on. A topic that adds it must say which decision-index entry should link it, and Task 5 links it.
- **Find the bug.** `### Find the bug` is last inside `## Smallest example`, and appears only where a realistic implementation carries a subtle fault.
  - The snippet has no comment, name or heading that points at the fault.
  - The prose before it, anywhere in the topic, does not explain the fault's mechanism.
  - It has exactly one intended fault, also when checked against the topic's own stated rules and against inputs the snippet's own validation accepts.
  - It is followed by one `<details><summary>Answer</summary>` block that names the fault, explains why it is wrong, and shows the fix.
  - The fixed code works when substituted into the snippet.
  - The fault and the fix are reproduced with `ATTACK`, or with `RACE` when the fault is an interleaving.
- **Find-the-bug balance.** Within each batch, at least as many exercises are in TypeScript as in Python. Across Part D, at least two exercises are in Python. An exercise written only in SQL, YAML, a Dockerfile or other configuration counts as neither.
- **Snippets.** Application code comes in both Python and TypeScript. The two versions do the same thing, including:
  - on malformed or unexpected input (a missing field, a wrong type, an over-long value, a duplicate key, an unexpected charset or encoding);
  - on every exit path: an early return, a thrown error and a timeout release what they hold (a connection, a response body, a decrypted buffer, a lock), and log or return nothing secret (Part C shipped a Node fetch that left the connection open on an early rejection);
  - where a library default differs between the runtimes (log serialization of errors and nested objects, proxy trust, header defaults): set it explicitly in both;
  - on the full range of values the validation accepts;
  - any test, with its assertion.

  HTTP code uses FastAPI and Express, as earlier parts did. Default libraries, unless a topic needs another (name it in the report):
  - database: `psycopg` (3); `pg`
  - HTTP clients, including Vault's HTTP API: `httpx`; `fetch`. No Vault client library unless the report names it.
  - cryptography: `cryptography` (AES-GCM, HKDF, HMAC); Node's `crypto`
  - logging: the standard `logging` module (or `structlog`); `pino`
  - rate limiting: one maintained limiter per runtime (for example `limits` or `slowapi`; `express-rate-limit`), or a counter in code when the topic is about the counter
  - security headers: an explicit header middleware in FastAPI; `helmet` in Express, configured explicitly rather than relying on its defaults
- **No hand-rolled cryptography.** Use an AEAD and key derivation from `cryptography` and Node's `crypto`, or the transit engine. No custom modes, padding, key derivation or random-number generation. A construction built from library primitives (a hash chain, a blind index, envelope encryption) names its standard or source and states what it does not protect against.
- **No real secrets.** No private key, certificate, API key, token, password or connection string that looks real goes in a doc. Example values are visibly fake (`example-only-…`). In the scratchpad, a provider's own documented example value (one ending in `EXAMPLE`) may be used to exercise a scanner.
- **Verified libraries.** Snippets are type-checked (`mypy --strict`, `tsc --strict`) and run against the versions installed in the scratchpad. The report names each library and its installed version. An API or behaviour not checked this way, including one named only in prose, goes in **Open questions / to verify**.
- **Verified service, runtime and browser behaviour.** Every claim about what PostgreSQL, Vault, Redis, Docker, npm, pip or Chromium does is checked with `CONTAINER`, `BROWSER` or a run in the scratchpad, or is docs-only and flagged. An observed behaviour is written as `on <product> <version>` or "in headless Chromium <version>", and is not presented as universal. Cloud secret managers, cloud KMS, managed audit stores, object-lock storage, Kubernetes and GitHub's Dependabot service are docs-only.
- **Standards, law and guidance, cited precisely.** A claim cites the document and section, and the revision read:
  - RFCs by section: RFC 6797 (HSTS), RFC 9116 (`security.txt`), RFC 5869 (HKDF), RFC 9110 (HTTP), RFC 6585 (`429`);
  - NIST SP 800-38D (GCM) and SP 800-57 Part 1 Rev. 5 (key management), SP 800-92 (log management), SP 800-122 (PII) by section;
  - the CSP Level 3 W3C draft and the Fetch Standard by section and date read, with a draft called a draft;
  - the OWASP cheat sheets with the date read; CWE entries by number;
  - CycloneDX and SPDX by spec version; CVSS v4.0, EPSS and the CISA KEV catalog by their publishers' documents; SLSA by version;
  - GDPR (Regulation (EU) 2016/679) by article and recital, and the CCPA as amended by the CPRA by Civil Code section; SOC 2 by the AICPA Trust Services Criteria edition. `compliance-basics` says plainly that it is orientation for engineers, not legal advice.

  A quotation is verbatim and attributed to the document that says it; a recommendation that is the topic's own is written as the topic's own.
- **Observed numbers.** Every timing, count or size matches an observed run, and the code shown is the code that produced it. Count from the log, do not estimate. A timing states the machine (CPU model, core count), the runtime version, the sample count and the statistic. A difference too small to measure is reported as such, not rounded into a claim.
- **One meaning per term.** Part A's topics own "authentication", "authorization", "principal", "origin" against "site", and "accounting"; Part C's `xss-backend-perspective` owns `nosniff` and the sanitization boundary. Before writing, read the neighbouring topics already written and use their definitions. This section fixes, once each: "secret" (`secrets-management`); "data key", "key encryption key", "rotation" and "re-encryption" (`encryption-and-key-management`); "PII", "pseudonymization", "anonymization" and "tokenization" (`pii-and-data-classification`); "audit record" (`audit-logging`); "erasure" (`compliance-basics`). Where a law or standard uses a word differently (GDPR's "personal data", NIST's "PII"), say so once.
- **One value per shared fact.** Retention periods, key names, table and column names, header values and limits that two topics both state are stated identically, and the batch that introduces them owns them (see Task 1's and Task 2's Interfaces). Part C shipped a body cap in one topic that rejected valid bodies from another.
- **Argue both sides before recommending.** `## Tradeoffs` makes the strongest case for each option before any recommendation: for environment variables as well as mounted files and a secret manager, for database-level encryption as well as application-level, for denylist redaction as well as allowlist logging, for lockout as well as throttling, for a strict CSP as well as a looser one the team can keep, for auto-merging updates as well as reviewing them, for deleting as well as anonymizing. No library, service or pattern is endorsed without its operating cost and failure modes.
- **Version-specific claims.** Defaults and behaviour that change between versions (Vault dev-mode defaults, Docker's default capability set and seccomp profile, `npm ci` and lockfile versions, pip's hash-checking mode, `express-rate-limit`'s proxy validations, `helmet`'s default headers, Chromium's CSP and HSTS handling) go in **Open questions / to verify** unless they were checked this session, and then are written with the version.
- **Cross-link, don't duplicate.** A concept owned by another topic gets a link and at most one sentence. Ownership follows the bullets, the scope notes in `docs/03-security/data-protection-and-operations/README.md`, and the batch notes below. In particular:
  - Typed config loaded once and failing fast is Phase 1's `configuration-and-12-factor`; secrets in CI and OIDC federation are Phase 8's `ci-secrets-and-oidc`.
  - How TLS works is Phase 0's `tls-fundamentals`.
  - The log pipeline, levels, sampling and cost are Phase 7's `logging-in-production`.
  - History tables and temporal data are Phase 2's `audit-trails-and-temporal-data`; hiding rows is Phase 2's `soft-deletes`.
  - Rate-limiting algorithms and their distributed coordination are Phase 10's `rate-limiting-algorithms` and `distributed-rate-limiting`; enumeration resistance is Part A's `account-lifecycle-security`.
  - Content types, `nosniff` and the sanitization boundary are Part C's `xss-backend-perspective`; CORS is Part C's `cors`; resource-consumption limits are Part C's `owasp-api-top-10` (API4).
  - Building small, reproducible images is Phase 8's `image-hygiene`; data residency architecture is Phase 10's `multi-region`; deciding whether to adopt a dependency is Phase 11's `buy-vs-build`.
- **Sources.** Prefer primary sources: the standards and laws above; the OWASP cheat sheets for each topic (Secrets Management, Cryptographic Storage, Key Management, Logging, Logging Vocabulary, User Privacy Protection, Denial of Service, Credential Stuffing Prevention, HTTP Headers, Content Security Policy, HTTP Strict Transport Security, Docker Security, Vulnerable Dependency Management, Software Supply Chain Security, Vulnerability Disclosure); the Vault, PostgreSQL, Docker, npm, pip, Python, Node and Chromium documentation for the behaviours the topics use. Use blog posts only when no primary source covers the point.
- **Length.** Roughly 180–300 lines per topic, with a hard ceiling of 370 lines. Aim for at most 330, so that review fixes have room. Prose is plain and specific. Open questions holds no padding, and "checked" notes take one line per item.
- **README order.** No folder README changes in Tasks 1–4. Task 5 adds the section build last in the section README, after the scope notes.
- **No new list items.** No new `- ` items in the root README, and no new `- [` items in any folder README.

## Review Focus

1. **A control checked on one path only.** Redaction that covers the log message but not the exception text, the formatted arguments, a nested field, a header in another case or a query string; a secret that stays out of the success log but appears in an error, a stack trace, `repr`, a crash dump or `docker inspect`; a decrypted value or connection held on an early return. Reviewers follow every exit path, and every place a value can be serialized, for each control the topics show.
2. **Behaviour stated from memory.** Vault dev-mode defaults and lease behaviour, Docker's default capabilities, `npm ci` against `npm install`, pip's hash-checking mode, `pino`'s redact path syntax, how Express and Starlette read `X-Forwarded-For`, `helmet`'s defaults, Chromium's handling of CSP nonces, `frame-ancestors` and HSTS, PostgreSQL's logging of statements that carry keys. Each is checked and labelled with the version, or cited as docs-only.
3. **A control that stops the wrong attacker.** Disk encryption against someone with a database dump; a hash chain against someone who holds the key; a rate limit keyed on a header the client sets; a non-root user that can still write the application's code; a CSP with a nonce that does not change; a hashed email called anonymous; a lockout that lets anyone lock out anyone. Each topic says which attacker its control stops and which it does not, and shows both.
4. **Two steps that must stay together.** An audit record written outside the transaction of the change it records; two appends to a hash chain that read the same previous hash; a limit read, then incremented; old ciphertext unreadable after a key rotation, or a rewrap racing a write; a dynamic credential expiring under open connections; an erasure that misses a store, a replica or a backup. Each is run with `RACE` or stated as an accepted risk with its cost.
5. **Duplication, contradiction and directionless decisions.** The likely places are `pii-and-data-classification`, `audit-logging` and `compliance-basics` against each other (who owns pseudonymization, retention and erasure of audit records); `secrets-management` against Phase 1's `configuration-and-12-factor` and Phase 8's `ci-secrets-and-oidc`; `security-headers` against Part C's `xss-backend-perspective` and `cors`; `rate-limiting-as-security` against `account-lifecycle-security` and Phase 10; `supply-chain-security` against `disclosure-and-patch-cadence`; `container-hardening` against Phase 8's `image-hygiene`. Each concept has one owner, a shared value is stated once, and decision bullets name facts about the reader's system (who could read a database dump, which logs leave the service, whether the service sits behind a proxy, what a compromised dependency could reach, which law applies to the users) and the direction each answer points.

---

### Task 1: What the process holds and where it runs

**Files:** create, in `docs/03-security/data-protection-and-operations/`: `secrets-management.md`, `encryption-and-key-management.md` and `container-hardening.md`.

**Interfaces:**
- Consumes: Phase 1's `configuration-and-12-factor`, Phase 0's `tls-fundamentals`, Part A's `security-principles` and `threat-modeling`, Phase 2's `soft-deletes` where it bears on deletion.
- Produces: the **content service's protected data**, which Tasks 2 and 5 refer to. Fixed here so that the tasks agree:
  - `users(id bigint, tenant_id bigint, email text, display_name text, created_at timestamptz)` in PostgreSQL; `email` is personal data, and `encryption-and-key-management` encrypts it at the application level into `email_ciphertext bytea` with a separate lookup column of its choosing;
  - the encryption functions `encrypt_field(plaintext: bytes, context: bytes) -> bytes` and `decrypt_field(sealed: bytes, context: bytes) -> bytes` in Python, `encryptField(plaintext: Buffer, context: Buffer): Promise<Buffer>` and `decryptField(sealed: Buffer, context: Buffer): Promise<Buffer>` in TypeScript, where `context` binds the ciphertext to its table, column and row; the topic fixes the sealed format, including the key version;
  - in Vault: the KV path `secret/content-service/database`, the transit key `content-kek`, and the database secrets engine role `content-app`.

  `compliance-basics` relies on the encryption design for crypto-shredding, so the topic states whether data keys are per user, per tenant or per row, and why.

- [ ] **Step 1:** Run `topiccheck <the three files>`. Expected output: three `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read:
  - Phase 1's `configuration-and-12-factor`, Phase 0's `tls-fundamentals`, Phase 2's `soft-deletes`;
  - Part A's `security-principles`, `threat-modeling` and `password-storage`;
  - Phase 8's `ci-secrets-and-oidc` and `image-hygiene`, where they exist;
  - the scope notes in `docs/03-security/data-protection-and-operations/README.md`.
- [ ] **Step 3:** Verify everything the topics claim, and record exactly what you ran, with versions, in the report:
  - Every application snippet, and every answer's fixed code substituted into its snippet, type-checked and run.
  - Every Vault, PostgreSQL and Docker claim with `CONTAINER`.
  - Every Find-the-bug fault and fix, and every defence shown, with `ATTACK`, including the variants in Review Focus 1 and 3.
  - Every check-then-use or paired write with `RACE`: a key rotated while writes continue, a dynamic credential expiring under open connections.
  - Every claim about a standard or guideline, against the cited section.
- [ ] **Step 4:** Run `topiccheck <the three files>`. Expected output: only `CHECKED`. Then run LINKCHECK. Expected output: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list:
  - every claim about a standard or guideline, with the document, section and revision;
  - every service, runtime and library behaviour, and whether it was observed (and on which version) or is docs-only;
  - for each control, the attacker it stops, the attacker it does not, and the variants tried;
  - the batch's Find-the-bug exercises by runtime, with the `ATTACK` or `RACE` evidence for each;
  - every container started and image built, and their removal.
- [ ] **Step 6: Commit** with the message `docs(03-security): add secrets management, encryption and key management, container hardening`.

**Batch notes.**
- **`secrets-management`** owns where application secrets live and how they reach the running process. It covers:
  - the places a secret can sit and who can read it there: a file in git (and its history after deletion, shown in a throwaway repository), an image layer, environment variables (inherited by child processes, readable in `/proc/<pid>/environ` by the same user, printed by crash and debug pages, visible in `docker inspect`), a mounted file on `tmpfs`, a secret manager;
  - a secret manager in practice, with Vault in dev mode: static secrets from KV, dynamic database credentials with a TTL against `CONTAINER` PostgreSQL, leases, renewal and revocation, and what the application must do when a credential expires (`RACE`);
  - the bootstrap problem: how the process proves who it is to the secret manager (AppRole run here; platform identity such as cloud IAM or Kubernetes service accounts docs-only);
  - rotation, and what a leaked secret costs with and without it; secret scanning before commit and in CI, run on a throwaway repository per `OUTWARD`.

  Typed config that fails fast is Phase 1's `configuration-and-12-factor`, and CI secrets are Phase 8's `ci-secrets-and-oidc`; link them.
- **`encryption-and-key-management`** owns which layers to encrypt and who holds the keys. It covers:
  - what each layer stops: disk or volume encryption, database-level encryption, TLS in transit (link Phase 0), application-level field encryption; for each, which attacker still reads the data (someone with a database dump, a DBA, someone with the application's credentials);
  - envelope encryption: a data key per scope, wrapped by a key encryption key that never leaves the KMS, with Vault's transit engine standing in for a cloud KMS; AES-GCM with a random 96-bit nonce and the limit on messages per key from SP 800-38D; associated data that binds a ciphertext to its row, shown by moving a ciphertext to another row;
  - key rotation against re-encryption: new versions for new writes, rewrapping data keys, re-encrypting data, and keeping old versions readable until nothing uses them (`RACE` with writes continuing);
  - searching encrypted data: a blind index (an HMAC of the normalized value) and what it leaks; `pgcrypto` with the key in the SQL statement, and where that statement ends up (PostgreSQL logs, `pg_stat_statements`), observed on `CONTAINER`;
  - crypto-shredding as the bridge to `compliance-basics`.
- **`container-hardening`** owns runtime restrictions as a security control. It covers:
  - running as a non-root user, and a user that cannot write the application's own code or configuration;
  - a read-only root filesystem with a `tmpfs` for what must be written, and what the Python and Node services had to change to start under it;
  - dropping all capabilities and adding back only what is needed, `no-new-privileges`, Docker's default seccomp profile, memory and PID limits;
  - minimal images (slim, Alpine, distroless) as less to exploit and less to patch, and the cost when there is no shell to debug with;
  - the same restrictions as a Kubernetes `securityContext` in YAML, docs-only.

  Each restriction is shown stopping something with `ATTACK`, run in a container the task built: writing to the code directory, binding a privileged port, changing file ownership, a process count exceeding the limit. Building small reproducible images is Phase 8's `image-hygiene`; link it. Mounting the Docker socket and `--privileged` are described as dangers and never run.

---

### Task 2: Data about people

**Files:** create, in `docs/03-security/data-protection-and-operations/`: `pii-and-data-classification.md`, `audit-logging.md` and `compliance-basics.md`.

**Interfaces:**
- Consumes: Task 1's protected data (the `users` table, `encrypt_field`/`encryptField`, the Vault names and the data-key scope), Part A's `authn-authz-accounting`, Phase 2's `audit-trails-and-temporal-data` and `soft-deletes`.
- Produces: the **audit record**, which Task 5's build refers to. `audit-logging` fixes:
  - the table `audit_events`: at least the actor, the principal acted on behalf of (if any), the action, the target type and ID, the tenant, the outcome, the time, the request ID and the source address, plus the columns its tamper-evidence design needs;
  - the actor stored as a pseudonymous ID rather than an email or name, so that erasure under `compliance-basics` does not have to rewrite the audit log;
  - the retention period, stated once and used by `compliance-basics` unchanged.

- [ ] **Step 1:** Run `topiccheck <the three files>`. Expected output: three `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read:
  - Task 1's three topics;
  - Part A's `authn-authz-accounting` and `account-lifecycle-security`;
  - Phase 2's `audit-trails-and-temporal-data`, `soft-deletes` and `multi-tenancy`;
  - Phase 7's `logging-in-production` and Phase 10's `multi-region`, where they exist;
  - the scope notes in `docs/03-security/data-protection-and-operations/README.md`.
- [ ] **Step 3:** Verify everything the topics claim, and record exactly what you ran, with versions, in the report:
  - Every application snippet, and every answer's fixed code substituted into its snippet, type-checked and run.
  - Every PostgreSQL claim with `CONTAINER`.
  - Every Find-the-bug fault and fix, and every redaction or tamper-evidence defence, with `ATTACK` and the variants in Review Focus 1 and 3.
  - Every paired write with `RACE`: the audit record and its change with a failure between them, two concurrent appends to a hash chain, an erasure running while writes continue.
  - Every claim about a law, standard or guideline, against the cited article or section.
- [ ] **Step 4:** Run `topiccheck <the three files>`. Expected output: only `CHECKED`. Then run LINKCHECK. Expected output: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list:
  - every claim about a law, standard or guideline, with the document, article or section and the revision;
  - every service and library behaviour, observed (with version) or docs-only;
  - for each redaction and tamper-evidence control, the variants tried and the result of each;
  - the batch's Find-the-bug exercises by runtime, with the `ATTACK` or `RACE` evidence for each;
  - every container started and removed.
- [ ] **Step 6: Commit** with the message `docs(03-security): add PII and data classification, audit logging, compliance orientation`.

**Batch notes.**
- **`pii-and-data-classification`** owns what personal data the service holds, how it is classified, and keeping it out of places it does not belong. It covers:
  - a classification scheme of a few levels, and what each level requires (where it may be stored, who may read it, whether it may be logged, how long it is kept); an inventory of the content service's fields against it;
  - minimization as the cheapest control;
  - tokenization, pseudonymization and anonymization defined and told apart, with the reason a hash of an email is pseudonymous rather than anonymous (shown by reversing one from a candidate list, per `ATTACK`); linking re-identification risk to GDPR Recital 26 without re-teaching the law, which `compliance-basics` owns;
  - log redaction in both runtimes: allowlist logging of fields against denylist redaction, argued both ways; what leaks around redaction (exception messages, such as a PostgreSQL unique-violation error that quotes the duplicate key, observed on `CONTAINER`; headers such as `Authorization` and `Cookie`; tokens in query strings; nested and array fields).

  The log pipeline is Phase 7's `logging-in-production`; link it.
- **`audit-logging`** owns the security audit record: what to record, how to make it hard to change, and how long to keep it. It covers:
  - what to record and what not to (the fields of `audit_events`; denied attempts as well as successes; no secrets and no personal data beyond the pseudonymous actor); the actor taken from the authenticated principal, never from the request body;
  - writing the record in the same transaction as the change it records, against writing it afterwards or to a queue, with `RACE` and a failure between the two;
  - tamper resistance: a database role that can insert but not update or delete, observed on `CONTAINER`; a hash chain keyed with an HMAC key held outside the database, with what it detects and what it does not (an attacker with the key, truncation of the newest records), and anchoring the latest hash elsewhere; concurrent appends with `RACE`; write-once storage in a separate account, docs-only;
  - retention and access: how long records are kept and why, and reading the audit log as an audited action itself.

  The definitions of authentication, authorization and accounting are Part A's `authn-authz-accounting`, and history tables are Phase 2's `audit-trails-and-temporal-data`; link them.
- **`compliance-basics`** is orientation for engineers, not legal advice, and says so. It covers:
  - GDPR and the CCPA as amended by the CPRA at the level an engineer needs: personal data, controller and processor, lawful basis, the rights that become engineering work (access, erasure, portability, objection), records of processing, breach notification deadlines, each cited by article or section;
  - SOC 2 as an attestation against the Trust Services Criteria, Type I against Type II, and what it asks of engineering (controls, evidence, change management), docs-only;
  - data residency as a legal requirement, linking Phase 10's `multi-region` for the architecture;
  - erasure as engineering: finding every copy (primary, replicas, caches, search indexes, logs within retention, analytics, processors, backups), crypto-shredding with Task 1's data keys, what a soft delete does not achieve (link Phase 2's `soft-deletes`), retention that the law requires overriding erasure, and the audit log's pseudonymous actor; an erasure job run on `CONTAINER` with writes continuing (`RACE`).

---

### Task 3: Controls at the HTTP edge

**Files:** create, in `docs/03-security/data-protection-and-operations/`: `rate-limiting-as-security.md` and `security-headers.md`.

**Interfaces:**
- Consumes: Part A's `account-lifecycle-security` and `cookie-security`, Part C's `xss-backend-perspective`, `cors`, `csrf` (its host names) and `owasp-api-top-10` (API4 and API6), Task 2's `audit-logging` (what a throttled or blocked attempt records).
- Produces: nothing a later task consumes beyond the topics themselves.

- [ ] **Step 1:** Run `topiccheck <the two files>`. Expected output: two `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read:
  - Part A's `account-lifecycle-security`, `cookie-security` and `password-storage`;
  - Part C's `xss-backend-perspective`, `cors`, `csrf` and `owasp-api-top-10`;
  - Task 2's `audit-logging`;
  - Phase 10's `rate-limiting-algorithms` and `distributed-rate-limiting`, where they exist;
  - the scope notes in `docs/03-security/data-protection-and-operations/README.md`.
- [ ] **Step 3:** Verify everything the topics claim, and record exactly what you ran, with versions, in the report:
  - Every application snippet, and every answer's fixed code substituted into its snippet, type-checked and run.
  - Every browser claim with `BROWSER`, and every Find-the-bug fault and fix with `ATTACK`, through `BROWSER` where the fault is in the browser.
  - Every limit with `RACE`: a burst of concurrent requests against the limit.
  - Every claim about a standard or guideline, against the cited section.
- [ ] **Step 4:** Run `topiccheck <the two files>`. Expected output: only `CHECKED`. Then run LINKCHECK. Expected output: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list:
  - every claim about a standard or guideline, with the document, section and revision;
  - every browser behaviour, with the Chromium version and the host-name pair, or marked docs-only;
  - every library behaviour the topics use;
  - for each control, the variants tried and the result of each;
  - the batch's Find-the-bug exercises by runtime, with the `ATTACK` or `RACE` evidence for each.
- [ ] **Step 6: Commit** with the message `docs(03-security): add rate limiting as a security control, security headers`.

**Batch notes.**
- **`rate-limiting-as-security`** owns throttling as a defence against guessing and abuse. It covers:
  - the attacks it answers: online password guessing, credential stuffing from many addresses, enumeration, and abuse of flows that cost money or reach other people (reset emails, SMS);
  - what to key a limit on (account, address, address range, device, tenant) and what each misses, shown against both credential stuffing (many addresses, one account each) and spraying (one address, many accounts);
  - lockout against throttling against step-up challenges, argued both ways, with lockout as a denial of service anyone can trigger;
  - finding the client address behind a proxy: how `X-Forwarded-For` is built, why the left-most value is the client's to choose, and configuring Express's `trust proxy` and Uvicorn's or Starlette's proxy-header handling for a known number of proxies, run with spoofed headers;
  - the counter itself only as far as the control needs (an atomic increment against read-then-write, with `RACE`); algorithms and distributed coordination are Phase 10's, so link them;
  - responses: `429` and `Retry-After` per RFC 6585 and RFC 9110, and what a response reveals to the attacker.

  Enumeration resistance in sign-up, login and reset is Part A's `account-lifecycle-security`, and resource limits are Part C's `owasp-api-top-10`; link them.
- **`security-headers`** owns the response header set as a whole, and HTTPS enforcement. It covers:
  - CSP as a backend concern: a strict policy with per-response nonces or hashes against an allowlist of hosts, `object-src`, `base-uri`, `frame-ancestors`, report-only mode and reporting endpoints, and what a nonce must be (unpredictable, new on every response); observed in `BROWSER`, including an injected inline script blocked and allowed;
  - framing: `frame-ancestors` against `X-Frame-Options`, observed in `BROWSER`;
  - HSTS per RFC 6797: `max-age`, `includeSubDomains`, preload and the cost of undoing it; why the header is ignored over plain HTTP; redirecting HTTP to HTTPS and which requests a redirect cannot protect; HSTS behaviour observed in `BROWSER` if the TLS setup allows, else docs-only;
  - `Referrer-Policy`, `Permissions-Policy`, `Cross-Origin-Opener-Policy` and `Cross-Origin-Resource-Policy`, each with what it stops;
  - where headers are set (the application, a proxy, a CDN), how to keep one source of truth, and what JSON APIs need compared with pages; the same header set in both runtimes, with `helmet` configured explicitly.

  `nosniff`, content types and sanitization are Part C's `xss-backend-perspective`, and CORS headers are Part C's `cors`; link them and do not re-teach them.

---

### Task 4: Dependencies and the process that patches them

**Files:** create, in `docs/03-security/data-protection-and-operations/`: `supply-chain-security.md` and `disclosure-and-patch-cadence.md`.

**Interfaces:**
- Consumes: Task 1's `container-hardening` (what a compromised dependency can reach at runtime), Phase 11's `buy-vs-build` and Phase 8's `image-hygiene` where they exist.
- Produces: nothing a later task consumes beyond the topics themselves. `supply-chain-security` owns the tools, and `disclosure-and-patch-cadence` owns the process and its deadlines; both bear on the same decision.

- [ ] **Step 1:** Run `topiccheck <the two files>`. Expected output: two `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read:
  - Task 1's `container-hardening` and `secrets-management`;
  - Part A's `threat-modeling`;
  - Phase 8's `image-hygiene` and `ci-secrets-and-oidc`, and Phase 11's `buy-vs-build`, where they exist;
  - the scope notes in `docs/03-security/data-protection-and-operations/README.md`.
- [ ] **Step 3:** Verify everything the topics claim, and record exactly what you ran, with versions, in the report:
  - Every application snippet and configuration file, and every answer's fixed version substituted in, run in a scratch project.
  - Every npm and pip behaviour observed in a scratch project, and every attack with `ATTACK` against local indexes or registries only.
  - Every advisory-service call under `OUTWARD`, listed in the report.
  - Every claim about a standard or guideline, against the cited section.
- [ ] **Step 4:** Run `topiccheck <the two files>`. Expected output: only `CHECKED`. Then run LINKCHECK. Expected output: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list:
  - every claim about a standard or guideline, with the document, section and revision;
  - every npm, pip and tool behaviour, observed (with version) or docs-only;
  - for each control, the variants tried and the result of each;
  - the batch's Find-the-bug exercises by runtime, with the `ATTACK` evidence for each;
  - every `OUTWARD` call.
- [ ] **Step 6: Commit** with the message `docs(03-security): add supply chain security, responsible disclosure and patch cadence`.

**Batch notes.**
- **`supply-chain-security`** owns the integrity of what gets installed and finding known-vulnerable dependencies. It covers:
  - lockfiles and integrity hashes: what `package-lock.json`'s `integrity` field and pip's hash-checking mode verify, `npm ci` against `npm install`, and a tampered package failing the install, run with a local package;
  - install-time code: lifecycle scripts running on install, shown with a local package that writes a marker file, and `--ignore-scripts` with what it breaks;
  - typosquatting and dependency confusion: why a second index (`--extra-index-url`) or an unscoped internal name lets the public registry win, shown with two local indexes; the defences (one index, scopes, pinning by hash);
  - SBOMs (CycloneDX or SPDX) generated for the scratch projects, and what they are good for;
  - `npm audit` and `pip-audit` under `OUTWARD`: what they report, false positives and reachability, and how to keep them from being ignored;
  - automated updates (Dependabot, Renovate) as configuration shown in YAML, docs-only for the service; provenance and signatures (Sigstore, npm provenance, SLSA levels), docs-only except what `npm audit signatures` shows under `OUTWARD`.

  Deciding whether to adopt a dependency is Phase 11's `buy-vs-build`; link it.
- **`disclosure-and-patch-cadence`** owns receiving reports, watching for vulnerabilities, and deciding how fast to patch. It covers:
  - receiving reports: a `security.txt` per RFC 9116 served by both runtimes (its required fields, `Expires`), a disclosure policy with safe harbour, a bug bounty against a disclosure programme;
  - the identifiers and scores: CVE IDs and CNAs, CVSS v4.0 base against environmental scores, EPSS, the CISA KEV catalog, and why severity alone is a poor queue order;
  - watching: advisory feeds and SBOM matching, the cost of alert fatigue;
  - cadence: patch windows by severity and exposure, an emergency path, what merges automatically (patch versions with passing tests, against reviewing everything), and coordinated disclosure of the service's own vulnerabilities.

  The tools are `supply-chain-security`'s; link them.

---

### Task 5: Decision index, section build, verification

**Files:** `docs/decisions.md`, `docs/03-security/data-protection-and-operations/README.md`.

**Decision entries.** Each entry is one line, and the question text below is verbatim. Each entry links at least the listed topics. Follow the CLAUDE.md index rules and match the existing link-text style, which uses the topic's short title and no `Phase N —` prefix. All go under `## Security and identity`, after the existing entries.

- `**Where do secrets live, and how do they reach the process?**`: `secrets-management`, Phase 1 `configuration-and-12-factor`, Phase 8 `ci-secrets-and-oidc`
- `**What to encrypt, at which layer, and who holds the keys?**`: `encryption-and-key-management`, Phase 0 `tls-fundamentals`
- `**What may be logged, and what must never be?**`: `pii-and-data-classification`, `audit-logging`, Phase 7 `logging-in-production`
- `**How fast are dependency vulnerabilities patched, and what is merged automatically?**`: `supply-chain-security`, `disclosure-and-patch-cadence`
- `**Delete, retain or anonymize a user's data on request?**`: `compliance-basics`, `pii-and-data-classification`, `encryption-and-key-management`, Phase 2 `soft-deletes`

The last entry is a different question from the existing `Soft delete, hard delete, or move to an archive table?` entry: that one is a modeling choice, and this one is what a request under the law requires. Both stay. Existing entries that already link this section's topics (`401, 403 or 404 for this request…` links `audit-logging`; `How much account enumeration to resist…` links `rate-limiting-as-security`; `Fail at startup or at first use…` links `secrets-management`; `Soft delete, hard delete…` links `compliance-basics`) stay as they are. A Task 1–4 topic that added a decision subsection outside the eight named in Global Constraints is linked by extending the existing entry its report named, or by a new entry if none fits.

**Section build.** Use the CLAUDE.md format: four bold-labelled paragraphs, with Done when written as one paragraph like the earlier builds, and `**Result:** _Not built yet._`.
- The Build text must not give away what the build is meant to teach. State the constraints and the checkable outcomes, and let the reader find the surprises.
- Each Done-when item is phrased so that a correct build passes it: it names an outcome to observe, not one particular mechanism (Part C's first draft required a correct SSRF defence to "refuse" a request it in fact answered safely).
- Size the build to a weekend.
- Exercises lists the ten topics, and every one of them is exercised by at least one Done-when item.

**Build:** Prepare the content service to run in production. Its database credentials come from a local Vault in dev mode, users' email addresses are encrypted under keys Vault holds, and every state-changing request leaves an audit record. Add an erasure request, login throttling, the security header set, a hardened container image and a dependency pipeline. Then attack and audit it from outside, and record what got through, what stopped it, and measurements, in a note as you go.

**Done when:**
- No secret appears in the repository or its history, the image layers, `docker inspect`, the process environment or the logs, and when the service's database credential expires it keeps serving with a new one; the note records what happened to the connections that were open.
- A dump of the database shows no plaintext email address, moving an encrypted value to another row makes it unreadable, and after the key encryption key is rotated every row still decrypts; the note records how many rows had to be rewritten and why.
- After a test run that sends passwords, tokens, cookies and email addresses in bodies, headers and query strings, and provokes a database error on a duplicate email, a search of every log line finds none of them.
- Every state-changing request writes its audit record in the same transaction as the change; the application's database role cannot change or delete an audit record; a record edited directly in the database is detected.
- After an erasure request, the note lists every store that held the user's data and what happened to it there, and the audit log still holds the user's actions under a pseudonymous ID.
- Credential stuffing (many addresses, one attempt per account) and spraying (one address, many accounts) are both slowed to the configured rate, a spoofed `X-Forwarded-For` does not reset either, and a concurrent burst does not exceed it.
- Every response carries the header set, and in headless Chromium an injected inline script does not run and a page on another origin cannot frame the service.
- The container runs as a non-root user that cannot write the application's code, with a read-only root filesystem and all capabilities dropped; the note records what had to change for the service to start.
- A clean checkout installs exactly the locked versions with integrity checked, a tampered package fails the install, an SBOM is produced, and an advisory scan runs on it.
- The service serves a `security.txt` that meets RFC 9116, and the note states the patch window for each severity and which dependency updates merge without review.

- [ ] **Step 1: Run the checks and see them fail**

```bash
for q in 'Where do secrets live, and how do they reach the process' 'What to encrypt, at which layer, and who holds the keys' 'What may be logged, and what must never be' 'How fast are dependency vulnerabilities patched, and what is merged automatically' "Delete, retain or anonymize a user's data on request"; do grep -qF "$q" docs/decisions.md || echo "NO-ENTRY: $q"; done
for t in docs/03-security/data-protection-and-operations/[a-z]*.md; do grep -q "### What would change the answer" "$t" && { grep -q "$(basename $t)" docs/decisions.md || echo "UNINDEXED $(basename $t)"; }; done
grep '^- ' docs/decisions.md | grep -v '^- \*\*[^*]*?\*\* — \[' && echo BAD-ENTRY-FORMAT
awk '/^## Section build/{c=1} c' docs/03-security/data-protection-and-operations/README.md | grep -c '^\*\*\(Build\|Exercises\|Done when\|Result\):\*\*'
```

Expected output:
- 5 `NO-ENTRY` lines.
- `UNINDEXED encryption-and-key-management.md`, `UNINDEXED pii-and-data-classification.md`, `UNINDEXED supply-chain-security.md` and `UNINDEXED disclosure-and-patch-cadence.md`, plus one line for any topic that added the subsection outside the eight. `secrets-management.md`, `rate-limiting-as-security.md`, `audit-logging.md` and `compliance-basics.md` are already linked from existing entries, so they do not appear.
- No `BAD-ENTRY-FORMAT`.
- `0`.

- [ ] **Step 2:** Add the five entries, and extend existing entries for any topic Step 1 still lists. Every topic in the section that has the decision subsection must be linked from at least one entry.
- [ ] **Step 3:** Append `## Section build` to `docs/03-security/data-protection-and-operations/README.md`, as the last section after the scope notes.
- [ ] **Step 4: Verify.**
  - Re-run Step 1. Expected output: no `NO-ENTRY`, no `UNINDEXED`, no `BAD-ENTRY-FORMAT`, then `4`.
  - `topiccheck docs/03-security/data-protection-and-operations/[a-z]*.md`: only `CHECKED`.
  - `topiccheck docs/03-security/*/[a-z]*.md`: only `CHECKED` (Phase 3 complete: 37 topics).
  - BULLETCHECK: `269`, `MATCH`.
  - LINKCHECK: `CLEAN`.
  - The slug and count checks below.

```bash
find docs -name README.md -not -path 'docs/superpowers/*' -exec grep -hoP '^- \[.*\]\(\K[a-z0-9-]+\.md(?=\))' {} + | sort | uniq -d | grep . || echo UNIQUE
ls docs/03-security/data-protection-and-operations/[a-z]*.md | wc -l    # 10
ls docs/03-security/*/[a-z]*.md | wc -l    # 37
awk '/^## Section build/{c=1} c' docs/03-security/data-protection-and-operations/README.md | grep -oP '\]\(\K[a-z0-9-]+\.md' | sort -u | wc -l    # 10
```

- [ ] **Step 5: Commit** with the message `docs(03-security): decision index entries and section build for data protection and operations`.

---

## Self-Review

| Requirement (spec) | Task |
|---|---|
| 10 Data protection and operations topics, application code in both runtimes | 1, 2, 3, 4 |
| Throwaway local containers with `--rm`, `127.0.0.1` only, fake credentials; Vault in dev mode for secrets | 1, 2 (`CONTAINER`) |
| Attacks reproduced locally; nothing sent to a third-party host | 1–4 (`ATTACK`) |
| `pip-audit` and `npm audit` on scratch projects only | 4 (`OUTWARD`) |
| What can't be run here (a real cloud KMS, a real SOC 2 audit) marked unverified, resting on cited documents | 1, 2 (Global Constraints: verified behaviour) |
| Browser behaviour in headless Chromium, labelled with the version | 3 (`BROWSER`) |
| Standards and laws cited by section and revision; drafts said to be drafts | 1–4 |
| Decision index entries for the five Data protection decisions in the spec | 5 |
| Section build | 5 |
| Link and slug integrity; no new topics; no change to Phase 0–2 topics | 1–5 (BULLETCHECK, LINKCHECK, slug check) |

The spec's five decisions for this section ("Where do secrets live, and how do they reach the process?", "What to encrypt, at which layer, and who holds the keys?", "What may be logged, and what must never be?", "How fast are dependency vulnerabilities patched, and what is merged automatically?", "Delete, retain or anonymize a user's data on request?") each get an entry in Task 5. The spec's audit-trail and enumeration decisions were indexed in Part A with `audit-logging` and `rate-limiting-as-security` already linked. The scope notes were added in Part A, so no README changes before Task 5. Four Part C lessons are carried in: every exit path releases what it holds and leaks nothing, after a Node fetch held its connection on an early rejection; one value per shared fact, after one topic's body cap rejected another topic's valid bodies; numbers counted from the log, after a parity count did not match its log; and Done-when items that a correct build passes.
