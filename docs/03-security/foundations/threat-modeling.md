---
title: Threat modeling with STRIDE; trust boundaries; thinking like an attacker
phase: 03-security
section: foundations
status: learning
updated: 2026-12-18
---

## What it is

Threat modeling is a structured look at a design for what can go wrong with it, done before the
code makes those failures expensive. The Threat Modeling Manifesto defines it as "analyzing
representations of a system to highlight concerns about security and privacy characteristics", and
puts it as four questions:

1. What are we working on?
2. What can go wrong?
3. What are we going to do about it?
4. Did we do a good enough job?

Each question has a working tool.

**What are we working on: assets, actors and a data-flow diagram (DFD).** Assets are what an
attacker wants, or what the business loses if they are harmed; they anchor every impact rating. Actors
are the people and systems that act on the service, honest or not. The DFD has four kinds of element:

- **external entities**: people and outside systems the service does not control;
- **processes**: code that runs;
- **data stores**: databases, buckets, queues at rest;
- **data flows**: data moving between the other three.

On top of the four sits the line that matters most, the **trust boundary**: a place where data or
control passes between parties that trust each other differently. Most boundaries are obvious, such as
the internet meeting your API, or your service calling a third party. Some are not. A role change
inside one process (author to admin) is a boundary. So is a process that parses bytes a stranger chose,
even when it runs on your own network.

**What can go wrong: STRIDE.** Six threat categories, each the violation of one security property
(Hernan et al., MSDN Magazine, 2006, Figure 3):

| Threat | Violates | Example question |
|---|---|---|
| **S**poofing | Authentication | Can someone act as another user or service? |
| **T**ampering | Integrity | Can data be changed in transit or at rest by someone who shouldn't? |
| **R**epudiation | Non-repudiation | Can someone do something and plausibly deny it? |
| **I**nformation disclosure | Confidentiality | Can someone read what they shouldn't? |
| **D**enial of service | Availability | Can someone make it unusable for others? |
| **E**levation of privilege | Authorization | Can someone gain rights they weren't given? |

*STRIDE per element* narrows the search, because not every threat applies to every element. The same
article's Figure 5 gives: external entities, S and R; data flows and data stores, T, I and D;
processes, all six. Shostack's later book adds R for data stores that hold logs. That addition comes
from memory: see Open questions. Every flow that crosses a trust boundary gets its own pass.

**What are we going to do about it: rank and decide.** Each threat gets a likelihood and an impact.
The OWASP Threat Modeling Cheat Sheet says ranking "in theory" is their product, and notes that both
are hard to estimate and that the product ignores the cost of the fix. Each threat then gets one of
four responses, using the cheat sheet's terms:

- **mitigate**: reduce the likelihood;
- **eliminate**: remove the feature;
- **transfer**: make another party responsible, which moves who bears the cost; it reduces neither the
  likelihood nor the harm to users;
- **accept**: record the reason and the assumption it rests on.

**Thinking like an attacker: abuse cases.** Next to each use case, write what a hostile user would do
with the same feature. The cheat sheet's phrase is actions "performed out of order, repeatedly,
concurrently, or for an unintended outcome". The attacker does not use your client or follow your
protocol (Hernan et al.).

This topic finds and ranks threats. The vulnerabilities themselves, and their fixes, belong to the
topics the table below links. The principles behind most mitigations are
[Security principles](security-principles.md).

## Why it exists (what came before)

Security used to be checked at the end: a penetration test or code review before release. That finds
implementation bugs but not design flaws, such as a missing boundary or an identity trusted on the
wrong side of one, and by then the design is expensive to change. Microsoft's Security Development
Lifecycle made design-time threat modeling routine. The 2006 MSDN article describes STRIDE applied to
a DFD, and says plainly that there is no proof of completeness: "we can't prove it". The Threat
Modeling Manifesto later moved the emphasis from a document produced once to
"continuous refinement" in small iterations. That STRIDE was first written down at Microsoft in 1999
by Kohnfelder and Garg is from memory.

## Smallest example

A content service. Readers browse published articles without logging in. Authors sign in with a
third-party identity provider, write drafts and upload images. Admins moderate. An image worker makes
thumbnails.

```text
                     TB1                                 TB3
 outside              :          your service             :      stores
                      :                                   :
 [Reader]  ---F1----> :--+                                :
 [Author]  ---F2----> :--+--> ( API ) --------F6--------> :--> =PostgreSQL=   D1
 [Admin]   ---F3----> :--+     |    --------F7----------> :--> =Object store= D2
 [Browser] ---F4----> :--+     |                          :       F8 |   ^ F9
                      :        |    TB2 inside the API    :          v   |
 [Identity provider] <:--F5----+    author | admin        :   TB5: (Image worker)
  TB4: third party    :                                   :
```

