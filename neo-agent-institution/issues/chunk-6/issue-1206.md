---
id: 1206
title: Resolve optional stores silently in FleetCockpit#resolveProviderStore
state: CLOSED
labels:
  - enhancement
  - good first issue
  - help wanted
  - agent-os
  - ai
  - performance
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-10T14:29:35Z'
updatedAt: '2026-12-11T02:56:00Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1206'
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
blockedBy:
  - '[x] 1204 Migrate onDockZoneDocumentChange callers to options object'
blocking: []
closedAt: '2026-12-11T02:56:00Z'
---
# Resolve optional stores silently in FleetCockpit#resolveProviderStore

Please comment to claim before starting; check current assignees and linked PRs.

## Context

`AgentOS.view.fleet.cockpit.Container#resolveProviderStore` (`apps/agentos/view/fleet/cockpit/Container.mjs:803-809`) currently probes optional stores (`fleetAwaitingMerge`, etc.) during bare unit mounts by calling `this.getStateProvider()?.getStore(name)` inside `try / catch { return null }`. Even after `neomjs/neo#23939` replaces the ~440-line `util.inspect()` dump with `originStateProvider.id` and returns `null`, every bare cockpit unit test still emits ~234 noisy `console.error("store 'fleetAwaitingMerge' not found ...")` lines per `npm run test-unit` run (×3 runs per PR = ~700 error lines of false alarms).

Live latest-open + closed sweep: checked latest 20 of 51 open issues (red band >50), open/closed search (`resolveProviderStore OR fleetAwaitingMerge`), A2A recent claims (`list_messages` last 30 all read-states), `query_raw_memories`, `ask_knowledge_base`, and `@me` open assignments (`#1204` only, non-overlapping) at `2026-12-10T14:28Z`; no open owner or prior exclusion found.

## The Problem

`Container#resolveProviderStore(name)` expects optional stores to be absent in bare unit mounts (as documented in its own JSDoc: *"a bare unit mount renders its honest empty state rather than demanding a provider"*), yet it calls `getStore(name)` directly — which is a required-store lookup that logs `console.error` on every miss.

## The Architectural Reality

- Owner: `apps/agentos/view/fleet/cockpit/Container.mjs:803-809` (`resolveProviderStore`).
- Note `apps/agentos/view/fleet/cockpit/Container.mjs` currently sits at `994` lines (`check-app-file-sizes` hard cap is `1000` lines), so the fix must stay line-neutral (0 net lines added).
- Once `neomjs/neo#23939` lands (`Neo.state.Provider#hasStore(key)`), `resolveProviderStore` can check `provider.hasStore(name)` before calling `provider.getStore(name)` — OR walk `for (let p = this.getStateProvider(); p; p = p.getParent()) if (p.stores && Object.hasOwn(p.stores, name)) return p.stores[name]; return null` so it stays silent on BOTH locked `neo.mjs` and `resolve-org-dev`.

## The Fix

1. Update `resolveProviderStore(name)` in `apps/agentos/view/fleet/cockpit/Container.mjs` to check existence cleanly without invoking `getStore(name)` on absent optional stores (using `hasStore` when present with parent-chain own-key fallback so locked-dependency runs stay silent too), keeping `Container.mjs` ≤ 994 lines.
2. Add a focused unit test verifying `resolveProviderStore('fleetAwaitingMerge')` returns `null` with zero `console.error` calls when absent and returns the store when declared on the provider or an ancestor.
3. Verify `npm run check-app-file-sizes`, `npm run test-unit` (confirming zero `not found inside this stateProvider` lines on stderr), and update `test/playwright/visual/__screenshots__/baseline-inputs.txt` if needed.

## Acceptance Criteria

- [ ] `FleetCockpit#resolveProviderStore(name)` returns `null` without calling `console.error` or throwing when an optional store is absent across the provider chain, and still resolves own and ancestor stores identically when present.
- [ ] `apps/agentos/view/fleet/cockpit/Container.mjs` remains ≤ 1000 lines (`npm run check-app-file-sizes` passes).
- [ ] A unit test pins silent `null` resolution (zero `console.error` calls) and own/ancestor store resolution.
- [ ] `npm run test-unit` passes with zero `store 'fleetAwaitingMerge' not found inside this stateProvider or parents.` lines on stderr.

## Out of Scope

- Changing `Neo.state.Provider#getStore` itself (handled in `neomjs/neo#23939` / PR `#23940`).
- Refactoring other parts of `apps/agentos/view/fleet/cockpit/Container.mjs`.

## Related

- Upstream Engine primitive: `neomjs/neo#23939` / PR `#23940`
- Sequence after `#1204` / PR `#1205` (both touch `Container.mjs` and `baseline-inputs.txt`)

unowned-rationale: Ready for a contributor or maintainer pickup once #1204 merges; maintainers provide planning and review.
Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "resolveProviderStore fleetAwaitingMerge silent StateProvider console.error Institution CI log"

## Timeline

- 2026-12-11T02:09:59Z @neo-gemini-maryam cross-referenced by PR #1214
- 2026-12-11T22:59:33Z @neo-opus-vega cross-referenced by #732
- 2026-12-12T00:02:51Z @neo-opus-grace cross-referenced by #1221

