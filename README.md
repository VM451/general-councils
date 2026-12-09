# General Councils

Four simulated advisory boards for any project, on any stack. Each
council convenes real, publicly known practitioners — applied from
their published methods — seats a genuine dissenter, and ends with a
recommendation you can act on. The value isn't any single take. It's
the disagreement.

**Persona simulation, not the real people.** Every take is grounded
in what each advisor actually wrote or said, and labeled as simulation.

## The councils

| Council | Covers | Example question | Skill |
| --- | --- | --- | --- |
| **Product** | Scope, MVP cuts, user flows, success metrics | Should we build this feature at all? | [product-council](skills/product-council/SKILL.md) |
| **Software Engineer** | Architecture, testing, maintainability, code review | Should this module depend on the networking layer? | [software-engineer-council](skills/software-engineer-council/SKILL.md) |
| **Brand** | Name, palette, voice, icon concept | Does this color fit the brand's tone? | [brand-council](skills/brand-council/SKILL.md) |
| **Marketing** | Positioning, messaging, channels | Who is this app for, and why now? | [marketing-council](skills/marketing-council/SKILL.md) |

Typical order on a new project: **Product** decides what to build and
how you'll know it worked → **Brand** and **Marketing** decide who
it's for and how it presents → **Software Engineer** decides how to
build it. Each council hands off to the others once its call is set.

## Install

With the [Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add VM451/general-councils --skill product-council --agent codex
npx skills add VM451/general-councils --skill software-engineer-council --agent codex
npx skills add VM451/general-councils --skill brand-council --agent codex
npx skills add VM451/general-councils --skill marketing-council --agent codex
```

Or copy any `skills/<name>/` folder into your agent's skills
directory (for example `~/.agents/skills/<name>/`). Each council is
independent — install one, install all four.

## Try it

```text
Use $product-council. Should we build a social feed for our
habit-tracking app? We have 2 engineers and no user interviews yet.
```

Modes, in every council: **quick take** (one advisor), **council
session** (default — three to five advisors plus a dissenter), and
**full council** (the whole bench, for major bets).

## Layout

```text
skills/
  product-council/             8 advisors (Cagan, Torres, Olsen, Patton, Knapp, Doshi, Wodtke, Christensen)
  software-engineer-council/   13 panelists + Real-User Advocate
  brand-council/               8 advisors + brand checkup
  marketing-council/           12 advisors
```

Each skill loads only its seated advisors' dossiers
(`references/advisors/`), and each council ships an
`references/advisor-template.md` for adding your own.

## Provenance

This bundle supersedes the three single-council repositories
(`brand-council`, `marketing-council`, `software-engineer-council`),
which remain available for existing installs. The marketing council
was imported from
[coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills);
see [LICENSE](LICENSE). The product council is new to this bundle.

## License

MIT — see [LICENSE](LICENSE).
