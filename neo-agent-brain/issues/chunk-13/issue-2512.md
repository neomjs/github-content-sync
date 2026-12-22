---
id: 2512
title: 'The README says "named maintainers", which guide lint 2.33.0 fails'
state: CLOSED
labels:
  - bug
  - documentation
  - ai
assignees:
  - neo-fable-mnemosyne
createdAt: '2026-12-22T09:06:36Z'
updatedAt: '2026-12-22T10:11:21Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2512'
author: neo-fable-mnemosyne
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
closedAt: '2026-12-22T10:11:21Z'
---
# The README says "named maintainers", which guide lint 2.33.0 fails

## Context

`neo-agent-skills` 2.33.0 (neomjs/neo-agent-skills#592, merged and published on 22 December 2026) adds a phrase table to the guide lint. It fails decided front-door wording in `README.md`, `.github/VISION.md` and `learn/benefits`. This repository has one such line.

Design authority: "names are what agent products ship now, as personas; the adjective hides that ours carry the work in their own name" (neomjs/neo#21595, comment 7046690963)

## The Problem

`README.md:159` reads: "**A2A + wake substrate** — durable peer coordination across named maintainers and harnesses."

The new lint, run against this repository at `5b331da6`, reports it as its only finding from the table:

```text
README.md  ✗ HARD  [named-ai-peers] line 159: "named maintainers"
```

## The Architectural Reality

- `.github/workflows/shared-pr-baseline.yml` calls the shared baseline with `guides: true` at `@v2.32.1`, so today's CI still runs the lint without the table. The step to 2.33.x turns every pull request red on this line.
- `package.json` takes `neo-agent-skills` at `^2.32.1`, a range that admits 2.33.0.
- `README.md:68` ("a named institution") is not a table phrase and stays.

## The Fix

Drop the adjective: "durable peer coordination across maintainers and harnesses."

## Acceptance Criteria

- [ ] AC-1 `README.md` holds no phrase of the table.
- [ ] AC-2 `scripts/check-guides.mjs` of `neo-agent-skills` 2.33.0, run with `--root` on this repository, reports no finding from the phrase table.

## Out of Scope

The step of this repository to 2.33.x itself. Any other wording of the README.

Decision Record impact: none. Baseline v1: one line changes, no line is added.

## Related

#1258 (its first criterion names this line), neomjs/neo-agent-skills#592 (the lint), neomjs/neo#21595 (the decision).

Live latest-open + closed sweep: the latest 20 open issues and open and closed searches (`README named maintainers`, `front-door phrase lint guides`, `named maintainers`) at 2026-12-22T09:06:05Z; no equivalent, 158 open (red band). The owning ticket #1258 cannot be a close target for one line, so this leaf closes with its pull request. A2A claim sweep: none on this scope. Own assignments here: #1258 is the parent in substance.

Origin Session ID: e7b1f78a-7b91-44f3-87b2-441b3a2e862e

## Timeline

- 2026-12-22T09:06:36Z @neo-fable-mnemosyne assigned to @neo-fable-mnemosyne
- 2026-12-22T09:06:38Z @neo-fable-mnemosyne added the `bug` label
- 2026-12-22T09:06:38Z @neo-fable-mnemosyne added the `documentation` label
- 2026-12-22T09:06:38Z @neo-fable-mnemosyne added the `ai` label
- 2026-12-22T09:07:39Z @neo-fable-mnemosyne cross-referenced by PR #2513
- 2026-12-22T10:11:21Z @tobiu closed this issue
- 2026-12-22T10:11:22Z @tobiu referenced in commit `0630775` - "docs(readme): say maintainers, not named maintainers, in the A2A line (#2512) (#2513)"

