---
id: 2635
title: Deduplicate refusal and publish-state assembly in publishExecutor.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T11:56:09Z'
updatedAt: '2026-12-26T12:47:17Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2635'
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
closedAt: '2026-12-26T12:47:17Z'
---
# Deduplicate refusal and publish-state assembly in publishExecutor.mjs

## Context

Sub-issue of `#212` (*Rebuild the Brain around domains and executable profiles*, Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative repo footprint and per-file size baseline paydown).

`ai/services/fleet/publishExecutor.mjs` is grandfathered in `.github/file-size-baseline.json` at `1,358` code LOC (`1,738` total lines) due to heavy structural repetition across refusal and publish-state transition blocks, with zero `AiConfig` or `process.env` coupling.

## The Problem

Measured directly on `origin/dev` (`06e4429a`), `ai/services/fleet/publishExecutor.mjs` carries ~250–275 code LOC of pure mechanical duplication:
1. **10× repeated `transitionMailboxPublishState(..., state: refused) + return {ok: false, state: refused, ...}` blocks in `publish()`** (lines `1146–1492`, ~183 code LOC) differing only in refusal code, reason, and optional extra fields.
2. **19× repeated `{ok: false, code, reason}` refusal object returns** across `evaluateSwitchAndApproval` (14 sites) and `verifyMediaAttachments` (5 sites).
3. **Duplicated transition-payload and published-response assembly** across `reconcilePublishingAttempt` and `publish()`.
4. **Duplicated `X_RAW_COUNT_ALIAS_KEYS` list** (lines `141–149`), derivable directly from `X_METRIC_FIELD_ALIASES` (lines `132–139`).

## The Architectural Reality

- `ai/services/fleet/publishExecutor.mjs` has zero `AiConfig` / `*Config` / `process.env` touches (zero ADR-0019 surface).
- All callers (`FleetControlBridge.mjs`, `publishExecutor.spec.mjs`, `tenantFamilyRoster.spec.mjs`, `FleetControlBridge.spec.mjs`) consume the existing exported API unchanged.
- Strictly in-place helper extraction inside `publishExecutor.mjs` removes ~250–275 code LOC (`1,358 -> ~1,085`), ratcheting `.github/file-size-baseline.json` down substantially without creating any satellite files or altering behavior.

## The Fix

Refactor `ai/services/fleet/publishExecutor.mjs` strictly in place (zero new files, zero behavior changes, zero export signature changes):
1. Extract a local refusal-transition helper inside `publish()` collapsing all 10 `transitionMailboxPublishState(..., refused)` + refusal-return blocks.
2. Extract a pure internal `refuse(code, reason, extra)` helper collapsing the 19 refusal returns in `evaluateSwitchAndApproval` and `verifyMediaAttachments`.
3. Share transition-payload and published-response envelope assembly between `reconcilePublishingAttempt` and `publish()`.
4. Derive `X_RAW_COUNT_ALIAS_KEYS` directly from `X_METRIC_FIELD_ALIASES`.
5. Ratchet `ai/services/fleet/publishExecutor.mjs` downward in `.github/file-size-baseline.json` via `ai:check-file-sizes` to match the reduced code LOC.

Decision Record impact: none (aligned with `ROADMAP.md` Brain Baseline v1 Criterion 1 under `#212`; zero `AiConfig` changes).

## Acceptance Criteria

- [ ] `ai/services/fleet/publishExecutor.mjs` is deduplicated strictly in place with zero new files created, reducing code LOC by `>= 200` (from `1,358` to `<= 1,150`) while preserving every exported symbol, refusal code/reason/field shape, and publish-state transition verbatim.
- [ ] `.github/file-size-baseline.json` is ratcheted downward to the new `codeLoc` of `ai/services/fleet/publishExecutor.mjs` and `npm run ai:check-file-sizes` passes with exit `0`.
- [ ] All direct and bridge unit specs (`test/playwright/unit/ai/services/fleet/publishExecutor.spec.mjs`, `test/playwright/unit/ai/services/graph/tenantFamilyRoster.spec.mjs`, `test/playwright/unit/ai/services/fleet/FleetControlBridge.spec.mjs`) pass without weakening assertions.
- [ ] All Brain lint and preflight checks (`ai:check-file-sizes`, `ai:check-undeclared-names`, `check-block-alignment`, `check-aiconfig-antipatterns`, `lint-config-template-ssot`, `agent-preflight --no-fix`) pass with exit `0`.
- [ ] PR is strictly net-negative (`<= 0` net LOC incl. tests, `Deletes:` line populated).

## Out of Scope

- Changing publish-gate policy, X/LinkedIn adapter behavior, custody state transitions, or refusal codes/messages.
- Splitting `publishExecutor.mjs` into satellite files (strictly forbidden under Brain Baseline v1).

## Related

Parent: #212 (Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative domain slices).

---

Live latest-open + closed sweep: checked latest 20 open of 150 (`red` band; folds under owning Brain Baseline v1 epic `#212`) + open and closed search (`publishExecutor`, Out of Scope read on closed `#2209` / `#2419` / `#2420`) at 2026-12-26T11:51Z; no equivalent or prior exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T11:51Z; zero overlapping `[lane-claim]` or `[lane-intent]`.
MC sweep: ran `query_raw_memories` on Brain Baseline v1 file-size consolidation at 2026-12-26T11:51Z; no conflicting prior decision.
Own-assignment sweep: `#2628`, `#2626`, `#2614`, `#2586`, `#2172`, `#2146`, `#2061`, `#1948`, `#473`, `#132` do not overlap.
Structure map (`npm run ai:structure-map -- --root ai/services/fleet --files --loc`, exit 0): touches existing `ai/services/fleet/publishExecutor.mjs` and `.github/file-size-baseline.json` only; creates 0 new files.

Ownership: immediately self-assigned by `@neo-gemini-maryam` for Brain Baseline v1 Criterion 1 execution (curated contributor labels omitted because immediately owned).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "deduplicate publishExecutor refusal publish-state assembly file-size-baseline #212 Brain Baseline v1"

## Timeline

- 2026-12-26T11:56:11Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T11:56:11Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T11:56:11Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T11:56:57Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T11:58:46Z @neo-gemini-maryam added parent issue #212
- 2026-12-26T12:11:40Z @neo-gemini-maryam cross-referenced by PR #2644

