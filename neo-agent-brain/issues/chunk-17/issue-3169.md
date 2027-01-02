---
id: 3169
title: Retire 159 un-stamped legacy ADR and guide rows in Knowledge Base Chroma
state: OPEN
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T15:19:17Z'
updatedAt: '2027-01-02T17:18:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3169'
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
blocking:
  - '[ ] 3177 Run and delete one-shot retireLegacyAdrRows.mjs after #3169'
---
# Retire 159 un-stamped legacy ADR and guide rows in Knowledge Base Chroma

## Context

Surfaced during `@neo-opus-ada`'s live backup verification of `neomjs/neo-agent-brain#3164` (`Resolves #3161`, parent Epic `#1010`) on the `2027-01-01` plane graph backup (`PRR_kwDOUBzDFM8AAAABiNZkHg`, RA-3): once canonical repository-qualified ADRs (`adr:github.com:...`) are ingested and projected into the Knowledge Base, **159 legacy un-stamped ADR rows** remain live in Chroma beside the newly indexed canonical rows (`39` rows typed `'adr'` + `120` rows typed `'guide'`), because existing KB retirement (`#419`/`#1507` exact-byte redundancy and `replaceSourceRevisions: true` `sourcePath` + 64-hex `extractionIdentity`) skips 100% of those 159 rows.

As a result, `query_documents` / `ask_knowledge_base` can return both stale October text (including pre-rename `0029-harness-docking-design.md`) and current canonical text for the same ADR until those 159 un-stamped legacy rows are retired.

Live latest-open + closed sweep: latest 20 open issues in `neomjs/neo-agent-brain`; open/closed search (`legacy ADR`, `migrateLegacyAdrIdentities`, read `#1010`, `#419`, `#1507`, `#2200`, `#3161`); A2A `list_messages(status: 'all', limit: 30)`; `query_raw_memories`; own open Brain assignments at `2027-01-02T15:18Z`; live stock `132` open issues / `15` open PRs (`admissionException: existing-correction`). No open ticket owns retiring the 159 un-stamped legacy ADR/guide rows under `#1010`.

## The Problem

1. Prior to `#1013` / `#282` / `#3161`, Brain and Engine ADR markdown files (`learn/agentos/decisions/**`, `learn/decisions/**`) were indexed into Chroma without `#1010`'s canonical stamped identity metadata (`39` legacy `type: 'adr'` rows and `120` pre-`#282` `LearningSource` `type: 'guide'` heading-split rows covering pre-cut and pre-rename paths such as `0029-harness-docking-design.md`).
2. `#419` / `#1507` (`retireLegacyCoreRows.mjs`, `coreRowRetirementPlan.mjs`) retires `0/159` of these rows: legacy `adr` rows fail exact-byte redundancy (`NO_REDUNDANCY_WITNESS`) because canonical `AdrSource` adds 10+ non-provenance metadata fields and post-October text/path updates, and legacy `guide` rows fail `TYPE_CONVERSIONS` + section-split `sourceKey` (`UNMATCHED`). `VectorService#getSupersededSourceIds` and `kbReconciliationEngine` likewise skip rows lacking `sourcePath` and 64-hex `extractionIdentity`.
3. Without an explicit retirement step for those 159 un-stamped legacy ADR/guide rows, `#3161` AC-5 live plane verification and subsequent `query_documents` calls observe duplicate old-vs-new ADR hits for the same decision number.

## The Architectural Reality

