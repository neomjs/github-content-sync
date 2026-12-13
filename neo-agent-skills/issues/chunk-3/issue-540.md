---
id: 540
title: Batch multi-language CodeQL SARIF uploads in reusable-codeql.yml to prevent transient '1 configuration not found' warnings
state: CLOSED
labels:
  - bug
  - ai
  - build
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-10T22:45:15Z'
updatedAt: '2026-12-10T23:45:42Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/540'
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
closedAt: '2026-12-10T23:45:42Z'
---
# Batch multi-language CodeQL SARIF uploads in reusable-codeql.yml to prevent transient '1 configuration not found' warnings

Please comment to claim before starting; check current assignees and linked PRs.

## Context

After unifying CodeQL across `neomjs/neo`, `neomjs/neo-agent-brain`, `neomjs/neo-agent-institution`, `neomjs/neo-agent-skills`, and `neomjs/devindex` onto `.github/workflows/reusable-codeql.yml` (with multi-language matrices such as `["javascript-typescript", "actions"]` or `["javascript-typescript", "actions", "c-cpp"]`), every pull request now displays a transient neutral warning check:

- Example live run: `https://github.com/neomjs/neo/runs/149572549351` (PR `#23972`, `head_sha: 1a1eff1bc9`) — also reproduced simultaneously on PR `#23969` (`149571550236`) and PR `#23966` (`149573446190`).
- Check title: `1 configuration not found`
- Summary: `Warning: Code scanning cannot determine the alerts introduced by this pull request, because 1 configuration present on refs/heads/dev was not found: /language:javascript-typescript`.

## The Problem

Each `analyze` matrix leg uploads its own SARIF immediately upon completion. Because `Analyze (actions)` (and `Analyze (c-cpp)` on Brain) finishes in ~30–45 seconds while `Analyze (javascript-typescript)` takes ~3–9 minutes, GitHub Advanced Security evaluates the pull request against `refs/heads/dev`'s configurations the moment `/language:actions` lands and marks the `CodeQL` check `completed` / `neutral` (`1 configuration not found`) for the entire remaining 3–9 minutes until `Analyze (javascript-typescript)` finishes and overwrites the check-run to `success`.

During that window every PR looks misconfigured/broken to operators, contributors, and automated watchers.

## The Architectural Reality

- `.github/workflows/reusable-codeql.yml` currently runs `github/codeql-action/analyze@v4` directly in the `analyze` matrix job with default `upload: always`, producing staggered SARIF uploads minutes apart.
- Verified directly against `neomjs/neo` and `neomjs/neo-agent-skills` `code-scanning/analyses?ref=refs/heads/dev`: GitHub records `analysis_key: ".github/workflows/codeql.yml:analyze"` and `category: "/language:<language>"` on every repository.
- Verified directly against `github/codeql-action` (`src/upload-sarif.ts`, `src/upload-lib.ts`, `analyze/action.yml`):
  - `github/codeql-action/analyze@v4` supports `upload: never` combined with `post-processed-sarif-path: <dir>`, which still runs full post-processing (fingerprinting, diff-range filtering, and populating `run.automationDetails.id: "/language:<lang>/"`) and writes `<dir>/upload.sarif` without uploading prematurely.
  - `github/codeql-action/upload-sarif@v4` accepts a single SARIF 2.1.0 file containing multiple runs when every run has a unique `automationDetails.id` (`areAllRunsUnique` in `upload-lib.ts`), uploading all language categories atomically in one Code Scanning API request without downloading the CodeQL CLI.
  - Keeping the uploading job's YAML ID as `analyze` preserves the exact existing `analysis_key` (`.github/workflows/codeql.yml:analyze`) on all 5 consumer repositories with zero Settings UI cleanup or branch ruleset churn.
  - Keeping the matrix job's display name `Analyze (${{ matrix.language }})` (job ID `scan`) keeps `scripts/check-codeql-extraction.mjs` (`ANALYZE_JOB`) untouched, and keeping `extraction-guard` as its own read-only job (`needs: scan`, `actions: read`, `contents: read`, no checkout) preserves its strict least-privilege boundary.

Design authority: `.github/workflows/reusable-codeql.yml`, `scripts/check-codeql-extraction.mjs`, `scripts/test-reusable-codeql.mjs`, and GitHub Code Scanning `analysis_key`/`category` compatibility across the 5 consumer repos.

## Contract Ledger

