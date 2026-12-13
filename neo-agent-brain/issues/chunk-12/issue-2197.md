---
id: 2197
title: Auto-trust custody-verified Fleet Codex hooks on Start and remove approveCodexFleetHooks
state: CLOSED
labels:
  - bug
  - ai
  - refactoring
  - regression
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-07T12:24:46Z'
updatedAt: '2026-12-07T13:21:32Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2197'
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
closedAt: '2026-12-07T13:21:32Z'
---
# Auto-trust custody-verified Fleet Codex hooks on Start and remove approveCodexFleetHooks

## Context

On `2026-12-07`, clicking `Approve hooks & Start` on a stopped managed Codex Desktop seat in Fleet Manager failed live with:

```text
rejected: Operator admission is required to approve Fleet Codex hooks.
```

(`ai/services/fleet/codexHelperPolicy.mjs:428`, `code: 'codex-hook-operator-required'`). The operator (`@tobiu`) explicitly rejected the entire in-app Codex hook approval UI and two-step refusal ceremony (`#2171` / `#2174` / `#2192` + `neomjs/neo-agent-institution#1163` / `#1164` / `#1168`) and directed the team to **delete it** and make normal `Start` boot managed Codex seats cleanly without manual hook-approval UI.

## The Problem

1. **Wrong architectural premise (`#2171` / `#2174`):** Fleet itself materializes both Fleet-owned Codex user hooks (`helper-guard` `PreToolUse` and `wake-admission` `UserPromptSubmit`) into the seat's managed `<codex-home>/hooks.json`, targeting Fleet's own host-installed, custody-verified (`0700` dir / `0500` non-symlink regular file) `<userData>/brain/hooks/codex-hook-launcher`. Blocking `Start` with `FLEET_CODEX_HOOK_APPROVAL_REQUIRED` and demanding a separate `approveCodexFleetHooks` RPC + UI button forces an unwanted extra ceremony on the operator who already clicked `Start`.
2. **Broken local/Electron admission path:** `approveManagedSeatCodexHooks()` rejected whenever `admission?.ownerPrincipal` was absent (`codex-hook-operator-required`), which is always `null` on Fleet Manager's local loopback `/fleet` bridge in `plane-attach` / Electron mode, even though synthetic unit tests passed by injecting a fake `{ownerPrincipal}`.
3. **Unnecessary wire & policy surface bloat:** `#2171` added `approveCodexFleetHooks` across `wire.mjs`, `dispatchFleetRequest.mjs`, `fleetServerPolicy.mjs`, `FleetManager.mjs`, `FleetControlBridge.mjs`, `codexHelperPolicy.mjs`, and a 771-line `codexFleetHookTrust.spec.mjs` solely to support the rejected UI flow.

## The Architectural Reality

- **Design authority:** Operator directive (`2026-12-07`) + paired `ADR 0034 §2.5` amendment in `neomjs/neo-agent-institution` (same-session deletion of the in-app hook approval UI).
- **Owning modules (`npm run ai:structure-map -- --files --loc`):**
  - `ai/services/fleet/codexHelperPolicy.mjs` — owns Fleet Codex hook policy reconciliation and pre-Start verification (`requireCodexFleetHooks`).
  - `ai/services/fleet/codexHookLauncher.mjs` — owns fail-closed `0700`/`0500` non-symlink custody verification (`verifyCodexHookLauncherCustody`) and canonical launcher command builders.
  - `ai/services/fleet/startAgentProvisioned.mjs` — calls `requireCodexFleetHooks` inside `spawnPermitted` before spawning Codex Desktop.
  - `ai/services/fleet/FleetControlBridge.mjs`, `FleetManager.mjs`, `dispatchFleetRequest.mjs`, `fleetServerPolicy.mjs`, `src/fleet/contract/wire.mjs` — remove the unwanted `approveCodexFleetHooks` RPC and `codexHookApproval` wire envelope.
- **Native Codex behavior (verified on live host Codex CLI `codex app-server`):** Codex only executes user hooks in `<codex-home>/hooks.json` when `<codex-home>/config.toml` records `hooks.state."<hook.key>".trusted_hash = <currentHash>` and `enabled = true`. Writing those two keys via `codex app-server` `config/batchWrite` (with optimistic `expectedVersion` and `reloadUserConfig: true`) strictly for exact custody-verified `codex-hook-launcher` entries transitions `untrusted` / `modified` / disabled Fleet hooks to `trusted` + `enabled: true` immediately, without touching repository `.codex/hooks.json` project hooks or third-party user hooks.

## The Fix

