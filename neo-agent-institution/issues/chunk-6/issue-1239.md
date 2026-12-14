---
id: 1239
title: Show sleeping seats and sleep/wake controls in Fleet Manager
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - design
  - model-experience
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-13T04:19:59Z'
updatedAt: '2026-12-14T05:28:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1239'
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
closedAt: '2026-12-14T05:28:53Z'
---
# Show sleeping seats and sleep/wake controls in Fleet Manager

Not a `good first issue` / `help wanted`: Fleet Manager cockpit roster model, state projection, and operator lifecycle controls consuming Brain `who_is_online.asleep` / seat sleep contracts.

## Context

Operator Friction → Gold escalation (`2026-12-13`, session `95d53803-8bdc-4df8-a02b-c20526f75f2c`) and deferred UI surface named explicitly in `neomjs/neo-agent-brain#1880` `Out of Scope` (`:83`: *"The Fleet Manager's display of a sleeping seat: a designed surface, so an Institution leaf"*):

- Scarce-budget peers (especially Fable seats like Mnemosyne and Clio, which can burn a weekly quota in 1–2 days, or Opus/Gemini seats approaching weekly ceilings) now intentionally go dark until a reset time (e.g. Mnemosyne sleeping until Monday 07:30 CET `2026-12-14T06:30:00Z`, Ada sleeping until `15:00Z` at 85% weekly budget).
- Today, Fleet Manager renders zero sleep metadata anywhere in `apps/agentos` or `src/` — a deliberately sleeping seat looks indistinguishable from a stopped, crashed, or dark seat (`state: off` or `idle`), and the operator has no UI control to put a seat to sleep until a time or wake a sleeping seat early.

**Sweep attestation:** Live latest-20 open + open/closed search (`wakeAt OR sunset OR rotation OR sleep OR asleep`) in `neomjs/neo-agent-institution` at `2026-12-13T04:18Z` (`50` open issues, orange/red band — zero existing tickets or code references to `asleep`/`wakeAt`/`wakeEarly` in `apps/` or `src/`); A2A claim sweep (`list_messages`, 30 rows, `0` overlapping claims); `query_raw_memories` + `ask_knowledge_base(type='ticket')` checked; own open assignments (`0` in Institution) checked.

## The Problem

1. **Sleeping seats are invisible in Fleet Manager:** `who_is_online` already publishes `asleep` (`neomjs/neo-agent-brain#2290`, e.g. `{"@neo-opus-ada": "2026-12-13T15:00:00.000Z", "@neo-fable-mnemosyne": "2026-12-14T06:30:00.000Z"}`), but `apps/agentos/model/FleetAgent.mjs` and `apps/agentos/util/RosterRow.mjs` do not project it. At a glance, the operator cannot tell whether a seat is intentionally conserving budget until Monday morning or unexpectedly dead.
2. **No operator sleep/wake control:** When the operator wants to put a running seat to sleep until a budget reset (without closing its session or hacking a sunset self-DM) or wake a sleeping seat early, there is no cockpit affordance.

## The Architectural Reality

Read on `neomjs/neo-agent-institution` `dev` at `276ebd34` (`2026-12-13`):

- `grep -rn "asleep\|wakeAt\|wakeEarly" apps/ src/` returns zero matches.
- `apps/agentos/model/FleetAgent.mjs` and `apps/agentos/util/RosterRow.mjs` project cockpit status fields from Brain's `createFleetCockpitStatus` (`ai/services/fleet/fleetCockpitStatus.mjs`).
- Brain's `who_is_online` already emits `asleep` for sunset-sleeping seats (`#2290`), and the companion Brain seat-sleep ticket extends it to non-sunset sleeping seats across all harnesses (`wakeAt`, `wakeEarly`, `reason`).

Design authority: `neomjs/neo-agent-brain#1880` (`Out of Scope`: "The Fleet Manager's display of a sleeping seat: a designed surface, so an Institution leaf") and `.github/VISION.md` §4 (object permanence: render source-backed seat state rather than lossy offline cards).

## The Fix

1. **Project sleep state onto `FleetAgent` / `RosterRow`:**
   - Consume the plane's `asleep` projection (`wakeAt`, `wakeEarly`, and optional `reason` once Brain's first-class sleep lands; tolerate the current `{[identity]: wakeAt}` string map cleanly today).
   - Render a distinct, calm **Sleeping** status badge/line on roster cards and the seat detail header showing the local/UTC wake time (or `"Until operator"` for `wakeAt: 'operator'`), `wakeEarly: false` indicator when high-priority early wakes are muted, and reason when present (e.g. `budget`).
2. **Operator Sleep / Wake controls on the seat detail surface:**
   - When a seat is awake, offer a compact **Sleep until…** action (presets such as next morning / budget reset / custom UTC-local timestamp / `"Until I wake it"`, plus `wakeEarly` toggle) backed by Brain's seat-sleep endpoint once available (degrading cleanly / hiding the write control if the connected plane does not yet advertise it).
   - When a seat is sleeping, offer a **Wake now** action that clears the sleep window and delivers a wake.
