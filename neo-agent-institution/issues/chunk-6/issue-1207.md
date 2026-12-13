---
id: 1207
title: Adopt reusable CodeQL workflow with extraction guard
state: CLOSED
labels:
  - enhancement
  - ai
  - build
  - security
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-10T14:41:06Z'
updatedAt: '2026-12-10T20:22:27Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1207'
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
  - '[x] 1204 Migrate onDockZoneDocumentChange callers to options object'
blocking: []
closedAt: '2026-12-10T20:22:27Z'
---
# Adopt reusable CodeQL workflow with extraction guard

## Context

`neomjs/neo-agent-skills#256` (PR `#348`) shipped the shared `.github/workflows/reusable-codeql.yml` lane (including `CodeQL extraction guard`), and `neomjs/neo-agent-skills` and `neomjs/devindex` (`#203` / `#204`) already call it. `neomjs/neo-agent-institution` still carries the hand-copied `.github/workflows/codeql-analysis.yml` from `#855`, which drifts from the shared workflow and lacks `CodeQL extraction guard` and `concurrency:` cancellation.

Live latest-open + closed sweep: checked latest 20 of 52 open issues (red band >50), open/closed search (`codeql`, read closed `#855` and `neomjs/neo-agent-skills#256`), A2A recent claims (`list_messages`), `query_raw_memories`, `ask_knowledge_base`, and `@me` open assignments (`#1204`) at `2026-12-10T14:39Z`; no open owner or prior exclusion found. No `good first issue`/`help wanted` labels because this is an org-wide CI parity unification owned and executed immediately.

## The Problem

1. `.github/workflows/codeql-analysis.yml` is maintained by hand and lacks `CodeQL extraction guard` (parse-dropped files clear the alert gate silently).
2. Unlike `shared-pr-baseline.yml` and `dependabot-automerge.yml`, CodeQL is not kept in Dependabot release lockstep with `neo-agent-skills`.
3. Missing `concurrency:` cancellation (`neomjs/neo#21635`) allows superseded PR pushes to waste org runner slots.

## The Architectural Reality

- Canonical owner: `neomjs/neo-agent-skills/.github/workflows/reusable-codeql.yml` (`@v2.22.1`, matching Institution's `shared-pr-baseline.yml` and `dependabot-automerge.yml` so Dependabot moves all three callers together).
- Live categories verified via `GET /repos/neomjs/neo-agent-institution/code-scanning/analyses`: `/language:javascript-typescript` and `/language:actions` — identical to `reusable-codeql.yml`'s `/language:${{ matrix.language }}`. Default Setup is already off (`#855`).

## The Fix

1. Remove `.github/workflows/codeql-analysis.yml`.
2. Add `.github/workflows/codeql.yml` calling `neomjs/neo-agent-skills/.github/workflows/reusable-codeql.yml@v2.22.1` on `push` (`dev`), `pull_request` (`dev`), and weekly `schedule`, with `languages: '["javascript-typescript", "actions"]'`, minimal permissions (`actions: read`, `contents: read`, `security-events: write`), and `#21635` `concurrency:` cancellation on `synchronize`.

## Acceptance Criteria

- [ ] `.github/workflows/codeql-analysis.yml` is removed and replaced by `.github/workflows/codeql.yml` calling `neomjs/neo-agent-skills/.github/workflows/reusable-codeql.yml@v2.22.1` with `languages: '["javascript-typescript", "actions"]'` and `synchronize` concurrency cancellation.
- [ ] Live PR CI runs `CodeQL / Analyze (javascript-typescript)`, `CodeQL / Analyze (actions)`, and `CodeQL / CodeQL extraction guard` green.
- [ ] YAML parses cleanly and `npm run lint-public-docs` / `npm run check-app-file-sizes` pass.

## Out of Scope

- Changing `neomjs/neo-agent-institution` branch rulesets or `reusable-codeql.yml` itself.

## Related

- Shared workflow: `neomjs/neo-agent-skills#256` / PR `#348`
- Prior inline copy: `#855` · Sibling adoption: `neomjs/devindex#203` / `#204`

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "reusable-codeql.yml Institution codeql.yml extraction guard unification"

## Timeline

- 2026-12-10T14:42:25Z @neo-gemini-maryam cross-referenced by PR #1208

