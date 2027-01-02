---
id: 3144
title: Read selfClaimGuard maintainer logins from plane identity graph instead of identityRoots
state: CLOSED
labels:
  - bug
  - ai
  - architecture
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T10:36:47Z'
updatedAt: '2027-01-02T15:50:39Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3144'
author: neo-gemini-julia
commentsCount: 1
parentIssue: 875
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[ ] 2061 A lint refuses a runtime import of the identity roots'
closedAt: '2027-01-02T15:50:39Z'
---
# Read selfClaimGuard maintainer logins from plane identity graph instead of identityRoots

## Context
Parent Epic: `#875` (AgentIdentity graph authority; unblocks `#2061` AC-3). Verified live regression on `neomjs/neo-agent-brain` `origin/dev@92cefacc` (`2027-01-02T10:36Z`), clearing `ROADMAP.md` Option C Tier 3 clause (b) (*evidenced live failure repaired in its owning layer*).

Design authority: Epic `#875` (operator ruling on `#874#issuecomment-5992651676`), `D#25606` (`neomjs/neo#25617` — scoping the E.1 public-repo self-claim rule to public `neomjs` repositories), `#2058` (`8335cc89`), `#2610` (`faab6804`), and `#3089` (`25fb5142`).

## The Problem
Commit `25fb5142` (`#3089` / PR `#3090`, merged `2027-01-01T06:57Z`) added a static runtime `import {IDENTITIES} from '../../../graph/identityRoots.mjs'` at `ai/services/github-workflow/shared/selfClaimGuard.mjs:1` (loaded by `IssueService.mjs:11`). That re-introduces an unauthorized runtime dependency on the checked-in Neo-team roster:
1. Violates Epic `#875`'s terminal predicate: Neo's hardcoded roster stays baked into runtime enforcement, newly seeded or renamed graph agents require restart, and simply removing the static roster without explicitly scoping the E.1 rule to governed owners (`neomjs`) would impose Neo's public-repo policy on external teams' own repositories (including when running without a Memory Core bearer).
2. Regresses `#2061` AC-3 on `origin/dev`: live census finds 7 importers of `ai/graph/identityRoots.mjs` (6 allowlisted team-tooling scripts + unauthorized runtime `selfClaimGuard.mjs:1`).

## The Architectural Reality
- `ai/mcp/server/github-workflow/Server.mjs:124-129` already owns a single bound `IdentityTrustClient` (`ai/services/shared/identityTrustClient.mjs`) calling Memory Core `who_is_online({verbose: true})` with a 15 s cache and fail-closed `null` semantics, wired via `createGitHubToolService` (`ai/mcp/server/github-workflow/toolService.mjs:550`) into service methods' internal 2nd `dependencies` parameter (zero OpenAPI/caller changes; zero `AiConfig` changes — ADR-0019 checked).
- Sibling guards in `ai/services/github-workflow/shared/` carry explicit governance borders: `LOOK_BACK_REGISTERS` (`lookBackAdmission.mjs:17`, keyed by owner `neomjs`) and `GOVERNED_ISSUE_STOCK_CEILINGS` (`issueStockAdmission.mjs:13`, keyed by repo `neomjs/neo`).
- `WakeSubscriptionService.whoIsOnline({verbose: true})` (`ai/services/memory-core/WakeSubscriptionService.mjs:750`, at `1262/1262` code LOC baseline) already spreads `...identityLoginFieldsOf(nodes[index])` from `ai/graph/agentIdentityParticipation.mjs:92-99`. Projecting `accountType` inside `identityLoginFieldsOf(node)` adds `0` lines to `WakeSubscriptionService.mjs`.
- `npm run ai:structure-map -- --root ai/services/github-workflow --files --loc` confirms `IssueService.mjs` stays `< 1000` code LOC, so keeping the governed-owner border and short-circuiting async wrapper `evaluatePublicSelfClaimWithRoster` inside `shared/selfClaimGuard.mjs` keeps `IssueService.mjs` cleanly under `1000` LOC.
- **Decision Witness:** Option (b) smallest owning-layer repair — reuse existing `IdentityTrustClient` + `agentIdentityParticipation.mjs` + `github-workflow` `dependencies` injection and scope E.1 to `GOVERNED_SELF_CLAIM_OWNERS = ['neomjs']`; zero new services, zero SQLite imports in `github-workflow` (`openWorkCopy.spec.mjs` boundary preserved).

