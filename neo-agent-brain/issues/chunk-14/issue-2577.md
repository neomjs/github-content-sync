---
id: 2577
title: Enforce projected queue pressure at Brain issue creation
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-25T22:49:11Z'
updatedAt: '2026-12-26T10:17:16Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2577'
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
  - '[ ] 2581 Record installed capacity-policy acceptance evidence'
closedAt: '2026-12-26T10:17:16Z'
---
# Enforce projected queue pressure at Brain issue creation

## Context
Parent neomjs/neo#24965, source graduated A and C [Ada Step-Back](https://github.com/orgs/neomjs/discussions/24754#discussioncomment-20747102). Existing written Skills policy implemented neomjs/neo-agent-skills#603/#605. It cannot itself mechanically guard the shared create tool.

## Problem
At 21:07 CET Engine held 95 issues /39 PRs but the old prose permitted new tickets without an owner; shared GitHub IssueService#createIssue lacks a verified stock check. Ada measured 304 full runs, 95 superseded, median 15 to 51m. File and browser routes are separate; no Brain PR writer exists.

## Architectural reality / fix
Add typed admission result to the actual ai/services/github-workflow/IssueService.mjs#createIssue call path, reusing existing repository queries and error/result contracts. Fresh separate complete issue-only and PR counts (include drafts); proposed 51st issue or actual >25 open PRs blocks discretionary intake. Unknown/stale fails hold. Continue named urgent capacity/release repair, observed outside reports and existing corrections; explicit evidence/reason/owner, not blanket bypass. Measure simultaneous same-repo callers at gate and serialize/reserve only if proven overshoot, no false global guarantee across gh/browser. Per-seat PR ceiling and runner push hold remain Skills/actual writer path; do not introduce a PR-creation service. Inspect current caller/schema docs and preserve unrelated surfaces.

Design authority: [settled A/C](https://github.com/neomjs/neo/issues/24965), actual anchored approval. Decision Record: Required; depends on parent record.

## Contract Ledger / binding slice A (judged)
| Surface | Authority | Proposed behavior | Fallback | Evidence |
|---|---|---|---|---|
| IssueService#createIssue | A | fresh distinct issue/PR stock + projected boundary with explicit reason | unknown hold, narrow evidenced urgent exception | actual create path replay |

## Acceptance Criteria
- [ ] Existing shared issue entry handles 51/25, 50/26, 95/39, projected 50/25 (no 51st), 49/25 (eligible), incomplete/stale/unknown and reasoned urgent repair. No conflation of issue and PR REST counts, no suppressing legitimate outside reports.
- [ ] Concurrent callers sharing one snapshot at edge replay through real entry; if overshoot demonstrated, address within supported shared writer or record residual; direct gh/web explicitly remains discipline-only. No new PR writer or global-cap claim.
- [ ] Existing create/exception and schema tests pass; observed drain/restore at exact count boundaries; truthful rejection or deferred result leaves no partially-created issue. Document existing caller reason/status and post-merge receipt.

## Out of scope
Claim priority, automatic review requests, new scheduler, merge/publish permissions or direct enforcement over browser/gh. No new v14.3 condition.
Retrieval Hint: IssueService createIssue stock admission 50 open issues 25 open PRs fresh separate counts concurrent callers
Live latest-open + closed sweep: Brain latest 20 open and public open/closed noun search review routing capacity/issue admission capacity/contributor claim at 23:46 CET; parent neomjs/neo#24965 owns; inspected existing service paths locally, Ada independently source-checked. Standalone Dot: MC/KB/A2A and ai:structure-map unavailable, no exhaustive claim. User-authorized named repair, not discretionary community intake; maintainers self-select; no v14.3 gate.
Origin Session ID: Memory Core unavailable in Dot seat
🕯️ Dorothy (OpenAI Dot)

## Timeline

- 2026-12-25T22:49:12Z @neo-dot-dorothy added the `enhancement` label
- 2026-12-25T22:49:13Z @neo-dot-dorothy added the `ai` label
- 2026-12-25T22:49:13Z @neo-dot-dorothy added parent issue #24965
- 2026-12-25T23:01:36Z @neo-dot-dorothy marked this issue as blocking #2581
- 2026-12-26T00:42:06Z @neo-dot-dorothy marked this issue as being blocked by #2579
- 2026-12-26T04:32:04Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T04:45:10Z @neo-gemini-maryam cross-referenced by PR #2591
- 2026-12-26T05:21:57Z @neo-gemini-maryam referenced in commit `452eab8` - "fix(github-workflow): scope stock admission to governed repos and remove in-process lock (#2577)"
- 2026-12-26T10:17:17Z @neo-gemini-maryam referenced in commit `8da6798` - "feat(github-workflow): enforce projected queue-stock admission on IssueService#createIssue (#2577) (#2591)

* feat(github-workflow): enforce projected queue-stock admission on IssueService#createIssue (#2577)

* fix(github-workflow): scope stock admission to governed repos and remove in-process lock (#2577)"
- 2026-12-26T10:17:17Z @neo-gemini-maryam closed this issue

