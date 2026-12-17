---
title: Validation at the boundary
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

Every value that enters a process from outside is untrusted until it has been
checked: request bodies, query strings, headers, queue messages, webhook payloads,
files and responses from other services. Boundary validation is the rule that this
check happens **once, at the edge**, before the value reaches a use case, and that
it produces a **typed value** that the rest of the code can rely on.

"Parse, don't validate" is Alexis King's name for the second half of that rule. A
validator answers yes or no and hands the caller back the same loosely typed data
it was given: a `dict`, an `any`, a `Record<string, unknown>`. Every function
further in has to trust that someone checked it, or check again. A parser
returns a *new, more precise* value: "a parser is just a function that consumes
less-structured input and produces more-structured output." The difference,
in King's words, "lies almost entirely in how information is preserved". The
validator learns the field is a valid email and throws that knowledge away. The
parser keeps it in the type.

In practice a parse at the boundary does four jobs:

1. **Shape.** Required fields present, types right, no unknown keys (or unknown
   keys dropped; the choice is under Tradeoffs).
2. **Format and range.** Lengths, patterns, enums, numeric bounds.
3. **Normalisation.** Trimming, lower-casing an email, applying defaults. After
   this, two spellings of one value are one value.
4. **Typing.** The output has a type the type checker knows, and nothing
   downstream accepts the raw input.

