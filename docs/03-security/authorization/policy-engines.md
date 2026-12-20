---
title: "Policy engines: OPA/Rego, Cedar, OpenFGA"
phase: 03-security
section: authorization
status: learning
updated: 2026-12-19
---

## What it is

A policy engine evaluates a policy, in the sense of [Authorization models](authorization-models.md),
outside the application's code and returns a decision, which the application enforces at the places
[Enforcement points](enforcement-points.md) describes: it replaces a function such as `abac_can`, not
the check that calls it. OPA, Cedar and OpenFGA are current examples of the properties that differ:

| Property | OPA | Cedar | OpenFGA |
|---|---|---|---|
| Language | Rego, which "was inspired by Datalog" (OPA docs), over any JSON | `permit` and `forbid` statements, each of which Cedar calls a policy, over entities and their attributes | a Zanzibar-style relationship model |
| Analysis | tests; partial evaluation | validation against a schema; the Cedar paper adds SMT-based analysis | the model is checked when written |
| Where it runs | a server with a REST API, as sidecar or service; also a Go library or Wasm (not run) | a library in the process (Rust, WebAssembly, Python bindings) | a server (HTTP, gRPC) |
| Where the data comes from | `input` with each request, or `data` pushed to it | entities sent with each request | tuples stored in the engine |
| "Which articles may ana read?" | partial evaluation returns the conditions left to check | partial evaluation, experimental | ListObjects |
| Freshness of data | the input, and the last data pushed | the entities sent | its own store; an optional cache |
| Decision log | built in | none; the response names the deciding policies | not checked |
| Nothing matches | the rule is *undefined*, unless it has a `default` | deny | `allowed: false` |

Checked against the running engines. **OPA 1.23.3**: undefined is not `false`. `POST
/v1/data/articles/owner_or_coauthor` answered 200 with no `result` key, as did a misspelled package
path. Rego written for OPA before 1.0, such as `allow { … }`, was refused: "`if` keyword is required
before rule body". **Cedar** (cedarpy 4.12.2, cedar-wasm 4.16.0): deny unless a `permit` holds, a
`forbid` that holds overrides every `permit`, and a policy whose evaluation errors (a missing
attribute) is skipped, the error listed in the response; the Cedar docs call these "default deny",
"forbid overrides permit" and "skip on error". **OpenFGA v1.23.1**: a relation the model lacks
(`publish`), or a userset naming a relation the model lacks (`user:ana#x`), gave 400 `validation_error`.

## Why it exists (what came before)

Rules lived in each service's code, so a rule several services shared was written several times and
drifted. XACML split deciding from enforcing, in XML; OPA (2016) did it for any JSON input. Zanzibar
(2019) answered checks for many products from stored relationships, and OpenFGA followed it. Cedar
(2023) kept its language small enough to analyse. History and dates apart from the papers: from memory.

## Smallest example

The sharing and ownership parts of the article rules ([Authorization models](authorization-models.md)):
an author reads and updates their own drafts, named co-authors read and update the article, and nothing
crosses tenants. Rego, as loaded into OPA 1.23.3:

```rego
package articles

default allow := false

allow if {
	input.action in {"read", "update"}
	input.subject.tenant == input.article.tenant
	owner_or_coauthor
}

owner_or_coauthor if {
	"author" in input.subject.roles
	input.article.author == input.subject.id
	input.article.status == "draft"
}

owner_or_coauthor if input.subject.id in input.article.coauthors
```

Cedar:

```cedar
permit (principal, action in [Action::"read", Action::"update"], resource)
when { principal.tenant == resource.tenant && principal.roles.contains("author") &&
       resource.author == principal && resource.status == "draft" };

permit (principal, action in [Action::"read", Action::"update"], resource)
when { principal.tenant == resource.tenant && resource.coauthors.contains(principal) };
```

OpenFGA's modelling language, in which "object" is the resource and "user" any subject, usersets too.
Roles are tuples (`tenant:1#author@user:ana`), and draft ownership a tuple that publishing removes:

```
model
  schema 1.1
type user
type tenant
  relations
    define author: [user]
    define member: [user] or author
type article
  relations
    define tenant: [tenant]
    define draft_owner: [user]
    define coauthor: [user]
    define update: (draft_owner and author from tenant) or (coauthor and member from tenant)
    define read: update
```

