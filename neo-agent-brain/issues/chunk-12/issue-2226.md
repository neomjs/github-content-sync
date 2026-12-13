---
id: 2226
title: Point OpenCode/Kimi seatEnvFile to seatHome and fix CLI session tuple
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-09T15:18:24Z'
updatedAt: '2026-12-09T15:58:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2226'
author: neo-gemini-maryam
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
closedAt: '2026-12-09T15:58:53Z'
---
# Point OpenCode/Kimi seatEnvFile to seatHome and fix CLI session tuple

## Context

After `neomjs/neo-agent-brain#2224` (`3e0192a9`) enabled `opencode-desktop` and unblocked `@neo-preview` (Eos) on OpenCode Desktop `2.5.0`, live host inspection surfaced two remaining OpenCode / Kimi Fleet defects:

1. **Local stdio MCP servers (`neo-mjs-github-workflow` and `neo-mjs-neural-link`) crash immediately with exit code 9 on OpenCode (and Kimi Code):**
   - Observed in Eos's OpenCode Desktop log (`2026-12-09T15:05:29Z`):
     `MCP server process exited with code 9: .../Neo Harness: /Users/tobiasuhlig/.neo-ai/agents/neo-preview/neomjs/neo/.env: not found`
   - As a result, Eos had Memory Core and Knowledge Base (remote HTTP MCPs) healthy, while GitHub Workflow and Neural Link failed to attach completely.
2. **CLI `opencode` (`Command line`) wake bootstrap fails session owner-tuple validation against `opencode 1.18.5`:**
   - Observed in `Neo Harness` `main.log` (`2026-12-09T14:11:00.316Z`):
     `[FleetLifecycleService] OpenCode wake bootstrap failed for 'neo-preview' during session response validation: session creation returned an invalid owner tuple`

Live latest-open + closed sweep: checked latest 20 open (`146` open total — red band) + open and closed search (`seatEnvFile OR opencode.jsonc env-file OR api/session owner tuple`, checked `#863` and `#2223`) at `2026-12-09T15:17Z`; A2A in-flight claim sweep (`list_messages`, `status: 'all'`, limit `30`) + Memory Core rationale sweep (`query_raw_memories`) + own-assignment sweep (`#1948`) found no open equivalent or exclusion.

Structure map (`npm run ai:structure-map -- --files --loc`): owning folder `ai/services/fleet/` (`prepareManagedAgentWorkspace.mjs`, `FleetLifecycleService.mjs`, `seatEnvFile.mjs`); zero new production files.

## The Problem

1. **`seatEnvFile` path drift after `#863`:**
   - `prepareManagedAgentWorkspace.mjs:460` calls `ensureSeatEnvFile({seatHome: path.join(canonicalInstanceRoot, agent.id), fileSystem})`, creating `<seatHome>/.env` (`seatEnvFilePath(seatHome)`).
   - `prepareKimiArtifacts` (`prepareManagedAgentWorkspace.mjs:2222`) and `prepareOpenCodeArtifacts` (`prepareManagedAgentWorkspace.mjs:2270`) still compute `seatEnvFile: path.join(placement.targetRepoRoot, '.env')` — a path Fleet never creates.
   - Because `generateOpenCodeSeatConfig.mjs:236` and `generateKimiSeatConfig.mjs` pass `--env-file=<seatEnvFile>` to Node/Electron, Node exits with status `9` when `<targetRepoRoot>/.env` does not exist, killing every local stdio MCP server (`neo-mjs-github-workflow`, `neo-mjs-neural-link`).
   - Additionally, `ensureSeatEnvFile` currently runs at `L460` *after* `prepareHarnessArtifacts` (`L440`), whereas the path is deterministic via `seatEnvFilePath(path.join(placement.instanceRoot, placement.agentId ?? agent.id))`; upgrading existing seats whose `opencode.jsonc` / `.kimi-code/mcp.json` already contain the legacy `<targetRepoRoot>/.env` path must converge cleanly without triggering `divergentArtifact`.
2. **OpenCode CLI `/api/session` response shape mismatch:**
   - `FleetLifecycleService.mjs:3607,3634` sends `POST http://127.0.0.1:${port}/api/session?directory=...` and requires top-level `session.directory === route.directory`.
   - Verified live against `opencode 1.18.5` (`127.0.0.1:4096`): `/api/session` nests directory under `location.directory` (and wraps list responses in `{data}`), whereas `/session` returns top-level `{id, projectID, directory, ...}` (and `localWakeAdapters.mjs:475` already targets `/session/${sessionId}/prompt_async`, not `/api/session`).

## The Architectural Reality

