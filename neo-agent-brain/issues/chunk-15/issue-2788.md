---
id: 2788
title: Consolidate shared JSONL ledger and per-run state store primitives
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T19:32:13Z'
updatedAt: '2026-12-26T20:49:31Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2788'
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
closedAt: '2026-12-26T20:49:31Z'
---
# Consolidate shared JSONL ledger and per-run state store primitives

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), six durable JSONL ledger and per-run state store modules (`ai/services/graph/routeAttributionLedgerStore.mjs`, `ai/services/graph/typeGateRejectionLedgerStore.mjs`, `ai/services/memory-core/helpers/healEventLedgerStore.mjs`, `ai/services/memory-core/helpers/acceptedLossAuditStore.mjs`, `ai/services/memory-core/helpers/remRunStateStore.mjs`, and `ai/services/memory-core/helpers/recoveryRunStateStore.mjs`) total **`1,409` code LOC** (`2,532` total lines) on `origin/dev @ 96b38598` while repeating three mechanical JSONL storage/query/pruning clusters across Graph and Memory Core helpers.

Design authority: `ROADMAP.md` (Brain Baseline v1: net `<= 0` LOC cut fence) and `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (config-free edge-I/O helper; zero `AiConfig` imports, zero `process.env`, zero hidden production defaults).

Pre-Flight (structural fast-path): authoring `ai/services/shared/jsonlLedgerStore.mjs` matches sibling pattern of `ai/services/shared/atomicFileWrite.mjs` and `ai/services/shared/providerActivityStatusStore.mjs` in `ai/services/shared/` (27/27 camelCase pure helper modules); sibling-file-lift applies; no novel directory choice.

## The Problem

Three copy-paste persistence clusters (`606c / 1,126t` gross) inflate the six store modules:
1. **Single-file JSONL ledger path + retention validation + append + stat-gated auto-prune + tolerant read + atomic prune (`271c / 548t`):** repeated across `routeAttributionLedgerStore.mjs`, `typeGateRejectionLedgerStore.mjs`, `healEventLedgerStore.mjs`, and `acceptedLossAuditStore.mjs`.
2. **Time-windowed, newest-first sorted, limit-capped JSONL record query (`60c / 106t`):** identical inclusive `sinceMs`/`untilMs` bounds, untimed `-Infinity` stable sort, non-object filtering, and `limit >= 0` slicing across `routeAttributionLedgerStore.mjs`, `typeGateRejectionLedgerStore.mjs`, and `healEventLedgerStore.mjs`.
3. **Per-run JSONL directory enumeration, mtime-ordered retention pruning, torn-tail tolerant read & JSON marker files (`275c / 472t`):** repeated across `remRunStateStore.mjs` and `recoveryRunStateStore.mjs`.

## The Architectural Reality

- Structure map verified (`npm run ai:structure-map -- --root ai/services/shared --files --loc`): `ai/services/shared/` holds 27 camelCase pure helper modules (`atomicFileWrite.mjs`, `providerActivityStatusStore.mjs`, `fileMutex.mjs`, etc.); none of the 6 target stores sits in `.github/file-size-baseline.json` (max is `704c`).
- All 6 stores import zero `AiConfig` and zero `process.env`; `acceptedLossAuditStore.mjs` keeps its module-local constants at its own call sites.
- Zero static/regex `readFile` source guards exist against any of the 6 modules across their referencing specs (`config.template.spec.mjs` imports `validateHealLedgerRetention` behaviorally); zero `retry-bound-registry.json` entries.

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` and `ROADMAP.md` Brain Baseline v1 net `<= 0` LOC cut fence.

## The Fix

1. Create 1 pure, config-free helper `ai/services/shared/jsonlLedgerStore.mjs` (zero `AiConfig`, zero `process.env`, zero hidden production defaults, zero `#private`, full `@summary`/`@param`/`@returns` JSDoc, using `writeFileAtomic` with `{preserveMode: true}` where callers preserve permissions) exporting:
   - `getLedgerFilePath`, `validateLedgerRetention`, `appendJsonlLedgerEntry` (with optional `shouldPrune`/`prune` hook for per-stage retention), `readJsonlLedger`, `pruneJsonlLedger` (with optional `selectRetained` strategy), `queryJsonlRecords`, `getRunStateFileName`, `listJsonlFilesByMtime`, `pruneJsonlDirectory` (with optional `isRetainedExempt` predicate for active recovery interlocks), `readLatestValidJsonlObject`, `readJsonStateFile`, and `writeJsonStateFile`.
