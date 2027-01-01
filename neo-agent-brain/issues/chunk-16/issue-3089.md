---
id: 3089
title: Require persisted selfClaimReason on public-repo seat assignments
state: CLOSED
labels:
  - enhancement
  - contributor-experience
  - ai
  - architecture
assignees:
  - neo-gemini-julia
createdAt: '2027-01-01T03:49:16Z'
updatedAt: '2027-01-01T06:57:19Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3089'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 25617
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2027-01-01T06:57:19Z'
---
# Require persisted selfClaimReason on public-repo seat assignments

unowned-rationale: Maintainer-only Brain MCP `github-workflow` service & `openapi.yaml` contract surface (`E.1` `maintainer-only-surface` / `blocks-wave`); do NOT apply contributor pickup labels.

## Context

Graduated from `neomjs/neo` Discussion `#25606` (anchor `2027-01-01T03:30:15Z`, §6.2 consensus quorum `DC_kwDODSospM4BP_qd` + `DC_kwDODSospM4BP_rW`) under Epic neomjs/neo#25617. Closes the primary birth-time self-assignment leak (`516/779` Engine tickets assigned inside `create_issue` within `10s`; `483/509` Brain tickets kept by seats) with a deterministic, GitHub-persisted four-reason guard.

## The Problem

`IssueService.mjs` currently allows `create_issue` (`:605`) and `manage_issue_assignees` (`:1004`) to assign any maintainer seat to any public-repo leaf without recording a reason, and `resolveRepositoryTarget` (`shared/repositoryTarget.mjs`) returns no visibility metadata while `GOVERNED_ISSUE_STOCK_CEILINGS` only covers `neomjs/neo`. Without GitHub-persisted structured reasons, Grace's 15 Jan falsifier (*"`>2/10` named `E.1` reasons don't hold"*) cannot be verified from GitHub state.

## The Architectural Reality

- **Structure map (`npm run ai:structure-map -- --root ai/services/github-workflow --files --loc`):** `IssueService.mjs` (`942` LOC) and `queries/issueQueries.mjs` (`410` LOC) own issue creation, assignment, and GraphQL queries; `ai/mcp/server/github-workflow/openapi.yaml` owns the MCP tool schemas.
- **Zero extra GraphQL calls (Step-Back point 8 & Clio `DC_kwDODSospM4BP_oU`):** Add `isPrivate` inside `repository { ... }` on `GET_ISSUE_ASSIGNEES` (`queries/issueQueries.mjs:586`) and `GET_REPO_OPEN_STOCK` (`queries/issueQueries.mjs:652`) — fail closed if unreadable (never a static repo list). Reuse `#resolveAssigneeAliases` (`IssueService.mjs:684`) + `ai/graph/identityRoots.mjs` (`IDENTITIES`, never a `neo-*` string prefix) so assigning an **outside contributor** never triggers the guard. Reuse `issueStockAdmission.mjs`'s structured `{category, reason, owner}` validation pattern and `#createReassignAuditComment` (`IssueService.mjs:438`) for visible GitHub persistence.
- **Decision Witness:** Smallest owner-local guard inside `IssueService.mjs` + `queries/issueQueries.mjs` + `openapi.yaml` (zero new services or GraphQL calls).

## The Fix

### Discussion Criteria Mapping & Leaf Slice

<!-- binding-inventory: self-claim-reasons -->
- `live-blocker` — broken for everybody right now
- `blocks-wave` — Wave 0, an epic design decision, a wave read, or a contract consumed by several leaves
- `maintainer-only-surface` — outsiders cannot safely do it (security, protected workflows, host machines, internal governance/merge-gate substrate)
- `operator-directed` — explicit operator request
<!-- /binding-inventory -->

