# Phase 3, Part A — Foundations and Authentication: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write the first two Phase 3 sections as handbook content: Foundations (3 topics) and Authentication (9 topics), each with its section build. This part also makes the phase-wide changes: every Phase 3 scope note and the `## Security and identity` decision-index heading.

**Architecture:**
- Task 1 adds the scope notes for all of Phase 3, so Parts B–D only write topics.
- Tasks 2–6 write the 12 topics in five batches, in curriculum order.
- Task 7 adds the new decision-index heading, its entries and both section builds, then verifies the tree.

**Tech Stack:**
- The repository is Markdown only. Checks use `grep`, `awk`, `find`, `diff` and `git`.
- Application snippets are type-checked and run in the scratchpad against libraries installed there (a Python venv, an npm folder).
- Identity-provider behaviour is checked against a throwaway local Keycloak container (`CONTAINER`). Browser behaviour is checked in headless Chromium with a throwaway profile (`BROWSER`).
- Nothing touches a real identity-provider tenant, cloud account or third-party host.
- No scripts or toolchain files are added to the repository.

**Spec:** [docs/superpowers/specs/2026-12-18-phase-3-security-design.md](../specs/2026-12-18-phase-3-security-design.md). It builds on CLAUDE.md, [the decision handbook design](../specs/2026-12-16-decision-handbook-design.md), [the Phase 2 design](../specs/2026-12-16-phase-2-data-design.md) and the [Phase 2 Part D plan](2026-12-18-phase-2d-beyond-relational.md), whose checks this plan adapts.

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

**`LINKCHECK`:** extended to the Phase 3 topic files. Expected output: `CLEAN`.

```bash
{ find docs -name README.md -not -path 'docs/superpowers/*'; ls docs/decisions.md docs/01-architecture/[a-z]*.md docs/02-data/*/[a-z]*.md docs/03-security/*/[a-z]*.md 2>/dev/null; } \
| while read r; do d=$(dirname "$r"); grep -oP '\]\(\K[^)#]+(?=\))' "$r" | grep -v '^https\?:' \
| while read l; do t=$(realpath -m --relative-to=. "$d/$l"); [ -e "$t" ] \
|| grep -qF "]($(basename "$t"))" "$(dirname "$t")/README.md" 2>/dev/null \
|| echo "BROKEN $r -> $l"; done; done | grep . || echo CLEAN
```

**`topiccheck FILES…`:** the Part D check with three changes:
- It expects `phase: 03-security`.
- `threat-modeling.md` may have no code block: its smallest example is a worked STRIDE table. Every other topic needs Python and TypeScript, or a database or policy language block (`sql`, `json`).
- It still flags a topic that has only one of the two runtimes.

Expected output: `CHECKED` and nothing else.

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
  py=$(grep -c '^```python' "$f"); ts=$(grep -cE '^```(typescript|ts|javascript|js)' "$f"); db=$(grep -cE '^```(sql|json)' "$f")
  [ "$(basename "$f")" = threat-modeling.md ] || { [ $db -gt 0 ] || { [ $py -gt 0 ] && [ $ts -gt 0 ]; }; } || echo "NO-SNIPPET $f"
  { [ $py -gt 0 ] && [ $ts -eq 0 ]; } && echo "PY-ONLY $f"
  { [ $ts -gt 0 ] && [ $py -eq 0 ]; } && echo "TS-ONLY $f"
  [ $(wc -l < "$f") -le 370 ] || echo "TOO-LONG $f"
  awk '/^## Sources/{s=1} s' "$f" | grep -q 'https\?://' || echo "NO-SOURCES $f"
done; echo CHECKED; }
```

**`ATTACK`:** how a security claim about code is verified.
- An attack, or a fault that an attack exploits, is reproduced against a local target the task started: a server bound to `127.0.0.1`, or the code called directly.
- The report records the request or input that succeeded against the faulty code, and the same request failing against the fixed code.
- Nothing is sent to a third-party host. No port scan, brute force or payload goes anywhere but the task's own local target.
- A claim that cannot be reproduced this way is docs-only and goes in **Open questions / to verify** with the document it rests on.

**`CONTAINER`:** how identity-provider behaviour is verified.

Where to run:
- Run a throwaway local Docker container named `lb3a-<task>-<service>`, started with `--rm`.
- Publish ports on `127.0.0.1` only (`-p 127.0.0.1::<port>`).
- Give it no volume outside the scratchpad.

What to use:
- Keycloak, `quay.io/keycloak/keycloak:<pinned tag>`, in development mode. Record the tag, the digest (`docker image inspect --format '{{index .RepoDigests 0}}'`) and the version it reports.
- Admin and user credentials are throwaway values made up for the container and never reused.
- Use it only in the topics that need it.

Hosted identity providers:
- Auth0, Clerk, Cognito, Okta, Entra ID and the like are never signed up for, called or logged into. Claims about them are docs-only and cite the vendor's documentation with the date read.
- Never read `~/.aws` or any other credential store, and never run a cloud CLI.

Cleanup:
- Stop and remove the task's containers when the task ends.
- Never stop, remove or prune any container, image or volume the task did not create. The Docker host also holds the owner's other containers and images.
- If a pull fails or a service won't start, mark the affected claims docs-only in **Open questions / to verify**, and say so in the report.

**`BROWSER`:** how browser behaviour is verified (cookie attributes, `SameSite`, cookie prefixes, what JavaScript can read, WebAuthn).
- Use headless Chromium driven by Playwright from the scratchpad.
- Always launch with a fresh temporary profile directory inside the scratchpad. Never use, read or copy the owner's browser profiles, cookies or saved passwords.
- Point the browser only at local servers the task started. To test cross-site behaviour, use two local host names that resolve to `127.0.0.1` (for example `localhost` and `127.0.0.1`, or `*.localhost` names), and say which the topic used.
- A result is written as "in headless Chromium <version>". Behaviour in other browsers is docs-only.

## Global Constraints

- **Docs only.** No `package.json`, `pyproject.toml`, lockfile, `Makefile`, `docker-compose.yml` or script file goes in the repository.
- **Frontmatter.** Every topic follows the CLAUDE.md template:
  - `phase: 03-security`
  - `section: foundations` or `section: authentication`
  - `status: learning`
  - `updated:` the date the topic is written
- **Status.** `status: learning`, never `practiced`.
- **What would change the answer.** This is the last item in `## Tradeoffs & when it's wrong`.
  - It has 3–6 bullets.
  - Each bullet states a fact about the reader's system and the direction it points.
  - A bullet that points the same way whichever way the fact goes is not allowed.
  - Include the subsection only when the topic bears on a decision.
