---
title: Feature flags as an architectural tool
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

A feature flag (or toggle) is a decision between code paths that is made at run
time by something outside the code: a config value, a flag service, a rule keyed
on the user. Its point is to separate two events that used to be one. *Deploying*
puts code on servers. *Releasing* turns behaviour on for users. With a flag, code
can be deployed dark and released later, to some users first, and switched off
without a deploy.

Pete Hodgson's article on Martin Fowler's site sorts flags into four categories,
which differ in how long they live and how often their decision changes:

- **Release toggles** hide unfinished or unreleased work. They are "transitionary
  by nature", and their decision is "typically very static". They should be
  short-lived.
- **Experiment toggles** split users for A/B tests. They are "highly dynamic"
  (decided per user) and must keep the same configuration long enough for the
  results to mean something.
- **Ops toggles** control operational behaviour, such as a kill switch that turns
  off an expensive feature when a dependency struggles. "They need to be
  re-configured extremely quickly", often in the middle of an incident.
- **Permissioning toggles** give features to some users (beta testers, a paid
  plan). They can live for years, and their decision is per request.

Hodgson's vocabulary is useful for design. The **toggle point** is the place in
code that branches. The **toggle router** decides which branch is live. The
**toggle context** is what it decides on, usually who the user is. Three design
rules follow from his article:

1. **Keep decision logic out of toggle points.** "One common mistake" is to
   couple the place that branches to the logic that decides. Name a decision for
   what it means (`canBulkInvite`) and compute it in one place.
2. **Invert the decision.** Rather than every component asking the flag service,
   inject the decision, or the chosen implementation, from the composition root,
   so components do not know flags exist. That is the same move as
   [Inversion of Control and DI](inversion-of-control-and-di.md).
3. **Prefer a strategy to a conditional** when a flag has several toggle points
   or a long life: "implement alternative codepaths using some sort of Strategy
   pattern", chosen once, rather than `if` statements in many files.

A flag also has a **lifecycle**, and the last stage is the one that gets skipped.
It is created with an owner and an expiry date. It is rolled out. It reaches 100%.
Then the losing code path and the flag check are deleted from the code, that code
is deployed everywhere, and only then is the flag deleted from the flag store. If
the flag is deleted first, instances still running the old code read a missing
flag and fall back to its default.

How a flag is rolled out (percentages, canaries, blue/green) is
[Phase 8 — Deployment strategies](../08-infrastructure-and-delivery/deployment-strategies.md).
This topic covers the flag as a design element and its lifecycle.

## Why it exists (what came before)

Before flags, the release unit was the deploy and the isolation unit was the
branch. A feature lived on a long-lived branch until it was finished, then merged
in a large, conflict-prone merge, then shipped to everyone at once; turning it off
meant another deploy or a rollback that also removed everything shipped with it.
Configuration switches existed for a long time, but the practice of putting every
unfinished feature behind one grew with continuous delivery and trunk-based
development, where everyone merges to the main branch daily and the main branch
is always deployable. Unfinished work then *has* to be in production, so it has
to be switched off there.

The cost showed up with it. Hodgson's article describes teams that treat flags
"as inventory which comes with a carrying cost", and cites Knight Capital. The
SEC's order on that incident describes the mechanism. In 2012 Knight deployed new
code that "repurposed a flag that was formerly used to activate the Power Peg
code", which had been unused since 2003 but was still "present and callable".
The new code reached only seven of the eight servers. On the eighth, orders
carrying the repurposed flag ran Power Peg, and in about 45 minutes the firm
acquired billions of dollars of unwanted positions and lost more than $460
million. Each part of that chain is a lifecycle failure: dead code behind a flag
never removed, a flag reused for a new meaning, and a deploy that left instances
disagreeing about what the flag meant.

## Smallest example

A release toggle decided at the composition root, in Python. Flag names are a
`Literal` type, so a misspelled name is a type error, and deleting a name from the
type makes every remaining use fail the type check. That is the removal step of
the lifecycle, done by the type checker.

