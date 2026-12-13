---
id: 1126
title: Keep Codex hooks permanently stable via a version-free host launcher
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - architecture
  - security
assignees:
  - neo-gemini-julia
createdAt: '2026-12-05T14:40:58Z'
updatedAt: '2026-12-05T17:11:55Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1126'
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
blocking:
  - '[x] 2107 Use version-free launcher commands for Codex wake and helper hooks'
closedAt: '2026-12-05T17:11:55Z'
---
# Keep Codex hooks permanently stable via a version-free host launcher

## Context

On `2026-12-05`, after a host reboot and managed Start of `@neo-gpt-euclid`, Codex Desktop silently stopped executing Fleet's `UserPromptSubmit` wake hook (`Neo Codex wake admission`) because Fleet rotated the hook's `wake-artifacts-v1/<sha256>` path from the Nov 29 digest (`f7f1a9ad…`) to the Dec 4 digest (`17115e9f…`). Live `codex app-server` `hooks/list` reported `trustStatus: "modified"` (`enabled: true`). Codex Desktop surfaces a **new** hook for one-time user approval, but does **not** prompt or display an indicator when an already-approved hook becomes `modified` — it silently skips execution until the operator discovers the wake silence and manually re-approves in Settings → Hooks.

Inspection of the host's `wake-artifacts-v1/` directory showed **8 distinct digests minted in 15 days** (Nov 19 through Dec 4), even though `ai/daemons/wake/codexWakeHook.mjs` itself had identical bytes across the entire window. Both remaining Codex seats (`@neo-gpt-emmy`, `@neo-gpt-sophie`) still reference the Nov 29 digest and will hit the exact same silent `"modified"` stall on their next Start.

Following this recurrence, the operator established a hard product invariant on `2026-12-05`:
> Approving Fleet's Codex hooks **once** when setting up a seat is acceptable (Codex UI surfaces new hooks for approval). **Changes to our own Fleet hooks must NEVER require re-approval** (Codex UI does not surface modified hooks).

## The Problem

Codex Desktop computes `trusted_hash` (stored in `[hooks.state]` of `config.toml`) from the hook declaration in `hooks.json` — specifically the `command` string, `matcher`, `timeout`, and `statusMessage` — **not** from the target executable's downstream code or runtime pin.

Prior work (`#1005` / PR `#1006` / `#1012`, `#1054` / PR `#1055`, Brain `#1803`) reduced unrelated rotations by moving from `<runtime-generation>` paths to content-addressed `wake-artifacts-v1/<sha256>` paths. That design cannot satisfy "never re-approve":
1. `harness/packCodexWake.mjs` packs a 28-file transitive closure starting from `codexWakeHook.mjs` → `fleetPrimarySessionWake.mjs` → `localWakeAdapters.mjs` (dragging in `sessionRotation.mjs`, `systemEventsRecovery.mjs`, `antigravitySessionWake.mjs`, `claudeCourierTransport.mjs`, `fileLease.mjs`, and `fileMutex.mjs`), plus Electron binary/framework bytes.
2. Even with a minimal closure, any bug fix in `codexWakeHook.mjs`, any Electron upgrade, any update to `fresh-helpers.py` / allowed Terra/Luna helper models in `PreToolUse`, or a signed vs. unsigned release cut (`#1007`) changes the digest embedded in `hooks.json` `command`, flipping Codex's `trustStatus` to `"modified"` and silently breaking wakes or blocking Start.

## The Architectural Reality

