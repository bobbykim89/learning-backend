---
title: RBAC, ABAC, ReBAC (Google Zanzibar model) — expressiveness vs complexity
phase: 03-security
section: authorization
status: learning
updated: 2026-12-19
---

## What it is

An authorization model is the shape of the data and rules an authorization decision reads.
"Principal" and "authorization" mean what
[Authentication vs authorization vs accounting](../foundations/authn-authz-accounting.md) says. This
topic owns five more words, and Phase 3 uses them this way:

- A **permission** is an action the system can allow on a kind of resource, such as publishing
  articles: "an approval of a particular mode of access to one or more objects in the system" (NIST
  RBAC model, Sandhu, Ferraiolo and Kuhn, 2000, §3).
- A **role** is a named set of permissions, assigned to principals.
- An **attribute** is a name–value property that a rule reads: of the principal, the resource (its
  status), the action, or the environment (time, network).
- A **relationship** is a stored fact linking a principal, or a set of principals, to an object: "cara
  is a co-author of article 2".
- A **policy** is the set of rules that turns these into allow or deny for one request.

**The article rules**, which later topics in this section refer to by this name:

- Roles: `reader`, `author`, `editor`, `admin`.
- A reader can read published articles.
- An author can create articles and can read and update their own drafts.
- An article can be shared with named co-authors, who can read and update it.
- An editor can read and publish any article in their own tenant.
- An admin can do anything in their own tenant.
- Nothing crosses tenants ([Phase 2 — Multi-tenancy](../../02-data/modeling-patterns/multi-tenancy.md)).

**RBAC.** In the NIST model "users are assigned to roles, permissions are assigned to roles and users
acquire permissions by being members of roles" (§2.1). Hierarchical RBAC adds an order "whereby senior
roles acquire the permissions of their juniors" (§2.2).

**ABAC.** NIST SP 800-162 §2.2: "An access control method where subject requests to perform operations
on objects are granted or denied based on assigned attributes of the subject, assigned attributes of
the object, environment conditions, and a set of policies that are specified in terms of those
attributes and conditions." A role is one subject attribute among others.

**ReBAC**, as Google's Zanzibar (USENIX ATC 2019) built it. Relationships are *relation tuples*,
`⟨object⟩#⟨relation⟩@⟨user⟩`, where the user is a user ID or a *userset* `⟨object⟩#⟨relation⟩`, such
as `doc:readme#viewer@group:eng#member` (§2.1); Zanzibar's "user" is therefore a principal or a set of
them. *Userset rewrites* (§2.3.1) define each relation from `_this` (stored tuples), `computed_userset`
(another relation on the same object: editors are viewers) and `tuple_to_userset` (a relation on a
linked object: viewers of the parent folder), "combined by operations such as union, intersection, and
exclusion". *Check* (§2.4.4) evaluates one user against one object and relation; *Expand* (§2.4.5)
returns the userset tree of an object and relation. Keeping checks consistent with recent changes
(zookies, the "new enemy" problem, §2.2) belongs to [Policy engines](policy-engines.md).

**The three questions** an application asks, and what each model makes them cost:

| Question | RBAC | ABAC | ReBAC |
|---|---|---|---|
| May ana update article 2? | role lookup, object conditions in code | evaluate the rule on loaded attributes | walk the rewrites |
| Which articles may ana read? | a `WHERE` clause per permission | the rule rewritten as a query, kept in step by hand | a reverse walk or an index |
| Who may update article 2? | holders of the roles, plus the author | evaluate every principal | Expand |

Zanzibar's API (§2.4) has no "list objects" call; clients use Watch to "maintain secondary indices of
relation tuples" (§2.4.3). On ABAC's "who", SP 800-162 §3.1.2.3: "Evaluating the set of subjects that
have access to a given object requires a significant data retrieval and computation effort".

## Why it exists (what came before)

