---
title: DI in practice — how to choose a DI container
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

A DI container builds an object graph from declarations instead of hand-written
constructor calls. The concept is [Inversion of Control and DI](inversion-of-control-and-di.md),
wiring by hand is [Manual/constructor DI](manual-di.md), and whether a container
is worth having at all is [DI tradeoffs](di-tradeoffs.md). This topic assumes you
are choosing one, and asks which properties actually separate the options. The
named tools are current examples of points in that space, not recommendations.

| Property | Points in the space |
|---|---|
| **How a dependency is named** | A function reference (FastAPI `Depends(get_pool)`). An attribute on a container class (`dependency-injector`'s `Container.orders`). A class, or an explicit token, read from runtime type metadata (NestJS, tsyringe, InversifyJS). |
| **What can resolve outside the web framework** | FastAPI resolves `Depends` while handling a request. A queue worker or CLI gets nothing from it. Standalone libraries resolve anywhere you call them. NestJS can create an application context without HTTP. |
| **Where declarations live** | In handler signatures (FastAPI). In one container class (`dependency-injector`). On the classes themselves as decorators, plus a module or registration list (NestJS, tsyringe, InversifyJS). |
| **When a missing registration surfaces** | At bootstrap, if the container builds the graph at startup. At first resolution, if it builds lazily. FastAPI keeps no registry: a dependency is missing when a handler lacks its `Depends` or a test lacks its override, and that surfaces at request time. |
| **What the build must preserve** | TypeScript containers that resolve by constructor type need parameter decorators and emitted type metadata. Python containers read annotations or explicit providers at runtime and need nothing from a build. |
| **Lifetimes offered** | Singleton, per request, per resolution, plus library-specific variants. The semantics are [Service lifetimes](service-lifetimes.md). |
| **How tests replace a dependency** | A dict on the app object (FastAPI `dependency_overrides`). Overriding a provider (`dependency-injector`). Building a fresh testing module per test (NestJS). A child container (tsyringe). |

One property needs explaining because it trips up people coming from
Python. TypeScript interfaces do not exist at runtime. A container that reads
constructor parameter types from metadata finds a class for a class-typed
parameter. For an interface-typed one it finds nothing usable. Such a parameter
needs an explicit token (`@Inject(ORDER_REPOSITORY)` in NestJS,
`@inject("OrderRepository")` in tsyringe), and the token is bound to a class in
the registration.

## Why it exists (what came before)

Java's containers (Spring, PicoContainer, later Guice) took over wiring once
graphs got large, and Fowler's 2004 article compared their styles. TypeScript's
container style came through Angular. NestJS adopted its module and provider
model for the server, and tsyringe and InversifyJS offer the same decorator-based
resolution without a framework. NestJS and tsyringe depend on TypeScript's
`experimentalDecorators` and `emitDecoratorMetadata` compiler options, which
predate the decorators standard.

Python never settled on a dominant container. Module-level instances and
`mock.patch` covered most needs. FastAPI made per-request dependency resolution
part of routing, which is where many Python developers first meet DI.
`dependency-injector` is a widely used standalone option. It declares
providers on a container class rather than reading constructor types.

## Smallest example

`CancelOrder` from [Layered architecture](layered-architecture.md), wired three
ways. First, FastAPI, with the pool built once in the lifespan handler:

```python
from typing import Annotated
import asyncpg
from fastapi import APIRouter, Depends, Request

def get_pool(request: Request) -> asyncpg.Pool:
    return request.app.state.pool

def get_cancel_order(pool: Annotated[asyncpg.Pool, Depends(get_pool)]) -> CancelOrder:
    return CancelOrder(OrderRepository(pool))

router = APIRouter()

@router.post("/orders/{order_id}/cancel", status_code=204)
async def cancel(
    order_id: str,
    cancel_order: Annotated[CancelOrder, Depends(get_cancel_order)],
) -> None:
    await cancel_order(order_id)
```

The provider functions *are* the wiring, and they run per request. `CancelOrder`
never imports FastAPI, which keeps it callable from a worker. The worker still
needs its own way to build `CancelOrder`, because nothing above runs outside a
request.

The same graph in `dependency-injector`, usable from any entry point:

```python
from dependency_injector import containers, providers

class Container(containers.DeclarativeContainer):
    pool = providers.Dependency(instance_of=asyncpg.Pool)   # supplied by each entry point
    orders = providers.Factory(OrderRepository, pool=pool)
    cancel_order = providers.Factory(CancelOrder, orders=orders)

# worker_main.py
async def main() -> None:
    container = Container()
    container.pool.override(providers.Object(await asyncpg.create_pool(dsn)))
    await consume(queue_url, handler=container.cancel_order())
```

NestJS, where `OrderRepository` is an interface and so needs a token:

```typescript
export const ORDER_REPOSITORY = Symbol("OrderRepository");

@Injectable()
export class CancelOrder {
  constructor(@Inject(ORDER_REPOSITORY) private readonly orders: OrderRepository) {}

  async run(orderId: string): Promise<void> {
    /* same rule as in layered-architecture */
  }
}

@Module({
  controllers: [OrdersController],
  providers: [CancelOrder, { provide: ORDER_REPOSITORY, useClass: PgOrderRepository }],
})
export class OrdersModule {}
```

tsyringe expresses the same binding outside any framework:
`container.register("OrderRepository", { useClass: PgOrderRepository })`, then
`container.resolve(CancelOrder)`, with `CancelOrder` marked `@injectable()` and
its parameter marked `@inject("OrderRepository")`.

### Find the bug

Two test files for the cancel endpoint.

```python
# tests/conftest.py
import pytest
from fastapi.testclient import TestClient
from app.main import app

@pytest.fixture
def client():
    with TestClient(app) as c:
        yield c


# tests/test_cancel_api.py
from app.main import app
from app.deps import get_order_repository

def test_shipped_order_cannot_be_cancelled(client):
    orders = InMemoryOrders([Order(id="o1", status="shipped")])
    app.dependency_overrides[get_order_repository] = lambda: orders
    r = client.post("/orders/o1/cancel")
    assert r.status_code == 409


# tests/test_cancel_db.py: runs against a disposable test database
def test_cancel_persists_status(client, db):
    db.execute("INSERT INTO orders (id, status) VALUES ('o2', 'paid')")
    r = client.post("/orders/o2/cancel")
    assert r.status_code == 204
    assert db.scalar("SELECT status FROM orders WHERE id = 'o2'") == "cancelled"
```

<details><summary>Answer</summary>

The override set in `test_shipped_order_cannot_be_cancelled` is never removed.
`app.dependency_overrides` is a plain dict on the `app` object, and `app` is one
module-level instance shared by the whole test session. pytest runs
`test_cancel_api.py` before `test_cancel_db.py`, so in a full run the database
test's request resolves `get_order_repository` to the in-memory fake, which has
no `o2`. The endpoint returns 404 and the test fails, but only in the full suite
and only in that order. Run alone, or with `-k`, it passes.

The worse version is when the assertions are weak enough to pass against the
fake. Then a test named and filed as a database test silently stops touching the
database.

Fix: clear overrides in teardown, in the fixture every API test uses.

```python
@pytest.fixture
def client():
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()
```

The underlying property is override scope. FastAPI overrides live on a
process-wide object, so isolation is your job. Building a fresh app per test
from a `create_app()` factory ([Manual/constructor DI](manual-di.md)) removes the
shared state entirely. A NestJS testing module can be built per test, and
`dependency-injector` overrides can be scoped to a `with` block.

</details>

## Tradeoffs & when it's wrong

The decision is whether wiring lives in the web framework's own mechanism or in
something independent of it.

**The case for the framework's container.** There is one wiring system, and the
framework's own docs, examples and new hires already know it. Request scope comes
tied to the framework's request lifecycle with no extra glue. Testing utilities
come with it. In NestJS the container is the framework: controllers, guards,
interceptors and modules are all resolved through it, so a second container
means registering everything twice. In FastAPI, `Depends` also handles
per-request concerns that are not really object wiring, such as reading the
current user or a database session with cleanup.

**The case for an independent mechanism** (a hand-written root, or a standalone
library). The same graph serves the HTTP server, the queue worker, the CLI and
the tests. Services stay free of framework imports, so a use case is a plain
class you can call from anywhere. Changing the transport does not touch the
wiring. With FastAPI specifically, a graph expressed only as `Depends` chains
cannot be built outside a request at all.

**Within TypeScript: tokens versus type-based autowiring.** Autowiring by
constructor type is shorter, and refactoring a class name updates the wiring.
Explicit tokens work for interfaces, survive build tools that do not emit
metadata, and make each binding greppable. Most real codebases end up mixing
both, which means knowing which parameters silently depend on metadata.

Recommendation, given both cases: in NestJS, use Nest's container and nothing
else. In FastAPI, keep `Depends` functions as a thin edge that looks objects up
from a graph built once in the lifespan handler, and keep `Depends` out of
service signatures. Reach for a standalone library only after a hand-written
root has become the bottleneck, which [DI tradeoffs](di-tradeoffs.md) weighs.

### What would change the answer

- **Do you have entry points the web framework does not run** (a queue worker, a
  CLI, scheduled jobs)? Then the graph cannot live only in FastAPI `Depends`.
  Build it somewhere both can call, and let `Depends` fetch from it.
- **Is the application already NestJS?** Then use Nest's container. A second
  container beside it duplicates every registration and every lifetime decision.
- **Does your TypeScript build emit decorator metadata?** `tsc` does with
  `emitDecoratorMetadata`; some faster transpilers are believed not to. If yours
  does not, type-based autowiring breaks, so use explicit tokens on every
  parameter or pick a container that needs no metadata.
- **Must a missing registration fail at deploy rather than on the first request
  to a rarely used path?** Then prefer a container that builds the graph at
  startup, or add a startup check that resolves every top-level object.
- **Do tests swap dependencies per test, or run in parallel in one process?** Then
  prefer a container you can instantiate per test over app-global override state.

## Failure modes & operational cost

- **Override leakage between tests.** The Find the bug: order-dependent failures,
  or integration tests that quietly run against fakes.
- **Interface-typed parameter with no token.** Type metadata records no usable
  class for an interface, so resolution fails. In the best case at bootstrap, in
  the worst on first use.
- **Metadata lost in a build change.** Moving from `tsc` to a transpiler that does
  not emit decorator metadata leaves the code compiling and type-checking. It
  then breaks at resolution time.
- **Missing registration on a rare path.** A lazily resolving container boots,
  passes its health check, and fails on the first refund request at 2 a.m.
- **Framework imports in services.** `Depends(...)` defaults or framework
  decorators on use-case classes tie them to the transport. A worker then has to
  import the web framework to run business logic.
- **Library maintenance risk.** A standalone container is a dependency at the
  centre of the graph. If it stops tracking new language versions, replacing it
  touches every class it decorates. Check release activity before adopting one.

Running cost: FastAPI calls each provider function on every request, which is
cheap unless a provider does I/O or heavy construction. Bootstrap-time containers
add startup work proportional to the graph. Request-scoped providers in any
container mean per-request construction of everything that depends on them.

## Open questions / to verify

Checked against primary docs in this session: FastAPI's `app.dependency_overrides`
is a plain dict keyed by the original dependency function, reset by assigning
`{}` (FastAPI "Testing Dependencies with Overrides"). tsyringe's README requires
`experimentalDecorators`, `emitDecoratorMetadata` and a Reflect polyfill, and says
interfaces need `@inject()`. Its default registration scope is Transient.

Not checked:

- FastAPI: `Depends`, `Annotated[...]` dependency style, `Request`,
  `request.app.state`, `APIRouter`, the `status_code` argument, `TestClient` as a
  context manager running the lifespan handler, and `dependency_overrides.clear()`
  (a dict method, so believed equivalent to assigning `{}`). pytest collecting
  test files in sorted order by default, which decides that `test_cancel_api.py`
  runs first.
- asyncpg: `asyncpg.Pool` as an annotation type and `asyncpg.create_pool(dsn)`.
- pytest: `@pytest.fixture` with `yield` for teardown, as the snippets use it.
- `dependency-injector`: `DeclarativeContainer`, `providers.Factory`,
  `providers.Dependency(instance_of=...)`, `provider.override(providers.Object(...))`,
  and overrides as a context manager.
- NestJS: `@Injectable()`, `@Inject(token)`, `@Module({ controllers, providers })`,
  `{ provide, useClass }` custom providers, whether a missing provider fails at
  bootstrap (believed yes), standalone application contexts for non-HTTP entry
  points, the testing module's `overrideProvider`, and whether NestJS still
  requires `experimentalDecorators` and `emitDecoratorMetadata` or supports
  TC39 standard decorators.
- tsyringe: `container.register(token, { useClass })`, `container.resolve`,
  `@injectable()`, `@inject(token)`, child containers, and current release
  activity, which the README did not show.
- NestJS's module and provider model following Angular's: believed from the
  Nest docs' introduction, not rechecked.
- InversifyJS: the docs show version 8 is current. Its binding API, default scope
  and decorator requirements were not checked, and are believed to have changed
  across majors.
- TypeScript: that `emitDecoratorMetadata` records `Object` for an
  interface-typed parameter. Which transpilers (esbuild, swc, Bun) emit decorator
  metadata, and under what flags. Whether TC39 standard decorators (TypeScript 5.0
  and later) support parameter decorators. They are believed not to, which is why
  these libraries still need `experimentalDecorators`.
- `InMemoryOrders`, `db.execute`, `db.scalar`, `app.deps`, `consume`, `dsn` and
  `queue_url` are illustrative.

Candidate for `practiced`: wire one service in FastAPI and in NestJS, add a
worker entry point to each, and note what had to be duplicated.

## Sources

- [FastAPI — Dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/)
- [FastAPI — Testing Dependencies with Overrides](https://fastapi.tiangolo.com/advanced/testing-dependencies/)
- [Dependency Injector documentation](https://python-dependency-injector.ets-labs.org/)
- [NestJS — Providers](https://docs.nestjs.com/providers) and [Custom providers](https://docs.nestjs.com/fundamentals/custom-providers)
- [tsyringe README](https://github.com/microsoft/tsyringe)
- [InversifyJS documentation](https://inversify.io/)
- [TypeScript handbook — Decorators (metadata)](https://www.typescriptlang.org/docs/handbook/decorators.html)
- [Martin Fowler — Inversion of Control Containers and the Dependency Injection pattern](https://martinfowler.com/articles/injection.html)
- Steven van Deursen and Mark Seemann — *Dependency Injection Principles, Practices, and Patterns* (Manning, 2019)
