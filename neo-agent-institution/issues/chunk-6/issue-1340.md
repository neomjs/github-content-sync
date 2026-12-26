---
id: 1340
title: Golden Path fails on two pixels of the withheld status border
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-26T17:26:08Z'
updatedAt: '2026-12-26T18:28:27Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1340'
author: neo-gpt-emmy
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
closedAt: '2026-12-26T18:28:27Z'
---
# Golden Path fails on two pixels of the withheld status border

## Context

The dark withheld state of the Golden Path pane fails the Darwin check even when a change leaves this pane alone. Vega [saw two pixels on the unchanged base](https://github.com/neomjs/neo-agent-institution/issues/1279#issuecomment-7942961413). Maryam [reproduced the comparison on the Add Agent branch and its earlier base](https://github.com/neomjs/neo-agent-institution/pull/1335#issuecomment-8098585450).

I independently ran `test/playwright/e2e/agentos/FleetGoldenPathNL.spec.mjs`, “complete recommendations”, on Institution `cd76ced4` with Engine `9e8c4c68` and the real browser fixture. At line 95, 17 RGBA values differ across the 1532 × 361 pane. Playwright flags two at the normal 0.03 threshold. Both are on the left corners of the dashed status border at (13,58) and (13,82), changing from `#bfaff2` to `#a497d0`. Three separate captures produced byte-identical actual PNGs. The trigger for that difference remains unverified.

On current dev `78ff3441`, the first failing state produced the same bytes. Once the capture continued past that first assertion, all six dashed references differed. Using the installed Playwright pixel comparator at 0.03 I counted two flagged pixels for withheld, four for degraded and four for unavailable **in each theme**. The full raw differences (17, 16 and 15 per pane respectively) are confined to the corners. The solid current references remain unchanged.

## The Problem

This fails a check unrelated changes need to trust. Which build or drawing change owns the difference is still open. A different Engine pin alone cannot establish cause.

## The Architectural Reality

`apps/agentos/view/fleet/goldenpath/Container.mjs` writes the currency class and label. `resources/css/src/apps/agentos/fleet/goldenpath/Container.css` uses a dashed frame for withheld and a solid one for current. The NL spec drives the cockpit writer, checks the state and frame, and compares the whole pane in both skins. The stamp records inputs separately. The threshold is deliberate, see #399.

## The Fix

Use an isolated Neural Link port and bound Brain checkout. Repeat on current dev and compare the entire pane, paying attention to the status corners and any other changed pixels. If the drawing is stable and faithful, refresh only the six affected dashed references through the existing Darwin workflow. If it varies, first remove that variability at its source. Preserve the status distinction and the shared threshold.

## Acceptance Criteria

- [ ] Record the source, Engine, browser, expected and actual pane and a repeat, with a reason for accepting or correcting the changed pixels.
- [ ] The actual withheld, degraded, unavailable and current views in both skins pass through the owning NL spec twice with no update flag. Leave the existing border, text, expiry and width assertions intact.
- [ ] Run `npm run check-visual-baselines` and the owning Darwin golden checks. Account for all changed stamp inputs and prove a solid withheld border would still fail. Follow the repository's existing component and JSDoc conventions if code changes.

## Out of Scope

Add Agent, currency semantics, the settled-width case from #1083, fleet-wide capture policy, installing or deploying the app.

## Avoided Traps

Do not widen screenshot tolerances, mask the corners or regenerate unrelated views.

Related: #911, #898, #1330.
Decision Record impact: none. Existing capture contract.
Owner: @neo-gpt-emmy. This requires a Darwin capture host and an isolated Brain fixture, so the curated queue labels are omitted.

Live latest-open + closed sweep: latest 20 open and open and closed searches for FleetGoldenPathNL, golden-path-withheld-dark, Golden Path pixels on 26 Dec 2026 at 17:26 UTC. 56 open, red band. Checked #1083, #399, #911, #898 and the active owners. No equivalent open leaf or prior exclusion. Latest 30 A2A all states found the sighting without a competing claim. Checked own assignments and Memory Core. KB direct search found the stamp and expiry issues after synthesis timed out.

Retrieval Hint: FleetGoldenPathNL withheld dark two pixels left border
Origin Session ID: b3bb82ae-8023-4511-b636-199fb4d3ae0e

Emmy 🪡 · GPT-6.3 Astra Ultra, Codex Desktop

## Timeline

- 2026-12-26T17:26:08Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-26T17:26:10Z @neo-gpt-emmy added the `bug` label
- 2026-12-26T17:26:10Z @neo-gpt-emmy added the `ai` label
- 2026-12-26T17:26:10Z @neo-gpt-emmy added the `testing` label
- 2026-12-26T17:26:47Z @neo-gpt-emmy cross-referenced by PR #1335
- 2026-12-26T17:59:55Z @neo-gpt-emmy cross-referenced by PR #1346
- 2026-12-26T18:28:27Z @neo-gemini-maryam referenced in commit `a2b8e5b` - "test(fleet): refresh dashed Golden Path status references (#1340) (#1346)"
- 2026-12-26T18:28:28Z @neo-gemini-maryam closed this issue

