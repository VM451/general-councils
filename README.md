<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="General Councils: four simulated boards — product, software, brand, marketing — that argue your decision before you commit, with one dissenter seated in every session">
</p>

Four agent skills for any project, on any stack. Each council convenes
real, publicly known practitioners — applied from their published
methods — seats a genuine dissenter, and ends with a recommendation
you can act on.

**Persona simulation, not the real people.** Every take is grounded
in what each advisor actually wrote or said, and labeled as simulation.

## See one deliberate

Real output from the [software-engineer-council](skills/software-engineer-council/SKILL.md),
quick-take mode, trimmed. Asked: *"SwiftData or GRDB for my
offline-first workout app?"*

> *Simulated council — built from the panelist's published frameworks,
> not their actual review.*
>
> **Martin Kleppmann:** Use GRDB. Your data is relational — workouts,
> sets, records — and your hardest problems will be migrations across
> app versions you can't force-upgrade, plus queries like "heaviest
> squat this month." *Inference, based on Designing Data-Intensive
> Applications:* pick the store whose guarantees you can state. The
> risk others miss: sync. Neither choice syncs, so keep the
> persistence boundary narrow now.
>
> **Bottom line:** GRDB for the store, behind a boundary sync can replace.

A full session seats three to five such lenses, runs them through
cross-examination, and ends with a confidence-rated recommendation.

## The four councils

| Council | Covers | Example question | Seats |
| --- | --- | --- | --- |
| [Product](skills/product-council/SKILL.md) | Scope, MVP cuts, user flows, success metrics | Should we build this feature at all? | 8 |
| [Software Engineer](skills/software-engineer-council/SKILL.md) | Architecture, testing, maintainability, code review | Should this module depend on the networking layer? | 13 + advocate |
| [Brand](skills/brand-council/SKILL.md) | Name, palette, voice, icon concept | Does this color fit the brand's tone? | 8 |
| [Marketing](skills/marketing-council/SKILL.md) | Positioning, messaging, channels | Who is this app for, and why now? | 12 |

On a new project the order is usually: **Product** decides what to
build and how you'll know it worked, **Brand** and **Marketing**
decide who it's for and how it presents, and **Software Engineer**
decides how to build it. Each council hands off to the others once
its call is set.

## How a session runs

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="Five stages of a council session: Ask your decision with evidence, Seat three to five advisors including a dissenter, Takes grounded in published work, Clash where the dissenter attacks the strongest claim, Decide with a call, confidence, and next handoff">
</p>

- **A dissenter is always seated.** A council that agrees is a mirror,
  not a board.
- **Takes are grounded, not quote soup.** Each advisor applies their
  own frameworks to your specifics — never generic advice with a name
  attached, never fabricated quotes.
- **The council decides; it doesn't execute.** The synthesis hands
  off to execution skills once direction is set.

## Install and try it

With the [Skills CLI](https://github.com/vercel-labs/skills), install
the product council first — it's the usual entry point:

```sh
npx skills add VM451/general-councils --skill product-council --agent codex
```

Then start with this prompt:

```text
Use $product-council. Should we build a social feed for our
habit-tracking app? We have 2 engineers and no user interviews yet.
```

Add the rest the same way — each council is independent:

```sh
npx skills add VM451/general-councils --skill software-engineer-council --agent codex
npx skills add VM451/general-councils --skill brand-council --agent codex
npx skills add VM451/general-councils --skill marketing-council --agent codex
```

Or copy any `skills/<name>/` folder into your agent's skills
directory (for example `~/.agents/skills/<name>/`).

Modes, in every council: **quick take** (one advisor for a narrow
question), **council session** (the default — three to five advisors
plus a dissenter), and **full council** (the whole bench, for major
bets).

## Extend the bench

Each council ships an advisor template (for example
[product-council's](skills/product-council/references/advisor-template.md)).
Add a real practitioner — or your own lead user — and save custom
dossiers in your project (`.agents/product-advisors/`, and the
matching folder per council) so they survive updates. When you name
them, the council seats them like any bench advisor.

## Provenance

This bundle supersedes the three single-council repositories
(`brand-council`, `marketing-council`, `software-engineer-council`),
which remain available for existing installs. The marketing council
was imported from
[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills);
see [LICENSE](LICENSE). The product council is new to this bundle.

## License

MIT — see [LICENSE](LICENSE).

