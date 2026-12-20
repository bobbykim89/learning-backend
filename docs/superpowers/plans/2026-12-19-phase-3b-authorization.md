# Phase 3, Part B — Authorization: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Write the Authorization section of Phase 3 as handbook content: five topics, their decision-index entries and the section build.

**Architecture:**
- Part A already added every Phase 3 scope note, so this part writes topics only.
- Tasks 1–2 write the five topics in two batches, in curriculum order.
- Task 3 adds the decision entries and the section build, then verifies the tree.

**Tech Stack:**
- The repository is Markdown only. Checks use `grep`, `awk`, `find`, `diff` and `git`.
- Application snippets are type-checked and run in the scratchpad against libraries installed there (a Python venv, an npm folder).
- Database, policy-engine and identity-provider behaviour is checked against throwaway local containers (`CONTAINER`): PostgreSQL, OPA, OpenFGA and Keycloak.
- TLS between services is checked with certificates generated in the scratchpad.
- Nothing touches a real identity-provider tenant, cloud account, Kubernetes cluster or third-party host.
- No scripts or toolchain files are added to the repository.

**Spec:** [docs/superpowers/specs/2026-12-18-phase-3-security-design.md](../specs/2026-12-18-phase-3-security-design.md). It builds on CLAUDE.md, [the decision handbook design](../specs/2026-12-16-decision-handbook-design.md) and the [Part A plan](2026-12-18-phase-3a-foundations-and-authentication.md), whose checks and constraints this plan carries over, adjusted for this section and for what Part A's reviews found.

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

**`LINKCHECK`:** unchanged from Part A. Expected output: `CLEAN`.

```bash
{ find docs -name README.md -not -path 'docs/superpowers/*'; ls docs/decisions.md docs/01-architecture/[a-z]*.md docs/02-data/*/[a-z]*.md docs/03-security/*/[a-z]*.md 2>/dev/null; } \
| while read r; do d=$(dirname "$r"); grep -oP '\]\(\K[^)#]+(?=\))' "$r" | grep -v '^https\?:' \
| while read l; do t=$(realpath -m --relative-to=. "$d/$l"); [ -e "$t" ] \
|| grep -qF "]($(basename "$t"))" "$(dirname "$t")/README.md" 2>/dev/null \
|| echo "BROKEN $r -> $l"; done; done | grep . || echo CLEAN
```

**`topiccheck FILES…`:** Part A's check, with two changes:
- No topic in this section is exempt from code.
- A policy-language block (`rego`, `cedar`) counts with `sql` and `json`. Every topic still needs Python and TypeScript, or one of those blocks, and the check still flags a topic that has only one of the two runtimes.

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
  py=$(grep -c '^```python' "$f"); ts=$(grep -cE '^```(typescript|ts|javascript|js)' "$f"); db=$(grep -cE '^```(sql|json|rego|cedar)' "$f")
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
- A fault that no attacker exploits (a policy that denies too much, a slow query) is reproduced by running the code and showing the wrong behaviour, then the fix's correct behaviour.
- Nothing is sent to a third-party host. No port scan, brute force or payload goes anywhere but the task's own local target.
- A claim that cannot be reproduced this way is docs-only and goes in **Open questions / to verify** with the document it rests on.

**`RACE`:** how a check-then-write is verified. Part A shipped two races that only concurrent calls exposed.
- Any snippet that reads state, decides, and then writes, with an `await`, a thread, a second request or a second store in between, is run with two concurrent calls as well as sequentially.
- Typical places in this section: revoking a share while a request is in flight, writing a relationship to a policy store and a row to the application database, rotating a credential.
- The report states the interleaving and both results. A race the snippet accepts on purpose is named in the prose, with what it costs.

**`CONTAINER`:** how database, policy-engine and identity-provider behaviour is verified.

