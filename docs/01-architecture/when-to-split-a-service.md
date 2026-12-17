---
title: When to split a service
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

The decision to move part of a deployable into a service of its own: its own
process, its own release, its own data and a network API between it and the rest.
This topic covers the case against doing that early and the signals that change
the answer. Once a split is on the table, how to judge coupling, team topology
and transaction boundaries is
[Phase 10 — The monolith → services decision](../10-scaling/monolith-to-services.md).
How to carry it out is
[Phase 10 — Strangler fig migrations](../10-scaling/strangler-fig-migration.md).

A split changes four things at once:

- **Calls become remote.** An in-process call that failed only through a bug
  now has latency, a timeout, partial failure and a versioned contract. Fowler: "Remote calls,
  however, are orders of magnitude slower".
- **Joins become copies or requests.** Data the other side owns is either
  fetched over the network or copied and kept in sync by events.
- **One transaction becomes several.** A write that committed atomically now
  needs compensation when its second half fails; see
  [Phase 6 — Sagas and compensation](../06-async-and-distributed/sagas-and-compensation.md).
- **One deployable becomes several.** Each needs a pipeline, monitoring, alerts,
  capacity planning and someone on call.

What the split buys: each side deploys on its own schedule, scales on its own
resource profile, fails without taking the other down, and can be owned by one
team end to end.

There is a middle option, and it is often enough. A [modular
monolith](project-structure.md) keeps the boundaries without the network. One
codebase can also be deployed as several process types (web, worker, scheduler)
that scale separately with no change to the code.

## Why it exists (what came before)

Service-oriented architecture in the 2000s split systems along enterprise
lines, often around a shared integration bus. Lewis and Fowler's 2014
article described microservices: small services, each independently deployable,
each owning its data. Within a year the argument about *when* had both sides on
record on the same site:

- **Fowler, "Microservice Premium" (May 2015):** the overhead of running many
  services "adds a premium to a project's cost and risk", so "don't even consider microservices unless you have
  a system that's too complex to manage as a monolith."
- **Fowler, "MonolithFirst" (June 2015):** "Almost all the successful
  microservice stories have started with a monolith that got too big and was
  broken up". Also, "even experienced architects working in familiar domains have
  great difficulty getting boundaries right at the beginning."
- **Tilkov, "Don't start with a monolith" (June 2015):** "It's *extremely* hard
  to split up an existing monolith into separate pieces." His ideal case for
  starting with services is "a *second version* of an existing system", where the
  boundaries are already known.

The organisational argument is older. Conway (1968) observed that a system's
design copies "the communication structures" of the organisation that builds
it. Applied to services, the usual reading is that a split which cuts across
team boundaries drifts towards them.

Some teams have gone back. Segment's 2018 write-up describes over 140 services,
one per integration destination, merged into a single service after shared
libraries drifted between repositories and the operational load grew with every
new service.

## Smallest example

What one call turns into. Checkout depends on a pricing port, the
[ports and adapters](ports-and-adapters.md) shape. Before the split, the pricing
module implements it in-process. After the split, an HTTP adapter implements it:

```python
# checkout/pricing.py
from typing import Protocol
import httpx

class PricingUnavailable(Exception): ...
class UnknownSku(Exception): ...

class Pricing(Protocol):
    async def quote(self, customer_id: str, sku: str, qty: int) -> int: ...  # unit price, cents

class PricingClient:
    def __init__(self, http: httpx.AsyncClient) -> None:
        self._http = http  # base_url and connection limits set where it is built

    async def quote(self, customer_id: str, sku: str, qty: int) -> int:
        try:
            r = await self._http.get(
                "/quote", params={"customer": customer_id, "sku": sku, "qty": qty}, timeout=0.5)
            body = r.json() if r.status_code == 200 else None
        except (httpx.HTTPError, ValueError) as e:
            raise PricingUnavailable(sku) from e
        if r.status_code == 404:
            raise UnknownSku(sku)
        if body is None:
            raise PricingUnavailable(sku)
        return int(body["unit_cents"])
```

```typescript
// checkout/pricing.ts
export class PricingUnavailable extends Error {}
export class UnknownSku extends Error {}

export interface Pricing {
  quote(customerId: string, sku: string, qty: number): Promise<number>; // unit price, cents
}

export class PricingClient implements Pricing {
  constructor(private readonly baseUrl: string) {}

  async quote(customerId: string, sku: string, qty: number): Promise<number> {
    const query = new URLSearchParams({ customer: customerId, sku, qty: String(qty) });
    let res: Response;
    let body: { unit_cents: number } | undefined;
    try {
      res = await fetch(`${this.baseUrl}/quote?${query}`, { signal: AbortSignal.timeout(500) });
      body = res.status === 200 ? ((await res.json()) as { unit_cents: number }) : undefined;
    } catch (err) {
      throw new PricingUnavailable(sku, { cause: err });
    }
    if (res.status === 404) throw new UnknownSku(sku);
    if (body === undefined) throw new PricingUnavailable(sku);
    return body.unit_cents;
  }
}
```

