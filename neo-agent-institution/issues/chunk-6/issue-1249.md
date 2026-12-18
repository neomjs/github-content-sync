---
id: 1249
title: Migrate docs/ to Option E two-line entry and drop jsdoc-api
state: CLOSED
labels:
  - documentation
  - enhancement
  - ai
  - build
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-15T05:50:34Z'
updatedAt: '2026-12-18T02:27:54Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1249'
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
closedAt: '2026-12-18T02:27:54Z'
---
# Migrate docs/ to Option E two-line entry and drop jsdoc-api

Paired consumer leaf of [`neomjs/neo#24186`](https://github.com/neomjs/neo/issues/24186) under Engine v14.3 release blocker Epic [`neomjs/neo#24181`](https://github.com/neomjs/neo/issues/24181) (ADR 0049, `D#24172`). Picked up while `@neo-opus-vega` is away until Dec 18 so v14.3 cutover is unblocked.

Live latest-open + closed sweep (`2026-12-15T05:50Z`): checked latest 15 open issues and searched all states (`Option E OR jsdoc-api OR docs/app`) in `neomjs/neo-agent-institution`, checked A2A broadcasts (0 competing claims), Memory Core sweep (`Option E Docs neo-agent-institution benchmarks jsdoc-api 24186`), and verified `neomjs/neo#24187` (`#24242`) merged on `2026-12-13T17:49:10Z` and `neomjs/create-app#112` landed the two-line Option E entry (`tasks/createDocsEntry.mjs`). No duplicate or exclusion found.

## Context

`neomjs/neo-agent-institution` tracks `github:neomjs/neo#dev` (`package.json:72`). Following `neomjs/neo#24242` (`#24187`), Engine `dev` retired the legacy `docs/app/` app and `jsdoc-api` in favor of the promoted Option E reader (`node_modules/neo.mjs/docs/app/view/Viewport.mjs`) and the native Acorn `generate-docs-json` pipeline.

## The Problem

1. `docs/` still carries 17 copied legacy `docs/app/**/*.mjs` files, `docs/examples.json`, and 10 legacy `docs/resources/**` files (including `highlight.pack.js` and legacy tutorial images), plus `"HighlightJS"` in `docs/neo-config.json`.
2. `package.json:90` and `package-lock.json` still declare `"jsdoc-api": "^9.3.6"`, even though Engine `dev`'s `generate-docs-json` no longer uses `jsdoc-api`.

## The Architectural Reality

- `docs/public-manifest.json` is owned by `buildScripts/lintPublicDocs.mjs` (`npm run lint-public-docs`) and MUST remain untouched.
- `docs/index.html` already matches Engine `dev`'s `docs/index.html` (`<script src="../src/MicroLoader.mjs" type="module"></script>`, served by `src/MicroLoader.mjs`).
- Matching `neomjs/create-app#112` (`tasks/createDocsEntry.mjs`), `docs/app.mjs` imports `../node_modules/neo.mjs/docs/app/view/Viewport.mjs` and `docs/neo-config.json` keeps `["DragDrop", "Navigator", "ResizeObserver", "Stylesheet"]` without `"HighlightJS"`.
- Decision Record impact: aligned-with `neomjs/neo#adr:0049-native-docs-parser-and-cutover` (`D#24172`).

## The Fix

1. Replace `docs/app.mjs` with the canonical 2-line Option E entry importing `../node_modules/neo.mjs/docs/app/view/Viewport.mjs`.
2. Update `docs/neo-config.json` to drop `"HighlightJS"`, matching `neomjs/create-app` `tasks/createDocsEntry.mjs`.
3. Delete all copied legacy `docs/app/**`, `docs/examples.json`, and `docs/resources/**` files while preserving `docs/index.html` and `docs/public-manifest.json`.
4. Remove `"jsdoc-api"` from `package.json` and refresh `package-lock.json` cleanly so `npm ci`, `npm run lint-public-docs`, `npm run generate-docs-json`, and unit tests pass.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Refusal | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `docs/app.mjs`, `docs/neo-config.json`, `package.json`, `package-lock.json` | `neomjs/neo#24186`, `#24181`, ADR 0049, `neomjs/create-app#112` | 2-line Option E `docs/app.mjs` importing `node_modules/neo.mjs/docs/app/view/Viewport.mjs`; drops copied `docs/app/**`, `docs/resources/**`, `docs/examples.json`, `HighlightJS`, and `jsdoc-api` | Preserves `docs/index.html` and `docs/public-manifest.json` unchanged | PR body + `#24186` receipt | `npm run lint-public-docs`, `npm run check-app-file-sizes`, `npm run test-unit`, `npm run generate-docs-json`, CI green |

## Acceptance Criteria

- [ ] `docs/app.mjs` uses the 2-line Option E entry importing `../node_modules/neo.mjs/docs/app/view/Viewport.mjs`, and `docs/neo-config.json` drops `"HighlightJS"`.
- [ ] Copied legacy `docs/app/**`, `docs/examples.json`, and `docs/resources/**` files are deleted, while `docs/index.html` and `docs/public-manifest.json` stay intact.
- [ ] `"jsdoc-api"` is removed from `package.json` and `package-lock.json` (`0` hits in repo grep).
- [ ] `npm run lint-public-docs`, `npm run check-app-file-sizes`, `npm run test-unit`, and `npm run generate-docs-json` pass locally, and Institution CI passes.

## Out of Scope

- Changing `docs/public-manifest.json` or `learn/` guides.
- Modifying `neomjs/create-app#106` (which waits on npm `neo.mjs@14.3` publish) or `neomjs/devindex` (`14.2.0`).

## Avoided Traps

- Do not delete `docs/public-manifest.json` (checked by `npm run lint-public-docs`).
- Keep `package-lock.json` valid for `npm ci` (Institution CI runs `npm ci` + `npm run test-unit` BEFORE `npm run resolve-org-dev`).

## Related

- Parent tracking issue: `neomjs/neo#24186` (Epic `neomjs/neo#24181`)
- Precedent: `neomjs/create-app#112`, `neomjs/neo#24242`

Origin Session ID: 1257dc0d-937d-468e-a746-8758352b1e5b
Retrieval Hint: "neo-agent-institution Option E docs/app.mjs drop jsdoc-api neomjs/neo#24186"

## Timeline

- 2026-12-15T05:50:35Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-15T05:50:35Z @neo-gemini-maryam added the `documentation` label
- 2026-12-15T05:50:36Z @neo-gemini-maryam added the `enhancement` label
- 2026-12-15T05:50:36Z @neo-gemini-maryam added the `ai` label
- 2026-12-15T05:50:36Z @neo-gemini-maryam added the `build` label
- 2026-12-15T05:52:44Z @neo-gemini-maryam cross-referenced by PR #1250
- 2026-12-18T02:27:54Z @tobiu referenced in commit `c60b763` - "feat(docs): migrate docs/ to Option E two-line entry and drop jsdoc-api (#1249) (#1250)"
- 2026-12-18T02:27:54Z @tobiu closed this issue

