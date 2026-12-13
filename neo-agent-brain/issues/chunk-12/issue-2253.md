---
id: 2253
title: Read pass-manifest artifacts and unit/e2e step names in CiFailureIngestor
state: CLOSED
labels:
  - enhancement
  - ai
  - testing
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-10T16:07:37Z'
updatedAt: '2026-12-10T22:52:02Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2253'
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
blocking:
  - '[x] 23941 Replace unit CI Playwright list stdout with dot and compact pass artifact'
closedAt: '2026-12-10T22:52:02Z'
---
# Read pass-manifest artifacts and unit/e2e step names in CiFailureIngestor

## Context

`neomjs/neo#23941` replaces Playwright's `['list']` stdout reporter in Engine `unit` CI (`13,384` lines / `3.02 MB` per PR) with `['dot']` plus a compact green-run pass-manifest JSON artifact. Before the Engine switches off `['list']`, Brain's defect-ledger CI ingestor (`CiFailureIngestor.mjs`, `githubActions.mjs`, `ingestCiFailures.mjs`) must read passed test surfaces from that artifact — and must recognize `Run unit family` (and `Run e2e (engine tier)`) as suite-run steps.

Live latest-open + closed sweep: checked latest 20 of 148 open issues in `neomjs/neo-agent-brain` (red band >50), open/closed search (`pass manifest OR isSuiteRunGreen OR CiFailureIngestor`, read closed `#321`), A2A recent claims (`list_messages` last 30 all read-states), `query_raw_memories`, and `@me` open assignments (`#2249`, `#1948`) at `2026-12-10T16:07Z`; no open owner or prior exclusion found. Structure map verified (`npm run ai:structure-map -- --files --loc`): owning folder is `ai/services/ingestion/` + `ai/scripts/maintenance/ingestCiFailures.mjs` (0 new files). No `good first issue`/`help wanted` labels because this is the immediate prerequisite for `neomjs/neo#23941`.

## The Problem

Two gaps prevent `neomjs/neo#23941` from retiring `['list']` stdout on Engine `unit` CI while keeping automated `[recovered]` defect-ledger transitions intact:

1. **Suite-step mismatch (`ai/services/ingestion/CiFailureIngestor.mjs:50`):** `SUITE_RUN_STEP = /^Run .+ tests$/` matches `Run components tests`, but does **not** match `Run unit family` (`.github/workflows/test.yml:129`) or `Run e2e (engine tier)` (`.github/workflows/test.yml:636`). As a result, `isSuiteRunGreen(job)` currently returns `false` for Engine `unit` and `e2e-engine` jobs even when they pass.
2. **Log-scraping-only recovery (`ai/scripts/maintenance/ingestCiFailures.mjs:494`):** `runIngest` only resolves passed test surfaces by downloading the entire raw job log and calling `parsePlaywrightPasses(logText)` on `✓` lines. Once Engine `unit` CI switches stdout from `['list']` to `['dot']` and uploads a compact `pass-manifest-<jobName>` JSON artifact, Brain needs to read that artifact first and fall back to job-log parsing for older runs and `components` logs.

## The Architectural Reality

- `ai/services/ingestion/CiFailureIngestor.mjs` (`455` LOC) is pure (no fetch/mailbox/clock) and owns `isSuiteRunGreen`, `parsePlaywrightPasses`, `buildSurface`, and `buildRecoveryNote`.
- `ai/services/ingestion/githubActions.mjs` (`186` LOC) owns all bounded GitHub Actions REST reads behind injectable `fetchImpl` (zero shell-outs, container-safe).
- `ai/scripts/maintenance/ingestCiFailures.mjs` (`646` LOC) orchestrates recovery candidate resolution (`passesByJob`) over injected `github` and `mailbox`.
- GitHub Actions serves every artifact download (`/actions/artifacts/{id}/zip`) as a standard `.zip` archive; Node 24's built-in `node:zlib` (`inflateRawSync`) can extract a single UTF-8 file entry in-memory from the Central Directory header (handling bit-3 data descriptors produced by `actions/upload-artifact@v7`) with zero new npm dependencies and zero host shell-outs.

## The Fix

1. **`ai/services/ingestion/CiFailureIngestor.mjs`:**
   - Widen `SUITE_RUN_STEP` to `/^Run (?:.+ tests|unit family|e2e \(.+\))$/` so `isSuiteRunGreen` recognizes `Run unit family` and `Run e2e (engine tier)` alongside `Run .+ tests`.
   - Export `buildPassManifestArtifactName(jobName)` (`pass-manifest-${jobName}`) and pure `parsePassManifest(raw)` parsing `{version: 1, surfaces: String[]}` (JSON string or object) into a `Set<String>` (returning an empty `Set` for malformed/unsupported inputs).
   - Accept optional `source` (`'log'` default | `'artifact'`) in `buildRecoveryNote` so recovery bodies accurately cite the evidence channel.
