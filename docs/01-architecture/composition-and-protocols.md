---
title: Composition over inheritance; protocols and structural typing
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

Two ways for one piece of code to reuse another:

- **Inheritance.** `class MeteredBlobStore(BlobStore)` gets every method of
  `BlobStore` and may override some. It bundles two things: *code reuse* (the
  subclass runs the base class's code) and *subtyping* (the subclass may be passed
  wherever the base class is expected).
- **Composition.** `MeteredBlobs` holds a blob store and calls it. It reuses code
  by delegation and gets subtyping, if it needs it, from an interface.

The second half of this topic is *how a type checker decides that one type may
stand in for another*. Python and TypeScript answer differently, and the
difference decides how much ceremony composition costs.

- **Nominal subtyping** (by declared name). `A` is accepted where `B` is expected
  only if `A` declares that it inherits from `B`. This is how Python's type
  checkers treat ordinary classes. The typing spec describes nominal subtyping as
  what Python's type system "predominantly uses". A class with exactly the right
  methods, but no base class, is rejected.
- **Structural subtyping** (by shape). `A` is accepted where `B` is expected if it
  has the members `B` requires, whatever it declares. In Python this applies only
  to `typing.Protocol` classes (PEP 544). In TypeScript it is the default for
  every type: the handbook says "Type compatibility in TypeScript is based on
  structural subtyping".

Three precise edges:

- **Python at runtime checks nothing.** Annotations are not enforced; duck typing
  works whatever the type checker says. "Nominal" and "structural" describe
  mypy and pyright, and `isinstance`.
- **`isinstance` and Protocols.** `isinstance(x, SomeProtocol)` raises `TypeError`
  unless the protocol is decorated with `@runtime_checkable`, and even then it
  checks only that the attributes exist, "ignoring their type signatures" (Python
  docs).
- **TypeScript classes with `private` or `protected` members are compared
  nominally on those members.** Two classes with the same shape are not
  assignable to each other if either has a private member, because a private
  member must come "from the same class" (handbook). An interface has no private
  members, so this never arises when you depend on an interface.

## Why it exists (what came before)

Inheritance was the headline reuse mechanism of 1990s object-oriented languages,
and deep hierarchies were common. *Design Patterns* (Gamma, Helm, Johnson and
Vlissides, 1994) put the reaction in one line: "Favor object composition over
class inheritance." Their argument was that inheritance exposes a subclass to
its parent's implementation details, so a change in the parent can break the
subclass. This problem later got the name *fragile base class*.

Statically typed languages of that era were nominal, so composition through an
interface required the provider to declare `implements SomeInterface`. A
third-party class could not satisfy your interface without an adapter. Go's
implicitly satisfied interfaces and TypeScript's structural types removed that
step. Python had duck typing at runtime all along but no way to express it to a
type checker until Protocols arrived (PEP 544, Python 3.8). Before that, the
choices were an ABC the provider had to inherit from, or no checking at all.

## Smallest example

The same consumer written against a concrete class, then against a Protocol:

```python
from typing import Protocol

class PgUserRepository:
    def __init__(self, pool: Pool):
        self._pool = pool
    def get(self, user_id: str) -> User | None: ...
    def save(self, user: User) -> None: ...

class InMemoryUsers:                      # no base class
    def __init__(self) -> None:
        self._rows: dict[str, User] = {}
    def get(self, user_id: str) -> User | None:
        return self._rows.get(user_id)
    def save(self, user: User) -> None:
        self._rows[user.id] = user

def deactivate_by_class(users: PgUserRepository, user_id: str) -> None: ...
deactivate_by_class(InMemoryUsers(), "u1")  # mypy: incompatible type "InMemoryUsers"


class UserStore(Protocol):
    def get(self, user_id: str) -> User | None: ...
    def save(self, user: User) -> None: ...

def deactivate(users: UserStore, user_id: str) -> None: ...
deactivate(InMemoryUsers(), "u1")         # accepted: matched by shape
deactivate(PgUserRepository(pool), "u1")  # accepted, and Pg never names UserStore
```

