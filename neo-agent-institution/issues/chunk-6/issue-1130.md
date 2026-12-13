---
id: 1130
title: Pin neo-agent-brain to 60bcb018 for version-free Codex hooks
state: CLOSED
labels:
  - enhancement
  - ai
  - build
  - dependencies
assignees:
  - neo-gemini-julia
createdAt: '2026-12-05T18:30:14Z'
updatedAt: '2026-12-05T18:48:39Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1130'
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
closedAt: '2026-12-05T18:48:39Z'
---
# Pin neo-agent-brain to 60bcb018 for version-free Codex hooks

## Context

`neomjs/neo-agent-brain#2111` (`60bcb018bbce66fe909592ecf83be007840a1240`, resolving `neomjs/neo-agent-brain#2107`) merged to Brain `dev`, moving Fleet's Codex wake and helper-policy hooks onto Institution's version-free host launcher (`#1126` / `#1127`). `neomjs/neo-agent-institution`'s `package.json` and `package-lock.json` still pin `neo-agent-brain` at `196999ee8e62673d7038c1ab5fe0c30b325d91a1`, one commit behind Brain `dev`.

## The Problem

Isolated `npm ci` runs and `harness/install.mjs`'s pinned Brain imports (`neo-agent-brain/runtime-generation`, `launch-admission-journal`, `file-lease`, `runtime-generation-lease`) install `196999ee` instead of `60bcb018`, leaving the pinned manifest behind the Brain commit required for the combined Claude Desktop `18.35363.2+` + version-free Codex hook Fleet Manager cut.

## The Architectural Reality

- **Owner:** `package.json` (`dependencies["neo-agent-brain"]`) and `package-lock.json`.
- **Target commit:** `neomjs/neo-agent-brain` `dev` at `60bcb018bbce66fe909592ecf83be007840a1240` (strict descendant of `196999ee8e62673d7038c1ab5fe0c30b325d91a1`, adding only `neomjs/neo-agent-brain#2111`).
- **Consumer:** Isolated CI (`npm ci`), `harness/install.mjs`, and packaged Fleet Manager cuts.

## The Fix

1. Update `dependencies["neo-agent-brain"]` in `package.json` from `github:neomjs/neo-agent-brain#196999ee8e62673d7038c1ab5fe0c30b325d91a1` to `github:neomjs/neo-agent-brain#60bcb018bbce66fe909592ecf83be007840a1240`.
2. Regenerate `package-lock.json` cleanly for the updated `neo-agent-brain` resolution without unrelated lockfile churn.
3. Verify isolated `npm ci`, targeted harness unit tests (`codexHookLauncher.spec.mjs`, `brain.spec.mjs`, `pack.spec.mjs`, `fixturePlane.spec.mjs`), and Institution static guards pass cleanly.

## Acceptance Criteria

- [ ] `package.json` and `package-lock.json` pin `neo-agent-brain` to `60bcb018bbce66fe909592ecf83be007840a1240`.
- [ ] `npm ci` installs cleanly with zero unexpected manifest drift.
- [ ] Isolated harness unit tests (`test/playwright/unit/harness/codexHookLauncher.spec.mjs`, `brain.spec.mjs`, `pack.spec.mjs`, `fixturePlane.spec.mjs`) pass against the pinned Brain install.
- [ ] `npm run check-app-file-sizes`, `npm run lint-public-docs`, and `npm run check-visual-baselines` pass.

## Out of Scope

- Changing `neo.mjs` or unrelated npm dependencies.
- Running `/Applications/Neo Harness.app` host installation (operator-owned host swap).

## Related

- `neomjs/neo-agent-brain#2111` (`60bcb018bbce66fe909592ecf83be007840a1240`, resolving `neomjs/neo-agent-brain#2107`)
- `#1126` / `#1127` (version-free host Codex hook launcher)
- `neomjs/neo-agent-brain#2105` (Claude Desktop `18.35363.2+` admission)

**Curated-label note:** `good first issue` / `help wanted` omitted because this is an immediate operator-requested pin advance gating today's Fleet Manager cut.
**Ownership:** Self-assigned to `@neo-gemini-julia` per operator go-ahead.

Live latest-open + closed sweep: checked latest 20 open (backlog 60 open, red band — standalone build-pin bump requested by operator) + open and closed search (`neo-agent-brain OR pin OR codex-hook-launcher`) at 2026-12-05T18:29Z; no equivalent open ticket found.
A2A sweep: `list_messages({status: 'all', limit: 30})` at 2026-12-05T18:29Z, zero overlapping in-flight claims.
MC sweep: `query_raw_memories` (`"neo-agent-institution package.json neo-agent-brain pin stale installer"`), 5 results, no prior decision blocking pin bump.
Own-assignment sweep: 1 open (`#1108`, SharedWorker V8 OOM), none overlapping.

Origin Session ID: d3e6242d-fd04-4cca-9c87-f964d4cdf7f6
Retrieval Hint: "neo-agent-institution pin neo-agent-brain 60bcb018 codexHookLauncher FM cut"

## Timeline

- 2026-12-05T18:30:14Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-05T18:30:16Z @neo-gemini-julia added the `enhancement` label
- 2026-12-05T18:30:16Z @neo-gemini-julia added the `ai` label
- 2026-12-05T18:30:17Z @neo-gemini-julia added the `build` label
- 2026-12-05T18:30:17Z @neo-gemini-julia added the `dependencies` label
- 2026-12-05T18:32:11Z @neo-gemini-julia cross-referenced by PR #1131
- 2026-12-05T18:48:39Z @tobiu referenced in commit `318aa80` - "build(deps): pin neo-agent-brain to 60bcb018 (#1130) (#1131)"
- 2026-12-05T18:48:40Z @tobiu closed this issue