Every line after the signature is new cost. Someone has to choose the timeout,
and it has to fit inside checkout's own. A slow pricing service now fails
checkout. "Unknown SKU" and "pricing is down" were once a lookup miss and a
crash, and now they are a status-code contract the two teams keep in step. The
two timeouts are not identical either. httpx applies `0.5` separately to
connecting, to acquiring a pooled connection, and to each chunk read or written,
while the abort signal bounds the whole call. How to classify those failures is
[Error taxonomy for APIs](api-error-taxonomy.md). Neither client parses the
body, either: `unit_cents` is trusted as sent, though a response from another
service is untrusted input, to be parsed like any other
([Validation at the boundary](boundary-validation.md)). Retries, and how they
multiply load, are
[Phase 6 — Retries, backoff and jitter](../06-async-and-distributed/retries-and-backoff.md).

### Find the bug

Pricing was moved out of the monolith into its own service last quarter.
`QuoteCart` was not edited: the composition root now passes it a `PricingClient`
instead of the in-process pricing module. Its tests use a fake `Pricing`, and
they all pass.

```python
# checkout/quote_cart.py
from dataclasses import dataclass
from checkout.pricing import Pricing

@dataclass(frozen=True)
class CartLine:
    sku: str
    qty: int

@dataclass(frozen=True)
class QuotedLine:
    sku: str
    qty: int
    unit_cents: int

@dataclass(frozen=True)
class Quote:
    lines: tuple[QuotedLine, ...]
    total_cents: int

class QuoteCart:
    def __init__(self, pricing: Pricing) -> None:
        self._pricing = pricing

    async def __call__(self, customer_id: str, cart: list[CartLine]) -> Quote:
        lines = []
        for line in cart:
            unit_cents = await self._pricing.quote(customer_id, line.sku, line.qty)
            lines.append(QuotedLine(line.sku, line.qty, unit_cents))
        return Quote(lines=tuple(lines), total_cents=sum(q.unit_cents * q.qty for q in lines))
```

<details><summary>Answer</summary>

The loop makes one network round trip per cart line, one after another. The
interface was designed for an in-process call, where a call per line costs
nothing, and the split changed its cost without changing its signature.

At 15 ms per call, a 3-line cart takes 45 ms and a 200-line order from a
business customer takes 3 s, which is too slow for a checkout page. Each call is
also a separate chance to fail. If each fails one time in a thousand, a 200-line
cart fails nearly one time in five. If a price change is published while the loop
runs, one cart is priced against two price lists. The tests pass because the
fake answers instantly and never fails.

Running the calls concurrently with `asyncio.gather` fixes the latency, not the
design. It sends 200 requests where one would do, and turns every large cart into
a load spike on pricing. Fix: give the remote interface the coarse grain that
Fowler's advice on remote calls asks for, "batch all that into a single call":

```python
# checkout/pricing.py: the port gains a batch method; the service gains POST /quotes
class Pricing(Protocol):
    async def quote(self, customer_id: str, sku: str, qty: int) -> int: ...
    async def quote_cart(self, customer_id: str, lines: list[tuple[str, int]]) -> list[int]: ...

# checkout/quote_cart.py
    async def __call__(self, customer_id: str, cart: list[CartLine]) -> Quote:
        unit_cents = await self._pricing.quote_cart(customer_id, [(c.sku, c.qty) for c in cart])
        lines = tuple(QuotedLine(c.sku, c.qty, u) for c, u in zip(cart, unit_cents, strict=True))
        return Quote(lines=lines, total_cents=sum(q.unit_cents * q.qty for q in lines))
```

One round trip, one failure chance, and one price list per quote, provided
pricing prices the batch from a single read. The batch needs a maximum size,
and the client splits larger carts into chunks. This is the cost the case
against splitting early is about. Every chatty interface between two modules has
to be found and redesigned before the network goes between them.
[Phase 2 — The N+1 problem](../02-data/orms-and-access-layers/n-plus-one.md)
is the same shape against a database.

</details>

## Tradeoffs & when it's wrong

The decision is whether a part of the system should become its own service now,
later, or never.

**The case against splitting early.** Each cost listed under What it is
arrives on day one, and the benefits arrive only when their conditions hold:
several teams, divergent load, a real need for isolation. Boundaries drawn
before the domain is understood are usually wrong, and a wrong boundary between
services costs a migration to fix, where between modules it costs a refactor.
Fowler's prerequisites (rapid provisioning, basic monitoring, rapid deployment)
have to exist before the first split, not after it. Debugging moves from a stack
trace to a distributed trace. Local development needs several processes and
their data. The Segment story shows the per-service overhead outgrowing the
benefit when every integration got a service of its own.

