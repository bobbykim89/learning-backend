---
title: DTOs vs domain models vs DB rows
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

One business concept, such as an account, usually has three shapes in a backend:

- **The wire shape (DTO).** Request and response bodies: the API contract. It
  carries only what clients may send or see, in the API's naming and formats
  (`createdAt` as an ISO string). It changes when the API is versioned, at the
  pace of its slowest client.
- **The domain model.** What the rules operate on: typed values, enums, value
  objects, invariants ([Domain modeling](domain-modeling.md)). It carries what the
  rules need, including fields no client should see, like a fraud score. It
  changes when the rules change.
- **The persistence shape (DB row or ORM entity).** What the database stores:
  normalised columns, foreign keys, audit and soft-delete columns, the password
  hash. It changes with schema migrations.

"Collapsing" means letting one type play two or three of these roles: serialising
the ORM entity as the response, deserialising the request body straight into the
entity, or shaping the domain model around the table. Each shape changes for a
different reason, on a different schedule, for different people. That is the
one-reason-to-change argument from [SOLID, pragmatically](solid-pragmatically.md)
applied to data.

Keeping them apart has a price: mapping code between each pair, and the work of
keeping that code in step when a field is added. This topic owns that tradeoff.
Neighbours own the rest:
[Validation at the boundary](boundary-validation.md) owns parsing request bodies
into typed values;
[Phase 3 — Mass assignment](../03-security/application-vulnerabilities/mass-assignment.md)
owns the over-posting attack; and mapping query results efficiently is
[Phase 2 — Query result mapping and avoiding over-fetching](../02-data/orms-and-access-layers/result-mapping-and-overfetching.md).

## Why it exists (what came before)

The Data Transfer Object is a pattern from Fowler's *Patterns of Enterprise
Application Architecture* (2002). It was invented for remote calls: "their whole
purpose is to shift data in expensive remote calls", by batching many fields into
one coarse-grained object. Fowler later warned against using DTOs inside a single
process, where the mapping is all cost. He quotes Randy Stafford on that mapping
work: "It's significant, and it's painful." He makes one exception that matters
here: a separate presentation shape is worth it when there is "a significant
mismatch between the model in your presentation layer and the underlying domain
model".

