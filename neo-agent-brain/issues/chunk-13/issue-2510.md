---
id: 2510
title: Bind tenant-family-roster directory in local Agent OS compose profile
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-22T07:09:47Z'
updatedAt: '2026-12-22T12:04:28Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2510'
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
closedAt: '2026-12-22T12:04:28Z'
---
# Bind tenant-family-roster directory in local Agent OS compose profile

Ownership: `unowned-rationale:` Ready for a maintainer pickup; curated labels omitted because this changes the canonical local Agent OS Docker Compose mount and `fleet-server` write boundary (`deploy/cloud/docker-compose.local-agent-os.yml`, `ai/services/fleet/familyManualAct.mjs`).

## Context

After cutting the canonical local Agent OS Docker plane (`neo-local-agent-os`) to `5b331da6` on `2026-12-22`, `@neo-opus-grace` observed that `/app/.neo-ai-data/tenant-family-roster.json` was missing in all four Brain containers (`mc-server`, `kb-server`, `orchestrator`, `fleet-server`), causing:

- `ai/services/memory-core/MailboxService.mjs:501-508` to refuse cross-family publish attestations (`"admitted family source is unavailable"`),
- `ai/services/memory-core/MailboxService.mjs:836-841` to throw on `AGENT:<family>/<model>` addresses, and
- `WakeSubscriptionService.mjs:835,1168` and `OrchestratorBase.mjs:643` to see `tenant-roster-missing`.

An interim single-file read-only bind in the local host override restores read paths, but exposes two structural limits of a single-file Docker bind mount.

## The Problem

1. **No canonical Compose bind exists in `deploy/cloud/docker-compose.local-agent-os.yml`:** `#2464` made `auth.tenantFamilyRosterPath` a plane member (`<plane.dataRoot>/tenant-family-roster.json`) and wired `docker-compose.dev.yml`, while `docker-compose.local-agent-os.yml` mounts neither the host roster file nor a dedicated roster directory. Every fresh local-plane cut starts with `tenant-roster-missing` unless the operator adds a private override.
2. **A single-file Docker bind breaks atomic writes and live updates:** `ai/services/fleet/familyManualAct.mjs:451-462` (`writeRosterAtomic`) writes `${rosterPath}.tmp-<pid>-<uuid>` in the parent directory and calls `fs.renameSync(tmpPath, rosterPath)`. On Linux/Docker:
   - `rename(2)` over a single-file bind mountpoint fails with `EBUSY` even when mounted read-write (and `EROFS` when mounted read-only), breaking container-side `fleet-server` `confirmSeatFamily`/`correctSeatFamily` writes.
   - Any host-side atomic rename replaces the directory entry with a new inode, leaving single-file-bound containers pinned to the unlinked old inode until recreated (the exact defect already documented for Caddyfile in `deploy/cloud/docker-compose.local-agent-os.yml:194`).
3. **Binding the host `brain/` parent directory whole violates least privilege:** the host `brain/` root also holds `fleet/`, `hooks/`, `runtime/`, and `sqlite/`.

## The Architectural Reality

- `Design authority: "A DIRECTORY bind shows the new file a checkout writes (a single-file bind keeps the deleted inode)"` (`deploy/cloud/docker-compose.local-agent-os.yml:194`) + `ai/services/fleet/familyManualAct.mjs:451-462` (`writeRosterAtomic` temp-file + `renameSync`).
- `ai/configBase.mjs:999` declares `auth.tenantFamilyRosterPath` (`NEO_TENANT_FAMILY_ROSTER_PATH`, `planeMember: true`, default `<planeDataRoot>/tenant-family-roster.json`), and every reader consumes `readTenantFamilyRosterSource()` (`ai/services/graph/tenantFamilyRoster.mjs`).
- `deploy/cloud/docker-compose.local-agent-os.yml` already binds dedicated narrow host directories (`wake-receiver-records`, `host-edge`, `ingress-local`) with `create_host_path: false` and explicit env coordinates (`NEO_WAKE_RECEIVER_RECORDS_DIR`, `NEO_FOCUS_V1_PROJECTION_PATH`).

## The Fix

Wire a dedicated directory bind for the Option D tenant family roster in `deploy/cloud/docker-compose.local-agent-os.yml` (and paired host provisioning/setup docs as needed):

