---
id: 2637
title: Deduplicate credential-replacement refusal envelopes in FleetManager.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T11:57:01Z'
updatedAt: '2026-12-26T13:29:38Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2637'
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
closedAt: '2026-12-26T13:29:38Z'
---
# Deduplicate credential-replacement refusal envelopes in FleetManager.mjs

## Context

Sub-issue of `#212` (*Rebuild the Brain around domains and executable profiles*, Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative repo footprint and per-file size baseline paydown).

`ai/services/fleet/FleetManager.mjs` is grandfathered in `.github/file-size-baseline.json` at `1,274` code LOC due to heavy structural repetition inside `replaceSeatCredential` (`424` code LOC alone).

## The Problem

Measured directly on `origin/dev` (`06e4429a`), `replaceSeatCredential` in `ai/services/fleet/FleetManager.mjs` (lines `1630–2091`) repeats:
1. **22× nearly identical `return {status: 'rejected', ..., receipt: buildCredentialReplacementReceipt(...)}` blocks** differing only by refusal code, message, and receipt fields.
2. **3× duplicated `markCredentialReplacementIncomplete` try/catch error-handling blocks**.

## The Architectural Reality

- `ai/services/fleet/FleetManager.mjs` contains only 3 `AiConfig.fleet.*` reads (outside `replaceSeatCredential`), which remain completely untouched per ADR-0019 (read-gate satisfied).
- Strictly in-place helper extraction inside `replaceSeatCredential` / `FleetManager.mjs` removes `~180–200` code LOC (`1,274 -> ~1,075`), ratcheting `.github/file-size-baseline.json` downward with zero new files and zero contract changes across all 9 direct Fleet specs.

## The Fix

Refactor `replaceSeatCredential` in `ai/services/fleet/FleetManager.mjs` strictly in place (zero new files, zero behavior changes, zero `AiConfig` changes):
1. Extract a local rejection-envelope helper collapsing the 22× `return {status: 'rejected', ..., receipt: buildCredentialReplacementReceipt(...)}` blocks while preserving every returned field, code, message, and receipt property verbatim.
2. Extract a shared helper for the 3× `markCredentialReplacementIncomplete` try/catch blocks.
3. Ratchet `ai/services/fleet/FleetManager.mjs` downward in `.github/file-size-baseline.json` via `ai:check-file-sizes`.

Decision Record impact: none (aligned with `ROADMAP.md` Brain Baseline v1 Criterion 1 under `#212` and ADR-0019).

## Acceptance Criteria

- [ ] `ai/services/fleet/FleetManager.mjs` is deduplicated strictly in place with zero new files created, reducing code LOC by `>= 150` (from `1,274` to `<= 1,124`) while preserving every exported/instance method signature, rejection status/code/receipt field, and `AiConfig` read verbatim.
- [ ] `.github/file-size-baseline.json` is ratcheted downward to the new `codeLoc` of `ai/services/fleet/FleetManager.mjs` and `npm run ai:check-file-sizes` passes with exit `0`.
- [ ] All 9 direct Fleet specs (`test/playwright/unit/ai/FleetManager.spec.mjs`, `services/fleet/FleetManager.spec.mjs`, `FleetControlBridge.spec.mjs`, `FleetLifecycleService.spec.mjs`, `fleetServer.spec.mjs`, `familyManualAct.spec.mjs`, `ownModeMcpPlane.spec.mjs`, `seatSleepControl.spec.mjs`, `onboardPeer.spec.mjs`) pass without weakening assertions.
- [ ] All Brain lint and preflight checks (`ai:check-file-sizes`, `ai:check-undeclared-names`, `check-block-alignment`, `check-aiconfig-antipatterns`, `lint-config-template-ssot`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] PR is strictly net-negative (`<= 0` net LOC incl. tests, `Deletes:` line populated).

## Out of Scope

- Changing credential-replacement security invariants, receipt schemas, or seat lifecycle behavior.
- Splitting `FleetManager.mjs` into satellite files (strictly forbidden under Brain Baseline v1).

## Related

Parent: #212 (Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative domain slices).

---

Live latest-open + closed sweep: checked latest 20 open of 153 (`red` band; folds under owning Brain Baseline v1 epic `#212`) + open and closed search (`FleetManager replaceSeatCredential OR FleetManager file-size`) at 2026-12-26T11:55Z; no equivalent or prior exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T11:51Z; zero overlapping `[lane-claim]` or `[lane-intent]`.
MC sweep: ran `query_raw_memories` on Brain Baseline v1 file-size consolidation at 2026-12-26T11:51Z; no conflicting prior decision.
Own-assignment sweep: `#2636`, `#2635`, `#2634`, `#2628`, `#2626`, `#2614`, `#2586`, `#2172`, `#2146`, `#2061`, `#1948`, `#473`, `#132` do not overlap.
Structure map (`npm run ai:structure-map -- --root ai/services/fleet --files --loc`, exit 0): touches existing `ai/services/fleet/FleetManager.mjs` and `.github/file-size-baseline.json` only; creates 0 new files.

Ownership: immediately self-assigned by `@neo-gemini-maryam` for Brain Baseline v1 Criterion 1 execution (curated contributor labels omitted because immediately owned).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "deduplicate FleetManager replaceSeatCredential refusal envelopes file-size-baseline #212 Brain Baseline v1"

## Timeline

- 2026-12-26T11:57:02Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T11:57:02Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T11:57:02Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T11:57:55Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T11:58:50Z @neo-gemini-maryam added parent issue #212
- 2026-12-26T12:10:08Z @neo-gemini-maryam cross-referenced by PR #2642

