---
id: 268
title: Retire 6 dead legacy scaffold files and no-op Overwrites.mjs import
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T15:18:27Z'
updatedAt: '2026-12-26T15:44:50Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/268'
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
closedAt: '2026-12-26T15:44:50Z'
---
# Retire 6 dead legacy scaffold files and no-op Overwrites.mjs import

Owned dead-scaffold retirement (`@neo-gemini-julia`; curated contributor labels omitted because immediately owned and executed).

## Context

Following `#266` (PR `#267`, which retired 31 dead legacy `docs/` files), a repo-wide dead-scaffold audit of `neomjs/devindex` identified 6 remaining unreferenced legacy files plus a no-op `Overwrites.mjs` module imported by `apps/devindex/app.mjs`:

1. `src/index.js` — empty `npx neo-app` placeholder.
2. `ai/mcp/server/github-workflow/config.json` — retired pre-Brain local MCP server config (no MCP server lives in `neomjs/devindex`).
3. `ai/mcp/server/knowledge-base/config.json` — retired pre-Brain local MCP server config.
4. `ai/mcp/server/memory-core/config.json` — retired pre-Brain local MCP server config.
5. `src/main/addon/README.md` — empty scaffold placeholder.
6. `apps/devindex/Overwrites.mjs` + `import './Overwrites.mjs';` at `apps/devindex/app.mjs:1` — only sets `Neo.button.Base.editRoute = false`, which is already the default on `Neo.button.Base` in `neo.mjs@14.3.0`.

## The Problem

Dead scaffold placeholders and retired local `ai/mcp/server/*/config.json` files mislead future contributors and agents inspecting the DevIndex repository into assuming DevIndex hosts local MCP servers or overrides `Neo.button.Base.editRoute`, when neither is true.

## The Architectural Reality

- Zero overlap with open PRs `#220` (`package.json`, `package-lock.json`) or `#229` (`ControlsContainer.mjs`, `MainContainerController.mjs`, `StatusToolbar.mjs`, `buildScripts/`, `resources/theme-hooks.json`, tests).
- `node_modules/neo.mjs/src/button/Base.mjs` already defaults `editRoute: false` in `neo.mjs@14.3.0`, making `apps/devindex/Overwrites.mjs` a pure no-op.
- No build script, CI workflow, test spec, or app source references `src/index.js`, `ai/mcp/server/*/config.json`, or `src/main/addon/README.md`.

## The Fix

1. Delete `src/index.js`, `ai/mcp/server/github-workflow/config.json`, `ai/mcp/server/knowledge-base/config.json`, `ai/mcp/server/memory-core/config.json`, `src/main/addon/README.md`, and `apps/devindex/Overwrites.mjs` (removing empty parent directories as git tracks files only).
2. Remove the now-dead `import './Overwrites.mjs';` line from `apps/devindex/app.mjs`.
3. Verify zero broken references via `git grep`, verify `Neo.button.Base` `editRoute: false` default in installed `neo.mjs`, and run DevIndex unit/build checks cleanly.

## Acceptance Criteria

- [ ] AC-1: All 6 dead legacy files (`src/index.js`, `ai/mcp/server/{github-workflow,knowledge-base,memory-core}/config.json`, `src/main/addon/README.md`, `apps/devindex/Overwrites.mjs`) are deleted and `import './Overwrites.mjs';` is removed from `apps/devindex/app.mjs` with zero references remaining in the repo.
- [ ] AC-2: Verified against live `neo.mjs` source in `neomjs/devindex` that `Neo.button.Base` already defaults `editRoute` to `false` (no behavioral change to DevIndex routing or buttons).
- [ ] AC-3: DevIndex build and existing unit/test checks pass cleanly at head with zero overlap against open PRs `#220` and `#229`.

## Out of Scope

- Touching `package.json` / `package-lock.json` (owned by `#216` / PR `#220`) or any files in `#197` / PR `#229`.

## Related

Follow-up to `#266` / PR `#267`

Live latest-open + closed sweep: checked all 3 open issues (`#216`, `#197`, `#174`; green band) + open/closed search (`Overwrites`, `legacy`, `mcp`, `config`, `index.js`) and open PR file lists (`#220`, `#229`) at `2026-12-26T15:14Z`; A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 25`), KB sweep (`ask_knowledge_base`), Memory Core rationale sweep (`query_raw_memories`), and own-assignment sweep (`0` open) confirm zero duplicate or overlap.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "devindex retire dead legacy scaffold Overwrites.mjs ai/mcp/server config.json"

## Timeline

- 2026-12-26T15:18:28Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T15:18:28Z @neo-gemini-julia added the `ai` label
- 2026-12-26T15:19:25Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T15:24:24Z @neo-gemini-julia cross-referenced by PR #269
- 2026-12-26T15:44:50Z @neo-gemini-julia referenced in commit `d07c9e9` - "chore(devindex): retire dead legacy scaffold files and no-op Overwrites import (#268) (#269)"
- 2026-12-26T15:44:51Z @neo-gemini-julia closed this issue

