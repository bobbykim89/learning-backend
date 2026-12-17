---
title: DI tradeoffs — container or not
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

The decision whether to bring in a DI container at all, and what it costs when
you do. The bullet names three axes:

- **When a container is overkill.** A hand-written composition root
  ([Manual/constructor DI](manual-di.md)) does the same job with no library. The
  question is when the root costs more to maintain than a container costs to
  run and understand.
- **Magic versus explicitness.** "Magic" here means resolution the type checker
  cannot see: autowiring by constructor type, decorator metadata, string tokens,
  modules patched at startup, registration by scanning or convention. Explicit
  wiring is ordinary function calls, so the type checker validates it and
  go-to-definition finds every construction.
- **Startup cost.** Work the container does before the first request: importing
  every registered module, reading metadata, building or validating the graph,
  constructing eager singletons.

How to choose *among* containers is [DI in practice](di-frameworks.md); what each
lifetime means is [Service lifetimes](service-lifetimes.md).

## Why it exists (what came before)

Containers became the default in Java and .NET because hand-wiring large graphs
was long and repetitive. In those ecosystems they were also how frameworks
plugged in cross-cutting behaviour such as transactions and security proxies.
Seemann, author of *Dependency Injection in .NET* (2011), later argued against
the container as a default. His point is that hand-written wiring is checked by the
compiler, while a container that registers each type explicitly gives up that
checking and saves little typing. Only convention-based registration saves real
effort, and it is also the most magical. Python and TypeScript inherited both the
habit and the critique. NestJS made a container the centre of the framework,
while most Express and FastAPI codebases never adopted one.

## Smallest example

The same change in both styles: `CancelOrder` gains an `AuditLog` collaborator.

```python
class CancelOrder:
    def __init__(self, orders: OrderRepository, audit: AuditLog):
        self._orders = orders
        self._audit = audit


# Hand-written root: the type checker lists every construction site to update.
services = Services(
    cancel_order=CancelOrder(OrderRepository(pool), AuditLog(pool)),
    # ...
)
# tests/conftest.py still says CancelOrder(orders)
#   pyright: Argument missing for parameter "audit"
```

```typescript
// NestJS: no call site changes. The new parameter type is resolved from metadata.
@Injectable()
export class CancelOrder {
  constructor(
    @Inject(ORDER_REPOSITORY) private readonly orders: OrderRepository,
    private readonly audit: AuditLog,
  ) {}
}

@Module({
  providers: [CancelOrder, AuditLog, { provide: ORDER_REPOSITORY, useClass: PgOrderRepository }],
})
export class OrdersModule {}
// Forget AuditLog in `providers` and this still compiles. Nest reports it when it
// builds the module graph, which is at startup, not in the editor.
```

The asymmetry is the whole tradeoff in small. By hand, the change costs one edit
per construction site, and the checker finds every one. With the container, it
costs one registration, and nothing before runtime checks it.

### Find the bug

A daily reminder job in a service wired with `dependency-injector`.

```python
# app/container.py
from datetime import date
from dependency_injector import containers, providers

class Container(containers.DeclarativeContainer):
    wiring_config = containers.WiringConfiguration(
        modules=["app.http.orders", "app.http.users"],
    )
    config = providers.Configuration()
    session_factory = providers.Singleton(make_session_factory, config.database_url)
    users = providers.Factory(UserRepository, session_factory=session_factory)
    mailer = providers.Singleton(SmtpMailer, host=config.smtp_host)
    clock = providers.Object(date.today)


# app/jobs/reminders.py
from collections.abc import Callable
from datetime import date, timedelta
from dependency_injector.wiring import Provide, inject
from app.container import Container

@inject
def send_trial_reminders(
    users: UserRepository = Provide[Container.users],
    mailer: SmtpMailer = Provide[Container.mailer],
    today: Callable[[], date] = Provide[Container.clock],
) -> int:
    sent = 0
    for user in users.trial_ending_on(today() + timedelta(days=3)):
        mailer.send_trial_reminder(user)
        sent += 1
    return sent


# app/jobs/main.py
from app.container import Container
from app.jobs.reminders import send_trial_reminders

container = Container()
container.config.from_dict(load_config())
scheduler.daily("09:00", send_trial_reminders)
scheduler.run_forever()


# tests/test_reminders.py
def test_sends_one_reminder_per_expiring_trial():
    day = date(2026, 3, 1)
    users = InMemoryUsers([trial_user(ends=day + timedelta(days=3))])
    mailer = RecordingMailer()
    assert send_trial_reminders(users=users, mailer=mailer, today=lambda: day) == 1
```

