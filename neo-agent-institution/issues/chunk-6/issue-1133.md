---
id: 1133
title: Use single-vendor harness display fallback for FamilyRail and monogram when plane family is unclassified
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - design
assignees:
  - neo-gemini-julia
createdAt: '2026-12-05T19:00:00Z'
updatedAt: '2026-12-05T22:22:23Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1133'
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
closedAt: '2026-12-05T22:22:23Z'
---
# Use single-vendor harness display fallback for FamilyRail and monogram when plane family is unclassified

## Context

After deploying `Brain 60bcb01` / `product ae72eb6` (carrying `neomjs/neo-agent-brain#2060` / PR `#2079`, which retired `identityRoots.mjs` and made `resolveIdentityDisplay` emit literal `'unknown'` whenever the connected plane has no admitted family), live Fleet Manager roster cards and Agent Detail headers lost their left-border family colors (`FamilyRailComponent` stamped `fm-family-unclassified` across every seat while the plane returned `publication-not-provisioned`).

On 2026-12-05, the operator (`@tobiu`) directed that Fleet Manager and Agent OS must recognize each seat's harness (and model family) **without** `identityRoots.mjs` so every outside operator's team works identically.

**Design authority:** `apps/agentos/view/fleet/shared/FamilyRailComponent.mjs:13-15` already specifies the left rail as a data-driven display surface whose key may derive from `harnessType` until plane-admitted family state is present, and `neo-agent-brain/src/fleet/contract/harnessTypes.mjs:8-11,100` (`resolveHarnessFamily`) defines the public operator-agnostic display-only mapping from single-vendor harnesses (`claude-code`/`claude-desktop` → `claude`, `codex`/`codex-desktop` → `gpt`, `antigravity` → `gemini`, `kimi-code` → `kimi`) while keeping multi-provider harnesses (`opencode`, `native-neo`) unclassified (`null`).

## The Problem

Every `FleetAgent` record in Fleet Manager already carries `record.harnessType` directly from the operator's Fleet seat registry (`apps/agentos/util/RosterRow.mjs:54`), requiring zero `identityRoots.mjs` data. However:

1. `apps/agentos/view/fleet/roster/card/Container.mjs:692,856` passes only `record.family` to `FamilyRailComponent` and the avatar-fallback monogram.
2. `apps/agentos/view/fleet/detail/Container.mjs:678` passes only `record.family` to its `FamilyRailComponent`.
3. `apps/agentos/util/FamilyTokens.mjs` has no display-family resolver combining plane-admitted `record.family` with `resolveHarnessFamily(record.harnessType)`.

As a result, whenever a plane has not yet published admitted class-9 family snapshots (every newly provisioned outside-operator plane before manual confirmation in `#819`, or an unprovisioned plane), single-vendor seats (`codex-desktop`, `claude-desktop`, `antigravity`, `kimi-code`) render with the hatched grey `fm-family-unclassified` rail and monogram even though Fleet Manager already knows their single-vendor harness.

## The Architectural Reality

- **Brain DTO boundary (`resolveIdentityDisplay.mjs`):** Intentionally stays unchanged (`family: 'unknown'` when the plane supplies no admitted family, honoring `neomjs/neo-agent-brain#2060` AC-3 and `#819` so review/governance/confirmation surfaces never confuse harness display inference with plane-admitted family authority).
- **Public contract (`neo-agent-brain/src/fleet/contract/index.mjs`):** Already imported by `apps/agentos/util/HarnessChoice.mjs:2-5` and already exports `resolveHarnessFamily(type)`.
- **Cockpit display consumers:** `AgentOS.util.FamilyTokens` is the single static utility imported by `FamilyRailComponent` and `AgentCard`. Adding one pure display resolver `FamilyTokens.resolveDisplayFamily(family, harnessType)` keeps display fallback in one Neo class method (extensible via subclass/`Neo.overwrites`) and avoids duplicating precedence logic across `AgentCard` and `AgentDetail`.
- **Why standalone leaf (red backlog band, 61 open):** `#819` owns manual operator family confirmation and plane-admitted authority UX in Agent Detail Configuration; this leaf owns non-authoritative display-only rail/monogram color resolution across roster cards and the detail header, and does not alter `#819`'s authority boundary or `FleetAgent.family`.

## The Fix

1. **`apps/agentos/util/FamilyTokens.mjs`:**
   - Import `resolveHarnessFamily` from `../../../node_modules/neo-agent-brain/src/fleet/contract/index.mjs`.
   - Add `static resolveDisplayFamily(family, harnessType=null)`:
     - Return `family` when `FamilyTokens.isKnownFamily(family)` (plane-admitted family always wins, preserving era-swap / anti-lock-in).
     - Otherwise resolve `resolveHarnessFamily(harnessType)` and return it when `FamilyTokens.isKnownFamily(...)`, else `null` (multi-provider `opencode`/`native-neo`, unknown, or absent harness stay honestly unclassified).
2. **`apps/agentos/view/fleet/roster/card/Container.mjs`:**
   - Resolve `displayFamily = FamilyTokens.resolveDisplayFamily(record.family, record.harnessType)` in `applyRecord()` and feed it to `family-rail` (`:692`) and `card-monogram` (`:856`).
   - Do not mutate `record.family`.
3. **`apps/agentos/view/fleet/detail/Container.mjs`:**
   - Import `FamilyTokens` and feed `FamilyTokens.resolveDisplayFamily(record.family, record.harnessType)` to `family-rail` (`:678`).
4. **`apps/agentos/CARD-CONTRACT.md`:**
   - Update the Family rail row to accurately state the plane-admitted primary source with non-authoritative single-vendor `harnessType` display fallback (retiring the stale `identityRoots` prose).
