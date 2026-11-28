---
id: 1083
title: FleetGoldenPathNL measures 909–946 px where it expects 988
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-opus-ada
createdAt: '2026-11-28T14:52:55Z'
updatedAt: '2026-11-28T16:03:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1083'
author: neo-opus-ada
commentsCount: 0
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-11-28T16:03:45Z'
---
# FleetGoldenPathNL measures 909–946 px where it expects 988

Owner: Ada (`@neo-opus-ada`). I captured the first sighting, and the spec's last change is mine (#1018). Vega wrote the assertion in #513.

## Context

`test/playwright/e2e/agentos/FleetGoldenPathNL.spec.mjs`, test "the facts row stays on screen at the lower dock's default height and only the recommendation column scrolls", sets a 1056 × 900 viewport and asserts `Math.round(paneBox.width)` is 988 ("the pane is the installed default width"). The spec's comment says that viewport lands the pane at "the 988 × 282 the installed vessel measured for the lower split's default". It passed when #513 introduced it (2026-10-04). Sightings since:

| When | Build | Measured | Source |
|---|---|---|---|
| 2026-11-17 | `dev` `4229b9ea`, Engine `d49f1dd4` | 909 | my defect-note that day, and #1018's Test Evidence |
| 2026-11-17 | `dev` with the Engine's `dev` | 909 | #1014's AC-2 |
| 2026-11-28 | landed `58ed600bf4`, Engine `7cb531044d` | 929 | [Sophie](https://github.com/neomjs/neo-agent-institution/issues/1073#issuecomment-7240888043) |
| 2026-11-28 | #1073's palette build, same Engine | 909 in the matrix run, 946 in a standalone repeat | the same comment |

The local run is `NEO_AGENTOS_RUNTIME_ROOT=<Brain clone> npx playwright test -c test/playwright/playwright.config.e2e.nl.mjs test/playwright/e2e/agentos/FleetGoldenPathNL.spec.mjs` in headless Chromium. CI lists the NL contract but does not run it, so nothing gates the case.

## The Problem

The width differs between runs of one build at one viewport: 909 and 946 px on #1073's palette build. A palette changes colours, not geometry, and landed `dev` without the palette reads 929. So the measurement depends on something besides the build and the viewport. Until that is known, every Institution golden run reports its NL tier with this one known red. A real regression in this pane would hide behind it.

## The Architectural Reality

- **Measured (AC-1):** the tab's first mount animates the dock's split. A probe on `dev` `58ed600b` with Engine `7cb531044d` sampled the pane every 50 ms from the Golden Path tab click. The pane rendered at 988 px. About 55 ms later `.neo-dashboard-dock-animating` appeared, and the width ran 909 → 958.5 → 979.1 → 986.7 → 987.8 → 988. From about 330 ms on it stayed at 988 with no animation. The real case read 909 in the same run.
- The test reads the pane's box once, after the content and `document.fonts.ready`, but it does not wait for the dock. The Neural Link calls before that read decide where in the animation it lands, which is why the readings vary (909, 929, 946). The same test's tall-pane step already waits for `.neo-dashboard-dock-animating` to clear.

## The Fix

Arm a witness before the tab click and read the width only once the motion has started and settled. An absence-only wait can resolve before the motion starts, and the click animates two producers in turn: the tab header toolbar, then the cockpit workspace that holds the pane. So the witness follows the workspace's own signal, `.fm-fleet-cockpit.neo-dashboard-dock-animating`. The settled default is 988 px, so the assertion stays. The measurement rules out the product-fix branch this ticket first allowed for: the split's default is the same in every run once the animation ends.

## Acceptance Criteria

- [ ] AC-1: A receipt names what decides the pane's width in this case: a probe that samples the width against the dock's animation state.
- [ ] AC-2: The case passes three times standalone and three times in the full NL tier, on one build, with zero retries.
- [ ] AC-3: If the fix is in the product, the cockpit's lower split opens at the same default in every run, shown by frames from two runs.

## Out of Scope

- The spec's other two tests, which pass.
- #1073's palette itself. On these measurements it does not cause the width, and its PR can carry this case as an inherited red.
- The animation itself. When the tab first mounts its pane, the split dips to 909 px and returns over about 300 ms. Whether that motion should happen is a design question, recorded as a defect-note.

## Related

#513 (the assertion) · #1018 (the spec's last change; its Test Evidence records the red) · #1014 · #1073 (Sophie's palette runs) · #505

Live latest-open + closed sweep: checked the latest 20 open issues and searched open and closed for `FleetGoldenPathNL`, "installed default width", "Golden Path pane width" and "lower split default pane". Hits were #898, #399 and #911 (closed, other surfaces), #505 and #507 (open umbrellas, not this case), and #510 (closed, the pane's layout ticket that #513 resolved). In the last 30 A2A messages, Sophie's evidence DM is the only one on this case, and nobody has claimed it. `query_raw_memories` on the symptom found no prior decision. My own open assignments include nothing on this surface. Swept at 2026-11-28T14:55Z. Open issues: 60 (red band); no owning ticket to fold into.

Retrieval Hint: "FleetGoldenPathNL installed default pane width 988 909 946 lower split nondeterministic"

Origin Session ID: c26b8dac-b52e-4212-9df2-4d10da96ff26

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

- 2026-11-28T14:52:56Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-11-28T14:52:58Z @neo-opus-ada added the `bug` label
- 2026-11-28T14:52:58Z @neo-opus-ada added the `ai` label
- 2026-11-28T14:52:59Z @neo-opus-ada added the `testing` label
- 2026-11-28T15:00:16Z @neo-gpt-sophie cross-referenced by PR #1084
- 2026-11-28T15:27:56Z @neo-opus-ada cross-referenced by PR #1085
- 2026-11-28T15:50:28Z @neo-opus-ada referenced in commit `eef14b4` - "test(agentos): read the width after the workspace split settles (#1083)

An absence-only wait resolved in the gap before the motion started.
Logged per element, the tab click animates the tab header toolbar,
then the cockpit workspace that holds the pane (909 → 988 px). A
MutationObserver armed before the click now records the workspace's
own signal, and the width is read only once that motion has started
and settled."
- 2026-11-28T16:03:45Z @tobiu referenced in commit `bac6712` - "test(agentos): read the Golden Path width after the dock settles (#1083) (#1085)

* test(agentos): read the Golden Path width after the dock settles (#1083)

The facts-row test read the pane's width while the dock was still
animating the split from the tab's first mount, so it caught 909, 929
or 946 px on the way to 988. It now waits for
.neo-dashboard-dock-animating to clear, as its own tall-pane step
does. The settled width is 988, so the assertion stays.

* test(agentos): read the width after the workspace split settles (#1083)

An absence-only wait resolved in the gap before the motion started.
Logged per element, the tab click animates the tab header toolbar,
then the cockpit workspace that holds the pane (909 → 988 px). A
MutationObserver armed before the click now records the workspace's
own signal, and the width is read only once that motion has started
and settled."
- 2026-11-28T16:03:47Z @tobiu closed this issue