```python
from typing import Literal, Protocol

FlagName = Literal["tax-engine-v2", "bulk-invites", "recommendations"]


class Flags(Protocol):
    def is_enabled(self, flag: FlagName, user_id: str | None = None) -> bool: ...


class TaxCalculator(Protocol):
    def tax_cents(self, subtotal_cents: int, country: str) -> int: ...


def build_checkout(flags: Flags, orders: OrderRepository) -> Checkout:
    tax: TaxCalculator = TaxEngineV2() if flags.is_enabled("tax-engine-v2") else LegacyTax()
    return Checkout(orders, tax)
```

One toggle point, and it is not inside `Checkout`. `Checkout` receives a
`TaxCalculator` and never learns that two exist. Because the choice is made while
the object graph is built, flipping the flag takes effect at the next restart.
That suits a release toggle, whose decision rarely changes, and means flipping it
back is a restart rather than a deploy.

A toggle decided per request, in TypeScript. Bulk invites are being rolled out
user by user, so the decision needs the user. The use case receives the
decision as a function and knows nothing about flags:

```typescript
export type FlagName = "tax-engine-v2" | "bulk-invites" | "recommendations";

export interface Flags {
  isEnabled(flag: FlagName, context?: { userId: string }): boolean;
}

export interface InviteRepository {
  create(email: string, invitedBy: string): Promise<void>;
}

export class BulkInviteNotAvailable extends Error {}

export class InviteMembers {
  constructor(
    private readonly invites: InviteRepository,
    private readonly canBulkInvite: (userId: string) => boolean,
  ) {}

  async run(actorId: string, emails: readonly string[]): Promise<void> {
    if (emails.length > 1 && !this.canBulkInvite(actorId)) throw new BulkInviteNotAvailable();
    for (const email of emails) await this.invites.create(email, actorId);
  }
}

// Composition root: the only code that knows the flag's name.
export function buildInviteMembers(flags: Flags, invites: InviteRepository): InviteMembers {
  return new InviteMembers(invites, (userId) => flags.isEnabled("bulk-invites", { userId }));
}
```

Tests construct `InviteMembers` with `() => true` or `() => false` and need no
flag client. When the rollout finishes, the cleanup is visible: delete the
parameter and the check, delete `"bulk-invites"` from `FlagName`, and the
compiler shows any use that remains.

### Find the bug

A product page shows recommendations from a separate service.
`HttpRecommender` returns an empty list on any error or after its 800 ms
timeout. When the recommendation service is struggling, every product page waits
the full 800 ms, so `recommendations` is an ops toggle: on-call turns it off in the
flag dashboard and pages stop calling the service. The flag client fetches values
before `start` resolves and refreshes them every five seconds.

```typescript
// main.ts
const flags = await FlagClient.start({ url: config.flagsUrl, refreshMs: 5_000 });
const pool = new Pool({ connectionString: config.databaseUrl });

const recommender: Recommender = flags.isEnabled("recommendations")
  ? new HttpRecommender(config.recommenderUrl, { timeoutMs: 800 })
  : new NoRecommendations();

const productPage = new ProductPage(new CatalogRepository(pool), recommender);
buildApp({ productPage }).listen(config.port);

// products/productPage.ts
export interface Recommender {
  forProduct(productId: string, userId: string): Promise<ProductSummary[]>;
}

export class NoRecommendations implements Recommender {
  async forProduct(): Promise<ProductSummary[]> {
    return [];
  }
}

export class ProductPage {
  constructor(
    private readonly catalog: Catalog,
    private readonly recommender: Recommender,
  ) {}

  async render(productId: string, userId: string): Promise<ProductView> {
    const [product, recommended] = await Promise.all([
      this.catalog.get(productId),
      this.recommender.forProduct(productId, userId),
    ]);
    return { product, recommended };
  }
}
```

<details><summary>Answer</summary>