Where to run:
- Run a throwaway local Docker container named `lb3b-<task>-<service>`, started with `--rm`.
- Publish ports on `127.0.0.1` only (`-p 127.0.0.1::<port>`).
- Give it no volume outside the scratchpad.

What to use:
- PostgreSQL: `postgres:<pinned 18.x tag>`. Do not use, connect to or stop the owner's running PostgreSQL containers.
- OPA: `openpolicyagent/opa:<pinned tag>`, run as a server.
- OpenFGA: `openfga/openfga:<pinned tag>`, with its in-memory datastore.
- Keycloak, only for `service-to-service-auth`: `quay.io/keycloak/keycloak:26.8.3`, which is already in the local image store, in development mode.
- For every image, record the tag, the digest (`docker image inspect --format '{{index .RepoDigests 0}}'`) and the version it reports.
- Every credential is a throwaway value made up for the container and never reused.

Out of bounds:
- Hosted identity providers and hosted authorization services (Auth0 FGA, Amazon Verified Permissions, Permit.io and the like) are never signed up for, called or logged into. Claims about them are docs-only and cite the vendor's documentation with the date read.
- Cloud workload identity (AWS IAM roles for workloads, GCP and Azure workload identity), Kubernetes service account tokens and SPIRE are docs-only. Never read `~/.aws`, `~/.kube` or any other credential store, and never run a cloud CLI or `kubectl`.

Cleanup:
- Stop and remove the task's containers when the task ends.
- Never stop, remove or prune any container, image or volume the task did not create. The Docker host also holds the owner's other containers and images, including the Keycloak image, which this part reuses and leaves in place.
- If a pull fails or a service won't start, mark the affected claims docs-only in **Open questions / to verify**, and say so in the report.

**`CERTS`:** how TLS between services is verified.
- Generate a throwaway certificate authority and service certificates in the scratchpad, with the `openssl` CLI or Python's `cryptography`. Record the commands or code in the report.
- Private keys stay in the scratchpad. Snippets read certificate and key paths from configuration and never contain key material.
- Servers and clients bind to and connect to `127.0.0.1` only.

## Global Constraints

- **Docs only.** No `package.json`, `pyproject.toml`, lockfile, `Makefile`, `docker-compose.yml` or script file goes in the repository.
- **Frontmatter.** Every topic follows the CLAUDE.md template:
  - `phase: 03-security`
  - `section: authorization`
  - `status: learning`, never `practiced`
  - `updated:` the date the topic is written
- **What would change the answer.** This is the last item in `## Tradeoffs & when it's wrong`.
  - It has 3–6 bullets.
  - Each bullet states a fact about the reader's system and the direction it points, for both answers to the question it asks. A bullet whose "no" branch has no direction is not allowed.
  - Include the subsection only when the topic bears on a decision.
- **Find the bug.** `### Find the bug` is last inside `## Smallest example`, and appears only where a realistic implementation carries a subtle fault.
  - The snippet has no comment, name or heading that points at the fault.
  - The prose before it, anywhere in the topic, does not explain the fault's mechanism.
  - It has exactly one intended fault, also when checked against the topic's own stated rules.
  - It is followed by one `<details><summary>Answer</summary>` block that names the fault, explains why it is wrong, and shows the fix.
  - The fixed code works when substituted into the snippet.
  - The fault and the fix are reproduced with `ATTACK`.
- **Find-the-bug balance.** Within each batch, at least as many exercises are in TypeScript as in Python. Across Part B, at least one exercise is in Python. An exercise written in a policy language (Rego, Cedar, SQL) counts as neither.
- **Snippets.** Application code comes in both Python and TypeScript. The two versions do the same thing, including:
  - on malformed or unexpected input (a missing ID, a non-numeric ID, an unknown role);
  - where a library default differs between the runtimes (redirects, timeouts, TLS verification): set it explicitly in both;
  - any test, with its assertion.

  HTTP code uses FastAPI and Express, as Phases 1 and 2 did. Default libraries, unless a topic needs another (name it in the report):
  - database: `psycopg` (3); `pg`
  - HTTP clients: `httpx`; `fetch`
  - tokens: `PyJWT`; `jose`
  - policy engines: OPA over its REST API from both; Cedar through `cedarpy` and `@cedar-policy/cedar-wasm`; OpenFGA through `openfga-sdk` and `@openfga/sdk`
  - TLS: the standard library (`ssl`; `node:tls` and `node:https`), with `uvicorn` serving FastAPI