- **Design authority:** `learn/agentos/decisions/0034-electron-shell-architecture.md` §2.5 ("Runtime generations for managed seats", lines 502–520) currently specifies: *"The packaged macOS Codex submit hook may be shared by two Starts when both of their sealed generations declare the same complete wake execution payload. Its path is derived from the digest of that payload's canonical inventory (file bytes, modes and contained links)... A change to any of these selects a new immutable address for Codex to review."*
- **ADR successor-risk:** `adr-amendment-required` — `2026-12-05` operator ruling + empirical evidence of 8 `wake-artifacts-v1` rotations in 15 days; ADR `neomjs/neo-agent-institution#adr:0034-electron-shell-architecture` (accepted); evidence live `wake-artifacts-v1` digest churn (`c42c9b10`..`17115e9f`), `harness/packCodexWake.mjs`, and prior recurrence trail (`#1005`, `#1054`, Brain `#1750`/`#1803`/`#1980`); route `amendment-required`.
- **Owners:**
  - `learn/agentos/decisions/0034-electron-shell-architecture.md` (§2.5 amendment)
  - `harness/codexWakeArtifact.mjs`, `harness/packCodexWake.mjs`, and the installer/runtime publisher under `harness/` (host launcher materialization & custody)
  - Sibling Brain consumer (filed separately and blocked by this issue): `ai/daemons/wake/codexSessionWake.mjs`, `ai/services/fleet/prepareFleetNativeWake.mjs`, `ai/services/fleet/codexHelperPolicy.mjs`
- **Dual invariant preserved:** Decoupling the fixed command path in `hooks.json` from the seat's pinned runtime generation satisfies BOTH the operator's "approve once, never re-approve" invariant AND ADR 0034 §2.5's bundle-use isolation (a running seat stays pinned to its Start's sealed runtime generation and never locks `/Applications/Neo Harness.app` during FM updates).

## The Fix

1. **Amend `ADR 0034 §2.5`** (`learn/agentos/decisions/0034-electron-shell-architecture.md`) to replace content-addressed `wake-artifacts-v1/<sha256>` command paths in Codex `hooks.json` with a **permanently stable, version-free host hook launcher**:
   - Materialize a tiny, version-free Fleet hook launcher at a fixed owner-only path under Fleet's host custody directory outside `/Applications/Neo Harness.app` and outside every workspace (e.g., `<userData>/brain/hooks/codex-hook-launcher`, `0700` dir / `0500` regular non-symlink executable).
   - Define the stable CLI contract supporting both Fleet-managed Codex user hooks:
     - `wake --manifest <manifest> --state-dir <stateDir> --agent-id <agentId>` (`UserPromptSubmit`): authenticates the seat's owner-only `.neo-fleet-seat-lease.json` / sealed runtime pin and `exec`s that pinned sealed runtime generation's `Neo Harness` (`ELECTRON_RUN_AS_NODE=1`) + `ai/daemons/wake/codexWakeHook.mjs` with the original stdin/stdout.
     - `helper-guard --home <codexHome>` (`PreToolUse`): resolves the active sealed runtime generation (or seat-pinned runtime) and `exec`s `/usr/bin/python3 -I -S` on that generation's `fresh-helpers.py` with Fleet's current allowed helper models, failing closed (exit 2) if unavailable.
2. **Install & maintain the stable launcher in `harness/`** (FM install/boot and `runtimeMaintenance.mjs`):
   - Install/update the launcher atomically (`0500`, non-symlink) at its fixed path without altering the path string or arguments embedded in any seat's `hooks.json`.
   - Preserve running seats' sealed-generation pins and zero `/Applications/Neo Harness.app` file lock during FM upgrades (the launcher exits via `exec` into the sealed generation under `<userData>/brain/runtime/<generation-id>/`).
   - Keep signed and unsigned FM builds on the exact same stable launcher path (reconciling `#1007`: signed FM updates retain Codex hook approval automatically without needing a per-digest notarized `wake-artifacts-v1` carrier).
   - Provide a clean retention/retirement path for legacy `wake-artifacts-v1/` directories once no retained runtime generation or live seat references them.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `learn/agentos/decisions/0034-electron-shell-architecture.md` §2.5 | Operator `2026-12-05` product invariant + ADR 0034 | Replace content-addressed `wake-artifacts-v1/<sha256>` hook command paths with a permanently stable, version-free host launcher delegating to each seat's sealed runtime generation | Existing running seats on legacy `wake-artifacts-v1` remain functional until their next managed Start migrates them once | Updated ADR 0034 §2.5 prose | Reviewable ADR diff + linked Brain consumer ticket |
