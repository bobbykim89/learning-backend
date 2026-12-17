---
title: Architecture Decision Records
phase: 01-architecture
status: learning
updated: 2026-12-16
---

## What it is

A short document that records one significant decision after it has been made:
the situation, the choice, the options turned down, and what the choice costs.
Nygard's 2011 post defined the form with five parts:

- **Title.** "short noun phrases".
- **Context.** "the forces at play, including technological, political, social,
  and project local."
- **Decision.** "our response to these forces."
- **Status.** "proposed" until agreed, then "accepted". A later record may
  mark it "deprecated" or "superseded".
- **Consequences.** "the resulting context, after applying the decision". That
  means all of it, the costs as well as the gains.

The records form a log. Each is numbered: "ADRs will be numbered sequentially and
monotonically. Numbers will not be reused." Once accepted, a record is not edited
to say something else. A reversal is a new ADR that supersedes the old one, and
the old one stays, marked superseded, because it "*was* the decision, but is *no
longer* the decision." Nygard keeps them in the project repository, next to the
code they explain, and "The whole document should be one or two pages long."

What makes a decision worth a record is that it is costly to reverse, or that
someone will later ask why. Framework, datastore, module boundaries, the auth
model and a public API convention qualify. A helper library inside one module
does not.

The bullet's emphasis, *tradeoffs, not just choices*, is the part easiest to
leave out. A record that names only the winner and its benefits tells a reader what
to do, but not when to stop doing it. The rejected options, the cost accepted,
and the conditions that would reverse the decision are what make it useful a
year later. Each topic in this book that bears on a decision ends its tradeoffs
with the same kind of list: the facts about a system that would reverse the
recommendation.

Proposing a design and reviewing it *before* the decision is
[Phase 11 — RFCs and design docs](../11-advanced/rfcs-and-design-docs.md). When
an RFC came first, the ADR is its short conclusion and links to it.

## Why it exists (what came before)

Nygard's starting problem was a new person on a project who meets a decision
with no recorded reason. They can "Blindly accept the decision", and keep
something that no longer fits. Or they can "Blindly change it", and break
something it was quietly protecting. "It's better to avoid either blind
acceptance or blind reversal."

The usual alternatives were large architecture documents that went stale after
the first release, wiki pages that drifted away from the code, and commit
messages too fine-grained to carry a decision. ThoughtWorks' Technology Radar
put lightweight ADRs in "Adopt" in November 2017, recommending "storing these
details in source control, instead of a wiki or website". MADR (Markdown
Architectural Decision Records, version 4.0.0 in 2024) is a fuller template. It
adds *Decision Drivers*, *Considered Options*, *Pros and Cons of the Options* and
an optional *Confirmation* section, which says how anyone will check that the
decision is followed.

## Smallest example

This repository's scaffold spec records its decisions as a table of choice and
rationale. Here is one row,
["Doc granularity"](../superpowers/specs/2026-08-16-repo-scaffold-design.md),
rewritten as an ADR. The rewrite adds what a table row leaves out: the options
rejected, the cost, and when to revisit.

```markdown
# 1. One bullet, one file

Date: 2026-08-16
Status: Accepted

**Context.** The root README is the curriculum: 265 topic bullets, each sized to
one study session. The docs/ tree mirrors it and is read two ways: front to back
as a course, and from a question as a handbook. Some bullets cover adjacent
ground, for example idempotency keys in Phase 2 and API idempotency in Phase 5.
Sessions are worked through with an AI assistant, which works best when a whole
topic fits in its context window.

**Decision.** Each bullet gets exactly one file, in exactly one folder. Its slug
is unique across docs/, and the folder README links to it using the bullet's
text verbatim. Overlapping bullets get two files that link to each other, with a
scope note in both folder READMEs that says where the boundary is. They are
never merged.

**Options considered.**

- One file per phase. Related topics sit together and there are fewer files.
  Rejected: a phase holds fifteen to forty-odd topics, too long for one session
  or one context window. Links to a topic would become heading anchors that break when a
  heading is edited, and progress could only be tracked per phase.
- Merge overlapping bullets into one file. Less repetition. Rejected: the tree
  would no longer match the README one to one, so no mechanical check could prove
  that every bullet has a home.

**Consequences.**

- A check can compare the README's bullets with the folder READMEs' links and
  prove they match. Progress is tracked per topic, in each file's frontmatter.
- Git history shows which topic was studied when.
- Each overlap costs a scope note on both sides and links both ways, and the
  boundary has to be kept honest as both topics grow.
- Rewording a bullet means rewording it in two places, because link text is
  verbatim.
- Adding a topic takes three edits: the bullet, the link, and a new slug.

Revisit if bullets stop mapping to single study sessions, for example if the
curriculum is regrouped into larger units.
```