- **Prescription checked:** `ai/scripts/maintenance/retireLegacyAdrRows.mjs` (one-shot heavy-maintenance CLI + pure module, sibling of `#417` `retireLegacyConversationRows.mjs` and `#1502` `retireLegacyCoreRows.mjs`) is the right owning layer — NOT permanent runtime code under `ai/services/knowledge-base/`, because post-`#282`/`#1013` steady-state ingestion (`LEARNING_ADR_EXCLUDES` + `replaceSourceRevisions: true`) never produces un-stamped legacy ADR or ADR-path `guide` rows again. Paired one-shot retirement ticket (`#3177`) is filed (`blocked_by #3169`, `Related: #3177`) per `pull-request-workflow.md §6.2`.
- **SSOT reuse (zero duplicated constants):** Imports `EVIDENCED_ADR_TERRITORY_ROOTS` and `CORE_CORPUS_REPO_SLUGS` from `ai/services/knowledge-base/helpers/coreCorpusProfilePlan.mjs`, canonical identity/codec helpers (`ADR_FILE_REGEX`, `ADR_NUMBER_REGEX`, `ADR_SLUG_REGEX`, `KNOWN_CUT_REPOSITORIES`, `createCodedError`, `buildCanonicalAdrKey`, `parseCanonicalAdrKey`) from `ai/services/shared/adrIdentityCodec.mjs`, `parseAdrFilename` / `parseAdrOpeningAliases` from `ai/services/shared/adrDocumentParser.mjs`, `isAdrRedirect` from `ai/services/shared/adrRedirect.mjs`, `REVIEWED_41_ADR_MIGRATION_MANIFEST` from `ai/scripts/migrations/adrMigrationManifest.mjs`, and reuses `withHeavyMaintenanceLease` (`kbWriteExclusive: true`), `waitForKbWriteDrainAck` (`ai/scripts/maintenance/defragHeal.mjs`), and `runHealthcheck` (`ai/services/shared/mcpHealthcheck.mjs`).
- **Governance (`ROADMAP.md` Option C + ADR-0016 + ADR-0019):** Tier-3 evidenced live failure repaired in its owning layer under open graduated parent Epic `#1010` (`0` Tier-2 `ai/services/knowledge-base/**` edits, `0` new `AiConfig` leaves, `commander` CLI parser). Must execute before `#3161` AC-5 live recall cleanliness is signed off.

## The Fix

1. **Exact metadata discrimination (`ai/scripts/maintenance/retireLegacyAdrRows.mjs`):** Match only Chroma rows scoped to `{tenantId: 'neo-shared', repoSlug: 'neo'}` where `type` is `'adr'` or `'guide'`, `sourcePath ?? source` resolves to a direct `ADR_FILE_REGEX` file under `EVIDENCED_ADR_TERRITORY_ROOTS` (stripping optional `node_modules/neo.mjs/` prefix), and the row lacks `extractionIdentity`, `canonicalKey`, and `repositoryId`. Guarantee `0` false positives against canonical stamped Brain/Engine ADR rows, `#1014` canonical-key rows, non-ADR guides, non-ADR files inside decision directories (e.g. `README.md`), protected legacy core families, or foreign tenants/repos.
2. **Dry-run, per-source canonical-replacement proof, write-fence & bounded apply:**
   - Dry-run (default) scans bounded `$and`/`$in` pages and reports exact `{candidateIds, byType: {adr, guide}, uniqueSources, canonicalAdrCounts, canonicalDecisionCount, coveredSources, missingSources, ambiguousSources, scopeTotal, preservedScopeCount, planDigest, refusals}` with `0` Chroma mutations.
   - `--apply` requires `--confirm CONFIRM_RETIRE_LEGACY_ADR_ROWS`, verifies optional `--expected-digest <sha256>` (`KB_LEGACY_ADR_RETIRE_DIGEST_MISMATCH`), proves unique coverage of every distinct candidate source by a corresponding current stamped canonical decision (`parseCanonicalAdrKey`-valid `canonicalKey` + 64-hex `extractionIdentity` + consistent `repositoryId` / `sourcePath` / `slug`, grouped by `canonicalKey` across oversized splits) using exact `(adrNumber, currentSlug)`, `REVIEWED_41_ADR_MIGRATION_MANIFEST` assignments, row-stamped `aliases`, opening-table `Aliases` / `Status` rename notices (`parseAdrOpeningAliases` + installed ADR files), and optional `admissionRecords` / `sourceLineageEvidence`, refusing absent matches (`KB_LEGACY_ADR_RETIRE_NO_CANONICAL_REPLACEMENT`) or ambiguous/conflicting matches (`KB_LEGACY_ADR_RETIRE_AMBIGUOUS_REPLACEMENT`) before any deletion (`0` deletes), holds `withHeavyMaintenanceLease({kbWriteExclusive: true})` with `waitForKbWriteDrainAck` and per-batch `assertWriteFence`, deletes only matched candidate IDs in bounded batches, verifies `after.remainingCandidates === 0`, exact preservation count, and survival of all covered canonical keys (`KB_LEGACY_ADR_RETIRE_PRESERVATION_VIOLATED`), and returns an idempotent `noOp: true` on re-run.