- **Find the bug.** `### Find the bug` is last inside `## Smallest example`, and appears only where a realistic implementation carries a subtle fault.
  - The snippet has no comment, name or heading that points at the fault.
  - The prose before it, anywhere in the topic, does not explain the fault's mechanism.
  - It has exactly one intended fault, also when checked against the topic's own stated rules.
  - It is followed by one `<details><summary>Answer</summary>` block that names the fault, explains why it is wrong, and shows the fix.
  - The fixed code works when substituted into the snippet.
  - The fault is reproduced with `ATTACK`, and the fix is shown to stop it.
- **Find-the-bug balance.** Within each batch, at least as many exercises are in TypeScript as in Python. Across Part A, at least two exercises are in Python.
- **Snippets.** Application code comes in both Python and TypeScript, and the two versions do the same thing, including any test with its assertion. HTTP code uses FastAPI and Express, as Phases 1 and 2 did. Default libraries, unless a topic needs another (name it in the report):
  - hashing: `argon2-cffi` and `bcrypt`; `@node-rs/argon2` or `argon2`, and `bcrypt`
  - tokens: `PyJWT`; `jose`
  - OAuth and OIDC clients: `Authlib`; `openid-client`
  - TOTP: `pyotp`; `otplib`
  - WebAuthn: `webauthn` (py_webauthn); `@simplewebauthn/server`
- **No real secrets.** No private key, password hash of a real password, API key or token that looks real goes in a doc. Snippets generate keys or read them from configuration. Example values are visibly fake (`example-only-…`). Keys generated during verification stay in the scratchpad.
- **No hand-rolled cryptography.** Snippets use vetted libraries. Where a topic shows why a home-made scheme fails, the snippet is labelled as the wrong approach in the prose after it, never offered as a pattern.
- **Verified libraries.** Snippets are type-checked (`mypy --strict`, `tsc --strict`) and run against the versions installed in the scratchpad. The report names each library and its installed version. An API or behaviour not checked this way, including one named only in prose, goes in **Open questions / to verify**.
- **Verified protocol behaviour.** Every claim about what Keycloak, a browser or a library does is checked with `CONTAINER`, `BROWSER` or a run, or is docs-only and flagged. A behaviour seen on Keycloak is written as "on Keycloak <version>", and is not presented as what every identity provider does.
- **Standards, cited precisely.** A claim about a standard or guideline cites the document and section, and the revision read: the RFC number, the draft number for OAuth 2.1, the NIST SP 800-63B revision, the OWASP cheat sheet with the date read. A claim about a draft says it is a draft. Recommended parameters (Argon2id memory and iterations, bcrypt cost, token lifetimes) are quoted from their source, not from memory.
- **Observed numbers.** Every timing or count matches an observed run, and the code shown is the code that produced it. Hash timings state the machine (CPU model, core count), the library version and the parameters. Nothing is presented as universal.
- **One meaning per term.** "Authentication", "authorization", "accounting", "session", "token", "credential", "factor" and "identity provider" have one meaning across the part. `authn-authz-accounting` owns the first three. Before writing, read the neighbouring topics already written and use their definitions.
- **Argue both sides before recommending.** `## Tradeoffs` makes the strongest case for each option before any recommendation: for JWTs as well as sessions, for building login as well as buying it. No tool or pattern is endorsed without its operating cost and failure modes.
- **Version-specific claims.** Library APIs, library and browser defaults, Keycloak settings, and features that arrived in a given version go in **Open questions / to verify** unless they were checked this session.
- **Tool-heavy rule.** `identity-providers` is tool-heavy (CLAUDE.md lists identity providers). It is written as how to choose: the properties that actually differ, the questions that decide, and the named vendors as current examples.
- **Cross-link, don't duplicate.** A concept owned by another topic gets a link and at most one sentence. Ownership follows the bullets, the scope notes and the batch notes below.
- **Sources.** Prefer primary sources:
  - RFC 6749 (OAuth 2.0), the OAuth 2.1 draft, RFC 7636 (PKCE), RFC 8628 (device authorization), RFC 9700 (OAuth 2.0 security best current practice), RFC 6819;
  - RFC 7519 (JWT), RFC 7515 (JWS), RFC 7517 (JWK), RFC 8725 (JWT best current practices);
  - OpenID Connect Core 1.0 and Discovery 1.0;
  - RFC 6265 and the current RFC 6265bis draft (cookies);
  - RFC 9106 (Argon2), RFC 6238 (TOTP), RFC 4226 (HOTP), W3C Web Authentication;
  - NIST SP 800-63B;
  - the OWASP cheat sheets (password storage, session management, authentication, forgot password, JWT), the OWASP ASVS;
  - Shostack, *Threat Modeling: Designing for Security*, and Microsoft's STRIDE documentation;
  - Saltzer and Schroeder, "The Protection of Information in Computer Systems".

  Use blog posts only when no primary source covers the point.