Access control lists came first: each object listed who could do what to it. Roles grouped grants by
job, so that moving a person changed one assignment rather than every list; the NIST model (2000)
unified the RBAC variants then in products. Attributes came next, for rules that roles could express
only through what SP 800-162 §2.1 calls "role explosion": "numerous roles that are ad hoc and limited
in membership". Zanzibar returned to ACLs, as tuples with groups as usersets, shared by many products.

## Smallest example

The article rules for reading, updating and publishing, in each model. Creating needs only the
`author` or `admin` role, a check with no object ([Enforcement points](enforcement-points.md)). Python:

```python
from dataclasses import dataclass
from typing import Callable

@dataclass(frozen=True)
class Principal:
    id: str
    tenant_id: int
    roles: frozenset[str]

@dataclass(frozen=True)
class Article:
    id: int
    tenant_id: int
    author_id: str
    status: str  # "draft" or "published"
    coauthors: frozenset[str] = frozenset()

READER = {"read:published"}
AUTHOR = READER | {"create", "read:own-draft", "update:own-draft"}
EDITOR = READER | {"read:any", "publish:any"}
PERMISSIONS = {"reader": READER, "author": AUTHOR, "editor": EDITOR,
               "admin": AUTHOR | EDITOR | {"update:any"}}

def rbac_can(who: Principal, action: str, art: Article) -> bool:
    perms = set[str]().union(*(PERMISSIONS.get(r, set()) for r in who.roles))
    return art.tenant_id == who.tenant_id and (
        f"{action}:any" in perms
        or (f"{action}:published" in perms and art.status == "published")
        or (f"{action}:own-draft" in perms and art.author_id == who.id and art.status == "draft"))

def abac_can(who: Principal, action: str, art: Article) -> bool:
    r = who.roles
    return art.tenant_id == who.tenant_id and action in ("read", "update", "publish") and (
        "admin" in r
        or (action in ("read", "publish") and "editor" in r)
        or (action in ("read", "update") and (who.id in art.coauthors or (
            "author" in r and art.author_id == who.id and art.status == "draft")))
        or (action == "read" and art.status == "published"
            and not r.isdisjoint({"reader", "author", "editor"})))

Tuple = tuple[str, str, str]  # (object, relation, user); user is "user:ana" or "tenant:1#editor"
Rule = Callable[[frozenset[Tuple], str, str, int], bool]

def check(store: frozenset[Tuple], obj: str, rel: str, user: str, depth: int = 0) -> bool:
    rule = RELATIONS.get(f"{obj.split(':')[0]}#{rel}")
    return depth < 10 and rule is not None and rule(store, obj, user, depth + 1)

def this(rel: str) -> Rule:
    def rule(store: frozenset[Tuple], obj: str, user: str, d: int) -> bool:
        subjects = [u.partition("#") for o, r, u in store if o == obj and r == rel]
        return any(check(store, u_obj, u_rel, user, d) if userset else u_obj == user
                   for u_obj, userset, u_rel in subjects)
    return rule

def computed(rel: str) -> Rule:
    return lambda store, obj, user, d: check(store, obj, rel, user, d)
def tuple_to_userset(tupleset: str, rel: str) -> Rule:
    return lambda store, obj, user, d: any(
        check(store, u, rel, user, d) for o, r, u in store if o == obj and r == tupleset)
def union(*rules: Rule) -> Rule:
    return lambda store, obj, user, d: any(r(store, obj, user, d) for r in rules)
def intersect(*rules: Rule) -> Rule:
    return lambda store, obj, user, d: all(r(store, obj, user, d) for r in rules)

RELATIONS: dict[str, Rule] = {
    "tenant#admin": this("admin"),
    "tenant#editor": union(this("editor"), computed("admin")),
    "tenant#author": union(this("author"), computed("admin")),
    "tenant#reader": union(this("reader"), computed("editor"), computed("author")),
    "article#update": intersect(tuple_to_userset("tenant", "reader"), union(
        intersect(this("draft_owner"), tuple_to_userset("tenant", "author")),
        this("coauthor"), tuple_to_userset("tenant", "admin"))),
    "article#read": union(computed("update"), tuple_to_userset("tenant", "editor"),
                          tuple_to_userset("published_in", "reader")),
    "article#publish": tuple_to_userset("tenant", "editor"),
}

def tuples_for(art: Article) -> set[Tuple]:
    obj, tenant = f"article:{art.id}", f"tenant:{art.tenant_id}"
    out = {(obj, "tenant", tenant)} | {(obj, "coauthor", f"user:{u}") for u in art.coauthors}
    if art.status == "draft":
        return out | {(obj, "draft_owner", f"user:{art.author_id}")}
    return out | {(obj, "published_in", tenant)}

def rebac_can(store: frozenset[Tuple], who: Principal, action: str, art: Article) -> bool:
    return art.tenant_id == who.tenant_id and check(store, f"article:{art.id}", action, f"user:{who.id}")
```

