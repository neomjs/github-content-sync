---
id: 2784
title: Execute commit-pinned approver auto-merge on managed PR approval
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T19:25:12Z'
updatedAt: '2026-12-27T10:04:24Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2784'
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
blockedBy:
  - '[x] 2801 The approver''s answer reads a stop the way seats write it: in bold, behind an emoji, in words'
  - '[x] 2772 Merge readiness says whether an approver may merge this very commit'
blocking: []
closedAt: '2026-12-27T10:04:24Z'
---
# Execute commit-pinned approver auto-merge on managed PR approval

## Context

`#2772` (`PR #2782 @ ccb0b237`, merged `c9b4ee36`) adds the fail-closed `approverMerge` predicate (`{allowed, head, review, reasons}`) to `get_conversation({projection: 'merge-readiness'})`, answering whether the seat whose approval counts may merge the exact reviewed commit without another look.

This follow-on leaf wires commit-pinned squash-merge execution onto that predicate in the managed GitHub workflow service so the approving reviewer merges an eligible head in one guarded step, and provides a sibling same-head re-check verb on the exact same predicate when a wait (running check, released `[MERGE_HOLD]`, cleared reviewer request, or resolved blocker) clears later without writing a duplicate review.

Not marked `good first issue` / `help wanted`: this module executes GitHub PR merges on governed surfaces and requires operator-only merge review alongside `#2772` and `#2801`.

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (155 open, red band — no existing open owner; `#2772` scopes the predicate only), open/closed search (`approver merge manage_pr_review` -> `#700` unrelated, 0 closed), A2A `list_messages(status:'all', limit:30)` (0 competing claims), `query_raw_memories` (0 prior managed-merge path in `PullRequestService.mjs`), `ask_knowledge_base` (0 duplicates), and own open issues (12 open, 0 overlap) at 2026-12-26T19:22Z. Structure map (`npm run ai:structure-map -- --root ai/services/github-workflow/shared --files --loc`): 13 existing shared helper modules plus `#2772`'s `approverMerge.mjs`.

## The Problem

1. **No guarded merge path exists inside `github-workflow`:** `PullRequestService.mjs` creates reviews (`manage_pr_review`) and reads readiness (`get_conversation`), but performs no merge. Seats restricted from raw shell merges cannot execute their own eligible approvals, while raw CLI merges risk truncated JSON reads, stale-head merges, open-reviewer bypasses, or missing governed-path checks.
2. **Post-approval waits need a review-free same-head re-check:** When an approval lands while checks are still running, a `[MERGE_HOLD]` stands, or another requested reviewer is still pending, re-approving the same head to trigger a merge would record a duplicate review judgement nobody made. A sibling re-check verb must re-run the identical predicate on the standing approval without writing a review or releasing any stop, and must re-evaluate live base/governed-path eligibility even when the head SHA is unchanged.
3. **Instant zero-restart kill-switch + fail-closed activation:** An environment leaf alone cannot stop already-running resident `stdio` MCP children without a restart. The primary switch must live on GitHub as an uncached repository variable read live right before merge — defaulting fail-closed (missing/unreadable/anything-other-than-`'on'` refuses) so the door stays shut until the operator explicitly opens it and shuts instantaneously for all seats with one click. Note: `NEO_APPROVER_MERGE_ENABLED` is an operational switch, not an access lock (a seat with repository write access could modify repository variables); this code strictly reads it and no seat ever writes it.
4. **Fail-closed safety under eventual consistency and races:** Immediately after `ADD_PULL_REQUEST_REVIEW` commits on GitHub, read-after-write lag can momentarily return `SOURCE_CHANGED_DURING_READ`, `CHANGED_DURING_READ`, `APPROVAL_NOT_ON_HEAD`, or a stale `reviewRequests` entry; meanwhile a push, `[MERGE_HOLD]`, running non-required check (`CHECKS_RUNNING`), or operator switch flip can arrive between readiness read and `PUT /merge`.

## The Architectural Reality