- **No real secrets.** No private key, certificate, API key or token that looks real goes in a doc. Example values are visibly fake (`example-only-…`). Keys and certificates generated during verification stay in the scratchpad.
- **Verified libraries.** Snippets are type-checked (`mypy --strict`, `tsc --strict`) and run against the versions installed in the scratchpad. The report names each library and its installed version. An API or behaviour not checked this way, including one named only in prose, goes in **Open questions / to verify**.
- **Verified engine and database behaviour.** Every claim about what PostgreSQL, OPA, OpenFGA, Cedar, Keycloak or a TLS library does is checked with `CONTAINER`, `CERTS` or a run, or is docs-only and flagged. An observed behaviour is written as `on <product> <version>` and is not presented as universal.
- **Standards and papers, cited precisely.** A claim about a standard, paper or guideline cites the document and section, and the revision read: the RFC number, the OWASP API Security Top 10 edition, the cheat sheet with the date read, the Zanzibar paper's section, NIST SP 800-162's section. A quotation is verbatim and attributed to the document that says it; a recommendation that is the topic's own is written as the topic's own.
- **Observed numbers.** Every latency or count matches an observed run, and the code shown is the code that produced it. Decision latency states the machine (CPU model, core count), the engine version, the deployment (embedded, sidecar, separate container) and the request count. Nothing is presented as universal.
- **One meaning per term.** `authn-authz-accounting` owns "authentication", "authorization", "accounting" and "principal". `authorization-models` owns "role", "permission", "attribute", "relationship" and "policy". "Tenant" means what Phase 2's `multi-tenancy` means. Before writing, read the neighbouring topics already written and use their definitions; where a library uses a word differently (Zanzibar's "user", OpenFGA's "object"), say so once.
- **Argue both sides before recommending.** `## Tradeoffs` makes the strongest case for each option before any recommendation: for authorization in code as well as in a policy engine, for checks in the service layer as well as in the database, for mTLS as well as signed tokens. No tool or pattern is endorsed without its operating cost and failure modes.
- **Version-specific claims.** Library APIs, engine defaults, policy-language syntax that changed between versions (Rego before and after OPA 1.0), and features that arrived in a given version go in **Open questions / to verify** unless they were checked this session.
- **Tool-heavy rule.** `policy-engines` is tool-heavy (CLAUDE.md lists policy engines). It is written as how to choose a policy engine: the properties that actually differ, the questions that decide, and OPA, Cedar and OpenFGA as current examples of points in that space.
- **Cross-link, don't duplicate.** A concept owned by another topic gets a link and at most one sentence. Ownership follows the bullets, the scope notes in `docs/03-security/authorization/README.md`, and the batch notes below. In particular:
  - Row-level security mechanics (enabling, forcing, who bypasses it, `set_config`) are Phase 2's `multi-tenancy`.
  - 401 against 403 against 404, and the `WWW-Authenticate` header, are `authn-authz-accounting`.
  - Fail-closed is `security-principles`.
  - JWT validation is `jwt-correctly`, and the client credentials flow is `oauth-and-oidc`.
  - How the TLS handshake and mTLS work is Phase 0's `tls-fundamentals`.
  - Property-level authorization and mass assignment are Part C's `mass-assignment` and `owasp-api-top-10`.
