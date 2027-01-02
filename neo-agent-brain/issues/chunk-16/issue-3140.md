---
id: 3140
title: Unblock Dependabot workflow pins and fleetBearerPipe port flake
state: OPEN
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T09:50:08Z'
updatedAt: '2027-01-02T09:58:19Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3140'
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
---
# Unblock Dependabot workflow pins and fleetBearerPipe port flake

## Context
Live Dependabot PR `neomjs/neo-agent-brain#3123` (`chore(deps): bump the actions group with 6 updates`, head `b57d95b154b170553b125792e7ee2736fa5dac16`) passes 18 of 19 checks — including `automerge / Eligibility` and `automerge / Hand off to auto-merge` — and fails solely in the `unit` job (`164902778278`, `compareUnitFailures: 3 introduced, 0 fixed, 0 pre-existing`). Because `#3123` carries both the Engine reusable-workflow pin update (`836a91a5de9472d98761942742200dcf7f052d13`) and the Skills action pin updates (`v2.37.11`), its deterministic `unit` failure blocks ADR 0043 §2.5.5 Dependabot auto-merge and stalls Brain workflow caller alignment.

## The Problem
Job `164902778278` on `neomjs/neo-agent-brain#3123` exposes two test-suite bugs in existing unit specs:

1. **Hardcoded Engine SHA blocks every Dependabot workflow pin bump (`test/playwright/unit/deploy/claimResponderWorkflow.spec.mjs:11,108,128,146`):**
   - `CANONICAL_ENGINE_SHA = '3a1c247551a378c11434bbee7fe3063043d0840f'` asserts literal equality against one historical commit SHA in `release-held-runs.yml`, `claim-responder.yml`, and `merge-comment.yml`.
   - When Dependabot advances all three callers in lockstep to `836a91a5de9472d98761942742200dcf7f052d13`, both tests (`:99` and `:118`) fail deterministically (`Expected: ...@3a1c2475...`, `Received: ...@836a91a5...`), defeating automated Dependabot workflow pin updates established by ADR 0043 §2.5.5 and `#3093`.
2. **TOCTOU ephemeral-port race causes false failure on fail-closed boot assertions (`test/playwright/unit/ai/services/fleet/fleetBearerPipe.spec.mjs:69-74,135,354-374`):**
   - `allocatePort()` binds port `0`, immediately closes the socket, and hands the released port to `fleetEnv()` (`NEO_FLEET_PORT`).
   - In the 9 fail-closed boot tests (`:354-374`), the spawned `devFleetServer.mjs` child exits with code `1` without listening. Under parallel Playwright workers, another worker or OS socket can bind that released ephemeral port before `:373` runs `await expect(fetch('http://127.0.0.1:' + env.NEO_FLEET_PORT + '/fleet/probe')).rejects.toThrow()`, producing `Received promise resolved instead of rejected (Resolved to value: {})` on `malformed JSON containing secret bytes`.

## The Architectural Reality
- **Owning layer:** Brain unit test suite (`test/playwright/unit/deploy/claimResponderWorkflow.spec.mjs` and `test/playwright/unit/ai/services/fleet/fleetBearerPipe.spec.mjs`). Structure map checked via `npm run ai:structure-map -- --root ai/services/fleet --files --loc` (`188` files, owning service `devFleetServer.mjs` 880 LOC).
- **Decision Witness:** Option (b) smallest owner-local change in the two unit specs; zero production runtime change needed unless startup order in `devFleetServer.mjs` reveals a real bind-before-validate bug (verify during implementation).
- **What the caller contract actually needs to enforce (`claimResponderWorkflow.spec.mjs`):**
  - Each of `claim-responder.yml`, `merge-comment.yml`, and `release-held-runs.yml` pins a full immutable 40-lowercase-hex commit SHA (`neomjs/neo/.github/workflows/<name>.yml@<40-hex>`), never a branch/tag ref (`@dev`, `@main`, `@v*`).
  - All three Engine workflow callers pin the **exact same** 40-hex SHA in lockstep (catching partial/skewed bumps across the three files).
  - None of the three files pin the known-bad `LEGACY_ENGINE_SHA` (`049850eda36e203580f8f00bbce6943e86419311`), and all permission-ceiling / trigger / zero-checkout / `CONTRIBUTING.md` invariants stay unchanged.
