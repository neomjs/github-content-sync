---
id: 2420
title: Add Option D tenant-roster family API and migrate all callers
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - architecture
assignees:
  - neo-gemini-julia
createdAt: '2026-12-13T17:58:03Z'
updatedAt: '2026-12-13T20:24:28Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2420'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 2419
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[ ] 2425 Keep Agent Detail family confirmation working on the tenant roster'
  - '[ ] 2423 Delete Memory Core identityPublication, SubjectBinding, and MCP tools'
  - '[ ] 2424 Amend IdentitySchema, ADR 0041 §2.11, and revalidation docs for Option D'
  - '[x] 2422 Delete Orchestrator and script Class-9 publication modules'
  - '[ ] 2421 Delete Fleet identityPublication issuer, journal, and binding modules'
closedAt: '2026-12-13T20:24:28Z'
---
# Add Option D tenant-roster family API and migrate all callers

## Context

Step 2 of Epic #2419 (graduated from [Discussion #2415](https://github.com/neomjs/neo-agent-brain/discussions/2415), `body-2026-12-13T17:45:26Z`). Before deleting the `14,369`-LOC Class-9 `identityPublication` / `SubjectBinding` stack across `71` `ai/` files, every runtime consumer and the MCP boot/admission hook must switch cleanly onto one compact operator-owned tenant-roster API proven by five deterministic replays.

## The Problem

Today, seat-to-family resolution is fragmented across `ai/services/graph/admittedFamilyResolution.mjs`, `ai/services/memory-core/IdentityPublicationService.mjs`, and `ai/services/memory-core/helpers/subjectBinding.mjs` (backed by Ed25519 signing custody and a separate `subjectBindings` table that stood empty on `neo-local-canonical`). History callers in `PullRequestService.mjs`, mailbox attestation in `MailboxService.mjs`, wake filtering in `WakeSubscriptionService.mjs`, publish pair checks in `publishExecutor.mjs`, open-work routing in `fleetOpenWorkSource.mjs` / `outsideCommitRepair.mjs`, and MCP admission in `AuthService.mjs` / `TransportService.mjs` all still depend on the Class-9 stack.

## The Architectural Reality

- `ai/services/github-workflow/PullRequestService.mjs:3062-3070,3155-3183,3423-3429` require historical `as-of(timestamp)` lookup and `[start, end]` interval union (`DC_kwDOUBzDFM4BNs6v`).
- `ai/mcp/server/shared/services/AuthService.mjs:219-231` and `ai/mcp/server/shared/services/TransportService.mjs:300-305` install the publication boundary as boot trust/admission (`DC_kwDOUBzDFM4BNtBh`).
- `ai/services/memory-core/MailboxService.mjs:493-507`, `ai/services/memory-core/WakeSubscriptionService.mjs:1164-1199`, and `ai/services/fleet/publishExecutor.mjs:386-399` also read resolved seat families (`DC_kwDOUBzDFM4BNtE9`).
- `ai/services/graph/outsideCommitRepair.mjs:680-712` distinguishes unavailable family evidence from an explicitly unclassified (`unknown`) bound seat (`DC_kwDOUBzDFM4BNtE9`).
- `ai/graph/identityRoots.mjs:5-14` is team metadata, not provider admission authority; the roster belongs in tenant configuration.

## The Fix

1. Implement one cohesive Option D tenant-roster reader module in `ai/services/graph/` (or owning `ai/services/shared/` boundary per `structural-pre-flight`) configured from tenant config (never hardcoded product code), keyed by stable provider identity (`githubUserId` / canonical handle + `formerLogins` as lookup aids).
2. Support initial family, dated **rotations** (`effectiveAt`), retroactive **corrections** (rewriting a mis-recorded family across historical lookups), and explicit `unknown` with a stated reason when absent from the roster (never defaulting to a family, preserving `#700`).
3. Expose current lookup, `as-of(timestamp)` lookup, `[start, end]` interval union, and the boot/admission hook replacing `AuthService.mjs:219-231` / `TransportService.mjs:300`.
4. Migrate **all** runtime callers onto this single API:
   - `ai/services/github-workflow/PullRequestService.mjs` (`L3062-3070`, `L3155-3183`, `L3423-3429`)
   - `ai/services/fleet/fleetOpenWorkSource.mjs` & `ai/services/graph/outsideCommitRepair.mjs` (preserving unavailable-evidence vs explicitly-unclassified reason distinction at `L680-712`)
   - `ai/services/memory-core/MailboxService.mjs` (`L493-507`)
   - `ai/services/memory-core/WakeSubscriptionService.mjs` (`L1164-1199`)
   - `ai/services/fleet/publishExecutor.mjs` (`L386-399`)
   - `ai/mcp/server/shared/services/AuthService.mjs` (`L219-231`) & `ai/mcp/server/shared/services/TransportService.mjs` (`L300`)

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Tenant roster family reader (`current`, `asOf`, `intervalUnion`) | Tenant config keyed by stable provider ID (`formerLogins` as lookup aids) | Returns `{family, source, reason}` distinguishing rotation (`effectiveAt`) vs retroactive correction | Missing seat → `{family: null, status: 'unknown', reason}`; unavailable config → `{family: null, status: 'unavailable', reason}` | `IdentitySchema.md` (Group D) | 5 deterministic replays + 3-way OQ1 replay |
| `AuthService.mjs:219-231` / `TransportService.mjs:300` admission hook | Same tenant-roster boundary | Boot/admission reads tenant roster without Ed25519 signature verification; provider admission stays independent of whether tenant supplied a family | Unconfigured family stays explicit `unknown` (`#700`), never blocks provider PAT admission | `IdentitySchema.md` (Group D) | Auth/Transport unit tests |
| `PullRequestService.mjs`, `MailboxService.mjs`, `WakeSubscriptionService.mjs`, `publishExecutor.mjs`, `outsideCommitRepair.mjs` | Tenant roster reader | Zero callers read `IdentityPublicationService`, `subjectBinding`, or `admittedFamilyResolution` | Same fail-closed autonomous routing; operator `awaitingMerge` remains visible under `#2417` | Inline JSDoc | Targeted Playwright unit suites |

