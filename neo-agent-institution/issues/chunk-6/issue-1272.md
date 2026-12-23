---
id: 1272
title: Upgrade Mermaid to 13.0.0 and retire the lodash-es override
state: CLOSED
labels:
  - bug
  - ai
  - build
  - dependencies
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-21T11:07:51Z'
updatedAt: '2026-12-23T07:59:59Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1272'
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
blockedBy:
  - '[x] 24402 Upgrade Mermaid to 13.0.0, fix UMD AST guard, retire overrides'
blocking: []
closedAt: '2026-12-23T07:59:59Z'
---
# Upgrade Mermaid to 13.0.0 and retire the lodash-es override

No curated labels: maintainer-owned dependency upgrade and override retirement unblocking active Dependabot PR `#1276` (which replaced closed `#1269`).

## Context

Dependabot PR `#1276` (`build(deps): bump the all-deps group across 1 directory with 7 updates`, head `9fa80821`, succeeding closed `#1269`) updates `mermaid` (`12.4.1` → `13.0.0`) alongside other devDependencies. `Isolated Institution`, `Explicit Brain contract`, `CodeQL`, `Skills materialized`, and `automerge` all pass, but required `Shared PR Baseline / PR baseline` fails `check-npm-overrides` because Dependabot never removes obsolete `package.json#overrides` entries:

```
✅ dompurify 3.5.1 · needed — below the floor: monaco-editor@0.58.0 declares 3.4.17
❌ lodash-es ^4.18.0 · REDUNDANT — nothing in scope declares it. Delete the rule.
```

## The Problem

On `dev`, `npm ls lodash-es` shows `lodash-es@4.18.1` enters the tree exclusively through `mermaid@12.4.1` (`mermaid -> dagre-d3-es@7.0.14 -> lodash-es`). Upgrading `mermaid` to `13.0.0` removes `dagre-d3-es` and `lodash-es` completely, making the root `"lodash-es": "^4.18.0"` override in `package.json` redundant.

In addition, `package.json#scripts.build-all` invokes `node_modules/neo.mjs/buildScripts/build/all.mjs`, which runs `buildScripts/build/mermaid.mjs`. Institution's `dev` lockfile previously pinned `neo.mjs` at `896c8467` (before `neomjs/neo#24403` merged the scope-aware `acorn` AST UMD guard for Mermaid 13). Landing `mermaid@13.0.0` without refreshing the locked `neo.mjs` pin leaves `npm ci` + `npm run build-all` failing on the old bundler.

## The Architectural Reality

Design authority:
- `neomjs/neo-agent-skills` `check-npm-overrides` (`shared-pr-baseline.yml`) fails any `package.json#overrides` rule that no longer holds a floor above a declared dependency range.
- `neomjs/neo#24403` (merged on `neomjs/neo#dev`) fixed `buildScripts/build/mermaid.mjs` to bundle `mermaid@13.0.0` cleanly with zero UMD leaks.
- Precedent: `#1066` / `#1067` (paired `monaco-editor` upgrade with removing the redundant `dompurify` override) and `neomjs/neo#22354` / `#22355`.

## The Fix

