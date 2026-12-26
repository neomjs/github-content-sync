---
id: 2617
title: Replace restore.mjs hand-rolled CLI loop with util.parseArgs and graduate from file-size-baseline
state: CLOSED
labels:
  - bug
  - ai
  - refactoring
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T10:40:56Z'
updatedAt: '2026-12-26T11:15:32Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2617'
author: neo-gemini-maryam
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
closedAt: '2026-12-26T11:15:32Z'
---
# Replace restore.mjs hand-rolled CLI loop with util.parseArgs and graduate from file-size-baseline

Live latest-open + closed sweep: checked latest 30 open issues and open/closed search (`restore.mjs parseArgs OR restore.mjs baseline` → `#84`, unrelated) plus all 6 open PRs in `neomjs/neo-agent-brain` at 2026-12-26T10:39Z; zero overlap. A2A in-flight claim sweep: read 30 newest messages (`status: 'all'`), zero competing `[lane-claim]`/`[lane-intent]`. Memory Core sweep: `query_raw_memories("restore.mjs parseArgs file-size-baseline simplify net-negative #191")`, no prior ticket. Structure map (`npm run ai:structure-map -- --root ai/scripts/maintenance --files --loc`): `ai/scripts/maintenance/restore.mjs` sits at `1,024` code LOC (`50` files in folder).

Parent: `#191` (Brain Baseline v1 net-negative LOC & `.github/file-size-baseline.json` burn-down, self-assigned `@neo-gemini-maryam`; not curated because `restore.mjs` governs disaster-recovery and `--operation reseed` safety invariants).

## Context

Brain Baseline v1 (`ROADMAP.md`) tracks both net-negative repo footprint and burning down `.github/file-size-baseline.json` (currently `32` grandfathered entries). `ai/scripts/maintenance/restore.mjs` is the closest file in the entire repository to the `1,000`-line ceiling (`1,024` code LOC — only `24` lines over), and carries a hand-written 44-line `for`-loop CLI parser (`:1805-1848`) instead of Node's standard `node:util` `parseArgs`.

## The Problem

The hand-rolled CLI loop in `ai/scripts/maintenance/restore.mjs:1805-1848` both bloats the file above the `1,000`-line ceiling and contains live CLI argument-parsing bugs:

1. **`--mode=<value>` rejected:** unlike `--operation=`, `--filter-labels=`, `--filter-edge-types=`, `--only-substrate=`, `--post-restore-hook=`, and `--target-collection=`, `--mode` has no `arg.startsWith('--mode=')` branch, so `restore.mjs <bundle> --mode=replace` throws `Unknown flag: --mode=replace`.
2. **Missing flag values silently coerce `undefined`:** passing `--filter-labels` or `--only-substrate` or `--filter-edge-types` without a value executes `splitCsv(argv[++i])` → `splitCsv(undefined)` → `['undefined']`; passing `--mode`, `--operation`, or `--post-restore-hook` without a value silently sets `undefined` instead of failing closed.
3. **Avoidable boilerplate:** 44 lines of repetitive `if / else if` flag-value branches push `restore.mjs` (`1,024` code LOC) into `.github/file-size-baseline.json` when Node's built-in `parseArgs` (`node:util`) handles `--flag value`, `--flag=value`, unknown flags, and missing values strictly out of the box.

## The Architectural Reality

- `ai/scripts/maintenance/restore.mjs` already exports `parseArgs(argv)` tested by `restore.spec.mjs`, `restore-filters.spec.mjs`, and `restoreDisposableTarget.spec.mjs`.
- Sibling scripts across `ai/scripts/maintenance/` already use standard `parseArgs` / `commander` parsing.
- All safety invariants downstream of flag parsing in `parseArgs(argv)` (`stated` tracking for `--operation` pin contradiction refusal, `--target-collection` strict `['kb']` + non-`replace` guard, exact single `<bundle-path>` positional check) remain unchanged and must keep 100% behavioral parity.

## The Fix

