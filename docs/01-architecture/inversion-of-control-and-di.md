---
title: Inversion of Control and Dependency Injection
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

Two related ideas that are often treated as one.

**Inversion of Control (IoC)** is the general one: a framework calls your code,
rather than your code calling a library. FastAPI and Express call your handler.
pytest and Jest call your test. The event loop calls your callback. You write the
pieces and something else decides when they run. The Hollywood principle, "don't
call us, we'll call you", is the usual one-line version. Almost every framework
inverts control somewhere, so the term on its own says little.

**Dependency Injection (DI)** is one specific inversion: an object does not
construct or look up its collaborators. It is *given* them. The code that used
to decide "which mailer, configured how" moves out of the class and into
whoever builds it. Fowler coined the name in 2004 because "IoC container" was
too vague a description of what the containers of the time did.

Fowler distinguished three forms, and dynamic languages add a fourth that is
used more than the others:

- **Constructor injection.** Collaborators are constructor parameters. The
  object is complete once built. This is the default form in both Python and
  TypeScript.
- **Setter injection.** Collaborators are assigned after construction. The
  object exists in a half-built state in between, which is why it is rare
  outside frameworks.
- **Interface injection.** The object implements an interface through which it
  receives its collaborators. It is mostly historical.
- **Parameter injection.** A plain function takes its collaborators as
  arguments, or a closure captures them: `make_handler(repo)` returns a function
  that uses `repo`. This is DI without classes.

The alternative Fowler compared it with is the **Service Locator**. The object
asks a registry for its collaborator (`locator.get("mailer")`). That still
decouples it from the concrete class, but the dependency is hidden inside the
method body instead of appearing in the signature.

Three things DI is *not*:

- **It is not a container.** A container is one way to do the wiring. Doing it
  by hand is [Manual/constructor DI](manual-di.md); choosing a library is
  [DI in practice](di-frameworks.md).
- **It is not the Dependency Inversion Principle.** That principle is about who
  owns an abstraction, and you can inject a concrete class without it. See
  [SOLID, pragmatically](solid-pragmatically.md).
- **It is not an interface for every class.** TypeScript interfaces and Python
  `Protocol` classes are matched by shape, so a fake needs no base class; see
  [Composition over inheritance; protocols](composition-and-protocols.md).

## Why it exists (what came before)

Fowler traces the term Inversion of Control to Johnson and Foote's 1988 paper on
reusable classes. There it described what distinguishes a framework from a
library.

Dependency injection came out of Java in the early 2000s. Objects either `new`-ed
their collaborators, called global singletons (`Database.getInstance()`), or
looked them up through JNDI in J2EE containers. All three made testing hard: the
real database came along with the object under test. The lightweight containers
of the time (PicoContainer, Spring) wired objects from the outside instead, and
Fowler's 2004 article named and compared the approaches.

Python and JavaScript took a different route, which explains why DI is less
universal in those ecosystems. Their module systems are themselves a seam.
`unittest.mock.patch` and `jest.mock` can swap what a module name resolves to at
test time, so code that constructs its own collaborators can still be tested.
That works, and it has costs, which the Tradeoffs section weighs.

## Smallest example

A signup service that decides its own collaborators, and then the same service
receiving them.

```python
# Before: the class decides everything
import os
from datetime import datetime, timezone

class SignupService:
    def __init__(self):
        self._users = PgUserRepository(os.environ["DATABASE_URL"])
        self._mailer = SmtpMailer(os.environ["SMTP_HOST"])

    def sign_up(self, email: str) -> None:
        user = self._users.create(email, created_at=datetime.now(timezone.utc))
        self._mailer.send_welcome(user)


# After: the class declares what it needs
from typing import Callable

class SignupService:
    def __init__(self, users: UserRepository, mailer: Mailer,
                 now: Callable[[], datetime]):
        self._users = users
        self._mailer = mailer
        self._now = now

    def sign_up(self, email: str) -> None:
        user = self._users.create(email, created_at=self._now())
        self._mailer.send_welcome(user)


# A test passes fakes. No patching, no environment variables, no network.
def test_sign_up_sends_welcome():
    users, mailer = InMemoryUsers(), RecordingMailer()
    fixed = datetime(2026, 1, 1, tzinfo=timezone.utc)
    SignupService(users, mailer, now=lambda: fixed).sign_up("a@example.com")
    assert users.only().created_at == fixed
    assert mailer.sent_to == ["a@example.com"]
```

What moved:

- **Construction.** Some code still builds `PgUserRepository` and `SmtpMailer`.
  That place is the composition root, covered in [Manual/constructor DI](manual-di.md).
