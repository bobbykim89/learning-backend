---
title: Domain modeling — entities, value objects, aggregates, invariants
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

The building blocks Eric Evans named in *Domain-Driven Design* (2003) for
modelling business concepts in code. Four of them do most of the work:

- **Entity.** An object with an identity that persists while its attributes
  change. Order `o-123` is the same order before and after a line is added. Two
  entities are the same if their IDs are equal, whatever their fields say.
- **Value object.** An object defined entirely by its attributes, with no
  identity: an amount of money, an email address, a date range. Two value objects
  with the same attributes are interchangeable. Fowler: "value objects should be
  immutable", because a shared mutable value changes under everyone who holds it.
  A value object validates itself on construction, so an invalid one cannot exist,
  and it carries the operations that belong to it (`Money.plus` refuses to add
  euros to dollars).
- **Aggregate.** "A cluster of domain objects that can be treated as a single
  unit" (Fowler, summarising Evans), with one entity as its **root**. An order
  with its lines is one aggregate, with the order as root. "Any references from
  outside the aggregate should only go to the aggregate root." Other aggregates
  are referenced by ID: an order holds a `customer_id`, not a `Customer`.
- **Invariant.** A rule that must hold whenever anyone outside the aggregate can
  see it. Examples: a placed order has at least one line; every line is in the
  order's currency; a placed order's lines do not change. The root enforces the
  aggregate's invariants, which only works if the root is the only way to change
  what is inside.

The aggregate is also the unit of consistency: loaded, changed and saved as a
whole, and "transactions should not cross aggregate boundaries". A rule spanning
two aggregates is therefore not an invariant in this sense (see Tradeoffs).

Neighbours own the rest: whether logic belongs on these objects at all is
[Transaction script vs domain model](transaction-script-vs-domain-model.md);
turning raw input into value objects at the edge is
[Validation at the boundary](boundary-validation.md); keeping these objects apart
from API and database shapes is [DTOs vs domain models vs DB rows](dtos-vs-domain-models.md).

## Why it exists (what came before)

Much business software was designed data-first. The schema came first, classes
mirrored tables one to one, and every object could reach every other through
foreign keys. Rules were enforced wherever someone remembered to: in a form
handler, in a stored procedure, in a nightly check. Nothing said which object was
responsible for keeping an order consistent, so nothing was.

Evans' answer had two halves. The strategic half (ubiquitous language, bounded
contexts) is about agreeing what words mean and where. The tactical half is the
building blocks above, which give every rule an owner: a value object for rules
about one value, an aggregate root for rules across several objects that change
together. Vaughn Vernon's "Effective Aggregate Design" essays (2011) later argued
that teams drew aggregates too large, and that small ones referencing each other
by ID conflict less.

## Smallest example

An order aggregate in Python. `Money` and `OrderLine` are value objects, and
`Order` is the root:

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Money:
    cents: int
    currency: str

    def __post_init__(self) -> None:
        if len(self.currency) != 3 or not self.currency.isupper():
            raise ValueError(f"not an ISO 4217 code: {self.currency!r}")

    def __add__(self, other: "Money") -> "Money":
        if other.currency != self.currency:
            raise CurrencyMismatch(self.currency, other.currency)
        return Money(self.cents + other.cents, self.currency)

    def times(self, n: int) -> "Money":
        return Money(self.cents * n, self.currency)


@dataclass(frozen=True)
class OrderLine:
    sku: str
    quantity: int
    unit_price: Money


class Order:
    def __init__(self, order_id: OrderId, customer_id: CustomerId, currency: str):
        self.id = order_id
        self.customer_id = customer_id    # another aggregate: referenced by ID
        self._currency = currency
        self._lines: list[OrderLine] = []
        self._status = "draft"

    def add_line(self, sku: str, quantity: int, unit_price: Money) -> None:
        if self._status != "draft":
            raise OrderNotEditable(self.id)
        if quantity < 1:
            raise InvalidQuantity(quantity)
        if unit_price.currency != self._currency:
            raise CurrencyMismatch(self._currency, unit_price.currency)
        self._lines.append(OrderLine(sku, quantity, unit_price))

    def place(self) -> None:
        if self._status != "draft":
            raise OrderNotEditable(self.id)
        if not self._lines:
            raise EmptyOrder(self.id)
        self._status = "placed"

    def total(self) -> Money:
        return sum((line.unit_price.times(line.quantity) for line in self._lines),
                   Money(0, self._currency))
```

`@dataclass(frozen=True)` gives value semantics for free: `Money(500, "EUR") ==
Money(500, "EUR")` is true, the two hash equally, and assigning to a field raises
`FrozenInstanceError`. TypeScript has no such default. Objects compare by
reference, so a value object needs its own `equals`, and `readonly` is checked
only at compile time:

```typescript
export class Money {
  private constructor(readonly cents: number, readonly currency: string) {}

  static of(cents: number, currency: string): Money {
    if (!Number.isInteger(cents)) throw new RangeError(`not whole cents: ${cents}`);
    if (!/^[A-Z]{3}$/.test(currency)) throw new RangeError(`not an ISO 4217 code: ${currency}`);
    return new Money(cents, currency);
  }

