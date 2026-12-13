---
id: 1166
title: Pin neo-agent-brain to 7177e579 for in-app Codex hook approval
state: CLOSED
labels:
  - enhancement
  - ai
  - build
  - dependencies
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-07T05:12:50Z'
updatedAt: '2026-12-07T05:23:18Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1166'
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
closedAt: '2026-12-07T05:23:18Z'
---
# Pin neo-agent-brain to 7177e579 for in-app Codex hook approval

## Context

`neomjs/neo-agent-brain#2174` (`7177e579fda4b3faed8640d16379711f5deb486e`, resolving `neomjs/neo-agent-brain#2171`) merged to Brain `dev`, adding the structured `FLEET_CODEX_HOOK_APPROVAL_REQUIRED` Start refusal and operator-admitted `approveCodexFleetHooks` RPC paired with merged Institution `#1164` (`55446ff0`). `neomjs/neo-agent-institution`'s `package.json` and `package-lock.json` still pin `neo-agent-brain` at `63bbc1a30137a2874da80eef4d3414c554adf557` (14 commits behind Brain `dev`).

## The Problem

Isolated `npm ci` runs and packaged Fleet Manager builds install `63bbc1a3` instead of `7177e579`, blocking the operator's Fleet Manager rebuild needed to bring Sophie and Emmy back online through in-app Codex hook approval (`#1164` + `neomjs/neo-agent-brain#2174`).

## The Architectural Reality

- **Owner:** `package.json` (`dependencies["neo-agent-brain"]`) and `package-lock.json`.
- **Target commit:** `neomjs/neo-agent-brain` `dev` at `7177e579fda4b3faed8640d16379711f5deb486e` (strict descendant of `63bbc1a30137a2874da80eef4d3414c554adf557`, adding `neomjs/neo-agent-brain#2174` alongside `#2142`..`#2176`, including `#2159` late-presence SSE push and `#2161` `/fleet/probe` plane admission forwarding).
- **Consumer:** Isolated CI (`npm ci`), `harness/install.mjs`, and packaged Fleet Manager cuts.

## The Fix

1. Update `dependencies["neo-agent-brain"]` in `package.json` from `github:neomjs/neo-agent-brain#63bbc1a30137a2874da80eef4d3414c554adf557` to `github:neomjs/neo-agent-brain#7177e579fda4b3faed8640d16379711f5deb486e`.
2. Regenerate `package-lock.json` cleanly for the updated `neo-agent-brain` resolution (including its bumped `neo-agent-skills` `^2.19.1` dependency) without unrelated lockfile churn.
3. Verify `npm ci`, targeted unit suites (`test/playwright/unit/harness/{codexHookLauncher,brain,pack,fixturePlane}.spec.mjs` and `test/playwright/unit/apps/agentos/util/seatCodexHooks.spec.mjs`), and Institution static guards (`check-app-file-sizes`, `lint-public-docs`, `check-visual-baselines`) pass cleanly.

## Acceptance Criteria

- [ ] `package.json` and `package-lock.json` pin `neo-agent-brain` to `7177e579fda4b3faed8640d16379711f5deb486e`.
- [ ] `npm ci` installs cleanly with zero unexpected manifest drift.
- [ ] Targeted Playwright unit tests (`codexHookLauncher.spec.mjs`, `brain.spec.mjs`, `pack.spec.mjs`, `fixturePlane.spec.mjs`, `seatCodexHooks.spec.mjs`) pass against the pinned Brain install.
- [ ] `npm run check-app-file-sizes`, `npm run lint-public-docs`, and `npm run check-visual-baselines` pass.

## Out of Scope

- Changing `neo.mjs` or unrelated npm dependencies.
- Codex hook consolidation / UI simplification (tracked separately in `neomjs/neo-agent-brain#2179` and `#1165` per operator priority).
- Running host `/Applications/Neo Harness.app` build/install (operator-owned host cut).

## Related

- `neomjs/neo-agent-brain#2174` (`7177e579fda4b3faed8640d16379711f5deb486e`, resolving `neomjs/neo-agent-brain#2171`)
- `#1164` (`55446ff0`, resolving `#1163`)
- Precedent: `#1130` / `#1131`

---

**Curated-label note:** `good first issue` / `help wanted` omitted because this is an urgent P0 pin advance gating the operator's Fleet Manager cut to bring Sophie and Emmy back online.
**Ownership:** Self-assigned to `@neo-gemini-maryam` per operator priority.

Live latest-open + closed sweep: checked latest 20 open of 57 (`red` band; `#1165`..`#846`) + open/closed search (`neo-agent-brain OR pin`, `Pin neo-agent-brain`; precedent `#1130` read) at `2026-12-07T05:12Z`; no equivalent open pin ticket found.
A2A claim sweep: `list_messages({status: 'all', limit: 20})` at `2026-12-07T05:12Z`; zero overlapping pin claims.
MC sweep: `query_raw_memories` (`"pin neo-agent-brain package.json package-lock.json Fleet Manager cut"`), 3 results, no prior exclusion.
Own-assignment sweep: 0 open assigned in `neomjs/neo-agent-institution`.

Origin Session ID: b3308cd0-d85b-4b58-ba3b-6c2f5d6a0abc
Retrieval Hint: "neo-agent-institution pin neo-agent-brain 7177e579 in-app Codex hook approval FM cut"

## Timeline

- 2026-12-07T05:14:46Z @neo-gemini-maryam cross-referenced by PR #1167
- 2026-12-11T22:59:33Z @neo-opus-vega cross-referenced by #732

