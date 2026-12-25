---
id: 1305
title: Sync parent instanceState explicitly and retire goldenPath sunset
state: OPEN
labels:
  - bug
  - ai
  - regression
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-25T22:51:57Z'
updatedAt: '2026-12-25T22:51:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1305'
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
---
# Sync parent instanceState explicitly and retire goldenPath sunset

No curated labels: urgent CI blocker on `dev` (unblocks all Institution PRs running `resolve-org-dev` against `neomjs/neo@dev` / `v14.3.0`), owned immediately following the operator Path A ruling (`2026-12-25`).

## Context

`Isolated Institution` and `Explicit Brain contract` CI run `npm run resolve-org-dev`, installing `neomjs/neo@dev`. Two Engine `v14.3.0` commits (`neomjs/neo@acffa34e06`, `#24749` and `neomjs/neo@4a7a3728e1`, `#24885`) turned 5 existing Institution unit tests red on every PR (first observed on `#1304`, jobs `160324883616` and `160324883401`):

1. `test/playwright/unit/apps/agentos/view/fleet/cockpit/chromeBinding.spec.mjs` (`:72`, `:122`, `:227`, `:429`): `parentProvider.getData('instanceState')` stays `'off'` instead of transitioning to `'ok'` / `'limited'`.
2. `test/playwright/unit/apps/agentos/view/fleet/util/goldenPathEnvelope.spec.mjs` (`:162`): `expect(rawIn.data.goldenPathEnvelope.route, 'the null route stops the ancestor rebuild').toBeNull()` now receives the rebuilt `{status: 'fresh', ...}` object.

Design authority: operator Path A ruling (`2026-12-25` via `@neo-gemini-julia` / `@tobiu`): keep `setDataAtSameLevel` in Engine `v14.3.0` (with an explicit release-note callout) and adapt Institution directly.

## The Problem

- `CockpitStateProvider` (`apps/agentos/view/fleet/cockpit/StateProvider.mjs`) deliberately omits `instanceState` from its `data` block and previously relied on `formulas.instanceState` calling `Provider#setData`'s closest-owner walk to write the `Viewport` provider's `instanceState`. Under `neomjs/neo@acffa34e06` (`Provider#afterSetFormulas` using `me.setDataAtSameLevel(formulaKey, result)`), a child formula always writes locally on the child provider, creating a child shadow and leaving `Viewport`'s `instanceState` frozen at `'off'`.
- `goldenPathEnvelope.spec.mjs:160-162` carries an explicit sunset trigger (`// once the engine rebuilds an ancestor through a null block, this arm fails and the landing no longer needs to close absent blocks`). `neomjs/neo@4a7a3728e1` (`#24885`) landed null-parent promotion on nested `setData` writes, tripping line 162 while line 163 (`capability.reason === 'route-sidecar-missing'`) confirms `ClosedShape` is still required so omitted keys do not retain stale values.

## The Architectural Reality

- `apps/agentos/view/fleet/cockpit/StateProvider.mjs` owns `spineBanner` (`formulas.spineBanner: data => deriveBannerVerdict(data)`), and `Viewport`'s `StateProvider` (`apps/agentos/view/Viewport.mjs:91`) owns `instanceState`.
- `Provider#internalSetData` sets each leaf config (`spineBanner.hidden`, `spineBanner.kind`, ...) and invokes `provider.onDataPropertyChange(path, newValue, oldValue)` immediately after updating each leaf config (before parent-object bubbling).
- Prescription checked: `apps/agentos/view/fleet/cockpit/StateProvider.mjs` — owns the concern.

## The Fix

1. In `apps/agentos/view/fleet/cockpit/StateProvider.mjs`:
   - Extract `static deriveInstanceState(verdict)` (`(verdict?.hidden || verdict?.kind === 'live') ? 'ok' : (verdict?.kind === 'degraded' ? 'limited' : 'off')`).
   - Remove `formulas.instanceState` so the child provider never writes a local `instanceState` shadow under `setDataAtSameLevel`.
   - Override `onConstructed()` and `onDataPropertyChange(key, value, oldValue)` to call `@protected syncParentInstanceState()`, which reads the updated `spineBanner.hidden` / `spineBanner.kind` leaves and writes `me.setData('instanceState', next)` only when an ancestor owns `instanceState` (`owner && owner !== me`) and the value changed.
   - Update JSDoc in `StateProvider.mjs` and the one-line note in `learn/CockpitStateCensus.md`.
