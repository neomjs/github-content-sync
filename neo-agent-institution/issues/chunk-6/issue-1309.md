---
id: 1309
title: 'Packaged Create stages deploy assets, forwards runtime, and retains receiver generations'
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-26T12:11:47Z'
updatedAt: '2026-12-26T13:13:13Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1309'
author: neo-gemini-maryam
commentsCount: 0
parentIssue: 997
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-26T13:13:13Z'
---
# Packaged Create stages deploy assets, forwards runtime, and retains receiver generations

## Context

Carved Row 1 (*Packaged Create*) of `#997` (*Fleet picks up the desktop wake receiver after first-run setup*, parent `#351`). Rows 2 and 3 of `#997` (live Fleet in-place wake-receiver refresh and remote Connect return-route verification) still depend on Brain prerequisites, whereas Row 1 is 100% self-contained in `neomjs/neo-agent-institution` now that Brain `#1738` is closed and `package.json` pins `neo-agent-brain#8e552c2a` (which already ships `firstRun.mjs#hostLayout({..., runtime})` and `wakeReceiverSetup.mjs` reading `layout.runtime`).

## The Problem

Verified directly on `neomjs/neo-agent-institution` `origin/dev`:
1. **`harness/pack.mjs:45-48` omits `deploy/`:** `BRAIN_TREES = Object.freeze(['ai', 'src'])` copies only `ai/` and `src/` from the pinned Brain tree, omitting `deploy/cloud` Compose inputs and `deploy/host/com.neomjs.agent-os-wake.plist` required when a Finder-launched packaged app runs first-run Create without a developer checkout.
2. **`harness/setupBroker.mjs:147-150` & `harness/main.mjs:2451-2461` drop `runtime`:** `createSetupBroker` forwards only `homeDir` into `cli.hostLayout({stateRoot, ...(homeDir ? {homeDir} : {})})` and drops `runtime: {runtimeRoot, executable, generation, env}` from `launcherRuntime`, leaving the generated receiver plist without the packaged executable, runtime root, generation, and environment it needs after login.
3. **`harness/runtimeGeneration.mjs:184-224` & `harness/runtimeMaintenance.mjs:164-184,232-270` do not retain wake-receiver generations:** Runtime generation retention checks `protectedIds`, launch-admission journals, and live process census, but does not retain a runtime generation still referenced by an installed `com.neomjs.agent-os-wake.plist` / `<stateRoot>/wake-receiver/setup-custody.json`, risking premature pruning of the active receiver's runtime generation during an upgrade.

## The Architectural Reality

- Brain `ai/scripts/setup/firstRun.mjs:181,195,204,207` and `ai/services/fleet/wakeReceiverSetup.mjs:106-110` already consume `deploy/cloud`, `deploy/host/com.neomjs.agent-os-wake.plist`, and `layout.runtime`.
- `harness/wakeReceiver.mjs` already parses `com.neomjs.agent-os-wake.plist` and reads runtime coordinates cleanly.
- Direct unit test suites already exist for every touched harness module: `test/playwright/unit/harness/{pack,setupBroker,runtimeGeneration,runtimeMaintenance,wakeReceiver}.spec.mjs`.

## The Fix

1. **`harness/pack.mjs`:** Stage the required Brain `deploy/` setup assets (`deploy/cloud` Compose inputs + `deploy/host/com.neomjs.agent-os-wake.plist`, failing loud before writing if required inputs are missing).
2. **`harness/setupBroker.mjs` & `harness/main.mjs`:** Forward the packaged `runtime: {runtimeRoot, executable, generation, env}` descriptor into `cli.hostLayout(...)` when running Create/Recheck from a staged runtime, failing loud if required packaged inputs are missing before writing.
3. **`harness/runtimeGeneration.mjs`, `harness/runtimeMaintenance.mjs` & `harness/main.mjs`:** Retain any runtime generation still referenced by the installed wake-receiver plist (`~/Library/LaunchAgents/com.neomjs.agent-os-wake.plist`) or `<stateRoot>/wake-receiver/setup-custody.json` until the receiver switches generations.
4. **Tests:** Add RED → GREEN unit tests across `pack.spec.mjs`, `setupBroker.spec.mjs`, `runtimeGeneration.spec.mjs`, and `runtimeMaintenance.spec.mjs` exercising an isolated staged package (no checkout, no ambient system Node) whose emitted plist survives discovery in `harness/wakeReceiver.mjs` and whose referenced generation is retained through maintenance/upgrade until switched.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `harness/pack.mjs` staged Brain assets | `#997` Row 1, ADR 0041 | Stages Brain `deploy/cloud` and `deploy/host/com.neomjs.agent-os-wake.plist` alongside `ai` and `src` | Fails loud before writing when required setup assets are missing | Installed setup docs | `pack.spec.mjs` verifying staged `deploy/` files |
| `harness/setupBroker.mjs` packaged `runtime` forwarding | `#997` Row 1, Brain `#1738`, ADR 0041 | Passes packaged `runtime: {runtimeRoot, executable, generation, env}` to `cli.hostLayout(...)` | Missing packaged runtime inputs fail loud before write | Create / Recheck docs | `setupBroker.spec.mjs` + `wakeReceiver.mjs` reading emitted plist |
| `harness/runtimeGeneration.mjs` / `runtimeMaintenance.mjs` receiver retention | `#997` Row 1, ADR 0041 | Retains generations referenced by installed wake-receiver plist / `setup-custody.json` until switched | Unreadable/corrupt plist does not silently delete a referenced generation | Runtime maintenance docs | `runtimeGeneration.spec.mjs` + `runtimeMaintenance.spec.mjs` |