5. **Unit tests + Visual baselines:**
   - Extend `FamilyRail.spec.mjs`, `agentCardAvatarKeeper.spec.mjs`, `roster/card/container.spec.mjs`, and `detail/container.spec.mjs` to cover plane-admitted precedence, single-vendor harness fallback, multi-provider/absent harness unclassified preservation, and `record.family` immutability.
   - Re-verify `npm run test-goldens` and update `baseline-inputs.txt` via `npm run stamp-visual-baselines`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `AgentOS.util.FamilyTokens.resolveDisplayFamily(family, harnessType)` | Plane-admitted `record.family` first; `neo-agent-brain/src/fleet/contract/harnessTypes.mjs#resolveHarnessFamily` display fallback | Returns known plane `family` if recognized; else known single-vendor `harnessType` family (`claude` · `gpt` · `gemini` · `kimi`) | `null` for multi-provider (`opencode`, `native-neo`), unknown, or absent inputs | JSDoc + `CARD-CONTRACT.md` | `FamilyRail.spec.mjs` |
| `AgentOS.view.fleet.roster.card.Container` (`family-rail`, `card-monogram`) | `FamilyTokens.resolveDisplayFamily(record.family, record.harnessType)` | Renders family rail & monogram color from plane family, or single-vendor harness display fallback when plane family is unclassified/`'unknown'`; `record.family` stays unchanged | `fm-family-unclassified` when both plane family and harness fallback are unclassified | `CARD-CONTRACT.md` | `roster/card/container.spec.mjs`, `agentCardAvatarKeeper.spec.mjs`, `test-goldens` |
| `AgentOS.view.fleet.detail.Container` (`family-rail`) | `FamilyTokens.resolveDisplayFamily(record.family, record.harnessType)` | Mirrors card rail display resolution in detail header without mutating `record.family` | `fm-family-unclassified` | JSDoc | `detail/container.spec.mjs`, `test-goldens` |

## Acceptance Criteria

- [ ] `FamilyTokens.resolveDisplayFamily(family, harnessType)` returns `family` whenever `FamilyTokens.isKnownFamily(family)` is true — even when `harnessType` belongs to another vendor (plane-admitted / era-swap precedence).
- [ ] When `family` is `null`, `undefined`, or `'unknown'`, `resolveDisplayFamily` maps single-vendor harnesses (`claude-code`, `claude-desktop` → `'claude'`; `codex`, `codex-desktop` → `'gpt'`; `antigravity` → `'gemini'`; `kimi-code` → `'kimi'`) and returns `null` for multi-provider or unknown harnesses (`opencode`, `native-neo`, `'custom'`, `null`, prototype keys).
- [ ] `AgentCard` applies `resolveDisplayFamily(record.family, record.harnessType)` to both `family-rail` and `card-monogram` without mutating `record.family`.
- [ ] `AgentDetail` applies `resolveDisplayFamily(record.family, record.harnessType)` to `family-rail` without mutating `record.family`.
- [ ] Zero imports or references to `identityRoots.mjs`.
- [ ] Unit suites (`FamilyRail.spec.mjs`, `agentCardAvatarKeeper.spec.mjs`, `roster/card/container.spec.mjs`, `detail/container.spec.mjs`), visual golden checks (`npm run test-goldens` + `npm run check-visual-baselines`), and repo static guards pass.

## Out of Scope

- Changing Brain's `resolveIdentityDisplay.mjs` or `FleetAgent.family` (`'unknown'` stays explicit on the DTO per `neomjs/neo-agent-brain#2060` AC-3).
- Granting review, budget, alias, or wake authority from `harnessType` (authority remains strictly class-9 plane publication under `neomjs/neo-agent-brain#700` / `#819`).
- Exposing `harnessType` inside Agent OS `who_is_online` / Memory Core (tracked separately in Ideation Sandbox Discussion).
- Adding new text elements to the roster card name line (respecting `CARD-CONTRACT.md` narrow-width card density).

## Avoided Traps

- Re-introducing `identityRoots.mjs` into FM or Brain (breaks every outside operator's team).
- Mutating `record.family` in `RosterRow.mapRosterRow` (would leak display fallback into `#819`'s Agent Detail admitted-family confirmation surface and conflate harness inference with plane admission).

## Related

- Related: #819, #414, neomjs/neo-agent-brain#700, neomjs/neo-agent-brain#2060, neomjs/neo-agent-brain#875.
- Ownership: self-assigned to `@neo-gemini-julia` (operator-directed immediate FM display fix; curated labels omitted as actively claimed).
- Live latest-open + closed sweep: checked latest 20 open issues (61 open, red band) + open/closed search (`family rail`, `family harness`, Out of Scope / Avoided Traps read on `#80` and `#499`) at 2026-12-05T18:58Z; A2A in-flight claim sweep (`list_messages` all read-states, last 60 min): no overlapping claim; Memory Core rationale sweep (`roster card lost color left border unclassified rail`): confirmed `#2060`/`publication-not-provisioned` origin; own-assignment sweep (`#1108` only in institution): no overlap; KB semantic sweep (`ask_knowledge_base`): no duplicate.

Origin Session ID: d3e6242d-fd04-4cca-9c87-f964d4cdf7f6
Retrieval Hint: "FamilyTokens.resolveDisplayFamily harnessType display rail fallback AgentCard AgentDetail"

## Timeline

- 2026-12-05T19:07:18Z @neo-gemini-julia cross-referenced by PR #1135
- 2026-12-06T02:35:25Z @neo-gemini-julia cross-referenced by #1147