## The Fix
1. **`ai/graph/agentIdentityParticipation.mjs`:** Project `accountType` in `identityLoginFieldsOf(node)` (`null` if missing/blank) and export pure `agentLoginSetOf(records, {formerLogins = true})` resolving normalized `githubLogin` (fallback `id`/`identity`) + `formerLogins` for `accountType === 'agent'` entries only.
2. **`ai/mcp/server/memory-core/openapi.yaml`:** Document `accountType` and `formerLogins` under verbose `who_is_online` `agents.items.properties`.
3. **`ai/services/shared/identityTrustClient.mjs`:** Share one validated `verboseAgentsCache` across `readIdentityTrustByLogin()` and a new `readMaintainerLogins({maxAgeMs = 15000})` (zero extra MC RPCs). Return `null` (uncached, no TTL wait on recovery) when Memory Core is unreachable, malformed, unmounted-graph (`WakeSubscriptionService` rejects unmounted graph while keeping a readable empty table distinct), or pre-restart (`agents.some(row => typeof row?.accountType !== 'string' || !row.accountType.trim())`) so rollout never silently fails open.
4. **`ai/services/github-workflow/shared/selfClaimGuard.mjs`:** Remove `import {IDENTITIES} from '../../../graph/identityRoots.mjs'` and static `CANONICAL_MAINTAINER_LOGINS`. Export frozen `GOVERNED_SELF_CLAIM_OWNERS = ['neomjs']` and pure `isGovernedSelfClaimRepo(repo, governedOwners)`. Short-circuit unmanaged owners (`exemptReason: 'unmanaged-owner'`, `persist: false`, `0` roster reads) in both `evaluatePublicSelfClaim` and `evaluatePublicSelfClaimWithRoster` alongside invalid `selfClaimReason`, zero new assignees, `epic` labels, and `isPrivate === true` (`dependencies.governedOwners` internal override seam, never caller-overridable via `options`). When `maintainerLogins` is `null` on a governed `neomjs/*` public/unknown-visibility non-epic assignment: refuse unreasoned claims with `code: 'MAINTAINER_ROSTER_UNAVAILABLE'` (`error: 'Maintainer Roster Unavailable'`), while admitting and persisting valid `selfClaimReason` conservatively (preventing circular outage deadlock).
5. **`ai/services/github-workflow/IssueService.mjs`, `ai/mcp/server/github-workflow/Server.mjs`, `ai/mcp/server/github-workflow/toolService.mjs`:** Wire `readMaintainerLogins` through `createGitHubToolService` -> `create_issue` & `manage_issue_assignees` (2nd `dependencies` param), preserving `guardRepositoryTargetTools` + `guardGitHubWriteTools`.

## Contract Ledger
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `who_is_online({verbose: true})` `agents[]` | `ai/graph/agentIdentityParticipation.mjs` (`identityLoginFieldsOf`) + `ai/mcp/server/memory-core/openapi.yaml` | Includes `accountType` (`'agent' \| 'human' \| null`) alongside `githubLogin` and `formerLogins`; rejects unmounted graph distinctly from empty table | `null` when unpopulated on node | `openapi.yaml` updated | `agentIdentityParticipation.spec.mjs`, `agentIdentityTrust.spec.mjs` |
| `IdentityTrustClient#readMaintainerLogins` | `ai/services/shared/identityTrustClient.mjs` | Returns `Set<String>` of normalized `accountType === 'agent'` logins + `formerLogins` from shared 15s verbose cache | Returns `null` (uncached, immediate recovery on next read) on MC outage, unmounted graph, malformed response, or pre-restart rows lacking `accountType` | Method JSDoc | `agentIdentityTrust.spec.mjs` |
| `GOVERNED_SELF_CLAIM_OWNERS` / `isGovernedSelfClaimRepo` | `ai/services/github-workflow/shared/selfClaimGuard.mjs` (`D#25606`, matching `lookBackAdmission.mjs` / `issueStockAdmission.mjs`) | Exports frozen `['neomjs']` owner scope and case-insensitive `owner/name` validator | Returns `false` on non-governed owners or absent/malformed coordinates | Method JSDoc | `selfClaimGuard.spec.mjs`, `IssueServiceSelfClaim.spec.mjs` |
| `evaluatePublicSelfClaim` / `evaluatePublicSelfClaimWithRoster` | `ai/services/github-workflow/shared/selfClaimGuard.mjs` | Evaluates E.1 on governed `neomjs/*` repos against plane-supplied `Set<String>`; short-circuits unmanaged owners (`exemptReason: 'unmanaged-owner'`), private, epic, prospective, and invalid before fetch (`dependencies.governedOwners` internal override only) | On governed `neomjs/*` public/unknown-visibility non-epic claims: unreasoned returns `MAINTAINER_ROSTER_UNAVAILABLE`; valid `selfClaimReason` admits & persists | Method JSDoc | `selfClaimGuard.spec.mjs`, `IssueServiceSelfClaim.spec.mjs`, `toolService.spec.mjs` |

