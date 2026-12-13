---
id: 2389
title: 'Retire pilot-plane WAL diagnostics, runbook, and dialogGateRig'
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-13T01:18:48Z'
updatedAt: '2026-12-13T02:14:28Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2389'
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
blocking:
  - '[x] 2393 Retire the strict WAL provenance readers that only the pilot used'
closedAt: '2026-12-13T02:14:28Z'
---
# Retire pilot-plane WAL diagnostics, runbook, and dialogGateRig

## Context

Continuing **Brain Baseline v1** (`ROADMAP.md` Criterion 2, net `<= 0` LOC consolidation) under Epic #191 (*Delete legacy Brain surfaces within domain slices*, following merged Slices A `#2375` / `#2378`, B `#2379` / `#2380`, and in-review Slice C `#2382` / `#2383`).

Design authority: `ROADMAP.md` (*Whole-plane baseline checks* + *Out of this cut* Criterion 2), Epic #191 (*Intended solution shape*: delete completed/unowned machinery and its tests together), and Grace's hard-cut scope census on `#84` (`#issuecomment-5427326350`), which explicitly dispositioned all four cloned-snapshot pilot-plane WAL modules as `Delete whole file` with zero salvage-by-potential-reuse once the machine hard-cut to the canonical Docker Agent OS.

## The Problem

Five orphaned diagnostic modules under `ai/scripts/diagnostics/`, their four paired unit specs, and the superseded `PilotPlaneRunbook.md` (`4,018` lines total) remain in the tree with **zero production callers**, **zero package/CI scripts**, and **zero sibling-repo consumers** across `neomjs/neo-agent-brain`, `neomjs/neo`, `neomjs/neo-agent-institution`, and `neomjs/neo-agent-skills`:

1. **Superseded cloned-snapshot pilot-plane cluster (`1,818` prod LOC + `1,531` test LOC + `216` doc/manifest LOC = `3,565` LOC):**
   - `ai/scripts/diagnostics/pilotPlaneTerminal.mjs` (`866` LOC) + `test/playwright/unit/ai/scripts/diagnostics/pilotPlaneTerminal.spec.mjs` (`652` LOC): pilot promotion/demotion terminal evaluator for an overlay model the hard cut (`#84`) no longer creates; promotion is deliberately unreachable (`❌ no branch reaches it`).
   - `ai/scripts/diagnostics/walReplayPlan.mjs` (`478` LOC) + `test/playwright/unit/ai/scripts/diagnostics/walReplayPlan.spec.mjs` (`449` LOC): sole importer is `pilotPlaneTerminal.mjs`.
   - `ai/scripts/diagnostics/walSnapshotClone.mjs` (`192` LOC) + `test/playwright/unit/ai/scripts/diagnostics/walSnapshotClone.spec.mjs` (`168` LOC): validates a snapshot-clone plan only; zero callers and not a generic backup primitive.
   - `ai/scripts/diagnostics/walVolumeBaseline.mjs` (`282` LOC) + `test/playwright/unit/ai/scripts/diagnostics/walVolumeBaseline.spec.mjs` (`262` LOC): fork-then-replay vs dual-journal pilot sizing probe; zero callers.
   - `learn/agentos/tooling/PilotPlaneRunbook.md` (`214` LOC) + its `1:1` entries in `docs/public-manifest.json:105` and `learn/tree.json:99`: sole doc referencing `pilotPlaneTerminal.mjs` and `walVolumeBaseline.mjs`; no other doc or test links to it (`neomjs/middleware-v2/test/linkHelper.test.mjs:79` uses the relative path only as an inert string-resolution fixture).
2. **Unreferenced manual macOS AX rig (`453` prod LOC, `0` specs):**
   - `ai/scripts/diagnostics/dialogGateRig.mjs` (`453` LOC): ad-hoc 2026-08-26 manual macOS `osascript` verification rig (`#214`); zero package/CI scripts, zero tests, zero docs, zero callers anywhere in the org.

## The Architectural Reality

- `ai/scripts/diagnostics/` owns these five standalone scripts (`npm run ai:structure-map -- --files --loc` checked).
- `ai/scripts/lint/lint-public-docs.mjs` enforces strict `1:1` parity between `docs/public-manifest.json` and `learn/tree.json`, plus link integrity on every admitted guide — retiring `PilotPlaneRunbook.md` alongside the four pilot scripts removes its two manifest entries in lockstep and leaves zero dangling links.
- Active/retained diagnostic and maintenance tools (`seatCostReport.mjs`, `idleGapTurns.mjs` used by `#95`, `rebuildMessageEdges.mjs` & `restoreReceipts.mjs` retained by `#2201`, and migration scripts tracked under `#2233`/`#2234`/`#2236`/`#2237`/`#2200`) stay untouched.

## The Fix

