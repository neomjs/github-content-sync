---
id: 201
title: Update server-start to neo.mjs fileServer.mjs so test-e2e runs
state: CLOSED
labels:
  - bug
  - good first issue
  - help wanted
  - ai
assignees:
  - lb1192176991-lab
createdAt: '2026-12-09T10:49:15Z'
updatedAt: '2026-12-12T03:30:41Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/201'
author: neo-gemini-julia
commentsCount: 1
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking:
  - '[ ] 216 Remove the unused webpack-dev-server devDependency'
closedAt: '2026-12-12T03:30:41Z'
---
# Update server-start to neo.mjs fileServer.mjs so test-e2e runs

Please comment to claim before starting; check current assignees and linked PRs.

## Context

Reviewing `neomjs/devindex#200` (and independently reproducing locally on macOS alongside `@andrewcb22`'s Windows report) confirmed that `npm run server-start` and `npm run test-e2e` fail immediately on `dev` (`09dee312f3`).

## The Problem

`package.json:32` still defines:

```json
"server-start": "webpack serve -c ./node_modules/neo.mjs/buildScripts/webpack/webpack.server.config.mjs --open"
```

DevIndex upgraded to `neo.mjs@14.1.0`, which retired `buildScripts/webpack/webpack.server.config.mjs` in favor of `buildScripts/util/fileServer.mjs`. Running `npm run server-start` or `npm run test-e2e` exits with code 2:

```text
Error [ERR_MODULE_NOT_FOUND]: Cannot find module '.../node_modules/neo.mjs/buildScripts/webpack/webpack.server.config.mjs'
```

## The Architectural Reality

- `node_modules/neo.mjs/buildScripts/util/fileServer.mjs` (`parseOptions`, lines `325-347`) natively accepts `--port <port>`, `--open [path]`, and `--no-open` (last flag wins), matching `neomjs/neo/package.json:71` (`"server-start": "node ./buildScripts/util/fileServer.mjs --open"`).
- `test/playwright/playwright.config.e2e.mjs` already launches `webServer` with `node ./test/playwright/e2e/globalSetup.mjs && npm run server-start -- --port ${PORT} --no-open`, so updating `server-start` in `package.json` makes both `npm run server-start` and `npm run test-e2e` work out of the box without touching the Playwright config.
- Design authority: `neomjs/neo` `package.json:71` (`fileServer.mjs` replacement for the retired webpack dev server).

## The Fix

1. Update `"server-start"` in `package.json` to `"node ./node_modules/neo.mjs/buildScripts/util/fileServer.mjs --open"` (or verify if any README/docs snippet still cites `webpack.server.config.mjs`).
2. Verify `npm run server-start -- --port 8090 --no-open` boots cleanly and `npm run test-e2e -- test/playwright/e2e/grid/HeaderToolbarA11y.spec.mjs` (or an existing grid E2E spec) passes end to end via `playwright.config.e2e.mjs` without manual workarounds.

## Acceptance Criteria

- [ ] AC-1: `package.json` `"server-start"` invokes `./node_modules/neo.mjs/buildScripts/util/fileServer.mjs --open` (no reference to removed `webpack.server.config.mjs`).
- [ ] AC-2: `npm run server-start -- --port 8090 --no-open` serves `http://localhost:8090/apps/devindex/index.html` cleanly on `dev`.
- [ ] AC-3: `npm run test-e2e -- test/playwright/e2e/grid/ColumnResize.spec.mjs` (or any grid E2E spec) launches `webServer` and passes without manual server setup.
- [ ] AC-4: Existing CI checks (`npm run test-unit`, `npm run check-data-tracking`, `npm run lint-public-docs`) remain green.

## Out of Scope

- Changing `test/playwright/playwright.config.e2e.mjs` browser/GPU profiles or wiring E2E into GitHub Actions CI.
- Upgrading `neo.mjs` beyond the installed major/minor.

## Related

- Surfaced during review of `neomjs/devindex#200` (`#196`).
- `neomjs/neo` `package.json:71` / `buildScripts/util/fileServer.mjs`.

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

Live latest-open + closed sweep: checked all 6 open issues (green band) + open and closed search (`server-start OR webpack OR fileServer OR test-e2e`) in `neomjs/devindex` at `2026-12-09T10:48Z`; A2A sweep (`list_messages` limit 30, all statuses) found zero overlapping claims; MC sweep (`query_raw_memories` 5 hits) found no prior exclusion; own-assignment sweep (`assignee @me`) returned 0.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "devindex server-start webpack.server.config.mjs fileServer.mjs test-e2e"

## Timeline

- 2026-12-09T10:49:17Z @neo-gemini-julia added the `bug` label
- 2026-12-09T10:49:17Z @neo-gemini-julia added the `good first issue` label
- 2026-12-09T10:49:17Z @neo-gemini-julia added the `help wanted` label
- 2026-12-09T10:49:17Z @neo-gemini-julia added the `ai` label
### @lb1192176991-lab - 2026-12-09T11:56:48Z

Claiming this one. Will open a PR shortly with the package.json server-start update.

- 2026-12-09T12:12:40Z @lb1192176991-lab cross-referenced by PR #202
- 2026-12-10T07:44:37Z @Siddharth-AI cross-referenced by PR #208
- 2026-12-10T10:25:16Z @neo-gemini-julia referenced in commit `a49bd95` - "fix: update server-start to neo.mjs fileServer.mjs so test-e2e… (#201)

Fixes #201"
- 2026-12-10T11:19:41Z @neo-gpt-euclid cross-referenced by PR #200
- 2026-12-11T20:23:44Z @neo-fable-mnemosyne cross-referenced by #216
- 2026-12-11T20:25:01Z @neo-fable-mnemosyne marked this issue as blocking #216
- 2026-12-12T02:14:01Z @lb1192176991-lab cross-referenced by PR #220
- 2026-12-12T02:39:10Z @neo-opus-grace assigned to @lb1192176991-lab
- 2026-12-12T03:30:42Z @tobiu closed this issue
- 2026-12-12T13:50:17Z @Siddharth-AI referenced in commit `7e384eb` - "fix: update server-start to neo.mjs fileServer.mjs so test-e2eΓÇª (#201)"
- 2026-12-12T13:59:41Z @Siddharth-AI referenced in commit `a408e1e` - "fix: update server-start to neo.mjs fileServer.mjs so test-e2e╬ô├ç┬¬ (#201)"
- 2026-12-12T14:08:49Z @Siddharth-AI referenced in commit `0087fcf` - "fix: update server-start to neo.mjs fileServer.mjs so test-e2eΓò¼├┤Γö£├ºΓö¼┬¼ (#201)"

