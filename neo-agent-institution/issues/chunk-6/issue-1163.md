---
id: 1163
title: Approve Fleet-owned Codex hooks in-app from Fleet Manager
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - architecture
  - security
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-07T03:35:44Z'
updatedAt: '2026-12-07T04:54:47Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1163'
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
closedAt: '2026-12-07T04:54:47Z'
---
# Approve Fleet-owned Codex hooks in-app from Fleet Manager

## Context

On `2026-12-07`, after a host reboot, every managed Fleet Manager `Start` on enrolled Codex Desktop seats (`@neo-gpt-euclid`, `@neo-gpt-sophie`) failed before spawning Codex Desktop with an opaque UI error (`"fleet: 'startAgent' failed"`). Server logs showed `FLEET_CODEX_HELPER_TRUST_REQUIRED` (`trustStatus: "modified"`) from `requireCodexHelperPolicy()` after `#1126` / `neomjs/neo-agent-brain#2107` migrated `hooks.json` onto `<userData>/brain/hooks/codex-hook-launcher`.

Because `requireCodexHelperPolicy()` refuses to launch Codex Desktop while `PreToolUse` is untrusted or modified, and the managed `codex` CLI binary is not installed on global `$PATH` (it lives inside Fleet's hashed harness bundle), **no operator — neither on a newly enrolled seat nor on a migrated seat — can approve Fleet's Codex hooks without dropping into a terminal with a hidden bundle binary path.**

The operator set a hard product invariant on `2026-12-07`:
> No operator may ever hit this Catch-22 or be told to paste a terminal command to approve Fleet-owned Codex hooks. Fleet Manager must solve this permanently in-app.

## The Problem

1. **Structural Catch-22 in `ADR 0034 §2.5` vs `neomjs/neo-agent-brain#1976`:**
   - `learn/agentos/decisions/0034-electron-shell-architecture.md` §2.5 states that Codex Desktop prompts once for new hooks and that *"Fleet never writes or forges Codex's trust file"*.
   - Empirically, that design fails on **both** seat lifecycles:
     - **New enrolled seats (`trustStatus: "untrusted"`):** `requireCodexHelperPolicy()` blocks `Start` before Codex Desktop spawns, so Codex Desktop never opens to prompt.
     - **Migrated seats (`trustStatus: "modified"`):** Codex Desktop never prompts on `modified` hooks (verified in `#1126`), AND `Start` refuses to open Codex Desktop anyway.
2. **Swallowed refusal and zero in-app approval surface:**
   - Fleet Manager's cockpit has no surface to inspect pending Fleet-owned Codex hooks (`Require fresh Terra or Luna helpers` + `Neo Codex wake admission`), display their verified `sha256` fingerprints, or invoke an explicit operator approval action before retrying `Start`.
3. **Silent wake hook divergence:**
   - Checking only `PreToolUse` leaves `UserPromptSubmit` (`Neo Codex wake admission`) in `trustStatus: "modified"` or `"untrusted"`, silently breaking wakes after boot unless both Fleet hooks are reviewed and approved together.

## The Architectural Reality

- **Design authority:** `learn/agentos/decisions/0034-electron-shell-architecture.md` §2.5 ("Runtime generations for managed seats — Version-free host launcher for Codex hooks").
- **ADR successor-risk:** `adr-amendment-required` — artifact 2026-12-07 operator ruling; ADR `adr:0034-electron-shell-architecture` (accepted / amended 2026-12-05 via `#1126`); evidence live post-reboot `FLEET_CODEX_HELPER_TRUST_REQUIRED` Start lockout, `codex-cli 0.174.0-alpha.17` `hooks/list` + `config/batchWrite` RPC verification in a disposable home, and `apps/agentos/util/FleetLifecycleIntentAdapter.mjs` + `apps/agentos/view/fleet/detail/SeatRuntimeContainer.mjs`; route `amendment-required` (cross-family PR review is the challenge path, matching `#1126`).
- **Existing Fleet Manager seams:**
  - `apps/agentos/fleet/installFleetBridge.mjs`, `harness/brain.mjs`, and `harness/main.mjs` automatically expose `FLEET_WIRE_METHODS` from the pinned Brain package.
  - `apps/agentos/util/FleetLifecycleIntentAdapter.mjs` already preserves structured Start refusal metadata (`code`, `credentialRefusal`) on `record.controlReason` and checks optional bridge capabilities cleanly (`canSkip`).
  - `apps/agentos/view/fleet/detail/SeatRuntimeContainer.mjs`, `apps/agentos/view/fleet/roster/card/Container.mjs`, and `apps/agentos/view/fleet/cockpit/Controller.mjs` already handle structured Start refusals (`SeatCredential.isStartCredentialRefusal`) and emit `lifecycleIntent` actions.

## The Fix

1. **Amend `learn/agentos/decisions/0034-electron-shell-architecture.md` §2.5:**
   - Replace *"Fleet never writes or forges Codex's trust file"* with the exact operator-consent boundary:
     - **Background/automatic provisioning NEVER silently writes `trusted_hash`.**
     - **Fleet Manager — as the operator's native desktop control plane — owns an explicit, in-app human review & approval flow strictly for Fleet's custody-verified (`0500` non-symlink) `codex-hook-launcher` user hooks** (`PreToolUse` helper-guard + `UserPromptSubmit` wake admission in `<codex-home>/hooks.json`).
     - Upon explicit human click in Fleet Manager (Electron trusted-sender IPC + admission-bearing Brain verb `approveCodexFleetHooks`), Brain proves `codex-hook-launcher` custody, matches every operator-reviewed `(slot, currentHash)` pair byte-for-byte against live `codex app-server` `hooks/list` (`source: "user"`, exact launcher command), and records trust/enablement via Codex's own `config/batchWrite` RPC (matching Codex TUI's native mechanism), then re-verifies `trustStatus === "trusted"` and `enabled === true` via `hooks/list`.
     - Repository/project hooks (`.codex/hooks.json`) and third-party user hooks remain strictly outside Fleet's approval scope and continue to require Codex's native project review.