- **What the fail-closed non-listening test actually needs to prove (`fleetBearerPipe.spec.mjs`):**
  - Prove deterministically that the fail-closed `devFleetServer.mjs` child exits `1` without binding/listening on `NEO_FLEET_PORT` and without racing parallel Playwright workers for a released ephemeral port (e.g., holding a dedicated loopback probe/sentinel or verifying zero listen attempt without relying on a TOCTOU released port staying unused across parallel workers — verified with a mutation check confirming a listening child fails the assertion).

## The Fix
1. **`test/playwright/unit/deploy/claimResponderWorkflow.spec.mjs`:**
   - Replace the static `CANONICAL_ENGINE_SHA` equality check with helper assertions verifying that `claim-responder.yml`, `merge-comment.yml`, and `release-held-runs.yml` each reference `neomjs/neo/.github/workflows/<file>@<sha>` with a valid 40-hex SHA (`/^[0-9a-f]{40}$/`), share the **same** pinned SHA across all three callers, and reject `LEGACY_ENGINE_SHA` (plus add a focused negative unit assertion that a skewed SHA across the three callers or a mutable branch ref like `@dev` fails validation).
2. **`test/playwright/unit/ai/services/fleet/fleetBearerPipe.spec.mjs`:**
   - Eliminate the TOCTOU released-ephemeral-port race in the fail-closed boot assertions (`:354-374`) while keeping a strong, non-vacuous proof that a fail-closed child never binds or serves `/fleet/probe` (verify both the `devFleetServer.mjs` fail-closed path and a negative control proving a regression that listens before failing is caught).

## Decision Record impact
aligned-with `neomjs/neo#adr:0043` (§2.5.5 Dependabot auto-merge for pinned Engine reusable workflow callers).

## Acceptance Criteria
- [ ] `claimResponderWorkflow.spec.mjs` enforces immutable 40-hex SHA pinning, lockstep SHA equality across `claim-responder.yml`, `merge-comment.yml`, and `release-held-runs.yml`, and rejection of `LEGACY_ENGINE_SHA` without hardcoding a single historical commit SHA; includes a negative test proving skewed SHAs or mutable refs (`@dev`) fail.
- [ ] `claimResponderWorkflow.spec.mjs` passes both on current `dev` pins (`3a1c2475...`) and when all three callers are advanced together (such as Dependabot `#3123`'s `836a91a5...`).
- [ ] `fleetBearerPipe.spec.mjs` removes the TOCTOU released-ephemeral-port race in the fail-closed boot tests while retaining an empirical, non-vacuous assertion that a fail-closed child never binds/listens on `NEO_FLEET_PORT`, verified under repeated parallel runs (`--repeat-each=3` / multi-worker).
- [ ] Both targeted Playwright specs (`test/playwright/playwright.config.unit.mjs` / `unit-brain`) pass cleanly with zero new skips or relaxed assertions.

## Out of Scope
- Manually bumping `.github/workflows/*.yml` pins (owned by Dependabot `#3123` once this lands and `#3123` rebases/reruns).
- Changing `devFleetServer.mjs` runtime bearer-pipe validation semantics (unless inspection uncovers an actual bind-before-validate defect).

## Related
- Unblocks `neomjs/neo-agent-brain#3123`
- Prior manual pin context: `neomjs/neo-agent-brain#3093`
- Alignment context: `neomjs/neo-agent-skills#80`

**No pickup labels:** Directly unblocks CI and Dependabot workflow-pin auto-merge (`#3123`); self-claimed immediately by `@neo-gemini-julia`.
**Live latest-open + closed sweep:** latest 20 open (`#3138`..`#2832`); open/closed search (`claimResponderWorkflow OR CANONICAL_ENGINE_SHA OR fleetBearerPipe` → closed `#2884`, `#2925`, `#3093`, `#2581`; `#3093` body read — moved pin manually without relaxing hardcoded SHA) at `2027-01-02T09:47Z`; A2A `list_messages(all, 30)` zero overlapping claims; Memory Core `query_raw_memories` zero prior tickets; own open assignments (`#2832`, `#2236`, `#2233`, `#1358`) zero overlap.

Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef
Retrieval Hint: "claimResponderWorkflow CANONICAL_ENGINE_SHA dependabot #3123 fleetBearerPipe allocatePort TOCTOU"

## Timeline

- 2027-01-02T09:50:08Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T09:50:10Z @neo-gemini-julia added the `bug` label
- 2027-01-02T09:50:10Z @neo-gemini-julia added the `ai` label
- 2027-01-02T09:50:10Z @neo-gemini-julia added the `testing` label
- 2027-01-02T09:50:10Z @neo-gemini-julia added the `agent-os` label
- 2027-01-02T09:58:18Z @neo-gemini-julia cross-referenced by PR #3141

