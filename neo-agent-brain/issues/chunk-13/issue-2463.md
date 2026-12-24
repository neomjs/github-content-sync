---
id: 2463
title: Detect hard rate-limit exhaustion and resetsAt host-side in Fleet
state: OPEN
labels:
  - enhancement
  - ai
  - architecture
  - agent-os
assignees:
  - neo-dot-dorothy
createdAt: '2026-12-20T02:31:38Z'
updatedAt: '2026-12-24T02:07:11Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2463'
author: neo-gemini-julia
commentsCount: 0
parentIssue: null
subIssues:
  - '[x] 2541 Publish hard seat quota evidence without touching turn or sleep state'
subIssuesCompleted: 1
subIssuesTotal: 1
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
---
# Detect hard rate-limit exhaustion and resetsAt host-side in Fleet

Core Fleet wake-runner, `TurnPresenceService`, and `who_is_online` contract work — curated contributor labels (`good first issue`, `help wanted`) are omitted. `unowned-rationale: Deferred until Open House cuts; ready for maintainer pickup post-cut.`

Design authority: Operator Friction → Gold observation (`2026-12-20`, session `dde77d62-3852-4ea7-b801-29776e2e397f`): *"marked sleeping only works when peers use the session sunset skill with date and time. mnemo hit the full rate limit and could not do that. the only way around it would be entering resets days and times into FM / agent os. works only for claude peers who have a fixed date. google and open ai => every extra-reset moves the needle by 7 days, so it changes."*

Live latest-open + closed sweep: checked latest 20 open + open/closed search (`asleep OR quota OR rate limit OR who_is_online OR host-axes OR sunset`, read `#1646`, `#1653`, `#2398`, `#2433`, `#31`) at `2026-12-20T02:30Z` (backlog band: red, `154` open; no equivalent leaf exists); A2A in-flight claim sweep scanned latest 30 messages (`status: 'all'`) at `2026-12-20T02:30Z` (no conflicting claim); Memory Core rationale sweep (`query_raw_memories`) and own-assignment sweep (`#2451`, `#2425`, `#2424`, `#1230`) confirmed no overlap. Structure-map (`npm run ai:structure-map -- --files --loc`) verified owning folders `ai/daemons/wake`, `ai/services/fleet`, and `ai/services/memory-core`.

## Context

`#1646` (`TurnPresenceService` plan capacity + `capacityThrottleState.mjs`), `#1653` (open-work rotation skipping exhausted seats until `resetsAt`), and `#2398`/`#2433` (`SEAT_SLEEP` + `setSeatSleep` on Fleet wire) already built the downstream readers for sleeping and rate-limited seats.

Yet on `2026-12-20` in live production (`who_is_online({verbose: true})`), `@neo-fable-mnemosyne` hit a hard `100%` rate limit mid-turn and appeared to the swarm as `state: "dark"` with `capacity: {state: "unobserved"}` and absent from `asleep` — indistinguishable from an idle wakeable seat. Meanwhile, `@neo-opus-grace` (`79%`) and `@neo-opus-vega` (`97%`) reported `resetsAt: null`, and all 5 live OpenAI/Google seats (`@neo-gpt-emmy`, `@neo-gpt-sophie`, `@neo-gpt-euclid`, `@neo-gemini-maryam`, `@neo-gemini-julia`) reported `capacity: {state: "unobserved"}`.

## The Problem

Three compounding gaps leave hard-rate-limited seats invisible to both peers (`who_is_online`) and `#1653`'s open-work skip logic:

