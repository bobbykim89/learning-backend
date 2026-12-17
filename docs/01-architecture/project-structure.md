---
title: Project structure
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

Two decisions about where code lives in one deployable backend:

1. **What the top-level folders are.** *Layer-first* puts each kind of
   responsibility at the top: `handlers/`, `services/`, `repositories/`.
   *Feature-first* (also called package by feature) puts each business area at
   the top: `orders/`, `billing/`, `catalog/`. Each area is layered inside. The layers
   themselves are [Layered architecture](layered-architecture.md); this topic is
   only about which axis the folders follow.
2. **Whether the feature folders are enforced boundaries.** A **modular
   monolith** is feature-first code where each module has three properties,
   checked by a machine rather than by goodwill:
   - **A public API.** One entry file (`__init__.py`, `index.ts`) declares what
     other modules may call. Everything else in the module is private.
   - **Imports only through that API.** A rule in CI fails the build when
     `billing` imports a file inside `orders` other than its entry point.
   - **Its own data.** The module's tables are read and written only by its
     own code. Other modules ask it through its API, or keep their own copy of the
     data they need.

It is still one process, one deploy and usually one database. The boundaries
are the ones a service split would use, without the network. Whether and when
to cross that line is [When to split a service](when-to-split-a-service.md).

Most modular monoliths also have a **platform** folder: the connection pool,
logging, config loading and the HTTP server setup. Every module may import
platform code, and platform code imports no module.

## Why it exists (what came before)

Layer-first is the shape many frameworks generate. Rails puts every model in
`app/models` and every controller in `app/controllers`, and many Express and
Spring tutorials do the equivalent. It reads well while there are ten files per
folder. At two hundred, one feature's change touches every top-level folder,
and nothing in the tree says which services belong to billing.

Fowler's 2015 note on presentation-domain-data layering states the turn: "once
any of these layers gets too big you should split your top level into domain
oriented modules which are internally layered." Django had already grouped code
this way as "apps", though nothing stops one app from importing another's
internals.

Microservices, popularised around 2014, enforced boundaries by putting a network
between them. The modular monolith is the reaction that keeps the boundaries and
drops the network. Shopify's 2019 write-up describes "a system where all of the
code powers a single application" with "strictly enforced boundaries between
different domains". Each component there "took exclusive ownership of its
associated data". The idea underneath is Parnas's information hiding, covered
in [Why the layers exist](why-layers-exist.md). A module's public API is the part
that may not change without notice.

## Smallest example

The same service in both layouts:

```text
layer-first                     feature-first (modular monolith)
app/                            app/
  handlers/                       orders/
    orders.py                       __init__.py      public API
    billing.py                      _http.py
  services/                         _service.py
    orders.py                       _repository.py
    billing.py                    billing/
  repositories/                     __init__.py
    orders.py                       _http.py
    billing.py                      _invoices.py
  main.py                         platform/          pool, logging, config
                                  main.py            composition root
```

In Python, the module's `__init__.py` is its public API, and a leading
underscore marks everything else private:

```python
# app/orders/__init__.py
from app.orders._service import OrderId, Orders, OrderSummary, build

__all__ = ["OrderId", "Orders", "OrderSummary", "build"]
```

`build(pool)` constructs the module's repository and service and returns an
`Orders` object. The [composition root](manual-di.md) calls it, so even
`main.py` never touches `_repository.py`. The underscore is only a convention
until a tool checks it. import-linter's `private_modules` contract fails CI when a
module imports another package's underscore modules:

```ini
# .importlinter
[importlinter]
root_package = app

[importlinter:contract:modules]
name = Modules import each other only through the package root
type = private_modules
```

In TypeScript, `index.ts` is the public API. It exports a factory and types, and
never the repository:

```typescript
// src/modules/orders/index.ts
export { createOrders } from "./module.js";
export type { Orders, OrderId, OrderSummary } from "./module.js";

// src/modules/orders/module.ts (the interface other modules see)
export type OrderId = string;
export type OrderSummary = { id: OrderId; status: "placed" | "delivered" | "cancelled" };
export interface Orders {
  place(customerId: string, lines: { sku: string; qty: number }[]): Promise<OrderId>;
  cancel(orderId: OrderId): Promise<void>;
  refundLine(orderId: OrderId, lineId: string): Promise<void>;
  get(orderId: OrderId): Promise<OrderSummary | undefined>;
}
```

`createOrders(db)` is the counterpart of Python's `build`. dependency-cruiser
enforces the boundary. The rule captures the importing module's folder
as `$1`, and it allows imports within that folder and of any module's
`index.ts`:

