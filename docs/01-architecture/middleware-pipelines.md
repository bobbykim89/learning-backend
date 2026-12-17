---
title: Middleware and interceptor pipelines
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

An ordered list of functions that every request passes through on its way to a
handler. Each one can:

- **act on the request**: read a header, attach who is calling, start a timer;
- **short-circuit**: send a response itself and never call the rest, as an
  authentication check does with a 401;
- **pass control on** to the next function in the list;
- **handle the outcome**: a response on its way out, or an error.

The concerns that belong here are the cross-cutting ones. They apply to nearly
every request and need no knowledge of what the request is for: request IDs and
logging context, authentication (*who* is calling), body size limits and
parsing, CORS, load shedding, compression, and turning errors into responses.

Frameworks build the list in one of two shapes:

- **Wrapping.** Each middleware calls the rest of the pipeline and gets back the
  response, or the exception. Code before the call runs on the way in, and code
  after it runs on the way out. Starlette and FastAPI (`await call_next(request)`
  returns the response), Koa and NestJS interceptors (`next.handle()`) work this
  way. Pure ASGI middleware wraps the call too, but sees the response as
  messages passing through `send`.
- **Chaining.** Express calls each middleware with `(req, res, next)`. It either
  ends the response or calls `next()` to hand control to the next function in
  the list. Error middleware is a separate kind: a function with four parameters,
  `(err, req, res, next)`, which Express skips until something calls
  `next(err)`. Express 5 also calls `next(err)` itself when an `async`
  middleware or handler rejects.

**Ordering** is the main design tool, and the rules differ by framework:

- **Express.** The docs: "middleware functions that are loaded first are also
  executed first." Error middleware goes last, after the routes.
- **FastAPI.** Middleware declared with `@app.middleware("http")` wraps what was
  declared before it, so the one declared *last* runs *first*.
- **Starlette.** Its built-in error middleware is always outermost. The
  exception handlers sit *inside* user middleware, just before routing. An
  `HTTPException`, or any exception with a registered handler, has already
  become a response by the time user middleware sees it, except a handler
  registered for `500` or `Exception`: Starlette attaches that one to the
  outermost error middleware. Unhandled exceptions, and those, propagate out of
  `call_next`.
- **NestJS.** It layers several kinds of pipeline: middleware, then guards,
  interceptors, pipes, the handler, interceptors again on the way out, and
  exception filters.

Where authorization in particular must be enforced is
[Phase 3 — Enforcement points](../03-security/authorization/enforcement-points.md).
Request-scoped state that middleware sets up is
[Service lifetimes](service-lifetimes.md).

## Why it exists (what came before)

Before pipelines, cross-cutting code was copied into handlers, or into a base
class every handler inherited from. Either way, a new route that forgot it was
unprotected, and a base class ties every handler to one hierarchy. The fix, in
one ecosystem after another, was to make the concern a component that wraps the
application.

PEP 333 (WSGI, 2003) described "Middleware: Components that Play Both Sides".
Such a component acts "as an application to their containing server, and as a
server to a contained application". Java servlet filters, Ruby's Rack and Node's
Connect, which Express grew from, took the same idea. ASGI carried it into
async Python, and Starlette's `call_next` is the ergonomic form of it.

## Smallest example

One pipeline in both frameworks. A health check that skips authentication,
authentication that short-circuits with a 401, and a domain error turned into
a problem-details response. The body format is
[Error taxonomy for APIs](api-error-taxonomy.md).

```python
from dataclasses import dataclass
from typing import Awaitable, Callable
from fastapi import FastAPI, Request, Response
from fastapi.responses import JSONResponse

PROBLEM = "application/problem+json"

@dataclass(frozen=True)
class Principal:
    id: str

class OrderRejected(Exception): ...

Verify = Callable[[str | None], Awaitable[Principal | None]]

def build_app(verify: Verify) -> FastAPI:
    app = FastAPI()

    @app.exception_handler(OrderRejected)
    async def order_rejected(request: Request, exc: OrderRejected) -> JSONResponse:
        return JSONResponse({"title": "Order rejected", "status": 422, "detail": str(exc)},
                            status_code=422, media_type=PROBLEM)

    @app.middleware("http")
    async def authenticate(request: Request,
                           call_next: Callable[[Request], Awaitable[Response]]) -> Response:
        if request.url.path != "/healthz":
            principal = await verify(request.headers.get("authorization"))
            if principal is None:
                return JSONResponse({"title": "Unauthorized", "status": 401},
                                    status_code=401, media_type=PROBLEM)
            request.state.principal = principal
        return await call_next(request)

    @app.get("/healthz")
    async def healthz() -> str:
        return "ok"

    return app
```