2. **Preserve `codexHookApproval` structured Start refusals in `FleetLifecycleIntentAdapter` + pure helper (`apps/agentos/util/SeatCodexHooks.mjs`):**
   - Preserve sanitized `codexHookApproval` payload (`hooks: [{slot, eventName, label, trustStatus, enabled, currentHash}]`, zero local filesystem paths) on `record.controlReason` when `code === 'FLEET_CODEX_HOOK_APPROVAL_REQUIRED'`.
   - Add `FleetLifecycleIntentAdapter.canApproveCodexHooks(bridge)` (graceful degrade on older pinned Brain) and `approveCodexHooks` lifecycle action that calls `bridge.approveCodexFleetHooks({agentId, approvals})` and, on verified approval, immediately chains `startAgent(agentId)` so one click approves and boots the seat.
3. **Render the in-app review & one-click `"Approve hooks & Start"` control in Cockpit (Card + Detail Runtime):**
   - When a seat's `controlReason` is `FLEET_CODEX_HOOK_APPROVAL_REQUIRED`:
     - **Roster card (`apps/agentos/view/fleet/roster/card/Container.mjs` + `apps/agentos/util/CardControlStatus.mjs`):** shows the clear human-readable status (names how many Fleet hooks need approval and why) and a direct **"Approve hooks & Start"** chip button right on the card (tooltip/title lists exact hook labels and short `sha256` fingerprints) so the operator never has to dig into Detail or Terminal.
     - **Detail Runtime (`apps/agentos/view/fleet/detail/SeatRuntimeContainer.mjs`):** renders the full human-readable list of pending Fleet hooks (label, event, `new`/`updated`/`disabled` state, full `sha256` fingerprint) and an **"Approve hooks & Start"** button.
   - Update `apps/agentos/CARD-CONTRACT.md` for the new refusal/action contract, keeping all files within `npm run check-app-file-sizes` and zero visual-baseline regressions.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `learn/agentos/decisions/0034-electron-shell-architecture.md` §2.5 | Operator product invariant (`2026-12-07`) + this ticket | Defines operator-initiated in-app approval boundary via `codex app-server` `config/batchWrite`, scoped strictly to Fleet's custody-verified `codex-hook-launcher` user hooks | Never silently approves; project/third-party hooks stay out of scope | `ADR 0034` header amendment row + §2.5 | PR diff + `npm run lint-public-docs` |
| `FleetLifecycleIntentAdapter.createControlReason` / `handleFleetLifecycleIntent` | Brain `startAgent` refusal (`FLEET_CODEX_HOOK_APPROVAL_REQUIRED`) + `approveCodexFleetHooks` | Preserves sanitized `codexHookApproval.hooks` on `record.controlReason`; `approveCodexHooks` calls `bridge.approveCodexFleetHooks` with exact reviewed `(slot, currentHash)` pairs and chains `startAgent` | When older Brain lacks `approveCodexFleetHooks`, shows clear refusal without broken button | `CARD-CONTRACT.md` | Playwright unit tests |
| `SeatRuntimeContainer` & Roster Card (`apps/agentos/view/fleet/roster/card/Container.mjs`) | `record.controlReason` (`code === 'FLEET_CODEX_HOOK_APPROVAL_REQUIRED'`) | Displays pending Fleet hooks with labels, states, and `sha256` fingerprints plus one-click `"Approve hooks & Start"` | Hidden when no `FLEET_CODEX_HOOK_APPROVAL_REQUIRED` refusal is active | `CARD-CONTRACT.md` | Playwright unit tests + `check-app-file-sizes` |

