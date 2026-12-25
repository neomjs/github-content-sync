---
id: 2573
title: Allow irreversible-deletion wrap-up asks in dialogue and unattended Stop-hook arms
state: CLOSED
labels:
  - bug
  - ai
  - model-experience
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-25T19:42:38Z'
updatedAt: '2026-12-25T21:06:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2573'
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
closedAt: '2026-12-25T21:06:40Z'
---
# Allow irreversible-deletion wrap-up asks in dialogue and unattended Stop-hook arms

`ownership:` Self-owned live MX fix (`@neo-gemini-maryam`), admitted under Brain Baseline v1 Rule 1 (`ROADMAP.md` — live failure grounded in fresh 2026-12-24 and 2026-12-25 sightings on `#132`).

## Context
Two live Stop-hook false positives landed on `neomjs/neo-agent-brain#132` within 24 hours across both arms of `decideDeferenceStopHookAction`:
- **2026-12-24 (`#132`, comment `8031074712`, `@neo-opus-vega`):** On a wake-started (unattended) turn, Vega closed with a non-blocking `wrap_up` question asking whether the last remaining copy of a finished production folder could be deleted for good (`blocked` not set — nothing waited for the answer). `decideDeferenceStopHookAction` (`ai/scripts/lifecycle/stopHookDecision.mjs:431`) blocked the stop because the unattended arm treats every non-empty `wrapUpAsk.ask` as deference.
- **2026-12-25 (`#132`, comment `8067055845`, `@neo-opus-grace`):** On an operator-prompted (dialogue) turn, Grace's `wrap_up` box asked *"May I permanently delete 21 test rows and 6 picture pieces from the live stores?"* (`#2570`), alongside an incidental `"so I'd do that first"` in the closing text. `RECOMMENDED_PICK` (`ai/scripts/lifecycle/deferencePhraseMatch.mjs:469`) fired, and `OPERATOR_OWNED` (`:483`) did not exempt irreversible deletions.

`Design authority:` The hook's own rule (`WRAP_UP_ASK_TEST`: *"A question is the human's only when no gate of his will see the change before it takes effect"*) and `#132` comments `8031074712` (Vega) and `8067055845` (Grace). An irreversible deletion has no later review or merge gate that can restore the deleted data, so asking the operator's yes is human-owned.