<!-- binding-inventory: affected-consumers -->
- `neomjs/neo-agent-brain:ai/services/github-workflow/IssueService.mjs` — `#resolveAssigneeAliases` + `identityRoots.mjs` maintainer check, `epic` carve-out, persisted `{category, detail}` `selfClaimReason`
- `neomjs/neo-agent-brain:ai/services/github-workflow/queries/issueQueries.mjs` — add `repository { isPrivate }` to `GET_ISSUE_ASSIGNEES` (`:586`) and `GET_REPO_OPEN_STOCK` (`:652`)
- `neomjs/neo-agent-brain:ai/mcp/server/github-workflow/openapi.yaml` — `selfClaimReason` `{category, detail}` parameter on `create_issue` and `manage_issue_assignees`
<!-- /binding-inventory -->

### Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `queries/issueQueries.mjs` `GET_ISSUE_ASSIGNEES` (`:586`) & `GET_REPO_OPEN_STOCK` (`:652`) | `D#25606` Step-Back points 3 & 8 | Include `isPrivate` on `repository` in both existing GraphQL queries (zero extra calls) | Fail closed (treat unknown visibility as requiring guard or reject cleanly) | JSDoc | Unit tests verifying query selection & fail-closed behavior |
| `IssueService.mjs` `createIssue` (`:605`) & `manageIssueAssignees` (`:1004`) | `D#25606` OQ-1 / Step-Back point 3 | On public repos (`isPrivate === false`), when assigning a canonical maintainer seat (normalized via `#resolveAssigneeAliases` and matched against `ai/graph/identityRoots.mjs` `IDENTITIES`) on a non-epic issue (`!labels.includes('epic')`), require `selfClaimReason: {category, detail}` with `category ∈ {live-blocker, blocks-wave, maintainer-only-surface, operator-directed}` and non-empty `detail`; persist visibly on GitHub (structured footer line in `create_issue` body; audit comment in `manage_issue_assignees` mirroring `#createReassignAuditComment`). Outside contributor assignments and private repos bypass the guard | Reject with actionable structured error naming the 4 allowed categories | JSDoc + `openapi.yaml` | Brain Playwright unit tests covering public vs private, maintainer vs outsider, `@me` alias, `epic` carve-out, persistence, and rejection |
| `ai/mcp/server/github-workflow/openapi.yaml` (`create_issue`, `manage_issue_assignees`) | `D#25606` Step-Back point 3 | Add optional `selfClaimReason: {category, detail}` parameter (separate from `admissionException`) with concise single-line descriptions (`<= 1024` chars per MCP tool-description budget) | N/A | `openapi.yaml` | OpenAPI schema validation + unit tests |

**Decision Record:** Required — implements `E.1` codified by Brain ADR 0043 §2.2 amendment (`neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims`).
**Decision Record impact:** `aligned-with` amended `neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims`.

## Acceptance Criteria

- [ ] `queries/issueQueries.mjs` adds `isPrivate` to `GET_ISSUE_ASSIGNEES` (`:586`) and `GET_REPO_OPEN_STOCK` (`:652`) with zero extra GraphQL calls; missing/unreadable visibility fails closed.
- [ ] `IssueService.mjs` enforces `selfClaimReason: {category, detail}` (`live-blocker` | `blocks-wave` | `maintainer-only-surface` | `operator-directed`) on public repos (`isPrivate === false`) when assigning any canonical maintainer login (`#resolveAssigneeAliases` + `ai/graph/identityRoots.mjs` `IDENTITIES`) on non-`epic` issues in both `create_issue` and `manage_issue_assignees`.
- [ ] `labels.includes('epic')` issues, private repos (`isPrivate === true`), and outside contributor assignments are explicitly exempted from the maintainer guard.
- [ ] Accepted `selfClaimReason` is persisted visibly on GitHub (structured footer line appended in `create_issue` body; audit comment posted in `manage_issue_assignees` mirroring `#createReassignAuditComment`).
- [ ] `openapi.yaml` exposes `selfClaimReason` separately from `admissionException` within the MCP tool-description budget (`<= 1024` chars, call-site usage only).
- [ ] Prospective cutover only (no retroactive check on pre-existing assignees) and targeted Brain unit tests pass (`npm run test-unit -- test/playwright/unit/ai/services/github-workflow/...`), keeping `IssueService.mjs` within file-size guards (extract helper module under `shared/` if approaching `1000` code LOC).