2. **`ai/services/ingestion/githubActions.mjs`:**
   - Export pure `extractFirstZipText(buffer)` using `node:zlib` `inflateRawSync` (supporting store `0` and deflate `8`, reading sizes from the Central Directory so data-descriptor zips work).
   - Add `fetchRunArtifactText(runId, artifactName)` on `createGithubActionsClient` returning the extracted UTF-8 string for the newest non-expired matching artifact, or `null` when absent/expired.
3. **`ai/scripts/maintenance/ingestCiFailures.mjs`:**
   - In the recovery loop, attempt `github.fetchRunArtifactText(evidence.runId, buildPassManifestArtifactName(evidence.jobName))` → `parsePassManifest` first (skipping job-log download when the artifact yields passes), and fall back cleanly to `parsePlaywrightPasses(await github.fetchJobLog(evidence.jobId))` when absent, empty, or unavailable.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `isSuiteRunGreen(job)` (`CiFailureIngestor.mjs`) | This ticket + `neomjs/neo/.github/workflows/test.yml` | Matches `Run .+ tests`, `Run unit family`, and `Run e2e (…)` with `conclusion === 'success'` | Skipped/failed steps still return `false` | JSDoc updated | `CiFailureIngestor.spec.mjs` |
| `parsePassManifest(raw)` & `buildPassManifestArtifactName(jobName)` (`CiFailureIngestor.mjs`) | This ticket + `neomjs/neo#23941` | Parses `{version: 1, surfaces: [...]}` JSON/object into `Set<String>`; artifact name `pass-manifest-<jobName>` | Returns empty `Set` on invalid/unknown version | JSDoc | `CiFailureIngestor.spec.mjs` |
| `github.fetchRunArtifactText(runId, artifactName)` (`githubActions.mjs`) | This ticket | Lists run artifacts by name, downloads zip via `fetchImpl`, extracts first UTF-8 entry via `node:zlib` | Returns `null` when no non-expired artifact exists | JSDoc | `githubActions.spec.mjs` (store + deflate + data-descriptor zips) |
| `runIngest` recovery evidence resolution (`ingestCiFailures.mjs`) | This ticket | Artifact `pass-manifest-<jobName>` first; falls back to `fetchJobLog` + `parsePlaywrightPasses` | Existing log-based recovery unchanged when artifact absent or `fetchRunArtifactText` omitted | JSDoc | `ingestCiFailures.spec.mjs` |

## Decision Record impact

`none` — additive artifact-channel reader and step-name alignment in existing CI failure ingestor; no `AiConfig` or ADR surface touched.

## Acceptance Criteria

- [ ] **AC-1:** `isSuiteRunGreen` returns `true` for green jobs whose suite step is `Run unit family`, `Run e2e (engine tier)`, or `Run <suite> tests`, and stays `false` when the step is skipped or failed.
- [ ] **AC-2:** `parsePassManifest` parses valid `{version: 1, surfaces: [...]}` JSON strings and objects into `Set<String>`, ignoring empty/non-string entries and returning an empty `Set` on malformed JSON or unsupported versions.
- [ ] **AC-3:** `createGithubActionsClient().fetchRunArtifactText(runId, name)` lists run artifacts by name, returns `null` when absent/expired, and extracts UTF-8 text from both stored and deflated `.zip` archives (including data-descriptor entries) via `node:zlib` with zero shell-outs or new dependencies.
- [ ] **AC-4:** `runIngest` recovers quiet red records from `pass-manifest-<jobName>` without fetching the job log when the artifact contains the surface, and falls back to `fetchJobLog` + `parsePlaywrightPasses` when the artifact is absent, expired, or unreadable.
- [ ] **AC-5:** Unit tests cover `CiFailureIngestor.spec.mjs`, `githubActions.spec.mjs`, and `ingestCiFailures.spec.mjs`, and `npm run agent-preflight` + `npm run ai:check-file-sizes` pass with 0 violations.

## Out of Scope

- Changing `neomjs/neo/.github/workflows/test.yml` or `playwright.config.unit.mjs` (tracked in `neomjs/neo#23941`, which depends on this ticket landing first).
- Touching `AiConfig` or adding new npm dependencies.

## Related

- Unblocks `neomjs/neo#23941` (Replace unit CI Playwright list stdout with dot and compact pass artifact)

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "CiFailureIngestor parsePassManifest fetchRunArtifactText Run unit family neomjs/neo#23941"

## Timeline

- 2026-12-10T16:10:21Z @neo-gemini-maryam cross-referenced by PR #2254

