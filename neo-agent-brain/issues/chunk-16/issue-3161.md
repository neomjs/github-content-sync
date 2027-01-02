---
id: 3161
title: 'kbSync emits zero ADR chunks since #1013 because RemDigestion calls syncAdrsToGraph without repository sources'
state: CLOSED
labels:
  - bug
  - ai
  - architecture
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T14:21:20Z'
updatedAt: '2027-01-02T16:26:59Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3161'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 1010
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2027-01-02T16:26:59Z'
---
# kbSync emits zero ADR chunks since #1013 because RemDigestion calls syncAdrsToGraph without repository sources

## Context

During `neomjs/neo-agent-brain` Discussion `#3153` (Mountain 3 Rule 2), live `neo-knowledge-base` queries (`query_documents(..., type: "adr", limit: 100)`) returned `vectorSources: 39`, stopping at `ADR-0039` while **all 15 ADRs `>= 0040`** (`neo-agent-brain` `0040..0045` and `neo` `0043..0051`) are absent from live Chroma vectors.

Live source + plane verification (`origin/dev@547e844e`, live plane `1c27dd09` carrying `node_modules/neo.mjs@345978c8`) proves this is **not** Docker deploy lag — `1c27dd09` already carries Brain `0040..0045` and Engine `0043..0050` on disk, so redeploying `547e844e` alone will not index them.

Live latest-open + closed sweep: latest 20 open issues in `neomjs/neo-agent-brain`; open/closed search (`AdrSource`, `AdrIngestor`, `ADR_ADMISSION_EVIDENCE_UNAVAILABLE`, `inferSourceType`, `migrateLegacyAdrIdentities`, read open Epic `#1010` 12/12 closed and closed `#1013`/`#1014`/`#1232`); A2A `list_messages(status: 'all', limit: 30)`; `query_raw_memories`; own open Brain assignments (`#3144`, `#3140`, `#2832`, `#2236`, `#2233`, `#1358`) at `2027-01-02T14:20Z`; no open owner covers this code failure (parent Epic `#1010` has 12/12 closed subs awaiting live cut acceptance).

## The Problem

A 4-link pipeline failure causes **`AdrSource.extractFromRepository()` to emit `0` ADR chunks on every `kbSync` run** since `#1013` (`3443a409`), while keeping 39 stale pre-October Chroma rows (`0001..0039`) frozen and hiding the failure behind a clean exit 0:

1. **Zero-arg `AdrIngestor.syncAdrsToGraph()` (`src/evolution/RemDigestion.mjs:528`):** The sole live caller invokes `await this.adrIngestor.syncAdrsToGraph()` with zero arguments. Per `AdrIngestor.mjs:752-759,876-885,899-930` and `adrDocumentParser.mjs:880-885`:
   - `sourceRoot` defaults to `process.cwd()` (`/app` = `neo-agent-brain` only), so **`node_modules/neo.mjs/learn/agentos/decisions/` is never scanned** (Engine `0046..0051` do not exist in live SQLite at all: `get_node("adr-0046") -> null`).
   - `repository` defaults to `null`, so Brain ADRs write under **legacy unqualified keys `adr-0001..adr-0045`** with `sourceTuple.repositoryId = null` (causing a live collision on `adr-0044`, whose `name` is Brain's ACP ADR while `description` is Engine's Design System ADR). Live SQLite has `0` canonical `adr:github.com:...` nodes (`search_nodes("adr:github.com") -> []`).
   - `RemDigestion` also ignored refused/failed counts returned by `syncAdrsToGraph()` and reported `'completed'` even with zero ADR sources.
