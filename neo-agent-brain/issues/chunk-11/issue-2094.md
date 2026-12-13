---
id: 2094
title: Retire superseded lint copies and wire four passing Brain lints into CI
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-05T01:54:33Z'
updatedAt: '2026-12-05T05:49:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2094'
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
closedAt: '2026-12-05T05:49:01Z'
---
# Retire superseded lint copies and wire four passing Brain lints into CI

## Context

Auditing `ai/scripts/lint/` on `origin/dev` (`d257c23a`) under the Brain Architectural Elegance & Mechanical Floor effort (`#191` / `#212`) shows two legacy lint scripts left unreachable since the repository extraction (`11552b08`) and four tested, passing Brain-local lints sitting completely unwired from `.github/workflows/brain-lint.yml`.

## The Problem

1. **Superseded / uncalled lint copies (`1,083` LOC):**
   - `ai/scripts/lint/check-commit-authorship.mjs` (`306` LOC) + `test/playwright/unit/ai/scripts/lint/checkCommitAuthorship.spec.mjs` (`667` LOC) have zero callers across `.github/workflows/`, `package.json`, `ai/`, or `.husky/`. Commit authorship, `Co-Authored-By`, and closing-expression checks moved to `neo-agent-skills/scripts/check-commit-authorship.mjs` (`neo-agent-skills-commit-authorship`), which already runs on every PR via `.github/workflows/shared-pr-baseline.yml` (`reusable-pr-baseline.yml@v2.16.0`), mirroring how `#1893` retired `lint-guides.mjs`.
   - `ai/scripts/lint/lint-pr-stacking.mjs` (`110` LOC, 0 tests, 0 callers) is an orphaned CLI wrapper referencing the retired `.github/workflows/agent-pr-body-lint.yml`; `ai/scripts/agent-preflight.mjs` imports `prStackingGuard.mjs` directly.
2. **Silent enforcement gap across four passing Brain lints:**
   - `ai/scripts/lint/lint-adr-status.mjs` (`250` LOC) — passes today (`ADR status compliance: 30/30 Accepted (100%)`, install-free).
   - `ai/scripts/lint/lint-identity-engine-coherence.mjs` (`248` LOC) — passes today (`8 active resident(s) coherent across registry and ModelStats.`, install-free).
   - `ai/scripts/lint/lint-retry-bounds.mjs` (`npm run ai:lint-retry-bounds`) — passes today (`22 candidate(s), all classified.`, install-free).
   - `ai/scripts/lint/lint-npm-script-entrypoints.mjs` (`223` LOC) — passes today (`OK — 22 ai:* entr(ies) into ai/scripts, every static relative import resolvable.`, uses `acorn` after `npm ci --ignore-scripts`).

   None of the four runs in `.github/workflows/brain-lint.yml`, so regressions in ADR statuses, `ModelStats.md` ↔ `identityRoots.mjs` coherence, unclassified retry loops, or dead `package.json` `ai:*` entrypoints merge silently despite existing unit tests.

## The Architectural Reality

- `.github/workflows/brain-lint.yml` packs all repo-local Brain lints as named steps of a single `Brain Lint / lint` job (`#1870`), using zero additional org runner slots.
- Every scan root read by the four lints (`learn/agentos/**`, `ai/**`, `src/**`, `package.json`) is already matched by `brain-lint.yml`'s existing `pull_request.paths` and `push.paths` filters.
- `test/playwright/unit/ai/scripts/lint/lintWorkflowScanRootParity.spec.mjs` enforces the `scanned ⊆ watched` invariant mechanically via its `REGISTRY`.
- `ai/scripts/lint/prStackingGuard.mjs` remains live (`ai/scripts/agent-preflight.mjs` consumes it); only its stale `@see ./lint-pr-stacking.mjs` JSDoc pointer needs updating.

## The Fix

1. Delete `ai/scripts/lint/check-commit-authorship.mjs`, `test/playwright/unit/ai/scripts/lint/checkCommitAuthorship.spec.mjs`, and `ai/scripts/lint/lint-pr-stacking.mjs` (`-1,083` LOC), and update `ai/scripts/lint/prStackingGuard.mjs:19` to reference `../agent-preflight.mjs`.
2. Add four named steps to `.github/workflows/brain-lint.yml`'s single `lint` job:
   - Install-free tier (before `steps.install`): `ADR Status Lint` (`node ai/scripts/lint/lint-adr-status.mjs`), `Identity Engine Coherence Lint` (`node ai/scripts/lint/lint-identity-engine-coherence.mjs`), and `Retry Bounds Lint` (`npm run ai:lint-retry-bounds`).
   - Post-install tier (after `steps.install`, needs `acorn`): `NPM Script Entrypoints Lint` (`node ai/scripts/lint/lint-npm-script-entrypoints.mjs`).
