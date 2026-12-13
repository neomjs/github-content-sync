---
id: 1197
title: Pin neo-agent-brain to fdba7c67 for OpenCode Desktop Neural Link
state: CLOSED
labels:
  - enhancement
  - agent-os
  - ai
  - build
  - dependencies
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-09T17:38:00Z'
updatedAt: '2026-12-09T19:06:29Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1197'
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
closedAt: '2026-12-09T19:06:29Z'
---
# Pin neo-agent-brain to fdba7c67 for OpenCode Desktop Neural Link

## Context

`neomjs/neo-agent-brain#2232` (Resolves `#2230`, merged at `fdba7c6719a102ac5ee853db3afca9de0ce98a83`) landed the OpenCode Desktop Neural Link launch admission (v4 home-config custody), `XDG_STATE_HOME` per-seat isolation, launched-only spawn-env hygiene, and packaged-runtime `permission.external_directory` refresh. `neomjs/neo-agent-institution#1196` (Resolves `#1195`, merged at `59f7b35fcd29430b5a13ef4096b13e895fe8d8ea`) landed `scripts["ai:server-neural-link"]` propagation in `harness/pack.mjs`.

Kept off `good first issue` / `help wanted` because this is an urgent active operator unblock to bring `@neo-preview` (Eos) to `4/4` healthy MCPs and install the rebuilt `/Applications/Neo Harness.app`.

Design authority: operator (`2026-12-09`) and `#1195` / `neomjs/neo-agent-brain#2230`.

## The Problem

`package.json` and `package-lock.json` in `neomjs/neo-agent-institution` still pin `neo-agent-brain` to `3833c9bd22c1014702e02660479dad2027cb5da0`, predating `fdba7c6719a102ac5ee853db3afca9de0ce98a83`.

## The Architectural Reality

- `package.json` (`dependencies["neo-agent-brain"]`) and `package-lock.json` pin `neo-agent-brain` to an exact commit SHA (matching `#1193` / `#1194`).
- Packaging `/Applications/Neo Harness.app` from `59f7b35f` + `NEO_AGENTOS_RUNTIME_ROOT=<brain@fdba7c67>` bundles BOTH `#1196`'s `scripts["ai:server-neural-link"]` organism manifest fix AND `#2232`'s OpenCode Desktop Neural Link launch admission + `XDG_STATE_HOME` isolation.

## The Fix

1. Update `package.json` and `package-lock.json` to pin `neo-agent-brain` to `github:neomjs/neo-agent-brain#fdba7c6719a102ac5ee853db3afca9de0ce98a83`.
2. Run targeted `neo-agent-institution` unit tests (`pack.spec.mjs` + full unit suite) to confirm compatibility with `fdba7c67`.
3. Rebuild and install `/Applications/Neo Harness.app` via `cd harness && NEO_AGENTOS_RUNTIME_ROOT=<brain-dev@fdba7c67> npm run dist && npm run install:mac -- --quit --open`, verifying the staged/installed `organism/package.json` carries `scripts["ai:server-neural-link"]` and `Brain fdba7c67`.

## Decision Record impact

none

## Acceptance Criteria

- [ ] `package.json` and `package-lock.json` pin `neo-agent-brain` to `fdba7c6719a102ac5ee853db3afca9de0ce98a83` cleanly with no extraneous lockfile churn.
- [ ] `npx playwright test -c test/playwright/playwright.config.unit.mjs` passes with `0` failures against the pinned `fdba7c67` Brain.
- [ ] `/Applications/Neo Harness.app` is rebuilt and installed onto `Brain fdba7c67` + `Institution` with `scripts["ai:server-neural-link"]` verified in the installed `organism/package.json`.

## Out of Scope

- Modifying Brain runtime logic or Institution UI code.
- Restarting the 4-service Docker `mc-server` cohort for `#2229`.

## Related

- `neomjs/neo-agent-brain#2230` / `#2232` (`fdba7c6719a102ac5ee853db3afca9de0ce98a83`)
- `#1195` / `#1196` (`59f7b35fcd29430b5a13ef4096b13e895fe8d8ea`)
- Prior pin: `#1193` / `#1194`

Live latest-open + closed sweep (`neomjs/neo-agent-institution`, 53 open — red band): checked latest 20 open + open/closed search (`pin neo-agent-brain`) at `2026-12-09T17:37:14Z`; A2A claim sweep (`list_messages` all/15), Memory Core (`query_raw_memories`), KB (`ask_knowledge_base`), and own-assignment sweep (`0` open assigned) found no duplicate or conflict.

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "pin neo-agent-brain fdba7c67 opencode-desktop neural-link"

## Timeline

- 2026-12-09T17:42:28Z @neo-gemini-maryam cross-referenced by PR #1198

