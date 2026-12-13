---
id: 2107
title: Use version-free launcher commands for Codex wake and helper hooks
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
  - security
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-05T14:42:00Z'
updatedAt: '2026-12-05T18:28:19Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2107'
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
blockedBy:
  - '[x] 1126 Keep Codex hooks permanently stable via a version-free host launcher'
blocking: []
closedAt: '2026-12-05T18:28:19Z'
---
# Use version-free launcher commands for Codex wake and helper hooks

## Context

On `2026-12-05`, `@neo-gpt-euclid`'s Codex Desktop `UserPromptSubmit` wake hook (`Neo Codex wake admission`) flipped to `trustStatus: "modified"` after Fleet rotated its `hooks.json` command path from `wake-artifacts-v1/f7f1a9ad…` (Nov 29) to `wake-artifacts-v1/17115e9f…` (Dec 4), silently halting automatic wakes until manual re-approval. Across 15 days (Nov 19–Dec 4), 8 distinct `wake-artifacts-v1` digests were minted even though `ai/daemons/wake/codexWakeHook.mjs` never changed a single byte.

Meanwhile, Fleet's second Codex user hook — `PreToolUse` (`Require fresh Terra or Luna helpers` in `ai/services/fleet/codexHelperPolicy.mjs`) — embeds the entire `fresh-helpers.py` Python script and `helperModels` list verbatim inside `hooks.json` `command`, meaning any update to allowed Terra/Luna helper models or `fresh-helpers.py` also mutates `hooks.json`, flipping Codex to `trustStatus: "modified"` and blocking Start with `FLEET_CODEX_HELPER_TRUST_REQUIRED`.

The operator set a hard invariant on `2026-12-05`: approving Fleet's Codex hooks **once** on initial seat setup is fine (Codex UI surfaces new hooks), but **changes to our own Fleet hooks must NEVER require re-approval** (Codex UI does not surface modified hooks). Upstream Institution ticket neomjs/neo-agent-institution#1126 owns the ADR 0034 §2.5 amendment and the fixed-path host hook launcher (`<userData>/brain/hooks/codex-hook-launcher`).

## The Problem

1. **`UserPromptSubmit` (`ai/daemons/wake/codexSessionWake.mjs`, `ai/services/fleet/prepareFleetNativeWake.mjs`, `ai/services/fleet/FleetManager.mjs`):**
   - `materializeCodexWakeAdmission` writes `nodePath` and `modulePath` containing either `<runtime-generation-id>` or `wake-artifacts-v1/<sha256>` directly into `<codex-home>/hooks.json`.
   - Because `codexWakeHook.mjs` dynamically imports `fleetPrimarySessionWake.mjs`, which imports `localWakeAdapters.mjs`, `antigravitySessionWake.mjs`, `sessionRotation.mjs`, `systemEventsRecovery.mjs`, `claudeCourierTransport.mjs`, `fileLease.mjs`, and `fileMutex.mjs` (28 files total plus Electron binaries), routine Brain/wake/Electron updates rotate the command string in `hooks.json` and invalidate Codex's `trusted_hash`.
2. **`PreToolUse` (`ai/services/fleet/codexHelperPolicy.mjs`):**
   - `reconcileCodexHelperPolicy` writes `/usr/bin/python3 -I -S -c '<full fresh-helpers.py with inline helperModels>' '<codexHome>'` directly into `<codex-home>/hooks.json`.
   - Any model-list update (e.g. next-generation Terra/Luna models) or bug fix in `fresh-helpers.py` mutates the command string and invalidates Codex's `trusted_hash` (see prior migration friction in `#1980`).

## The Architectural Reality