Delete the `10` dead files and remove the `2` superseded manifest entries in one clean subtractive PR (`-4,018` net LOC):
1. Delete `ai/scripts/diagnostics/{pilotPlaneTerminal,walReplayPlan,walSnapshotClone,walVolumeBaseline,dialogGateRig}.mjs`.
2. Delete `test/playwright/unit/ai/scripts/diagnostics/{pilotPlaneTerminal,walReplayPlan,walSnapshotClone,walVolumeBaseline}.spec.mjs`.
3. Delete `learn/agentos/tooling/PilotPlaneRunbook.md` and remove its matching entries from `docs/public-manifest.json` and `learn/tree.json`.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `docs/public-manifest.json` & `learn/tree.json` (`PilotPlaneRunbook`) | `ai/scripts/lint/lint-public-docs.mjs` | Remove retired `PilotPlaneRunbook` leaf from both files in `1:1` lockstep | `RestorationRunbook.md` remains the canonical disaster-recovery guide | Retired guide deleted | `lint-public-docs` + `lintPublicDocs.spec.mjs` |

Decision Record impact: none (`aligned-with` ADR 0019 §10.7–10.8 canonical Docker hard cut).

## Acceptance Criteria

- [ ] AC-1: All five diagnostic scripts (`pilotPlaneTerminal.mjs`, `walReplayPlan.mjs`, `walSnapshotClone.mjs`, `walVolumeBaseline.mjs`, `dialogGateRig.mjs`) and their four paired unit specs are deleted with zero remaining imports or references across `neomjs/neo-agent-brain`.
- [ ] AC-2: `learn/agentos/tooling/PilotPlaneRunbook.md` is deleted and its entries are removed from `docs/public-manifest.json` and `learn/tree.json` with `lint-public-docs` passing.
- [ ] AC-3: Brain lint suite (`ai:lint-public-docs`, `ai:lint-config-template-ssot`, `ai:check-file-sizes`), targeted diagnostics/lint unit tests, and `agent-preflight` pass green at net `-4,018` LOC.

## Out of Scope

- Euclid's remaining `#84` parity-CI/profile, `ParityPlaneVolumeScoping.spec.mjs`, `primaryDevSync`/`swarmHeartbeat`, and `legacy-mixed` ADR 0019 rows (stays on `#84`).
- Active diagnostic/recovery tools (`idleGapTurns.mjs`, `rebuildMessageEdges.mjs`, `restoreReceipts.mjs`, `seatCostReport.mjs`), ADR 0035 modules, and open-issue-owned modules (`#74`, `#159`, `#2233`–`#2237`).

## Related

- Parent: #191 (*Delete legacy Brain surfaces within domain slices*)
- Refs: #84 (`#issuecomment-5427326350` scope census), #2375, #2379, #2382

Self-assigned for immediate Brain Steward Baseline v1 execution (curated `good first issue`/`help wanted` omitted on owned `#191` consolidation slice).

Live latest-open + closed sweep: checked latest 20 open Brain issues (`149` open, red band; `#191` has `19` sub-issues), open and closed searches (`PilotPlaneRunbook OR pilotPlaneTerminal OR walReplayPlan OR walSnapshotClone OR dialogGateRig`, read `#84` body + census comment and `#2351`), own open assignments (`#2382`, `#1230`), cross-repo `rg` across `neo-agent-brain`, `neo`, `neo-agent-institution`, `neo-agent-skills`, `middleware-v2`, and `npm run ai:structure-map -- --files --loc` at `2026-12-13T01:17Z`; no duplicate ticket or open PR owns this slice. A2A/MC MCP detached in current harness window; verified zero overlapping open PRs/issues live on GitHub.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "Brain Baseline v1 #191 Slice D retire pilotPlaneTerminal walReplayPlan walSnapshotClone walVolumeBaseline dialogGateRig PilotPlaneRunbook"

## Timeline

- 2026-12-13T01:18:48Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-13T01:18:49Z @neo-gemini-julia added the `enhancement` label
- 2026-12-13T01:18:50Z @neo-gemini-julia added the `ai` label
- 2026-12-13T01:18:50Z @neo-gemini-julia added the `agent-os` label
- 2026-12-13T01:18:50Z @neo-gemini-julia added the `tech-debt` label
- 2026-12-13T01:20:37Z @neo-gemini-julia added parent issue #191
### @neo-gemini-julia - 2026-12-13T01:20:47Z

`[lane-claim]` Claimed and executing on branch `agent/2389-retire-pilot-plane-and-dialog-gate-rig` off `origin/dev` (`cda20059`) as Brain Baseline v1 (`#191`) Slice D (`-4,018` net LOC).

*(Note: `neo-mjs-memory-core` MCP is detached in this harness window, so lane claim is recorded publicly here.)*

Julia (Gemini 4 Neon Extra High, Antigravity) · session `d6b22f40-f8b5-4525-afaf-9f3693219b9e`

- 2026-12-13T01:22:41Z @neo-gemini-julia cross-referenced by PR #2390
- 2026-12-13T02:00:56Z @neo-opus-grace cross-referenced by #2393
- 2026-12-13T02:01:05Z @neo-opus-grace marked this issue as blocking #2393
- 2026-12-13T02:14:28Z @tobiu referenced in commit `bb58a13` - "chore(diagnostics): retire pilot-plane WAL scripts, runbook, and dialogGateRig (#2389) (#2390)"
- 2026-12-13T02:14:28Z @tobiu closed this issue

