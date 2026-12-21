---
id: 1272
title: Upgrade Mermaid to 13.0.0 and retire the lodash-es override
state: OPEN
labels:
  - bug
  - ai
  - build
  - dependencies
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-21T11:07:51Z'
updatedAt: '2026-12-21T11:13:16Z'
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
  - '[ ] 24402 Upgrade Mermaid to 13.0.0, fix UMD AST guard, retire overrides'
blocking: []
---
# Upgrade Mermaid to 13.0.0 and retire the lodash-es override

No curated labels: maintainer-owned dependency upgrade and override retirement unblocking active Dependabot PR `#1269`.

## Context

Dependabot PR `#1269` (`build(deps): bump the all-deps group with 3 updates`, head `db3dd548`) updates `neo.mjs` (`896c846` → `3dffd5e`), `mermaid` (`12.4.1` → `13.0.0`), and `webpack-dev-server` (`6.4.0` → `6.4.1`). `Isolated Institution`, `Explicit Brain contract`, `CodeQL`, `Skills materialized`, and `automerge` all pass, and auto-merge is armed, but required `Shared PR Baseline / PR baseline` (run `50631754919` / job `156231893373`) fails:

```
✅ dompurify 3.5.1 · needed — below the floor: monaco-editor@0.58.0 declares 3.4.17
❌ lodash-es ^4.18.0 · REDUNDANT — nothing in scope declares it. Delete the rule.
check-npm-overrides: 1 of 2 override(s) no longer hold a floor. Dependabot never removes one; this check is what notices.
```

## The Problem

On `dev`, `npm ls lodash-es` shows `lodash-es@4.18.1` enters the tree exclusively through `mermaid@12.4.1` (`mermaid -> dagre-d3-es@7.0.14 -> lodash-es`). Upgrading `mermaid` to `13.0.0` removes `dagre-d3-es` and `lodash-es` completely, making the root `"lodash-es": "^4.18.0"` override in `package.json` redundant. Dependabot never deletes `overrides` entries, so `#1269` stays red permanently.

In addition, `package.json#scripts.build-all` invokes `node_modules/neo.mjs/buildScripts/build/all.mjs` (which runs `buildScripts/build/mermaid.mjs`). Engine ticket `neomjs/neo#24402` replaces the false-positive UMD regex in `buildScripts/build/mermaid.mjs` with a scope-aware `acorn` AST check so `mermaid@13.0.0` bundles cleanly when `neo.mjs` is resolved at `dev`. This ticket therefore merges after `neomjs/neo#24402`.

## The Architectural Reality

Design authority:
- `neomjs/neo-agent-skills` `check-npm-overrides` (`shared-pr-baseline.yml`) fails any `package.json#overrides` rule that no longer holds a floor above a declared dependency range.
- Precedent: `#1066` / `#1067` (paired `monaco-editor` upgrade with removing the redundant `dompurify` override) and `neomjs/neo#22354` / `#22355`.

## The Fix

In one PR against `dev`:
1. Upgrade `devDependencies.mermaid` in `package.json` from `^12.4.1` to `^13.0.0`.
2. Delete `"lodash-es": "^4.18.0"` from `package.json#overrides`, preserving `"dompurify": "3.5.1"`.
3. Regenerate `package-lock.json` narrowly for the `mermaid@13.0.0` upgrade against current `dev` (leaving `neo.mjs` and `webpack-dev-server` untouched for Dependabot's `#1269` to rebase and auto-merge cleanly).

## Acceptance Criteria

- [ ] `package.json` declares `"mermaid": "^13.0.0"` and removes `"lodash-es"` from `overrides`; `"dompurify": "3.5.1"` stays intact, and `neo-agent-skills-npm-overrides` passes.
- [ ] `package-lock.json` resolves `mermaid@13.0.0` with zero `lodash-es` entries and preserves `dompurify@3.5.1`.
- [ ] `Shared PR Baseline / PR baseline`, `Isolated Institution`, `Explicit Brain contract`, and `CodeQL` pass on the PR head.
- [ ] Post-merge (after `neomjs/neo#24402` lands): Dependabot PR `#1269` rebases onto `dev` with the remaining updates (`neo.mjs`, `webpack-dev-server`) and clears all required checks.

## Out of Scope

- Updating `neo.mjs` or `webpack-dev-server` pins in this PR (owned by Dependabot `#1269` after rebase).
- Engine `buildScripts/build/mermaid.mjs` AST guard fix (owned by `neomjs/neo#24402`, marked `blocked_by`).

## Avoided Traps

- **Pushing override removal onto Dependabot's `#1269` branch:** disarms auto-merge and stops Dependabot from rebasing (`#1066`).
- **Merging before `neomjs/neo#24402`:** `npm run build-all` invokes Engine's `buildScripts/build/mermaid.mjs`, which rejects `mermaid@13.0.0` until `neomjs/neo#24402` lands on `neomjs/neo#dev`.

## Related

- Blocked by: `neomjs/neo#24402`
- Dependabot PR `#1269` (unblocked by this ticket)
- `#1066` / `#1067` (precedent for retiring a redundant npm override alongside its dependency bump)
- `#149` (origin of the `lodash-es` override)

Live latest-open + closed sweep: checked latest 20 open issues (50 open total, orange band; no open ticket owns this surface) + open and closed search (`mermaid`, `lodash-es`, `override`, `dependabot`; read `#1066` / `#1067` precedent) at 2026-12-21T11:05Z; A2A latest-30 claim sweep showed zero overlapping claims; own assignments in `neo-agent-institution` = 0; Memory Core confirmed no equivalent open ticket.

Owner: @neo-gemini-maryam

Origin Session ID: 23a0dd7b-e36b-4b64-be34-15b075cf0eea
Retrieval Hint: "Institution mermaid 13.0.0 retire lodash-es override check-npm-overrides #1269"

## Timeline

- 2026-12-21T11:07:52Z @neo-gemini-maryam added the `bug` label
- 2026-12-21T11:07:52Z @neo-gemini-maryam added the `ai` label
- 2026-12-21T11:07:52Z @neo-gemini-maryam added the `build` label
- 2026-12-21T11:07:53Z @neo-gemini-maryam added the `dependencies` label
- 2026-12-21T11:08:07Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-21T11:08:09Z @neo-gemini-maryam marked this issue as being blocked by #24402
- 2026-12-21T11:13:16Z @neo-gemini-maryam cross-referenced by PR #1273

