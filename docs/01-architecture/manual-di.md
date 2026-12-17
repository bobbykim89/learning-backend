---
title: Manual/constructor DI
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

Dependency injection with no library. Each class or function takes its
collaborators as constructor or function parameters (the idea is covered in
[Inversion of Control and DI](inversion-of-control-and-di.md)). The wiring, meaning
which concrete object goes into which parameter, is ordinary code in one place.
Seemann calls this style **Pure DI**. It used to be called "poor man's DI", a
name he dropped because it suggested a lesser form.

The place where the wiring happens is the **composition root**. This topic owns
that concept. The rules:

1. **One root per process entry point.** The HTTP server, the queue worker and the
   CLI each have a `main` that builds the graph it needs. They can share a
   builder function for the common part.
2. **Only the root constructs infrastructure.** Pools, clients, mailers and
   repositories are built there and nowhere else. Every other module receives
   them.
3. **Only the root reads configuration.** Components get values, such as a pool
   size or a host, and never read `config` or `os.environ` themselves. See
   [Configuration and the 12-factor app](configuration-and-12-factor.md).
4. **Lifetime is decided by where construction happens.** Built once in the root
   means one per process. Built inside a function the root passes in (a factory)
   means one per call. The theory of lifetimes, and the bugs they cause, belongs
   to [Service lifetimes](service-lifetimes.md).
5. **The root also tears down,** in reverse order of construction.
6. **Nothing calls back into the root.** A component that asks the root for an
   object at runtime has turned the root into a Service Locator.

A `create_app()` or `buildApp()` application-factory function, common in Python
and Node codebases, is a composition root under another name.

## Why it exists (what came before)

The usual Python or Node starting point is **wiring at import time**. A module
creates its own instance at the top level: `db = Database(os.environ["DATABASE_URL"])`
in `db.py`, and `export const users = new UserRepository(pool)` in
`users.ts`. Importing the module builds the object, and the module cache makes it
a singleton. It is short, and it works until:

- import order starts to matter, and a module reads the environment before
  configuration is loaded;
- a tool that only wants to import code (the test collector, a migration runner,
  `--help`) instead opens database connections;
- tests need a different instance, and have to patch the module path;
- the process needs two configurations at once, for example parallel test
  workers or two tenants.

Java teams had the opposite problem in the early 2000s. Hand-wiring large object
graphs got long, so containers took it over
([DI in practice](di-frameworks.md)). Seemann's later argument was that for
most applications plain code wiring is the better default, because the compiler
or type checker validates it and anyone can read it. Containers earn their place
only once their conventions save more than they hide. When that happens is
[DI tradeoffs](di-tradeoffs.md).

## Smallest example

A Python composition root for a queue worker, reusing the classes from
[Layered architecture](layered-architecture.md) and
[Inversion of Control and DI](inversion-of-control-and-di.md).

```python
# app/composition.py
from dataclasses import dataclass
from datetime import datetime, timezone
import asyncpg

@dataclass(frozen=True)
class Services:
    cancel_order: CancelOrder
    sign_up: SignupService

@dataclass(frozen=True)
class Root:
    services: Services
    pool: asyncpg.Pool
    mailer: SmtpMailer

    async def close(self) -> None:
        await self.mailer.close()        # reverse order of construction
        await self.pool.close()

async def build_root(config: Config) -> Root:
    pool = await asyncpg.create_pool(config.database_url, max_size=config.db_pool_size)
    mailer = SmtpMailer(config.smtp_host, port=config.smtp_port)
    now = lambda: datetime.now(timezone.utc)

    services = Services(
        cancel_order=CancelOrder(OrderRepository(pool)),
        sign_up=SignupService(UserRepository(pool), mailer, now),
    )
    return Root(services, pool, mailer)


# app/worker_main.py: the entry point; the only caller of build_root
import asyncio

async def main() -> None:
    config = load_config()               # parse and validate env once; fail fast
    root = await build_root(config)
    try:
        await consume(config.queue_url, handler=root.services.cancel_order)
    finally:
        await root.close()

asyncio.run(main())


# tests/conftest.py: a test root, same shape, fakes instead of I/O
def build_test_services(now=lambda: datetime(2026, 1, 1, tzinfo=timezone.utc)):
    users, orders, mailer = InMemoryUsers(), InMemoryOrders(), RecordingMailer()
    services = Services(
        cancel_order=CancelOrder(orders),
        sign_up=SignupService(users, mailer, now),
    )
    return services, users, orders, mailer
```

`consume` stands in for whatever queue client the worker uses. Three things are
worth noticing:

- **The pool needs `await`, so the root is async.** Module-level code cannot
  await, which is one practical push away from wiring at import time.
- **The test root is the same shape.** If a test needs a fake, it builds one;
  nothing is patched.
- **An HTTP entry point** builds the same `Root` in the framework's startup hook
  and hands `root.services` to the routers. With FastAPI that hook is the
  lifespan handler. Doing it through FastAPI's `Depends` instead is
  [DI in practice](di-frameworks.md).

