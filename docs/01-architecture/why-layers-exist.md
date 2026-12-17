---
title: Why the layers exist
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

Layers exist to fix the **direction of dependencies**, so that each kind of
change stays inside one layer. The layers themselves are described in
[Layered architecture](layered-architecture.md); this topic is about the rule
that holds them together and what happens when code breaks it.

The rule has two parts:

1. **Dependencies point one way.** Transport depends on services, services on
   repositories, and repositories on the driver. Nothing lower knows anything
   higher exists. A service never imports the web framework, and a repository
   never imports a service.
2. **Layers are closed by default.** A closed layer has to be passed through: a
   handler may not reach past the service to the repository or the pool. An
   *open* layer is one that callers are explicitly allowed to skip. The pattern
   literature calls a system with open layers "relaxed layering".

What the rule buys:

- **A change of delivery mechanism touches only transport.** Swapping Express
  for Fastify, or adding a queue consumer next to the HTTP handler, does not edit
  a single rule.
- **Every entry point gets every rule, including rules added later**, because
  the rule exists in one place and they all call it. The later rules are the
  benefit people forget, and the one skipping loses first.
- **Each layer can be tested with the one below replaced.** That only works if
  the layer below is the *only* thing it talks to.

Each kind of skip breaks something different:

| Skip | What breaks |
|---|---|
| Transport → driver (past service and repository) | Business rules get copied per entry point and drift apart |
| Service → driver (past repository) | Persistence rules the repository applies (soft delete, tenant scope) stop applying |
| Lower → upper (direction reversed) | The lower layer can no longer run without the upper one: a service that needs HTTP cannot run in a worker |

In the classic direction the service still depends on persistence code. Turning
that dependency around, so that the service owns an interface and the persistence
code implements it, is the Dependency Inversion Principle. The architecture built
on it is [Ports and adapters](ports-and-adapters.md); the principle itself is
covered in [SOLID, pragmatically](solid-pragmatically.md).

## Why it exists (what came before)

The idea is older than web backends. Dijkstra's THE multiprogramming system
(1968) was built as layers in which each level used only the levels beneath it.
He reported that this let the system be verified one level at a time. Parnas
(1972) gave the criterion that still applies: decompose a system so that each
module hides a decision likely to change, so that when the decision changes,
only that module does.

Backend layers apply Parnas's criterion to the decisions a web service makes
most often. *How do requests arrive?* is hidden in transport. *What are the
rules?* is hidden in services. *How is data stored?* is hidden in repositories.
A dependency pointing the wrong way, or a call that skips a layer, means one of
those decisions is no longer hidden. When it changes, the change spreads.

## Smallest example

Signup, written with the handler going straight to the database. Then a second
entry point arrives: a CSV import for onboarding a customer's existing staff.

```python
# transport/signup_http.py
@router.post("/signup", status_code=201)
async def sign_up(body: SignupBody) -> dict:
    email = body.email.strip().lower()
    row = await pool.fetchrow(
        "INSERT INTO users (email, name) VALUES ($1, $2) "
        "ON CONFLICT (email) DO NOTHING RETURNING id",
        email, body.name)
    if row is None:
        raise HTTPException(status_code=409, detail="email already registered")
    await mailer.send_welcome(email)
    return {"id": row["id"]}


# jobs/import_staff.py, written six months later
async def import_staff(pool, rows: list[dict]) -> None:
    for r in rows:
        await pool.execute(
            "INSERT INTO users (email, name) VALUES ($1, $2) "
            "ON CONFLICT (email) DO NOTHING",
            r["email"], r["name"])
```

Every rule in the handler was a decision nobody wrote down: normalise the email,
treat duplicates as a conflict, send a welcome mail. The import job keeps none of
them. `Ana.Silva@corp.com` from the CSV and `ana.silva@corp.com` from the web form
become two accounts. The unique constraint on `email` cannot catch it, because
the strings differ. Nobody imported from the CSV got a welcome mail. A
case-insensitive unique index would catch the duplicate in the database
([Phase 2 — Keys and constraints](../02-data/relational-fundamentals/keys-and-constraints.md)),
but nothing at that level can send the missing welcome mail.

The same thing with a service layer. Both entry points call one use case, so a
rule added later reaches both:

```typescript
// services/signUp.ts
export class EmailTaken extends Error {}

export class SignUp {
  constructor(
    private readonly users: UserRepository,
    private readonly mailer: Mailer,
  ) {}

  async run(input: { email: string; name: string }): Promise<{ id: string }> {
    const email = input.email.trim().toLowerCase();
    const user = await this.users.insertIfAbsent(email, input.name);
    if (!user) throw new EmailTaken(email);
    await this.mailer.sendWelcome(email);
    return user;
  }
}

// transport/signupHttp.ts:   await signUp.run(req.body)  -> 201, or 409 on EmailTaken
// jobs/importStaff.ts:       for (const r of rows) await signUp.run(r)  -> log and skip EmailTaken
```

The third kind of skip, a dependency pointing upward, looks harmless until the
second transport arrives:

```python
# services/invoices.py
from fastapi import HTTPException

async def void_invoice(repo, invoice_id: str) -> None:
    inv = await repo.get(invoice_id)
    if inv is None:
        raise HTTPException(status_code=404)
    ...
```

Called from a queue worker, a missing invoice now raises a web framework's
exception. A worker whose retry policy treats unknown exceptions as transient
retries a message that can never succeed. The worker also
has to install the web framework to import the module. The fix is a domain
exception (`InvoiceNotFound`) that each transport maps for itself; see
[Error design](error-design.md).

### Find the bug

Login, and the repository for the `users` table.

```typescript
// repositories/users.ts
export class UserRepository {
  constructor(private readonly pool: Pool) {}

  async findByEmail(email: string): Promise<User | null> {
    const { rows } = await this.pool.query(
      "SELECT id, email, name, password_hash FROM users WHERE email = $1 AND deleted_at IS NULL",
      [email.trim().toLowerCase()]);
    return rows[0] ?? null;
  }

  async softDelete(id: string): Promise<void> {
    await this.pool.query("UPDATE users SET deleted_at = now() WHERE id = $1", [id]);
  }
}

// transport/authHttp.ts
export function authRouter(pool: Pool, sessions: SessionStore): Router {
  const router = Router();
  router.post("/login", async (req, res, next) => {
    try {
      const { email, password } = req.body;
      const { rows } = await pool.query(
        "SELECT id, password_hash FROM users WHERE email = $1", [email]);
      const user = rows[0];
      if (!user || !(await verifyPassword(password, user.password_hash))) {
        res.status(401).json({ error: "invalid credentials" });
        return;
      }
      const sid = await sessions.create(user.id);
      res.cookie("sid", sid, { httpOnly: true, secure: true, sameSite: "lax" });
      res.status(204).end();
    } catch (err) {
      next(err);
    }
  });
  return router;
}
```

<details><summary>Answer</summary>

The login handler queries `users` directly, skipping both the service and the
repository. The repository applies `deleted_at IS NULL` to every lookup; the
handler's query does not. **A closed account can still log in and get a
session**, which matters most when "closed" meant banned or erased on request.

The same skip also loses the repository's email normalisation. Signup stores
emails lowercased (as in the example above), so a user who types
`Ana.Silva@corp.com` at login gets "invalid credentials". That one fails loudly,
in support tickets; the soft-delete one does not.

The soft-delete fault fails silently. Login tests use active users.
Account-closure tests check that `deleted_at` is set. Each layer is correct on
its own. The fault is the skip, which may even have been harmless when written,
if soft delete came later. That is the usual history: a filter gets added in the
repository, and nobody can find the queries that go around it.

Fix: route login through the layer that owns the rule, and stop handing the pool
to transport.

```typescript
export function authRouter(logIn: LogIn, sessions: SessionStore): Router { /* ... */ }

// services/logIn.ts
export class LogIn {
  constructor(private readonly users: UserRepository) {}
  async run(email: string, password: string): Promise<string | null> {
    const user = await this.users.findByEmail(email);
    if (!user || !(await verifyPassword(password, user.password_hash))) return null;
    return user.id;
  }
}
```

The structural part of the fix is the router's signature. If the composition root
never gives a handler the pool, nobody can write the skip (see
[Manual/constructor DI](manual-di.md)). A defence that does not depend on the
application is to enforce the filter in the database, with a view or row-level
security; see [Phase 2 — Soft deletes](../02-data/modeling-patterns/soft-deletes.md).

A separate issue, not caused by the skip: returning early when no user exists
makes "no such account" measurably faster than "wrong password". See
[Phase 3 — Timing attacks](../03-security/application-vulnerabilities/timing-attacks.md).

</details>

## Tradeoffs & when it's wrong

The decision is whether a particular path may skip a layer.

**The case for allowing skips (open layers).** A report, an export or an admin
list often has a shape no domain object has: twelve columns from four tables,
aggregated. Pushing it through a repository method and a service adds two files
that exist only to pass a query along, which is the sinkhole that
[Layered architecture](layered-architecture.md) warns about. The general
repository method may also fetch far more than the screen needs
([Phase 2 — Result mapping and over-fetching](../02-data/orms-and-access-layers/result-mapping-and-overfetching.md)).
At the far end, separating the read path entirely is a recognised pattern
([Phase 6 — CQRS](../06-async-and-distributed/cqrs.md)). For a service that only
ever has an HTTP front end, letting services raise HTTP errors also removes a
mapping layer and matches many framework tutorials.

**The case for closed layers.** Every skip opts out of whatever the skipped layer
enforces, *including rules added after the skip was written*. Today's code being
correct is not enough. A tenant filter, a soft-delete filter, an audit write or a
cache invalidation added to the repository next year will not reach the skips,
and whoever adds it cannot find them. Closed layers also make the rule checkable
by a machine: "nothing outside `repositories/` imports the driver" is one lint
rule in CI. "Reads may skip, sometimes" can only be checked by a person.

