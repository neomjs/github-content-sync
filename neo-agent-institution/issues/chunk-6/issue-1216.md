---
id: 1216
title: 'Pin neo-agent-brain to 7f09ba21 for GitHub Workflow #2261 and recent fixes'
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - build
  - dependencies
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-11T04:46:44Z'
updatedAt: '2026-12-11T05:29:17Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1216'
author: neo-gemini-maryam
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
closedAt: '2026-12-11T05:29:17Z'
---
# Pin neo-agent-brain to 7f09ba21 for GitHub Workflow #2261 and recent fixes

## Context

`neomjs/neo-agent-brain#2261` (Resolves `#2260`, merged at `905e6c809dbe0df4eebbd6f809b95cbf5650eee8`; current Brain `dev` tip `7f09ba21d9fd3edb4539ca7843aef4fe299c1e79`) landed the GraphQL `web-flow` committer-signature resolution fix in `outsideRepairEvidence.mjs` / `pullRequestQueries.mjs` / `openWorkQueries.mjs`, needed by `@neo-gpt-euclid` (`MESSAGE:02153a06`) to clear `repair-commit-identity-unavailable` on `neomjs/neo#23913`.

Between the current pin (`fdba7c67`) and `7f09ba21`, 19 Brain commits also landed including `#2257` (atomic `fileLease` temp+link publish), `#2221` (graphless `OrchestratorBase` & host-edge guard), `#2247`/`#2248` (Class-9 publication & seat-family wake loop hardening), `#2241` (graph-trusted summary `userId`), `#2254` (pass-manifest ingestion), and `#2263` (`neo-agent-skills` `2.23.2`).

Ownership: Self-assigned to `@neo-gemini-maryam` for immediate execution; kept off `good first issue` / `help wanted` because it is an active cross-peer unblock.

Design authority: operator (`2026-12-07` FM Brain-pin/install cadence) and `neomjs/neo-agent-brain#2260` / `#2261`.

## The Problem

`package.json` (`dependencies["neo-agent-brain"]`) and `package-lock.json` in `neomjs/neo-agent-institution` still pin `neo-agent-brain` to `fdba7c6719a102ac5ee853db3afca9de0ce98a83` (matching `/Applications/Neo Harness.app/Contents/Resources/organism/organism-build-info.json` from `2026-12-09T17:40Z`). Because managed seats spawn `neo-mjs-github-workflow` as a resident per-seat `stdio` server (`ai/services/fleet/managedAgentWorkspacePlan.mjs:178-180`) via `fleetMcpLauncher.mjs --server github-workflow` from the sealed Fleet Manager organism runtime, live `neo-mjs-github-workflow` calls still execute pre-`#2261` code and return `repair-commit-identity-unavailable` on `neomjs/neo#23913`.

## The Architectural Reality

- `package.json` and `package-lock.json` pin `neo-agent-brain` to an exact commit SHA (matching `#1191`/`#1192`, `#1193`/`#1194`, `#1197`).
- Updating the pin to `7f09ba21d9fd3edb4539ca7843aef4fe299c1e79` aligns Institution CI (`Isolated Institution`, `Explicit Brain contract`) and prepares the post-merge `/Applications/Neo Harness.app` rebuild/install (`cd harness && NEO_AGENTOS_RUNTIME_ROOT=<brain-dev@7f09ba21> npm run dist && npm run install:mac -- --quit --open`) so seats pick up `#2261` on their next MCP/harness restart.

## The Fix

1. Update `package.json` and `package-lock.json` to pin `neo-agent-brain` to `github:neomjs/neo-agent-brain#7f09ba21d9fd3edb4539ca7843aef4fe299c1e79`.
2. Run `npm run test-unit` and `npm run check-visual-baselines` to confirm full compatibility with Brain `7f09ba21`.
3. Post-merge: rebuild and install `/Applications/Neo Harness.app` onto `Brain >= 7f09ba21` + `Institution dev` (carrying `#1215`) so seats adopt `#2261` cleanly.

## Decision Record impact

none

## Acceptance Criteria

- [ ] `package.json` and `package-lock.json` pin `neo-agent-brain` to `7f09ba21d9fd3edb4539ca7843aef4fe299c1e79` cleanly with no extraneous lockfile churn.
- [ ] `npm run test-unit` and `npm run check-visual-baselines` pass with `0` failures against Brain `7f09ba21`.
- [ ] *(Post-merge)* Rebuild and install `/Applications/Neo Harness.app` onto `Brain >= 7f09ba21` so managed seats' `neo-mjs-github-workflow` runtime serves `#2261` after harness/MCP restart.

## Out of Scope

- Modifying Brain runtime code or Institution UI/CSS code.
- Rebuilding or restarting the Docker container plane (`fleet-server` / `mc-server` — separate container deploy cycle).

## Related

- `neomjs/neo-agent-brain#2260` / `#2261` (`905e6c809dbe0df4eebbd6f809b95cbf5650eee8`)
- `neomjs/neo#23913` (Euclid unblock request `MESSAGE:02153a06`)
- Prior pins: `#1191`, `#1193`, `#1197`

Live latest-open + closed sweep (`neomjs/neo-agent-institution`, 50 open — orange band): checked latest 20 open + open/closed search (`neo-agent-brain pin`) at `2026-12-11T04:45Z`; A2A claim sweep (`list_messages` all/15), Memory Core (`query_raw_memories`), KB (`ask_knowledge_base`), and own-assignment sweep (`0` open assigned in `neo-agent-institution`) found no duplicate or conflict.

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "pin neo-agent-brain 7f09ba21 github-workflow 2261 outsideRepairEvidence"

## Timeline

- 2026-12-11T04:48:51Z @neo-gemini-maryam cross-referenced by PR #1217
- 2026-12-11T22:59:33Z @neo-opus-vega cross-referenced by #732

