---
title: SOLID, pragmatically
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

Five object-oriented design principles that Robert C. Martin gathered in the late
1990s and early 2000s. Three are his own formulations (S, I, D); Open/Closed and
Liskov Substitution he borrowed and restated. Taken together they are about one
thing: how far a change spreads.

- **S: Single Responsibility.** "Each software module should have one and only one
  reason to change." Martin later made it explicit that a reason to change is a
  person or group who asks for changes: "Gather together the things that change for
  the same reasons. Separate those things that change for different reasons."
- **O: Open/Closed.** A module should be open for extension and closed for
  modification. You add behaviour by adding code, not by editing code that already
  works. Bertrand Meyer stated it first, in terms of inheritance. Martin restated it
  in terms of abstractions and polymorphism.
- **L: Liskov Substitution.** Anything that claims to be a `T` must be usable
  wherever a `T` is expected, without the caller noticing. From Barbara Liskov's
  work on data abstraction, made precise by Liskov and Wing as *behavioural*
  subtyping: a subtype may not demand more from its callers (stronger
  preconditions) or promise less (weaker postconditions) than the type it stands in
  for.
- **I: Interface Segregation.** Clients should not depend on methods they do not
  use. Split a fat interface into the pieces each client needs.
- **D: Dependency Inversion.** High-level policy should not depend on low-level
  detail; both depend on an abstraction, and the abstraction belongs to the policy
  side. A use case that needs to send mail owns a `SendsEmail` interface, and the
  vendor client implements it.

D is the one most often confused with something else. It is not dependency
injection: DI is how a collaborator arrives, and DIP is who owns the type it
arrives as ([Inversion of Control and DI](inversion-of-control-and-di.md)). The
architecture that applies DIP to every external dependency is
[Ports and adapters](ports-and-adapters.md).

This topic's question is which of the five earn their keep in a Python or
TypeScript backend, and which are mostly history.

## Why it exists (what came before)

Each principle answers a cost that was sharp in the C++ and Java codebases of the
1990s:

- **Recompilation and redeployment.** In C++, a change to a header recompiled every
  file that included it. A fat interface used by twenty clients meant twenty
  rebuilds for one client's change. ISP in particular was partly a build-time
  concern.
- **Inheritance as the main reuse tool.** Meyer's Open/Closed (1988) assumed you
  extended a class by subclassing it. Deep hierarchies made LSP violations common,
  because a subclass could override a method and quietly change what it meant.
- **Cohesion and coupling.** SRP is Martin's name for older ideas. His own account
  traces it to Parnas's 1972 paper on decomposing systems into modules, to
  Dijkstra's separation of concerns, and to Constantine's coupling and cohesion.

Python and TypeScript change the cost of several of these. Neither language has
header recompilation, and both let a consumer declare a narrow interface that an
existing class satisfies without editing it (structural typing; see
[Composition over inheritance; protocols](composition-and-protocols.md)). Some of
SOLID's ceremony was paying for problems these languages do not have.

## Smallest example

SRP, read as "one actor per module". An invoice class that serves three groups of
people:

```python
# Before: finance, marketing and the schema owner all edit this class
class Invoice:
    def total_cents(self) -> int: ...        # tax and discount rules (finance)
    def render_email(self) -> str: ...       # wording and layout (marketing)
    def save(self, conn: Connection) -> None: ...  # columns and SQL (schema owner)


# After: one module per actor
# billing/pricing.py
from dataclasses import dataclass

@dataclass(frozen=True)
class InvoiceTotals:
    subtotal_cents: int
    tax_cents: int
    total_cents: int

def price_invoice(lines: list[InvoiceLine], tax_rate_bp: int) -> InvoiceTotals:
    subtotal = sum(line.unit_cents * line.quantity for line in lines)
    tax = subtotal * tax_rate_bp // 10_000
    return InvoiceTotals(subtotal, tax, subtotal + tax)

# billing/invoice_email.py: depends on pricing's output, not on its rules
def render_invoice_email(invoice: InvoiceRecord, totals: InvoiceTotals) -> str: ...
```

A tax change now touches `pricing.py` and its tests, and cannot break the email
template. The split follows who asks for changes, not a count of methods.

ISP and DIP together: the consumer declares the one method it uses, and the vendor
wrapper satisfies it without importing anything from billing.

```python
# billing/send_invoice.py
from typing import Protocol

class SendsEmail(Protocol):
    def send(self, to: str, subject: str, html: str) -> None: ...

class SendInvoice:
    def __init__(self, invoices: InvoiceRepository, mail: SendsEmail):
        self._invoices = invoices
        self._mail = mail

    def __call__(self, invoice_id: str) -> None:
        invoice = self._invoices.get(invoice_id)
        totals = price_invoice(invoice.lines, invoice.tax_rate_bp)
        self._mail.send(invoice.email, f"Invoice {invoice.number}",
                        render_invoice_email(invoice, totals))
```