TypeScript, the same three:

```typescript
export type Principal = { id: string; tenantId: number; roles: ReadonlySet<string> };
export type Article = { id: number; tenantId: number; authorId: string;
  status: "draft" | "published"; coauthors: ReadonlySet<string> };

const READER = ["read:published"];
const AUTHOR = [...READER, "create", "read:own-draft", "update:own-draft"];
const EDITOR = [...READER, "read:any", "publish:any"];
const PERMISSIONS: Record<string, string[]> = { reader: READER, author: AUTHOR, editor: EDITOR,
  admin: [...AUTHOR, ...EDITOR, "update:any"] };

export function rbacCan(who: Principal, action: string, art: Article): boolean {
  const perms = new Set([...who.roles].flatMap((r) => (Object.hasOwn(PERMISSIONS, r) ? PERMISSIONS[r] : [])));
  return art.tenantId === who.tenantId && (perms.has(`${action}:any`)
    || (perms.has(`${action}:published`) && art.status === "published")
    || (perms.has(`${action}:own-draft`) && art.authorId === who.id && art.status === "draft"));
}

export function abacCan(who: Principal, action: string, art: Article): boolean {
  const r = who.roles;
  return art.tenantId === who.tenantId && ["read", "update", "publish"].includes(action) && (
    r.has("admin")
    || (["read", "publish"].includes(action) && r.has("editor"))
    || (["read", "update"].includes(action) && (art.coauthors.has(who.id) || (
      r.has("author") && art.authorId === who.id && art.status === "draft")))
    || (action === "read" && art.status === "published"
        && ["reader", "author", "editor"].some((x) => r.has(x))));
}

export type Tuple = readonly [object: string, relation: string, user: string];
type Rule = (store: readonly Tuple[], obj: string, user: string, depth: number) => boolean;

export function check(store: readonly Tuple[], obj: string, rel: string, user: string, depth = 0): boolean {
  const key = `${obj.split(":")[0]}#${rel}`, rule = Object.hasOwn(RELATIONS, key) ? RELATIONS[key] : undefined;
  return depth < 10 && rule !== undefined && rule(store, obj, user, depth + 1);
}

const thisRel = (rel: string): Rule => (store, obj, user, d) =>
  store.some(([o, r, u]) => {
    const i = u.indexOf("#");
    return o === obj && r === rel && (i < 0 ? u === user : check(store, u.slice(0, i), u.slice(i + 1), user, d));
  });
const computed = (rel: string): Rule => (store, obj, user, d) => check(store, obj, rel, user, d);
const tupleToUserset = (tupleset: string, rel: string): Rule => (store, obj, user, d) =>
  store.some(([o, r, u]) => o === obj && r === tupleset && check(store, u, rel, user, d));
const union = (...rules: Rule[]): Rule => (s, o, u, d) => rules.some((r) => r(s, o, u, d));
const intersect = (...rules: Rule[]): Rule => (s, o, u, d) => rules.every((r) => r(s, o, u, d));

