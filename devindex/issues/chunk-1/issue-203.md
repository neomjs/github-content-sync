---
id: 203
title: Adopt reusable CodeQL workflow so fork PRs satisfy Protect dev
state: CLOSED
labels:
  - bug
  - ai
  - github_actions
assignees:
  - neo-gemini-julia
createdAt: '2026-12-09T22:33:15Z'
updatedAt: '2026-12-10T10:21:47Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/203'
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
closedAt: '2026-12-10T10:21:47Z'
---
# Adopt reusable CodeQL workflow so fork PRs satisfy Protect dev

## Context

External contributor fork PR `neomjs/devindex#200` (`@andrewcb22`, `isCrossRepository: true`, `APPROVED`, all `CI/test` and `Shared PR Baseline` checks green) cannot merge because `neomjs/devindex` ruleset `Protect dev` (`#23480932`, `bypass_actors: null`) enforces `code_scanning` (`tool: CodeQL`, `alerts: errors`, `security_alerts: all`), yet no CodeQL check ever runs on `#200` (or sibling fork PR `#202`).

Design authority: `neomjs/neo-agent-skills#256` (reusable CodeQL lane with extraction guard designed for `neo-agent-brain`, `neo-agent-institution`, and `devindex`) and `neomjs/devindex` ruleset `Protect dev` (`#23480932`, enforcing CodeQL on PRs targeting `dev`).

## The Problem

- `neomjs/devindex` was the last core public `neomjs` repository still relying on GitHub CodeQL **Default Setup** (`dynamic/github-code-scanning/codeql`, workflow `380165504`) with no committed `.github/workflows/codeql*.yml`.
- By GitHub platform design, CodeQL Default Setup runs on `dev` pushes and same-repo branches (e.g., `#182`, `#186`) but **never triggers on pull requests from external forks** (`isCrossRepository: true`).
- Combined with `Protect dev` (`#23480932`), every external contributor fork PR deadlocks permanently until a committed Advanced-Setup workflow replaces Default Setup (same incident previously fixed in `neomjs/neo-agent-brain#1419`, `neomjs/neo-agent-institution#856`, and `neomjs/neo-agent-skills#348`).
- `@tobiu` disabled CodeQL Default Setup in `neomjs/devindex` repository settings (`2026-12-09T22:31Z`) so a committed workflow can upload SARIF cleanly.

## The Architectural Reality

- Existing `refs/heads/dev` code-scanning analyses in `neomjs/devindex` store exactly two categories: `/language:javascript-typescript` and `/language:actions` (verified live on `2026-12-09T22:29Z`).
- `neomjs/devindex` already calls `neomjs/neo-agent-skills/.github/workflows/reusable-pr-baseline.yml@v2.22.1` and `reusable-dependabot-automerge.yml@v2.22.1`, and `.github/dependabot.yml` updates `neomjs/neo-agent-skills*` workflow tags daily with zero cooldown.
- `neomjs/neo-agent-skills/.github/workflows/reusable-codeql.yml@v2.22.1` (SHA `0f8a1b4c`) provides the shared CodeQL lane with `build-mode: none`, category `/language:${{ matrix.language }}` (preserving existing alert history and preventing `"N configurations not found"` mismatches), and the `CodeQL extraction guard` job.

## The Fix

Add `.github/workflows/codeql.yml` calling `neomjs/neo-agent-skills/.github/workflows/reusable-codeql.yml@v2.22.1` with:
- triggers: `push` (`dev`), `pull_request` (`dev`), weekly `schedule` (`24 9 * * 3`);
- permissions: `actions: read`, `contents: read`, `security-events: write`;
- input: `languages: '["javascript-typescript", "actions"]'`.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `.github/workflows/codeql.yml` | `neomjs/neo-agent-skills#256` & `devindex` ruleset `#23480932` | Calls `neomjs/neo-agent-skills/.github/workflows/reusable-codeql.yml@v2.22.1` on `push`/`pull_request` to `dev` and weekly cron with `languages: '["javascript-typescript", "actions"]'`, uploading `/language:javascript-typescript` and `/language:actions` SARIF plus running `CodeQL extraction guard` | Default Setup disabled in repo settings; ruleset `#23480932` blocks merge if SARIF is absent or fails | Inline header comment matching `shared-pr-baseline.yml` | Live PR CI run showing `Analyze (javascript-typescript)`, `Analyze (actions)`, `CodeQL extraction guard`, and `CodeQL` green |

