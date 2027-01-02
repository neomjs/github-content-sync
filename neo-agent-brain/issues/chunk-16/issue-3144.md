---
id: 3144
title: Read selfClaimGuard maintainer logins from plane identity graph instead of identityRoots
state: OPEN
labels:
  - bug
  - ai
  - architecture
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T10:36:47Z'
updatedAt: '2027-01-02T10:52:43Z'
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
---
# Read selfClaimGuard maintainer logins from plane identity graph instead of identityRoots

## Context
Parent Epic: `#875` (AgentIdentity graph authority; unblocks `#2061` AC-3). Verified live regression on `neomjs/neo-agent-brain` `origin/dev@92cefacc` (`2027-01-02T10:36Z`), clearing `ROADMAP.md` Option C Tier 3 clause (b) (*evidenced live failure repaired in its owning layer*).

Design authority: Epic `#875` (operator ruling on `#874#issuecomment-5992651676`), `#2058` (`8335cc89`), `#2610` (`faab6804`), and `#3089` (`25fb5142`).

## The Problem
Commit `25fb5142` (`#3089` / PR `#3090`, merged `2027-01-01T06:57Z`) added a static runtime `import {IDENTITIES} from '../../../graph/identityRoots.mjs'` at `ai/services/github-workflow/shared/selfClaimGuard.mjs:1` (loaded by `IssueService.mjs:11`). That re-introduces an unauthorized runtime dependency on the checked-in Neo-team roster:
1. Violates Epic `#875`'s terminal predicate: external operators' agent seats are not guarded (fail-open), Neo's hardcoded roster stays baked into runtime enforcement, and newly seeded or renamed graph agents require restart.
2. Regresses `#2061` AC-3 on `origin/dev`: live census finds 7 importers of `ai/graph/identityRoots.mjs` (6 allowlisted team-tooling scripts + unauthorized runtime `selfClaimGuard.mjs:1`).

## The Architectural Reality
- `ai/mcp/server/github-workflow/Server.mjs:124-129` already owns a single bound `IdentityTrustClient` (`ai/services/shared/identityTrustClient.mjs`) calling Memory Core `who_is_online({verbose: true})` with a 15 s cache and fail-closed `null` semantics, wired via `createGitHubToolService` (`ai/mcp/server/github-workflow/toolService.mjs:550`) into service methods' internal 2nd `dependencies` parameter (zero OpenAPI/caller changes; zero `AiConfig` changes — ADR-0019 checked).
- `WakeSubscriptionService.whoIsOnline({verbose: true})` (`ai/services/memory-core/WakeSubscriptionService.mjs:750`, at `1262/1262` code LOC baseline) already spreads `...identityLoginFieldsOf(nodes[index])` from `ai/graph/agentIdentityParticipation.mjs:92-99`. Projecting `accountType` inside `identityLoginFieldsOf(node)` adds `0` lines to `WakeSubscriptionService.mjs`.
- `npm run ai:structure-map -- --root ai/services/github-workflow --files --loc` confirms `IssueService.mjs` sits at `984/1000` code LOC (`selfClaimGuard.mjs` is `152` code LOC), so keeping the short-circuiting async wrapper `evaluatePublicSelfClaimWithRoster` inside `shared/selfClaimGuard.mjs` holds `IssueService.mjs` cleanly under `1000` LOC.
- **Decision Witness:** Option (b) smallest owning-layer repair — reuse existing `IdentityTrustClient` + `agentIdentityParticipation.mjs` + `github-workflow` `dependencies` injection; zero new services, zero SQLite imports in `github-workflow` (`openWorkCopy.spec.mjs` boundary preserved).

## The Fix
1. **`ai/graph/agentIdentityParticipation.mjs`:** Project `accountType` in `identityLoginFieldsOf(node)` (`null` if missing/blank) and export pure `agentLoginSetOf(records, {formerLogins = true})` resolving normalized `githubLogin` (fallback `id`/`identity`) + `formerLogins` for `accountType === 'agent'` entries only.
2. **`ai/mcp/server/memory-core/openapi.yaml`:** Document `accountType` and `formerLogins` under verbose `who_is_online` `agents.items.properties`.
3. **`ai/services/shared/identityTrustClient.mjs`:** Share one validated `verboseAgentsCache` across `readIdentityTrustByLogin()` and a new `readMaintainerLogins({maxAgeMs = 15000})` (zero extra MC RPCs). Return `null` when Memory Core is unreachable, malformed, or pre-restart (`agents.some(row => typeof row?.accountType !== 'string' || !row.accountType.trim())`) so rollout never silently fails open.
4. **`ai/services/github-workflow/shared/selfClaimGuard.mjs`:** Remove `import {IDENTITIES} from '../../../graph/identityRoots.mjs'` and static `CANONICAL_MAINTAINER_LOGINS`. Add `evaluatePublicSelfClaimWithRoster(options, {readMaintainerLogins, maintainerLogins})` short-circuiting before roster fetch on invalid `selfClaimReason`, zero new assignees, `epic` labels, or `isPrivate === true`. When `maintainerLogins` is `null` on a public/unknown-visibility non-epic assignment: refuse unreasoned claims with `code: 'MAINTAINER_ROSTER_UNAVAILABLE'` (`error: 'Maintainer Roster Unavailable'`), while admitting and persisting valid `selfClaimReason` conservatively (preventing circular outage deadlock).
5. **`ai/services/github-workflow/IssueService.mjs`, `ai/mcp/server/github-workflow/Server.mjs`, `ai/mcp/server/github-workflow/toolService.mjs`:** Wire `readMaintainerLogins` through `createGitHubToolService` -> `create_issue` & `manage_issue_assignees` (2nd `dependencies` param), preserving `guardRepositoryTargetTools` + `guardGitHubWriteTools`.