- **Sources.** Prefer primary sources:
  - Zanzibar: "Zanzibar: Google's Consistent, Global Authorization System" (USENIX ATC 2019);
  - NIST SP 800-162 (ABAC) and the NIST RBAC model (Sandhu, Ferraiolo and Kuhn, 2000; ANSI INCITS 359);
  - the OWASP API Security Top 10 (2023 edition) and the OWASP Authorization and Authorization Testing Automation cheat sheets;
  - the OPA, Rego, Cedar and OpenFGA documentation, and the Cedar paper (OOPSLA 2024);
  - PostgreSQL's documentation on row security policies;
  - RFC 8446 (TLS 1.3), RFC 5280 (X.509), RFC 8705 (OAuth mTLS), RFC 7523 (JWT client authentication), RFC 8693 (token exchange), the SPIFFE specifications.

  Use blog posts only when no primary source covers the point.
- **Length.** Roughly 180–300 lines per topic, with a hard ceiling of 370 lines. Aim for at most 330, so that review fixes have room. Prose is plain and specific. Open questions holds no padding, and "checked" notes take one line per item.
- **README order.** No folder README changes in Tasks 1–2. Task 3 adds the section build last in the section README, after the scope notes.
- **No new list items.** No new `- ` items in the root README, and no new `- [` items in any folder README.

## Review Focus

1. **A check on the single-object read, and none elsewhere.** Object-level authorization is usually right on `GET /articles/{id}` and missing on the paths around it: list, search, count, export, bulk endpoints, nested routes (`/users/{uid}/articles/{aid}` where the article is not tied to the user), writes that move an object into another owner's container, GraphQL resolvers reached through a nested field or `node(id:)`, and background jobs. Reviewers trace every snippet path that takes an ID.
2. **Database-layer claims taken on trust.** Row-level security as an authorization layer is easy to get subtly wrong: who bypasses it, settings that outlive a request on a pooled connection, a policy that reads a setting nobody set, and the cost of the policy's predicate on a large table. Every such claim is checked on the PostgreSQL container, and mechanics already taught in Phase 2's `multi-tenancy` are linked, not re-taught.
3. **Policy-engine semantics stated from memory.** What each engine decides when no rule matches; how Rego's undefined differs from `false`; how Cedar combines `permit` and `forbid`; how OpenFGA's consistency options and the relationship store stay in step with the application's database; and Rego syntax from before OPA 1.0. Each is checked against the running engine, or cited with its version.
4. **Identity between services checked too loosely.** mTLS that verifies the certificate chain but not which service presented it; a token accepted by every service because its audience is not checked per callee; the end user's token forwarded downstream as if it were the caller's own identity. Claims about service meshes, Kubernetes, SPIFFE or cloud workload identity are docs-only and must not read as observed.
5. **Duplication, contradiction and directionless decisions.** The likely places are `authorization-models` against `policy-engines`, `enforcement-points` against Phase 2's `multi-tenancy` and Phase 1's `middleware-pipelines`, `broken-object-level-authorization` against `authn-authz-accounting` (status codes) and Phase 0's `identifier-strategies`, and `service-to-service-auth` against `jwt-correctly` and `oauth-and-oidc`. Each concept has one owner, and a term means the same thing everywhere. Decision bullets name facts about the reader's system (how many roles, whether sharing is per object, whether more than one service makes the decision, whether the database is shared by other clients, a mesh already in place) and the direction each answer points.

---

### Task 1: Models, enforcement and object-level checks

**Files:** create `docs/03-security/authorization/authorization-models.md`, `docs/03-security/authorization/enforcement-points.md` and `docs/03-security/authorization/broken-object-level-authorization.md`.