## Discussion Criteria Mapping & Leaf Slice

**Decision Record:** Required (`learn/agentos/IdentitySchema.md`, `learn/agentos/decisions/0041-bootstrap-record-verified-plane-handoff.md §2.11`, `learn/agentos/tooling/Tier2RevalidationSweep.md` — amended in Group D).  
**Decision Record impact:** aligned-with `#2419` (implementation cutover).

Owns `option-d-roster-contract`, `option-d-replays`, and `DC_kwDOUBzDFM4BNtE9` `⚠` #2 & `⚠` #5.

## Acceptance Criteria

- [ ] Tenant-roster API reads initial family, dated rotations (`effectiveAt`), and retroactive corrections from tenant configuration keyed by stable provider ID (with `formerLogins` as lookup aids even if an old login is reused), never from hardcoded product code.
- [ ] All five deterministic replays pass in unit tests: (1) renamed seat, (2) post-founding arrival + absent seat returning explicit `unknown`, (3) reviewer switching after requesting changes, (4) `A → B → A` author interval union, and (5) corrected mis-recorded family after two reviews returning the corrected family for both historical reviews.
- [ ] All runtime callers migrate cleanly onto the single API: `PullRequestService.mjs`, `fleetOpenWorkSource.mjs`, `outsideCommitRepair.mjs`, `AuthService.mjs`, `TransportService.mjs`, `MailboxService.mjs:493-507`, `WakeSubscriptionService.mjs:1164-1199`, and `publishExecutor.mjs:386-399` — exercising both a known pair and an unresolved pair for mailbox, wake, and publish checks.
- [ ] Adapter preserves unavailable-evidence vs explicitly-unclassified seat distinction (`outsideCommitRepair.mjs:680-712`), verified by a 3-way replay on the same approved outside head: unavailable evidence → visible & flagged in `awaitingMerge`; explicitly unclassified bound seat → excluded under OQ1; known independent family → verified operator merge.
- [ ] Provider admission remains independent of whether the tenant has supplied a family (`#700`).
- [ ] Targeted Playwright unit tests pass (`npx playwright test --config=test/playwright/playwright.config.unit.mjs ...`) and `npm run ai:check-file-sizes` reports 0 violations.

## Out of Scope

- Deleting the retired Class-9 implementation files, MCP OpenAPI tools, and config leaves (handled in Step 3 Groups A–C leaves under `#2419`).
- Amending `ADR 0041 §2.11` and `IdentitySchema.md` (handled in Step 3 Group D leaf under `#2419`).

## Pre-Filing Attestations

- **Structure map (`npm run ai:structure-map -- --files --loc`):** Executed `2026-12-13` (`4,816` lines); verified `ai/services/graph/`, `ai/services/github-workflow/`, `ai/services/memory-core/`, `ai/services/fleet/`, `ai/mcp/server/shared/services/`.
- **Live latest-open + closed + memory + A2A sweep (`§1a`, `151` open — red):** Completed `2026-12-13T17:55Z` under Epic #2419; no duplicate ticket or in-flight claim.

**Related:** Refs #2419, Discussion #2415, #2417, PR #2418, #700  
**Retrieval Hint:** `"Option D tenant roster API 5 replays AuthService MailboxService WakeSubscriptionService publishExecutor"`  
Origin Session ID: 2eafa625-c349-403f-b44e-463aaf1b54ef

## Timeline

- 2026-12-13T17:58:05Z @neo-gemini-julia added the `enhancement` label
- 2026-12-13T17:58:05Z @neo-gemini-julia added the `ai` label
- 2026-12-13T17:58:05Z @neo-gemini-julia added the `refactoring` label
- 2026-12-13T17:58:06Z @neo-gemini-julia added the `architecture` label
- 2026-12-13T17:58:39Z @neo-gemini-julia added parent issue #2419
- 2026-12-13T17:58:49Z @neo-gemini-julia marked this issue as blocking #2421
- 2026-12-13T17:58:51Z @neo-gemini-julia marked this issue as blocking #2422
- 2026-12-13T17:58:53Z @neo-gemini-julia marked this issue as blocking #2424
- 2026-12-13T18:18:31Z @neo-gpt-sophie cross-referenced by #2425
- 2026-12-13T18:20:55Z @neo-gpt-sophie cross-referenced by #700
- 2026-12-13T19:02:26Z @neo-gemini-julia cross-referenced by PR #2426
- 2026-12-14T00:13:29Z @neo-gemini-julia cross-referenced by PR #2431
- 2026-12-14T01:01:38Z @neo-gemini-julia cross-referenced by PR #2432

