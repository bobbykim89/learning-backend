---
title: Error design
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

How code inside one process represents and moves failures. It comes down to two
decisions, made for each kind of failure.

**Which kind of failure is it?**

- **Expected failures** are outcomes the business knows about and the caller is
  meant to handle: an unknown gift-card code, an insufficient balance, a
  declined payment. They are part of what the operation *does*, and belong in
  its contract as much as its return value.
- **Unexpected failures** are bugs and broken assumptions: a `KeyError` from a
  missing config entry, a `None` where there is never meant to be one, a
  violated invariant. Nobody between the failure and the top of the stack can do
  anything useful with them. They should reach one top-level handler, which logs
  them, answers with a generic error and alerts someone.

Joe Duffy, describing the error model of Microsoft's Midori operating system,
puts the line in the same place: "A *recoverable error* is usually the result of
programmatic data validation", while "A *bug* is a kind of error the programmer
didn't expect". His section heading is the rule: "Bugs Aren't Recoverable Errors!"

Infrastructure failures (database unreachable, a timeout) are unexpected to the
use case, which cannot fix them. Whether they are worth retrying is the caller's
question: [Error taxonomy for APIs](api-error-taxonomy.md) for HTTP clients,
[Phase 6 — Retries](../06-async-and-distributed/retries-and-backoff.md) for workers.

**Which mechanism carries it?**

- **Exceptions** jump to the nearest matching handler and need no code in the
  layers between. Neither Python nor TypeScript checks which exceptions a
  function can raise; no signature says so.
- **Result values** are returned like any other value (`Charged | Declined`,
  `{ ok: false, error }`). They are in the signature and the type checker can
  insist every case is handled, but every layer between passes them on by hand.

This topic owns in-process failure modelling. Turning failures into an HTTP
response (status, body, retryability) is
[Error taxonomy for APIs](api-error-taxonomy.md). Translating a vendor SDK's
exceptions into the application's own at an adapter is
[Ports and adapters](ports-and-adapters.md), and keeping web-framework
exceptions out of services is [Why the layers exist](why-layers-exist.md).

## Why it exists (what came before)

C reported failure through return codes and `errno`, and ignoring one was the
default. Exceptions made a failure impossible to ignore silently: an unhandled
one stops the program.

Java went further with *checked* exceptions, declared in the signature and
enforced by the compiler. That is the right idea for expected failures, but it
was applied to everything. Anders Hejlsberg, explaining why C# left them out,
named the costs: "Adding a new exception to a throws clause in a new version
breaks client code", and in large systems "you end up having to declare 40
exceptions that you might throw", so people circumvent the feature. His
counter-proposal: "The exception handling should be centralized."

Later designs split the two kinds explicitly. Go returns errors as values and
reserves `panic` for bugs. Rust returns `Result<T, E>`, passes it up with the `?`
operator, and also keeps `panic!` for bugs. In Midori, every bug detected at run
time caused "abandonment": the process was torn down with no attempt to recover.
Python and TypeScript have unchecked exceptions only, so the split is a convention.

## Smallest example

One use case, redeeming a gift card, with two expected failures. In Python
with a small exception family. Callers catch the base class or a specific leaf;
anything that is not a `GiftCardError` is a bug or an outage.

```python
from dataclasses import dataclass
from typing import Protocol


class GiftCardError(Exception):
    """Expected outcomes of gift-card use cases. Callers decide what to do with them."""

class UnknownGiftCard(GiftCardError):
    def __init__(self, code: str) -> None:
        super().__init__(f"no gift card with code {code}")
        self.code = code

class InsufficientBalance(GiftCardError):
    def __init__(self, balance_cents: int, requested_cents: int) -> None:
        super().__init__(f"balance is {balance_cents}, {requested_cents} requested")
        self.balance_cents = balance_cents
        self.requested_cents = requested_cents


@dataclass(frozen=True)
class GiftCard:
    code: str
    balance_cents: int

class GiftCardRepository(Protocol):
    async def get(self, code: str) -> GiftCard | None: ...
    async def debit(self, code: str, amount_cents: int) -> None: ...


class RedeemGiftCard:
    def __init__(self, cards: GiftCardRepository) -> None:
        self._cards = cards

    async def __call__(self, code: str, amount_cents: int) -> int:
        card = await self._cards.get(code)
        if card is None:
            raise UnknownGiftCard(code)
        if card.balance_cents < amount_cents:
            raise InsufficientBalance(card.balance_cents, amount_cents)
        await self._cards.debit(code, amount_cents)
        return card.balance_cents - amount_cents
```