**Interfaces:**
- Consumes: Part A's `authn-authz-accounting` (the `Principal` value passed into the service layer, and its definitions), `security-principles` (fail-closed), and Phase 2's `multi-tenancy` (row-level security mechanics).
- Produces: the **example rule set** that Task 2's `policy-engines` expresses again in each engine, and that the section build uses. It is fixed here so that the two tasks agree:
  - Roles: `reader`, `author`, `editor`, `admin`.
  - A reader can read published articles.
  - An author can create articles and can read and update their own drafts.
  - An article can be shared with named co-authors, who can read and update it.
  - An editor can read and publish any article in their own tenant.
  - An admin can do anything in their own tenant.
  - Nothing crosses tenants.

  `authorization-models` states the rule set in its opening example and names it "the article rules"; later topics refer to it by that name and link it.

- [ ] **Step 1:** Run `topiccheck <the three files>`. Expected output: three `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read:
  - Part A's `authn-authz-accounting` and `security-principles`;
  - Phase 2's `multi-tenancy`, Phase 1's `middleware-pipelines`, Phase 0's `identifier-strategies`, and Phase 5's `api-gateways`, `graphql-basics` and `graphql-in-production` where they exist;
  - the scope notes in `docs/03-security/authorization/README.md`.

  That keeps each concept with a single owner, keeps terms consistent, and makes links go both ways.
- [ ] **Step 3:** Verify everything the topics claim, and record exactly what you ran, with versions, in the report:
  - Every application snippet, and every answer's fixed code substituted into its snippet, type-checked and run.
  - Every Find-the-bug fault and fix with `ATTACK`, and every check-then-write with `RACE`.
  - Every PostgreSQL claim with `CONTAINER`.
  - Every claim about a standard or paper, against the cited section.
- [ ] **Step 4:** Run `topiccheck <the three files>`. Expected output: only `CHECKED`. Then run LINKCHECK. Expected output: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list:
  - every claim about a standard, paper or guideline, with the document, section and revision;
  - every PostgreSQL behaviour, and whether it was observed (and on which version) or is docs-only;
  - every library behaviour the topics use;
  - for each snippet that takes an object ID, every path through it that reaches the object, and the check on each;
  - the batch's Find-the-bug exercises by runtime, with the `ATTACK` evidence for each, and any `RACE` run;
  - every container started and removed.
- [ ] **Step 6: Commit** with the message `docs(03-security): add authorization models, enforcement points, BOLA`.

**Batch notes.**
- **`authorization-models`** covers:
  - RBAC: roles as named sets of permissions, role hierarchies, and role explosion when a rule depends on the object;
  - ABAC: attributes of the principal, the resource, the action and the environment, with NIST SP 800-162 as the source; what it can say that RBAC cannot, and why "who can access this?" gets harder to answer;
  - ReBAC as in Zanzibar: relation tuples, usersets and rewrites, check against list queries, and why the model fits sharing and nested containers;
  - the three questions an application asks (may this principal do this; what may this principal see; who may do this to this object) and what each model costs to answer each one, especially the list question;
  - the article rules expressed in each model, in code in both runtimes, showing where each strains.

  Products that evaluate these models are `policy-engines`; link it and do not compare products. Zanzibar's consistency mechanism (zookies, the "new enemy" problem) gets at most one sentence here; `policy-engines` owns its operational side.
- **`enforcement-points`** owns the choice of where authorization is enforced, and what each place can and cannot see:
  - middleware or a route dependency: sees the principal and the route, not the object; fit for coarse checks;
  - the service layer: sees the object and the business rule; the place object-level checks belong by default;
  - the database: scoped queries, and row-level security as a second layer that holds when a query forgets its filter;
  - the gateway, as Phase 5's `api-gateways` describes, for authentication and coarse checks only;
  - side doors: GraphQL resolvers, background jobs, admin scripts and reporting connections that reach the data without passing the usual check, and one decision function called from every entry point.

  Show a check at each layer in both runtimes, and a row-level security policy in SQL that enforces the article rules' ownership part, run on `CONTAINER` PostgreSQL. What row-level security adds as authorization, beyond tenant isolation, is in scope: a per-user predicate, how the setting reaches the policy from a pooled connection, and the predicate's cost on a table large enough for the planner to matter, measured with `EXPLAIN (ANALYZE)`. Enabling, forcing and bypass rules are Phase 2's `multi-tenancy`; link them. Middleware as a mechanism is Phase 1's `middleware-pipelines`.
- **`broken-object-level-authorization`** covers:
  - the fault: an ID from the request trusted without a check that the principal may act on that object, and why it is first in the OWASP API Security Top 10 (2023 edition, API1);
  - why an unguessable ID is not a check (Phase 0's `identifier-strategies` owns the enumeration risk of each scheme);
  - the paths in Review Focus 1, each with what it takes to cover it;
  - choosing between 403 and 404 for an object the principal may not see, linking `authn-authz-accounting` for the status codes themselves;
  - testing: a second principal in every object-level test, and a table of (principal, action, object, expected result) run against every endpoint.

  Reproduce at least one BOLA fault with `ATTACK` against a local FastAPI or Express server, with two principals. Property-level authorization is Part C's `mass-assignment`; link it.

---

### Task 2: Policy engines and service-to-service authentication

**Files:** create `docs/03-security/authorization/policy-engines.md` and `docs/03-security/authorization/service-to-service-auth.md`.

**Interfaces:**
- Consumes: Task 1's article rules (link `authorization-models` for them; do not restate them in full), Task 1's `enforcement-points` (where the engine's decision is applied), Part A's `jwt-correctly`, `oauth-and-oidc` (client credentials) and `security-principles` (fail-closed).
- Produces: nothing a later task consumes beyond the topics themselves.

- [ ] **Step 1:** Run `topiccheck <the two files>`. Expected output: two `MISSING` lines, then `CHECKED`.
- [ ] **Step 2:** Write each topic to the template and the Global Constraints. First read:
  - Task 1's three topics;
  - Part A's `jwt-correctly`, `oauth-and-oidc` and `security-principles`;
  - Phase 0's `tls-fundamentals` and Phase 8's `load-balancers-and-proxies` where they exist;
  - the scope notes in `docs/03-security/authorization/README.md`.
- [ ] **Step 3:** Verify everything the topics claim, and record exactly what you ran, with versions, in the report:
  - Every application snippet and policy, and every answer's fixed code substituted into its snippet, type-checked or evaluated and run.
  - Every Find-the-bug fault and fix with `ATTACK`, and every check-then-write with `RACE`.
  - Every OPA, OpenFGA and Keycloak claim with `CONTAINER`; every Cedar claim with a run of both libraries; every TLS claim with `CERTS`.
  - Every claim about a standard or paper, against the cited section.
- [ ] **Step 4:** Run `topiccheck <the two files>`. Expected output: only `CHECKED`. Then run LINKCHECK. Expected output: `CLEAN`.
- [ ] **Step 5: Self-review against Review Focus 1–5.** In the report, list:
  - every claim about a standard, paper or guideline, with the document, section and revision;
  - every engine, Keycloak or TLS behaviour, and whether it was observed (and on which version) or is docs-only;
  - every library behaviour the topics use;
  - every latency figure with its setup;
  - the batch's Find-the-bug exercises by runtime, with the `ATTACK` evidence for each, and any `RACE` run;
  - every container started and removed, and where the generated keys and certificates live.
- [ ] **Step 6: Commit** with the message `docs(03-security): add policy engines, service-to-service auth`.

**Batch notes.**
- **`policy-engines`** is tool-heavy: how to choose a policy engine. It covers:
  - what moving policy out of code buys (one place to read and test it, changes without a deploy, decisions logged) and what it costs (a dependency on the request path, a second language, data the engine must be given);
  - the properties that differ: the language and what it can express, whether it is analyzable, embedded library against sidecar against central service, where the data comes from (sent with each request, pushed in bundles, or stored as relationships), how list questions are answered (OPA's partial evaluation, OpenFGA's ListObjects, Cedar's partial evaluation where it exists), consistency, and decision logging;
  - the dual-write problem when relationships live in a store apart from the application's database, checked with `RACE`;
  - what happens when the engine is slow or down, linking `security-principles` for fail-closed;
  - OPA with Rego, Cedar and OpenFGA as current examples, each running the article rules' sharing and ownership parts, with the application call in both runtimes.

  Measure the decision latency of each, locally, and state the setup; the numbers compare deployments on one machine, not products in general. Hosted authorization services are docs-only.
- **`service-to-service-auth`** owns the choice of how one service proves who it is to another. It covers:
  - why network position is not identity;
  - shared secrets and API keys, and what rotating them costs;
  - mTLS: identity in the certificate, and authorizing on which service presented it (the subject alternative name, or a SPIFFE ID in a URI SAN), not only on the chain; certificate lifetime and rotation;
  - signed tokens: client credentials from an identity provider, private-key JWT client authentication (RFC 7523), and an audience per callee;
  - workload identity: SPIFFE and SPIRE, Kubernetes service account tokens, and cloud workload identity, all docs-only;
  - the end user's identity downstream: forwarding the user's token, token exchange (RFC 8693), or an internal signed assertion, and the confused deputy each guards against or allows;
  - a service mesh as the thing that can carry mTLS, linking Phase 8's `load-balancers-and-proxies`.

  Run mTLS between two local services in both runtimes with `CERTS`, and reproduce with `ATTACK` a server that accepts any certificate from its CA when it should accept one service. Run the client credentials flow against `CONTAINER` Keycloak, and show a token for one audience rejected by another service. JWT validation itself is `jwt-correctly`; link it.

---

### Task 3: Decision index, section build, verification

**Files:** `docs/decisions.md`, `docs/03-security/authorization/README.md`.

**Decision entries.** Each entry is one line, and the question text below is verbatim. Each entry links at least the listed topics. Follow the CLAUDE.md index rules and match the existing link-text style, which uses the topic's short title and no `Phase N —` prefix. All go under `## Security and identity`, after the existing entries.