```javascript
// .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    {
      name: "modules-only-through-index",
      severity: "error",
      from: { path: "^src/modules/([^/]+)/" },
      to: {
        path: "^src/modules/[^/]+/",
        pathNot: ["^src/modules/$1/", "^src/modules/[^/]+/index\\.ts$"],
      },
    },
  ],
  options: { tsConfig: { fileName: "tsconfig.json" } },
};
```

### Find the bug

The monthly invoice in the billing module of the TypeScript service above. The
dependency-cruiser rule runs in CI and passes. A partial refund is recorded as a
row in `order_adjustments`; `total_cents` never changes after an order is placed.

```typescript
// src/platform/db.ts
export interface Db {
  query<T>(sql: string, params: unknown[]): Promise<T[]>;
}

// src/modules/billing/monthlyInvoice.ts
import type { Db } from "../../platform/db.js";

export type InvoiceLine = { orderId: string; amountCents: number };
export type Invoice = { customerId: string; lines: InvoiceLine[]; totalCents: number };

export function createMonthlyInvoice(db: Db) {
  return async (customerId: string, from: Date, to: Date): Promise<Invoice> => {
    const rows = await db.query<{ id: string; total_cents: number }>(
      `SELECT id, total_cents FROM orders
        WHERE customer_id = $1 AND status = 'delivered'
          AND delivered_at >= $2 AND delivered_at < $3
        ORDER BY delivered_at`,
      [customerId, from, to],
    );
    const lines = rows.map((r) => ({ orderId: r.id, amountCents: r.total_cents }));
    return { customerId, lines, totalCents: lines.reduce((sum, l) => sum + l.amountCents, 0) };
  };
}
```

<details><summary>Answer</summary>

Billing reads the `orders` table directly. The module boundary holds for
imports and is broken for data, and the CI rule cannot see it: a SQL string is
not an import.

The first cost is a wrong invoice today. What an order is worth to billing is
orders' rule: the total minus its adjustments. Billing reads `total_cents`
alone, so a customer who was refunded one line of a delivered order is invoiced
for the full order. Every test of the invoice passes if its fixture orders have
no refunds.

The second cost comes later. The orders team owns that table and believes its
public API is the only way in. When they rename a status, split a table or move
adjustments, billing breaks without a compile error, and nothing in the orders
code shows that billing depends on the schema. The same query is also what stops
either module from ever becoming its own service.

The tempting fix, adding `LEFT JOIN order_adjustments` to billing's query, copies
the rule into a second module. Instead, billing asks orders the question it
needs answered, in one call:

```typescript
// src/modules/orders/module.ts: added to Orders
billableDeliveries(customerId: string, from: Date, to: Date):
  Promise<{ orderId: OrderId; billableCents: number }[]>;

// src/modules/billing/monthlyInvoice.ts
import type { Orders } from "../orders/index.js";

export function createMonthlyInvoice(orders: Orders) {
  return async (customerId: string, from: Date, to: Date): Promise<Invoice> => {
    const delivered = await orders.billableDeliveries(customerId, from, to);
    const lines = delivered.map((d) => ({ orderId: d.orderId, amountCents: d.billableCents }));
    return { customerId, lines, totalCents: lines.reduce((sum, l) => sum + l.amountCents, 0) };
  };
}
```

The method answers a question in orders' own terms, what is billable, rather
than exposing its tables. The adjustment arithmetic stays in one place, inside
orders, next to the code that writes adjustments. To make the data boundary checkable rather than
conventional, give each module its own database schema and a role that can
reach only that schema. If billing connects with its own role, a query like the
original fails with a permission error in the first test run.

</details>

## Tradeoffs & when it's wrong

Two decisions: which axis the folders follow, and whether to pay for enforced
module boundaries.

**The case for layer-first.** Every file of a kind sits together, so the
conventions are easy to see and to copy. A new person learns one layout, not one
per module. A small service with one business area has no second feature to
separate, and feature folders there are a single folder with extra nesting.
Some frameworks and code generators assume the layout, and fighting them costs
more than it saves.

**The case for feature-first.** A change to one feature stays in one folder,
which is how changes and code reviews actually arrive. Deleting a feature is
deleting a folder. Ownership maps to folders, so a CODEOWNERS file can give each
team its module. The tree says what the system does, not which framework it
uses. Fowler's turn above is this argument at scale.

**The case for enforcing the boundaries (modular monolith).** Unenforced
feature folders decay one convenient import at a time, and each import is
reasonable when it is written. Enforced boundaries keep the option of a later
split open at almost no runtime cost: in-process calls, one transaction when two
modules need it, one deploy. They also make the cost of a wrong boundary small.
Moving code between modules is a refactor in one repository. Moving it between
services is a migration.