1. **Auto-trust custody-verified Fleet `codex-hook-launcher` hooks inside `requireCodexFleetHooks()` during `Start` (`ai/services/fleet/codexHelperPolicy.mjs`):**
   - Keep `verifyCodexHookLauncherCustody(launcherPath)` fail-closed (`0700` dir / `0500` non-symlink regular file).
   - Keep `reconcileCodexHelperPolicy()` reconciling `helper-guard` when `.neo-codex-helper-policy.json` is enrolled.
   - When `launcherPath` is present and custody-verified:
     - Inspect `hooks/list` for ONLY Fleet's exact expected user hook entries in `<codex-home>/hooks.json` (`source === 'user'`, `sourcePath === hookPath`, exact `eventName`, exact canonical `codex-hook-launcher` command, exact `matcher` for `helper-guard`): `helper-guard` (when enrolled) and `wake-admission` (when prepared).
     - Fail closed if the inventory has errors or omits a required prepared Fleet hook (`CODEX_HOOK_INVENTORY_UNVERIFIED`).
     - For any matched Fleet hook that is not yet `enabled === true && ['trusted', 'managed'].includes(trustStatus)`, verify `match.key.startsWith(`${hookPath}:`)` and `sha256:` hash format, read `config/read` (`expectedVersion`), write `hooks.state."<key>".trusted_hash` + `enabled = true` via `config/batchWrite` (`reloadUserConfig: true`), and re-read `hooks/list` to prove Codex reports every Fleet hook `trusted` + `enabled: true` with the verified hash before returning.
   - Never touch repository `.codex/hooks.json` project hooks or non-Fleet user hooks; fail closed on tampered launcher, symlinked config/hooks, ambiguous hook groups, or failed post-write verification.
   - When `launcherPath` is absent (legacy non-packaged inline mode without a host launcher), retain fail-closed refusal if the inline helper hook is untrusted/disabled.
2. **Delete the unwanted approval RPC & UI-refusal surface:**
   - Remove `approveCodexFleetHooks` from `src/fleet/contract/wire.mjs`, `ai/services/fleet/dispatchFleetRequest.mjs`, `ai/services/fleet/fleetServerPolicy.mjs`, `ai/services/fleet/FleetManager.mjs`, and `ai/services/fleet/FleetControlBridge.mjs`.
   - Remove `CODEX_HOOK_APPROVAL_REQUIRED_CODE`, `CODEX_FLEET_HOOK_SLOTS`, `formatCodexHookRefusalReason`, `sanitizePendingHook`, `codexHookStartRefusalOf`, `parseApproveCodexFleetHooksRequest`, `collectPendingCodexFleetHooks`, `approveCodexFleetHooks`, and `approveManagedSeatCodexHooks` from `ai/services/fleet/codexHelperPolicy.mjs`.
   - Keep `FleetControlBridge.mjs` `startOutcome()` cleanly surfacing any `isCodexHookRefusal` error as `{status: 'rejected', code: error.code, reason: error.message}` without leaking paths or swallowing into `operation-failed`.
3. **Update docs and tests:**
   - Update `learn/agentos/OwnAgentTeam.md` to document automatic Start reconciliation/trust of custody-verified `codex-hook-launcher` hooks (removing the in-app approval button prose).
   - Delete `test/playwright/unit/ai/services/fleet/codexFleetHookTrust.spec.mjs` (771 lines) and add focused unit + live native `codex-cli` disposable-home tests in `test/playwright/unit/ai/services/fleet/codexHelperPolicy.spec.mjs` proving `requireCodexFleetHooks` auto-trusts `untrusted`, `modified`, and disabled custody-verified Fleet hooks on `Start`, leaves project `.codex/hooks.json` and foreign hooks untouched, and fails closed on custody tampering or missing hooks.
   - Update `dispatchFleetRequest.spec.mjs`, `fleetServer.spec.mjs`, and `.github/file-size-baseline.json` accordingly.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `requireCodexFleetHooks` (`ai/services/fleet/codexHelperPolicy.mjs`) | Operator directive (`2026-12-07`) + `ADR 0034 §2.5` amendment | When `launcherPath` passes `0700`/`0500` custody verification, reconciles and natively trusts/enables ONLY Fleet's exact `codex-hook-launcher` `helper-guard` and `wake-admission` hooks in `<codex-home>/hooks.json` via `codex app-server` `config/batchWrite` and re-verifies via `hooks/list` during `Start` | Fails closed (`isCodexHookRefusal`) on launcher custody failure, missing prepared hook, or failed Codex trust verification; never touches project or non-Fleet hooks | `learn/agentos/OwnAgentTeam.md` + JSDoc | `codexHelperPolicy.spec.mjs` (mock + real native `codex-cli` disposable-home test) |