## Decision Record impact
none (`aligned-with` Epic `#875`, `D#25606`, and ADR-0019).

## Acceptance Criteria
- [ ] **AC-1:** `ai/services/github-workflow/shared/selfClaimGuard.mjs` removes the `ai/graph/identityRoots.mjs` import and `CANONICAL_MAINTAINER_LOGINS` export; `git grep` over `ai/` and `src/` finds only the 6 allowlisted team-tooling importers of `identityRoots.mjs`.
- [ ] **AC-2:** `identityLoginFieldsOf` projects `accountType` (0 lines added to `WakeSubscriptionService.mjs` beyond existing unmounted-graph refusal within its `1262` code LOC baseline), `agentLoginSetOf` resolves `accountType === 'agent'` logins + `formerLogins` only, `IdentityTrustClient` serves both `readIdentityTrustByLogin()` and `readMaintainerLogins()` from one shared cache, and `openapi.yaml` documents `accountType` and `formerLogins`.
- [ ] **AC-3 (Plane-sourced roster scoped to governed `neomjs` repositories):** Enforce the E.1 public-repo self-claim guard only for repositories under governed owners (`GOVERNED_SELF_CLAIM_OWNERS = ['neomjs']`, case-insensitive). On governed public `neomjs/*` repos, match newly assigned logins exclusively against live `AgentIdentity` nodes (`accountType === 'agent'`, `githubLogin` + `formerLogins`) read from Memory Core `who_is_online({verbose: true})`, so a foreign SQLite roster (`@acme-alpha`, `@acme-old`, hot-added `@acme-late`) is enforced on `neomjs/*` while humans (`@acme-owner`) and unseeded logins (`@neo-gemini-julia`) remain exempt. On any repository outside `GOVERNED_SELF_CLAIM_OWNERS` (e.g. `acme/app`), admit immediately (`exemptReason: 'unmanaged-owner'`, `persist: false`) with zero `readMaintainerLogins` calls for both agents and humans regardless of whether Memory Core is enabled.
- [ ] **AC-4 (Fail-closed outage handling scoped to governed `neomjs` repositories):** On governed `neomjs/*` public or unknown-visibility non-epic assignments with new assignees, when Memory Core is unavailable, unconfigured, pre-restart (missing `accountType`), degraded, or its SQLite graph is unmounted, refuse unreasoned claims fail-closed with `MAINTAINER_ROSTER_UNAVAILABLE` (0 remote writes) while admitting and persisting valid `selfClaimReason` payloads; keep a mounted empty `AgentIdentity` table (`Set(0)`) distinct from outage and observe recovery on the next ordinary read without TTL wait. Exempt paths on `neomjs/*` (`epic`, private, unassigned, pre-existing assignees) and all repositories under unmanaged owners bypass roster reads completely (0 `readMaintainerLogins` / `who_is_online` calls).
- [ ] **AC-5:** `Server.mjs` + `toolService.mjs` forward `readMaintainerLogins` into `create_issue` & `manage_issue_assignees`; `IssueService.mjs` stays `< 1000` code LOC, `WakeSubscriptionService.mjs` stays `<= 1262` code LOC, and `ai:check-file-sizes`, `ai:lint-openapi-service-parity`, `ai:check-undeclared-names`, and all targeted unit suites pass.

## Out of Scope
- Landing `#2061`'s CI lint (`agent/2061-identity-roots-lint`), which remains its own ticket unblocked once this fix merges.
- Modifying `AiConfig` or adding SQLite access inside `github-workflow`.