  static zero(currency: string): Money {
    return Money.of(0, currency);
  }

  plus(other: Money): Money {
    if (other.currency !== this.currency) throw new CurrencyMismatch(this.currency, other.currency);
    return new Money(this.cents + other.cents, this.currency);
  }

  times(n: number): Money {
    return Money.of(this.cents * n, this.currency);
  }

  equals(other: Money): boolean {
    return this.cents === other.cents && this.currency === other.currency;
  }
}

Money.of(500, "EUR") === Money.of(500, "EUR");       // false: two objects
Money.of(500, "EUR").equals(Money.of(500, "EUR"));   // true
```

The private constructor means every `Money` went through `of`, so every `Money`
in the program is valid.

### Find the bug

The TypeScript order aggregate, using `Money` from above, and a use case that lets
a customer change a quantity. `OrderRepository.save` writes the whole aggregate
with a version check.

```typescript
export class OrderLine {
  constructor(readonly sku: string, private _quantity: number, readonly unitPrice: Money) {
    OrderLine.checkQuantity(_quantity);
  }

  get quantity(): number {
    return this._quantity;
  }

  setQuantity(quantity: number): void {
    OrderLine.checkQuantity(quantity);
    this._quantity = quantity;
  }

  subtotal(): Money {
    return this.unitPrice.times(this._quantity);
  }

  private static checkQuantity(quantity: number): void {
    if (!Number.isInteger(quantity) || quantity < 1 || quantity > 99) {
      throw new InvalidQuantity(quantity);
    }
  }
}

export class Order {
  private readonly lines: OrderLine[] = [];
  private status: "draft" | "placed" = "draft";

  constructor(readonly id: string, readonly customerId: string, readonly currency: string) {}

  addLine(sku: string, quantity: number, unitPrice: Money): void {
    if (this.status !== "draft") throw new OrderNotEditable(this.id);
    if (unitPrice.currency !== this.currency) throw new CurrencyMismatch(this.currency, unitPrice.currency);
    if (this.lines.some((l) => l.sku === sku)) throw new DuplicateLine(sku);
    this.lines.push(new OrderLine(sku, quantity, unitPrice));
  }

  line(sku: string): OrderLine | undefined {
    return this.lines.find((l) => l.sku === sku);
  }

  place(): void {
    if (this.status !== "draft") throw new OrderNotEditable(this.id);
    if (this.lines.length === 0) throw new EmptyOrder(this.id);
    this.status = "placed";
  }

  total(): Money {
    return this.lines.reduce((sum, l) => sum.plus(l.subtotal()), Money.zero(this.currency));
  }
}

// orders/changeQuantity.ts
export async function changeQuantity(
  orders: OrderRepository, customerId: string, orderId: string, sku: string, quantity: number,
): Promise<void> {
  const order = await orders.getForCustomer(orderId, customerId);
  if (!order) throw new OrderNotFound(orderId);
  const line = order.line(sku);
  if (!line) throw new LineNotFound(orderId, sku);
  line.setQuantity(quantity);
  await orders.save(order);
}
```

<details><summary>Answer</summary>

A placed order's quantities can be changed. `Order` enforces "lines of a placed
order do not change" in `addLine`, but `line(sku)` hands out the internal
`OrderLine`, and `OrderLine.setQuantity` checks only the line's own rule (1 to 99).
The line cannot see the order's status, so the root's invariant is bypassed. A
customer who paid for one unit sets the quantity to five, and the order total,
the pick list and the invoice all follow. The type checker is satisfied and every
method looks correct on its own.

This is exactly what "references from outside go only to the root" prevents. A
reference to an inner entity is a way to change the aggregate without asking the
root. The use case author did nothing unusual: the model offered a method, and
they called it.

Fix: make the line an immutable value object and route every change through the
root, which checks the invariant.

```typescript
export class OrderLine {
  constructor(readonly sku: string, readonly quantity: number, readonly unitPrice: Money) {
    if (!Number.isInteger(quantity) || quantity < 1 || quantity > 99) throw new InvalidQuantity(quantity);
  }
  withQuantity(quantity: number): OrderLine {
    return new OrderLine(this.sku, quantity, this.unitPrice);
  }
  subtotal(): Money {
    return this.unitPrice.times(this.quantity);
  }
}

