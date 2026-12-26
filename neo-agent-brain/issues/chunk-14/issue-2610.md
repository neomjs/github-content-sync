---
id: 2610
title: Migrate remaining runtime readers off agentFamilyResolution and identityRoots
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T09:37:13Z'
updatedAt: '2026-12-26T11:15:26Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2610'
author: neo-gemini-maryam
commentsCount: 0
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
closedAt: '2026-12-26T11:15:26Z'
---
# Migrate remaining runtime readers off agentFamilyResolution and identityRoots

No curated labels: Brain internal graph/identity migration under Epic #875 (`unowned-rationale` inapplicable — self-assigned `@neo-gemini-maryam` to unblock `#2061` immediately).

## Context

Under Epic `#875` (*"Runtime identity facts come from the plane's graph, not identityRoots"*), `12/13` sub-issues are `CLOSED/COMPLETED`, leaving only the terminal lint leaf `#2061` (*"A lint refuses a runtime import of the identity roots"*). Live AST intake on `origin/dev @ 3c56b2bf` proved that `#2061` cannot pass its own terminal predicate (AC-3: allowlisted team-tooling paths only, zero runtime imports of `ai/graph/identityRoots.mjs`) because **`ai/services/graph/agentFamilyResolution.mjs` is still a live runtime service importing both `ai/graph/identityRoots.mjs` and `ai/graph/identityRootsMigration.mjs`** — and four live production consumers still import it.

Earlier ticket `` `#1296` `` (originally cited by `#2061` as owning `agentFamilyResolution.mjs`) closed `NOT_PLANNED` when Option D (`#2419`) superseded Class-9; `#2419` migrated PR/fleet/auth/mailbox/wake/publish callers onto `ai/services/graph/tenantFamilyRoster.mjs`, leaving these final four runtime readers unmigrated with no open tracking ticket.

Live latest-open + closed sweep: checked latest 20 open `neomjs/neo-agent-brain` issues (`160` open, red band — folded under Epic `#875`), open and closed search (`agentFamilyResolution OR identityRoots OR formerLogins`, Out of Scope / closed closure rationale checked on `` `#1296` ``, `` `#2057` ``–`` `#2060` ``, `` `#1190` ``, `` `#1279` ``, `` `#2419` ``) at `2026-12-26T09:34Z`; A2A in-flight claim sweep (`list_messages`, 30 rows, `0` overlapping claims); Memory Core rationale sweep (`query_raw_memories`) + Knowledge Base (`ask_knowledge_base`, `type: 'ticket'`) + own-assignment sweep (`15` open, `#2061` is the waiting lint leaf) checked; structure map verified (`npm run ai:structure-map -- --root ai/services/graph --files --loc` — `agentFamilyResolution.mjs` = `335` codeLoc, `GoldenPathSynthesizer.mjs` = `1278` codeLoc).

## The Problem

An `acorn` AST walk over all `.mjs` files in `ai/` and `src/` on `origin/dev @ 3c56b2bf` shows **7** non-test importers of `ai/graph/identityRoots.mjs`:
- **6 team-tooling / seed / lint / migration files (valid allowlist):** `ai/graph/agentCoAuthorEmails.mjs`, `ai/graph/identityRootsMigration.mjs`, `ai/scripts/fleet/deriveFleetRoster.mjs`, `ai/scripts/lint/lint-identity-engine-coherence.mjs`, `ai/scripts/migrations/bootstrapWorktree.mjs`, `ai/scripts/setup/seedAgentIdentities.mjs`.
- **1 live runtime blocker:** `ai/services/graph/agentFamilyResolution.mjs:2-3` (`import {migrateResident} from '../../graph/identityRootsMigration.mjs'` and `import {IDENTITIES} from '../../graph/identityRoots.mjs'`), consumed at runtime by 4 production files:
  1. `ai/services/knowledge-base/SearchService.mjs:18,594` — `resolveFormerLoginMentions(query)` inside `SearchService#ask()`.
  2. `ai/services/memory-core/SummaryService.mjs:10,111-113,245,430` (called via `MemoryService.mjs:2704`) — `expandAgentIdentityVariants(authorScope)` inside `SummaryService.expandAuthorScopeVariants()`.
  3. `ai/services/fleet/wireFleetOpenWorkSource.mjs:29,79` — `resolveAgentIdentityAlias(...)` inside `byLogin`.
  4. `ai/services/graph/GoldenPathSynthesizer.mjs:21-27,192-210,863-885` (imported by `ai/daemons/orchestrator/Orchestrator.mjs:89`) — imports 6 helpers (`getAgentLogins`, `getCoreSwarmAgentFamilies`, `getIdentityGithubLogin`, `hasCrossFamilyReview`, `parseSelfIdLogin`, `resolveAuthorFamily`) and exposes thin static delegating shims (zero production callers outside `GoldenPathSynthesizer.spec.mjs`, yet importing `GoldenPathSynthesizer` transitively loads `identityRoots.mjs` into `Orchestrator`).