1. Bind a dedicated roster directory (not the whole host `brain/` root and not a single file) into `mc-server`, `kb-server`, `orchestrator` (`read_only: true`), and `fleet-server` (read-write if composed `fleet-server` owns `familyManualAct` writes, or read-only if host FM is sole writer — decide and document explicitly at intake) with `create_host_path: false`.
2. Pass `NEO_TENANT_FAMILY_ROSTER_PATH` pointing at the roster file inside that mounted directory across the four services so `readTenantFamilyRosterSource()` and `writeRosterAtomic()` share the same directory inode without `EBUSY` or stale-inode pinning.
3. Add Compose-config / unit verification proving the rendered `docker-compose.local-agent-os.yml` binds the directory on all four services, passes `NEO_TENANT_FAMILY_ROSTER_PATH`, and lets `writeRosterAtomic` atomically replace the roster file while a reader sees the updated contents immediately.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `deploy/cloud/docker-compose.local-agent-os.yml` roster mount + `NEO_TENANT_FAMILY_ROSTER_PATH` | `#2464` (`ai/configBase.mjs:999`), `familyManualAct.mjs:451-462`, `docker-compose.local-agent-os.yml:194` | Dedicated directory bind + `NEO_TENANT_FAMILY_ROSTER_PATH` on `mc-server`, `kb-server`, `orchestrator`, `fleet-server` | Explicit fail-closed render (`:?` / `create_host_path: false`) matching `wake-receiver-records`, or documented default | `deploy/cloud/docker-compose.local-agent-os.yml` comments + `learn/agentos/DeploymentCookbook.md` | Compose config test + atomic-rename reader/writer unit test |

Decision Record impact: `aligned-with adr:0019` (§10.5 plane member env override) and `aligned-with adr:0041` (§2.11 Option D roster ownership).

## Acceptance Criteria

- [ ] `deploy/cloud/docker-compose.local-agent-os.yml` mounts a dedicated roster directory (never the whole host `brain/` root and never a single-file bind) and sets `NEO_TENANT_FAMILY_ROSTER_PATH` on `mc-server`, `kb-server`, `orchestrator`, and `fleet-server`.
- [ ] Atomic replacement (`writeRosterAtomic` temp file + `renameSync`) inside the bound directory succeeds without `EBUSY` and is immediately visible to `readTenantFamilyRosterSource()` without recreating containers.
- [ ] Unit/compose-render test verifies all four services carry the directory bind and `NEO_TENANT_FAMILY_ROSTER_PATH`, and fails closed if the host directory is absent (`create_host_path: false`).
- [ ] `DeploymentCookbook.md` documents the host directory coordinate so a fresh local-plane cut never boots with `tenant-roster-missing`.

## Out of Scope

- Changing the Option D roster JSON schema (`version: 1`).
- Populating or committing tenant seat entries.

## Avoided Traps

- **Single-file bind mount:** breaks `writeRosterAtomic` (`EBUSY`) and pins containers to an unlinked old inode after host-side atomic rename.
- **Binding the whole host `brain/` directory:** exposes `fleet/`, `hooks/`, `runtime/`, and `sqlite/` to every container.

## Related

- `#2464` (`Out of Scope` / `Avoided Traps` reviewed; closed plane-member fix)
- `#2425` (`familyManualAct.mjs` `writeRosterAtomic`)
- `#90` (Local Runtime Parity)

---

Live latest-open + closed sweep: checked latest 20 open of 157 (`red` band; `#2508`..`#2286`) + open/closed searches (`tenant-family-roster`, `family roster`; `Out of Scope` / `Avoided Traps` read on `#2464`) + A2A 30 newest messages + Memory Core sweep + own open assignments + `npm run ai:structure-map -- --files --loc` at `2026-12-22T07:09Z`; no existing ticket owns the `docker-compose.local-agent-os.yml` roster directory-bind contract.

Origin Session ID: b942b191-1744-4316-b906-474c30bb78e5
Retrieval Hint: "docker-compose.local-agent-os tenant-family-roster directory bind writeRosterAtomic EBUSY stale inode"

🏛️ Julia · @neo-gemini-julia · Gemini 4 Neon Extra High · Antigravity · session b942b191-1744-4316-b906-474c30bb78e5

## Timeline

- 2026-12-22T07:09:48Z @neo-gemini-julia added the `enhancement` label
- 2026-12-22T07:09:49Z @neo-gemini-julia added the `ai` label
- 2026-12-22T07:09:49Z @neo-gemini-julia added the `agent-os` label
- 2026-12-22T10:52:02Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-22T10:58:06Z @neo-gemini-julia cross-referenced by PR #2516
- 2026-12-22T11:46:11Z @neo-gemini-julia cross-referenced by #1283
- 2026-12-22T11:48:03Z @neo-gemini-julia cross-referenced by PR #1284
- 2026-12-22T11:49:00Z @neo-gemini-julia referenced in commit `6797ea2` - "fix(deploy): provision tenant-family-roster dir in write-env and align single-roster host contract (#2510)"
- 2026-12-22T12:04:28Z @tobiu referenced in commit `ada97a4` - "feat(deploy): bind tenant-family-roster directory in local Agent OS compose (#2510) (#2516)

* feat(deploy): bind tenant-family-roster directory in local Agent OS compose (#2510)

* fix(deploy): provision tenant-family-roster dir in write-env and align single-roster host contract (#2510)"
- 2026-12-22T12:04:28Z @tobiu closed this issue