The application's call to each, with `Principal` and `Article` from Authorization models. Python:

```python
import os
from pathlib import Path

import cedarpy
import httpx
from openfga_sdk import ClientConfiguration, OpenFgaClient
from openfga_sdk.client.models import ClientCheckRequest

from rules import Article, Principal

opa = httpx.AsyncClient(base_url=os.environ["OPA_URL"], timeout=0.2, follow_redirects=False)

async def opa_allows(who: Principal, action: str, art: Article) -> bool:
    res = await opa.post("/v1/data/articles/allow", json={"input": {"action": action,
        "subject": {"id": who.id, "tenant": who.tenant_id, "roles": sorted(who.roles)},
        "article": {"tenant": art.tenant_id, "author": art.author_id, "status": art.status,
                    "coauthors": sorted(art.coauthors)}}})
    res.raise_for_status()
    body = res.json()
    return isinstance(body, dict) and body.get("result") is True

POLICIES = cedarpy.PolicySet.from_str(Path(os.environ["CEDAR_POLICIES"]).read_text())

def cedar_allows(who: Principal, action: str, art: Article) -> bool:
    def user(uid: str) -> dict[str, object]:
        return {"__entity": {"type": "User", "id": uid}}
    resource = {"type": "Article", "id": str(art.id)}
    entities = [
        {"uid": {"type": "User", "id": who.id}, "parents": [],
         "attrs": {"tenant": who.tenant_id, "roles": sorted(who.roles)}},
        {"uid": resource, "parents": [],
         "attrs": {"tenant": art.tenant_id, "author": user(art.author_id), "status": art.status,
                   "coauthors": [user(u) for u in sorted(art.coauthors)]}}]
    result = cedarpy.is_authorized({"principal": {"type": "User", "id": who.id},
                                    "action": {"type": "Action", "id": action},
                                    "resource": resource, "context": {}}, POLICIES, entities)
    return result.decision == cedarpy.Decision.Allow

def fga_client() -> OpenFgaClient:  # needs a running event loop: call it at startup
    config = ClientConfiguration(api_url=os.environ["FGA_URL"], store_id=os.environ["FGA_STORE"],
                                 authorization_model_id=os.environ["FGA_MODEL"], timeout_millisec=200)
    config.retry_params.max_retry = 0  # the SDK retries 3 times by default
    return OpenFgaClient(config)

async def fga_allows(fga: OpenFgaClient, who: Principal, action: str, art: Article) -> bool:
    if art.tenant_id != who.tenant_id or action not in ("read", "update"):
        return False  # the tenant is in no tuple; OpenFGA answers 400 for a relation the model lacks
    res = await fga.check(ClientCheckRequest(user=f"user:{who.id}", relation=action,
                                             object=f"article:{art.id}"))
    return res.allowed is True
```

TypeScript:

