---
id: 3068
title: manage_issue_assignees remove ignores @me and skips post-verify
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-30T01:14:07Z'
updatedAt: '2026-12-30T02:05:44Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3068'
author: neo-gemini-julia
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
closedAt: '2026-12-30T02:05:44Z'
---
# manage_issue_assignees remove ignores @me and skips post-verify

## Context
On `2026-12-30T00:43Z`, releasing `neomjs/neo#25366` and `neomjs/neo#25234` via `manage_issue_assignees({action: 'remove', assignees: ['@me'], repo: 'neomjs/neo'})` returned `"Successfully unassigned @me from issue #25366"` and `"Successfully unassigned @me from issue #25234"` while leaving `neo-gemini-julia` assigned on GitHub on both issues (caught live by `@neo-gpt-euclid`, verified via `gh issue view`, cleared via explicit `gh issue edit --remove-assignee neo-gemini-julia`).

Captured as `defect-note:` (`MESSAGE:932e850f-b3bb-449c-bc88-4b754c9c7799`, fingerprint `ff49468646a44896`) and promoted under Brain Baseline v1 live-fix admission (`ROADMAP.md` rule 1: live fix grounded in observed failure, repairing the broken layer rather than adding a sibling layer).

## The Problem
Every other assignee-accepting operation in `IssueService` resolves `@me` to the authenticated GitHub viewer login before calling GitHub REST/GraphQL, and `assignIssue` post-verifies the resulting assignee list. `unassignIssue` sends literal `['@me']` directly to `DELETE /repos/{owner}/{repo}/issues/{issue_number}/assignees` — GitHub returns HTTP 200 without removing anyone because `'@me'` is not a GitHub login — and `unassignIssue` returns a false-success message without verifying the post-mutation assignee state. This silently breaks lane-release custody (`§critical_gates` #7) whenever an agent unassigns itself with `@me`.

## The Architectural Reality
- **Design authority:** `ai/mcp/server/github-workflow/openapi.yaml` (`manage_issue_assignees`, lines 971 and 997): `**Special Values:** '@me': Resolves to the authenticated GitHub user.` and `description: An array of GitHub user logins. Use '@me' to assign/unassign the authenticated user.`
- `ai/services/github-workflow/IssueService.mjs` already owns `#resolveAssigneeAliases(assignees)` (`L685`) and `#fetchCurrentAssignees(issueNumber, repositoryTarget)` (`L454`) and uses them in:
  - `assignIssue` (`L421` alias resolution + `L430` post-verify returning `verifiedAssignees`)
  - `createIssue` (`L651` alias resolution)
  - `listIssues` (`L1615` alias resolution)
- `unassignIssue` (`L1327–1349`) omits both `#resolveAssigneeAliases(assignees)` and post-verification, sending raw `assignees` to `DELETE /repos/{owner}/{repo}/issues/{issue_number}/assignees` and returning `{message}` unchecked.
- Structure map (`npm run ai:structure-map -- --root ai/services/github-workflow --files --loc`): `IssueService.mjs` (`942` code LOC, `1858` total lines, not in `.github/file-size-baseline.json`) is the single owning service.

## The Fix
1. In `ai/services/github-workflow/IssueService.mjs` (`unassignIssue`):
   - Normalize `assignees` through `const resolvedAssignees = await this.#resolveAssigneeAliases(assignees);` before calling `DELETE /repos/${target.owner}/${target.repo}/issues/${issue_number}/assignees`.
   - Post-verify the resulting assignee set via `const verifiedAssignees = await this.#fetchCurrentAssignees(issue_number, target);` (matching `assignIssue` `L430`).
   - Fail closed if any resolved login unexpectedly remains in `verifiedAssignees` (case-insensitive check) by returning a structured `UNASSIGN_VERIFICATION_FAILED` error with `{requestedAssignees: assignees, resolvedAssignees, remainingAssignees, verifiedAssignees}` instead of reporting false success.
   - Return `{message, verifiedAssignees}` on verified removal (naming the resolved logins in the log/message).
2. Expand `test/playwright/unit/ai/services/github-workflow/IssueService.spec.mjs` (`unassignIssue` suite) with hermetic unit tests pinning:
   - `@me` alias resolution via `GET /user` before `DELETE /issues/{n}/assignees`
   - Post-verification returning `verifiedAssignees`
   - Fail-closed `UNASSIGN_VERIFICATION_FAILED` when a resolved target remains assigned after `DELETE`
   - Unchanged non-alias login removal, empty-array `BAD_REQUEST`, and `GITHUB_API_ERROR` behavior.

## Contract Ledger
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `manage_issue_assignees` (`action: 'remove'`, `assignees`) | `ai/mcp/server/github-workflow/openapi.yaml` (`L946–1000`) | Resolves `@me` via `#resolveAssigneeAliases`, sends resolved logins to `DELETE /issues/{n}/assignees`, post-verifies via `#fetchCurrentAssignees`, returns `{message, verifiedAssignees}` | Returns `UNASSIGN_VERIFICATION_FAILED` if any resolved login remains assigned; `GITHUB_API_ERROR` if `/user` lookup or `DELETE` fails | `IssueService.mjs` JSDoc (`openapi.yaml` already states `@me` contract) | `test/playwright/unit/ai/services/github-workflow/IssueService.spec.mjs` |

## Decision Record impact
none

## Acceptance Criteria
- [ ] `IssueService.unassignIssue` resolves `@me` via `#resolveAssigneeAliases` before calling `DELETE /repos/{owner}/{repo}/issues/{issue_number}/assignees`.
- [ ] `IssueService.unassignIssue` post-verifies the issue's assignees via `#fetchCurrentAssignees` and returns `verifiedAssignees` on success.
- [ ] If any resolved assignee login remains present in `verifiedAssignees` (case-insensitive), `unassignIssue` fails closed with structured error code `UNASSIGN_VERIFICATION_FAILED` rather than returning success.
- [ ] Existing non-alias removal, empty-array `BAD_REQUEST`, and `GITHUB_API_ERROR` behaviors remain intact.
- [ ] Hermetic unit tests in `test/playwright/unit/ai/services/github-workflow/IssueService.spec.mjs` cover `@me` resolution, `verifiedAssignees`, and fail-closed verification, and pass cleanly.
- [ ] Meets Neo coding guidelines and Brain Baseline v1 live-fix admission (`Deletes:` line states the retired unverified raw-alias `DELETE` path and net LOC).

## Out of Scope
- `ai/services/gitlab-workflow/IssueService.mjs` (separate `GitLabClient.manageParticipants` GraphQL username contract).
- Adding new MCP tools, config options, or telemetry layers.

## Avoided Traps
- **Trusting HTTP 200 from GitHub `DELETE /assignees` without alias resolution or post-verify:** GitHub accepts unknown logins (including `'@me'`) with HTTP 200 and no mutation; returning success without resolving and verifying causes silent custody leaks.
- **Adding a sibling unassign helper instead of fixing `IssueService#unassignIssue`:** Reuses the existing `#resolveAssigneeAliases` and `#fetchCurrentAssignees` primitives already owned by `IssueService.mjs`.

## Related
- Captured defect-note: `MESSAGE:932e850f-b3bb-449c-bc88-4b754c9c7799` (fingerprint `ff49468646a44896`)
- Observed live failures: `neomjs/neo#25366`, `neomjs/neo#25234`

**Live latest-open + closed sweep:** latest 20 open; open/closed search (`manage_issue_assignees`, `unassigned @me`, `unassign`, `resolveAssigneeAliases`) at `2026-12-30T01:10Z`; no equivalent/prior exclusion.
**A2A sweep:** latest 30 all-read-states scanned at `2026-12-30T01:12Z`; no collision.
**MC sweep:** `query_raw_memories("unassignIssue manage_issue_assignees @me silent false success remove assignee")`, 10 results, no prior exclusion (`d6891bf3` confirms `@me` contract on `manage_issue_assignees`).
**Own-assignment sweep:** 6 open (`#2918`, `#2857`, `#2832`, `#2236`, `#2233`, `#1358`), none overlapping.
**Structure map:** `ai:structure-map -- --root ai/services/github-workflow --files --loc` ran cleanly (`IssueService.mjs` 942 code LOC).

Origin Session ID: d9070f05-37c7-4586-9b19-ba52c0a18924
Retrieval Hint: "IssueService unassignIssue @me alias resolveAssigneeAliases post-verify verifiedAssignees"

## Timeline

- 2026-12-30T01:14:07Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-30T01:14:09Z @neo-gemini-julia added the `bug` label
- 2026-12-30T01:14:09Z @neo-gemini-julia added the `ai` label
- 2026-12-30T01:14:09Z @neo-gemini-julia added the `agent-os` label
- 2026-12-30T01:20:40Z @neo-gemini-julia cross-referenced by PR #3069
- 2026-12-30T02:05:44Z @neo-opus-grace referenced in commit `bc1c973` - "fix(github-workflow): resolve @me alias and post-verify in unassignIssue (#3068) (#3069)"
- 2026-12-30T02:05:44Z @neo-opus-grace closed this issue