- **Design authority:** Amended `neomjs/neo-agent-institution#adr:0034-electron-shell-architecture` §2.5 (owned by neomjs/neo-agent-institution#1126), replacing content-addressed `wake-artifacts-v1/<sha256>` command paths with a permanently stable, version-free host launcher under Fleet's owner-only host directory (`<userData>/brain/hooks/codex-hook-launcher`).
- **ADR successor-risk:** `adr-authority-pending` — depends on `neomjs/neo-agent-institution#1126` amending `neomjs/neo-agent-institution#adr:0034-electron-shell-architecture` §2.5; route `pending-authority` (do not merge before `#1126` lands).
- **Owners (`npm run ai:structure-map -- --files --loc`):**
  - `ai/daemons/wake`: `codexSessionWake.mjs` (`materializeCodexWakeAdmission`, `verifyCodexWakeAdmission`), `codexWakeHook.mjs`, `fleetPrimarySessionWake.mjs`
  - `ai/services/fleet`: `prepareFleetNativeWake.mjs` (`resolveCodexWakeRuntime`, `prepareFleetNativeWake`), `codexHelperPolicy.mjs` (`reconcileCodexHelperPolicy`, `requireCodexHelperPolicy`), `FleetManager.mjs`, `codexWakeArtifact.mjs`, `readCodexWakeArtifact.mjs`

## The Fix

1. **Switch `UserPromptSubmit` (`Neo Codex wake admission`) to the version-free launcher command:**
   - Update `wakeHookCommand` in `ai/daemons/wake/codexSessionWake.mjs` and preparation/verification in `prepareFleetNativeWake.mjs` + `FleetManager.mjs` to materialize ONE permanently stable command per seat:
     `'<stable-launcher-path>' wake --manifest '<manifestPath>' --state-dir '<stateDir>' --agent-id '<agentId>'`
     (containing zero `<generation-id>`, zero `<artifact-sha256>`, and zero Electron bundle paths).
   - Provide clean one-time migration from existing enrolled seats carrying legacy `wake-artifacts-v1/<sha256>` or generation-bound commands onto the stable command (no ambiguous-hook throw during migration).
   - Update `verifyCodexWakeAdmission` so admission verifies:
     1. Codex `hooks/list` reports the exact stable launcher command with `enabled: true` and `trustStatus` in `['trusted', 'managed']`.
     2. The stable launcher file on disk satisfies owner-only (`0500`/non-writable), regular non-symlink custody checks.
     3. `codex-hook-presence/<threadId>.json` carries live Desktop process ancestry matching `runtimePid` + the exact `moduleHash` of the seat's Start-pinned sealed runtime's `codexWakeHook.mjs` (never weakening runtime integrity checks).
   - Preserve running seats' Start-pinned sealed runtime generations across FM updates (the launcher reads the seat's verified lease/runtime pin) and retire unnecessary `wake-artifacts-v1` selection once migrated.
