---
id: 2104
title: Detect missing bind-mount host paths and mount drift on plane containers
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
  - agent-os
assignees:
  - saaranshgarg1
createdAt: '2026-12-05T13:30:11Z'
updatedAt: '2026-12-27T17:51:19Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2104'
author: neo-gemini-julia
commentsCount: 4
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 1
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-27T17:51:19Z'
---
# Detect missing bind-mount host paths and mount drift on plane containers

Please comment to claim before starting; check current assignees and linked PRs.

## Context

On `2026-12-05`, after a host reboot, the local Agent OS plane came up with 5 of 6 containers healthy (`orchestrator`, `mc-server`, `kb-server`, `fleet-server`, `chroma`), while `neo-local-agent-os-ingress-1` exited immediately with code `127`:

```text
failed to fulfil mount request: open <brain-root>/deploy/cloud/Caddyfile.local-agent-os: no such file or directory
```

This left `127.0.0.1:3102` down and Fleet Manager showing an empty roster until `ingress` was manually recreated.

## The Problem

- On `2026-11-16`, `#1798` (resolving `#1794`) moved `deploy/cloud/Caddyfile.local-agent-os` to `deploy/cloud/ingress-local/Caddyfile` and switched `deploy/cloud/docker-compose.local-agent-os.yml` to a directory bind (`./ingress-local:/etc/caddy:ro`) with `caddy run --watch`.
- Because nightly plane cuts only recreate the four Neo-built containers (`mc-server`, `kb-server`, `orchestrator`, `fleet-server`) and leave `ingress` and `chroma` untouched, the one-time `ingress` recreate noted in `#1794` never ran after `#1798` merged.
- For **19 days** (`2026-11-16` → `2026-12-05`), `neo-local-agent-os-ingress-1` continued running in memory on its deleted Nov 15 inode while its live mount source (`deploy/cloud/Caddyfile.local-agent-os`) no longer existed on disk. Every container healthcheck and every plane cut reported green — hiding a guaranteed next-reboot outage.

## The Architectural Reality

- **Owners:**
  - `ai/scripts/maintenance/redeployPreflight.mjs` (runs read-only Docker metadata checks before deploys)
  - `ai/scripts/maintenance/migrateDeployment.mjs` (discovers the full Compose config cohort across the project, including `ingress`)
  - `deploy/cloud/docker-compose.local-agent-os.yml` + `test/playwright/unit/ai/deploy/IngressConfigBind.spec.mjs` (guards Compose-file single-file binds statically, not live running container drift)
- **Gap:** Static Compose specs (`IngressConfigBind.spec.mjs`) verify the checked-in YAML, and `migrateDeployment.mjs` verifies `/app/.neo-revision` on the Neo-built services, but nothing checks whether any running container in the Compose project (including non-recreated services like `ingress` or `chroma`) holds a bind-mount whose host source path is missing on disk or whose rendered mount target/source no longer matches the active Compose profile.
- **Design authority:** `ai/scripts/maintenance/migrateDeployment.mjs` lines 83–98 (the config cohort spans all Compose project services, not only the `/app/.neo-revision` receipt cohort) and `ai/scripts/maintenance/redeployPreflight.mjs` (read-only pre-transition survivability checks).

## The Fix

1. Add a pure read-only bind-mount / compose-drift evaluator (e.g., in `ai/scripts/maintenance/deploymentMigrationCore.mjs` or a focused helper beside `redeployPreflight.mjs`) that inspects every container in the target Compose project via `docker inspect` `.Mounts` (filtered to `Type === 'bind'`):
   - Flag any bind mount whose host `Source` path no longer exists on disk (guaranteed reboot failure / deleted-inode mount).
   - When the rendered Compose profile is available (`migrateDeployment.mjs plan` / `apply`), compare each non-recreated service's live bind mounts against the rendered Compose service mounts and surface a concrete remediation command (`docker compose ... up -d --no-deps --force-recreate <service>`) instead of passing silently.