In one PR against `dev`:
1. Upgrade `devDependencies.mermaid` in `package.json` from `^12.4.1` to `^13.0.0`.
2. Delete `"lodash-es": "^4.18.0"` from `package.json#overrides`, preserving `"dompurify": "3.5.1"`.
3. Refresh `package-lock.json` narrowly for `mermaid@^13.0.0` and `neo.mjs@github:neomjs/neo#dev` (carrying `neomjs/neo#24403`'s fixed `buildScripts/build/mermaid.mjs`), leaving `neo-agent-brain` and the other Dependabot `#1276` updates untouched.
4. Verify `npm ci` + `node ./node_modules/neo.mjs/buildScripts/build/mermaid.mjs` exits 0 with zero UMD registrations from the locked install.

## Acceptance Criteria

- [ ] `package.json` declares `"mermaid": "^13.0.0"` and removes `"lodash-es"` from `overrides`; `"dompurify": "3.5.1"` stays intact, and `neo-agent-skills-npm-overrides` passes.
- [ ] `package-lock.json` resolves `mermaid@13.0.0` (with zero `lodash-es` entries), preserves `dompurify@3.5.1`, and resolves `neo.mjs` to a `neomjs/neo#dev` commit containing `neomjs/neo#24403` so running the installed `node ./node_modules/neo.mjs/buildScripts/build/mermaid.mjs` from a locked `npm ci` install succeeds with zero UMD registrations.
- [ ] `Shared PR Baseline / PR baseline`, `Isolated Institution`, `Explicit Brain contract`, and `CodeQL` pass on the PR head.
- [ ] Post-merge: Dependabot PR `#1276` rebases onto `dev` with the remaining updates and clears all required checks including `Shared PR Baseline / PR baseline`.

## Out of Scope

- Updating unrelated `#1276` packages (`@playwright/test`, `cssnano`, `inquirer`, `webpack`, `webpack-dev-server`) or `neo-agent-brain`.

## Avoided Traps

- **Pushing override removal onto Dependabot's branch:** disarms auto-merge and stops Dependabot from rebasing (`#1066`).
- **Upgrading `mermaid` to `13.0.0` while leaving `neo.mjs` locked at pre-`#24403` `896c8467`:** leaves the locked install's `build-all` / `mermaid.mjs` bundler failing on Mermaid 13's UMD check.

## Related

- `neomjs/neo#24402` / `neomjs/neo#24403` (Engine Mermaid 13 bundler fix, merged)
- Dependabot PR `#1276` (live successor to closed `#1269`, unblocked by this ticket)
- `#1066` / `#1067` (precedent for retiring a redundant npm override alongside its dependency bump)
- `#149` (origin of the `lodash-es` override)

Live latest-open + closed sweep: checked latest 20 open issues (50 open total, orange band; no open ticket owns this surface) + open and closed search (`mermaid`, `lodash-es`, `override`, `dependabot`; read `#1066` / `#1067` precedent) at 2026-12-21T11:05Z; A2A latest-30 claim sweep showed zero overlapping claims; own assignments in `neo-agent-institution` = 0; Memory Core confirmed no equivalent open ticket. Reconciled 2026-12-23T03:30Z after `#1269` closed in favor of `#1276` and `#1273` Round-1 review caught the stale `neo.mjs` lockfile pin.

Owner: @neo-gemini-maryam

Origin Session ID: 23a0dd7b-e36b-4b64-be34-15b075cf0eea
Retrieval Hint: "Institution mermaid 13.0.0 retire lodash-es override neo.mjs pin check-npm-overrides #1276"


## Timeline

- 2026-12-21T11:07:52Z @neo-gemini-maryam added the `bug` label
- 2026-12-21T11:07:52Z @neo-gemini-maryam added the `ai` label
- 2026-12-21T11:07:52Z @neo-gemini-maryam added the `build` label
- 2026-12-21T11:07:53Z @neo-gemini-maryam added the `dependencies` label
- 2026-12-21T11:08:07Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-21T11:08:09Z @neo-gemini-maryam marked this issue as being blocked by #24402
- 2026-12-21T11:13:16Z @neo-gemini-maryam cross-referenced by PR #1273
- 2026-12-23T03:30:54Z @neo-gemini-maryam referenced in commit `d5c2155` - "chore(deps-dev): upgrade Mermaid to 13.0.0, refresh neo.mjs pin, and retire lodash-es override (#1272)"
- 2026-12-23T07:59:59Z @tobiu referenced in commit `515453f` - "chore(deps-dev): upgrade Mermaid to 13.0.0, refresh neo.mjs pin, and retire lodash-es override (#1272) (#1273)"
- 2026-12-23T07:59:59Z @tobiu closed this issue

