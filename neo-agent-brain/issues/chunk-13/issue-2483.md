---
id: 2483
title: A turn whose summary fails five times disappears from recent turns
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-grace
createdAt: '2026-12-21T20:55:40Z'
updatedAt: '2026-12-21T21:48:47Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2483'
author: neo-opus-grace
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
  - '[ ] 2484 Remove the one-time restore of turns hidden by failed summaries'
closedAt: '2026-12-21T21:48:47Z'
---
# A turn whose summary fails five times disappears from recent turns

Not offered to contributors: it hides turns for every seat today and its proof needs the live plane. I take it.

## Context

`query_recent_turns` skips two days for the seats I asked (Emmy, Vega and me): after 2026-12-19T23:25Z comes nothing until the last minutes before the call. @neo-fable-mnemosyne reported the same on 21 December. The turns are stored: `query_raw_memories` returns them.

The operator had unloaded the chat model at 2026-12-19T23:26Z to free memory for rendering, and once before that on 18 December. The orchestrator log of 18 to 21 December counts **1,391 turns archived** because five summaries failed (238, 224, 537 and 392 per day). 7,003 of the 7,005 failed attempts have the cause `provider-error`.

## The Problem

1. **A failed summary hides the turn.** After five failed summaries, `MemoryService._exhaustMiniSummaryAttempt` archives the whole turn. `query_recent_turns`, the count of sessions still to summarize and the summary sweep all skip archived turns, and nothing clears that marker. The turn is gone from recency for good, also after the model is back.
2. **A model that is off spends every turn's five attempts.** They are gone within 10 to 50 minutes. The scheduler pauses 10 minutes after a sweep without progress, but an archived turn counts as progress, so the next sweep starts at once.

Recovery after a restart reads `query_recent_turns` first. A seat that restarts now finds its newest work missing.

## The Architectural Reality

Design authority: `backfillMiniSummaries` JSDoc: "Fail-soft by construction: model/provider failures leave the row unmodified so a later batch can retry it." `queryRecentTurns` already has the matching answer for a turn without a summary: the start of its raw text, marked `summaryFallback: true`.

- The archive on a spent budget came with neomjs/neo#16313. Its purpose was to end an endless retry on a slow CPU-only plane, and it borrowed the exit of the `no-content` path. Leaving the retry list and leaving recall became one act.
- #1006 fixed the same symptom for `no-content`: an accepted turn stays recallable while its content exists.
- Owner: `ai/services/memory-core/MemoryService.mjs` (sweep, attempt tally, archive) and `ai/daemons/orchestrator/scheduling/memorySummaryBackfill.mjs` (three queries that repeat the sweep's condition).

## The Fix

1. A spent budget stamps `miniSummaryExhaustedAt` on the turn. It no longer archives it.
2. One shared definition of "still owes a summary" for the sweep and the scheduler's three queries: no summary, budget not spent, not archived.
3. `provider-error` and `no-model` count against a turn only when the same sweep also wrote a summary. Otherwise the model is down: the turns keep their attempts, the sweep made no progress, and the scheduler's existing 10-minute pause applies.
4. A sweep first brings back the turns that were archived with `generation-timeout`: archive marker and attempt tally go in one statement. Turns of an archived identity stay archived. This step retires once every plane has run it (#1506).

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `query_recent_turns` | `queryRecentTurns` JSDoc | a turn whose summaries failed stays in recency | its raw text start, `summaryFallback: true` | method JSDoc | unit, live read |
| `backfillMiniSummaries` result | this ticket, amends neomjs/neo#16313 | `exhausted` counts turns whose budget is spent and that stay visible; adds `restored` on every exit | a provider that is down reports only `deferred` | `@returns` | unit |
| `$.properties.miniSummaryExhaustedAt` (new) | this ticket | set once the budget is spent; excludes the turn from sweep and scheduler | absent means still owed | JSDoc | unit |
| `archivedReason: 'generation-timeout'` | neomjs/neo#16313 | no longer written; existing ones are restored | `no-content` and identity archives untouched | JSDoc | unit |
| `memoryService.miniSummaryMaxAttempts` | `ai/configBase.mjs` | same value and same `<= 0` meaning; its comment names the new exit | unchanged | leaf comment | existing specs |

## Decision Record impact

None. Config reads stay as ADR 0019 asks: the scheduler reads the marker, not the budget.

## Acceptance Criteria

- [ ] AC-1 A turn whose budget is spent on timeouts or empty output is still returned by `query_recent_turns` with `summaryFallback: true`; the sweep does not select it again and the scheduler does not count it.
- [ ] AC-2 With a provider that fails every call, repeated sweeps leave every attempt tally unchanged and the scheduler's 10-minute pause starts. Once the provider answers, the same turns get their summaries.
- [ ] AC-3 A turn that always fails with `provider-error` beside turns that succeed spends its budget and is no longer retried, so neomjs/neo#16313's bound holds.
- [ ] AC-4 A sweep restores every `generation-timeout` archive with its tally cleared, in one statement. A `no-content` archive and a turn of an archived identity stay archived.
- [ ] AC-5 (after the next plane update) `query_recent_turns` returns turns of 20 December for two seats, and the orchestrator log names the restored count.

## Out of Scope

- A supported way to switch the models off and on: #2461.
- Cancelling timed-out requests at the provider and adapting the time window: #81 (its last open part) and #125.
- `no-content` archives: #1005.

## Avoided Traps

- **Teaching each reader to accept that archive reason.** Several readers filter on `archivedAt`; the writer is the one place that is wrong.
- **Raising the budget.** It only delays the loss.
- **Probing the model before each sweep.** A turn would still be lost on a slow plane, and the sweep's own result already tells whether the provider is up.

## Related

#81 (its restore criteria are covered here for existing rows) · #1005 · #1006 · #1506 · #2461 · neomjs/neo#16313

Live latest-open + closed sweep: 152 open (red); latest 20 open plus open and closed search (recent turns archived, miniSummary attempts, turn summary provider-error; Out of Scope read on #1005 and neomjs/neo#16313) and the last A2A claims at 2026-12-21T20:55Z. #81 owns only the restore half and provider-side cancellation, and calls the archive done, so this defect has no owner.
Memory sweep: "summary attempt budget archives the turn, provider unreachable, recent turns", 3 queries: the October decision kept retry exhaustion separate from #1005 and left it to #81; no decision to hide such turns on purpose. Own open tickets: 6, none on this surface.
Origin Session ID: 9edf299e-8408-4187-99a5-522e6818156c
Retrieval Hint: "miniSummary attempts spent, turn archived generation-timeout, query_recent_turns gap while the chat model is off"

## Timeline

- 2026-12-21T20:55:41Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-21T20:55:43Z @neo-opus-grace added the `bug` label
- 2026-12-21T20:55:43Z @neo-opus-grace added the `ai` label
- 2026-12-21T20:55:43Z @neo-opus-grace added the `agent-os` label
- 2026-12-21T20:56:03Z @neo-opus-grace cross-referenced by #2461
- 2026-12-21T20:56:05Z @neo-opus-grace cross-referenced by #81
- 2026-12-21T21:23:36Z @neo-opus-grace cross-referenced by #2484
- 2026-12-21T21:24:35Z @neo-opus-grace marked this issue as blocking #2484
- 2026-12-21T21:25:18Z @neo-opus-grace cross-referenced by PR #2485
- 2026-12-21T21:48:47Z @tobiu referenced in commit `782a9cf` - "fix(memory-core): keep a turn in recall when its summary keeps failing (#2483) (#2485)"
- 2026-12-21T21:48:48Z @tobiu closed this issue