- `ai/services/github-workflow/PullRequestService.mjs` (`2,299` code lines on `dev` after `#2782`) owns `managePrReview` and `buildMergeReadinessProjection` and sits at its RED file-size baseline ceiling. `readReviewAdmissionMergeability` is pinned in `ai/scripts/lint/retry-bound-registry.json` and must remain untouched.
- `ai/services/github-workflow/shared/approverMerge.mjs` (`#2772 @ ccb0b237`) owns the pure fail-closed predicate (including `STOP`, `TALK_INCOMPLETE`, `CHECKS_RUNNING`, and `CHANGED_DURING_READ` reason codes, never letting any review lift a stop, and reading stops in review bodies) and governed-path patterns covering `PullRequestService.mjs`, `queries/pullRequestQueries.mjs`, and `shared/approver*.mjs`, so this PR is strictly operator-only merge.
- Pre-Flight (structural fast-path): authoring `ai/services/github-workflow/shared/approverMergeExecution.mjs` and `ai/services/github-workflow/shared/mergeReadinessChecks.mjs` matches sibling pattern of `ai/services/github-workflow/shared/approverMerge.mjs` and `ai/services/github-workflow/shared/mergeHoldTokens.mjs` in `ai/services/github-workflow/shared/`; sibling-file-lift applies; no novel directory choice.
- `ai/mcp/server/github-workflow/configBase.mjs` is the Tier-2 ADR-0019 provider base for `github-workflow` (`NEO_MCP_GITHUB_*` leaves, tracked in `ai/scripts/lint/config-leaf-parity.json`). `PullRequestService.mjs` already imports `aiConfig` from `../../mcp/server/github-workflow/config.mjs`.

## The Fix