```typescript
import express, { type ErrorRequestHandler, type RequestHandler, type Router } from "express";

export type Principal = { id: string };
export class OrderRejected extends Error {}
export type Verify = (authorization: string | undefined) => Promise<Principal | undefined>;

export function authenticate(verify: Verify): RequestHandler {
  return async (req, res, next) => {
    const principal = await verify(req.get("authorization"));
    if (!principal) {
      res.status(401).type("application/problem+json").json({ title: "Unauthorized", status: 401 });
      return;
    }
    res.locals.principal = principal;
    next();
  };
}

export const problems: ErrorRequestHandler = (err, _req, res, next) => {
  if (res.headersSent || !(err instanceof OrderRejected)) return next(err);
  res.status(422).type("application/problem+json")
    .json({ title: "Order rejected", status: 422, detail: err.message });
};

export function buildApp(verify: Verify, orders: Router) {
  const app = express();
  app.get("/healthz", (_req, res) => { res.json("ok"); });
  app.use(authenticate(verify));
  app.use(express.json());
  app.use("/orders", orders);
  app.use(problems);
  return app;
}
```

The two versions reach the same behaviour by different means. In Express the
health check skips authentication because it is registered first and ends the
response. In FastAPI every route passes through every middleware, so the skip is
a path check. Any other error falls through to the framework's default 500 in
both. Phase 0's request-context middleware, from
[Structured logging from day one](../00-mental-models/structured-logging-basics.md),
belongs outermost: the first `app.use` in Express, and the *last*
`@app.middleware` declared in FastAPI.

### Find the bug

An Express service should answer 503, instead of queueing, once 200 requests are
in progress in a process. The handlers are `async` and await the database.

```typescript
// http/shedLoad.ts
import type { RequestHandler } from "express";

export function shedLoad(maxInFlight: number): RequestHandler {
  let inFlight = 0;
  return (_req, res, next) => {
    if (inFlight >= maxInFlight) {
      res.status(503).set("Retry-After", "1").type("application/problem+json")
        .json({ title: "Service Unavailable", status: 503 });
      return;
    }
    inFlight++;
    try {
      next();
    } finally {
      inFlight--;
    }
  };
}

// http/app.ts: buildApp from above, with one line added
export function buildApp(verify: Verify, orders: Router) {
  const app = express();
  app.get("/healthz", (_req, res) => { res.json("ok"); });
  app.use(shedLoad(200));
  app.use(authenticate(verify));
  app.use(express.json());
  app.use("/orders", orders);
  app.use(problems);
  return app;
}
```

<details><summary>Answer</summary>

`next()` does not wait for the request to finish. It runs the next middleware,
and whatever that middleware calls synchronously, up to the first `await`. Then
it returns. `authenticate` awaits `verify` at once, so `next()` returns while
the request has barely started, and `finally` decrements the counter.
`inFlight` stays at 0 or 1 under any load, the limit never trips, and the
service queues and times out, which is what shedding was meant to prevent.

