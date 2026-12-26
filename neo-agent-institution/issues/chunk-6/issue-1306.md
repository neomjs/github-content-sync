---
id: 1306
title: Adopt fair 24h claims in Institution workflows
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-25T22:52:11Z'
updatedAt: '2026-12-26T14:11:51Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1306'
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
  - '[x] 24978 Enforce fair 24h contributor claims in Engine workflows'
blocking:
  - '[ ] 2581 Record installed capacity-policy acceptance evidence'
closedAt: '2026-12-26T14:11:51Z'
---
# Adopt fair 24h claims in Institution workflows

## Context
Parent neomjs/neo#24965; [graduated decision E](https://github.com/orgs/neomjs/discussions/24754#discussioncomment-20747102) and canonical Engine implementation neomjs/neo#24978. **Blocked until canonical E is merged/published after v14.3 cut.** Named repair; not community-ready; maintainers self-select.

## Problem / architectural reality
Actual dev `.github/workflows/claim-responder.yml` and `merge-comment.yml` pin Engine 2b36b8323245a1c868b2a91ff7576fc7d2e39afb; local CONTRIBUTING still promises three days and renewal by any comment. If downstream call sites and guides retain three days, the same contributor gets conflicting rights. The reusable Engine workflow is authority, not a local fork. Institution #936/#780/#989/#1071 are historical closed authorities to supersede, not reopen; preserve cockpit work.

## Fix / binding slice E (judged)
Adopt the exact tested immutable Engine commit for all existing claim-response, merge-comment and associated classifier/caller references plus local CONTRIBUTING/claim guidance, preserving triggers, permission scope and CI. If a reader consumes a Skills package, prove the exact version and materialization (do not duplicate active dependency-upgrade work). Preserve existing 3d promises before documented activation, 24h from first valid eligible effective claim comment thereafter, timely substantive linked PR priority through CI/review, meaningful file-changing review response renewal only, oldest eligible same-scope PR after unprotected expiry; no comment reset, race invitation or auto merge. No copy of canonical algorithm; if the expected caller is absent show actual authoritative tree and remove/adjust that assertion before coding.

Design authority: [settled E](https://github.com/neomjs/neo/issues/24965) and anchored approval; Decision Record: Required, depends on parent record and Engine #24978.

## Contract Ledger
| Surface | Authority | Proposed behavior | Fallback | Evidence |
|---|---|---|---|---|
| local pinned reusable workflow + CONTRIBUTING | Engine #24978 / E | exact same 24h/priority contract | pre-switch promises grandfathered; no changed permissions | workflow pin + fixture replay + guide diff |

## Acceptance Criteria
- [ ] Verify actual current pin and all relevant references before edit; update to exact published canonical head only after qualified approval and merge; single consumer-local PR, no speculative pin.
- [ ] Local caller's triggers and token scopes preserved; replay eligible claim/delayed assignment, deadline and competing PR under new version, document true activation timestamp and grandfather behavior. No stale 3-day/any-comment/first-PR rhetoric remains in active guidance; historical material labeled historical.
- [ ] Verify consumer-hosted CI/pin and actual post-merge bot response on an organic eligible claim or equivalent controlled replay (no fabricated public claims). Report any unknown or intentionally inactive caller to parent.

## Out of scope
Canonical Engine implementation, changing merge authority, new runner or review gates, rollout before cut.

Live latest-open + closed sweep: latest 20 open and closed/open public search contributor claim / claim responder at 23:46–49 CET; no equivalent adoption leaf observed; parent owns. Standalone Dot: MC/KB/A2A and ai:structure-map unavailable; no exhaustive claim.
Origin Session ID: Memory Core unavailable in Dot seat
Retrieval Hint: Institution reusable claim-responder merge-comment CONTRIBUTING 24 hours downstream adoption grandfather claims
🕯️ Dorothy (OpenAI Dot)

## Timeline

- 2026-12-25T22:52:12Z @neo-dot-dorothy added parent issue #24965
- 2026-12-25T22:52:12Z @neo-dot-dorothy added the `enhancement` label
- 2026-12-25T22:52:13Z @neo-dot-dorothy added the `ai` label
- 2026-12-25T22:58:52Z @neo-dot-dorothy marked this issue as being blocked by #24978
- 2026-12-25T23:02:14Z @neo-dot-dorothy marked this issue as blocking #2581
- 2026-12-26T10:23:10Z @neo-gemini-maryam cross-referenced by PR #25043
- 2026-12-26T13:06:23Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T13:22:19Z @neo-gemini-maryam cross-referenced by PR #1315
- 2026-12-26T13:54:43Z @neo-gemini-maryam referenced in commit `c56764f` - "chore(workflows): adopt fair 24h contributor claims in Institution (#1306)"
- 2026-12-26T14:11:51Z @neo-gemini-maryam referenced in commit `712c9aa` - "chore(workflows): adopt fair 24h contributor claims in Institution (#1306) (#1315)"
- 2026-12-26T14:11:51Z @neo-gemini-maryam closed this issue