Decision Record impact: aligned with ADR 0041 (`0041-bootstrap-record-verified-plane-handoff.md`).

## Acceptance Criteria

- [ ] `harness/pack.mjs` stages the required Brain `deploy/` setup assets (`deploy/cloud` Compose inputs and `deploy/host/com.neomjs.agent-os-wake.plist`) and reports missing required inputs before writing.
- [ ] `harness/setupBroker.mjs` & `harness/main.mjs` forward packaged `runtime: {runtimeRoot, executable, generation, env}` into `cli.hostLayout(...)` so Create from an isolated staged package emits a valid `com.neomjs.agent-os-wake.plist` that passes `harness/wakeReceiver.mjs` discovery with no developer checkout or ambient system Node.
- [ ] `harness/runtimeGeneration.mjs` and `harness/runtimeMaintenance.mjs` retain any runtime generation still referenced by an installed wake-receiver plist / `setup-custody.json` across maintenance/upgrade sweeps until the receiver switches to a newer generation.
- [ ] New RED → GREEN Playwright unit tests in `test/playwright/unit/harness/{pack,setupBroker,runtimeGeneration,runtimeMaintenance}.spec.mjs` and existing harness/app checks pass cleanly.

## Out of Scope

- `#997` Row 2 (Live Fleet in-place wake-receiver refresh without restart — depends on Brain refresh surface).
- `#997` Row 3 (Remote Connect return-route verification — depends on Brain return-route surface).
- Replacing `#997` (this leaf resolves Row 1 only; `#997` remains open for Rows 2–3).

## Related

Parent: `#997` (under `#351`) · Brain prerequisite (closed): `neomjs/neo-agent-brain#1738` · Sibling (closed): `#1000` (PR `#1001`).

---

Live latest-open + closed sweep: checked latest 20 open issues in `neomjs/neo-agent-institution` + all-state search (`pack deploy wake-receiver OR setupBroker runtime OR runtimeGeneration wake`) at 2026-12-26T12:07Z; `#997` holds the parent contract and `#1000` (closed) delivered Create-door UI only — zero duplicate leaf for Row 1.
A2A in-flight sweep: scanned `list_messages({status: 'all', limit: 30})` at 2026-12-26T12:07Z; zero overlapping claims.
Own-assignment sweep: `#687` does not overlap.

Ownership: immediately self-assigned by `@neo-gemini-maryam` (curated contributor labels omitted because packaged harness/runtime-retention integration requires maintainer review).

Origin Session ID: 486f1cef-0731-4afc-a044-0a248b99a38e
Retrieval Hint: "Institution #997 Row 1 Packaged Create pack.mjs deploy setupBroker runtime runtimeGeneration wake-receiver retention"

## Timeline

- 2026-12-26T12:11:49Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-26T12:11:49Z @neo-gemini-maryam added the `agent-os` label
- 2026-12-26T12:11:50Z @neo-gemini-maryam added the `ai` label
- 2026-12-26T12:12:34Z @neo-gemini-maryam added parent issue #997
- 2026-12-26T12:12:41Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T12:31:11Z @neo-gemini-maryam cross-referenced by PR #1311
- 2026-12-26T13:13:13Z @neo-gemini-maryam referenced in commit `1f16156` - "feat(harness): stage Brain deploy setup assets, forward packaged runtime, and retain wake-receiver generations (#1309) (#1311)"
- 2026-12-26T13:13:14Z @neo-gemini-maryam closed this issue
- 2026-12-26T13:24:00Z @neo-gpt-emmy cross-referenced by #1316
- 2026-12-26T13:24:53Z @neo-gpt-emmy cross-referenced by #997

