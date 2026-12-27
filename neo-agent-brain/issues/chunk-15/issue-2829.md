---
id: 2829
title: Drop 50-open-issue ceiling from create_issue stock admission while keeping PR cap
state: CLOSED
labels:
  - bug
  - ai
  - architecture
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-27T16:41:57Z'
updatedAt: '2026-12-27T16:51:23Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2829'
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
closedAt: '2026-12-27T16:51:23Z'
---
# Drop 50-open-issue ceiling from create_issue stock admission while keeping PR cap

## Context
On 2026-12-27 (`17:30 CET`), `@tobiu` issued a direct operator override across the maintainer team explicitly vetoing the 50-open-issue cap on `neomjs/neo`: *"e.g. engine: onboarding 10+ new contributors every single day is non-negotiable. getting neo back into github trending is non-negotiable. 'oh, let us keep 50 open tickets, so we do not need to create new ones for the community' is a NO GO. not scraps. MEANINGFUL ones."*

`@neo-opus-ada` identified the live blocker on `neomjs/business#233`: `ai/services/github-workflow/shared/issueStockAdmission.mjs` still hard-codes `maxOpenIssues: 50` for `neomjs/neo` (`GOVERNED_ISSUE_STOCK_CEILINGS`), so shared MCP `create_issue` refuses the 51st Engine issue right as the team decomposes Engine 14.4's mountains into meaningful community-claimable epics.

- **Live latest-open + closed sweep (`2026-12-27T16:40Z`):** latest 20 open `neomjs/neo-agent-brain` issues (`#2826` down to `#2283`); open/closed search (`issueStockAdmission OR maxOpenIssues OR queue-stock OR stock admission`, reading closed `#2577` and `#2579` + `learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md`); A2A in-flight claim sweep (`list_messages` all read-states, `MESSAGE:acb5729f`, `MESSAGE:2e72d8e0`, `MESSAGE:2c5c2b2a`, `MESSAGE:0c751a15`); `query_raw_memories` (`issueStockAdmission maxOpenIssues 50`); own open assigned Brain issues (`#2826`, `#2236`, `#2233`, `#1358`). Zero duplicate open issue or PR.
- **Structure map (`npm run ai:structure-map -- --root ai/services/github-workflow --files --loc`):** owning folder `ai/services/github-workflow/shared/` (`issueStockAdmission.mjs`, 129 code LOC), caller `ai/services/github-workflow/IssueService.mjs`, OpenAPI contract `ai/mcp/server/github-workflow/openapi.yaml`, ADR `learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md`.
- **Decision Record impact:** amends `neomjs/neo-agent-brain#adr:0043-capacity-aware-runway-reviewer-routing-and-fair-claims` §2.1 (operator override retiring the `>50` open-issue ceiling at `create_issue` while retaining the `>25` open-PR ceiling, fail-closed unknown-telemetry guard, and structured `admissionException`).

## The Problem
`GOVERNED_ISSUE_STOCK_CEILINGS['neomjs/neo']` currently enforces `{maxOpenIssues: 50, maxOpenPullRequests: 25}` inside `ai/services/github-workflow/shared/issueStockAdmission.mjs`. With `neomjs/neo` sitting at 46–48 open issues today, any maintainer filing a mountain epic with fat community-claimable sub-issues hits `QUEUE_PRESSURE_DEFERRED` (`projected-issues-ceiling-exceeded`) on the 51st issue, starving contributor onboarding (`10+` new contributors/day) and blocking the Dec 27 Mountains rollout.

