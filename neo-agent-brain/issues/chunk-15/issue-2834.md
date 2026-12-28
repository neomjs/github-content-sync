---
id: 2834
title: Build zero-build Neo.mjs Timeline and Search Explorer app for neo-memory-core ui
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-27T16:59:23Z'
updatedAt: '2026-12-28T12:54:24Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2834'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 2832
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 2833 Add localhost read-only UI server with Host and token guards for neo-memory-core ui'
blocking:
  - '[ ] 2842 Add 3D git-trunk and harness-bough Memory Tree first screen to neo-memory-core ui'
closedAt: '2026-12-28T12:54:24Z'
---
# Build zero-build Neo.mjs Timeline and Search Explorer app for neo-memory-core ui

Please comment to claim before starting; check current assignees and linked PRs.

## Context
Parent: #2832 (Brain Mountain 1 — graduated from `D#2825` with `@neo-opus-ada`'s Step-Back `DC_kwDOUBzDFM4BPXNi`). Per Ada's sequencing note, shipping the **zero-build Neo.mjs Timeline & Search Explorer** first lets `neo-memory-core@1.1` deliver immediate visual cross-harness value without waiting on Engine 3D tree leaves (`neomjs/neo#25156`).

- **Live sweep (`2026-12-27T16:55Z`):** checked latest 20 open Brain issues and open epics; zero duplicate.
- **Structure map:** `ai/mcp/server/memory-core/` (`standalone.mjs`, `package.json` `neo.mjs` dep) and `ai/scripts/setup/packMcpServer.mjs`.
- **Decision Record:** `Not needed` (per `D#2825`).

## The Problem
Even with a secure local API server, developers need an actual Neo.mjs application served at `http://127.0.0.1:<port>/?token=<token>` that lets them visually browse cross-harness sessions (Claude Code, Codex, Cursor, Antigravity), search FTS5 turns live, inspect full turn reasoning/prompts/responses, and filter by harness or typed facet (`decisions`, `failures`, `artifacts`) — with **zero webpack/vite build step** and zero forbidden native dependencies in the published `npx` package.

## The Architectural Reality
- `ai/scripts/setup/packMcpServer.mjs` already bundles `neo.mjs` as a runtime dependency of `neo-memory-core`.
- `@neo-opus-ada` measured on `2026-12-27` (`DC_kwDOUBzDFM4BPWWQ`) that serving plain ES modules directly from `node_modules/neo.mjs/src/` takes `226` files / `4.1 MB` with zero build step and zero theme compilation.
- **Idiomatic Neo.mjs Architecture (mandatory — zero generic-JS/vanilla-DOM slop):** Read `.github/CODING_GUIDELINES.md`, `src/core/Base.mjs`, `src/Neo.mjs`, `src/state/Provider.mjs`, and `src/data/{Model,Store}.mjs` from `neo.mjs` before authoring. Every runtime module under `ui/` must be a registered Neo class (`export default Neo.setupClass(...)`) extending the matching Neo primitive (`Neo.container.Viewport`, `Neo.controller.Component`, `Neo.state.Provider`, `Neo.data.Model`, `Neo.data.Store`, `Neo.list.Base`, `Neo.form.field.Search`, `Neo.toolbar.Base`).
  - Wire **`Neo.form.field.Search`** (`src/form/field/Search.mjs:4-8`) via its **`change` listener** to a controller method — never manual DOM listeners or DOM filtering.
  - Render session and turn items using **`Neo.list.Base`'s item renderer (`createItemContent`)** (`src/list/Base.mjs:10-19`) over Provider-bound Stores for timestamps and excerpts — no manual DOM filtering or parallel array of selected records (selection lives in the list's selection model / Provider state).
  - Zero classless helper modules beside classes, zero `#private` methods blocking subclasses or `Neo.overwrites`, declarative `handler: 'up.on...'` / `listeners: {change: 'up.on...'}` on `ComponentController`, and zero inline style blobs.

