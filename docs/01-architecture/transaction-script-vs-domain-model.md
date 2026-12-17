---
title: Transaction script vs domain model — where business logic lives
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

Two ways to organise the business logic inside the service layer, both named in
Fowler's *Patterns of Enterprise Application Architecture* (2002):

- **Transaction Script.** "Organizes business logic by procedures where each
  procedure handles a single request from the presentation." One function per use
  case: it reads what it needs, applies the rules, and writes the result, often in
  SQL. `cancel_order(conn, order_id)` is a transaction script.
- **Domain Model.** "An object model of the domain that incorporates both
  behavior and data." The rules live on the objects that own the state they
  constrain: `order.cancel()` decides whether cancelling is allowed and what it
  means. The use case becomes load, call, save.

Fowler also catalogued a middle option, Table Module (one class per table, working
on record sets), which suits record-set-oriented platforms and is rare in Python and
TypeScript backends.

**The anemic domain model** is the trap between the two. Fowler described it in
2003: objects named after domain nouns, with relationships between them, but
"there is hardly any behavior on these objects, making them little more than bags
of getters and setters". The rules sit in service classes. That is transaction
scripts in practice, plus the full cost of a domain model: entity classes, an
object-relational mapping layer, repositories. In Fowler's words, you "incur all
of the costs of a domain model, without yielding any of the benefits". And
because every field is publicly settable, no rule is enforced anywhere: any code
can set `order.status = "cancelled"`.

Scope. The building blocks a domain model is made of (entity, value object,
aggregate, invariant) are [Domain modeling](domain-modeling.md). The layers this
logic sits between are [Layered architecture](layered-architecture.md). This
topic is only about *where the behaviour goes*.

## Why it exists (what came before)

Transaction scripts are the natural first shape of any backend. A request
arrives, a function runs, SQL goes out. Stored procedures and early PHP pages were
transaction scripts, and so is most code written today, by people or by AI,
before anyone has thought about structure.

Domain models came from the object-oriented tradition and from systems whose
rules were complex enough that a procedure per request kept re-deriving the same
facts. Fowler's catalogue presented the two as a choice to make on the size of the
logic. His own guidance is that transaction scripts suit simple logic, and that a
domain model is worth its cost once the rules get complicated.

The anemic model came from adopting the shape of a domain model without the
behaviour: ORMs generate entity classes from tables, frameworks encourage
"service" classes, and procedures end up doing all the work. Fowler's 2003 entry
names it to point out the cost, not to say that procedures are wrong.

## Smallest example

Cancelling an order, three ways, plus a counterpoint. A cancelled order that was
paid gets a row in `refunds`, which a worker turns into a call to the payment
provider (the outbox idea; see
[Phase 6 — The transactional outbox](../06-async-and-distributed/transactional-outbox.md)).

As a transaction script:

```python
import asyncpg

async def cancel_order(conn: asyncpg.Connection, order_id: str) -> None:
    async with conn.transaction():
        order = await conn.fetchrow(
            "SELECT status, paid_cents FROM orders WHERE id = $1 FOR UPDATE", order_id)
        if order is None:
            raise OrderNotFound(order_id)
        if order["status"] not in ("pending", "paid"):
            raise NotCancellable(order["status"])
        await conn.execute("UPDATE orders SET status = 'cancelled' WHERE id = $1", order_id)
        if order["paid_cents"] > 0:
            await conn.execute(
                "INSERT INTO refunds (order_id, amount_cents) VALUES ($1, $2)",
                order_id, order["paid_cents"])
```

As a domain model. The rule moves onto `Order`, and the use case only
coordinates:

```python
class Order:
    def __init__(self, order_id: str, status: str, paid_cents: int):
        self.id = order_id
        self._status = status
        self._paid_cents = paid_cents

    @property
    def status(self) -> str:
        return self._status

    def cancel(self) -> int:
        """Cancel the order. Returns the amount to refund, in cents."""
        if self._status not in ("pending", "paid"):
            raise NotCancellable(self._status)
        self._status = "cancelled"
        return self._paid_cents


class CancelOrder:
    def __init__(self, orders: OrderRepository, refunds: RefundRequests):
        self._orders = orders
        self._refunds = refunds

    async def __call__(self, order_id: str) -> None:
        order = await self._orders.get_for_update(order_id)
        if order is None:
            raise OrderNotFound(order_id)
        refund_cents = order.cancel()
        await self._orders.save(order)
        if refund_cents > 0:
            await self._refunds.request(order.id, refund_cents)
```

Where the transaction around those calls begins and commits is
[Phase 2 — Transaction scope](../02-data/transactions-and-concurrency/transaction-scope.md).

The anemic version, in TypeScript. It looks like a domain model, and it is a
transaction script with a mapping layer attached:

```typescript
export class Order {
  id!: string;
  status!: "pending" | "paid" | "shipped" | "cancelled";
  paidCents!: number;
}

export class OrderService {
  constructor(private readonly orders: OrderRepository, private readonly refunds: RefundRequests) {}

  async cancel(orderId: string): Promise<void> {
    const order = await this.orders.getForUpdate(orderId);
    if (!order) throw new OrderNotFound(orderId);
    if (order.status !== "pending" && order.status !== "paid") throw new NotCancellable(order.status);
    order.status = "cancelled";
    await this.orders.save(order);
    if (order.paidCents > 0) await this.refunds.request(order.id, order.paidCents);
  }
}
```