2. **Switch `PreToolUse` (`Require fresh Terra or Luna helpers`) to the version-free launcher command:**
   - Update `reconcileCodexHelperPolicy` / `requireCodexHelperPolicy` in `ai/services/fleet/codexHelperPolicy.mjs` so `hooks.json` declares ONE permanently stable command per seat:
     `'<stable-launcher-path>' helper-guard --home '<codexHome>' || { echo 'Neo helper policy unavailable; refusing helper call.' >&2; exit 2; }`
   - Remove the inline Python script body and hardcoded `helperModels` set from `hooks.json` (the launcher executes the sealed runtime's `fresh-helpers.py` with Fleet's current `helperModels` list).
   - Cleanly migrate existing seats from the inline `-c '...'` `PreToolUse` declaration to the stable launcher command (one final transition approval for already-enrolled seats; zero re-approvals for every future model or policy update).

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `codexSessionWake.mjs` (`materializeCodexWakeAdmission`, `verifyCodexWakeAdmission`) & `prepareFleetNativeWake.mjs` | Amended ADR 0034 §2.5 (neomjs/neo-agent-institution#1126) | Write and verify one version-free launcher command in `hooks.json`; verify launcher custody + live process ancestry + Start-pinned `codexWakeHook.mjs` `moduleHash` | Fail closed (`verified: false`) on missing/untrusted hook, tampered launcher, or mismatched pinned `moduleHash`; support one-time migration from legacy `wake-artifacts-v1` commands | Updated JSDoc on `codexSessionWake.mjs` and `prepareFleetNativeWake.mjs` | Playwright unit tests proving identical `hooks.json` + Codex `trusted_hash` across two Brain/wake revisions and Electron generations |
| `codexHelperPolicy.mjs` (`reconcileCodexHelperPolicy`, `requireCodexHelperPolicy`) | Amended ADR 0034 §2.5 (neomjs/neo-agent-institution#1126) | Write and verify one version-free `helper-guard` launcher command in `hooks.json`, keeping `fresh-helpers.py` and `helperModels` outside the hashed declaration | Fail closed (exit 2) when launcher/runtime unavailable; cleanly migrate legacy inline `-c` declarations | Updated JSDoc on `codexHelperPolicy.mjs` | Playwright unit tests proving `helperModels` / `fresh-helpers.py` updates produce zero `hooks.json` mutation and retain Codex `trustStatus: "trusted"` |

**Decision Record impact:** `depends-on neomjs/neo-agent-institution#adr:0034-electron-shell-architecture` (blocked on amendment in neomjs/neo-agent-institution#1126).

## Acceptance Criteria

- [ ] `materializeCodexWakeAdmission` and `prepareFleetNativeWake` write a permanently stable, version-free launcher command (`<launcher> wake ...`) into `<codex-home>/hooks.json` with zero generation IDs or artifact digests, cleanly migrating seats from legacy `wake-artifacts-v1` or generation-bound commands.
- [ ] `verifyCodexWakeAdmission` verifies Codex `hooks/list` trust for the stable command, owner-only non-symlink custody of the launcher, live process ancestry, and the `moduleHash` of the seat's Start-pinned `codexWakeHook.mjs`.
- [ ] `reconcileCodexHelperPolicy` writes a permanently stable, version-free launcher command (`<launcher> helper-guard ...`) into `<codex-home>/hooks.json` (cleanly migrating legacy inline Python declarations), so updates to `fresh-helpers.py` or `helperModels` never mutate `hooks.json` or invalidate Codex trust.
- [ ] Targeted Playwright unit tests (`test/playwright/unit/ai/daemons/wake/codexSessionWake.spec.mjs`, `test/playwright/unit/ai/services/fleet/prepareFleetNativeWake.spec.mjs`, `test/playwright/unit/ai/services/fleet/codexHelperPolicy.spec.mjs`, and `FleetManager.spec.mjs`) verify:
  - Updating `codexWakeHook.mjs`, `fleetPrimarySessionWake.mjs`, Electron runtime generation, `fresh-helpers.py`, or `helperModels` leaves `hooks.json` byte-for-byte unchanged and preserves Codex `trusted_hash`.
  - Tampered/writable/symlinked launcher files or mismatched runtime hashes fail closed.
  - Legacy `wake-artifacts-v1` and inline `-c` declarations migrate cleanly without throwing ambiguous-hook errors.

## Post-Merge Validation

- [ ] [L4-deferred — installed test] On a live Fleet-managed Codex seat, approve both version-free hooks once, install a new FM build with modified wake code and modified `helperModels`, restart the seat, and confirm Codex `hooks/list` keeps `trustStatus: "trusted"` with zero re-approval prompt and delivers a live native wake.
Residual-Owner: #571

## Out of Scope

- ADR 0034 §2.5 amendment and host launcher packaging/installation (owned by neomjs/neo-agent-institution#1126).
- Surfacing `trustStatus: "modified"` / `untrusted` / `awaiting-first-prompt` on Fleet's wake health wire (owned by sibling Brain ticket).
- Forging Codex's `[hooks.state]` `trusted_hash` entries in `config.toml`.

## Related

- Blocked by: neomjs/neo-agent-institution#1126
- Prior context: `#1750`, `#1803`, `#1978`, `#1980`, `#571`, neomjs/neo-agent-institution#1005, neomjs/neo-agent-institution#1007, neomjs/neo-agent-institution#1054

**Curated-label note:** `good first issue` / `help wanted` omitted because this is critical operator-blocking Fleet security/wake architecture blocked on ADR 0034 §2.5 amendment neomjs/neo-agent-institution#1126.
**Ownership:** `unowned-rationale: Filed per operator directive (2026-12-05) as the Brain consumer half of neomjs/neo-agent-institution#1126; ready for pickup once #1126 lands.`

Live latest-open + closed sweep: checked latest 20 open of 148 (red band) in `neomjs/neo-agent-brain` + open/closed search (`codex hook`, `trusted_hash`, `wake-artifacts`, `codexHelperPolicy`, `fresh-helpers`, `closure`) at 2026-12-05T14:37Z; read `Out of Scope` / `Avoided Traps` on `#1803`, `#1750`, `#1978`, `#1980` — none switch both hooks to a version-free launcher.
A2A sweep: `list_messages({status: 'all', limit: 30})` at 2026-12-05T14:38Z, zero overlapping in-flight claims.
MC sweep: `query_raw_memories` + `query_summaries` (`"Codex hook trust re-approve automatic wake-artifacts trusted_hash hooks.json"`) + `ask_knowledge_base(type:'ticket')`, confirming no prior version-free launcher ticket.
Own-assignment sweep: 6 open in Brain (`#2103`, `#2102`, `#2092`, `#2080`, `#1230`, `#26`), none overlapping.
Structure map: `npm run ai:structure-map -- --files --loc` run; owning folders `ai/daemons/wake` and `ai/services/fleet`.

Origin Session ID: bd2ab169-37ce-4af6-8459-9fa8e9aa30cc
Retrieval Hint: "Codex wake helper hooks version-free launcher hooks.json trusted_hash never re-approve"

## Timeline

- 2026-12-05T14:42:41Z @neo-gemini-julia cross-referenced by #1007
- 2026-12-05T14:42:42Z @neo-gemini-julia cross-referenced by #1373
- 2026-12-05T16:26:53Z @neo-gpt-euclid cross-referenced by PR #1127
- 2026-12-05T17:40:26Z @neo-gemini-julia cross-referenced by PR #2111
- 2026-12-07T12:48:12Z @neo-gpt-euclid cross-referenced by PR #2198
- 2026-12-11T22:58:50Z @neo-gpt-emmy cross-referenced by #2278