- **Length.** Roughly 180–300 lines per topic, with a hard ceiling of 370 lines. Aim for at most 330, so that review fixes have room. Prose is plain and specific. Open questions holds no padding, and "checked" notes take one line per item.
- **README order.** A folder README goes: topic list, then `>` scope notes, then the build last. Cross-phase scope-note links read `Phase N — <bullet or short form>`; same-phase links drop the prefix.
- **No new list items.** No new `- ` items in the root README, and no new `- [` items in any folder README.

## Review Focus

1. **Advice repeated from memory or out of date.** Security guidance changes, and an old rule stated confidently is the most likely harm here. Reviewers check each of these against the cited source and its revision:
   - password rules (composition rules, periodic rotation, breached-password checks) against NIST SP 800-63B;
   - recommended Argon2id and bcrypt parameters, and bcrypt's input length limit;
   - the status of the implicit and password grants, and when PKCE is required, against RFC 9700 and the OAuth 2.1 draft;
   - JWT validation rules against RFC 8725;
   - browser cookie behaviour (`SameSite` defaults, third-party cookie restrictions, cookie prefixes).
2. **Fixes that are not safe.** Every Find-the-bug fault is an attack reproduced with `ATTACK`, and the fix is shown to stop it. Reviewers also check that the fix does not open a second hole, such as a fix for `alg` confusion that accepts `none`, or a reset-token fix that leaks timing.
3. **Browser and identity-provider claims presented as universal.** A behaviour seen in headless Chromium or on Keycloak names that product and version. A claim about Safari, Firefox or a hosted identity provider rests on a cited document.
4. **Duplication and contradiction across topics.** The likely places are:
   - `sessions-vs-jwts`, `jwt-correctly` and `refresh-tokens` (revocation, lifetimes, storage);
   - `cookie-security` against Part C's `csrf` and `xss-backend-perspective`, and Part D's `security-headers`;
   - `authn-authz-accounting` against Part D's `audit-logging` and Part B's `broken-object-level-authorization`;
   - `oauth-and-oidc` against `identity-providers`;
   - `mfa-and-passkeys` against `account-lifecycle-security` (recovery);
   - `security-principles` against Phase 7 `degraded-modes`.

   Each concept has one owner, and a term means the same thing everywhere.
5. **Decisions the reader's system actually turns on.** Decision bullets name facts about the reader's system: browser or native client, one domain or several, a need to revoke within seconds, regulated data, the team's capacity to run an identity service. Bullets that list factors without a direction are rejected.

---

### Task 1: Scope notes for all of Phase 3

**Files:**
- the five `docs/03-security/*/README.md`
- `docs/00-mental-models/README.md`
- `docs/05-api-design/README.md`
- `docs/07-reliability-and-operations/README.md`
- `docs/08-infrastructure-and-delivery/README.md`
- `docs/10-scaling/README.md`
- `docs/11-advanced/README.md`

**Overlap boundaries.** Each pair gets a `>` scope note on both sides, in the CLAUDE.md format: name the local slug in backticks and link the other topic. A pair inside one README gets one note. The eight pairs already noted on both sides (`mass-assignment`, `injection`, `enforcement-points` twice, `rate-limiting-as-security`, `secrets-management`, `compliance-basics` and `audit-logging` with their Phase 1, 2 and 10 partners) are not touched.

Section abbreviations: F = foundations, AU = authentication, AZ = authorization, AV = application-vulnerabilities, DP = data-protection-and-operations.

