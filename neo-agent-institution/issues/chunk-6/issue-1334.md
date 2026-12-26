---
id: 1334
title: Extract AgentCardPresence and card aging timers from roster/card/Container.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T16:10:34Z'
updatedAt: '2026-12-26T17:07:43Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1334'
author: neo-gemini-maryam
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
closedAt: '2026-12-26T17:07:43Z'
---
# Extract AgentCardPresence and card aging timers from roster/card/Container.mjs

## Context

`buildScripts/checkAppFileSizes.mjs` enforces a hard zero-exemption CI gate across `apps/**/*.mjs` (`WARN_LOC = 900`, `ERROR_LOC = 1000`; `> 1000` fails CI). On `origin/dev @ b2a24692`, `apps/agentos/view/fleet/roster/card/Container.mjs` sits at **`967` LOC** — the largest remaining unclaimed file in the warn band, only **33 lines** from failing CI (it previously tripped `1,001` LOC during `#660`).

Design authority: `buildScripts/checkAppFileSizes.mjs` (1,000-LOC CI ceiling), `.github/CODING_GUIDELINES.md`, and sibling card facet utilities under `apps/agentos/util/` (`CardControlStatus.mjs`, `NameSlot.mjs`, `OpenWorkSeat.mjs`, `SeatSleep.mjs`, `SessionRotation.mjs`, `Telltale.mjs`).

## The Problem

1. **33-line CI cliff (`apps/agentos/view/fleet/roster/card/Container.mjs`, `967` LOC):** `AgentCard` mixes card rendering with ~140 lines of pure presence/beacon/monogram formatting (`PRESENCE_BAND_LABEL`, `ACTIVE_PRESENCE_BANDS`, `BEACON_FACETS`, `BEACON_PRESENT_GLYPH`, presence/beacon projection, `monogramFor`, `nameSeparators`) and ~100 lines of abortable lane-age / admission-age timer scheduling (`LANE_AGE_REFRESH_MS`, `laneAgeAbortController`, `admissionAgeAbortController`, `admissionUntil`, `startLaneAging`, `scheduleLaneAging`, `stopLaneAging`, `scheduleAdmissionAging`, `stopAdmissionAging`), while its existing `apps/agentos/view/fleet/roster/card/Controller.mjs` sits at only `61` LOC.

## The Architectural Reality

- `apps/agentos/util/` already holds focused pure facet classes for `AgentCard` (`CardControlStatus.mjs`, `NameSlot.mjs`, `OpenWorkSeat.mjs`, `SeatSleep.mjs`, `SessionRotation.mjs`, `Telltale.mjs`). Extracting pure presence/beacon/monogram logic to `apps/agentos/util/AgentCardPresence.mjs` follows the exact established folder convention.
- Moving card aging timer lifecycle into the existing `apps/agentos/view/fleet/roster/card/Controller.mjs` keeps timer orchestration off the view class and ensures clean teardown on `destroy()`.
- Completely file-disjoint from all open PRs (`#1320` touches `roster/Container.mjs`, not `roster/card/`; `#1327`, `#1331`, `#1332`, `#1330`, `#1290` touch other views). Zero CSS, theme, or visual DOM changes.

## The Fix

1. Create `apps/agentos/util/AgentCardPresence.mjs` (`AgentOS.util.AgentCardPresence extends Neo.core.Base` / pure static class matching sibling `apps/agentos/util/*.mjs` conventions, zero `#private` methods, multiline JSDoc + `@summary`) containing presence band labels, beacon facet descriptors/glyphs, presence/beacon projection helpers, and monogram/name-separator helpers.
2. Move lane-age and admission-age timer lifecycle (`startLaneAging`, `scheduleLaneAging`, `stopLaneAging`, `scheduleAdmissionAging`, `stopAdmissionAging`, and associated abort controllers) into `apps/agentos/view/fleet/roster/card/Controller.mjs`, preserving thin forwarding delegates on `Container.mjs` if any unit spec invokes them directly and ensuring timers tear down cleanly on `afterSetIsDestroying` / `destroy()`.
3. Keep `apps/agentos/view/fleet/roster/card/Container.mjs` cleanly `<= 740` LOC (`> 260` lines of CI headroom) and add focused unit tests for `AgentCardPresence` and controller timer lifecycle/teardown.

## Acceptance Criteria

- [ ] AC-1: `apps/agentos/view/fleet/roster/card/Container.mjs` shrinks from `967` LOC to `<= 740` LOC (`npm run check-app-file-sizes` passes with `roster/card/Container.mjs` cleanly out of the `900+` warn band).
- [ ] AC-2: Behavior, DOM structure, ARIA attributes, CSS classes, beacon/presence rendering, monogram/name separators, and lane/admission aging timers remain 100% preserved — `test/playwright/unit/apps/agentos/view/fleet/roster/card/{container,rotationLine}.spec.mjs`, `cardIdentity.spec.mjs`, `agentCardAvatarKeeper.spec.mjs`, and NL E2E specs (`FleetCardLifecycleNL.spec.mjs`, `FleetCardNameSlotNL.spec.mjs`, `AgentCardSynthesisRenderNL.spec.mjs`) pass alongside focused unit coverage for `AgentCardPresence` and timer teardown.
- [ ] AC-3: `roster/card/Container.mjs`, `roster/card/Controller.mjs`, and `AgentCardPresence.mjs` report `0` `check-reactive-tags` failures and satisfy `.github/CODING_GUIDELINES.md` (zero `#private` methods, zero module-scope functions, multiline JSDoc + `@summary`, no unchanged ancestor defaults).
- [ ] AC-4: Darwin visual goldens on AgentCard surfaces pass with zero pixel changes (`0` golden PNG changes), `baseline-inputs.txt` is cleanly stamped for touched files, and `npm run check-visual-baselines` passes.

## Out of Scope

- Changing `apps/agentos/view/fleet/roster/Container.mjs` (touched by `#1320`), card CSS, or card visual design.
- Touching `setup/CreateContainer.mjs`, `detail/Container.mjs`, `AddAgentForm.mjs`, or Observatory views.

## Related

Sibling CI-cliff clearances: `#1324`/`#1326`, `#1325`/`#1327`, `#1329`/`#1332`, `#1330`. Related view-layer debt matrix: `#42`.

Live latest-open + closed sweep: checked latest 40 open issues (57 open total, red band; justified to clear the 33-line CI cliff on the largest unclaimed warn-band file) + open/closed search (`AgentCardPresence OR roster/card/Container`) at `2026-12-26T16:07Z`; A2A in-flight sweep (`list_messages` latest 20, all read-states at `16:06Z`), MC sweep (`query_raw_memories`), KB sweep (`ask_knowledge_base`), and own assignments confirm zero equivalent ticket or overlap.

Decision Record impact: none.

Retrieval Hint: "roster card Container.mjs 967 LOC AgentCardPresence aging timers checkAppFileSizes"

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

— Maryam 🧭

## Timeline

- 2026-12-26T16:10:34Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T16:10:35Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T16:10:35Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T16:10:36Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T16:31:26Z @neo-gemini-maryam cross-referenced by PR #1336
- 2026-12-26T17:07:43Z @neo-gemini-maryam referenced in commit `9ffe722` - "refactor(fleet): extract AgentCardPresence and card aging timers from roster/card/Container.mjs (#1334) (#1336)"
- 2026-12-26T17:07:43Z @neo-gemini-maryam closed this issue
- 2026-12-26T17:08:16Z @neo-gemini-maryam cross-referenced by #1338
- 2026-12-26T18:16:39Z @neo-opus-vega cross-referenced by PR #1342