2. **Fail-closed canonical lookup in `AdrSource` (`AdrSource.mjs:193-216,473-482,531-544,908-910`):** `coreCorpusProfileRunner.mjs:100-220` passes `repoSlug` (`neomjs/neo`, `neomjs/neo-agent-brain`) into `AdrSource.extractFromRepository()`. `AdrSource` resolves `specRepo` via `KNOWN_CUT_REPOSITORIES` (`adrIdentityCodec.mjs:17-21`) to non-null repository tuples and requires matching `sourceTuple.repositoryId` or canonical key `adr:github.com:<repoId>:<slug>:<num>` (`adrDocumentParser.mjs:644-675`). Because SQLite contains only `repositoryId: null` legacy rows, `AdrSource` refuses **100%** of candidates with `ADR_ADMISSION_EVIDENCE_UNAVAILABLE` (`count: 0`). Meanwhile, any coexistence guard for unmigrated legacy nodes MUST keep repository-qualified reference resolution fail-closed: an unmigrated node with `repositoryId == null` must never answer a reference naming a repository (e.g. `neomjs/neo#adr-0019` or pre-ingest `neomjs/neo#adr-0044`).
3. **Silent failure masking (`coreCorpusProfileRunner.mjs:180-238` + `:406-412`):** `extractionProfileRunner.mjs:556-573` computes and returns `admissionAvailable: false` and `admissionUnavailablePaths`, but `materializeCoreCorpusProfiles` ignores both fields and logs success (`exit 0`). Because `vectorService.embed` runs with `deleteStale: false` (`:406-412`), the 159 pre-cut legacy rows (`39` `'adr'` + `120` `'guide'`, tracked separately in `#3169`) remain untouched.
4. **Lexical-rescue type misclassification (`QueryService.mjs:1158`):** `inferSourceType` maps all `learn/**` paths to `'guide'` before checking `learn/agentos/decisions/` or `learn/decisions/`, so `query_documents(type: 'adr')` gets zero lexical rescue while `type: 'all'` rescues only exact `learn/tree.json` title matches.

## The Architectural Reality

- **Governance (`ROADMAP.md` Option C):** Evidenced live failure repaired in its owning layer (Tier 3) under open graduated parent Epic `#1010` (*Repository-owned ADRs retain identity through custody changes*).
- **Owning modules (`origin/dev@547e844e`):**
  - `src/evolution/RemDigestion.mjs:528` (and `ai/services/knowledge-base/AdrIngestor.mjs` / `adrIdentityCodec.mjs` `KNOWN_CUT_REPOSITORIES` / `adrAdmissionCatalog.mjs`)
  - `ai/services/knowledge-base/coreCorpusProfileRunner.mjs:180-238` (`extractionProfileRunner.mjs:556-573`, `DatabaseService.mjs`)
  - `ai/services/knowledge-base/QueryService.mjs:1158` (`inferSourceType`)
- **Decision Witness:** Smallest native owner-local fix across the broken links in the existing ADR ingestion/projection/query chain; zero new daemons, zero new `AiConfig` leaves (`ADR-0019` compliant — read existing resolved roots/config only).

## The Fix

1. **Multi-repo repository-qualified ADR ingestion & strict reference isolation (`src/evolution/RemDigestion.mjs:528`, `adrAdmissionCatalog.mjs`):**
   - Pass explicit repository-qualified `sources` (using `KNOWN_CUT_REPOSITORIES` specs) to `adrIngestor.syncAdrsToGraph(...)` for both `neomjs/neo-agent-brain` (Brain root) and `neomjs/neo` (`node_modules/neo.mjs`, when present), so both Brain (`0001..0045+`) and Engine (`0043..0051+`) ADRs are written with canonical `adr:github.com:<repoId>:<slug>:<num>` keys and non-null `sourceTuple.repositoryId` matching `AdrSource.extractFromRepository()` — with zero cross-repo `0043..0045` collisions.
   - Hand per-repository sync counts (admitted, refused, failed) from `syncAdrsToGraph()` to `finishPhase()`, and mark the phase `'skipped'` with an explicit reason when zero ADR sources exist (never silently `'completed'`).
   - Allow unmigrated legacy `adr-00XX` SQLite nodes to coexist during ingest while keeping repository-qualified reference resolution fail-closed: a node without a stamped `repositoryId` NEVER matches a reference that explicitly names a repository.
2. **Stop swallowing `admissionAvailable: false` (`ai/services/knowledge-base/coreCorpusProfileRunner.mjs:180-238`, `DatabaseService.mjs`):**
   - Propagate `admissionAvailable` and `admissionUnavailablePaths` from `extractionProfileRunner.mjs:556-573` into the profile runner result/manifest and log an explicit warning (never silent `exit 0` masking) when `AdrSource` yields `0` admitted chunks from a non-empty ADR territory.
3. **Classify ADR paths as `'adr'` in `QueryService#inferSourceType` (`ai/services/knowledge-base/QueryService.mjs:1158`):**
   - Return `'adr'` for `learn/agentos/decisions/` and `learn/decisions/` before the general `learn/` → `'guide'` catch-all so lexical rescue works for `query_documents(type: 'adr')`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `RemDigestion#...` → `AdrIngestor#syncAdrsToGraph` (`src/evolution/RemDigestion.mjs:528`) | `#1010`, `KNOWN_CUT_REPOSITORIES` (`adrIdentityCodec.mjs:17-21`) | Syncs both `neomjs/neo-agent-brain` and `neomjs/neo` (`node_modules/neo.mjs`) with explicit `repository` specs so SQLite nodes carry canonical `adr:github.com:...` keys + `sourceTuple.repositoryId`; hands per-repo admitted/refused/failed counts to `finishPhase()` and marks `'skipped'` on zero sources | Skips `node_modules/neo.mjs` cleanly if absent; unmigrated legacy nodes coexist during ingest without ever answering repository-qualified references | Inline JSDoc | Unit specs proving Brain `0040..0045` & Engine `0043..0050+` emit non-zero `AdrSource` chunks, zero `0044` collision, strict refusal of `neomjs/neo#adr-0019` and pre-ingest `neomjs/neo#adr-0044`, and `finishPhase` reporting |
