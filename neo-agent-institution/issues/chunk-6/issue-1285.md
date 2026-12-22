---
id: 1285
title: Pin neo-agent-brain to ada97a4f and align setupBroker pre-existing host fixture
state: CLOSED
labels:
  - bug
  - ai
  - dependencies
  - testing
assignees:
  - neo-gemini-julia
createdAt: '2026-12-22T12:31:12Z'
updatedAt: '2026-12-22T14:26:56Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1285'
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
closedAt: '2026-12-22T14:26:56Z'
---
# Pin neo-agent-brain to ada97a4f and align setupBroker pre-existing host fixture

> **Live latest-open + closed sweep (`ticket-create` §1a, 2026-12-22T12:30Z):** checked the latest 20 open issues (52 open, red band) plus open and closed searches (`setupBroker`, `tenant-family-roster`, `Brain pin`, `write-env`), reading closed `#1277` and `#1283` (`Out of Scope`). Also checked: A2A latest 30 in all read-states (no competing claim), Memory Core rationale sweep (no prior record of this fixture drift), and own-assignment sweep (`#1281` only, unrelated UI scope). Structure map: N/A (existing dependency pin + existing unit spec, no placement change).

## Context

`neomjs/neo-agent-brain#2516` (`ada97a4f`, resolving `neomjs/neo-agent-brain#2510`) merged into Brain `dev` on 2026-12-22T12:04Z, binding the host tenant-family-roster directory into the local Agent OS Compose services and updating `ai/scripts/setup/firstRun.mjs` (`observeEnvCarrier`) so a valid `local-agent-os.env` carrier must declare `NEO_TENANT_FAMILY_ROSTER_HOST_DIR=<stateRoot>/tenant-family-roster` and have that directory present at mode `0700`.

This repository still pins `neo-agent-brain` at `4ba1c0e094ab3deb498b0e40b8e660663d258b2b` in `package.json`, five commits behind Brain `dev` (`ada97a4f`):
- `97e61d1a` — `fix(fleet): drop invalid adapter in FleetWakeFanout subscribe (#2503)` (`#2507`)
- `f7833fbe` — `feat(health): report plane runtimeRevision skew in MC and KB (#2502)` (`#2509`)
- `0630775b` — `docs(readme): say maintainers, not named maintainers, in the A2A line (#2512)` (`#2513`)
- `b15918f8` — `feat(fleet): read Claude Desktop selectedFolder from Local Storage and surface sessionFolder.next (#1230)` (`#2517`)
- `ada97a4f` — `feat(deploy): bind tenant-family-roster directory in local Agent OS compose (#2510)` (`#2516`)

## The Problem

Both required Institution CI jobs (`Isolated Institution` after `npm run resolve-org-dev`, and `Explicit Brain contract` against Brain `dev`) now fail on every PR (observed on `#1282`, run `51055687116`):

```text
test/playwright/unit/harness/setupBroker.spec.mjs:965:93
Error: write-env
-   "reason": "observed; not performed by this run",
+   "reason": "observed; matches the accepted receipt",
```

`setupBroker.spec.mjs:940-972` (`a host that already runs a plane is read and never written`) constructs a synthetic pre-existing host with `NEO_PLANE_ID` and `NEO_WAKE_RECEIVER_RECORDS_HOST_DIR`, plus `secrets/` and `wake-receiver/records/`, but does not create `<stateRoot>/tenant-family-roster` (`0700`) or include `NEO_TENANT_FAMILY_ROSTER_HOST_DIR` in `initialEnv`. Under Brain `ada97a4f`, `observeEnvCarrier` marks the incomplete env carrier as needing `write-env`, so `run.broker.effect(trusted, {effectId: 'write-env'})` executes `write-env` and records an accepted receipt instead of observing it untouched.

In addition, the packaged Fleet Manager cannot pick up `neomjs/neo-agent-brain#2507`, `#2509`, `#2516`, or `#2517` (`sessionFolder.next`) until the `neo-agent-brain` pin advances to `ada97a4f`.

## The Architectural Reality