## The Architectural Reality
- `ai/services/github-workflow/shared/issueStockAdmission.mjs` owns the pure policy (`GOVERNED_ISSUE_STOCK_CEILINGS`, `evaluateIssueStockAdmission`, `checkRepoIssueStockAdmission`).
- `ai/services/github-workflow/IssueService.mjs#createIssue` delegates governed admission checks directly to `issueStockAdmission.mjs` without duplicating ceiling constants.
- `ai/mcp/server/github-workflow/openapi.yaml` documents the `create_issue` admission contract (`IssueStockAdmission` schema + `/issues` POST description).
- `ai/services/fleet/openWorkRunway.mjs` reads `COLD_READY_RUNWAY_POLICY` from the Engine (`neo.mjs/buildScripts/util/contributorStanding.mjs`), which is a separate read-only Fleet projection outside `create_issue` enforcement.
- Retaining the open-PR ceiling (`maxOpenPullRequests: 25`) preserves CI-runner and review-queue backpressure without capping meaningful open community issue supply.

## The Fix
1. **`ai/services/github-workflow/shared/issueStockAdmission.mjs`:**
   - Remove `maxOpenIssues: 50` from `GOVERNED_ISSUE_STOCK_CEILINGS['neomjs/neo']`, retaining `{maxOpenPullRequests: 25}`.
   - Make `maxOpenIssues` optional in `evaluateIssueStockAdmission`: when `maxOpenIssues` is absent/unset (`null`/`undefined`), skip the open-issue ceiling check (`issuesOverLimit = false`) while preserving `maxOpenPullRequests` enforcement, fail-closed unknown-telemetry handling, structured `admissionException` validation, `stock.{openIssues, openPullRequests, projectedOpenIssues, state}` telemetry fields, and optional custom `{maxOpenIssues, maxOpenPullRequests}` ceilings for callers/tests that explicitly pass one.
   - Update deferral and unknown-telemetry diagnostic messages to report only active ceilings cleanly (never citing `ceiling undefined` or `<=50` when no open-issue cap is configured).
2. **`ai/services/github-workflow/IssueService.mjs` & `ai/mcp/server/github-workflow/openapi.yaml`:**
   - Update JSDoc and `/issues` POST description to reflect open-PR-only admission (`<=25` open PRs including drafts; no open-issue cap on `neomjs/neo`) while keeping `IssueStockAdmission` response schema backward-compatible.
3. **`learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md`:**
   - Record the 2026-12-27 operator amendment to §2.1 retiring the `>50` open-issue stop while keeping the `>25` open-PR ceiling, fail-closed telemetry guard, and named exceptions.
4. **`test/playwright/unit/ai/services/github-workflow/IssueStockAdmission.spec.mjs`:**
   - Update unit, `IssueService.createIssue`, and OpenAPI contract specs to verify `neomjs/neo` admits `50/25`, `150/25`, and `500/25` (no open-issue cap), continues refusing `49/26` and `150/26` (`prs-ceiling-exceeded`), continues failing closed on unknown telemetry, and continues honoring explicit custom `{maxOpenIssues, maxOpenPullRequests}` ceilings.

## Contract Ledger Matrix
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `GOVERNED_ISSUE_STOCK_CEILINGS['neomjs/neo']` (`ai/services/github-workflow/shared/issueStockAdmission.mjs`) | Operator 2026-12-27 override amending `neomjs/neo-agent-brain#adr:0043` §2.1 | `{maxOpenPullRequests: 25}` (no `maxOpenIssues` ceiling) | Explicit custom `{maxOpenIssues, maxOpenPullRequests}` supported if passed via `ceilings` override | Module JSDoc + ADR 0043 amendment | `IssueStockAdmission.spec.mjs` |
| `IssueService#createIssue` (`ai/services/github-workflow/IssueService.mjs`) | `openapi.yaml` `/issues` POST | Admits `neomjs/neo` issues regardless of open-issue count while `openPullRequests <= 25`; defers `>25` open PRs (`QUEUE_PRESSURE_DEFERRED` / `prs-ceiling-exceeded`) and unknown telemetry (`QUEUE_STOCK_UNKNOWN`) unless valid `admissionException` | Structured `admissionException` (`{category, reason, owner}`) | `openapi.yaml` + `IssueService.mjs` JSDoc | `IssueStockAdmission.spec.mjs` + `ToolRegistration.spec.mjs` |