```typescript
import { readFileSync } from "node:fs";
import { preparsePolicySet, statefulIsAuthorized, type EntityJson } from "@cedar-policy/cedar-wasm/nodejs";
import { OpenFgaClient } from "@openfga/sdk";
import type { Article, Principal } from "./rules.js";

export async function opaAllows(who: Principal, action: string, art: Article): Promise<boolean> {
  const res = await fetch(`${process.env.OPA_URL}/v1/data/articles/allow`, {
    method: "POST", headers: { "content-type": "application/json" }, body: JSON.stringify({ input: { action,
      subject: { id: who.id, tenant: who.tenantId, roles: [...who.roles].sort() },
      article: { tenant: art.tenantId, author: art.authorId, status: art.status, coauthors: [...art.coauthors].sort() } } }),
    redirect: "error", signal: AbortSignal.timeout(200) });
  if (!res.ok) throw new Error(`OPA answered ${res.status}`);
  const body: unknown = await res.json();
  return typeof body === "object" && body !== null && "result" in body && body.result === true;
}

const parsed = preparsePolicySet("articles", { staticPolicies: readFileSync(process.env.CEDAR_POLICIES!, "utf8") });
if (parsed.type !== "success") throw new Error("Cedar policies did not parse");

export function cedarAllows(who: Principal, action: string, art: Article): boolean {
  const user = (id: string) => ({ __entity: { type: "User", id } });
  const resource = { type: "Article", id: String(art.id) };
  const entities: EntityJson[] = [
    { uid: { type: "User", id: who.id }, parents: [], attrs: { tenant: who.tenantId, roles: [...who.roles].sort() } },
    { uid: resource, parents: [], attrs: { tenant: art.tenantId, author: user(art.authorId), status: art.status,
      coauthors: [...art.coauthors].sort().map(user) } }];
  const answer = statefulIsAuthorized({ principal: { type: "User", id: who.id }, action: { type: "Action", id: action },
    resource, context: {}, preparsedPolicySetId: "articles", entities });
  return answer.type === "success" && answer.response.decision === "allow";
}

const fga = new OpenFgaClient({ apiUrl: process.env.FGA_URL, storeId: process.env.FGA_STORE,
  authorizationModelId: process.env.FGA_MODEL, baseOptions: { timeout: 200 },
  retryParams: { maxRetry: 0 } }); // the SDK retries 3 times by default

export async function fgaAllows(who: Principal, action: string, art: Article): Promise<boolean> {
  if (art.tenantId !== who.tenantId || (action !== "read" && action !== "update")) return false;
  const res = await fga.check({ user: `user:${who.id}`, relation: action, object: `article:${art.id}` });
  return res.allowed === true;
}
```

Both runtimes ran 175 cases (7 principals, 5 articles, 5 actions, among them no role, an unknown role,
`publish`, `READ`, `""`, a co-author from another tenant, and a tenant-1 author asking from tenant 2) on
all three engines: every answer matched the rules, 8 allowed. The wrappers compare tenants, which no
tuple holds; without that, OpenFGA let that author in. Errors are raised, and the route turns them into
a 503 ([Defense in depth, least privilege, fail-closed](../foundations/security-principles.md)); against
a listener that never answered, the remote calls failed after 202–221 ms. Each OpenFGA SDK, left at its
defaults, sent 4 requests to a server answering 500.

**Decision latency**: 2,000 sequential decisions after 200 warm-up, three runs (ranges across runs), on an
AMD Ryzen 7 5800X (8 cores, 16 threads); OPA 1.23.3 and OpenFGA v1.23.1 in Docker on it, over 127.0.0.1.
It compares deployments on one machine, not products:

| Engine, deployment | Python p50 / p99 (ms) | Node p50 / p99 (ms) |
|---|---|---|
| OPA, container, REST | 1.509–1.588 / 2.148–2.549 | 0.791–0.817 / 1.525–1.869 |
| Cedar, in the process | 0.099–0.101 / 0.146–0.183 | 0.127–0.129 / 0.234–0.245 |
| OpenFGA, container, SDK | 1.582–1.621 / 2.200–2.394 | 1.121–1.137 / 1.683–2.448 |

**Relationships kept in a second store.** OPA and Cedar receive the co-authors with each request,
read from the database that holds the article. OpenFGA keeps them itself, so a share writes two
stores, and nothing makes the two writes atomic. On PostgreSQL 18.7 and OpenFGA v1.23.1, a share
that wrote the row and then the tuple, and a revoke that deleted both in the same order, interleaved:
the revoke ran between the share's two writes, leaving no row and a tuple, and dan could still read
article 2. A share whose tuple write failed left a co-author who was refused. An outbox ([Phase 6 —
Transactional outbox](../../06-async-and-distributed/transactional-outbox.md)) removes both, with a
relay that re-reads the current state rather than replaying the change. The revoke deletes the row and
inserts `(2, 'dan')` into `fga_outbox` in one transaction; the relay commits only after OpenFGA
accepted its write:

```sql
BEGIN;  -- the relay, one change per transaction
DELETE FROM fga_outbox WHERE id = (SELECT id FROM fga_outbox ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED)
  RETURNING article_id, user_id;                                    -- (2, 'dan')
SELECT pg_advisory_xact_lock(2);                                    -- one relay per article at a time
SELECT 1 FROM coauthors WHERE article_id = 2 AND user_id = 'dan';  -- the state now, not the change
-- row: write the tuple; no row: delete it (OpenFGA told to ignore duplicates and missing tuples)
COMMIT;                                                             -- or ROLLBACK if OpenFGA failed
```

