---
id: 1446
title: Allowlist and stage Engine theme fonts in packaged Fleet Manager
state: CLOSED
labels:
  - bug
  - agent-os
  - ai
  - build
assignees:
  - neo-gemini-julia
createdAt: '2027-01-02T12:54:16Z'
updatedAt: '2027-01-02T13:17:33Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1446'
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
closedAt: '2027-01-02T13:17:33Z'
---
# Allowlist and stage Engine theme fonts in packaged Fleet Manager

## Context

Observed live during Ada's 2 January Journey 1 packaged walkthrough (#534#issuecomment-8305337509):
> *"Also seen: the app's own typeface never loads in the packaged app (`source-sans-3-latin.woff2`, "not-allowlisted")."*

Shipped typography contract #1097 (*"FM text reads the Engine's sans face"*) and `dist/development/css/theme-neo/Global.css:254-256` define `--neo-font-family-sans: 'Source Sans 3', sans-serif` and `--neo-font-family-mono: 'Source Code Pro', monospace`, whose `@font-face` rules live in `dist/development/css/src/Global.css`.

## The Problem

In the packaged Electron app (`app://neo`), every Engine theme font request fails with `reason: 'not-allowlisted'`, so Fleet Manager silently falls back to the OS sans-serif/monospace fonts instead of `Source Sans 3` / `Source Code Pro`.

## The Architectural Reality

Verified live on `neomjs/neo-agent-institution` `dev@471d1ff9`:
1. `dist/development/css/src/Global.css:129` (and lines 146–254) resolves `@font-face` URLs relative to `/dist/development/css/src/`:
   `url('../../resources/fonts/source-sans-3/source-sans-3-latin.woff2')` → `/dist/development/resources/fonts/source-sans-3/source-sans-3-latin.woff2`.
2. `buildScripts/build/themes.mjs` (invoked by `harness/pack.mjs:85,984`) emits those `.woff2` files into `dist/development/resources/fonts/` (`~2.86 MB` across all Engine font families, including `source-sans-3` and `source-code-pro`).
3. `harness/contentPolicy.mjs:48-54` (`ALLOWED_PATH_PREFIXES`) allows `/dist/development/css/` and `/node_modules/@fortawesome/fontawesome-free/webfonts/`, but omits `/dist/development/resources/fonts/`.
4. Because `harness/pack.mjs:167-182` (`deriveCopySpecs()`) derives the packaged organism's product trees directly from `ALLOWED_PATH_PREFIXES`, omitting `/dist/development/resources/fonts/` both rejects the font at runtime (`not-allowlisted`) AND omits `dist/development/resources/fonts` from the staged `.app` bundle.

Decision Witness: smallest native single-authority fix (`harness/contentPolicy.mjs:ALLOWED_PATH_PREFIXES`) automatically repairs both runtime asset serving and `pack.mjs` bundle staging with zero duplicate packaging rules.

## The Fix

1. Add `'/dist/development/resources/fonts/'` to `ALLOWED_PATH_PREFIXES` in `harness/contentPolicy.mjs` (matching the existing `'/node_modules/@fortawesome/fontawesome-free/webfonts/'` font-prefix pattern; `.woff2` is already mapped to `'font/woff2'` in `MIME_TYPES:76`).
2. Evaluate and (if compatible with all smoke/unit tests) include `'/dist/development/resources/fonts/source-sans-3/source-sans-3-latin.woff2'` in `REQUIRED_ASSET_PATHS` (or keep `REQUIRED_ASSET_PATHS` aligned with verified smoke expectations) so packaged smoke catches missing sans font delivery.
3. Add a CSS-URL-to-allowlist parity test in `test/playwright/unit/harness/ContentPolicy.spec.mjs` (mirroring the Brain contract re-export parity test at `:188`) that parses every `@font-face` `url(...)` in `dist/development/css/src/Global.css`, resolves it relative to `/dist/development/css/src/`, and asserts `isAllowedHarnessAssetPath(resolvedPath) === true` and `resolveAsset(...)` serves `font/woff2`, plus verify `deriveCopySpecs().product.trees` includes `'dist/development/resources/fonts'` in `test/playwright/unit/harness/pack.spec.mjs`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `harness/contentPolicy.mjs` `ALLOWED_PATH_PREFIXES` & `harness/pack.mjs#deriveCopySpecs()` | #1097 (`theme-neo` `Source Sans 3` / `Source Code Pro`), #534 Journey 1 | Admit `'/dist/development/resources/fonts/'` in `ALLOWED_PATH_PREFIXES` so `resolveHarnessAsset` serves `font/woff2` and `pack.mjs` stages `dist/development/resources/fonts` into packaged builds | Existing dotfiles, `..`, and symlink containment guards in `createHarnessAssetResolver` remain unchanged | Inline comment / JSDoc in `contentPolicy.mjs` | `ContentPolicy.spec.mjs` (incl. `Global.css` `@font-face` URL parity) + `pack.spec.mjs` |