The kill switch is read once, at startup. `flags.isEnabled("recommendations")`
runs while `main.ts` builds the object graph, picks `HttpRecommender`, and is
never asked again. The flag client dutifully refreshes its values every five
seconds, and nothing reads them.

During an incident, on-call turns the flag off. The dashboard shows it off, every
product page still waits 800 ms, and the struggling service still gets every call.
The switch does nothing until each instance restarts, and a rolling restart in the
middle of an incident is slow and adds its own risk. On-call may also conclude
that recommendations were not the cause, since turning them off changed nothing.

The pattern is right for a release toggle, as in the Python example above, and
wrong for an ops toggle. Choosing at the composition root is static (the restart
versus reload tradeoff of
[Configuration and the 12-factor app](configuration-and-12-factor.md)), and a
kill switch has to be dynamic. Fix: keep the single toggle point at the root, and
move the *evaluation* to call time with a small strategy that asks the flag on
every call.

```typescript
// products/productPage.ts
export class ToggledRecommender implements Recommender {
  constructor(
    private readonly enabled: () => boolean,
    private readonly on: Recommender,
    private readonly off: Recommender,
  ) {}

  forProduct(productId: string, userId: string): Promise<ProductSummary[]> {
    return (this.enabled() ? this.on : this.off).forProduct(productId, userId);
  }
}

// main.ts
const recommender = new ToggledRecommender(
  () => flags.isEnabled("recommendations"),
  new HttpRecommender(config.recommenderUrl, { timeoutMs: 800 }),
  new NoRecommendations(),
);
```

`ProductPage` is unchanged and still knows nothing about flags. Turning the flag
off now takes effect within one refresh interval. A kill switch should also be
exercised before it is needed: a test, or a game day, that flips it in a running
instance and checks that the calls stop.

</details>

## Tradeoffs & when it's wrong

**The case for flags.** Deploy and release become separate decisions, so code can
merge to the main branch while unfinished, and a deploy carries less risk because
nothing in it is switched on yet. A bad feature is turned off in seconds, without
rolling back the unrelated changes that shipped with it. Features can go to staff,
then a few customers, then everyone, and a kill switch gives on-call a lever that
needs no engineer and no pipeline. For experiments there is no alternative.

**The case against.** Every flag doubles the number of paths through its code,
and the configurations multiply: ten live flags are over a thousand combinations,
of which the tests cover a handful. Hodgson's advice is to test the configuration
"you expect to become live in production" plus the fallback with new toggles off,
not every combination; the rest is untested. Flags outlive their purpose, and old
paths rot behind them while still being callable. The flag service becomes a
production dependency on the request path, with its own outages and latency. A
flag flip changes production behaviour without code review or the deploy pipeline,
so it needs its own audit trail and permissions. And the code is harder to read:
every `if` on a flag is a question about which world the reader is in.

**Where they meet.** The value of a flag scales with how expensive the alternative
is. If a deploy takes five minutes and a rollback is safe, a small change does not
need a flag; the deploy is the switch. A risky change, one that is slow to roll
back, or one that must reach some users before others, does.

Recommendation, given those cases: use flags for risky releases, kill switches
and experiments; give each one an owner, a type-checked name and an expiry date
when it is created; keep each to one toggle point injected from the root; and
schedule the removal in the same piece of work that creates it.

### What would change the answer

- **Is the change a schema or data-format change?** Then a flag cannot make the
  old and new code run side by side on its own. Both paths must read and write
  data the other understands, which is the expand and contract sequence of
  [Phase 2 — Zero-downtime schema changes](../02-data/schema-evolution/zero-downtime-migrations.md).
- **Must on-call be able to switch it within seconds, without a deploy?** Then it
  is an ops toggle: evaluate it on every call, decide what the flag client
  returns when the flag service is unreachable, and test the switch before an
  incident needs it.
- **Does unfinished work merge to the main branch before it is done?** Then
  release toggles are how it stays dark in production. With branches merged only
  when finished and deploys that are cheap to roll back, a release toggle mostly
  adds a second path to test.