Each exception carries its data as attributes, so no caller parses a message,
and the family is grouped by how callers react, not by which module raised it.
(Two concurrent redemptions can both pass the balance check; `debit` must
re-check atomically, see
[Phase 2 — Optimistic vs pessimistic locking](../02-data/transactions-and-concurrency/optimistic-vs-pessimistic-locking.md).)

The same use case in TypeScript, with a result type. The failures are now in the
signature, and a `switch` with a `never` default makes the compiler reject a
caller that forgets a case:

```typescript
export type RedeemError =
  | { kind: "unknown-card"; code: string }
  | { kind: "insufficient-balance"; balanceCents: number; requestedCents: number };

export type Result<T, E> = { ok: true; value: T } | { ok: false; error: E };

type GiftCard = { code: string; balanceCents: number };

export interface GiftCardRepository {
  get(code: string): Promise<GiftCard | null>;
  debit(code: string, amountCents: number): Promise<void>;
}

export class RedeemGiftCard {
  constructor(private readonly cards: GiftCardRepository) {}

  async run(code: string, amountCents: number): Promise<Result<number, RedeemError>> {
    const card = await this.cards.get(code);
    if (!card) return { ok: false, error: { kind: "unknown-card", code } };
    if (card.balanceCents < amountCents) {
      return {
        ok: false,
        error: { kind: "insufficient-balance", balanceCents: card.balanceCents, requestedCents: amountCents },
      };
    }
    await this.cards.debit(code, amountCents);
    return { ok: true, value: card.balanceCents - amountCents };
  }
}

export function messageFor(error: RedeemError): string {
  switch (error.kind) {
    case "unknown-card":
      return "That gift card code was not recognised.";
    case "insufficient-balance":
      return `The card has ${error.balanceCents} cents left.`;
    default: {
      const unhandled: never = error;
      return unhandled;
    }
  }
}
```

The two versions behave the same. Either language can use either style: Python
can return a union and `match` on it, as the payment port in
[Ports and adapters](ports-and-adapters.md) does. In both, a database outage
still arrives as an exception from `cards.get`.
When code translates one failure into another, it keeps the original as the
cause: `raise X(...) from e` in Python, `new X("...", { cause: err })` in
TypeScript (ES2022).

### Find the bug

A shipping quote. Zones and rates are loaded at startup from two tables that the
operations team maintains. The HTTP layer maps any `ShippingError` to a 422 with
its message and logs it at INFO; any other exception becomes a 500, which is
logged at ERROR and alerts on-call. `level` and `parcels` were parsed from the
request at the boundary.

```python
from collections.abc import Mapping
from enum import Enum


class ServiceLevel(Enum):
    STANDARD = "standard"
    EXPRESS = "express"


class ShippingError(Exception):
    """Expected outcomes of shipping use cases."""

class UnsupportedDestination(ShippingError):
    def __init__(self, country: str) -> None:
        super().__init__(f"we do not ship to {country}")
        self.country = country


class QuoteShipping:
    def __init__(self, zones: Mapping[str, str],
                 rates: Mapping[tuple[str, ServiceLevel], int]) -> None:
        self._zones = zones
        self._rates = rates

    def __call__(self, country: str, level: ServiceLevel, parcels: int) -> int:
        try:
            zone = self._zones[country]
            per_parcel = self._rates[(zone, level)]
        except KeyError as e:
            raise UnsupportedDestination(country) from e
        return per_parcel * parcels
```