Keeping data and functions apart is not what makes this anemic. A read-only type
with one module that owns every rule about it is a sound design, and it is the
usual one in functional TypeScript:

```typescript
export type Order = Readonly<{
  id: string;
  status: "pending" | "paid" | "shipped" | "cancelled";
  paidCents: number;
}>;

export function cancel(order: Order): { order: Order; refundCents: number } {
  if (order.status !== "pending" && order.status !== "paid") throw new NotCancellable(order.status);
  return { order: { ...order, status: "cancelled" }, refundCents: order.paidCents };
}
```

The trap is not "functions outside the class". It is rules about one piece of state
scattered across services, with nothing stopping anyone from writing that state.
`Readonly` stops in-place assignment, but any module can still build
`{ ...order, status: "cancelled" }`. Only convention, or an opaque type, keeps
callers going through `cancel`.

### Find the bug

The support tool lets agents cancel an order or refund a single line. Agent
permissions are checked before either function runs. Both are transaction
scripts, and each runs in its own transaction.

```python
# orders/support_scripts.py
import asyncpg

async def refund_line(conn: asyncpg.Connection, order_id: str, line_id: str) -> None:
    async with conn.transaction():
        order = await conn.fetchrow(
            "SELECT status FROM orders WHERE id = $1 FOR UPDATE", order_id)
        if order is None:
            raise OrderNotFound(order_id)
        if order["status"] not in ("paid", "shipped"):
            raise NotRefundable(order["status"])
        line = await conn.fetchrow(
            "SELECT amount_cents, refunded FROM order_lines WHERE id = $1 AND order_id = $2",
            line_id, order_id)
        if line is None:
            raise LineNotFound(line_id)
        if line["refunded"]:
            raise AlreadyRefunded(line_id)
        await conn.execute("UPDATE order_lines SET refunded = true WHERE id = $1", line_id)
        await conn.execute(
            "UPDATE orders SET refunded_cents = refunded_cents + $2 WHERE id = $1",
            order_id, line["amount_cents"])
        await conn.execute(
            "INSERT INTO refunds (order_id, amount_cents) VALUES ($1, $2)",
            order_id, line["amount_cents"])


async def cancel_order(conn: asyncpg.Connection, order_id: str) -> None:
    async with conn.transaction():
        order = await conn.fetchrow(
            "SELECT status, paid_cents FROM orders WHERE id = $1 FOR UPDATE", order_id)
        if order is None:
            raise OrderNotFound(order_id)
        if order["status"] not in ("pending", "paid"):
            raise NotCancellable(order["status"])
        await conn.execute("UPDATE orders SET status = 'cancelled' WHERE id = $1", order_id)
        if order["paid_cents"] > 0:
            await conn.execute(
                "INSERT INTO refunds (order_id, amount_cents) VALUES ($1, $2)",
                order_id, order["paid_cents"])
```

<details><summary>Answer</summary>

Cancelling an order that already has a line refunded refunds that line twice.
`refund_line` works on a `paid` order (an item removed before shipping) and adds
to `refunded_cents`. `cancel_order` then refunds the full `paid_cents`, ignoring
what has already gone back. A 100-euro order with a 30-euro line refunded and
then cancelled pays out 130 euros.

Each script is correct for the world it was written in. `cancel_order` predates
partial refunds, and nothing told its author, or the author of `refund_line`,
that the two now share a rule: *the amount still refundable is
`paid_cents - refunded_cents`*. That rule lives nowhere. Each script re-derives
what it needs from the columns, and the second script added a column the first
one never reads. This is how transaction scripts fail as rules grow: not with one
bad function, but with a fact that several functions must agree on and none of
them owns.

Fix, minimal: read `refunded_cents` and refund only the balance.

```python
order = await conn.fetchrow(
    "SELECT status, paid_cents, refunded_cents FROM orders WHERE id = $1 FOR UPDATE",
    order_id)
...
balance = order["paid_cents"] - order["refunded_cents"]
await conn.execute(
    "UPDATE orders SET status = 'cancelled', refunded_cents = paid_cents WHERE id = $1",
    order_id)
if balance > 0:
    await conn.execute(
        "INSERT INTO refunds (order_id, amount_cents) VALUES ($1, $2)", order_id, balance)
```

Fix, structural: give the shared fact an owner. Whether as a method on `Order` or
as a function in the one module that owns the order's state,
`refundable_cents = paid - refunded` is defined once, and both `cancel` and
`refund_line` go through it. A domain model does not make this bug impossible. A
developer can still add `refund_line` to `Order` and forget `cancel`. But both
rules then sit next to the state they share, and a single check that
`refunded_cents` never exceeds `paid_cents` can guard every path.

</details>

## Tradeoffs & when it's wrong

