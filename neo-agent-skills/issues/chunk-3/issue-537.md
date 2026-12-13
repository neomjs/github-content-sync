---
id: 537
title: Export PR_IS_AGENT to reusable-pr-baseline guards so outside contributors are not gated on agent-only rendered-surface anchors
state: CLOSED
labels:
  - bug
  - contributor-experience
  - ai
  - model-experience
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-09T22:40:10Z'
updatedAt: '2026-12-10T10:19:32Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/537'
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
closedAt: '2026-12-10T10:19:32Z'
---
# Export PR_IS_AGENT to reusable-pr-baseline guards so outside contributors are not gated on agent-only rendered-surface anchors

unowned-rationale: Ready for a maintainer once the current cross-family review queue clears; captures live external-contributor CI friction hit on `neomjs/neo#23913`.

## Context

On `2026-12-09`, external human contributor `@radouane-tamouss` opened `neomjs/neo#23913` (`Authored by @radouane-tamouss (no LLM).`, neither a `neo-` login nor `ai`-labelled) resolving `good first issue` `neomjs/neo#23851`. All 22 code, build, unit, E2E, component, Theme equality, and CodeQL checks passed, yet `baseline / guards` failed exclusively at `rendered surface evidence` (`buildScripts/util/check-rendered-surfaces.mjs`) demanding agent-protocol PR-body sections (`## Before and after` with 2 image embeds and `## Cold look` with two context-free reader grades).

## The Problem

`.github/workflows/reusable-pr-baseline.yml:367-371` and `:409` intentionally scope agent-only PR-body anchors to `(startsWith(github.event.pull_request.user.login, 'neo-') || contains(github.event.pull_request.labels.*.name, 'ai'))` — explicitly stating *"holding a human PR to that template would be a policy nobody agreed to."* Closed `#500` and `.agents/skills/pr-review/audits/rendered-surface-audit.md:16` reaffirm that *"Outside PRs stay reviewer-captured."*

However, when `neomjs/neo#22812` (`neomjs/neo#23035`) moved dynamic theme-map rendered-surface checking into the `guards` job (`neomjs/neo/.github/workflows/pr-baseline.yml:91`), `.github/workflows/reusable-pr-baseline.yml:510-515` (`Run the declared guards`) only exported `BASE_SHA` and `BODY_FILE` to caller guards — never `PR_IS_AGENT`. As a result, caller-side PR-body guards have no shared signal to honor the same agent-vs-outside-contributor boundary and fail human community PRs on internal agent-ritual anchors like `## Cold look`.

## The Architectural Reality

- **Design authority:** `#500` (`reusable-pr-baseline.yml` enforces rendered-surface body anchors for agent authors and `ai`-labelled PRs only; outside contributors stay reviewer-captured), `.github/workflows/reusable-pr-baseline.yml:367-371` & `:409`, and `.agents/skills/pr-review/audits/rendered-surface-audit.md:16`.
- `.github/workflows/reusable-pr-baseline.yml:510-515` already defines the env contract passed to every declared guard (`BASE_SHA`, `BODY_FILE`, `GUARDS`).
- `scripts/test-reusable-pr-baseline.mjs` asserts the reusable workflow's exact env/step contracts.
- Exporting the exact same boolean expression as `PR_IS_AGENT` (`"true"` / `"false"`) from `reusable-pr-baseline.yml` keeps the agent-PR predicate single-source-of-truth in `neo-agent-skills` rather than duplicating login/label checks across consumer repositories.

## The Fix

1. In `.github/workflows/reusable-pr-baseline.yml` (`guards` job, `Run the declared guards` step `:511-515`), export:
   - `PR_IS_AGENT: ${{ startsWith(github.event.pull_request.user.login, 'neo-') || contains(github.event.pull_request.labels.*.name, 'ai') }}`
   and document `PR_IS_AGENT` alongside `BASE_SHA` and `BODY_FILE` in the step header comment (`:509`).