- **Configuration.** `os.environ` disappeared from the class. Config is read
  once, at the root; see [Configuration and the 12-factor app](configuration-and-12-factor.md).
- **Nondeterminism.** The clock is a collaborator too. `datetime.now()` inside a
  method is a hidden dependency on the real time, and a test that checks
  `created_at` cannot control it otherwise.

The TypeScript version, with the Service Locator alternative for comparison:

```typescript
export class SignupService {
  constructor(
    private readonly users: UserRepository,
    private readonly mailer: Mailer,
    private readonly now: () => Date,
  ) {}

  async signUp(email: string): Promise<void> {
    const user = await this.users.create(email, this.now());
    await this.mailer.sendWelcome(user);
  }
}

// Service Locator: decoupled from the concrete classes, but the dependencies are
// invisible from outside. `new LocatorSignupService()` compiles even when nothing
// has registered "mailer"; it fails at the first signup.
export class LocatorSignupService {
  async signUp(email: string): Promise<void> {
    const user = await locator.get<UserRepository>("users").create(email, new Date());
    await locator.get<Mailer>("mailer").sendWelcome(user);
  }
}
```

### Find the bug

The signup service after a refactor towards DI, and one of its tests.

```python
import os
from datetime import datetime, timezone
from typing import Callable

from app.mail import SmtpMailer
from app.users import UserRepository


class SignupService:
    def __init__(
        self,
        users: UserRepository,
        mailer: SmtpMailer = SmtpMailer(os.environ["SMTP_HOST"], port=587),
        now: Callable[[], datetime] = lambda: datetime.now(timezone.utc),
    ):
        self._users = users
        self._mailer = mailer
        self._now = now

    def sign_up(self, email: str) -> None:
        user = self._users.create(email, created_at=self._now())
        self._mailer.send_welcome(user)


# tests/test_signup.py
def test_sign_up_creates_user():
    users = InMemoryUsers()
    SignupService(users).sign_up("a@example.com")
    assert users.count() == 1
```

<details><summary>Answer</summary>

The `mailer` default is a real `SmtpMailer` built **once, when the `def`
statement runs**, which is at import time. Python evaluates default argument
values when the function is defined, not when it is called. (The `now` default
is fine: it is a function, and it is called later.) Three consequences:

1. **Importing the module needs `SMTP_HOST`.** Without it, test collection, a CLI's
   `--help` and a migration script that happens to import this module all fail
   with `KeyError`, far from any mail code.
2. **Where `SMTP_HOST` is set, the test sends real mail.** Every caller that
   omits `mailer`, including this test, uses the real one. The test passes and
   emails `a@example.com`. The same happens in staging or in CI, if those set the
   variable.
3. **One mailer instance is shared by every `SignupService` in the process.**
   Whatever state its constructor sets up (a socket, a connection) is created
   before the app has started and shared across threads.

The class still chooses its collaborator. The default just moved that choice
into the signature. That is DI in name only.

Fix: make the dependency required, and build the real one in the composition
root.

```python
class SignupService:
    def __init__(self, users: UserRepository, mailer: Mailer,
                 now: Callable[[], datetime]):
        ...
```

The "every call site must change" cost is the point. Call sites should not be
constructing services; one root should. See [Manual/constructor DI](manual-di.md).
TypeScript evaluates a default parameter on each call, so
`mailer = new SmtpMailer(...)` there builds a fresh mailer per construction
rather than one at import. It is still hidden construction, with the same test
problem.

</details>

## Tradeoffs & when it's wrong

The decision is what a class should receive versus construct or import, and
whether to inject at all or rely on module patching.

**The case for injecting.** Every dependency is visible in the signature, so
reading the constructor tells you what the class can touch. Tests pass a fake
directly, and nothing depends on module paths, so moving a file does not
silently break a patch. Two real implementations (sandbox and live payment
providers, say) are a wiring choice rather than an `if` inside the class. The
clock, randomness and ID generation become controllable. Lifetimes, meaning one
pool for the process versus one session per request, are decided in one place
instead of in every class.

**The case for constructing or importing directly, and patching in tests.** In
Python and TypeScript the module system already provides a seam.
`mock.patch("app.signup.SmtpMailer")` or `jest.mock("./mail")` replaces the
collaborator without adding a single parameter. Small codebases and scripts never
need to pass anything around. Pure functions and value objects gain nothing from
injection: injecting a `slugify` function adds a parameter and removes nothing.
Deep call chains that thread a dependency through five layers just to reach one
leaf are real friction.