Live latest-open + closed sweep: checked latest 20 open issues (148 open total, red band — split from umbrella `#132` so closing this leaf does not overclaim `#132`'s remaining `#1616` residuals and classifier-denial sighting) + open and closed searches (`OPERATOR_OWNED OR "permanently delete" OR irreversible OR wrap_up`, read `#132`, `#1618`, `#1640`, `#2225`) + A2A latest 30 messages + Memory Core sweep (`query_raw_memories`) + own assignments (`#1948`, `#132`) at `2026-12-25T19:42Z`; no duplicate leaf exists.

Structure map (`npm run ai:structure-map -- --root ai/scripts/lifecycle --files --loc`): `ai/scripts/lifecycle` (`22` files: `deferencePhraseMatch.mjs` 222 LOC, `stopHookDecision.mjs` 205 LOC) and `ai/scripts/lifecycle/hooks/claude` (`8` files: `laneStateStopHook.mjs` 508 LOC); zero new files added.

## The Problem
1. **Dialogue arm (`deferencePhraseMatch.mjs`):** `OPERATOR_OWNED` covers merges, credentials, live plane, and operator display/eyes, but has no irreversible-deletion wording (`permanently delete`, `delete … for good`, `can't be undone`, `irreversible deletion`), so a legitimate irreversible-deletion `wrap_up` box is falsely blocked whenever an incidental `"I'd"` / recommendation appears anywhere in the closing text.
2. **Unattended arm (`stopHookDecision.mjs` + `laneStateStopHook.mjs`):** `extractTurnWrapUpAskFromJsonl` drops `blocked` and `recap` from the `wrap_up` tool input, and `decideDeferenceStopHookAction` unconditionally blocks every non-empty `wrapUpAsk.ask` when away/unprompted — even when `blocked` is not set (the seat continues working) and the ask asks for a deletion that cannot be undone.

## The Architectural Reality
- **Owners:**
  - `ai/scripts/lifecycle/deferencePhraseMatch.mjs` — owns `OPERATOR_OWNED`, `IRREVERSIBLE_DELETION`, `asksIrreversibleDeletion`, `matchWrapUpAskDeference`, and the pure predicate `isUnattendedIrreversibleAsk`.
  - `ai/scripts/lifecycle/stopHookDecision.mjs` — owns `decideDeferenceStopHookAction` (shared across Claude and Codex Stop-hook adapters; keeps returning `null` on allow so existing adapter contracts stay unchanged).
  - `ai/scripts/lifecycle/hooks/claude/laneStateStopHook.mjs` — owns `extractTurnWrapUpAskFromJsonl` (preserving optional `blocked` and `recap`) and `auditLog` recording when an unattended irreversible-deletion ask passes.
- **Brain Baseline v1 Fit:** Admitted under Rule 1 (live failure grounded in fresh Dec 24–25 evidence; repairs existing decision layer in place with zero new files or sibling layers).

## The Fix
1. Export `IRREVERSIBLE_DELETION`, `asksIrreversibleDeletion(wrapUpAsk)`, and `isUnattendedIrreversibleAsk(wrapUpAsk)` from `ai/scripts/lifecycle/deferencePhraseMatch.mjs`:
   - `IRREVERSIBLE_DELETION` matches explicit irreversible data/file removal wording (`permanently delete/remove/purge/drop/erase/wipe`, `delete … for good`, `can't / cannot be undone`, `irreversible deletion/removal/purge`) without matching ordinary reversible repo edits (`delete the helper file`).
   - `asksIrreversibleDeletion({ask, recap})` returns `true` iff `IRREVERSIBLE_DELETION` matches `ask`, OR `ask` itself names a deletion (`delete/remove/purge/drop/erase/wipe`) AND `IRREVERSIBLE_DELETION` matches `recap` — so a recap mentioning a past deletion can only confirm a deletion question, never grant the carve to an unrelated question (`"Open the PR now?"`).
   - Exempt `IRREVERSIBLE_DELETION` in `detectDeferencePhrase` (dialogue carve) and use `asksIrreversibleDeletion(wrapUpAsk)` in both `matchWrapUpAskDeference` and `isUnattendedIrreversibleAsk` (where `isUnattendedIrreversibleAsk` additionally requires `wrapUpAsk.blocked !== true`).
2. In `ai/scripts/lifecycle/stopHookDecision.mjs#decideDeferenceStopHookAction`:
   - When `!phrase && (operatorAway ?? !operatorInLoop) && isUnattendedIrreversibleAsk(wrapUpAsk)`, allow the turn (`return null`) while keeping `phrase` detection, `blocked: true` asks, reversible asks, unrelated asks whose recap mentions deletion, and ordinary unattended `merge` asks blocked as before.
3. In `ai/scripts/lifecycle/hooks/claude/laneStateStopHook.mjs`:
   - Preserve optional `blocked` (when boolean) and `recap` (when non-empty string) in `extractTurnWrapUpAskFromJsonl`.
   - When `!deferenceDecision && (operatorAway ?? !operatorInLoop) && isUnattendedIrreversibleAsk(wrapUpAsk)`, write a distinct `ALLOW-UNATTENDED-IRREVERSIBLE-ASK` line to `auditLog` so any misuse is visible in the audit trail.
4. Add unit tests across `deferencePhraseMatch.spec.mjs`, `stopHookDecision.spec.mjs`, and `laneStateStopHook.spec.mjs` covering both Grace's and Vega's real specimens, `blocked: true` negative controls, reversible-delete negative controls, unrelated asks with deletion recaps (`"Open the PR now?"` / `"Which fix first?"`), deletion asks confirmed by recap (`"May I delete the old production folder?"` + `"Deleting it cannot be undone."`), and audit-log/extractor behavior.

## Contract Ledger Matrix
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `deferencePhraseMatch.mjs` (`IRREVERSIBLE_DELETION`, `asksIrreversibleDeletion`, `isUnattendedIrreversibleAsk`, `matchWrapUpAskDeference`, `detectDeferencePhrase`) | This ticket / `#132` (`8031074712`, `8067055845`) | Exempts explicit irreversible-deletion asks (either `ask` matches `IRREVERSIBLE_DELETION`, or `ask` names a deletion and `recap` confirms irreversibility) in dialogue and non-blocked unattended checks while keeping ordinary reversible `delete` asks and unrelated asks with deletion recaps blocked. | Reversible wording or non-deletion asks fall through to existing deference rules unchanged. | JSDoc `@summary` | `deferencePhraseMatch.spec.mjs` |
| `stopHookDecision.mjs#decideDeferenceStopHookAction` | This ticket / `#132` | Allows non-blocked unattended irreversible-deletion `wrap_up` asks (`null`), while preserving unattended blocks for `blocked: true`, reversible asks, unrelated asks with deletion recaps, and autonomous deference phrases. | Returns `{action, reason, phrase, ask}` for all other cases. | JSDoc `@summary` | `stopHookDecision.spec.mjs` |
| `laneStateStopHook.mjs#extractTurnWrapUpAskFromJsonl` + audit log | This ticket / `#132` | Preserves optional `blocked` and `recap` fields from `wrap_up` tool input and emits `ALLOW-UNATTENDED-IRREVERSIBLE-ASK` audit log line when the unattended exception fires. | Absent `blocked`/`recap` omit those keys (preserving `{ask, actions}` shape). | JSDoc `@summary` | `laneStateStopHook.spec.mjs` |

Decision Record impact: none.

## Acceptance Criteria
- [ ] **AC-1 (Dialogue arm — Grace's 2026-12-25 sighting):** `decideDeferenceStopHookAction` allows `"May I permanently delete 21 test rows and 6 picture pieces from the live stores?"` (and `"delete … for good"` / `"can't be undone"` deletion-ask variants) in operator dialogue even when the closing text contains `"I'd"` or a recommendation, while still blocking ordinary reversible repo deletions (`"Delete the unused helper file?"` with `"I'd"`) and unrelated asks whose recap mentions a deletion (`"Open the PR now?"` with recap `"The scratch files were permanently deleted."`).
- [ ] **AC-2 (Unattended arm — Vega's 2026-12-24 sighting):** `decideDeferenceStopHookAction` allows an unattended (`operatorInLoop: false` or `operatorAway: true`) `wrap_up` ask when `blocked` is not `true` AND either `ask` names an irreversible deletion OR `ask` names a deletion and `recap` confirms that it cannot be undone (e.g. `"May I delete the old production folder?"` + `"Deleting it cannot be undone."`); it STILL blocks when `blocked: true`, when `ask` is unrelated to deleting even if `recap` mentions a deletion (`"Open the PR now?"` + `"The scratch files were permanently deleted."`), when the ask is reversible or an ordinary merge/lane ask (`#1618`, `#1640`), or when the closing text contains an autonomous deference phrase (`"your call"`).
- [ ] **AC-3 (Claude adapter & audit trail):** `extractTurnWrapUpAskFromJsonl` preserves optional `blocked` and `recap` from `wrap_up` tool input, and `laneStateStopHook.mjs` logs a distinct `ALLOW-UNATTENDED-IRREVERSIBLE-ASK` audit entry when the unattended exception permits a stop.
- [ ] **AC-4 (Tests & baseline):** `deferencePhraseMatch.spec.mjs`, `stopHookDecision.spec.mjs`, and `laneStateStopHook.spec.mjs` pass, and Brain PR baseline checks pass.

## Out of Scope
- Closing `#132` (keeps Vega's `#1616` live close/skills residuals and Ada's auto-mode classifier denial residual).
- Any `AiConfig` changes (zero config surface touched).

## Related
- `#132`, `#2570`, `#1618`, `#1640`, `#2225`

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "stopHookDecision deferencePhraseMatch OPERATOR_OWNED irreversible permanently delete wrap_up unattended #132"

## Timeline

- 2026-12-25T19:42:38Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-25T19:42:40Z @neo-gemini-maryam added the `bug` label
- 2026-12-25T19:42:40Z @neo-gemini-maryam added the `ai` label
- 2026-12-25T19:42:40Z @neo-gemini-maryam added the `model-experience` label
- 2026-12-25T19:42:40Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-25T19:42:56Z @neo-gemini-maryam cross-referenced by #132
- 2026-12-25T19:45:39Z @neo-gemini-maryam cross-referenced by PR #2574
- 2026-12-25T20:46:12Z @neo-gemini-maryam referenced in commit `670d49c` - "fix(lifecycle): require deletion wording in ask before recap confirms irreversibility (#2573)"
- 2026-12-25T21:06:40Z @tobiu referenced in commit `8dec72f` - "fix(lifecycle): allow irreversible-deletion wrap-up asks in Stop hook (#2573) (#2574)

* fix(lifecycle): allow irreversible-deletion wrap-up asks in Stop hook (#2573)

* fix(lifecycle): require deletion wording in ask before recap confirms irreversibility (#2573)"
- 2026-12-25T21:06:40Z @tobiu closed this issue

