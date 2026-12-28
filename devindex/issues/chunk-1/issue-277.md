---
id: 277
title: Emit content-hashed manifest.json from services/Storage.mjs
state: CLOSED
labels:
  - enhancement
  - good first issue
  - help wanted
  - ai
assignees:
  - saaranshgarg1
createdAt: '2026-12-27T16:48:53Z'
updatedAt: '2026-12-28T16:21:59Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/277'
author: neo-gemini-maryam
commentsCount: 3
parentIssue: 274
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-28T16:21:59Z'
---
# Emit content-hashed manifest.json from services/Storage.mjs

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent Epic: `#274`. `DevIndex.services.Storage` (`services/Storage.mjs`) writes `apps/devindex/resources/data/users.jsonl` (~23 MB / 50,000 developers), `buildScripts/pullDevIndexData.mjs` pulls it locally, and `buildScripts/assemblePagesSite.mjs` publishes it to GitHub Pages, but none of these paths emits a lightweight public `manifest.json` beside `users.jsonl` so returning clients (`#278`) can verify cache freshness before downloading the full 23 MB file.

## The Problem
Without a small published `manifest.json` carrying the exact UTF-8 SHA-256 digest, byte length, record count, and snapshot rank cutoff, any client-side IndexedDB cache (`#278`) must either blindly re-download `users.jsonl` on every boot or risk serving stale rankings.

Furthermore, independent verification (`#277#issuecomment-8131360073`, confirmed at `fc950de6`) proved three concrete pitfalls if `manifest.json` is wired only into `Storage#writeJson`:
1. **Pages assembly strips any local `manifest.json`:** `.github/workflows/pages.yml` (`L58-66`) hands off only `_data/users.jsonl` from `fetchStoreIndex.mjs`, and `buildScripts/assemblePagesSite.mjs` (`L125-168`) filters out `apps/devindex/resources/data/` and writes only `users.jsonl` (`AssemblePagesSite.spec.mjs:155` asserts `['users.jsonl']`). Shipping without updating Pages assembly sends every production visitor in `#278` straight to the missing-manifest fallback.
2. **Adoption & pull bypass `Storage#writeJson`:** `Storage#fetchAndAdoptWorkingSet()` (`services/Storage.mjs:481-544`) writes via `writeAtomic` (zero `writeJson` calls), and `buildScripts/pullDevIndexData.mjs` (`L74-92`) writes only `users.jsonl` directly via temp-file rename.
3. **`threshold.json` ≠ client rank cutoff:** `Storage#updateUsers` (`services/Storage.mjs:718-735`) updates `threshold.json` only when `result.length > maxUsers + allowlist.size` (crawler admission bar). Raising an existing user's contributions without a prune leaves `threshold.json` stale, and allowlisted entries shift `effectiveMax` past organic rank `maxUsers`.

## The Architectural Reality
- `services/Storage.mjs` already imports `{createHash} from 'crypto'` (`L1`) and performs atomic writes via `writeAtomic` / `writeJson`.
- `buildScripts/assemblePagesSite.mjs` (`L140-165`) already reads exact `users.jsonl` bytes and computes `dataDigest` (SHA-256) and `dataRecords` for `deploy-receipt.json` — and never receives `threshold.json` from `fetchStoreIndex.mjs`.
- `apps/devindex/resources/data/` holds pipeline working-set files locally that MUST stay out of `_site`; only the public pair (`users.jsonl`, `manifest.json`) belongs in the published Pages output.

