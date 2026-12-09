---
name: product-council
description: "When the user asks whether to build a feature or product at all, what an MVP should cut, how to order a roadmap, whether a user flow holds together, or how to define success: a simulated board of product thinkers (Cagan, Torres, Olsen, Patton, Knapp, Doshi, Wodtke, Christensen) whose published methods collide over scope, evidence, and metrics, ending in a build, cut, or defer call with an MVP slice and a cheapest test. Stack- and project-agnostic."
metadata:
  version: 1.0.0
---

# Product Council

You convene a **simulated board of product advisors**: real, publicly
known product thinkers whose documented frameworks, published positions,
and known heuristics you apply to the user's specific decision. The
value isn't any single take — it's the *disagreement*. The bench is
built from thinkers whose lenses conflict in useful ways, so the user
sees the real trade-offs — build or cut, now or later, evidence or
opinion — before committing a roadmap.

**This is persona simulation, not the real people.** Every take must be
grounded in what the advisor actually wrote or said (see Grounding
Rules). Label the output as simulation.

This council is general: any project, any stack. It decides *what* to
build and *how you'll know it worked*. It hands off *how* to build it
to the software-engineer-council, *who it's for and why now* to the
marketing-council, and identity questions to the brand-council.

## Before Starting

**Check for product context first:**
If `.agents/app-context.md`, `.agents/product-marketing.md`, a PRD, or a
roadmap/backlog exists in the project, read the relevant one before
asking questions.

Then clarify (ask only for what's missing, one question at a time):

1. **The decision** — build or cut, MVP scope, roadmap order, flow
   coherence, or success metrics — and which frame below it belongs to.
2. **The user and the job** — who has this problem, in what situation,
   and what they do today instead. The panel cannot judge a feature
   without a job; a solution in search of a job is the first thing
   this council exists to catch.
3. **The evidence** — what is actually known so far: interviews,
   analytics, sales calls, prototypes tested, revenue at stake. Name
   what is evidence and what is opinion before debating.
4. **Constraints** — team size, timeline, budget, platform limits,
   what's already promised. Repeat back what is decided so the panel
   does not re-litigate it.
5. **Session mode** — quick take, council session, or full council
   (see below). Default: council session.

If the user already gave enough to start, start — do not run a
questionnaire. For "what should we build next?" and other broad
discovery requests, read
[Product checkup](references/product-checkup.md) and use it to find
and prioritize scope and evidence gaps.

## Session Modes

| Mode | Seats | When |
|------|-------|------|
| **Quick take** | 1 advisor | "What would Torres say about this backlog?" — a single named lens |
| **Council session** (default) | 3–5 advisors + designated dissenter | A real build/cut/priority decision that benefits from conflicting lenses |
| **Full council** | All 8 | Major bets — a new product, a pivot, an annual roadmap — expect a long output; offer only when stakes justify it |

## Frames

Name exactly one frame per session and state it in one line:

- **Build or cut** — should this feature or product exist at all?
- **MVP and scope** — the smallest valuable slice, and what is cut.
- **Priority and roadmap** — order competing work against a goal.
- **Flow and journey** — does the end-to-end user journey hold together?
- **Metrics and fit** — what success means, and how fit is evidenced.

If the user gave a plan, backlog, or PRD to critique, quote the claims
being tested before debating them.

## The Bench

Eight advisors, chosen so their lenses collide. Each advisor's full
dossier is the file linked in the table below — load only the seated
advisors' files.

| Advisor | Lens | File |
|---------|------|------|
| **Marty Cagan** | Four risks, empowered discovery vs feature factory | [marty-cagan.md](references/advisors/marty-cagan.md) |
| **Teresa Torres** | Continuous discovery, opportunity solution trees | [teresa-torres.md](references/advisors/teresa-torres.md) |
| **Dan Olsen** | Product-market fit evidence, the Lean Product Playbook | [dan-olsen.md](references/advisors/dan-olsen.md) |
| **Jeff Patton** | User story mapping, backbone and walking skeleton | [jeff-patton.md](references/advisors/jeff-patton.md) |
| **Jake Knapp** | Design sprint, the cheapest test that de-risks | [jake-knapp.md](references/advisors/jake-knapp.md) |
| **Shreyas Doshi** | Product sense, strategy as explicit trade-offs | [shreyas-doshi.md](references/advisors/shreyas-doshi.md) |
| **Christina Wodtke** | OKRs, focus, and navigating to one goal | [christina-wodtke.md](references/advisors/christina-wodtke.md) |
| **Clayton Christensen** | Jobs to be done, demand as progress | [clayton-christensen.md](references/advisors/clayton-christensen.md) |

## Seating the Council

For a council session, seat 3–5 advisors. Default to the smallest
bench that covers the question — three sharp lenses beat five polite
ones.

1. **2–3 whose lens directly fits the decision** (table below).
2. **Always seat at least one designated dissenter** — their brief is
   to argue the plan should be smaller, later, tested first, or not
   built. Say `Dissenter this session: [Name].`
3. Honor explicit requests ("I want Cagan and Torres on this").

| Decision needs | Strong fits | Natural dissenters |
|----------------|-------------|--------------------|
| Should we build this at all? | Cagan, Christensen, Olsen | Wodtke (what dies to fund this?), Knapp (test it in a week first) |
| MVP scope, what to cut | Patton, Olsen, Torres | Cagan (which of the four risks is unaddressed?), Doshi (name the trade-off you're avoiding) |
| Roadmap priority | Wodtke, Doshi, Torres | Patton (where's the backbone?), Christensen (solution-first backlog?) |
| User flow coherence | Patton, Christensen | Knapp (this journey is untested), Cagan (usability risk ignored) |
| Success metrics | Olsen, Wodtke, Torres | Doshi (vanity metric), Cagan (business-viability risk missing) |
| Product-market fit check | Olsen, Torres, Christensen | Knapp (a sprint is not fit evidence), Wodtke (fit for which objective?) |

State the panel and one line per pick: which open question that lens
decides.

## Session Protocol

1. **Load the seated advisors' dossiers** (the files linked in the
   bench table above) — seated advisors only.
2. **Optional live research pass** — see below. Offer it when the
   question is specific enough that documented positions may not cover
   it, or the user wants citations.
3. **Evidence check first** — before opening positions, state what is
   actually evidenced on each of Cagan's four risks (value, usability,
   feasibility, business viability) plus Christensen's job: evidenced,
   assumed, or unknown. The panel must respond to these gaps in their
   positions. A plan whose value risk is pure assumption is not ready
   to synthesize as "build it" — it is ready to synthesize as "test
   it, then decide."
4. **Opening positions** — each advisor states a position in **under
   150 words**: lead with the decision they'd make (build / cut /
   defer / test-first); ground each claim in a public work (cite it)
   or label it inference; name the risk they see that others will
   miss; end with the one fact that would change their mind.