The relay reads, decides and writes, so it was run concurrently, as `relay_once` (psycopg,
openfga-sdk) and `relayOnce` (pg, @openfga/sdk). Relay A paused after reading "shared"; the revoke
committed; relay B took its record, waited on the advisory lock until A had written the tuple, then
deleted it: no row, no tuple, in both runtimes. Without the lock (Python), B finished first and A wrote
the tuple back after the revoke. In 200 rounds per runtime of a share, then a revoke racing two relays,
none ended inconsistent; with OpenFGA unreachable the record stayed for the next run. The cost, accepted
on purpose: until the relay runs, a revoked co-author keeps access.

### Find the bug

The bulk publish endpoint ([Broken object-level authorization](broken-object-level-authorization.md))
loads the named articles and asks OPA once for the batch. This policy, the publishing part of the
article rules, is the only check.

```rego
package articles.bulk

default allow := false

allow if {
	input.action == "publish"
	publisher
	some article in input.articles
	article.tenant == input.subject.tenant
}

publisher if "editor" in input.subject.roles
publisher if "admin" in input.subject.roles
```

<details><summary>Answer</summary>

`some article in input.articles` asks whether *one* article satisfies the lines after it: Rego's
variables are "existentially quantified by default" (OPA docs, Universal Quantification). An editor of
tenant 1 who mixes one of their own articles into a batch publishes another tenant's.

Reproduced on OPA 1.23.3: editor `eve` of tenant 1 with articles from tenants 1 and 2, in either order,
got `true`; with only the tenant-2 article, `false`. An article with no `tenant` field alongside her
own also got `true`. Fix: require it of every article.

```rego
allow if {
	input.action == "publish"
	publisher
	every article in input.articles {
		article.tenant == input.subject.tenant
	}
}
```

Fixed, the mixed batches and the one without a tenant got `false`, single-tenant batches `true` for
editor and admin, and `[]` `true`, since `every` over nothing holds; it publishes nothing, but add
`count(input.articles) > 0` if an empty batch should be refused.

</details>

## Tradeoffs & when it's wrong

**The case for authorization in code.** One language, one deploy, one debugger. The decision function
is tested in milliseconds without a container, sits beside the data it reads, and adds no network hop,
no second store and no engine to run. For one service with rules like the article rules, it is enough.

**The case for a policy engine.** One policy, read and tested in one place by people who need not read
every service, gives several services in several languages the same decision. It changes without
redeploying them and logs each decision with its input. Cedar adds validation and analysis; OpenFGA
answers sharing, inheritance and "which objects" itself. The costs: a dependency on every request's
path, a second language, an input contract where a renamed field silently changes decisions, and,
for stored relationships, a second store to keep in step. Embedded, it has no outage of its own but
ships with every service; as a sidecar or service, it adds a hop and changes in one place.

**Recommendation.** Keep the decision in code until more than one service needs it or the policy has
owners outside the codebase. Then choose by data: data that travels with the request suits OPA or
Cedar; access granted per object and inherited suits a relationship store such as OpenFGA, behind an
outbox. Whatever the engine, the application fails closed when it cannot get a decision.

### What would change the answer

- **Do several services or languages make the same decision, or must policy change without a
  deploy?** Then a policy engine: one policy, test suite and log. If one service makes the decision
  and policy ships with its code, a function in code costs less.
- **Is access granted per object and inherited** (shares, folders, teams)? Then a relationship store
  such as OpenFGA, and an outbox for the second write. If the request's own data decides (roles,
  status, owner), OPA or Cedar with that data sent along, and one source of truth.
- **Does one request need many decisions** (a page of 50 articles, one check each)? Then an embedded
  engine (Cedar; OPA as a library, not run) or a batch call: Cedar's p50 here was 0.099–0.129 ms in
  the process, OPA's and OpenFGA's 0.791–1.621 ms over loopback. If a request needs one or two
  decisions, a sidecar or service fits.