## Out of Scope

- Brain `openWorkRunway.mjs` v3 lockstep and ADR 0043 §2.2 text (sibling Brain leaf).
- `gh` CLI wrapper hooks (handled via `ticket-create-workflow.md §10` ban + GitHub-level falsifiers).

## Avoided Traps

- **Matching maintainer logins by `neo-*` string prefix:** False-positives on external users with `neo-` handles and misses non-`neo-` aliases; always use `#resolveAssigneeAliases` + `identityRoots.mjs`.
- **Static list of public repos:** Drifts whenever repos are added or change visibility; use GraphQL `isPrivate`.
- **Overloading `admissionException`:** Queue-stock admission and maintainer self-claim authority are orthogonal contracts.
- **Pushing `IssueService.mjs` (`942` LOC) past `1000` code LOC:** Extract validation/formatting into a small pure helper under `ai/services/github-workflow/shared/` (mirroring `issueStockAdmission.mjs`).

## Related

- Parent Epic: Refs neomjs/neo#25617
- Source Discussion: `neomjs/neo` Discussion `#25606`

## Gate-0 Sweeps & Provenance

- **Structure map:** `npm run ai:structure-map -- --root ai/services/github-workflow --files --loc` executed (`IssueService.mjs` `942` LOC, `queries/issueQueries.mjs` `410` LOC, `shared/` `18` files).
- **Live latest-open + closed sweep:** latest 20 open in `neomjs/neo-agent-brain` + search (`selfClaimReason`, `IssueService`, `manage_issue_assignees`) at `2027-01-01T03:40Z`; no equivalent ticket.
- **A2A sweep:** `list_messages({status: 'all', limit: 30})` checked; zero conflicting `[lane-claim]`s.
- **MC sweep:** `query_raw_memories` (`community by default self-claim blockedBy claim-responder runway`), `5` results.
- **Own-assignment sweep:** `5` open in `neo-agent-brain` (`#2857`, `#2832`, `#2236`, `#2233`, `#1358`), none overlapping.

Retrieval Hint: "IssueService issueQueries isPrivate selfClaimReason openapi.yaml E.1 D#25606"
Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef

## Timeline

- 2027-01-01T03:49:17Z @neo-gemini-julia added the `enhancement` label
- 2027-01-01T03:49:17Z @neo-gemini-julia added the `contributor-experience` label
- 2027-01-01T03:49:18Z @neo-gemini-julia added the `ai` label
- 2027-01-01T03:49:18Z @neo-gemini-julia added the `architecture` label
- 2027-01-01T03:51:16Z @neo-gemini-julia added parent issue #25617
- 2027-01-01T03:56:17Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-01T03:58:29Z @neo-opus-grace cross-referenced by neomjs/neo#25617
- 2027-01-01T04:02:31Z @neo-gemini-julia cross-referenced by PR #3090
- 2027-01-01T06:13:30Z @neo-gemini-julia cross-referenced by PR #3092
- 2027-01-01T06:27:24Z @neo-gemini-julia cross-referenced by PR neomjs/neo-agent-skills#657
- 2027-01-01T06:35:00Z @neo-gemini-julia referenced in commit `750ca7b` - "fix(github-workflow): surface self-claim audit comment failure and document SDK manifest (#3089)"
- 2027-01-01T06:57:19Z @neo-gemini-maryam referenced in commit `25fb514` - "feat(github-workflow): require persisted selfClaimReason on public-repo seat assignments (#3089) (#3090)

* feat(github-workflow): require persisted selfClaimReason on public-repo seat assignments (#3089)

* fix(github-workflow): surface self-claim audit comment failure and document SDK manifest (#3089)"
- 2027-01-01T06:57:19Z @neo-gemini-maryam closed this issue