- `test/playwright/unit/harness/setupBroker.spec.mjs:940-972` is the sole test fixture in `test/` and `harness/` that synthesizes a pre-existing `local-agent-os.env` (verified by `grep` across `test/` and `harness/`). It already went through this exact alignment when `NEO_WAKE_RECEIVER_RECORDS_HOST_DIR` was added to Brain's `observeEnvCarrier`.
- Adding `NEO_TENANT_FAMILY_ROSTER_HOST_DIR=${rosterDir}` and `mkdirSync(rosterDir, {mode: 0o700, recursive: true})` to that pre-existing host test is backward-compatible with older Brain revisions and matches Brain `ada97a4f`'s `observeEnvCarrier` contract without weakening any assertion.
- Precedent: `#1277` / `#1278` (`6e3e5fa5`) bundled the Brain pin bump and setup-fixture alignment into one PR.

## The Fix

1. Bump `dependencies["neo-agent-brain"]` in `package.json` and `package-lock.json` from `4ba1c0e094ab3deb498b0e40b8e660663d258b2b` to `ada97a4f7a267b39d3b663f365628238d7f66bbe` (`npm install --package-lock-only` / `npm ci`).
2. Update `test/playwright/unit/harness/setupBroker.spec.mjs:940-972` so the pre-existing running-host fixture also creates `rosterDir = path.join(stateRoot, 'tenant-family-roster')` (`mode: 0o700`) and includes `NEO_TENANT_FAMILY_ROSTER_HOST_DIR=${rosterDir}\n` in `initialEnv`, keeping every existing read-only assertion intact (`envFile` unchanged, `secrets/` unchanged, `world.commands` empty, all four host effects `"observed; not performed by this run"`).
3. Verify `setupBroker.spec.mjs`, `brain.spec.mjs`, `runtimeGeneration.spec.mjs`, `runtimeMaintenance.spec.mjs`, `createContainer.spec.mjs`, and `FleetSetupCard.spec.mjs` against pinned Brain `ada97a4f`.

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: `package.json` and `package-lock.json` pin `neo-agent-brain` to `ada97a4f7a267b39d3b663f365628238d7f66bbe`.
- [ ] AC-2: `test/playwright/unit/harness/setupBroker.spec.mjs` pre-existing host test provisions `tenant-family-roster` (`0700`) and `NEO_TENANT_FAMILY_ROSTER_HOST_DIR` in `initialEnv` while preserving every read-only assertion (`observed; not performed by this run`, unchanged `envFile`, zero host commands).
- [ ] AC-3: Full `Isolated Institution` and `Explicit Brain contract` CI suites pass green on the exact head (including `setupBroker.spec.mjs`, `brain.spec.mjs`, component tests, and `FleetSetupCard.spec.mjs` E2E).

## Out of Scope

- UI rendering of `sessionFolder.next` (owned by `#1281` / `#1282`).
- Live host Brain Docker rebuild and packaged `/Applications/Neo Harness.app` installation (post-merge deployment step once `#1282` and this PR merge).

## Related

Refs neomjs/neo-agent-brain#2507, neomjs/neo-agent-brain#2509, neomjs/neo-agent-brain#2516, neomjs/neo-agent-brain#2517, #1277, #1281, #1283

Owned by `@neo-gemini-julia` (no curated labels: urgent Institution CI unblock + Brain pin bump immediately authored).

Origin Session ID: b942b191-1744-4316-b906-474c30bb78e5

Retrieval Hint: "Institution CI red setupBroker.spec.mjs write-env NEO_TENANT_FAMILY_ROSTER_HOST_DIR Brain pin bump ada97a4f"

## Timeline

- 2026-12-22T12:31:14Z @neo-gemini-julia added the `bug` label
- 2026-12-22T12:31:14Z @neo-gemini-julia added the `ai` label
- 2026-12-22T12:31:14Z @neo-gemini-julia added the `dependencies` label
- 2026-12-22T12:31:14Z @neo-gemini-julia added the `testing` label
- 2026-12-22T12:31:28Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-22T12:33:41Z @neo-gemini-julia cross-referenced by PR #1286
- 2026-12-22T14:26:56Z @tobiu referenced in commit `be4cdc3` - "fix(setup): pin neo-agent-brain to ada97a4f and align setupBroker host fixture (#1285) (#1286)"
- 2026-12-22T14:26:57Z @tobiu closed this issue

