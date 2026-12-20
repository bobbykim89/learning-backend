---
title: "Insecure deserialization: pickle, YAML, prototype pollution"
phase: 03-security
section: application-vulnerabilities
status: learning
updated: 2026-12-19
---

## What it is

Deserialization turns bytes back into in-memory values. It is insecure when the format lets the
bytes decide *what* gets built or *which* objects get changed, and the bytes come from someone
else. CWE-502, "Deserialization of Untrusted Data". Two shapes matter for a Python and TypeScript
backend:

**Formats whose loading runs code.** Python's `pickle` stores, for each object, a callable and its
arguments, and loading calls it: a pickle is a small program. PyYAML's unsafe loaders do the same
for tags such as `!!python/object/apply:os.mkdir`, which call a named function while the document
is parsed. The OWASP Deserialization Cheat Sheet: "Unpickling can execute arbitrary code; never
unpickle untrusted data." A safe format describes only data: JSON, or YAML loaded with a schema
that builds strings, numbers, lists and maps and nothing else.

**Loading that changes objects it was not asked to change.** In JavaScript, every plain object
inherits from `Object.prototype`. A function that copies keys from parsed input into an existing
object, recursively, writes through `__proto__` to that shared prototype if the input has a
`__proto__` key, and from then on *every* object in the process appears to have the new property.
This is prototype pollution, CWE-1321 ("Improperly Controlled Modification of Object Prototype
Attributes"). `JSON.parse` itself is not the problem: it creates `__proto__` as an ordinary own key.
The problem is the merge, the deep `set`, or the query-string parser that walks the key afterwards.

Formats and their compatibility (JSON, Protobuf, Avro, schema evolution) are
[Phase 0 — Serialization formats](../../00-mental-models/serialization-formats.md); this topic is
only about what loading untrusted bytes can do.

## Why it exists (what came before)

Language-native serialization (Java's `Serializable`, Python's `pickle`, Ruby's `Marshal`, PHP's
`serialize`) was built to save and restore a program's own objects, between processes that trust
each other: a cache, a task queue, a session file. Rebuilding arbitrary objects is the feature.
Those bytes then leaked across trust boundaries: into cookies, queue messages that other services
write, uploaded files, API bodies. YAML inherited the same idea through language-specific tags.
Prototype pollution comes from JavaScript's object model, where configuration-style "deep merge"
utilities treated every key in the input as a path to follow.

## Smallest example

An article can be imported from a YAML file, and its display settings are updated from a JSON body.
Both versions load YAML in its most restricted form, where every scalar is a string, then parse the
result with a schema; settings patches are parsed before they are merged. Python, PyYAML 6.0.5 and
Pydantic 2.14.4. PyYAML's `BaseLoader` builds only strings, lists and maps but ignores explicit
tags, so a subclass turns any other tag into an error, as js-yaml's failsafe schema does:

```python
from typing import Annotated, Literal

import yaml
from pydantic import BaseModel, ConfigDict, StringConstraints


class StringsOnly(yaml.BaseLoader):
    """Strings, lists and maps only; any explicit tag other than those is an error."""

def scalar(loader: StringsOnly, node: yaml.ScalarNode) -> str:
    return loader.construct_scalar(node)

def sequence(loader: StringsOnly, node: yaml.SequenceNode) -> list[object]:
    return loader.construct_sequence(node)

def mapping(loader: StringsOnly, node: yaml.MappingNode) -> dict[object, object]:
    return dict(loader.construct_mapping(node))

def unknown_tag(loader: StringsOnly, node: yaml.Node) -> None:
    raise yaml.YAMLError(f"unknown tag {node.tag}")

StringsOnly.add_constructor("tag:yaml.org,2002:str", scalar)
StringsOnly.add_constructor("tag:yaml.org,2002:seq", sequence)
StringsOnly.add_constructor("tag:yaml.org,2002:map", mapping)
StringsOnly.add_constructor(None, unknown_tag)


class ArticleImport(BaseModel):
    model_config = ConfigDict(extra="forbid", strict=True)
    title: Annotated[str, StringConstraints(min_length=1)]
    tags: list[str] = []
    body: str

def parse_import(text: str) -> ArticleImport:
    return ArticleImport.model_validate(yaml.load(text, Loader=StringsOnly))


class SettingsPatch(BaseModel):
    model_config = ConfigDict(extra="forbid", strict=True)
    theme: Literal["light", "dark"] = "light"
    layout: Literal["list", "grid"] = "list"

def apply_patch(current: dict[str, str], body: object) -> dict[str, str]:
    return {**current, **SettingsPatch.model_validate(body).model_dump(exclude_unset=True)}
```

TypeScript, js-yaml 5.6.1 and Zod 4.6.7. `json: true` makes a duplicate key keep the last value, as
PyYAML does; without it js-yaml throws `duplicated mapping key`:

```typescript
import { FAILSAFE_SCHEMA, load } from "js-yaml";
import { z } from "zod";

const ArticleImport = z.strictObject({ title: z.string().min(1), tags: z.array(z.string()).default([]), body: z.string() });

export function parseImport(text: string) {
  return ArticleImport.parse(load(text, { schema: FAILSAFE_SCHEMA, json: true }));
}

const SettingsPatch = z.strictObject({ theme: z.enum(["light", "dark"]).optional(), layout: z.enum(["list", "grid"]).optional() });

export function applyPatch(current: Record<string, string>, body: unknown): Record<string, string> {
  return { ...current, ...SettingsPatch.parse(body) };
}
```

Both accepted and rejected the same inputs. `title: yes`, `body: 2026-12-19` and `tags: [1, 010]`
stayed the strings `"yes"`, `"2026-12-19"`, `"1"` and `"010"` (YAML 1.1 would have made a boolean,
a date and the octal number 8). Rejected in both: `!!python/object/apply:…`, `!!js/function`,
`!!int`, a custom `!tag`, a `__proto__` or `<<` key, nested lists or maps where strings belong, an
empty document and a second document. A settings patch with `__proto__`, `isAdmin`, `null` or an
unknown value was rejected, and the prototype was untouched.

What the same YAML payload does to the loaders a codebase might reach for (marker directory in the
scratchpad):

| Call | `!!python/object/apply:os.mkdir ['<marker>']` |
|---|---|
| `yaml.load(text, Loader=yaml.UnsafeLoader)`, `yaml.Loader`, `yaml.unsafe_load` | ran `os.mkdir`: marker created |
| `yaml.load(text, Loader=yaml.FullLoader)` | refused `object/apply`, but `!!python/name:os.system` returned the function object |
| `yaml.safe_load`, `Loader=yaml.SafeLoader` | `ConstructorError` |
| `yaml.load(text)` with no loader | `TypeError`: `Loader` is a required argument in PyYAML 6 |
| js-yaml 5.6.1 `load`, any schema | `unknown sequence tag`; it has no code-running tags at all |

`pickle.loads` of an object whose `__reduce__` returns `(os.mkdir, (marker,))` created the marker;
`json.loads` of the same bytes failed to decode.

The merge the settings code avoided, with a JSON body:

```typescript
function naiveMerge(target: any, source: any) {
  for (const key of Object.keys(source)) {
    if (typeof source[key] === "object" && source[key] !== null) { target[key] ??= {}; naiveMerge(target[key], source[key]); }
    else target[key] = source[key];
  }
  return target;
}
naiveMerge({ theme: "light" }, JSON.parse('{"theme":"dark","__proto__":{"isAdmin":true}}'));
const ben: { name: string; isAdmin?: boolean } = { name: "ben" };
console.log(({} as { isAdmin?: boolean }).isAdmin, ben.isAdmin);   // true true
```

`target["__proto__"]` read the prototype of `target`, and the recursion wrote `isAdmin` onto it.
Every object without its own `isAdmin` now answered `true`, including users who never sent a
request. The same body merged into an `Object.create(null)` target, or kept in a `Map`, stayed an
ordinary key. Python has no equivalent for dictionaries: merging `{"__proto__": …}` into a `dict`
adds a key called `__proto__`.

### Find the bug

Article settings are free-form so that the front end can add one without a backend change, and a
`PATCH` merges the body into what is stored.

```typescript
import express from "express";

type Settings = Record<string, unknown>;

const isObject = (value: unknown): value is Settings =>
  value !== null && (typeof value === "object" || typeof value === "function");

export function mergeSettings(target: Settings, patch: Settings): Settings {
  for (const [key, value] of Object.entries(patch)) {
    if (key === "__proto__") continue;
    if (isObject(value) && isObject(target[key])) mergeSettings(target[key], value);
    else target[key] = value;
  }
  return target;
}

export function buildApp(settings: Map<number, Settings>) {
  const app = express();
  app.use(express.json({ limit: "16kb" }));
  app.patch("/articles/:id/settings", (req, res) => {
    const current = settings.get(Number(req.params.id));
    if (current === undefined || !/^[1-9][0-9]{0,14}$/.test(req.params.id)) return void res.status(404).end();
    if (!isObject(req.body) || Array.isArray(req.body)) return void res.status(422).end();
    res.json(mergeSettings(current, req.body));
  });
  return app;
}
```

<details><summary>Answer</summary>

Skipping `__proto__` closes one road to the prototype, not the others. `target[key]` also reads
inherited properties: `target.constructor` is the `Object` function, which `isObject` accepts, and
`Object.prototype` is one more step down. The body
`{"constructor": {"prototype": {"isAdmin": true}}}` recursed into `Object`, then into
`Object.prototype`, and set `isAdmin` there.

Against a local Express 5.3.0 server: after that one `PATCH`, `({}).isAdmin` and an unrelated
`{ name: "cara" }` object both returned `true`. Nesting it under an existing object key
(`{"layout": {"constructor": …}}`) did the same, and so did both under `--disable-proto=delete` and
`--disable-proto=throw`: the flag removes the `__proto__` accessor, and the OWASP Prototype
Pollution Prevention Cheat Sheet notes that `constructor.prototype` remains.

Fix: refuse all three names, and only recurse into the target's own properties.

```typescript
const FORBIDDEN = new Set(["__proto__", "constructor", "prototype"]);

export function mergeSettings(target: Settings, patch: Settings): Settings {
  for (const [key, value] of Object.entries(patch)) {
    if (FORBIDDEN.has(key)) continue;
    if (isObject(value) && Object.hasOwn(target, key) && isObject(target[key])) mergeSettings(target[key], value);
    else target[key] = value;
  }
  return target;
}
```

With the fix, every variant above left the prototype clean and ordinary patches still merged.
`{"toString": {…}}` now became an own key on the settings object rather than a write into the
shared `Object.prototype.toString` function, which the original version also did. The better
design is the one in the smallest example: a schema that lists the settings, so that no unknown key
reaches a merge.

</details>

## Tradeoffs & when it's wrong

**The case for native serialization.** `pickle` and its relatives round-trip any object graph with
no schema work, are fast, and are fine between processes that trust each other: a worker reading a
cache only it writes, `multiprocessing` handing arguments to a child. **Against:** the moment
anyone else can write the bytes, it is remote code execution, and "trusted" storage (a cache, a
queue, a cookie) is often writable by more parties than intended.

**Signing serialized data.** An HMAC over the pickled bytes, checked before `pickle.loads`, does
stop outsiders: a blob with a wrong MAC was rejected. It is still not a fix for a format that runs
code. Anyone with the key can run code on every reader: a payload signed with the key ran
`os.mkdir` on load. And signing proves who wrote a blob, not when: an old signed blob still loaded.
Signing fixes tampering for data you produced; it does not make loading a code-running format safe
when the key is shared, leaked or held by a less trusted service. Prefer a data-only format, and
sign that if integrity matters.

**Defences against prototype pollution, compared.**

| Defence | Stops | Cost |
|---|---|---|
| A schema (Zod, Pydantic) before any merge | every unknown key, including all three names | the settings must be listed |
| `Object.create(null)` targets, or `Map` | writes through `__proto__`; the cheat sheet recommends both | code that expects `toString`, `hasOwnProperty` on the object breaks |
| Rejecting `__proto__`, `constructor`, `prototype` | the known roads, if every merge and `set` helper does it | one missed helper reopens it |
| `Object.freeze(Object.prototype)` at startup | every write to the prototype: the polluting merge threw `Cannot add property isAdmin, object is not extensible` | `o.toString = …` on an ordinary object then threw `Cannot assign to read only property`; libraries that assign inherited names break |
| `node --disable-proto=delete` | the `__proto__` route: the naive merge above left the prototype clean | none for most code; `constructor.prototype` still works |

**Recommendation.** Accept only data-only formats from outside: JSON, or YAML through a
strings-only or safe loader. Parse into a schema before any merge, so the merge only sees keys you
named. Use `Map` or null-prototype objects for dictionaries keyed by user input. Freezing
`Object.prototype` is a strong last layer if the test suite passes with it.

## Failure modes & operational cost

- **"Internal" bytes that are not.** A pickled session in a cookie, a queue whose producers include
  a less trusted service, a cache shared with another application. Each is a deserialization of
  someone else's bytes.
- **The wrong PyYAML loader.** `yaml.Loader` and `UnsafeLoader` execute; `FullLoader` still
  resolves `!!python/name`. Grep for `yaml.load(` and `pickle.load` in review.
- **YAML 1.1 typing surprises** with `safe_load`: `yes`, `on` and `010` become `True`, `True`
  and `8`; a date becomes a `datetime.date`. These are bugs, not vulnerabilities, until a check
  relies on the type.
- **Query parsers that build objects.** With Express 5.3.0's `"extended"` parser (qs 6.17.2),
  `?a[__proto__][x]=1` was dropped, but `?a[constructor][prototype][x]=1` became a nested plain
  object, which a merge like the Find the bug's then walks. Express 5's default `"simple"` parser kept
  it as one flat key; Express 4.22.3 defaults to `"extended"` (qs 6.16.3), and the same query arrived
  nested there with no setting changed.
- **Deep-merge and deep-`set` helpers in dependencies**, which carry the same flaw outside your code.
- **Cost:** a schema per input that is merged, and a review rule for the code-running loaders.

## Open questions / to verify

Checked in this session (Python 3.14.8, mypy 2.5.0 `--strict`; Node 24.24.0, TypeScript 7.1.2
`--strict`): PyYAML 6.0.5, Pydantic 2.14.4; js-yaml 5.6.1, Zod 4.6.7, Express 5.3.0, qs 6.17.2.

- Both import functions and both patch functions with the same inputs; every row of the loader
  table; the pickle, signed-pickle and replay runs; the naive merge, the null-prototype and `Map`
  variants; freezing and its cost; `--disable-proto`; both query parsers; Express 4.22.3's default.
- The Find the bug, its fix and the variants listed, against a local Express server.
- Read 2026-12-19: OWASP Deserialization Cheat Sheet (pickle, PyYAML, signing, quoted); OWASP
  Prototype Pollution Prevention Cheat Sheet; CWE-1321 title.

Not checked:

- js-yaml 3.x's `load`, which by default included JavaScript types such as functions (from memory);
  js-yaml 4 moved them to a separate package. Only 5.6.1 was run.
- Python "class pollution" through recursive `setattr` merges into objects was not tested.
- Billion-laughs alias expansion: js-yaml 5.6.1 documents `maxAliases` (default unlimited); neither
  library's behaviour under it was measured.
- CWE-502's entry was not re-read.
- Which Express 4 releases default to `"extended"`: only 4.22.3 was run, and Express's 4-to-5
  migration guide was not re-read.

## Sources

- [OWASP — Deserialization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Deserialization_Cheat_Sheet.html)
- [OWASP — Prototype Pollution Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Prototype_Pollution_Prevention_Cheat_Sheet.html)
- [CWE-502 — Deserialization of Untrusted Data](https://cwe.mitre.org/data/definitions/502.html)
- [CWE-1321 — Improperly Controlled Modification of Object Prototype Attributes](https://cwe.mitre.org/data/definitions/1321.html)
- [Python — `pickle` (security warning)](https://docs.python.org/3.14/library/pickle.html)
- [PyYAML — `yaml.load` deprecation and loaders](https://github.com/yaml/pyyaml/wiki/PyYAML-yaml.load(input)-Deprecation)
- [js-yaml — README and safety notes](https://github.com/nodeca/js-yaml)
- [Node.js — `--disable-proto`](https://nodejs.org/api/cli.html#--disable-protomode)
- [MDN — `Object.prototype.__proto__`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/proto)
