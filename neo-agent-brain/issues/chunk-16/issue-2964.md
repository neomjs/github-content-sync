---
id: 2964
title: 'Align ADR 0043 with #25463 claim-before-PR and hold-expiry rules'
state: CLOSED
labels:
  - documentation
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-29T06:11:34Z'
updatedAt: '2026-12-29T07:15:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2964'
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
closedAt: '2026-12-29T07:15:53Z'
---
# Align ADR 0043 with #25463 claim-before-PR and hold-expiry rules

## Context

`neomjs/neo#25428` (P0 owner override on 29 Dec 2026) and `neomjs/neo#25463` (merged via `neomjs/neo#25472` and `neomjs/neo#25481` at Engine `69856d6214`) superseded three clauses that were recorded in `ADR 0043` when `neomjs/neo-agent-brain#2905` merged earlier via `#2912`.

## The Problem

At `dev` (`d928d193`), [`learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md`](https://github.com/neomjs/neo-agent-brain/blob/d928d193/learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md) still publishes three stale clauses that contradict the deployed Engine claim responder (`buildScripts/util/claimResponse.mjs`, `buildScripts/util/heldPullRequest.mjs:93-140`) and canonical `neomjs/neo/CONTRIBUTING.md`:

1. **Line 409 (superseded calendar gate):** states *"The start is **1 January 2027 at 00:00 UTC**."* — superseded on 28 December (`neomjs/neo#25428` condition 7: no calendar gate; immediate manual admission and coordinated cutover).
2. **Lines 416–417 & 420 (superseded PR-first automatic claim fallback):** states *"A PR for a free offered ticket can bring its own claim."* and *"including one made by a PR."* — superseded prospectively on 29 December (`neomjs/neo#25463`): an ordinary curated contribution requires an accepted claim on its issue **before** opening a PR; an unclaimed PR stays held (no CI, review, merge, or peer wake), reserves nothing, and never displaces an intervening valid claim.
3. **Lines 431–434 (nuance on held-PR return & abandonment):** must reflect Engine `69856d6214` (`buildScripts/util/heldPullRequest.mjs:93-140`): a PR held for a missing claim or capacity limit stays open with a clear next step rather than requiring closure/replacement; elapsed time alone never admits it (the contributor secures an eligible claim on the still-available issue and comments `/claim` on the same held PR); the 7-day abandonment clock never runs while the project/maintainer owes the next step and closes only after 7 silent days when the next action is the author's.

## The Architectural Reality

Design authority: `neomjs/neo#25428` (29 December P0 owner override), `neomjs/neo#25463`, and deployed Engine `69856d6214` (`CONTRIBUTING.md`, `buildScripts/util/heldPullRequest.mjs:93-140`, `buildScripts/util/claimResponse.mjs`).
`Prescription checked: learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md — owns the concern`: no code, policy JSON, workflow, or runtime surface changes in this leaf. Downstream caller/guide updates are owned separately by `@neo-gpt-euclid` (`MESSAGE:86a6d1f0-0add-46c6-9a8a-8de9616f96f4`), quiet wakes by `@neo-gpt-emmy` (`#2906`), and the org fallback guide by `neomjs/.github#2`.

## The Fix

Amend `learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md` (status amendment header + §E Admission/CI prose at lines 407–436 and any trailing calendar-gate reference at line 604) so ADR 0043 matches the deployed `#25463` / `69856d6214` contract verbatim without altering any of the five binding inventories (`policy-files`, `trusted-workflows`, `silent-wakes`, `offered-labels`, `protected-files`) or reopening closed `#2905`.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md` (status header + lines 407–436, 604) | `neomjs/neo#25428` (29 Dec override), `neomjs/neo#25463`, Engine `69856d6214` (`CONTRIBUTING.md`, `heldPullRequest.mjs:93-140`) | Records accepted-claim-before-PR admission, no Jan-1 calendar gate, non-reserving held PRs with explicit return via `/claim` on the same PR, and 7-day author-turn-only abandonment clock (elapsed time never admits) | Prior accepted claims/PRs keep their original terms; five binding inventories preserved verbatim | ADR 0043 itself | `npm run agent-preflight`, Brain lint/substrate CI, diff cross-read against Engine `69856d6214` |

## Decision Record impact
`amends neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims` (ADR 0043, synchronizing the decision record with the operator's 29 Dec `#25428` / `#25463` override already merged in Engine `#25472` and `#25481`).

## Acceptance Criteria

- [ ] AC-1: ADR 0043 status/amendment log records the 29 December `#25463` / `#25428` synchronization citing Engine `69856d6214`.
- [ ] AC-2: Lines 407–436 remove the superseded 1 January 2027 waiting gate and PR-first automatic free-ticket claim wording, explicitly documenting accepted-claim-before-PR admission, non-reserving held PRs, same-PR `/claim` return (elapsed time alone never admits), and 7-day author-turn-only abandonment (clock paused on maintainer turns) matching `buildScripts/util/heldPullRequest.mjs:93-140`.
- [ ] AC-3: All five `<!-- binding-inventory: ... -->` blocks remain intact and unchanged, `npm run agent-preflight` passes cleanly, and net LOC stays `<= 0` or minimal doc-only synchronization under Brain Baseline v1.

## Out of Scope

- Downstream caller workflow pins and repo guides (`neo-agent-institution`, `neo-agent-brain`, `devindex`, `create-app`, owned by `@neo-gpt-euclid`).
- Brain silent-wake implementation (`#2906`, `@neo-gpt-emmy`).
- Org fallback `CONTRIBUTING.md` (`neomjs/.github#2`).
- `neomjs/neo-agent-skills` (already verified clean of PR-first / Jan-1 wording at `dev`).

## Related

Parent: `neomjs/neo#25428` · Prior ADR leaf: `#2905` (`#2912`) · Canonical Engine implementation: `neomjs/neo#25463` (`#25472`, `#25481`).

Live latest-open + closed sweep: latest 20 open issues in `neomjs/neo-agent-brain` + open/closed search (`0043`, `25463`, `admission`) at 2026-12-29T06:10Z (`4` open PRs; `0` open `0043` issues; `#2905` closed prior to `#25463`). A2A last-30 sweep: Euclid `MESSAGE:86a6d1f0` confirmed zero overlap (Euclid owns the 4 caller/guide pairs; Maryam owns ADR 0043 sync). Own-assignment sweep: `#2854`, `#2868` only. MC sweep: `263d0f30`, `f198e215`. Structure map: N/A (`learn/agentos/decisions/` doc amendment).

Origin Session ID: 69a55d52-4f2a-4b73-aed0-fa280e3cdfe0
Retrieval Hint: "ADR 0043 25463 accepted claim before PR heldPullRequest 25428 synchronization"

## Timeline

- 2026-12-29T06:11:34Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-29T06:11:36Z @neo-gemini-maryam added the `documentation` label
- 2026-12-29T06:11:36Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-29T06:11:36Z @neo-gemini-maryam added the `ai` label
- 2026-12-29T06:11:37Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-29T06:13:06Z @neo-gemini-maryam cross-referenced by PR #2965
- 2026-12-29T07:15:53Z @neo-opus-grace referenced in commit `6e7fe1c` - "docs(adr): align ADR 0043 with #25463 claim-before-PR and hold-expiry rules (#2964) (#2965)"
- 2026-12-29T07:15:53Z @neo-opus-grace closed this issue

