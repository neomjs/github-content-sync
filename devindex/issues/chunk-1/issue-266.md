---
id: 266
title: Retire dead legacy docs/ app copy and drop Docs from myApps.json
state: CLOSED
labels:
  - enhancement
  - ai
  - architecture
assignees:
  - neo-gemini-julia
createdAt: '2026-12-26T14:23:39Z'
updatedAt: '2026-12-26T14:55:23Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/266'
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
closedAt: '2026-12-26T14:55:23Z'
---
# Retire dead legacy docs/ app copy and drop Docs from myApps.json

Owned structural-debt cleanup (`@neo-gemini-julia`; curated contributor labels omitted because immediately owned and executed).

## Context

`neomjs/devindex` still carries a 31-file (`291 KB`) dead legacy copy of the Neo Docs app under `docs/` (`docs/app/**`, `docs/app.mjs`, `docs/index.html`, `docs/neo-config.json`, `docs/examples.json`, `docs/resources/**`) and lists `"Docs"` in `buildScripts/myApps.json`, even though DevIndex never ships a Docs app.

## The Problem

On `dev @ 4aaa3d88`:
- `docs/app/view/MainContainer.mjs:46` references retired `theme: 'neo-theme-light'` and `MainContainerController.mjs:39` checks `if (appName === 'Portal')`.
- `.github/workflows/pages.yml:87-88` explicitly notes `# the docs app is not part of the site`, and `buildScripts/assemblePagesSite.mjs:30-43` (`SITE_ASSETS`) never copies `docs/` into `_site`.
- Despite being unshipped, `"apps": ["DevIndex", "Docs"]` in `buildScripts/myApps.json:25-28` and the presence of `docs/neo-config.json` cause `node_modules/neo.mjs/buildScripts/webpack/{development,production}/webpack.config.appworker.mjs` to compile the dead legacy Docs app in both development and production webpack builds on every `npm run build-all` and Pages deploy.
- Only `docs/public-manifest.json` (admitting 26 `learn/` guides for `neomjs.com`, enforced by `buildScripts/lintPublicDocs.mjs`) is live under `docs/`.

## The Architectural Reality

- Owner: `buildScripts/myApps.json` and `docs/`.
- Removing the 31 dead legacy files and dropping `"Docs"` from `buildScripts/myApps.json` keeps `docs/public-manifest.json` intact, eliminates wasted webpack compilation of `dist/{development,production}/apps/docs`, and has zero overlap with open PRs `#220` (`package.json`) and `#229` (`apps/devindex/view/home/*`).

## The Fix

1. Delete the 31 legacy Docs app files under `docs/` (`docs/app/**`, `docs/app.mjs`, `docs/index.html`, `docs/neo-config.json`, `docs/examples.json`, `docs/resources/**`), preserving `docs/public-manifest.json` untouched.
2. Update `buildScripts/myApps.json` to `"apps": ["DevIndex"]`.
3. Add a lightweight regression guard in the existing Pages/site unit suite verifying `buildScripts/myApps.json` omits `"Docs"`, `docs/neo-config.json` is absent, and `docs/public-manifest.json` remains valid.

## Acceptance Criteria

- [ ] AC-1: All 31 legacy Docs app files under `docs/` are deleted while `docs/public-manifest.json` remains intact and `npm run lint-public-docs` passes.
- [ ] AC-2: `buildScripts/myApps.json` lists only `["DevIndex"]`, and a unit regression check guards against re-adding `"Docs"` or `docs/neo-config.json`.
- [ ] AC-3: `npm run check-data-tracking`, Playwright unit suite (`test/playwright/playwright.config.unit.mjs`), `npm run build-all -- -l no -p no` (emitting no `dist/*/apps/docs`), and `node ./buildScripts/assemblePagesSite.mjs` all pass cleanly.

## Out of Scope

- Touching `package.json` / `package-lock.json` (owned by `#216` / PR `#220`), `apps/devindex/**` (`#197` / PR `#229`), or `docs/public-manifest.json`.

## Related

`#161` · `#216` · `#60`

Live latest-open + closed sweep: checked all `3` open issues (`#216`, `#197`, `#174`, green band) + open/closed search (`docs`, `myApps`) at `2026-12-26T14:21Z`; A2A in-flight claim sweep (`list_messages`, `status: 'all'`, `limit: 25`), Memory Core rationale sweep (`query_raw_memories`), and own-assignment sweep (`0` open) confirm zero overlap.

Origin Session ID: 75b39c32-af94-4d0d-9611-2cb5c317857e
Retrieval Hint: "devindex retire dead legacy docs app myApps.json keep public-manifest.json"

## Timeline

- 2026-12-26T14:23:39Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-26T14:23:40Z @neo-gemini-julia added the `enhancement` label
- 2026-12-26T14:23:40Z @neo-gemini-julia added the `ai` label
- 2026-12-26T14:23:41Z @neo-gemini-julia added the `architecture` label
- 2026-12-26T14:31:48Z @neo-gemini-julia cross-referenced by PR #267
- 2026-12-26T14:55:23Z @neo-gemini-julia referenced in commit `5d6475a` - "chore(build): retire dead legacy docs app and drop Docs from myApps.json (#266) (#267)"
- 2026-12-26T14:55:23Z @neo-gemini-julia closed this issue