<details><summary>Answer</summary>

`app.jobs.reminders` is not in `wiring_config.modules`, so the container never
wires it. `@inject` wraps the function regardless, but with no injections bound
it supplies nothing. Python falls back to the parameter defaults, which are the
`Provide[...]` marker objects themselves. At 09:00 the job's first line calls
`trial_ending_on` on a marker object instead of a repository, and the job fails.

Everything before that point is green. The type checker does not complain about
the defaults (see Open questions). The test passes because it supplies every
argument explicitly, which bypasses the container. The job process starts and
schedules cleanly. The first sign is a morning without reminder emails, plus a
traceback in a log nobody watches.

That is the magic-versus-explicitness cost in one line: whether a parameter is
filled depends on a list of module names in another file.

Fixes, from least to most explicit:

1. Add `app.jobs.reminders` to `modules`. Every future module that uses
   `Provide` needs the same edit, which is the fragility.
2. Keep `Provide` markers out of job code. Make the job a plain function of its
   collaborators, and let its entry point pass them in:

```python
# app/jobs/main.py
container = Container()
container.config.from_dict(load_config())
scheduler.daily("09:00", lambda: send_trial_reminders(
    container.users(), container.mailer(), container.clock()))
```

Option 2 confines the container to the entry point, which is where a composition
root belongs anyway ([Manual/constructor DI](manual-di.md)).

</details>

## Tradeoffs & when it's wrong

**The case for a container.** In a large graph, adding a dependency to a deep
class is one registration instead of edits to every construction site above it.
Lifetimes are declared next to each registration rather than encoded by where a
constructor call sits. Request scopes come built in, where a hand-written root
needs a factory for every per-request object. Convention-based registration
scales to hundreds of classes with almost no wiring code. When the framework is
built on a container (NestJS), using it is the path of least resistance, and
everyone who has used Spring, .NET or Angular already knows it.

**The case for explicit wiring.** The type checker validates the whole graph, so
a missing argument is an editor error, not a startup or 09:00 failure.
Construction is code that a reader, a new hire or an AI assistant can trace with
go-to-definition. There are no build constraints: no decorator metadata, no
module lists. Startup does exactly what the root says. There is no library to
upgrade, no container semantics to learn (a `Factory` inside a `Singleton`, for
one; see [Service lifetimes](service-lifetimes.md)), and a stack trace contains
only your code.

**Startup cost, both ways.** A container that builds and validates the graph at
startup fails fast, which is good, and pays for that on every cold start. That
matters for serverless functions, scale-to-zero services and autoscaling under a
traffic spike. A lazy container starts quickly and moves its failures to first
use. A hand-written root sits between the two: it does all its work at startup,
but only the work written in it. None of these costs is large or small in
general. Measure the time from process start to ready before blaming or
excusing the container.

Recommendation, given those cases: start with a hand-written root, split into
per-feature builder functions as it grows. Adopt a container when the framework
already is one, or when per-request scopes and graph size make the root the
place where every change collides. When you adopt one, keep it at the entry
points so that classes do not depend on it.

### What would change the answer

- **Do constructor changes keep colliding in one root file, across teams?** Then
  per-feature builders may be enough. If they are not, the container's
  one-registration cost starts to pay.
- **Do many objects need per-request or per-job scopes through deep graphs?**
  Then a container's scope support saves a factory per object, and the case for
  it strengthens.
- **Is cold start user-visible** (serverless, scale to zero)? Then measure
  container bootstrap, and prefer lazy resolution or explicit wiring of only what
  each handler needs.
