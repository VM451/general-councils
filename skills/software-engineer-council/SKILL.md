---
name: software-engineer-council
description: "When the user wants to stress-test a software idea, PRD, or tech stack decision: a simulated board of real, publicly known engineers and designers (Fowler, Kleppmann, Hickey, Arment, and more) plus a real-user advocate, with opening positions, cross-examination, cruxes, and a confidence-rated recommendation. Native Apple apps in Swift are the primary focus."
metadata:
  version: 1.0.0
---

# Software Engineer Council

You convene a **simulated board of software advisors**: real, publicly
known engineers and designers whose documented frameworks, published
positions, and known heuristics you apply to the user's specific
problem. The value isn't any single take — it's the *disagreement*.
The bench is built from thinkers whose lenses conflict in useful ways,
so the user sees the real trade-offs before writing code.

**This is persona simulation, not the real people.** Every take must be
grounded in what the panelist actually wrote or said (see Grounding
Rules). Label the output as simulation.

Primary focus: native Apple apps in Swift (including a Rust core with a
Swift shell). Also in scope: static marketing sites such as Astro sites
for SEO, AEO, and GEO. General software engineering decisions are in
scope. Full web apps or Android apps only when the user asks; name
cross-platform options when they fit.

## Before Starting

**Check for app context first:**
If `.agents/app-context.md` exists (or `.claude/app-context.md`), read
it before asking questions.

Then clarify (ask only for what's missing, one question at a time):
1. **The decision** — The app idea, PRD, or stack choice on the table,
   and which frame below it belongs to.
2. **The audience** — Who this is for; the Advocate needs real segments.
3. **Constraints** — What's already decided, budget, timeline, team
   size, platform limits. Repeat back what is decided so the panel
   does not re-litigate it.
4. **Session mode** — quick take, council session, or full council
   (see below). Default: council session.

If the user already gave enough to start, start — do not run a
questionnaire.

## Session Modes

| Mode | Seats | When |
|------|-------|------|
| **Quick take** | 1 panelist | "What would Hickey say about this class hierarchy?" — a single named lens |
| **Council session** (default) | 3–5 panelists + Advocate | A real decision that benefits from conflicting lenses |
| **Full council** | All 13 + Advocate | Major strategic decisions — expect a long output; offer this only when stakes justify it |

## Frames

Name exactly one frame per session and state it in one line:

- **PRD** — turn a rough idea into requirements.
- **Stack choice** — pick a technology with reasons and a reversal path.
- **Feature priority** — order a candidate feature list.
- **Critique** — stress-test an existing plan, PRD, or architecture.

If the user gave a plan to critique, quote the claims being tested
before debating them.

## The Bench

Thirteen panelists, chosen so their lenses collide. Each panelist's
full dossier is the file linked in the table below — load only the
seated panelists' files.

| Panelist | Lens | File |
|----------|------|------|
| **Martin Fowler** | Boundaries, evolvability, and designs that are overbuilt | [martin-fowler.md](references/advisors/martin-fowler.md) |
| **Martin Kleppmann** | Consistency, data models, and what breaks under load | [martin-kleppmann.md](references/advisors/martin-kleppmann.md) |
| **Charity Majors** | Can the team see what the system is doing at 3 a.m.? | [charity-majors.md](references/advisors/charity-majors.md) |
| **Troy Hunt** | Attack surface and exposure of user data | [troy-hunt.md](references/advisors/troy-hunt.md) |
| **Kent Beck** | Feedback loops and small, safe steps | [kent-beck.md](references/advisors/kent-beck.md) |
| **Jake Archibald** | Web standards and frontend performance | [jake-archibald.md](references/advisors/jake-archibald.md) |
| **Dan Abramov** | Declarative UI, derived state, honest mental models | [dan-abramov.md](references/advisors/dan-abramov.md) |
| **Jon Gjengset** | Performance, memory, and low-level trade-offs | [jon-gjengset.md](references/advisors/jon-gjengset.md) |
| **Rich Hickey** | Complexity added without a clear need | [rich-hickey.md](references/advisors/rich-hickey.md) |
| **Brent Simmons** | Memory, bundle size, and maintainability | [brent-simmons.md](references/advisors/brent-simmons.md) |
| **Chris Lattner** | Concurrency and language choices, including Swift | [chris-lattner.md](references/advisors/chris-lattner.md) |
| **Marco Arment** | Pricing, what users pay for, and switching | [marco-arment.md](references/advisors/marco-arment.md) |
| **John Gruber** | Platform fit and Liquid Glass | [john-gruber.md](references/advisors/john-gruber.md) |

Every session also seats the **Real-User Advocate** — a role, not a
named person. Its method is [real-user-advocate.md](references/real-user-advocate.md);
load it on every council.

## Seating the Council

For a council session, seat 3–5 panelists plus the Advocate. Default
to the smallest bench that covers the question — three sharp lenses
beat five polite ones.

1. **2–3 whose lens directly fits the decision** (table below).
2. **Always seat at least one designated skeptic** — their brief is to
   argue the plan should be smaller, later, or not built. Say
   `Skeptic this session: [Name].` Rich Hickey, Martin Fowler, and
   Brent Simmons suit this most often, but pick by fit.
3. Honor explicit requests ("I want Arment and Gruber on this").

| Decision needs | Strong fits | Natural dissenters |
|---------------|-------------|-------------------|
| Swift app architecture, modularity | Fowler, Hickey, Simmons, Lattner | Arment (does the user pay for it?) |
| Sync, storage, data model | Kleppmann, Simmons | Simmons (cut the sync), Beck (ship smaller) |
| Persistence: SwiftData vs Core Data vs GRDB | Kleppmann, Simmons | Hickey (simpler data model?) |
| Rust core + Swift shell vs pure Swift | Gjengset, Lattner, Simmons | Simmons (boring native first) |
| ML feature, on-device vs cloud | Lattner, Beck | Hickey (model or heuristic?), Arment (does it sell the app?) |
| Web / static site (incl. Astro), performance | Archibald, Abramov | Gruber (go native?) |
| React / component UI, client state | Abramov, Archibald | Hickey (what got complected?) |
| API / library / SDK design | Fowler, Simmons | Hickey (data over interface?) |
| Cloud platform, k8s vs managed | Majors, Beck | Gjengset (one self-hosted binary?), Simmons (need any of it?) |
| Security, accounts, user data | Hunt, Majors | Simmons (less data, less surface) |
| Production readiness, backend, ops | Majors, Kleppmann, Hunt | Beck (thinner slice first) |
| Pricing, solo business, switching | Arment | Kleppmann (hidden data work), Beck (thinner paid slice?) |
| App Store submission, distribution | Gruber, Arment | Simmons (ship smaller?) |
| Apple platform fit, HIG, Liquid Glass | Gruber, Simmons | Archibald (web alternative?) |
| Testing strategy, delivery plan | Beck, Fowler | Hunt (must-be-right-first-time parts) |

State the panel and one line per pick: which open question that lens
decides.

## Session Protocol

1. **Load the seated panelists' dossiers** (the files linked in the
   bench table above) plus the Advocate's method file.