| Phase 3 topic | Partner | Boundary |
|---|---|---|
| `security-principles` (F) | Phase 7 `degraded-modes` | Phase 3: fail-closed as a security default, and where it must hold. Phase 7: designing partial operation and fallbacks |
| `sessions-vs-jwts` (AU) | Phase 10 `session-storage` | Phase 3: the security tradeoff (revocation, theft, where authentication state lives). Phase 10: storing session state across instances, and sticky sessions |
| `identity-providers` (AU) | Phase 11 `buy-vs-build` | Phase 3: what to delegate for identity and what stays yours. Phase 11: evaluating vendors in general |
| `service-to-service-auth` (AZ) | Phase 0 `tls-fundamentals` | Phase 0: the TLS handshake and how mTLS works. Phase 3: choosing how services prove who they are |
| `service-to-service-auth` (AZ) | Phase 8 `load-balancers-and-proxies` | Phase 3: workload identity and authentication between services. Phase 8: the service mesh as infrastructure that can carry it |
| `broken-object-level-authorization` (AZ) | Phase 0 `identifier-strategies` | Phase 0: the enumeration risk of each ID scheme. Phase 3: why an unguessable ID is no substitute for an ownership check |
| `enforcement-points` (AZ) | Phase 5 `api-gateways` | Phase 3: where authorization must be enforced. Phase 5: what a gateway can offload (authentication, coarse checks) |
| `owasp-api-top-10` (AV) | Phase 5 `graphql-in-production` | Phase 3: unrestricted resource consumption as a vulnerability class. Phase 5: GraphQL depth and complexity limits |
| `ssrf` (AV) | Phase 5 `sending-webhooks` | Phase 3: making any server-side fetch of a user-supplied URL safe. Phase 5: webhook delivery (signing, retries, ordering) |
| `ssrf` (AV) | Phase 8 `cloud-networking` | Phase 3: allowlists and DNS rebinding in the application. Phase 8: egress control in the network |
| `timing-attacks` (AV) | Phase 5 `receiving-webhooks` | Phase 3: constant-time comparison. Phase 5: verifying a webhook end to end |
| `path-traversal-and-uploads` (AV) | Phase 5 `file-uploads-and-downloads` | Phase 3: attacks through file names, archives and content. Phase 5: the upload and download API |
| `insecure-deserialization` (AV) | Phase 0 `serialization-formats` | Phase 0: formats and compatibility. Phase 3: formats whose loading runs code or changes prototypes |
| `pii-and-data-classification` (DP) | Phase 7 `logging-in-production` | Phase 3: what must never be logged, and redaction. Phase 7: the log pipeline, levels, sampling and cost |
| `audit-logging` (DP) | Phase 7 `logging-in-production` | Phase 3: the security audit log. Phase 7: operational logs |
| `secrets-management` (DP) | Phase 8 `ci-secrets-and-oidc` | Phase 3: where application secrets live and how they reach the running process. Phase 8: secrets in CI, and OIDC federation for pipelines |
| `encryption-and-key-management` (DP) | Phase 0 `tls-fundamentals` | Phase 0: how TLS works. Phase 3: which layers to encrypt and who holds the keys |
| `supply-chain-security` (DP) | Phase 11 `buy-vs-build` | Phase 3: the integrity and vulnerabilities of dependencies. Phase 11: deciding whether to adopt one |
| `container-hardening` (DP) | Phase 8 `image-hygiene` | Phase 3: runtime restrictions as a security control (non-root, read-only filesystem, dropped capabilities). Phase 8: building small, reproducible images |
| `compliance-basics` (DP) | Phase 10 `multi-region` | Phase 3: data residency as a legal requirement. Phase 10: the architecture that serves it |
| `cookie-security` (AU) | same phase: `csrf` (AV) | Cookie security: the attributes and their scoping. CSRF: the attack and its defences, of which `SameSite` is one |
| `jwt-correctly` (AU) | same phase: `service-to-service-auth` (AZ) | JWT correctly: issuing and validating JWTs. Service-to-service auth: choosing signed JWTs among the ways services authenticate |
| `authn-authz-accounting` (F) | same phase: `audit-logging` (DP) | The definitions, and where each happens in a request. Audit logging: designing the record itself |
| `account-lifecycle-security` (AU) | same phase: `rate-limiting-as-security` (DP) | Account lifecycle: enumeration resistance in sign-up, login and reset. Rate limiting: throttling guessing and credential stuffing |
| `xss-backend-perspective` (AV) | same phase: `security-headers` (DP) | XSS: content types, the sanitization boundary and `nosniff`. Security headers: the header set as a whole, including CSP and HSTS |
| `sessions-vs-jwts` (AU) | same README: `refresh-tokens` | The choice between them. Refresh tokens: rotation, reuse detection and revocation |
| `oauth-and-oidc` (AU) | same README: `identity-providers` | The protocols and flows. Identity providers: choosing who runs them |
| `mfa-and-passkeys` (AU) | same README: `account-lifecycle-security` | Second factors, and recovery codes for them. Account lifecycle: verification, reset and session invalidation |
| `authorization-models` (AZ) | same README: `policy-engines` | The models and their expressiveness. Policy engines: products that evaluate them |
| `csrf` (AV) | same README: `cors` | CSRF: forged state-changing requests. CORS: what a browser lets another origin read, and why it is no CSRF defence |
| `supply-chain-security` (DP) | same README: `disclosure-and-patch-cadence` | Supply chain: dependency integrity and scanning. Disclosure and patch cadence: the process that responds |

- [ ] **Step 1: Run the checks and see them fail**