A public HTTP API is exactly that mismatch. It is a remote interface to clients you
do not deploy, which is the DTO's original job. Meanwhile the Active Record style
of Rails and Django put the table, the rules and the JSON close together (Rails'
`to_json`, Django REST framework's `ModelSerializer`), which was very productive until the
table held something the API should not return. Over-exposure of object
properties is a standing entry in the OWASP API Security Top 10.

## Smallest example

The three shapes of an account in Python, with the two mappings that matter:

```python
from dataclasses import dataclass
from datetime import datetime
from enum import Enum
from typing import TypedDict

# Persistence: everything the table holds
@dataclass(frozen=True)
class AccountRow:
    id: str
    email: str
    display_name: str
    password_hash: str
    plan: str
    risk_score: float
    billing_customer_id: str | None
    created_at: datetime
    deleted_at: datetime | None

# Domain: what the rules need, typed
class Plan(Enum):
    FREE = "free"
    PRO = "pro"
    ENTERPRISE = "enterprise"

@dataclass
class Account:
    id: str
    email: str
    display_name: str
    plan: Plan
    risk_score: float
    billing_customer_id: str | None
    created_at: datetime

# Wire: what clients may see
class AccountResponse(TypedDict):
    id: str
    email: str
    displayName: str
    plan: str
    createdAt: str

def account_from_row(row: AccountRow) -> Account:
    return Account(
        id=row.id, email=row.email, display_name=row.display_name,
        plan=Plan(row.plan), risk_score=row.risk_score,
        billing_customer_id=row.billing_customer_id, created_at=row.created_at,
    )

def account_response(account: Account) -> AccountResponse:
    return {
        "id": account.id,
        "email": account.email,
        "displayName": account.display_name,
        "plan": account.plan.value,
        "createdAt": account.created_at.isoformat(),
    }
```

What each boundary drops: `password_hash` and `deleted_at` stop at the repository
(soft-deleted rows are never loaded). `risk_score` and `billing_customer_id`
reach the domain, where fraud and billing rules use them, and stop at the
response. A new column is private until someone adds it to a mapper on purpose.

The TypeScript domain and wire types, with the row mapping. The repository's
query selects only the columns listed:

```typescript
export type Plan = "free" | "pro" | "enterprise";

export type Account = {
  id: string;
  email: string;
  displayName: string;
  plan: Plan;
  riskScore: number;
  billingCustomerId: string | null;
  createdAt: Date;
};

export type AccountResponse = {
  id: string;
  email: string;
  displayName: string;
  plan: Plan;
  createdAt: string;
};

type AccountRow = {
  id: string; email: string; display_name: string; plan: Plan;
  risk_score: number; billing_customer_id: string | null; created_at: Date;
};

export function accountFromRow(row: AccountRow): Account {
  return {
    id: row.id,
    email: row.email,
    displayName: row.display_name,
    plan: row.plan,
    riskScore: row.risk_score,
    billingCustomerId: row.billing_customer_id,
    createdAt: row.created_at,
  };
}
```

### Find the bug

The response mapper and the handler that uses it, with the types above.

```typescript
// accounts/responses.ts
export function toAccountResponse(account: Account): AccountResponse {
  return { ...account, createdAt: account.createdAt.toISOString() };
}

// accounts/http.ts
export function accountsRouter(accounts: AccountService): Router {
  const router = Router();
  router.get("/me", async (req, res, next) => {
    try {
      const account = await accounts.get(req.user.id);
      res.json(toAccountResponse(account));
    } catch (err) {
      next(err);
    }
  });
  return router;
}
```

<details><summary>Answer</summary>

`GET /me` returns `riskScore` and `billingCustomerId`. The spread copies every
property of the domain object into the response, and `res.json` serialises every
property the object has.

The return type does not prevent this. TypeScript reports unknown properties
("excess property checks") only for properties written out in an object literal.
Properties that arrive through a spread are not checked, so
`{ ...account, createdAt: ... }` is accepted as an `AccountResponse` even though it
carries two extra fields. Adding `satisfies AccountResponse` does not catch it
either. Types are erased at runtime, so `AccountResponse` cannot strip anything.
The mapper looks like a DTO boundary, and it is a pass-through.

It gets worse over time. Every field added to `Account` later, such as an internal
note or a support flag, is published by this endpoint without anyone touching it.
The DTO type exists precisely so that new fields are private by default, and the
spread reverses that.

Fix: build the response from an explicit list of fields.

```typescript
export function toAccountResponse(account: Account): AccountResponse {
  return {
    id: account.id,
    email: account.email,
    displayName: account.displayName,
    plan: account.plan,
    createdAt: account.createdAt.toISOString(),
  };
}
```

Then add one test per response type that asserts its exact set of keys, so a
leak shows up as a failing test rather than in a client's network tab. A
response schema that filters the output does the same job; FastAPI's
`response_model`, under Tradeoffs below, is one.

</details>

## Tradeoffs & when it's wrong

**The case for separate shapes.** The API contract stops being a side effect of
the schema. A column can be renamed, split or dropped in a migration without a
breaking API change, and an API field can be versioned without touching the
table. New columns are private by default. The domain model can use value
objects, enums and private state without the ORM's demands (public setters,
no-argument constructors, nullable fields left over from a migration), which pull
a model towards the anemic shape described in
[Transaction script vs domain model](transaction-script-vs-domain-model.md). Each shape
can be tested on its own, and a response type doubles as documentation of the
contract.

**The case for collapsing.** Three types and two or three mappers per concept is
a lot of code, and in a CRUD service most of it copies fields with the same names.
Every new field is a change in three types and two mappers, and forgetting one
is a bug of its own: a field that is saved but never returned, or returned but
never saved. Modern tools narrow the gap. ORMs map value objects and private
fields, and some frameworks filter the response through a declared schema:
FastAPI's documentation says a declared return type or `response_model` will
"limit and filter the output data" to the declared fields. For an internal admin
tool with one client deployed alongside it, the table *is* the API, and
separating them buys little.