- **Flows.** F1, a reader's page request. F2, an author's drafts and image uploads. F3, admin actions.
  F4, the browser returning from the identity provider with an authorization code. F5, the API
  exchanging that code with the provider. F6 and F7, the API writing rows and image bytes. F8, the
  worker reading an upload. F9, the worker writing thumbnails.
- **Assets.** Embargoed drafts; author and admin accounts; the admin role; the integrity of published
  articles; availability of public pages.
- **Elements.** External entities, which are also the actors: Reader, Author, Admin, Browser (the
  author's, returning from sign-in), Identity provider. Processes: API, Image worker. Data stores:
  PostgreSQL (articles, users, roles) and the object store (images).
- **Boundaries.** TB1 is the internet. TB2 separates author from admin rights inside the API. TB3 is
  the service network. TB4 is the third-party identity provider. TB5 surrounds the worker, which parses
  bytes an author chose.

Likelihood (L) and impact (I) are High, Medium or Low, judged for this service, not measured. Scored
H = 3, M = 2, L = 1 and multiplied, the rows below are in rank order.

| # | Where | STRIDE | Threat | L | I | Decision |
|---|---|---|---|---|---|---|
| 1 | F2, API | E | Author edits another author's article by changing the ID in the URL | H | H | Mitigate: object-level check in the service ([BOLA](../authorization/broken-object-level-authorization.md)) |
| 2 | F2, API | T | Author sends `"role": "admin"` in a profile update | M | H | Mitigate: explicit field allowlist ([Mass assignment](../application-vulnerabilities/mass-assignment.md)) |
| 3 | F2, F7 | E | Uploaded SVG with script, served from the site's origin | M | H | Mitigate: content type and separate origin ([Uploads](../application-vulnerabilities/path-traversal-and-uploads.md), [XSS](../application-vulnerabilities/xss-backend-perspective.md)) |
| 4 | F8, F9, worker | E, T, D | Crafted image exploits the image library and the worker then overwrites other images; or a decompression bomb exhausts memory | M | H | Mitigate: worker in its own container, memory-limited, writing to one prefix only ([Container hardening](../data-protection-and-operations/container-hardening.md)) |
| 5 | F4, F5 | S | Account linked by email: a provider account claiming a victim's email signs in as the victim | M | H | Mitigate: link on issuer and subject, not email, or on a provider-verified email where your own account is already recoverable through that mailbox ([Identity providers](../authentication/identity-providers.md)) |
| 6 | F3, Admin | S | Admin password phished | M | H | Mitigate: phishing-resistant second factor for admins ([MFA](../authentication/mfa-and-passkeys.md)) |
| 7 | F1, API | D | Request floods on public pages | H | M | Mitigate: cache public pages, limit per client ([Rate limiting](../data-protection-and-operations/rate-limiting-as-security.md)) |
| 8 | F4 | S | Login CSRF: attacker's authorization code replayed in the victim's browser | M | M | Mitigate: `state` and PKCE ([OAuth and OIDC](../authentication/oauth-and-oidc.md)) |
| 9 | F6, D1 | I | SQL injection reads the users table | L | H | Mitigate: parameters everywhere ([Injection](../application-vulnerabilities/injection.md)); the app's database role reads only what it needs ([least privilege](security-principles.md)) |
| 10 | F6, F7, TB3 | T, I | Someone on the service network reads or alters traffic to the stores | L | H | Accept for now: one private network, run by the hosting provider. Assumption: nothing else runs on it. Revisit if that changes |
| 11 | F3, TB2 | R | Admin unpublishes an article and denies doing it | L | M | Mitigate: audit record of admin actions ([Audit logging](../data-protection-and-operations/audit-logging.md)) |
| 12 | F1, API | I | Draft IDs probed: 403 for "exists" and 404 for "missing" reveal which drafts exist | M | L | Mitigate: 404 for both ([Authn, authz, accounting](authn-authz-accounting.md)) |
| 13 | D2 | I | Images of unpublished drafts fetched by guessing the URL | L | L | Accept: random object keys, low value. Assumption: drafts carry no embargoed material. Revisit if they do |

Every boundary crossing has at least one row. The two accepted rows name the assumption that would
reopen them. That is the difference between accepting a risk and ignoring it.

**Abuse cases next to use cases**, from the same service:

| Use case | Abuse case |
|---|---|
| Author uploads a header image | Uploads a 40,000 × 40,000 PNG, an SVG with script, or a file named `../../app.py` |
| Author signs in with the identity provider | Starts a sign-in, then feeds the callback URL to a victim (row 8) |
| Reader opens `/articles/123` | Walks the IDs from 1 to 10⁶ to find drafts (row 12) |
| Admin unpublishes an article | Claims later that the account was hijacked (row 11; row 6 makes the claim plausible) |

## Tradeoffs & when it's wrong

**The case for a threat model.** It is the only practice aimed at design flaws. A scanner, a checklist
or a code review sees code that exists, and none of them notices a boundary that was never drawn. Row
5 above is a design decision, not a bug. The cost is low when the system is small: the table above is
an hour's work. It also records accepted risks with their assumptions, so the next person can tell
which risks were weighed and which were never seen.

**The case against, or for less of it.** A threat model is only as good as the people in the room.
Hernan et al. say "there aren't any well-established ways to measure the quality of a threat model".
For a small CRUD service on a mainstream framework, a checklist such as the OWASP ASVS covers the
known vulnerability classes more completely than a team will brainstorm them. A large up-front model
goes stale the first time the design changes, and a stale model is worse than none, because it is
trusted. Ranking by likelihood and impact looks precise but is a judgment call, and arguing over
whether a row is M or H wastes the time.

Recommendation, given both: model small and often, per feature, at design time. Use a checklist for
the known classes and keep the model for what is specific to the design. Redo the model whenever a
trust boundary changes. Changes that move a boundary:

- a new external entity, such as a partner API or a webhook sender;
- a new parser of untrusted input, such as image import from a URL ([SSRF](../application-vulnerabilities/ssrf.md));
- a new data store;
- a new privilege level;
- moving a component to a different network.

A change inside an existing boundary needs only a look at that boundary's rows.

### What would change the answer

- **Does the change add or move a trust boundary** (a new caller, a new third party, new untrusted
  input, a new role)? Then model it before building it. If it stays inside an existing boundary,
  re-reading that boundary's rows is enough.
- **Does the system hold data whose disclosure has legal or contractual consequences?** Then
  information-disclosure rows rank higher, and accepted risks need a named owner and a review date. If
  not, a lighter table that one engineer keeps is proportionate.
- **Can one person draw the whole DFD from memory?** Then keep one model for the system. If not, model
  per service or per feature, and keep a context diagram that shows only the boundaries between them.
- **Is the service a standard web API on a mainstream framework?** Then let a checklist (ASVS) cover
  the known classes and spend the modeling time on what is specific to the design. If the design is
  unusual (custom protocols, plugins, multi-tenant code execution), the checklist covers less, and the
  model has to do more of the work.

## Failure modes & operational cost

- **The model nobody updates.** Written for a design review, filed, never opened again. The system
  grows a webhook receiver and a file importer, and neither is in the model. Keeping it next to the
  code and reviewing it when boundaries change is the only remedy I know of.
- **Boundaries drawn where the network is, not where trust changes.** The worker in TB5 sits on the
  private network, but it parses attacker-chosen bytes. Drawing it inside TB3 hides row 4.
- **Every row "mitigated".** A table with no accepted risks usually means the ranking was not done, or
  a mitigation was assumed rather than checked. A row marked mitigated should name the control and
  where it is tested.
- **Accepting without the assumption.** "Accept: low risk" cannot be revisited, because nobody knows
  what would make it high.
- **Scope creep.** Modeling the cloud provider's data centre, or the user's laptop, in a feature
  review. Hernan et al. draw what lies beyond the boundary as nothing more than external interactors.
- **Cost.** About an hour per feature for a small team; more when an outside reviewer is needed.
  These are my estimates, not measurements.

## Open questions / to verify

Checked in this session:

- Threat Modeling Manifesto: the definition, the four questions, "continuous refinement" (read
  2026-12-18). The page states no publication year; 2020 is from memory.
- Hernan, Lambert, Ostwald and Shostack, MSDN Magazine, November 2006: Figures 3 and 5 as quoted,
  "we can't prove it", the attacker who does not use your tools, the far side of a boundary drawn as
  external interactors.
- Microsoft Threat Modeling Tool "Threats" page (updated 2026-03-04): the six STRIDE categories.
- OWASP Threat Modeling Cheat Sheet (read 2026-12-18): ranking as likelihood times impact, the four
  responses, and abuse cases as out of order, repeated or concurrent actions.

Not checked:

- Shostack's *Threat Modeling: Designing for Security* (2014): whether it adds R for data stores that
  hold logs, and its guidance on DFD granularity. I have not read the book this session.
- STRIDE's origin (Kohnfelder and Garg, Microsoft, 1999).
- Other methods named only in passing elsewhere (attack trees, PASTA, LINDDUN for privacy): not
  compared here.

## Sources

- [Threat Modeling Manifesto](https://www.threatmodelingmanifesto.org/), read 2026-12-18
- [Hernan, Lambert, Ostwald, Shostack — Uncover Security Design Flaws Using The STRIDE Approach, MSDN Magazine, Nov 2006](https://learn.microsoft.com/en-us/archive/msdn-magazine/2006/november/uncover-security-design-flaws-using-the-stride-approach), Figures 3 and 5
- [Microsoft Threat Modeling Tool — Threats (STRIDE)](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats), updated 2026-03-04
- [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html), read 2026-12-18
- [OWASP Application Security Verification Standard](https://owasp.org/www-project-application-security-verification-standard/)
- Adam Shostack, *Threat Modeling: Designing for Security*, Wiley, 2014 (not read this session)