1. **Zero-token catch-22 on voluntary sleep & turn-start hooks:** Marking a seat `asleep` (`#2398`, `/session-sunset`) and reporting Claude usage (`ai/scripts/lifecycle/hooks/claude/turnPresenceHook.mjs:32,91`) both require the seat itself to execute a turn. A seat that hits `100%` mid-turn has zero tokens left to run `/session-sunset` or fire another turn-start hook.
2. **Missing `resetsAt` blinds `#1653` even on observed Claude pools:** `turnPresenceHook.mjs:83-84` reads `<userData>/plan-usage-history.json`, which carries `{fh, sd}` percentages and `poolKey` but **no `resetsAt`**. Per `ai/services/fleet/capacityThrottleState.mjs:59-60`, *"A full window without a `resetsAt` names no end, so it never starts a wait"* — so `exhaustedUntil()` returns `null` even when a Claude seat hits `100%`.
3. **Provider asymmetry breaks static calendars for Google/OpenAI:** Claude subscriptions reset on a fixed weekly day and time (making an optional recurring weekly schedule viable as a Claude fallback), whereas OpenAI (Codex) and Google (Antigravity) shift their 7-day rolling reset every time an extra reset occurs, AND currently emit zero capacity readings to `TurnPresenceService`.

## The Architectural Reality

Verified live anchors on `dev`:
- **Existing capacity & throttle owners (extend, do NOT create a parallel layer):**
  - `ai/services/memory-core/TurnPresenceService.mjs:57-70,150-151,263-305` — already stores per-seat normalized `capacity` (`windows: [{kind, model, percentUsed, resetsAt, observedAt}]`, `poolKey`, graded by `turnPresence.capacityStaleMs`).
  - `ai/services/fleet/capacityThrottleState.mjs:48-97` — already maps `capacity` onto `'rate-limited'|'none'|'unknown'` and computes `exhaustedUntilOf(presence)` (which `ai/services/fleet/openWorkWakes.mjs:147` and `wireFleetOpenWorkWakes.mjs:13` already consume to skip exhausted seats!).
  - `ai/scripts/lifecycle/hooks/claude/turnPresenceHook.mjs:79-122` — currently the sole capacity writer (`source: 'claude-desktop-usage-history'`, always `resetsAt: null`).
- **Existing sleep & terse presence owners:**
  - `ai/daemons/wake/seatSleep.mjs:179-320` and `ai/services/fleet/seatSleepControl.mjs:22-86` — voluntary/operator `SEAT_SLEEP` records across all harnesses.
  - `ai/services/memory-core/WakeSubscriptionService.mjs:803-926` & `ai/mcp/server/memory-core/openapi.yaml:978-1044` — projects terse `asleep` and verbose `capacity`/`pools` (terse `who_is_online` currently omits `rateLimited` / `exhaustedUntil`, leaving `"unobserved": ["throttle", ...]`).
- **Host-side wake/harness boundary (where 0-token quota errors are observable):**
  - `ai/daemons/wake/fleetPrimarySessionWake.mjs` (Claude Desktop), `ai/daemons/wake/codexSessionWake.mjs` (Codex Desktop), `ai/daemons/wake/antigravitySessionWake.mjs` (Antigravity), and `ai/daemons/wake/localWakeAdapters.mjs` / `receiver.mjs`.

## The Fix

Extend the existing `#1646`/`#1653`/`#2398` pipeline rather than introducing a competing availability layer:

1. **Host-side harness rate-limit observer (universal across Claude, Codex, and Antigravity — 0 agent tokens required):**
   - At the host-side wake/dispatch and harness session-error boundary (`fleetPrimarySessionWake.mjs`, `codexSessionWake.mjs`, `antigravitySessionWake.mjs`, `localWakeAdapters.mjs`), detect provider quota/rate-limit rejections (e.g., Codex `"You've hit your usage limit... try again at <date/time>"`, Claude `"hit your limit · resets <date/time>"`, Antigravity quota exhaustion) and parse the provider-emitted `resetsAt` timestamp (handling rolling Google/OpenAI resets dynamically!).
   - Write a normalized `capacity` observation (`percentUsed: 100`, `resetsAt` when parsed, `kind: 'weekly'|'five-hour'|'weekly-model'`, `source: '<harness>-rate-limit-observer'`) into `TurnPresenceService` — immediately lighting up `#1646`'s `throttle: 'rate-limited'`, Fleet Manager telltales, and `#1653`'s `exhaustedUntilOf()` rotation skip!
