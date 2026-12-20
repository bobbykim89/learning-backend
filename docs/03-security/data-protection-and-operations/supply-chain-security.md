---
title: "Supply chain: lockfiles, integrity hashes, SBOM, `npm audit`/`pip-audit`, Dependabot, typosquatting"
phase: 03-security
section: data-protection-and-operations
status: learning
updated: 2026-12-20
---

## What it is

Every dependency is code from people the team did not hire, run with the installing user's rights on
laptops and CI runners and with the service's rights in production. Supply-chain security asks:

1. **Are these the bytes we chose?** Lockfiles and integrity hashes.
2. **Is this the package we meant?** Typosquatting (a look-alike name) and dependency confusion (an
   internal name resolved from a public registry).
3. **Do the bytes we chose have known holes?** Advisory scanners matched against an inventory: the
   lockfile, or an SBOM.
4. **Were they built from the source they claim?** Provenance and signatures.

None of the four says the code is benign: a maintainer who turns hostile, or whose account is taken,
passes every check. What that code can reach once it runs is
[Container hardening](container-hardening.md)'s; whether to adopt a dependency at all is
[Phase 11 — Buy vs build](../../11-advanced/buy-vs-build.md); how fast to act on a finding is
[Responsible disclosure, CVE monitoring, patch cadence](disclosure-and-patch-cadence.md).

Each control against an attack run in the scratchpad, on npm 11.21.3 (Node 24.24.0) and pip 26.2.1
(Python 3.14.8). Two local Verdaccio 6.11.5 registries and two local PEP 503 indexes played the public
registry and the internal one:

| Attack | Without the control | Control | With it |
|---|---|---|---|
| A registry serves other bytes for a locked version, with its metadata changed to match | a fresh `npm install` with no lockfile took them | lockfile `integrity` | `npm ci` and `npm install` both stopped: `EINTEGRITY` |
| The same against pip | installed | `--hash` in requirements | `THESE PACKAGES DO NOT MATCH THE HASHES`, before any build code ran |
| Public `content-auth` 1.99.0 against internal 1.2.0, pip with a second index | 1.99.0 installed, its `setup.py` ran | one index, or a hash | 1.2.0 |
| The same name, an internal npm registry that proxies the public one | 1.99.0 installed | a scope routed only to the internal registry | `@content/auth` stayed 1.2.0 |
| A dependency's `postinstall` script | ran, and saw `CI_NPM_TOKEN` in its environment | `allowScripts` with `strict-allow-scripts` | install refused until the script was approved or denied |

## Why it exists (what came before)

Libraries used to be vendored: copied into the repository, read when copied, updated rarely.
Registries made a dependency one command away, trees grew deep, and ranges such as `^1.2.0` let two
installs of one manifest differ. Lockfiles came for reproducibility, with integrity hashes. Attacks
moved to the trust nobody checks: maintainer accounts, install scripts, internal names nobody had
registered publicly. Scanners and SBOMs answer the other half: which services run a flagged version.

## Smallest example

### Lockfiles and integrity hashes

The entry `npm install content-thumbs@1.0.0 --save-exact` wrote (lockfile version 3). npm's
`package-lock.json` docs define `integrity` as "A `sha512` or `sha1` Standard Subresource Integrity
string for the artifact that was unpacked in this location":

```json
"node_modules/content-thumbs": {
  "version": "1.0.0",
  "resolved": "http://127.0.0.1:47101/content-thumbs/-/content-thumbs-1.0.0.tgz",
  "integrity": "sha512-4EaZwOOggk5pSDsUzQMpODVDhFeo/ll7pOwCCK0KXFbujZdKDgPNw7u55OIcCj7vmTulv8DKQCvOWUqmHJ6T5A=="
}
```

With a fresh cache each time:

- **Tarball replaced, registry metadata untouched:** even an install with no lockfile failed with
  `EINTEGRITY` (after two "seems to be corrupted. Trying again." retries): the metadata holds the hash.