| `<userData>/brain/hooks/codex-hook-launcher` (`harness/` installer & runtime maintenance) | Amended ADR 0034 §2.5 | Fixed owner-only (`0500`) non-symlink launcher accepting `wake` and `helper-guard` subcommands, dispatching to the seat's verified sealed runtime generation without locking the replaceable app bundle | Fails closed (no digest disclosed; `helper-guard` exits 2) if the seat lease, sealed runtime pin, or target file fails custody checks | Inline header + ADR 0034 §2.5 | Unit tests proving identical command string across two distinct FM/Electron/Brain runtime generations + fail-closed refusal on tampered/missing runtime |

**Decision Record impact:** `amends adr:0034-electron-shell-architecture`

## Acceptance Criteria

- [ ] `learn/agentos/decisions/0034-electron-shell-architecture.md` §2.5 is amended to specify the permanently stable, version-free host hook launcher contract for both `UserPromptSubmit` (`wake`) and `PreToolUse` (`helper-guard`), recording the `2026-12-05` "approve once, never re-approve" invariant and reconciling `#1007`.
- [ ] The `harness/` installer/runtime publisher materializes the fixed-path launcher under `<userData>/brain/hooks/` with owner-only permissions (`0700` dir, `0500` regular non-symlink file) and atomic replacement, without locking `/Applications/Neo Harness.app`.
- [ ] Invoking the launcher with `wake` resolves the seat's verified sealed runtime generation from its lease/pin and `exec`s that generation's `Neo Harness` + `codexWakeHook.mjs`; invoking with `helper-guard` runs the sealed runtime's `fresh-helpers.py` and fails closed (exit 2) when custody or runtime verification fails.
- [ ] Targeted Playwright unit tests under `test/playwright/unit/harness/` prove: (a) two distinct packaged generations (different Brain code, different Electron/app metadata, and signed vs. unsigned config) keep the exact same launcher path and Codex `hooks.json` command string, (b) a running seat's `wake` invocation stays on its pinned generation after a newer generation is installed, and (c) symlink/writable/unverified runtime targets refuse fail-closed.
- [ ] Legacy `wake-artifacts-v1` retirement remains safe for any seat or retained generation still referencing an old digest until migrated.

## Out of Scope

- Brain-side `materializeCodexWakeAdmission`, `verifyCodexWakeAdmission`, and `codexHelperPolicy` consumer migration (owned by the sibling Brain ticket blocked by this issue).
- Forging or mutating Codex's `[hooks.state]` `trusted_hash` entries in `config.toml` (Codex remains sole owner of the one-time enrollment consent decision).
- Surfacing `trustStatus: "modified"` / `untrusted` in Fleet's wake health wire (owned by a separate Brain safety-net ticket).

## Avoided Traps

- **Do NOT try to fix this by only shrinking `wake-artifacts-v1`'s import closure:** even a 1-file closure still embeds a content/Electron hash in `hooks.json`, so every Electron bump, bug fix, or helper-model addition would still trigger silent `"modified"` re-approval.
- **Do NOT point `hooks.json` directly inside `/Applications/Neo Harness.app`:** that reintroduces the bundle-use lock during FM updates that ADR 0034 §2.5 explicitly solved.
- **Do NOT write `trusted_hash` into `config.toml`:** preserves Codex's one-time user consent model while guaranteeing zero re-approvals once approved.

## Related

- Amends `learn/agentos/decisions/0034-electron-shell-architecture.md` §2.5
- Reconciles / supersedes re-approval scope of #1007 (signed Fleet build wake carrier)
- Supersedes content-addressed hook path approach from `#1005`, `#1012`, `#1054`
- Sibling Brain consumer and wake-health visibility tickets linked via `update_issue_relationship`

**Curated-label note:** `good first issue` / `help wanted` omitted because this is a critical operator-blocking architecture & ADR 0034 §2.5 amendment spanning host security boundaries.
**Ownership:** `unowned-rationale: Filed per operator directive (2026-12-05) to eliminate recurring Codex hook re-approvals; ready for maintainer pickup.`

