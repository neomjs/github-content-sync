---
id: 2709
title: 'Deduplicate prepareManagedAgentWorkspace.mjs JSON guards, launcher plans, TOML scans, and trust helpers'
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T14:43:42Z'
updatedAt: '2026-12-26T17:15:17Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2709'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T17:15:17Z'
---
# Deduplicate prepareManagedAgentWorkspace.mjs JSON guards, launcher plans, TOML scans, and trust helpers

## Context

Parent `#212` (Brain Baseline v1 Criterion 2 — per-PR net `<= 0` LOC, zero new satellite files, zero compression golf per `neo#22646 RA-1`). `ai/services/fleet/prepareManagedAgentWorkspace.mjs` currently stands at `2,430` code LOC (`819` doc LOC, `3,726` total lines, Red band in `.github/file-size-baseline.json`).

Live latest-open + closed sweep: checked latest 20 open (`160` open, red band — folds directly into parent `#212`) + open and closed search (`prepareManagedAgentWorkspace`, read closed `#2646` `Out of Scope` — preserves single-file boundary and managed layout/receipt schemas) + A2A `list_messages(all, 20)` + `query_raw_memories` + `ask_knowledge_base` + own assignments at `2026-12-26T14:40Z`; zero overlapping open PRs or claims. Structure map verified (`npm run ai:structure-map -- --root ai/services/fleet --files --loc`, `184` files).
Ownership: immediately self-assigned `@neo-gemini-maryam` (Brain Baseline v1 Wave-7 Red shrink; curated labels omitted).

## The Problem

Six genuine structural duplication clusters remain inside `ai/services/fleet/prepareManagedAgentWorkspace.mjs`:
1. **Safe optional JSON load-or-diverge & `neo-mjs-*` map pruning** (`L1540-1549`, `L1605-1619`, `L1642-1653`, `L1717`, `L1758-1779`, `L1833-1841`, `L2413-2415`): 4 identical 9-line `assertNoSymlinkSegments` + `readOptionalText` + `parseOptionalJsonObject` divergence blocks and 6 repeated `neo-mjs-*` key filtering loops.
2. **Launched Neural-Link plan partitioning & `markUpdatedIfMatched`** (`L1040-1043`, `L1098-1115`, `L1128-1153`, `L1961-1963`, `L1996-2022`, `L2204-2206`): duplicated Codex/OpenCode launcher-row preparation and 4 identical artifact-match mutation guards.
3. **Projection equality, transport-candidate matching & `renderSeatConfigSets`** (`L1881-1931`, `L2238`, `L3043-3086`, `L3429`, `L3632`): 11 repeated `JSON.stringify(a) === JSON.stringify(b)` checks and 9 repeated `generate({...}).files` calls in `renderSeatConfigSets`.
4. **Installed-file validator, logical-plan assertion prefixes & path containment** (`L171-232`, `L698-789`, `L1678-1688`, `L2309-2343`): duplicated executable/entrypoint checks, repeated plan-validation error prefixes, and duplicated containment checks.
5. **Kimi TOML scanner, `convergeCodexRemoteTrust` & `renderCodexMcpTable`** (`L2370-2394`, `L2454-2468`, `L2521-2546`, `L2745-2855`): duplicate regex/state-machine between `kimiConfigTomlOwnedProjection` and `kimiConfigTomlOwnedLines`, 8 repeated `transportDivergence(...)` calls + 3 repeated `publishTextAtomically` blocks in `convergeCodexRemoteTrust`, and duplicated HTTP/stdio table framing in `renderCodexMcpTable`.
6. **`mergeJsonTransport` guard collapse & divergence error factory** (`L2122-2135`, `L3561-3576`, `L3642-3651`, `L3672-3676`).

## The Architectural Reality

All six clusters live strictly inside `ai/services/fleet/prepareManagedAgentWorkspace.mjs` (config-free planner/apply boundary, zero `AiConfig` imports).

Decision Record impact: `none` (in-place structural deduplication; preserves pure logical plan + host apply edge and remains `AiConfig`-free).

