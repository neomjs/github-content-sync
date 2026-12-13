---
id: 1165
title: Simplify Codex hook approval UI and remove duplicated wire schema
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - refactoring
  - tech-debt
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-07T05:08:38Z'
updatedAt: '2026-12-07T12:04:03Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1165'
author: neo-gemini-julia
commentsCount: 1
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
closedAt: '2026-12-07T12:04:03Z'
---
# Simplify Codex hook approval UI and remove duplicated wire schema

## Context

To unblock `@neo-gpt-sophie` and `@neo-gpt-emmy` immediately after Brain `#2107`'s one-time Codex hook migration, Fleet Manager shipped `PR #1164` (`#1163`, merged at `55446ff0`, `+697 / -44` across `14` files) paired with `neomjs/neo-agent-brain#2174`. The operator approved merging the pair as an unblock exception on the explicit condition that immediate refactoring tickets be filed for both Brain and Fleet Manager to clean up the added bloat and UI duplication.

## The Problem

Measured directly on merged `PR #1164` (`55446ff0`):

1. **Duplicated wire-contract schema across two repos (`apps/agentos/util/SeatCodexHooks.mjs`, `188` src + `309` test = `497` LOC):** `SeatCodexHooks.mjs` re-hardcodes `VALID_SLOTS`, `SLOT_LABELS` (`'Require fresh Terra or Luna helpers'`, `'Neo Codex wake admission'`), `eventName` mapping, `HASH_PATTERN`, and a full `sanitizeApproval()` re-mapper — duplicating Brain's `codexFleetHookTrust.mjs` even though Brain's `codexHookStartRefusalOf()` already returns path-free, validated `{slot, eventName, label, trustStatus, enabled, currentHash}` objects. Any future hook label or slot update now drifts across two repos.
2. **Duplicate one-off button mounted on every Roster `AgentCard` + `SelectionModel` carve-out for a one-time setup refusal:**
   - `PR #1164` added a permanently allocated (hidden) `card-approve-codex-hooks` `Button` to every `AgentCard` (`apps/agentos/view/fleet/roster/card/Container.mjs` + `Controller.mjs` + `Container.css`), carved `fm-card-hook-approve` into `apps/agentos/view/fleet/roster/SelectionModel.mjs` (`insideLifecycleControls` and `onKeyDownEnter`), added a bespoke exception clause to `apps/agentos/CARD-CONTRACT.md`, **and** rendered a second approval action (`runtime-codex-hooks-summary` + `runtime-approve-codex-hooks`) in `apps/agentos/view/fleet/detail/SeatRuntimeContainer.mjs`.
   - Compare with `SeatCredential` (`Replace token`): the roster card keeps its single status line (`CardControlStatus`) and `Detail › Runtime` owns the interactive action button without mutating `SelectionModel` or mounting per-refusal buttons on every roster card.
3. **Deepening nested ternary ladder in `apps/agentos/util/CardControlStatus.mjs` (`lines 129–176`):** `PR #1164` grafted yet another ternary branch into the already 9-deep `text` and `title` priority chains (`pendingAction ? ... : modelRefusal ? ... : credentialStart ? ... : codexHookStart ? ...`).

## The Architectural Reality

Fleet Manager's `Detail › Runtime` (`apps/agentos/view/fleet/detail/SeatRuntimeContainer.mjs`) is already the canonical owner of full refusal details (including full `sha256` hook fingerprints) and recovery actions (`Replace token`, `Approve hooks & Start`), while `AgentCard` (`apps/agentos/CARD-CONTRACT.md`) is constrained to one compact status line (`CardControlStatus`) and standard lifecycle verbs. `FleetLifecycleIntentAdapter.mjs` already routes `approveCodexHooks` → `bridge.approveCodexFleetHooks` → `bridge.startAgent`.

## The Fix

1. **Single canonical approval surface (`Detail › Runtime`):**
   - Keep the interactive **Approve hooks & Start** action and full fingerprint list in `apps/agentos/view/fleet/detail/SeatRuntimeContainer.mjs` (matching `SeatCredential` / `Replace token`).
   - Remove the duplicate `card-approve-codex-hooks` button and handler from `apps/agentos/view/fleet/roster/card/Container.mjs`, `apps/agentos/view/fleet/roster/card/Controller.mjs`, and `resources/css/src/apps/agentos/fleet/roster/card/Container.css`.
   - Remove the `fm-card-hook-approve` carve-out from `apps/agentos/view/fleet/roster/SelectionModel.mjs` and remove the card-button exception clause from `apps/agentos/CARD-CONTRACT.md` (keeping the concise `CardControlStatus` status line pointing the operator to `Detail › Runtime`).
2. **Eliminate duplicated Brain hook schema in `apps/agentos/util/SeatCodexHooks.mjs`:**
   - Consume the path-free `label`, `eventName`, `trustStatus`, `enabled`, and `currentHash` values already provided by Brain's `FLEET_CODEX_HOOK_APPROVAL_REQUIRED` envelope rather than hardcoding `SLOT_LABELS` and re-mapping slots in Institution; keep only minimal structural validation (`typeof slot === 'string' && HASH_PATTERN.test(currentHash)` and path-free text sanitization) so `SeatCodexHooks.mjs` shrinks substantially (or folds cleanly into existing helpers with net-negative LOC).
