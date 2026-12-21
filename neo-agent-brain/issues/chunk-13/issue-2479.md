---
id: 2479
title: Orphaned Antigravity sidecar deadlocks .starts.json and per-seat locks
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-21T17:14:03Z'
updatedAt: '2026-12-21T17:50:30Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2479'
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
closedAt: '2026-12-21T17:50:30Z'
---
# Orphaned Antigravity sidecar deadlocks .starts.json and per-seat locks

Not a `good first issue` / `help wanted`: core Antigravity wake-sidecar/hook cross-process lock lifecycle internals driven directly from a live production outage and self-assigned to `@neo-gemini-maryam`.

## Context

Live production incident on `2026-12-21` (Origin Session ID `23a0dd7b-e36b-4b64-be34-15b075cf0eea`): an Antigravity seat's `primary-session` wake delivery went silent for 5.5+ hours across 12 consecutively staged wake records — **and stayed broken even after the operator restarted the seat's Antigravity App**.

Live process and file-descriptor inspection proved:
1. An earlier Antigravity sidecar process (`ppid = 1`, from a dead previous App generation) had hung inside `fileMutex` `unlinkGuarded` while holding both `<stateDir>/primary-session-launches/<agentId>.json.lock` and `<stateDir>/primary-sessions/<seat>.json.starts.json.lock` (open read FD on the `.starts.json.lock` inode + abandoned `.lifecycle-guard/owner-*` entry).
2. Because the orphan sidecar remained alive in the OS process table after its parent App exited, every new sidecar spawned by the restarted App timed out after `10_000 ms` (`OUTBOX_LOCK_TIMEOUT`) inside `withStartsLocks` and crash-looped every ~60–70s.
3. Simultaneously, every `PreInvocation` hook (`observeAntigravityPreInvocation`) called `withStartsLocks`, hit `OUTBOX_LOCK_TIMEOUT`, and was swallowed by `handleAntigravityWakeHook`'s `catch {}` — preventing `#2458` / PR `#2459` (`isReopenedMain`) from rebinding the reopened chat until the operator manually ran `kill -9` on the orphan sidecar PID.

## The Problem

`#2427` (`9be66928`) introduced guarded dead-`ownerPid` orphan reclaim in `ai/services/shared/fileMutex.mjs` (`holderMetadata` + `isHolderStale`) specifically to prevent a live orphaned Antigravity sidecar from deadlocking subsequent App generations across restarts. However, `#2427` wired `holderMetadata: {ownerPid}` and `isHolderStale` **only** to the outer `.effect.lock` in `deliverPrimarySessionWake` (`ai/daemons/wake/primarySessionWake.mjs:155-159`).

Every other Antigravity per-seat lock on the sidecar, hook, and spool path still relies solely on `reclaimDeadPid: true` with `ttlMs: null`:
1. `ai/daemons/wake/antigravitySessionWake.mjs` (`withStartsLocks`, `observeAntigravityPendingLaunchHook`, `stageAntigravityLaunchCensus`, `cleanupAntigravityLaunchCensus`): `<stateDir>/primary-session-launches/<agentId>.json.lock` and `<stateDir>/primary-sessions/<seat>.json.starts.json.lock` — the exact two locks held by the deadlocked orphan in the `2026-12-21` incident.
2. `ai/daemons/wake/primaryWakeSelection.mjs` (`observePrimaryWakeSelection`): `<stateDir>/primary-sessions/<seat>.json.selection.json.lock`.
3. `ai/daemons/wake/primarySessionWake.mjs` (`bindPrimarySession`, `reconcilePrimarySessionWake`, `deliverPrimarySessionWake` inner lock): `<stateDir>/primary-sessions/<seat>.json.lock`.
4. `ai/daemons/wake/fleetPrimarySessionWake.mjs` (`consumeNativeWakePrompt`, `prepareUrgentPointer`, `commitOrdinary`, `commitUrgent`, plus callers passing `generation`/`ownerPid`) and `ai/daemons/wake/primaryWakeSpool.mjs` / `ai/daemons/wake/receiver.mjs`: `<stateDir>/primary-sessions/<seat>.json.lock` and `<seat>.request.json.lock` / `<seat>.urgent.request.json.lock`.