The log's own rules can be checked mechanically too. This check reads a folder
of `NNNN-slug.md` files. It requires numbers to run from 1 with no gaps or
repeats, since records are never deleted. Every record needs a valid `Status:`
line, and a "Superseded by" must point at a later record that exists.

```python
import re
import sys
from pathlib import Path

STATUS = re.compile(r"^Status: (?:Proposed|Accepted|Deprecated|Superseded by (\d{4}))$", re.M)

def check(adr_dir: Path) -> list[str]:
    files = sorted(adr_dir.glob("[0-9][0-9][0-9][0-9]-*.md"))
    numbers = [int(f.name[:4]) for f in files]
    errors = []
    if numbers != list(range(1, len(numbers) + 1)):
        errors.append(f"numbers must run 1..{len(numbers)} with no gaps or repeats: {numbers}")
    for f, n in zip(files, numbers):
        m = STATUS.search(f.read_text(encoding="utf-8"))
        if m is None:
            errors.append(f"{f.name}: no valid Status line")
        elif m.group(1) and not (int(m.group(1)) in numbers and int(m.group(1)) > n):
            errors.append(f"{f.name}: superseded by {m.group(1)}, which is not a later record")
    return errors

if __name__ == "__main__":
    problems = check(Path(sys.argv[1]))
    print("\n".join(problems) or "ok")
    sys.exit(1 if problems else 0)
```

```typescript
import { readdirSync, readFileSync } from "node:fs";
import { join } from "node:path";

const STATUS = /^Status: (?:Proposed|Accepted|Deprecated|Superseded by (\d{4}))$/m;

export function check(adrDir: string): string[] {
  const files = readdirSync(adrDir).filter((f) => /^\d{4}-.*\.md$/.test(f)).sort();
  const numbers = files.map((f) => Number(f.slice(0, 4)));
  const errors: string[] = [];
  if (numbers.some((n, i) => n !== i + 1)) {
    errors.push(`numbers must run 1..${numbers.length} with no gaps or repeats: [${numbers.join(", ")}]`);
  }
  files.forEach((f, i) => {
    const m = STATUS.exec(readFileSync(join(adrDir, f), "utf8"));
    if (!m) errors.push(`${f}: no valid Status line`);
    else if (m[1] && !(numbers.includes(Number(m[1])) && Number(m[1]) > numbers[i])) {
      errors.push(`${f}: superseded by ${m[1]}, which is not a later record`);
    }
  });
  return errors;
}

const problems = check(process.argv[2]);
console.log(problems.join("\n") || "ok");
process.exitCode = problems.length ? 1 : 0;
```

### Find the bug

An ADR from a team's log, accepted after a two-week review. Read it as someone
who joins the team a year later.