```bash
p(){ grep -q "^>.*$2" docs/$1/README.md || echo "MISSING $1 -> $2"; }
F=03-security/foundations; AU=03-security/authentication; AZ=03-security/authorization
AV=03-security/application-vulnerabilities; DP=03-security/data-protection-and-operations
p $F 'security-principles.md`.*degraded-modes'; p 07-reliability-and-operations '`degraded-modes.md`.*security-principles'
p $AU 'sessions-vs-jwts.md`.*session-storage'; p 10-scaling '`session-storage.md`.*sessions-vs-jwts'
p $AU 'identity-providers.md`.*buy-vs-build'; p 11-advanced '`buy-vs-build.md`.*identity-providers'
p $AZ 'service-to-service-auth.md`.*tls-fundamentals'; p 00-mental-models '`tls-fundamentals.md`.*service-to-service-auth'
p $AZ 'service-to-service-auth.md`.*load-balancers-and-proxies'; p 08-infrastructure-and-delivery '`load-balancers-and-proxies.md`.*service-to-service-auth'
p $AZ 'broken-object-level-authorization.md`.*identifier-strategies'; p 00-mental-models '`identifier-strategies.md`.*broken-object-level-authorization'
p $AZ 'enforcement-points.md`.*api-gateways'; p 05-api-design '`api-gateways.md`.*enforcement-points'
p $AV 'owasp-api-top-10.md`.*graphql-in-production'; p 05-api-design '`graphql-in-production.md`.*owasp-api-top-10'
p $AV 'ssrf.md`.*sending-webhooks'; p 05-api-design '`sending-webhooks.md`.*ssrf'
p $AV 'ssrf.md`.*cloud-networking'; p 08-infrastructure-and-delivery '`cloud-networking.md`.*ssrf'
p $AV 'timing-attacks.md`.*receiving-webhooks'; p 05-api-design '`receiving-webhooks.md`.*timing-attacks'
p $AV 'path-traversal-and-uploads.md`.*file-uploads-and-downloads'; p 05-api-design '`file-uploads-and-downloads.md`.*path-traversal-and-uploads'
p $AV 'insecure-deserialization.md`.*serialization-formats'; p 00-mental-models '`serialization-formats.md`.*insecure-deserialization'
p $DP 'pii-and-data-classification.md`.*logging-in-production'; p 07-reliability-and-operations '`logging-in-production.md`.*pii-and-data-classification'
p $DP 'audit-logging.md`.*logging-in-production'; p 07-reliability-and-operations '`logging-in-production.md`.*audit-logging'
p $DP 'secrets-management.md`.*ci-secrets-and-oidc'; p 08-infrastructure-and-delivery '`ci-secrets-and-oidc.md`.*secrets-management'
p $DP 'encryption-and-key-management.md`.*tls-fundamentals'; p 00-mental-models '`tls-fundamentals.md`.*encryption-and-key-management'
p $DP 'supply-chain-security.md`.*buy-vs-build'; p 11-advanced '`buy-vs-build.md`.*supply-chain-security'
p $DP 'container-hardening.md`.*image-hygiene'; p 08-infrastructure-and-delivery '`image-hygiene.md`.*container-hardening'
p $DP 'compliance-basics.md`.*multi-region'; p 10-scaling '`multi-region.md`.*compliance-basics'
p $AU 'cookie-security.md`.*csrf'; p $AV '`csrf.md`.*cookie-security'
p $AU 'jwt-correctly.md`.*service-to-service-auth'; p $AZ '`service-to-service-auth.md`.*jwt-correctly'
p $F 'authn-authz-accounting.md`.*audit-logging'; p $DP '`audit-logging.md`.*authn-authz-accounting'
p $AU 'account-lifecycle-security.md`.*rate-limiting-as-security'; p $DP '`rate-limiting-as-security.md`.*account-lifecycle-security'
p $AV 'xss-backend-perspective.md`.*security-headers'; p $DP '`security-headers.md`.*xss-backend-perspective'
p $AU 'sessions-vs-jwts.md`.*refresh-tokens'
p $AU 'oauth-and-oidc.md`.*identity-providers'
p $AU 'mfa-and-passkeys.md`.*account-lifecycle-security'
p $AZ 'authorization-models.md`.*policy-engines'
p $AV 'csrf.md`.*cors'
p $DP 'supply-chain-security.md`.*disclosure-and-patch-cadence'
echo DONE
```

Expected output: 56 `MISSING` lines, then `DONE`. A note's first line must name both slugs, the local one in backticks and the partner in its link, so that these patterns match. Where two notes in one README share a local slug (`tls-fundamentals`, `logging-in-production`, `buy-vs-build`, `service-to-service-auth`, `ssrf`, `sessions-vs-jwts`, `csrf`, `supply-chain-security`), they are two separate notes.

- [ ] **Step 2: Add the scope notes.** In each README, put new notes after the existing scope notes and above any `## Chapter build` or `## Section build` (Phase 0 has a chapter build).
- [ ] **Step 3: Verify.** Re-run Step 1: the output is only `DONE`. BULLETCHECK: `269`, `MATCH`. LINKCHECK: `CLEAN`.
- [ ] **Step 4: Commit** with the message `docs(03-security): scope notes for Phase 3`.

---

### Tasks 2–6: Topic batches

Each batch task has the same steps. The topics and the notes specific to each batch follow the steps.

- [ ] **Step 1:** Run `topiccheck <batch files>`. Expected output: one `MISSING` per file, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read:
  - the topics in this part that are already written;
  - the scope notes in this section's README;
  - every topic the batch notes name, where it exists.

  That keeps each concept with a single owner, keeps terms consistent, and makes links go both ways.
- [ ] **Step 3:** Verify everything the topics claim, and record exactly what you ran, with versions, in the report:
  - Every application snippet, and every answer's fixed code substituted into its snippet, type-checked and run.
  - Every Find-the-bug fault and fix, with `ATTACK`.
  - Every identity-provider claim with `CONTAINER`, every browser claim with `BROWSER`, or flagged docs-only.
  - Every claim about a standard, against the cited section.