**The case against enforcing them.** Every cross-module need becomes an API
method that someone designs and maintains, even when a join would be one line.
Early boundaries are often wrong, as Fowler notes for services, and an enforced
wrong boundary makes the code bend around it. The rules and their exception lists
are CI configuration that someone has to own. A small team that all works in
every module gets little from rules meant to separate owners.

Recommendation, given those cases: start feature-first once a service has two
business areas, layer inside each, and keep a platform folder for the technical
code. Turn on import enforcement when a second team, or a second
person who owns a module, arrives. Treat each module's tables as private from the
start, because data coupling is the hardest kind to undo later.

### What would change the answer

- **Is there one business area, and is it likely to stay that way?** Then
  layer-first is fine. Feature folders add nesting with nothing to separate.
- **Do several teams, or several clear owners, change the same codebase?** Then
  go feature-first with enforced boundaries, and give each module a code owner.
  Unenforced boundaries between owners decay fastest.
- **Is a later split into services a real possibility?** Then enforce data
  ownership now, with per-module schemas or at least no cross-module joins.
  Shared tables are what make extraction expensive.
- **Does the framework generate or assume layer-first folders?** Then keep its
  layout inside each module rather than fighting it at the top level.
- **Is the domain still unknown?** Then keep modules few and coarse, and expect
  to move code between them. The enforcement rule should make that move a
  visible change, not prevent it.

## Failure modes & operational cost

- **Import-only enforcement.** The Find the bug: the linter passes while modules
  share tables. Shopify's in-house tool, Wedge, counted cross-component data
  associations as violations for this reason.
- **The shared folder that eats the codebase.** `common/` or `utils/` starts with
  date helpers. A year later it holds business rules that two modules needed, and
  every module depends on it. Platform code is technical only. A business concept
  two modules share is a sign that the boundary is wrong, or that one module owns
  the concept and the other should call it.
- **The exceptions file.** Each "temporary" ignore entry in the linter config is a
  boundary that no longer exists. Count the entries over time, and treat a rising
  count as the signal.
- **Cycles between modules.** `orders` calls `billing`, which calls `orders`.
  Both pass the rule, because each uses the other's public API, and the import
  cycle fails the way [Why the layers exist](why-layers-exist.md) describes.
  Break the cycle with an event, or by moving the shared concept into the module
  that owns it.
- **Facade bloat.** A public API that grows one method per caller's query turns
  into a second repository. When most of a module's API serves one other module,
  the boundary is probably in the wrong place.

The running cost is a CI step, a public API per module that needs designing and
reviewing, and some loss of convenient joins. The runtime cost is close to zero.

## Open questions / to verify

Checked in this session:

- import-linter 2.17: the `private_modules` contract type, with the config
  above, passes the layout shown and fails on `app.billing._invoices ->
  app.orders._repository`.
- dependency-cruiser 18.9.1 with TypeScript 5.9.3: the rule above passes an
  `index.ts` import and fails on a deep import. With TypeScript 7.0.2 it printed a
  warning and checked nothing.
- The Fowler and Shopify quotations, and Wedge's treatment of data coupling.

Not checked:

- Which TypeScript versions dependency-cruiser supports; only 5.9.3 and 7.0.2
  were run.
- The `private_modules` contract may not exist in older import-linter releases. A
  `forbidden` contract per pair of modules is the older alternative.
- Whether Wedge, or Shopify's later open-source tool packwerk, is still in use.
- Per-module Postgres schemas and roles with one connection pool per module:
  the pool count and the grants needed for migrations were not tried.
- `Db`, `createOrders` and the `orders` columns are illustrative.

Candidate for `practiced`: add the dependency-cruiser or import-linter rule to a
two-module service, then grep the SQL for table names owned by the other module.
Count what each check finds.

## Sources

- [Martin Fowler — Presentation Domain Data Layering (2015)](https://martinfowler.com/bliki/PresentationDomainDataLayering.html)
- [Kirsten Westeinde — Deconstructing the Monolith (Shopify Engineering, 2019)](https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity)
- [D. L. Parnas — On the criteria to be used in decomposing systems into modules (CACM, 1972)](https://dl.acm.org/doi/10.1145/361598.361623)
- [import-linter documentation](https://import-linter.readthedocs.io/)
- [dependency-cruiser — rules reference (group matching)](https://github.com/sverweij/dependency-cruiser/blob/main/doc/rules-reference.md)
- [Django — Applications](https://docs.djangoproject.com/en/stable/ref/applications/)