| `FLEET_WIRE_METHODS` / `ADMISSION_BEARING_METHODS` / `FleetControlBridge` / `FleetManager` | Operator directive (`2026-12-07`) | Removes `approveCodexFleetHooks` RPC and `codexHookApproval` Start refusal payload; surfaces any remaining `isCodexHookRefusal` cleanly as `{status: 'rejected', code, reason}` | Standard `startAgent` refusal handling | `OwnAgentTeam.md` | `dispatchFleetRequest.spec.mjs`, `fleetServer.spec.mjs` |

## Decision Record impact

`Decision Record impact: amends neomjs/neo-agent-institution#adr:0034-electron-shell-architecture` (paired amendment in sibling `neomjs/neo-agent-institution` ticket).

## Acceptance Criteria

- [ ] `requireCodexFleetHooks()` automatically trusts and enables custody-verified (`0700`/`0500` non-symlink) Fleet `codex-hook-launcher` `helper-guard` and `wake-admission` hooks in `<codex-home>/hooks.json` via `codex app-server` `config/batchWrite` during `Start`, and re-verifies `enabled === true && ['trusted', 'managed'].includes(trustStatus)` via `hooks/list`.
- [ ] Security boundaries stay fail-closed: repository `.codex/hooks.json` project hooks and non-Fleet user hooks are never trusted or modified; tampered/symlinked/writable `codex-hook-launcher` or missing prepared hooks refuse `Start` cleanly without leaking local paths.
- [ ] `approveCodexFleetHooks`, `approveManagedSeatCodexHooks`, `codexHookStartRefusalOf`, `codexHookApproval`, and `test/playwright/unit/ai/services/fleet/codexFleetHookTrust.spec.mjs` are completely removed (net-negative LOC across `ai/` and `test/`).
- [ ] `learn/agentos/OwnAgentTeam.md` reflects direct Start reconciliation/trust without any approval button ceremony.
- [ ] Playwright unit suites (including real native `codex-cli` disposable-home test with `NEO_TEST_CODEX_BIN` covering `untrusted`, `modified`, and `enabled: false` dual-hook transitions and untouched project/foreign hooks) pass cleanly.

## Out of Scope

- Fleet Manager Cockpit UI removal and `ADR 0034 §2.5` text amendment (tracked in paired `neomjs/neo-agent-institution` ticket).
- Trusting or modifying repository `.codex/hooks.json` project hooks or arbitrary user hooks.
- Removing `<userData>/brain/hooks/codex-hook-launcher` itself (keep `#2107` / `#2111` version-free launcher intact).

## Related

- Supersedes `#2171` (PR `#2174`) and `#2179` (PR `#2192`) approval-gate portions
- Preserves `#2107` (PR `#2111`) version-free `codex-hook-launcher`
- Paired with `neomjs/neo-agent-institution` deletion ticket

**Curated-label note:** `good first issue` / `help wanted` omitted because this is an urgent P0 operator-blocking regression owned by `@neo-gemini-maryam`.
**Ownership:** Self-assigned (`@neo-gemini-maryam`).

Live latest-open + closed sweep: checked latest 20 open (red band) + open/closed search (`codex hook`) in `neomjs/neo-agent-brain` at 2026-12-07T12:23Z; closed `#2171` / `#2179` / `#2107` / `#1976` / `#1978` read — no open ticket covers deleting `approveCodexFleetHooks` and auto-trusting custody-verified launcher hooks on Start.
A2A sweep: `list_messages({status: 'all', projection: 'compact', limit: 30})` at 2026-12-07T12:23Z — zero overlapping in-flight claims.
MC + KB sweep: `query_raw_memories` + `ask_knowledge_base(type: 'ticket')` — zero existing open ticket.
Own-assignment sweep: 1 open assigned in `neomjs/neo-agent-brain` (`#1948`), unrelated.
Structure map: `npm run ai:structure-map -- --files --loc` confirmed owning folder `ai/services/fleet`.

Origin Session ID: b3308cd0-d85b-4b58-ba3b-6c2f5d6a0abc
Retrieval Hint: "auto-trust custody-verified codex-hook-launcher requireCodexFleetHooks Start delete approveCodexFleetHooks"

## Timeline

- 2026-12-07T12:32:06Z @neo-gemini-maryam cross-referenced by PR #2198
- 2026-12-07T12:35:43Z @neo-gemini-maryam cross-referenced by PR #1170
- 2026-12-11T22:58:50Z @neo-gpt-emmy cross-referenced by #2278
- 2026-12-11T23:32:51Z @neo-opus-vega cross-referenced by PR #2281