- **Does CI already enforce a type checker** (mypy, pyright, `tsc --strict`)?
  Then explicit wiring is checked for free, because the checker sees every
  constructor call, and a container gives that up. Without one, that advantage
  of explicit wiring mostly disappears.
- **Do readers trace construction by reading code** (frequent newcomers, heavy
  AI-assisted editing)? Then explicit wiring is cheaper for every one of them.

## Failure modes & operational cost

- **Unwired consumers.** The Find the bug: a marker or unresolved token reaches
  business code, and only the rare path fails.
- **Registration drift.** A provider added to one module or entry point and
  missed in another. It fails at bootstrap at best, on first use at worst.
- **The container as a Service Locator.** Passing the container into classes so
  that they `resolve()` what they need hides every dependency again; see
  [Inversion of Control and DI](inversion-of-control-and-di.md).
- **Hidden cycles.** Containers that resolve cycles with lazy proxies or forward
  references let a design problem persist, where hand wiring would refuse to be
  written.
- **Startup regressions.** Each new module registered or scanned adds to cold
  start. Nobody notices until a latency budget or a health-check timeout does.
- **Upgrade churn.** Containers sit under every class. A breaking release, or an
  abandoned library, is a codebase-wide migration.

Running cost of explicit wiring: constructor calls, plus the root's maintenance.
Running cost of a container: its startup work, per-resolution overhead for scoped
and transient objects, and the time each new contributor spends learning its
rules.

## Open questions / to verify

Checked in this session: `dependency-injector`'s wiring docs (`wire(modules=...,
packages=...)`, `WiringConfiguration` wiring automatically when the container is
created, and `@inject` needing to be the first decorator). In the library's
`wiring.py` source, `@inject` wraps the function even when no container has
wired its module, with an empty injection map, so the parameter default (the
`Provide` marker) reaches the function. The resolver itself is compiled code and
was not read.

Not checked:

- The exact exception text when a `Provide` marker is used as a collaborator.
- Calling a provider to get an instance (`container.users()`), and
  `Provide`/`inject` imported from `dependency_injector.wiring`.
- pyright's exact message for a missing constructor argument (the comment in
  the snippet paraphrases it).
- Whether pyright and mypy accept `users: UserRepository = Provide[...]` without
  error (believed yes, through the library's type stubs).
- What `WiringConfiguration(warn_unresolved=True)` reports, and whether it would
  have caught this.
- `providers.Configuration`, `config.from_dict`, `providers.Singleton` and
  `providers.Factory` call signatures in the current release.
- NestJS: `@Injectable()`, `@Inject(token)`, `@Module({ providers })`, and the
  bootstrap error for a missing provider (believed "Nest can't
  resolve dependencies of ..."), and whether every module's providers are
  instantiated eagerly at bootstrap.
- Seemann's argument is paraphrased from "When to use a DI Container" (2012).
  His later book co-authored with van Deursen may qualify it.
- `make_session_factory`, `scheduler`, `load_config`, `InMemoryUsers`,
  `trial_user` and `RecordingMailer` are illustrative.

Candidate for `practiced`: measure process start to first response for the same
small service wired by hand and with a container, cold, ten times each.

## Sources

- [Mark Seemann — When to use a DI Container](https://blog.ploeh.dk/2012/11/06/WhentouseaDIContainer/)
- [Mark Seemann — Pure DI](https://blog.ploeh.dk/2014/06/10/pure-di/)
- [Dependency Injector — Wiring](https://python-dependency-injector.ets-labs.org/wiring.html)
- [Dependency Injector — wiring.py source](https://github.com/ets-labs/python-dependency-injector/blob/master/src/dependency_injector/wiring.py)
- [NestJS — Modules](https://docs.nestjs.com/modules)
- [Martin Fowler — Inversion of Control Containers and the Dependency Injection pattern](https://martinfowler.com/articles/injection.html)
- Steven van Deursen and Mark Seemann — *Dependency Injection Principles, Practices, and Patterns* (Manning, 2019)
