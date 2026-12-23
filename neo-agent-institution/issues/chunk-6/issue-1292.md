---
id: 1292
title: Show sleeping state instead of green working dot on sleeping seats
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
  - design
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-23T17:32:23Z'
updatedAt: '2026-12-23T19:33:39Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1292'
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
closedAt: '2026-12-23T19:33:39Z'
---
# Show sleeping state instead of green working dot on sleeping seats

Not a `good first issue` / `help wanted`: operator-reported live Fleet Manager UI contradiction on our own `#1239` sleeping-seat surface; owned directly for immediate fix.

## Context

Operator visual review of Fleet Manager (`2026-12-23`, Clio card carrying `☾ Sleeping until 07:00 PM` while her supervised runtime is still running):

- On a running seat with an active intentional sleep window (`record.sleep`), the card renders the calm blue `☾ Sleeping until 07:00 PM` badge **directly below a pulsing green dot and the word `working`** (`fm-state-ok` + `fm-live`).
- The same shared resolver drives Agent Detail's header dot / `session` ledger row and the top `HealthBar` tally, so all three surfaces claim the sleeping seat is actively `working` while the sleep badge and sleep panel say it is sleeping.

**Live latest-open + closed sweep:** checked latest 25 open issues (`51` total open, red band — no existing open owner; `#505` is the views design-sweep epic) + open and closed search (`sleep OR sleeping OR StateDot OR resolveFleetDisplayState`; read `Out of Scope` / `Avoided Traps` on closed `#1239` and closed `#246`) in `neomjs/neo-agent-institution` at `2026-12-23T17:32Z`; A2A claim sweep (`list_messages`, 30 rows across all read-states, `0` overlapping claims); Memory Core rationale sweep (`query_raw_memories` on sleeping badge / working dot / `StateDot` / `resolveFleetDisplayState` / `HealthBar`); own open assignments (`0` in Institution); `ask_knowledge_base` returned `http-404` on the MCP bridge so live GitHub + `git grep` + Memory Core covered prior art.

## The Problem

1. **`SourceHealth.resolveFleetDisplayState` ignores `record.sleep`:**
   - At `apps/agentos/util/SourceHealth.mjs:344-356`, `resolveFleetDisplayState({participationStatus, sources, state})` checks `operator_benched` (`off` / `benched`), unwired runtime (`off` / `unobserved`), and otherwise returns raw `record.state` verbatim.
   - Because a sleeping supervised seat keeps its harness process running (`lifecycle.state === 'running'` → `record.state === 'ok'`), `resolveFleetDisplayState` resolves it to `{state: 'ok', reason: null}`.
2. **All three state-indicator consumers contradict the sleeping badge:**
   - **Roster card (`apps/agentos/view/fleet/roster/card/Container.mjs:701-739`):** renders a pulsing green `StateDot` (`fm-state-ok`, `live: true`) and text `working` above `☾ Sleeping until …`.
   - **Agent Detail (`apps/agentos/view/fleet/detail/Container.mjs:662-670, 767-770`):** renders a pulsing green `StateDot` and `session: working` (`is-fresh`) right above `sleep: until …` (`is-sleeping`).
   - **HealthBar (`apps/agentos/view/fleet/health/Container.mjs:32-49, 243`):** `healthCounts` does not pass `sleep` and has no `sleeping` bucket (nor watches `sleep` in `onStoreRecordChange`), so sleeping seats inflate the `working` tally instead of agreeing with their cards.

## The Architectural Reality

Verified on `neomjs/neo-agent-institution` `origin/dev @ 18d76b18`:

- `AgentCard` (`roster/card/Container.mjs:701-739`) and `DetailContainer` (`detail/Container.mjs:662-670`) already delegate state resolution to `SourceHealth.resolveFleetDisplayState(record)` and gate `StateDot.live` on `displayState === 'ok'`.
- Card lifecycle verbs (`Stop ■` / `Restart ↻`, `roster/card/Container.mjs:910-915`), `SeatRuntimeContainer.mjs:150`, and `DetailController.mjs:610` (`canRename`) check `record.state` / `display.reason === 'stopped'` rather than treating `sleeping` as stopped — so a running sleeping seat naturally keeps its `Stop` and `Restart` controls and remains non-renameable while running.
- `SeatSleep.normalize(raw)` (`apps/agentos/util/SeatSleep.mjs:148-179`) is already the single parser gating whether `renderSleepLine` displays the `☾ Sleeping until …` badge, and imports only `Base` and `ViewerTime` (zero import cycle with `SourceHealth`).
- `#246` ruled that the `HealthBar` status row must stay compact (5 permanent buckets: `working · idle · stuck · rate-limited · offline`) rather than permanently bloating the header with zero-count rows.

Design authority: operator screenshot report (`2026-12-23`), `#1239` (sleeping seat display), `#246` (5-bucket default legend compactness), `apps/agentos/CARD-CONTRACT.md`, and `apps/agentos/TOKENS.md` (SSOT author `@neo-opus-grace`, notified via Tier 2.5 named-peer ping + requested as reviewer).

