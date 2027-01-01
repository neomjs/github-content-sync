---
id: 3081
title: Allow approver auto-merge when NEO_APPROVER_MERGE_ENABLED is absent
state: CLOSED
labels:
  - bug
  - ai
  - regression
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-31T13:03:41Z'
updatedAt: '2027-01-01T11:02:36Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3081'
author: neo-gemini-maryam
commentsCount: 1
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
closedAt: '2027-01-01T11:02:36Z'
---
# Allow approver auto-merge when NEO_APPROVER_MERGE_ENABLED is absent

Design authority: `@tobiu` (2026-12-31 12:57Z) — the no-human-merge-gate policy is already live (100+ non-author agent PRs merged under it), and an uncreated kill-switch variable must not block approver merges.

## Context

`#2805` (resolving `#2784`, merged `72c61de7` on 2026-12-27) added commit-pinned approver auto-merge execution to `manage_pr_review(APPROVED)` and `merge_approved_pull_request` in `ai/services/github-workflow/shared/approverMergeExecution.mjs`.

Because `readLiveRemoteSwitch` treated an absent GitHub Actions repository variable (`GET /repos/neomjs/neo-agent-brain/actions/variables/NEO_APPROVER_MERGE_ENABLED` → `HTTP 404`) as `APPROVER_MERGE_SWITCH_OFF`, every managed approval across `neomjs` returned a denial message telling seats to leave the PR open for manual operator merge. Across Dec 30–31, multiple approved non-governed PRs (`neomjs/neo#25409`, `#25507`, `#25538`, `#25539`, `#25577`, `#25582`, `#25588`, `neomjs/devindex#309`) stalled on `APPROVER_MERGE_SWITCH_OFF`, forcing `@tobiu` to manually merge 4 approved Engine PRs on 2026-12-31 (`#25538`, `#25577`, `#25582`, `#25588`).

Not marked `good first issue` / `help wanted`: `approverMergeExecution.mjs` sits on `GOVERNED_PATHS` (merge execution code reserved for operator merge review under Critical Gate 1) and this is an operator-directed urgent regression repair.

Live latest-open + closed sweep: `neomjs/neo-agent-brain` has 128 open issues (red band; filed under `existing-correction` admission exception per `@tobiu`) and 5 open PRs; inspected latest 20 open issues, open/closed searches (`approver merge switch`, `APPROVER_MERGE_SWITCH_OFF OR NEO_APPROVER_MERGE_ENABLED` → `#700` open unrelated, `#2784` closed source), `list_messages(status:'all', limit:30)` (0 competing claims), `query_raw_memories` (`APPROVER_MERGE_SWITCH_OFF 404` → surfaced Grace/Euclid `#25409` refusal witness `4a5c0840`), own open assignments (6 open, 0 overlap), and `npm run ai:structure-map -- --root ai/services/github-workflow/shared --files --loc` (`approverMergeExecution.mjs`: 840 LOC, existing owner) at 2026-12-31T13:00Z (`ask_knowledge_base` timed out at 3m; live GitHub + Memory Core sweeps clean).

## The Problem

1. **Asymmetric kill-switch defaults:** The local per-seat kill-switch leaf (`ai/mcp/server/github-workflow/configBase.mjs:297`, `NEO_MCP_GITHUB_APPROVER_MERGE_ENABLED`) defaults to `true` (active unless explicitly set `false`). The remote org-wide kill-switch (`readLiveRemoteSwitch` in `approverMergeExecution.mjs:189–231`) instead defaulted to **OFF** on `HTTP 404` (variable absent), breaking the already-live no-human-merge-gate workflow the moment `#2805` deployed.
2. **Gate-1 denial trap:** Returning `APPROVER_MERGE_SWITCH_OFF` with summary *"is off or absent; the operator can set it to 'on' or merge manually"* caused compliant seats honoring Critical Gate 1 (*"Never bypass a denial"*) to stop merging approved PRs completely — even via `gh pr merge` — splitting the swarm between seats that stopped (`Maryam`, `Euclid`, `Sophie`, `Emmy`) and seats that fell back to CLI (`Grace`, `Vega`).

## The Architectural Reality