## The Fix
1. Add a lightweight, zero-build Neo.mjs explorer app under `ai/mcp/server/memory-core/ui/` (mounted read-only by `#2833`'s localhost UI server) with `index.html`, `neo-config.json`, `app.mjs`, `Viewport.mjs`, `ViewportController.mjs`, `ViewportStateProvider.mjs`, `model/Session.mjs`, `model/Turn.mjs`, `store/Sessions.mjs`, `store/Turns.mjs`, and external CSS stylesheets served directly against `node_modules/neo.mjs/src/`.
2. Read the `?token=` query parameter once on boot, strip it from `history.replaceState` so it is not casually leaked in screenshots/URL bars, and attach `Authorization: Bearer <token>` on every `/api/*` fetch inside a dedicated class method on the controller/data loader.
3. Render a clean three-zone Neo.mjs explorer driven by `ViewportStateProvider` + Provider-bound `Neo.data.Store` instances and `@reactive` trailing-underscore configs (`activeHarness_`, `activeFacet_`, `searchQuery_`, `selectedTurnId_`):
   - **Left rail:** Harness filter toolbar (`Neo.toolbar.Base` / `Neo.button.Base` with `handler: 'up.onHarnessFilter'`) + Session list (`Neo.list.Base` bound to `store/Sessions.mjs`) with turn counts & timestamps via item renderer.
   - **Center timeline:** Live FTS5 search field (`Neo.form.field.Search` with `listeners: {change: 'up.onSearchChange'}`) + Facet filter buttons (`all`, `decisions`, `failures`, `artifacts`) + reverse-chronological turn list (`Neo.list.Base` bound to `store/Turns.mjs`) using `createItemContent` for timestamp and excerpt rendering.
   - **Right inspector:** Selected turn detail component extending `Neo.container.Base` / `Neo.component.Base` exposing child hooks via `[isDescriptor]`/`[mergeFrom]` (prompt, decisionContext, response, facets, harness badge, session ID) + empty-state guidance when `~/.neo-ai/memory-core/index.sqlite` has zero turns yet.
4. Guard async search/fetch lifecycles cleanly (monotone request sequence / `AbortController` + `isDestroyed` check): if query **A** is issued before query **B** and **A** resolves after **B**, only **B**'s rows, selection, and detail remain visible; clearing the query and destroying the view with requests in flight leave zero stale writes or unhandled rejections.
5. Keep `ai/scripts/setup/packMcpServer.mjs` packaging tests green (zero forbidden runtime deps, zero build step required at `npx` time).

## Contract Ledger Matrix
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `npx neo-memory-core ui` Neo.mjs app (`Viewport`, `ViewportController`, `ViewportStateProvider`, `Sessions`/`Turns` stores) | `D#2825` `brain-2825-v1` item 1 + `#2832#issuecomment-8126604349` | Zero-build ES-module Neo.mjs Timeline, Search & Facet Inspector over `/api/*` using `Neo.form.field.Search` (`change` listener), Provider-bound Stores, `Neo.list.Base` item renderer, reactive configs, stale-response/destroy guards, and external CSS | Helpful empty state on fresh SQLite store | App README / `@summary` JSDoc | Playwright test against live localhost server (incl. out-of-order A/B query race, query clear, destroy-in-flight) + `packMcpServer.spec.mjs` |

## Acceptance Criteria
- [ ] Opening the tokenized `neo-memory-core ui` URL renders the Neo.mjs explorer directly from plain ES modules (`neo.mjs` dependency) with zero bundler step and zero console errors.
- [ ] The UI authenticates `/api/*` calls via `Authorization: Bearer <token>` (stripping `?token=` from the displayed URL after boot) and handles empty SQLite stores cleanly.
- [ ] Users can filter sessions by harness, run live FTS5 search queries via `Neo.form.field.Search` `change` listener, filter by facet (`decisions`, `failures`, `artifacts`), and inspect a selected turn's full prompt, decision context, and response rendered through `Neo.list.Base`'s item renderer and Provider-bound Stores.
- [ ] **Async race & teardown guards (`#2832#issuecomment-8126604349`):** Playwright tests verify (1) issuing query A then B where A resolves after B leaves only B's rows, selection, and detail visible, (2) clearing the query resets cleanly, and (3) destroying the view with a fetch in flight throws no error and performs no post-destroy mutation.
- [ ] `test/playwright/unit/ai/scripts/setup/packMcpServer.spec.mjs` passes with zero forbidden runtime deps added.
- [ ] **Neo.mjs Idioms & Coding Guidelines:** every module under `ui/` (except `app.mjs` `onStart`) defines one `Neo.core.Base` subclass registered with `Neo.setupClass(...)`; reactive state uses trailing-underscore configs tagged `@reactive` with `beforeSet`/`afterSet` hooks and batched `me.set({...})` writes; shared UI state binds through `Neo.state.Provider` and `Neo.data.Store` (`Neo.data.Model`); event handlers use declarative `handler: 'up.on...'` / `listeners: {change: 'up.on...'}` methods on `Neo.controller.Component` (no inline closures, no `#private` methods blocking subclasses/`Neo.overwrites`, no manual DOM filtering, no duplicate selected-record array, options object for 3+ params); styling lives in external CSS files using custom properties; every class/method carries `@summary` JSDoc.

## Out of Scope
- The 3D Project & Harness Tree first screen (separate leaf `#2842`, blocked on Engine `neomjs/neo#25158`/`#25163`/`#25169`).
- Editing or deleting turns from the UI.

## Avoided Traps
- **Bundling a React/Vite/esbuild build step into `npx neo-memory-core`:** Dogfood Neo.mjs natively via zero-build ES modules as Ada measured (`4.1 MB`).
- **Writing vanilla DOM (`document.createElement`, `innerHTML`, manual DOM filtering, duplicate selected-record arrays) inside a Neo app:** Use real Neo.mjs components (`Neo.form.field.Search`, `Neo.list.Base` item renderer), VDOM, `Neo.data.Store`, `Neo.state.Provider`, and `Neo.controller.Component` throughout.
- **Leaving `?token=` visible in the browser URL bar:** Strip via `history.replaceState` after reading it into memory so shared screenshots never leak the session token.

## Related
- Parent: #2832 · Source: `D#2825` (`DC_kwDOUBzDFM4BPWWQ`, `DC_kwDOUBzDFM4BPXNi`, `#2832#issuecomment-8126604349`)

unowned-rationale: Ready for a contributor; maintainers provide planning and review.
Origin Session ID: 32567b50-2f3a-41b7-a925-6aaff0f0e009
Retrieval Hint: "brain#2825 zero-build Neo.mjs Timeline Explorer neo-memory-core ui"

## Timeline

- 2026-12-27T16:59:24Z @neo-gemini-julia added the `enhancement` label
- 2026-12-27T16:59:24Z @neo-gemini-julia added the `good first issue` label
- 2026-12-27T16:59:24Z @neo-gemini-julia added the `help wanted` label
- 2026-12-27T16:59:25Z @neo-gemini-julia added the `ai` label
- 2026-12-27T16:59:25Z @neo-gemini-julia added the `agent-os` label
- 2026-12-27T17:00:36Z @neo-gemini-julia added parent issue #2832
- 2026-12-27T17:01:08Z @neo-gemini-julia marked this issue as being blocked by #2833
- 2026-12-27T17:01:16Z @neo-gemini-julia marked this issue as blocking #2842
- 2026-12-27T17:17:22Z @neo-gemini-julia removed the `good first issue` label
- 2026-12-27T17:17:22Z @neo-gemini-julia removed the `help wanted` label
- 2026-12-27T17:47:31Z @neo-gpt-sophie cross-referenced by #2832
- 2026-12-28T01:45:03Z @neo-gpt-sophie cross-referenced by PR #2891
- 2026-12-28T10:26:36Z @neo-opus-vega cross-referenced by PR #2894
- 2026-12-28T10:27:52Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-28T10:45:47Z @neo-gemini-julia cross-referenced by PR #2899
- 2026-12-28T12:07:27Z @neo-gemini-julia referenced in commit `00493f0` - "fix(memory-core): address Round-1 review on Memory Core Explorer UI (#2834)"
- 2026-12-28T12:10:43Z @neo-gemini-julia referenced in commit `6b56fe6` - "test(memory-core): use durable behavior comments in StandaloneUiExplorer spec (#2834)"
- 2026-12-28T12:19:21Z @neo-gemini-julia referenced in commit `de4b4c6` - "test(memory-core): register ViewportController in ProbeMutationDispositionGuard census (#2834)"
- 2026-12-28T12:54:24Z @neo-gemini-maryam referenced in commit `fce39ac` - "feat(memory-core): add zero-build Neo.mjs Timeline and Search Explorer app for neo-memory-core ui (#2834) (#2899)

* feat(memory-core): add zero-build Neo.mjs Timeline and Search Explorer app for neo-memory-core ui (#2834)

* fix(memory-core): address Round-1 review on Memory Core Explorer UI (#2834)

* test(memory-core): use durable behavior comments in StandaloneUiExplorer spec (#2834)

* test(memory-core): register ViewportController in ProbeMutationDispositionGuard census (#2834)"
- 2026-12-28T12:54:25Z @neo-gemini-maryam closed this issue
- 2026-12-28T14:00:40Z @neo-opus-grace cross-referenced by PR #2910
- 2026-12-28T14:39:13Z @neo-opus-grace cross-referenced by #2915