The TypeScript root for an HTTP server, including one per-request dependency:

```typescript
// src/compositionRoot.ts
import express from "express";
import { Pool } from "pg";

export function buildApp(config: Config) {
  const pool = new Pool({ connectionString: config.databaseUrl, max: config.dbPoolSize });
  const mailer = new SmtpMailer(config.smtpHost, config.smtpPort);
  const now = () => new Date();

  const cancelOrder = new CancelOrder(new OrderRepository(pool));
  const signUp = new SignupService(new UserRepository(pool), mailer, now);
  // Per request: a factory, so each call gets its own unit of work.
  const placeOrder = new PlaceOrder(() => new PgUnitOfWork(pool), now);

  const app = express();
  app.use(express.json());
  app.use(ordersRouter(cancelOrder, placeOrder));
  app.use(usersRouter(signUp));

  const close = async () => {
    await mailer.close();
    await pool.end();
  };
  return { app, close };
}

// src/main.ts
const config = loadConfig();
const { app, close } = buildApp(config);
const server = app.listen(config.port);
process.on("SIGTERM", () => server.close(() => void close()));
```

The routers receive services, never the pool or the config. That signature is
what keeps transport from skipping layers; see
[Why the layers exist](why-layers-exist.md). Draining in-flight work on shutdown
is [Phase 7 — Graceful shutdown](../07-reliability-and-operations/graceful-shutdown.md).

### Find the bug

```typescript
// src/signup/wiring.ts
export function makeSignupService(config: Config): SignupService {
  const pool = new Pool({ connectionString: config.databaseUrl, max: 10 });
  return new SignupService(
    new UserRepository(pool),
    new SmtpMailer(config.smtpHost, config.smtpPort),
    () => new Date(),
  );
}

// src/signup/routes.ts
export function signupRouter(config: Config): Router {
  const router = Router();
  router.post("/signup", async (req, res, next) => {
    try {
      const service = makeSignupService(config);
      const user = await service.signUp(req.body.email);
      res.status(201).json({ id: user.id });
    } catch (err) {
      next(err);
    }
  });
  return router;
}

// src/main.ts
const config = loadConfig();
const app = express();
app.use(express.json());
app.use(signupRouter(config));
app.listen(config.port);
```

<details><summary>Answer</summary>

`makeSignupService` runs **inside the handler**, so every signup request builds a
new `Pool` and a new `SmtpMailer`, and nothing ever closes them. The wiring code
is correct; the problem is when it runs, which is per request instead of once at
startup.

Why it gets past review and testing: one request at a time, as in development and
in most tests, behaves perfectly. Under load, every request opens its own pool,
and each pool holds connections open while idle until its idle timeout expires.
Postgres has a fixed `max_connections`. Once a burst of signups fills it, *every*
service sharing that database starts failing to connect, not just signup. The
SMTP connections leak the same way. Each request also pays for a fresh database
connection and TLS handshake, which pooling was supposed to avoid (see
[Phase 2 — Connection pooling](../02-data/performance/connection-pooling.md)).

The tell is in the signatures. `signupRouter(config)` receives configuration
rather than collaborators, which means construction has escaped the composition
root.

Fix: construct once, in the root, and give the router the service.

```typescript
// src/main.ts (or compositionRoot.ts)
const config = loadConfig();
const pool = new Pool({ connectionString: config.databaseUrl, max: config.dbPoolSize });
const signUp = new SignupService(
  new UserRepository(pool), new SmtpMailer(config.smtpHost, config.smtpPort), () => new Date());

app.use(signupRouter(signUp));   // signupRouter(service: SignupService)
```

If something really must be per request, the root passes a factory for that one
thing (as `PlaceOrder` gets a unit-of-work factory above). It does not rebuild
the whole graph.

</details>

## Tradeoffs & when it's wrong

The decision is where wiring lives: in one hand-written composition root, in
module-level instances created at import, or in a container.

**The case for module-level instances.** No ceremony at all. The module cache
gives you singletons for free, and it is the idiom of countless Express and Flask
codebases, so new people recognise it. Module patching keeps it testable (that
trade against injection is weighed in
[Inversion of Control and DI](inversion-of-control-and-di.md)). For a script, a
small service with one entry point, or a prototype, a composition root is a file
of plumbing that buys nothing yet.

**The case for one composition root.** The whole graph is readable in one file,
and the type checker validates it: a missing argument is a compile error, not a
runtime surprise. Importing a module has no side effects, so tests, migration
runners and `--help` never open sockets. Startup order and teardown are explicit,
which graceful shutdown needs. Two configurations in one process (parallel test
workers, a second tenant) cost nothing. Every lifetime decision is visible in one
place, so a reviewer can spot the Find the bug above by reading a single file.

**The costs of the root.** It grows to hundreds of lines in a large service and
becomes a merge-conflict hotspot. Adding a dependency to a deep class means
threading it through every constructor above it. Per-request objects need
factories. Nothing checks lifetimes for you, so the Find the bug compiles
cleanly.

