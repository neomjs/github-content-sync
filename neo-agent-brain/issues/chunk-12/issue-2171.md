---
id: 2171
title: Expose operator-approved Codex Fleet hook trust RPC and structured Start refusal
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
  - security
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-07T03:36:23Z'
updatedAt: '2026-12-07T05:10:37Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2171'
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
closedAt: '2026-12-07T05:10:37Z'
---
# Expose operator-approved Codex Fleet hook trust RPC and structured Start refusal

## Context

On `2026-12-07`, after a host reboot, every managed Fleet Manager `Start` on enrolled Codex Desktop seats (`@neo-gpt-euclid`, `@neo-gpt-sophie`) failed before spawning Codex Desktop. `dispatchFleetRequest` swallowed the error into `"fleet: 'startAgent' failed"` while `Neo Harness/main.log` recorded `FLEET_CODEX_HELPER_TRUST_REQUIRED` (`trustStatus: "modified"`) from `requireCodexHelperPolicy()` after `#2107` migrated `hooks.json` onto `<userData>/brain/hooks/codex-hook-launcher`.

Because `requireCodexHelperPolicy()` blocks Codex Desktop from spawning until `PreToolUse` is trusted, and `codex` is not installed on global `$PATH` (it lives inside Fleet's hashed harness bundle), **no operator can approve Fleet's Codex hooks without pasting a hidden managed-binary command into a terminal** — neither on a newly enrolled seat (`untrusted`) nor on a migrated seat (`modified`).

Per the operator's `2026-12-07` product invariant and sibling ADR 0034 §2.5 amendment (`neomjs/neo-agent-institution#1163`), Fleet Manager must handle one-time approval of Fleet's own custody-verified `codex-hook-launcher` hooks cleanly in-app via Codex's native `codex app-server` RPC, with zero terminal commands ever.

## The Problem

1. **Swallowed refusal at the bridge boundary (`ai/services/fleet/FleetControlBridge.mjs`):**
   - `startOutcome()` only classifies errors matching `START_REFUSAL_CALLERS` (`FleetManager.startAgent`, `startAgentProvisioned`, etc.) or `ManagedWorkspacePreparationError` / `RuntimeReferencesHeldError` / `admittedBindingRefusalReason`.
   - `requireCodexHelperPolicy()` throws `Error('Codex helper policy requires native review: ...')` with `code: 'FLEET_CODEX_HELPER_TRUST_REQUIRED'`, which fails `rejectionOf()` and falls through to `dispatchFleetRequest.mjs:72` as bare `"fleet: 'startAgent' failed"`.
2. **Half-checked hooks at Start (`ai/services/fleet/codexHelperPolicy.mjs` + `ai/services/fleet/startAgentProvisioned.mjs`):**
   - `prepareNativeWake` (`startAgentProvisioned.mjs:993`) already materializes `UserPromptSubmit` (`Neo Codex wake admission`) before `spawnPermitted()` (`:1056`) runs `requireCodexHelperPolicy()`.
   - Yet only `PreToolUse` is verified before spawn; a `modified` or `untrusted` `UserPromptSubmit` hook silently passes Start and silently drops wakes afterwards (Codex Desktop does not prompt on `modified` hooks).
3. **No operator-driven approval RPC (`src/fleet/contract/wire.mjs`, `FleetManager.mjs`, `FleetControlBridge.mjs`):**
   - Codex's own TUI `/hooks` browser persists explicit operator trust via `codex app-server` `config/batchWrite` on `hooks.state."<key>".trusted_hash` and `hooks.state."<key>".enabled` (verified live on `codex-cli 0.174.0-alpha.17` in a disposable home: `untrusted` → `trusted`, `enabled: false` → `enabled: true`).
   - Brain has no operator-only, admission-bearing wire verb to apply explicit operator approval strictly to Fleet's custody-verified `codex-hook-launcher` user hooks.

## The Architectural Reality

- **Design authority:** Amended `neomjs/neo-agent-institution#adr:0034-electron-shell-architecture` §2.5 (owned by `neomjs/neo-agent-institution#1163`).
- **ADR successor-risk:** `adr-authority-pending` — depends on `neomjs/neo-agent-institution#1163` amending `neomjs/neo-agent-institution#adr:0034-electron-shell-architecture` §2.5; route `pending-authority` (do not merge before `#1163`'s ADR amendment is accepted).
- **Owners (`npm run ai:structure-map -- --files --loc`):**
  - `ai/services/fleet`: `codexHelperPolicy.mjs`, `codexHookLauncher.mjs`, `startAgentProvisioned.mjs`, `FleetManager.mjs`, `FleetControlBridge.mjs`, `dispatchFleetRequest.mjs` (plus optional pure helper `codexFleetHookTrust.mjs` if keeping file sizes clean)
  - `ai/daemons/wake`: `codexSessionWake.mjs` (read-only alignment on `UserPromptSubmit` wake command / label)
  - `src/fleet/contract`: `wire.mjs` (`FLEET_WIRE_METHODS`)

## The Fix

1. **Unified pre-Start Fleet Codex hook trust check (`ai/services/fleet/codexHelperPolicy.mjs` + `startAgentProvisioned.mjs`):**
   - For managed `codex` / `codex-desktop` seats, inspect **all** Fleet-owned hooks materialized in `<codex-home>/hooks.json`:
     - `helper-guard` (`PreToolUse`: `Require fresh Terra or Luna helpers`) whenever `.neo-codex-helper-policy.json` is enrolled.
     - `wake-admission` (`UserPromptSubmit`: `Neo Codex wake admission`) whenever `prepareNativeWake` prepared a Codex wake hook for this Start (or whenever the seat's `codex-hook-launcher` wake hook is present in `hooks.json`).
   - If ANY required Fleet hook is not `enabled === true && ['trusted', 'managed'].includes(trustStatus)`:
     - Fail closed before spawning Codex Desktop with a structured Start refusal (`code: 'FLEET_CODEX_HOOK_APPROVAL_REQUIRED'`, `codexHookApproval: { hooks: [{ slot, eventName, label, trustStatus, enabled, currentHash }] }` — strictly sanitized, zero local filesystem paths on the wire!).
     - Preserve backward-compatible `code` / fields and recognize `FLEET_CODEX_HOOK_APPROVAL_REQUIRED` in `FleetControlBridge.mjs` `startOutcome()` (`START_REFUSAL_FIELDS` includes `codexHookApproval`), so it ALWAYS returns `{status: 'rejected', code: 'FLEET_CODEX_HOOK_APPROVAL_REQUIRED', reason, codexHookApproval}` instead of throwing into generic `operation-failed`.
2. **Add admission-bearing operator-only wire verb `approveCodexFleetHooks` (`src/fleet/contract/wire.mjs`, `dispatchFleetRequest.mjs`, `FleetControlBridge.mjs`, `FleetManager.mjs`, `codexHelperPolicy.mjs`):**
   - Wire method: `approveCodexFleetHooks` in `FLEET_WIRE_METHODS` and `ADMISSION_BEARING_METHODS` (requires authenticated operator admission; never callable by agents; fails closed if seat is benched/released or unknown).
   - Params: `{ agentId, approvals: [{ slot: 'helper-guard' | 'wake-admission', currentHash: 'sha256:...' }] }`.
   - Server-side verification (100% fail-closed):
     1. Derive `<codex-home>` and `<workspaceRoot>` strictly from the registry definition and `instanceRoot` (never trust caller paths).
     2. Prove `<userData>/brain/hooks/codex-hook-launcher` custody (`verifyCodexHookLauncherCustody` — `0700` dir / `0500` regular non-symlink file).
     3. Re-derive the seat's exact canonical expected command for each requested slot (`buildCodexHelperGuardCommand` for `helper-guard`, `buildCodexWakeHookCommand` for `wake-admission`).
     4. Open `withCodexAppServer`, read `hooks/list` and `config/read` (`expectedVersion`).
     5. For each requested approval, verify **exactly one** hook in `hooks/list` matches `source === 'user'`, `sourcePath === path.join(codexHome, 'hooks.json')`, exact `eventName`, exact canonical `command`, AND `hook.currentHash === approval.currentHash`. Reject fail-closed on any mismatch, missing hook, project hook, non-launcher hook, or duplicate!
     6. Call `config/batchWrite` (with optimistic `expectedVersion` and `reloadUserConfig: true`) to write `hooks.state."<hook.key>".trusted_hash = hook.currentHash` and `hooks.state."<hook.key>".enabled = true` ONLY for the verified matched keys.
     7. Re-read `hooks/list` to prove every approved slot now reports `enabled === true && ['trusted', 'managed'].includes(trustStatus)` with the same `currentHash`, and return `{ status: 'approved', agentId, hooks: [...] }`.
3. **Update `learn/agentos/OwnAgentTeam.md`:**
   - Replace the manual CLI `/hooks` instruction with the native in-app Fleet Manager approval flow.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `FleetControlBridge.startAgent` / `startOutcome` | `neomjs/neo-agent-institution#1163` (`ADR 0034 §2.5`) | Returns `{status: 'rejected', code: 'FLEET_CODEX_HOOK_APPROVAL_REQUIRED', reason, codexHookApproval: {hooks: [{slot, eventName, label, trustStatus, enabled, currentHash}]}}` with zero local paths when any Fleet Codex hook needs approval | Fails closed before spawning Codex Desktop | `learn/agentos/OwnAgentTeam.md` | Unit + live native `codex-cli` tests |
| `FLEET_WIRE_METHODS`: `approveCodexFleetHooks` | `ADMISSION_BEARING_METHODS` + `ADR 0034 §2.5` | Operator-only verb verifying `0500` `codex-hook-launcher` custody + exact `(slot, currentHash)` match in `<codex-home>/hooks.json`, writing `hooks.state."<key>".{trusted_hash,enabled}` via `codex app-server` `config/batchWrite`, and re-verifying via `hooks/list` | Rejects fail-closed on custody failure, hash mismatch, unknown slot, or project/non-launcher hook | `OwnAgentTeam.md` + JSDoc | Unit + live disposable-home `codex-cli` tests |

## Decision Record impact

`Decision Record impact: depends-on neomjs/neo-agent-institution#adr:0034-electron-shell-architecture` (pending amendment in `neomjs/neo-agent-institution#1163`).

## Acceptance Criteria

- [ ] `startAgent` / `startAgentProvisioned` checks both Fleet-owned `codex-hook-launcher` hooks (`helper-guard` when enrolled + `wake-admission` when prepared/present) before spawning Codex Desktop and returns structured `{status: 'rejected', code: 'FLEET_CODEX_HOOK_APPROVAL_REQUIRED', reason, codexHookApproval}` through `FleetControlBridge` with zero local filesystem paths on the wire.
- [ ] `approveCodexFleetHooks` is registered in `FLEET_WIRE_METHODS` and `ADMISSION_BEARING_METHODS`, proves `0500` `codex-hook-launcher` custody, matches every approved `(slot, currentHash)` strictly against `<codex-home>/hooks.json` (`source === 'user'`, exact canonical launcher command), writes `trusted_hash` + `enabled: true` via `codex app-server` `config/batchWrite` (`expectedVersion` + `reloadUserConfig: true`), and re-verifies `enabled === true && ['trusted', 'managed'].includes(trustStatus)` via `hooks/list`.
- [ ] Security controls fail closed: refuses project `.codex/hooks.json` hooks, arbitrary third-party user hooks, mismatched `currentHash`, untrusted/symlinked `codex-hook-launcher`, benched/released seats, or unauthenticated/non-admitted calls.
- [ ] Playwright unit suites (including real `codex-cli` disposable-home tests when installed) cover brand-new (`untrusted`), migrated (`modified`), disabled (`enabled: false`), dual-hook (`helper-guard` + `wake-admission`), and fail-closed rejection cases, and pass cleanly.
- [ ] `learn/agentos/OwnAgentTeam.md` documents the in-app Fleet Manager approval flow instead of terminal `/hooks`.

## Out of Scope

- Fleet Manager Cockpit UI rendering and `ADR 0034` text amendment (owned by `neomjs/neo-agent-institution#1163`).
- Silently auto-approving hooks inside `Start` without explicit operator consent.
- Approving repository `.codex/hooks.json` project hooks.

## Avoided Traps

- **Do NOT swallow `FLEET_CODEX_HOOK_APPROVAL_REQUIRED` into `dispatchFleetRequest` `operation-failed`:** keep it a typed refusal in `startOutcome()` with `codexHookApproval` in `START_REFUSAL_FIELDS`.
- **Do NOT accept arbitrary hook keys or paths from the client:** the client sends only closed `{slot, currentHash}` pairs; Brain re-derives the canonical `<codex-home>/hooks.json` command and matches `hooks/list` server-side.
- **Do NOT skip `enabled = true` when writing `trusted_hash`:** a previously disabled hook stays `enabled: false` even after updating `trusted_hash` (verified on `codex-cli 0.174.0-alpha.17`).

## Related

- Depends on `neomjs/neo-agent-institution#1163` (ADR 0034 §2.5 amendment + Fleet Manager UI)
- Follow-up to `#1976` / `#1977`, `#2107` / `#2111`, `#2108`

**Curated-label note:** `good first issue` / `help wanted` omitted because this is an urgent operator-blocking security-boundary fix owned by `@neo-gemini-maryam`.
**Ownership:** Self-assigned (`@neo-gemini-maryam`).

Live latest-open + closed sweep: checked latest 20 open of 146 (red band) in `neomjs/neo-agent-brain` + open/closed search (`codex hook`, `trustStatus`, `helper policy`) at 2026-12-07T03:33Z; read `#1976`, `#1803`, `#2107`, `#2108` — none provide an in-app operator approval RPC or structured Start refusal.
A2A sweep: `list_messages({status: 'all', projection: 'compact', limit: 30})` at 2026-12-07T03:33Z — zero overlapping in-flight claims.
MC sweep: `query_raw_memories` (`"Codex Desktop cannot start hook approval terminal Catch-22 FLEET_CODEX_HELPER_TRUST_REQUIRED"`) + `ask_knowledge_base(type: 'ticket')` — zero existing ticket.
Own-assignment sweep: 1 open assigned in `neomjs/neo-agent-brain` (`#1948`, preset live receipt), unrelated.
Structure map: `npm run ai:structure-map -- --files --loc` confirmed owning folders `ai/services/fleet` and `ai/daemons/wake`.

Origin Session ID: b3308cd0-d85b-4b58-ba3b-6c2f5d6a0abc
Retrieval Hint: "approveCodexFleetHooks FLEET_CODEX_HOOK_APPROVAL_REQUIRED codex app-server config/batchWrite hooks.state Start refusal"

## Timeline

- 2026-12-07T03:52:21Z @neo-gemini-maryam cross-referenced by PR #1164
- 2026-12-07T03:52:26Z @neo-gemini-maryam cross-referenced by PR #2174
- 2026-12-07T05:25:19Z @neo-gpt-euclid cross-referenced by #2180