The mail provider's client may have twenty methods (templates, bounces,
suppression lists). `SendInvoice` depends on one, and its test fake has one. The
TypeScript version is the same shape, and a plain object literal is a valid fake:

```typescript
// billing/sendInvoice.ts
export interface SendsEmail {
  send(to: string, subject: string, html: string): Promise<void>;
}

// test
const sent: Array<{ to: string; subject: string }> = [];
const mail: SendsEmail = {
  async send(to, subject) { sent.push({ to, subject }); },
};
```

### Find the bug

An order-history interface, an implementation written for a data migration, and
one of the interface's callers.

```typescript
// orders/history.ts
export interface Order {
  id: string;
  customerId: string;
  placedAt: Date;
  totalCents: number;
}

export interface OrderHistory {
  /** All of the customer's orders, most recent first. */
  listForCustomer(customerId: string): Promise<Order[]>;
}

// orders/migratingHistory.ts
// Orders placed before the cutover stay in the legacy database. Orders placed
// after it are written only to the new store. No order is in both.
export class MigratingOrderHistory implements OrderHistory {
  constructor(
    private readonly legacy: OrderHistory,
    private readonly current: OrderHistory,
  ) {}

  async listForCustomer(customerId: string): Promise<Order[]> {
    const [legacyOrders, currentOrders] = await Promise.all([
      this.legacy.listForCustomer(customerId),
      this.current.listForCustomer(customerId),
    ]);
    return [...legacyOrders, ...currentOrders];
  }
}

// support/lastOrder.ts
export async function lastOrderSummary(history: OrderHistory, customerId: string) {
  const [latest] = await history.listForCustomer(customerId);
  return latest ? { orderId: latest.id, placedAt: latest.placedAt.toISOString() } : null;
}
```

<details><summary>Answer</summary>

`MigratingOrderHistory` breaks the interface's postcondition, "most recent
first". Each store returns its own orders newest first, but concatenating the two
lists puts every legacy order ahead of every new one. For a customer with orders on
both sides of the cutover, `lastOrderSummary` reports their newest *legacy* order,
which is older than everything in the new store.

This is a Liskov violation. `MigratingOrderHistory` has exactly the method shape
`OrderHistory` asks for, so the compiler accepts it everywhere an `OrderHistory`
is expected. What it does not honour is the behaviour callers rely on. The tests
for each store pass, because each store is correct on its own, and a test of the
wrapper with orders on only one side passes too. Customers who placed their first
order after the cutover see no problem at all, so the bug shows up only for the
long-standing customers.

Fix: restore the postcondition in the wrapper.

```typescript
return [...legacyOrders, ...currentOrders].sort(
  (a, b) => b.placedAt.getTime() - a.placedAt.getTime(),
);
```

A doc comment is a contract only the reader checks. Run one `OrderHistory` test
suite against every implementation, this wrapper included, with a fixture that has
orders on both sides; [Ports and adapters](ports-and-adapters.md) makes the same
case for fakes.

</details>

## Tradeoffs & when it's wrong

Each principle has a strong reading and a cargo-cult reading. The verdicts below
come after the case for each side.

**SRP.** *For:* code that serves two actors gets changed by both, and one actor's
change breaks the other's feature. Splitting along actors keeps changes local and
tests small. *Against:* read as "a class does one thing", it produces one-method
classes and logic scattered across many files, so a single rule change touches
five of them; cohesion is lost while chasing it. *Verdict:* daily, in the
"one actor" reading. The question to ask is "who asks for changes to this?", not
"how many methods does it have?"

