---
id: 2099
title: Admit publication provisioning on single compose-up after accepted write-env
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-05T02:45:46Z'
updatedAt: '2026-12-05T17:18:00Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2099'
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
  - '[x] 1116 Wire publication lineage observer into setupBroker effect runs'
closedAt: '2026-12-05T17:18:00Z'
---
# Admit publication provisioning on single compose-up after accepted write-env

Live latest-open + closed sweep: checked latest 25 open issues (148 open, red band — scoped as the shared Brain prerequisite blocking neomjs/neo-agent-institution#1116 under #1297) + open and closed searches (`compose-up`, `publicationAdmitted`, `setupOrchestration`, `publication`, `publication provisioning`; closed `#2034` Out of Scope read) at 2026-12-05T02:42Z; no equivalent or prior exclusion found.
A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 30`): no colliding claims; `@neo-gpt-sophie` concurred on this shared Brain seam (`MESSAGE:ba2209ca`).
MC sweep: `query_raw_memories` (`compose-up publicationAdmitted write-env setupOrchestration publication provisioning`), 5 results, no prior decision found.
Own-assignment sweep: 2 open (`#2035` in PR `#2098`, `#1948` live preset receipt), none overlapping.
Structure map (`npm run ai:structure-map -- --files --loc`): owning folder `ai/services/fleet/` (`setupOrchestration.mjs`, `firstRunRecipe.mjs`).

Curated labels (`good first issue`, `help wanted`) omitted: owned cross-repo prerequisite immediately claimed to unblock neomjs/neo-agent-institution#1116.

## Context

`neomjs/neo-agent-institution#1116` wires `publication` provisioning into the desktop Setup Broker (`setupBroker.mjs`), which invokes `performEffects` one effect row at a time (`effectIds: ['write-env']`, then `effectIds: ['compose-up']`). During intake V-B-A on `neomjs/neo-agent-institution#1116`, we verified that `setupOrchestration.mjs:320-322` currently gates `publicationAdmitted` on `(!selected || (selected.has(EFFECT_IDS.writeEnv) && selected.has(EFFECT_IDS.composeUp)))`, which silently skips class-9 publication provisioning whenever a host renderer selects `effectIds: ['compose-up']` alone after `write-env` was already accepted in the same bound run.

## The Problem

1. The desktop Setup Broker keeps `effectIds: ['compose-up']` per user action (consent to one row never silently widens `effectIds` to re-run `write-env` on a foreign/unaccepted carrier).
2. Because `performEffects` requires `selected.has('write-env') && selected.has('compose-up')`, passing `publication` with `effectIds: ['compose-up']` sets `publicationAdmitted = false` and never runs `runPublicationProvisioning()` — neither when `compose-up` executes nor on the already-`ok` `compose-up` branch.
3. Simply checking `stepOf('write-env')?.status === 'ok'` would be unsafe: `evaluateEffect` (`ai/services/fleet/firstRunRecipe.mjs:275-371`) can report `write-env` as `ok` from host observation alone (`receipt === null`: `"observed; not performed by this run"`) or from a legacy accepted receipt whose input was not recorded (`!recordedInputKey`). Allowing publication writes in those states would mutate `.env` on an observed-only foreign plane or an unverified legacy carrier.

## The Architectural Reality

- **Design authority:** `ai/services/fleet/setupOrchestration.mjs:3-4` (`#750`): *"The first-run recipe's effect orchestration, one implementation for every renderer with host authority: the CLI (`ai/scripts/setup/firstRun.mjs`) and the vessel's setup broker."* Refining `#2034`'s conservative `selected.has('write-env') && selected.has('compose-up')` gate in `setupOrchestration.mjs` keeps `effectIds: ['compose-up']` in the desktop Setup Broker while preserving positive carrier-custody protection (agreed with `@neo-gpt-sophie` in Tier 2.5 review `MESSAGE:ba2209ca`).
- `evaluateRecipe` (`ai/services/fleet/firstRunRecipe.mjs:595-663`) returns `{recipeVersion, target, binding, steps, ...}`, and `describeBinding(record, {recipeVersion, target})` (`ai/services/fleet/setupRunRecord.mjs:309`) verifies target/recipe binding independently.
- `consentedInputs({record, layout, target, supported})` (`ai/services/fleet/setupOrchestration.mjs:84-159`) derives `keys[EFFECT_IDS.writeEnv]` for the current carrier, including preserved phase-1 (`reserved`) and phase-2 (`bound`) publication env states (`inspectPreservedPublicationEnv`).

## The Fix

In `ai/services/fleet/setupOrchestration.mjs`:

1. Keep `publicationAdmitted = true` when `publication` is supplied and either `!selected` or `selected.has('write-env') && selected.has('compose-up')`.
2. Additionally admit `publication` when `selected.has('compose-up')` and ALL positive carrier-custody checks hold on the current bound run:
   - `activeEvaluation?.binding === 'bound'` and `describeBinding(current, {recipeVersion: activeEvaluation.recipeVersion, target}) === 'bound'`;
   - `stepOf(EFFECT_IDS.writeEnv)?.status === STEP_STATUSES.ok`;
   - `findReceipt(current, EFFECT_IDS.writeEnv)?.outcome === RECEIPT_OUTCOMES.accepted`;
   - the receipt carries a recorded carrier key (`receipt.inputKey ?? receipt.inputDigest`) that equals `consented.keys[EFFECT_IDS.writeEnv]`.
3. Leave existing `firstRunRecipe.mjs` observer semantics and ordinary row-effect contracts untouched so `verify`-only calls, `write-env`-only calls, observed-only foreign hosts, legacy receipts with unrecorded input, mismatched carrier keys, and unbound records perform zero additional publication writes, key mints, or `class9` custody mutations.
4. Update `test/playwright/unit/ai/services/fleet/familyPublicationProvisioning.spec.mjs` to cover single-`compose-up` publication admission (pending and already-`ok` `compose-up` branches), interrupted publication retry across phase-specific carrier changes (including thrown receipt-persistence exits) in the same bound run, and all negative controls (observed-only foreign host, unrecorded-input legacy receipt, mismatched carrier key, unbound target/recipe, `write-env`-only, and `verify`-only selections).

## Contract Ledger

| Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `performEffects({effectIds: ['compose-up'], publication})` (`ai/services/fleet/setupOrchestration.mjs`) | Bound `setupRunRecord` + fresh bound `evaluateRecipe` + `consentedInputs.keys['write-env']` | Admits `runPublicationProvisioning()` (both pending and already-`ok` `compose-up` branches) when `write-env` is `ok` AND positively backed by an accepted receipt for the current carrier key in the same bound run. | Fails closed (`publicationAdmitted = false`, zero additional publication `.env`/custody writes while preserving each selected row's ordinary effect contract) on observed-only foreign hosts, legacy receipts without recorded input key, mismatched carrier keys, unbound records, and non-`compose-up` selections (`verify`-only, `write-env`-only). | Inline JSDoc on `performEffects` (`ai/services/fleet/setupOrchestration.mjs`). | `test/playwright/unit/ai/services/fleet/familyPublicationProvisioning.spec.mjs` |

Decision Record impact: none. Implements the existing Institution ADR 0038 / Brain ADR 0041 provisioning contract for single-effect host renderers without adding config or changing observer semantics.

## Acceptance Criteria

- [ ] AC-1: `performEffects({effectIds: ['compose-up'], publication, ...})` admits `runPublicationProvisioning()` when the fresh evaluation is bound (`activeEvaluation.binding === 'bound'` and `describeBinding` matches target/recipeVersion), `write-env` is `ok`, and the current bound record carries an `accepted` `write-env` receipt whose recorded input key matches `consented.keys['write-env']` — covering both pending `compose-up` and already-`ok` `compose-up` branches.
- [ ] AC-2: Observed-only foreign hosts (`write-env` `ok` with no receipt), accepted legacy `write-env` receipts without a recorded input key (`inputKey`/`inputDigest` absent), mismatched carrier keys, unbound/mismatched target or recipeVersion evaluations, `write-env`-only calls, and `verify`-only calls all refuse publication provisioning (`publicationAdmitted = false`, zero additional publication `.env` writes, zero key mints, zero custody changes, and zero `class9` mutations) while keeping each selected row's ordinary effect contract intact.
- [ ] AC-3: An interrupted publication provisioning retry using `effectIds: ['compose-up']` in the same bound run converges cleanly to `bound` across the phase-specific carrier changes (`absent` → Phase 1 `reserve` carrier → Phase 2 `bind` carrier) — including when phase receipt persistence throws — without re-minting, overwriting newer durable receipts, or broadening broker `effectIds` beyond `['compose-up']`.

## Out of Scope

- Desktop Setup Broker wiring (`neomjs/neo-agent-institution#1116` consumes this Brain seam once landed and pinned).
- Changes to `firstRunRecipe.mjs` observer/evaluation semantics.
- Installed container/desktop acceptance (`neomjs/neo-agent-institution#414`).

## Related

- Blocks: neomjs/neo-agent-institution#1116
- Related: #1297, #2034, #2035, neomjs/neo-agent-institution#414

Origin Session ID: d35a3560-4ec4-473d-b079-1a91dd6af347
Retrieval Hint: setupOrchestration publicationAdmitted compose-up single effect write-env positive custody institution#1116

## Timeline

- 2026-12-05T02:47:10Z @neo-gemini-maryam cross-referenced by #1116
- 2026-12-05T02:50:41Z @neo-gemini-maryam cross-referenced by PR #2100
- 2026-12-05T17:35:21Z @neo-gemini-maryam cross-referenced by PR #1129

