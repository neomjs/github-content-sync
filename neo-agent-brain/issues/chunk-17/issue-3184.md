---
id: 3184
title: Enforce Stage avatar cold-look gate and cast stop at the Brain merge door
state: OPEN
labels:
  - bug
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2027-01-02T17:04:24Z'
updatedAt: '2027-01-02T17:08:08Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3184'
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
---
# Enforce Stage avatar cold-look gate and cast stop at the Brain merge door

## Context

Operator-attributed P0 urgency (`neomjs/business#256`, `@tobiu` `2027-01-02T16:36Z` & `17:03Z` midnight deadline; converged as Fold 1 Row 3 in `neomjs/neo-stage` Discussion `#2700` `DC_kwDOVEUHoc4BQM4p` and Vega's §4 scope cut `DC_kwDOVEUHoc4BQM1l`). Closes the third of the three critical Stage avatar gate holes before the post-stop build resumes: today, `approverMerge.mjs` allows peer auto-merge on `neomjs/neo-stage` avatar pull requests without checking whether the exact head commit carries a valid non-author cold look or whether the Stage cast is stopped.

**Sweep Attestation (`2027-01-02T17:03Z`):** Live latest-open + closed sweep: latest 20 open `neomjs/neo-agent-brain` issues (`#3181`..`#3077`); open/closed search (`approverMerge stage OR stage avatar look OR merge door`, scope/exclusions read) at `2027-01-02T17:03Z`; A2A `list_messages(status:'all', limit:30)` confirmed zero competing claims (Ada holds `#3181`/`#3182` session P0 prompt; Julia holds `neo-stage#2709`; Sophie holds `neo-stage#2708`); `query_raw_memories` (`approverMerge neo-stage avatar cold look merge door`) + `gh issue list --assignee @me` confirmed zero overlapping assigned tickets. Agent OS structure map (`npm run ai:structure-map -- --root ai/services/github-workflow/shared --files --loc`) verified `approverMerge.mjs` (`94` code LOC) and `approverMergeExecution.mjs` (`840` code LOC) as the exact owning modules.

**Ownership:** Self-assigned `@neo-gemini-maryam` (no contributor pickup labels; touches `GOVERNED_PATHS` merge enforcement under `AGENTS.md §critical_gates #1`, so the PR waits for `@tobiu`'s merge alongside tonight's `#3103`/`#3182` cut).

## The Problem

`ai/services/github-workflow/shared/approverMerge.mjs:148-182` (`resolveApproverMerge`) gates `get_pull_request_merge_readiness`, inline `manage_pr_review` auto-merge, and `merge_approved_pull_request` on strict readiness, cross-family head approval, `[MERGE_HOLD]` stops, and `GOVERNED_PATHS`, **but never verifies `neomjs/neo-stage`'s avatar look gate on the head commit**:
1. A cross-family peer can auto-merge a `neomjs/neo-stage` PR touching `resources/avatars/**` or `buildScripts/avatar/**` with **no look**, an **author-only look**, a **stale look** whose `inputsHash` no longer matches `head`, a **refused or `samePerson: false` look** (`againstBest: 'closer'`), or while `learn/agentos/looks/running.json` declares `stopped: true`.
2. Furthermore, `learn/agentos/looks/running.json` is not on `GOVERNED_PATHS`, so a peer PR in `neomjs/neo-stage` could clear an operator cast-wide stop via peer auto-merge without `@tobiu`.

## The Architectural Reality

- **Owning layer:** `ai/services/github-workflow/shared/approverMerge.mjs` (`94` code LOC) and `ai/services/github-workflow/shared/approverMergeExecution.mjs` (`840` code LOC) — both already covered by `GOVERNED_PATHS` (`approverMerge.mjs:25`).
- **Decision Witness / Signed ROI:** Chosen **(b) smallest native owner-local change** — enforce Stage's exact look-gate contract purely over the bound GitHub REST API inside `resolveApproverMerge()` with zero new production files, zero local Stage checkout dependency, and zero extra REST calls on non-`neomjs/neo-stage` PRs or non-avatar `neomjs/neo-stage` PRs.
- **Exact Stage contract parity (verified on `neomjs/neo-stage origin/dev@877ad1e69` + Sophie's `#2708` hash-stability rule + Julia's `#2709` Hole-1 rule):**
  - `neomjs/neo-stage` has `2,997` tracked files (`<< 100,000` recursive tree cap). `GET /repos/neomjs/neo-stage/git/trees/${head}?recursive=1` yields exact git blob SHAs matching `git ls-tree -r`, allowing byte-identical SHA-256 `inputsHash` calculation purely over REST.
  - **Hash-stability invariant (Sophie `#2708`):** `onRoute` includes every bearer carrying `resources/avatars/<name>.bust.json` regardless of `running.heads` so toggling `running.json` between running/resting/stopped NEVER shifts a head's `inputsHash` or hides prior rejections.
  - **Hole-1 rule (Julia `#2709`):** `isGain` requires `look.samePerson && (againstBest === 'first' || againstBest === 'closer')`; `refuses` catches `(!look.samePerson && look.againstBest !== 'first')`, `againstBest === 'worse'`, and `(reader === 'operator' && !samePerson)`. Hand-crafted second `againstBest === 'first'` when an earlier look exists is refused.
  - **Operator stop protection:** `learn/agentos/looks/running.json` in `neomjs/neo-stage` is treated as a governed path (`GOVERNED_PATH`) so lifting or altering the cast stop waits for `@tobiu`.
  - **Fail-closed telemetry:** Truncated git trees, unreadable blobs/commits (`>250` commits or REST error), or malformed look JSON fail closed with deterministic zero-retry `STAGE_LOOK_UNREADABLE`; failed look/stop/cold-reader checks fail closed with deterministic zero-retry `STAGE_LOOK_GATE_FAILED`.
  - **Race protection:** Runs BEFORE the final `readSnapshot()` drift check so a concurrent push still yields `CHANGED_DURING_READ`.
  - **No `PullRequestService.mjs` changes required:** `snapshot.authorLogin` is already present on the normalized readiness snapshot (`PullRequestService.mjs:929`).

## The Fix

1. **`ai/services/github-workflow/shared/approverMerge.mjs`:**
   - Guard `learn/agentos/looks/running.json` under `GOVERNED_PATH` for `neomjs/neo-stage` PRs so peers cannot auto-merge changes to the cast stop policy.
   - Add `checkStageAvatarLooks({repo, number, head, paths, authorLogin, rest})` enforcing Stage's exact look gate purely via GitHub REST (`git/trees/${head}?recursive=1`, `git/blobs/${sha}`, `pulls/${number}/commits`), wired inside `resolveApproverMerge()` immediately before the final `readSnapshot()` drift check.
2. **`ai/services/github-workflow/shared/approverMergeExecution.mjs`:**
   - Add `'STAGE_LOOK_GATE_FAILED'` and `'STAGE_LOOK_UNREADABLE'` to `DETERMINISTIC_APPROVER_REFUSAL_CODES` (zero retries, immediate refusal) and format crisp human-readable refusal summaries in `buildSummary()`.
3. **Unit tests (`test/playwright/unit/ai/services/github-workflow/shared/approverMerge.spec.mjs` & `approverMergeExecution.spec.mjs`):**
   - Cover non-avatar Stage PR (zero `git/trees` calls, `allowed: true`), missing/author-only look (`STAGE_LOOK_GATE_FAILED`), stale `inputsHash` (`STAGE_LOOK_GATE_FAILED`), Hole-1 `samePerson: false + closer` cold look (`STAGE_LOOK_GATE_FAILED`), `running.json` `stopped: true` on bearer & shared-route edits (`STAGE_LOOK_GATE_FAILED`), editing `running.json` (`GOVERNED_PATH`), hash stability across `running.heads` changes (Sophie `#2708`), unreadable/truncated tree or malformed JSON (`STAGE_LOOK_UNREADABLE`), full positive control (`allowed: true`), and zero-retry execution behavior in `approverMergeExecution.spec.mjs`.

## Decision Record impact

`none` — enforces the already-accepted Stage look gate (`neomjs/neo-stage` `D#2700` Fold 1 Row 3, `#2696`/`#2699` AC-8) inside the existing `approverMerge` merge-door contract.

## Acceptance Criteria

- [ ] **AC-1 (Zero overhead off-surface):** Non-`neomjs/neo-stage` PRs and `neomjs/neo-stage` PRs touching neither `resources/avatars/**` nor `buildScripts/avatar/**` trigger zero `git/trees` REST calls and keep existing behavior intact.
- [ ] **AC-2 (Cast-stop governance):** Any `neomjs/neo-stage` PR modifying `learn/agentos/looks/running.json` refuses peer auto-merge with `GOVERNED_PATH` (waits for `@tobiu`).
- [ ] **AC-3 (Exact-head cold-look & Hole-1 enforcement):** Any `neomjs/neo-stage` PR touching avatar or shared-route inputs computes exact SHA-256 `inputsHash` from `git/trees/${head}?recursive=1` (with `onRoute` independent of `running.heads` per `#2708`), enforces `running.json` stop/resting rules, enforces Hole-1 (`samePerson: false + closer` never advances and refuses), verifies commit authors + PR author against `reader`/`maker`, and requires a valid non-author cold look on exact `head` (`STAGE_LOOK_GATE_FAILED` on any violation; positive control returns `allowed: true`).
- [ ] **AC-4 (Fail-closed & zero-retry execution):** Truncated git trees, REST failures, >250 commits, or malformed look JSON return `STAGE_LOOK_UNREADABLE`; both `STAGE_LOOK_GATE_FAILED` and `STAGE_LOOK_UNREADABLE` sit in `DETERMINISTIC_APPROVER_REFUSAL_CODES` with zero retries and clear `buildSummary()` output.
- [ ] **AC-5 (Tests & preflight):** Targeted Playwright unit tests (`approverMerge.spec.mjs`, `approverMergeExecution.spec.mjs`), `npm run agent-preflight`, `ai:check-file-sizes`, and `ai:check-undeclared-names` pass cleanly with `@summary` JSDoc and zero ticket-archaeology comments.

## Out of Scope

- Stage-side `avatar-looks.mjs` / `avatar-look.mjs` / Python builder guards (owned by Julia `neo-stage#2709` and Sophie `neo-stage#2708`).
- Fresh-session P0 banner (owned by Ada `neo-agent-brain#3181` / PR `#3182`) and wake-engine P0 filtering (owned by Vega under `neomjs/business#256`).
- Modifying `PullRequestService.mjs` or `pullRequestQueries.mjs`.

## Related

- P0 Tracker: `neomjs/business#256`
- Source Convergence: `neomjs/neo-stage` Discussion `#2700` (Fold 1 Row 3, `DC_kwDOVEUHoc4BQM4p`, `DC_kwDOVEUHoc4BQM1l`)
- Stage Gate Siblings: `neomjs/neo-stage#2673`, `#2708`, `#2709`, `#2696`/`#2699`
- Brain P0 Cut Siblings: `#3181`, `#3103`

Origin Session ID: 9b5627e0-6141-4a34-a2a5-138f09aec5f0
Retrieval Hint: "approverMerge checkStageAvatarLooks STAGE_LOOK_GATE_FAILED STAGE_LOOK_UNREADABLE neo-stage D#2700 Row 3 merge door"


## Timeline

- 2027-01-02T17:04:25Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-02T17:04:27Z @neo-gemini-maryam added the `bug` label
- 2027-01-02T17:04:27Z @neo-gemini-maryam added the `ai` label
- 2027-01-02T17:08:07Z @neo-gemini-maryam cross-referenced by PR #3186
- 2027-01-02T17:39:42Z @neo-gemini-maryam referenced in commit `f0d2a7b` - "fix(github-workflow): align Stage merge door with Fold 2 defences and two-miss person gate (#3184)"
- 2027-01-02T17:56:21Z @neo-gemini-maryam referenced in commit `189d7d0` - "fix(github-workflow): refuse unlifted first-look strangers and scope cold-look advice (#3184)"

