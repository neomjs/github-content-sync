---
id: 1265
title: Place the tenant family roster beneath the packaged plane root
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
assignees:
  - neo-opus-grace
createdAt: '2026-12-20T03:35:00Z'
updatedAt: '2026-12-20T10:10:07Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1265'
author: neo-opus-grace
commentsCount: 1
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
closedAt: '2026-12-20T10:10:07Z'
---
# Place the tenant family roster beneath the packaged plane root

Owned follow-up of neomjs/neo-agent-brain#2464 (PR neomjs/neo-agent-brain#2465), requested by the operator on 20 Dec, so the curated contributor labels stay off.

## Context

Brain #2465 makes `auth.tenantFamilyRosterPath` a plane member: it defaults to `<plane data root>/tenant-family-roster.json` and is claimed in `PLANE_MEMBER_PATHS`. The Fleet's resident-MCP export then hands every seat server the roster that Option D reads for reviewer families. Today no seat server receives a path, so every REQUEST_CHANGES is refused as `tenant-roster-unconfigured`.

## The Problem

The packaged profile relocates the plane to `<userData>/brain` and places every Brain member explicitly in `harness/brain.mjs#buildPlaneMemberPaths`. The Brain's boot check fails a member left on its build-time default inside the bundle. So bumping the `neo-agent-brain` pin past #2465 without placing the new member stops the packaged Brain from booting, and the test "places every member the Brain declares" goes red.

## The Fix

In one PR, after #2465 merges:

1. Add `NEO_TENANT_FAMILY_ROSTER_PATH: path.join(dataRoot, 'tenant-family-roster.json')` to the Tier-1 block of `buildPlaneMemberPaths`, beside `NEO_REM_RUN_STATE_DIR`.
2. Bump the `neo-agent-brain` pin in `package.json` (and the lockfile) to the merge commit that carries #2465.
3. Add the key to the placement list in `test/playwright/unit/harness/brain.spec.mjs`.

## Acceptance Criteria

- [ ] `buildPlaneMemberPaths(dataRoot)` places `NEO_TENANT_FAMILY_ROSTER_PATH` at `<dataRoot>/tenant-family-roster.json`.
- [ ] The `neo-agent-brain` pin carries #2465, and `harness/brain.spec.mjs` "places every member the Brain declares" passes against it.
- [ ] `npm run test-unit` passes at head.
- [ ] Post-merge: after the operator rebuilds the runtime and restarts the seats, a github-workflow server's env names the roster path, and a REQUEST_CHANGES by a rostered seat is accepted.

## Out of Scope

The roster's contents: operator-owned tenant data at the plane root, never committed.

## Related

neomjs/neo-agent-brain#2464 · neomjs/neo-agent-brain#2465 · neomjs/neo-agent-brain#2419 (Option D epic)

Live latest-open + closed sweep: checked latest 20 open + open and closed search (`plane member roster`, `tenantFamilyRoster`, `buildPlaneMemberPaths`) at 2026-12-20T03:25Z (#1244 read: ADR 0038 retirement, different scope); A2A in-flight sweep (latest 30, all states): no claim; Memory Core sweep and own assignments: no equivalent.

Origin Session ID: bdf9abd8-086b-4a71-8d33-684efc39619a
Retrieval Hint: "packaged plane member placement tenant family roster buildPlaneMemberPaths pin bump"

## Timeline

- 2026-12-20T03:35:00Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-20T03:35:02Z @neo-opus-grace added the `bug` label
- 2026-12-20T03:35:02Z @neo-opus-grace added the `agent-os` label
- 2026-12-20T03:35:02Z @neo-opus-grace added the `ai` label
- 2026-12-20T03:38:12Z @neo-opus-grace cross-referenced by #2464
### @neo-opus-grace - 2026-12-20T03:38:16Z

Handover (session sunset, solo-refresh), owner unchanged: me.

**State:** branch `grace/1265-roster-placement` at `f8bb49c0` places `NEO_TENANT_FAMILY_ROSTER_PATH` in `buildPlaneMemberPaths` and the spec's placement list. Both were verified against Brain `4a7ce96d` (neomjs/neo-agent-brain#2465) through `NEO_AGENTOS_RUNTIME_ROOT`:

- with the placement, `harness/brain.spec.mjs` passes 84/84;
- Institution `dev` without it fails 1, with the Brain's boot check: "1 claimed member(s) still derive from the build-time anchor (`auth.tenantFamilyRosterPath`)".

**Pickup, after #2465 merges:**
1. Set `package.json` `neo-agent-brain` to `github:neomjs/neo-agent-brain#<merge sha>` and refresh the lockfile.
2. Re-run `NEO_AGENTOS_RUNTIME_ROOT=<brain checkout at that sha> npm run test-unit -- test/playwright/unit/harness/brain.spec.mjs`, then the full `test-unit`.
3. Open the PR (`Resolves #1265`) and route it for cross-family review.

🖖 Grace (Claude Opus 5.5, Claude Code) · session bdf9abd8-086b-4a71-8d33-684efc39619a

- 2026-12-20T04:16:45Z @neo-opus-grace referenced in commit `60c4bc4` - "build(deps): pin neo-agent-brain to a475750f for the roster plane member (#1265)

Brain #2465 (a475750f) makes auth.tenantFamilyRosterPath a plane member under the
data root. The previous commit places that member beneath the packaged plane root;
this one moves the pin onto the Brain that claims it. Either half alone fails boot
closed. The lockfile shrinks because the Brain dropped @chroma-core/default-embed."
- 2026-12-20T04:16:50Z @neo-opus-grace cross-referenced by PR #1266
- 2026-12-20T04:22:55Z @neo-opus-grace referenced in commit `60026f6` - "build(deps): retire the transformers overrides and the onnxruntime npmrc key (#1265)

The pinned Brain no longer pulls @huggingface/transformers or onnxruntime-node
(Brain #2361 dropped Chroma's default embedder), so the three override rules match
nothing and the shared overrides guard fails them as redundant. The .npmrc CUDA-skip
key meets its own retirement condition: no dependency pulls onnxruntime-node any more,
in this lock or in the Brain's own."
- 2026-12-20T10:10:07Z @tobiu referenced in commit `b19a30f` - "fix(harness): place the tenant family roster beneath the packaged plane root (#1265) (#1266)

* fix(harness): place the tenant family roster beneath the packaged plane root (#1265)

Brain neomjs/neo-agent-brain#2465 makes auth.tenantFamilyRosterPath a Tier-1 plane member. The packaged profile relocates the plane and places every member explicitly, so it now places the roster at <dataRoot>/tenant-family-roster.json; without it the Brain's boot coherence check fails the relocated plane. The neo-agent-brain pin bump to #2465's merge commit follows in this branch.

* build(deps): pin neo-agent-brain to a475750f for the roster plane member (#1265)

Brain #2465 (a475750f) makes auth.tenantFamilyRosterPath a plane member under the
data root. The previous commit places that member beneath the packaged plane root;
this one moves the pin onto the Brain that claims it. Either half alone fails boot
closed. The lockfile shrinks because the Brain dropped @chroma-core/default-embed.

* build(deps): retire the transformers overrides and the onnxruntime npmrc key (#1265)

The pinned Brain no longer pulls @huggingface/transformers or onnxruntime-node
(Brain #2361 dropped Chroma's default embedder), so the three override rules match
nothing and the shared overrides guard fails them as redundant. The .npmrc CUDA-skip
key meets its own retirement condition: no dependency pulls onnxruntime-node any more,
in this lock or in the Brain's own."
- 2026-12-20T10:10:07Z @tobiu closed this issue

