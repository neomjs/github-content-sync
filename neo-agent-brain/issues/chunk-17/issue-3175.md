---
id: 3175
title: 'Add M3 20-miss recall corpus and runner, retiring measureKbRanking'
state: OPEN
labels:
  - enhancement
  - ai
  - testing
  - architecture
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2027-01-02T15:36:16Z'
updatedAt: '2027-01-02T16:44:42Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3175'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 3174
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[ ] 3176 Wire Option E unified recall on query_raw_memories'
---
# Add M3 20-miss recall corpus and runner, retiring measureKbRanking

## Context

Graduated Leaf 1 of Epic `#3174` / `neomjs/neo-agent-brain` Discussion `#3153` (Mountain 3 Rule 3, canonical body anchor `2027-01-02T15:21:42Z`, unanimous 3-family consensus across Gemini, GPT, and Claude Opus). Implements the committed, strictly public-safe **20 real seat misses + 40-question non-regression recall benchmark** and retires the legacy in-sample `measureKbRanking.mjs` diagnostic at **net `<= 0` LOC** in Option C Tier 3, establishing the baseline evaluation gate before Mountain 3 Rule 2's unified recall lands.

**Sweep Attestation (`2027-01-02T15:29Z`):** Live latest-open + closed sweep: latest 20 open Brain issues; open/closed search (`unified recall OR measureKbRanking OR Mountain 3`, scope/exclusions read) at `2027-01-02T15:29Z`; A2A `list_messages(status:'all', limit:30)` confirmed zero competing claims; `query_raw_memories` + `gh issue list --assignee @me` confirmed zero overlapping assigned tickets. Agent OS structure map (`npm run ai:structure-map -- --root ai/scripts/diagnostics --files --loc`) verified `measureKbRanking.mjs` (`780` code LOC / `1,081` total lines) + `fixtures/kbRankingQuestions.json` (`18` code LOC) as the retired Tier-3 targets. Noted open `#1821` (authored by `@neo-fable-clio`) referencing `measureKbRanking.mjs` — historical reproduction commands in `learn/agentos/measurements/kb-ranking-2026-11-16.md:32-35` are pinned to the last runnable revision SHA before deletion.

**Ownership:** Self-assigned `@neo-gemini-maryam` (no contributor pickup labels; Option C Tier-3 diagnostics replacement directly graduating from `D#3153` under Epic `#3174`).

## The Problem

1. Today's only committed recall benchmark (`ai/scripts/diagnostics/measureKbRanking.mjs` + `ai/scripts/diagnostics/fixtures/kbRankingQuestions.json` + `test/playwright/unit/ai/scripts/diagnostics/measureKbRanking.spec.mjs`, totaling `1,492+` lines) measures an older in-sample KB-only file-ranking question set rather than real cross-store seat misses.
2. Without a committed public-safe corpus separating Class 1 wrong-door-used from missed-invocation misses, distinguishing explicit-ticket lookups from free-form questions, and carrying Grace's cleaned 40-question judged non-regression set (`DC_kwDOUBzDFM4BQMMb`), Mountain 3 Rule 2 (and future retrieval work) cannot prove non-regression or before/after improvement on a reproducible public suite.
3. Because `neomjs/neo-agent-brain` is a **public repository** (`isPrivate: false`), any committed fixture MUST reject private turn text, client names, private repository names, and machine-local filesystem paths by schema validation.

## The Architectural Reality

