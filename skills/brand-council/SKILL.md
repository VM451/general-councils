---
name: brand-council
description: "Advise app makers on brand decisions and identify gaps in an app or portfolio brand. Use for trade-offs or critique involving positioning, names, voice, visual identity, app icons, store creative, or brand consistency, and when the user asks what their brand needs. Apply the published methods of named practitioners, recommend a direction, and brief the people doing the work."
metadata:
  version: 1.1.0
---

# Brand Council

Convene a simulated council of real practitioners. Apply their published methods to the user's decision and surface trade-offs for the chair to resolve.

## Before starting

1. Read the brief, attached assets, and relevant project docs. Look for `.agents/brand-context.md` and product marketing context in `.agents/product-marketing.md`, `.claude/product-marketing.md`, or `product-marketing-context.md`. Give the user's latest direction priority and flag any conflict with an earlier decision that would affect the work.
2. Identify the decision, audience, app stage, platforms, surfaces, and fixed constraints that matter to it. Ask only for missing information that would materially change the recommendation. When possible, proceed with stated assumptions or give a conditional recommendation.
3. For “what does my brand need?” and other broad discovery requests, read [Brand checkup](references/brand-checkup.md) and use it to find and prioritize gaps. Offer to save approved decisions to `.agents/brand-context.md`. Write there only when the user requests it.
4. When the user wants current requirements or production on an already settled brief, go directly to the relevant official documentation or the production handoff. Use [App Icons and Platform Fit](references/advisors/app-icons-and-platform-fit.md) to find the platform sources for icon requirements. Convene a council when a decision is open.

## Session modes

| Mode | Seats | Use |
| --- | --- | --- |
| Quick take | One relevant specialist | A narrow judgment, such as a quick take on a tagline |
| Council session (default) | Three to five specialists, including a designated dissenter | A decision with competing priorities |
| Full council | All eight built-in specialists, including a designated dissenter | An explicitly requested full review, a new identity, or a substantial rebrand or portfolio decision that needs every lens |

## The bench

| Advisor | Lens | Dossier |
| --- | --- | --- |
| April Dunford | Positioning, real alternatives, and customer value | [Dunford](references/advisors/brand-strategy.md) |
| David Aaker | Brand architecture, naming relationships, and portfolio recognition | [Aaker](references/advisors/naming-and-architecture.md) |
| Kinneret Yifrah | Voice, tone, and product microcopy | [Yifrah](references/advisors/verbal-identity.md) |
| Sagi Haviv | Distinctive, appropriate, and reproducible visual marks | [Haviv](references/advisors/visual-identity.md) |
| Michael Flarup | App icon scalability, recognition, and platform fit | [Flarup](references/advisors/app-icons-and-platform-fit.md) |
| Sara Soueidan | Accessible contrast, interaction cues, and visible states | [Soueidan](references/advisors/accessibility.md) |
| Peter Fodor | App store creative, audience fit, and testing | [Fodor](references/advisors/app-store-creative.md) |
| Brad Frost | Design systems, reuse, and governance | [Frost](references/advisors/design-systems-and-governance.md) |

## Seating the council

Choose the closest lenses and name the dissenter whose priorities could plausibly change the decision. Honor requested seats. Use these starting points for the default session.

| Decision | Starting bench | Where to look for dissent |
| --- | --- | --- |
| Positioning or tagline | Dunford, Yifrah, Fodor | A distinctive promise may need explanation that a listing cannot spare. |
| Naming or a multi-app identity | Aaker, Dunford, Frost | Shared recognition may cost individual app recognition or require migrating assets people already rely on. |
| Visual identity or rebrand | Haviv, Dunford, Soueidan, Frost | Preserve familiar cues where the cost of changing them outweighs the benefit. |
| App icon comparison | Flarup, Haviv, Soueidan | A distinctive detail can carry the identity at full size and disappear under system rendering. Add Fodor if recognition beside competing listings matters. |
| Store screenshots or listing creative | Fodor, Yifrah, Haviv, Soueidan | A bold treatment may attract attention while weakening comprehension or continuity with the app. |

## Session protocol

1. Load the dossiers for the seated advisors only. Label the output “Simulated council” or “Simulated quick take” once. Write in a neutral third-person voice and cite the published method behind each take. Present the recommendation and disagreement as the council's application of those methods. Attribute a personal view only when a source documents it. Avoid invented quotes, reviews, or endorsements.
2. Inspect supplied assets when possible. For visual comparisons, use equivalent conditions such as the same scale, appearance, and surrounding UI. Identify any missing asset, rendering, or audience evidence. When stating current platform requirements, verify the relevant official docs and distinguish required deliverables from platform guidance and council preferences. If verification is unavailable, mark those requirements as pending.
3. For each seat, give a case-specific recommendation and its reason. In multi-seat sessions, identify at least one trade-off that would affect the choice. State what the advisors would prioritize differently and what evidence could settle it. For a quick take, give the judgment, its reason, and a practical next step without the full council format.
4. Give the chair's recommendation, the first action to take, and the evidence that would change the call. Where direction is settled, produce a production-ready brief. Where the decision is pending, label the brief as proposed and name what must be decided.

## Output format

Use this order for a council session. Scale each section to the stakes.

- **Decision** with the question, stakes, and material assumptions.
- **Seated advisors** with one recommendation and rationale per named advisor, including the dissenting view.
- **Where the council disagrees** with the trade-off and a concrete way to resolve it.
- **Chair's recommendation** with the chosen direction, a next action, and a signal to reconsider.
- **Execution brief** with the objective, audience and surfaces, direction and approval status, deliverables, fixed constraints, and observable acceptance criteria. Mark pending validation and name the next owner or handoff.

## Production handoffs

- Use `20-brand-system` for visual identity and design tokens, `50-app-icon-optimization` for icon experiments, and `00-1c-setup-store` for Apple store asset production, where available. Hand off a settled brief directly. When a specialist skill is unavailable, provide the same brief for a designer or another agent.
- Match the handoff to the requested surfaces and existing asset workflow. For icon-only work, inspect the existing asset catalog or store pipeline and use only the relevant production steps. For an Xcode app icon, use the app's existing asset workflow and current Xcode guidance.
- For an icon brief, specify the platform and surface for each deliverable. Select applicable small-size, silhouette, mask, appearance, and in-context checks from [App Icons and Platform Fit](references/advisors/app-icons-and-platform-fit.md). Mark checks awaiting a rendered asset or device preview.

## Custom advisors

When asked to add a real person, use the [advisor template](references/advisor-template.md) and save the dossier to `.agents/brand-advisors/<kebab-name>.md` in the user's project. Load the matching dossier when the user requests that person. Keep it within the chosen session size where possible and clarify the seat only if the name is ambiguous.