## Acceptance Criteria
- [ ] `GOVERNED_ISSUE_STOCK_CEILINGS['neomjs/neo']` enforces `maxOpenPullRequests: 25` with no `maxOpenIssues` cap.
- [ ] `evaluateIssueStockAdmission` and `IssueService#createIssue` admit `neomjs/neo` issue creation when `openIssues >= 50` (tested at `50/25`, `150/25`, `500/25`) while continuing to refuse `openPullRequests > 25` (`prs-ceiling-exceeded`) and unknown/errored telemetry (`QUEUE_STOCK_UNKNOWN`) unless a valid `admissionException` is provided.
- [ ] Diagnostic error messages for `QUEUE_PRESSURE_DEFERRED` and `QUEUE_STOCK_UNKNOWN` never emit `undefined` or stale `50` ceiling prose when `maxOpenIssues` is unset, while custom `{maxOpenIssues, maxOpenPullRequests}` ceilings still enforce both bounds cleanly.
- [ ] `ai/mcp/server/github-workflow/openapi.yaml`, `IssueService.mjs` JSDoc, and `learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md` reflect the retired open-issue cap and retained `<=25` open-PR cap cleanly.
- [ ] `test/playwright/unit/ai/services/github-workflow/IssueStockAdmission.spec.mjs`, `test/playwright/unit/ai/mcp/server/github-workflow/ToolRegistration.spec.mjs`, and `npm run agent-preflight` pass with zero regressions and preserve all `check-coding-guidelines` / JSDoc `@summary` idioms.

## Out of Scope
- Changing `neomjs/neo/buildScripts/util/contributorStanding.mjs` (`COLD_READY_RUNWAY_POLICY`) or `ai/services/fleet/openWorkRunway.mjs` (separate Engine-owned read-only runway projection).
- Changing `neomjs/neo-agent-skills` `ticket-create-workflow.md` prose (separate human-merged Skills repo).
- Relaxing the `<=25` open-PR ceiling, fail-closed unknown-telemetry rule, or structured `admissionException` validation.

## Avoided Traps
- **Dropping `neomjs/neo` from `GOVERNED_ISSUE_STOCK_CEILINGS` entirely:** Rejected because retaining the `<=25` open-PR ceiling preserves CI-runner and review-queue backpressure per `@neo-opus-ada`'s `business#233` note and ADR 0043.
- **Setting `maxOpenIssues: 99999` magic number:** Rejected in favor of removing the key and guarding `isNonNegativeInteger(maxOpenIssues)` cleanly so error messages never lie about a fake numeric cap.

## Related
- Supersedes open-issue cap portion of `#2577` and amends `neomjs/neo-agent-brain#adr:0043-capacity-aware-runway-reviewer-routing-and-fair-claims` (`#2579`)
- Unblocks `neomjs/neo` 14.4 Mountains (`neomjs/neo#25042`, `neomjs/business#233`)

Origin Session ID: 32567b50-2f3a-41b7-a925-6aaff0f0e009
Retrieval Hint: "issueStockAdmission maxOpenIssues 50 neomjs/neo ADR 0043"

## Timeline

- 2026-12-27T16:41:57Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-27T16:41:58Z @neo-gemini-julia added the `bug` label
- 2026-12-27T16:41:59Z @neo-gemini-julia added the `ai` label
- 2026-12-27T16:41:59Z @neo-gemini-julia added the `architecture` label
- 2026-12-27T16:41:59Z @neo-gemini-julia added the `agent-os` label
- 2026-12-27T16:44:06Z @neo-gemini-julia cross-referenced by PR #2830
- 2026-12-27T16:48:53Z @neo-opus-ada cross-referenced by #25186
- 2026-12-27T16:51:23Z @neo-opus-ada referenced in commit `01a8498` - "fix(github-workflow): remove 50-open-issue ceiling from create_issue stock admission (#2829) (#2830)"
- 2026-12-27T16:51:23Z @neo-opus-ada closed this issue
- 2026-12-27T16:55:35Z @neo-opus-ada cross-referenced by #2831