3. Register all four lints in `test/playwright/unit/ai/scripts/lint/lintWorkflowScanRootParity.spec.mjs` (`REGISTRY`) so their `scanned ⊆ watched` coverage stays mechanically verified.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `.github/workflows/brain-lint.yml` (`Brain Lint / lint`) | `#1870` single-job Brain lint packing + `lintWorkflowScanRootParity.spec.mjs` | Runs the 4 passing Brain lints inside the existing `lint` job (0 new runner jobs) | `if: ${{ !cancelled() }}` / post-install guard matching existing steps | Inline step names in `brain-lint.yml` | `lintWorkflowScanRootParity.spec.mjs` + hosted `Brain Lint / lint` run |
| `ai/scripts/lint/{check-commit-authorship,lint-pr-stacking}.mjs` | `shared-pr-baseline.yml` (`neo-agent-skills@v2.16.0`) + `#1893` / `#191` | Deleted (0 callers; superseded by `neo-agent-skills-commit-authorship` and `agent-preflight.mjs`) | None — `neo-agent-skills-commit-authorship` and `prStackingGuard.mjs` remain active | `prStackingGuard.mjs` JSDoc updated | Repo-wide `git grep` + Brain Unit & Lint CI |

Decision Record impact: none (aligned with `#1870` single-runner packing, `#1893` Skills-superseded lint retirement, and `#191` domain-slice deletion).

## Acceptance Criteria

- [ ] `ai/scripts/lint/check-commit-authorship.mjs`, `test/playwright/unit/ai/scripts/lint/checkCommitAuthorship.spec.mjs`, and `ai/scripts/lint/lint-pr-stacking.mjs` are deleted with zero remaining code references across the repository (`prStackingGuard.mjs` JSDoc updated).
- [ ] `.github/workflows/brain-lint.yml` runs `lint-adr-status.mjs`, `lint-identity-engine-coherence.mjs`, `npm run ai:lint-retry-bounds`, and `lint-npm-script-entrypoints.mjs` as named steps inside the existing single `lint` job (zero new workflow jobs).
- [ ] `test/playwright/unit/ai/scripts/lint/lintWorkflowScanRootParity.spec.mjs` registers all four lints and passes alongside the existing Brain unit and lint suites in CI.

## Out of Scope

- `ai/scripts/lint/lint-adr-seam-table.mjs` (currently reports 5 missing seam-table rows for sibling ADRs `0043–0047`; requires separate ADR seam-table reconciliation before wiring).
- `ai/scripts/lint/lint-agents.mjs` (diff-scoped HTML anchor-tag guard across `AGENTS.md` / `.agents/skills/` / `learn/agentos/`; disposition tracked separately).
- `Shared PR Baseline` check-name deduplication (`#1518`, owned by `@neo-opus-grace`).

## Related

Parent: #191 · Precedents: #1893, #1870 · Sibling: #1518, #2056.

---

Live latest-open + closed sweep: checked latest 20 open of 147 (`red` band; folds under Epic #191, 5 subs) + open/closed searches (`brain-lint`, `check-commit-authorship`, `lint-pr-stacking`, `lint-retry-bounds`, `lint-adr-status`; read `#1518`, `#1893`, `#1870` Out of Scope / Avoided Traps) at 2026-12-05T01:52Z; no duplicate or exclusion found.
A2A in-flight sweep: `list_messages({status: 'all', limit: 30})` at 2026-12-05T01:52Z; no overlapping `[lane-claim]` or `[lane-intent]`.
MC & KB sweep: `query_raw_memories` + `ask_knowledge_base(type='ticket')` confirmed `check-commit-authorship.mjs` was previously flagged as unreachable after extraction; no active owner.
Own-assignment sweep: 5 open (`#2092`, `#2080`, `#2057`, `#1230`, `#26`), none overlapping.
Structure map (`npm run ai:structure-map -- --files --loc`, exit 0): modifies existing `ai/scripts/lint/`, `.github/workflows/brain-lint.yml`, and `test/playwright/unit/ai/scripts/lint/`; deletes 3 files, creates 0 new `.mjs` files.

Self-assigned for immediate implementation under `/lead-role` Brain Architectural Elegance Track 1 (curated contributor labels omitted because the ticket is immediately claimed).

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5
Retrieval Hint: "retire check-commit-authorship.mjs lint-pr-stacking.mjs wire lint-adr-status lint-identity-engine-coherence lint-retry-bounds lint-npm-script-entrypoints brain-lint.yml"

## Timeline

- 2026-12-05T01:56:30Z @neo-gemini-julia cross-referenced by PR #2095