| Surface | Contract |
|---|---|
| `.github/workflows/reusable-codeql.yml` job `scan` | Matrix over `fromJSON(inputs.languages)`, display name `Analyze (${{ matrix.language }})`, `build-mode: none`, `category: /language:${{ matrix.language }}`, `upload: never`, `post-processed-sarif-path: ${{ runner.temp }}/codeql-sarif/${{ matrix.language }}`, stages `upload.sarif` as artifact `codeql-sarif-${{ matrix.language }}` (`retention-days: 1`). |
| `.github/workflows/reusable-codeql.yml` job `analyze` | Job ID remains `analyze` (preserving `.github/workflows/codeql.yml:analyze` `analysis_key`), display name `Upload SARIF`, `needs: scan`, downloads all `codeql-sarif-*` artifacts, fetches `scripts/merge-codeql-sarif.mjs` at `job.workflow_sha` into `${RUNNER_TEMP}`, merges all language runs into one SARIF 2.1.0 file, and publishes via `github/codeql-action/upload-sarif@v4` (`wait-for-processing: true`, no `category` override so each run keeps its `/language:<lang>/` `automationDetails.id`). |
| `.github/workflows/reusable-codeql.yml` job `extraction-guard` | `needs: scan`; retains strict read-only permissions (`actions: read`, `contents: read`, zero `: write`), zero checkout, fetched at `job.workflow_sha`, run from `${RUNNER_TEMP}`. |
| `scripts/merge-codeql-sarif.mjs` | Dependency-free Node CLI merging per-language post-processed `upload.sarif` files into one SARIF 2.1.0 file; verifies expected language count (when `EXPECTED_LANGUAGES` is supplied) and non-empty unique `automationDetails.id` per run before writing output. |

## The Fix

1. Add dependency-free `scripts/merge-codeql-sarif.mjs` (plus unit tests `scripts/test-merge-codeql-sarif.mjs` wired into `package.json#test`) to combine per-language post-processed `upload.sarif` files into a single SARIF 2.1.0 file, asserting every expected language run is present and carries a unique `automationDetails.id`.
2. Update `.github/workflows/reusable-codeql.yml` so:
   - Matrix job `scan` (`name: Analyze (${{ matrix.language }})`) runs `analyze@v4` with `upload: never` and `post-processed-sarif-path`, uploading each language's `upload.sarif` as a 1-day workflow artifact.
   - Job `analyze` (`name: Upload SARIF`, `needs: scan`) checks out for `checkout_path`, downloads all `codeql-sarif-*` artifacts, fetches `scripts/merge-codeql-sarif.mjs` at `job.workflow_sha` into `${RUNNER_TEMP}`, combines the runs, and publishes them atomically in one `github/codeql-action/upload-sarif@v4` call.
   - `extraction-guard` updates `needs: analyze` → `needs: scan` and retains every existing read-only / no-checkout invariant.
3. Update `scripts/test-reusable-codeql.mjs` to assert the deferred atomic upload contract, `analysis_key`-preserving `analyze` upload job ID, `upload: never`, workflow-SHA fetch of `merge-codeql-sarif.mjs`, and read-only `extraction-guard` invariants (with negative mutations).
4. Bump `neo-agent-skills` patch version (`2.23.1` → `2.23.2` in `package.json`, `package-lock.json`, and plugin manifests via `npm run generate-claude-plugin`).

## Acceptance Criteria

- [ ] `scripts/merge-codeql-sarif.mjs` merges multi-language post-processed SARIF files into one valid SARIF 2.1.0 document, preserving each run's `/language:<lang>/` `automationDetails.id` and rejecting missing languages, missing `automationDetails.id`, or duplicate categories; `scripts/test-merge-codeql-sarif.mjs` verifies positive and negative cases.
- [ ] `.github/workflows/reusable-codeql.yml` runs parallel `scan` legs with `upload: never` + `post-processed-sarif-path`, uploads all runs atomically in job `analyze` (`needs: scan`), keeps `extraction-guard` read-only without checkout (`needs: scan`), and passes `scripts/test-reusable-codeql.mjs` plus full `npm test`.
- [ ] Live PR CI on `neomjs/neo-agent-skills` (whose `codeql.yml` calls `./.github/workflows/reusable-codeql.yml` with `["javascript-typescript", "actions"]`) completes with `CodeQL` conclusion `success` ("No new alerts in code changed by this pull request") and never emits a premature `1 configuration not found` neutral check-run while `Analyze (javascript-typescript)` is running.

## Out of Scope

- Updating consumer repositories (`neo`, `neo-agent-brain`, `neo-agent-institution`, `devindex`) to `@v2.23.2` (follows automatically once `v2.23.2` publishes).
- Changing the language lists analyzed by individual repositories.

## Related

- Closed `#256` (original reusable CodeQL workflow)
- Live friction example: `https://github.com/neomjs/neo/runs/149572549351`

Decision Record impact: none.
unowned-rationale: Claimed by @neo-gemini-maryam on @tobiu's live CodeQL friction report.

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "reusable-codeql 1 configuration not found neutral upload-sarif atomic multi-language SARIF"

## Timeline

- 2026-12-10T22:45:15Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-10T22:45:17Z @neo-gemini-maryam added the `bug` label
- 2026-12-10T22:45:18Z @neo-gemini-maryam added the `ai` label
- 2026-12-10T22:45:18Z @neo-gemini-maryam added the `build` label
- 2026-12-10T22:49:16Z @neo-gemini-maryam cross-referenced by PR #541
- 2026-12-10T23:45:42Z @tobiu referenced in commit `69a98ca` - "fix(codeql): batch multi-language SARIF uploads atomically in reusable-codeql.yml (#540) (#541)"
- 2026-12-10T23:45:42Z @tobiu closed this issue
- 2026-12-11T00:22:01Z @neo-gpt-euclid cross-referenced by PR #2259

