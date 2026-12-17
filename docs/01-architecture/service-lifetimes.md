---
title: Service lifetimes
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

How long one instance of a component lives, and so who shares it. Three
lifetimes cover almost every case:

- **Singleton.** One instance per process (or per container). Every request
  shares it. Connection pools, HTTP clients and stateless services belong here.
- **Scoped.** One instance per unit of work, usually a request. A queue message
  or a scheduled job is a unit of work too. Everything in that unit shares it,
  and it is disposed when the unit ends. Database sessions, transactions, units
  of work and the current user belong here.
- **Transient.** A new instance every time something asks for one. This suits
  cheap objects with per-use state.

**Request-scoped state** is the data that belongs to one request: who is calling,
which tenant, which transaction, which request ID. It reaches code as an explicit
parameter, as an injected scoped object, or through an ambient context (Python's
`contextvars`, Node's `AsyncLocalStorage`) that any code can read.

The rule that ties lifetimes together is that **a component may only hold
dependencies that live at least as long as it does**. A singleton that holds a
scoped object keeps the first scope's instance for the life of the process.
Seemann calls this a **captive dependency**. This topic owns that failure.

Where construction happens decides the lifetime when wiring by hand; see
[Manual/constructor DI](manual-di.md). How each container spells lifetimes is
[DI in practice](di-frameworks.md).

## Why it exists (what came before)

CGI and classic PHP started a process, or at least a fresh interpreter state, per
request. Everything was request-scoped by construction, and nothing leaked
between requests because nothing survived them. Long-lived processes (Java
servlet containers, then Node and Python's WSGI and ASGI servers) made sharing possible
and worth doing, because a connection pool only pays if it outlives the request.
They also made it possible to share something that must not be shared.

Containers gave the distinction names. Spring had singleton, prototype and
request scopes. .NET's built-in container uses singleton, scoped and transient,
the vocabulary this topic uses. NestJS exposes default (singleton), request and
transient scopes.

## Smallest example

Singleton and scoped lifetimes plus ambient state, wired by hand in FastAPI:

```python
from contextlib import asynccontextmanager
from contextvars import ContextVar
from typing import Annotated, AsyncIterator
import asyncpg
from fastapi import Depends, FastAPI, Request

request_id: ContextVar[str] = ContextVar("request_id", default="-")

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.pool = await asyncpg.create_pool(DSN)      # singleton
    yield
    await app.state.pool.close()

app = FastAPI(lifespan=lifespan)

@app.middleware("http")
async def bind_request_id(request: Request, call_next):
    token = request_id.set(request.headers.get("x-request-id") or new_id())
    try:
        return await call_next(request)
    finally:
        request_id.reset(token)

async def get_conn(request: Request) -> AsyncIterator[asyncpg.Connection]:
    async with request.app.state.pool.acquire() as conn:  # scoped: one per request
        yield conn

def get_cancel_order(conn: Annotated[asyncpg.Connection, Depends(get_conn)]) -> CancelOrder:
    return CancelOrder(OrderRepository(conn))             # built per request
```

The pool outlives every request. The connection is acquired at the start of the
request and released when the dependency's `yield` resumes. `request_id` can be
read by the logger anywhere in the call without being passed. The rule that
reads the caller's identity takes it as an explicit parameter instead (the
`actor` argument in [Layered architecture](layered-architecture.md)'s refund
example).

NestJS declares the lifetime on the class:

```typescript
@Injectable({ scope: Scope.REQUEST })
export class CurrentTenant {
  constructor(@Inject(REQUEST) private readonly req: Request) {}
  get id(): string {
    return this.req.user.tenantId;
  }
}

@Injectable()   // declared singleton; request-scoped in practice, because of CurrentTenant
export class ReportService {
  constructor(
    private readonly tenant: CurrentTenant,
    @Inject(ORDER_REPOSITORY) private readonly orders: OrderRepository, // token as in DI in practice
  ) {}
}

// The ambient alternative in plain Node: no scope, one store per async call chain.
import { AsyncLocalStorage } from "node:async_hooks";
export const tenantContext = new AsyncLocalStorage<{ tenantId: string }>();
app.use((req, res, next) => tenantContext.run({ tenantId: req.user.tenantId }, next));
// anywhere below the middleware: tenantContext.getStore()?.tenantId
```

Nest's docs say the request scope "bubbles up the injection chain". That rules
out the captive dependency by construction, at the price of building
`ReportService`, and every controller that uses it, on every request.

### Find the bug

A FastAPI service that wires its graph with `dependency-injector`.

```python
# app/container.py
from dependency_injector import containers, providers
from sqlalchemy import create_engine
from sqlalchemy.orm import Session

class Container(containers.DeclarativeContainer):
    config = providers.Configuration()

    engine = providers.Singleton(create_engine, config.database_url, pool_size=10)
    session = providers.Factory(Session, engine)
    orders = providers.Factory(OrderRepository, session=session)
    place_order = providers.Singleton(PlaceOrder, orders=orders)


# app/orders/repository.py
class OrderRepository:
    def __init__(self, session: Session):
        self._session = session

    def add(self, order: Order) -> None:
        self._session.add(OrderRow.from_domain(order))
        self._session.commit()


# app/orders/service.py
class PlaceOrder:
    def __init__(self, orders: OrderRepository):
        self._orders = orders

    def __call__(self, customer_id: str, items: list[LineItem]) -> Order:
        order = Order.new(customer_id, items)
        self._orders.add(order)
        return order


# app/orders/http.py
@router.post("/orders", status_code=201)
def create_order(body: NewOrder, request: Request,
                 user: Annotated[User, Depends(current_user)]) -> OrderOut:
    place_order = request.app.state.container.place_order()
    return OrderOut.from_domain(place_order(user.id, body.items))
```

<details><summary>Answer</summary>

`place_order` is a `Singleton`, and it depends on `orders`, which depends on
`session`. The `dependency-injector` docs say a `Singleton` "makes dependencies
injection only when it creates an object". So the `Factory` providers run once,
for the first request, and that one `Session` is held by `PlaceOrder` for the
life of the process. `Factory` means "new per call" only when something calls
it. Its sole consumer here never calls it again. That is a captive dependency:
a per-unit-of-work object captured by a process-wide one.

What follows:

1. **Concurrent requests share one `Session`.** FastAPI runs plain `def`
   handlers in a thread pool, and SQLAlchemy documents that a `Session`
   "should be used in only one thread or task at a time". Two overlapping
   orders can interleave their flushes and commits, or fail with errors that
   only appear under load.
2. **One failure poisons every later request.** If a commit fails, for example
   on a constraint violation, the session needs a rollback that nothing
   performs. Every later order fails until the process restarts.

It passes development and every single-request test, which is why the captive
dependency is the classic lifetime bug.

Fix: the singleton holds something that is safe to share (a session factory) and
opens a scoped session per call.

```python
from sqlalchemy.orm import sessionmaker

class Container(containers.DeclarativeContainer):
    config = providers.Configuration()
    engine = providers.Singleton(create_engine, config.database_url, pool_size=10)
    session_factory = providers.Singleton(sessionmaker, bind=engine)
    place_order = providers.Singleton(PlaceOrder, session_factory=session_factory)

class PlaceOrder:
    def __init__(self, session_factory: sessionmaker[Session]):
        self._session_factory = session_factory

    def __call__(self, customer_id: str, items: list[LineItem]) -> Order:
        order = Order.new(customer_id, items)
        with self._session_factory() as session:   # closed on exit, even on error
            OrderRepository(session).add(order)
        return order
```

The other fix is to make `place_order` a `Factory` too, so the whole chain is
per call, and close the session at the end of the request. The library also
documents `Singleton` itself as not thread-safe: two first requests may each
build one. Once `PlaceOrder` holds only a factory, a duplicate is harmless.

</details>

## Tradeoffs & when it's wrong

Two decisions: which lifetime each component gets, and how request state reaches
the code that needs it.

**The case for singleton by default.** No per-request allocation, and no graph
to rebuild. Pools and HTTP clients are designed to be shared, and constructing
them per request is the bug in [Manual/constructor DI](manual-di.md). NestJS's
docs "strongly recommend" the default singleton scope unless a provider must be
request-scoped, because request scope costs performance. A stateless service
gains nothing from being rebuilt.

**The case for scoped.** Anything that holds one caller's state, or a resource
that cannot be used concurrently (an ORM session, a connection, a transaction),
is only correct per unit of work. Disposal is automatic at the end of the scope,
so a session or connection is always returned. Tenant and user isolation is
structural: a scoped object cannot see another request's data.

**For request state: explicit parameters versus ambient context.** Parameters
are visible in signatures, trivially testable, and cannot leak. They are verbose
when a value such as a request ID is needed only by the logger, ten calls down.
Ambient context removes that threading. In exchange, the dependency is
invisible, tests have to set up the context, and the value can be lost where
work crosses a thread pool, a background task started after the response, or a
library that queues callbacks.

Recommendation, given those cases: singletons for stateless services and shared
clients; scoped for sessions, transactions, units of work and anything that
holds the caller's identity; explicit parameters for anything a business rule
reads; ambient context only for cross-cutting metadata such as request IDs, trace
context and log fields.

### What would change the answer

- **Does the component hold state that belongs to one caller** (user, tenant,
  open transaction)? Then it must be scoped, or take that state as a call
  parameter. As a singleton it leaks between requests.
- **Is it a resource that cannot be used concurrently, in a server that runs
  handlers concurrently** (thread pool or async)? Then scope it to one request
  or job and never let a singleton hold it.
- **Does a singleton need something scoped?** Inject a factory and open the
  scoped thing per call, or pass the value in per call. In NestJS, accept that the
  consumer becomes request-scoped and measure what that costs.
- **Is the value read only by logging or tracing?** Then ambient context is
  fine. If a rule branches on it, make it an explicit parameter.
- **Does work run outside HTTP requests** (queue consumers, cron)? Then define a
  scope per message or job. A design that assumes a request object exists has
  nothing to bind to there.

## Failure modes & operational cost

- **Captive dependency.** The Find the bug. It shows up as concurrency errors, a
  session stuck needing rollback, or one tenant's data served to another.
- **Per-request data cached on a singleton.** `self._current_user = user` inside
  a shared service is the hand-written version of the same bug, and a data leak
  between users.
- **Scoped resources never disposed.** A session or connection acquired per
  request without a guaranteed release exhausts the pool under load.
- **Ambient context lost or leaked.** A request ID missing from logs written in a
  thread pool or a fire-and-forget task. Or a context variable set in middleware
  without being reset, so it outlives the request.
- **Scope bubbling cost.** In NestJS, adding one request-scoped provider deep in
  the graph silently makes everything above it per request.

Running cost: singletons cost nothing per request; scoped and transient objects
cost an allocation each. The real per-request cost is a connection or session,
which is why pools exist.

## Open questions / to verify

Checked against primary docs in this session: NestJS scopes (`DEFAULT`, `REQUEST`,
`TRANSIENT`; singleton default; request scope bubbling up; the performance
warning). `dependency-injector`'s `Singleton` resolving its injections only when
it first creates the object, and being documented as not thread-safe, with
`ThreadSafeSingleton` and `ThreadLocalSingleton` as alternatives. SQLAlchemy's
`Session` being for one thread or task at a time, and closing when used as a
context manager.

Not checked:

- FastAPI: running plain `def` path operations in a thread pool; `lifespan=`;
  `@app.middleware("http")` with `call_next`; when the code after `yield` in a
  dependency runs relative to sending the response (believed to have changed in
  2023-era versions).
- FastAPI: `request.headers.get(...)`, `router.post(..., status_code=201)`.
- asyncpg: `asyncpg.create_pool(dsn)`, `pool.acquire()` as an async context
  manager, and `pool.close()`.
- `dependency-injector`: `providers.Configuration` and attribute access such as
  `config.database_url`, positional injections (`providers.Factory(Session,
  engine)`), and `providers.Singleton`/`providers.Factory` signatures.
- Express: `app.use(middleware)` and `req.user` (set by authentication
  middleware, not by Express).
- SQLAlchemy: `create_engine(url, pool_size=...)`, `Session.add` and
  `Session.commit`, `Session(engine)` positional, `sessionmaker(bind=...)`, the
  `sessionmaker[Session]` generic annotation, and the exception raised after a
  failed flush (believed `PendingRollbackError` since 1.4).
- NestJS: `@Inject(REQUEST)` from `@nestjs/core`, `@Inject(token)` for an
  interface-typed parameter, and which request object `REQUEST` holds for
  non-HTTP transports. The snippet compiles against `@nestjs/common` 12.7.2.
- Node: `AsyncLocalStorage.run` and `getStore()`, its stability status, and which
  libraries lose the store across callbacks.
- Python: `ContextVar.set` returning a token for `reset`; whether
  `asyncio.to_thread` copies the current context (believed yes) and
  `loop.run_in_executor` does not.
- `new_id`, `DSN`, `CancelOrder`, `Order`, `LineItem`, `OrderRow`, `NewOrder`,
  `OrderOut` and `current_user` are illustrative.

Candidate for `practiced`: reproduce the Find the bug with two concurrent
requests and one forced constraint violation, record the errors, then apply the
factory fix and repeat.

## Sources

- [Mark Seemann — Captive Dependency](https://blog.ploeh.dk/2014/06/02/captive-dependency/)
- [.NET — Dependency injection, service lifetimes](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection#service-lifetimes)
- [NestJS — Injection scopes](https://docs.nestjs.com/fundamentals/injection-scopes)
- [Dependency Injector — Singleton provider](https://python-dependency-injector.ets-labs.org/providers/singleton.html)
- [SQLAlchemy — Session basics](https://docs.sqlalchemy.org/en/20/orm/session_basics.html)
- [FastAPI — Dependencies with yield](https://fastapi.tiangolo.com/tutorial/dependencies/dependencies-with-yield/)
- [Python — contextvars](https://docs.python.org/3/library/contextvars.html)
- [Node.js — Asynchronous context tracking (AsyncLocalStorage)](https://nodejs.org/api/async_context.html)
- Steven van Deursen and Mark Seemann — *Dependency Injection Principles, Practices, and Patterns* (Manning, 2019), chapter on object lifetime