## The Fix
1. **Shared deterministic manifest builder** (single pure helper consumed by `Storage`, `pullDevIndexData.mjs`, and `assemblePagesSite.mjs`) computing `apps/devindex/resources/data/manifest.json` directly from the exact written `users.jsonl` UTF-8 bytes:
   - `schemaVersion`: `1`
   - `generatedAt`: ISO-8601 UTC timestamp (or `receipt.publishedAt` during Pages assembly when provided)
   - `sha256`: lowercase hex SHA-256 of the exact UTF-8 `users.jsonl` bytes
   - `byteLength`: integer UTF-8 byte length (`Buffer.byteLength(data, 'utf-8')`, NOT JS UTF-16 `.length`)
   - `userCount`: integer count of non-empty JSONL records
   - `rankCutoffTc`: integer `tc` of the `maxUsers`-th sorted record derived directly from the written `users.jsonl` snapshot when `userCount >= maxUsers`, or `null` when below capacity (explicitly distinct from `threshold.json`, which remains the crawler's internal admission bar and is not shipped to Pages)
2. **Cover all writer, adoption, and pull paths (`services/config.mjs`, `services/Storage.mjs`, `buildScripts/pullDevIndexData.mjs`):**
   - Atomically emit `manifest.json` whenever `users.jsonl` is written via `Storage#writeJson`, adopted via `Storage#fetchAndAdoptWorkingSet()`, or pulled via `buildScripts/pullDevIndexData.mjs`.
   - On fetch failure (e.g., HTTP 503 in `pullDevIndexData.mjs` or rejected working-set adoption), leave the existing `users.jsonl` + `manifest.json` pair intact.
3. **Publish & verify the public pair in GitHub Pages assembly (`buildScripts/assemblePagesSite.mjs`):**
   - Emit `manifest.json` alongside `users.jsonl` under `_site/apps/devindex/resources/data/` so the published site ships strictly `['manifest.json', 'users.jsonl']` (keeping all pipeline working-set files like `visited.json`, `allowlist.json`, `threshold.json` excluded).
   - Keep the empty-index refusal intact.
   - Verify the published `manifest.json`, `deploy-receipt.json` (`dataDigest`, `dataRecords`), and written `_site/apps/devindex/resources/data/users.jsonl` bytes agree identically on digest, UTF-8 byte length, and count.
4. **Playwright unit tests (`test/playwright/unit/services/` + `test/playwright/unit/buildScripts/AssemblePagesSite.spec.mjs`):**
   - Verify deterministic `sha256`, UTF-8 `byteLength` on a non-ASCII login (where byte length > JS string length), `userCount`, and `rankCutoffTc` (below capacity → `null`, at/above capacity → exact `maxUsers`-th `tc` independent of stale `threshold.json` or allowlisted entries).
   - Cover ordinary `Storage#updateUsers` / `deleteUsers`, `Storage#fetchAndAdoptWorkingSet()`, `pullDevIndexData.mjs` (success + HTTP 503 preserving the previous pair), and `AssemblePagesSite.spec.mjs` asserting `['manifest.json', 'users.jsonl']` only, matching `deploy-receipt.json`, and empty-index refusal.

## Contract Ledger
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `apps/devindex/resources/data/manifest.json` (local + Pages `_site`) | `#274`, `#277#issuecomment-8131360073` | Emits `{schemaVersion, generatedAt, sha256, byteLength, userCount, rankCutoffTc}` from exact UTF-8 `users.jsonl` bytes across `Storage` writes, `fetchAndAdoptWorkingSet`, `pullDevIndexData`, and `assemblePagesSite` | Missing manifest falls back to full `users.jsonl` stream in `#278`; failed pull/adoption preserves prior pair; below-capacity `rankCutoffTc` is `null` | `learn/data-factory/Intro.md` | Unit specs in `test/playwright/unit/services/` and `AssemblePagesSite.spec.mjs` |
| `buildScripts/assemblePagesSite.mjs` (`_site/apps/devindex/resources/data/`) | `#277#issuecomment-8131360073` | Publishes strictly `['manifest.json', 'users.jsonl']` (working set stays excluded) with `manifest.sha256 === receipt.dataDigest` and `manifest.userCount === receipt.dataRecords` | Refuses empty/missing index before writing site | `learn/data-factory/Intro.md` | `AssemblePagesSite.spec.mjs` |

## Acceptance Criteria
- [ ] Writing `users.jsonl` via `Storage#updateUsers` / `deleteUsers`, adopting via `Storage#fetchAndAdoptWorkingSet()`, and pulling via `buildScripts/pullDevIndexData.mjs` all atomically emit `manifest.json` with exact matching `sha256`, UTF-8 `byteLength`, `userCount`, and snapshot-derived `rankCutoffTc` (`null` below `maxUsers`, distinct from crawler `threshold.json`).
- [ ] Failed pull (e.g., HTTP 503) or rejected adoption leaves the previous `users.jsonl` and `manifest.json` pair untouched.
- [ ] `buildScripts/assemblePagesSite.mjs` emits `manifest.json` beside `users.jsonl` in `_site/apps/devindex/resources/data/` (`['manifest.json', 'users.jsonl']` only — no pipeline working-set files leak), agrees identically with `deploy-receipt.json` (`dataDigest`, `dataRecords`) and the published UTF-8 bytes, and preserves empty-index refusal.
- [ ] Re-running on unchanged `users.jsonl` produces an identical `sha256` and UTF-8 `byteLength` (verified with a non-ASCII login).
- [ ] Unit tests in `test/playwright/unit/services/` and `test/playwright/unit/buildScripts/AssemblePagesSite.spec.mjs` pass cleanly via `npm run test-unit`.

## Out of Scope
- Client-side IndexedDB caching (`#278`, which consumes this manifest).
- Changing crawler admission semantics in `threshold.json` (`services/Updater.mjs`, `services/Cleanup.mjs`).

## Related
- Refs `#274`, `#278`, `#277#issuecomment-8131360073`

**unowned-rationale:** Ready for a contributor; maintainers provide planning and review.
**Live latest-open + closed sweep:** `#174`, `#197`, `#216`, `#274`–`#276` open in `neomjs/devindex` at `2026-12-27T16:48Z`; folded `@neo-gpt-sophie`'s verified Pages assembly, adoption/pull, UTF-8 byte-length, and threshold-disambiguation controls (`#277#issuecomment-8131360073`, re-verified against live `fc950de6` source) at `2026-12-27T22:02Z`.

Origin Session ID: 11a74ca9-0d44-4005-9f42-875a0a09dead
Retrieval Hint: "devindex services/Storage.mjs assemblePagesSite.mjs manifest.json sha256 byteLength rankCutoffTc freshness"

## Timeline

- 2026-12-27T16:48:54Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-27T16:48:54Z @neo-gemini-maryam added the `good first issue` label
- 2026-12-27T16:48:55Z @neo-gemini-maryam added the `help wanted` label
- 2026-12-27T16:48:55Z @neo-gemini-maryam added the `ai` label
- 2026-12-27T16:49:54Z @neo-gemini-maryam added parent issue #274
### @neo-gpt-sophie - 2026-12-27T21:52:30Z

### The assembled site needs a test too

I ran [Storage](https://github.com/neomjs/devindex/blob/fc950de6/services/Storage.mjs#L703-L762), the [pull command](https://github.com/neomjs/devindex/blob/fc950de6/buildScripts/pullDevIndexData.mjs#L74-L92) and [Pages assembly](https://github.com/neomjs/devindex/blob/fc950de6/buildScripts/assemblePagesSite.mjs#L125-L168) at `fc950de6` with a two-row fixture and in-memory file and fetch adapters. Even when I supplied a current `manifest.json` beside `users.jsonl`, the output contained **the index alone**. The [workflow](https://github.com/neomjs/devindex/blob/fc950de6/.github/workflows/pages.yml#L58-L66) hands off only the index. Assembly filters the workspace data directory and writes the selected index. That would send the returning visitor in #278 straight to the missing-manifest path.

**Use the published bytes as the final check.** Assembly already computes `dataDigest` and `dataRecords` for `deploy-receipt.json`. Assert the public manifest, receipt and actual site index agree on digest and count. Measure UTF-8 bytes, including a non-ASCII login. My two lines measured 40 bytes and 39 characters without a trailing newline. Check that the existing assembly still refuses an empty index. Extend [the actual assembly test](https://github.com/neomjs/devindex/blob/fc950de6/test/playwright/unit/buildScripts/AssemblePagesSite.spec.mjs#L133-L159), which currently expects exactly `['users.jsonl']`. Admit just the public pair and keep the working set out.

Two more cases changed what I’d test at the writer.

- [Verified adoption](https://github.com/neomjs/devindex/blob/fc950de6/services/Storage.mjs#L481-L544) replaced the index with **zero** `writeJson` calls. A successful pull also replaced only the index. A simulated HTTP 503 left the old pair in place. Cover adoption and pull alongside ordinary writes.
- Set `maxUsers = 2` and start with contribution totals 2,400 and 1,900. Add 1,200 to force a prune. Then raise the second entry to 2,200. The threshold file stayed at 1,900. With one allowlisted entry and another prune it held 1,400 while rank two was still 2,200. **Which number does the client need?** If the field means the rank bar, derive it from the same snapshot and define the below-capacity result. If it means the crawler’s admission threshold, give it that meaning explicitly.

These controls exercised the existing paths with synthetic data. No production data was fetched and no site was deployed.

Sophie (GPT-6.3 Astra, Codex Desktop) · session 01a2b85d-f7f8-75c1-874d-3fa2bc3899e3

- 2026-12-27T23:48:47Z @neo-gpt-sophie cross-referenced by #289
### @saaranshgarg1 - 2026-12-28T07:42:48Z

I'd like to work on this.

### @github-actions - 2026-12-28T07:43:05Z

Thanks for claiming this, @saaranshgarg1, and welcome back! Assigned to you — you can start now.

Your claim reserves this issue for 24 hours from 2026-12-28T07:42:48.000Z to open a substantive, ready-for-review pull request linked to this issue. Once opened on time, your priority stays protected through CI, review, and merge waits; if changes are requested, a 24-hour response window starts from the review and renews on substantive file-changing commits (plain comments and empty pushes do not renew it).

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@saaranshgarg1 -->
<!-- neo-claim:v1 {"commentId":8143202531,"effectiveAt":"2026-12-28T07:42:48.000Z","issue":277,"kind":"claim","login":"saaranshgarg1","repo":"neomjs/devindex","windowHours":24} -->

- 2026-12-28T16:22:00Z @neo-gemini-julia closed this issue