- **Tarball and metadata both replaced**, as a compromised registry or mirror would do: the install
  with no lockfile took the new bytes; `npm ci` and `npm install` with the lockfile failed with
  `wanted sha512-4EaZ… but got sha512-Q1iI…`. A lockfile is trust on first use.
- **`npm ci` against `npm install`:** both checked integrity. When `package.json` gained a dependency
  the lockfile lacked, `npm ci` stopped with `EUSAGE` ("can only install packages when your
  package.json and package-lock.json … are in sync") and left the lockfile alone; `npm install`
  rewrote it. Builds use `npm ci`.

pip's equivalent is hash-checking mode; its docs say it protects "against remote tampering", is "an
all-or-nothing proposition", and needs every requirement pinned and hashed:

```text
content-auth==1.2.0 --hash=sha256:a734e09502d74f43af5b8a3be12fb87c28cf488b6e625a2a0f32b785d920b8bd
content-thumbs==1.0.0 --hash=sha256:8b0de6db61a4c6b2d49951870b6933e991f3b24f2be64e54e53639c87aa23c5a
```

One hash turned the mode on for the whole file: without the second hash, pip refused ("Hashes are
required in --require-hashes mode, but they are missing from some requirements").

### Code that runs at install

The stand-in for a compromised dependency, on the local "public" registry. Its `marker.js` appends
the **names** of environment variables matching `TOKEN|SECRET|PASSWORD|KEY` to a project file:

```json
{ "name": "@vendor/pretty-bytes", "version": "1.0.0", "scripts": { "postinstall": "node marker.js" } }
```

With a made-up `CI_NPM_TOKEN` set, `npm install` wrote
`{"pkg":"@vendor/pretty-bytes","version":"1.0.0","envNames":["CI_NPM_TOKEN"]}`. Install-time code
runs where installs run: a laptop with registry logins, a CI runner with deploy credentials
([Phase 8 — Secrets in CI](../../08-infrastructure-and-delivery/ci-secrets-and-oidc.md)), long before
any container restriction applies.

npm 11.21.3 records approvals in `package.json`; `npm install-scripts approve <pkg>` writes them,
pinned to the installed version by default:

```json
"allowScripts": { "sqlite3@6.0.1": true, "@vendor/pretty-bytes": false }
```

With `sqlite3` 6.0.1 (its `install` script fetches or builds a native binding) and the stand-in:

- **No entries, default settings:** both scripts ran, then `npm warn install-scripts 2 packages have
  install scripts not yet covered by allowScripts`.
- **`strict-allow-scripts=true` in the project's `.npmrc`:** `ESTRICTALLOWSCRIPTS`, nothing installed.
- **Strict, with the entries above:** installed, `sqlite3` worked, no marker. With `sqlite3` changed
  to 5.1.7 it refused again: the approval names 6.0.1.
- **`npm ci --ignore-scripts`:** no marker, but `require("sqlite3")` failed with `Could not locate
  the bindings file`. A package whose install script does real work must be built some other way.

In Python a source distribution runs its build backend at install; a wheel runs nothing until
imported. The attacker's sdist below ran its `setup.py` three times in one `pip install` and saw
`CI_PYPI_TOKEN`. `--only-binary :all:` refuses source distributions.

### Typosquatting and dependency confusion

**Typosquatting** registers a name one keystroke from a popular one; slopsquatting registers names AI
assistants invent (OWASP NPM Security Cheat Sheet §10, read 2026-12-20). Nothing at install catches a
wrong name the team asked for; review new names in lockfile diffs.

**Dependency confusion** needs only an internal name nobody registered publicly. The internal index
served `content-auth` 1.2.0, the "public" one an sdist 1.99.0. The common pip setup keeps the public
index as default and adds the internal one:

```bash
pip install --index-url http://127.0.0.1:47112/simple \
  --extra-index-url http://127.0.0.1:47111/simple content-auth
```

pip installed 1.99.0: it gathers candidates from every index and takes the highest version. With the
attacker also publishing 1.2.0, pip 26.2.1 took the copy from the index listed later, in three runs of
each order; `==1.2.0` is no defence, a hash is. uv 0.12.1 with the same flags installed 1.2.0: its
default `first-index` strategy stops at the first index that has the name, and it ranks
`--extra-index-url` above `--index-url`. With the two URLs swapped it installed 1.99.0.

npm has one registry per scope. An internal Verdaccio proxying the public registry for unscoped names
(`proxy:` under `'**'`) merged both version lists (`latest` 1.99.0); `content-auth@^1.2.0` installed
1.99.0, with a lockfile `resolved` URL on the internal registry. `@content/auth`, its scope configured
without a proxy, stayed at 1.2.0:

```ini
@content:registry=https://npm.internal.example/
```

The lockfile held only until an update: with 1.2.0 locked, `npm ci` and `npm install` kept it and
`npm update` moved to 1.99.0. An update bot proposes exactly that change.

### SBOMs

A software bill of materials lists a build's components with versions, package URLs and hashes.
`npm sbom --sbom-format cyclonedx` emitted CycloneDX 1.5 (`spdx`: SPDX 2.3); `cyclonedx-py`
(cyclonedx-bom 9.0.2) emitted CycloneDX 1.6. One component:

```json
{ "type": "library", "name": "semver", "version": "7.5.1", "purl": "pkg:npm/semver@7.5.1",
  "hashes": [{ "alg": "SHA-512", "content": "…" }] }
```

It answers the question an advisory raises: which builds contain `semver` below 7.5.2?
[Patch cadence](disclosure-and-patch-cadence.md) matches advisories against it. It lists only what its
generator saw: `cyclonedx-py requirements` on a two-line `requirements.txt` listed 2 components,
`cyclonedx-py environment` on the venv built from it listed 8. OS packages in the base image need an
image SBOM ([Phase 8 — Image hygiene](../../08-infrastructure-and-delivery/image-hygiene.md)).

### Known vulnerabilities: `npm audit` and `pip-audit`

Both send the dependency list to an advisory service. On a scratch project pinning `lodash` 4.17.20
and `semver` 7.5.1, `npm audit` exited 1 with "2 high severity vulnerabilities": two packages, six
advisories. Its fix, `npm audit fix --force`, "Will install lodash@4.18.1, which is outside the stated
dependency range"; `--omit=dev --audit-level=critical` exited 0 over the same two highs. `pip-audit`
2.10.1 on `requests` 2.31.0 and `jinja2` 3.1.2: "Found 16 known vulnerabilities in 2 packages", which
was eight advisories, each listed twice, with both its PyPI and OSV services.

A match is not reachability. Of jinja2's five advisories, three need an attacker who controls a
template's source (two of them are sandbox escapes), and two the `xmlattr` filter with user-chosen
keys; a service that renders only its own templates reaches none, which no scanner can tell.
lodash's command injection needs `_.template` called with attacker-controlled options.

### Automated updates and provenance

Dependabot and Renovate open pull requests for new versions. A minimal `dependabot.yml` (the service
is docs-only; the file was parsed, not run):

```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule: { interval: "weekly" }
    cooldown: { default-days: 7 }
    groups:
      npm-patches: { applies-to: version-updates, update-types: ["patch"] }
  - package-ecosystem: "pip"
    directory: "/"
    schedule: { interval: "weekly" }
    cooldown: { default-days: 7 }
```

`cooldown` holds a version update back so a compromised release has days to be noticed; GitHub's
reference: "The `cooldown` option is only available for *version* updates, not *security* updates".
What may merge without review is [Patch cadence](disclosure-and-patch-cadence.md)'s decision.

`npm audit signatures` on the scratch project: "4 packages have verified registry signatures", "1
package has a verified attestation". That was `semver` 7.5.1, with SLSA provenance v0.2 naming
`github.com/npm/node-semver` and `.github/workflows/release.yml`; it is also a version `npm audit`
flagged. Provenance says where bytes were built, not that they are safe. SLSA v1.2's Build track: L1
"Provenance showing how the package was built"; L2 "Signed provenance, generated by a hosted build
platform" ("Tampering after the build"); L3 "Hardened build platform" ("Tampering during the build").

### Find the bug

The CI job installs with `--ignore-scripts`, as above; the project has no `allowScripts` entries yet.
The thumbnailer needs `sqlite3`'s native binding, so a teammate adds a build step:

```yaml
      - run: npm ci --ignore-scripts
      - run: npm rebuild
      - run: npm test
```

<details><summary>Answer</summary>

`npm rebuild` with no package names rebuilds every installed package and runs every install script
the first step skipped. On npm 11.21.3 with no `allowScripts` entries, unreviewed scripts ran with a
warning, the stand-in's `postinstall` among them.

`ATTACK`, with `@vendor/pretty-bytes` and `sqlite3` 6.0.1 installed and a made-up `CI_NPM_TOKEN` set:
after the two steps the marker held `{"pkg":"@vendor/pretty-bytes",…,"envNames":["CI_NPM_TOKEN"]}`.
The only sign in `npm rebuild`'s output was `npm warn rebuild 2 packages have install scripts not yet
covered by allowScripts`, which the fixed step printed too. With the fix, `sqlite3` loaded and no
marker was written.

Fix: name the packages to build.

```yaml
      - run: npm ci --ignore-scripts
      - run: npm rebuild sqlite3
      - run: npm test
```

The sturdier fix is the policy in strict mode: `strict-allow-scripts=true` and `"sqlite3@6.0.1":
true`, nothing else. Then a plain `npm rebuild` stopped with `ESTRICTALLOWSCRIPTS`, naming the
stand-in and running no script, and so did `npm ci`; without the stand-in, `npm ci` built `sqlite3`.
A `false` entry would stop only a package someone has already identified.

</details>

## Tradeoffs & when it's wrong

**For blocking install scripts** (strict approvals, or `--ignore-scripts` with named rebuilds): they
are the widest path from a published package to a build machine's credentials, and the policy closed
it. **Against:** native packages break until approved, each approval is a review, and the same code
still runs at import, in tests and in production. Blocking moves the moment it runs to a place with
fewer credentials; it does not stop it.

**For hash pinning in Python:** it stops tampering and same-version confusion, which `==` does not.
**Against:** all-or-nothing, a hash per platform wheel for every transitive dependency, and every
update must regenerate the file with a tool (pip-tools, `uv pip compile`), or people delete the hashes.

**For failing builds on audit findings:** each finding gets an owner the day it appears. **Against:**
noise (sixteen rows for eight advisories), unreachable matches, fixes outside the declared range, and
red builds on unchanged code after an overnight advisory. Teams learn to bypass a gate that fires on
things they cannot act on.

Recommendation, given those cases: lockfiles with `npm ci`, hashed requirements; one index or registry
for internal names, and npm scopes for internal packages; strict install-script approval, pinned to
versions; an SBOM per build, kept with the artifact; scanners on every lockfile change and nightly,
failing on high and critical findings in production dependencies, with suppressions that name an owner
and expire.

### What would change the answer

- **Do installs run where credentials live** (CI with publish or deploy tokens, laptops with registry
  logins)? If yes, require approval for install scripts and prefer wheels. If installs run only in a
  sandbox with no secrets or network, default script behaviour with reviewed warnings is tolerable.
- **Does the team publish packages under names that exist only internally?** If yes, move them under
  a scope, or a single internal index that never asks the public registry for them. If no, the public
  registry with a lockfile is enough.
- **Can someone act on a high finding within days?** If yes, fail CI on it. If no, report without
  failing until an owner exists: a red build nobody fixes trains people to skip it.
- **Must the team answer "do we run version X anywhere?" across many services, or for customers?**
  If yes, store an SBOM with every build. With one service and one repository, its lockfile answers.
- **Do the important dependencies publish provenance?** If yes, check it with `npm audit signatures`
  in CI and treat a version that loses it as suspect. If no, registry signatures and hashes remain.

## Failure modes & operational cost

- **The lockfile bypassed.** `npm install` in CI rewrites it; `npm update` or a bot's pull request
  brings the attacker's version in, with a `resolved` URL on the internal registry.
- **A proxying registry.** Verdaccio's `proxy:` merged public versions into an internal package;
  Artifactory and Nexus "virtual" repositories have the same shape (docs-only).
- **Approvals by name.** A `false` entry did not match a dependency installed from a `file:` tarball
  (still "not covered"); a name-only `true` entry approves every future version.
- **Scanner fatigue.** Duplicate rows, findings with no fix and moderate advisories on dev tools bury
  the one that matters; triage is [Patch cadence](disclosure-and-patch-cadence.md)'s.
- **An SBOM from the wrong input**, such as `requirements.txt` instead of the environment: six of
  eight components missing.
- **Cost:** an internal registry or proxy to run, approvals and suppressions to review, weekly update
  pull requests, SBOM storage, CI time for scanners.

## Open questions / to verify

Checked in this session, on the versions named (also Verdaccio 6.11.5, uv 0.12.1, pip-audit 2.10.1,
cyclonedx-bom 9.0.2): the table and every observation above; the Find the bug and its fix (`ATTACK`);
`npm audit`, `npm audit signatures` and `pip-audit` on scratch projects. Read 2026-12-20: npm's
`package-lock.json`, `npm ci` and `npm install-scripts` docs (bundled with 11.21.3); pip's Secure
installs page (v26.3.1); the three OWASP cheat sheets below; SLSA v1.2 Build track; GitHub's
Dependabot options reference. Not checked:

- npm's docs disagree: `npm install-scripts` says dependency scripts "are blocked by default",
  `strict-allow-scripts` says they run "with a notice". 11.21.3 ran them. Recheck on every upgrade.
- Why pip-audit listed every advisory twice; whether pip's same-version tie-break is documented.
- Dependabot and Renovate behaviour (`cooldown`, `minimumReleaseAge`), npm scope registration,
  `npm publish --provenance`, PyPI attestations, and Artifactory or Nexus merging are docs-only.

## Sources

- [npm — package-lock.json](https://docs.npmjs.com/cli/v11/configuring-npm/package-lock-json)
- [npm — npm ci](https://docs.npmjs.com/cli/v11/commands/npm-ci)
- [npm — npm install-scripts](https://docs.npmjs.com/cli/v11/commands/npm-install-scripts)
- [pip — Secure installs](https://pip.pypa.io/en/stable/topics/secure-installs/)
- [uv — Package indexes](https://docs.astral.sh/uv/concepts/indexes/)
- [OWASP — NPM Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/NPM_Security_Cheat_Sheet.html)
- [OWASP — Software Supply Chain Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html)
- [OWASP — Vulnerable Dependency Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerable_Dependency_Management_Cheat_Sheet.html)
- [CycloneDX specification](https://cyclonedx.org/specification/overview/) and [SPDX 2.3](https://spdx.github.io/spdx-spec/v2.3/)
- [SLSA v1.2 — Build track basics](https://slsa.dev/spec/v1.2/build-track-basics)
- [GitHub — Dependabot options reference](https://docs.github.com/en/code-security/reference/supply-chain-security/dependabot-options-reference)
- [CWE-494 — Download of Code Without Integrity Check](https://cwe.mitre.org/data/definitions/494.html)
- [CWE-1395 — Dependency on Vulnerable Third-Party Component](https://cwe.mitre.org/data/definitions/1395.html)
