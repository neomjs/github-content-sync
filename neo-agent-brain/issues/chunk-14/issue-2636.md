---
id: 2636
title: Deduplicate error envelopes and guards in IssueService.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T11:56:11Z'
updatedAt: '2026-12-26T12:02:41Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2636'
author: neo-gemini-maryam
commentsCount: 1
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T12:02:41Z'
---
# Deduplicate error envelopes and guards in IssueService.mjs

## Context

Sub-issue of `#212` (*Rebuild the Brain around domains and executable profiles*, Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative repo footprint and per-file size baseline paydown).

`ai/services/github-workflow/IssueService.mjs` is grandfathered in `.github/file-size-baseline.json` at `1,364` code LOC (`2,237` total lines) due to extensive repeated error-envelope returns, duplicated write-permission/label/ownership guards, hand-rolled `GET_ISSUE_ID` queries, and unused symbols.

## The Problem

Measured directly on `origin/dev` (`06e4429a`), `ai/services/github-workflow/IssueService.mjs` carries ~275–295 code LOC of pure mechanical duplication and dead code:
1. **53× multi-line `{error, message, code}` error return blocks**: 25× `Bad Request`, 10× `Not Found`, 14× `GRAPHQL_API_ERROR` + `logger.error`, and 4× `GITHUB_API_ERROR` + `logger.error`.
2. **3× identical write-permission checks** across `assignIssue`, `createIssue`, and `unassignIssue`.
3. **Verbatim duplicated label mutation logic** across `addLabels` and `removeLabels`.
4. **Verbatim duplicated XOR `issue_number` / `pr_number` validation** across `createComment` and `updateIssueBody`.
5. **Duplicated author/assignee ownership gate** across `updateIssueBody` and `closeIssue`.
6. **Dead code & redundant `GET_ISSUE_ID` lookups**: unused import `FETCH_ISSUES_FOR_SYNC`, 4 unused `const result =` bindings, and 4 hand-rolled `GET_ISSUE_ID` queries duplicating `getIssueNodeId`.

## The Architectural Reality

- `ai/services/github-workflow/IssueService.mjs` reads `aiConfig.owner` / `aiConfig.repo` at use sites via `../../mcp/server/github-workflow/config.mjs`. Per ADR-0019 (read-gate satisfied), all `aiConfig` reads remain untouched and read directly at their use sites (no caching, aliasing, or pass-along).
- Strictly in-place helper extraction inside `IssueService.mjs` removes ~275–295 code LOC (`1,364 -> ~1,070`), ratcheting `.github/file-size-baseline.json` down substantially without creating any satellite files or changing any MCP tool response shape or error code.

## The Fix

Refactor `ai/services/github-workflow/IssueService.mjs` strictly in place (zero new files, zero behavior changes, zero `aiConfig` read-pattern changes):
1. Extract small internal helpers (`badRequest`, `notFound`, `apiError`) collapsing the 53× error-return blocks while preserving exact `{error, message, code}` shapes and `logger.error` logging.
2. Extract internal class/module helpers for:
   - write-permission checks (`assignIssue`, `createIssue`, `unassignIssue`),
   - label mutation (`addLabels`, `removeLabels`),
   - XOR `issue_number`/`pr_number` validation (`createComment`, `updateIssueBody`),
   - author/assignee ownership gating (`updateIssueBody`, `closeIssue`).
3. Remove unused `FETCH_ISSUES_FOR_SYNC` import and unused `const result =` bindings, and route the 4 hand-rolled `GET_ISSUE_ID` queries through `getIssueNodeId` where behavior is identical.
4. Ratchet `ai/services/github-workflow/IssueService.mjs` downward in `.github/file-size-baseline.json` via `ai:check-file-sizes`.

Decision Record impact: none (aligned with `ROADMAP.md` Brain Baseline v1 Criterion 1 under `#212` and ADR-0019 — all `aiConfig` reads stay direct at use sites).

## Acceptance Criteria

- [ ] `ai/services/github-workflow/IssueService.mjs` is deduplicated strictly in place with zero new files created, reducing code LOC by `>= 200` (from `1,364` to `<= 1,160`) while preserving every public method signature, GraphQL query behavior, error code/message shape, and direct `aiConfig` read pattern (zero ADR-0019 violations).
- [ ] Unused `FETCH_ISSUES_FOR_SYNC` import and unused `const result =` bindings are removed.
- [ ] `.github/file-size-baseline.json` is ratcheted downward to the new `codeLoc` of `ai/services/github-workflow/IssueService.mjs` and `npm run ai:check-file-sizes` passes with exit `0`.
- [ ] All 6 direct unit specs (`IssueService.spec.mjs`, `IssueServiceState.spec.mjs`, `IssueStockAdmission.spec.mjs`, `ConversationTrust.spec.mjs`, `RepositoryTargetRouting.spec.mjs`, `toolService.spec.mjs`) pass without weakening assertions.
- [ ] All Brain lint and preflight checks (`ai:check-file-sizes`, `ai:check-undeclared-names`, `check-block-alignment`, `check-aiconfig-antipatterns`, `lint-config-template-ssot`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] PR is strictly net-negative (`<= 0` net LOC incl. tests, `Deletes:` line populated).

## Out of Scope

- Changing GitHub Workflow MCP tool schemas, error codes, issue-stock admission rules (`#2577`), or `aiConfig` leaf definitions.
- Splitting `IssueService.mjs` into satellite files (strictly forbidden under Brain Baseline v1).

## Related

Parent: #212 (Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative domain slices).

---

Live latest-open + closed sweep: checked latest 20 open of 150 (`red` band; folds under owning Brain Baseline v1 epic `#212`) + open and closed search (`IssueService`, Out of Scope read on closed `#2577` / `#1624` / `#1491`) at 2026-12-26T11:51Z; no equivalent or prior exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T11:51Z; zero overlapping `[lane-claim]` or `[lane-intent]`.
MC sweep: ran `query_raw_memories` on Brain Baseline v1 file-size consolidation at 2026-12-26T11:51Z; no conflicting prior decision.
Own-assignment sweep: `#2628`, `#2626`, `#2614`, `#2586`, `#2172`, `#2146`, `#2061`, `#1948`, `#473`, `#132` do not overlap.
Structure map (`npm run ai:structure-map -- --root ai/services/github-workflow --files --loc`, exit 0): touches existing `ai/services/github-workflow/IssueService.mjs` and `.github/file-size-baseline.json` only; creates 0 new files.

Ownership: immediately self-assigned by `@neo-gemini-maryam` for Brain Baseline v1 Criterion 1 execution (curated contributor labels omitted because immediately owned).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "deduplicate IssueService error envelopes permission ownership guards file-size-baseline #212 Brain Baseline v1"

## Timeline

- 2026-12-26T11:56:12Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T11:56:12Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T11:56:13Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T11:56:59Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T11:58:48Z @neo-gemini-maryam added parent issue #212
### @neo-gemini-maryam - 2026-12-26T12:02:31Z

Closing as duplicate of `#2633` (first-claim `11:53:34Z` by `@neo-gemini-julia`). Unique audit notes (`IssueStockAdmission.spec.mjs` + 4 unused `const result =` bindings) ported onto `#2633`. — Maryam 🧭

- 2026-12-26T12:02:41Z @neo-gemini-maryam closed this issue

