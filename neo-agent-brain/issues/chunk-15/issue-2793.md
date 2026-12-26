---
id: 2793
title: 'Shrink MailboxService.mjs RED band via publish, WAL, task, and read-state siblings'
state: OPEN
labels:
  - enhancement
  - ai
  - refactoring
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T19:38:32Z'
updatedAt: '2026-12-26T19:39:03Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2793'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 212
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
# Shrink MailboxService.mjs RED band via publish, WAL, task, and read-state siblings

## Context

Under Brain Baseline v1 (`ROADMAP.md`, `#212`), `ai/services/memory-core/MailboxService.mjs` is the single largest file in `neomjs/neo-agent-brain` at **`3,698` code LOC** (`6,637` total lines, RED band `>= 2,000c`) on `origin/dev @ 28eddb8a`, with `1,738c` in top-level declarations alone.

Not marked `good first issue` / `help wanted`: owned Brain Baseline v1 subtractive RED-band shrink slice under `#212`.

Live latest-open + closed sweep: checked latest 20 open issues (`154` open, red band — folds under `#212`), open/closed search (`MailboxService`, plus `#2788` and `#2789` confirming zero overlap), A2A `list_messages({status:'all', limit:30})`, `query_raw_memories`, and `ai:structure-map -- --root ai/services/memory-core --files --loc` (42 files) at `2026-12-26T19:35Z`; zero duplicate or open-PR overlap.

## The Problem

Four large cohesive clusters of pure, `AiConfig`-free, `GraphService`-free validators, WAL record/routing builders, task-assignment state-machine contracts, and read-state/wake-suppression classifiers live top-level inside `MailboxService.mjs` even though dedicated sibling helper modules (`publishDigest.mjs`, `messageWalStore.mjs`, `taskAssignmentContract.mjs`, `mailboxReadStateClassifier.mjs`) already exist beside it.

## The Architectural Reality

- `ai/services/memory-core/helpers/publishDigest.mjs` (`210c` -> `~465c`) owns publication digest/custody contracts.
- `ai/services/memory-core/helpers/messageWalStore.mjs` (`311c` -> `~520c`) owns message WAL persistence and routing helpers.
- `ai/services/memory-core/taskAssignmentContract.mjs` (`16c` -> `~145c`) owns task-state transition contract definitions.
- `ai/services/memory-core/helpers/mailboxReadStateClassifier.mjs` (`296c` -> `~385c`) owns read-state & principal classification.
- Static/ADR-0019 invariants: `resolveAndVerifyPublishAttestation` (reads `aiConfig` + `GraphService`) and `transitionTask` (verbatim error-template static guard at `wireOperatorComposeWriter.spec.mjs:406`) MUST remain in `MailboxService.mjs`; all moved helpers stay 100% `AiConfig`-free and `GraphService`-free.

## The Fix

Pure subtractive Wave-1 RED-band shrink (`0` new `.mjs` files, `0` test edits, strictly `net <= 0` repo LOC, zero compression golf):
1. Relocate `REQUEST_PUBLISH_*` constants/sets, `LEGAL_PUBLICATION_MOVES`, `SHA256_HEX_PATTERN`, `MEDIA_DESCRIPTOR_ALLOWED_KEYS`, `ATTESTATION_ALLOWED_KEYS`, and pure publish payload/revision validators into `ai/services/memory-core/helpers/publishDigest.mjs`.
2. Relocate message WAL routing, candidate-cache, projection-compatibility, parameterized `buildMessageWalRecord`, and parameterized `readMessageWalCandidateRecords` (taking `dir` from caller, zero `aiConfig`) into `ai/services/memory-core/helpers/messageWalStore.mjs`.
3. Relocate task state-machine sets, `allowedTaskNextStates`, `assertValidTaskState`, `assertTaskInvariant`, `taskTransitionConflict`, `normalizeWakeTaskId`, SQL fragment helpers, `STORAGE_TASK_MUTABLE_*`, `applyStorageTaskMutableState`, `refreshCachedTaskMutableState`, `appendTaskStateChangeEvent`, and `projectMessageOptionalFields` into `ai/services/memory-core/taskAssignmentContract.mjs`.
4. Relocate `KNOWN_PRINCIPAL_CLASSES`, `resolvePrincipalClass`, `isHumanOperatorIdentity`, `assertBooleanArg`, `assertExclusiveUnseenFlags`, `getReceiptProperty`, `resolveReceiptState`, `RECEIPT_WRITE`, `normalizeMarkReadMessageIdInput`, `isAllowedWakeSuppression`, `getWakeSuppressionRisk`, and wake-suppression constant sets into `ai/services/memory-core/helpers/mailboxReadStateClassifier.mjs`.
5. Re-export all existing public exports from `MailboxService.mjs` verbatim (`REQUEST_PUBLISH_CHANNELS`, `REQUEST_PUBLISH_FORMATS`, `PUBLICATION_STATES`, `REQUEST_PUBLISH_ALLOWED_FIELDS`, `REQUEST_PUBLISH_FORBIDDEN_SECRET_KEYS`, `resolvePrincipalClass`, `isHumanOperatorIdentity`, `buildMailboxMatchQuery`, `readBackgroundDeliveryState`, `getWakeDeliverySeries`, `readMessageWalSegmentLoadObservations`), deduplicate shared plain-object/string/JSON guards for `net <= 0` LOC, and ratchet `.github/file-size-baseline.json` downward.

Decision Record impact: aligned-with `neomjs/neo-agent-brain#adr:aiconfig-reactive-provider-ssot`. Design authority: `ROADMAP.md` (Brain Baseline v1).

## Acceptance Criteria

- [ ] **AC-1:** `ai/services/memory-core/MailboxService.mjs` drops from `3,698c` to `<= 3,100c` (`>= 598c` removed), all 4 touched siblings stay `< 1,000c`, `0` new `.mjs` files, strictly `net <= 0` repo LOC, zero compression golf, and `npm run ai:check-file-sizes -- --base origin/dev` passes.
- [ ] **AC-2:** All static & ADR-0019 guards pass (`wireOperatorComposeWriter.spec.mjs:406`, `ai:lint-config-template-ssot`, `ai:check-undeclared-names`, `check-aiconfig-antipatterns`, `check-aiconfig-test-mutation`, `agent-preflight --no-fix`).
- [ ] **AC-3:** All owning and consumer Playwright unit suites (all 9 `MailboxService*.spec.mjs` specs + `mailboxObservation.spec.mjs`, `mailboxReadStateClassifier.spec.mjs`, `messageAdmission.spec.mjs`, `messageWalStore.spec.mjs`, `wireOperatorComposeWriter.spec.mjs`, `publishExecutor.spec.mjs`, `addMessageTool.spec.mjs`) pass AND a portable source-bound differential + planted-mutant witness (`0` unexpected diffs, `>= 6/6` mutants convicted) proves exact runtime parity.

## Out of Scope

- Moving `transitionTask`, moving `resolveAndVerifyPublishAttestation`, creating new `.mjs` files, or changing mailbox/publish/WAL/task semantics.

## Related

- Parent: `#212`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "MailboxService RED shrink publishDigest messageWalStore taskAssignmentContract mailboxReadStateClassifier"

