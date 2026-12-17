---
title: Ports and adapters (hexagonal architecture)
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

An architecture in which the application core depends only on interfaces it
owns, called **ports**, and everything outside the core plugs into those ports
through **adapters**. Cockburn's statement of intent: "Allow an application to
equally be driven by users, programs, automated test or batch scripts, and to be
developed and tested in isolation from its eventual run-time devices and
databases."

- **Port.** An interface defined by the application, in the application's
  vocabulary. Cockburn: "The protocol for a port is given by the purpose of the
  conversation." `PaymentGateway.charge(...)` is a port. A Stripe SDK client is
  not.
- **Driving (primary) side.** Actors that call the application: HTTP handlers, a
  queue consumer, a CLI, tests. Their adapters translate a request into a call to
  a use case.
- **Driven (secondary) side.** Things the application calls: the database, a
  payment provider, email, the clock. Their adapters implement a port by
  translating it into a vendor's API.
- **Test harnesses are adapters too.** A fake gateway is just another adapter on
  the same port, and a test suite is just another driver.

The hexagon has no meaning of its own. Cockburn chose the shape to leave room to
draw ports, not because six matters. The difference from
[Layered architecture](layered-architecture.md) is one arrow. In layers, the
service depends downward on persistence code. Here, the core owns the interface
and the persistence or vendor code depends on it. That inversion is the
Dependency Inversion Principle ([SOLID, pragmatically](solid-pragmatically.md)),
and the adapters get plugged in at the composition root
([Manual/constructor DI](manual-di.md)). Onion architecture (Palermo) and Clean
Architecture (Martin) share the same dependency rule under different names and
diagrams.

## Why it exists (what came before)

Cockburn wrote the pattern up in 2005, against two long-standing problems:
business logic seeping into user-interface code, and application code that
cannot run without its database. He traced both to "the entanglement between
the business logic and the interaction with external entities". Layers were
meant to stop the first, but in his words "they let the application logic leak
across the layer boundaries". His reframing: the asymmetry that matters is "not
that between left and right sides", meaning UI versus database, "but between
inside and outside of the application".

Today's motivation is mostly the driven side. Services call payment providers,
email and SMS vendors, LLM APIs, object stores and other teams' services. Each
has its own SDK, error model and release cadence, and any of them may be
replaced, or joined by a second one, within the life of the code.

## Smallest example

A payment port, owned by the application, with the use case that depends on it
and the fake that tests use:

```python
# app/payments/port.py
from dataclasses import dataclass
from typing import Protocol

@dataclass(frozen=True)
class Charged:
    charge_id: str

@dataclass(frozen=True)
class Declined:
    reason: str

ChargeResult = Charged | Declined

class PaymentUnavailable(Exception):
    """The provider could not be reached. The charge may or may not have happened."""

class PaymentGateway(Protocol):
    async def charge(self, customer_id: str, amount_cents: int, currency: str,
                     idempotency_key: str) -> ChargeResult:
        """Calls repeated with the same idempotency_key charge at most once and
        return the first call's result."""
        ...


# app/payments/pay_for_order.py: the use case knows only the port
class PayForOrder:
    def __init__(self, orders: OrderRepository, payments: PaymentGateway):
        self._orders = orders
        self._payments = payments

    async def __call__(self, order: Order) -> ChargeResult:
        result = await self._payments.charge(
            order.customer_id, order.total_cents, order.currency,
            idempotency_key=f"order-{order.id}-attempt-{order.payment_attempt}",
        )
        match result:
            case Charged(charge_id):
                await self._orders.mark_paid(order.id, charge_id)
            case Declined(reason):
                await self._orders.mark_payment_failed(order.id, reason)
        return result


# tests/fakes.py: a driven adapter for tests
class FakePaymentGateway:
    def __init__(self, declined_customers: frozenset[str] = frozenset()):
        self._results: dict[str, ChargeResult] = {}
        self._declined = declined_customers

    async def charge(self, customer_id, amount_cents, currency, idempotency_key):
        if idempotency_key not in self._results:
            self._results[idempotency_key] = (
                Declined("card_declined") if customer_id in self._declined
                else Charged(f"ch_{len(self._results) + 1}"))
        return self._results[idempotency_key]
```

`FakePaymentGateway` never names `PaymentGateway`. It satisfies the port because
`Protocol` classes are matched by shape. TypeScript interfaces work the same way.
The TypeScript side shows the driving adapters: two transports onto the same use
case.