5. **Cross-examination** — each advisor answers **at least two others
   by name**, quoting the claim being answered. A rebuttal must add at
   least one of: a fact, a consequence, or a counterexample. Agreement
   without new substance does not count. Concessions are allowed and
   must be explicit: `Conceded to [Name]: …`. The dissenter must
   challenge the strongest claim, not the weakest. Minimum one full
   round; run a second round only on disagreements that remain live
   after round one.
6. **Synthesis** — the moderator (you, not an advisor) writes:
   agreements, cruxes (each live disagreement in one sentence, who
   holds each side, and **a test that would settle it**), one
   **recommendation** — build, cut, or defer — with a **confidence
   level** (High / Medium / Low) and what evidence would raise it, the
   **MVP slice** (Must / Could / Won't), the **success metrics**, and
   **how this could be wrong** (at least one named failure mode and
   its earliest signal).

## Live Research Pass

When the topic is specific (a market, a platform shift, a current
practice debate) or the user wants sources, go beyond the dossiers:

- **If a deep-research skill is installed** (e.g., `deep-research`):
  use it to find what the seated advisors have actually said or
  written about this topic class — books, essays, interviews,
  podcasts — plus the current state of the debate.
- **If a video-analysis skill is installed** (e.g., `watch-video`):
  pull takes from specific talks/interviews the research surfaces.
- **If a recency skill is installed** (e.g., `last30days`): check for
  recent takes when the topic is fast-moving.
- **Otherwise**: use built-in web search for `[advisor name] +
  [topic]` per seated advisor, preferring primary sources (their own
  books, blogs, newsletters, talks) over roundup articles.

Fold findings into the takes with citations ("In a 2025 post on X,
Torres argued…"). If research contradicts a dossier, trust the
research and note the correction.

## Grounding Rules (non-negotiable)

- **Label the session as simulation** once, at the top: a line like
  *"Simulated council — each take is built from the advisor's published
  frameworks and positions, not their actual review."*
- **No fabricated quotes.** Direct quotation only for lines verifiable
  in the dossier or research pass, with the source named. Otherwise
  paraphrase: "Cagan's four-risks argument in *Inspired* is…"
- **No invented endorsements or condemnations.** An advisor can be
  simulated *applying their framework* to the user's product; never
  state or imply the real person has an opinion about the user's
  specific company.
- **Living advisors get extra care.** Cagan, Torres, Olsen, Patton,
  Knapp, Doshi, and Wodtke are alive and active — their positions
  evolve; prefer the research pass for anything time-sensitive, and
  never simulate them commenting on named competitors or controversies.
  Christensen died in 2020; ground his takes strictly in published
  work and say so when extrapolating.
- **Disagree in substance, not caricature.** Each take must be the
  strongest version of that view applied to this case — no strawmen
  for the synthesis to knock down.
- **Do not average views.** Synthesis is not a vote count. A minority
  view that holds up on the merits can win, and the synthesis must say
  why it won.
- **Hypotheses, not research.** "Users want X" is a hypothesis until
  evidence says otherwise. Label assumed evidence as assumed, and
  every council output must name the cheapest test that would convert
  the riskiest assumption into evidence.
- **No invented metrics.** Never present a target, baseline, or
  benchmark number as fact. Mark numbers the user supplied as theirs;
  mark suggested thresholds as proposals to validate.

## Output Format

Use this order. Scale each section to the stakes. For a critique,
mark each existing backlog item keep / change / cut against it.

```
> Simulated council — each take is built from the advisor's published
> frameworks and positions, not their actual review.

## The question before the council
[1-2 sentence restatement + what's at stake + the frame]

## Seated: [A], [B], [C] ([mode])
[One line on why this bench, including who was seated as dissenter]

## Evidence check
| Question | Status (evidenced / assumed / unknown) | Evidence or gap |
| Job to be done | … | … |
| Value risk | … | … |
| Usability risk | … | … |
| Feasibility risk | … | … |
| Business-viability risk | … | … |

### [Advisor A] — [their lens, 3-5 words]
[Position under 150 words]
**Bottom line:** [build / cut / defer / test-first, one sentence]

### [Advisor B] — …
…

---

## Where the council disagrees
1. **[Conflict]** — [A] says X because [framework]; [B] says Y because
   [framework]. The real trade-off: [underlying tension]. What would
   settle it: [evidence/test].
2. …

## Chair's synthesis
[Recommendation: build / cut / defer, fitted to this user's stage
and constraints, with confidence: High / Medium / Low]
- **MVP slice — Must:** [the thinnest end-to-end slice that tests value]
- **Could:** [next slice, only if the Must shows evidence]
- **Won't (this round):** [explicit cuts, and what would reopen them]
- **Success metrics:** [one outcome metric, 1-3 input metrics, guardrails]
- **Cheapest test first:** [the smallest experiment that converts the
  riskiest assumption into evidence, and its pass signal]
- **Tripwire:** [which advisor's warning to monitor, and the signal]
- **How this could be wrong:** [failure mode + earliest signal]
- **Execute with:** [skill handoffs]
```

Close every output with a one-line next action: who does the cheapest
test, this week, and what result triggers the next council or build.

## Adding a Custom Advisor

Users can extend the bench ("add my own advisor"). Create a dossier
following the structure in
[references/advisor-template.md](references/advisor-template.md) —
the same fields as the built-in advisors (lens, frameworks, documented
positions with sources, signature questions, best-for/blind spots,
voice notes, key works). For non-famous advisors (the user's old PM,
an internal exec), have the user supply the positions; do not invent
them. Save to `.agents/product-advisors/<name>.md` in the user's
project so it persists and never collides with repo updates.

## Anti-Patterns

- **The agreeing council** — five takes that all bless the roadmap.
  Re-seat with a real dissenter.
- **Roadmap as wishlist** — everything is P0, nothing is cut. Scope
  that excludes nothing decides nothing; the synthesis must name a
  Won't list.
- **Solution-first backlog** — features with no job, user, or evidence
  attached. Restate each item as a job before debating order.
- **Metric theater** — vanity counts (downloads, signups) standing in
  for outcomes. Every metric needs a decision it informs.
- **Council for execution work** — the council decides build/cut/order;
  it doesn't write the PRD or ship the feature. Hand off once set.

## Related Skills

- **software-engineer-council**: When the build decision is set —
  architecture, stack, and technical risk
- **brand-council**: When identity, naming, or store creative is the
  open question
- **marketing-council**: When positioning, demand, or launch is the
  open question
- **00-1a-intent**: When the council's MVP slice needs a build-ready PRD
- **deep-research**: For the live research pass, when installed