- `**RBAC, ABAC or ReBAC for these permissions?**`: `authorization-models`, `policy-engines`
- `**Where is authorization enforced: middleware, service layer, or the database?**`: `enforcement-points`, `broken-object-level-authorization`, Phase 2 `multi-tenancy`, Phase 5 `api-gateways`
- `**Policy engine, or authorization in code?**`: `policy-engines`, `authorization-models`, `enforcement-points`
- `**How do services prove who they are to each other?**`: `service-to-service-auth`, Phase 0 `tls-fundamentals`, `jwt-correctly`

Existing entries that already link this section's topics (`401, 403 or 404…`, `Symmetric or asymmetric signing…`, `Terminate TLS at the edge…`, `Shared schema…`, `Middleware, decorator…`) stay as they are.

**Section build.** Use the CLAUDE.md format: four bold-labelled paragraphs, with Done when written as one paragraph like the earlier builds, and `**Result:** _Not built yet._`.
- The Build text must not give away what the build is meant to teach. State the constraints and the checkable outcomes, and let the reader find the surprises.
- Size the build to an evening or a weekend.
- Exercises lists the five topics, and every one of them is exercised by at least one Done-when item.

**Build:** Add authorization to the content service, following the article rules in `authorization-models`. Add a second, internal service that calls the content API (a thumbnail or search-indexing worker). Record measurements and observed behaviour in a note as you go.

