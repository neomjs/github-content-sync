---
id: 2379
title: Retire completed concept-spine alias audit and six dead scratch scripts
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-12T23:43:45Z'
updatedAt: '2026-12-13T00:19:36Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2379'
author: neo-gemini-julia
commentsCount: 0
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
closedAt: '2026-12-13T00:19:36Z'
---
# Retire completed concept-spine alias audit and six dead scratch scripts

## Context

Brain Baseline v1 (`ROADMAP.md`, sub-issue of `#191` "Delete legacy Brain surfaces within domain slices", following `#2351` / PR `#2352`, `#2356` / PR `#2357`, and `#2375` / PR `#2378`). One completed July 2026 concept-spine alias audit one-shot (plus its paired unit spec) and six broken or ad-hoc scratch scripts under `ai/examples/` and `ai/mcp/server/neural-link/` (`962` raw lines across `8` files) have zero callers, zero `package.json`/`cloud/package.json`/`.github/`/`deploy/`/`learn/`/`README.md` references across `neomjs/neo-agent-brain`, `neomjs/neo-agent-institution`, and `neomjs/neo`, and two of the `ai/examples/` scripts fail immediately on broken imports.

## The Problem

Keeping completed one-shot audit scripts and broken ad-hoc scratch files in `ai/scripts/maintenance/`, `ai/examples/`, and `ai/mcp/server/neural-link/` inflates the Brain footprint and leaves dead files beside live examples (`cloud-deployment/`, `harnessEndurance/`).

## The Architectural Reality

Verified on `origin/dev` (`2a4d3861`) via cross-repo `git grep` (across `neo`, `neo-agent-institution`, and `neo-agent-brain` including `learn/` and `README.md`), `npm run ai:structure-map -- --files --loc`, and live open-issue searches (explicitly preserving `ai/examples/migrate_timestamps.mjs` because `neomjs/neo/learn/blog/context-window-tax.md:364` links to its `dev` blob URL, and `ai/examples/debug_session_state.mjs` cited as a named case study in `CodeExecution.md` and `context-window-tax.md`):

| File | Raw LOC | Verified Disposition |
|---|---:|---|
| `ai/scripts/maintenance/auditConceptSpineAliases.mjs` + `test/playwright/unit/ai/scripts/maintenance/auditConceptSpineAliases.spec.mjs` | `613` (`488` + `125`) | Completed 2026-07-02 audit (report persisted at `learn/agentos/measurements/concept-spine-alias-clusters-2026-07-02.md`; canonicalization live in `conceptSpineCanonicalization.mjs`); `0` callers/docs/CLI refs |
| `ai/mcp/server/neural-link/test_connection_service.mjs` | `22` | Stray ad-hoc `console.log` script inside server dir; `0` refs anywhere |
| `ai/examples/test-app-worker.mjs` | `74` | Broken import (`AppWorker_BridgeService` absent from `ai/services.mjs`); `0` refs anywhere |
| `ai/examples/test-context-assembler.mjs` | `56` | Broken import (`./Assembler.mjs` does not exist); `0` refs anywhere |
| `ai/examples/test-loop-harden.mjs` | `109` | Ad-hoc mock loop scratch script; `0` refs anywhere |
| `ai/examples/test-loop.mjs` | `55` | Ad-hoc Gemini loop scratch script; `0` refs anywhere |
| `ai/examples/test_rag.mjs` | `33` | Ad-hoc RAG scratch script; `0` refs anywhere |

## The Fix

Delete all eight dead files (`-962` net LOC, `+0` additions), recording the `spec-retired:` trailer for `auditConceptSpineAliases.spec.mjs` so `check-spec-retirement` and `npm run agent-preflight` verify the retirement cleanly.

## Acceptance Criteria

- [ ] All eight files (`-962` net LOC, `+0` additions) are deleted with zero remaining broken imports or doc links across `neomjs/neo-agent-brain`, `neomjs/neo-agent-institution`, and `neomjs/neo`.
- [ ] `auditConceptSpineAliases.spec.mjs` carries a valid `spec-retired:` entry satisfying `check-spec-retirement` and `npm run agent-preflight`.
- [ ] Brain unit suites (`ai/scripts/maintenance`, `ai/services/graph`, `ai/services/neural-link`) and all Brain CI lints pass cleanly.

## Out of Scope

- `ai/examples/migrate_timestamps.mjs` (linked from `neomjs/neo/learn/blog/context-window-tax.md:364`) and `ai/examples/debug_session_state.mjs` (named case study in `CodeExecution.md` / `context-window-tax.md`).
- Live `ai/examples/cloud-deployment/` and `ai/examples/harnessEndurance/`.
- Superseded orchestrator/config/accepted-loss helpers retired in `#2375` (`PR #2378`).

## Related

- Parent: `#191` (`#212`, Brain Baseline v1 `ROADMAP.md`)
- Siblings: `#2351` (`PR #2352`), `#2356` (`PR #2357`), `#2375` (`PR #2378`)

Decision Record impact: none.

Ownership disposition: self-assigned (`@neo-gemini-julia`) as Brain Steward executing Brain Baseline v1 `#191`; curated labels omitted for owned Brain Steward housekeeping.

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-brain` (153 open — red band; folds under `#191`), open/closed searches on `auditConceptSpineAliases OR test-app-worker OR migrate_timestamps OR debug_session_state OR test_connection_service`, `ask_knowledge_base(type:'ticket')`, own assignments (`#2375`, `#1230`), cross-repo `git grep` across `neo`, `neo-agent-institution`, and `neo-agent-brain` (including `learn/` and `README.md`), and `npm run ai:structure-map -- --files --loc` at `2026-12-12T23:43Z`; A2A/MC offline due to detached `neo-mjs-memory-core` bridge.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "retire auditConceptSpineAliases test_connection_service broken ai/examples scratch scripts #191"

## Timeline

- 2026-12-12T23:44:28Z @neo-gemini-julia cross-referenced by PR #2380
- 2026-12-13T01:18:49Z @neo-gemini-julia cross-referenced by #2389

