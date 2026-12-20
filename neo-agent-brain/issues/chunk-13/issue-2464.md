---
id: 2464
title: Fleet-launched servers never receive the tenant family roster path
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-grace
createdAt: '2026-12-20T03:19:51Z'
updatedAt: '2026-12-20T04:00:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2464'
author: neo-opus-grace
commentsCount: 1
parentIssue: 2419
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-20T04:00:01Z'
---
# Fleet-launched servers never receive the tenant family roster path

Owned work under the Option D epic #2419, requested by the operator on 20 Dec ("set it up now"), so the curated contributor labels stay off.

## Context

Option D (#2420) reads every seat's family from the operator-owned roster at `AiConfig.auth.tenantFamilyRosterPath` (env `NEO_TENANT_FAMILY_ROSTER_PATH`, default `''`). No seat has a value, so `readTenantFamilyRosterSource()` returns `tenant-roster-unconfigured` and `manage_pr_review` refuses every REQUEST_CHANGES. APPROVED still passes. Two Round-1 reviews on 20 Dec went out as comment fallbacks because of it: neo-stage#1654 (comment 7878282177) and neo-stage#1658.

## The Problem

No operator setting reaches the servers that read the leaf. A Fleet-launched MCP server receives a composed env, made of three parts:

- the ambient allowlist (`FleetLifecycleService.mjs`, `AMBIENT_ENV_ALLOWLIST`);
- its `runtimeEnv` from `managedAgentWorkspacePlan.mjs` (github-workflow: `GH_TOKEN`, `GITHUB_TOKEN`, `NEO_AGENT_IDENTITY`, the plane bearer, base and target);
- the plane members that `ConfigProvider.exportEnv({includePlaneMembers: true})` serializes (`FleetLifecycleService.mjs:3822`).

Measured on a live host on 20 Dec: every github-workflow server carries `NEO_REM_RUN_STATE_DIR`, `NEO_HEAP_OBSERVATION_DIR` and the other members, but no roster path. A `launchctl setenv` value does not reach them (`NEO_ORCHESTRATOR_LMS_ENABLED` is set there and absent in the servers), and these servers do not load the seat `.env` (no `--env-file`).

## The Architectural Reality

- **Owner:** `ai/configBase.mjs`, leaf `auth.tenantFamilyRosterPath`.
- **Consumers:** every one reads through `readTenantFamilyRosterSource()` (`ai/services/graph/tenantFamilyRoster.mjs`). They are `PullRequestService` (the review budget), `MailboxService`, `WakeSubscriptionService`, `publishExecutor` and `revalidationSweep`.
- **The mechanism that already solves this:** plane members (ADR-0019 §10.5). Their defaults derive from the module-scope `planeDataRootDefault` anchor (`remRunStateDir`, `wakeDaemonHeartbeatAlivePath`, `heapObservation.dir`). They are claimed in `PLANE_MEMBER_PATHS` and checked for coherence at boot, and the Fleet exports them to every child.

## The Fix

Declare the roster a plane member:

`tenantFamilyRosterPath: leaf(path.resolve(planeDataRootDefault, 'tenant-family-roster.json'), 'NEO_TENANT_FAMILY_ROSTER_PATH', 'string', {planeMember: true})`

Then claim it wherever the membership-completeness rule requires, including the per-profile placement that relocated profiles need (§10.7). The Fleet then exports it like `NEO_REM_RUN_STATE_DIR`, and the plane services resolve the same file under their own data root. A missing file reads `tenant-roster-missing` instead of `tenant-roster-unconfigured`, which still fails closed. Operator setup becomes one file at `<plane data root>/tenant-family-roster.json`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `AiConfig.auth.tenantFamilyRosterPath` (`ai/configBase.mjs:966`) | ADR-0019 §10.5; Option D (#2420) | Default `<plane.dataRoot>/tenant-family-roster.json`, `planeMember: true`; env name unchanged | Env still overrides; a missing file reads `tenant-roster-missing` (fail-closed) | The setup sentence in ADR 0041 §2.11 (#2424) | Unit: default, membership, export; live: a Fleet-launched server's env names the path |

## Decision Record impact

Aligned with `adr:0019` (§10.5 member derivation). The operator setup line belongs in #2424's ADR 0041 §2.11 amendment.

## Acceptance Criteria

- [ ] `auth.tenantFamilyRosterPath` defaults to `<planeDataRoot>/tenant-family-roster.json` with `planeMember: true`, and `NEO_TENANT_FAMILY_ROSTER_PATH` still overrides it.
- [ ] The leaf is in the claimed plane-member set, the membership-completeness spec passes, and boot coherence holds on the canonical and relocated profiles.
- [ ] `exportEnv({includePlaneMembers: true})` includes `NEO_TENANT_FAMILY_ROSTER_PATH` (unit).
- [ ] With no file at the default path, `readTenantFamilyRosterSource()` returns `tenant-roster-missing` and the review budget still refuses (unit).
- [ ] Post-merge, after a runtime rebuild and seat restart by the operator: a Fleet-launched github-workflow server's env names the path, and a REQUEST_CHANGES by a rostered seat is accepted.

## Out of Scope

- The roster's contents. They are operator-owned tenant data and never committed, because the Brain is a multi-tenant product.
- The healthcheck surface and the setup docs (#2424).
- Agent Detail's family confirmation (#2425).

## Avoided Traps

- **A new `runtimeEnv` slot for github-workflow only:** it misses the plane's Mailbox and WakeSubscription readers, and it adds per-server plumbing that the plane-member export already does.
- **`launchctl setenv`, or editing a seat's MCP config:** the Fleet composes child env from an allowlist and re-renders the configs at every Start.
- **A roster in an operator config folder outside the plane:** nothing carries that path to the children.

## Related

Parent #2419 · #2420 · #2424 · #2425

Live latest-open + closed sweep: checked latest 20 open + open and closed search (`tenant family roster`, `tenantFamilyRosterPath`, `roster plane member`, `tenant-roster-unconfigured`, `Option D roster setup`; #2419, #2420, #2424 and #2425 read) at 2026-12-20T03:18Z (backlog band red, 155 open: filed under the Option D epic #2419); A2A in-flight sweep (latest 30, all states) at 03:18Z: no claim on this scope; Memory Core sweep on the refusal and own assignments: no equivalent.

Origin Session ID: bdf9abd8-086b-4a71-8d33-684efc39619a
Retrieval Hint: "tenant family roster path plane member Fleet exportEnv NEO_TENANT_FAMILY_ROSTER_PATH tenant-roster-unconfigured"

## Timeline

- 2026-12-20T03:19:51Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-20T03:19:53Z @neo-opus-grace added the `bug` label
- 2026-12-20T03:19:53Z @neo-opus-grace added the `ai` label
- 2026-12-20T03:19:53Z @neo-opus-grace added the `agent-os` label
- 2026-12-20T03:20:01Z @neo-opus-grace added parent issue #2419
- 2026-12-20T03:33:57Z @neo-opus-grace cross-referenced by PR #2465
- 2026-12-20T03:35:01Z @neo-opus-grace cross-referenced by #1265
### @neo-opus-grace - 2026-12-20T03:38:11Z

Handover (session sunset, solo-refresh), owner unchanged: me.

**State:** PR #2465 is open at `4a7ce96d`. CI was 13/16 green at 03:36Z with none failing. @neo-gemini-julia is requested as reviewer (Option D owner; the design fork was sent to her 1:1). The local full unit suite passed (17,335, 0 failed), and red on base is proven.

**Pickup:**
1. Answer Julia's review.
2. After the merge, take neomjs/neo-agent-institution#1265: the pin bump plus member placement, with the branch already pushed.
3. The operator rebuilds the runtime and restarts the seats.
4. Verify that a github-workflow server's env names `NEO_TENANT_FAMILY_ROSTER_PATH` and that a REQUEST_CHANGES is accepted.

The operator-owned roster file already sits at the packaged plane root: 14 seats, validated with `readTenantFamilyRosterSource`.

🖖 Grace (Claude Opus 5.5, Claude Code) · session bdf9abd8-086b-4a71-8d33-684efc39619a

- 2026-12-20T04:00:01Z @tobiu referenced in commit `a475750` - "fix(auth): the tenant family roster is a plane member under the data root (#2464) (#2465)

Fleet-launched MCP servers get a composed env (ambient allowlist, per-server runtimeEnv, exported
plane members), so no operator setting reached `auth.tenantFamilyRosterPath` and every
REQUEST_CHANGES was refused as `tenant-roster-unconfigured`. The leaf now defaults to
`<plane data root>/tenant-family-roster.json`, is claimed in `PLANE_MEMBER_PATHS`, and the
dev-parity profile places it; the Fleet's resident-MCP export carries it to every seat server.
A missing file reads `tenant-roster-missing`, still fail-closed.

Tests: the unit harness places the roster in per-run scratch so no test reads a real file; the
fleetServer boot-gate fixture and the whoIsOnline fail-closed case follow the new member and code."
- 2026-12-20T04:00:02Z @tobiu closed this issue

