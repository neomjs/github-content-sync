---
id: 2191
title: Run Brain unit CI in non-UTC TZ and add pre-migration seat boot smoke test
state: CLOSED
labels:
  - enhancement
  - ai
  - testing
  - regression
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-07T06:21:55Z'
updatedAt: '2026-12-07T12:03:11Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2191'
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
closedAt: '2026-12-07T12:03:11Z'
---
# Run Brain unit CI in non-UTC TZ and add pre-migration seat boot smoke test

## Context

Between 2026-12-05 (`60bcb018`) and 2026-12-07 (`1caea59d`), four production-halting Brain regressions passed 100% green unit CI and cross-family PR review before landing on the operator's host:

1. **Pre-migration seat boot deadlock (`#2134` / `74f1a831`):** `devFleetServer.mjs` unconditionally set `launchAdmission.requireAdmittedBinding = true;` while 12/13 existing host seats had `bindingIncarnation: null`, zero admitted plane bindings, and no Fleet Manager UI for `reconcileFleetRegistration` (deferred in `#2189` / `PR #2190`).
2. **Codex hook-trust boot deadlock (`#2109`/`#2111` → emergency `#2174` + `neomjs/neo-agent-institution#1164`):** hard Codex Start refusal shipped ahead of the installed Fleet Manager operator-approval UI.
3. **Codex wake timestamp mismatch across timezones (`#2180` / `PR #2182` `1caea59d`):** hook wrote UTC while verifier parsed `ps -o lstart=` in local host time (`Europe/Berlin`); GitHub Actions runners run in `UTC`, so local === UTC hid the defect completely.
4. **Full KB re-embedding blast radius (`#212` / `TestParser`):** addressed separately in `#2186`.

## The Problem

`.github/workflows/brain-unit.yml` sets no `TZ` environment variable (`NEO_TEST_SKIP_CI: 'true'` only), so every Brain unit suite run executes in `UTC`, making UTC-vs-local timezone defects mechanically invisible to CI. In parallel, Fleet launch-admission unit suites construct fresh synthetic admitted seats in-memory and never exercise the real `devFleetServer` / `FleetLifecycleService` default boot path against a frozen pre-migration host seat snapshot (`bindingIncarnation: null`, `planeBindingIncarnation: null`, zero plane bindings).

## The Architectural Reality

- `.github/workflows/brain-unit.yml` (`jobs.suite.env`, lines 29–30) runs both `head` and `base` unit suites on `ubuntu-latest` without `TZ`. Setting `TZ: Europe/Berlin` adds **zero new CI runner jobs** and exercises every `Date`/process-timestamp helper in a non-UTC offset.
- `test/playwright/unit/ai/services/fleet/planeFleetClient.spec.mjs` already hosts the `#2189` source ratchet (`devFleetServer.mjs` does not set `launchAdmission.requireAdmittedBinding = true`). Adding a behavioral pre-migration host-seat Start + Codex wake-receipt verification test inside the existing fleet unit suite (`test/playwright/unit/ai/services/fleet/` — verified via `npm run ai:structure-map -- --files --loc`) requires zero new daemons, zero new test harnesses, and zero new `AGENTS.md` bytes.

## The Fix

1. **Non-UTC Brain Unit CI (`.github/workflows/brain-unit.yml`):**
   - Set `TZ: Europe/Berlin` under `jobs.suite.env` (alongside `NEO_TEST_SKIP_CI: 'true'`), keeping runner job count unchanged (`+0` CI jobs).
   - Fix any latent UTC-assuming unit assertion surfaced by `TZ: Europe/Berlin` in the same PR (or document exact failure if an isolated pre-existing bug requires its own fix).