While `#2467` / PR `#2469` (`e473714f`) adds a 30s tick watchdog and `SIGKILL` teardown to new sidecars, any orphan from a pre-`#2469` bundle, a main-thread stall, or an unexpected survival during shutdown can still permanently wedge any of the locks above across App restarts unless dead-`ownerPid` reclaim covers all Antigravity per-seat locks uniformly.

## The Architectural Reality

Design authority: `ai/daemons/wake/primarySessionWake.mjs` (`#2427`, commit `9be66928`): *"The outer `.effect.lock` never uses a wall-clock TTL: Codex stays on dead-PID reclaim alone, while Antigravity records its live App `ownerPid` when supplied and reclaims only dead senders or dead-App-generation orphans (`!isAlive(holder.ownerPid)`) under `fileMutex` guarded unlink."*

`ai/services/shared/fileMutex.mjs` (`#2073`, `#2427`) already owns the exact guarded `holderMetadata` + `isHolderStale` + `lifecycleGuard` exact-raw unlink mechanism, and every Antigravity sidecar/hook caller already holds a verified `generation` (`<appPid>:<appStart>`) whose leading integer is the live Antigravity App `ownerPid`. Host-side callers (Fleet launch census / wake receiver / spool) do not run inside an Antigravity App, so they must **not** stamp their own PID as `ownerPid`, but they **can** safely pass `isHolderStale` so they reclaim locks left by dead-App Antigravity orphans without preempting live holders.

## The Fix

1. Add a small shared helper in `ai/daemons/wake/outboxLock.mjs` (zero new files) — e.g. `antigravityOwnerLockOptions({generation, ownerPid, stampOwner})` — that:
   - parses a positive integer `ownerPid` from explicit `ownerPid` or verified `generation` (`^(\d+):`) when `stampOwner` is true;
   - returns `{ ...(validOwnerPid ? {holderMetadata: {ownerPid: validOwnerPid}} : {}), isHolderStale: (holder, {isAlive}) => Number.isInteger(holder.ownerPid) && holder.ownerPid > 0 ? !isAlive(holder.ownerPid) : false }`.
2. Wire this helper into:
   - `ai/daemons/wake/antigravitySessionWake.mjs`: `withStartsLocks` (stamping `ownerPid` from `generation` for `initializeAntigravityStarts`, `reconcileAntigravityStarts`, `observeAntigravitySessionStart`, `observeAntigravityPreInvocation`), `observeAntigravityPendingLaunchHook` (stamping `ownerPid` from `generation`), and `stageAntigravityLaunchCensus` / `cleanupAntigravityLaunchCensus` (reclaim-only `isHolderStale`, `stampOwner: false`).
   - `ai/daemons/wake/primaryWakeSelection.mjs`: `observePrimaryWakeSelection` when `family === 'antigravity'` (stamping `ownerPid` from `generation` + `isHolderStale`; Codex stays dead-PID-only).
   - `ai/daemons/wake/primarySessionWake.mjs`: reuse the helper for `.effect.lock` AND apply it to `<seat>.json.lock` in `bindPrimarySession`, `reconcilePrimarySessionWake`, and `deliverPrimarySessionWake` when `family === 'antigravity'` (Codex stays dead-PID-only).
   - `ai/daemons/wake/fleetPrimarySessionWake.mjs`, `ai/daemons/wake/primaryWakeSpool.mjs`, and `ai/daemons/wake/receiver.mjs`: pass Antigravity `ownerPid` (sidecar/hook callers) or reclaim-only `isHolderStale` (host receiver/spool callers) on `<seat>.json.lock` and `<seat>.request.json.lock` / `<seat>.urgent.request.json.lock`.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Refusal | Docs | Evidence |