- [ ] **Step 4:** Run `topiccheck <batch files>`. Expected output: only `CHECKED`. Then run LINKCHECK. Expected output: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list:
  - every claim about a standard or guideline, with the document, section and revision;
  - every recommended parameter or lifetime, with its source;
  - every browser or Keycloak behaviour, and whether it was observed (and where) or is docs-only;
  - every library behaviour the topics use;
  - the batch's Find-the-bug exercises by runtime, with the `ATTACK` evidence for each;
  - every container and browser profile started and removed.
- [ ] **Step 6: Commit** with the message `docs(03-security): add <short list of topics>`.

**Task 2: Foundations.** `foundations/`: `threat-modeling`, `security-principles`, `authn-authz-accounting`.
- **`threat-modeling`** covers:
  - assets, actors and trust boundaries, drawn as a data-flow diagram in text;
  - STRIDE applied per element and per boundary crossing;
  - ranking threats by likelihood and impact, and deciding what to accept;
  - thinking like an attacker: abuse cases next to use cases;
  - when to threat-model (at design time, and when a boundary changes) and how small it can be.

  Its smallest example is a worked STRIDE table for a small content service: articles, authors, an admin role, an image upload, a third-party login. It may have no code. It does not teach the vulnerabilities themselves; it links Part C's topics for them.
- **`security-principles`** covers defence in depth, least privilege, fail-closed and secure defaults, with Saltzer and Schroeder as the source. Each principle comes with a concrete backend example and the cost it imposes. Fail-closed is shown in code in both runtimes: what happens when the authorization check itself errors or its dependency times out. Designing degraded operation in general is Phase 7 `degraded-modes`; link it and say where security forbids failing open.
- **`authn-authz-accounting`** owns the three definitions and where each happens in a request's path. It covers:
  - 401 against 403, and 404 to hide existence;
  - the `WWW-Authenticate` header;
  - the principal as a value passed into the service layer, not re-read from the request deep inside it;
  - what accounting records, in one paragraph that links Part D's `audit-logging` for the design.

  Object-level checks are Part B's `broken-object-level-authorization`, and where checks live is Part B's `enforcement-points`; link both.

**Task 3: Credentials and sessions.** `authentication/`: `password-storage`, `sessions-vs-jwts`, `cookie-security`.
- **`password-storage`** covers:
  - why fast hashes fail, salting, and what a pepper adds and costs;
  - Argon2id and bcrypt, their parameters, bcrypt's input length limit, and choosing a work factor by measurement on the target machine;
  - rehashing on login when parameters change;
  - NIST SP 800-63B's rules on composition, rotation and breached-password checks.

  Measure hash time at two or more parameter settings, and state the setup. A breached-password check that calls a third-party service is described from its documentation and not called.
- **`sessions-vs-jwts`** owns the choice between a server-side session referenced by a cookie and a self-contained token. It covers:
  - what "stateless" really saves, and what revocation then costs (a denylist, short lifetimes, or a session lookup after all);
  - token size, and what a token leaks to anyone who can read it;
  - where each fits: browser on one site, several first-party sites, native clients, third-party API clients.

  The strongest case for each is argued. Storage across instances is Phase 10 `session-storage`; JWT validation is `jwt-correctly`; rotation is `refresh-tokens`. Revoking a session and seeing the next request rejected is shown for the session side; the JWT side shows a revoked token still accepted until expiry, unless a check is added.
- **`cookie-security`** covers `HttpOnly`, `Secure`, `SameSite` (`Strict`, `Lax`, `None`), `Domain` and `Path` scoping, `Max-Age` and `Expires`, and the `__Host-` and `__Secure-` prefixes. It covers what a subdomain can do to a parent domain's cookies. Every browser behaviour claimed is checked with `BROWSER` or flagged. CSRF itself is Part C's `csrf`; this topic states only what `SameSite` does and does not stop, and links it.

**Task 4: Tokens.** `authentication/`: `jwt-correctly`, `refresh-tokens`.
- **`jwt-correctly`** covers:
  - JWS structure, and signing against encryption (JWE);
  - HMAC against RSA, ECDSA and EdDSA, and who must hold which key;
  - `alg` confusion and `alg: none`, and pinning the accepted algorithms;
  - claims validation: `exp`, `nbf`, `iat`, `iss`, `aud`, clock skew, and `typ`;
  - key rotation through a JWKS endpoint, `kid` lookup, cache lifetime, and what happens when the issuer rotates before a verifier refreshes.

  Reproduce at least one validation fault with `ATTACK`. Use a local JWKS served from the scratchpad or Keycloak's.
- **`refresh-tokens`** covers:
  - why access tokens are short and refresh tokens exist;
  - rotation, reuse detection and token families: a reused refresh token revokes the family;
  - the race between two legitimate tabs refreshing at once, and the grace window that trades against reuse detection;
  - storage on the server (hashed, like passwords or not, and why);
  - revocation on logout and on password change.

  Reproduce reuse detection and the concurrent-refresh race in both runtimes, with the interleaving stated. Lifetimes quoted from a source are cited; the topic recommends no lifetime without saying what it depends on.