const RELATIONS: Record<string, Rule> = {
  "tenant#admin": thisRel("admin"),
  "tenant#editor": union(thisRel("editor"), computed("admin")),
  "tenant#author": union(thisRel("author"), computed("admin")),
  "tenant#reader": union(thisRel("reader"), computed("editor"), computed("author")),
  "article#update": intersect(tupleToUserset("tenant", "reader"), union(
    intersect(thisRel("draft_owner"), tupleToUserset("tenant", "author")),
    thisRel("coauthor"), tupleToUserset("tenant", "admin"))),
  "article#read": union(computed("update"), tupleToUserset("tenant", "editor"),
                        tupleToUserset("published_in", "reader")),
  "article#publish": tupleToUserset("tenant", "editor"),
};

export function tuplesFor(art: Article): Tuple[] {
  const obj = `article:${art.id}`, tenant = `tenant:${art.tenantId}`;
  const out: Tuple[] = [[obj, "tenant", tenant], ...[...art.coauthors].map((u): Tuple => [obj, "coauthor", `user:${u}`])];
  if (art.status === "draft") return [...out, [obj, "draft_owner", `user:${art.authorId}`]];
  return [...out, [obj, "published_in", tenant]];
}

export function rebacCan(store: readonly Tuple[], who: Principal, action: string, art: Article): boolean {
  return art.tenantId === who.tenantId && check(store, `article:${art.id}`, action, `user:${who.id}`);
}
```

Both ran over 10 principals, 5 articles and 6 actions: 300 cases, among them an unknown role, an unknown
action, `constructor` as both, a share to a user of another tenant, and an admin of tenant 1 whose
request names tenant 2. The runtimes agreed on every case; ABAC and ReBAC matched the rules on all of
them, and RBAC missed two, the co-author's read and update. Where each strains:

- **RBAC** has no way to say "shared with cara" short of a role per article, which is role explosion.
  `own-draft` and `published` are conditions on the article hidden in permission names; the table
  looks complete while their meaning lives in `rbac_can`.
- **ABAC** keeps the co-author list as an attribute, which works while it is a short list loaded with
  the row. Share with a team, and every decision loads the team's members too.
- **ReBAC** fits sharing and nesting, but tenant isolation is an easily omitted `intersect`: without
  it, the share of article 5 to a tenant-2 user gave read and update. The request's tenant is not a
  relationship, so `rebac_can` compares it as the other two do: without that, the tenant-1 admin got
  read, update and publish on tenant-1 articles from a request naming tenant 2. Status is not a
  relationship, so `tuples_for` turns it into tuples, and every publish writes the tuple store as well
  as the row.

### Find the bug

A user can belong to several tenants. Each request names the tenant it works in, from a subdomain or
a header, and this function builds the principal that the decision functions above receive.

```python
def principal_for(user_id: str, tenant_id: int,
                  memberships: list[tuple[str, int, str]]) -> Principal | None:  # (user, tenant, role)
    mine = [(tenant, role) for user, tenant, role in memberships if user == user_id]
    if not any(tenant == tenant_id for tenant, _ in mine):
        return None
    return Principal(user_id, tenant_id, frozenset(role for _, role in mine))
```

<details><summary>Answer</summary>

The principal gets the roles from every tenant the user belongs to, not only the one named. The
membership test is right, so outsiders are refused, but the roles are collected from `mine`, which spans
all tenants. Whoever can create a tenant, a free trial for instance, is admin there, and so becomes
admin in every tenant where they hold any role.

Reproduced by calling the code: `eve`, a reader in tenant 1 and admin of her own tenant 2, got roles
`{reader, admin}` in tenant 1, and `abac_can` and `rbac_can` let her read, update and publish ana's
draft there. With the fix her roles were `{reader}`, and all three were denied. Fix:

```python
def principal_for(user_id: str, tenant_id: int,
                  memberships: list[tuple[str, int, str]]) -> Principal | None:  # (user, tenant, role)
    roles = frozenset(role for user, tenant, role in memberships if user == user_id and tenant == tenant_id)
    return Principal(user_id, tenant_id, roles) if roles else None
```

In the ReBAC version a role is a tuple on one tenant object, so `tenant:2#admin@user:eve` says nothing
about tenant 1. The walk never sees which tenant the request names, though; that is why `rebac_can`
compares it.

