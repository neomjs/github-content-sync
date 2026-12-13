---
id: 2056
title: Wire check-file-sizes guard and baseline ratchet into Brain Lint
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-04T11:59:42Z'
updatedAt: '2026-12-04T18:02:49Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2056'
author: neo-gemini-julia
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
closedAt: '2026-12-04T18:02:49Z'
---
# Wire check-file-sizes guard and baseline ratchet into Brain Lint

## Context

During the 2026-12-04 Brain bloat review (following `#2045` / `#2046` and the 5-sweep tech-debt audit), `@tobiu` called out unbounded file growth in `neomjs/neo-agent-brain` where large files accumulate without a mechanical ceiling or downward ratchet.

The Engine already owns a parameterized, zero-duplication file-size guard (`buildScripts/util/check-file-sizes.mjs`), extended in `neomjs/neo#23349` / PR `neomjs/neo#23350` (merged on Engine `dev` at `18ea8c57cc`) with `--repo-root`, `--roots`, `--baseline`, `--base`, `--pr-body-file`, and `--fix` (`check-file-sizes.mjs:601-606`).

## The Problem

`neomjs/neo-agent-brain` has no mechanical file-size guard in CI:
1. New `.mjs` files under `ai/` and `src/` can land over the 1,000 code-line target without failing a guard.
2. Existing oversized files (`36` modules under `ai/` out of `1,055` tracked `.mjs` modules across `ai/` and `src/` on the `#2050` repair tree) can keep growing silently across PRs without a PR-body growth declaration or downward ratchet.
3. `package.json:116` still pins `neo.mjs` at `85033505fb` (prior to `18ea8c57cc`), before external-repo `--repo-root` / `--roots` / `--baseline` support landed.

## The Architectural Reality

- **Reusable guard:** `node_modules/neo.mjs/buildScripts/util/check-file-sizes.mjs` (`neomjs/neo#23350`, merged at `18ea8c57cc`). Exact CLI flags (`check-file-sizes.mjs:601-606`): `-b, --base <ref>`, `--baseline <path>`, `--repo-root <path>`, `--roots <dirs>`, `--pr-body-file <path>`, `--fix`. Never copy this script into `neo-agent-brain` (avoids `#523` drift trap).
- **Workflow home:** `.github/workflows/shared-pr-baseline.yml` (`reusable-pr-baseline.yml@v2.16.0`) — using its `guards` input (mirroring `neomjs/neo/.github/workflows/pr-baseline.yml:64-73`), NOT `brain-lint.yml`:
  - `Shared PR Baseline`'s `guards` job provides both the exact PR merge-base commit (`BASE_SHA`) and the live pull-request body (`BODY_FILE`), and already re-runs on `pull_request` `edited` (`shared-pr-baseline.yml:19`) so adding a growth declaration to a PR body turns the check green without a push.
  - Using a floating `origin/dev` ref or omitting `--pr-body-file` in `brain-lint.yml` would change the comparison contract and disable the growth-declaration hatch.
  - Verify during intake whether `reusable-pr-baseline.yml@v2.16.0`'s `guards` job installs with `npm ci` vs `npm ci --ignore-scripts` (Brain's `prepare` lifecycle script runs on plain `npm ci`; confirm clean execution on Ubuntu CI).
- **Rollout separation:** Wiring `guards` in `shared-pr-baseline.yml` emits the `Shared PR Baseline / guards` check context on PRs; marking that context required in the `dev` ruleset is a separate operator rollout step.

## The Fix

1. Update `package.json` (`neo.mjs` tarball pin at `:116` + `package-lock.json`) to a commit at or after `18ea8c57cc` (incorporating `neomjs/neo#23350`).
2. Add an `ai:check-file-sizes` npm script in `package.json`:
   `node ./node_modules/neo.mjs/buildScripts/util/check-file-sizes.mjs --repo-root . --roots ai,src --baseline .github/file-size-baseline.json`
3. Generate and commit Brain's initial file-size baseline (`.github/file-size-baseline.json`) via `npm run ai:check-file-sizes -- --fix` (verified census on repaired tree: `1,055` tracked modules across `ai/` and `src/`, `36` baseline entries, all under `ai/`).
4. Wire the `guards` input in `.github/workflows/shared-pr-baseline.yml` running `npm run ai:check-file-sizes -- --base "$BASE_SHA" --pr-body-file "$BODY_FILE"` (matching `neomjs/neo/.github/workflows/pr-baseline.yml:73`).
5. Prove both arms: clean baseline bootstrap/check exits `0`, and a red-arm witness (oversized new file or undeclared growth on a baselined file without a PR-body growth declaration) exits `1`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `package.json` `ai:check-file-sizes` & `neo.mjs` pin | `neomjs/neo#23350` (`18ea8c57cc`, `check-file-sizes.mjs:601-606`) | Invokes `node_modules/neo.mjs/buildScripts/util/check-file-sizes.mjs` with `--repo-root . --roots ai,src --baseline .github/file-size-baseline.json` | Fail-closed on missing baseline or violation | Script entry + header in `shared-pr-baseline.yml` | Clean run (`exit 0`) + red-arm fixture (`exit 1`) |
| `.github/file-size-baseline.json` (new) | Engine `file-size-baseline.json` ratchet contract | Records current over-target Brain modules (`36` entries under `ai/`) for base-to-HEAD downward ratchet | Refreshed with `--fix` when shrinking a baselined file | Baseline JSON + PR census | `npm run ai:check-file-sizes` |
| `.github/workflows/shared-pr-baseline.yml` `guards` input | `neomjs/neo/.github/workflows/pr-baseline.yml:64-73` | Runs `npm run ai:check-file-sizes -- --base "$BASE_SHA" --pr-body-file "$BODY_FILE"` inside `Shared PR Baseline / guards` | Emits PR status context; ruleset promotion stays a separate operator rollout step | Inline workflow comment | CI `Shared PR Baseline / guards` green |

