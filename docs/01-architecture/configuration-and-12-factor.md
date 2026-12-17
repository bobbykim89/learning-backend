---
title: Configuration and the 12-factor app
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

The Twelve-Factor App defines configuration narrowly: "An app's config is
everything that is likely to vary between deploys (staging, production, developer
environments, etc)." That means resource handles (the database URL, the broker),
credentials for external services, and per-deploy values such as the canonical
hostname. It explicitly excludes "internal application config", such as routes
and the wiring of modules, which "does not vary between deploys, and so is best
done in the code."

The factor's rule is to store config in environment variables, which are "easy
to change between deploys without changing any code". They are also "granular
controls, each fully orthogonal to other env vars", and "never grouped together
as 'environments'". Its litmus test for whether config has been separated from
code: "whether the codebase could be made open source at any moment, without
compromising any credentials."

*Typed config, failing fast* adds three rules on top:

1. **Parse once, into one typed, immutable object.** The environment is untrusted
   input like any other: every value is a string, possibly missing, possibly
   misspelled. It is parsed at startup into a `Config` with real types, by the
   same parse-don't-validate idea as [Validation at the boundary](boundary-validation.md).
2. **Fail fast, and report everything.** Any missing or malformed value stops the
   process before it accepts work, with a message that lists every problem, not
   only the first.
3. **Only the composition root reads it.** Components receive values (a pool
   size, a URL), never the `Config` object or the environment; that rule is
   [Manual/constructor DI](manual-di.md)'s.

Where secrets are stored and how they reach the process is
[Phase 3 — Secrets management](../03-security/data-protection-and-operations/secrets-management.md);
the loader here only parses whatever arrives. Decisions that must change while
the process runs are not config in this sense; see
[Feature flags as an architectural tool](feature-flags.md).

## Why it exists (what came before)

The older pattern is config files in the repository, one section per named
environment: Rails' `config/database.yml` with `development`, `test` and
`production` blocks. Credentials sat in those files, so read access to the code
meant production access, and every new deploy (a second region, each developer's
machine) needed a new named environment: "a combinatorial explosion of config
which makes managing deploys of the app very brittle." Adam Wiggins wrote the
twelve factors from work on the Heroku platform; containers and orchestrators
later made environment variables the default interface to a process.

Fail-fast answers the other common failure, config read lazily where it is used:
`os.environ["SMTP_HOST"]` in the mail code raises when the first email is sent,
long after the deploy looked healthy (worked through in
[Inversion of Control and DI](inversion-of-control-and-di.md)). Reading
everything at startup moves the failure to the deploy, when someone is watching.

## Smallest example

A loader with no library, in Python. `EnvReader` collects every problem rather
than stopping at the first, and treats an empty string as unset:

```python
import os
import re
import sys
from collections.abc import Mapping
from dataclasses import dataclass, field


class ConfigError(Exception): ...


class EnvReader:
    """Reads typed values from an environment and collects every problem."""

    def __init__(self, env: Mapping[str, str]) -> None:
        self._env = env
        self.errors: list[str] = []

    def required(self, name: str) -> str:
        value = self._env.get(name, "")
        if not value:
            self.errors.append(f"{name} is required")
        return value

    def integer(self, name: str, default: int, low: int, high: int) -> int:
        raw = self._env.get(name, "")
        if not raw:
            return default
        if not re.fullmatch(r"[0-9]+", raw) or not low <= int(raw) <= high:
            self.errors.append(f"{name} must be an integer from {low} to {high}, got {raw!r}")
            return default
        return int(raw)

    def choice(self, name: str, options: tuple[str, ...], default: str | None = None) -> str:
        raw = self._env.get(name, "") or default
        if raw is None:
            self.errors.append(f"{name} is required, one of {', '.join(options)}")
            return options[0]
        if raw not in options:
            self.errors.append(f"{name} must be one of {', '.join(options)}, got {raw!r}")
            return options[0]
        return raw


@dataclass(frozen=True)
class Config:
    database_url: str = field(repr=False)
    port: int
    db_pool_size: int
    log_level: str


def load_config(env: Mapping[str, str]) -> Config:
    read = EnvReader(env)
    config = Config(
        database_url=read.required("DATABASE_URL"),
        port=read.integer("PORT", 8080, 1, 65535),
        db_pool_size=read.integer("DB_POOL_SIZE", 10, 1, 100),
        log_level=read.choice("LOG_LEVEL", ("debug", "info", "warning", "error"), default="info"),
    )
    if read.errors:
        raise ConfigError("; ".join(read.errors))
    return config


def main() -> None:
    try:
        config = load_config(os.environ)
    except ConfigError as e:
        sys.exit(f"refusing to start: {e}")
    # Only now build the composition root from config and start serving.
```

`sys.exit` with a string prints it to stderr and exits with status 1; three bad
values produce one message naming all three. `load_config` takes the mapping as a
parameter, so tests pass a dict and never touch the real environment.