**Done when:**
- A table of (user, action, article, expected result) cases runs against every endpoint that takes an article ID, including list, search and any export or bulk endpoint, as a second author and as a user from another tenant, and passes.
- The API can answer "who can edit this article?", and the answer matches the table.
- The same rules run a second time in one policy engine (OPA, Cedar or OpenFGA), the table passes against both, the decision latency of each is measured, and with the engine stopped every protected route denies.
- With the ownership filter removed from one query in the application, the database still returns only the rows the caller may see, and the note records which database role the application connects as.
- The internal service's calls are rejected without its credential, and rejected with a credential issued for a different service; its credential is rotated while its requests keep succeeding.

- [ ] **Step 1: Run the checks and see them fail**

```bash
for q in 'RBAC, ABAC or ReBAC for these permissions' 'Where is authorization enforced: middleware, service layer, or the database' 'Policy engine, or authorization in code' 'How do services prove who they are to each other'; do grep -qF "$q" docs/decisions.md || echo "NO-ENTRY: $q"; done
for t in docs/03-security/authorization/[a-z]*.md; do grep -q "### What would change the answer" "$t" && { grep -q "$(basename $t)" docs/decisions.md || echo "UNINDEXED $(basename $t)"; }; done
grep '^- ' docs/decisions.md | grep -v '^- \*\*[^*]*?\*\* — \[' && echo BAD-ENTRY-FORMAT
awk '/^## Section build/{c=1} c' docs/03-security/authorization/README.md | grep -c '^\*\*\(Build\|Exercises\|Done when\|Result\):\*\*'
```

