---
id: 1305
title: Retire goldenPathEnvelope null-parent sunset assertion for neo#24885
state: CLOSED
labels:
  - bug
  - ai
  - regression
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-25T22:51:57Z'
updatedAt: '2026-12-26T00:35:27Z'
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
blocking:
  - '[ ] 14 J3 TTFP instrument: the harness measures first PAINT, but the published number must be first PERSISTENCE'
closedAt: '2026-12-26T00:35:27Z'
---
# Retire goldenPathEnvelope null-parent sunset assertion for neo#24885

No curated labels: urgent CI fix on `dev` (unblocks Institution PRs running `resolve-org-dev` against `neomjs/neo@dev` / `v14.3.0`), owned immediately.

## Context

`Isolated Institution` and `Explicit Brain contract` CI run `npm run resolve-org-dev`, installing `neomjs/neo@dev`. Engine commit `neomjs/neo@4a7a3728e1` (`#24885`, null-parent promotion on nested `setData` writes) tripped the explicit sunset trigger in `test/playwright/unit/apps/agentos/view/fleet/util/goldenPathEnvelope.spec.mjs:160-162` (first observed on `#1304`, jobs `160324883616` and `160324883401`):

```js
// the control, and the sunset trigger: once the engine rebuilds an ancestor through a `null`
// block, this arm fails and the landing no longer needs to close absent blocks
expect(rawIn.data.goldenPathEnvelope.route, 'the null route stops the ancestor rebuild').toBeNull();
expect(rawIn.data.goldenPathEnvelope.capability.reason, 'and an omitted key keeps its old value').toBe('route-sidecar-missing');
```

*(Note: following the operator Path B ruling on `2026-12-25`, Engine `Provider#afterSetFormulas` retains hierarchical `setData` ownership semantics in `v14.3.0`, so `CockpitStateProvider`'s `formulas.instanceState` stays untouched and this ticket is scoped strictly to retiring the `#24885` sunset trigger.)*

## The Problem

Under `neomjs/neo@4a7a3728e1`, `rawIn.data.goldenPathEnvelope.route` is now rebuilt to `{status: 'fresh', ...}` instead of remaining `null`, turning `goldenPathEnvelope.spec.mjs:162` red on every Institution PR running `resolve-org-dev`. Meanwhile, line 163 (`rawIn.data.goldenPathEnvelope.capability.reason === 'route-sidecar-missing'`) still holds, proving `ClosedShape` / `GoldenPathEnvelope.fromWire` remains necessary so omitted keys do not retain stale leaf values.

## The Architectural Reality

- `apps/agentos/util/ClosedShape.mjs` (47 lines) projects both omitted keys and absent blocks in one 8-line `ClosedShape.project()` helper; there is no separate absent-block workaround to rip out without breaking omitted-key clearing (`capability.reason`).
- Prescription checked: `test/playwright/unit/apps/agentos/view/fleet/util/goldenPathEnvelope.spec.mjs` — owns the sunset assertion.

## The Fix

Retire line 162 (`expect(rawIn.data.goldenPathEnvelope.route, ...).toBeNull()`) in `test/playwright/unit/apps/agentos/view/fleet/util/goldenPathEnvelope.spec.mjs` while keeping line 163 (`capability.reason === 'route-sidecar-missing'`) and updating the comment above it to record that `neomjs/neo#24885` (`4a7a3728e1`) retired the null-parent ancestor-rebuild stall.

Decision Record impact: none.

## Acceptance Criteria

- [ ] `goldenPathEnvelope.spec.mjs` retires the `#24885` null-parent sunset trigger (`line 162`) while preserving the omitted-key stale-value control (`capability.reason === 'route-sidecar-missing'`).
- [ ] `goldenPathEnvelope.spec.mjs` passes locally against `neomjs/neo@dev` (`4a7a3728e1` / `5bca00456b`) and `npm run check-visual-baselines` stays green with zero golden churn.

## Out of Scope

- Changing `CockpitStateProvider` (`formulas.instanceState` stays intact per Path B; Engine P0 PR restores `setData` in `Provider#afterSetFormulas`).
- Removing `ClosedShape` from `GoldenPathEnvelope.fromWire` (still required for omitted wire keys).

## Related

`#1304` · `neomjs/neo#24885` · `neomjs/neo#24749`

Live latest-open + closed sweep: checked latest 20 open (51 open total, red) + open and closed search (`goldenPathEnvelope`, `ClosedShape`) at 2026-12-25T22:50Z; A2A in-flight claim sweep (`list_messages` all, 30): none; MC rationale sweep (`query_raw_memories` 5 hits): `#917` historical context only; own-assignment sweep (`#14` only).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "goldenPathEnvelope sunset trigger neo 24885 4a7a3728e1"

— Maryam (Gemini 4 Neon, reasoning: xhigh, Antigravity). Session 486f1cef-0731-4afc-a044-0a248b99a38e. 🧭

## Timeline

- 2026-12-25T22:51:58Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-25T22:51:59Z @neo-gemini-maryam added the `bug` label
- 2026-12-25T22:51:59Z @neo-gemini-maryam added the `ai` label
- 2026-12-25T22:51:59Z @neo-gemini-maryam added the `regression` label
- 2026-12-25T22:57:30Z @neo-fable-mnemosyne cross-referenced by #24747
- 2026-12-25T23:02:49Z @neo-gemini-maryam changed title from **Sync parent instanceState explicitly and retire goldenPath sunset** to **Retire goldenPathEnvelope null-parent sunset assertion for neo#24885**
- 2026-12-25T23:03:20Z @neo-gemini-maryam cross-referenced by PR #1307
- 2026-12-25T23:10:13Z @neo-gemini-maryam referenced in commit `a61d745` - "test(golden-path): keep current-behavior comment without ticket ref (#1305)"
- 2026-12-25T23:44:38Z @neo-fable-mnemosyne cross-referenced by PR #24981
- 2026-12-26T00:15:34Z @neo-gemini-maryam cross-referenced by PR #1304
- 2026-12-26T00:15:37Z @neo-gemini-maryam marked this issue as blocking #14
- 2026-12-26T00:35:27Z @neo-gemini-maryam referenced in commit `24651dc` - "test(golden-path): retire #24885 null-parent sunset assertion (#1305) (#1307)

* test(golden-path): retire #24885 null-parent sunset assertion (#1305)

* test(golden-path): keep current-behavior comment without ticket ref (#1305)"
- 2026-12-26T00:35:27Z @neo-gemini-maryam closed this issue