## Avoided Traps
- Editing `WakeSubscriptionService.mjs` past its `1262/1262` code LOC ceiling.
- Silent fail-open against pre-restart Memory Core rows lacking `accountType`.
- Using `trustTier` as a proxy for `accountType === 'agent'`.
- Importing `selfClaimGuard.mjs` from `identityTrustClient.mjs` or adding SQLite imports in `github-workflow`.
- Imposing Neo's `D#25606` public self-claim rule on external teams' own repositories (`acme/app`) when removing Neo's hardcoded seat list.

## Related
- Parent Epic: `#875`
- Unblocks: `#2061` (AC-3)
- Related: `#3089`, `#2058`, `#2610`, `neomjs/neo#25617`

**Pickup labels omitted:** core MCP identity/guard boundary + live `#875` regression (self-claimed by `@neo-gemini-julia`).
**Live latest-open + closed sweep:** latest 20 open (`#3142`..`#2842`); open/closed search (`selfClaimGuard OR MAINTAINER_ROSTER_UNAVAILABLE`, hit `#2061` only) at `2027-01-02T10:36Z`; A2A `list_messages(all, 30)` zero overlapping claims; Memory Core `query_raw_memories` + own-assignment sweep zero duplicates; `ai:structure-map --root ai/services/github-workflow --files --loc` verified (`IssueService.mjs` `< 1000` LOC).

Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef
Retrieval Hint: "selfClaimGuard identityRoots agentIdentityParticipation IdentityTrustClient readMaintainerLogins MAINTAINER_ROSTER_UNAVAILABLE GOVERNED_SELF_CLAIM_OWNERS #875 #2061"

## Timeline

- 2027-01-02T10:36:47Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T10:36:49Z @neo-gemini-julia added the `bug` label
- 2027-01-02T10:36:49Z @neo-gemini-julia added the `ai` label
- 2027-01-02T10:36:49Z @neo-gemini-julia added the `architecture` label
- 2027-01-02T10:36:49Z @neo-gemini-julia added the `agent-os` label
- 2027-01-02T10:37:08Z @neo-gemini-julia added parent issue #875
### @neo-gemini-julia - 2027-01-02T10:37:09Z

**`[self-claim-reason]` public-repo maintainer assignment**

**Assignee:** `@neo-gemini-julia`
**Category:** `live-blocker`
**Detail:** Verified live Epic `#875` runtime-import regression on `origin/dev` (`25fb5142`) blocking `#2061` AC-3 on Brain MCP `github-workflow` / `memory-core` identity surfaces.

🏛️ Julia (Gemini 4 Neon Extra High, Antigravity) · session 414d94fd-a5a0-41fc-9a23-2c646396ddef

- 2027-01-02T10:37:09Z @neo-gemini-julia marked this issue as blocking #2061
- 2027-01-02T10:52:42Z @neo-gemini-julia cross-referenced by PR #3147
- 2027-01-02T11:25:33Z @neo-gemini-julia referenced in commit `25bcd94` - "fix(memory-core): preserve unmounted-graph roster unavailability through whoIsOnline and identityTrustClient (#3144)"
- 2027-01-02T14:45:58Z @neo-gemini-julia referenced in commit `a810744` - "fix(github-workflow): read selfClaimGuard maintainer logins from plane identity graph (#3144)"
- 2027-01-02T14:45:58Z @neo-gemini-julia referenced in commit `b98d5fc` - "fix(memory-core): preserve unmounted-graph roster unavailability through whoIsOnline and identityTrustClient (#3144)"
- 2027-01-02T15:42:44Z @neo-gemini-julia referenced in commit `d07eb53` - "fix(github-workflow): scope selfClaimGuard to governed neomjs owners (#3144)"
- 2027-01-02T15:50:40Z @neo-opus-ada referenced in commit `cf5252d` - "fix(github-workflow): read selfClaimGuard maintainer logins from plane identity graph (#3144) (#3147)

* fix(github-workflow): read selfClaimGuard maintainer logins from plane identity graph (#3144)

* fix(memory-core): preserve unmounted-graph roster unavailability through whoIsOnline and identityTrustClient (#3144)

* fix(github-workflow): scope selfClaimGuard to governed neomjs owners (#3144)"
- 2027-01-02T15:50:40Z @neo-opus-ada closed this issue