- **Will the flag live for years** (plan tiers, per-customer features)? Then it is
  an entitlement, not a release toggle. Model it as data checked by the
  application's authorization
  ([Phase 3 — Authorization models](../03-security/authorization/authorization-models.md)),
  where a cleanup of stale flags will not delete it.
- **Is a rollback of this change slow or unsafe** (a migration, a partner
  integration, a mobile client that cannot be recalled)? Then a flag pays for
  itself. If a redeploy undoes it in minutes, the flag's carrying cost may exceed
  its value.

## Failure modes & operational cost

- **A dynamic decision evaluated statically.** The Find the bug. A kill switch read
  at startup does nothing when flipped.
- **Stale flags.** A flag at 100% for a year, with the old path still compiled,
  still callable and no longer tested. Someone eventually flips it back, or
  deletes it from the store while code still reads it and falls back to the
  default.
- **Reused flags.** Giving an old flag a new meaning, as Knight did, means any
  instance still running old code interprets it the old way.
- **Inconsistent evaluation in one unit of work.** Reading a dynamic flag twice in
  one request, or once at quote time and again at payment, lets a flip in between
  produce half old and half new behaviour. Evaluate once per unit of work and pass
  the decision along.
- **The flag service on the request path.** If every evaluation is a network call,
  the flag service's latency and outages become the application's. Clients that
  cache values locally and serve the last known values when the service is down
  avoid that, and the default for each flag must be chosen for that case.
- **Untested combinations.** Two flags that were each tested alone interact when
  both are on.

Running cost: a flag service or a config store, with its own availability and
access control; an inventory of flags with owners and expiry dates; cleanup work
for every flag, which is easy to defer forever; and the test matrix each live flag
adds.

## Open questions / to verify

Checked in this session:

- Hodgson's article (revised 9 October 2017): the four categories and the quoted
  phrases on their longevity and dynamism, the toggle point, router and context
  terms, the "one common mistake" of coupling decision points and logic,
  inversion of decision, the Strategy-pattern advice, "inventory which comes with
  a carrying cost", the testing advice, and the Knight Capital reference.
- The SEC order against Knight Capital (Release No. 34-70694, 2013), read in
  full text: the repurposed flag, Power Peg unused since 2003 but "present and
  callable", one of eight servers missing the new code, roughly 45 minutes. The
  SEC press release gives the loss as more than $460 million.
- The Find the bug and its fix compile under TypeScript 5.9.3 `--strict` with
  stub classes and were run on Node 24: after flipping the flag off, the buggy
  wiring still called `HttpRecommender`; the fixed wiring returned `[]` and made
  no call. The Python example passes `mypy --strict` (mypy 2.5.0) with stub
  classes, a misspelled flag name is a mypy error, and removing `"bulk-invites"`
  from `FlagName` is a compile error at its remaining use.

Not checked:

- `FlagClient.start` and its refresh behaviour are illustrative, as are `Pool`,
  `CatalogRepository`, `HttpRecommender`, `buildApp`, `Checkout`,
  `TaxEngineV2`, `LegacyTax` and `OrderRepository`. Real flag SDKs differ in how
  they refresh, what they return before their first fetch, and what they return
  when the service is unreachable. OpenFeature is a vendor-neutral flag API
  worth comparing against; its API was not checked.

Candidate for `practiced`: add a kill switch to one call in a real service, flip
it under load, and measure how long until the calls stop. Then delete a flag end
to end and note every place that had to change.

## Sources

- [Pete Hodgson — Feature Toggles (aka Feature Flags), martinfowler.com](https://martinfowler.com/articles/feature-toggles.html)
- [SEC — Order Instituting Proceedings, Knight Capital Americas LLC, Release No. 34-70694 (2013)](https://www.sec.gov/litigation/admin/2013/34-70694.pdf)
- [SEC — Press release 2013-222 on Knight Capital](https://www.sec.gov/news/press-release/2013-222)
- [Martin Fowler — Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)
- [OpenFeature](https://openfeature.dev/)
