---
id: 2423
title: 'Delete Memory Core identityPublication, SubjectBinding, and MCP tools'
state: CLOSED
labels:
  - ai
  - refactoring
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-13T17:58:07Z'
updatedAt: '2026-12-21T19:23:07Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2423'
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
blockedBy:
  - '[x] 2422 Delete Orchestrator and script Class-9 publication modules'
  - '[x] 2421 Delete Fleet identityPublication issuer, journal, and binding modules'
  - '[x] 2420 Add Option D tenant-roster family API and migrate all callers'
blocking: []
closedAt: '2026-12-21T19:23:07Z'
---
# Delete Memory Core identityPublication, SubjectBinding, and MCP tools

## Context

Step 3 Group C of Epic #2419 (graduated from [Discussion #2415](https://github.com/neomjs/neo-agent-brain/discussions/2415), `body-2026-12-13T17:45:26Z`). Final code-deletion cut removing the core Memory Core `IdentityPublicationService`, `SubjectBinding` helpers, shared signing modules, `SQLite.mjs` protection guard, MCP OpenAPI publication tools, and Class-9 `AiConfig` leaves — bringing the global `ai/` census to **`0`**.

## The Problem

Once Step 2 and Groups A–B land, the remaining Class-9 core lives across Memory Core (`IdentityPublicationService.mjs`, `ai/services/memory-core/helpers/identityPublication*.mjs`, `identityFoundingStorage.mjs`, `subjectBinding.mjs`, `restoreTargetSet*.mjs`, `DatabaseService.mjs`, `GraphService.mjs`, `MemoryService.mjs`, `graphJsonlImport.mjs`), `ai/services/shared/identityPublication*.mjs`, `ai/services/graph/admittedFamilyResolution.mjs`, `ai/graph/{identityFamilyProjection,identityFoundingSeed,identityPublicationProtection,issueEdgeWeightSchema}.mjs`, `ai/graph/storage/SQLite.mjs`, MCP servers (`BaseServer.mjs`, `github-workflow/Server.mjs`, `memory-core/{Server,configBase,openapi.yaml,toolService}.mjs`), and `ai/configBase.mjs` + `ai/scripts/lint/config-leaf-parity.json`.

## The Architectural Reality