Recommendation, given both cases: writes never skip. A read may skip to a
dedicated query object, but only if that object lives in the persistence layer
and applies the same scoping rules, or if the database enforces them. Keep
transport types out of services once a second entry point exists or is
plausible. That is cheaper to do on day one than to retrofit.

### What would change the answer

- **Does the path write?** If so, it does not skip. Writes carry the invariants,
  side effects and audit records that live in the service.
- **Does the skipped layer apply a filter every query must have** (tenant,
  soft delete, visibility)? If so, do not skip, unless the database enforces the
  filter itself with views or row-level security. A filter enforced only by
  convention will be missed.
- **Is it a read whose shape matches no domain object** (report, export,
  dashboard)? Then a dedicated query in the persistence layer is fine. It skips
  the service, not the scoping.
- **Is there, or will there soon be, a second transport** (worker, CLI, gRPC)?
  Then keep HTTP types out of services now. Every service that raises an HTTP
  error needs editing when the second transport arrives.
- **Can you enforce the dependency rule in CI** with an import linter? If so,
  allowing a named open layer is safe, because the exception is written down. If
  not, every allowed skip becomes a precedent, and the next one will not be
  reviewed.

## Failure modes & operational cost

- **Drift between copies.** The signup example: two entry points, two versions
  of the rules, and duplicate data that someone has to merge by hand later.
- **Security bypass.** Soft-delete, tenant and ownership filters skipped by a
  direct query. Ownership checks in particular belong at a defined enforcement
  point ([Phase 3 — Enforcement points](../03-security/authorization/enforcement-points.md)).
  A query that skips that point becomes an
  [IDOR](../03-security/authorization/broken-object-level-authorization.md).
- **Cache and audit gaps.** A write that skips the service skips its cache
  invalidation, so readers see stale data, and skips its audit record
  ([Phase 3 — Audit logging](../03-security/data-protection-and-operations/audit-logging.md)).
- **Circular imports from reversed dependencies.** A repository that imports a
  service, while the service imports the repository, often fails at import time
  in Python (a `from module import name` cycle does; plain `import module` may
  not). In TypeScript the symptom depends on the module system: an `undefined`
  import, or an error about accessing a binding before initialisation. Either
  way the error names the module, not the design mistake.
- **Enforcement cost.** An import linter adds a CI step and an exceptions file
  someone must keep honest. Without one, layering decays one reasonable-looking
  shortcut at a time.

## Open questions / to verify

Not checked against primary docs in this session:

- node-postgres (`pg`): `Pool.query(text, values)` resolving to `{ rows }`.
  Whether `pool.query` exists was checked in the node-postgres docs, but not its
  return typing.
- Express: `Router()`, `req.body` (requires a body-parsing middleware such as
  `express.json()`), `res.cookie(name, value, { httpOnly, secure, sameSite })`,
  `res.status().end()`, and `next(err)`.
- FastAPI: `HTTPException(status_code=..., detail=...)` and the route decorator
  form in the Python snippet. `SignupBody` is assumed to be a Pydantic model.
- asyncpg: `Pool.fetchrow` / `Pool.execute` with `$1` placeholders (existence
  checked, signatures not).
- `ON CONFLICT (email) DO NOTHING RETURNING id` returning no row on conflict is
  believed to be standard PostgreSQL behaviour; confirm against the `INSERT` docs.
- Exact failure behaviour of circular imports: the wording of the Python
  "partially initialized module" error, and ES modules versus CommonJS behaviour
  in the TypeScript output being used.
- Configuration syntax for import-linter (Python), dependency-cruiser (TS) and
  ESLint's `no-restricted-imports`. All three are believed able to express
  "nothing outside `repositories/` imports the driver"; not tried.
- Terminology: "relaxed layered system" is from Buschmann et al., *POSA* volume
  1. "Closed" and "open" layers is Richards' wording. Neither was rechecked.

Candidate for `practiced`: add an import-linter or dependency-cruiser rule that
forbids driver imports outside the repository folder to a small service. Then
count what it flags.

## Sources

- [E. W. Dijkstra — The structure of the "THE"-multiprogramming system (EWD196, 1968)](https://www.cs.utexas.edu/~EWD/ewd01xx/EWD196.PDF)
- [D. L. Parnas — On the criteria to be used in decomposing systems into modules (CACM, 1972)](https://dl.acm.org/doi/10.1145/361598.361623)
- [Martin Fowler — Presentation Domain Data Layering](https://martinfowler.com/bliki/PresentationDomainDataLayering.html)
- [Martin Fowler — CQRS](https://martinfowler.com/bliki/CQRS.html)
- [Robert C. Martin — The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) (the dependency rule)
- Frank Buschmann et al., *Pattern-Oriented Software Architecture, Volume 1* (Wiley, 1996), the Layers pattern
- [import-linter](https://import-linter.readthedocs.io/)
- [dependency-cruiser](https://github.com/sverweij/dependency-cruiser)
- [ESLint — no-restricted-imports](https://eslint.org/docs/latest/rules/no-restricted-imports)
- [node-postgres — Pool](https://node-postgres.com/apis/pool) and [Express 4.x API](https://expressjs.com/en/4x/api.html)