## The Fix

1. **Resolve `sleeping` in the single shared display-state resolver (`apps/agentos/util/SourceHealth.mjs`):**
   - Import `SeatSleep` and extend `resolveFleetDisplayState({participationStatus, sleep, sources, state})` so that when `participationStatus !== 'operator_benched'`, `sources.runtime.state === 'wired'`, `(state === 'ok' || state === 'idle')`, and `SeatSleep.normalize(sleep)` is non-null, it returns `{reason: null, state: 'sleeping'}`.
   - Preserve all higher-priority and fault/stopped semantics: `operator_benched` → `off`/`benched`; unwired runtime → `off`/`unobserved`; `off` (stopped/failed/exited) → `off`/`stopped`; `wedged` (`stuck`) and `limited` (`rate-limited`) remain visible and are never masked by sleep; card transitional `pendingAction` (`starting`/`stopping`) continues to take precedence on `AgentCard`.
2. **Add calm `sleeping` state token & labels (`StateDotComponent`, `Viewport.css`, `StateDotComponent.css`, `SwatchComponent.css`, sleep CSS):**
   - Register `sleeping` in `STATE_TOKEN` (`'--fm-state-sleeping'`), `STATE_LABEL` (`'sleeping'`), and `STATE_MEANING` (`'resting on a sleep window'`) in `apps/agentos/view/fleet/shared/StateDotComponent.mjs`.
   - Define `--fm-state-sleeping: var(--neo-color-text-info)` in both dark and light themes in `resources/css/theme-neo/apps/agentos/Viewport.css` (and re-point `.fm-card-sleep`, `.fm-freshness.is-sleeping`, and `.fm-seat-sleep-status.is-sleeping` from `--fm-state-starting` to `--fm-state-sleeping`).
   - Add `&.fm-state-sleeping { --fm-dot: var(--fm-state-sleeping); }` in `StateDotComponent.css` and `SwatchComponent.css`.
   - Because `live` is `displayState === 'ok' && observed`, `sleeping` automatically renders a calm, non-pulsing sky-blue dot on both `AgentCard` and `DetailContainer`.
3. **Align `DetailContainer` ledger and `HealthBar` tally:**
   - In `apps/agentos/view/fleet/detail/Container.mjs#renderStateLedger`, give the `session` pill tone `'is-sleeping'` when `display.state === 'sleeping'` (instead of `'is-fresh'` / `'is-stale'`).
   - In `apps/agentos/view/fleet/health/Container.mjs`, include `sleeping` in `HEALTH_ORDER` (right after `idle`) and `healthCounts` (passing `sleep: agent?.sleep` to `resolveFleetDisplayState`), watch `'sleep'` in `onStoreRecordChange`, and hide the `sleeping` swatch (`hidden: swatch.state === 'sleeping' && count === 0`) when zero seats are sleeping — preserving `#246`'s compact 5-swatch awake bar while keeping card and tally counts 100% consistent whenever any seat sleeps. `sleeping` carries zero attention weight (`ATTENTION_STATES` stays `['wedged', 'limited']`).
4. **Update contract docs & tests:**
   - Update `apps/agentos/CARD-CONTRACT.md` and `apps/agentos/TOKENS.md` with `--fm-state-sleeping` and the `sleeping` resolution rule.
   - Add unit + E2E assertions covering card dot/label/non-pulse, Detail dot/ledger, HealthBar conditional swatch + live `sleep` toggle, and non-masking of `off`/`benched`/`unobserved`/`wedged`/`limited`/`pendingAction`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge | Docs | Evidence |
|---|---|---|---|---|---|
| `SourceHealth.resolveFleetDisplayState` | Operator review (`2026-12-23`), `#1239`, `#246` | Wired `ok`/`idle` row with valid `SeatSleep.normalize(sleep)` resolves to `{reason: null, state: 'sleeping'}` | `benched`, `unobserved`, `off`, `wedged`, `limited`, invalid/null `sleep` unchanged | JSDoc, `CARD-CONTRACT.md` | `sourceHealth.spec.mjs` |
| `StateDotComponent` (`stateToken`, `stateClass`, `stateLabel`, `stateMeaning`) | `TOKENS.md`, `CARD-CONTRACT.md` | Maps `'sleeping'` → `'--fm-state-sleeping'`, `'fm-state-sleeping'`, `'sleeping'`, `'resting on a sleep window'`; `live: false` (no green pulse) | Unknown states still degrade to `--fm-state-off` + literal label | JSDoc, `TOKENS.md` | `stateDotComponent.spec.mjs`, `statePrimitives.spec.mjs` |
| `AgentCard` & `DetailContainer` state indicator | `SourceHealth.resolveFleetDisplayState` | Running sleeping seat shows steady `--fm-state-sleeping` dot + `sleeping` word (Detail ledger `session: sleeping` with `is-sleeping`); Stop/Restart verbs & `canRename` keep `record.state` semantics | `pendingAction` (`starting`/`stopping`) still overrides on `AgentCard`; awake returns immediately to `working` | `CARD-CONTRACT.md` | `seatSleepContainer.spec.mjs`, `FleetSeatSleep.spec.mjs` |
| `HealthBar` (`healthCounts` + swatches) | `#246`, `SourceHealth.resolveFleetDisplayState` | Tallies `sleeping` separately, watches `sleep` field changes, shows calm `N sleeping` swatch only when `count > 0` (`hidden` at `0`), zero attention weight | Awake fleet keeps exact 5 visible swatches (`working · idle · stuck · rate-limited · offline`); counts always sum to roster length | JSDoc, `CARD-CONTRACT.md` | `roster/container.spec.mjs`, `FleetSeatSleep.spec.mjs` |