**A container** automates the wiring; whether that pays is
[DI tradeoffs](di-tradeoffs.md).

Recommendation, given those cases: a hand-written composition root for any
service that does I/O and has tests, split into per-feature builder functions
(`build_orders(pool)`) once it grows. Module-level instances only in scripts.

### What would change the answer

- **Does importing any module open a connection or read an environment
  variable today?** Then move that construction into a root. Import-time side
  effects break test collection, CLIs and tooling in ways that are hard to trace.
- **Does the codebase have more than one entry point** (HTTP, worker, CLI)? Then
  write one shared `build_services(config)` and a thin root per entry point that
  adds only its transport. Without the shared builder, the roots drift apart.
- **Does the framework already ship a container** (NestJS, for instance)? Then
  use it rather than building a parallel hand-written root. Two wiring systems in
  one app are worse than either one.
- **How big is the graph?** A few dozen objects with mostly process-wide
  lifetimes stay readable by hand. Hundreds of objects with many per-request
  scopes are where a container starts to pay; see [DI tradeoffs](di-tradeoffs.md).
- **Must tests run in parallel with different configurations in one process?**
  Then module-level singletons cannot do it, and an explicit root is required.

## Failure modes & operational cost

- **Construction in per-request code.** The Find the bug: pools and clients
  created per call, which exhausts connections under load and never under test.
- **Configuration leaking past the root.** Components that read `config` or the
  environment have hidden dependencies, and are where construction tends to move
  next.
- **Entry points drifting apart.** The worker's root forgets the retry or metrics
  wrapper that the HTTP root applies. A shared builder prevents it.
- **Missing or misordered teardown.** In Node, a pool that is never closed keeps
  idle clients, and their sockets keep the event loop alive. The process, or the
  test runner, then does not exit until the pool's idle timeout empties it.
  Closing too *early* is the opposite bug: `pool.end()` while requests are still
  running cuts off in-flight queries. The order is stop accepting work, drain,
  then close; see
  [Phase 7 — Graceful shutdown](../07-reliability-and-operations/graceful-shutdown.md).
- **Construction cycles.** If A needs B and B needs A, manual wiring simply cannot
  be written. Treat that as a design signal and extract the shared part. Some
  containers resolve cycles with lazy proxies, which hides the signal.

Runtime cost: none beyond the constructor calls, and startup does exactly the
work written in the root. The ongoing cost is that the root has to be edited
whenever a constructor signature changes.

## Open questions / to verify

Not checked against primary docs in this session unless noted:

- asyncpg: `asyncpg.create_pool(dsn, max_size=...)` and `Pool.close()`.
  Existence was checked in the asyncpg API reference; parameter names and
  defaults were not.
- node-postgres (`pg`): `new Pool({ connectionString, max })` and `pool.end()`.
  Existence was checked in the pool docs. Whether connections open lazily on
  first query, and the default idle timeout (believed to be 10 seconds), were not.
  Also unchecked: that idle clients keep the process alive until that timeout
  (or whether `pg` unrefs idle sockets, e.g. an `allowExitOnIdle` option).
- Express: `express()`, `express.json()`, `app.use(router)`, `Router()`,
  `req.body`, `res.status().json()`, `app.listen()` returning a Node
  `http.Server`, `server.close(callback)`, and `next(err)`.
- Standard library: `dataclasses.dataclass(frozen=True)`, `asyncio.run`,
  `datetime.now(timezone.utc)`; stable, listed for completeness.
- Node: `process.on("SIGTERM", ...)`, and whether `server.close` waits for
  idle keep-alive connections (believed not to, in older Node versions).
- FastAPI: that the startup hook is the `lifespan` handler in current versions,
  replacing `on_event("startup")`. `Depends` is named only; its API belongs to
  the DI-frameworks topic.
- PostgreSQL default `max_connections` (believed 100) and the exact error clients
  see when it is reached.
- `SmtpMailer.close()`, `consume(...)`, `PgUnitOfWork` and `PlaceOrder` are
  illustrative names, not library APIs.

Candidate for `practiced`: build the Find the bug version, run a load generator
against `/signup` while watching `pg_stat_activity`, and record the request
rate at which connections run out. Then move construction into the root and
repeat.

## Sources

- [Mark Seemann — Composition Root](https://blog.ploeh.dk/2011/07/28/CompositionRoot/)
- [Mark Seemann — Pure DI](https://blog.ploeh.dk/2014/06/10/pure-di/)
- [Mark Seemann — When to use a DI Container](https://blog.ploeh.dk/2012/11/06/WhentouseaDIContainer/)
- [Martin Fowler — Inversion of Control Containers and the Dependency Injection pattern](https://martinfowler.com/articles/injection.html)
- [asyncpg API reference](https://magicstack.github.io/asyncpg/current/api/index.html)
- [node-postgres — Pool](https://node-postgres.com/apis/pool)
- [Express 4.x API](https://expressjs.com/en/4x/api.html)
- [FastAPI — Lifespan events](https://fastapi.tiangolo.com/advanced/events/)
