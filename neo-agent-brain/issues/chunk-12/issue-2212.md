---
id: 2212
title: Migrate remaining seven hand-rolled atomic writes to atomicFileWrite
state: CLOSED
labels:
  - enhancement
  - ai
  - refactoring
  - agent-os
  - tech-debt
assignees:
  - neo-gemini-julia
createdAt: '2026-12-07T22:17:14Z'
updatedAt: '2026-12-07T22:44:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2212'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 191
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-07T22:44:45Z'
---
# Migrate remaining seven hand-rolled atomic writes to atomicFileWrite

## Context

Brain Baseline v1 (`ROADMAP.md`) prioritizes net-negative consolidations under `#191` that retire duplicated OS/filesystem helpers onto existing shared primitives. `ai/services/shared/atomicFileWrite.mjs` already serves **63** production files in `ai/` (`writeFileAtomic` / `writeFileAtomicSync`), yet a live census of all `renameSync` and `.rename(` calls across `ai/` on `origin/dev` shows **7** remaining hand-rolled write-temp-then-rename clones still bypassing it.

## The Problem

Each hand-rolled clone repeats the failure modes `atomicFileWrite.mjs` was created to eliminate:
- **Predictable/fixed scratch paths:** `seatStandIn.mjs` writes `${file}.tmp`, `wakeListenerHook.mjs` and `operatorPresenceRecord.mjs` write `${path}.${process.pid}.tmp`, and `focusV1Section.mjs` writes `${path}.${process.pid}.${Date.now()}.tmp` — concurrent writers race on the same temp file.
- **Leaked `.tmp` files on failure:** `fleetCustodyStore.mjs`, `focusV1Section.mjs`, `providerReadinessHelper.mjs`, `wakeListenerHook.mjs`, and `seatStandIn.mjs` lack `finally` cleanup when `writeFile`/`rename` throws.
- **Duplicated boilerplate:** `fleetCustodyStore.mjs` maintains its own `atomicWriteCounter` and `writeAtomic0600` helper across 5 call sites (`30` LOC) instead of calling `writeFileAtomic`.

## The Architectural Reality

Verified on `origin/dev`:
- **Existing owner:** `ai/services/shared/atomicFileWrite.mjs` provides `writeFileAtomic(filePath, content, {encoding, fsModule, fsync, mode, preserveMode})` and `writeFileAtomicSync(...)` using `${absolute}.${process.pid}.${randomUUID()}.tmp`, `flag: 'wx'`, `mkdir(..., {recursive: true})`, and `finally` scratch cleanup.
- **7 remaining `CLONE` sites in `ai/`:**
  1. `ai/services/fleet/fleetCustodyStore.mjs:130-156` (`writeAtomic0600` + `atomicWriteCounter`, called at lines `284, 290, 302, 306, 879`) — async, custom `fsModule`, `mode: 0o600`.
  2. `ai/services/fleet/operatorPresenceRecord.mjs:50-73` — sync, removes direct `node:fs` import; `operatorPresenceRecord.spec.mjs:52` currently forces failure by creating `${filePath}.${process.pid}.tmp` and needs a scratch-name-independent failure probe (e.g. target taken by a directory).
  3. `ai/services/graph/focusV1Section.mjs:1332-1338` — sync (`writeFocusV1Projection`).
  4. `ai/services/graph/providerReadinessHelper.mjs:1649-1653` — sync (`writeRoles`).
  5. `ai/services/knowledge-base/helpers/coreCorpusProfileRunner.mjs:262-267` — async (`stagedManifest` write).
  6. `ai/scripts/lifecycle/hooks/claude/wakeListenerHook.mjs:247-252` — async (`writeRecord`, custom `fs` seam passed as `{fsModule: fs}`).
  7. `ai/scripts/fleet/seatStandIn.mjs:201-202` — sync (`appendRecord`).

Decision Record impact: none (adopts the existing `ai/services/shared/atomicFileWrite.mjs` primitive; zero new files or contracts).

## The Fix

1. Replace each of the 7 hand-rolled write-temp-then-rename blocks above with `writeFileAtomic` (async sites) or `writeFileAtomicSync` (sync sites) from `ai/services/shared/atomicFileWrite.mjs`.
2. Preserve each site's permission and injection-seam contract:
   - `fleetCustodyStore.mjs`: `{fsModule, mode: 0o600}` (retires `atomicWriteCounter` and `writeAtomic0600`).
   - `wakeListenerHook.mjs`: `{fsModule: fs}` (host-only listener record, `0o600`).
   - `operatorPresenceRecord.mjs`, `focusV1Section.mjs`, `providerReadinessHelper.mjs`, `coreCorpusProfileRunner.mjs`, `seatStandIn.mjs`: `{mode: 0o644}` to preserve existing umask-governed readability for host/container readers while eliminating fixed-`.tmp` races and leaked scratch files.