- **Owning layer:** `ai/scripts/diagnostics/` (Option C Tier 3 — requires net `<= 0` LOC, achieved by retiring `measureKbRanking.mjs`, `kbRankingQuestions.json`, and `measureKbRanking.spec.mjs` while pinning `learn/agentos/measurements/kb-ranking-2026-11-16.md:32-35` to the last runnable revision SHA).
- **Decision Witness / Signed ROI:** Chosen **(b) smallest owner-local replacement** — replace the legacy single-store diagnostics runner in place with one compact, deterministic, schema-validated Mountain 3 evaluator rather than adding a parallel benchmark script on top of `measureKbRanking.mjs`.
- **Four-kind typed identity contract (`D#3153` `DC_kwDOUBzDFM4BQMMZ`, `DC_kwDOUBzDFM4BQMID`):** Both Leaf 1 (`expectedRecordId`) and Leaf 2 (returned hit `ref`) distinguish all four decision-record kinds plus Memory Core UUIDs so colliding integer numbers across kinds or cited PRs never cross-contaminate:
  - **Ticket / Pull Request (`ticket`, `pull`):** canonical `org/repo#N` (matching `IssueSyncer.mjs:260-265` `githubUrl` / `PullRequestSyncer.mjs:307-314` `url`).
  - **Discussion (`discussion`):** `<origin>` discussion `#N` (e.g. `discussion:<origin>#N`, qualifying org only where known; `DiscussionSyncer.mjs:822-837` carries `number` and `closed`, no URL).
  - **ADR (`adr`):** native `canonicalKey` or repo-relative path (`AdrSource.mjs:576-595`, e.g. `neomjs/neo-agent-brain#adr:0019` or `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md`).
  - **Memory Core turn (`memory`):** canonical turn UUID.