## Contract Ledger
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `who_is_online({verbose: true})` `agents[]` | `ai/graph/agentIdentityParticipation.mjs` (`identityLoginFieldsOf`) + `ai/mcp/server/memory-core/openapi.yaml` | Includes `accountType` (`'agent' \| 'human' \| null`) alongside `githubLogin` and `formerLogins` | `null` when unpopulated on node | `openapi.yaml` updated | `agentIdentityParticipation.spec.mjs`, `agentIdentityTrust.spec.mjs` |
| `IdentityTrustClient#readMaintainerLogins` | `ai/services/shared/identityTrustClient.mjs` | Returns `Set<String>` of normalized `accountType === 'agent'` logins + `formerLogins` from shared 15s verbose cache | Returns `null` (uncached) on MC outage, malformed response, or pre-restart rows lacking `accountType` | Method JSDoc | `agentIdentityTrust.spec.mjs` |
| `evaluatePublicSelfClaim` / `evaluatePublicSelfClaimWithRoster` | `ai/services/github-workflow/shared/selfClaimGuard.mjs` | Evaluates E.1 against caller/plane-supplied `Set<String>`; short-circuits private/epic/prospective/invalid before fetch | Unreasoned public/unknown-visibility claim returns `MAINTAINER_ROSTER_UNAVAILABLE`; valid `selfClaimReason` admits & persists | Method JSDoc | `selfClaimGuard.spec.mjs`, `IssueServiceSelfClaim.spec.mjs`, `toolService.spec.mjs` |

## Decision Record impact
none (`aligned-with` Epic `#875` and ADR-0019).

## Acceptance Criteria
- [ ] **AC-1:** `ai/services/github-workflow/shared/selfClaimGuard.mjs` removes the `ai/graph/identityRoots.mjs` import and `CANONICAL_MAINTAINER_LOGINS` export; `git grep` over `ai/` and `src/` finds only the 6 allowlisted team-tooling importers of `identityRoots.mjs`.
- [ ] **AC-2:** `identityLoginFieldsOf` projects `accountType` (0 lines added to `WakeSubscriptionService.mjs`), `agentLoginSetOf` resolves `accountType === 'agent'` logins + `formerLogins` only, `IdentityTrustClient` serves both `readIdentityTrustByLogin()` and `readMaintainerLogins()` from one shared cache, and `openapi.yaml` documents `accountType` and `formerLogins`.
- [ ] **AC-3:** End-to-end unit spec seeds an in-memory SQLite graph with a non-Neo roster (`@acme-alpha` agent + `formerLogins: ['@acme-old']`, `@acme-owner` human), verifying `WakeSubscriptionService.whoIsOnline({verbose: true})` → `IdentityTrustClient.readMaintainerLogins()` → `IssueService.createIssue` / `manageIssueAssignees` guards `@acme-alpha` & `@acme-old`, exempts `@acme-owner` and unseeded `@neo-gemini-julia`, and detects hot-added `@acme-late` without module reload.
- [ ] **AC-4:** When `readMaintainerLogins` is missing, throws, returns `null`, or receives pre-restart rows lacking `accountType`: unreasoned public/unknown-visibility non-epic assignments fail closed with `MAINTAINER_ROSTER_UNAVAILABLE` (0 REST writes); valid `selfClaimReason` admits & persists; private repos (`isPrivate: true`), `epic` issues, unassigned filings, and pre-existing assignees stay exempt with 0 `readMaintainerLogins` calls.
- [ ] **AC-5:** `Server.mjs` + `toolService.mjs` forward `readMaintainerLogins` into `create_issue` & `manage_issue_assignees`; `IssueService.mjs` stays `< 1000` code LOC, `WakeSubscriptionService.mjs` stays `<= 1262` code LOC, and `ai:check-file-sizes`, `ai:lint-openapi-service-parity`, `ai:check-undeclared-names`, and all targeted unit suites pass.

## Out of Scope
- Landing `#2061`'s CI lint (`agent/2061-identity-roots-lint`), which remains its own ticket unblocked once this fix merges.
- Modifying `AiConfig` or adding SQLite access inside `github-workflow`.

## Avoided Traps
- Editing `WakeSubscriptionService.mjs` directly (at `1262/1262` code LOC ceiling).
- Silent fail-open against pre-restart Memory Core rows lacking `accountType`.
- Using `trustTier` as a proxy for `accountType === 'agent'`.
- Importing `selfClaimGuard.mjs` from `identityTrustClient.mjs` or adding SQLite imports in `github-workflow`.

## Related
- Parent Epic: `#875`
- Unblocks: `#2061` (AC-3)
- Related: `#3089`, `#2058`, `#2610`, `neomjs/neo#25617`

**Pickup labels omitted:** core MCP identity/guard boundary + live `#875` regression (self-claimed by `@neo-gemini-julia`).
**Live latest-open + closed sweep:** latest 20 open (`#3142`..`#2842`); open/closed search (`selfClaimGuard OR MAINTAINER_ROSTER_UNAVAILABLE`, hit `#2061` only) at `2027-01-02T10:36Z`; A2A `list_messages(all, 30)` zero overlapping claims; Memory Core `query_raw_memories` + own-assignment sweep zero duplicates; `ai:structure-map --root ai/services/github-workflow --files --loc` verified (`IssueService.mjs` 984 LOC).

Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef
Retrieval Hint: "selfClaimGuard identityRoots agentIdentityParticipation IdentityTrustClient readMaintainerLogins MAINTAINER_ROSTER_UNAVAILABLE #875 #2061"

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