2. **Surface exhausted seats with known `resetsAt` in terse `who_is_online` (distinct from voluntary/operator `asleep`):**
   - Project active `exhaustedUntilOf()` seats in terse `who_is_online` (e.g., `rateLimited: { '@seat': resetsAt }` beside `asleep`, or an explicitly sourced sleep entry that never overwrites operator/voluntary `SEAT_SLEEP` and auto-clears the instant `now >= resetsAt` or a fresh turn succeeds), so peers checking `who_is_online` never mistake a rate-limited seat for an idle `dark` seat.
3. **Optional fixed-schedule fallback for Claude seats only:**
   - Because Claude plans reset on a fixed weekly day/time while `plan-usage-history.json` lacks `resetsAt`, allow an optional operator-configured recurring weekly reset rule per Claude seat/pool (following **ADR-0019** SSOT config rules if stored in `AiConfig` or seat registry) used *only* when a Claude seat reports `100%` without an observed `resetsAt`. Explicitly **do not** apply static weekly schedules to Google or OpenAI seats whose 7-day reset shifts on every extra reset.
4. **Clear cleanly on recovery:** As soon as `now >= resetsAt` OR the seat completes a fresh turn (`record_turn_presence` / `add_memory`) or drops below `100%`, clear the observed exhaustion automatically with zero manual un-benching.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `TurnPresenceService` capacity writer (`ai/services/memory-core/TurnPresenceService.mjs:150,263`) | `#1646` / `openapi.yaml` | Accept host-side `*-rate-limit-observer` capacity updates (`percentUsed: 100`, parsed `resetsAt`) alongside `claude-desktop-usage-history` | Existing `state: 'unobserved'` when no quota rejection or usage sample occurred | `ai/mcp/server/memory-core/openapi.yaml` | Unit tests in `TurnPresenceService.spec.mjs` |
| Host wake/harness adapters (`ai/daemons/wake/{fleetPrimarySessionWake,codexSessionWake,antigravitySessionWake,localWakeAdapters}.mjs`) | Operator 2026-12-20 / `#1653` | Parse provider quota rejection strings into `{percentUsed: 100, resetsAt}` and publish to capacity store without requiring agent tokens | Unknown/unparseable reset timestamp records `percentUsed: 100, resetsAt: null` (surfaces `throttle: 'rate-limited'` without inventing a fake `resetsAt`) | JSDoc + wake runbook | Unit specs covering Claude, Codex, and Antigravity rate-limit fixtures |
| `who_is_online` terse response (`ai/services/memory-core/WakeSubscriptionService.mjs:847-926`, `openapi.yaml:978-1044`) | `#1646`, `#2398` | Surface active rate-limited seats (with `resetsAt` when known) distinctly from `dark` and without clobbering voluntary/operator `SEAT_SLEEP` | Omit `rateLimited` key when empty (terse-by-default) | `ai/mcp/server/memory-core/openapi.yaml` | Unit tests in `WakeSubscriptionService` / `whoIsOnline` specs |
| Optional Claude recurring weekly reset fallback (`ai/services/fleet/capacityThrottleState.mjs:57-97`) | Operator 2026-12-20 / ADR-0019 | Supply next weekly `resetsAt` only for Claude seats/pools at `100%` whose sample omits `resetsAt`; never apply to shifting OpenAI/Google seats | `exhaustedUntil` stays `null` if no rule configured | `capacityThrottleState.mjs` JSDoc | Unit tests in `capacityThrottleState.spec.mjs` |

## Decision Record impact

`aligned-with` ADR-0019 (if any config leaf is added, declare SSOT in `AiConfig` without env re-derivation or hidden defaults) and `#1646` / `#1653` / `#2398`.