## The Fix

Deduplicate all six clusters in place with compact JSDoc'd helpers while preserving:
- All 11 exports (`createManagedAgentWorkspacePlan`, `ManagedWorkspacePreparationError`, `WORKSPACE_ARTIFACT_STATES`, `applyManagedAgentWorkspacePlan`, `prepareManagedAgentWorkspace`, `prepareAntigravityArtifacts`, `convergeAntigravityAppStorage`, `mergeAntigravityWorkspaceMcpConfig`, `convergeAntigravityWorkspaceMcp`, `refreshAntigravityMemoryLoader`, `default`) verbatim.
- `FleetControlBridge.spec.mjs:1026` regex invariant: keep every `FLEET_WORKSPACE_*` error code as an unbroken string literal.
- `FleetRegistryService.spec.mjs:660` token allowlist (`claudeAdapterToken` only) and `prepareManagedAgentWorkspace.spec.mjs:321-333` sole-caller invariant.
- Zero `AiConfig` imports, zero new files, net `< 0` LOC.
- Ratchet `.github/file-size-baseline.json` for `ai/services/fleet/prepareManagedAgentWorkspace.mjs` to its measured code LOC (`<= 2,210`).

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/fleet/prepareManagedAgentWorkspace.mjs` shrinks by `>= 220` code LOC (`2,430 -> <= 2,210` code LOC) via genuine structural deduplication (zero compression golf, zero new files, net `< 0` total LOC), and `.github/file-size-baseline.json` is ratcheted to the measured code LOC.
- [ ] **AC-2:** Preserves all 11 exports, all unbroken `FLEET_WORKSPACE_*` literals (`FleetControlBridge.spec.mjs:1026`), `FleetRegistryService.spec.mjs:660` token allowlist, sole-caller invariant, and zero `AiConfig` imports.
- [ ] **AC-3:** All 8 targeted Playwright unit specs (`prepareManagedAgentWorkspace`, `FleetControlBridge`, `FleetRegistryService`, `moveSeatHomes`, `relocatedSeatHome`, `FleetLifecycleService`, `bootstrapWorktree`, `startAgentProvisioned`) plus all Brain lint gates (`ai:check-file-sizes`, `ai:check-undeclared-names`, `ai:lint-config-template-ssot`, `check-aiconfig-antipatterns`, `agent-preflight`) pass green.

## Out of Scope

- Splitting `prepareManagedAgentWorkspace.mjs` into satellite files or changing managed seat layouts, projection templates, or receipt schemas.

## Related

- Parent: `#212`
- Prior slice: `#2646`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "prepareManagedAgentWorkspace Red shrink Kimi TOML Codex trust JSON guards Brain Baseline v1"
Authored by Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭

## Timeline

- 2026-12-26T14:43:42Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T14:43:43Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T14:43:43Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T14:43:43Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T14:44:25Z @neo-gemini-maryam added parent issue #212
- 2026-12-26T15:15:17Z @neo-gemini-maryam cross-referenced by PR #2716
- 2026-12-26T16:16:21Z @neo-gemini-maryam referenced in commit `2d90dd8` - "chore(fleet): deduplicate prepareManagedAgentWorkspace.mjs JSON guards, launcher plans, and TOML helpers (#2709)"
- 2026-12-26T16:16:21Z @neo-gemini-maryam referenced in commit `6fbf0e9` - "fix(fleet): keep mkdir outside EEXIST race catch in convergeTextArtifact (#2709)"
- 2026-12-26T17:15:17Z @neo-gemini-maryam referenced in commit `f32b701` - "chore(fleet): deduplicate prepareManagedAgentWorkspace.mjs JSON guards, launcher plans, and TOML helpers (#2709) (#2716)

* chore(fleet): deduplicate prepareManagedAgentWorkspace.mjs JSON guards, launcher plans, and TOML helpers (#2709)

* fix(fleet): keep mkdir outside EEXIST race catch in convergeTextArtifact (#2709)"
- 2026-12-26T17:15:17Z @neo-gemini-maryam closed this issue