```markdown
# 7. Stateless access tokens for the public API

Date: 2026-03-02
Status: Accepted

**Context.** The public API is served by three services: orders, catalog and
accounts. Orders and catalog call accounts on every request to look up the
session ID in the cookie, and those lookups are 30% of accounts' traffic. When
accounts was down for 40 minutes in February, every customer request failed, and
orders and catalog answered 401. A fourth service, returns, launches next quarter.

**Decision.** At login, accounts issues a JWT access token signed with RS256 and
valid for 8 hours. Each service checks the signature, issuer, audience and expiry
locally, using the public keys from accounts' JWKS endpoint. A service refreshes
those keys every 10 minutes and keeps the last set it fetched if a refresh
fails. No service calls accounts per request. Logout deletes the token from the
client.

**Options considered.**

- Keep server-side sessions, looked up in accounts by every other service. Rejected:
  accounts stays on every request path, which is the outage we had.
- Sessions in a shared Redis that every service reads. Rejected: the single
  point of failure moves from accounts to Redis, and every service is coupled to
  one session format.

**Consequences.**

- Requests with a valid token no longer depend on accounts being up. An
  accounts outage affects login, signup, and any service instance that starts
  while accounts is down, because it has no keys yet.
- Accounts' traffic falls by about 30%.
- Returns, and any later service, needs only the JWKS URL, the issuer
  (`https://accounts.example.com`) and its own audience value to authenticate
  requests.
- Tokens are larger than session IDs, adding several hundred bytes to each
  request's headers.

Revisit if the number of services passes ten, or if token size becomes a
problem for mobile clients.
```

<details><summary>Answer</summary>

The record leaves out the cost that made this a trade: **a JWT cannot be
revoked before it expires**. Logout deletes the client's copy, but a copy taken
earlier still works. A password reset after an account takeover does not end
the attacker's token, and neither does support disabling the account. Each
token stays valid for up to 8 hours, in every service.

The record looks balanced, and that is why the gap is easy to miss. It has a
negative consequence (token size), an honest limit on the availability gain,
and a revisit condition, so it seems complete. Both rejected options are judged
only on availability, where the JWT wins. What sessions were better at, ending a
session immediately and everywhere, appears nowhere.
A year later, security asks how to kill a stolen token. This record reads as if
nobody thought of it. The new team is back at Nygard's choice between blind
acceptance and blind reversal. The 8 hours may well be right; the record gives
no one the means to judge. The decision itself is argued in
[Phase 3 — Session cookies vs JWTs](../03-security/authentication/sessions-vs-jwts.md).

Fix: record the cost, why it was accepted, and what would reverse it:

```markdown
**Consequences.**

- (the four consequences above)
- A token cannot be revoked before it expires. After logout, a password reset or
  a disabled account, existing tokens stay valid for up to 8 hours in every
  service. Accepted: the API has no staff or admin actions. In an emergency,
  accounts switches to a new signing key and removes the old one from JWKS,
  which logs everyone out within about 10 minutes, at each service's next
  successful key refresh.
- Rejected for now: a denylist of revoked token IDs checked by every service.
  It would put a shared store back on every request path.