```typescript
export type ChargeResult =
  | { kind: "charged"; chargeId: string }
  | { kind: "declined"; reason: string };

export interface PaymentGateway {
  charge(customerId: string, amountCents: number, currency: string,
         idempotencyKey: string): Promise<ChargeResult>;
}

// Driving adapter 1: HTTP. Loads the caller's own order, then calls the use case.
export function paymentsRouter(orders: OrderRepository, payForOrder: PayForOrder): Router {
  const router = Router();
  router.post("/orders/:id/pay", async (req, res, next) => {
    try {
      const order = await orders.getForCustomer(req.params.id, req.user.id);
      if (!order) return res.status(404).end();
      const result = await payForOrder.run(order);
      res.json(result.kind === "charged" ? { status: "paid" } : { status: "payment_failed" });
    } catch (err) {
      next(err);
    }
  });
  return router;
}

// Driving adapter 2: a queue consumer for orders created by the checkout flow.
export function onCheckoutCompleted(orders: OrderRepository, payForOrder: PayForOrder) {
  return async (msg: { orderId: string }) => {
    const order = await orders.get(msg.orderId);
    if (order) await payForOrder.run(order);
  };
}
```

### Find the bug

The production adapter for the port above.

```python
# app/payments/http_gateway.py
import asyncio
import httpx
from app.payments.port import Charged, ChargeResult, Declined, PaymentUnavailable

class HttpPaymentGateway:
    def __init__(self, client: httpx.AsyncClient, attempts: int = 3):
        self._client = client        # base_url, auth and timeout set by the composition root
        self._attempts = attempts

    async def charge(self, customer_id: str, amount_cents: int, currency: str,
                     idempotency_key: str) -> ChargeResult:
        for attempt in range(1, self._attempts + 1):
            try:
                resp = await self._client.post(
                    "/v1/charges",
                    json={"customer": customer_id, "amount": amount_cents, "currency": currency},
                )
            except httpx.TransportError:
                if attempt == self._attempts:
                    raise PaymentUnavailable("payment provider unreachable")
                await asyncio.sleep(0.2 * 2 ** attempt)
                continue
            if resp.status_code == 402:
                return Declined(reason=resp.json()["decline_code"])
            if resp.status_code >= 500:
                raise PaymentUnavailable(f"payment provider returned {resp.status_code}")
            if resp.status_code != 200:
                raise RuntimeError(f"payment request rejected: {resp.status_code}")
            return Charged(charge_id=resp.json()["id"])
```

<details><summary>Answer</summary>

`idempotency_key` is accepted and never sent. The port promises that repeated
calls with the same key charge at most once, and the adapter retries, but the
provider never learns that the retries are the same request.

`httpx.TransportError` covers `ReadTimeout`, raised when the request reached the
provider and the response did not come back in time. The provider may well have
charged the card. The retry then sends a fresh, unkeyed charge, and the customer
pays twice. The same happens one level up: `PaymentUnavailable` tells the caller
that the charge may or may not have happened, so a worker that retries the use
case later double-charges too.

Every test passes, including a retry test, because the use case is tested
against `FakePaymentGateway`, which honours the key. The fake encodes the port's
contract, and the real adapter silently breaks it. The type system cannot catch
this: `Protocol` checks method shapes, not guarantees.

Fix: send the key in the form the provider supports, for example a header.

```python
resp = await self._client.post(
    "/v1/charges",
    json={"customer": customer_id, "amount": amount_cents, "currency": currency},
    headers={"Idempotency-Key": idempotency_key},
)
```

The header name and key semantics are the provider's to define; check its
docs. Then make the contract executable: one test suite, written against the port, run against
both the fake and the real adapter pointed at the provider's sandbox. That suite
is what keeps a fake honest.

</details>

## Tradeoffs & when it's wrong

The decision, made per dependency, is whether the core gets an application-owned
port with adapters, or calls the library, SDK or ORM directly.

**The case for a port.** Vendor SDKs, their types and their exceptions stay out
of the core. An SDK's breaking release then touches one adapter, and switching or
adding a provider means writing an adapter rather than editing use cases. Use
cases can be tested in milliseconds with fakes that can simulate what the real
thing makes hard: declines, timeouts, a provider outage. The port forces you to
write the contract down (what "unavailable" means, what is idempotent) in your
own terms. Several driving adapters (HTTP, queue, CLI, tests) share one use case
without any of them owning it.

**The case against: ceremony.** A port, an adapter, a fake and mapping code for
every dependency is a lot of files, and for your own database there is usually
one implementation forever. "We might swap the database" rarely happens, and when
it does, the port's abstraction rarely survives intact. Generic ports hide what
the database is good at: row locks, transactions across several repositories,
JSON queries, bulk operations. Each fake is a second implementation of a
contract, and fakes drift from reality without contract tests, as the Find the
bug shows. In a CRUD service with few rules, the ports mirror the tables and
every change touches four files for nothing.