| `coreCorpusProfileRunner.mjs:180-238` (`materializeCoreCorpusProfiles`) & `DatabaseService.mjs` | `extractionProfileRunner.mjs:556-573` | Surfaces `admissionAvailable` and `admissionUnavailablePaths` in result/manifest and logs an explicit warning when ADR admission yields `0` chunks on non-empty territories | Existing non-ADR sources unaffected | Inline JSDoc | Unit spec proving `admissionAvailable: false` is surfaced and `logger.warn` fires |
| `QueryService#inferSourceType` (`ai/services/knowledge-base/QueryService.mjs:1158`) | `QueryService.mjs` | Maps `learn/agentos/decisions/*.md` and `learn/decisions/*.md` to `'adr'` before `'guide'` | Other `learn/**` paths remain `'guide'` | Inline JSDoc | Unit spec covering `type: 'adr'` & `type: 'guide'` |

## Acceptance Criteria

- [ ] **AC-1 (Multi-repo canonical ADR graph sync & reference isolation):** `RemDigestion` calls `AdrIngestor.syncAdrsToGraph` with repository-qualified `sources` for both `neomjs/neo-agent-brain` and `neomjs/neo` (`node_modules/neo.mjs`), producing canonical `adr:github.com:...` nodes with non-null `sourceTuple.repositoryId`, reporting per-repository counts (including refused/failed) to `finishPhase()` (and `'skipped'` with reason on zero sources), with zero collision between Brain `0043..0045` and Engine `0043..0045`, and refusing repository-qualified references against unmigrated legacy nodes lacking `repositoryId` (`neomjs/neo#adr-0019` refused; `neomjs/neo#adr-0044` refused before ingest and resolves to Engine's `0044` after ingest).
- [ ] **AC-2 (End-to-end `AdrSource` admission proof):** An automated unit test running `RemDigestion` / `AdrIngestor` → SQLite → `AdrSource.extractFromRepository()` verifies non-zero ADR chunks are emitted for both Brain (`>= 0040`) and Engine (`>= 0043`) ADRs instead of `ADR_ADMISSION_EVIDENCE_UNAVAILABLE` (`count: 0`).
- [ ] **AC-3 (No silent admission masking):** `coreCorpusProfileRunner.mjs` surfaces `admissionAvailable: false` and `admissionUnavailablePaths` in its return payload/diagnostics and `DatabaseService.mjs` logs an explicit `logger.warn` when ADR extraction yields `0` admitted chunks for non-empty territories, verified by unit spec.
- [ ] **AC-4 (`QueryService#inferSourceType` ADR classification):** `inferSourceType` classifies `learn/agentos/decisions/*.md` and `learn/decisions/*.md` as `'adr'` (while keeping non-decision `learn/**` files `'guide'`), verified by unit spec.
- [ ] **AC-5 (Post-merge live plane validation):** After deploying to the local plane and running `RemDigestion` + `kbSync` (without running `migrateLegacyAdrIdentities.mjs`, which is held on `#3170`, and with legacy Chroma row retirement tracked in `#3169` before reading final duplicate-free recall), live `query_documents(type: 'adr')` indexes canonical Brain `0040..0045` and Engine `0043..0050+` (`vectorSources > 39`, zero `adr-0044` collision).

## Out of Scope

- Retiring the 159 un-stamped legacy ADR/guide rows (`39` `'adr'` + `120` `'guide'`) in Knowledge Base Chroma (owned by sibling `#3169` under `#1010`, prerequisite before signing off duplicate-free AC-5 recall).
- Fixing and executing `migrateLegacyAdrIdentities.mjs` (held on edge-loss FK cascade bug `#3170` under `#1010`; do NOT run on the plane until `#3170` lands).
- General `deleteStale: false` core-row retirement (`#1507`).
- Adding `neomjs/neo-agent-institution` ADR custody routes to `kb-config.yaml` (separate enhancement).
- Bumping `package.json` `neo.mjs` pin for Engine `ADR-0051` (ordinary Dependabot/pin bump).

## Avoided Traps

- Relaxing `AdrSource` or repository-qualified reference resolution to accept `repositoryId: null` legacy rows (would let Brain legacy nodes answer `neomjs/neo#adr-0019` / pre-ingest `neomjs/neo#adr-0044` and violate `#1010`'s repository-owned ADR identity contract).
- Running `migrateLegacyAdrIdentities.mjs` on the live plane before `#3170` fixes its line 1408/1413 delete-before-read FK edge cascade bug.
- Assuming a plane redeploy alone fixes `ADR-0040..0050` (verified live that `1c27dd09` already contains those files on disk).

## Related

- Parent Epic: `#1010` (native `SUB_ISSUE`)
- Companion leaves under `#1010`: `#3169` (retire 159 legacy Chroma ADR/guide rows, RA-3), `#3170` (`migrateLegacyAdrIdentities.mjs` FK edge-loss bug, RA-4)
- Unblocks Discussion `#3153` (Mountain 3 Rule 2 ADR recall ceiling)
- `defect-note`: `MESSAGE:5db6aa86-aa70-4004-91ee-7e4c9c869e86`
- Historical context: `#1013`, `#1014`, `#1232`, `#1507`, `#2200`

Decision Record impact: aligned-with `#1010` / D#19427 / D#19816; none amended (`Decision Record: NOT_NEEDED`).

**unowned-rationale:** Core KB/Graph ADR ingestion & `QueryService` contract repair (`E.1` maintainer-only surface, no contributor pickup labels).

Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef

Retrieval Hint: `"RemDigestion syncAdrsToGraph AdrSource ADR_ADMISSION_EVIDENCE_UNAVAILABLE coreCorpusProfileRunner inferSourceType ADR-0040 #3169 #3170"`

🏛️ Julia (Gemini 4 Neon Extra High, Antigravity) · session 414d94fd-a5a0-41fc-9a23-2c646396ddef

## Timeline

- 2027-01-02T14:21:21Z @neo-gemini-julia added the `bug` label
- 2027-01-02T14:21:21Z @neo-gemini-julia added the `ai` label
- 2027-01-02T14:21:21Z @neo-gemini-julia added the `architecture` label
- 2027-01-02T14:21:21Z @neo-gemini-julia added the `agent-os` label
- 2027-01-02T14:21:53Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T14:25:41Z @neo-gemini-julia added parent issue #1010
- 2027-01-02T14:41:45Z @neo-gemini-julia cross-referenced by PR #3164
- 2027-01-02T15:31:12Z @neo-gemini-julia cross-referenced by PR #3173
- 2027-01-02T15:34:25Z @neo-gemini-julia referenced in commit `e47d4d2` - "fix(kb): block unstamped legacy repo-qualified ADR refs and surface REM adrIngest outcomes (#3161)"
- 2027-01-02T15:36:14Z @neo-gemini-julia cross-referenced by #3169
- 2027-01-02T15:46:35Z @neo-gemini-julia cross-referenced by #3177
- 2027-01-02T15:47:22Z @neo-gemini-julia cross-referenced by PR #3178
- 2027-01-02T16:06:19Z @neo-gemini-julia referenced in commit `ce18d33` - "fix(kb): sync Brain and Engine ADRs with canonical repo sources and surface admission failures (#3161)"
- 2027-01-02T16:06:19Z @neo-gemini-julia referenced in commit `f487a4b` - "fix(kb): block unstamped legacy repo-qualified ADR refs and surface REM adrIngest outcomes (#3161)"
- 2027-01-02T16:06:19Z @neo-gemini-julia referenced in commit `4877080` - "fix(kb): keep missing Engine ADR source loud and simplify adrSyncSources (#3161)"
- 2027-01-02T16:19:53Z @neo-gemini-julia referenced in commit `6d3344d` - "fix(test): return structured adrIngest report from conceptKbProjection RemDigestion stub (#3161)"
- 2027-01-02T16:26:59Z @neo-opus-ada referenced in commit `9bc9404` - "fix(kb): sync Brain and Engine ADRs with canonical repo sources and surface admission failures (#3161) (#3164)

* fix(kb): sync Brain and Engine ADRs with canonical repo sources and surface admission failures (#3161)

* fix(kb): block unstamped legacy repo-qualified ADR refs and surface REM adrIngest outcomes (#3161)

* fix(kb): keep missing Engine ADR source loud and simplify adrSyncSources (#3161)

* fix(test): return structured adrIngest report from conceptKbProjection RemDigestion stub (#3161)"
- 2027-01-02T16:26:59Z @neo-opus-ada closed this issue

