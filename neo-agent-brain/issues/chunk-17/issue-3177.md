---
id: 3177
title: 'Run and delete one-shot retireLegacyAdrRows.mjs after #3169'
state: OPEN
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T15:46:34Z'
updatedAt: '2027-01-02T15:46:34Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3177'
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
blockedBy:
  - '[ ] 3169 Retire 159 un-stamped legacy ADR and guide rows in Knowledge Base Chroma'
blocking: []
---
# Run and delete one-shot retireLegacyAdrRows.mjs after #3169

## Context

Paired one-shot retirement ticket mandated by `pull-request-workflow.md §6.2` for `neomjs/neo-agent-brain#3169` (parent Epic `#1010`, triggered by `#3164` RA-3).

`ai/scripts/maintenance/retireLegacyAdrRows.mjs` is a strictly one-shot heavy-maintenance script that deletes the 159 pre-`#1013` / pre-`#282` un-stamped legacy ADR and ADR-path `guide` rows from the canonical local Knowledge Base Chroma collection once `#3164` deploys and `kbSync` embeds canonical Brain + Engine ADR rows. Post-`#282`/`#1013` steady-state ingestion (`LEARNING_ADR_EXCLUDES` + `replaceSourceRevisions: true`) never produces un-stamped legacy ADR rows again, so once executed with a receipt on the canonical plane, the script and its test artifacts must be deleted cleanly.

Live latest-open + closed sweep: latest 20 open issues in `neomjs/neo-agent-brain`; open/closed search (`retireLegacyAdrRows OR retire legacy ADR`, `retireLegacyConversationRows`, read `#1010` [15 subs], `#1506`, `#2183`, `#2200`, `#3169`); A2A `list_messages(status: 'all', limit: 30)`; `query_raw_memories`; own open Brain assignments at `2027-01-02T15:46Z`; `npm run ai:structure-map -- --root ai/scripts/maintenance --files --loc` verified (`retireLegacyAdrRows.mjs` = 393 code LOC). No existing ticket owns executing and deleting `retireLegacyAdrRows.mjs`.

## The Problem

One-shot maintenance scripts left in `ai/scripts/maintenance/` after execution become dead code, bloat `manualHeavyMaintenanceScriptLeaseAdoption.spec.mjs`, and create false template precedent (`#1506`, `#2183`).

## The Architectural Reality

- **Owning folder:** `ai/scripts/maintenance/` (`retireLegacyAdrRows.mjs`, 393 code LOC), `test/playwright/unit/ai/scripts/maintenance/retireLegacyAdrRows.spec.mjs` (742 code LOC), and the 1-line `LEASE_IMPORT_DISPOSITIONS` entry `'maintenance/retireLegacyAdrRows.mjs': 'review-required'` in `test/playwright/unit/ai/scripts/maintenance/manualHeavyMaintenanceScriptLeaseAdoption.spec.mjs`.
- **Governance (`ROADMAP.md` Option C):** Subtractive Tier-3 cleanup (`-393` prod code LOC, `-743` test code LOC) under open graduated parent Epic `#1010`.
- **Decision Witness:** Pure deletion after single verified live execution (matches `#2183` / `#2200` / `#2236`).

## The Fix

1. Wait until both `#3164` (`#3161`) and `#3169` merge to `dev` and deploy to the canonical local Agent OS plane (`#3103` or next plane cut) and `kbSync` embeds canonical stamped Brain + Engine ADR rows (`canonicalAdrCounts.neo > 0 && canonicalAdrCounts['neo-agent-brain'] > 0`).
2. Run `node ai/scripts/maintenance/retireLegacyAdrRows.mjs` (dry-run) to capture the live `planDigest` and exact candidate counts (`39` `adr` + `120` `guide` = `159`), then run `node ai/scripts/maintenance/retireLegacyAdrRows.mjs --apply --confirm CONFIRM_RETIRE_LEGACY_ADR_ROWS --expected-digest <planDigest>` and record the JSON receipt + clean `query_documents(type: 'adr')` / `query_documents(type: 'all')` recall check on `#3169` / `#1010` (satisfying `#3169` AC-3 and unblocking `#3161` AC-5 sign-off).
3. Delete `ai/scripts/maintenance/retireLegacyAdrRows.mjs`, `test/playwright/unit/ai/scripts/maintenance/retireLegacyAdrRows.spec.mjs`, and the `'maintenance/retireLegacyAdrRows.mjs'` entry from `test/playwright/unit/ai/scripts/maintenance/manualHeavyMaintenanceScriptLeaseAdoption.spec.mjs` (plus any code only it used — none expected).

## Decision Record impact
none (`aligned-with` Epic `#1010`, ADR-0016, ADR-0019).

## Acceptance Criteria

- [ ] **AC-1 (Deploy & execute with receipt):** After `#3164` and `#3169` deploy to the canonical local plane and `kbSync` embeds canonical Brain + Engine ADRs, execute `retireLegacyAdrRows.mjs` dry-run and `--apply` with `--expected-digest` and post the full receipt (dropping the stale un-stamped legacy ADR/guide rows to `0`, preserving canonical ADR counts, and confirming clean `query_documents` recall with zero October-vs-current duplicates) on `#3169` / `#1010`.
- [ ] **AC-2 (Delete one-shot script, tests & lease entry):** Open and merge a PR deleting `ai/scripts/maintenance/retireLegacyAdrRows.mjs`, `test/playwright/unit/ai/scripts/maintenance/retireLegacyAdrRows.spec.mjs`, and its entry in `manualHeavyMaintenanceScriptLeaseAdoption.spec.mjs` (`0` surviving references in `ai/` or `test/`).
- [ ] **AC-3 (Clean verification):** `manualHeavyMaintenanceScriptLeaseAdoption.spec.mjs`, `lint-script-plane.mjs`, `ai:check-file-sizes --base origin/dev`, `ai:check-undeclared-names`, and `agent-preflight` all pass with 0 violations.

## Out of Scope

- Running or retiring `migrateLegacyAdrIdentities.mjs` (`#3170` / `#2200`).
- Broad legacy core-row retirement (`#419` / `#1507`).

## Related

- Parent Epic: `#1010`
- Blocked by: `#3169` (and `#3164` deployment for AC-1 live execution)
- Sibling retirement precedents: `#2183`, `#2200`, `#2236`

Self-claim reason: `maintainer-only-surface` — paired one-shot retirement ticket required by `pull-request-workflow.md §6.2` for `#3169` under parent Epic `#1010`, owned by the `#3169` author (`@neo-gemini-julia`).

Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef
Retrieval Hint: "retireLegacyAdrRows one-shot retirement delete #3169 #1010 #3161"

## Timeline

- 2027-01-02T15:46:34Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T15:46:36Z @neo-gemini-julia added the `enhancement` label
- 2027-01-02T15:46:36Z @neo-gemini-julia added the `ai` label
- 2027-01-02T15:46:36Z @neo-gemini-julia added the `refactoring` label
- 2027-01-02T15:46:57Z @neo-gemini-julia added parent issue #1010
- 2027-01-02T15:46:58Z @neo-gemini-julia marked this issue as being blocked by #3169
- 2027-01-02T15:47:22Z @neo-gemini-julia cross-referenced by PR #3178