**The case for a Service Locator.** It avoids threading parameters through call
chains, and it is sometimes the only option at framework boundaries where you do
not construct the object yourself: an ORM hook, a plugin the framework
instantiates. Seemann's argument against it as a general approach still holds.
The dependencies are invisible, a missing registration fails at runtime rather
than at construction, and every test has to configure global state.

Recommendation, given those cases: inject anything that does I/O, anything
nondeterministic, and anything that has more than one implementation in practice
(a test fake counts). Import pure code directly. Use a locator only where a
framework constructs the object and offers nothing better.

### What would change the answer

- **Does the collaborator do I/O, or read the clock or randomness?** Then inject
  it. Otherwise every test of the class either performs that I/O or patches it.
- **Is it pure computation with one implementation?** Then import it and call it.
  Injecting it adds a parameter and buys no seam you will use.
- **Do your tests already depend on many `patch`/`jest.mock` targets that break
  when files move?** That breakage is the cost DI removes, so move the patched
  collaborators to constructor parameters, starting with the most-patched.
- **Does a framework construct this object for you** (ORM model hooks, plugin
  classes)? Then constructor injection may be impossible, and the framework's own
  hook, or a narrowly scoped locator, is the realistic choice.
- **Does the class already take six or more collaborators?** Then injection is
  showing you a class that does too much. Split it; hiding the parameters behind
  a locator or a "context" object leaves the problem and removes the evidence.

## Failure modes & operational cost

- **DI in name only.** Defaults that build the real thing, as in Find the bug.
  The signature looks injectable and the behaviour is not.
- **Locator creep.** A container or `deps` object passed into every constructor
  is a Service Locator under another name. The signatures stop saying what each
  class uses.
- **Interface per class.** A `UserRepositoryInterface` with exactly one
  implementation and no fake doubles the files and adds nothing. Structural
  typing usually makes the interface unnecessary.
- **Mock-coupled tests.** Injection makes mocks easy, and tests that assert call
  sequences on mocks break on every refactor. Fakes with real behaviour usually
  age better; see
  [Phase 9 — Test doubles](../09-testing-and-quality/test-doubles.md).
- **Patch-target errors, if you patch instead.** `mock.patch` must target the
  name where it is *looked up*, not where it is defined. A wrong target passes
  silently and the real collaborator runs.

Hand-written DI has no runtime cost beyond the constructor calls. Containers add
startup time, resolution overhead and failure modes of their own, which belong to
[DI tradeoffs](di-tradeoffs.md). Lifetime mistakes, such as a per-request value
captured by a singleton, belong to [Service lifetimes](service-lifetimes.md).

## Open questions / to verify

- Python evaluating default argument values once, at function definition, was
  checked against the language reference (compound statements, function
  definitions) in this session. TypeScript/JavaScript evaluating default
  parameters at call time is believed correct, but was not checked against the
  ECMAScript spec.
- `unittest.mock.patch` and the "patch where it is looked up" rule (the "Where to
  patch" section of the `unittest.mock` docs): not rechecked.
- `jest.mock(moduleName)` and its hoisting above imports: behaviour under
  native ES modules is believed to differ from CommonJS; not checked.
- `typing.Callable` versus `collections.abc.Callable` for annotations: which one
  current typing guidance prefers.
- `datetime.now(timezone.utc)` and `os.environ[...]` (raising `KeyError` when
  unset) are standard library and stable; listed for completeness.
- `locator.get<T>(key)` is an illustrative API, not a specific library.

Candidate for `practiced`: take a module that tests currently `patch`, convert
its I/O collaborators to constructor parameters, and compare how many test lines
change and whether any patch targets were silently wrong.

## Sources

- [Martin Fowler — Inversion of Control Containers and the Dependency Injection pattern (2004)](https://martinfowler.com/articles/injection.html)
- [Martin Fowler — Inversion of Control](https://martinfowler.com/bliki/InversionOfControl.html)
- [Ralph Johnson and Brian Foote — Designing Reusable Classes (JOOP, 1988)](http://www.laputan.org/drc/drc.html)
- [Mark Seemann — Service Locator is an Anti-Pattern](https://blog.ploeh.dk/2010/02/03/ServiceLocatorisanAnti-Pattern/)
- [Python language reference — Function definitions (default parameter values)](https://docs.python.org/3/reference/compound_stmts.html#function-definitions)
- [Python — unittest.mock, "Where to patch"](https://docs.python.org/3/library/unittest.mock.html#where-to-patch)
- [Jest — The Jest object (`jest.mock`)](https://jestjs.io/docs/jest-object)