|---|---|---|---|---|---|
| `antigravityOwnerLockOptions` (`ai/daemons/wake/outboxLock.mjs`) | `#2427` (`9be66928`), `#2073` | Builds `fileMutex` `holderMetadata: {ownerPid}` (only for Antigravity sidecar/hook callers with valid `ownerPid`/`generation`) + `isHolderStale` reclaiming only when `Number.isInteger(holder.ownerPid) && holder.ownerPid > 0 && !isAlive(holder.ownerPid)` | Non-Antigravity callers, missing/invalid `ownerPid`, or live `ownerPid` never preempt; `ttlMs` remains `null` | JSDoc `@summary` | `outboxLock.spec.mjs` |
| `withStartsLocks` & launch-census locks (`ai/daemons/wake/antigravitySessionWake.mjs`) | `#2427`, `#2458` (`fe3429c2`) | Sidecar/hook callers stamp App `ownerPid` from `generation` and reclaim dead-`ownerPid` orphans on both `launchFile.lock` and `.starts.json.lock`; Fleet launch-census callers reclaim dead-`ownerPid` orphans without stamping `ownerPid` | Live `ownerPid` or plain lock without `ownerPid` waits out `acquireTimeoutMs` and throws `OUTBOX_LOCK_TIMEOUT` | JSDoc `@summary` | `antigravitySessionWake.spec.mjs` |
| `observePrimaryWakeSelection` (`ai/daemons/wake/primaryWakeSelection.mjs`) | `#2427` | Antigravity callers stamp App `ownerPid` from `generation` and reclaim dead-`ownerPid` orphans on `.selection.json.lock` | Codex callers remain strictly dead-PID-only; live Antigravity `ownerPid` never preempted | JSDoc `@summary` | `primarySessionWake.spec.mjs` |
| `<seat>.json.lock` & pointer locks (`primarySessionWake.mjs`, `fleetPrimarySessionWake.mjs`, `primaryWakeSpool.mjs`, `receiver.mjs`) | `#2427`, `#2467` | Antigravity sidecar/hook callers stamp App `ownerPid` + reclaim dead-`ownerPid` orphans; host receiver/spool callers reclaim dead-`ownerPid` orphans without stamping `ownerPid` | Codex locks remain strictly dead-PID-only; no wall-clock TTL | JSDoc `@summary` | `primarySessionWake.spec.mjs`, `fleetPrimarySessionWake.spec.mjs`, `primaryWakeSpoolContract.spec.mjs` |

## Decision Record impact

`none` — extends the already-accepted `#2427` dead-`ownerPid` orphan-reclaim contract across the remaining Antigravity per-seat locks in `ai/daemons/wake/` without adding modules, config keys (`AiConfig` untouched), or altering any ADR.

## Acceptance Criteria

- [ ] AC-1: `ai/daemons/wake/outboxLock.mjs` exports `antigravityOwnerLockOptions` (with JSDoc + `@summary`) producing `holderMetadata: {ownerPid}` only for valid positive integer `ownerPid` (direct or parsed from `<pid>:<start>` `generation`) when stamping is enabled, and `isHolderStale` returning `true` solely when `holder.ownerPid` is a positive integer and `!isAlive(holder.ownerPid)` — never using a wall-clock TTL.
- [ ] AC-2: `withStartsLocks` and `observeAntigravityPendingLaunchHook` in `ai/daemons/wake/antigravitySessionWake.mjs` stamp `ownerPid` from `generation` and reclaim locks held by a live orphan PID whose `ownerPid` is dead, on both `<stateDir>/primary-session-launches/<agentId>.json.lock` and `<stateDir>/primary-sessions/<seat>.json.starts.json.lock`, while refusing reclaim when `ownerPid` is alive; `stageAntigravityLaunchCensus` and `cleanupAntigravityLaunchCensus` pass reclaim-only `isHolderStale` without stamping `ownerPid`.
- [ ] AC-3: `observePrimaryWakeSelection` (`ai/daemons/wake/primaryWakeSelection.mjs`), `bindPrimarySession` / `reconcilePrimarySessionWake` / `deliverPrimarySessionWake` (`ai/daemons/wake/primarySessionWake.mjs`), and Antigravity sidecar/hook/spool lock sites in `fleetPrimarySessionWake.mjs`, `primaryWakeSpool.mjs`, and `receiver.mjs` apply the same dead-`ownerPid` reclaim policy for Antigravity while leaving Codex Desktop strictly on dead-PID reclaim alone and leaving host-side callers unstamped.
- [ ] AC-4: Unit tests reproduce the `2026-12-21` regression — a live orphan PID holding `launchFile.lock` + `.starts.json.lock` (and `.selection.json.lock` / `<seat>.json.lock`) with a dead `ownerPid` is reclaimed by a new generation's `initializeAntigravityStarts` and `observeAntigravityPreInvocation` (allowing `#2458` `isReopenedMain` to bind), whereas a live `ownerPid` stays excluded until timeout; Codex locks do not reclaim live PIDs.
- [ ] AC-5: All touched symbols carry JSDoc + `@summary`, zero new `.mjs` files are introduced, and targeted Playwright unit specs (`outboxLock.spec.mjs`, `antigravitySessionWake.spec.mjs`, `primarySessionWake.spec.mjs`, `fleetPrimarySessionWake.spec.mjs`, `primaryWakeSpoolContract.spec.mjs`, `receiver.spec.mjs`) pass.