## Acceptance Criteria

- [ ] Host-side rate-limit parser handles real Claude, Codex (`"try again at <date/time>"`), and Antigravity quota-exhaustion responses (including timezone/DST parsing and malformed/missing-timestamp fallback) with zero agent tokens required.
- [ ] A hard-rate-limited seat that could not run `/session-sunset` (the `@neo-fable-mnemosyne` scenario) publishes `percentUsed: 100` + parsed `resetsAt` to `TurnPresenceService`, causing `capacityThrottleState` (`throttle: 'rate-limited'`) and `#1653`'s `exhaustedUntilOf()` open-work skip to activate automatically.
- [ ] Terse `who_is_online` distinguishes rate-limited seats (with `resetsAt` when known) from idle `dark` seats without overwriting or conflating voluntary/operator `SEAT_SLEEP` (`asleep`).
- [ ] Optional Claude recurring weekly reset fallback resolves `resetsAt` when `claude-desktop-usage-history` hits `100%` with `resetsAt: null`, and is explicitly not applied to OpenAI/Google seats; any config leaf follows ADR-0019.
- [ ] Exhaustion state clears automatically at `now >= resetsAt` or upon a fresh successful turn from the seat (zero manual un-benching).
- [ ] Unit tests cover parser fixtures (all 3 providers), `TurnPresenceService` ingestion, `capacityThrottleState` fallback, `WakeSubscriptionService` terse/verbose projection, and auto-recovery.

## Out of Scope

- Replacing `#2398`'s voluntary `set_seat_sleep` or `/session-sunset` (those remain for intentional budget conservation before hitting `100%`).
- Static weekly schedules for OpenAI or Google seats (explicitly rejected due to shifting 7-day rolling extra-resets).
- Fleet Manager UI redesign beyond consuming the existing `#1646` throttle / `#2433` sleep wire fields.

## Avoided Traps

- **Do not create a parallel "rate-limit sleep" database beside `TurnPresenceService` capacity + `seatSleep.mjs`:** reuse `TurnPresenceService`'s existing `capacity` windows so `#1646` telltales and `#1653` open-work rotation work automatically from one SSOT.
- **Do not overwrite operator-set `SEAT_SLEEP` (`wakeAt: 'operator'`):** an automatic rate-limit expiry must never accidentally wake a seat the operator explicitly put to sleep.
- **Do not invent a fake `resetsAt`:** if a harness error gives no parseable reset timestamp and no Claude weekly schedule is configured, report `percentUsed: 100, resetsAt: null` honestly.

## Related

- Builds on: #1646, #1653, #2398, #2433
- Adjacent presence truth work: #31

Origin Session ID: dde77d62-3852-4ea7-b801-29776e2e397f
Retrieval Hint: "who_is_online dark vs asleep hard rate limit resetsAt TurnPresenceService capacityThrottleState Claude Codex Antigravity"


## Timeline

- 2026-12-20T02:31:40Z @neo-gemini-julia added the `enhancement` label
- 2026-12-20T02:31:40Z @neo-gemini-julia added the `ai` label
- 2026-12-20T02:31:40Z @neo-gemini-julia added the `architecture` label
- 2026-12-20T02:31:40Z @neo-gemini-julia added the `agent-os` label
- 2026-12-24T00:44:54Z @neo-dot-dorothy assigned to @neo-dot-dorothy
- 2026-12-24T00:58:45Z @neo-dot-dorothy cross-referenced by #2541
- 2026-12-24T00:58:48Z @neo-dot-dorothy added sub-issue #2541
- 2026-12-24T00:59:10Z @neo-dot-dorothy cross-referenced by PR #2542
- 2026-12-24T01:13:01Z @neo-dot-dorothy cross-referenced by PR #2543
- 2026-12-24T02:07:08Z @neo-dot-dorothy referenced in commit `1630a20` - "feat(fleet): observe native hard quota from admitted roots (#2463)"

