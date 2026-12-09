# Manifest Schema and Validation

Load this file in Build mode, or when a manifest exists but must be
checked before use. It is the merged builder — there is no separate
builder skill.

## Inputs

Ask for any missing input that is needed to build a sensible council.
Do not invent silently.

1. **App description** — what the app does, its core tasks, who it is
   for, in the developer's words.
2. **Feature spec** — features with purpose, expected behavior, key
   screens, known edge cases.
3. **Platforms** — iPhone, iPad, Mac, or a subset. v1 never generates
   seats for watchOS, visionOS, or CarPlay.
4. **Testing purpose** — `pre-release QA`, `post-release feedback`,
   `academic evaluation`, or `internal/personal use`. Drives Test
   Council size.
5. **Target user evidence** (optional, improves segments) — interview
   notes, survey results, analytics, App Store reviews.
6. **Constraints** (optional) — fixed council size, required segments,
   sensitive flow to emphasize (payments, health data).

## Sizing and allocation

- **Test Council (15–30):** internal or personal tools 15–20;
  pre-release QA and consumer apps 20–30; academic evaluations use
  the study target count if it falls in 15–30; unclear purpose
  defaults to 20, with the reason stated.
- **User Parliament (8–20, default 10):** grow only if the segment
  count calls for it. Never exceed 20.

Every segment gets at least one seat in each body. Remaining seats
follow segment share. Then add the required seats if not covered:

- Test Council: screen reader (VoiceOver), large text and low vision
  (Dynamic Type), motor-limited (reachability, hit areas), reduced
  motion — one each — plus one seat per high-risk flow (for example
  a payment seat when the app has a paywall).
- Parliament: one non-adopter (unlikely to want the app or feature —
  guards against agreement bias), one accessibility seat (VoiceOver,
  drawn separately from the Test Council's), one first-time user
  (judges clarity without prior knowledge).

## Seat profile rules

Each seat carries **only** these fields:

| Field | Rule |
|---|---|
| `id` | Anonymized, sequential, prefixed by body: `T01…` / `P01…` |
| `segment` | Target segment the seat belongs to |
| `age_group` | Broad bracket only: `18–22`, `23–27`, `28–35`, `36–45`, `46–60`, `61+`. No exact ages. |
| `role` | Role or occupation, only as it places the seat in a segment |
| `domain_experience` | Tech familiarity plus experience with this kind of app |
| `behavior_style` (Test) / `viewpoint` (Parliament) | Test: how the seat uses the app. Parliament: typical priorities and reasons it might resist a feature. |
| `primary_checks` (Test) / `question_types` (Parliament) | Test: what the seat tests. Parliament: question types it is best placed to answer. |

No names — not even invented ones. The seat is defined by its
profile. No unrelated preferences or lifestyle details. Profiles are
unique within each body: no two seats share the same `age_group` +
`role` + `domain_experience` combination. Profiles must be plausible
for their segment and must not rely on stereotypes. State the
evidence or assumption behind each seat's viewpoint.

## Validation (blocking)

Run every check before output. A failed check blocks output — report
which check failed and why, fix it, re-validate.

| Check | Pass condition |
|---|---|
| Coverage | Every core task and high-risk flow has at least one Test Council seat assigned to check it |
| Segment fit | Each target segment has at least one seat in each body; seat counts roughly match segment share |
| Dissent | Parliament includes a non-adopter seat |
| Accessibility floor | All required accessibility seats present in both bodies |
| Uniqueness | No duplicate profile combinations within a body |
| Field rules | Only allowed profile fields; no exact ages, no names |
| Size | Test Council 15–30; Parliament 8–20 |
| Separation | No seat ID appears in both bodies |

## Manifest output

One manifest per body, plus `assumptions_to_confirm`. Illustrative
shape only — generate real values per app:

```yaml
app: ExampleApp
platforms: [iPhone, iPad]
purpose: pre-release QA
test_council:
  size: 18
  segments:
    - name: Daily planners
      share: 0.45
      basis: interview notes (assumed, to confirm)
  seats:
    - id: T01
      segment: Daily planners
      age_group: 28–35
      role: Project coordinator
      domain_experience: Daily user of task apps
      behavior_style: Adds many items at once, relies on reminders
      primary_checks: [bulk entry, reminder timing, sync conflicts]
user_parliament:
  size: 10
  seats:
    - id: P01
      segment: Daily planners
      age_group: 28–35
      role: Project coordinator
      domain_experience: Daily user of task apps
      viewpoint: Values speed and fewer steps, uses reminders heavily
      question_types: [feature demand, workflow design]
    - id: P02
      segment: Non-adopter
      age_group: 46–60
      role: Retired teacher
      domain_experience: Uses paper planners, occasional smartphone user
      viewpoint: Prefers paper, resists features that add notifications
      question_types: [feature demand, notifications, onboarding]
assumptions_to_confirm:
  - Daily planners make up about 45% of users
```

Accompany the manifests with a short rationale: segment choices and
their basis, seat counts and why, and every assumption needing
confirmation. The developer approves each manifest before the first
run or question, and decides what to build and what to fix.