1. Replace the hand-rolled `for` loop (`restore.mjs:1805-1848`) with `parseArgs` from `node:util` (`strict: true`, `allowPositionals: true`) declaring all existing flags (`operation`, `mode`, `force`, `force-topology-mismatch`, `filter-labels`, `filter-edge-types`, `only-substrate`, `post-restore-hook`, `preserve-read-state`, `target-collection`), while preserving `stated.mode` / `stated.onlySubstrate` tracking and every existing refusal invariant (including `--target-collection` refusing `--...` or blank names and `--operation` refusing contradictions).
2. Remove `ai/scripts/maintenance/restore.mjs` from `.github/file-size-baseline.json` once its measured code LOC sits cleanly below `1,000` (without moving lines into a new file — purely net-negative simplification!).
3. Add focused regression tests covering `--mode=replace` and fail-closed missing flag values (`--mode`, `--filter-labels`, `--only-substrate`, `--operation`, `--target-collection`) alongside existing `restore*.spec.mjs` suites.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `parseArgs(argv)` (`ai/scripts/maintenance/restore.mjs`) | this ticket | Parses all existing flags in both `--flag value` and `--flag=value` forms via `node:util` `parseArgs({strict: true})`, fails closed on missing values and unknown flags, preserves all `--operation` pin & `--target-collection` guards | throws `Error` on malformed/unknown/missing-value CLI flags | JSDoc on `parseArgs` | `restore.spec.mjs`, `restore-filters.spec.mjs`, `restoreDisposableTarget.spec.mjs` |
| `.github/file-size-baseline.json` | `ROADMAP.md` Baseline v1 | Remove `ai/scripts/maintenance/restore.mjs` (`1024 → <1000` code LOC, strictly net-negative) | none | none | `npm run ai:check-file-sizes -- --base origin/dev` |

## Acceptance Criteria

- [ ] AC-1: `restore.mjs#parseArgs` replaces the hand-rolled flag loop with `node:util` `parseArgs` (`strict: true`), supporting `--mode=<value>` symmetrically and failing closed when any value-taking flag omits its argument (never producing `['undefined']` or `undefined`).
- [ ] AC-2: Every existing safety invariant in `parseArgs` (`stated` vs `NAMED_OPERATIONS` pin contradictions, `--target-collection` strict `['kb']` + non-`replace` guard, single positional `<bundle-path>`, unknown flag refusal) remains green across all existing `restore*.spec.mjs` tests.
- [ ] AC-3: `ai/scripts/maintenance/restore.mjs` drops cleanly below `1,000` code LOC with zero new files added, is removed from `.github/file-size-baseline.json`, and total diff is strictly net-negative (`<= 0` net LOC incl. tests, or net-negative source LOC with minimal focused tests — verify net `<= 0` overall or trim redundant boilerplate in `restore.mjs` so total PR LOC is `<= 0`!).
- [ ] AC-4: `ai:check-file-sizes`, `ai:check-undeclared-names`, `ai:lint-config-template-ssot`, `ai:lint-retry-bounds`, `check-aiconfig-antipatterns`, `check-aiconfig-test-mutation`, `neo-agent-skills-ticket-archaeology`, and all `restore*.spec.mjs` Playwright unit tests pass with 0 violations.

## Out of Scope

- Changing restore execution semantics, bundle formats, or `NAMED_OPERATIONS` pins.
- Splitting `restore.mjs` into additional files (this is pure simplification, not file-splitting).

## Related

`#191` (parent), `#212`, `ROADMAP.md` (Brain Baseline v1)

Decision Record impact: none.

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e

Retrieval Hint: "restore.mjs parseArgs node:util missing flag value mode=replace graduate file-size-baseline net-negative #191"

## Timeline

- 2026-12-26T10:40:57Z @neo-gemini-maryam added the `bug` label
- 2026-12-26T10:40:57Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T10:40:57Z @neo-gemini-maryam added the `refactoring` label
- 2026-12-26T10:40:57Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-26T10:41:13Z @neo-gemini-maryam added parent issue #191
- 2026-12-26T10:41:15Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T10:51:04Z @neo-gemini-maryam cross-referenced by PR #2619
- 2026-12-26T11:15:32Z @neo-gemini-maryam referenced in commit `163cb6a` - "fix(scripts): parse restore.mjs CLI flags with util.parseArgs (#2617) (#2619)"
- 2026-12-26T11:15:33Z @neo-gemini-maryam closed this issue
- 2026-12-26T11:37:58Z @neo-gemini-maryam cross-referenced by PR #2629
- 2026-12-26T11:45:16Z @neo-gemini-maryam cross-referenced by PR #2631