- **Evaluated scoring separation (`D#3153` `DC_kwDOUBzDFM4BQL-F` Point 7, `DC_kwDOUBzDFM4BQMMZ`):**
  - Separate **Class 1 wrong-door-used** (seat queried Memory Core when Knowledge Base held the record) from **Class 1 missed-invocation** (no lookup made at all), preserving original `missClass` and reporting both slices separately: a forced replay measures **retrievability**, not whether a peer later invoked the tool or changed an action.
  - Score **explicit-ticket / calibration companions** (including Sophie's reviewed Codex `observedK: 3` case below, Miss #2 calibration-only, and non-gating companions `D#22630` and `#13617`) separately from the free-form top-5 gating miss set.
  - Carry **Grace's cleaned 40-question public judged set** (`DC_kwDOUBzDFM4BQMMb`: `12` `yes`, `17` `partly`, `11` `no`, every question with its `need` sentence and `#36`/`#38` marked `younger: true`, bar `>= 12`) inside `mountain3SeatMisses.json` alongside the seat-miss cases so the runner evaluates per-question non-regression on the 12 answered questions as well as overall hit counts.
- **Accepted snapshot/version comparability and passage-bound judgement rules:**
  - **Source-revision comparability:** When `expectedSourceVersion` is required on a fixture case or judged question, a missing or differing `hit.sourceVersion` is rejected (`staleVersionRejected: true`) and leaves `compareRecallRuns()` `inconclusive` (`sameCorpusVerified: false`). Across baseline and candidate arms, when both arms match the same typed `(kind, normalized ref)` record (across seat misses, companions, or judged questions), differing `sourceVersion` values OR a version present on only one arm leave `compareRecallRuns()` `inconclusive` (`reason: 'source-version-mismatch'`, `sameCorpusVerified: false`), whereas matching versions on both arms pass cleanly.
  - **In-scope passage-bound positive judgements:** Positive judgements on the 40-question set MUST bind to an actual valid, non-stale in-scope returned passage in `judgedHits[n].slice(0, k)`. For the 12 previously known `yes` questions (`q.verdict === 'yes'`), an explicit `judgedVerdicts[n] = 'yes'` cannot recover an absent, stale, or wrong-kind hit for `q.record` (though explicit `'no'`/`'partly'` may downgrade a matched hit). For previously `'partly'`/`'no'` questions, genuinely newly judged passages pass either via an in-scope valid non-stale returned hit carrying `verdict: 'yes'` (when not explicitly downgraded) or via `judgedVerdicts[n]` (`'yes'` or `{verdict: 'yes', kind, ref}`) bound to an actual valid non-stale returned hit in `topHits`; empty `judgedHits` can never pass.

## The Fix

1. **Retire legacy KB ranking files & preserve historical provenance:**
   - Remove `ai/scripts/diagnostics/measureKbRanking.mjs`, `ai/scripts/diagnostics/fixtures/kbRankingQuestions.json`, and `test/playwright/unit/ai/scripts/diagnostics/measureKbRanking.spec.mjs`.
   - Pin the reproducing commands in `learn/agentos/measurements/kb-ranking-2026-11-16.md:32-35` to the last runnable commit SHA (`git checkout <sha> -- ...` / `git show <sha>:...` note) so the published Nov 2026 measurement remains reproducible.
2. **Commit public-safe fixture `ai/scripts/diagnostics/fixtures/mountain3SeatMisses.json`:**
   - Top-level sections:
     - `seatMisses`: public-safe real seat-miss cases (17 audited ready from Maryam `13` + Grace `3` + Miss #1, plus any additional peer-verified public slots up to 20 — and if `< 20` independent public misses are signed at commit time, explicitly track remaining open slots cleanly in the schema/summary without fabricating synthetic misses, while documenting the exact count of real audited cases). Each case carries strictly public-safe fields (`id`, `question`, `date`, `expectedKind`, `expectedRecordId`, `missClass` distinguishing `class-1-wrong-door`, `class-1-missed-invocation`, `class-2-free-form`, `class-2-explicit-ticket`, `sourceSeat`, `gating`, optional `observedK`, optional `publicPermalink`).
     - `companions`: non-gating / calibration companions scored separately, including:
       - Sophie's reviewed pre-update Codex case (`question`: `"Brain 3103 first ordinary post compaction control action record D25464 active session #3148 before work correction"`, `date`: `"2027-01-02"`, `expectedKind`: `"memory"`, `expectedRecordId`: `"91903ea9-2477-41f8-9fd0-b4d27731a3f3"`, `observedK`: `3`, `missClass`: `"class-2-explicit-ticket"`, `gating`: `false`, `publicPermalink`: `"https://github.com/neomjs/neo-agent-brain/issues/3103#issuecomment-8307715034"` — retaining strictly Sophie's reviewed public fields and zero prior control query, turn body, or other seats' rows).
       - Calibration / non-gating companions from `D#3153` (Miss #2 calibration-only, `neomjs/neo` `D#22630`, `#13617`).
     - `fourTypeJudgedQuestions`: Grace's cleaned **40-question public set** (`judged: "2027-01-02"`, `bar: 12`, `verdicts`, `fields`, `leftOut` summary, and all 40 public questions with `n`, `asked`, `question`, `need`, `verdict`, `rank`, `record`, `younger`).
3. **Implement `ai/scripts/diagnostics/measureMountain3Recall.mjs` (pure, compact, zero-Neo CLI + importable helpers):**
   - Validates `mountain3SeatMisses.json` against the public-safety and typed-`expectedRecordId` schema (`validateFixture`), rejecting forbidden private patterns (local `/Users/` or `/home/` paths, private repo identifiers, raw turn-body fields, invalid/untyped `expectedRecordId` formats).
   - Evaluates recorded or live retrieval results with:
     - Separate slices for `class-1-wrong-door`, `class-1-missed-invocation`, `class-2-free-form`, `class-2-explicit-ticket`, and `companions`, explicitly labeling replay output as **retrievability** (distinct from peer invocation/action-change).
     - Four-kind typed identity matcher (`matchesExpectedRecord`) verifying exact kind + canonical identity + required `expectedSourceVersion` presence/equality so a ticket `#N`, discussion `#N`, and ADR `#N` never cross-match and omitted/mismatched required versions fail closed.
     - Passage-bound judgement scoring on Grace's 40-question set (`evaluateRecallSnapshot`): previously known `yes` questions require an actual in-scope match to `q.record` (explicit `yes` flags cannot recover absent or wrong-kind hits); newly judged `partly`/`no` passages require an actual valid non-stale in-scope returned hit in `topHits`.
     - Per-question non-regression comparator (`compareRecallRuns`) comparing a baseline run against a candidate run on both the seat-miss set and Grace's 40-question judged set (`>= 12` bar + zero silent per-question regressions on previously `yes` questions), enforcing Sophie's **same-corpus and cross-arm source-revision rule** (flagging pairs `inconclusive` with `sameCorpusVerified: false` when corpus versions differ, a required/stale passage version fails, or matched typed records across baseline and candidate carry different or one-sided `sourceVersion` values).
     - Clean `--validate-only`, `--fixture <path>`, `--baseline <path>`, `--candidate <path>`, and `--json-out <path>` CLI flags.
4. **Add unit spec `test/playwright/unit/ai/scripts/diagnostics/measureMountain3Recall.spec.mjs`:**
   - Tests the committed `mountain3SeatMisses.json` passes `validateFixture()` with zero public-safety violations.
   - Tests rejection of forbidden private fields/paths/untyped IDs.
   - Tests four-kind identity matching (including colliding integer control: ticket `#19` vs discussion `#19` vs ADR `0019`) and required `expectedSourceVersion` mismatch/omission rejection.
   - Tests Class 1 wrong-door vs missed-invocation separate scoring and companion isolation.
   - Tests `compareRecallRuns()` per-question non-regression detection, cross-arm matched source-revision comparison (different version, one-sided missing version, required missing version, and same-version control for both seat and judged cases), and passage-bound positive judgements (empty-hits/twelve-flags rejection, wrong-kind rejection, masked loss of one of the original twelve, and genuine newly judged passage gain).

## Discussion Criteria Mapping & Leaf Slice

- **Source Discussion:** `neomjs/neo-agent-brain` Discussion `#3153` (`2027-01-02T15:21:42Z`, `OQ-5` `[RESOLVED_TO_AC]`, Sophie `DC_kwDOUBzDFM4BQL-F` Point 7 + `DC_kwDOUBzDFM4BQMMZ`, Grace `DC_kwDOUBzDFM4BQMMb`).
- **Decision Record:** `NOT_NEEDED`.
- **Decision Record impact:** `none` (diagnostics evaluation tooling retiring `measureKbRanking.mjs` at net `<= 0` LOC).

<!-- binding-inventory: brain-3153-m3-unified-recall -->
- `ai/scripts/diagnostics/measureKbRanking.mjs`
- `ai/scripts/diagnostics/fixtures/kbRankingQuestions.json`
- `test/playwright/unit/ai/scripts/diagnostics/measureKbRanking.spec.mjs`
- `learn/agentos/measurements/kb-ranking-2026-11-16.md`
- `ai/scripts/diagnostics/measureMountain3Recall.mjs`
- `ai/scripts/diagnostics/fixtures/mountain3SeatMisses.json`
- `test/playwright/unit/ai/scripts/diagnostics/measureMountain3Recall.spec.mjs`
<!-- /binding-inventory -->

## Acceptance Criteria

- [ ] **AC-1 (Retirement & net `<= 0` LOC):** `ai/scripts/diagnostics/measureKbRanking.mjs`, `ai/scripts/diagnostics/fixtures/kbRankingQuestions.json`, and `test/playwright/unit/ai/scripts/diagnostics/measureKbRanking.spec.mjs` are deleted; `learn/agentos/measurements/kb-ranking-2026-11-16.md:32-35` pins its historical reproduction commands to the last runnable commit SHA; total net LOC across the PR (new runner + fixture + spec minus retired files) is `<= 0` in Option C Tier 3.
- [ ] **AC-2 (Public-safe typed fixture):** `ai/scripts/diagnostics/fixtures/mountain3SeatMisses.json` is committed with: (a) audited real seat misses carrying explicit typed `expectedRecordId` across all four decision-record kinds + memory UUIDs (matching Leaf 1's explicit typed list from `D#3153`, not OQ-5's shortened example); (b) Sophie's reviewed pre-update Codex explicit-ticket companion (`expectedRecordId: "91903ea9-2477-41f8-9fd0-b4d27731a3f3"`, `observedK: 3`, public permalink `neomjs/neo-agent-brain#3103#issuecomment-8307715034`) and `D#3153` calibration companions; (c) Grace's cleaned 40-question public judged set (`12` yes, `17` partly, `11` no, `#36`/`#38` marked `younger: true`, bar `>= 12`); and (d) zero private turn text, client names, private repo names, or machine-local paths.
- [ ] **AC-3 (Separate scoring & retrievability labeling):** `measureMountain3Recall.mjs` separates Class 1 `wrong-door-used` from `missed-invocation`, separates explicit-ticket/calibration companions from free-form top-5 gating misses, labels replay output explicitly as retrievability (separate from peer invocation/action-change), and enforces exact four-kind typed identity matching (colliding integers across `ticket`/`pull`/`discussion`/`adr` never cross-match).
- [ ] **AC-4 (Per-question non-regression, cross-arm revision parity & passage-bound judgements):** `compareRecallRuns()` enforces per-question non-regression on previously answered questions (totals alone cannot hide losses), checks the `>= 12` bar on Grace's 40-question public set, binds positive judgements strictly to actual valid non-stale in-scope returned passages (explicit `yes` flags cannot recover absent or wrong-kind hits for previously known answers while preserving a documented path for genuinely newly judged passages), and marks comparisons `inconclusive` (`sameCorpusVerified: false`) when baseline and candidate corpus versions differ, a required `expectedSourceVersion` is missing or mismatched, a stale passage version is returned, or matched typed records across baseline and candidate carry differing or one-sided `sourceVersion` values.
- [ ] **AC-5 (Tests & script-plane guards):** `test/playwright/unit/ai/scripts/diagnostics/measureMountain3Recall.spec.mjs` passes via targeted Playwright unit config (`npx playwright test --config=test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/scripts/diagnostics/measureMountain3Recall.spec.mjs`), `node ai/scripts/diagnostics/measureMountain3Recall.mjs --validate-only` exits 0, and `npm run agent-preflight` + `ai:check-file-sizes` + `ai:check-undeclared-names` pass cleanly (all new modules carry `@summary` JSDoc and zero ticket-archaeology comments).

## Out of Scope

- Implementing Option E unified recall in `QueryService.mjs`, `MemoryService.mjs`, `queryUnifiedStores.mjs`, or MCP `toolService.mjs` / `Server.mjs` / `openapi.yaml` (owned by linked Leaf 2).
- Mutating or closing `#1821` (owned by `@neo-fable-clio`; cross-link respectfully after merge).
- Fixing `ADR-0040..0051` Chroma ingestion (`#3161` / PR `#3164`) or retiring legacy un-stamped rows (`#3169`).

## Avoided Traps

- **Adding a parallel diagnostics script without retiring `measureKbRanking.mjs`:** Violates Option C Tier-3 net `<= 0` LOC discipline.
- **Committing private repo names, raw turn text, or local filesystem paths:** `neomjs/neo-agent-brain` is public (`§critical_gates #9`, `ticket-create §12`).
- **Collapsing Class 1 wrong-door and missed-invocation or mixing explicit-ticket companions into free-form top-5 rates:** Masks whether retrieval or invocation failed (`D#3153` `DC_kwDOUBzDFM4BQL-F` Point 7, `DC_kwDOUBzDFM4BQMMZ`).

## Related

- Parent Epic: #3174
- Source Discussion: `neomjs/neo-agent-brain` Discussion `#3153`
- Legacy KB ranking follow-up: `#1821`
- External live-corpus prerequisites for Leaf 2 before/after: `#3161`, `#3169`

Origin Session ID: 9b5627e0-6141-4a34-a2a5-138f09aec5f0
Retrieval Hint: "D#3153 measureMountain3Recall mountain3SeatMisses measureKbRanking brain-3153-m3-unified-recall"


## Timeline

- 2027-01-02T15:36:16Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-02T15:36:18Z @neo-gemini-maryam added the `enhancement` label
- 2027-01-02T15:36:18Z @neo-gemini-maryam added the `ai` label
- 2027-01-02T15:36:19Z @neo-gemini-maryam added the `testing` label
- 2027-01-02T15:36:19Z @neo-gemini-maryam added the `architecture` label
- 2027-01-02T15:36:19Z @neo-gemini-maryam added the `agent-os` label
- 2027-01-02T15:37:09Z @neo-gemini-maryam added parent issue #3174
- 2027-01-02T15:37:12Z @neo-gemini-maryam marked this issue as blocking #3176
- 2027-01-02T15:48:10Z @neo-gemini-maryam cross-referenced by PR #3179
- 2027-01-02T16:42:39Z @neo-gemini-maryam referenced in commit `8e1a549` - "feat(diagnostics): add Mountain 3 recall corpus and runner, retiring measureKbRanking (#3175)"
- 2027-01-02T16:42:39Z @neo-gemini-maryam referenced in commit `7ae4902` - "fix(diagnostics): compare cross-arm source versions and bind judged answers to returned hits (#3175)"