The same loader in TypeScript, behaving the same way (an empty string is unset,
integers are digits only, so `"0x10"` and `" 12"` are rejected in both):

```typescript
export class ConfigError extends Error {}

type Env = Record<string, string | undefined>;

class EnvReader {
  readonly errors: string[] = [];
  constructor(private readonly env: Env) {}

  required(name: string): string {
    const value = this.env[name] ?? "";
    if (!value) this.errors.push(`${name} is required`);
    return value;
  }

  integer(name: string, fallback: number, low: number, high: number): number {
    const raw = this.env[name] ?? "";
    if (!raw) return fallback;
    const value = Number(raw);
    if (!/^[0-9]+$/.test(raw) || value < low || value > high) {
      this.errors.push(`${name} must be an integer from ${low} to ${high}, got ${JSON.stringify(raw)}`);
      return fallback;
    }
    return value;
  }

  choice<T extends string>(name: string, options: readonly T[], fallback?: T): T {
    const raw = this.env[name] || fallback;
    if (raw === undefined) {
      this.errors.push(`${name} is required, one of ${options.join(", ")}`);
      return options[0];
    }
    const match = options.find((option) => option === raw);
    if (match === undefined) {
      this.errors.push(`${name} must be one of ${options.join(", ")}, got ${JSON.stringify(raw)}`);
      return options[0];
    }
    return match;
  }
}

const LOG_LEVELS = ["debug", "info", "warning", "error"] as const;

export type Config = Readonly<{
  databaseUrl: string; port: number; dbPoolSize: number; logLevel: (typeof LOG_LEVELS)[number];
}>;

export function loadConfig(env: Env): Config {
  const read = new EnvReader(env);
  const config: Config = {
    databaseUrl: read.required("DATABASE_URL"),
    port: read.integer("PORT", 8080, 1, 65535),
    dbPoolSize: read.integer("DB_POOL_SIZE", 10, 1, 100),
    logLevel: read.choice("LOG_LEVEL", LOG_LEVELS, "info"),
  };
  if (read.errors.length > 0) throw new ConfigError(read.errors.join("; "));
  return config;
}

// main.ts: loadConfig(process.env) in a try; on ConfigError print
// `refusing to start: ...` to stderr and process.exit(1), before building anything.
```

### Find the bug

The accounts service's config a few months later, using the same `EnvReader`. It
now sends password-reset emails. `ConsoleMailer` writes each message, body
included, to the log instead of sending it.

```python
@dataclass(frozen=True)
class Config:
    database_url: str = field(repr=False)
    port: int
    db_pool_size: int
    log_level: str
    public_base_url: str
    email_backend: str
    smtp_url: str = field(repr=False)
    reset_token_ttl_minutes: int


def load_config(env: Mapping[str, str]) -> Config:
    read = EnvReader(env)
    email_backend = read.choice("EMAIL_BACKEND", ("smtp", "console"), default="console")
    config = Config(
        database_url=read.required("DATABASE_URL"),
        port=read.integer("PORT", 8080, 1, 65535),
        db_pool_size=read.integer("DB_POOL_SIZE", 10, 1, 100),
        log_level=read.choice("LOG_LEVEL", ("debug", "info", "warning", "error"), default="info"),
        public_base_url=read.required("PUBLIC_BASE_URL"),
        email_backend=email_backend,
        smtp_url=read.required("SMTP_URL") if email_backend == "smtp" else "",
        reset_token_ttl_minutes=read.integer("RESET_TOKEN_TTL_MINUTES", 30, 5, 1440),
    )
    if read.errors:
        raise ConfigError("; ".join(read.errors))
    return config


def build_mailer(config: Config) -> Mailer:
    if config.email_backend == "smtp":
        return SmtpMailer(config.smtp_url)
    return ConsoleMailer()
```

<details><summary>Answer</summary>

`EMAIL_BACKEND` defaults to `console`. Which mail backend to use is a value that
differs between deploys, exactly the twelve-factor definition of config, and the
default is the right value for only one of them: a developer's laptop.

Picture a new region's manifest, copied from an old one, with `SMTP_URL` but no
`EMAIL_BACKEND`. The service starts cleanly and passes its health checks. Every
password-reset email is written to the log instead of sent, so users never get
their links, and the links, each a working credential until it expires, sit in
the log pipeline for anyone with log access. The strict loader was built to stop
exactly this deploy; the default switched it off for the one setting where a
wrong value is silent.

The other defaults are different in kind. A pool size of 10, a log level of
`info` and a 30-minute token lifetime are reasonable in every deploy, and `PORT`
is fixed by the container image. A default is safe when it is right everywhere.
Development convenience belongs in a development file, not in the code.

Fix: make the setting required, and give developers the value where they already
get the others.

```python
    email_backend = read.choice("EMAIL_BACKEND", ("smtp", "console"))
```

The same deploy now refuses to start with `EMAIL_BACKEND is required, one of
smtp, console`. Developers set `EMAIL_BACKEND=console` in the `.env` or Compose
file their tooling already loads.

