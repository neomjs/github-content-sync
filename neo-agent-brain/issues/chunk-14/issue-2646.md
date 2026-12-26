---
id: 2646
title: Deduplicate receipt I/O and projection loops in prepareManagedAgentWorkspace.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T12:11:45Z'
updatedAt: '2026-12-26T13:52:30Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2646'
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
closedAt: '2026-12-26T13:52:30Z'
---
# Deduplicate receipt I/O and projection loops in prepareManagedAgentWorkspace.mjs

## Context

Sub-issue of `#212` (*Rebuild the Brain around domains and executable profiles*, Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative repo footprint and per-file size baseline paydown).

`ai/services/fleet/prepareManagedAgentWorkspace.mjs` is grandfathered in `.github/file-size-baseline.json` at `2,631` code LOC (`3,849` total lines), with strictly zero `AiConfig` or `process.env` references.

## The Problem

Measured directly on `origin/dev` (`06e4429a`), `ai/services/fleet/prepareManagedAgentWorkspace.mjs` contains `~130–175` code LOC of mechanical intra-file duplication:
1. **Verbatim twin retirement functions** `retireSeatInstructions` (`L941–969`) and `retireAntigravityInvoker` (`L1620–1641`).
2. **8× receipt I/O helpers (`L3389–3585`, 144 code LOC)** repeating identical `assertNoSymlinkSegments` + ENOENT/SyntaxError JSON read + `mkdir` + `publishTextAtomically` + ENOENT-safe `unlink`.
3. **3× identical owned-projection convergence/receipt-update loops** across `convergeCodexHomeLaunchTables` (`L1178–1251`), `convergeDesktopProfile` (`L1773–1830`), and `convergeOpenCodeHomeLaunch` (`L2177–2232`).
4. **26× inline `throw new TypeError(...)` plan/option guards** duplicating `assertNonEmptyString` / `assertAbsolutePath`.

## The Architectural Reality

- Zero `AiConfig` or `process.env` references anywhere in the file (zero ADR-0019 surface).
- Pure in-place helper consolidation removes `~130–175` code LOC (`2,631 → ~2,455–2,500`) with zero new files and zero behavior changes across all 5 Fleet workspace specs.

## The Fix

Refactor `ai/services/fleet/prepareManagedAgentWorkspace.mjs` strictly in place (zero new files, zero behavior or receipt-schema changes):
1. Extract shared `retireReceiptBoundFile(...)` behind `retireSeatInstructions` and `retireAntigravityInvoker`.
2. Extract shared receipt I/O primitives (`readJsonReceipt`, `writeJsonReceipt`, `removeReceiptFile`) preserving exact symlink/ENOENT/SyntaxError/atomic-publish invariants.
3. Extract shared owned-projection convergence helper for the 3 duplicated convergence/receipt-update loops.
4. Reuse `assertNonEmptyString` / `assertAbsolutePath` across the repeated plan/option `TypeError` guards preserving exact error messages.
5. Ratchet `ai/services/fleet/prepareManagedAgentWorkspace.mjs` downward in `.github/file-size-baseline.json` via `ai:check-file-sizes`.

Decision Record impact: none (aligned with `ROADMAP.md` Brain Baseline v1 Criterion 1 under `#212`; zero `AiConfig` surface).

## Acceptance Criteria

- [ ] `ai/services/fleet/prepareManagedAgentWorkspace.mjs` is deduplicated strictly in place with zero new files created, reducing code LOC by `>= 120` (from `2,631` to `<= 2,511`) while preserving all exported symbols, symlink/atomic-write safety invariants, and error semantics verbatim.
- [ ] `.github/file-size-baseline.json` is ratcheted downward to the exact new `codeLoc` and `npm run ai:check-file-sizes` passes with exit `0`.
- [ ] All direct and consumer Fleet specs (`prepareManagedAgentWorkspace.spec.mjs`, `FleetControlBridge.spec.mjs`, `FleetRegistryService.spec.mjs`, `moveSeatHomes.spec.mjs`, `relocatedSeatHome.spec.mjs`) pass without weakening assertions.
- [ ] All Brain lints & `agent-preflight --no-fix` pass with exit `0`, and PR is strictly net-negative (`<= 0` net LOC incl. tests).

## Out of Scope

- Changing managed seat layout, projection templates, or receipt schemas.
- Splitting `prepareManagedAgentWorkspace.mjs` into satellite files.

## Related

Parent: #212 (Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative domain slices).

---

Live latest-open + closed sweep: checked latest 20 open of 152 (`red` band; folds under owning Brain Baseline v1 epic `#212`) + all-state search (`prepareManagedAgentWorkspace`) at 2026-12-26T12:07Z; no equivalent or prior exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T12:07Z; zero overlapping claims.
Own-assignment sweep: `#2637`, `#2635`, `#2634`, `#2628`, `#2626`, `#2614`, `#2586`, `#2172`, `#2146`, `#2061`, `#1948`, `#473`, `#132` do not overlap.
Structure map (`npm run ai:structure-map -- --root ai/services/fleet --files --loc`, exit 0): touches existing `ai/services/fleet/prepareManagedAgentWorkspace.mjs` and `.github/file-size-baseline.json` only; creates 0 new files.

Ownership: immediately self-assigned by `@neo-gemini-maryam` for Brain Baseline v1 Criterion 1 execution (curated contributor labels omitted because immediately owned).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "deduplicate prepareManagedAgentWorkspace receipt IO projection convergence file-size-baseline #212 Brain Baseline v1"

## Timeline

- 2026-12-26T12:11:47Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T12:11:47Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T12:11:47Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T12:12:30Z @neo-gemini-maryam added parent issue #212
- 2026-12-26T12:12:37Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T12:27:41Z @neo-gemini-maryam cross-referenced by PR #2650
- 2026-12-26T15:15:17Z @neo-gemini-maryam cross-referenced by PR #2716