The Protocol lives with the consumer, so neither repository has to know it
exists. That is the consumer-owned interface from
[SOLID, pragmatically](solid-pragmatically.md), at no cost to the providers.

In TypeScript every interface already works this way, with one trap when a
parameter is typed as a class rather than an interface:

```typescript
export interface UserStore {
  get(userId: string): Promise<User | null>;
  save(user: User): Promise<void>;
}

export class PgUserRepository {
  constructor(private readonly pool: Pool) {}
  async get(userId: string): Promise<User | null> { /* ... */ return null; }
  async save(user: User): Promise<void> { /* ... */ }
}

export class InMemoryUsers {               // no `implements`
  private readonly rows = new Map<string, User>();
  async get(userId: string) { return this.rows.get(userId) ?? null; }
  async save(user: User) { this.rows.set(user.id, user); }
}

function deactivate(users: UserStore, userId: string) { /* ... */ }
deactivate(new InMemoryUsers(), "u1");     // accepted

function deactivateByClass(users: PgUserRepository, userId: string) { /* ... */ }
deactivateByClass(new InMemoryUsers(), "u1");
// error: property 'pool' is missing in type 'InMemoryUsers'
```

Typing a parameter as a class makes the class's private fields part of what the
caller must supply. Adding a `private readonly pool` to `InMemoryUsers` does not
help either: the compiler then reports that the two types "have separate
declarations of a private property 'pool'". Depend on the interface.

Structural typing cuts the other way too. `type UserId = string` and
`type OrderId = string` are the same type, so one can be passed where the other is
expected. Telling them apart takes deliberate branding; see
[Phase 9 — Making illegal states unrepresentable](../09-testing-and-quality/types-for-correctness.md).

### Find the bug

Storage usage is billed per tenant. `BlobStore` is the team's shared storage
class; the billing team added metering by subclassing it.

```python
# storage/blob_store.py
class BlobStore:
    def __init__(self, client: ObjectStoreClient, bucket: str):
        self._client = client
        self._bucket = bucket

    def get(self, tenant_id: str, key: str) -> bytes:
        return self._client.download(self._bucket, f"{tenant_id}/{key}")

    def put(self, tenant_id: str, key: str, data: bytes) -> None:
        self._client.upload(self._bucket, f"{tenant_id}/{key}", data)

    def put_many(self, tenant_id: str, items: dict[str, bytes]) -> None:
        for key, data in items.items():
            self.put(tenant_id, key, data)


# billing/metered_store.py
class MeteredBlobStore(BlobStore):
    def __init__(self, client: ObjectStoreClient, bucket: str, usage: UsageMeter):
        super().__init__(client, bucket)
        self._usage = usage

    def put(self, tenant_id: str, key: str, data: bytes) -> None:
        super().put(tenant_id, key, data)
        self._usage.record(tenant_id, "storage_bytes_written", len(data))

    def put_many(self, tenant_id: str, items: dict[str, bytes]) -> None:
        super().put_many(tenant_id, items)
        self._usage.record(tenant_id, "storage_bytes_written",
                           sum(len(data) for data in items.values()))
```

<details><summary>Answer</summary>

Bulk uploads are billed twice. `BlobStore.put_many` calls `self.put` for each
item, and `self` is a `MeteredBlobStore`, so each item goes through the
subclass's `put` and is recorded once there. Then the subclass's `put_many` records
the whole batch again. A tenant who uploads 8 bytes in one batch is billed for 16.

The subclass is correct only relative to an implementation detail of its parent:
whether `put_many` calls `put`. That is the fragile base class problem. Each method
in both classes reads correctly on its own. The fault is in how they interact,
and the subclass author would have had to read the base class's code to see it.