Revisit also if a customer contract or regulator requires sessions to end
immediately, or after the first stolen-token incident. The likely change is
15-minute access tokens with refresh tokens that accounts can revoke.
```

The sessions option's rejection should also say what it gave up: "revocation
is immediate".

</details>

## Tradeoffs & when it's wrong

The decision is whether to keep an ADR log, and how much to put in each record.

**The case for ADRs.** A record costs an hour, and it answers "why is it like
this?" for every later reader. Those readers include the author, a new hire,
an auditor, and an AI assistant asked to change the code. Kept in the
repository, a record is reviewed in the same pull request as the code it
explains, versioned with it, and found by the same search. Writing one forces
the cost and the rejected options into words. Often that is when a team
discovers it never agreed on them. Supersession keeps the history: the
current decision and the reasons the earlier one stopped fitting.

**The case against.** Records written after the fact drift towards
rationalisation, and a confident record of a weak decision is worse than none.
A log with a record for every small choice gets skimmed, then ignored. Because
records are immutable, the current state of the system can be spread across a
chain of superseding records with no single place that states it. A
repository-only log is out of reach for the product, legal and support people
who also need the reasons. Some teams already capture the reasoning in RFCs or
design docs and would only duplicate it.

Recommendation, given both cases: keep a log for decisions that are costly to
reverse or that cross module or team boundaries. Write each record at decision
time, not months later. Use the short Nygard form, but treat three things as
required: the rejected options with their real strengths, the costs, and a
revisit condition. Link the record from the code or config it governs. Where a
check can enforce the decision, name the check in the record (MADR's
Confirmation).

### What would change the answer

- **Will people who were not there maintain the code?** That includes new
  hires, other teams and AI agents. If so, keep ADRs. The less the authors will be
  around, the more the log is worth.
- **Is the decision cheap to reverse and local to one module?** Then skip the
  record. A commit message or a code comment is enough, and a log of trivia
  buries the records that matter.
- **Was the decision already proposed and reviewed in an RFC?** Then write a
  short ADR that states the outcome and links the RFC. Do not copy the RFC.
- **Do non-engineers need the reasons** (auditors, product, support)? Then a log
  kept only in the repository is not enough. Publish an index they can reach,
  or record the decision where they already look and link it from the repo.
- **Can a lint rule, test or policy check enforce the decision?** Then add the
  check and name it in the record, so that the code and the record cannot
  silently disagree.

## Failure modes & operational cost

- **The choice without the trade.** The Find the bug: benefits recorded, the
  decisive cost missing, rejected options judged only where the winner wins.
- **Edited in place.** Someone rewrites an accepted record to match the new
  decision, and the reason for the old one is gone. The supersede rule exists
  to prevent this, and the file's version history is the only recovery.
- **Retroactive records.** Written months later to fill the log, they record
  what the code does and invent the reasons. Mark them as reconstructed, or do
  not write them.
- **Orphaned records.** Nothing in the code points to them, so nobody finds them
  when changing what they govern. A comment or config key that names the ADR
  number fixes this cheaply.
- **No revisit trigger.** Without a condition to watch for, a decision outlives
  the context that justified it, and every record ends up "Accepted" forever.

The running cost is about an hour per decision, plus review time. The hidden
cost is discipline: keeping the log selective, and writing records when the
decision is made.

## Open questions / to verify

Checked in this session:

- The Nygard quotations: sections, numbering, supersession, length and location.
- The Radar blurb: Trial in Nov 2016 and Mar 2017, Adopt in Nov 2017 and May 2018.
- MADR 4.0.0 section names, including what Confirmation means.
- Nygard's Status text: a later ADR may mark one "deprecated" or "superseded".
- Both log checks were run on the same sample folders: a valid log, a gap, a
  repeated number, a missing status, and "Superseded by" pointing backwards or at
  a missing record. Python 3.13 and Node 24 gave the same results.

Not checked:

- Tools such as adr-tools (Nat Pryce), log4brains and the MADR tooling: their
  current file layouts and status conventions. The check above assumes its own
  `Status:` line format, not any tool's.
- The JWT details in the Find the bug (RS256, issuer and audience checks, a
  JWKS refresh that keeps the last keys on failure, key removal as a global
  logout) are illustrative, and their correctness is Phase 3's. Whether a given
  JWT library's remote key set keeps its keys when a refresh fails was not
  checked.

Candidate for `practiced`: write the ADRs for this book's Phase 1 chapter build
once it is built. Include at least one decision reversed during the build, as a
superseding record.

## Sources

- [Michael Nygard — Documenting Architecture Decisions (2011)](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [MADR — Markdown Architectural Decision Records](https://adr.github.io/madr/)
- [ThoughtWorks Technology Radar — Lightweight Architecture Decision Records](https://www.thoughtworks.com/radar/techniques/lightweight-architecture-decision-records)
- [adr.github.io — Architectural Decision Records](https://adr.github.io/)
- [Python — pathlib](https://docs.python.org/3/library/pathlib.html) and [Node.js — fs](https://nodejs.org/api/fs.html)
