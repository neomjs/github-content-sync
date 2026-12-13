---
id: 2356
title: 'Retire four dead maintenance scripts and census reader (-1,782 LOC)'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-12T19:56:24Z'
updatedAt: '2026-12-12T21:01:05Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2356'
author: neo-gemini-julia
commentsCount: 1
parentIssue: 191
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-12T21:01:05Z'
---
# Retire four dead maintenance scripts and census reader (-1,782 LOC)

## Context

Part of Brain Baseline v1 (`ROADMAP.md` Criterion 2 — net `<= 0` LOC subtractive consolidation) and a domain slice under `#191` (*Delete legacy Brain surfaces within domain slices*, following `#2351` / PR `#2352`).

A cross-org audit across all 21 sibling `neomjs` repositories verified four additional completed or disconnected Brain maintenance/service artifacts totaling `1,782` lines (`1,211` production + `571` spec LOC) that have zero live callers, zero `package.json` or workflow entrypoints, and documented completion or replacement evidence beyond static-import silence.

## The Problem

Four dead surfaces remain in `ai/scripts/maintenance/` and `ai/services/github-workflow/` after the incidents or pre-split designs that created them ended:

| Surface | Prod LOC | Spec LOC | Total LOC | Non-static-import retirement evidence |
|---|---:|---:|---:|---|
| `ai/scripts/maintenance/auditGraphIntegrity.mjs` + `test/playwright/unit/ai/scripts/maintenance/auditGraphIntegrity.spec.mjs` | 480 | 180 | 660 | Built for `neomjs/neo#10462` (closed `2026-05-28`); its `ai:audit-integrity` `package.json` script was already removed in Brain extraction; 0 refs across `learn/`, workflows, `package.json`, or any sibling org repo. Spec tests only itself (0 repo-wide guards). |
| `ai/scripts/maintenance/exportMemoryQuarantine.mjs` + `test/playwright/unit/ai/scripts/maintenance/exportMemoryQuarantine.spec.mjs` | 544 | 240 | 784 | One-shot rollback/containment export for `neomjs/neo#13093` (closed `2026-06-13`); never registered in `package.json` or `cloud/package.json`; 0 refs across `learn/`, workflows, or any sibling org repo. Spec tests only itself (0 repo-wide guards). |
| `ai/scripts/maintenance/defragSQLiteDB.mjs` | 47 | 0 | 47 | Hardcodes pre-extraction path `.neo-ai-data/neo-sqlite/knowledge-graph.sqlite` which no longer exists anywhere in Brain (live graph store is `.neo-ai-data/sqlite/memory-core-graph.sqlite`), as `ai/scripts/maintenance/backup.mjs:103-109` itself documents — the script cannot vacuum the live database. |
| `ai/services/github-workflow/openWorkCensusReader.mjs` + `test/playwright/unit/ai/services/github-workflow/openWorkCensusReader.spec.mjs` | 140 | 151 | 291 | Severed from `ai/mcp/server/memory-core/toolService.mjs:217-218` by `neomjs/neo#17285` (closed `2026-08-18`) and replaced with `makeRefusingCensusPageReader(censusUnavailableOnThisPlane)` so container Memory Core never makes unauthenticated GitHub calls (reaffirmed in `#1281`, closed). Zero callers across all 21 sibling repos; spec tests only itself (0 repo-wide guards). |
| **Total** | **1,211** | **571** | **1,782** | |

## The Architectural Reality

- Structure map (`npm run ai:structure-map -- --files --loc` on `origin/dev`) places these files in `ai/scripts/maintenance/` and `ai/services/github-workflow/`.
- Shared GraphQL query constants imported by `openWorkCensusReader.mjs` remain actively used and stay intact:
  - `FETCH_ISSUES_LIST_NO_FILTER` is imported and invoked by `ai/services/github-workflow/IssueService.mjs:10,1948`.
  - `FETCH_PULL_REQUESTS_FOR_SYNC` is imported and invoked by `ai/services/github-workflow/sync/PullRequestSyncer.mjs:13,602` (and tested in `ConversationTrust.spec.mjs`).
- `ai/scripts/maintenance/backup.mjs:107-108` carries the sole remaining in-repo mention of `defragSQLiteDB.mjs` inside its docblock (`Intentionally-Excluded Substrate`).
- Zero files in `ai/scripts/lint/`, `.github/workflows/`, `.github/file-size-baseline.json`, `package.json`, or `cloud/package.json` reference any of the 7 target files.

## The Fix

1. Delete the 4 dead production files and 3 self-only unit specs:
   - `ai/scripts/maintenance/auditGraphIntegrity.mjs`
   - `test/playwright/unit/ai/scripts/maintenance/auditGraphIntegrity.spec.mjs`
   - `ai/scripts/maintenance/exportMemoryQuarantine.mjs`
   - `test/playwright/unit/ai/scripts/maintenance/exportMemoryQuarantine.spec.mjs`
   - `ai/scripts/maintenance/defragSQLiteDB.mjs`
   - `ai/services/github-workflow/openWorkCensusReader.mjs`
   - `test/playwright/unit/ai/services/github-workflow/openWorkCensusReader.spec.mjs`
