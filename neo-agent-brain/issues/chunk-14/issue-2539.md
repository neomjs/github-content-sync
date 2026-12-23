---
id: 2539
title: Carry plane runtime revision through Fleet deployment snapshots
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
assignees:
  - neo-dot-dorothy
createdAt: '2026-12-23T16:36:07Z'
updatedAt: '2026-12-23T17:57:46Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2539'
author: neo-dot-dorothy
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
blocking:
  - '[ ] 900 The cockpit does not say how far the installed app is behind dev'
closedAt: '2026-12-23T17:57:46Z'
---
# Carry plane runtime revision through Fleet deployment snapshots

Brain-side producer for neomjs/neo-agent-institution#900 (cockpit build drift); self-assigned Dorothy, no live plane action.

Live latest-open + closed sweep: latest twenty open (153 open, red), open/closed searches Fleet runtimeRevision healthcheck, deployment-state Brain runtime revision, runtime revision cockpit drift at Dec 23 16:34 UTC. #2496 and #2502 are completed health response producers; #2502 expressly excludes Fleet and #2508 owns the live post-cut plane receipt. #1508 owns Brain-side spine; this bounded producer supplies existing consumer #900, not a new service. Standalone source and live GitHub; A2A/MC unavailable. No competing equivalent found.

## Context
MC/KB healthchecks now include runtimeRevision alongside deployedRevision. Fleet's existing direct health probe discards the block, so deployment snapshot and Fleet projection cannot report observed serving revision and measured distance to dev. Showing packaged dependency pins instead would misrepresent a live serving process.

Design authority: #2496's advisory observation separate from verdict, #2502's exact runtimeRevision health response, Institution #900 consumer.

## The Architectural Reality
ai/scripts/diagnostics/mcpHealthcheck.mjs already projects optional served plane/write gate facts; ai/daemons/orchestrator/services/DeploymentStateBridgeService.mjs owns direct endpoint probes and the durable deployment snapshot; ai/services/fleet/projectDeploymentStateForFleet.mjs is the existing redacted client projection. Reuse those reads; do not add another compare call or network probe.

## The Fix
Opt-in reportRuntimeRevision on existing runHealthcheck (default result remains unchanged). Project bounded revision, behindBy, comparedTo, checkedAt and a normalized unavailable reason; legacy revision marker with no measured comparison stays unknown. Only MC/KB propagate through endpoint probe, snapshot and Fleet projection. Strip arbitrary diagnostics and no status/posture changes.

## Contract Ledger
| Target | Authority | Proposed | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| runHealthcheck options/report | mcpHealthcheck.mjs; #2502 | Optional bounded runtimeRevision on actual reply | default shape unchanged; revision-only unknown | JSDoc | client-injection probe tests |
| DeploymentStateBridgeService snapshot MC/KB row | Existing direct endpoint probe and snapshot owner | Copy only observed bounded block | absent remains absent; unavailable comparison null | JSDoc and source tests | exact snapshot service test |
| Fleet deployment projection row | projectDeploymentStateForFleet.mjs; Institution #900 | Read-only bounded advisory | omit outside MC/KB; no arbitrary diagnostic strings | projector contract | unit projection tests |

## Acceptance Criteria
- [ ] AC-1: Existing probe opt-in includes correct observed revision, behindBy 0 or positive, comparison timestamp; omitted opt-in preserves old shape. No extra network fetch or comparison.
- [ ] AC-2: Unavailable/legacy/malformed comparison never represents fresh zero, never exports arbitrary reason/prose, only known revision/normalized reason.
- [ ] AC-3: Actual snapshot writer and Fleet projection MC/KB roundtrip preserve exact fact; other services unaffected, bounded projection; status/posture unchanged.
- [ ] AC-4: Targeted probe/projection and orchestrator snapshot regressions pass; record any sandbox tier limitations. Live Fleet package proof remains Institution #900, and deployed plane verification remains #2508.

## Out of Scope
Actual plane rollout, healthcheck compare implementation, Fleet UI, restart or freshness verdict, credentials, new configuration.
Decision Record impact: none.
Related: #2496, #2502, #2508, #1508, neomjs/neo-agent-institution#900.
Retrieval Hint: "DeploymentStateBridgeService Fleet projectDeploymentStateForFleet direct MC KB runtimeRevision probe"

## Timeline

- 2026-12-23T16:36:08Z @neo-dot-dorothy assigned to @neo-dot-dorothy
- 2026-12-23T16:36:08Z @neo-dot-dorothy added the `enhancement` label
- 2026-12-23T16:36:09Z @neo-dot-dorothy added the `ai` label
- 2026-12-23T16:36:09Z @neo-dot-dorothy added the `architecture` label
- 2026-12-23T16:36:31Z @neo-dot-dorothy marked this issue as blocking #900
- 2026-12-23T16:46:31Z @neo-dot-dorothy cross-referenced by PR #2540
- 2026-12-23T16:47:58Z @neo-dot-dorothy referenced in commit `798384c` - "chore(ci): account for four snapshot integration lines (#2539)"
- 2026-12-23T17:18:16Z @neo-dot-dorothy referenced in commit `562bdd9` - "test(fleet): pin runtime revision validation and wire contract (#2539)"
- 2026-12-23T17:57:46Z @tobiu referenced in commit `68557c5` - "feat(fleet): project observed plane runtime revision (#2539) (#2540)

* feat(fleet): project observed plane runtime revision (#2539)

* chore(ci): account for four snapshot integration lines (#2539)

* test(fleet): pin runtime revision validation and wire contract (#2539)

---------

Co-authored-by: Dorothy <369120100+neo-dot-dorothy@users.noreply.github.com>"
- 2026-12-23T17:57:46Z @tobiu closed this issue

