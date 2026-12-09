# Test Council Run

Load this file in Test mode. This is the merged runner rules —
execution itself belongs to the existing `00-3a-validate` and
`30-dogfood` skills (with `60-agent-device` for mobile UI and
`cua-driver` for Mac UI), which this skill hands a seat plan to.
There is no separate runner skill to load.

## Inputs

1. **Test Council manifest** — seats, segments, `primary_checks` per
   seat. If none exists, or it fails validation in
   [manifest-schema.md](manifest-schema.md), stop and use Build mode.
2. **Feature spec** — features, expected behavior, key screens, edge
   cases, high-risk flows.
3. **Build under test** — identifier, platforms (subset of iPhone,
   iPad, Mac), OS versions, device models.

## Execution rules

- **Triggers:** new build uploaded, scheduled run (for example
  nightly), or manual run.
- **Platforms:** iOS and iPadOS simulators on a CI runner, plus a
  macOS runner for Mac builds — iOS simulators cannot run Mac apps.
  Run only on the manifest's platforms.
- **Coverage:** every spec feature is visited at least once per seat,
  plus exploration beyond the spec within a set step budget. Each
  seat sticks to its `behavior_style` and emphasizes its
  `primary_checks`. Primary checks guide attention; they never excuse
  skipping spec coverage.
- **Stop conditions:** step budget reached; crash (record it, restart
  clean, continue); unreachable feature (record as a blocker finding,
  continue).
- **Credentials:** test accounts only, from the CI secret store.
  Never real user credentials, never secrets in reports or logs.
- Accessibility seats run with their assistive settings on
  (VoiceOver, large text and Dynamic Type, reduced motion, motor
  constraints). Their findings stay **provisional** until confirmed
  on real assistive technology.

Parliament opinions are out of scope here. Use only Test Council
seats (`T…`). Product and perspective questions go to Advise mode.

## Bug report format

One report per finding, with exactly these fields:

| Field | Rule |
|---|---|
| `ID` | Stable fingerprint of screen + step sequence + symptom |
| `Title` | One line |
| `Severity` | `Blocker` / `Major` / `Minor` / `Cosmetic` (rules below) |
| `Type` | `Functional` / `Crash` / `Performance` / `Layout` / `Accessibility` / `Copy` / `Opinion` |
| `Seats` | T-seat IDs that reproduced it, plus the count |
| `Build` | Build identifier, platform, OS version, device model |
| `Steps to reproduce` | Numbered, minimal |
| `Expected` | What the spec or a reasonable user expects |
| `Actual` | What happened |
| `Evidence` | Screenshot, recording, or log excerpt |
| `Reproduced` | Once, or on re-run |

Opinion findings are marked `Opinion` and never ranked as bugs.

## Severity rules

- **Blocker:** crash, data loss, or a core feature cannot be
  completed.
- **Major:** a feature works only with a workaround, or a payment or
  permission flow misleads the user.
- **Minor:** a feature works but is confusing or inconsistent.
- **Cosmetic:** visual or copy issues that do not affect use.

## Duplicates and re-runs

- Findings with the same ID merge into one report.
- The merged report keeps the count of seats and runs that hit it.
- A bug that reappears after being marked fixed reopens, recording
  the build where it returned.

## Output

One report grouped by **severity, then feature**:

1. Header: app, build, platforms, OS and devices, date, manifest
   reference, and the simulated-seats label.
2. Findings in the bug format above, merged and severity-grouped.
   Opinions in a separate, unranked list.
3. Blockers from unreachable features and crashes, with restart notes.
4. Metrics:
   - Per seat: task completion rate, steps per scenario, error
     count, crash count.
   - Council: share of spec features covered, share of findings
     reproduced, duplicate rate after merge, seat coverage of target
     segments.
5. Provisional-accessibility note: which accessibility findings
   still need real-AT confirmation before a fix can close.

Targets to track against: developer-confirmed reproducible share
above 80%, build-upload-to-report under 60 minutes. Seat results
never mix into human usability scores (for example SUS) from real
participants. The developer decides what to fix; the council
recommends, it does not decide.
