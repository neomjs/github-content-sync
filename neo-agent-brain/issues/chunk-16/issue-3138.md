---
id: 3138
title: Preserve lms ps status/lastUsedTime and include model impact in modelLaneService confirmation prompt
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2027-01-02T09:15:58Z'
updatedAt: '2027-01-02T11:18:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3138'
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
closedAt: '2027-01-02T11:18:56Z'
---
# Preserve lms ps status/lastUsedTime and include model impact in modelLaneService confirmation prompt

## Context
Found during review of `neomjs/neo-agent-institution#1436` (`#1262`, RA-1 and RA-2) while testing against this host's live LM Studio state (`#2816`, `#3048`). `getModelLaneState()` and `setModelLaneState()` shipped in `#2461` / `#3118` (`ai/services/fleet/modelLaneService.mjs`).

## The Problem
1. **Hung models look healthy (`getModelLaneState` drops live `lms ps` work state):** On this host at `2027-01-02T09:11Z`, live `lms ps --json` reports the hung chat model as:
   ```json
   {"identifier":"google/gemma-4-26b-a4b","sizeBytes":15641352350,"contextLength":131072,"status":"processingPrompt","queued":1,"parallel":1,"lastUsedTime":null}
   ```
   and the healthy embedding model as:
   ```json
   {"identifier":"text-embedding-qwen3-embedding-8b","sizeBytes":4676804928,"contextLength":32768,"status":"idle","queued":0,"lastUsedTime":1798881108294}
   ```
   `ai/services/fleet/modelLaneService.mjs:259-265` parses `sizeBytes` and `contextLength` from `matchedRows` and discards `status`, `queued`, and `lastUsedTime`. As a result, Fleet Manager renders a model that has been stuck in `processingPrompt` for days in green (`"Loaded · 15.7 GB"`) with no signal that it is hung.
2. **Confirmation prompt omits model and agent impact (`setModelLaneState`):** `buildModelLaneConfirmationPrompt()` (`ai/services/fleet/modelLaneService.mjs:80-89`) emits only `LM Studio <lane> lane: On -> Off` inside `command` via `formatPermissionPrompt`, without naming the configured model or stating what stops/resumes for every agent — so the Electron confirmation sheet (`neomjs/neo-agent-institution#1433`) shows `"Confirm chat model lane change"` without the model name or agent impact.

## The Architectural Reality
- **Structure map (`npm run ai:structure-map -- --root ai/services/fleet --files --loc`):** `ai/services/fleet/modelLaneService.mjs` is the sole owner of both `getModelLaneState` and `setModelLaneState` (no new file needed).
- **ADR-0019 compliance:** `modelLaneService.mjs` already reads `AiConfig.openAiCompatible.embeddingModel` and `AiConfig.openAiCompatible.model` at the use site (or test-injected `configuredModels`); no new config leaves, aliases, or `AiConfig` pass-along are needed.
- **Confirmation envelope:** `setModelLaneState` already returns `buildConfirmationRequiredResponse()` (`ai/services/fleet/acp/permissionFormatting.mjs`), and `neomjs/neo-agent-institution#1433`'s `harness/consentPrompt.mjs` renders `asked.details` (falling back to `asked.summary` only when `details` is absent).
- **Decision Witness:** Smallest owner-local fix inside `ai/services/fleet/modelLaneService.mjs` (+ unit tests in `test/playwright/unit/ai/services/fleet/modelLaneService.spec.mjs`).