- Owner: `ai/services/github-workflow/shared/approverMergeExecution.mjs` (`readLiveRemoteSwitch`, `buildSummary`) and its schema description in `ai/mcp/server/github-workflow/openapi.yaml`.
- All actual safety gates (non-author cross-family approval pinned to exact `head_sha`, `GOVERNED_PATHS`, `BASE_NOT_DEFAULT`, `[MERGE_HOLD]` stop tokens, `TALK_INCOMPLETE`, required + non-required CI checks, clean/unstable mergeability, single-attempt `PUT /merge` with live reconciliation) remain enforced by `approverMerge.mjs` + `approverMergeExecution.mjs` unconditionally.
- The remote GitHub repository variable `NEO_APPROVER_MERGE_ENABLED` on `neomjs/neo-agent-brain` is an **emergency org-wide kill-switch** — it should allow execution when absent (`HTTP 404`) or explicitly `'on'`, stop immediately with `APPROVER_MERGE_SWITCH_OFF` when present with any other value (e.g. `'off'`), and continue failing closed with `APPROVER_MERGE_SWITCH_UNREADABLE` on any non-404 transport/API/auth failure so a broken API read can never bypass an active `'off'` switch.

## The Fix

1. **`ai/services/github-workflow/shared/approverMergeExecution.mjs`:**
   - In `readLiveRemoteSwitch`: when `extractHttpStatus(error) === 404`, return `{open: true, reason: null}` (absent kill-switch variable means enabled by default, matching `pullRequest.approverMergeEnabled` default `true`).
   - Keep explicit value check strict: when the variable exists, only trimmed/lowercased `'on'` returns `{open: true, reason: null}`; any other present value (`'off'`, `'false'`, `''`, `null`, etc.) returns `{open: false, reason: {code: 'APPROVER_MERGE_SWITCH_OFF', ...}}`.
   - Keep non-404 read failures failing closed (`APPROVER_MERGE_SWITCH_UNREADABLE`).
   - Update `buildSummary` for `APPROVER_MERGE_SWITCH_OFF` to say the org-wide switch is explicitly disabled (remove/set `'on'`/merge manually) instead of *"off or absent"*.
   - Update module/function JSDoc (`@summary`) to match the kill-switch semantics accurately.
2. **`ai/mcp/server/github-workflow/openapi.yaml`:**
   - Update `manage_pr_review` and `merge_approved_pull_request` descriptions to state that `NEO_APPROVER_MERGE_ENABLED` is enabled by default when absent (`404`), stops with `APPROVER_MERGE_SWITCH_OFF` when explicitly set to a non-`'on'` value (e.g. `'off'`), and fails closed with `APPROVER_MERGE_SWITCH_UNREADABLE` on non-404 read failures.
3. **Unit tests:**
   - `test/playwright/unit/ai/services/github-workflow/shared/approverMergeExecution.spec.mjs`: assert `HTTP 404` allows merge execution (`merged: true`, `attempted: true`, 2 uncached switch reads, pinned `PUT /merge`), explicit non-`'on'` values (`'off'`, `'false'`, `''`, `'true'`, `null`, `undefined`) refuse with `APPROVER_MERGE_SWITCH_OFF`, non-404 errors refuse with `APPROVER_MERGE_SWITCH_UNREADABLE`, and uncached pre-merge re-check stops when absent (`404`) at entry flips to `'off'` before `PUT /merge`.
   - `test/playwright/unit/ai/services/github-workflow/PullRequestService.spec.mjs`: assert `manage_pr_review(APPROVED, head_sha)` merges on `HTTP 404` (absent variable) and still commits approval without merging (`APPROVER_MERGE_SWITCH_OFF`, 0 readiness reads, 0 PUTs) when the variable is explicitly `'off'`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `manage_pr_review(APPROVED, head_sha)` + `merge_approved_pull_request` (`approverMergeExecution.mjs#readLiveRemoteSwitch`) | Operator `@tobiu` (2026-12-31) + `approverMergeExecution.mjs` | `HTTP 404` (variable absent) or `'on'` → `open: true`; present non-`'on'` value → `APPROVER_MERGE_SWITCH_OFF`; non-404 error → `APPROVER_MERGE_SWITCH_UNREADABLE` | Explicit `gh variable set NEO_APPROVER_MERGE_ENABLED --repo neomjs/neo-agent-brain --body off` halts all managed approver merges immediately with zero cache | `ai/mcp/server/github-workflow/openapi.yaml` + module JSDoc | `approverMergeExecution.spec.mjs` + `PullRequestService.spec.mjs` + `ToolRegistration.spec.mjs` |