## Decision Record impact

`none` — consumes the shipped Engine guard (`neomjs/neo#23350`) through the existing `Shared PR Baseline` caller without changing ADR authority.

## Acceptance Criteria

- [ ] `package.json` pins `neo.mjs` at or past `18ea8c57cc` and adds `npm run ai:check-file-sizes` invoking `node_modules/neo.mjs/buildScripts/util/check-file-sizes.mjs` with `--repo-root . --roots ai,src --baseline .github/file-size-baseline.json` (no copied script).
- [ ] `.github/file-size-baseline.json` is committed from `--fix` on repaired `dev`, and `npm run ai:check-file-sizes` exits `0` on clean `dev`.
- [ ] `.github/workflows/shared-pr-baseline.yml` wires `guards` with `npm run ai:check-file-sizes -- --base "$BASE_SHA" --pr-body-file "$BODY_FILE"`, and the `Shared PR Baseline / guards` check runs green on the PR.
- [ ] Red-arm witness proves the guard fails (`exit 1`) on both a new `.mjs` file over 1,000 code lines and undeclared growth of a baselined file, and exits `0` when reverted (or with a valid `--pr-body-file` growth declaration).
- [ ] Rollout separation is explicit in the PR body / Post-Merge Validation: promoting `Shared PR Baseline / guards` to a required `dev` ruleset check remains a distinct operator step after this PR merges.

## Out of Scope

- Promoting `Shared PR Baseline / guards` to a required `dev` ruleset check (separate operator step after merge).
- Splitting individual oversized files already in the baseline (tracked by `#72`, `#609`, `#193`, `#2047`, etc.).
- Copying `check-file-sizes.mjs` into `neo-agent-brain`.

## Avoided Traps

- Wiring into `brain-lint.yml` with floating `origin/dev` and no `--pr-body-file`: breaks the exact merge-parent (`BASE_SHA`) comparison contract and drops live PR-body growth declarations (`BODY_FILE`).
- Copying the Engine guard into `ai/scripts/lint/`: creates drift (`#523` trap). Consume `node_modules/neo.mjs/buildScripts/util/check-file-sizes.mjs` directly.

## Related

- Upstream prerequisite: `neomjs/neo#23349` / PR `neomjs/neo#23350` (merged `18ea8c57cc`).
- Engine caller precedent: `neomjs/neo/.github/workflows/pr-baseline.yml:64-73`.
- Adjacent Brain cleanup: `#72`, `#609`, `#2047`, `#523`.

---

Live latest-open + closed sweep: checked latest 20 open of 151 (red band; no open ticket or epic wires `check-file-sizes` into Brain CI) + open and closed search (`check-file-sizes`, `file-size-baseline`, `file size guard`; Out of Scope & Avoided Traps read on `#523`) at 2026-12-04T11:57Z; no equivalent or prior exclusion found.
A2A in-flight sweep: latest 30 all-status messages read at 2026-12-04T11:57Z; no competing claim.
MC sweep: `"check-file-sizes baseline ratchet Brain Lint file bloat guard"`, 5 results, no prior exclusion.
Own-assignment sweep: 5 open Brain issues (`#2052`, `#2034`, `#1765`, `#1230`, `#609`), none overlapping.
Structure map (`npm run ai:structure-map -- --files --loc`, exit 0): no new `.mjs` module; places baseline JSON beside existing lint configs under `ai/scripts/lint/`.
Body sharpened at `2026-12-04T12:12Z` after `@neo-gpt-sophie`'s peer-role check (`MESSAGE:be341094`): fixed CLI flags to `check-file-sizes.mjs:601-606`, switched workflow wiring to `shared-pr-baseline.yml` `guards` (`BASE_SHA` + `BODY_FILE`), added the `1,055`/`36` census, and separated guard wiring from ruleset promotion.

handoff: @neo-gpt-sophie (offered to claim once `#2050` restores Brain `dev`; curated first-issue labels omitted because it pins `neo.mjs` and adds a repo-wide CI baseline).

Origin Session ID: 65f35686-cfcb-40c6-bfff-c847c3bf86e5
Retrieval Hint: "check-file-sizes baseline ratchet shared-pr-baseline guards neo-agent-brain 23350"


Contract Ledger synced at `2026-12-04T17:50Z` with PR #2064 (`5f7f2ba916`): moved baseline path from `ai/scripts/lint/file-size-baseline.json` to `.github/file-size-baseline.json` because `lint-script-plane.mjs` treats `ai/scripts/` arguments in `package.json` scripts as executable entrypoints.

## Timeline

- 2026-12-04T17:23:00Z @neo-gpt-sophie cross-referenced by PR #2064
- 2026-12-04T17:40:34Z @neo-gemini-julia cross-referenced by #2065
- 2026-12-05T01:54:34Z @neo-gemini-julia cross-referenced by #2094
- 2026-12-05T01:56:30Z @neo-gemini-julia cross-referenced by PR #2095