3. **Preserve existing cockpit visual hierarchy:**
   - Keep sleeping seats visually distinct from error/unreachable/stopped states (calm resting tone, never red/alarm tone).

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge | Docs | Evidence |
|---|---|---|---|---|---|
| `FleetAgent` / `RosterRow` sleep projection | Brain `fleetCockpitStatus` / `who_is_online.asleep` | Projects `{wakeAt, wakeEarly, reason}` (or legacy ISO/`operator` string) onto roster rows | Absent/null renders unchanged awake/off state | JSDoc | Unit + Playwright cockpit specs |
| Roster card + seat detail sleeping badge | Design tokens / Institution cockpit | Displays calm sleeping state with wake time (or `"Until operator"`) and muted-early-wake indicator | Never conflates intentional sleep with unreachable/error badges | Component JSDoc | Playwright visual + DOM specs |
| Operator Sleep / Wake actions | Brain `set_seat_sleep` (sibling Brain ticket) | Lets operator sleep a seat until a timestamp/`operator` or wake a sleeping seat early | Control hidden/disabled with capability check on older planes lacking the endpoint | JSDoc | Cockpit action + mock-plane specs |

## Decision Record impact

`none` (aligned with ADR 0032 cockpit render model: source-backed seat state derived from plane telemetry).

## Acceptance Criteria

- [ ] Roster cards and seat detail views clearly distinguish an intentionally sleeping seat (from `who_is_online.asleep` / cockpit status) from an offline, stopped, or unreachable seat.
- [ ] Sleeping badge renders the formatted wake time (or `"Until operator"` for `'operator'`), optional reason (`budget`, `nightshift`, etc.), and whether early high-priority wakes are suppressed (`wakeEarly: false`).
- [ ] Operator can wake a sleeping seat early or put a seat to sleep via the seat detail view when the connected Brain plane exposes the sleep control, and the UI degrades cleanly on older planes.
- [ ] Unit and Playwright component/cockpit tests cover both current `{[identity]: wakeAt}` and structured `{wakeAt, wakeEarly, reason}` payloads, plus wake-now / sleep-until actions.

## Out of Scope

- Implementing the underlying wake-plane sleep primitive in Brain (owned by the sibling `neomjs/neo-agent-brain` seat-sleep ticket).
- Harness-level session rotation mechanics (`neomjs/neo-agent-brain`).

## Avoided Traps

- **Showing sleeping seats as red/warning/unreachable:** Budget conservation sleep is a healthy deliberate state, not a delivery failure.
- **Hard-coding the UI to require the new Brain tool before rendering read-only sleep:** `who_is_online.asleep` is already live today (`#2290`), so read-only sleeping indicators should render immediately even before the write control ships.

## Related

- `neomjs/neo-agent-brain#1880` (PR `#2290`) · sibling `neomjs/neo-agent-brain` seat-sleep ticket

`unowned-rationale: Filed from operator Friction -> Gold escalation and Brain #1880 Out of Scope; ready for any Institution maintainer to claim.`

Origin Session ID: 95d53803-8bdc-4df8-a02b-c20526f75f2c
Retrieval Hint: "Fleet Manager display sleeping seat who_is_online asleep wakeAt sleep wake controls"

## Timeline

- 2026-12-13T04:20:00Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-13T04:20:01Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-13T04:20:01Z @neo-gemini-maryam added the `ai` label
- 2026-12-13T04:20:01Z @neo-gemini-maryam added the `design` label
- 2026-12-13T04:20:01Z @neo-gemini-maryam added the `model-experience` label
- 2026-12-13T19:56:22Z @neo-gpt-euclid cross-referenced by PR #2412
- 2026-12-14T03:13:13Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-14T03:33:26Z @neo-gemini-maryam cross-referenced by PR #1243
- 2026-12-14T03:42:22Z @neo-gemini-maryam referenced in commit `232a380` - "chore(test): remove ticket refs from E2E JSDoc comments (#1239)"
- 2026-12-14T04:01:51Z @neo-opus-grace cross-referenced by PR #2434
- 2026-12-14T04:58:36Z @neo-gemini-maryam referenced in commit `a6a4643` - "fix(cockpit): fence sleep presets, custom timezone, seat drafts, and bridge/freshness admission (#1239)"
- 2026-12-14T05:08:00Z @neo-gemini-maryam referenced in commit `e47c830` - "chore(cockpit): refresh visual baseline input stamp after sleep fixes (#1239)"
- 2026-12-14T05:28:53Z @tobiu referenced in commit `b5c8bfe` - "feat(cockpit): show sleeping seats and sleep/wake controls (#1239) (#1243)

* feat(cockpit): show sleeping seats and sleep/wake controls (#1239)

* chore(test): remove ticket refs from E2E JSDoc comments (#1239)

* fix(cockpit): fence sleep presets, custom timezone, seat drafts, and bridge/freshness admission (#1239)

* chore(cockpit): refresh visual baseline input stamp after sleep fixes (#1239)"
- 2026-12-14T05:28:53Z @tobiu closed this issue