- **Must you prove properties of the policy** (no `permit` crosses tenants; a change grants nothing
  new)? Then Cedar, whose validator and SMT-based analysis are built for it. If a decision matrix in tests is
  proof enough, any of the three.

## Failure modes & operational cost

- **The engine slow or down**: every decision fails, and a decision cache turns outages into stale
  answers ([Defense in depth, least privilege, fail-closed](../foundations/security-principles.md)).
- **Undefined read as allowed.** OPA answers 200 without `result` for a misspelled path; code that
  denies only on `false` then allows everything. Compare with `true`, as the snippets do.
- **A `forbid` guardrail that errors.** With `permit (principal, action, resource);` and a `forbid`
  on `resource.tenant != principal.tenant`, a resource without `tenant` was allowed by both Cedar
  libraries: the `forbid` errored and was skipped. Validate against a schema, or deny on listed errors.
- **Stale data**: outbox lag, data not yet pushed; with OpenFGA's cache enabled (off by default), a
  `MINIMIZE_LATENCY` check "might not" see a tuple just written (OpenFGA docs). A Zanzibar client stores
  a *zookie* with each content version and sends it with later checks "to ensure that the check snapshot
  is at least as fresh as the timestamp for the content version" (§2.2), so a user removed before content
  was added cannot see it: the "new enemy" problem. OpenFGA is "considering a similar feature" (its docs);
  here freshness rests on the outbox's lag and `HIGHER_CONSISTENCY`, which v1.23.1 accepted on a check.
- **Truncated lists.** ListObjects returns what it finds within `listObjectsDeadline` (3 s), up to
  `listObjectsMaxResults` (1000): the defaults v1.23.1 reported at start-up.
- **Decision logs hold the input**: OPA's logged the whole `input`, personal data included.

## Open questions / to verify

Checked in this session, on `openpolicyagent/opa:1.23.3`, `openfga/openfga:v1.23.1` (in-memory store)
and `postgres:18.7` in Docker: every engine behaviour above, Find the bug, and the snippets and
policies, type-checked (`mypy --strict`, `tsc --strict`) and run with httpx 0.29.0, cedarpy 4.12.2,
openfga-sdk 0.11.0, psycopg 3.3.10, Python 3.14.8, cedar-wasm 4.16.0, @openfga/sdk 0.9.8, pg 8.23.1,
Node 24.24.0. OPA's `/v1/compile` returned the read rule's residual conditions; ListObjects listed
ana's articles; Cedar's partial evaluation (experimental, per cedarpy) ran in both libraries. Read: the
pages in Sources; the Cedar paper §2.6, §3.3, §3.5.

Not checked: OPA as a Go library or Wasm, with bundles or log masking; OpenFGA decision logging, its
cache, a PostgreSQL datastore, ListObjects at its limits; Cedar's SMT analysis (only the validator
ran); hosted services (Amazon Verified Permissions, Auth0 FGA).

## Sources

- [OPA — REST API](https://www.openpolicyagent.org/docs/rest-api), [Policy language](https://www.openpolicyagent.org/docs/policy-language), [Decision logs](https://www.openpolicyagent.org/docs/management-decision-logs), [v0 compatibility](https://www.openpolicyagent.org/docs/v0-compatibility) (read 2026-12-19)
- [Cedar — Authorization](https://docs.cedarpolicy.com/auth/authorization.html) (read 2026-12-19)
- [Cutler et al. — Cedar: A New Language for Expressive, Fast, Safe, and Analyzable Authorization (OOPSLA 2024)](https://arxiv.org/abs/2403.04651)
- [OpenFGA — Query consistency](https://openfga.dev/docs/interacting/consistency), [Relationship queries](https://openfga.dev/docs/interacting/relationship-queries) (read 2026-12-19)
- [Pang et al. — Zanzibar: Google's Consistent, Global Authorization System (USENIX ATC 2019)](https://www.usenix.org/system/files/atc19-pang.pdf)
- [cedarpy](https://github.com/k9securityio/cedar-py), [@cedar-policy/cedar-wasm](https://www.npmjs.com/package/@cedar-policy/cedar-wasm), [OpenFGA SDKs](https://openfga.dev/docs/getting-started/install-sdk)