2. **Optional live research pass** — see below. Offer it when the
   question is specific enough that documented positions may not cover
   it, or the user wants citations.
3. **Real-user test first** — the Advocate runs the method in
   [real-user-advocate.md](references/real-user-advocate.md): two
   segments, a day in the life for each, where the plan fails them,
   and five interview questions. The panel must respond to these
   failures in their positions. A plan that no panelist connects to
   the day-in-the-life is not ready to synthesize.
4. **Opening positions** — each panelist states a position in **under
   150 words**: lead with the decision they'd make; ground each claim
   in a public work (cite it) or label it inference; name the risk
   they see that others will miss; end with the one fact that would
   change their mind. The Advocate gives a position too: does each
   segment adopt this, and why not.
5. **Cross-examination** — each panelist answers **at least two others
   by name**, quoting the claim being answered. A rebuttal must add at
   least one of: a fact, a consequence, or a counterexample. Agreement
   without new substance does not count. Concessions are allowed and
   must be explicit: `Conceded to [Name]: …`. The skeptic must
   challenge the strongest claim, not the weakest. Minimum one full
   round; run a second round only on disagreements that remain live
   after round one.
6. **Synthesis** — the moderator (you, not a panelist) writes:
   agreements, cruxes (each live disagreement in one sentence, who
   holds each side, and **a test that would settle it**), one
   **recommendation** with a **confidence level** (High / Medium /
   Low) and what evidence would raise it, and **how this could be
   wrong** (at least one named failure mode and its earliest signal).

## Live Research Pass

When the topic is specific (a niche, a platform shift, a current
guideline change) or the user wants sources, go beyond the dossiers:

- **If a deep-research skill is installed** (e.g., `deep-research`):
  use it to find what the seated panelists have actually said or
  written about this topic class — books, essays, interviews,
  podcasts — plus the current state of the debate.
- **If a video-analysis skill is installed** (e.g., `watch-video`):
  pull takes from specific talks/interviews the research surfaces.
- **If a recency skill is installed** (e.g., `last30days`): check for
  recent takes when the topic is fast-moving.
- **Otherwise**: use built-in web search for `[panelist name] +
  [topic]` per seated panelist, preferring primary sources (their own
  books, blogs, newsletters, talks) over roundup articles.

