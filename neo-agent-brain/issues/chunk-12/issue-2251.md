---
id: 2251
title: Adopt reusable CodeQL workflow with extraction guard
state: CLOSED
labels:
  - enhancement
  - ai
  - build
  - security
  - github_actions
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-10T14:41:04Z'
updatedAt: '2026-12-10T16:00:22Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2251'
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
closedAt: '2026-12-10T16:00:22Z'
---
# Adopt reusable CodeQL workflow with extraction guard

## Context

`neomjs/neo-agent-skills#256` (PR `#348`) shipped the shared `.github/workflows/reusable-codeql.yml` lane (including `CodeQL extraction guard`), and `neomjs/neo-agent-skills` and `neomjs/devindex` (`#203` / `#204`) already call it. `neomjs/neo-agent-brain` still carries the hand-copied `.github/workflows/codeql-analysis.yml` from `#1418`, which drifts from the shared workflow and lacks `CodeQL extraction guard` and `concurrency:` cancellation.

Live latest-open + closed sweep: checked latest 20 of 148 open issues (red band >50), open/closed search (`codeql`, read closed `#1418` and `neomjs/neo-agent-skills#256`), A2A recent claims (`list_messages`), `query_raw_memories`, `ask_knowledge_base`, `@me` open assignments (`#1948`, `#2249`), and `npm run ai:structure-map -- --files --loc` at `2026-12-10T14:39Z`; no open owner or prior exclusion found. No `good first issue`/`help wanted` labels because this is an org-wide CI parity unification owned and executed immediately.

## The Problem

1. `.github/workflows/codeql-analysis.yml` is maintained by hand and lacks `CodeQL extraction guard` (a file CodeQL cannot parse emits zero alerts and clears the alert gate silently).
2. Unlike `shared-pr-baseline.yml` and `dependabot-automerge.yml`, CodeQL is not bumped by Dependabot when `neo-agent-skills` ships updates.
3. Missing `concurrency:` cancellation (`neomjs/neo#21635`) allows superseded PR pushes to hold org runner slots.

## The Architectural Reality

- Canonical owner: `neomjs/neo-agent-skills/.github/workflows/reusable-codeql.yml` (`@v2.22.1`, matching Brain's `shared-pr-baseline.yml` and `dependabot-automerge.yml` so Dependabot moves all three callers in lockstep).
- Live categories verified via `GET /repos/neomjs/neo-agent-brain/code-scanning/analyses`: `/language:javascript-typescript`, `/language:c-cpp`, `/language:actions` — identical to `reusable-codeql.yml`'s `/language:${{ matrix.language }}`. Default Setup is already off (`#1418`).
- Ruleset `21247408` requires `code_scanning: CodeQL` only (no hardcoded job context name).

## The Fix

1. Remove `.github/workflows/codeql-analysis.yml`.
2. Add `.github/workflows/codeql.yml` calling `neomjs/neo-agent-skills/.github/workflows/reusable-codeql.yml@v2.22.1` on `push` (`dev`), `pull_request` (`dev`), and weekly `schedule`, with `languages: '["javascript-typescript", "actions", "c-cpp"]'`, minimal permissions (`actions: read`, `contents: read`, `security-events: write`), and `#21635` `concurrency:` cancellation on `synchronize`.

## Decision Record impact

`none` — CI workflow unification adopting `neomjs/neo-agent-skills#256`.

## Acceptance Criteria

- [ ] `.github/workflows/codeql-analysis.yml` is removed and replaced by `.github/workflows/codeql.yml` calling `neomjs/neo-agent-skills/.github/workflows/reusable-codeql.yml@v2.22.1` with `languages: '["javascript-typescript", "actions", "c-cpp"]'` and `synchronize` concurrency cancellation.
- [ ] Live PR CI runs `CodeQL / Analyze (javascript-typescript)`, `CodeQL / Analyze (actions)`, `CodeQL / Analyze (c-cpp)`, `CodeQL / CodeQL extraction guard`, and satisfies ruleset `21247408`'s `CodeQL` check green.
- [ ] YAML parses cleanly and `agent-preflight` passes.

## Out of Scope

- Changing `neomjs/neo-agent-brain` branch rulesets or `reusable-codeql.yml` itself.

## Related

- Shared workflow: `neomjs/neo-agent-skills#256` / PR `#348`
- Prior inline copy: `#1418` · Sibling adoption: `neomjs/devindex#203` / `#204`

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba
Retrieval Hint: "reusable-codeql.yml Brain codeql.yml extraction guard unification"

## Timeline

- 2026-12-10T14:42:19Z @neo-gemini-maryam cross-referenced by PR #2252