Recommendation, given those cases: always keep a separate response shape for any
API with clients you do not deploy, and build it by listing fields, because
over-exposure is the failure that costs most and is hardest to take back. Keep the
domain model separate from the row when the domain has invariants or types the
ORM cannot map without weakening them. Otherwise let the ORM entity double as the
domain model and save one mapping.

### What would change the answer

- **Is the API consumed by clients you cannot redeploy** (mobile apps, partners,
  public users)? Then keep a separate response shape. The schema will change
  faster than they can.
- **Does the table hold anything clients must never see** (hashes, internal
  scores, soft-delete flags, provider IDs)? Then never serialise the row or the
  domain object directly; map to a DTO by explicit field list.
- **Is it an internal CRUD endpoint, with one client deployed together with the
  service?** Then one shape plus a declared response schema is cheaper. Split it
  when the first field needs to differ.
- **Does the domain need invariants or value objects that the ORM can only map
  with public setters?** Then separate the domain model from the row. If the ORM
  maps them faithfully, let the entity be the domain model.
- **Do the shapes change on different schedules** (migrations weekly, API
  versions yearly)? Then separate them, so a change to one does not force a
  release of the other.

## Failure modes & operational cost

- **Over-exposure.** The Find the bug. A row or domain object serialised whole,
  directly or through a spread, publishes every field it has and every field
  added to it later.
- **Mapping drift.** A field added to the row and the domain model but not to
  the domain-to-row mapper is silently never saved; one missing from the
  response mapper is silently never returned. Round-trip tests (domain to row
  and back, compared for equality) catch the first kind.
- **Lazy loads during serialisation.** An ORM entity handed to the serialiser
  triggers a query per relation it touches. See
  [Phase 2 — The N+1 problem](../02-data/orms-and-access-layers/n-plus-one.md).
- **Request bodies bound to entities.** Deserialising a request straight into
  the entity lets clients set fields they should not. That is Phase 3's
  mass-assignment topic.
- **Logic in mappers.** A mapper that computes a discount or defaults a status
  has become a hidden business rule. Mappers should copy and convert, nothing
  else.

Running cost: mapping is cheap at runtime next to the I/O around it. The cost is
code and attention. Every field is touched in up to five places, and the tests
that keep the mappers honest have to be maintained.

## Open questions / to verify

Checked in this session:

- Fowler's LocalDTO entry: the remote-call purpose, the Stafford quote, and the
  presentation-mismatch exception.
- FastAPI's response-model documentation: a declared return type or
  `response_model` filters the output to the declared fields.
- TypeScript (5.9.3, `--strict`): properties from a spread are not subject to
  excess property checks, with or without `satisfies`, while the same property
  written out in a literal is an error. The snippets compile.
- The Python example type-checks under `mypy --strict` (mypy 2.5.0).

Not checked:

- Express: `Router()`, `req.user` (set by authentication middleware, not by
  Express, plus a type declaration), `res.json` serialising with `JSON.stringify`,
  and `next(err)`.
- The OWASP API Security Top 10 entry covering object-property exposure, and its
  current numbering and name.
- Django REST framework's `ModelSerializer` with `fields = "__all__"` exposing new
  columns automatically: believed, not checked against the current docs.
- `AccountService.get` is an illustrative interface.

Candidate for `practiced`: add a key-set test for every response type in a real
service, then add a column to the table and confirm that no response changes.

## Sources

- Martin Fowler, *Patterns of Enterprise Application Architecture* (Addison-Wesley, 2002), Data Transfer Object
- [Martin Fowler — Local DTO](https://martinfowler.com/bliki/LocalDTO.html)
- [FastAPI — Response Model, Return Type](https://fastapi.tiangolo.com/tutorial/response-model/)
- [TypeScript Handbook — Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)
- [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