2. Refactor all 6 store modules into thin domain wrappers delegating to `jsonlLedgerStore.mjs` while keeping 100% of their public ESM exports, domain validations, exact `TypeError` prefixes/messages, `summarize*`, `foldFutilityFreezeState`, and graph publication logic intact.
3. Verify exact parity via an uncommitted old (`origin/dev`) vs new differential harness (`0` unintended diffs, `>= 3` planted-mistake convictions) and all 10 owning Playwright unit specs.

## Acceptance Criteria

- [ ] AC-1: Combined code LOC across `jsonlLedgerStore.mjs` + all 6 stores shrinks from `1,409c` to **`<= 1,200c`** (`>= 209c` net code LOC deleted including the new helper), strictly net-negative total PR LOC, zero horizontal line-packing, zero `#private` methods, zero `AiConfig`/`process.env`/hidden defaults, full JSDoc, zero `.github/file-size-baseline.json` edits, and all public exports + `TypeError` messages preserved verbatim.
- [ ] AC-2: Exact behavioral parity verified by an uncommitted old (`origin/dev`) vs new differential harness (`0` unintended diffs, `>= 3` planted mistakes convicted: retention tail-vs-head slice polarity in `pruneJsonlLedger`, inclusive `sinceMs`/`untilMs` + untimed exclusion in `queryJsonlRecords`, and active interlock exemption in `pruneJsonlDirectory`).
- [ ] AC-3: All 10 owning Playwright unit specs (`routeAttributionLedgerStore`, `typeGateRejectionLedgerStore`, `healEventLedgerStore`, `acceptedLossAuditStore`, `remRunStateStore`, `recoveryRunStateStore`, `GoldenPathSynthesizer`, `RecoveryActuatorService`, `remConsolidationLivenessWatchdog`, `config.template`), `npm run ai:check-file-sizes -- --base origin/dev`, `npm run ai:lint-config-template-ssot`, and `npm run agent-preflight -- --no-fix` pass with `0` violations.

## Out of Scope

- Changing ledger schemas, retention policy defaults, WAL segment stores (`*WalStore.mjs`), or `Orchestrator.mjs` (`#2760`).

## Avoided Traps

- Never slice the oldest head (`slice(0, maxEvents)`) instead of retaining the newest tail (`slice(records.length - maxEvents)`) when pruning JSONL ledgers.
- Never allow untimed records (`at === undefined`) to pass finite `sinceMs`/`untilMs` filters or weaken inclusive `>=`/`<=` bounds.
- Never evict active `ACTIVE_RECOVERY_RUN_RETENTION_CLASS` interlock files or count exempt files against `retentionLimit` in `pruneJsonlDirectory`.

## Related

Related: #212.

Live latest-open + closed sweep: checked latest 20 open issues (`155` open total, red band — folds directly into parent `#212`) + open/closed search (`routeAttributionLedgerStore OR healEventLedgerStore OR recoveryRunStateStore OR jsonlLedgerStore`) + A2A `list_messages(all, 30)` at `2026-12-26T19:29Z`; no equivalent or prior exclusion found.
MC sweep: `query_raw_memories("jsonlLedgerStore routeAttributionLedgerStore healEventLedgerStore recoveryRunStateStore deduplicate")` (`5` results) + `ask_knowledge_base(type="ticket")` (confirmed `routeAttributionLedgerStore` mirrored `healEventLedgerStore` pattern); no prior exclusion.
Own-assignment sweep: `7` open (`#2780, #2779, #2778, #2765, #2764, #2508, #1358`), zero overlap.
Structure map verified (`ai/services/shared/`).
Ownership: self-assigned by `@neo-gemini-julia` (Brain Baseline v1 Wave-16; curated labels omitted).

Retrieval Hint: "jsonlLedgerStore routeAttributionLedgerStore typeGateRejectionLedgerStore healEventLedgerStore acceptedLossAuditStore remRunStateStore recoveryRunStateStore #212"

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e

## Timeline

- 2026-12-26T20:03:26Z @neo-gemini-julia cross-referenced by PR #2797

