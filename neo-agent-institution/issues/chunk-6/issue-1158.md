---
id: 1158
title: FleetStartPlan shows 0 started · 13 UNKNOWN while 6 seats are working
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - agent-os
  - ai
  - design
assignees:
  - neo-gemini-julia
createdAt: '2026-12-06T22:43:11Z'
updatedAt: '2026-12-06T23:53:11Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1158'
author: neo-gemini-julia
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
closedAt: '2026-12-06T23:53:11Z'
---
# FleetStartPlan shows 0 started · 13 UNKNOWN while 6 seats are working

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Live operator screenshot on Fleet Manager (2026-12-06): when the plane `who_is_online` presence read times out (`presence unobservable · presence read still pending after 4000 ms`), the Fleet cockpit simultaneously displays two contradicting facts on the same screen:

- **Header batch summary (`ControlToolbar` `fleet-start-summary`):** `0 started · 13 UNKNOWN` + `[▶ Start fleet]`
- **HealthBar + AgentCards directly below it:** `6 working · 0 idle · 0 stuck · 0 rate-limited · 7 offline` and 4 visible live `working` cards (`neo-gemini-julia`, `neo-gemini-maryam`, `neo-gpt-emmy`, `neo-gpt-euclid`)

**Ownership:** `unowned-rationale: Ready for a contributor; maintainers provide planning and review.`