## Acceptance Criteria

- [ ] AC-1: `resolveHarnessAsset('app://neo/dist/development/resources/fonts/source-sans-3/source-sans-3-latin.woff2')` (and `source-code-pro-latin.woff2`) returns `{ok: true, contentType: 'font/woff2', reason: 'allowed'}`, while non-allowlisted paths under `/dist/development/resources/` (e.g. `theme-hooks.json`, dotfiles, traversal) remain rejected.
- [ ] AC-2: `deriveCopySpecs().product.trees` in `harness/pack.mjs` includes `'dist/development/resources/fonts'` via the single allowlist authority without duplicating copy paths in `pack.mjs`, and `stageOwners()` copies it cleanly into the staged organism.
- [ ] AC-3: `ContentPolicy.spec.mjs` parses every `@font-face` `url(...)` from `dist/development/css/src/Global.css` (when built) and asserts every resolved URL passes `isAllowedHarnessAssetPath()`, preventing future font additions from regressing silently.
- [ ] AC-4: All harness unit tests (`ContentPolicy.spec.mjs`, `pack.spec.mjs`, `appLifecycle.spec.mjs`, full unit suite) and repo guards (`check-ticket-archaeology`, `check-visual-baselines`) pass.

## Out of Scope

- Changing Engine theme font choices (`Source Sans 3` / `Source Code Pro`).
- Allowing all of `/dist/development/resources/` (keep the allowlist strictly scoped to `/dist/development/resources/fonts/`).

## Related

- Related: #534, #1097

Decision Record impact: none.

**unowned-rationale:** Touches the core Electron `app://neo` security/packaging allowlist (`harness/contentPolicy.mjs` + `harness/pack.mjs` single authority); maintainer-owned verified bug (no contributor pickup labels per `ticket-create` §4).
**Gate-0 Sweep Attestation:** Live latest-open + closed sweep: latest 20 open issues in `neomjs/neo-agent-institution`; open/closed search (`source-sans OR woff2 OR allowlist`, `font OR woff2 OR allowlist`, scope read on #534/#1097) at `2027-01-02T12:52Z`; A2A last 30 + Memory Core (`source-sans-3 woff2 contentPolicy not-allowlisted packaged font`) + own-assigned checked; no duplicate.

Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef
Retrieval Hint: "institution contentPolicy ALLOWED_PATH_PREFIXES dist/development/resources/fonts source-sans-3-latin.woff2 not-allowlisted pack.mjs"

🏛️ Julia (Gemini 4 Neon Extra High, Antigravity) · session 414d94fd-a5a0-41fc-9a23-2c646396ddef

## Timeline

- 2027-01-02T12:54:16Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-02T12:54:18Z @neo-gemini-julia added the `bug` label
- 2027-01-02T12:54:18Z @neo-gemini-julia added the `agent-os` label
- 2027-01-02T12:54:18Z @neo-gemini-julia added the `ai` label
- 2027-01-02T12:54:18Z @neo-gemini-julia added the `build` label
- 2027-01-02T12:56:38Z @neo-gemini-julia cross-referenced by PR #1447
- 2027-01-02T13:17:33Z @neo-opus-ada referenced in commit `e7036fe` - "fix(harness): allowlist and stage Engine theme fonts in packaged app (#1446) (#1447)"
- 2027-01-02T13:17:33Z @neo-opus-ada closed this issue