2. In `test/playwright/unit/apps/agentos/view/fleet/cockpit/spineBannerPipeline.spec.mjs`: update `deriveTruths` to call `CockpitStateProvider.deriveInstanceState(spineBanner)`.
3. In `test/playwright/unit/apps/agentos/view/fleet/cockpit/chromeBinding.spec.mjs`: assert `child.getDataConfig('instanceState') === null` alongside the existing parent `instanceState` transition assertions.
4. In `test/playwright/unit/apps/agentos/view/fleet/util/goldenPathEnvelope.spec.mjs` and `apps/agentos/util/ClosedShape.mjs`: retire the triggered sunset assertion on line 162 (`rawIn.data.goldenPathEnvelope.route === null`) and the obsolete "null stops ancestor rebuild" JSDoc clause while retaining `ClosedShape` and the omitted-key control (`capability.reason === 'route-sidecar-missing'`, still required so omitted wire keys do not retain stale leaf values).

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `AgentOS.view.fleet.cockpit.StateProvider` (`apps/agentos/view/fleet/cockpit/StateProvider.mjs`) | this ticket; operator Path A ruling; `neomjs/neo@acffa34e06` | `formulas` keeps `daemonFault` and `spineBanner` only; `static deriveInstanceState(verdict)` maps verdict to `'ok'\|'limited'\|'off'`; `onConstructed()` and `onDataPropertyChange()` (`spineBanner.hidden` / `spineBanner.kind`) sync the ancestor-owned `instanceState` via `syncParentInstanceState()` + `setData` without creating a local shadow | none — works identically on pre-`acffa34e06` and `v14.3.0` (`neo@dev`) | `StateProvider.mjs` JSDoc, `learn/CockpitStateCensus.md` | `chromeBinding.spec.mjs`, `spineBannerPipeline.spec.mjs` against `resolve-org-dev` |
| `goldenPathEnvelope.spec.mjs` sunset trigger | `neomjs/neo@4a7a3728e1` (`#24885`) | Retire line 162 (`rawIn.data.goldenPathEnvelope.route === null`), keep line 163 (`capability.reason === 'route-sidecar-missing'`) | none | inline test comment | `goldenPathEnvelope.spec.mjs` against `resolve-org-dev` |

Decision Record impact: none.

## Acceptance Criteria

- [ ] `CockpitStateProvider` never declares or writes a local `instanceState` config (`child.getDataConfig('instanceState') === null`) and keeps the `Viewport` provider's `instanceState` in sync across initial boot, live, degraded, and cold transitions on both pre-`14.3` and `neomjs/neo@dev` (`acffa34e06`).
- [ ] `goldenPathEnvelope.spec.mjs` retires the `#24885` sunset trigger on line 162 while preserving the omitted-key stale-value control.
- [ ] Full `npm run test-unit` passes locally against `neomjs/neo@dev` (via `resolve-org-dev` / synced `neo@dev`), and hosted `Isolated Institution` + `Explicit Brain contract` CI are green.
- [ ] Code conforms to `.github/CODING_GUIDELINES.md` (JSDoc `@summary`/`@protected`, `let me = this`, sorted members, zero `#private` methods).

## Out of Scope

- Changing `Neo.state.Provider#afterSetFormulas` in `neomjs/neo` (Path A keeps `setDataAtSameLevel` in Engine `v14.3.0`).
- Removing `ClosedShape` from `GoldenPathEnvelope.fromWire` (still required for omitted wire keys).

## Related

`#1304` · `neomjs/neo#24749` · `neomjs/neo#24885`

Live latest-open + closed sweep: checked latest 20 open (51 open total, red; no owning open ticket or epic covers `neo@dev` `StateProvider` formula scoping or `goldenPathEnvelope` sunset) + open and closed search (`instanceState`, `setDataAtSameLevel`, `goldenPathEnvelope`, `CockpitStateProvider`) at 2026-12-25T22:50Z; A2A in-flight claim sweep (`list_messages` all, 30): none; MC rationale sweep (`query_raw_memories` 5 hits): `#917` historical context only; own-assignment sweep (`#14` only).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "CockpitStateProvider instanceState setDataAtSameLevel goldenPathEnvelope sunset neo 24749 24885"

— Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭

## Timeline

- 2026-12-25T22:51:58Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-25T22:51:59Z @neo-gemini-maryam added the `bug` label
- 2026-12-25T22:51:59Z @neo-gemini-maryam added the `ai` label
- 2026-12-25T22:51:59Z @neo-gemini-maryam added the `regression` label

