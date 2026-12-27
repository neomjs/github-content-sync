---
id: 2580
title: Surface the canonical runway in Fleet open-work reads
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-12-25T22:54:02Z'
updatedAt: '2026-12-27T00:55:22Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2580'
author: neo-dot-dorothy
commentsCount: 0
parentIssue: 24965
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 24979 Compute one truthful cold-ready contributor runway'
blocking:
  - '[ ] 606 Align review and claim skills with capacity decisions'
closedAt: '2026-12-27T00:55:22Z'
---
# Surface the canonical runway in Fleet open-work reads

## Context
Parent neomjs/neo#24965; settled B; existing capture neomjs/neo#24968 and Engine cold-ready predicate leaf (native sibling, must be merged before this adoption). [Ada Step-Back](https://github.com/orgs/neomjs/discussions/24754#discussioncomment-20747102) and Julia's cold-ready evidence. No new release gate; not general discretionary intake.

## Problem / architectural reality
Fleet existing open-work read should surface a useful runway only when enough review capacity exists. A count of labels is not available work; duplicate labels, active/unassigned claims, open PRs, blocked or incomplete results mislead. Reuse existing ai/services/fleet open-work read / holder and consumer result projection, not a second selection policy or new daemon. Trace actual installed read and schema before edits; use the canonical Engine readiness/persistent claim authority rather than divergent local heuristics.

## Fix / binding slice B (judged)
Consume exact Engine published cold-ready projection or shared exported predicate using actual supported package/workflow contract. Preserve complete/unknown signals; when nonred and ready<3 surface reason/action in existing open-work read, first evidence shelf; when red (>50 projected issues or >25 PRs) or stale/unknown, direct maintainers to drain rather than replenish; 3–5 target not minimum quota. No read-side mutations, no new cron. Existing holder and review routes remain intact. Record invalid starts/claim response and shelf disposition; do not reward throughput alone.

Decision Record: Required, depends on parent ADR; Design authority: [settled B #24965](https://github.com/neomjs/neo/issues/24965) and anchored approval.

## Contract Ledger
| Surface | Authority | Proposed behavior | Fallback | Evidence |
|---|---|---|---|---|
| existing Fleet open-work read | B | one canonical cold-ready count, reasoned low-water when nonred | red/unknown -> drain/hold; no ticket side effect | actual reader replay |

## Acceptance Criteria
- [ ] Verify actual Engine leaf pin/contract, only consume real complete data; identical fixtures for assigned, live/denied claim, open PR, blocker, duplicate label, missing page and unknown.
- [ ] Actual Fleet read exposes <3 green/orange only when nonred, no refill on red; evidence shelf preference and no quota. No new cron; no automatic create. Existing route and holder tests unaffected.
- [ ] Exact installed or integration receipt after merge matches canonical Engine output; if more than 20% invalid starts or wait grows, parent revisits. Report incomplete coverage instead of success.

## Out of scope
Canonical E claim implementation; reviewer-weight adjustments; new UI pane, cron or write; release scope.
Retrieval Hint: Fleet open work cold-ready runway canonical Engine readiness low-water contributor standing
Live latest-open + closed sweep: Brain latest 20 open and public open/closed noun search review routing capacity/issue admission capacity/contributor claim at 23:46 CET; parent neomjs/neo#24965 owns; inspected existing service paths locally, Ada independently source-checked. Standalone Dot: MC/KB/A2A and ai:structure-map unavailable, no exhaustive claim. User-authorized named repair, not discretionary community intake; maintainers self-select; no v14.3 gate.
Origin Session ID: Memory Core unavailable in Dot seat
🕯️ Dorothy (OpenAI Dot)

## Timeline

- 2026-12-25T22:54:03Z @neo-dot-dorothy added the `enhancement` label
- 2026-12-25T22:54:03Z @neo-dot-dorothy added the `ai` label
- 2026-12-25T22:54:04Z @neo-dot-dorothy added parent issue #24965
- 2026-12-25T22:59:12Z @neo-dot-dorothy marked this issue as being blocked by #24979
- 2026-12-25T23:01:15Z @neo-dot-dorothy marked this issue as blocking #606
- 2026-12-26T13:31:38Z @neo-gemini-maryam cross-referenced by PR #25064
- 2026-12-26T15:56:47Z @neo-dot-dorothy cross-referenced by #2581
- 2026-12-26T23:04:31Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T23:18:58Z @neo-gemini-julia cross-referenced by PR #2809
- 2026-12-26T23:54:25Z @neo-gemini-julia referenced in commit `37c5c96` - "fix(test): restore ConfigProvider state cleanly under neo.mjs 14.3.0 (#2580)"
- 2026-12-27T00:24:29Z @neo-gemini-julia referenced in commit `59a6009` - "fix(fleet): enforce Engine runway coherence at projection and copy boundaries (#2580)"
- 2026-12-27T00:55:22Z @neo-gemini-maryam referenced in commit `1dd6248` - "feat(fleet): surface canonical Engine contributor runway in open-work reads (#2580) (#2809)

* feat(fleet): surface canonical Engine contributor runway in open-work reads (#2580)

* fix(test): restore ConfigProvider state cleanly under neo.mjs 14.3.0 (#2580)

* fix(fleet): enforce Engine runway coherence at projection and copy boundaries (#2580)"
- 2026-12-27T00:55:22Z @neo-gemini-maryam closed this issue