It does **not** check rules that need state ("this email is not already a
member"). Those belong to the use case, and the invariants the database enforces
whatever the application does are
[Phase 2 — Keys and constraints](../02-data/relational-fundamentals/keys-and-constraints.md).
Which fields a client may set at all is
[Phase 3 — Mass assignment / over-posting](../03-security/application-vulnerabilities/mass-assignment.md).
Why the request type is a separate shape is
[DTOs vs domain models vs DB rows](dtos-vs-domain-models.md), and value objects
that cannot be built invalid are [Domain modeling](domain-modeling.md).

## Why it exists (what came before)

The older habit is checks scattered through the code that uses the input: an
`if "email" not in body` in the handler, a `len(name) > 100` in the service, an
`isinstance` in a helper. The language-theoretic security (LangSec) community
calls this *shotgun parsing*, and King's post quotes their 2016 paper "The
Seven Turrets of Babel" for the term. The problem is not only duplication.
Because validation is interleaved with processing, a request can be half-processed
(an invite stored, an email sent) before the check that would have rejected it
runs, and no one can say which code paths saw unchecked data.

Schema libraries moved the check to one place. JSON Schema, marshmallow and Joi
describe a shape and report every violation at once. The newer generation
(Pydantic in Python, Zod in TypeScript) adds the step that makes it parsing: the
schema *is* the type. A Pydantic model is a class the type checker understands.
A Zod schema yields a static type through `z.infer`. A field added to the schema
is added to the type, so the check and the type cannot drift apart. Pydantic's
own docs state the guarantee precisely: "Pydantic guarantees the types and
constraints of the output, not the input data."

## Smallest example

The difference first, in plain Python. A validator leaves the caller holding the
same untyped dict:

```python
from typing import Any

def is_valid_invite(body: dict[str, Any]) -> bool:
    return isinstance(body.get("email"), str) and body.get("role") in ("viewer", "editor")

# if is_valid_invite(body): invite_member(body)
# invite_member still takes dict[str, Any]: untrimmed email, maybe no expiresInDays.
```

A parser for the same request, with Pydantic v2. The output is an immutable
object whose type says exactly what was checked:

```python
from typing import Annotated, Literal

from pydantic import BaseModel, ConfigDict, Field, StringConstraints, ValidationError

Email = Annotated[
    str,
    StringConstraints(strip_whitespace=True, to_lower=True, max_length=254,
                      pattern=r"^[^@\s]+@[^@\s]+$"),
]

class InviteMember(BaseModel):
    model_config = ConfigDict(extra="forbid", strict=True, frozen=True)

    email: Email
    role: Literal["viewer", "editor"]
    expires_in_days: int = Field(default=7, ge=1, le=30, alias="expiresInDays")


InviteMember.model_validate_json(b'{"email": "  Ana@Example.COM ", "role": "editor"}')
# InviteMember(email='ana@example.com', role='editor', expires_in_days=7)

try:
    InviteMember.model_validate_json(
        b'{"email": "ana@example.com", "role": "admin", "expiresInDay": 3}')
except ValidationError as e:
    print([(err["loc"], err["type"]) for err in e.errors()])
# [(('role',), 'literal_error'), (('expiresInDay',), 'extra_forbidden')]
```

The second call shows why rejecting unknown keys has value: `expiresInDay` is a
client's typo. A schema that silently drops unknown keys would accept the request
and apply the default of 7 days instead of the 3 the client asked for. Both
errors are reported at once. The transport turns them into a 422 response, whose
body is [Error taxonomy for APIs](api-error-taxonomy.md).

The same request type in TypeScript with Zod. `z.infer` derives the static type
from the schema, so there is one definition, not two:

```typescript
import { z } from "zod";

export const InviteMember = z.strictObject({
  email: z.string().trim().toLowerCase().max(254).regex(/^[^@\s]+@[^@\s]+$/),
  role: z.enum(["viewer", "editor"]),
  expiresInDays: z.number().int().min(1).max(30).default(7),
});
export type InviteMember = z.infer<typeof InviteMember>;
// { email: string; role: "viewer" | "editor"; expiresInDays: number }

export function parseInvite(body: unknown) {
  const result = InviteMember.safeParse(body);
  return result.success
    ? { ok: true as const, invite: result.data }
    : { ok: false as const, issues: result.error.issues };
}
```

The input is typed `unknown`, not `any`, so nothing can read it without going
through the schema. Both versions trim and lower-case the email before checking
its pattern, reject unknown keys, reject a string `"7"` for the number of days,
and fill in the default. One difference remains: Pydantic's strict mode rejects
the JSON number `7.0` for an `int` field, while `JSON.parse` turns `7.0` into `7`
before Zod sees it.

### Find the bug

An Express app factors the parse into a reusable middleware, so that each route
declares its schema in one place.

```typescript
// http/validate.ts
import type { RequestHandler } from "express";
import type { z } from "zod";

export function validateBody(schema: z.ZodType): RequestHandler {
  return (req, res, next) => {
    const result = schema.safeParse(req.body);
    if (!result.success) {
      res.status(422).json({ issues: result.error.issues });
      return;
    }
    next();
  };
}

// http/invites.ts
import { Router } from "express";
import { validateBody } from "./validate.js";
import { InviteMember } from "../invites/schema.js";
import type { InviteMemberService } from "../invites/service.js";

export function invitesRouter(inviteMember: InviteMemberService): Router {
  const router = Router();
  router.post("/invites", validateBody(InviteMember), async (req, res, next) => {
    try {
      const input: InviteMember = req.body;
      const invite = await inviteMember.run(input);
      res.status(201).json({ id: invite.id, expiresAt: invite.expiresAt.toISOString() });
    } catch (err) {
      next(err);
    }
  });
  return router;
}
```

<details><summary>Answer</summary>

The middleware validates and then throws the parsed value away. `result.data` is
never used, so the route handler receives the raw `req.body`, not the output of
the schema. This is "validate" in exactly the sense King warns against.

What the service gets, for a request that passes the check:

- `email` exactly as sent: `"  Ana@Example.COM "` is not trimmed or lower-cased.
  A lookup for an existing member by email misses, and the same person can be
  invited, or end up a member, twice.
- `expiresInDays` missing when the client omitted it. The schema's `.default(7)`
  applies only to the parsed output. The service reads `undefined` from a field
  typed `number`; date arithmetic with it gives an invalid date, and the
  handler's `toISOString()` throws on it.

The type annotation makes this hard to see. `req.body` is typed `any` in
Express's type definitions, so `const input: InviteMember = req.body` compiles
whatever it holds. The annotation asserts a type; it does not produce one. The
tests that post a well-formed, already-normalised body all pass.

Fix: hand the parsed value on. The smallest change is in the middleware:

```typescript
export function validateBody(schema: z.ZodType): RequestHandler {
  return (req, res, next) => {
    const result = schema.safeParse(req.body);
    if (!result.success) {
      res.status(422).json({ issues: result.error.issues });
      return;
    }
    req.body = result.data;
    next();
  };
}
```

The sturdier fix is to parse inside the handler, so the typed value is the only
one in scope and no one can reach past it to `req.body`:

```typescript
router.post("/invites", async (req, res, next) => {
  const parsed = InviteMember.safeParse(req.body);
  if (!parsed.success) {
    res.status(422).json({ issues: parsed.error.issues });
    return;
  }
  try {
    const invite = await inviteMember.run(parsed.data);
    res.status(201).json({ id: invite.id, expiresAt: invite.expiresAt.toISOString() });
  } catch (err) {
    next(err);
  }
});
```

Either way, add one test that posts an un-normalised email and omits
`expiresInDays`, and asserts what the service received.
Which concerns belong in middleware at all is [Middleware pipelines](middleware-pipelines.md).

</details>

## Tradeoffs & when it's wrong

Three choices are made here: where the check lives, how strict it is, and how the
schema is written.

**Edge parse versus checks inside the domain.** The case for parsing at the edge:
every error is found before any work is done, all of them are reported at once,
and the use case is written against a type that cannot hold bad data. The case
for putting the checks in the domain instead, in value objects and entity
constructors: a rule written there holds for every caller, including a worker or
a script that never passes through the HTTP schema, while an edge-only rule is
skipped by any entry point that forgets the schema. These are not exclusive. The
edge parse handles the wire format (field names, JSON types, defaults, unknown
keys); the domain types hold the invariants, at the cost of some limits written
twice.

**Strict versus lenient.** The case for strict (reject unknown keys, no type
coercion): typos like `expiresInDay` fail loudly instead of silently taking the
default, a string where a number belongs is a client bug worth reporting, and
the accepted surface is exactly the documented one. The case for lenient (strip
unknown keys, coerce `"7"` to `7`): a client built against a newer version of the
API keeps working against an older server, for example after a rollback; query
strings and headers are always strings, so a number there *has* to be coerced;
and Postel's "be liberal in what you accept" has kept many integrations alive.
Pydantic's default is lax coercion with unknown keys ignored, and Zod's
`z.object` strips unknown keys by default. Strictness is something you opt into.

**How the schema is written.** A schema library (Pydantic, Zod) costs a
dependency and a learning curve, and its API changes between majors. It gives
types derived from the schema, aggregated errors and tested edge cases. A
hand-written parser has no dependency, but every field is a few lines of checks
and the type is declared separately, so the two can drift. Generating both
schema and types from an OpenAPI document is a third option, which pays when
several clients need the same contract; see
[Phase 5 — OpenAPI-first design](../05-api-design/openapi-first-design.md).

Recommendation, given those cases: parse every external input at the edge with a
schema that produces the use case's input type. Reject unknown keys on bodies
from clients you deploy together with the server, and strip them where clients
upgrade independently. Coerce only fields that arrive as strings by nature.

### What would change the answer

- **Do clients upgrade on their own schedule** (mobile apps, partners), so that
  some may send fields this server version does not know? Then strip unknown
  keys rather than rejecting them, and accept that typos in optional fields go
  unnoticed.
- **Is the input a query string, path parameter, header or environment
  variable?** Then everything arrives as a string and coercion is required. Make
  it explicit per field rather than switching a whole model to lax mode, which
  also coerces JSON bodies.
- **Does the same use case run from more than one transport** (HTTP and a queue
  consumer)? Then the schema belongs to the use case's input type, not to the
  HTTP router, and every transport parses with it.
- **Does the rule need data from the database** (uniqueness, existence,
  permissions)? Then it is not boundary validation. It goes in the use case, and
  for uniqueness, in a database constraint, because a check before the insert
  races with a concurrent insert.
- **Are the payloads large batches** (a 50,000-row import)? Then parse row by row
  and collect errors up to a limit. A whole-document parse rejects everything for
  one bad row and holds it all in memory.

## Failure modes & operational cost

- **Validating and then using the raw input.** The Find the bug. The schema runs,
  its output is dropped, and normalisation and defaults never happen. A cast or
  annotation on `any` hides it from the compiler.
- **Coercion surprises.** Converting strings to booleans with the language's
  truthiness turns `"false"` into `true`: `bool("false")` in Python and
  `Boolean("false")` in JavaScript. Zod's `z.coerce.boolean()` follows JavaScript
  and also returns `true`, and `z.coerce.number()` turns an empty string into
  `0`. Use a parser that knows the accepted spellings.
- **Schema and domain drift.** The schema allows 254 characters and the value
  object 200, so a request passes the edge and fails as a 500 inside. Keep each
  limit in one constant that both use.
- **Error responses that echo too much.** Check what a library's raw error
  objects contain before returning them. Each entry of Pydantic's `errors()`
  carries the failing `input`, which may be a password sent in the wrong field;
  Zod 4's issues, in the run above, carried no input.
- **Unbounded input.** A schema with no maximum on string length or array size
  lets a client make the parser allocate as much as it likes. Body-size limits
  belong in front of the parser too.

Running cost: parsing is CPU work on every request, usually small next to I/O,
but measurable on large or deeply nested payloads. The larger cost is upkeep.
Every API change touches the schema, and a schema library's major version
upgrade touches every schema at once.

## Open questions / to verify

Checked in this session, by running the snippets in a scratch directory outside
the repository:

- Pydantic 2.14.4 (Python 3.13, `mypy --strict` clean): `BaseModel`,
  `ConfigDict(extra="forbid", strict=True, frozen=True)`, `StringConstraints`
  (`strip_whitespace`, `to_lower`, `max_length`, `pattern`), `Field(default=...,
  ge=..., le=..., alias=...)`, `model_validate_json`, and the `loc`, `type` and
  `input` keys of `ValidationError.errors()`. The outputs shown are the observed
  ones. The docs confirm that extra data is ignored by default and that lax mode
  coerces `'123'` to `123`.
- Zod 4.6.7, TypeScript 5.9.3 `--strict`: `z.strictObject`, `z.string().trim()
  .toLowerCase().max().regex()`, `z.enum`, `z.number().int().min().max()
  .default()`, `z.infer`, `safeParse` with `.data` and `.error.issues`, the
  stripping default of `z.object`, and the two `z.coerce` results above. Zod 3
  differs in places; check the installed major.
- Express 5.3.0 with `@types/express` 5.0.6: the Find the bug and both fixes
  compile and were run against a stub service. The buggy version passed the raw
  email through and answered 500 when `expiresInDays` was omitted; both fixes
  passed `ana@example.com` and `7`. `req.body` is typed `any`.

Not checked: the exact wording of library error messages, which changes between
versions, and the LangSec paper's authors and venue beyond King's citation.
`InviteMemberService.run` and the module paths are illustrative.

Candidate for `practiced`: put a schema in front of one real endpoint, then send
it a body with a typo in an optional field, a padded email and a string where a
number belongs, and record what each strictness setting does with them.

## Sources

- [Alexis King — Parse, don't validate (2019)](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/)
- [Pydantic — Models](https://pydantic.dev/docs/validation/latest/concepts/models/)
- [Pydantic — Strict mode](https://pydantic.dev/docs/validation/latest/concepts/strict_mode/)
- [Zod — Defining schemas: objects](https://zod.dev/api?id=objects)
- [LangSec — Language-theoretic security](https://langsec.org/)
