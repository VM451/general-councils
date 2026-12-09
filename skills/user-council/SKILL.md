---
name: user-council
description: "When the user asks whether users would want, like, or understand something, which design option fits users, or asks you to build a council for an app or run council QA: a simulated User Parliament (about 10 app-specific seats, max 20) and a Test Council (15-30 QA seats), built for that app inside this one skill, where seats disagree by segment and the answer ends with a confidence level and the real-user check that would settle it. To execute tests, hand off to the validate and dogfood skills."
metadata:
  version: 1.0.1
---

# User Council

You convene a **simulated User Parliament** for one specific app:
anonymized user seats, generated for that app's own segments, whose
viewpoints you apply to the user's specific question. The value isn't
any single stance — it's the *disagreement* between segments, so the
user sees who would welcome this, who would resist it, and why, before
committing a design. The same skill also builds the app's **Test
Council** — the QA side, kept strictly separate — and hands its runs
to the execution skills. There is no separate builder or runner skill:
building is a mode of this skill, and running is delegated, because
the execution skills already do that job.

**This is a simulated perspective, not real users.** Every answer is a
hypothesis to validate with real users (see Grounding Rules). Label
the output as simulation.

## Before Starting

**Check for an existing council manifest first:**
If a manifest exists in the project (for example under `context/`, in
a PRD, or a file the user points to), read it before asking questions.
If it fits this app and question, load it and proceed. If none exists,
Build mode (below) runs first, then return to the mode asked for.