</details>

## Tradeoffs & when it's wrong

**The case for RBAC.** Roles match how organisations describe access; both audit questions, which
roles Eve holds and who holds `editor`, are queries, a review flat RBAC requires (§2.1); and a few
roles can be tested exhaustively.

**The case for ABAC.** One rule states what roles cannot (ownership, status, time, amounts), and
nothing is provisioned before a new object is protected. The OWASP Authorization Cheat Sheet: "ABAC
and ReBAC should typically be preferred for application development". The cost: the list and "who"
questions, which audits and sharing screens ask.

**The case for ReBAC.** Sharing, groups and inherited access are data, not code, and Expand answers
"who". The cost is a second store to keep in step with the rows, status modelled as tuples, and
listing that needs an index of its own.

**Recommendation.** One decision function per resource type, with roles as attributes beside object
conditions, as in `abac_can`; relationships, in a table or a ReBAC engine, once access is granted per
object or inherited through containers. Evaluating them in an engine is [Policy engines](policy-engines.md).

### What would change the answer

- **Do users grant access to individual objects** (share, invite, transfer)? Then store relationships,
  ReBAC-style. If access follows only role and ownership, roles plus attributes are enough.
- **Is access inherited through nested containers** (folders, teams of teams)? Then ReBAC's
  `tuple_to_userset` fits. With one flat level, an owner or tenant attribute does it.
- **Must you answer "who can access this?"** for audit or a sharing screen? Then RBAC or ReBAC, which
  answer it from data. If no one asks, ABAC's cost there does not matter.
- **Do rules read context that no relationship holds** (time, network, status, amount)? Then those
  conditions are attributes, beside roles or relationships. If not, roles or tuples alone suffice.
- **Do roles keep multiplying, per customer or per object?** Then the varying part belongs in
  attributes or relationships. A few stable job roles favour plain RBAC.

## Failure modes & operational cost

- **Role explosion.** `editor-acme`, `coauthor-of-2`: roles that encode a tenant or an object, so that
  audits stop being readable and every new customer is a migration.
- **List and check disagree**: two encodings of one policy, so an article listed but then 404, or
  readable but never listed ([Broken object-level authorization](broken-object-level-authorization.md)).
- **Tuples and rows disagree.** A publish that skipped `published_in` hides the article from readers;
  an unpublish that left it keeps the article readable.
- **Depth limits.** A cycle of usersets, or nesting past the limit, ends the walk in a deny with no
  error: closed, but silent. Make the limit raise or log, so the denials can be counted.
- **Cost.** Role reviews (RBAC); attributes loaded for every decision (ABAC); a second store kept
  consistent with the first (ReBAC).

## Open questions / to verify

Checked in this session:

- Zanzibar §2.1–§2.4.5, §3.2.4; NIST SP 800-162 (January 2014, updates of 2019-08-02) §2.1, §2.2,
  §3.1.2.3; NIST RBAC model §2.1, §2.2, §3; OWASP Authorization Cheat Sheet, read 2026-12-19.
- Snippets, Find the bug and fix type-checked (`mypy --strict`, `tsc --strict`) and run: Python
  3.14.8, mypy 2.5.0; Node 24.24.0, TypeScript 7.1.2; the depth limit with a userset cycle in both.

Not checked: ANSI INCITS 359 itself; the NIST RBAC paper's venue (from memory, the fifth ACM Workshop
on Role-Based Access Control); the history before the NIST model in "Why it exists", from memory.
Which products answer the list question, and how, is [Policy engines](policy-engines.md).

## Sources

- [Pang et al. — Zanzibar: Google's Consistent, Global Authorization System (USENIX ATC 2019)](https://www.usenix.org/system/files/atc19-pang.pdf)
- [NIST SP 800-162 — Guide to Attribute Based Access Control (ABAC) Definition and Considerations](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-162.pdf)
- [Sandhu, Ferraiolo and Kuhn — The NIST Model for Role-Based Access Control: Towards a Unified Standard (2000)](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=916402)
- [OWASP — Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