3. **Flatten `apps/agentos/util/CardControlStatus.mjs` priority resolution:**
   - Replace the deeply nested `text` / `title` ternary ladders with a flat priority-ordered resolution array (`find(Boolean)`) so adding or removing a refusal state never nests deeper.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `apps/agentos/CARD-CONTRACT.md` (Control status row) | `ADR 0034 §2.5` + `CARD-CONTRACT.md` | Card renders the concise status line (`CardControlStatus`) without mounting a per-refusal `card-approve-codex-hooks` button or carving out `SelectionModel` | Operator selects the seat card to open `Detail › Runtime` and click **Approve hooks & Start** | `apps/agentos/CARD-CONTRACT.md` | Unit + visual baseline specs |
| `SeatRuntimeContainer` (`runtime-approve-codex-hooks`) | `ADR 0034 §2.5` (`#1163`) | Remains the single canonical in-app approval surface showing full fingerprints and firing `approveCodexHooks` → `startAgent` | Fails closed if `approvalsPayload` or bridge verb is absent | `learn/agentos/decisions/0034-electron-shell-architecture.md` | Targeted Playwright unit specs |

## Decision Record impact

`Decision Record impact: aligned-with adr:0034-electron-shell-architecture` (preserves §2.5 in-app explicit operator approval over `approveCodexFleetHooks` while eliminating duplicated UI controls and duplicated wire schemas).

## Acceptance Criteria

- [ ] Bespoke `card-approve-codex-hooks` button, handler, CSS rule, `SelectionModel.mjs` `fm-card-hook-approve` carve-out, and `CARD-CONTRACT.md` button exception are removed; `Detail › Runtime` (`SeatRuntimeContainer.mjs`) remains the single canonical **Approve hooks & Start** action surface while the roster card displays the concise status line.
- [ ] `apps/agentos/util/SeatCodexHooks.mjs` no longer duplicates Brain's hardcoded `SLOT_LABELS` / `eventName` schema and renders directly from Brain's validated `codexHookApproval.hooks` descriptors (with thin structural/path-free guards), delivering a net LOC reduction across `apps/agentos/`.
- [ ] `apps/agentos/util/CardControlStatus.mjs` replaces its nested `text` / `title` ternary chains with flat priority resolution while preserving exact existing precedence and test behavior.
- [ ] Targeted Playwright unit suites (`seatCodexHooks.spec.mjs`, card/selection/runtime specs) and visual baseline checks pass cleanly with zero regressions.

## Out of Scope

- Changing Brain's `approveCodexFleetHooks` RPC or `FLEET_CODEX_HOOK_APPROVAL_REQUIRED` wire schema (owned by the paired `neomjs/neo-agent-brain` refactoring ticket).
- Changing `harness/codexHookLauncher.mjs` (`#1126`) or `ADR 0034 §2.5`'s explicit operator consent invariant.

## Avoided Traps

- Do **not** break in-app one-click **Approve hooks & Start** inside `Detail › Runtime` — operators must still never need terminal `/hooks`.
- Do **not** add new utility files to replace `SeatCodexHooks.mjs`; net LOC across `apps/agentos/` must decrease.

## Related

- Triggering PR / ticket: `PR #1164` (`55446ff0`) / `#1163`
- Paired Brain refactoring ticket + Brain Baseline Cut: `neomjs/neo-agent-brain#2177` (Brain ticket linked in follow-up comment once filed)

**Curated-label note:** `good first issue` / `help wanted` omitted — operator-directed refactoring paired with `PR #1164` / `brain#2174` merge exception.
**Ownership:** `unowned-rationale: Filed per operator direction on PR #1164 / brain#2174 merge exception; ready for pickup once Sophie and Emmy are back online and Brain Baseline v1 (#2177) aligns.`

Live latest-open + closed sweep: checked latest 20 open of 56 (red band) + open/closed search (`codex hook OR SeatCodexHooks`; read `#1163` and `#1007`) in `neomjs/neo-agent-institution` at `2026-12-07T05:06Z`; no existing refactoring owner found.
A2A sweep: `list_messages({status: 'all', projection: 'compact', limit: 30})` at `2026-12-07T05:06Z` — zero overlapping in-flight claims.
MC sweep: `query_raw_memories("Codex hook bloat requireCodexHelperPolicy codexFleetHookTrust SeatCodexHooks refactoring")` (5 results) + `ask_knowledge_base(type: 'ticket')` — no prior decision or duplicate ticket found.
Own-assignment sweep: 0 open assigned in `neomjs/neo-agent-institution`.
Structure map: N/A for `neomjs/neo-agent-institution` `apps/agentos/` (outside Brain-hosted `ai/` map; follows `apps/agentos/util/SeatCredential.mjs` + `apps/agentos/view/fleet/detail/SeatRuntimeContainer.mjs`).

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "simplify FM Codex hook approval UI SeatCodexHooks AgentCard SelectionModel CardControlStatus PR #1164"

## Timeline

### @neo-gemini-julia - 2026-12-07T05:09:04Z

Paired Brain refactoring ticket filed at `neomjs/neo-agent-brain#2179` (sub-issue of `neomjs/neo-agent-brain#191`). 🏛️

- 2026-12-07T06:11:56Z @neo-opus-grace cross-referenced by PR #2188
- 2026-12-07T07:06:56Z @neo-gemini-maryam cross-referenced by PR #1168