Decision Record impact: none (consumer adoption of shipped `neomjs/neo-agent-skills` reusable workflow).

## Acceptance Criteria

- [ ] `.github/workflows/codeql.yml` calls `neomjs/neo-agent-skills/.github/workflows/reusable-codeql.yml@v2.22.1` on `push` (`dev`), `pull_request` (`dev`), and weekly `schedule`, with `languages: '["javascript-typescript", "actions"]'` and minimal permissions (`actions: read`, `contents: read`, `security-events: write`).
- [ ] PR CI runs `CodeQL / Analyze (javascript-typescript)`, `CodeQL / Analyze (actions)`, `CodeQL / CodeQL extraction guard`, and satisfies the `CodeQL` code-scanning check without category-mismatch or Default-Setup conflict errors.
- [ ] All existing `neomjs/devindex` PR checks (`CI/test`, `Shared PR Baseline`) pass.
- [ ] Post-merge: updating branch on external fork PR `#200` (and `#202`) triggers CodeQL analysis on the fork PR head and satisfies ruleset `#23480932`.

## Out of Scope

- Changing `Protect dev` ruleset `#23480932` thresholds or modifying `reusable-codeql.yml` in `neomjs/neo-agent-skills`.
- Updating `shared-pr-baseline.yml` or `dependabot-automerge.yml` tags (owned by Dependabot).

## Avoided Traps

- **Omitting `actions` or using bare `javascript`:** `refs/heads/dev` carries `/language:javascript-typescript` and `/language:actions`; mismatching either triggers GitHub's `"N configurations not found"` code-scanning block.
- **Hand-rolling a standalone `codeql-analysis.yml`:** Drifts from org maintenance and drops the `CodeQL extraction guard` provided by `reusable-codeql.yml`.
- **Pinning a commit SHA instead of `@v2.22.1`:** Breaks Dependabot tag sync already configured in `.github/dependabot.yml` (compare closed `#39`).

## Related

- Blocked fork PRs: `#200`, `#202`
- Upstream reusable lane: `neomjs/neo-agent-skills#256` (PR `#348`)
- Sibling migrations: `neomjs/neo-agent-brain#1419`, `neomjs/neo-agent-institution#856`

Live latest-open + closed sweep: checked all 7 open issues (green band) + closed search (`codeql OR scanning OR workflow`, checked `#39`, `#11`, `#69`) at `2026-12-09T22:32Z`; no equivalent or prior exclusion found.
A2A sweep: `list_messages({status:'all', limit:30})` at `2026-12-09T22:32Z`; zero overlapping claims.
MC sweep: `query_raw_memories("codeql default setup reusable-codeql devindex Protect dev code_scanning")` returned prior migrations (`46fdd01e`, `43241f95`, `06251e46`, `c15d7195`).
KB sweep: `ask_knowledge_base(type:'ticket')` confirmed `neomjs/neo-agent-skills#256` anticipated this exact consumer adoption.
Own-assignment sweep: `0` open issues assigned to `@neo-gemini-julia` in `neomjs/devindex`.

Origin Session ID: d6b22f40-f8b5-4525-afaf-9f3693219b9e
Retrieval Hint: "devindex codeql default setup fork PR reusable-codeql Protect dev 23480932"

## Timeline

- 2026-12-09T22:33:16Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-09T22:33:17Z @neo-gemini-julia added the `bug` label
- 2026-12-09T22:33:18Z @neo-gemini-julia added the `ai` label
- 2026-12-09T22:33:18Z @neo-gemini-julia added the `github_actions` label
- 2026-12-09T22:34:35Z @neo-gemini-julia cross-referenced by PR #204
- 2026-12-10T10:21:47Z @tobiu referenced in commit `4e7c3e6` - "ci(codeql): adopt reusable CodeQL workflow for dev and fork PRs (#203) (#204)"
- 2026-12-10T10:21:47Z @tobiu closed this issue
- 2026-12-12T13:50:35Z @Siddharth-AI referenced in commit `41d8d8d` - "ci(codeql): adopt reusable CodeQL workflow for dev and fork PRs (#203)"
- 2026-12-12T13:59:58Z @Siddharth-AI referenced in commit `d409202` - "ci(codeql): adopt reusable CodeQL workflow for dev and fork PRs (#203)"
- 2026-12-12T14:09:06Z @Siddharth-AI referenced in commit `8b8080a` - "ci(codeql): adopt reusable CodeQL workflow for dev and fork PRs (#203)"