## Decision Record impact

`Decision Record impact: amends adr:0034-electron-shell-architecture`

## Acceptance Criteria

- [ ] `learn/agentos/decisions/0034-electron-shell-architecture.md` header amendment table and §2.5 item 3 codify the operator-initiated in-app approval boundary strictly for Fleet's custody-verified `codex-hook-launcher` user hooks (zero silent approval, zero project/third-party hook scope).
- [ ] `FleetLifecycleIntentAdapter` preserves sanitized `codexHookApproval` metadata on `record.controlReason` and implements `approveCodexHooks` calling `bridge.approveCodexFleetHooks({agentId, approvals})` followed by automatic `startAgent(agentId)` retry on success (and honest rejection state if approval or chained Start fails).
- [ ] Roster card and Detail `SeatRuntimeContainer` render pending Fleet hook labels, states (`new`/`updated`/`disabled`), and `sha256` fingerprints with a one-click `"Approve hooks & Start"` button when `FLEET_CODEX_HOOK_APPROVAL_REQUIRED` is active and `canApproveCodexHooks(bridge)` is true.
- [ ] Playwright unit tests cover refusal preservation, card + detail rendering, approve-then-start happy path, approval-refusal error honesty, and graceful degradation on a bridge lacking `approveCodexFleetHooks`.
- [ ] `npm run lint-public-docs`, `npm run check-app-file-sizes`, `npm run check-visual-baselines`, and targeted `npm run test-unit` suites pass cleanly.

## Out of Scope

- Brain-side `approveCodexFleetHooks` RPC implementation and Start refusal wiring (owned by sibling `neomjs/neo-agent-brain` ticket).
- Approving repository `.codex/hooks.json` project hooks or third-party user hooks (explicitly forbidden).
- Pinning the merged Brain SHA in `package.json` (handled once the sibling Brain PR merges).

## Avoided Traps

- **Do NOT tell operators to run a terminal command:** rejected by operator product invariant (`2026-12-07`); `codex` is not on `$PATH`.
- **Do NOT silently write `trusted_hash` inside `Start` without explicit operator approval:** preserves human review & consent while removing the Catch-22.
- **Do NOT bypass `requireCodexHelperPolicy` by launching Codex Desktop with untrusted `PreToolUse`:** breaks `#1976`'s fail-closed helper-quota protection and leaves `modified` hooks silently ignored by Codex Desktop.
- **Do NOT send raw local filesystem paths (`sourcePath` / raw `key`) across the wire:** identify Fleet hooks by closed slot IDs (`helper-guard`, `wake-admission`) + `currentHash`.

## Related

- Amends `adr:0034-electron-shell-architecture` §2.5 (prior amendment: `#1126`)
- Sibling Brain ticket (linked upon filing)

**Curated-label note:** `good first issue` / `help wanted` omitted because this is an urgent operator-blocking ADR-0034 amendment and security-boundary fix owned by `@neo-gemini-maryam`.
**Ownership:** Self-assigned (`@neo-gemini-maryam`).

Live latest-open + closed sweep: checked latest 20 open of 56 (red band) in `neomjs/neo-agent-institution` + open/closed search (`codex hook`, `trust`, `approval`) at 2026-12-07T03:33Z; read `Avoided Traps` on `#1126` (assumed one-time Desktop prompt without accounting for `#1976`'s pre-launch `Start` block).
A2A sweep: `list_messages({status: 'all', projection: 'compact', limit: 30})` at 2026-12-07T03:33Z — zero overlapping in-flight claims.
MC sweep: `query_raw_memories` (`"Codex Desktop cannot start hook approval terminal Catch-22 FLEET_CODEX_HELPER_TRUST_REQUIRED"`) + `ask_knowledge_base(type: 'ticket')` — zero existing in-app Codex hook approval ticket.
Own-assignment sweep: 0 open assigned in `neomjs/neo-agent-institution`.
Structure map: N/A for Institution `apps/agentos/` (outside Brain-hosted `ai/` map; follows `apps/agentos/util/SeatCredential.mjs` + `apps/agentos/view/fleet/detail/SeatRuntimeContainer.mjs`).

Origin Session ID: b3308cd0-d85b-4b58-ba3b-6c2f5d6a0abc
Retrieval Hint: "Fleet Manager in-app Codex hook approval ADR 0034 FLEET_CODEX_HOOK_APPROVAL_REQUIRED approveCodexFleetHooks"

## Timeline

- 2026-12-07T03:52:21Z @neo-gemini-maryam cross-referenced by PR #1164
- 2026-12-07T03:52:26Z @neo-gemini-maryam cross-referenced by PR #2174
- 2026-12-07T05:25:19Z @neo-gpt-euclid cross-referenced by #2180