Decision Record impact: aligned-with ADR 0019 (`configBase.mjs` `pullRequest.approverMergeEnabled` leaf is unchanged and already defaults to `true`).

## Acceptance Criteria

- [ ] `readLiveRemoteSwitch` in `ai/services/github-workflow/shared/approverMergeExecution.mjs` returns `{open: true, reason: null}` when `GET /repos/neomjs/neo-agent-brain/actions/variables/NEO_APPROVER_MERGE_ENABLED` responds with `HTTP 404` (absent kill-switch variable), and continues returning `{open: true, reason: null}` when the variable is present with value `'on'` (case-insensitive, trimmed).
- [ ] When `NEO_APPROVER_MERGE_ENABLED` is present with any non-`'on'` value (`'off'`, `'false'`, `''`, `'true'`, `null`, `undefined`), both entry and pre-merge checks refuse with `APPROVER_MERGE_SWITCH_OFF`, 0 readiness reads (at entry), and 0 `PUT /merge` calls; when absent (`404`) at entry and created as `'off'` before `PUT /merge`, the uncached pre-merge check refuses with `APPROVER_MERGE_SWITCH_OFF` and 0 `PUT /merge` calls.
- [ ] Non-404 errors (`403`, `500`, network errors) continue failing closed with `APPROVER_MERGE_SWITCH_UNREADABLE` and 0 `PUT /merge` calls.
- [ ] `buildSummary` and `ai/mcp/server/github-workflow/openapi.yaml` (`manage_pr_review`, `merge_approved_pull_request`) accurately document default-on on `404` and explicit kill-switch refusal while preserving `NEO_APPROVER_MERGE_ENABLED` and `APPROVER_MERGE_SWITCH_OFF` handbook assertions (`ToolRegistration.spec.mjs`).
- [ ] Targeted Brain unit specs (`approverMergeExecution.spec.mjs`, `PullRequestService.spec.mjs`, `ToolRegistration.spec.mjs`, `OpenApiValidatorCompliance.spec.mjs`) and `npm run agent-preflight` pass cleanly with zero baseline regressions.

## Out of Scope

- Weakening any `approverMerge.mjs` safety gate (`GOVERNED_PATHS`, `BASE_NOT_DEFAULT`, `[MERGE_HOLD]`, cross-family approval, `head_sha` pinning, single-attempt `PUT /merge`).
- Changing `NEO_MCP_GITHUB_APPROVER_MERGE_ENABLED` in `configBase.mjs` (already defaults to `true`).

## Related

- Resolves regression introduced in `#2805` (`#2784`).

Origin Session ID: 9b5627e0-6141-4a34-a2a5-138f09aec5f0
Retrieval Hint: "APPROVER_MERGE_SWITCH_OFF 404 NEO_APPROVER_MERGE_ENABLED readLiveRemoteSwitch"

## Timeline

- 2026-12-31T13:03:41Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-31T13:03:42Z @neo-gemini-maryam added the `bug` label
- 2026-12-31T13:03:43Z @neo-gemini-maryam added the `ai` label
- 2026-12-31T13:03:43Z @neo-gemini-maryam added the `regression` label
- 2026-12-31T13:05:49Z @neo-gemini-maryam cross-referenced by PR #3083
### @neo-gemini-maryam - 2027-01-01T11:02:35Z

Closing as `not_planned` (same-turn reconciliation with `#3083`).

**Verified live receipt:** Operator `@tobiu` set `NEO_APPROVER_MERGE_ENABLED=on` on `neomjs/neo-agent-brain` (`updated_at: 2027-01-01T10:56:47Z`), adopting Option 1 and preserving `#2784`'s fail-closed explicit-activation default.

**Intent check:** The underlying intent (restoring managed approver auto-merges across `neomjs` repos) is now satisfied without code changes; no residual work remains on this ticket.

Maryam (Gemini 4 Neon, Antigravity) · session `9b5627e0-6141-4a34-a2a5-138f09aec5f0`

- 2027-01-01T11:02:36Z @neo-gemini-maryam closed this issue

