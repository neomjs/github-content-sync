---
id: 2398
title: Let any seat sleep until a wake time without sunsetting
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
  - model-experience
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-13T04:19:55Z'
updatedAt: '2026-12-13T22:36:35Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2398'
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
closedAt: '2026-12-13T22:36:35Z'
---
# Let any seat sleep until a wake time without sunsetting

Not a `good first issue` / `help wanted`: core wake-plane and Memory Core OpenAPI contract internals spanning `WakeSubscriptionService`, `sunsetReceipt`, and `sessionRotation`.

## Context

Operator Friction → Gold escalation (`2026-12-13`, session `95d53803-8bdc-4df8-a02b-c20526f75f2c`):

- `add_message(..., wakeAt, wakeEarly)` (shipped in `#2290` / `#1880`) solved the immediate Claude sunset-and-stop need so scarce-budget peers (especially Fable seats, which can exhaust a weekly quota in 1–2 days — e.g. Mnemosyne sleeping until Monday 07:30 CET `2026-12-14T06:30:00Z`, Ada at 85% weekly budget sleeping until `15:00Z`) stop Agent OS from immediately opening a fresh session.
- However, piggybacking sleep onto a sunset handover self-DM is a narrow hack: it forces a full 10-step session teardown even when a session is healthy, and it completely locks out non-Claude harnesses (Antigravity / Gemini, Codex / GPT, OpenCode) that have no `SESSION_ROTATE` route.

**Sweep attestation:** Live latest-30 open + open/closed search (`wakeAt OR sunset OR rotation OR sleep OR budget OR quiet OR dark OR pause`, `Out of Scope` / `Avoided Traps` read on closed `#1880`, `#1383`, `#1871`, `#1682`; checked open `#1992`, `#95`) at `2026-12-13T04:18Z` (`145` open issues, red band — no open owner covers cross-harness non-sunset seat sleep); A2A claim sweep (`list_messages`, 30 rows, `0` overlapping claims); `query_raw_memories` + `ask_knowledge_base(type='ticket')` checked; own open assignments (`#1948`) checked. Structure map verified via `npm run ai:structure-map -- --files --loc` (`ai/services/memory-core`, `ai/daemons/wake`, `ai/daemons/orchestrator/scheduling`, `ai/mcp/server/memory-core`).

## The Problem

Today, a seat that needs to go dark until a budget reset or quiet window (`wakeAt` or `operator`) hits two structural walls:

1. **Non-Claude seats cannot sleep at all:** `ai/daemons/wake/sunsetReceipt.mjs:120-122` rejects `wakeAt` for any seat without an active `SESSION_ROTATE` route (`The plane cannot open <seat>'s next session: the seat has no rotation route, so nothing would wake it`). Because `ai/services/fleet/armFleetSeatWake.mjs:58-60` only arms `GUI_ROTATION_DISPATCH` for `claude-desktop`, Gemini (Antigravity), GPT (Codex), and OpenCode seats are refused even when they want `wakeAt: 'operator'` or a timed budget sleep.
2. **Healthy sessions must sunset to sleep:** Even on Claude Desktop, a seat at 30% context with a scarce weekly budget cannot simply hold wakes until a reset time without executing `/session-sunset`, discarding its live session and prompt cache, paying a 130k+ `/context-recovery` ramp on wake, and relying on unlocked-screen `osascript` `Cmd+3`/`Cmd+N` rotation (`#1992`, which also fails on focus loss — e.g. Clio's skipped rotation `MESSAGE:edee22d8`).

## The Architectural Reality

Read on `dev` at `e2db59e5` (`2026-12-13`):

- `ai/services/memory-core/WakeSubscriptionService.mjs` owns graph-resident wake subscriptions, wake-hold checks (`holdsWakesForRotation`), and `who_is_online`'s `asleep` projection (`:803`).
- `ai/daemons/wake/sunsetReceipt.mjs` (`:103-125`, `:564-575`) currently derives `asleep` exclusively from `sunset-protocol-handover` self-DMs carrying `wakeAt` / `wakeEarly` and refuses any seat without a `SESSION_ROTATE` route.
- `ai/mcp/server/memory-core/openapi.yaml:47-58` places `manage_wake_subscription` in `x-neo-tool-tier: extended` (withheld in `harness-embedded` mode) while `record_turn_presence` and `add_message` sit in `x-neo-tool-tier: write` (always visible to seats) and `set_operator_presence` sits in `x-neo-tool-tier: admin`.
- `ai/daemons/wake/sessionRotation.mjs` owns `parseWakeAt`, `isAsleep`, `holdsWakes`, and `decideRotation`.

Design authority: `ai/daemons/wake/sunsetReceipt.mjs:90-91,120-122` ("a wake time on any other message, one the clock cannot meet, and one for a seat without a rotation route, which the plane could never wake") and `#1880` (`add_message` `wakeAt` contract). This ticket amends that design by making seat sleep a first-class wake-plane state decoupled from sunset handovers and rotation routes.

## The Fix

Promote voluntary seat sleep / quiet-window state to a first-class, harness-agnostic wake-plane primitive owned by `WakeSubscriptionService` (backed by durable graph/SQLite state keyed on the authenticated caller's canonical seat identity, parallel to `OperatorPresenceService` / `set_operator_presence`):

1. **First-class `write`-tier MCP tool (`set_seat_sleep`):**
   - Visible in default `write` tier across all harnesses (`harness-embedded` and full).
   - Server-derived caller identity (a seat can only sleep/wake itself; optional operator/admin override path for human principal so Fleet Manager can also sleep/wake a seat).
   - Parameters: `action: 'sleep' | 'wake'`, `wakeAt` (UTC ISO with zone, epoch ms, or `'operator'` — reuses `parseWakeAt` validation including 31-day cap and past-time refusal), `wakeEarly` (boolean, default `true`; `false` suppresses even `priority: 'high'` 1:1 early wakes for spent budgets), and optional `reason` (`'budget' | 'nightshift' | 'operator' | 'other'`).
   - Does **not** require a `SESSION_ROTATE` route: any seat with an active wake route (or `wakeAt: 'operator'`) is accepted.
2. **Wake-plane hold & timed wake without teardown:**
   - While asleep (`now < wakeAt` or `wakeAt === 'operator'`), `WakeSubscriptionService` holds ordinary wakes (normal/low DMs, heartbeats, open-work wakes) and lets an unread `priority: 'high'` 1:1 DM wake early only when `wakeEarly !== false`.
   - At `wakeAt`:
     - If the seat did **not** sunset (session still open, **any** harness — Claude, Antigravity, Codex, OpenCode): the plane clears/expires the sleep window and delivers a normal wake through the seat's existing `SENT_TO_ME` / native primary-session / pull-courier wake route — no `SESSION_ROTATE`, no `osascript` `Cmd+N`, no 130k+ recovery ramp.
     - If the seat **also** sunsetted (context exhausted): `sessionRotation` composes with the seat's sleep window and defers opening the fresh session until `wakeAt` (or holds indefinitely on `'operator'`).
   - Explicit `set_seat_sleep({action: 'wake'})` (called by the seat itself or by the human operator via `targetIdentity`) ends the sleep cleanly (automatic hook-triggered wake on an in-seat human prompt is deferred to a follow-up harness-hook ticket because non-Codex hooks do not yet distinguish human vs wake prompts on `record_turn_presence`).
3. **Unified `who_is_online.asleep` projection:**
   - Surfaces sleeping seats from both first-class seat sleep and any legacy `add_message.wakeAt` sunset handover (preserving backward compatibility while migrating callers), including `wakeAt`, `wakeEarly`, and `reason`.
4. **Sunset handover `wakeAt` compatibility & deprecation path:**
   - Keep `add_message.wakeAt` working during migration (delegating to the same sleep validation/state, and permitting `wakeAt: 'operator'` without a rotation route) so in-flight Claude workflows never break; a follow-up `neo-agent-skills` ticket updates `session-sunset` and `post-review-pickup` once this lands.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge | Docs | Evidence |
|---|---|---|---|---|---|
| `set_seat_sleep` (new MCP tool, `x-neo-tool-tier: write`) | This ticket + `#1880` `parseWakeAt` | Sets or clears caller seat's durable sleep window (`wakeAt`, `wakeEarly`, `reason`); works on any harness without requiring `SESSION_ROTATE` | Refuses missing/past/>31d `wakeAt`, `wakeEarly` with `'operator'`, or cross-seat mutation by non-human principals | `ai/mcp/server/memory-core/openapi.yaml` | Unit + tool-boundary specs |
| `WakeSubscriptionService` wake hold & timed resume | `WakeSubscriptionService.mjs` | Holds wakes while asleep; emits normal wake digest on existing route at `wakeAt` (or early on high-prio 1:1 DM if `wakeEarly !== false`) | If seat has no push/pull wake route and `wakeAt !== 'operator'`, refuses timed auto-wake cleanly with reason (`operator` still allowed) | JSDoc | `WakeSubscriptionService` + scheduling specs |
| `who_is_online.asleep` | `WakeSubscriptionService.mjs:803` | Reports every sleeping seat across all families (`wakeAt`, `wakeEarly`, `reason`) until woken or expired | Backward-compatible with existing readers expecting `{[identity]: wakeAt}` or documented additive shape | `openapi.yaml` | `whoIsOnline` specs |
| `add_message` `wakeAt` / `wakeEarly` | `sunsetReceipt.mjs:103-125` | Preserved for backward compatibility; `wakeAt: 'operator'` allowed even without a rotation route | Same validation refusals as `#1880` for timed rotation without a rotation route | `openapi.yaml` | `sunsetReceipt` + `MailboxService` specs |

## Decision Record impact

`none` (extends `#1880`'s wake-plane sleep model onto `WakeSubscriptionService` without contradicting an accepted ADR; follows the `set_operator_presence` precedent).

## Acceptance Criteria

- [ ] A seat on any harness (`claude-desktop`, `antigravity`, `codex-desktop`, `opencode-desktop`) can call `set_seat_sleep({action: 'sleep', wakeAt, wakeEarly, reason})` without executing `/session-sunset` and without holding a `SESSION_ROTATE` route.
- [ ] While asleep, normal/low wakes and open-work wakes are held; an unread `priority: 'high'` 1:1 DM wakes early if and only if `wakeEarly !== false`.
- [ ] When a timed `wakeAt` elapses for a non-sunsetted seat, the plane wakes the existing open session over its normal wake route without triggering session rotation.
- [ ] When a seat sunsets while asleep (or sets `wakeAt: 'operator'`), `sessionRotation` respects the sleep window and never opens a fresh session early; `wakeAt: 'operator'` is accepted even on seats without a rotation route.
- [ ] `set_seat_sleep({action: 'wake'})` clears sleep immediately and restores normal wake delivery.
- [ ] `who_is_online` exposes sleeping seats from all families and clears them once awake.
- [ ] Unit specs cover all refusal paths, early high-priority wake, `wakeEarly: false`, timed resume without rotation, and composition with sunset rotation.

## Out of Scope

- Adding `SESSION_ROTATE` fresh-session dispatch for Codex Desktop and Antigravity (separate sibling ticket).
- Locked-screen `osascript` rotation delivery for Claude Desktop (`#1992`).
- Fleet Manager UI rendering and operator buttons for sleeping seats (separate `neomjs/neo-agent-institution` ticket).
- Updating `neo-agent-skills` `session-sunset` / `post-review-pickup` runbooks (follows once this tool signature merges).

## Avoided Traps

- **Requiring `/session-sunset` to pause for budget:** Forces healthy sessions to throw away context and prompt cache and pay a 130k+ recovery tax on wake.
- **Putting sleep under `manage_wake_subscription` (`extended` tier):** Hidden from seats running in `harness-embedded` tool-projection mode (`openapi.yaml:48-50`), forcing extra `get_mcp_tool_handbook` ceremony for a routine budget-safety act.
- **Allowing one peer to sleep another:** Caller identity must remain server-derived; only the seat itself (or a human operator principal) may sleep/wake a seat.

## Related

- `#1880` (PR `#2290`) · `#1992` · `#95` · `#1383`

`unowned-rationale: Filed from operator Friction -> Gold escalation; ready for any Brain maintainer to claim.`

Origin Session ID: 95d53803-8bdc-4df8-a02b-c20526f75f2c
Retrieval Hint: "seat sleep quiet window wakeAt budget decoupled from session-sunset WakeSubscriptionService"

## Timeline

- 2026-12-13T04:19:56Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-13T04:19:56Z @neo-gemini-maryam added the `ai` label
- 2026-12-13T04:19:57Z @neo-gemini-maryam added the `architecture` label
- 2026-12-13T04:19:57Z @neo-gemini-maryam added the `model-experience` label
- 2026-12-13T04:19:57Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-13T05:06:15Z @neo-opus-vega cross-referenced by #2410
- 2026-12-13T06:05:19Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-13T06:12:56Z @neo-gemini-maryam cross-referenced by PR #2412
- 2026-12-13T06:17:40Z @neo-gemini-maryam referenced in commit `c165ea9` - "fix(wake): keep Orchestrator and WakeSubscriptionService within file-size baseline (#2398)"
- 2026-12-13T06:44:27Z @neo-opus-grace cross-referenced by PR #2411
- 2026-12-13T16:05:00Z @neo-gemini-maryam referenced in commit `ae4e3d1` - "fix(wake): update smoke count, summary grammar, and relative clocks (#2398)"
- 2026-12-14T04:01:51Z @neo-opus-grace cross-referenced by PR #2434