**The case for transaction scripts.** Each use case reads top to bottom in one
place, with exactly the queries it runs, so performance and locking are visible.
There is no mapping layer, no entity classes, no repository: the script talks SQL
or the query builder directly. Set-based work (update ten thousand rows in one
statement) is natural, where a domain model would load and save each object.
Most CRUD endpoints, integrations and reports have one or two rules each, and for
them a script is the whole design. It is also easy to change: delete the
function and write another.

**The case for a domain model.** When several use cases read and change the same
state under related rules, the rules need one owner, or they drift apart, as the
Find the bug shows. Methods on the object that holds the state make the rules
findable, testable in microseconds without a database, and enforceable, because
the state is only changed through them. The vocabulary in the code matches the
business's ("cancel", "refund", "balance"), and that helps when the rules are
argued about.

**The anemic model is neither.** It costs what a domain model costs (entities,
mapping, repositories) and gives what transaction scripts give (rules in
procedures), minus the scripts' directness, plus public setters that undo any
encapsulation. If the objects have no behaviour, drop the pretence: either
write honest scripts against rows, or move the rules onto the objects (or into
the module that owns their type).

Recommendation, given those cases: start with transaction scripts. Move a concept
to a domain model, or to a module of functions that owns its type, when a second
script starts re-deriving a rule about the same state. Do not build entity
classes with getters and setters in advance "for when the logic arrives". They
add the mapping cost now, and the rules rarely move onto them later.

### What would change the answer

- **Do several use cases change the same state under related rules** (cancel,
  partial refund, partial shipment all touching paid and refunded amounts)? Then
  give that state an owner, a domain object or one module. Scripts will each
  re-derive the rules and drift.
- **Is each use case one read, one or two checks and one write?** Then use
  transaction scripts. A domain model adds mapping and indirection for rules
  that fit in five lines.
- **Are your entities ORM classes with public fields, and the rules in
  services?** Then you are paying for a domain model and getting scripts. Either
  move the rules onto the entities, or drop the entities and write scripts
  against plain rows.
- **Must the rules be unit-tested without a database?** Then a domain model or
  pure functions over plain data. Scripts that interleave SQL and decisions need a
  database in every test.
- **Does the use case need set-based SQL** (bulk updates, reports over many
  rows)? Then write it as a script even in a domain-model codebase. Loading and
  saving each object turns one statement into thousands of round trips.

## Failure modes & operational cost

- **Rule drift between scripts.** The Find the bug. A fact several scripts depend
  on is derived differently in each, and the newest script is the only one that
  knows about the newest column.
- **The anemic model.** Entity classes with public setters, and services that
  set fields directly. No invariant holds, because there is no single place that
  could hold it.
- **Rules split half and half.** Some checks on the entity, some in the service,
  some in SQL. Nobody knows where to look, and each layer assumes another one
  checked.
- **I/O inside entity methods.** A "rich" `Order.cancel()` that calls the payment
  provider or a repository. The model can no longer be tested without fakes,
  and network calls now happen inside whatever transaction loaded the object.

Running cost: transaction scripts have the least code and the most visible
queries; their cost is duplication as rules grow. Domain models add mapping code,
design time and object loading. The anemic model pays for both.

## Open questions / to verify

Checked in this session:

- Fowler's definitions of Transaction Script and Domain Model (the PoEAA catalogue
  pages), and the AnemicDomainModel entry (2003): the "bags of getters and
  setters" description, the quoted costs, and the "all of the costs ... without
  ... any of the benefits" sentence.
- asyncpg API reference: `async with conn.transaction()` commits or rolls back on
  exit; `fetchrow` returns a `Record` or `None`; `execute` with `$n` arguments;
  `Record` access by column name.
- The TypeScript snippets compile under `tsc --strict` (TypeScript 5.9.3), and
  `Readonly<...>` is shallow: assigning `order.status` is a compile error, while
  pushing onto an array field of the same object is not.

Not checked:

- Fowler's exact wording, in the PoEAA book, of when to choose each pattern. The
  catalogue pages do not give it, so the guidance above is paraphrased.
- `OrderRepository.get_for_update`/`getForUpdate`, `save` and
  `RefundRequests.request` are illustrative interfaces.

Candidate for `practiced`: take two transaction scripts in a real codebase that
touch the same columns, list the facts they must agree on, and write a test that
runs them in sequence.

## Sources

- Martin Fowler, *Patterns of Enterprise Application Architecture* (Addison-Wesley, 2002), chapter 2, "Organizing Domain Logic"
- [Martin Fowler — Transaction Script (PoEAA catalogue)](https://martinfowler.com/eaaCatalog/transactionScript.html)
- [Martin Fowler — Domain Model (PoEAA catalogue)](https://martinfowler.com/eaaCatalog/domainModel.html)
- [Martin Fowler — Anemic Domain Model (2003)](https://martinfowler.com/bliki/AnemicDomainModel.html)
- Eric Evans, *Domain-Driven Design* (Addison-Wesley, 2003), chapter 4, "Isolating the Domain"
- [asyncpg API reference](https://magicstack.github.io/asyncpg/current/api/index.html)