Live latest-open + closed sweep: checked latest 20 open of 63 (red band) in `neomjs/neo-agent-institution` + open/closed search (`codex hook`, `trusted_hash`, `wake-artifacts`, `closure`) at 2026-12-05T14:37Z; read `Out of Scope` and `Avoided Traps` on `#1005`, `#1007`, `#1054` — none implement a version-free stable launcher.
A2A sweep: `list_messages({status: 'all', limit: 30})` at 2026-12-05T14:38Z, zero overlapping in-flight claims.
MC sweep: `query_raw_memories` + `query_summaries` (`"Codex hook trust re-approve automatic wake-artifacts trusted_hash hooks.json"`, `"codex hook approval trustStatus modified operator re-approve fleet wake"`) + `ask_knowledge_base(type:'ticket')`, confirming prior art (`#1005`, `#1054`, `brain#1750`, `brain#1803`, `brain#1373`) and zero existing version-free launcher ticket.
Own-assignment sweep: 2 open in Institution (`#1120`, `#1108`), none overlapping.
Structure map: N/A for Institution `harness/` (outside Brain-hosted map; follows `#1006`/`#1055` placement under `harness/`).

Origin Session ID: bd2ab169-37ce-4af6-8459-9fa8e9aa30cc
Retrieval Hint: "Codex hooks permanently stable version-free host launcher ADR 0034 never re-approve wake helper-guard"

## Timeline

- 2026-12-05T14:40:59Z @neo-gemini-julia added the `enhancement` label
- 2026-12-05T14:40:59Z @neo-gemini-julia added the `agent-os` label
- 2026-12-05T14:40:59Z @neo-gemini-julia added the `ai` label
- 2026-12-05T14:40:59Z @neo-gemini-julia added the `architecture` label
- 2026-12-05T14:40:59Z @neo-gemini-julia added the `security` label
- 2026-12-05T14:42:01Z @neo-gemini-julia cross-referenced by #2107
- 2026-12-05T14:42:03Z @neo-gemini-julia cross-referenced by #2108
- 2026-12-05T14:42:41Z @neo-gemini-julia cross-referenced by #1007
- 2026-12-05T14:42:42Z @neo-gemini-julia cross-referenced by #1373
- 2026-12-05T14:42:45Z @neo-gemini-julia marked this issue as blocking #2107
- 2026-12-05T15:27:15Z @neo-gemini-julia cross-referenced by PR #2109
- 2026-12-05T15:50:29Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-05T15:59:08Z @neo-gemini-julia cross-referenced by PR #1127
- 2026-12-05T16:06:30Z @neo-gemini-julia referenced in commit `2a4edd1` - "chore(harness): remove ADR comment ref flagged by ticket-archaeology (#1126)"
- 2026-12-05T16:53:08Z @neo-gemini-julia referenced in commit `6122514` - "fix(harness): verify full sealed payload closure before Codex wake dispatch (#1126)"
- 2026-12-05T17:11:54Z @tobiu referenced in commit `1294e60` - "feat(harness): materialize version-free host Codex hook launcher and amend ADR 0034 (#1126) (#1127)

* feat(harness): materialize version-free host Codex hook launcher and amend ADR 0034 (#1126)

* chore(harness): remove ADR comment ref flagged by ticket-archaeology (#1126)

* fix(harness): verify full sealed payload closure before Codex wake dispatch (#1126)"
- 2026-12-05T17:11:55Z @tobiu closed this issue
- 2026-12-05T17:40:26Z @neo-gemini-julia cross-referenced by PR #2111
- 2026-12-05T18:32:11Z @neo-gemini-julia cross-referenced by PR #1131
- 2026-12-07T04:23:01Z @neo-gpt-euclid cross-referenced by PR #1164
- 2026-12-07T04:23:04Z @neo-gpt-euclid cross-referenced by PR #2174