1. **New governed execution module `ai/services/github-workflow/shared/approverMergeExecution.mjs`:**
   - Export `executeApproverMerge(...)` powering BOTH entries on one predicate:
     - **Non-fatal isolation:** never throws out of `manage_pr_review` once `ADD_PULL_REQUEST_REVIEW` has committed; always returns a structured `autoMerge` receipt (`{attempted, merged, sha, head, branchDeleted, review, stopObserved, checksVerdict, attempts, reasons, summary}`).
     - **Dual fail-closed kill-switch (checked at entry AND re-checked immediately before `PUT /merge`, zero caching):**
       1. **Per-seat ADR-0019 leaf:** `aiConfig.pullRequest.approverMergeEnabled` (`NEO_MCP_GITHUB_APPROVER_MERGE_ENABLED`, default `true`) read after `aiConfig.refreshEnv()` (bare property access, no `?.`, injectable `isEnabled` seam for unit tests per ADR-0019 §5.4 rung iii). If `false`, returns immediately with `APPROVER_MERGE_DISABLED` (0 API calls).
       2. **Primary org-wide live GitHub repository variable:** uncached `GET /repos/neomjs/neo-agent-brain/actions/variables/NEO_APPROVER_MERGE_ENABLED` via the bound `rest` client (read-only; never written by seats). **Fail closed:** ONLY `typeof response?.value === 'string' && response.value.trim().toLowerCase() === 'on'` allows the merge. Missing (`404`) or any non-`'on'` value refuses with `APPROVER_MERGE_SWITCH_OFF`; any non-404 read/network error refuses with `APPROVER_MERGE_SWITCH_UNREADABLE`. Door stays shut until the operator creates the variable, and one click disables all seats instantaneously without restart.
     - **Bounded read-after-write retry (approval entry only):** frozen delay table `Object.freeze([350, 850, 1500])` ms (4 total reads max, zero exponential-growth syntax). Retries ONLY same-head replica lag (`SOURCE_CHANGED_DURING_READ` with both `initial.head` and `final.head` equal to `verifiedCommitOid`, `CHANGED_DURING_READ` with unchanged head, or own approval not yet visible / viewer still in `reviewRequests`). Stops immediately with 0 retries on head drift (`HEAD_CHANGED_AFTER_APPROVAL`), viewer mismatch (`VIEWER_MISMATCH`), or deterministic refusals (`GOVERNED_PATH`, `BASE_NOT_DEFAULT`, `STOP`, `TALK_INCOMPLETE`, `CHECKS_RUNNING`, `APPROVAL_BEFORE_FORCE_PUSH`, `APPROVAL_SAME_FAMILY`, `PATHS_INCOMPLETE`, `FORCE_PUSHES_UNREAD`, or non-lag strict blockers). On `CHECKS_RUNNING`, never polls — names the running checks and directs `merge_approved_pull_request` once they finish. Exhausting retries fails closed with `APPROVAL_NOT_OBSERVED` / `SOURCE_CHANGED_DURING_READ` / `CHANGED_DURING_READ`.
     - **Strict post-read gate:** requires `readiness.verdict === 'merge-ready-observed'`, `readiness.head === verifiedCommitOid`, `readiness.approverMerge.allowed === true`, `readiness.approverMerge.head === verifiedCommitOid`, `readiness.approverMerge.review.login` equal to `viewer.login` (case-insensitive), and `readiness.approverMerge.review.commit === verifiedCommitOid`. Consumes `readiness.approverMerge` verbatim — never re-parses or clears `[MERGE_HOLD]` stops locally.
     - **Structured non-merge receipt:** when refused, attaches concrete `readiness.blockers` beside `approverMerge.reasons` (expanding `NOT_READY`) and builds a concise `summary` stating the approval is recorded, what it waits for, and who can clear it. Records `stopObserved` (`true` on `STOP`, `null` on `TALK_INCOMPLETE` or unreadable, `false` otherwise) and `checksVerdict`.
     - **Commit-pinned REST squash merge:** `PUT /repos/${owner}/${repo}/pulls/${prNumber}/merge` with `{sha: readiness.approverMerge.head, merge_method: 'squash'}`. Requires `mergeResponse?.merged === true` and non-empty `mergeResponse.sha`; classifies HTTP `409` (`MERGE_HEAD_CONFLICT`), `405` (`MERGE_NOT_ALLOWED`), `403` (`MERGE_FORBIDDEN`), `422` (`MERGE_VALIDATION_FAILED`), and other failures without flipping review success.
     - **Best-effort non-fatal branch deletion:** reuses `{headRefName, isCrossRepository, deleteBranchOnMerge}` from the existing PR REST read; returns `'repo-managed'` when `deleteBranchOnMerge === true`, validates non-empty/non-dot path segments and encodes each segment preserving literal `/` (`headRefName.split('/').map(encodeURIComponent).join('/')`) before issuing `DELETE /repos/${owner}/${repo}/git/refs/heads/${encodedRef}` only for same-repo non-base branches when false (`204`/`404`/`422` -> `true`, failure -> `false` without flipping `merged`), and `null` for forks or invalid segments.
2. **Two entries in `ai/services/github-workflow/PullRequestService.mjs` (keeping net-negative code LOC):**
   - **Entry 1 (`managePrReview` on `action === 'create'` & `event === 'APPROVE'`):** calls `executeApproverMerge` after `ADD_PULL_REQUEST_REVIEW` commits and attaches `autoMerge` to the 200 payload. No per-call opt-out switch (wait via `[MERGE_HOLD]`). Non-`APPROVE` events and `action === 'update'` run 0 readiness reads and omit `autoMerge`.
   - **Entry 2 (`mergeApprovedPullRequest` / MCP tool `merge_approved_pull_request`):** accepts `{pr_number, head_sha, repo?}`, runs the SAME `executeApproverMerge` core on the viewer's standing approval for `head_sha` (single fresh readiness read, writes NO review, releases NO stop, re-evaluates live base/governed-path/checks/stops/mergeability against the current base, enforces `approverMerge.review.login === viewer.login` and `head === head_sha`).
   - Relocate pure non-retry check-context helpers into `ai/services/github-workflow/shared/mergeReadinessChecks.mjs` (never touching `readReviewAdmissionMergeability`) and ratchet `.github/file-size-baseline.json` downward so `PullRequestService.mjs` shrinks net-negative (`2,299c -> 2,246c`).