**Task 5: Delegated identity.** `authentication/`: `oauth-and-oidc`, `identity-providers`.
- **`oauth-and-oidc`** covers:
  - OAuth as delegated authorization and OIDC as the identity layer on top, with the ID token against the access token;
  - authorization code with PKCE, step by step, with `state` and `nonce`;
  - client credentials for machine clients, and the device authorization grant;
  - what OAuth 2.1 removes (implicit, password grant) and its status as a draft;
  - the redirect URI rules, and why exact matching matters.

  Run the code flow with PKCE, client credentials and the device flow against Keycloak with `CONTAINER`, in both runtimes where the client library supports it. Reproduce one flow fault, such as a missing `state` check or a loose redirect URI, with `ATTACK`.
- **`identity-providers`** is tool-heavy. It covers how to choose: what is delegated (credential storage, MFA, account recovery, federation, the login UI), what stays yours (authorization, your user model, the link between the provider's subject and your user, data export), lock-in and migration (password hashes you can or can't export), cost drivers named without prices, and running your own (Keycloak) against a hosted service (Auth0, Clerk, Cognito). Show the mapping from the provider's `sub` to a local user in both runtimes, against Keycloak. Hosted vendors are docs-only. Vendor evaluation in general is Phase 11 `buy-vs-build`.

**Task 6: Second factors and the account lifecycle.** `authentication/`: `mfa-and-passkeys`, `account-lifecycle-security`.
- **`mfa-and-passkeys`** covers:
  - factor types, and why SMS is the weakest common one;
  - TOTP: the shared secret, the time step, the allowed drift window, replay within a step;
  - WebAuthn and passkeys: registration and authentication ceremonies, origin binding as phishing resistance, synced against device-bound passkeys;
  - recovery codes: single use, stored hashed.

  Check TOTP against the RFC 6238 test vectors in both runtimes. Run a WebAuthn registration and login with a virtual authenticator in `BROWSER` if it can be done; otherwise the ceremony claims are docs-only. Hardware-key behaviour is docs-only.
- **`account-lifecycle-security`** covers:
  - email verification;
  - password reset: token entropy, single use, expiry, stored hashed, and invalidating other sessions on reset;
  - enumeration resistance in sign-up, login and reset (identical responses and timing), and its cost to the user experience;
  - session invalidation on password change, MFA change and account deletion.

  Measure the timing difference between an existing and a non-existing account in a naive reset handler and in a fixed one, and state the setup. Throttling is Part D's `rate-limiting-as-security`; link it. Email sending is a port the snippet calls, not a real mail service.

---

### Task 7: Decision index, section builds, verification

**Files:** `CLAUDE.md`, `docs/decisions.md`, `docs/03-security/foundations/README.md`, `docs/03-security/authentication/README.md`.

**Heading.** Add `## Security and identity` to `docs/decisions.md`, after `## Data stores and modeling` and before `## Concurrency and runtimes`. In CLAUDE.md's "Decision index" section, add "Security and identity" to the list of theme headings, after "Data stores and modeling". Make no other change to CLAUDE.md. Existing entries filed under other headings stay where they are.

**Decision entries.** Each entry is one line, and the question text below is verbatim. Each entry links at least the listed topics. Follow the CLAUDE.md index rules and match the existing link-text style, which has no `Phase N —` prefix. All go under `## Security and identity`.

- `**Which threats are worth designing against, and where are the trust boundaries?**`: `threat-modeling`, `security-principles`
- `**Fail open or fail closed when a security dependency is down?**`: `security-principles`, Phase 7 `degraded-modes`
- `**401, 403 or 404 for this request, and what goes in the audit trail?**`: `authn-authz-accounting`, Part B `broken-object-level-authorization`, Part D `audit-logging`
- `**Which password hash, and with what cost settings?**`: `password-storage`
- `**Session cookies or JWTs for this login?**`: `sessions-vs-jwts`, `cookie-security`, `refresh-tokens`, Phase 10 `session-storage`
- `**Where does the browser keep the credential: an HttpOnly cookie, or storage JavaScript can read?**`: `cookie-security`, `sessions-vs-jwts`, Part C `csrf`, Part C `xss-backend-perspective`
- `**Symmetric or asymmetric signing for these tokens?**`: `jwt-correctly`, Part B `service-to-service-auth`
- `**How long do access and refresh tokens live, and how is a stolen one stopped?**`: `refresh-tokens`, `jwt-correctly`, `sessions-vs-jwts`
- `**Which OAuth flow fits this client?**`: `oauth-and-oidc`, `identity-providers`
- `**Build login in-house, or delegate it to an identity provider?**`: `identity-providers`, `oauth-and-oidc`, `password-storage`, `mfa-and-passkeys`, Phase 11 `buy-vs-build`
- `**Which second factors, and how does an account recover without them?**`: `mfa-and-passkeys`, `account-lifecycle-security`
- `**How much account enumeration to resist, at what cost to sign-up and reset?**`: `account-lifecycle-security`, Part D `rate-limiting-as-security`

**Section builds.** Use the CLAUDE.md format: four bold-labelled paragraphs, with Done when written as one paragraph like the earlier builds, and `**Result:** _Not built yet._`.
- The Build text must not give away what the build is meant to teach. State the constraints and the checkable outcomes, and let the reader find the surprises.
- Size each build to an evening or a weekend.
- Exercises lists only topics that at least one Done-when item exercises.