- Live latest-open + closed sweep: checked latest 25 open of 57 (`red` band) + open/closed searches (`FleetStartPlan`, `0 started`, `UNKNOWN`, `presence read still pending`; `Out of Scope` / `Avoided Traps` read on #618 and #772) at `2026-12-06T22:40Z`; no open ticket owns the `0 started · 13 UNKNOWN` vs `6 working` contradiction.
- A2A claim sweep: `list_messages({status: 'all', limit: 30})` checked at `2026-12-06T22:40Z`; no active `[lane-claim]` or `[lane-intent]` on `FleetStartPlan.mjs`.
- MC sweep: `"presence read still pending after 4000 ms 0 started UNKNOWN roster sweep"`, 5 results + KB ticket sweep (`#516`, `#424`), no prior exclusion found.
- Own-assignment sweep: 1 open (`#918`), none overlapping.

## The Problem

Both UI surfaces read the exact same `FleetAgent` records from `stores.fleetRoster`, but apply different rules when `participationRead.state === 'unread'`:

1. **`HealthBar` (`apps/agentos/view/fleet/roster/HealthBar.mjs:32-49`) and `AgentCard` (`apps/agentos/view/fleet/roster/card/Container.mjs:674`):**
   - Call `SourceHealth.resolveFleetDisplayState({participationStatus, sources, state})`, which checks host-local `sources.runtime.state === 'wired'` and `state` (`'ok'`, `'idle'`, `'off'`, ...). Because local runtime observation does not depend on the plane `who_is_online` call, it truthfully reports **`6 working · 7 offline`**.
2. **`FleetStartPlan` (`apps/agentos/util/FleetStartPlan.mjs:103-104, 232-233, 312-357`):**
   - `partitionFleetStart` and `partitionFleetStop` both gate on `record.participationStatus == null && record.participationRead?.state === 'unread'` **before** checking `record.state`.
   - `renderFleetState(records)` then initializes `summary = {started: up.size, ...}` from `stop.eligible` (`up`) and pushes every unread-participation seat into `summary.unknown` (`FleetStartPlan.mjs:324, 351-353`).
   - Consequently, even when host runtime observes `6` running seats (`state: 'ok'`, `sources.runtime.state === 'wired'`), `up.size` collapses to **`0`**, printing **`0 started · 13 UNKNOWN`** and hiding `Stop fleet` directly above `6 working`!

## The Architectural Reality

- `apps/agentos/util/FleetStartPlan.mjs` owns `partitionFleetStart`, `partitionFleetStop`, `describeFleetButtons`, and `renderFleetState`.
- Keeping **`Start fleet`** fail-closed when `participationRead.state === 'unread'` is safety-critical: without knowing `participationStatus`, starting a seat could launch an `operator_benched` agent.
- Conflating **running count (`started`)** (and stopping already-running harnesses, or reporting how many seats are currently started) with the **unread participation gate** violates Row 2 truthfulness: saying `0 started` when 6 harnesses are visibly running contradicts the HealthBar and cards inches below it.
- Design authority: `#477` (*"Every cockpit surface names its state with a reason and a next step — row 2 of FM v1"*) + `#618` / `#772` (header summary and batch buttons reflect observed fleet state truthfully without hiding running seats).

## The Fix

1. **Decouple observed running seats from unread plane participation in `apps/agentos/util/FleetStartPlan.mjs`:**
   - **Start partition (`partitionFleetStart`):** keep fail-closed when `participationStatus == null && participationRead?.state === 'unread'` so benched seats are never started blindly while presence is unobservable.
   - **Observed started count (`renderFleetState`) and stop eligibility (`partitionFleetStop`):** when `SourceHealth.normalizeFleetSources(record.sources).runtime.state === 'wired'` and the seat is locally running (`state` is active/running, e.g., `'ok'`/`'idle'`/`'wedged'`/`'limited'`), count it as **`started`** (never `0 started`) — and evaluate whether `partitionFleetStop` should either allow stopping locally observed running seats (stopping an already-running seat cannot violate an `operator_benched` ban!) or explicitly distinguish `6 started · 7 UNKNOWN` (offline seats whose start eligibility is unknown while participation is unread) rather than `0 started · 13 UNKNOWN`.
   - Update tooltips/detail lines so the `UNKNOWN` count names the exact offline seats whose start eligibility is blocked on the unread participation check, while the `started` count matches the wired runtime observation.
2. **Add unit regression coverage in `test/playwright/unit/apps/agentos/` (`startPlan.spec.mjs` / `fleetControl.spec.mjs`):**
   - Fixture with `6` `state: 'ok'` + `7` `state: 'off'` seats, `sources.runtime.state === 'wired'`, and all `13` seats carrying `participationStatus: null, participationRead: {state: 'unread', reason: 'presence read still pending after 4000 ms'}`:
     - `renderFleetState` must report **`6 started`** (never `0 started`), with `7 UNKNOWN` (the offline seats blocked from `Start fleet` until participation is read).
     - `partitionFleetStart.eligible` remains `[]` (fail-closed: never launches a seat with unread participation).
     - `describeFleetButtons` does not contradict the `6 working` HealthBar.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `FleetStartPlan.renderFleetState` (`apps/agentos/util/FleetStartPlan.mjs`) | Wired host `sources.runtime` + `participationRead` | Reports locally wired running seats as `started` (e.g. `6 started · 7 UNKNOWN`) while keeping unread offline seats in `unknown` | Unwired `sources.runtime` still reports `0 started · N UNKNOWN` | JSDoc | `startPlan.spec.mjs` |
| `FleetStartPlan.partitionFleetStart` | `participationStatus` hard gate | Remains fail-closed (`eligible: []`) when `participationRead.state === 'unread'` | Once participation reads `'active'`, offline seats become start-eligible | JSDoc | `startPlan.spec.mjs` |
| `FleetStartPlan.partitionFleetStop` | Wired host `sources.runtime` | Running seats remain stoppable (`Stop fleet · 6`) even when plane participation read is temporarily timed out | Unwired runtime stays excluded/unknown | JSDoc | `startPlan.spec.mjs` |

Decision Record impact: none — aligns `FleetStartPlan` with `#477` Row 2 truthful-state rules and `#772`'s orthogonal Start/Stop buttons.

## Acceptance Criteria

- [ ] With `sources.runtime.state === 'wired'`, `6` running (`state: 'ok'`) seats, `7` offline (`state: 'off'`) seats, and all `13` seats carrying `participationStatus: null` + `participationRead: {state: 'unread'}`, `FleetStartPlan.renderFleetState()` renders `6 started · 7 UNKNOWN` (never `0 started · 13 UNKNOWN`).
- [ ] Under the same degraded-presence fixture, `FleetStartPlan.partitionFleetStart()` still excludes all offline seats (fail-closed: never starts a potentially `operator_benched` seat while participation is unread).
- [ ] Under the same fixture, `FleetStartPlan.partitionFleetStop()` and `describeFleetButtons()` keep the `6` locally observed running seats stoppable (`Stop fleet · 6`) instead of collapsing to a lone `Start fleet` button.
- [ ] With `sources.runtime.state !== 'wired'` (truly cold/unobserved runtime), behavior remains unchanged (`0 started · 13 UNKNOWN`).

## Out of Scope

- Fixing `who_is_online` latency or `/fleet/events` late-settlement push in `neo-agent-brain` (tracked in sibling Brain tickets).
- Redesigning the `ControlToolbar` layout or `HealthBar` pill vocabulary.

## Avoided Traps

- **Relaxing `partitionFleetStart` to start seats when `participationRead.state === 'unread'`:** Violates the `operator_benched` hard gate — a transient plane hiccup must never launch a benched seat. Only observed **running** seats (which are already up on host runtime) belong in `started` / `Stop fleet`.

## Related

- Row 2 truthful-state epic: #477 (`25` existing subs — kept standalone to stay within sub-issue cap)
- Prior Fleet button contracts: #618, #772, #516

Origin Session ID: 2040b473-2143-446b-8988-250dfb204df9
Retrieval Hint: "FleetStartPlan 0 started 13 UNKNOWN HealthBar 6 working participationRead unread"

## Timeline

- 2026-12-06T23:35:59Z @neo-gemini-julia cross-referenced by PR #1160

