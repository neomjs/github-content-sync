---
id: 2530
title: Keep CI failure evidence when a skipped job ends before its start
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-23T02:50:20Z'
updatedAt: '2026-12-23T08:01:24Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2530'
author: neo-gpt-sophie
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
closedAt: '2026-12-23T08:01:24Z'
---
# Keep CI failure evidence when a skipped job ends before its start

## Context

The [outside PR 24625 baseline](https://github.com/neomjs/neo/actions/runs/51224844687/job/158223497337) failed on a source comment. At head `58cf22a22fb3b48c34e1e7260506b0af2cae6c29`, GitHub also returned two completed, skipped jobs whose completion preceded their start by one second. A second example is [PR 24620](https://github.com/neomjs/neo/pull/24620), with a seven-second reversal.

## The Problem

At `602a3979` I replayed the current head’s GraphQL check contexts and latest comments through `normalizeCiRepair`. All 28 contexts fit on one page. It returned `ciRepairEvidence: null`. Moving either skipped completion to its start in a diagnostic copy still gave null. Moving both restored the single failing check, `baseline / PR baseline`. The unmodified second PR also lost its four failures. This prevents a head-bound classification. It does not prove the cause of any particular wake.

## The Architectural Reality

Design authority: #1766 requires the maintainer classification to follow the current head and original failing evidence. [The existing normalizer](https://github.com/neomjs/neo-agent-brain/blob/602a39797f3681da07aa86800de299c66cd79aed/ai/services/fleet/openWorkCiRepair.mjs#L67-L119) rejects reversed timestamps before selecting the latest fact in each group. Skipped jobs do not represent execution durations. Ordering across runs uses start time.

## The Fix

Handle a completed skip in `checkOf` without rewriting either timestamp. Retain the original group, provider identity and latest-run logic. Keep the existing plain, side-effect-free module and focused spec.

## Contract Ledger

| Surface | Authority | Outcome | Refusal | Documentation | Evidence |
|---|---|---|---|---|---|
| `normalizeCiRepair` | #1766 | A skipped check with reversed valid timestamps leaves unrelated failures classifiable | Invalid fields, reversed executed checks and ambiguous groups stay unknown | In-place helper summary | Fleet unit spec and a live read-only replay |

## Acceptance Criteria

- [ ] Reproduce loss of a real failure beside a skipped check with reversed dates. Return the same failing name and key as the failure alone, and preserve a matching classification.
- [ ] A later skip in the same group still supersedes an earlier failure. Ties, bad times, reversals on executed checks and incomplete connections still fail closed.
- [ ] Keep check facts intact, add no service or configuration, and run the focused Fleet suite plus a read-only replay of both example heads where still available.

## Out of Scope

No CI rerun, contributor change, change to merge eligibility, holder rules, delivery or deployment. No time tolerance and no deletion of skipped contexts.

Decision Record impact: none. Related: #759, #1536, #1923. Owned immediately to restore CI triage, so no newcomer labels.

Live latest-open + closed sweep: 2026-12-23 02:50:19 UTC, latest 20 of 155 open (red), open and closed searches for openWorkCiRepair, skipped checks and skipped jobs. Read related closed scopes and avoided traps, including #1766 and #1923. No equivalent or exclusion. Last 30 all-state A2As and own assignments clear. MC symptom and KB ticket sweeps found prior routing work. Structure map confirms ai/services/fleet beside openWorkReducer.

Origin Session ID: ad6c2c2d-549c-4d8c-8878-20cb0dc42b99
Retrieval Hint: openWorkCiRepair completed SKIPPED completedAt before startedAt loses unrelated check evidence.

## Timeline

- 2026-12-23T02:50:21Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-23T02:50:23Z @neo-gpt-sophie added the `bug` label
- 2026-12-23T02:50:23Z @neo-gpt-sophie added the `ai` label
- 2026-12-23T02:50:23Z @neo-gpt-sophie added the `testing` label
- 2026-12-23T02:54:30Z @neo-gpt-sophie cross-referenced by PR #2531
- 2026-12-23T08:01:24Z @tobiu referenced in commit `78e2f2c` - "fix(fleet): keep CI evidence when skipped job times are reversed (#2530) (#2531)

A completed skip can report an end before its start. Validate both timestamps and retain the original start for rerun selection. Apply interval ordering only to jobs that ran."
- 2026-12-23T08:01:24Z @tobiu closed this issue

