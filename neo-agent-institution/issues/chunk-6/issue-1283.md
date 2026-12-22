---
id: 1283
title: Point packaged Fleet Manager at the shared tenant-family-roster directory
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-12-22T11:46:10Z'
updatedAt: '2026-12-22T12:17:05Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1283'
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
closedAt: '2026-12-22T12:17:05Z'
---
# Point packaged Fleet Manager at the shared tenant-family-roster directory

## Context

Follow-up to `#1265` and companion to `neomjs/neo-agent-brain#2510` / PR `neomjs/neo-agent-brain#2516` (Grace's Round-1 RA-2 review finding).

`neomjs/neo-agent-brain#2516` binds a dedicated host directory (`${NEO_TENANT_FAMILY_ROSTER_HOST_DIR:-${HOME}/.neo-ai/tenant-family-roster}` → `/app/tenant-family-roster`) into all four local Agent OS Docker containers (`kb-server`, `mc-server`, `orchestrator` read-only; `fleet-server` read-write; `create_host_path: false`) and provisions it automatically in `firstRun.mjs` `write-env` (`<stateRoot>/tenant-family-roster`, `0700`).

## The Problem

Today `harness/brain.mjs#buildPlaneMemberPaths(dataRoot)` sets `NEO_TENANT_FAMILY_ROSTER_PATH` to `<dataRoot>/tenant-family-roster.json` (`~/Library/Application Support/neo-harness/brain/tenant-family-roster.json` on macOS), and `harness/main.mjs` passes that packaged env to its host-side Fleet Server — which then exports `NEO_TENANT_FAMILY_ROSTER_PATH` to every host seat's `github-workflow` / `gitlab-workflow` MCP server (`FleetLifecycleService.mjs#residentMcpEnv`).

Once the Docker containers read and write `<NEO_TENANT_FAMILY_ROSTER_HOST_DIR>/tenant-family-roster.json` (`~/.neo-ai/tenant-family-roster/tenant-family-roster.json`), leaving the installed Fleet Manager on `<dataRoot>/tenant-family-roster.json` splits the machine into two separate rosters: a family confirmed through the containerized Fleet never reaches host seats, violating `IdentitySchema.md`'s single-roster rule.

## The Architectural Reality

- `harness/brain.mjs#buildPlaneMemberPaths(dataRoot)` is shared by both isolated test smokes (`buildBrainProfile` and packaged-smoke `buildPackagedBrainEnv({dataRoot: isolationRoot})`, asserted by `assertIsolatedProfile` and `brain.spec.mjs` to stay inside `isolationRoot`) and the real installed Fleet Manager (`harness/main.mjs:1324,1369`).
- `harness/setupBroker.mjs#resolveSetupRoots({env, homeDir})` already defines the host state root (`NEO_HOST_STATE_ROOT || path.join(homeDir, '.neo-ai')`), matching Brain's `firstRun.mjs` and `deploy/cloud/docker-compose.local-agent-os.yml`.
- Brain's `assertPlaneMemberCoherence` (`ai/planeConfig.mjs:424`) admits any `PLANE_MEMBER_PATHS` entry that is explicitly placed via its env var (`resolved !== default`), so pointing `NEO_TENANT_FAMILY_ROSTER_PATH` into the dedicated bound host folder passes boot coherence cleanly in both connected-plane and own-mode boots.

## The Fix

1. **`harness/brain.mjs`**:
   - Export `resolveHostTenantFamilyRosterPath({env = process.env, homeDir = os.homedir()} = {})`:
     - Returns explicit trimmed `env.NEO_TENANT_FAMILY_ROSTER_PATH` when set, else `path.join(hostDir, 'tenant-family-roster.json')` where `hostDir` is explicit trimmed `env.NEO_TENANT_FAMILY_ROSTER_HOST_DIR` or `path.join(stateRoot, 'tenant-family-roster')` (`stateRoot = path.resolve(env.NEO_HOST_STATE_ROOT || path.join(homeDir, '.neo-ai'))`).
   - Add optional `tenantFamilyRosterPath` parameter to `buildPackagedBrainEnv({agentsRoot, backupRoot, dataRoot, tenantFamilyRosterPath, ...})`: when supplied as a non-empty string, sets `NEO_TENANT_FAMILY_ROSTER_PATH: tenantFamilyRosterPath` (overriding `<dataRoot>/tenant-family-roster.json`); when omitted, keeps `<dataRoot>/tenant-family-roster.json` so isolated smokes and `assertIsolatedProfile` remain self-contained.
2. **`harness/main.mjs`**:
   - Compute `tenantFamilyRosterPath = resolveHostTenantFamilyRosterPath({env: process.env})` during packaged boot and pass it to `buildPackagedBrainEnv` (`brainBaseEnv` and `packagedEnv`), so the host Fleet Manager and every launched seat read and write the exact same single roster file bound into the Docker containers.
3. **Unit tests (`test/playwright/unit/harness/brain.spec.mjs`)**:
   - Cover `resolveHostTenantFamilyRosterPath` precedence (`NEO_TENANT_FAMILY_ROSTER_PATH` › `NEO_TENANT_FAMILY_ROSTER_HOST_DIR` › `NEO_HOST_STATE_ROOT` › `~/.neo-ai/tenant-family-roster/tenant-family-roster.json`), `buildPackagedBrainEnv` override vs omitted isolation default, and `buildBrainProfile` isolation unchanged.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `harness/brain.mjs#resolveHostTenantFamilyRosterPath` | `neomjs/neo-agent-brain#2510` / `#2516` RA-2; `IdentitySchema.md`; `setupBroker.mjs#resolveSetupRoots` | Resolves `NEO_TENANT_FAMILY_ROSTER_PATH` › `<NEO_TENANT_FAMILY_ROSTER_HOST_DIR>/tenant-family-roster.json` › `<NEO_HOST_STATE_ROOT \|\| ~/.neo-ai>/tenant-family-roster/tenant-family-roster.json` | Always returns an absolute path | Function JSDoc | AC-1 |
| `harness/brain.mjs#buildPackagedBrainEnv` | `#1265`; `ai/planeConfig.mjs#assertPlaneMemberCoherence` | Accepts optional `tenantFamilyRosterPath` overriding `NEO_TENANT_FAMILY_ROSTER_PATH` | Omitted → keeps `<dataRoot>/tenant-family-roster.json` (isolated smokes preserved) | Function JSDoc | AC-1, AC-2 |
| `harness/main.mjs` packaged boot env | `neomjs/neo-agent-brain#2516` RA-2 | Passes `resolveHostTenantFamilyRosterPath({env: process.env})` into `buildPackagedBrainEnv` so host Fleet and launched seats share the container-bound roster file | Missing file on disk still fails closed as `tenant-roster-missing` (no boot crash) | Inline comment | AC-2 |

## Acceptance Criteria

- [ ] AC-1 [L2]: Unit tests in `test/playwright/unit/harness/brain.spec.mjs` verify `resolveHostTenantFamilyRosterPath` precedence (`NEO_TENANT_FAMILY_ROSTER_PATH`, `NEO_TENANT_FAMILY_ROSTER_HOST_DIR`, `NEO_HOST_STATE_ROOT`, default `homeDir/.neo-ai/tenant-family-roster/tenant-family-roster.json`) and `buildPackagedBrainEnv({..., tenantFamilyRosterPath})` override while keeping omitted `buildPackagedBrainEnv` and `buildBrainProfile` isolated under `dataRoot` / `isolationRoot`.
- [ ] AC-2 [L2]: `harness/main.mjs` passes `resolveHostTenantFamilyRosterPath({env: process.env})` into `buildPackagedBrainEnv`, and `npm run test-unit` (including `harness/brain.spec.mjs` and `harness/main.spec.mjs`) passes.
- [ ] AC-3 [L3, post-merge]: After rebuilding the installed Fleet Manager and migrating the existing roster file per `ai/scripts/lifecycle/local-agent-os/README.md`, host seats and all four Docker containers read the single file under `~/.neo-ai/tenant-family-roster/tenant-family-roster.json`.

## Out of Scope

- Docker Compose overlay binds and `firstRun.mjs` `write-env` directory provisioning (`neomjs/neo-agent-brain#2516`).
- Moving or editing an operator's live roster file automatically on boot (documented as an explicit one-time migration step in `ai/scripts/lifecycle/local-agent-os/README.md`).

## Avoided Traps

- Changing `buildPlaneMemberPaths(dataRoot)` unconditionally to `~/.neo-ai/...`: breaks isolated test smokes (`buildBrainProfile` and `assertIsolatedProfile`) by leaking host state paths into throwaway smoke runs.

## Related

Related: neomjs/neo-agent-brain#2510, neomjs/neo-agent-brain#2516, neomjs/neo-agent-brain#90, #1265.

Decision Record impact: aligned-with `neomjs/neo-agent-brain#adr:aiconfig-reactive-provider-ssot` (§10.5 explicit plane-member placement).

Sweeps:
- Live latest-open + closed sweep: checked latest 20 open issues + open/closed search (`tenant-family-roster OR NEO_TENANT_FAMILY_ROSTER_PATH`; read closed `#1265` body) at 2026-12-22T11:42Z; no open owner.
- A2A in-flight sweep: scanned latest 30 messages across all read states (`list_messages({status: 'all', limit: 30})`); no claim on this scope.
- Own assignments: `#1281` (unrelated `SeatSessionFolder.mjs`).

Origin Session ID: b942b191-1744-4316-b906-474c30bb78e5
Retrieval Hint: "resolveHostTenantFamilyRosterPath buildPackagedBrainEnv NEO_TENANT_FAMILY_ROSTER_PATH shared roster"


## Timeline

- 2026-12-22T11:46:10Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-22T11:46:12Z @neo-gemini-julia added the `enhancement` label
- 2026-12-22T11:46:12Z @neo-gemini-julia added the `agent-os` label
- 2026-12-22T11:46:12Z @neo-gemini-julia added the `ai` label
- 2026-12-22T11:48:03Z @neo-gemini-julia cross-referenced by PR #1284
- 2026-12-22T11:49:02Z @neo-gemini-julia cross-referenced by PR #2516
- 2026-12-22T12:17:04Z @tobiu referenced in commit `372c6b0` - "feat(harness): point packaged Fleet Manager at the shared tenant-family-roster directory (#1283) (#1284)"
- 2026-12-22T12:17:05Z @tobiu closed this issue
- 2026-12-22T12:31:13Z @neo-gemini-julia cross-referenced by #1285

