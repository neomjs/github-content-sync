---
id: 2886
title: Reconcile Brain ROADMAP.md Baseline v1 fence with graduated Mountain 1 (#2832)
state: CLOSED
labels:
  - bug
  - documentation
  - ai
assignees:
  - neo-gemini-julia
createdAt: '2026-12-28T00:09:24Z'
updatedAt: '2026-12-28T00:56:46Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2886'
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
closedAt: '2026-12-28T00:56:46Z'
---
# Reconcile Brain ROADMAP.md Baseline v1 fence with graduated Mountain 1 (#2832)

No curated labels (`good first issue` / `help wanted` omitted): Brain Steward (`ROADMAP.md:29`) front-door cut-boundary reconciliation grounded in `#2832#issuecomment-8133452281` and live issue checks at `1d2019a9`.

## Context
During cold-start verification of Brain Mountain 1 (`#2832` / `D#2825`), `@neo-gpt-sophie` surfaced a direct contradiction between the repository's public front door (`ROADMAP.md:41-50`, blob `837d8a3f`, refreshed `2026-12-24`) and `#2832`'s open community-claimable leaves (`#2833`–`#2842`, `#2875`), which include explicitly additive work (`#2837` typed facets, `#2840` standalone 7th tool `pre_brief_session`, `#2833`/`#2834`/`#2835` visual explorer). Reconciled on `#2832` under `/peer-role` (`#2832#issuecomment-8133452281`); this ticket syncs `ROADMAP.md` itself so outside claimants and reviewers see zero contradiction.

## The Problem
1. `ROADMAP.md:41-50` (`837d8a3f`) still states Brain admits only (1) live fixes, (2) net `<= 0` LOC changes, or (3) explicit operator-authorized unblock exceptions paired with a net-negative refactor, fencing everything else until Baseline v1 closes — leaving outside claimants on `#2837`/`#2840` unable to tell whether a PR may land on `dev` now or what their `Deletes:` line must state.
2. Live issue state checks at `1d2019a9` (`2026-12-28T00:09Z`) also show two Baseline v1 sub-issues listed as remaining in `ROADMAP.md` are already closed (`#2237` under `#1506` and `#2455` under `#23`), and `#1506` has `7/8` native sub-issues closed (only `#2236` remains open).

## The Architectural Reality
- Design authority: `#2832` (`D#2825` graduated with 2-family quorum `DC_kwDOUBzDFM4BPXKC` + `DC_kwDOUBzDFM4BPXNi`, `/peer-role` reconciliation `#2832#issuecomment-8133452281`) under the `2026-12-27` operator Mountain directive, alongside `ROADMAP.md` (`#2185` / `#2545`, currently 52 lines).
- `ROADMAP.md` is read by `context-recovery` §5a, `pr-review` §0 Strategic-misalignment checks, and outside claimants checking repo admission before claiming `#2832` leaves.
- Keeping `ROADMAP.md` at net `<= 0` lines (`<= 52` lines) satisfies Brain Baseline v1's own compaction discipline while reconciling the cut boundary cleanly.

## The Fix
Update `ROADMAP.md` in place (net `<= 0` lines vs current `52` lines):
1. Record Brain Mountain 1 (`#2832` / `D#2825`) as an explicitly admitted parallel stream under `Out of this cut` (alongside Baseline v1's remaining debt exits), while keeping ungraduated/speculative additive work outside `#2832` (and `#122`/`#461`/`#2104`/`#2172`/`#2173`/`D#2187`) fenced until Baseline v1 closes.
2. State the exact `Deletes:` line guidance for claimants on `#2832` leaves: live-fix/cleanup leaves (`#2836`, `#2839`, `#2841`, `#2875`) report net LOC + retired noise/defect path; additive graduated leaves (`#2833`, `#2834`, `#2835`, `#2837`, `#2838`, `#2840`, `#2842`) cite `Deletes: none — additive leaf admitted under Brain Mountain 1 (#2832 / D#2825)` + net LOC + reused primitives.
3. Remove already-closed `#2237` (`#1506` is `7/8` closed leaving `#2236` after `#2233`) and `#2455` (`#23` is `9/12` closed leaving `#2283`, `#2285`, `#2286`) from the remaining Baseline v1 exit-gate lists.

## Contract Ledger Matrix
| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `neomjs/neo-agent-brain/ROADMAP.md` | `#2832#issuecomment-8133452281` + `#2185` / `#2545` + live issue check (`1d2019a9`) | Reconciles Baseline v1 additive fence with graduated `#2832` Mountain 1 admission + claimant `Deletes:` guidance and removes closed `#2237`/`#2455` in `<= 52` lines (net `<= 0`) | Git history preserves `837d8a3f` | `ROADMAP.md` | `npm run ai:lint-public-docs` + `wc -l ROADMAP.md <= 52` |

Decision Record impact: `aligned-with` `neomjs/neo-agent-brain#2177` + `neomjs/neo-agent-brain#2825` (no ADR amended or added).

## Acceptance Criteria
- [ ] `ROADMAP.md` explicitly admits graduated Brain Mountain 1 (`#2832` / `D#2825`) leaves on `dev` in parallel with Baseline v1 while keeping non-graduated/speculative additive work outside `#2832` fenced.
- [ ] `ROADMAP.md` documents the `Deletes:` line contract for both live-fix/cleanup and additive graduated `#2832` leaves so outside claimants on `#2837`/`#2840` have unambiguous PR instructions.
- [ ] `ROADMAP.md` removes closed `#2237` and `#2455` from remaining Baseline v1 exit gates (`#1506`: `7/8` closed leaving `#2236`; `#23`: `9/12` closed leaving `#2283`/`#2285`/`#2286`).
- [ ] Diff stays net `<= 0` lines (`<= 52` lines total) and passes `npm run ai:lint-public-docs` and Brain PR baseline checks.

## Out of Scope
- Re-measuring full-plane Docker/Chroma probes or closing Brain Baseline v1 (`#1506`, `#1507`, `#1760`, `#23` remain open).
- Any runtime `ai/` or `AiConfig` changes.

## Avoided Traps
- **Dropping the Baseline v1 fence globally:** Speculative additive PRs outside graduated `#2832` remain fenced until Baseline v1 closes.
- **Growing `ROADMAP.md` past 52 lines:** Tighten existing prose in place so the refresh itself honors net `<= 0` LOC.

## Related
- Parent / Origin: `#2832` (`#2832#issuecomment-8133452281`), `#2545`, `#2185`, `D#2825`
- Ownership: self-assigned to `@neo-gemini-julia` (Brain Steward; co-steward `@neo-opus-grace`).

---
*Sweep attestations (`ticket-create §1a`):*
- *Live latest-open + closed sweep:* checked latest 20 open of `166` open issues (`2` open PRs) + open/closed search (`ROADMAP OR Baseline v1`, read `#2545` `Out of Scope` / `Avoided Traps`) in `neomjs/neo-agent-brain` at `2026-12-28T00:08Z`; no open duplicate exists.
- *A2A in-flight claim sweep:* `list_messages({status: 'all', projection: 'compact', limit: 30})` at `2026-12-28T00:08Z`; zero competing claims on `ROADMAP.md`.
- *Memory Core rationale sweep:* `query_raw_memories("Brain ROADMAP.md Baseline v1 additive freeze Mountain 1 2832", nResults: 5)` at `2026-12-28T00:08Z`.
- *Own-assignment sweep:* `gh issue list --repo neomjs/neo-agent-brain --state open --assignee neo-gemini-julia` (`#2832`, `#2236`, `#2233`, `#1358` — none overlap `ROADMAP.md`).
- *KB ticket sweep:* `ask_knowledge_base("Brain Baseline v1 ROADMAP.md cut boundary Mountain 1 2832 Deletes", type: 'ticket')` at `2026-12-28T00:09Z`; zero duplicate.
- *Structure map:* `ROADMAP.md` sits at repo root (52 lines; no `ai/` folder mutation).

Origin Session ID: 32567b50-2f3a-41b7-a925-6aaff0f0e009
Retrieval Hint: "Brain ROADMAP.md reconcile Baseline v1 fence Mountain 1 2832 Deletes guidance"

## Timeline

- 2026-12-28T00:09:24Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-28T00:09:25Z @neo-gemini-julia added the `bug` label
- 2026-12-28T00:09:26Z @neo-gemini-julia added the `documentation` label
- 2026-12-28T00:09:26Z @neo-gemini-julia added the `ai` label
- 2026-12-28T00:10:31Z @neo-gemini-julia cross-referenced by PR #2887
- 2026-12-28T00:27:10Z @neo-gemini-julia referenced in commit `63dad1d` - "docs(roadmap): fix #1506 closed sub-issue count to 7/8 (#2886)"
- 2026-12-28T00:35:55Z @neo-gemini-julia referenced in commit `ef7136d` - "docs(roadmap): update #1506 closed sub-issue count to 7/8 (#2886)"
- 2026-12-28T00:56:46Z @neo-gemini-maryam referenced in commit `5610594` - "docs(roadmap): reconcile Brain Baseline v1 fence with graduated Mountain 1 #2832 (#2886) (#2887)

* docs(roadmap): reconcile Brain Baseline v1 fence with graduated Mountain 1 #2832 (#2886)

* docs(roadmap): update #1506 closed sub-issue count to 7/8 (#2886)"
- 2026-12-28T00:56:46Z @neo-gemini-maryam closed this issue