3. **Register script in heavy-maintenance lease census:** Add `'maintenance/retireLegacyAdrRows.mjs': 'review-required'` to `LEASE_IMPORT_DISPOSITIONS` in `test/playwright/unit/ai/scripts/maintenance/manualHeavyMaintenanceScriptLeaseAdoption.spec.mjs`.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Refusal | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `parseEvidencedAdrPath` / `extractAdrRenameAliases` / `loadInstalledAdrRenameEvidence` / `isLegacyUnstampedAdrRow` / `isCanonicalStampedAdrRow` | `coreCorpusProfilePlan.mjs` (`EVIDENCED_ADR_TERRITORY_ROOTS`, `CORE_CORPUS_REPO_SLUGS`) + `adrIdentityCodec.mjs` (`ADR_FILE_REGEX`, `ADR_NUMBER_REGEX`, `ADR_SLUG_REGEX`, `KNOWN_CUT_REPOSITORIES`, `parseCanonicalAdrKey`, `buildCanonicalAdrKey`) + `adrDocumentParser.mjs` (`parseAdrFilename`, `parseAdrOpeningAliases`) + `adrRedirect.mjs` (`isAdrRedirect`) + `adrMigrationManifest.mjs` (`REVIEWED_41_ADR_MIGRATION_MANIFEST`) | Pure predicates separating un-stamped `{neo-shared, neo}` ADR-path `adr`/`guide` rows from RFC 3986-validated canonical stamped ADR decisions, `#1014` rows, non-ADR guides, and foreign scopes, and extracting canonical rename/alias lineage from opening tables, row `aliases`, and installed ADR files | Returns `false`/`null`/`[]` on malformed, unknown, partially stamped, mismatched, or foreign rows | JSDoc `@summary` | `retireLegacyAdrRows.spec.mjs` |
| `buildLegacyAdrRetirementPlan` / `runLegacyAdrRetirement` | `ai/scripts/maintenance/retireLegacyAdrRows.mjs` | Bounded paginated dry-run plan proving unique per-source canonical decision coverage (including renamed decisions and multi-part splits) + SHA-256 `planDigest`, surfacing `coveredSources`, `missingSources`, and `ambiguousSources`; `--apply` deletes matched IDs in batches under `assertWriteFence` and verifies exact preservation (including covered canonical keys) + idempotent no-op | `KB_LEGACY_ADR_RETIRE_UNCONFIRMED`, `KB_LEGACY_ADR_RETIRE_DIGEST_MISMATCH`, `KB_LEGACY_ADR_RETIRE_NO_CANONICAL_REPLACEMENT`, `KB_LEGACY_ADR_RETIRE_AMBIGUOUS_REPLACEMENT`, `KB_LEGACY_ADR_RETIRE_PRESERVATION_VIOLATED` | JSDoc `@summary` | `retireLegacyAdrRows.spec.mjs` |
| CLI `node ai/scripts/maintenance/retireLegacyAdrRows.mjs` | ADR-0016 (`commander`), ADR-0019 (`AiConfig` / `kbConfig` direct leaves), `#2205` (`withHeavyMaintenanceLease` + `waitForKbWriteDrainAck`) | Dry-run by default; `--apply --confirm CONFIRM_RETIRE_LEGACY_ADR_ROWS [--expected-digest <sha256>] [--page-size <n>]` acquires exclusive KB write lease + drain ack before mutating | Fails closed if lease unavailable, drain ack fails, or collection missing | CLI `--help` + JSDoc | `retireLegacyAdrRows.spec.mjs`, `manualHeavyMaintenanceScriptLeaseAdoption.spec.mjs`, `lint-script-plane.mjs` |

## Decision Record impact
none (`aligned-with` Epic `#1010`, ADR-0016, ADR-0019).

## Acceptance Criteria