// in Order
changeQuantity(sku: string, quantity: number): void {
  if (this.status !== "draft") throw new OrderNotEditable(this.id);
  const i = this.lines.findIndex((l) => l.sku === sku);
  if (i === -1) throw new LineNotFound(this.id, sku);
  this.lines[i] = this.lines[i].withQuantity(quantity);
}
```

The use case calls `order.changeQuantity(sku, quantity)`. Readers that need the
lines can get a copy of the array typed `readonly OrderLine[]`; the lines are now
immutable, so handing them out is safe.

</details>

## Tradeoffs & when it's wrong

**The case for the building blocks.** Every rule gets one owner. A value object
makes an invalid amount, email or date range impossible to construct, which
removes a class of checks from every function that receives one. An aggregate
root gives the rules that span several objects a single place to live, and a
single place to test. Small aggregates referenced by ID make it clear what a
transaction locks and what it does not. The names in the code match the names
the business uses, which shortens every conversation about a rule.

**The case against.** Each concept becomes several types, and each needs mapping
to and from the database: private fields, value objects split across columns,
aggregates rebuilt from several tables. ORMs support some of this and fight the
rest. Aggregate boundaries are hard to get right, and both mistakes hurt. Too
large, and unrelated edits conflict on the same version number. Too small, and a
rule you need ends up spanning two aggregates, where no root can enforce it. For
CRUD data with few rules, a row type plus database constraints does the same job
with less code. And the tactical patterns adopted without the strategic ones give
`Entity` base classes everywhere and no shared language.

Recommendation, given those cases: value objects almost always pay, because they
are cheap (a frozen dataclass, a small class with `equals`) and they delete
scattered validation. Use aggregates with encapsulated roots where a rule spans
several objects that change together. Leave plain records alone where there are
no such rules.

### What would change the answer

- **Must the thing be tracked through changes or referred to from elsewhere?**
  Then it is an entity with an ID. If two instances with the same attributes are
  interchangeable (an amount, a shipping address copied onto an order), make it a
  value object.
- **Does the rule concern only one value's own fields** (a currency code's
  format, start before end)? Then put it in the value object's constructor, so no
  invalid value exists anywhere in the program.
- **Does the rule span several objects that change together in one
  transaction?** Then those objects are one aggregate, and the root enforces the
  rule. Nothing outside may hold a mutable reference to the parts.
- **Does the rule span things changed by different people at different times** (a
  customer's credit limit across all their orders)? Then it is not an aggregate
  invariant. Enforce it in the use case under a lock, or accept that it is
  eventually consistent and handle the violation after the fact.
- **Do other writers bypass your code** (another service, a migration, manual
  SQL)? Then also back the rule with a database constraint; see
  [Phase 2 — Keys and constraints](../02-data/relational-fundamentals/keys-and-constraints.md).

## Failure modes & operational cost

- **Leaked internals.** The Find the bug. Any getter that returns a mutable inner
  object, or a mutable array, is a second door into the aggregate.
- **Shallow `readonly` in TypeScript.** `readonly lines: OrderLine[]` still allows
  `lines.push(...)`; only the type `readonly OrderLine[]` forbids it, at compile time.
- **Primitive obsession.** Amounts as bare numbers, currencies as bare strings.
  Every function re-validates or forgets to. See
  [Phase 9 — Making illegal states unrepresentable](../09-testing-and-quality/types-for-correctness.md).
- **Lost updates.** Two requests load the same aggregate and both save; without
  a version check the second silently overwrites the first. See
  [Phase 2 — Optimistic vs pessimistic concurrency control](../02-data/transactions-and-concurrency/optimistic-vs-pessimistic-locking.md).

Running cost: small immutable objects are cheap to allocate. The real cost is
mapping code to and from the database, and design time spent on aggregate
boundaries.

## Open questions / to verify

Checked in this session:

- Fowler's bliki entries on aggregates and value objects (the quotations above).
- The Python example type-checks under `mypy --strict` (mypy 2.5.0) and runs on
  Python 3.13: `Money` equality and hashing, `sum` with a `Money` start value,
  `FrozenInstanceError` on assignment, `OrderNotEditable` after `place()`.
- The TypeScript snippets compile under `tsc --strict` (TypeScript 5.9.3) and run
  on Node 24: `===` false and `equals` true for two equal amounts; the Find the
  bug's use case changes the total of a placed order; `readonly T[]` rejects
  `push` at compile time while a `readonly` field of type `T[]` does not.

Not checked:

- Vernon's aggregate rules as he worded them in "Effective Aggregate Design" (the
  essays' PDFs were not read). The summary above (small aggregates, references by
  ID) is from memory.
- The part and chapter titles of Evans' book as cited in Sources.
- `OrderRepository.getForCustomer` and `save` with a version check are
  illustrative, not a specific library.

Candidate for `practiced`: model one aggregate from a real system, list its
invariants, and write a test per invariant that tries to break it from outside the
root.

## Sources

- Eric Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software* (Addison-Wesley, 2003), part II, "The Building Blocks of a Model-Driven Design"
- [Martin Fowler — DDD Aggregate](https://martinfowler.com/bliki/DDD_Aggregate.html)
- [Martin Fowler — Value Object](https://martinfowler.com/bliki/ValueObject.html)
- [Vaughn Vernon — Effective Aggregate Design (2011)](https://www.dddcommunity.org/library/vernon_2011/)
- [Python — dataclasses (frozen instances)](https://docs.python.org/3/library/dataclasses.html)
- [TypeScript Handbook — Object Types (readonly properties and arrays)](https://www.typescriptlang.org/docs/handbook/2/objects.html)