</details>

## Tradeoffs & when it's wrong

**Environment variables versus files.** The case for environment variables: every
language, platform and orchestrator supports them, each value is set per deploy
without shipping a file, and nothing deploy-specific lives in the repository. The
case against: they are flat strings, so lists and nesting need ad hoc encodings;
child processes inherit them; they turn up in crash reports, debug pages and `env`
dumps; and on Linux a process's environment is readable through `/proc`. Hence
secrets are often delivered as mounted files or from a secrets manager instead.
The case for a config file (TOML, YAML): structure, comments, reviewable diffs,
with the risk of drifting back into one file per named environment.

**A library or forty lines.** pydantic-settings, or a Zod schema over
`process.env`, give types, nesting and `.env` support for little code, plus a
dependency that drifts between versions and coercion rules that surprise people
(see the failure modes of [Validation at the boundary](boundary-validation.md)).
A hand-written loader is explicit and stable, and each new type of value costs a
few lines.

**Restart versus reload.** The case for loading once and restarting to change:
the config is immutable, every component sees the same values, and a bad value
fails at startup rather than mid-flight. The case for reloading in place: no
restart, so long-lived connections and caches survive. Reload makes every
component handle a value changing underneath it, and a reload that fails halfway
leaves a mix. Settings that must change at runtime belong in a flag system.

Recommendation, given those cases: environment variables for per-deploy scalars,
a file for structure, one typed loader for both, read once at startup. No default
for anything that varies between deploys.

### What would change the answer

- **Does the value differ between deploys?** Then it is config: read it from the
  environment and give it no default. If it is the same everywhere, it is a
  constant in code, and making it configurable adds a way to break production.
- **Must it change without a restart** (a kill switch, a rate limit tuned during
  an incident)? Then it is not startup config. It belongs in a flag or runtime
  settings store, with its own audit and lifecycle.
- **Is it a secret?** Then parse it with the same loader, but deliver it from a
  secrets manager or a mounted file rather than a plain environment variable, and
  keep it out of `repr`, logs and error messages.
- **Is the setting structured** (a list of allowed origins, per-tenant limits)?
  Then a file parsed by a schema beats JSON packed into an environment variable,
  which no one can review or diff.

## Failure modes & operational cost

- **Development defaults reaching production.** The Find the bug. A per-deploy
  value with a default turns a startup failure into a silent wrong behaviour.
- **Lazy reads.** A value read at first use fails at first use, hours after a
  deploy that looked healthy, often in a code path no smoke test touches.
- **Secrets in output.** Printing the config at startup, or a dataclass `repr` in
  an error, writes `DATABASE_URL` and its password into the logs. Mark secret
  fields `field(repr=False)` in a dataclass, or wrap them in a type whose string
  form is redacted.
- **Environment-name branches.** `if ENV == "production"`, often added to "fix"
  a bad default, brings back named environments: staging then runs different
  code from the production it is meant to test.
- **Wrong but well-formed values.** Fail-fast catches missing and malformed
  values, not a valid URL that points at the wrong database. Logging the
  non-secret effective config at startup makes that visible.

Running cost: one loader module; each new setting is a field plus an entry in
every deploy's manifest; changing a value means a restart. In return a broken
config is found by the deploy: an orchestrator that waits for new instances to be
ready usually stalls the rollout with the old version still serving
([Phase 8 — Deployment strategies](../08-infrastructure-and-delivery/deployment-strategies.md)).

## Open questions / to verify

Checked in this session:

- The twelve-factor config and front pages: every quotation above, and
  "Written by Adam Wiggins".
- Both loaders and the Find the bug, run outside the repository: Python under
  `mypy --strict` (mypy 2.5.0, Python 3.13), TypeScript 5.9.3 `--strict` on Node
  24. Given the same environments they produce the same `Config` or the same
  errors, and both exit 1 on an empty environment. The buggy loader, given
  `DATABASE_URL`, `PUBLIC_BASE_URL` and `SMTP_URL` but no `EMAIL_BACKEND`,
  returned a `ConsoleMailer`; the fixed one raised `ConfigError`.

Not checked: pydantic-settings and Zod over `process.env`, named as options only;
whether a rolling update stalls when new instances exit at startup, which depends
on readiness probes and rollout settings; `/proc/<pid>/environ` permissions on a
given distribution and container runtime. `Mailer`, `SmtpMailer` and
`ConsoleMailer` are illustrative.

Candidate for `practiced`: deploy a service with one required variable removed,
then with one malformed, and record what the platform does with each: how long
until someone would notice, and whether old instances kept serving.

## Sources

- [The Twelve-Factor App — III. Config](https://12factor.net/config)
- [The Twelve-Factor App](https://12factor.net/)
- [Python — `dataclasses.field` (`repr`)](https://docs.python.org/3/library/dataclasses.html#dataclasses.field)
- [Python — `sys.exit`](https://docs.python.org/3/library/sys.html#sys.exit)
