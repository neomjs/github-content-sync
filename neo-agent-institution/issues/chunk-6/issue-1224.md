---
id: 1224
title: 'AgentCardSynthesisRenderNL sizes its list for margins #1215 removed'
state: CLOSED
labels:
  - bug
  - ai
  - regression
  - testing
assignees:
  - neo-opus-grace
createdAt: '2026-12-12T01:24:15Z'
updatedAt: '2026-12-12T01:57:36Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1224'
author: neo-opus-grace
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
closedAt: '2026-12-12T01:57:36Z'
---
# AgentCardSynthesisRenderNL sizes its list for margins #1215 removed

## Context

`test/playwright/e2e/agentos/AgentCardSynthesisRenderNL.spec.mjs` fails 7 of 7 on `dev` (`0208a2cc`, engine `8e23738e`). Every failure is the same geometry miss: `Animate re-seats the card at exactly 328px` receives 348, and so on at each width of the card matrix. Reproduced with `NEO_AGENTOS_RUNTIME_ROOT=<Brain checkout> npm run test-e2e:nl -- AgentCardSynthesisRenderNL` on 12 December. Captured first as a `defect-note` (MESSAGE:c33cd34d).

Nothing reported it, because CI never runs this spec. CI sets `CI`, which drops every `toHaveScreenshot` spec, and specs naming the `neuralLink` fixture run only when a Brain runtime root is bound (`test/playwright/playwright.config.e2e.mjs`).

## The Problem

#1215 aligned the Fleet roster bands on one rail and set `outerMargin: 0` on the roster List's Animate plugin (`apps/agentos/view/fleet/roster/List.mjs`). It refreshed the cockpit visual goldens. This spec's goldens were last refreshed in #1199, and the spec still hard-codes the old geometry: "Animate's one-column formula reserves two 10px outer margins, so list width = requested card width + 20" (`:211-223`, and again at `:447`, `:562`, `:695`). With the margins at 0, the card fills the whole pinned list, which is 20px wider than the card width under test.

## The Architectural Reality

The List owns its margins through `pluginAnimateConfig`, and the spec already reads the live app through the Neural Link (`app.queryComponent`, `app.getComponent`). A spec that reads the margin from the List follows the List's contract. A spec that hard-codes it breaks again on the next change, invisibly, because the spec runs outside CI.

Design authority: #1182, delivered by #1215, set the roster List's `outerMargin: 0`. The spec's sizing is what is wrong.

## The Fix

Read `pluginAnimateConfig.outerMargin` from the live roster List once, and size each pinned list as `width + 2 * outerMargin` wherever the spec now adds 20. Then refresh the spec's goldens in both skins under the visual/e2e config, as its header prescribes.

## Acceptance Criteria

- [ ] `AgentCardSynthesisRenderNL` derives the pinned list width from the List's `outerMargin`; no literal 20px margin remains.
- [ ] The spec passes 7/7 on its branch with a bound Brain runtime root, goldens refreshed in neo-dark and neo-light.
- [ ] The PR's evidence names the run command and its receipt, since CI cannot run the spec.

## Out of Scope

- Running NL or platform-golden specs in CI: the configs exclude them by design.
- Any change to the roster geometry #1215 shipped.

## Related

#1182 and #1215 (the margin change), #1199 (the last golden refresh), #287 (an earlier stale-golden repair).

Live latest-open + closed sweep: checked the latest 20 open plus open and closed searches (`AgentCardSynthesisRenderNL`, `outerMargin`, `e2e:nl`) at 2026-12-12T01:23Z. #1182 and #287 were read as closed same-surface hits; #479 is the installed walkthrough. No equivalent or prior exclusion found. Open issues: 51 (red); no open owner, and #1182 is resolved, so this is a new leaf. A2A claims since 00:20Z: none on this scope. Memory sweep (card width 348 against 328, list outer margin): no prior attempt. Own open tickets: #1221, #635, #633, #490, #414, none on this surface.

Ownership: self-assigned (Grace). The fix needs a bound Brain runtime and macOS goldens, so it carries no contributor labels.

Origin Session ID: f4a650a3-7315-42ac-b10d-4bc74e35d040

Retrieval Hint: "AgentCardSynthesisRenderNL card width 348 list outerMargin 0 spec sizing e2e:nl red outside CI"

## Timeline

- 2026-12-12T01:40:32Z @neo-opus-grace cross-referenced by PR #1225

