---
title: Responsible disclosure, CVE monitoring, patch cadence
phase: 03-security
section: data-protection-and-operations
status: learning
updated: 2026-12-20
---

## What it is

The process around the tools, in three jobs joined by deadlines:

1. **Receiving reports.** An outsider who finds a flaw needs a contact, testing rules and a reply.
2. **Watching.** Advisories for the components the service runs arrive daily; someone matches them
   against the inventory and decides which matter.
3. **Deciding how fast.** Each finding gets a patch window, set more by exploitation and exposure than
   by severity; the worst get an emergency path.

When the flaw is the team's own, users have to be told (coordinated disclosure). The tools (lockfiles,
SBOMs, `npm audit`, `pip-audit`, update bots) are [Supply chain](supply-chain-security.md)'s.

The identifiers and scores the process runs on:

| Term | What it is | Published by |
|---|---|---|
| CVE ID | An identifier for a publicly known vulnerability, assigned by a CVE Numbering Authority (CNA): "an organization authorized to assign and populate CVE IDs to vulnerabilities affecting products within their distinct, agreed-upon scope" (CISA's KEV criteria page). "GitHub is a CVE Numbering Authority (CNA)" (GitHub docs) | the CVE Program and its CNAs |
| GHSA, PYSEC, OSV | Advisory IDs per database; one flaw often has several (`pip-audit` listed `PYSEC-2026-1873` with aliases `GHSA-9wx4-h78v-vm56` and `CVE-2024-35195`) | GitHub, PyPA, the OSV project |
| CVSS v4.0 | Severity from metrics: Base, Threat, Environmental. A score is labelled CVSS-B, CVSS-BT, CVSS-BE or CVSS-BTE by the groups used | FIRST |
| EPSS | "estimates the probability that a published CVE will be exploited in the wild in the next 30 days", published daily | FIRST |
| KEV | CISA's catalog of CVEs with "reliable evidence that the vulnerability has been actively exploited in the wild" and "a clear remediation action" | CISA |

CVSS's specification (v4.0, document version 1.2, section "Nomenclature", read 2026-12-20): "the
usefulness of a numerical CVSS score is directly proportional to the CVSS metrics leveraged to
generate that score". A base score is what most feeds carry, and its Threat metric defaults to the
worst case: Exploit Maturity "Not Defined (X)" "is equivalent to Attacked (A) for the purposes of the
calculation of the score".

## Why it exists (what came before)

The OWASP Vulnerability Disclosure Cheat Sheet (read 2026-12-20): private disclosure, ignored by
vendors, "has lead to researchers getting fed up" and turning to full disclosure; coordinated
disclosure publishes after a patch, often under a deadline (Project Zero's "90 days to make a patch
available"). Patching ordered by CVSS base score is giving way to exploitation data and decision
tables: BOD 26-04's, below, has no CVSS column.

## Smallest example

### Receiving reports: `security.txt`

RFC 9116 defines a file at `/.well-known/security.txt` that tells a researcher where to report. `Contact`
"MUST always be present" (§2.5.3); `Expires` "MUST always be present and MUST NOT appear more than
once", and it is "RECOMMENDED that the value of this field be less than a year into the future to
avoid staleness" (§2.5.5). The file is served over HTTPS as `text/plain` with `charset=utf-8` (§3).

```text
# Example file: example.com and the Expires date are placeholders.
Contact: mailto:security@example.com
Contact: https://example.com/security/report
Expires: 2027-06-30T00:00:00Z
Policy: https://example.com/security/disclosure-policy
Preferred-Languages: en
Canonical: https://example.com/.well-known/security.txt
```

**Why `Expires` matters.** Contacts rot: a mailbox is deleted, a team is renamed, a form moves. RFC
9116 §5.3: stale information "can result in security reports not being received by the organization or
sent to incorrect contacts, thus exposing possible security issues to third parties", and "Not having
a "security.txt" file may be preferable to having stale information in this file." `Expires` lets a
researcher see the file has lapsed, and gives the team a date to recheck the contacts. The tests below
fail 30 days before it, which is the reminder.

Python, FastAPI 0.168.3 (the file sits next to the module):

```python
import re
from datetime import UTC, datetime, timedelta
from pathlib import Path

from fastapi import FastAPI
from fastapi.responses import PlainTextResponse

SECURITY_TXT = Path(__file__).with_name("security.txt").read_text(encoding="utf-8")
app = FastAPI(redirect_slashes=False)

@app.api_route("/.well-known/security.txt", methods=["GET", "HEAD"])
def security_txt() -> PlainTextResponse:
    return PlainTextResponse(SECURITY_TXT, headers={"Cache-Control": "max-age=86400"})

FIELD = re.compile(r"expires:[ \t]*(.*?)[ \t]*\r?", re.IGNORECASE | re.ASCII)
STAMP = re.compile(r"(?!0000)[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z")
def expires(text: str) -> datetime:
    values = [m.group(1) for line in text.split("\n") if (m := FIELD.fullmatch(line))]
    if len(values) != 1 or not STAMP.fullmatch(values[0]):
        raise ValueError("security.txt needs exactly one Expires, as YYYY-MM-DDTHH:MM:SSZ")
    return datetime.strptime(values[0], "%Y-%m-%dT%H:%M:%SZ").replace(tzinfo=UTC)

def test_expires_is_30_to_365_days_away() -> None:
    left = expires(SECURITY_TXT) - datetime.now(UTC)
    assert timedelta(days=30) <= left < timedelta(days=365)
```

TypeScript, Express 5.3.0, with the test in `node:test`:

```typescript
import { readFileSync } from "node:fs";
import express from "express";

export const SECURITY_TXT = readFileSync(new URL("./security.txt", import.meta.url), "utf8");
export const app = express().set("case sensitive routing", true).set("strict routing", true);

app.get("/.well-known/security.txt", (_req, res) => {
  res.type("text/plain").set("Cache-Control", "max-age=86400").send(SECURITY_TXT);
});

const FIELD = /^expires:[ \t]*([\s\S]*?)[ \t]*\r?$/i;
const STAMP = /^(?!0000)[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$/;
export function expires(text: string): Date {
  const values = text.split("\n").flatMap((line) => FIELD.exec(line)?.[1] ?? []);
  const value = values.length === 1 ? values[0]! : "";
  const date = new Date(value);
  // Date accepts 2027-02-30 and 24:00; reject anything that does not round-trip
  if (!STAMP.test(value) || Number.isNaN(date.getTime()) || date.toISOString() !== value.replace("Z", ".000Z")) {
    throw new Error("security.txt needs exactly one Expires, as YYYY-MM-DDTHH:MM:SSZ");
  }
  return date;
}
```

```typescript
import assert from "node:assert/strict";
import { test } from "node:test";
import { SECURITY_TXT, expires } from "./securityTxt.js";

test("Expires is 30 to 365 days away", () => {
  const days = (expires(SECURITY_TXT).getTime() - Date.now()) / 86_400_000;
  assert.ok(days >= 30 && days < 365);
});
```

Checked (uvicorn 0.58.0, Node 24.24.0): both served the file byte for byte, `GET` and `HEAD` 200,
`text/plain; charset=utf-8`; a trailing slash and `Security.txt` 404 in both (an encoded
`security%2Etxt`: 200 in Starlette, 404 in Express). `expires` agreed on 36 inputs: CRLF, a tab and any
case of the field name accepted; two `Expires` lines (also when the second holds CR, U+2028 or U+2029,
which JavaScript's `.` does not match, hence `[\s\S]`), none, a bare date, `+00:00`, fractions,
lower-case `t`/`z` (which RFC 3339 allows), 2027-02-30, `24:00`, `23:59:60`, year 0000 (Python has no
year 0, hence `(?!0000)`), non-ASCII digits and `Expireſ` rejected (Python needed `re.ASCII` for that).

**The policy behind `Policy:`** states scope, what testing is allowed, a safe-harbour promise not to
pursue good-faith research inside that scope, expected response times, and whether there is a reward.
`security.txt` itself grants nothing: researchers "shouldn't assume that the presence or absence of a
"security.txt" file grants or denies permission for security testing" (RFC 9116 §5.5).

### Watching: advisories against the inventory

The feeds: GitHub's advisory database and OSV for packages, distribution trackers for the base image,
vendor bulletins for managed services, the KEV catalog. An OSV record lists affected packages with
version ranges as `introduced` and `fixed` events. Dependabot alerts, `npm audit` and `pip-audit`
match records against a lockfile; a team with several ecosystems may match its stored SBOMs itself.
Alert fatigue is the cost: duplicate rows ([Supply chain](supply-chain-security.md)'s `pip-audit` run),
and one flaw under three IDs.
Deduplicate on aliases, route each finding to the service's owner, and close unreachable ones with a
note.

### Scores: base against environmental

Computed with the Python `cvss` 3.6 library for a network-reachable flaw that gives total control
(`CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N`):

| Added metrics | Score | Label |
|---|---|---|
| none | 9.3 Critical | CVSS-B |
| `E:U` (no exploit known) | 8.1 High | CVSS-BT |
| `MAV:A` (the service is reachable only from an adjacent network) | 8.7 High | CVSS-BE |
| `E:U/MAV:A` | 6.3 Medium | CVSS-BTE |
| `E:A/MAV:A` (exploited in the wild) | 8.7 High | CVSS-BTE |

The same flaw moved from Critical to Medium on facts about the threat and the deployment.

### Patch windows

CISA's BOD 26-04 (issued 2026-06-10; it revoked BOD 22-01) sets federal agencies' deadlines from four
questions: publicly exposed, in the KEV, automatable by an adversary, and partial or total control. Its
Table 1 has no CVSS column. Exposed, in the KEV, automatable, total control: "3 days & forensic
triage". Exposed, not in the KEV, automatable, total control: 3 days. Not exposed, not in the KEV, not
automatable: "Fix on system upgrade". This topic's own windows, for a team that is not bound by it:

| Finding | Window | Path |
|---|---|---|
| In the KEV or exploited in the wild, and reachable by untrusted input | 72 hours | emergency |
| Reachable, an attacker gains control of the service or its data | 7 days | normal release, first in line |
| Reachable, partial impact (one feature, denial of service) | 30 days | normal release |
| In the KEV or exploited, but not reachable | 30 days | normal release |
| Not reachable and not exploited, dev-only included | next scheduled upgrade, at most 90 days | update bot |

Within a window, CVSS-BTE sets the order and EPSS breaks ties. A public proof of concept is not
exploitation: it moves a finding to the front of its window, not into the first row.

The **emergency path** is decided before it is needed: who may approve a release outside the window,
which checks may be skipped and which may not, how to roll back, and a mitigation when there is no
patch yet (turn the feature off, block the input at the edge, take the endpoint off the internet;
BOD 26-04 counts the last as moving an asset to a later deadline).

### Find the bug

A teammate writes the nightly matcher over stored SBOMs, using OSV records:

```typescript
import semver from "semver";

type Event = { introduced?: string; fixed?: string; last_affected?: string };
type Affected = { package: { ecosystem: string; name: string }; ranges?: { type: string; events: Event[] }[] };
export type OsvRecord = { id: string; aliases?: string[]; affected: Affected[] };
export type Component = { name: string; version: string };

const at = (e: Event): string => {
  const v = e.introduced ?? e.fixed ?? e.last_affected ?? "0";
  return v === "0" ? "0.0.0-0" : v;
};
function inRange(version: string, events: Event[]): boolean {
  let hit = false;
  for (const e of [...events].sort((a, b) => semver.compare(at(a), at(b)))) {
    if (e.introduced !== undefined && semver.gte(version, at(e))) hit = true;
    else if (e.fixed !== undefined && semver.gte(version, e.fixed)) hit = false;
    else if (e.last_affected !== undefined && semver.gt(version, e.last_affected)) hit = false;
  }
  return hit;
}
export function findings(components: Component[], records: OsvRecord[]): { component: Component; id: string }[] {
  const out: { component: Component; id: string }[] = [];
  for (const c of components) {
    for (const r of records) {
      const entry = r.affected.find((a) => a.package.ecosystem === "npm" && a.package.name === c.name);
      if (entry?.ranges?.some((g) => g.type === "SEMVER" && inRange(c.version, g.events))) {
        out.push({ component: c, id: r.id });
      }
    }
  }
  return out;
}
```

<details><summary>Answer</summary>

`find` takes the first `affected` entry for the package, and a record can list the same package
several times. The OSV schema (1.9.3) says "In most cases, there should be exactly one entry in the
`affected` array per affected `package`", but this GitHub-reviewed record gives each vulnerable
range its own entry. A version in any range after the first is reported clean.

`ATTACK`, against the OSV record for GHSA-c2qf-rxjj-qqgw (the `semver` ReDoS, CVE-2022-25883; fetched
2026-12-20), which has three entries for `semver`: 7.0.0–7.5.2, 6.0.0–6.3.1, 2.0.0-alpha–5.7.2. Of
`semver` 7.5.1, 7.5.2, 6.3.0, 6.3.1, 5.7.1, 5.7.2, 2.0.0 and 1.1.0, the matcher flagged only 7.5.1.
The fixed version flagged 7.5.1, 6.3.0, 5.7.1 and 2.0.0. `semver` 6 is not rare: `@babel/core` 7
depends on `^6.3.1`, and an older lockfile can hold 6.3.0.

Fix: test every entry for the package.

```typescript
      const entries = r.affected.filter((a) => a.package.ecosystem === "npm" && a.package.name === c.name);
      if (entries.some((a) => a.ranges?.some((g) => g.type === "SEMVER" && inRange(c.version, g.events)))) {
```

</details>

## Tradeoffs & when it's wrong

**For ordering by CVSS base score:** almost every advisory has one, it is comparable across vendors,
and auditors understand it. **Against:** it assumes the worst on threat and deployment, so a
Critical that nobody exploits and that the service cannot reach takes a week ahead of a Medium in the
KEV. **For ordering by exploitation (KEV, EPSS) and exposure:** effort goes where attacks are.
**Against:** the KEV needs evidence and lags the first attacks; EPSS covers only CVEs, so an advisory
with only a GHSA ID has no score; both need someone to judge reachability.

**For auto-merging patch updates that pass the tests:** fixes land without waiting for a reviewer,
the queue stays empty, and nobody rubber-stamps forty pull requests. **Against:** a hijacked
maintainer's patch release merges on its own; semantic versioning is a promise, and tests rarely cover
what a patch changed. **For reviewing everything:** a person reads the changelog and new install
scripts. **Against:** nobody reads a minified diff, and the queue grows until review is a rubber stamp.

**For a bug bounty:** payment draws more and better researchers. **Against:** the OWASP cheat sheet
lists the costs ("large numbers of false positives and junk reports", researchers out of scope) and
says bounties "should only be used by organizations that already have a mature vulnerability
disclosure process". A disclosure programme (contact, policy, safe harbour, replies) is the floor.

Recommendation, given those cases: a `security.txt` and a policy with safe harbour before any bounty.
Nightly matching with deduplication and an owner per finding. Windows set by KEV status, reachability
and impact, with CVSS-BTE inside a window and EPSS as a tie-break. Auto-merge patch updates after a
cooldown when tests pass; review minor and major versions, new dependencies and new install scripts.

### What would change the answer

- **Can untrusted input reach the vulnerable code?** If yes, one of the reachable rows: 72 hours if it
  is in the KEV or exploited, otherwise 7 days for control and 30 for partial impact. If no, 30 days if
  it is in the KEV or exploited, otherwise the next scheduled upgrade, with the reason recorded.
- **Is it in the KEV, or exploited in the wild?** If yes, 72 hours on the emergency path when reachable,
  30 days when not, whatever the CVSS score. If no, the window follows reachability and impact; a
  public proof of concept only moves the finding to the front of that window.
- **Do the tests exercise what the service uses from the dependency?** If yes, auto-merge patch
  updates after a cooldown. If no, review them, or write those tests first.
- **Does the team ship software that others run** (a library, a self-hosted product)? If yes, publish
  advisories, request CVE IDs through a CNA, and coordinate a date with users. If it only runs its own
  hosted service, patch first; whether to tell users depends on whether their data was exposed
  ([Compliance orientation](compliance-basics.md)).
- **Can the team release outside its normal window today?** If yes, the emergency path is a matter of
  policy. If no, build it now: a 72-hour window is shorter than most release trains.

## Failure modes & operational cost

- **A dead contact, or a queue nobody owns.** Reports bounce or wait a month; the reporter takes it as
  refusal and publishes at their deadline.
- **Alert fatigue**, where duplicates and dev-only advisories bury the one in the KEV, and **a matcher
  or SBOM that misses something** (the Find the bug): either way, silence looks the same as safety.
- **An emergency path first used in an emergency.** Rehearse it on a harmless update.
- **Auto-merge of a malicious release**, after the cooldown or because security updates skip it.
- **Cost:** a triage rota, a monitored mailbox, legal review of the policy, any bounty payouts, and
  release capacity for short windows.

## Open questions / to verify

Checked in this session: both `security.txt` routes and the `expires` parity (FastAPI 0.168.3,
Starlette 1.11.2, uvicorn 0.58.0, Express 5.3.0, Node 24.24.0, mypy 2.5.0 `--strict`, TypeScript
7.1.2 `--strict`); the CVSS table (`cvss` 3.6); the Find the bug and fix against the OSV record
(`semver` 7.8.6 as the matcher's library). Read 2026-12-20: RFC 9116; CVSS v4.0 specification
(document version 1.2); the EPSS and KEV pages; BOD 26-04 and its Table 1 (an image); OSV schema
1.9.3; OWASP Vulnerability Disclosure and Vulnerable Dependency Management cheat sheets; GitHub's
repository security advisories page. Not checked:

- The CVSS scores against FIRST's calculator; no EPSS value was queried; whether all GitHub-reviewed
  records split ranges into separate `affected` entries.
- GitHub's CVE requests and private reporting are docs-only; ISO/IEC 29147 and 30111 and disclose.io's
  safe-harbour templates were not read.

## Sources

- [RFC 9116 — A File Format to Aid in Security Vulnerability Disclosure](https://www.rfc-editor.org/rfc/rfc9116.html)
- [FIRST — CVSS v4.0 Specification Document](https://www.first.org/cvss/v4.0/specification-document)
- [FIRST — Exploit Prediction Scoring System (EPSS)](https://www.first.org/epss/)
- [CISA — Known Exploited Vulnerabilities: criteria](https://www.cisa.gov/known-exploited-vulnerabilities)
- [CISA — BOD 26-04: Prioritizing Security Updates Based on Risk](https://www.cisa.gov/news-events/directives/bod-26-04-prioritizing-security-updates-based-risk)
- [OSV schema](https://ossf.github.io/osv-schema/)
- [OSV — GHSA-c2qf-rxjj-qqgw](https://osv.dev/vulnerability/GHSA-c2qf-rxjj-qqgw)
- [OWASP — Vulnerability Disclosure Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerability_Disclosure_Cheat_Sheet.html)
- [OWASP — Vulnerable Dependency Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Vulnerable_Dependency_Management_Cheat_Sheet.html)
- [GitHub — About repository security advisories](https://docs.github.com/en/code-security/security-advisories/working-with-repository-security-advisories/about-repository-security-advisories)
