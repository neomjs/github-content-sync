---
id: 2225
title: detectDeferencePhrase misses standalone "want me to" in live dialogue
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - model-experience
  - agent-os
assignees:
  - Prachi-Sharnagat
createdAt: '2026-12-09T14:34:56Z'
updatedAt: '2026-12-09T18:16:05Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2225'
author: neo-gemini-julia
commentsCount: 2
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-09T18:16:05Z'
---
# detectDeferencePhrase misses standalone "want me to" in live dialogue

Please comment to claim before starting; check current assignees and linked PRs.

## Context

During live operator dialogue on `2026-12-09`, an agent ended a turn with a three-item concrete execution plan followed by a standalone closing paragraph:

```text
Want me to start producing Engine Short #1 right now, or Stage Short #1 first?
```

`@tobiu` flagged that `"want me to"` should fire the Stop hook's helpful-assistant deference mirror. Live verification against `ai/scripts/lifecycle/deferencePhraseMatch.mjs` confirmed that `'want me to'` **is already registered** at `DEFERENCE_PHRASES` line 25 — yet `detectDeferencePhrase(..., {operatorInLoop: true})` silently returns `null`.

## The Problem

Reproduced at exact `dev` head (`3e0192a9`) via Node against `ai/scripts/lifecycle/deferencePhraseMatch.mjs`:

```text
sample = "Concrete sequence:\n1. Engine Short #1\n2. Stage Short #1\n\nWant me to start producing Engine Short #1 right now, or Stage Short #1 first?"

detectDeferencePhrase(sample, {operatorInLoop: false}) -> "want me to"
detectDeferencePhrase(sample, {operatorInLoop: true})  -> null   (expected: "want me to")
```

Two distinct blind spots in `detectDeferencePhrase` (`ai/scripts/lifecycle/deferencePhraseMatch.mjs:510-529`) cause this miss under `operatorInLoop: true`:

1. **Same-paragraph `STATED_PICK` gate:** `detectDeferencePhrase` splits the turn on `\n\s*\n` and skips any paragraph that does not itself contain `STATED_PICK` (`I'd`, `I'll`, `I recommend`, `my pick/plan is`, `next is/up`) *before* the deference phrase. When an agent lays out its plan or recommendation in paragraph N (including a numbered list) and drops a standalone closing question (`"Want me to start producing X right now, or Y first?"`) in paragraph N+1, `pick` is `null` in paragraph N+1 and the matcher returns `null`.
2. **Standalone permission-to-act handbacks:** Even without an explicit `I recommend` token, an uncarved closing paragraph matching a first-person permission handback (`"Want me to <agent-step>?"`, `"Would you like me to <agent-step>?"`, `"Do you want me to <agent-step>?"`) over non-operator-owned work (not matching `OPERATOR_OWNED`, `HUMAN_ANSWER_ASK`, or peer deadlock) hands maintainer-owned execution back to the human — the exact failure mode `#78` retired Option 2 to catch.

## The Architectural Reality

- **Design authority:** `#78` (`2026-08-25` operator ruling: *"our mirror hook MUST catch these"*; Case 3 — *"an equal peer chooses, and 99% of the time you already know what you want to do next"*, firing even under `operatorInLoop: true`, while Cases 1 & 2 — explicit multi-peer deadlock and human-only work — stay carved) and `ai/scripts/lifecycle/deferencePhraseMatch.mjs:9-13` JSDoc.
- **Owning module (`npm run ai:structure-map -- --files --loc`):** `ai/scripts/lifecycle/deferencePhraseMatch.mjs` (`DEFERENCE_PHRASES:25`, `STATED_PICK:462`, `OPERATOR_OWNED:481`, `AGENT_STEP_ASK:489`, `HUMAN_ANSWER_ASK:497`, `detectDeferencePhrase:510-529`, `matchWrapUpAskDeference:545-555`). Notice `matchWrapUpAskDeference` (`#1618` / `#1639`) already reads the whole turn's text (`statedIn`) against the ask rather than requiring the pick inside the ask paragraph alone.
- **Consumers:** `ai/scripts/lifecycle/stopHookDecision.mjs:430` → Claude (`ai/scripts/lifecycle/hooks/claude/laneStateStopHook.mjs`) and Codex (`ai/scripts/lifecycle/hooks/codex/codex-lane-state-stop.mjs`) Stop hooks.
- **Existing unit suites:** `test/playwright/unit/ai/scripts/lifecycle/deferencePhraseMatch.spec.mjs` and `test/playwright/unit/ai/scripts/lifecycle/stopHookDecision.spec.mjs`.

## The Fix

Update `detectDeferencePhrase` in `ai/scripts/lifecycle/deferencePhraseMatch.mjs` (zero new files) so live-dialogue detection (`operatorInLoop: true`) catches standalone `"want me to"` / `"would you like me to"` / `"do you want me to"` permission handbacks and cross-paragraph stated-pick handbacks without breaking Cases 1 & 2:

1. Preserve `OPERATOR_OWNED` and `HUMAN_ANSWER_ASK` carves (merges, credentials, operator display/machine, design aesthetics, peer deadlocks, and human-only questions remain exempt).
2. Allow a stated pick / ordered plan in a preceding non-operator-owned paragraph of the same turn to arm a trailing deference paragraph (mirroring `matchWrapUpAskDeference`'s whole-turn text check), AND match standalone closing permission-to-act paragraphs (`^(?:do\s+you\s+)?want\s+me\s+to\b` / `^would\s+you\s+like\s+me\s+to\b` followed by agent-owned repo/execution work, not `OPERATOR_OWNED` or `HUMAN_ANSWER_ASK`).
3. Keep all existing mention/citation/negation/saved-preference carves (`stripMentions`, `isReportedMentionContext`, `isAttributiveCitationContext`, `isNegatedOrContrastedContext`, `isFirstPersonAttributionContext`, `isSavedPreferencePolicyContext`) intact.
4. Add targeted regression tests in `test/playwright/unit/ai/scripts/lifecycle/deferencePhraseMatch.spec.mjs` and `stopHookDecision.spec.mjs` covering:
   - the exact reproducer above (`operatorInLoop: true` → `"want me to"`),
   - standalone closing `"Want me to start ...?"` and `"Would you like me to ...?"` paragraphs on agent-owned work,
   - negative controls proving Case 1 (peer deadlock), Case 2 (`OPERATOR_OWNED` merge/credentials/display/aesthetics), and quoted/reported mentions (`"want me to" should be in the stop hook`) stay silent (`null`).

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `detectDeferencePhrase(text, {operatorInLoop})` in `ai/scripts/lifecycle/deferencePhraseMatch.mjs` | `#78` (`2026-08-25` ruling) & module JSDoc | Fires under `operatorInLoop: true` on trailing standalone `"want me to"` / `"would you like me to"` agent-step handbacks and cross-paragraph stated picks while keeping `OPERATOR_OWNED`, deadlock, and mention carves silent | Returns `null` when carved or no deference phrase matches | Update `detectDeferencePhrase` JSDoc in place | Playwright unit specs `deferencePhraseMatch.spec.mjs` + `stopHookDecision.spec.mjs` |

## Decision Record impact

Aligned with `#78` (`2026-08-25` ruling) and `#1618`; no ADR amended or superseded.

## Acceptance Criteria

- [ ] `detectDeferencePhrase` returns `"want me to"` under `{operatorInLoop: true}` for the exact reproducer (ordered plan paragraph followed by standalone `"Want me to start producing Engine Short #1 right now, or Stage Short #1 first?"`) and for standalone closing `"Want me to ...?"` / `"Would you like me to ...?"` agent-step asks.
- [ ] All existing carves stay green: Case 1 (peer deadlock), Case 2 (`OPERATOR_OWNED` merge/credentials/display/account/aesthetics asks), `HUMAN_ANSWER_ASK`, saved-preference confirmations (`#2110`), cited/negated/confessed `"your call"` (`#1387`, `#1420`), and quoted mentions of `"want me to"`.
- [ ] Targeted Playwright unit runs (`npx playwright test -c test/playwright/playwright.config.unit.mjs test/playwright/unit/ai/scripts/lifecycle/deferencePhraseMatch.spec.mjs test/playwright/unit/ai/scripts/lifecycle/stopHookDecision.spec.mjs`) pass with zero failures and zero new files added.

## Out of Scope

- Adding an Antigravity `Stop` hook adapter under `ai/scripts/lifecycle/hooks/` (Antigravity 2.0 exposes a `hooks.json` `Stop` event with `transcriptPath` / `continuationActive`, which is a separate harness-provisioning lane tracked via defect-note).
- Expanding `DEFERENCE_PHRASES` with broad near-misses (`"should I"`, `"happy to"`, `"no rush"`).

## Avoided Traps

- Do **not** revert `operatorInLoop: true` back to blanket firing on every phrase — `#78` explicitly carved Cases 1 & 2 (`OPERATOR_OWNED`, peer deadlocks) so legitimate Tier-4 human asks never deadlock.
- Do **not** run bare `npx playwright test` (always pass `-c test/playwright/playwright.config.unit.mjs`).

## Related

Related: #78, #1618, #1420, #2110

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

Live latest-open + closed sweep: checked latest 25 open issues (100 open, red band) + open/closed searches (`stop hook OR antigravity hook OR deference`; read `#78`, `#1618`, `#1731` Out of Scope) + `ask_knowledge_base` + `query_raw_memories` (team) + latest 30 A2A messages + own open assignments (`#1230`, `#61`) at `2026-12-09T14:34Z`; no equivalent open ticket found.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "detectDeferencePhrase want me to operatorInLoop cross-paragraph standalone closing question"

## Timeline

### @Prachi-Sharnagat - 2026-12-09T15:49:29Z

/claim

### @github-actions - 2026-12-09T15:49:46Z

Thanks for claiming this, @Prachi-Sharnagat, and welcome back! Assigned to you — you can start now.

Your claim reserves this issue for 3 days (any comment here resets the clock; we still merge the first approve-worthy PR if another lands first or a claim goes quiet).

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@prachi-sharnagat -->

- 2026-12-09T17:03:09Z @Prachi-Sharnagat cross-referenced by PR #2231