The tempting fix is to delete the `put_many` override. It works today, but it now
depends on the same detail from the other side. If someone later rewrites
`put_many` to use the object store's batch upload, which no longer calls `put`,
bulk uploads stop being billed at all, and no test in `storage/` would notice.

Fix: compose instead of inheriting. The wrapper calls the inner store, whose
`put_many` calls the *inner* `put`, never the wrapper's.

```python
class Blobs(Protocol):
    def get(self, tenant_id: str, key: str) -> bytes: ...
    def put(self, tenant_id: str, key: str, data: bytes) -> None: ...
    def put_many(self, tenant_id: str, items: dict[str, bytes]) -> None: ...

class MeteredBlobs:
    def __init__(self, inner: Blobs, usage: UsageMeter):
        self._inner = inner
        self._usage = usage

    def get(self, tenant_id: str, key: str) -> bytes:
        return self._inner.get(tenant_id, key)

    def put(self, tenant_id: str, key: str, data: bytes) -> None:
        self._inner.put(tenant_id, key, data)
        self._usage.record(tenant_id, "storage_bytes_written", len(data))

    def put_many(self, tenant_id: str, items: dict[str, bytes]) -> None:
        self._inner.put_many(tenant_id, items)
        self._usage.record(tenant_id, "storage_bytes_written",
                           sum(len(data) for data in items.values()))
```

The metering is now correct however `BlobStore` implements `put_many`. One edge
moves: the batch is billed only after `inner.put_many` returns, so a batch that
fails partway bills nothing for the blobs it did store, where the subclass's
`put` billed each one as it went. The price is forwarding: `get` has to be
written out, and a method added to `Blobs` later must be added here too. The
type checker enforces that wherever a `MeteredBlobs` is used as a `Blobs`.

</details>

## Tradeoffs & when it's wrong

**The case for inheritance.** Some frameworks are built on it, and there the base
class's behaviour is a documented contract rather than an accident: exception
hierarchies (`except PaymentError` catches every subclass), ORM model base
classes, test-case base classes. A small, fixed algorithm with one or two
variable steps (template method) is shorter as a base class than as a set of
injected strategies. Inheritance needs no forwarding code: the subclass gets
thirty methods free, where a wrapper writes thirty one-liners. And a nominal base
class, such as an ABC, states intent. A reader sees `class S3Store(BlobStore)` and
knows what it is meant to be.

**The case for composition.** The wrapper depends only on the inner object's
public interface, never on which of its own methods it calls, so the Find the bug
cannot happen. Behaviours combine without a class per combination (metered and
cached and retried is three small wrappers, not a `MeteredCachedRetryingStore`).
Each piece is tested alone, and the pieces can be rearranged at the composition
root without touching any class.

**Protocol (structural) or ABC (nominal), in Python.** A Protocol lets classes you
cannot edit satisfy your interface: a vendor SDK, another team's module, a
one-off fake. It lives with the consumer. An ABC gives runtime help: instantiating
a subclass that misses an abstract method fails immediately, and `isinstance`
checks are meaningful. It requires every implementation to import and inherit
from it. In TypeScript the question disappears for checking, since every
interface is structural. What remains is whether to write `implements UserStore`
on a class meant to satisfy it. Doing so moves the error to the class
declaration, instead of the first place the class is passed as a `UserStore`.

Recommendation, given those cases: inherit where a framework or an exception
hierarchy expects it, and where the base class is designed for extension and
documents which methods call which. Otherwise compose, and type the collaborator
with a Protocol or interface owned by the consumer. Reach for an ABC in Python when
runtime `isinstance` checks or instantiation-time errors are worth the coupling.

### What would change the answer

- **Does the subclass override methods that the base class calls on itself?**
  Then compose. The subclass's correctness depends on the base's internals, and
  any refactor of the base can break it silently.
- **Does a framework require subclassing for this** (exception types, ORM models,
  framework base classes)? Then inherit. The extension point is the framework's
  documented contract, and wrapping it fights the framework.