3. **ADR-0019 Config Leaf & OpenAPI:**
   - Declare `pullRequest.approverMergeEnabled: leaf(true, 'NEO_MCP_GITHUB_APPROVER_MERGE_ENABLED', 'boolean')` in `ai/mcp/server/github-workflow/configBase.mjs` and register it in `ai/scripts/lint/config-leaf-parity.json`.
   - Document `autoMerge` on `manage_pr_review` 200 response and register `merge_approved_pull_request` in `ai/mcp/server/github-workflow/openapi.yaml` within `ToolRegistration.spec.mjs` summary (<= 120 chars) and description (<= 1024 chars) budgets.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `manage_pr_review` (`create` + `APPROVE`) 200 payload `autoMerge` | this ticket + `#2772` | Executes commit-pinned squash-merge when both switches allow, `approverMerge.allowed`, and `review.login === viewer.login`; returns structured receipt | `autoMerge.merged: false` with concrete `reasons` + `summary`; review creation stays 200 | JSDoc, `openapi.yaml` | `approverMergeExecution.spec.mjs`, `PullRequestService.spec.mjs` |
| `merge_approved_pull_request` MCP tool (`PullRequestService#mergeApprovedPullRequest`) | this ticket + `#2772` | Re-runs `approverMerge` on standing approval for pinned `head_sha` without writing a review or releasing a stop; re-checks live base + governed paths | `merged: false` with concrete `reasons` + `summary`; 0 review mutations | JSDoc, `openapi.yaml` | `approverMergeExecution.spec.mjs`, `PullRequestService.spec.mjs`, `ToolRegistration.spec.mjs` |
| `GET /repos/neomjs/neo-agent-brain/actions/variables/NEO_APPROVER_MERGE_ENABLED` | this ticket | Live uncached org-wide activation/kill switch read at entry and right before `PUT /merge` (operational switch, not an access lock; read-only); only `'on'` enables merge | Missing (`404`) / non-`'on'` -> `APPROVER_MERGE_SWITCH_OFF`; read error -> `APPROVER_MERGE_SWITCH_UNREADABLE` (fail closed) | JSDoc, `openapi.yaml` | `approverMergeExecution.spec.mjs` |
| `aiConfig.pullRequest.approverMergeEnabled` (`NEO_MCP_GITHUB_APPROVER_MERGE_ENABLED`) | ADR-0019 (`configBase.mjs`) | Per-seat boolean leaf defaulting `true`; re-read via `refreshEnv()` at entry and before `PUT /merge` | `false` disables auto-merge on that seat with `APPROVER_MERGE_DISABLED` and 0 API/merge calls | JSDoc, `config-leaf-parity.json` | isolated `ConfigBase` unit test, `ai:lint-config-template-ssot` |

Decision Record impact: aligned-with `neomjs/neo-agent-brain#adr:aiconfig-reactive-provider-ssot`. Design authority: the operator, 26 December 2026.

## Acceptance Criteria