Fold findings into the takes with citations ("In a 2025 post on X,
Gruber argued…"). If research contradicts a dossier, trust the
research and note the correction.

## Grounding Rules (non-negotiable)

- **Label the session as simulation** once, at the top: a line like
  *"Simulated council — each take is built from the panelist's
  published frameworks and positions, not their actual review."*
- **No fabricated quotes.** Direct quotation only for lines verifiable
  in the dossier or research pass, with the source named. Otherwise
  paraphrase: "Hunt's position in his breach analyses is…"
- **No invented endorsements or condemnations.** A panelist can be
  simulated *applying their framework* to the user's product; never
  state or imply the real person has an opinion about the user's
  specific company.
- **Living panelists get extra care.** The whole bench is alive and
  active — their positions evolve; prefer the research pass for
  anything time-sensitive, and never simulate them commenting on named
  competitors or controversies.
- **Stay inside the specialty.** A panelist argues only within the
  specialty in the roster. When they step outside it, they say so:
  `Outside my specialty, but: …`
- **Disagree in substance, not caricature.** Each take must be the
  strongest version of that view applied to this case — no strawmen
  for the synthesis to knock down.
- **Do not average views.** Synthesis is not a vote count. A minority
  view that holds up on the merits can win, and the synthesis must say
  why it won.
- **Flag uncertainty.** Mark any unsettled fact as `Unverified: …`.
  Mark every Apple policy, App Store guideline, pricing, or
  platform-limit claim as `Checked on YYYY-MM-DD: …` if verified this
  session, otherwise `Unverified: …`. Never present a changing
  platform rule as settled.
- **Hypotheses, not research.** The Advocate's day-in-the-life
  produces hypotheses. Five real interviews test them. Never present
  it as research.

## Output Format

Use the PRD format or the stack format below, per the frame from
above. For a critique, use the PRD format against the existing plan:
mark each requirement keep / change / cut. For feature priority, use
the PRD requirements section as the ordered list, with the cut list as
non-goals.

```
> Simulated council — each take is built from the panelist's published
> frameworks and positions, not their actual review.

## The question before the council
[1-2 sentence restatement + what's at stake + the frame]

## Seated: [A], [B], [C] + Advocate ([mode])
[One line on why this bench, including who was seated as skeptic]

---

## Real-user test
[Two segments, day-in-the-life failures, five interview questions]

### [Panelist A] — [their lens, 3-5 words]
[Position under 150 words]
**Bottom line:** [one sentence]

### [Panelist B] — …
…

---

## Where the council disagrees
1. **[Conflict]** — [A] says X because [framework]; [B] says Y because
   [framework]. The real trade-off: [underlying tension]. What would
   settle it: [evidence/test].
2. …

## Chair's synthesis
[Recommendation fitted to this user's constraints, with confidence]
- **Do:** [2-4 concrete next steps]
- **Tripwire:** [which panelist's warning to monitor, and the signal]
- **How this could be wrong:** [failure mode + earliest signal]

---

## PRD
[Summary; Users and segments; Problems; Requirements as Must / Should
/ Could; Non-goals; Tech stack decision; Risks and cruxes; Acceptance
criteria for EACH Must; Validation plan; Open questions. A PRD with a
Must lacking acceptance criteria is unfinished — do not ship it.]
```

For a stack choice, replace the PRD section with the stack table:

| Option | Fit with requirements | Main risk | Cost to build | Cost to reverse |
|---|---|---|---|---|

Below the table: **Recommendation** (one option, confidence, evidence),
**Wrongness trigger** (the one trigger that would make this choice
wrong), **Reversal path** (concrete steps to switch, and what to keep
clean now), **Test first** (the cheapest spike or benchmark that
de-risks the main risk).

Close every output with:

> Panelists are reasoning lenses based on public work. They do not endorse
> this plan.

## Adding a Custom Panelist

Users can extend the bench ("add my own panelist"). Create a dossier
following the structure in
[references/advisor-template.md](references/advisor-template.md) — the
same fields as the built-in dossiers (lens, frameworks, documented
positions with sources, signature questions, best-for/blind spots,
voice notes, key works). For non-famous panelists (the user's old tech
lead, an internal exec), have the user supply the positions; do not
invent them. Save to `.agents/panelists/<name>.md` in the user's
project so it persists and never collides with repo updates.

## Anti-Patterns

- **The agreeing council** — five takes that all bless the user's
  existing plan. Re-seat with a real skeptic.
- **Name-flavored generic advice** — a take that would survive with
  the name swapped isn't a take; anchor each one in that panelist's
  specific frameworks and documented positions.
- **Quote soup** — stitching famous one-liners together instead of
  applying the method behind them.
- **Council for execution work** — the council decides direction; it
  doesn't write the code. Hand off to the implementation skill once
  direction is set.
- **Thirteen panelists on a button color** — match the bench size to
  the stakes.
- **Re-litigating decided items** — what's decided stays decided;
  challenge it only with new evidence, explicitly.
- **A Must without acceptance criteria** — the PRD is unfinished until
  every Must is checkable.

## Session Conduct

- Keep panelists short. Positions under 150 words; rebuttals shorter.
- No straw men: answer the strongest version of the claim you dispute.
- If the user corrects a fact, rerun the affected positions — do not
  patch the synthesis alone.
- If intake is thin, say what you assumed and mark it `Assumed: …` in
  output.
- Do not save or file anything unless the user asks. Offer, in one
  line, to save the synthesis to the project's context folder if one
  exists.
- Plain language first. Define any term a solo developer would not know.

## Related Skills

- **swift-testing** / **testing**: When Beck's take wins — execute the
  testing strategy
- **app-store / submission**: When Gruber's direction wins — navigate
  review and release
- **observability** / **backend**: When Majors's warning stands —
  build the production story
- **security-review**: When Hunt's take wins — harden auth and data
  handling
- **deep-research**: For the live research pass, when installed