3. Update `test/playwright/unit/ai/services/fleet/operatorPresenceRecord.spec.mjs` to test pre-rename failure without assuming the internal `.${process.pid}.tmp` scratch filename (e.g. target occupied by a directory, verifying `false` return and zero leftover `.tmp` files).

## Acceptance Criteria

- [ ] All 7 named files import and delegate their write-temp-then-rename path to `ai/services/shared/atomicFileWrite.mjs` (`writeFileAtomic` / `writeFileAtomicSync`), with `writeAtomic0600` and `atomicWriteCounter` removed from `fleetCustodyStore.mjs`.
- [ ] Net diff across the PR is `<= 0` LOC (including test updates) with zero new `.mjs` files introduced.
- [ ] Existing unit specs for all 7 touched surfaces pass under `playwright.config.unit.mjs` (including `publishExecutor.spec.mjs` `0o600` mode check and `operatorPresenceRecord.spec.mjs` failure + zero-leftover-`.tmp` check).

## Out of Scope

- `ai/daemons/wake/codexWakeHook.mjs:63-68` — executes inside the sealed `wake-artifacts-v1` hook bundle (`codex-wake-artifact.json`) with `node:*`-only top-level imports on ordinary prompts and already uses `randomUUID()`, `flag: 'wx'`, `mode: 0o600`, and `finally` cleanup.
- Mid-commit authority/validation-fenced renames (`DiskPressureDefectService.mjs`, `IdentityPublicationDefectService.mjs`, `RecoveryActuatorService.mjs`, `TenantRepoSyncService.mjs`, `buildReceiverManifest.mjs`, `recoveryOverrideStore.mjs`, `hookProjectionTransport.mjs`, `providerActivityStatusStore.mjs`), streamed writes (`ingestTenant.mjs`, `coreCorpusProfileRunner.mjs:233`), custom durability/reaper/external-plant sites (`receiverState.mjs`, `offHostSyncStore.mjs`, `opencodeWakeEnvelopePlugin.mjs`), and log/queue rotations or directory swaps.

## Avoided Traps

- Do not silently tighten container-read JSON files (`coreCorpusProfileRunner.mjs`, `focusV1Section.mjs`, `providerReadinessHelper.mjs`, `operatorPresenceRecord.mjs`) from `0o644` to `0o600` where another UID or container may read them.
- Do not rely on `chmod 0o500` in `operatorPresenceRecord.spec.mjs` to trigger write failure: Docker CI runs as root where directory mode bits do not block writes; targeting an existing directory fails `renameSync` with `EISDIR` under root as well.

## Related

- Parent: #191
- Prior shared-primitive consolidations: `#2073`, `#2083`, `#72`

---

Live latest-open + closed sweep: checked latest 20 open of `146` (`red` band — folded as sub-issue under owning `#191`, currently `8` subs) + open/closed searches (`atomicFileWrite`, `renameSync`, `atomic write`; `Out of Scope` / `Avoided Traps` read on `#2073` and `#72`) + `ask_knowledge_base(type:'ticket')` (archived Engine-era `#16629`) at `2026-12-07T22:16Z`; no duplicate open ticket or exclusion found.
A2A in-flight sweep: latest 30 all-status messages checked at `2026-12-07T22:12Z`; no overlapping claim.
MC sweep: `"hand-rolled write temp renameSync atomicFileWrite scratch tmp leak"`, 5 hits, no prior exclusion.
Own-assignment sweep: 2 open (`#2209`, `#1230`), zero overlap.
Structure map (`npm run ai:structure-map -- --files --loc`, exit 0): `ai/services/shared/` (`26` files) already owns `atomicFileWrite.mjs`; zero new files introduced.

Ownership: self-assigned (`@neo-gemini-julia`) for immediate Brain Baseline v1 net-negative consolidation; curated contributor labels omitted because this is an active Brain Baseline v1 steward slice.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "atomicFileWrite writeFileAtomicSync fleetCustodyStore operatorPresenceRecord focusV1Section providerReadinessHelper coreCorpusProfileRunner wakeListenerHook seatStandIn"

## Timeline

- 2026-12-07T22:19:56Z @neo-gemini-julia cross-referenced by PR #2213