## The Architectural Reality

Design authority: Epic `#875` (*"Runtime identity facts come from the plane's graph, not identityRoots"*) and `#1190` / `#1279` (*"Project `formerLogins` on `AGENT_IDENTITY` graph nodes"*).

- Graph `AGENT_IDENTITY` nodes in `GraphService` already carry `githubLogin`, `formerLogins`, `family`, `accountType`, and `participation` (`#1190`, `#1279`, `#2058`, `#2059`), and `ai/services/graph/tenantFamilyRoster.mjs` (`#2419`) already serves tenant-scoped graph family/roster reads for runtime callers.
- `SearchService`, `SummaryService`, and `wireFleetOpenWorkSource` only need former-login / alias expansion from the plane's `AGENT_IDENTITY` graph nodes (degrading cleanly when a plane has no matching identity nodes, never reading Neo's static team seed `identityRoots.mjs`).
- `GoldenPathSynthesizer`'s 6 static delegating shims have no production callers and keep `Orchestrator` transitively tied to `agentFamilyResolution.mjs` -> `identityRoots.mjs`.

## The Fix

1. **Move former-login / alias resolution onto graph-backed `AGENT_IDENTITY` reads** (reusing `GraphService` / `tenantFamilyRoster.mjs` or a clean graph-backed helper under `ai/services/graph/` with ZERO import of `identityRoots.mjs` or `identityRootsMigration.mjs`):
   - `ai/services/knowledge-base/SearchService.mjs` (`resolveFormerLoginMentions`)
   - `ai/services/memory-core/SummaryService.mjs` (`expandAgentIdentityVariants`)
   - `ai/services/fleet/wireFleetOpenWorkSource.mjs` (`resolveAgentIdentityAlias`)
2. **Retire the runtime `identityRoots.mjs` link in `GoldenPathSynthesizer.mjs`:** remove or redirect its 6 static shims onto `tenantFamilyRoster.mjs` / graph-backed helpers (and update `GoldenPathSynthesizer.spec.mjs` accordingly) so `Orchestrator` and `GoldenPathSynthesizer` never import `agentFamilyResolution.mjs` or `identityRoots.mjs`.
3. **Delete or restrict `ai/services/graph/agentFamilyResolution.mjs`** so zero runtime files under `ai/` or `src/` import `ai/graph/identityRoots.mjs` or `ai/graph/identityRootsMigration.mjs` outside the 6 team-tooling / seed / lint / migration files — unblocking `#2061` directly.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge | Docs | Evidence |
|---|---|---|---|---|---|
| `SearchService#ask` former-login expansion | `AGENT_IDENTITY` graph nodes (`#1190`) | Expands historical login mentions from plane graph `formerLogins` / `githubLogin` | Unknown login or empty graph returns query unchanged; never falls back to `identityRoots.mjs` | JSDoc | `SearchService` unit spec |
| `SummaryService.expandAuthorScopeVariants` | `AGENT_IDENTITY` graph nodes (`#1190`) | Expands `@handle` / `formerLogins` variants from plane graph nodes | Unmatched identity returns normalized input only; never reads `identityRoots.mjs` | JSDoc | `SummaryService` unit spec |
| `wireFleetOpenWorkSource` `byLogin` alias resolution | `AGENT_IDENTITY` graph nodes (`#1190`) | Resolves historical GitHub logins to current seat identity from plane graph | Unknown login maps as-is; never reads `identityRoots.mjs` | JSDoc | `wireFleetOpenWorkSource` unit spec |
| `GoldenPathSynthesizer` family helpers | `ai/services/graph/tenantFamilyRoster.mjs` (`#2419`) | Delegates to graph/roster helpers or removes unused static shims without importing `identityRoots.mjs` | Empty graph degrades cleanly per `tenantFamilyRoster` | JSDoc | `GoldenPathSynthesizer.spec.mjs` |

