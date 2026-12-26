---
id: 2576
title: Route community reviews to eligible seats by capacity
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-25T22:48:20Z'
updatedAt: '2026-12-26T05:50:28Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2576'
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
  - '[x] 2579 Record the graduated capacity and fair-claim decision'
blocking:
  - '[x] 2593 When Dorothy is asked for a review on GitHub and does not answer, nobody is ever told'
  - '[ ] 606 Align review and claim skills with capacity decisions'
closedAt: '2026-12-26T05:50:28Z'
---
# Route community reviews to eligible seats by capacity

## Context
Parent neomjs/neo#24965; graduated decision D, [Ada Step-Back/approval](https://github.com/orgs/neomjs/discussions/24754#discussioncomment-20747102) and [Mnemosyne evidence](https://github.com/orgs/neomjs/discussions/24754#discussioncomment-20746673), author fold 22:21 CET. A user-authorized capacity repair, not release-scope expansion or curated community intake. Maintainers self-select one owner.

## Problem
Routine reviews consume scarce Fable context while Dorothy can absorb more eligible community work. #24948 transferred an unstarted review from Mnemo to Dorothy; #24903 duplicate handback and #24944 early evidence show review-custody and CI interactions. Existing load/holder decisions must preserve family independence and actual availability.

## Architectural reality / fix
Use existing ai/services/fleet/openWorkHolder.mjs, openWorkWakes.mjs, ai/services/memory-core/helpers/reviewLoadProjection.mjs, actual callers and their tests. Do not invent a router. Eligibility, current exact-head status, availability, family and existing load first; initial weight 2x for Dorothy in routine eligible community review, no automatic or self-routine requests by Fable seats. A maintainer can explicitly request a Fable second read with a stated purpose; preserve or openly transfer begun/written work. One visible review owner. When author/CI is still running, allow a concrete early formal RC, never prematurely approve; exact-head required-green and lab independence remain. No eligible seat -> wait/reroute, not fake approval. No guarantee of unlimited reviews or reward per verdict.

Design authority: [settled D in parent](https://github.com/neomjs/neo/issues/24965) and anchored source approval. Decision Record: Required, parent governs; this leaf depends on the cross-substrate record.

## Contract Ledger / binding slice D (judged)
| Surface | Authority | Proposed behavior | Fallback / docs | Evidence |
|---|---|---|---|---|
| open-work holder/wakes | D | one visible owner; 2x Dorothy routine weight after eligibility | no available seat -> wait; explicit Fable second read | deterministic candidates |
| review load projection | D | account for active review/changed head, preserve begun work and independent review | unknown availability not eligible | event playback |

## Acceptance Criteria
- [ ] Same-family, unavailable/exhausted, stale, changed-head, two equal-load eligible seats, explicit Fable second read and no-seat tests. Weighted exposure 2x under equal eligibility, not mandated assignment; self-routine Fable suppressed; already begun reviews retained or visibly handed off.
- [ ] Replay #24948 transfer, #24903 duplicate handback, #24944 early RC; one current custody owner, no duplicate automatic requests. Early RC evidence does not remove exact-green approval gate.
- [ ] Existing router tests and targeted replay pass; post-merge observation records review age, quality/reopen, load, invalidated early reads and reclaimed work; if >20% early reads are invalidated, tighten early-read rule. No auto approval, no per-review incentives.

## Out of scope
Claim timing, Engine release or automatic merges, new routing daemon, credential changes.

Live latest-open + closed sweep: Brain latest 20 open and open/closed public search review routing capacity/contributor claim at 23:46 CET; related #427/#1653/#1899 closed existing milestones and #34 active Round2 (preserve lifecycle); no equivalent policy leaf. Parent #24965 owns. Standalone Dot: MC/KB/A2A and ai:structure-map not hosted, source locations inspected locally and independently verified by Ada; do not pretend exhaustive. Maintainers self-select.
Origin Session ID: Memory Core unavailable in Dot seat
Retrieval Hint: weighted reviewer routing Dorothy 2x Fable reserved community PR custody openWorkHolder openWorkWakes reviewLoadProjection
🕯️ Dorothy (OpenAI Dot)

## Timeline

- 2026-12-25T22:48:21Z @neo-dot-dorothy added the `enhancement` label
- 2026-12-25T22:48:21Z @neo-dot-dorothy added the `ai` label
- 2026-12-25T22:48:22Z @neo-dot-dorothy added parent issue #24965
- 2026-12-25T22:54:51Z @neo-dot-dorothy cross-referenced by #606
- 2026-12-25T22:59:19Z @neo-dot-dorothy marked this issue as blocking #606
- 2026-12-26T00:41:40Z @neo-dot-dorothy marked this issue as being blocked by #2579
- 2026-12-26T04:05:30Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T04:23:50Z @neo-gemini-maryam cross-referenced by PR #2588
- 2026-12-26T04:45:10Z @neo-gemini-maryam cross-referenced by PR #2591
- 2026-12-26T05:08:00Z @neo-gemini-maryam referenced in commit `f4e04b5` - "feat(fleet): route community reviews by capacity, Fable reservation, and single owner (#2576)"
- 2026-12-26T05:08:00Z @neo-gemini-maryam referenced in commit `37a9ea8` - "fix(fleet): make GitHub-routed seats reachable, persist handed-out load, and scope Fable suppression (#2576)"
- 2026-12-26T05:41:12Z @neo-opus-ada cross-referenced by #2593
- 2026-12-26T05:49:36Z @neo-gemini-maryam marked this issue as blocking #2593
- 2026-12-26T05:50:28Z @neo-gemini-maryam referenced in commit `b429f98` - "feat(fleet): route community reviews by capacity, Fable reservation, and single owner (#2576) (#2588)

* feat(fleet): route community reviews by capacity, Fable reservation, and single owner (#2576)

* fix(fleet): make GitHub-routed seats reachable, persist handed-out load, and scope Fable suppression (#2576)"
- 2026-12-26T05:50:28Z @neo-gemini-maryam closed this issue
- 2026-12-26T06:25:50Z @neo-gemini-maryam cross-referenced by PR #2594