Recommendation, given those cases: the pattern pays most where you do not
control the other side (third-party APIs, brokers, other teams' services, the
clock), so give those ports, each with a contract test suite. It pays least on
the database you own, where a repository or the ORM itself is usually enough;
whether that repository earns its keep is
[Phase 2 — The repository pattern](../02-data/orms-and-access-layers/repository-pattern.md).
On the driving side, the use-case class is already the port each transport
calls, so add an interface in front of it only if it has two implementations.

### What would change the answer

- **Is the dependency a third-party service whose SDK or vendor could change, or
  that you may add a second of?** Then give it a port. The adapter absorbs the
  churn.
- **Must business rules be tested without the network?** Then use a port and a
  fake, and budget for a contract suite that runs against the real adapter too.
- **Is it your own database, with one implementation and an ORM that already
  offers a test seam?** Then skip the port and let Phase 2's repository-pattern
  topic decide.
- **Do use cases depend on database-specific behaviour** (row locks,
  multi-aggregate transactions)? Then a generic port will hide or break it. Keep
  the port narrow and honest about that behaviour, or skip it.
- **Is the service mostly CRUD with few rules?** Then hexagonal is ceremony. Use
  thin [layers](layered-architecture.md) and add a port when the first external
  integration arrives.
- **Can you run tests against a sandbox for the real adapter?** If not, the fake's
  promises are unverified, so invest in that before adding more ports.

## Failure modes & operational cost

- **Fake and real adapter disagree.** The Find the bug. Tests pass, and the
  guarantee the port names is broken in production.
- **Leaky ports.** Port methods that take or return vendor types
  (`stripe.Customer`, an ORM row) or raise vendor exceptions. The core imports the
  vendor again, and the port is ceremony with none of the benefit.
- **Untranslated errors.** An adapter that lets `httpx` or SDK exceptions escape
  forces the core to catch adapter vocabulary, and a fake will not raise them, so
  those error paths go untested.
- **Transaction boundaries split across ports.** Two repositories committing
  separately inside one use case lose atomicity, which is why transactions
  across ports need a unit-of-work port of their own; see
  [Phase 2 — Transaction scope](../02-data/transactions-and-concurrency/transaction-scope.md).

Running cost: negligible at runtime beyond mapping between types. The real cost
is an adapter, a fake and a contract suite per port, plus sandbox credentials
and network flakiness in CI.

## Open questions / to verify

Checked against primary docs in this session: the Cockburn quotations (intent,
port protocol, the hexagon shape, primary and secondary actors, test harnesses as
adapters, the leakage and inside/outside passages) and the article's 2005 date. httpx's exception hierarchy:
`TimeoutException` (including `ReadTimeout`) and `NetworkError` (including
`ConnectError`) are subclasses of `TransportError`.

Not checked:

- httpx: `AsyncClient.post(url, json=..., headers=...)`, relative URLs against a
  client `base_url`, `Response.status_code` and `Response.json()`.
- The `Idempotency-Key` header: the IETF draft's current status, and how
  individual providers name the header, how long they keep keys, and how they
  treat a reused key with a different body.
- Python: `Protocol` matching by shape (static type checkers only, unless
  `@runtime_checkable`); `match` with class patterns on dataclasses, which rely on
  generated `__match_args__` (3.10 or later); the `Charged | Declined` alias at
  runtime (3.10 or later).
- Python: `asyncio.sleep`; stable, listed for completeness.
- Express: `Router()`, `req.params`, `res.status().end()`, `res.json()`,
  `next(err)`, and
  `req.user`, which is set by authentication middleware, not by Express.
- Cockburn and Garrido de Paz's book *Hexagonal Architecture Explained* (2024):
  believed to exist, not read.
- `OrderRepository.getForCustomer`, `mark_paid`, `mark_payment_failed`,
  `order.payment_attempt` (a counter bumped when a customer retries after a
  decline) and the `/v1/charges` endpoint are illustrative.

Candidate for `practiced`: write one contract suite for a port, run it against a
fake and against a provider's sandbox, and record what the fake got wrong.

## Sources

- [Alistair Cockburn — Hexagonal (Ports & Adapters) Architecture (2005)](https://alistair.cockburn.us/hexagonal-architecture/)
- [Jeffrey Palermo — The Onion Architecture, part 1 (2008)](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/)
- [Robert C. Martin — The Clean Architecture (2012)](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Martin Fowler — Presentation Domain Data Layering](https://martinfowler.com/bliki/PresentationDomainDataLayering.html)
- [httpx — Exceptions](https://www.python-httpx.org/exceptions/)
- [IETF draft — The Idempotency-Key HTTP Header Field](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)
- [Python — typing.Protocol](https://docs.python.org/3/library/typing.html#typing.Protocol)