This is the difference between the two shapes. Starlette's `await
call_next(request)` returns the response, so code after it runs after the
handler. Express's `next()` returns `undefined`, so `await next()` does not help
either. Code that must run when a request ends listens for the response's
events. Phase 0's request logger uses `finish` for the same reason.

Fix: release the slot when the response closes. In Node, `close` fires both
when the response finishes and when the client disconnects first:

```typescript
export function shedLoad(maxInFlight: number): RequestHandler {
  let inFlight = 0;
  return (_req, res, next) => {
    if (inFlight >= maxInFlight) {
      res.status(503).set("Retry-After", "1").type("application/problem+json")
        .json({ title: "Service Unavailable", status: 503 });
      return;
    }
    inFlight++;
    res.once("close", () => { inFlight--; });
    next();
  };
}
```

Listening only for `finish` would leak a slot for every client that disconnects
early, and after enough of those the service would shed everything. Choosing
the limit, and shedding by priority rather than first come, is
[Phase 7 — Circuit breakers, bulkheads, load shedding](../07-reliability-and-operations/resilience-patterns.md).

</details>

## Tradeoffs & when it's wrong

The decision is where a concern runs: in the global pipeline, on a group of
routes, or in the handler and service.

**The case for the pipeline.** A concern written once applies to every route,
including the ones added next year by someone who never heard of it. That is why
authentication and request IDs live there: forgetting is impossible, not merely
unlikely. Ordering lets cheap checks reject a request before expensive work.
Shedding before authentication saves the identity provider a call, and a size
limit before parsing saves memory. Handlers stay about their use case.

**The case against.** Middleware is invisible from the handler. Reading a route
does not tell you what ran before it, and the answer depends on registration
order in another file. It sees only the request, so anything that depends on the
domain object (may *this* user cancel *this* order?) cannot be decided there
without loading the object twice. Global middleware runs on routes it should
not, and the exemption list (`/healthz`, `/webhooks/*`, `/public/*`) becomes
a second routing table that drifts. Values passed along on `req` or
`res.locals` are untyped in Express unless declared. Behaviour that differs
between frameworks, as in Find the bug, makes ported middleware subtly wrong.

Recommendation, given both cases: put in the global pipeline only what is true
of every request and needs no domain knowledge. Mount group-specific concerns on
the router for that group, or use FastAPI route dependencies. Keep anything
that needs the use case or its data in the handler or service: object-level
authorization, parsing a specific body (see
[Validation at the boundary](boundary-validation.md)), and transactions
([Phase 2 — Transaction scope](../02-data/transactions-and-concurrency/transaction-scope.md)).

### What would change the answer

- **Does the decision need the object the request is about?** Then it is not
  middleware. Put it in the service, where the object is loaded; Phase 3's
  enforcement-points topic covers authorization specifically.
- **Must it hold for every route, including future ones?** Then put it in the
  global pipeline, with exemptions listed explicitly in one place, rather than
  adding it per route.
- **Is it cheap, and can it reject before expensive work?** Then put it early
  in the order: shedding before authentication, and size limits before body
  parsing.
- **Does only one group of routes need it** (admin, webhooks)? Then mount it on
  that group's router. A global middleware with path exemptions is the wrong
  default here.
- **Does the handler need the request body as a typed value?** Then parse it in
  the handler, or in a dependency the handler calls explicitly, so the type
  checker sees the value. A middleware that attaches it to `req` hides it.

## Failure modes & operational cost

- **Work after `next()` in Express.** The Find the bug. Timing, metrics and
  slot release all need response events there.
- **An outer middleware that never sees the exception.** In Starlette, an
  exception with a registered handler (other than one for `500` or `Exception`)
  becomes a response inside the user middleware. A middleware that commits a
  transaction unless `call_next` raises therefore commits the writes of a
  request that ended in a handled 404 or 409.
- **Error middleware in the wrong place.** An Express error handler registered
  before the routes never sees their errors. One that ignores
  `res.headersSent` cannot help a response already being streamed; the Express
  docs say to delegate to the default handler there.
- **Order changed by a refactor.** Moving one `app.use` line, or reordering
  FastAPI decorators, changes behaviour with no type error. A test that asserts
  the order of effects (401 before body parsing, request ID present in the
  error log) is the only guard.
- **Context lost across `BaseHTTPMiddleware`.** Starlette documents that
  `BaseHTTPMiddleware` stops changes to context variables from propagating back
  up the stack. Pure ASGI middleware avoids it.
- **Per-request cost.** Every global middleware runs on every request,
  including health checks and 404s. A middleware that calls a network service
  adds that service's latency and failure rate to every route.

## Open questions / to verify

Checked in this session:

- Express 5.3.0 (`@types/express` 5.0.6): load order is execution order; error
  middleware has four parameters and goes last; async rejections reach
  `next(err)`; the `headersSent` delegation (Express docs). By running:
  `next()` returns `undefined`, an error handler mounted before the routes never
  sees their errors, and the Find the bug and its fix behave as described under
  load and with client aborts on Node 24.
- FastAPI 0.168.1 with Starlette 1.10.0: the last `@app.middleware` declared
  runs first. `HTTPException` reaches user middleware as a 404 response. An
  unhandled exception propagates out of `call_next`, and so does one whose
  handler is registered for `Exception` (source:
  `Starlette.build_middleware_stack` routes `500`/`Exception` handlers to
  `ServerErrorMiddleware`). The Smallest example behaves the same as the Express
  one for `/healthz`, 401, 422 and 500.
- Starlette docs: stack order and the `BaseHTTPMiddleware` context-variable
  limitation. NestJS docs: the request lifecycle order.
- PEP 333: date and quotations.

Not checked:

- NestJS interceptor API details (`NestInterceptor`, `CallHandler.handle()`
  returning an RxJS `Observable`), and how guards short-circuit.
- Koa's `await next()` semantics, pure ASGI middleware seeing the response
  through `send`, and the history of servlet filters, Rack and Connect: stated
  from memory.
- Whether Node emits `close` exactly once on every Node version this code might
  run on; only Node 24 was tried.
- Typing `res.locals` in Express: declaration merging on `Locals`.

Candidate for `practiced`: write the shedder both ways, run 50 concurrent slow
requests against a limit of 10, and count the 503s. Then abort 10 clients
mid-request and check the counter returns to zero.

## Sources

- [Express — Writing middleware](https://expressjs.com/en/guide/writing-middleware.html)
- [Express — Using middleware](https://expressjs.com/en/guide/using-middleware.html)
- [Express — Error handling](https://expressjs.com/en/guide/error-handling.html)
- [Starlette — Middleware](https://starlette.dev/middleware/)
- [FastAPI — Middleware](https://fastapi.tiangolo.com/tutorial/middleware/)
- [NestJS — Request lifecycle](https://docs.nestjs.com/faq/request-lifecycle)
- [PEP 333 — Python Web Server Gateway Interface v1.0](https://peps.python.org/pep-0333/)
- [Node.js — http.ServerResponse events](https://nodejs.org/api/http.html#class-httpserverresponse)