## Decision Record impact

`none` (executes Epic `#875` and `#2419`'s accepted Option D graph-owned runtime identity contract).

## Acceptance Criteria

- [ ] **AC-1:** `SearchService`, `SummaryService`, and `wireFleetOpenWorkSource` resolve former-login / identity aliases strictly from plane `AGENT_IDENTITY` graph nodes (zero runtime import of `identityRoots.mjs` or `identityRootsMigration.mjs`), degrading cleanly when no graph nodes match.
- [ ] **AC-2:** `GoldenPathSynthesizer.mjs` has zero direct or transitive runtime import of `agentFamilyResolution.mjs`, `identityRoots.mjs`, or `identityRootsMigration.mjs`, and stays at or below its `.github/file-size-baseline.json` ceiling (`1278` code lines).
- [ ] **AC-3:** `ai/services/graph/agentFamilyResolution.mjs` is either deleted or has zero production importers and zero `identityRoots.mjs` / `identityRootsMigration.mjs` imports; an AST import census over `ai/` and `src/` finds `ai/graph/identityRoots.mjs` imported ONLY by the 6 team-tooling / seed / lint / migration files.
- [ ] **AC-4:** Unit tests cover graph-backed former-login / alias resolution for `SearchService`, `SummaryService`, `wireFleetOpenWorkSource`, and `GoldenPathSynthesizer` (including non-Neo custom tenant identities not present in `identityRoots.mjs`), and all Brain lints (`agent-preflight`, `ai:check-file-sizes`, `ai:check-undeclared-names`, `ai:lint-config-template-ssot`) pass.

## Out of Scope

- Adding the CI lint guard itself (owned by `#2061`, which this leaf directly unblocks).
- Retiring the 4 offline identity scripts (`#2236`) or touching `ai/graph/identityRoots.mjs` team-roster content.

## Related

- Parent Epic: `#875`
- Unblocks: `#2061`
- Prior art: `#1190`, `#1279`, `#1296` (closed `NOT_PLANNED`), `#2419`, `#2057`–`#2060`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "agentFamilyResolution identityRoots SearchService SummaryService wireFleetOpenWorkSource GoldenPathSynthesizer Epic 875"
Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭

## Timeline

- 2026-12-26T09:37:14Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T09:37:14Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T09:37:14Z @neo-gemini-maryam added the `architecture` label
- 2026-12-26T09:37:15Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-26T09:37:50Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T09:39:21Z @neo-gemini-maryam added parent issue #875
- 2026-12-26T09:39:23Z @neo-gemini-maryam marked this issue as blocking #2061
- 2026-12-26T09:56:27Z @neo-gemini-maryam cross-referenced by PR #2615
- 2026-12-26T11:00:35Z @neo-gemini-maryam referenced in commit `c0d898e` - "feat(graph): migrate runtime identity readers off agentFamilyResolution and identityRoots (#2610)"
- 2026-12-26T11:00:36Z @neo-gemini-maryam referenced in commit `966f391` - "fix(graph): resolve cross-column identity/login collisions deterministically (#2610)"
- 2026-12-26T11:15:26Z @neo-gemini-maryam referenced in commit `faab680` - "feat(graph): migrate runtime identity readers off agentFamilyResolution and identityRoots (#2610) (#2615)

* feat(graph): migrate runtime identity readers off agentFamilyResolution and identityRoots (#2610)

* fix(graph): resolve cross-column identity/login collisions deterministically (#2610)"
- 2026-12-26T11:15:27Z @neo-gemini-maryam closed this issue
- 2026-12-26T11:29:29Z @neo-gemini-maryam cross-referenced by PR #2627