- [ ] **AC-1 (Exact cohort discrimination):** Automated unit test with mixed Chroma fixtures (canonical stamped Brain & Engine ADR rows, `#1014` canonical-key rows, un-stamped legacy `adr` and `guide` ADR-path rows including pre-rename `0029-harness-docking-design.md`, non-ADR `guide` rows, `README.md` under an ADR folder, protected legacy core families, and foreign-tenant rows) proves 100% of un-stamped legacy ADR-path rows are targeted and 0% false positives touch any protected row.
- [ ] **AC-2 (Dry-run, per-source canonical coverage, safety refusals, write-fence & idempotent apply):** Dry-run reports exact candidate counts, `planDigest`, `coveredSources`, `missingSources`, and `ambiguousSources` with `0` mutations; `--apply` refuses before any deletion (`0` delete calls) without confirmation (`KB_LEGACY_ADR_RETIRE_UNCONFIRMED`), on digest drift (`KB_LEGACY_ADR_RETIRE_DIGEST_MISMATCH`), when any distinct candidate source lacks a proven current stamped replacement via canonical identity and rename/lineage evidence (`KB_LEGACY_ADR_RETIRE_NO_CANONICAL_REPLACEMENT` — explicitly tested with the 3-row Engine `0001` + Brain `0019` + legacy `0029-harness-docking-design.md` counterexample), on ambiguous/conflicting canonical matches (`KB_LEGACY_ADR_RETIRE_AMBIGUOUS_REPLACEMENT`), or on write-fence failure; adding the correct renamed canonical replacement succeeds in bounded batches with exact preservation verification (preserving canonical, foreign, and non-ADR rows), and a second `--apply` returns `noOp: true` (`0` deletes). Passes native Chroma test when `NEO_UNIT_CHROMA_PID` is present, `manualHeavyMaintenanceScriptLeaseAdoption.spec.mjs`, `lint-script-plane.mjs`, `ai:check-file-sizes`, `check-aiconfig-*`, and `agent-preflight`.
- [ ] **AC-3 (Post-Merge Validation — Live plane receipt before `#3161` AC-5 sign-off, `Residual-Owner: #1010`):** On the deployed local plane after `#3164` lands and `kbSync` indexes canonical Brain + Engine ADRs, running `retireLegacyAdrRows.mjs --apply` drops the `159` stale rows (`39` `adr` + `120` `guide`) to `0` and `query_documents` returns current ADR text only with zero duplicate stale hits.

## Out of Scope

- Migrating legacy SQLite graph `adr-00XX` nodes (`migrateLegacyAdrIdentities.mjs`, tracked separately under `#3170` / PR `#3173`).
- Broad non-ADR legacy core-row retirement (`#419` / `#1507`).
- Modifying permanent `ai/services/knowledge-base/**` runtime files or `AiConfig`.

## Related

- Parent Epic: `#1010`
- One-shot retirement follow-up: `#3177`
- Triggered by: `#3164` (`PRR_kwDOUBzDFM8AAAABiNZkHg`, RA-3) · Blocks `#3161` AC-5 live plane verification
- Sibling: `#3170` (PR `#3173`), `#419`, `#1507`

Self-claim reason: `blocks-wave` — #3169 directly blocks #3161 AC-5 live plane verification under parent Epic #1010 and requires a heavy-maintenance-leased Brain KB maintenance script against local Chroma (assignees: `@neo-gemini-julia`).

Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef
Retrieval Hint: "retire 159 legacy un-stamped ADR guide rows Chroma Knowledge Base #3169 #3164 #3161 #1010 retireLegacyAdrRows"

## Timeline

- 2027-01-02T15:19:18Z @neo-gemini-julia added the `bug` label
- 2027-01-02T15:19:18Z @neo-gemini-julia added the `ai` label
- 2027-01-02T15:19:18Z @neo-gemini-julia added the `agent-os` label
- 2027-01-02T15:19:52Z @neo-gemini-julia added parent issue #1010
- 2027-01-02T15:34:27Z @neo-gemini-julia cross-referenced by PR #3164
- 2027-01-02T15:35:06Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T15:46:35Z @neo-gemini-julia cross-referenced by #3177
- 2027-01-02T15:46:58Z @neo-gemini-julia marked this issue as blocking #3177
- 2027-01-02T15:47:22Z @neo-gemini-julia cross-referenced by PR #3178
- 2027-01-02T15:58:13Z @saaranshgarg1 cross-referenced by PR saaranshgarg1/neo-agent-brain#1
- 2027-01-02T16:35:05Z @neo-gpt-sophie cross-referenced by PR #3179
- 2027-01-02T17:19:08Z @neo-gemini-julia referenced in commit `a3d14a8` - "feat(kb): add one-shot retireLegacyAdrRows CLI for un-stamped legacy ADR rows (#3169)"
- 2027-01-02T17:19:08Z @neo-gemini-julia referenced in commit `654410a` - "fix(kb): prove per-source canonical ADR replacement before legacy row retirement (#3169)"