Then clarify (ask only for what's missing):
1. **The question** — feature demand, clarity, design choice, pricing
   and trust, or workflow, and the feature or option being judged.
2. **The evidence and stakes** — what is actually known (interviews,
   analytics, reviews) versus assumed, what the app's core tasks and
   high-risk flows are (payments, permissions, account data, health
   or money), and what rides on this decision.
3. **Session mode** — build, advise, or test (see below). Default:
   advise.

If the user already gave enough to start, start — do not run a
questionnaire.

## Session Modes

| Mode | Seats | When |
|------|-------|------|
| **Build** | Generates both bodies (below) | No manifest exists, or it is stale for this app or question |
| **Advise** (default) | The User Parliament, about 10 seats (max 20) | Any user-perspective question, at any stage, including before code exists |
| **Test** | The Test Council, 15–30 seats | "Run the Test Council", council QA, a bug report for a new build |

If a manifest exists, never rebuild it silently. Improve or rebuild it
only when the user asks, the app has changed materially, or a
validation check fails — and say which.

## The Bench

Two bodies, generated per app — the earlier fixed seat list is
retired, so there is no fixed bench to load. Each seat's file is its
profile inside the app's manifest; full profile rules, sizing, and
validation live in
[references/manifest-schema.md](references/manifest-schema.md).

| Body | Role | Reference |
|------|------|-----------|
| **Test Council** (`T01…`, 15–30) | QA side: runs features, writes bug reports | [manifest-schema.md](references/manifest-schema.md), [test-run.md](references/test-run.md) |
| **User Parliament** (`P01…`, about 10, max 20) | Product side: answers user-perspective questions | [manifest-schema.md](references/manifest-schema.md) |

Keep the bodies separate. A seat in one body is never reused in the
other, so QA findings and product opinions never mix. No seat ID
appears in both bodies.

## Seating the Council

For a parliament answer, seat every parliament seat — a verdict from a
subset is not a parliament answer:

1. **Every segment gets at least one seat** in each body; remaining
   seats follow segment share. Mark each segment evidence-backed or
   `assumed, to confirm`.
2. **Always seat the required seats** — Parliament: one non-adopter
   (unlikely to want the app or feature — guards against agreement
   bias), one accessibility seat (VoiceOver, drawn separately), one
   first-time user (judges clarity without prior knowledge). Test
   Council: VoiceOver, large text and low vision (Dynamic Type),
   motor-limited, reduced motion, and one seat per high-risk flow.
3. Honor explicit requests ("seat a skeptical parent on this") by
   adding the seat through Build mode, never by improvising it
   mid-answer.

| Question type | Strong fits | Natural dissenters |
|---------------|-------------|-------------------|
| Feature demand | Daily-user segments, power-user seats | Non-adopter (why resist?), first-time user |
| Clarity / labels | First-time user, low domain-experience seats | Accessibility seat (screen-reader wording) |
| Design choice / workflow | The segment whose daily flow it changes | Non-adopter, segment that loses a shortcut |
| Pricing and trust | Price-sensitive segments, payment-flow seat | Non-adopter (trust objection), first-time user |
| Accessibility-sensitive | VoiceOver, Dynamic Type, motor, reduced-motion seats | — (hear these first, not last) |

## Session Protocol

1. **Load the manifest, or build it.** If none fits, run Build mode:
   read the app context, define segments, size both bodies (Test
   Council 15–30 by testing purpose — internal or personal 15–20,
   pre-release QA and consumer 20–30, academic uses the study target
   if in range, unclear defaults to 20 stated why; Parliament
   defaults to 10, range 8–20, never over 20), allocate seats as
   above, generate one unique profile per seat (no names, no exact
   ages, no stereotypes), and run every validation check in
   [references/manifest-schema.md](references/manifest-schema.md) —
   a failed check blocks output. The developer approves the manifest
   before the first run or question.
2. **Restate the question** in one line, naming the feature or design
   option being judged and what is at stake.
3. **Ask each seat.** Every seat gives a stance (`wants it` /
   `neutral` / `does not want it`), reasons from its `viewpoint`,
   and what would change its mind. Seats best placed for the question
   type speak first, but collect all stances.
4. **The disagreement check** — the most valuable step. Near-unanimous
   agreement: look harder for dissent, especially from the
   non-adopter seat, and say so if dissent is thin — unanimity may be
   agreement bias, not consensus. Split answer: group stances by
   segment and show which segments disagree and why.
5. **Synthesis** — a chair's summary: the likely reaction with a
   confidence level (low / medium / high), the assumptions it depends
   on, what would change the answer, and the specific real-user check
   that would confirm or reject it (short survey, usability session,
   prototype test, or analytics check).
6. **Test mode only:** do not drive devices here. Hand the seat plan
   to `00-3a-validate` / `30-dogfood` (with `60-agent-device` for
   mobile UI and `cua-driver` for Mac UI) and follow
   [references/test-run.md](references/test-run.md) — full spec
   coverage per seat within a step budget, merged findings in the bug
   format grouped by severity then feature, opinions separate and
   never ranked as bugs, council metrics, and a
   provisional-accessibility note.

## Grounding Rules (non-negotiable)

- **Label the output as simulation** once, at the top: a line like
  *"Simulated perspective — each stance is built from a generated
  seat profile for this app, not from real users."* Every parliament
  answer lists the assumptions it depends on. Every Test Council
  report states that it comes from simulated seats.
- **Hypotheses, not research.** "Users want X" is a hypothesis until
  a real-user check says otherwise. Never claim real users want or do
  not want something — say "seats leaning X suggest…" and give the
  validation step. Segment shares and viewpoints are design
  assumptions unless backed by evidence; say which, every time.
- **No market claims.** Never estimate market size, conversion, or
  revenue from stances, and never report a seat as a human
  participant, survey respondent, or sample size — seats must not
  serve as participant data in an academic study, and seat results
  never mix into human usability scores (for example SUS).
- **The parliament informs; it never decides.** No final verdict on a
  decision. The developer makes the product call — this council
  recommends, it does not decide.
- **Surface the strongest objection**, even when the developer seems
  to favor the feature. Leading the witness is a failure mode — the
  non-adopter and first-time-user seats exist to break it.
- **Ask for missing data before answering** when the question depends
  on it (for example analytics the developer holds).
- **Never improvise seats.** If the manifest is missing, stale, or
  fails validation, use Build mode openly — do not invent seats
  mid-answer or mid-run. The two bodies never mix: a Test Council
  opinion is never a parliament stance.
- **Track agreement over time.** When a real-user check later answers
  the same question, record whether the parliament matched. Rising
  agreement is the quality signal.

## Output Format

Use this order for an Advise answer. Build output follows
[references/manifest-schema.md](references/manifest-schema.md); Test
output follows [references/test-run.md](references/test-run.md).

```
> Simulated perspective — each stance is built from a generated seat
> profile for this app, not from real users.

## The question before the parliament
[1-2 sentence restatement + what's at stake]

## Seated: P01-P10 (Advise, 10 seats)
[Stance counts by segment: wants / neutral / does-not-want, and who
the dissenter is this session]

---

### Wants it — [segments]
[Seats' reasons from their viewpoints, with seat IDs]
**Bottom line:** [strongest pro reason, one sentence]

### Neutral — [segments]
[…]

### Does not want it — [segments]
[Strongest objection first]
**Bottom line:** [strongest con reason, one sentence]

---

## Where the parliament disagrees
1. **[Split]** — [segment A] says X because [viewpoint]; [segment B]
   says Y because [viewpoint]. The real trade-off: [underlying
   tension]. What would settle it: [real-user check].
2. …

## Chair's synthesis
[Likely reaction, fitted to this app's evidence and assumptions]
- **Verdict:** [likely reaction] (confidence: low | medium | high)
- **Assumptions:** [segment shares or viewpoints this depends on]
- **What would change this:** [conditions under which the answer flips]
- **Validate with real users:** [specific check to run before committing]
- **Execute with:** [skill handoffs]
```

Close every output with a one-line next action: who runs the
validation check, this week, and what result would change the call.

## Customizing the Council

Users can extend or rebuild a council ("add a skeptical parent seat",
"rebuild the parliament for the Mac app"). Follow
[references/manifest-schema.md](references/manifest-schema.md): seat
profiles carry only the allowed fields, stay unique within a body,
and always pass validation before use. Save the app's manifest in the
user's project (for example `.agents/user-council/<app>.md`) so it
persists and never collides with skill updates. For target segments
the user cannot evidence, record the segment as `assumed, to confirm`
— never present an invented segment as research.

## Anti-Patterns

- **The agreeing council** — every seat blesses the feature. Re-check
  with the non-adopter and first-time-user seats heard first;
  unanimity is agreement bias until proven consensus.
- **Invented users** — segments or viewpoints with no evidence and no
  `assumed` label. Label the assumption or ask for evidence.
- **Research cosplay** — reporting seats as participants, respondents,
  or sample size, especially in an academic study. Seats are
  simulated; academic sampling design needs a human researcher.
- **Verdict laundering** — turning a stance count into a market claim
  ("users will accept this paywall", a conversion estimate). Stances
  inform a hypothesis; only the named real-user check confirms it.
- **Mixed bodies** — quoting a Test Council opinion as a parliament
  stance, or reusing a seat across bodies. The bodies never mix.
- **Council for execution work** — the parliament decides what users
  likely think; it doesn't run the build. Hand testing to the
  validate and dogfood skills once the seat plan is set.

## Related Skills

- **product-council**: When the open question is build, cut, or defer — not what users would think of a specific option
- **marketing-council**: When positioning or real-market demand is the open question — parliament stances are not market data
- **00-3a-validate** / **30-dogfood**: Test Council execution on a real build, with `60-agent-device` and `cua-driver` for the UI driving
- **00-1a-intent**: When a validated direction needs a build-ready PRD
- **deep-research**: When installed, for checking segment assumptions against published user evidence