- **Is the implementation in code you cannot edit** (a vendor SDK, another team's
  package)? Then type it with a Protocol or interface in your own module. A
  nominal base class would need the provider to inherit from your class.
- **Does code branch on the type at runtime** (`isinstance`, a plugin registry)?
  Then a Protocol is weak, because the runtime check ignores signatures. Use an
  ABC, or a tagged union with an explicit discriminator.
- **Do two concepts share a primitive shape** (user and order IDs are both
  strings)? Then structural typing will let them be swapped. Brand them, or wrap
  them in value types.

## Failure modes & operational cost

- **Fragile base class.** The Find the bug. Self-calls in a base class become a
  hidden contract that subclasses depend on, and nobody wrote that contract
  down.
- **Deep hierarchies.** Understanding one method means reading up four classes
  and tracking which override wins. Python's multiple inheritance and mixins add
  method resolution order to the list.
- **Forwarding that misses a method.** When `copy` is added to `BlobStore`, a
  hand-written wrapper does not have it. Where the wrapper is typed as a `Blobs`
  that includes `copy`, the type checker reports it; untyped Python code fails at
  runtime with `AttributeError`. A wrapper that forwards generically
  (`__getattr__` in Python, a `Proxy` in TypeScript) is worse: `copy` passes
  through and is silently unmetered.
- **False confidence from `@runtime_checkable`.** `isinstance(x, Blobs)` is true
  for any object with methods named `get`, `put` and `put_many`, whatever their
  parameters.
- **Accidental structural matches.** In TypeScript, any object with the right
  members is accepted, including the wrong kind of ID or a different entity with
  the same fields.
- **Explicit Protocol subclasses checked late.** In Python a class may list a
  Protocol as a base. mypy then reports a missing method when the class is
  instantiated, not where the class is declared. Whether pyright does the same was
  not checked.

Running cost: composition adds one call per wrapped method and some forwarding
code. Inheritance has no runtime cost. Its cost is the coupling, and that cost
arrives when the base class changes.

## Open questions / to verify

Checked in this session:

- Python typing docs and the typing spec: Protocols give structural subtyping
  ("static duck-typing"); ordinary classes are nominal; `@runtime_checkable`
  checks only attribute presence, and `isinstance` against a plain Protocol raises
  `TypeError`. Reproduced with mypy 2.5.0 (`--strict`) and Python 3.13, including
  the late error for an explicit Protocol subclass.
- TypeScript handbook, Type Compatibility: structural by default, with private and
  protected members compared by declaration. Reproduced with `tsc --strict`
  (TypeScript 5.9.3).
- The Find the bug's double count, run under Python 3.13 with a fake client and
  meter: 16 bytes recorded for an 8-byte batch through inheritance, 8 through
  composition.

Not checked:

- The *Design Patterns* quotation and its page, and who first used the term
  "fragile base class".
- `ObjectStoreClient.upload`/`download` and `UsageMeter.record` are illustrative
  interfaces, not a specific SDK.

Candidate for `practiced`: find a subclass in a real codebase that overrides a
method its base class calls on itself, write a test that catches the
interaction, and rewrite it as a wrapper.

## Sources

- Erich Gamma, Richard Helm, Ralph Johnson, John Vlissides, *Design Patterns:
  Elements of Reusable Object-Oriented Software* (Addison-Wesley, 1994), chapter 1
- [PEP 544 — Protocols: Structural subtyping (static duck typing)](https://peps.python.org/pep-0544/)
- [Python typing spec — Protocols](https://typing.python.org/en/latest/spec/protocol.html)
- [Python — typing.Protocol and typing.runtime_checkable](https://docs.python.org/3/library/typing.html#typing.Protocol)
- [TypeScript Handbook — Type Compatibility](https://www.typescriptlang.org/docs/handbook/type-compatibility.html)
- Joshua Bloch, *Effective Java*, 3rd ed. (Addison-Wesley, 2018), Item 18, "Favor composition over inheritance"