**The case for splitting, made as strongly as it can be.** Tilkov's point holds:
a monolith's parts share domain objects and tables freely, and "later" often
means "never", because by then the coupling is everywhere. A boundary that costs
a network call is one that nobody crosses by accident. Independent deploys
remove the release train: one team's broken migration no longer blocks every
other team's fix. A memory leak or a CPU-bound job in a non-critical part can no
longer take checkout down with it. A part with different needs (GPUs, a large
memory footprint, a burst-heavy batch load, a compliance scope such as card
data) can be sized, secured and audited on its own. When the system is a
rewrite of one whose boundaries are known, most of the "wrong boundary" risk is
gone.

Recommendation, given both cases: start as a modular monolith with enforced
boundaries and per-module data, and deploy separate process types when load
profiles differ. Split one module out when a specific signal below holds for
that module, not because the system has grown. The module with the fewest
cross-module calls and no shared tables goes first.

### What would change the answer

- **Do teams regularly wait on each other's changes to ship?** If release
  coordination is a weekly cost, that points to splitting along the team
  boundary that causes the waiting, and to splitting only there.
- **Does one part need a different runtime or scaling profile?** Then deploy it
  as a separate process type from the same codebase first. Split the code only
  if its release cadence or dependencies also differ.
- **Is the domain new, and have the module boundaries changed in the last few
  months?** Then do not split. Boundaries that are still moving are too costly
  to move across a network.
- **Can you provision, deploy and monitor a new service in hours?** If not, the
  split's cost lands on operations first, so build those capabilities before
  the first split.
- **Do the candidate parts share tables, or need one transaction across them?**
  Then they are not ready. Make the data ownership real inside the monolith
  first, and see Phase 10 for the transaction boundary.
- **Must a part be isolated for blast radius or compliance** (card data,
  untrusted user code, a separate security boundary)? Then isolation is reason
  enough to split it, even when it is small.

## Failure modes & operational cost

- **The distributed monolith.** Services that must be deployed together, in
  order, because a change to one breaks another. It has the network's costs and
  none of the independence. It often comes from a split along technical layers
  ("the data service") instead of business capabilities.
- **A shared database behind separate services.** Two services that read and
  write the same tables are one service with two deploys. Every schema change
  needs both teams.
- **Chatty interfaces.** The Find the bug: an interface designed in-process,
  called per item across the network.
- **Untraceable failures.** A request that crosses four services fails in one of
  them. Without trace context propagated across each hop, the error is a
  timeout in the caller's log. See
  [Phase 7 — Distributed tracing](../07-reliability-and-operations/distributed-tracing.md).
- **Per-service overhead.** Each service needs a pipeline, dashboards, alerts,
  dependency upgrades and an owner. Segment's 140 services ended up on
  diverging versions of shared libraries, because a change was often made in
  only one destination's codebase.

The running cost of a split is that per-service overhead plus network time on
every cross-service call. The cost of not splitting is release coordination,
and a blast radius that covers the whole system. That cost is invisible until
the team is big enough to feel it.

## Open questions / to verify

Checked in this session:

- httpx's per-phase timeouts, and the read limit applying per chunk (httpx
  timeouts docs).
- The quotations from Fowler (Microservice Premium, MonolithFirst, the remote
  calls article), Tilkov, Conway and Fowler's three prerequisites.
- The Segment write-up: over 140 services, merged into one, with library
  versions that diverged.
- httpx 0.29 and Node 24 `fetch`: both clients above run against a local stub
  that answers 200, 404, 500, malformed JSON, and too slowly. They give the same
  outcome in each case.

Not checked:

- How well a given platform runs several process types from one build. The
  idea, and the term, are 12-factor's
  [concurrency](https://12factor.net/concurrency) factor.
- The latency and failure arithmetic in the Find the bug uses assumed numbers
  (15 ms, one in a thousand), not measurements.

Candidate for `practiced`: put a local HTTP stub with 15 ms of latency behind a
port that a test suite already fakes. Then measure a 200-line quote before and
after the batch method.

## Sources

- [James Lewis and Martin Fowler — Microservices (2014)](https://martinfowler.com/articles/microservices.html)
- [Martin Fowler — Microservice Premium (2015)](https://martinfowler.com/bliki/MicroservicePremium.html)
- [Martin Fowler — MonolithFirst (2015)](https://martinfowler.com/bliki/MonolithFirst.html)
- [Stefan Tilkov — Don't start with a monolith (2015)](https://martinfowler.com/articles/dont-start-monolith.html)
- [Martin Fowler — Microservice Prerequisites (2014)](https://martinfowler.com/bliki/MicroservicePrerequisites.html)
- [Martin Fowler — Microservices and the First Law of Distributed Objects (2014)](https://martinfowler.com/articles/distributed-objects-microservices.html)
- [Melvin Conway — How Do Committees Invent? (Datamation, 1968)](https://www.melconway.com/Home/Committees_Paper.html)
- [Alexandra Noonan — Goodbye Microservices (Segment, 2018)](https://www.twilio.com/en-us/blog/developers/best-practices/goodbye-microservices)
- [httpx — Timeouts](https://www.python-httpx.org/advanced/timeouts/)