**OCP.** *For:* where third parties extend your code (plugins, a library's users,
other teams' payment methods), editing the core for every new variant is
expensive or impossible, so an extension point is the only option. *Against:* in
code you own and can edit, modification is cheap and safe under tests. Building
extension points before the second variant exists is speculative: the abstraction
is guessed from one example and is usually wrong. *Verdict:* mostly academic as a
general rule. It applies at the few seams where variants are real or where the
extenders cannot edit your code.

**LSP.** *For:* every fake, wrapper, adapter and migration shim is a substitute,
and a substitute that weakens a promise breaks callers at runtime with every type
check green, as the Find the bug shows. *Against:* the textbook examples
(square/rectangle, birds that cannot fly) are about class hierarchies, which
Python and TypeScript backends use little, so the principle can look academic.
*Verdict:* daily, once it is read as "every implementation of an interface keeps
the interface's behavioural contract", not as a rule about subclasses. Type
checkers verify shapes; nothing but tests verifies behaviour.

**ISP.** *For:* a consumer that depends on a narrow interface gets a small fake, a
clear statement of what it uses, and freedom from changes to methods it never
calls. *Against:* the original motivation, recompilation, does not exist in
Python or TypeScript. Splitting a provider's interface into many role interfaces
up front multiplies types that the provider must keep in step. *Verdict:* daily,
but on the consumer side. Let each consumer declare the narrow interface it needs;
structural typing means the provider does not have to change.

**DIP.** *For:* when the core owns the interface, vendor SDKs and drivers stay out
of the business rules, and the rules can be tested without them. *Against:* applied
everywhere, it becomes an interface for every class, including ones with a single
implementation and no fake, which doubles the files and adds a hop to every
"go to definition". *Verdict:* daily at boundaries with I/O, especially I/O you
do not control. Elsewhere, depend on the concrete class. Where to draw those
boundaries is the subject of [Ports and adapters](ports-and-adapters.md).

Summary: S, L, I and D matter in ordinary backend work once they are read in their
modern form. O is mostly a description of a good plugin seam, not a rule for
everyday code.

### What would change the answer

- **Do different people or teams ask for changes to this module** (finance rules
  and email copy in one class)? Then split it along those lines. If one person
  changes all of it together, splitting only scatters each change.
- **Will code you cannot edit extend this behaviour** (plugins, library users,
  another team)? Then design the extension point now. If every caller is in your
  repository, edit the code when the second variant actually arrives.
- **Is there, or will there be, a second implementation of this interface** (a
  wrapper, a fake, a migration shim)? Then write the behavioural contract down and
  run one contract suite against every implementation; the type checker will not
  catch a broken promise.
- **Does the consumer use a few methods of a large client?** Then declare a
  narrow interface in the consumer's module. Its fake shrinks to those methods, and
  the client stays as it is.
- **Does the dependency do I/O, or is it something you do not control?** Then the
  core should own the interface it calls through. If it is pure code with one
  implementation, depend on the concrete class.

## Failure modes & operational cost

- **Inversion in name only.** The interface exists, but it lives in the
  infrastructure package next to its only implementation, so the core still
  imports infrastructure. The arrow has not turned; only a file was added.
- **One-method classes.** SRP read as "do one thing". A rule is spread over a
  chain of tiny classes and a reader must open all of them to see it.
- **Speculative extension points.** Strategy registries and plugin hooks for
  variants that never arrive. They are guessed from one example, and when the
  second variant comes it rarely fits.
- **Silent substitution failures.** LSP violations in fakes, wrappers and
  migration code. They pass the type checker and the per-implementation tests, and
  surface as wrong data in production.

Running cost: none at runtime beyond an extra call. The cost is in people's time:
more files and indirection to read, and contract suites to maintain for every
interface with several implementations.

## Open questions / to verify

Checked in this session:

- Martin's SRP wording and its attribution to Parnas, Dijkstra and Constantine:
  his 2014 post "The Single Responsibility Principle".
- The TypeScript snippets compile under `tsc --strict` (TypeScript 5.9.3), and the
  Python Protocol example type-checks under `mypy --strict` (mypy 2.5.0). That
  covers `Promise.all` destructuring, `Array.prototype.sort` with a comparator,
  `Date.getTime`, and `typing.Protocol`.

Not checked:

- That the acronym "SOLID" was coined by Michael Feathers, as is commonly said.
- Martin's exact DIP wording and the paper it first appeared in (believed: C++
  Report, 1996), and the story that ISP came out of consulting work at Xerox.
- Meyer's original Open/Closed wording in *Object-Oriented Software Construction*
  (1988).
- The date of Liskov's keynote "Data Abstraction and Hierarchy" (believed: OOPSLA
  1987, published 1988).

Candidate for `practiced`: pick one interface in a real codebase with more than one
implementation, write its contract as a shared test suite, and record which
implementation failed it.

## Sources

- [Robert C. Martin — The Single Responsibility Principle (2014)](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)
- Robert C. Martin, *Agile Software Development: Principles, Patterns, and Practices* (Prentice Hall, 2002), the chapters on the five principles
- [Barbara Liskov and Jeannette Wing — A Behavioral Notion of Subtyping (ACM TOPLAS, 1994)](https://dl.acm.org/doi/10.1145/197320.197383)
- Bertrand Meyer, *Object-Oriented Software Construction* (Prentice Hall, 1988)
- [David L. Parnas — On the Criteria To Be Used in Decomposing Systems into Modules (CACM, 1972)](https://dl.acm.org/doi/10.1145/361598.361623)
- [Python — typing.Protocol](https://docs.python.org/3/library/typing.html#typing.Protocol)
- [TypeScript Handbook — Type Compatibility](https://www.typescriptlang.org/docs/handbook/type-compatibility.html)
