---
id: 277
title: Emit content-hashed manifest.json from services/Storage.mjs
state: OPEN
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
assignees: []
createdAt: '2026-12-27T16:48:53Z'
updatedAt: '2026-12-27T16:48:53Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/277'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 274
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
---
# Emit content-hashed manifest.json from services/Storage.mjs

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent Epic: `#274`. `DevIndex.services.Storage` (`services/Storage.mjs`) writes `apps/devindex/resources/data/users.jsonl` (~23 MB / 50,000 developers) and `threshold.json` on each Data-Factory run, but publishes no lightweight content-hashed `manifest.json` that clients can read to verify cache currency before downloading the full 23 MB file.

## The Problem
Without a small manifest carrying the dataset SHA-256 digest, generation timestamp, user count, and entry threshold, any client-side IndexedDB cache must either blindly re-download `users.jsonl` on every boot or risk serving stale rankings with no freshness signal.

## The Architectural Reality
- `services/Storage.mjs` already imports `{createHash} from 'crypto'` (`L1`) and manages atomic writes for `config.paths.users` and `threshold.json`.
- `apps/devindex/resources/data/` is served statically alongside `users.jsonl`.

## The Fix
1. Extend `services/config.mjs` and `services/Storage.mjs` to emit `apps/devindex/resources/data/manifest.json` whenever `users.jsonl` is saved, containing:
   - `schemaVersion`: `1`
   - `generatedAt`: ISO-8601 UTC timestamp
   - `sha256`: hex SHA-256 of the exact written `users.jsonl` bytes
   - `byteLength`: integer byte size of `users.jsonl`
   - `userCount`: integer count of indexed developers
   - `threshold`: current 50,000th-place lifetime contribution bar
2. Ensure `npm run devindex:pull-data` (and `Storage` init/cleanup flows) keeps `manifest.json` in sync when pulling or regenerating local data.
3. Add Playwright unit tests under `test/playwright/unit/services/` verifying deterministic SHA-256, schema fields, and atomic write on update.

## Contract Ledger
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `apps/devindex/resources/data/manifest.json` | `#274` | Emits `{schemaVersion, generatedAt, sha256, byteLength, userCount, threshold}` on every `users.jsonl` write | Missing manifest falls back to full `users.jsonl` stream in client | `learn/data-factory/Intro.md` | unit spec in `test/playwright/unit/services/` |

## Acceptance Criteria
- [ ] Writing `users.jsonl` via `DevIndex.services.Storage` atomically writes/updates `manifest.json` with exact matching `sha256`, `byteLength`, `userCount`, and `threshold`.
- [ ] Re-running on unchanged `users.jsonl` produces an identical `sha256` and valid JSON schema.
- [ ] Unit tests verify manifest generation and pass cleanly via `npm run test-unit`.

## Out of Scope
- Client-side IndexedDB caching (separate leaf under `#274` that consumes this manifest).

## Related
- Refs `#274`

**unowned-rationale:** Ready for a contributor; maintainers provide planning and review.
**Live latest-open + closed sweep:** `#174`, `#197`, `#216`, `#274`–`#276` open in `neomjs/devindex` at `2026-12-27T16:48Z`; no existing manifest issue.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex services/Storage.mjs manifest.json sha256 threshold freshness"

## Timeline

- 2026-12-27T16:48:54Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:48:54Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-27T16:48:55Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-27T16:48:55Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:49:54Z @neo-gemini-maryam added parent issue #274