<details><summary>Answer</summary>

The `try` covers two lookups that fail for different reasons, and the `except`
gives both the same meaning.

A missing `zones` entry is an expected failure: the customer asked for a country
the business does not ship to. A missing `rates` entry is not. The country is
supported; the rates table simply has no row for that zone and service level.
Suppose operations adds a `nordic` zone with a standard rate and forgets the
express one. Every Norwegian customer who picks express is told "we do not ship
to NO", which is false. The HTTP layer returns 422, a client error, and logs it
at INFO, so no alert fires. The gap is found when someone wonders why Nordic
express orders are zero. The same catch would also turn any future `KeyError`
raised inside that block, from a refactor or a new lookup, into "we do not ship
there".

The underlying error is classifying a failure away from where it happens. Only
the line that reads `zones` knows that a missing key means "unsupported
destination". Fix: give that lookup its own check, and let the other fail as what
it is.

```python
    def __call__(self, country: str, level: ServiceLevel, parcels: int) -> int:
        zone = self._zones.get(country)
        if zone is None:
            raise UnsupportedDestination(country)
        return self._rates[(zone, level)] * parcels
```

A missing rate now raises `KeyError`, becomes a 500 and alerts. Better still,
catch the gap before any customer does, by checking at startup that every zone
has a rate for every level and refusing to start otherwise (the fail-fast idea
from [Configuration and the 12-factor app](configuration-and-12-factor.md)):

```python
def check_rates(zones: Mapping[str, str],
                rates: Mapping[tuple[str, ServiceLevel], int]) -> None:
    missing = sorted({(zone, level.value) for zone in zones.values()
                      for level in ServiceLevel if (zone, level) not in rates})
    if missing:
        raise RuntimeError(f"shipping rates missing for {missing}")
```

If "no express to the Nordic zone" is a product rule rather than a gap, it is a
third outcome with its own name, so the customer is offered standard instead of
being told the country is unsupported.

</details>

## Tradeoffs & when it's wrong

The classification (expected or unexpected) is not a matter of taste: it follows
from whether any caller can act on the failure. The mechanism for expected
failures is the real choice.

**The case for exceptions.** They are the idiom of both languages and of their
frameworks: FastAPI exception handlers, Express error middleware and test
helpers like `pytest.raises` all expect them. A failure that travels unchanged
from the use case to the transport (unknown card becomes 422) costs no code in
the layers between. Stack traces come free. Unexpected failures need exceptions
anyway, so one mechanism covers both, and the family's base class gives one
`except` clause at the edge.

**The case for result values.** The signature tells the truth: a reader, a
reviewer or an AI assistant sees every way the call can fail without reading
its body. With a discriminated union, adding a failure kind is a compile error
at every exhaustive `switch` over it, which an exception hierarchy cannot give in
either language. There is no hidden control
flow, so a step in the middle cannot be skipped by a throw. Results compose in
pipelines and are cheap to construct.

**The costs of each.** Exceptions make the contract invisible: a new subclass
raised deep in a call changes behaviour without telling any caller. Results cost
code, since neither language has Rust's `?`: every layer unwraps and re-wraps.
Libraries such as neverthrow and returns shorten that, at the price of a
dependency and an idiom to learn. Mixing both styles gives every call two error
channels to check.

Recommendation, given those cases: let unexpected failures be exceptions and
catch them in exactly one place per entry point. For expected failures, use a
result type where the immediate caller must branch on the outcome, and a small
domain exception family where the failure usually passes straight through to the
transport. Never catch more than the one operation whose failure you know how to
interpret.

### What would change the answer

- **Does the immediate caller have to act on the failure** (mark the order
  unpaid, compensate, offer another option)? Then return a result, so the type
  checker makes every caller handle it.