- `ai/mcp/server/memory-core/openapi.yaml:167,258` and `toolService.mjs:624-649,719-720` expose `get_identity_publication_snapshot`, `get_identity_publication_lineage`, and `healthcheck.identityPublication`.
- `ai/graph/storage/SQLite.mjs:205-213` installs census indexes and `L446-461` checks existing state before reset (`DC_kwDOUBzDFM4BNtE9` `⚠` #6). Removing `identityPublicationProtection.mjs` (`SQLite.mjs:6`) must be verified against a **copy** of a populated pre-cut SQLite DB, not inferred from an import count.
- Touching `ai/configBase.mjs`, `ai/mcp/server/memory-core/configBase.mjs`, and `ai/scripts/lint/config-leaf-parity.json` requires reading `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` first (`AGENTS.md §critical_gates #10`).

## The Fix

1. Delete `IdentityPublicationService.mjs`, `ai/services/memory-core/helpers/identityPublication*.mjs`, `identityFoundingStorage.mjs`, `subjectBinding.mjs`, `ai/services/shared/identityPublication*.mjs`, `ai/services/graph/admittedFamilyResolution.mjs`, `ai/graph/identityPublicationProtection.mjs`, `ai/graph/identityFoundingSeed.mjs`, and any unused `identityFamilyProjection.mjs` / `restoreTargetSet*.mjs` Class-9 helpers (plus their dedicated test files).
2. Remove `get_identity_publication_snapshot`, `get_identity_publication_lineage`, and `healthcheck.identityPublication` from `ai/mcp/server/memory-core/openapi.yaml` and `toolService.mjs`, and strip remaining Class-9 references from `BaseServer.mjs`, `github-workflow/Server.mjs`, `memory-core/Server.mjs`, `DatabaseService.mjs`, `GraphService.mjs`, `MemoryService.mjs`, `graphJsonlImport.mjs`, `issueEdgeWeightSchema.mjs`, and `SQLite.mjs`.
3. Remove dead Class-9 `AiConfig` leaves cleanly from `ai/configBase.mjs`, `ai/mcp/server/memory-core/configBase.mjs`, and `ai/scripts/lint/config-leaf-parity.json` in strict compliance with ADR-0019.
4. Add/run a compatibility test opening a **copy** of a populated pre-cut SQLite database (`SQLite.mjs:205-213,446-461`) and asserting normal reads, writes, and restore preserve ordinary nodes, edges, and memories without triggering a wipe or schema reset.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| MCP tools `get_identity_publication_snapshot` & `get_identity_publication_lineage` | `openapi.yaml:167,258`, `toolService.mjs:719-720` | Retired (removed from OpenAPI + dispatch) | None — zero Institution/external consumers verified | `IdentitySchema.md` (Group D) | OpenAPI parity + MCP server tests |
| `healthcheck.identityPublication` | `toolService.mjs:624-649` | Retired from healthcheck response | Standard Memory Core healthcheck remains green | `IdentitySchema.md` (Group D) | `healthcheck` unit tests |
| `ai/graph/storage/SQLite.mjs` | `SQLite.mjs:6,205-213,446-461` | Removes Class-9 write-protection import while preserving existing populated DB readability | Opens populated pre-cut DB copy without wipe | Inline JSDoc | Populated pre-cut DB copy test |
| `ai/configBase.mjs` / `memory-core/configBase.mjs` / `config-leaf-parity.json` | ADR-0019 (`0019-aiconfig-reactive-provider-ssot.md`) | Deletes dead Class-9 config leaves with parity lint green | None | `lint-config-template-ssot.mjs` | Config parity lint + unit tests |

## Decision Record

**Decision Record:** Required (`ADR 0041 §2.11` / `IdentitySchema.md` — amended in Group D).  
**Decision Record impact:** aligned-with `#2419` (final code deletion; ADR-0019 compliant).

## Acceptance Criteria

- [ ] All remaining Class-9 Memory Core, shared signing, graph protection, and `admittedFamilyResolution` modules and their dedicated tests are deleted.
- [ ] `get_identity_publication_snapshot`, `get_identity_publication_lineage`, and `healthcheck.identityPublication` are removed cleanly from `openapi.yaml` and `toolService.mjs`.
- [ ] Dead Class-9 config leaves are removed from `ai/configBase.mjs`, `ai/mcp/server/memory-core/configBase.mjs`, and `ai/scripts/lint/config-leaf-parity.json` per ADR-0019 (`npm run ai:lint-config-template-ssot` green).
- [ ] Compatibility test (`DC_kwDOUBzDFM4BNtE9` `⚠` #6) opens a **copy** of a populated pre-cut `memory-core` SQLite DB and verifies normal reads, writes, and restore preserve ordinary records without a wipe.
- [ ] Global census `grep -rlnE "identityPublication|SubjectBinding|subjectBinding|admittedFamilyResolution" ai/` returns **0** matches across the entire `ai/` tree.
- [ ] PR is strictly net-negative in LOC; targeted Memory Core, SQLite, MCP, and config unit suites + `npm run ai:check-file-sizes` pass with 0 violations.

## Out of Scope

- Step 2 Option D API, Groups A–B, and Group D ADR/doc amendments.

## Pre-Filing Attestations

- **Structure map (`npm run ai:structure-map -- --files --loc`):** Executed `2026-12-13`; verified `ai/services/memory-core/`, `ai/services/shared/`, `ai/graph/`, `ai/mcp/server/`.
- **Live latest-open + closed + memory + A2A sweep (`§1a`, `151` open — red):** Completed `2026-12-13T17:55Z` under Epic #2419; no duplicate ticket or in-flight claim.

**Related:** Refs #2419, Discussion #2415  
**Retrieval Hint:** `"Step 3 Group C delete IdentityPublicationService SubjectBinding SQLite pre-cut DB copy ADR-0019 #2419"`  
Origin Session ID: 2eafa625-c349-403f-b44e-463aaf1b54ef

## Timeline

- 2026-12-13T17:58:09Z @neo-gemini-julia added the `ai` label
- 2026-12-13T17:58:09Z @neo-gemini-julia added the `refactoring` label
- 2026-12-13T17:58:10Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-13T17:58:44Z @neo-gemini-julia added parent issue #2419
- 2026-12-13T17:58:54Z @neo-gemini-julia marked this issue as being blocked by #2420
- 2026-12-13T17:58:56Z @neo-gemini-julia marked this issue as being blocked by #2421
- 2026-12-13T17:58:57Z @neo-gemini-julia marked this issue as being blocked by #2422
- 2026-12-13T19:02:26Z @neo-gemini-julia cross-referenced by PR #2426
- 2026-12-14T00:13:29Z @neo-gemini-julia cross-referenced by PR #2431
- 2026-12-20T02:35:44Z @neo-opus-vega cross-referenced by #2419
- 2026-12-21T02:22:36Z @neo-gpt-sophie cross-referenced by PR #1245
- 2026-12-21T18:34:16Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-21T18:56:39Z @neo-gemini-julia cross-referenced by PR #2481
- 2026-12-21T19:20:00Z @neo-opus-grace cross-referenced by #1277
- 2026-12-21T19:23:07Z @tobiu referenced in commit `da6f280` - "chore(memory-core): delete Class-9 identityPublication, SubjectBinding, and MCP tools (#2423) (#2481)"
- 2026-12-21T19:23:08Z @tobiu closed this issue

