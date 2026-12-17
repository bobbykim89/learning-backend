---
title: Layered architecture
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

A way of dividing a backend's code by *kind of responsibility*, with a rule about
which way calls may go. The usual four layers, top to bottom:

- **Transport.** HTTP handlers, queue consumers, CLI commands, cron entry points.
  This layer turns a wire format into a call, and turns the result or the error
  back into a wire format: it parses the body, reads who the caller is, picks a
  status code. It holds no business rules.
- **Service / use case.** One unit per thing the system does: *cancel order*,
  *sign up*, *issue refund*. This layer owns the rules ("a shipped order cannot be
  cancelled") and the order of steps. It is the layer a use case belongs to.
- **Repository.** Persistence in the vocabulary of the domain: `get(order_id)`,
  `set_status(order_id, status)`. It hides SQL or ORM calls from the service.
- **Data source.** The driver, the ORM session, the connection pool, the
  database itself, and outbound API clients. A payment provider's HTTP client is
  a data source too.

The rule is that **calls go down and knowledge never goes up**. A handler calls a
service, a service calls a repository, and a repository calls the driver. A
repository never imports a service, and a service never imports anything from
the transport layer. Why that direction matters, and what breaks when a call
skips a layer, is [Why the layers exist](why-layers-exist.md).

One test tells you whether the service layer really owns a use case: *could you
trigger this operation from a CLI script without touching the HTTP code, and get
every rule enforced?* If not, part of the use case lives in the transport layer.

Neighbouring topics own the rest. Whether the repository layer earns its cost
over the ORM is [Phase 2 — The repository pattern](../02-data/orms-and-access-layers/repository-pattern.md).
Where the transaction begins and commits inside a use case is
[Phase 2 — Transaction scope](../02-data/transactions-and-concurrency/transaction-scope.md).
Whether logic inside the service layer is scripts or domain objects is
[Transaction script vs domain model](transaction-script-vs-domain-model.md). The
data shapes crossing the layers are [DTOs vs domain models vs DB rows](dtos-vs-domain-models.md),
and folder layout is [Project structure](project-structure.md).

## Why it exists (what came before)

Two-tier client/server applications in the 1990s put business logic in UI event
handlers and in stored procedures. Early web applications did the same with
templates: a PHP or ASP page that opened a connection, ran SQL, applied a
discount rule and rendered HTML in one file. Evans calls this the "Smart UI"
and treats it as a legitimate choice for simple applications, not as a mistake.

It stops working when a second way in appears. A mobile API, a nightly batch
import and an admin tool all need "apply the discount rule". Each copies it, and
the copies drift apart. Fowler's *Patterns of Enterprise Application
Architecture* (2002) named the three principal layers (presentation, domain, data
source). It also catalogued the Service Layer pattern, contributed by Randy
Stafford, as the boundary that every client calls through. The four-layer
version used in most backend codebases today is that idea with the data-source
layer split in two: the repository, and the driver beneath it.

Fowler's later note on presentation-domain-data layering adds a caveat. Layers
are a way to organise code *within* a module. Once an application is large,
splitting it by business area first and layering inside each area usually works
better than one huge layer per kind of responsibility.

## Smallest example

One use case, cancelling an order, through all four layers. Only a pending or
paid order can be cancelled.

```python
# repositories/orders.py — data access, nothing else
from dataclasses import dataclass
import asyncpg

@dataclass(frozen=True)
class Order:
    id: str
    status: str

class OrderRepository:
    def __init__(self, pool: asyncpg.Pool):
        self._pool = pool

    async def get(self, order_id: str) -> Order | None:
        row = await self._pool.fetchrow(
            "SELECT id, status FROM orders WHERE id = $1", order_id)
        return Order(id=row["id"], status=row["status"]) if row else None

    async def set_status(self, order_id: str, status: str) -> None:
        await self._pool.execute(
            "UPDATE orders SET status = $2 WHERE id = $1", order_id, status)


# services/orders.py — the rule lives here; no HTTP, no SQL
class OrderNotFound(Exception): ...
class NotCancellable(Exception): ...

class CancelOrder:
    def __init__(self, orders: OrderRepository):
        self._orders = orders

    async def __call__(self, order_id: str) -> None:
        order = await self._orders.get(order_id)
        if order is None:
            raise OrderNotFound(order_id)
        if order.status not in ("pending", "paid"):
            raise NotCancellable(f"order is {order.status}")
        await self._orders.set_status(order_id, "cancelled")


# transport/orders_http.py — translation only
from fastapi import APIRouter, HTTPException

def make_orders_router(cancel_order: CancelOrder) -> APIRouter:
    router = APIRouter()

    @router.post("/orders/{order_id}/cancel", status_code=204)
    async def cancel(order_id: str) -> None:
        try:
            await cancel_order(order_id)
        except OrderNotFound:
            raise HTTPException(status_code=404)
        except NotCancellable as e:
            raise HTTPException(status_code=409, detail=str(e))

    return router
```

The service raises domain exceptions, and only the transport layer knows they
become 404 and 409. How to design those exceptions is
[Error design](error-design.md). How they map to an API response is
[Error taxonomy for APIs](api-error-taxonomy.md). `CancelOrder` receives its
repository instead of constructing it, which is
[Inversion of Control and DI](inversion-of-control-and-di.md). The place where
the real repository gets built is the composition root, in
[Manual/constructor DI](manual-di.md).

The read and the write are two separate statements, so an order that ships
between them still gets cancelled. That is a concurrency problem, not a layering
one. See [Phase 2 — Optimistic vs pessimistic locking](../02-data/transactions-and-concurrency/optimistic-vs-pessimistic-locking.md).

The TypeScript shape is identical: classes with constructor parameters in place
of `__init__`, Express in place of FastAPI. The Find the bug below is written in
it.

### Find the bug

A refund feature. Customers request refunds over HTTP. Support staff can also
trigger one by tagging a ticket, which publishes a message to a queue.

```typescript
// services/refunds.ts
export class RefundService {
  constructor(
    private readonly orders: OrderRepository,
    private readonly payments: PaymentGateway,
  ) {}

  async refund(orderId: string, requestedBy: string): Promise<void> {
    const order = await this.orders.get(orderId);
    if (!order) throw new OrderNotFound(orderId);
    await this.payments.refund(order.paymentId, order.totalCents);
    await this.orders.markRefunded(orderId, requestedBy);
  }
}

// transport/refundsHttp.ts
export function refundsRouter(orders: OrderRepository, refunds: RefundService): Router {
  const router = Router();
  router.post("/orders/:id/refund", async (req, res, next) => {
    try {
      const order = await orders.get(req.params.id);
      if (!order || order.customerId !== req.user.id) { res.status(404).end(); return; }
      if (order.status !== "delivered") {
        res.status(409).json({ error: `order is ${order.status}` });
        return;
      }
      const ageDays = (Date.now() - order.deliveredAt!.getTime()) / 86_400_000;
      if (ageDays > 30) {
        res.status(409).json({ error: "refund window closed" });
        return;
      }
      await refunds.refund(order.id, req.user.id);
      res.status(204).end();
    } catch (err) {
      next(err);
    }
  });
  return router;
}

// transport/supportConsumer.ts
export function onTicketTagged(refunds: RefundService) {
  return async (msg: { orderId: string; agentId: string }) => {
    await refunds.refund(msg.orderId, msg.agentId);
  };
}
```

<details><summary>Answer</summary>

The refund rules live in the HTTP handler, and the service that owns the use case
enforces none of them. The rules are: only delivered orders, only within 30 days,
and (because `markRefunded` changes the status) never twice. The support consumer
calls `RefundService.refund` directly, so through that path an order can be
refunded before delivery, after 90 days, or twice. Twice is the likely one,
because queues usually deliver at least once and a redelivered message refunds
again (see [Phase 6 — Delivery semantics](../06-async-and-distributed/delivery-semantics.md)).
Each test passes, because the HTTP tests check the rule and the consumer tests
check that a refund happens.

The handler also reaches past the service into `OrderRepository`. That is the
visible sign that part of the use case has leaked upward.

Fix: move every rule into the service, so the handler goes back to translating.
The ownership check moves too. A customer may refund only their own order, and
an agent may refund any order, so the service needs to know who is acting, not
just an id.

```typescript
type Actor = { id: string; kind: "customer" | "agent" };

async refund(orderId: string, actor: Actor): Promise<void> {
  const order = await this.orders.get(orderId);
  if (!order) throw new OrderNotFound(orderId);
  if (actor.kind === "customer" && order.customerId !== actor.id) throw new OrderNotFound(orderId);
  if (order.status !== "delivered") throw new NotRefundable(`order is ${order.status}`);
  const ageDays = (this.now().getTime() - order.deliveredAt!.getTime()) / 86_400_000;
  if (ageDays > 30) throw new NotRefundable("refund window closed");
  await this.payments.refund(order.paymentId, order.totalCents);
  await this.orders.markRefunded(orderId, actor.id);
}
```

The handler passes `{ id: req.user.id, kind: "customer" }`, maps `NotRefundable`
to 409, and no longer needs the repository. The consumer passes an agent actor.
If the ownership check were dropped in the move, any logged-in customer could
refund any order; see
[Phase 3 — Broken object-level authorization](../03-security/authorization/broken-object-level-authorization.md).
`now` is a new constructor parameter, injected because the rule now lives in code
that tests call directly. A redelivered message still races
with itself between the check and `markRefunded`. Closing that gap needs an
idempotent consumer
([Phase 6 — Idempotent consumers](../06-async-and-distributed/idempotent-consumers.md)),
not more layering.

</details>

## Tradeoffs & when it's wrong

The decision is how many of the four layers a given service needs.

**The case for all four.** Every use case has exactly one home, and every entry
point calls it, so a rule is written once. Rules can be tested by calling the
service with a fake repository, without an HTTP server or a database (see
[Phase 9 — Unit testing business logic](../09-testing-and-quality/unit-testing-business-logic.md)).
A team, or an AI assistant generating code, has a visible template: a new feature
means one handler, one service, maybe one repository method. Reviewers know where
to look for a rule and notice when one turns up somewhere else.

**The case for fewer.** In a CRUD-heavy service most "services" forward their
arguments to a repository that forwards them to the ORM. Mark Richards calls this
the *architecture sinkhole*: requests pass through layers that do nothing. Every
change then touches four files, and the indirection makes the code slower to read
without making it safer. An ORM is often already a repository and a data mapper,
so a hand-written repository on top duplicates it. Phase 2's repository-pattern
topic argues that point fully. A small internal tool with one entry point and no
plans for a second does not get the main benefit, which is one rule for many
callers.

**Where they meet.** The two middle layers earn their place for different
reasons. The service layer pays as soon as a use case has a rule *and* a second
entry point, and most use cases eventually get both. The repository layer pays
when persistence rules need one home (tenant scoping, soft-delete filters) or
tests need to replace persistence, a job the ORM may already do.

Recommendation, given both cases: keep a service layer for every use case that
has a rule, and let rule-free reads stay thin. When a read path may skip a layer
is argued in [Why the layers exist](why-layers-exist.md).

### What would change the answer

- **Does the same operation have more than one entry point** (HTTP plus a worker,
  a CLI, or an admin tool)? If so, the service layer is required. Rules left in
  handlers get copied to each entry point or skipped by one of them, as in the
  Find the bug above.
- **Are most endpoints pass-through CRUD with no rules?** Then collapse the
  layers. A service that only forwards is a sinkhole. Add one per use case when
  its first rule appears.
- **Is the ORM already doing the data mapping, with no second store on the
  horizon?** Then the repository layer is the first one to drop. Phase 2's
  repository-pattern topic weighs that properly.
- **Must business rules be testable without a database?** Then you need a seam
  under the service: a repository, or a port in the sense of
  [Ports and adapters](ports-and-adapters.md). Without one, every rule test is an
  integration test.
- **Is the codebase growing across several teams or business areas?** Then
  layering alone will not hold it together. Split by feature first and layer
  inside each feature; see [Project structure](project-structure.md).

## Failure modes & operational cost

- **Rules leaking up into handlers.** The most common failure, shown in Find the
  bug. The giveaway is a handler that imports a repository, or that calls
  more than one service in sequence.
- **Rules leaking down into queries.**
  `WHERE status = 'delivered' AND delivered_at > now() - interval '30 days'` in
  a repository method is a business rule (what "refundable" means) hidden in
  SQL, where nobody looks for it. Integrity constraints are the exception: those
  belong in the database whatever the layers do (see
  [Phase 2 — Keys and constraints](../02-data/relational-fundamentals/keys-and-constraints.md)).
- **Transport types leaking down.** A service that takes a request object or
  raises an HTTP exception cannot be called from a worker. See
  [Why the layers exist](why-layers-exist.md) for what that breaks.
- **The god service.** `OrderService` with forty methods and twelve constructor
  arguments. One class or function per use case keeps each unit's dependencies
  small and honest.
- **ORM objects crossing every layer.** The handler serialises the same object
  the repository loaded, and so exposes columns the API was never meant to
  return. See [DTOs vs domain models vs DB rows](dtos-vs-domain-models.md).

The runtime cost is a few extra function calls per request. The real cost is
people's time: every change touches more files, traces are deeper, and new
people learn the convention. That cost starts on day one; the benefit starts
when the second entry point or the first persistence rule arrives.

## Open questions / to verify

Library APIs the snippets use, not checked against the current docs in this
session except where noted:

- FastAPI: `APIRouter`, the `status_code=` argument on a route decorator, path
  parameters bound by name, and `HTTPException(status_code=..., detail=...)`.
- Express: `Router()`, `req.params`, `res.status().end()` / `.json()`, and the
  `next(err)` error hand-off. Express 5 passes a rejected promise from an `async`
  handler to the error middleware without the explicit `try/catch`; that was
  checked by running it in [Middleware pipelines](middleware-pipelines.md).
  Express 4 is believed not to (unchecked), which is why the snippets catch
  explicitly.
- `req.user` is not part of Express. It assumes an authentication middleware set
  it, plus a type declaration to make TypeScript accept it.
- asyncpg: `Pool.fetchrow` and `Pool.execute` with `$1` placeholders. Their
  existence was checked in the asyncpg API reference; return types were not.
- Attribution: that "architecture sinkhole" comes from Mark Richards'
  *Software Architecture Patterns* (O'Reilly). The publisher page could not be
  fetched in this session.

Candidate for `practiced`: build one use case with an HTTP handler and a queue
consumer both calling it, then move one rule into the handler. Check whether any
existing test catches the consumer path skipping it.

## Sources

- Martin Fowler, *Patterns of Enterprise Application Architecture* (Addison-Wesley, 2002): the layering chapter, and the patterns
  [Service Layer](https://martinfowler.com/eaaCatalog/serviceLayer.html) and
  [Repository](https://martinfowler.com/eaaCatalog/repository.html)
- [Martin Fowler — Presentation Domain Data Layering](https://martinfowler.com/bliki/PresentationDomainDataLayering.html)
- Eric Evans, *Domain-Driven Design* (Addison-Wesley, 2003), chapter 4, "Isolating the Domain" (Layered Architecture and Smart UI)
- Mark Richards, [*Software Architecture Patterns*](https://www.oreilly.com/library/view/software-architecture-patterns/9781491971437/) (O'Reilly), chapter on the layered architecture
- [FastAPI — Bigger applications, multiple files](https://fastapi.tiangolo.com/tutorial/bigger-applications/)
- [Express — Routing](https://expressjs.com/en/guide/routing.html)
- [asyncpg API reference](https://magicstack.github.io/asyncpg/current/api/index.html)