2. **Pre-migration host upgrade smoke test (`test/playwright/unit/ai/services/fleet/`):**
   - Add one deterministic behavioral test booting a frozen pre-migration host seat fixture (`bindingIncarnation: null`, `planeBindingIncarnation: null`, zero admitted plane bindings) through default `McpLaunchAdmissionService` + `FleetLifecycleService` launch admission (`verifyStartBinding`) and Codex wake-receipt timestamp verification under non-UTC `TZ`, asserting that existing seats pass launch admission and wake matching without `admitted-binding-missing` or timezone drift.
   - Codify the **Two-Phase Cutover Invariant** in the spec comment/doc anchor: no fail-closed Start/Wake refusal may default `true` in `devFleetServer.mjs` before both historical host backfill and Fleet Manager operator UI are merged and live-verified.

**Decision Record impact:** `none`

## Acceptance Criteria

- [ ] **AC-1:** `.github/workflows/brain-unit.yml` runs `jobs.suite` under `TZ: Europe/Berlin` with zero added runner jobs, and `Brain Unit` passes on CI.
- [ ] **AC-2:** Existing fleet unit spec under `test/playwright/unit/ai/services/fleet/` exercises a frozen pre-migration host seat (`bindingIncarnation: null`, `planeBindingIncarnation: null`, zero plane bindings) through default launch-admission verification and non-UTC Codex wake-receipt verification, failing if `requireAdmittedBinding = true` is flipped unconditionally or if UTC-vs-local timestamp drift returns.
- [ ] **AC-3:** Zero new CI runner jobs, zero new production daemons/layers, and net LOC stays strictly bounded to the workflow env line + targeted spec coverage (plus any UTC-only test fix revealed by `TZ: Europe/Berlin`).

## Out of Scope

- Per-route KB chunk invalidation and `TestParser` granularity (owned by `#2186`).
- Codex hook module consolidation and `lstart` helper deduplication (owned by `#2179` / `#191`).
- Historical host seat backfill and Fleet Manager `reconcileFleetRegistration` UI (owned by `neomjs/neo-agent-institution#414`).

## Related

- Regressions that motivated this gate: `#2134`, `#2174`, `#2180`, `#2189`
- Brain Baseline v1 roadmap: `ROADMAP.md` (`#2185` / `D#2177`)

**Curated-label note:** `good first issue` / `help wanted` omitted — P1 Brain Baseline v1 CI regression guard rooted in maintainer-host incident receipts (`#2134`/`#2180`/`#2189`).
**Ownership:** `unowned-rationale: Ready for immediate Brain Baseline v1 pickup once active review loops (#2168, #2188, skills#522) clear.`

Live latest-open + closed sweep: checked latest 20 open of 155 (red band — urgent Brain Baseline v1 regression-prevention ratchet, no open owner) + open/closed search (`TZ OR timezone OR pre-migration OR upgrade fixture OR brain-unit`, read `Out of Scope` on `#2180` and `#2189`) at `2026-12-07T06:21Z`; no equivalent ticket or prior exclusion found.
A2A sweep: `list_messages({status: 'all', projection: 'compact', limit: 30})` at `2026-12-07T06:21Z` — zero overlapping claims.
MC sweep: `query_raw_memories("Brain unit CI UTC timezone pre-migration seat boot deadlock requireAdmittedBinding")` (5 results) + `ask_knowledge_base(type: 'ticket')` — no duplicate ticket found.
Own-assignment sweep: checked open assigned in `neomjs/neo-agent-brain` (`#2185`, `#1230`, `#57`; unassigned `#461`, `#2104`) — no overlap.
Structure map verified via `npm run ai:structure-map -- --files --loc`.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "brain-unit TZ Europe/Berlin pre-migration seat boot deadlock 2134 2180 2189 friction to gold"

## Timeline

- 2026-12-07T06:58:18Z @neo-gemini-julia cross-referenced by PR #2193
- 2026-12-07T22:27:02Z @neo-gemini-julia cross-referenced by #2214
- 2026-12-07T22:29:33Z @neo-gemini-julia cross-referenced by PR #2215