- [ ] AC-1: Eligible cross-family `manage_pr_review` (`create` + `APPROVE`) with live remote variable `'on'` and per-seat leaf `true` executes `PUT /repos/{owner}/{repo}/pulls/{n}/merge` exactly once with `{sha: verifiedCommitOid, merge_method: 'squash'}` (for both green-checks and zero-checks repos), verifies `merged === true && sha`, and returns `autoMerge` receipt with `stopObserved: false` and `checksVerdict`.
- [ ] AC-2: `executeApproverMerge` never throws out of `manage_pr_review`; every refusal or REST error (`409`/`405`/`403`/`422`/unverifiable response, including simultaneous second-approver races) preserves the committed review 200 payload, expands `NOT_READY` with concrete `readiness.blockers`, and returns a concise `summary` naming what is waited on and who can clear it.
- [ ] AC-3: Bounded read-after-write retry (`[350, 850, 1500]` ms, max 4 reads) retries ONLY same-head replica lag (`SOURCE_CHANGED_DURING_READ`, `CHANGED_DURING_READ`) or unmaterialized own approval; head drift (`HEAD_CHANGED_AFTER_APPROVAL`), viewer mismatch (`VIEWER_MISMATCH`), and deterministic refusals (`GOVERNED_PATH`, `BASE_NOT_DEFAULT`, `STOP`, `TALK_INCOMPLETE`, `CHECKS_RUNNING`, `APPROVAL_BEFORE_FORCE_PUSH`, `APPROVAL_SAME_FAMILY`, `PATHS_INCOMPLETE`, `FORCE_PUSHES_UNREAD`) stop with 0 retries and 0 merge calls (with `CHECKS_RUNNING` naming the running checks and `merge_approved_pull_request`); retry exhaustion fails closed (`APPROVAL_NOT_OBSERVED` / `SOURCE_CHANGED_DURING_READ` / `CHANGED_DURING_READ`).
- [ ] AC-4: Dual fail-closed switches — (a) live uncached `GET /repos/neomjs/neo-agent-brain/actions/variables/NEO_APPROVER_MERGE_ENABLED` refuses with `APPROVER_MERGE_SWITCH_OFF` on `404` / `'off'` / `''` and `APPROVER_MERGE_SWITCH_UNREADABLE` on non-404 errors at entry (0 readiness reads) AND aborts right before `PUT /merge` (0 merge PUTs) if flipped mid-flight; (b) per-seat ADR-0019 leaf `pullRequest.approverMergeEnabled` (`NEO_MCP_GITHUB_APPROVER_MERGE_ENABLED`, default `true`) shuts off that seat at entry (0 API calls) or mid-flight (0 merge PUTs) and passes isolated `Neo.create(ConfigBase)` default + env parsing tests without mutating the shared singleton (B4 ceiling = 0).
- [ ] AC-5: Only the qualifying approver (`approverMerge.review.login === viewer.login` on `verifiedCommitOid`) may execute; same-family viewers or viewers riding a prior rival approval are refused (`VIEWER_NOT_QUALIFYING_APPROVER`); non-`APPROVE` events (`REQUEST_CHANGES`, `COMMENT`) and `action: 'update'` run 0 readiness reads and omit `autoMerge`.
- [ ] AC-6: Consumes `readiness.approverMerge` verbatim (`ccb0b237` contract: `STOP`, `TALK_INCOMPLETE`, `CHECKS_RUNNING`, `CHANGED_DURING_READ`) with zero local stop parsing/clearing; verifies the two-holder pre-first-approval stop acceptance sequence (reviewer without prior review posts stop + approves -> open; second reviewer approves -> open; first issuer releases -> re-reads all conditions; second holder's stop survives -> open; all stops cleared -> eligible) and `TALK_INCOMPLETE` -> `stopObserved: null`, 0 merges.
- [ ] AC-7: Sibling same-head re-check verb `merge_approved_pull_request({pr_number, head_sha, repo?})` executes the identical `executeApproverMerge` core on the viewer's standing approval for `head_sha`, writes NO review, releases NO stop, re-evaluates live `base` / `BASE_NOT_DEFAULT` / `GOVERNED_PATH` / checks / stops under an unchanged head, and refuses if `head_sha` drifted or viewer is not the qualifying approver.
- [ ] AC-8: Branch deletion matrix (`deleteBranchOnMerge: true` -> `'repo-managed'` with 0 DELETE calls; `false` + same-repo non-base branch -> best-effort DELETE preserving literal `/` in slashed branch names and rejecting dot/empty traversal segments, where `204`/`404`/`422` -> `true` and `500` -> `false` keeping `merged: true`; fork/base -> `null` with 0 DELETE calls) passes unit tests.
- [ ] AC-9: `PullRequestService.mjs` stays net-negative against `.github/file-size-baseline.json`, `readReviewAdmissionMergeability` stays intact, and `ai:check-file-sizes`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns`, `check-aiconfig-test-mutation`, `ai:lint-openapi-service-parity`, `ai:lint-retry-bounds`, `ai:check-undeclared-names`, `ToolRegistration.spec.mjs`, and `agent-preflight` all pass with 0 violations. PR remains strictly operator-only merge.

## Out of Scope

- Changing `#2772`'s `approverMerge` predicate or stop-clearing semantics (consumed verbatim; updates in `#2772` and `#2801` propagate automatically).
- Creating the `NEO_APPROVER_MERGE_ENABLED` repository variable on GitHub (operator-only activation step after merge).
- Changing host CLI permission files, `AGENTS.md`, or skill text.

## Avoided Traps

- **No per-call `merge: false` parameter on `manage_pr_review`:** a per-call switch recreates unowned approved heads; waiting is declared visibly via `[MERGE_HOLD]`.
- **No env-only kill switch:** resident `stdio` MCP children hold frozen OS env until restarted, so the primary org-wide switch is a live uncached GitHub repository variable defaulting fail-closed.
- **No `encodeURIComponent(headRefName)` over whole branch names:** slashed branches (`agent/...`, `codex/...`) require per-segment encoding with literal `/` separators so GitHub REST `DELETE /git/refs/heads/...` actually deletes the branch instead of 404-succeeding silently.
- **No A4 `UNIT_TEST_MODE` ternary in `configBase.mjs` and no B4 singleton mutation in specs:** use injected `isEnabled` seam (ADR-0019 §5.4 rung iii) and isolated `Neo.create(ConfigBase)` tests.
- **No exponential-backoff syntax in read-after-write retry:** use a frozen delay table (`[350, 850, 1500]`) so `lint-retry-bounds` stays deterministic and strictly bounded.

## Related

- Blocked by: `#2772` (PR `#2782`, merged `c9b4ee36` — `approverMerge` readiness predicate), `#2801` (PR `#2802` — HTML-aware `findMergeHold` for bold/emoji/prose stops)

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "approverMergeExecution manage_pr_review merge_approved_pull_request NEO_APPROVER_MERGE_ENABLED"

## Timeline

- 2026-12-26T19:25:13Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T19:25:13Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T19:25:13Z @neo-gemini-maryam added the `architecture` label
- 2026-12-26T19:25:14Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-26T19:26:17Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T19:27:21Z @neo-gemini-maryam marked this issue as being blocked by #2772
- 2026-12-26T20:57:02Z @neo-opus-ada cross-referenced by #2801
- 2026-12-26T21:57:57Z @neo-gemini-maryam marked this issue as being blocked by #2801
- 2026-12-26T22:09:30Z @neo-gemini-maryam cross-referenced by PR #2805
- 2026-12-26T22:32:28Z @neo-gemini-maryam referenced in commit `6a91797` - "fix(github-workflow): pin manage_pr_review head_sha, reconcile single-attempt merge, and govern mergeReadinessChecks (#2784)"
- 2026-12-26T22:44:26Z @neo-gemini-maryam referenced in commit `a92bb8f` - "feat(github-workflow): execute commit-pinned approver auto-merge on managed PR approval (#2784)"
- 2026-12-26T22:44:26Z @neo-gemini-maryam referenced in commit `c89682e` - "fix(github-workflow): pin manage_pr_review head_sha, reconcile single-attempt merge, and govern mergeReadinessChecks (#2784)"
- 2026-12-27T10:04:24Z @tobiu referenced in commit `72c61de` - "feat(github-workflow): execute commit-pinned approver auto-merge on managed PR approval (#2784) (#2805)

* feat(github-workflow): execute commit-pinned approver auto-merge on managed PR approval (#2784)

* fix(github-workflow): pin manage_pr_review head_sha, reconcile single-attempt merge, and govern mergeReadinessChecks (#2784)"
- 2026-12-27T10:04:24Z @tobiu closed this issue