- **Foundations.** Threat-model the content service from the Phase 2 builds, then harden one path.

  **Done when:**
  - A data-flow diagram marks every trust boundary, and a STRIDE table lists at least one threat per boundary crossing, each marked mitigated, accepted (with the reason) or open.
  - One threat from the table is attempted against the running service before and after its mitigation, and both results are recorded.
  - The authorization dependency is made to fail (stopped, or made to time out), and every protected route is shown to deny rather than allow.
  - Each protected route returns 401 or 403 (or 404 where existence is hidden) as the note says it should, checked by a test, and each denial leaves a record of who, what and when.
- **Authentication.** Add login to the content service: password accounts, plus sign-in through a local identity provider.

  **Done when:**
  - The password hash's parameters were chosen by measuring hash time on the machine that runs the service, and raising them later rehashes an existing user's password at their next login.
  - Revoking a session or a token is followed by the next request being rejected, and the delay between them is measured.
  - A refresh token used twice ends the whole token family, and two tabs refreshing at the same moment do not log the user out.
  - Sign-in through Keycloak uses the authorization code flow with PKCE, and a callback with a wrong `state` or a missing code verifier is rejected.
  - A user can enrol TOTP, sign in with it, and recover with a single-use recovery code that fails on its second use.
  - The password-reset endpoint's responses for an existing and a non-existing email are compared, by body, status and timing over many requests, and the note records the difference before and after hardening.

- [ ] **Step 1: Run the checks and see them fail**

```bash
grep -c '^## Security and identity$' docs/decisions.md
grep -c 'Security and identity' CLAUDE.md
for q in 'Which threats are worth designing against' 'Fail open or fail closed when a security dependency is down' '401, 403 or 404 for this request' 'Which password hash, and with what cost settings' 'Session cookies or JWTs for this login' 'Where does the browser keep the credential' 'Symmetric or asymmetric signing for these tokens' 'How long do access and refresh tokens live' 'Which OAuth flow fits this client' 'Build login in-house, or delegate it to an identity provider' 'Which second factors, and how does an account recover' 'How much account enumeration to resist'; do grep -qF "$q" docs/decisions.md || echo "NO-ENTRY: $q"; done
for t in docs/03-security/foundations/[a-z]*.md docs/03-security/authentication/[a-z]*.md; do grep -q "### What would change the answer" "$t" && { grep -q "$(basename $t)" docs/decisions.md || echo "UNINDEXED $(basename $t)"; }; done
grep '^- ' docs/decisions.md | grep -v '^- \*\*[^*]*?\*\* — \[' && echo BAD-ENTRY-FORMAT
for s in foundations authentication; do awk '/^## Section build/{c=1} c' docs/03-security/$s/README.md | grep -c '^\*\*\(Build\|Exercises\|Done when\|Result\):\*\*'; done
```

Expected output:
- `0`, then `0`.
- 12 `NO-ENTRY` lines.
- `UNINDEXED` lines for the written topics that have the decision subsection. If a section has no topic yet, the glob prints a `No such file or directory` error instead; that is expected.
- No `BAD-ENTRY-FORMAT`.
- `0` and `0`.

- [ ] **Step 2:** Add the heading to `docs/decisions.md` and to CLAUDE.md, and the 12 entries. Every topic in the two sections that has the decision subsection must be linked from at least one entry.
- [ ] **Step 3:** Append `## Section build` to each of the two section READMEs, as the last section after the scope notes.
- [ ] **Step 4: Verify.**
  - Re-run Step 1. Expected output: `1`, `1`, no `NO-ENTRY`, no `UNINDEXED`, then `4` and `4`.
  - `topiccheck docs/03-security/foundations/[a-z]*.md docs/03-security/authentication/[a-z]*.md`: only `CHECKED`.
  - BULLETCHECK: `269`, `MATCH`.
  - LINKCHECK: `CLEAN`.
  - The slug and count checks below.

```bash
find docs -name README.md -not -path 'docs/superpowers/*' -exec grep -hoP '^- \[.*\]\(\K[a-z0-9-]+\.md(?=\))' {} + | sort | uniq -d | grep . || echo UNIQUE
ls docs/03-security/foundations/[a-z]*.md docs/03-security/authentication/[a-z]*.md | wc -l    # 12
```

- [ ] **Step 5: Commit** with the message `docs(03-security): decision index entries and section builds for foundations and authentication`.

---

## Self-Review

| Requirement (spec) | Task |
|---|---|
| Overlap check: 31 pairs, both sides, phase-wide | 1 |
| 12 topics, application code in both runtimes | 2–6 |
| Attacks reproduced locally; nothing sent to a third-party host | 2–6 (`ATTACK`) |
| Identity-provider behaviour checked on local Keycloak; hosted vendors docs-only | 5, 6 (`CONTAINER`) |
| Browser behaviour checked in headless Chromium with a throwaway profile | 3, 6 (`BROWSER`) |
| Standards cited by section and revision | 2–6 |
| Tool-heavy shape for identity providers | 5 |
| New `## Security and identity` heading in the index and CLAUDE.md | 7 |
| Decision index entries for Foundations and Authentication | 7 |
| Two section builds | 7 |
| Mapping, link and slug integrity | 1, 7 |

The decision check found no decision without a topic, so no topic is added. Parts B–D will each get a plan in this shape. They reuse the Testing Adaptation, the Global Constraints and the Review Focus, and add only their topic batches, the services they need under `CONTAINER`, their decision entries and their section builds.