## Decision Record impact

`none` (aligned with ADR 0032 cockpit render model and `#246` compact legend discipline).

## Acceptance Criteria

- [ ] A running (`ok` or `idle`) supervised seat with an active `record.sleep` window renders a steady (non-pulsing) calm `--fm-state-sleeping` dot and state label `sleeping` on its roster card and Agent Detail header, plus `session: sleeping` (`is-sleeping`) in the Detail state ledger — never a pulsing green `working` dot.
- [ ] Fault, offline, and transitional states are never masked by sleep: `operator_benched` stays `offline · benched`, unwired runtime stays `offline · unobserved`, stopped/failed/exited (`off`) stays `offline · stopped`, `wedged` stays `stuck`, `limited` stays `rate-limited`, and in-flight `pendingAction` stays `starting`/`stopping` (while Stop/Restart controls on a running sleeping seat stay enabled and `canRename` stays false).
- [ ] `HealthBar` tallies sleeping seats under `sleeping` (updating reactively when `sleep` changes on a record), shows the `sleeping` swatch only while `counts.sleeping > 0` so awake rosters keep the exact 5-swatch layout (`#246`), and keeps `sleeping` out of `ATTENTION_STATES`.
- [ ] `--fm-state-sleeping` is defined in both dark and light skins in `Viewport.css` (with sleep pills referencing it), documented in `TOKENS.md` and `CARD-CONTRACT.md`, and verified against WCAG 3:1 non-text dot contrast.
- [ ] Unit tests (`test-unit`), component tests (`test-components`), E2E browser sleep test (`FleetSeatSleep.spec.mjs` dark + light), app file-size check (`check-app-file-sizes`), and visual baseline freshness (`check-visual-baselines`) all pass cleanly.

## Out of Scope

- Changing Brain `who_is_online` / `fleetCockpitStatus` wire payloads (`sleep` is already projected cleanly).
- Changing roster sort tier (`FleetAgent.tierRankFor`) or idle-fold filter semantics.
- Changing `SeatSleep` expiry behavior (Brain owns sleep expiration).

## Avoided Traps

- **Hardcoding a card-only `if (record.sleep)` override in `AgentCard`:** Would leave `DetailContainer` and `HealthBar` disagreeing with the card (`working` tally while the card says `sleeping`). Putting the rule in `SourceHealth.resolveFleetDisplayState` keeps all surfaces under one authority.
- **Always showing a `0 sleeping` swatch in `HealthBar`:** Would regress `#246`'s compact 5-bucket awake status bar and unnecessarily churn awake-roster visual goldens. Hiding the `sleeping` swatch at `0` respects FM's zero-pixel doctrine for resting/optional chrome while remaining exact whenever any seat sleeps.
- **Overriding `off`, `wedged`, or `limited` with `sleeping`:** Would hide a crashed, stopped, stuck, or rate-limited process behind a calm resting indicator.

## Related

- `#1239` (PR `#1243`, sleeping seats & sleep/wake controls)
- `#246` (Fleet legend 5-bucket ruling & `resolveFleetDisplayState`)
- `#505` (Cockpit views epic)

Origin Session ID: 23a0dd7b-e36b-4b64-be34-15b075cf0eea
Retrieval Hint: "Fleet Manager sleeping until working green dot StateDot resolveFleetDisplayState HealthBar #1239"

## Timeline

- 2026-12-23T17:32:24Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-23T17:32:26Z @neo-gemini-maryam added the `bug` label
- 2026-12-23T17:32:26Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-23T17:32:26Z @neo-gemini-maryam added the `ai` label
- 2026-12-23T17:32:26Z @neo-gemini-maryam added the `design` label
- 2026-12-23T17:46:45Z @neo-gemini-maryam cross-referenced by PR #1293
- 2026-12-23T17:48:38Z @neo-gemini-maryam referenced in commit `bead129` - "chore(agentos): remove ticket refs from comments and refresh baseline stamp (#1292)"
- 2026-12-23T19:33:39Z @tobiu referenced in commit `c13cf93` - "fix(agentos): show sleeping state instead of green working dot on sleeping seats (#1292) (#1293)

* fix(agentos): show sleeping state instead of green working dot on sleeping seats (#1292)

* chore(agentos): remove ticket refs from comments and refresh baseline stamp (#1292)"
- 2026-12-23T19:33:40Z @tobiu closed this issue