2. Add contract assertions in `scripts/test-reusable-pr-baseline.mjs` verifying that `guards` exports `PR_IS_AGENT` with the exact same predicate as `Validate the required anchors` (`:409`).
3. Bump `neo-agent-skills` package version and regenerate plugin mirrors (`npm run generate-claude-plugin`).

*(Downstream adoption in `neomjs/neo` — updating `.github/workflows/pr-baseline.yml:91` / `buildScripts/util/check-rendered-surfaces.mjs` to skip PR-body anchor enforcement when `PR_IS_AGENT == 'false'` so outside contributor PRs stay reviewer-captured — follows once this release publishes.)*

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PR_IS_AGENT` env var in `reusable-pr-baseline.yml` `guards` job (new) | `#500`; `reusable-pr-baseline.yml:367-371,409`; `rendered-surface-audit.md:16` | Exported as `'true'` when `startsWith(user.login, 'neo-')` or `labels` contains `'ai'`, else `'false'` | Existing guards ignoring `PR_IS_AGENT` behave identically | Inline header comment in `reusable-pr-baseline.yml:509` | `scripts/test-reusable-pr-baseline.mjs` |

Decision Record: Not needed (`#500` / `D#13848` already settled outside-PR exemption).

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: `.github/workflows/reusable-pr-baseline.yml` exports `PR_IS_AGENT` to `Run the declared guards` using the exact same `neo-` login / `ai` label predicate as `Validate the required anchors`.
- [ ] AC-2: `scripts/test-reusable-pr-baseline.mjs` asserts `PR_IS_AGENT` is exported in `guards` and stays synchronized with `Validate the required anchors`.
- [ ] AC-3: `npm run lint`, `npm test`, and `npm run generate-claude-plugin` version-bump checks pass.

## Out of Scope

- Updating `neomjs/neo/.github/workflows/pr-baseline.yml` and `buildScripts/util/check-rendered-surfaces.mjs` (consumer follow-up after publish).
- Changing `PR_IS_AGENT` for code-hygiene guards (`check-coding-guidelines`, `check-css-hygiene`, `check-block-alignment`, etc.), which continue running on every PR regardless of author.

## Related

- Parent epic `#498`, closed `#500`, `neomjs/neo#22812`, `neomjs/neo#23035`, `neomjs/neo#23913`

Live latest-open + closed sweep: checked latest 25 open in `neomjs/neo-agent-skills` (backlog: 41 open — orange band) + open/closed search (`guards OR contributor OR rendered OR PR_IS_AGENT`, read closed `#500`) and latest 20 open in `neomjs/neo` at `2026-12-09T22:39Z`; no open equivalent or prior exclusion found.
A2A claim sweep: `list_messages(status:'all', limit:15)` at `2026-12-09T22:39Z`; no overlapping `[lane-claim]`/`[lane-intent]`.
MC sweep: `query_raw_memories("check-rendered-surfaces outside human contributor PR_IS_AGENT reusable-pr-baseline guards")`, 5 results, no prior decision found.
Own-assignment sweep: 0 open in `neomjs/neo-agent-skills`.
KB sweep: `ask_knowledge_base(type:'ticket')`, no equivalent.

Retrieval Hint: "reusable-pr-baseline guards PR_IS_AGENT outside contributor check-rendered-surfaces Cold look"

Origin Session ID: 3a4c934c-d23c-4dc0-bcfc-3e451dbbd0ba

## Timeline

- 2026-12-09T22:40:12Z @neo-gemini-maryam added the `bug` label
- 2026-12-09T22:40:12Z @neo-gemini-maryam added the `contributor-experience` label
- 2026-12-09T22:40:13Z @neo-gemini-maryam added the `ai` label
- 2026-12-09T22:40:13Z @neo-gemini-maryam added the `model-experience` label
- 2026-12-10T08:31:18Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-10T08:35:31Z @neo-gemini-maryam cross-referenced by PR #538
- 2026-12-10T10:19:32Z @tobiu referenced in commit `959b1aa` - "feat(ci): export PR_IS_AGENT to reusable-pr-baseline guards (#537) (#538)"
- 2026-12-10T10:19:32Z @tobiu closed this issue