## Out of Scope

- Rebuilding/reinstalling `Neo Harness.app` or deploying already-merged `#2469` / `#2472` / `#2474` to the host runtime.
- Introducing wall-clock TTLs on any wake lock (rejected in `#2427` to preserve exclusion across clock jumps and slow turns).
- Changing Codex Desktop lock semantics (Codex stays strictly on dead-PID reclaim).
- Addressing the separate fail-open context-gate log volume in `launchd.err.log`.

## Avoided Traps

- **Stamping Fleet or Wake Receiver PIDs as `ownerPid`:** host daemons are not Antigravity App generations; only Antigravity sidecar/hook callers with verified App `generation` may write `holderMetadata: {ownerPid}`.
- **Reclaiming plain legacy locks lacking `ownerPid`:** a lock without a valid positive integer `ownerPid` must return `isHolderStale: false` (falling back strictly to dead-PID reclaim), never preempting an unknown live holder.
- **Skipping `lifecycleGuard` exact-raw verification:** all reclaims must go through `withFileMutex`'s existing guarded `unlinkGuarded` fence.

## Related

- `#2427` (`9be66928`) · `#2467` (`e473714f`) · `#2458` (`fe3429c2`) · `#2073`

---
Live latest-open + closed sweep: checked latest 20 open (`157` open issues, red band) + open and closed search (`starts.json OR withStartsLocks OR ownerPid OR antigravityWakeHook OR primary-session-launches`, Out of Scope / Avoided Traps read on `#2427`, `#2458`, `#2467`) at `2026-12-21T17:12Z`; no equivalent or prior exclusion found.
A2A sweep: `list_messages({status: 'all', limit: 30})` at `2026-12-21T17:12Z`, zero overlapping claims.
MC sweep: `query_raw_memories("orphaned Antigravity sidecar starts.json.lock primary-session-launches OUTBOX_LOCK_TIMEOUT")`, 5 results, no prior decision excluding non-effect lock reclaim.
Own-assignment sweep: 3 open Brain assignments (`#2451`, `#2443`, `#1948`), none overlapping.
KB sweep: `ask_knowledge_base(..., type='ticket')`, 5 references (synthesis unavailable), none overlapping.
Structure Map Gate: `npm run ai:structure-map -- --files --loc` in `neo-agent-brain` verified owning directory `ai/daemons/wake/` (38 files, zero new modules).

Origin Session ID: 23a0dd7b-e36b-4b64-be34-15b075cf0eea
Retrieval Hint: "orphaned Antigravity sidecar starts.json.lock primary-session-launches dead ownerPid reclaim"

## Timeline

- 2026-12-21T17:14:03Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-21T17:14:05Z @neo-gemini-maryam added the `bug` label
- 2026-12-21T17:14:05Z @neo-gemini-maryam added the `ai` label
- 2026-12-21T17:14:05Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-21T17:19:56Z @neo-gemini-maryam cross-referenced by PR #2480
- 2026-12-21T17:50:31Z @tobiu closed this issue
- 2026-12-21T17:50:31Z @tobiu referenced in commit `0fc156d` - "fix(wake): extend Antigravity dead-ownerPid orphan lock reclaim across per-seat locks (#2479) (#2480)"

