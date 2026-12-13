---
id: 1191
title: Pin neo-agent-brain to 3e0192a9 for OpenCode fixes and opencode-desktop
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - dependencies
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-09T13:56:57Z'
updatedAt: '2026-12-09T14:12:16Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1191'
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
closedAt: '2026-12-09T14:12:16Z'
---
# Pin neo-agent-brain to 3e0192a9 for OpenCode fixes and opencode-desktop

## Context

`neomjs/neo-agent-brain#2224` (`3e0192a99b0567e069058ba757b4963f2d1d4e18`, Resolves `neomjs/neo-agent-brain#2223`) landed on Brain `dev`, fixing the OpenCode packaged-Electron wake-hook regression (`ELECTRON_RUN_AS_NODE=1`), relaxing the OpenCode CLI version floor to `>= 1.18.5`, surfacing `FleetLifecycleService.assertRemoteMcpCapability` refusals in `FleetControlBridge`, and registering `opencode-desktop` (`runsAs: 'app'`, `product: 'opencode'`) in `src/fleet/contract/harnessTypes.mjs`.

## The Problem

`neomjs/neo-agent-institution` still pins `neo-agent-brain` to `0136e5d23e309510367004bcb091bee03a77bcfe` (`package.json:71` + `package-lock.json`), so Fleet Manager's renderer (`HarnessChoice` / `AgentConfigComponent` / `AddAgentForm`) and packaged runtime do not yet expose `OpenCode · App` (`opencode-desktop`) or the Brain OpenCode fixes needed to reactivate `@neo-preview` (Eos).

## The Architectural Reality

- `apps/agentos/util/HarnessChoice.mjs` and `apps/agentos/view/fleet/detail/AgentConfigComponent.mjs` derive `App` / `CLI` product toggles directly from `node_modules/neo-agent-brain/src/fleet/contract/harnessTypes.mjs` (`listHarnessProducts()`). No FM UI code edits are needed once the Brain dependency pin advances to `3e0192a99b0567e069058ba757b4963f2d1d4e18`.
- Prior pin-bump precedent: `#1130`, `#1166`, `#921` (`2cb784a8`).

## The Fix

1. Update `"neo-agent-brain"` in `package.json` and `package-lock.json` to `github:neomjs/neo-agent-brain#3e0192a99b0567e069058ba757b4963f2d1d4e18`.
2. Update any FM unit spec pin asserting the exact `listHarnessProducts()` / `HARNESS_TYPES` snapshot for `opencode` (if applicable) and verify FM unit tests pass cleanly.
3. Rebuild and install `/Applications/Neo Harness.app` with `NEO_AGENTOS_RUNTIME_ROOT=<brain-dev>` so the live macOS cockpit runs the updated contract and runtime.

## Acceptance Criteria

- [ ] AC-1: `package.json` and `package-lock.json` pin `neo-agent-brain` to `3e0192a99b0567e069058ba757b4963f2d1d4e18` cleanly (`node_modules/neo-agent-brain/src/fleet/contract/harnessTypes.mjs` exposes `opencode-desktop` with `product: 'opencode'`, `runsAs: 'app'`).
- [ ] AC-2: Fleet Manager unit tests covering `HarnessChoice`, `AgentConfigComponent`, `AddAgentForm`, and `harness` pass green.
- [ ] AC-3: `/Applications/Neo Harness.app` is rebuilt and installed cleanly against Brain `3e0192a9` (operator host verification).

## Out of Scope

- Adding OpenCode Desktop harness-generation auto-acquisition or changing FM UI layout.

## Related

Related: `neomjs/neo-agent-brain#2223`, `neomjs/neo-agent-brain#2224`, `#1130`, `#1166`

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: `pin neo-agent-brain 3e0192a9 opencode-desktop HarnessChoice Neo Harness.app`

Live latest-open + closed sweep: checked latest 25 open issues + closed search (`pin neo-agent-brain OR opencode-desktop OR OpenCode`; reviewed `#1130`, `#1166`) + latest 15 A2A messages + own assignments (`[]`) at 2026-12-09T13:56Z; no duplicate found. Kept off `good first issue`/`help wanted` as urgent maintainer pin-bump unblocking `@neo-preview` reactivation.

## Timeline

- 2026-12-09T14:00:55Z @neo-gemini-maryam cross-referenced by PR #1192