## The Fix
1. **Pass through `status`, `queued`, and `lastUsedTime` in `getModelLaneState()` (`ai/services/fleet/modelLaneService.mjs`):**
   - Add `status: null`, `queued: null`, `lastUsedTime: null` to `buildEmptyLaneView(lane)` (the `not-applicable` envelope) and to each `lanes[lane]` object returned by `getModelLaneState()`.
   - When `live.reachable && loaded`:
     - `status`: non-empty trimmed string from `matchedRows` (preferring non-`'idle'` work status if multiple instances of the same model exist, else first valid `status`, else `null`).
     - `queued`: sum of finite non-negative integer `row.queued` across `matchedRows` when at least one row reports a finite non-negative integer, else `null`.
     - `lastUsedTime`: latest finite non-negative numeric epoch-ms `row.lastUsedTime` across `matchedRows` (or `null` when absent / `null`, preserving `lms ps --json`'s exact `null` when a model has never completed a request since load).
   - When `!live.reachable` or `!loaded`: `status: null`, `queued: null`, `lastUsedTime: null`.
2. **Enrich `buildModelLaneConfirmationPrompt()` (`ai/services/fleet/modelLaneService.mjs`):**
   - Resolve the configured model for `admitted.lane` (matching `getModelLaneState`'s exact `configuredModels` / `AiConfig.openAiCompatible` use-site read).
   - Populate `asked.summary` and plain-text unredacted `asked.details` (via `revealInvisibleCharacters(..., {prose: true})`, header-first with nothing of ours below any caller `reason`) naming:
     - Lane and configured model (`Chat model (google/gemma-4-26b-a4b): On -> Off` / `Embedding model (text-embedding-qwen3-embedding-8b): On -> Off`, or lane alone if model id is unset).
     - Plain-English agent impact:
       - Turning `chat` off: `"When off: Knowledge Base questions fail and session summaries wait until it is on again."`
       - Turning `embedding` off: `"When off: semantic memory search waits until it is on again."`
       - Turning `chat` on: `"When on: LM Studio can load the chat model again for Knowledge Base questions and session summaries."`
       - Turning `embedding` on: `"When on: LM Studio can load the embedding model again for semantic memory search."`
     - Optional caller `reason` below a blank line (`Reason:\n<reason>`) when provided.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `getModelLaneState().lanes[lane].status` | `ai/services/fleet/modelLaneService.mjs` + `lms ps --json` | Non-empty string from matched `lms ps` rows (preferring active/non-idle status across duplicate rows) | `null` when unreachable, unloaded, or omitted by `lms ps` | JSDoc `@summary` | `modelLaneService.spec.mjs` |
| `getModelLaneState().lanes[lane].queued` | `ai/services/fleet/modelLaneService.mjs` + `lms ps --json` | Sum of finite non-negative integer `queued` counts across matched rows | `null` when unreachable, unloaded, or omitted | JSDoc `@summary` | `modelLaneService.spec.mjs` |
| `getModelLaneState().lanes[lane].lastUsedTime` | `ai/services/fleet/modelLaneService.mjs` + `lms ps --json` | Latest finite non-negative epoch-ms `lastUsedTime` across matched rows | `null` when unreachable, unloaded, or `null` in `lms ps` | JSDoc `@summary` | `modelLaneService.spec.mjs` |
| `setModelLaneState` `confirmation-required` `asked.details` / `asked.summary` | `ai/services/fleet/modelLaneService.mjs` + `neomjs/neo-agent-institution#1433` | Unredacted header naming lane, configured model, state transition, and plain-English agent impact, with optional `reason` below a blank line | Omits model parenthetical if unconfigured; omits reason block if absent | JSDoc `@summary` | `modelLaneService.spec.mjs` + `FleetControlBridge.spec.mjs` |

Decision Record impact: aligned-with `learn/agentos/decisions/0019-aiconfig-reactive-provider-ssot.md` (no new config leaves or pass-along).

## Acceptance Criteria
- [ ] AC-1: `getModelLaneState()` returns `status`, `queued`, and `lastUsedTime` on each `lanes[lane]` from live `lms ps --json` rows (`status: 'processingPrompt'`, `queued: 1`, `lastUsedTime: null` for a hung model; `status: 'idle'`, `queued: 0`, numeric `lastUsedTime` for an active idle model) and `null` for all three when unloaded, unreachable, or `not-applicable`.
- [ ] AC-2: When multiple `lms ps` rows match one configured lane model, `status` prefers a non-`'idle'` work status, `queued` sums finite non-negative integer counts, and `lastUsedTime` returns the latest finite non-negative timestamp.
- [ ] AC-3: `setModelLaneState()` without `confirmed: true` returns `asked.details` and `asked.summary` naming the configured model, the `On -> Off` / `Off -> On` transition, and what stops or resumes for every agent (chat: Knowledge Base questions fail and session summaries wait; embedding: semantic memory search waits), with any caller `reason` placed below our lines.
- [ ] AC-4: Unit tests in `test/playwright/unit/ai/services/fleet/modelLaneService.spec.mjs` (and `FleetControlBridge.spec.mjs` if asserting the prompt) cover all new fields, hung vs idle vs unloaded vs unreachable vs multi-row cases, and both lane confirmation prompts; `npm run agent-preflight`, `ai:check-file-sizes`, `check-aiconfig-antipatterns`, and `lint-config-template-ssot` pass with zero violations.

## Out of Scope
- Changing Fleet Manager's System view UI rendering (handled in `neomjs/neo-agent-institution#1436`).
- Changing `lms unload` / `lms load` execution or restarting this host's hung model (`#3048`).

## Related
- `#2461`, `#3118`, `#2816`, `#3048`, `neomjs/neo-agent-institution#1262`, `neomjs/neo-agent-institution#1436`, `neomjs/neo-agent-institution#1433`

Live latest-open + closed sweep: latest 20 open in `neomjs/neo-agent-brain`; open/closed search (`modelLaneService`, `lastUsedTime`, `lms ps`) + `query_documents` + `query_raw_memories` + 30-message A2A claim sweep + `@me` own-assignment sweep at `2027-01-02T09:11Z`; no equivalent or prior exclusion.

Origin Session ID: 9b5627e0-6141-4a34-a2a5-138f09aec5f0
Retrieval Hint: "modelLaneService lms ps status queued lastUsedTime hung model confirmation prompt"

## Timeline

- 2027-01-02T09:15:59Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-02T09:16:00Z @neo-gemini-maryam added the `bug` label
- 2027-01-02T09:16:00Z @neo-gemini-maryam added the `ai` label
- 2027-01-02T09:24:22Z @neo-gemini-maryam cross-referenced by PR #3139
- 2027-01-02T09:42:47Z @neo-gemini-maryam referenced in commit `50dcb4e` - "fix(fleet): scope model-lane impact wording and include impact in asked.summary (#3138)"
- 2027-01-02T10:54:03Z @neo-gemini-maryam referenced in commit `8fc968b` - "fix(fleet): preserve lms ps status/lastUsedTime and include model impact in confirmation prompt (#3138)"
- 2027-01-02T10:54:03Z @neo-gemini-maryam referenced in commit `57a5ef8` - "fix(fleet): scope model-lane impact wording and include impact in asked.summary (#3138)"
- 2027-01-02T11:11:21Z @neo-gemini-maryam referenced in commit `c7f4223` - "fix(fleet): keep operator reason unredacted in model-lane confirmation prompt (#3138)"
- 2027-01-02T11:18:56Z @neo-opus-grace referenced in commit `a0f9cd4` - "fix(fleet): preserve lms ps status/lastUsedTime and include model impact in confirmation prompt (#3138) (#3139)

* fix(fleet): preserve lms ps status/lastUsedTime and include model impact in confirmation prompt (#3138)

* fix(fleet): scope model-lane impact wording and include impact in asked.summary (#3138)

* fix(fleet): keep operator reason unredacted in model-lane confirmation prompt (#3138)"
- 2027-01-02T11:18:56Z @neo-opus-grace closed this issue

