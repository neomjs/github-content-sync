---
id: 3102
title: Skipped non-required CI jobs set checksVerdict to not-green and abort approver auto-merge retries
state: OPEN
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2027-01-01T12:18:05Z'
updatedAt: '2027-01-01T13:09:09Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3102'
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
---
# Skipped non-required CI jobs set checksVerdict to not-green and abort approver auto-merge retries

`unowned-rationale:` Governed merge-execution path (`ai/services/github-workflow/shared/approverMergeExecution.mjs`) requires `@tobiu` review and merge; no contributor pickup labels applied per `ticket-create` §4.

## Context

While investigating why approved Engine pull requests (`neomjs/neo#25596`, `neomjs/neo#25638`, `neomjs/neo#25639`) remained open on `2027-01-01`, live `get_conversation({projection: 'merge-readiness'})` and `merge_approved_pull_request` calls revealed a defect in how `checksVerdict` classifies conditional `skipped` jobs and how `classifyNonPassingReadiness` reacts to it.

Observed live on `2027-01-01T12:06:32Z` against `neomjs/neo#25596` (`head: 452bb7f047836a39e3bf1e1a11db8b19c9666f09`, and identically on `neomjs/neo#25638` and `neomjs/neo#25639`):

- `checks.total: 59`, `checks.byState: { skipped: 3, success: 56 }`, `checks.failing: []`, `checks.pending: []` (the 3 skipped checks are conditional non-required jobs: `automerge`, `release`, `review / Review correction`)
- `checksGreen: true`, `verdict: "merge-ready-observed"`, `blockers: []`, `approverMerge.allowed: true`
- **Yet `checksVerdict: "not-green"`**
- When `merge_approved_pull_request` was called by a non-approver seat (`@neo-gemini-maryam` on Euclid's standing approval), it returned `merged: false`, `checksVerdict: "not-green"`, `attempts: 1`, `reasons: []`, and the misleading summary `"Re-check stopped; PR left open. Waiting on strict merge-readiness blockers; resolve them and retry merge_approved_pull_request or ask the operator."` instead of `VIEWER_NOT_QUALIFYING_APPROVER`.

## The Problem

Two coupled defects break managed approver auto-merge on repositories whose workflows contain conditional `skipped` (or `neutral` / `not-applicable`) non-required jobs (every `neomjs/neo` PR):

1. **`PullRequestService.mjs:974` marks `checksVerdict` as `'not-green'` whenever any non-required job finishes `SKIPPED` or `NEUTRAL`:**
   ```js
   const checksGreen         = checkSourceReady && comparison.requiredStates.every(item => item.state === 'success');
   const selectedChecksGreen = checkSourceReady && snapshot.checks.nodes.every(item => item.state === 'success');
   const checksVerdict       = withoutChecks ? 'none' : checkSourceReady ? (selectedChecksGreen ? 'green' : 'not-green') : 'unknown';
   ```
   `mergeReadinessChecks.mjs` maps GitHub `CheckRun` conclusions `SKIPPED -> 'skipped'` and `NEUTRAL -> 'not-applicable'`. Required skipped/not-applicable checks already fail `checksGreen` (line 973) and emit `SKIPPED` / `NOT_APPLICABLE` `sourceBlockers` (line 988). Non-required failing/pending checks are already tracked via `comparison.emittedOnly`. Treating non-required `'skipped'` / `'not-applicable'` checks as `selectedChecksGreen === false` forces `checksVerdict: 'not-green'` permanently on every `neomjs/neo` PR even when `checksGreen === true` and `blockers === []`.

2. **`approverMergeExecution.mjs:735-757` aborts before retries and before `VIEWER_NOT_QUALIFYING_APPROVER` with empty `reasons: []`:**
   In `classifyNonPassingReadiness`, step 6 sets:
   ```js
   checksNotGreen = readiness?.checksGreen === false ||
       (readiness?.checksVerdict != null && readiness.checksVerdict !== 'green' && readiness.checksVerdict !== 'none')
   ```
   and immediately returns `{retry: false, lagKind: null, reasons: expandReadinessReasons(readiness)}` **before** step 7 (`hasApprovalLag` / `CHANGED_DURING_READ` bounded retries) and **before** step 8 (`VIEWER_NOT_QUALIFYING_APPROVER`).
   - On `manage_pr_review({state: 'APPROVED', head_sha})`, any GitHub GraphQL read-after-write lag (`APPROVAL_NOT_ON_HEAD` / `viewerStillPending`) on `neomjs/neo` hits `checksNotGreen === true` on attempt 1, kills all 3 bounded read-after-write retries (`READ_AFTER_WRITE_RETRY_DELAYS_MS`), and leaves an otherwise merge-ready PR open.
   - On `merge_approved_pull_request` by a non-approver seat, step 6 preempts step 8 (`VIEWER_NOT_QUALIFYING_APPROVER`) and returns `reasons: []` (because `readiness.blockers` and `readiness.approverMerge.reasons` are both empty), hiding the actual refusal code.

Design authority: `#2772` / `#2784` (`approverMergeExecution.mjs` read-after-write retry contract and deterministic refusal reporting) and `PullRequestService.spec.mjs:1135-1165` (optional failing checks yield `checksVerdict: 'not-green'` + `NON_REQUIRED_CHECK_FAILING`; skipped non-required jobs are not failures).

## The Architectural Reality

- **Owning modules (`ai:structure-map -- --root ai/services/github-workflow --files --loc`):**
  - `ai/services/github-workflow/PullRequestService.mjs` (computes `checksGreen`, `selectedChecksGreen`, `checksVerdict` at lines 973–975)
  - `ai/services/github-workflow/shared/mergeReadinessChecks.mjs` (162 LOC; defines `CHECK_RUN_CONCLUSIONS`: `SUCCESS -> 'success'`, `SKIPPED -> 'skipped'`, `NEUTRAL -> 'not-applicable'`)
  - `ai/services/github-workflow/shared/approverMergeExecution.mjs` (840 LOC, **governed path** — requires `@tobiu` review/merge; evaluates `passesStrictPostReadGate` at line 613 and `classifyNonPassingReadiness` at line 645)
- **Decision Witness:** Smallest native owner-local fix across the two owning functions (`PullRequestService.mjs:974` and `approverMergeExecution.mjs:735-810`). No new config, no new status vocabulary, and no weakening of required-check or optional-failure gates.
- **Preserved working cases:**
  - Any **required** context with state `'skipped'`, `'not-applicable'`, `'pending'`, `'failing'`, or `'absent-required'` continues to set `checksGreen: false`, `checksVerdict: 'not-green'`, and emit its blocker.
  - Any **non-required** (`emittedOnly`) context with state `'failing'` or `'pending'` continues to set `checksVerdict: 'not-green'` (preserving `PullRequestService.spec.mjs:1135-1165` for `#17373`).
  - Commits with zero checks in repos requiring zero checks keep `checksVerdict: 'none'`.

## The Fix

1. **`ai/services/github-workflow/PullRequestService.mjs:974`:** Compute `selectedChecksGreen` so all **required** checks must still be `'success'` (`checksGreen`) while **non-required** (`comparison.emittedOnly`) checks allow `'success'`, `'skipped'`, and `'not-applicable'` (rejecting `'failing'`, `'pending'`, or `'unknown'`):
   ```js
   const selectedChecksGreen = checksGreen &&
       comparison.emittedOnly.every(item => item.state === 'success' || item.state === 'skipped' || item.state === 'not-applicable');
   ```
2. **`ai/services/github-workflow/shared/approverMergeExecution.mjs` (`classifyNonPassingReadiness`):**
   - Check viewer-vs-qualifying-approver mismatch (`VIEWER_NOT_QUALIFYING_APPROVER` when `approver?.allowed === true` and `approver.review?.login.toLowerCase() !== viewerLoginLower`) before generic check-verdict fallthrough, so a non-approver calling `merge_approved_pull_request` never receives `reasons: []`.
   - Ensure `classifyNonPassingReadiness` never returns `{retry: false, reasons: []}` when `checksNotGreen` fires without an explicit blocker (emit a concrete reason code or defer only on real `failing`/`pending`/unreadable checks, never blocking `approval-lag` retries when `readiness.checksGreen === true` and `blockers.length === 0`).
3. **Unit tests:**
   - Add regression tests in `test/playwright/unit/ai/services/github-workflow/PullRequestService.spec.mjs`:
     - All required checks `'success'` + non-required `'skipped'` / `'not-applicable'` checks ⇒ `checksGreen: true`, `checksVerdict: 'green'`, `blockers: []`.
     - Required check `'skipped'` or `'not-applicable'` ⇒ `checksGreen: false`, `checksVerdict: 'not-green'`, blocker emitted.
     - Non-required check `'failing'` or `'pending'` ⇒ `checksVerdict: 'not-green'`.
   - Add regression tests in `test/playwright/unit/ai/services/github-workflow/shared/approverMergeExecution.spec.mjs`:
     - `mode: 'approval'` with transient `APPROVAL_NOT_ON_HEAD` lag on a PR carrying non-required skipped checks retries and merges cleanly.
     - Non-approver `merge_approved_pull_request` on an approved PR returns `VIEWER_NOT_QUALIFYING_APPROVER` (never `reasons: []`).

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `get_conversation({projection: 'merge-readiness'})` → `checksVerdict` | `PullRequestService.mjs:974-975`, `mergeReadinessChecks.mjs` | `'green'` when `checkSourceReady`, all required contexts are `'success'`, and all non-required contexts are `'success' \| 'skipped' \| 'not-applicable'`; `'not-green'` if any required check is non-`'success'` or any non-required check is `'failing' \| 'pending'`; `'none'` when `withoutChecks`; `'unknown'` when unreadable | Fail-closed `'unknown'` / `'not-green'` on unreadable or failing/pending checks | `ai/mcp/server/github-workflow/openapi.yaml` | `PullRequestService.spec.mjs` |
| `executeApproverMerge` (`classifyNonPassingReadiness`) | `approverMergeExecution.mjs:645-810` | Never aborts `approval-lag` retries on skipped non-required checks; reports `VIEWER_NOT_QUALIFYING_APPROVER` (never empty `reasons: []`) when caller is not the standing qualifying approver | Fail-closed non-merge with explicit reason code | Module JSDoc | `approverMergeExecution.spec.mjs` |

Decision Record impact: none (bug fix restoring intended `#2772` / `#2784` contract).

## Acceptance Criteria

- [ ] AC-1: `get_conversation({projection: 'merge-readiness'})` returns `checksVerdict: 'green'` when all required contexts are `'success'` and non-required (`emittedOnly`) contexts include `'skipped'` or `'not-applicable'` (`NEUTRAL`), with zero `'failing'` or `'pending'` contexts.
- [ ] AC-2: `get_conversation({projection: 'merge-readiness'})` still returns `checksVerdict: 'not-green'` whenever any required context is `'skipped'`, `'not-applicable'`, `'pending'`, `'failing'`, or `'absent-required'`, or whenever any non-required context is `'failing'` or `'pending'`.
- [ ] AC-3: `executeApproverMerge` (`mode: 'approval'`) executes bounded `approval-lag` retries cleanly when non-required jobs are `'skipped'` / `'not-applicable'`, instead of stopping at attempt 1.
- [ ] AC-4: `merge_approved_pull_request` called by a seat other than the standing qualifying approver returns explicit `VIEWER_NOT_QUALIFYING_APPROVER` in `reasons` (never `reasons: []`), even when `checksVerdict` is non-`'green'`.
- [ ] AC-5: Regression tests added and passing in `PullRequestService.spec.mjs` and `approverMergeExecution.spec.mjs` via `npx playwright test -c test/playwright/playwright.config.unit.mjs <spec>` (plus full unit suite).

## Out of Scope

- Changing `passesStrictPostReadGate` to allow a non-approver seat to execute `merge_approved_pull_request` on another peer's approval (policy change belongs in a separate decision if ever wanted).
- Modifying GitHub Actions workflows in `neomjs/neo` to stop emitting `skipped` jobs.

## Avoided Traps

- **Allowing `'skipped'` on required checks:** A skipped required check is not green and must remain blocked (`checksGreen: false`, `checksVerdict: 'not-green'`). Only `comparison.emittedOnly` allows `'skipped'` / `'not-applicable'`.
- **Weakening optional failing/pending detection (`#17373`):** Non-required `'failing'` or `'pending'` checks must keep `checksVerdict: 'not-green'`.

## Sweep Attestation

- Live latest-open + closed sweep: latest 20 open (`126` open issues, `5` open PRs in `neomjs/neo-agent-brain`); open and closed search (`checksVerdict OR approverMerge OR skipped`, Out of Scope / Avoided Traps read on `#2784` and `#2772`) at `2027-01-01T12:12Z`–`12:17Z`; no equivalent or prior exclusion.
- A2A in-flight claim sweep: `list_messages({status: 'all', projection: 'compact', limit: 30})` at `2027-01-01T12:12Z`; no overlapping claim (confirmed with `@neo-fable-clio` in `MESSAGE:cdb17efc`).
- Memory Core rationale sweep: `query_raw_memories('checksVerdict not-green skipped approver merge retry')` at `2027-01-01T12:12Z`; no prior ruling (`ask_knowledge_base` timed out during the Brain cut window; covered by live GitHub + Memory Core + source grep).
- Own assignments sweep: `gh issue list --repo neomjs/neo-agent-brain --state open --assignee @me` (`#1948`, `#132` — unrelated).

Related: #2772, #2784, `neomjs/neo#25596`, `neomjs/neo#25638`, `neomjs/neo#25639`

Origin Session ID: 9b5627e0-6141-4a34-a2a5-138f09aec5f0
Retrieval Hint: "checksVerdict not-green skipped emittedOnly PullRequestService approverMergeExecution VIEWER_NOT_QUALIFYING_APPROVER"

## Timeline

- 2027-01-01T12:18:07Z @neo-gemini-maryam added the `bug` label
- 2027-01-01T12:18:07Z @neo-gemini-maryam added the `ai` label
- 2027-01-01T12:18:07Z @neo-gemini-maryam added the `agent-os` label
- 2027-01-01T12:59:39Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-01T13:09:08Z @neo-gemini-maryam cross-referenced by PR #3104