Expected output:
- 4 `NO-ENTRY` lines.
- `UNINDEXED authorization-models.md` and `UNINDEXED policy-engines.md`, if they have the decision subsection. The other three topics are already linked from existing entries.
- No `BAD-ENTRY-FORMAT`.
- `0`.

- [ ] **Step 2:** Add the four entries. Every topic in the section that has the decision subsection must be linked from at least one entry.
- [ ] **Step 3:** Append `## Section build` to `docs/03-security/authorization/README.md`, as the last section after the scope notes.
- [ ] **Step 4: Verify.**
  - Re-run Step 1. Expected output: no `NO-ENTRY`, no `UNINDEXED`, no `BAD-ENTRY-FORMAT`, then `4`.
  - `topiccheck docs/03-security/authorization/[a-z]*.md`: only `CHECKED`.
  - BULLETCHECK: `269`, `MATCH`.
  - LINKCHECK: `CLEAN`.
  - The slug and count checks below.

```bash
find docs -name README.md -not -path 'docs/superpowers/*' -exec grep -hoP '^- \[.*\]\(\K[a-z0-9-]+\.md(?=\))' {} + | sort | uniq -d | grep . || echo UNIQUE
ls docs/03-security/authorization/[a-z]*.md | wc -l    # 5
awk '/^## Section build/{c=1} c' docs/03-security/authorization/README.md | grep -oP '\]\(\K[a-z0-9-]+\.md' | sort -u | wc -l    # 5
```

- [ ] **Step 5: Commit** with the message `docs(03-security): decision index entries and section build for authorization`.

---

## Self-Review

| Requirement (spec) | Task |
|---|---|
| 5 Authorization topics, application code in both runtimes | 1, 2 |
| Attacks reproduced locally; nothing sent to a third-party host | 1, 2 (`ATTACK`) |
| PostgreSQL for row-level security; OPA and OpenFGA for policy engines | 1, 2 (`CONTAINER`) |
| Hosted identity and authorization services, cloud workload identity: docs-only | 2 (`CONTAINER`) |
| Standards cited by section and revision; drafts said to be drafts | 1, 2 |
| Tool-heavy shape for policy engines | 2 |
| Decision index entries for the four Authorization decisions in the spec | 3 |
| Section build | 3 |
| Link and slug integrity; no new topics; no change to Phase 0–2 topics | 1–3 (BULLETCHECK, LINKCHECK, slug check) |

The spec's four Authorization decisions ("RBAC, ABAC or ReBAC?", "Where is authorization enforced…?", "Policy engine, or authorization in code?", "How do services prove who they are to each other?") each get an entry in Task 3. The scope notes were added in Part A, so no README changes before Task 3. Two Part A lessons are carried in: `RACE`, after two check-then-write races reached the PR, and runtime parity on malformed input and library defaults, after two Python/TypeScript divergences did.