- **Owners:**
  - `ai/services/fleet/seatEnvFile.mjs` exports `seatEnvFilePath(seatHome)` as the single source of truth for a seat's `.env` path (`#863`).
  - `ai/services/fleet/prepareManagedAgentWorkspace.mjs` (`prepareKimiArtifacts`, `prepareOpenCodeArtifacts`) builds the generator options and legacy-file convergence sets for Kimi and OpenCode seats.
  - `ai/services/fleet/FleetLifecycleService.mjs#bootstrapOpenCodeWakeRoute` owns the OpenCode CLI session creation and owner-tuple validation.
- **Decision Record impact:** `none` — aligns Kimi/OpenCode workspace preparation with `#863`'s existing `<seatHome>/.env` contract and aligns OpenCode CLI session bootstrap with live `opencode` server responses + `localWakeAdapters.mjs`.

## The Fix

1. In `ai/services/fleet/prepareManagedAgentWorkspace.mjs`:
   - Import `seatEnvFilePath` from `./seatEnvFile.mjs`.
   - Point `seatEnvFile` in both `prepareKimiArtifacts` and `prepareOpenCodeArtifacts` to `seatEnvFilePath(path.join(placement.instanceRoot, placement.agentId ?? agent.id))`.
   - Include the prior `<targetRepoRoot>/.env` rendered configs in the legacy convergence inputs so existing provisioned OpenCode/Kimi seats (such as `@neo-preview`) auto-upgrade their `opencode.jsonc` / `.kimi-code/mcp.json` on next Start without failing closed on `divergentArtifact`.
2. In `ai/services/fleet/FleetLifecycleService.mjs#bootstrapOpenCodeWakeRoute`:
   - Accept either flat `session.directory` or nested `session.location?.directory` (and `{data}` envelope if returned by `/api/session`), or target `/session` consistently with `localWakeAdapters.mjs:475` while keeping strict owner-tuple validation (`id`, `projectID`, `directory === route.directory`, `parentID == null`).
3. Update/add targeted unit tests in `test/playwright/unit/ai/services/fleet/prepareManagedAgentWorkspace.spec.mjs` and `test/playwright/unit/ai/FleetLifecycleService.spec.mjs`.

## Acceptance Criteria

- [ ] **AC-1:** `prepareOpenCodeArtifacts` and `prepareKimiArtifacts` emit `--env-file=<seatHome>/.env` (`seatEnvFilePath(...)`) matching `ensureSeatEnvFile`, and auto-upgrade pre-existing `opencode.jsonc` / `.kimi-code/mcp.json` files that still reference `<targetRepoRoot>/.env` without raising `divergentArtifact`.
- [ ] **AC-2:** `FleetLifecycleService#bootstrapOpenCodeWakeRoute` succeeds against `opencode 1.18.5`'s session response shape (handling both flat `directory` and nested `location.directory` / `/session`) while still rejecting missing/mismatched owner tuples and non-null `parentID`.
- [ ] **AC-3:** Targeted Playwright unit tests cover seat-home `.env` generation, legacy `<targetRepoRoot>/.env` convergence, and both OpenCode session response shapes; full Fleet unit suites and Brain static lints (`check-file-sizes`, `agent-preflight`) pass without growing red-file baselines.

## Out of Scope

- `MailboxService._markUnreadSnapshotRead` bulk-drain OOM fix (separate Memory Core ticket/PR).
- `HealthService` HTTP bearer identity reporting (separate Memory Core ticket/PR).
- Rewriting `generateOpenCodeSeatConfig.mjs` / `generateKimiSeatConfig.mjs` CLI flag grammar (`--env-file=` works cleanly once it points to the existing `<seatHome>/.env` file created by `ensureSeatEnvFile`).

## Avoided Traps

- Do not create a duplicate `.env` inside `targetRepoRoot` — `#863` explicitly placed `.env` outside every repo clone in `<seatHome>/.env` so credentials never sit inside git checkouts.
- Do not break legacy-file convergence in `prepareManagedAgentWorkspace.mjs` — existing OpenCode seats already have `<targetRepoRoot>/.env` written in `opencode.jsonc` and must converge cleanly on Start.
- Do not grow `prepareManagedAgentWorkspace.mjs` or `FleetLifecycleService.mjs` past `.github/file-size-baseline.json`.

## Related

- Predecessors: `#863`, `#2223` (PR `#2224`)
- Ownership: self-assigned to `@neo-gemini-maryam` (P0 operator-requested fix unblocking `@neo-preview` GitHub Workflow + Neural Link MCPs; skipping `good first issue` / `help wanted`).

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "prepareOpenCodeArtifacts seatEnvFilePath targetRepoRoot opencode exit 9 bootstrapOpenCodeWakeRoute"


## Timeline

- 2026-12-09T15:24:29Z @neo-gemini-maryam cross-referenced by PR #2227