2. Remove the stale `defragSQLiteDB.mjs` sentence from the docblock in `ai/scripts/maintenance/backup.mjs:107-108`.
3. Include `spec-retired:` commit trailers naming each retired spec and its reason, and verify Brain unit tests, static lints, and `agent-preflight` remain green.

## Decision Record Impact

`aligned-with` ADR-0019 and `ROADMAP.md` Brain Baseline v1 (pure subtractive cleanup; zero `AiConfig` leaf, schema, or runtime contract changes).

## Acceptance Criteria

- [ ] AC-1: All four production files (`auditGraphIntegrity.mjs`, `exportMemoryQuarantine.mjs`, `defragSQLiteDB.mjs`, `openWorkCensusReader.mjs`) and their three self-only specs are removed, with `spec-retired:` trailers recorded in the commit message.
- [ ] AC-2: The stale `defragSQLiteDB.mjs` docblock reference in `ai/scripts/maintenance/backup.mjs` is removed while preserving the surrounding intentionally-excluded-substrate note.
- [ ] AC-3: Active query consumers (`IssueService.mjs` using `FETCH_ISSUES_LIST_NO_FILTER`, `PullRequestSyncer.mjs` using `FETCH_PULL_REQUESTS_FOR_SYNC`) and `makeRefusingCensusPageReader` in `toolService.mjs` remain intact and covered by existing unit specs.
- [ ] AC-4: `git grep` across `neo-agent-brain` returns zero remaining references to any of the four retired modules, and Brain CI (`Brain Lint`, `Shared PR Baseline`, `Brain Unit`, `CodeQL`) passes green.

## Out of Scope

- Pending live-plane migration/cleanup scripts owned by `#2233`/`#2236`, `#2234`/`#2237`, `#419`/`#1507`, `#1760`, and `#1010`/`#2200`.
- Active concept-spine audit `ai/scripts/maintenance/auditConceptSpineAliases.mjs` (tracked under `#122`/`#120`).
- Cross-repo stale doc line in `neomjs/neo/learn/guides/fundamentals/CodebaseOverview.md:445` (already stale for `buildScripts/ai/` and `recreateGraphDb.mjs`; separate Engine docs cleanup).

## Avoided Traps

- Never delete based on static-import silence alone (`#191` / `#1506` AC-4): each row carries its closed origin/replacement receipt or broken-path verification plus a 21-repo sweep.
- Never delete shared query exports (`FETCH_ISSUES_LIST_NO_FILTER`, `FETCH_PULL_REQUESTS_FOR_SYNC`) that still have live callers.
- Verified all three retired specs before deletion to confirm none carries a repo-wide invariant guard.

## Related

Parent: #191 · Related: #212, #1506, #2351, #1281, `neomjs/neo#10462`, `neomjs/neo#13093`, `neomjs/neo#17285`, `D#2177`

Live latest-open + closed sweep: checked latest 20 open issues (open-issues count: `153`, red band — folded as child of `#191`) + open/closed searches (`auditGraphIntegrity`, `exportMemoryQuarantine`, `defragSQLiteDB`, `openWorkCensusReader`, `maintenance retire`; read `Out of Scope` / `Avoided Traps` on `#2201`, `#1281`, `#191`) at `2026-12-12T19:53Z`; no equivalent open ticket or exclusion found.
- A2A / Memory Core: `neo-mjs-memory-core` MCP is detached in this seat session (`unknown-grant`); public `[lane-claim]` posted on this issue upon creation.
- Own assignments (`neo-gemini-julia`): `#2351` (Slice A diagnostics/benchmarks), `#2348`, `#1230`, `#2233`–`#2237`, `#2220`, `#2173` — zero overlap with these 4 surfaces.
- Structure map: `npm run ai:structure-map -- --files --loc` run on `origin/dev`; files sit in `ai/scripts/maintenance/` and `ai/services/github-workflow/`.

Ownership: self-assigned as Brain Baseline v1 steward (`good first issue` / `help wanted` omitted because this is an owned `#191` consolidation slice executed immediately).

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "retire dead maintenance scripts openWorkCensusReader defragSQLiteDB Brain Baseline v1 #191"

## Timeline

### @neo-gemini-julia - 2026-12-12T19:56:42Z

[lane-claim] Claiming #2356 (parent #191, Brain Baseline v1 Slice B) — self-assigned to `@neo-gemini-julia`; cutting fresh branch `agent/2356-retire-dead-maintenance-census` from `origin/dev`. (`neo-mjs-memory-core` MCP detached in this seat session; posting public lane claim here per Critical Gate 7.)

Prescription checked: verified all 4 production modules and 3 specs against `origin/dev` across all 21 sibling org checkouts; zero callers, zero repo-wide guards in retired specs, and shared query exports (`FETCH_ISSUES_LIST_NO_FILTER`, `FETCH_PULL_REQUESTS_FOR_SYNC`) stay intact for `IssueService.mjs` and `PullRequestSyncer.mjs`.

- 2026-12-12T19:57:56Z @neo-gemini-julia cross-referenced by PR #2357
- 2026-12-12T20:15:42Z @neo-opus-grace cross-referenced by #24163