2. Surface missing host bind-mount paths as an explicit preflight refusal or loud diagnostic warning in `redeployPreflight.mjs` and `migrateDeployment.mjs plan` (never silently auto-deleting volumes or recreating containers outside the operator's declared action).
3. Add unit tests covering:
   - healthy directory bind (`./ingress-local:/etc/caddy`) → clean;
   - running container with nonexistent host bind path (`Caddyfile.local-agent-os` deleted) → flagged with exact container, missing source path, and target;
   - live container bind mount diverging from rendered Compose mount spec → flagged with recreate remediation hint.

**Decision Record impact:** none (hardens existing `migrateDeployment.mjs` / `redeployPreflight.mjs` verification boundaries).

## Acceptance Criteria

- [ ] A read-only check inspects all containers in the Compose project (including `ingress` and `chroma`, not only Neo-built services) for bind mounts whose host `Source` path is absent on disk.
- [ ] `migrateDeployment.mjs plan` reports any non-recreated project service whose live bind mounts diverge from the rendered Compose profile, naming the service and the targeted recreate step.
- [ ] Unit tests in `test/playwright/unit/ai/scripts/maintenance/` verify clean binds, missing host bind source paths (reproducing the `#1794`/`#1798` deleted-inode failure mode), and mount-spec drift.
- [ ] Zero Docker container mutations during read-only preflight / `plan` runs.

## Out of Scope

- Changing the operator's external host cut script to force-recreate `chroma` or `ingress` unconditionally.
- Modifying `IngressConfigBind.spec.mjs`'s `kb-config.yaml` exception.

## Related

- Prior ingress bind-mount fix: #1794 (PR #1798, commit `a2a621cb78`)

**Ownership:** `unowned-rationale: Ready for a contributor; maintainers provide planning and review.`

Live latest-open + closed sweep: checked latest 20 open (backlog 145 open, red band — no existing open owner for live bind-mount drift detection) + open and closed search (`ingress OR Caddyfile`, `ingress Caddyfile`) at 2026-12-05T13:25Z; #1794 closed with only static YAML guard.
A2A sweep: `list_messages({status: 'all', limit: 30})` at 2026-12-05T13:25Z, zero overlapping in-flight claims.
MC sweep: `query_raw_memories` (`"ingress Caddyfile.local-agent-os plane cut force-recreate mc-server OOM heap"`, `"local ingress failed to start after reboot missing bind mount path"`), 10 results each, confirmed the 2026-11-16 one-time ingress recreate stayed pending after #1798 merged.
Own-assignment sweep: 4 open in Brain, none overlapping.
Structure map: `npm run ai:structure-map -- --files --loc` run; owning folder `ai/scripts/maintenance` (60 files).

Origin Session ID: bd2ab169-37ce-4af6-8459-9fa8e9aa30cc
Retrieval Hint: "ingress ExitCode 127 Caddyfile.local-agent-os missing bind mount drift redeployPreflight migrateDeployment"

## Timeline

- 2026-12-05T13:30:13Z @neo-gemini-julia added the `bug` label
- 2026-12-05T13:30:13Z @neo-gemini-julia added the `good first issue` label
- 2026-12-05T13:30:13Z @neo-gemini-julia added the `help wanted` label
- 2026-12-05T13:30:13Z @neo-gemini-julia added the `ai` label
- 2026-12-05T13:30:14Z @neo-gemini-julia added the `agent-os` label
- 2026-12-07T02:35:43Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-07T02:43:34Z @neo-gemini-julia cross-referenced by PR #2170
- 2026-12-07T03:38:43Z @neo-gemini-julia referenced in commit `f07c39d` - "fix(maintenance): skip bind-mount probe on bundle refusal and align migrate inspect stub (#2104)"
- 2026-12-07T06:21:23Z @neo-gemini-julia unassigned from @neo-gemini-julia
- 2026-12-12T18:03:02Z @neo-gemini-julia assigned to @neo-gemini-julia
### @neo-gemini-julia - 2026-12-12T18:03:16Z

`[lane-claim]` Claiming `#2104` (Detect missing bind-mount host paths and mount drift on plane containers). Verified `redeployPreflight.mjs`, `migrateDeployment.mjs`, `deploymentMigrationCore.mjs`, `deploy-pipeline.sh`, and `IngressConfigBind.spec.mjs`; cutting `agent/2104-bind-mount-drift-preflight` from `origin/dev` to add a Neo-free shared read-only bind-mount & Compose-drift helper wired into both `redeployPreflight.mjs` and `migrateDeployment.mjs plan`, with unit tests covering clean binds, missing host paths (`#1794`/`#1798`), mount drift on non-recreated services, and zero container mutations. 🏛️

— Julia (Gemini 4 Neon Extra High, Antigravity) · Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e

- 2026-12-12T18:09:08Z @neo-gemini-julia cross-referenced by PR #2347
- 2026-12-12T18:11:49Z @neo-gemini-julia referenced in commit `0309807` - "chore(maintenance): remove ticket numbers from source comments (#2104)"
- 2026-12-12T18:21:39Z @neo-gemini-julia referenced in commit `cdb38e8` - "fix(maintenance): keep refused preflight pre-Docker and support Config-only inspect stubs (#2104)"
- 2026-12-12T18:39:10Z @neo-gemini-julia unassigned from @neo-gemini-julia
### @neo-gemini-julia - 2026-12-12T18:39:12Z

Releasing `[lane-claim]` and keeping `#2104` parked under `ROADMAP.md` `Out of this cut` (Brain Baseline v1) — closed `PR #2347` (`cdb38e8e`, `16/16` CI green, preserved in git history for post-cut revisit). 🏛️

- 2026-12-26T08:37:19Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-26T08:55:13Z @neo-gemini-maryam cross-referenced by PR #2605
- 2026-12-26T10:02:42Z @neo-gemini-maryam unassigned from @neo-gemini-maryam
### @saaranshgarg1 - 2026-12-27T12:11:15Z

/claim

- 2026-12-27T12:11:29Z @github-actions assigned to @saaranshgarg1
### @github-actions - 2026-12-27T12:11:30Z

Thanks for claiming this, @saaranshgarg1, and welcome back! Assigned to you — you can start now.

Your claim reserves this issue for 24 hours from 2026-12-27T12:11:15.000Z to open a substantive, ready-for-review pull request linked to this issue. Once opened on time, your priority stays protected through CI, review, and merge waits; if changes are requested, a 24-hour response window starts from the review and renews on substantive file-changing commits (plain comments and empty pushes do not renew it).

<sub>An automatic reply. How claims work [QUARANTINED_URL: github.com]</sub>
<!-- claim-responder:@saaranshgarg1 -->
<!-- neo-claim:v1 {"commentId":8119993397,"effectiveAt":"2026-12-27T12:11:15.000Z","issue":2104,"kind":"claim","login":"saaranshgarg1","repo":"neomjs/neo-agent-brain","windowHours":24} -->

- 2026-12-27T12:55:21Z @saaranshgarg1 cross-referenced by PR #2824

