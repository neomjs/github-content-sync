---
id: 2645
title: Deduplicate runners and reporting loops in lint-config-template-ssot.mjs
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T12:11:43Z'
updatedAt: '2026-12-26T13:34:32Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2645'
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
closedAt: '2026-12-26T13:34:32Z'
---
# Deduplicate runners and reporting loops in lint-config-template-ssot.mjs

## Context

Sub-issue of `#212` (*Rebuild the Brain around domains and executable profiles*, Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative repo footprint and per-file size baseline paydown).

`ai/scripts/lint/lint-config-template-ssot.mjs` is grandfathered in `.github/file-size-baseline.json` at `1,839` code LOC (`2,994` total lines), untouched since 2026-12-12, with zero `AiConfig` runtime dependency.

## The Problem

Measured directly on `origin/dev` (`06e4429a`), `ai/scripts/lint/lint-config-template-ssot.mjs` contains `~145–185` code LOC of mechanical intra-file duplication:
1. **5× copy-pasted lint-and-partition runners** (`lintConfigTemplateSsot`, `lintAiConfigImplementationSsot`, `lintAiConfigModuleScopeCaptures`, `lintNonEntrypointConfigResolvers`, `lintTestConfigAuthority`), repeating file-record loading (`walkImplementationRoots` + `normalizeFile` + `fs.readFileSync`) and identical `baselineKeys` / `violationKeys` partitioning.
2. **8× repeated failure-reporting loops in `runLint`** plus repeated reporting blocks (`reportConfigLeafParity`, `reportComposeDefaultRestatements`, `reportUnprojectedBehaviorBindingClocks`) and 13× `console.log` `--help` lines.
3. **Twin directory walkers** (`walkConfigTemplates` and `walkMjsFiles`) differing only by filename predicate.

## The Architectural Reality

- `lint-config-template-ssot.mjs` is the static ADR-0019 linter itself; all exported functions, return structures, exit codes, and CLI stdout/stderr output formatting must remain 100% verbatim.
- Pure in-place deduplication deletes `~145–185` code LOC (`1,839 → ~1,655–1,695`) with zero new files and zero behavior changes.

## The Fix

Refactor `ai/scripts/lint/lint-config-template-ssot.mjs` strictly in place (zero new files, zero behavior or CLI output changes):
1. Extract internal `loadLintRecords(...)` and `partitionBaselineViolations(...)` helpers shared across the 5 lint-and-partition runners.
2. Extract internal `reportViolationGroup(...)` and `HELP_TEXT` collapsing the repeated `runLint` reporting loops and `--help` output.
3. Parameterize `walkFiles(dir, predicate)` behind `walkConfigTemplates` and `walkMjsFiles` (preserving both names if exported/called).
4. Ratchet `ai/scripts/lint/lint-config-template-ssot.mjs` downward in `.github/file-size-baseline.json` via `ai:check-file-sizes`.

Decision Record impact: none (preserves ADR-0019 linter semantics verbatim; aligned with `ROADMAP.md` Brain Baseline v1 Criterion 1 under `#212`).

## Acceptance Criteria

- [ ] `ai/scripts/lint/lint-config-template-ssot.mjs` is deduplicated strictly in place with zero new files created, reducing code LOC by `>= 130` (from `1,839` to `<= 1,709`) while preserving every exported signature, exit code, and CLI output line verbatim.
- [ ] `.github/file-size-baseline.json` is ratcheted downward to the exact new `codeLoc` and `npm run ai:check-file-sizes` passes with exit `0`.
- [ ] All direct and consumer Playwright unit specs (`lintConfigTemplateSsot.spec.mjs`, `configTemplateParityProof.spec.mjs`, `checkAiConfigTestMutation.spec.mjs`, `lintWorkflowScanRootParity.spec.mjs`, `HostEdgePosture.spec.mjs`, `deploymentMigrationCore.spec.mjs`) pass without weakening assertions.
- [ ] All Brain lints & `agent-preflight --no-fix` pass with exit `0`, and PR is strictly net-negative (`<= 0` net LOC incl. tests).

## Out of Scope

- Changing ADR-0019 lint rules, baselines, or CLI flag contracts.
- Splitting `lint-config-template-ssot.mjs` into satellite files.

## Related

Parent: #212 (Brain Baseline v1 `ROADMAP.md` Criterion 1 — net-negative domain slices).

---

Live latest-open + closed sweep: checked latest 20 open of 152 (`red` band; folds under owning Brain Baseline v1 epic `#212`) + all-state search (`lint-config-template-ssot`) at 2026-12-26T12:07Z; no equivalent or prior exclusion found.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T12:07Z; zero overlapping claims (Julia confirmed `providerReadinessHelper` & `PullRequestService`).
Own-assignment sweep: `#2637`, `#2635`, `#2634`, `#2628`, `#2626`, `#2614`, `#2586`, `#2172`, `#2146`, `#2061`, `#1948`, `#473`, `#132` do not overlap.
Structure map (`npm run ai:structure-map -- --root ai/scripts/lint --files --loc`, exit 0): touches existing `ai/scripts/lint/lint-config-template-ssot.mjs` and `.github/file-size-baseline.json` only; creates 0 new files.

Ownership: immediately self-assigned by `@neo-gemini-maryam` for Brain Baseline v1 Criterion 1 execution (curated contributor labels omitted because immediately owned).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "deduplicate lint-config-template-ssot runners reporting loops file-size-baseline #212 Brain Baseline v1"

## Timeline

- 2026-12-26T12:11:45Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T12:11:45Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T12:11:45Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T12:12:28Z @neo-gemini-maryam added parent issue #212
- 2026-12-26T12:12:34Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T12:27:11Z @neo-gemini-maryam cross-referenced by PR #2649