- **Does the failure usually travel unchanged through several layers to the
  transport?** Then a domain exception with a shared base, mapped once at the
  edge, costs less code than threading a result through each layer.
- **Is the failure caused by a bug or a broken assumption** (missing config row,
  impossible state)? Then do not model it at all. Let it raise, and make the top
  level log it and alert.
- **Is the use case also run by a queue worker that retries?** Then expected
  failures must be distinguishable from transient ones by type, because the
  worker decides by type whether to retry, dead-letter or drop the message.
- **Does a library raise for outcomes you consider normal** (an HTTP client that
  raises on 404, an ORM that raises on "no row")? Then translate at the adapter
  into your own result or exception, so its error model stays out of the core.

## Failure modes & operational cost

- **Over-broad catches.** The Find the bug: a `try` around more than the one
  operation it means to guard turns bugs into expected outcomes, and they stop
  alerting. `except Exception` and `catch (err) {}` mid-stack are the extreme
  form.
- **Swallowed failures.** A catch that logs and continues, or returns a default,
  turns an error into wrong data that surfaces later, far from the cause.
- **Log and rethrow.** Each layer that logs before re-raising produces another
  copy of the same failure in the logs. Log once, where it is handled.
- **Lost causes.** In TypeScript, an error thrown while handling another keeps
  no link to it unless it is passed as `{ cause }`. Python chains implicitly: a
  `raise` inside an `except` block records the original as `__context__`, and
  `from e` marks it as the deliberate cause. `from None` hides it from the
  traceback, and it is lost only when the raise happens outside the `except`.
- **Ignored results.** A result-returning call whose return value is dropped
  fails silently, exactly the C problem exceptions were invented to fix. Neither
  compiler warns about an unused return value by default; a linter rule can.
- **Hierarchy sprawl.** Classes no caller distinguishes. Add one only when
  some caller reacts to it differently.

Running cost: an exception family is a few small classes per area. A result
style costs unwrapping code at every layer. Either way, each entry point (HTTP,
each worker, each CLI) needs one top-level handler that is tested and alerts.

## Open questions / to verify

Checked in this session, outside the repository: the Python example and the
Find the bug with its fix pass `mypy --strict` (mypy 2.5.0, Python 3.13) and were
run. The buggy quote answers "we do not ship to NO" for Nordic express; the fix
raises `KeyError`, and `check_rates` reports `('nordic', 'express')`. The
TypeScript example compiles under 5.9.3 `--strict` and runs on Node 24; removing
one `case` from `messageFor` is a compile error. `new Error(msg, { cause })`
compiles with an ES2022 target. Python 3.13 sets `__context__` on a raise inside
`except`, sets `__suppress_context__` with `from None`, and records nothing when
the raise follows the `except` block; a TypeScript error thrown inside `catch` has
no `cause` unless one is passed.

Not checked: the relative cost of raising versus returning in CPython and V8,
which is why no performance claim is made; the APIs of neverthrow and returns,
named as examples only; Duffy's article beyond the quoted lines.
`GiftCardRepository` is illustrative.

Candidate for `practiced`: take one use case with three or more expected
failures, write it once with an exception family and once with a result type,
then add a fourth failure kind and count what each version makes you change and
what each lets you forget.

## Sources

- [Joe Duffy — The Error Model (2016)](https://joeduffyblog.com/2016/02/07/the-error-model/)
- [Bill Venners and Bruce Eckel — The Trouble with Checked Exceptions: A Conversation with Anders Hejlsberg (Artima, 2003)](https://www.artima.com/articles/the-trouble-with-checked-exceptions)
- [Python — Errors and Exceptions (exception chaining)](https://docs.python.org/3/tutorial/errors.html)
- [MDN — Error: cause](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error/cause)
- [TypeScript Handbook — Narrowing (discriminated unions, exhaustiveness checking)](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [The Rust Programming Language — Recoverable Errors with Result](https://doc.rust-lang.org/book/ch09-02-recoverable-errors-with-result.html)
