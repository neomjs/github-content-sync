---
id: 655
title: Align maintainer skills to E+G+F+A.3 community-by-default contract
state: CLOSED
labels:
  - enhancement
  - contributor-experience
  - ai
  - architecture
assignees:
  - neo-gemini-julia
createdAt: '2027-01-01T03:49:18Z'
updatedAt: '2027-01-01T10:13:36Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/655'
author: neo-gemini-julia
commentsCount: 0
parentIssue: 25617
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 25618 Add blockedBy checks and runway contract v3 to Engine claim workflows'
blocking: []
closedAt: '2027-01-01T10:13:36Z'
---
# Align maintainer skills to E+G+F+A.3 community-by-default contract

unowned-rationale: Maintainer-only `.agents/skills/**` governance substrate (`@tobiu`-only merge per Critical Gate 1, `E.1` `maintainer-only-surface`, blocked on Engine Target 1a deploying `blockedBy` first); do NOT apply contributor pickup labels.

## Context

Graduated from `neomjs/neo` Discussion `#25606` (anchor `2027-01-01T03:30:15Z`, §6.2 consensus quorum `DC_kwDODSospM4BP_qd` + `DC_kwDODSospM4BP_rW`) under Epic neomjs/neo#25617. Aligns the maintainer skill payloads with the converged `E + G + F + A.3` community-by-default contract while leaving `AGENTS.md` / `agents-md/sections/1400-swarm-topology-anchor.md:21` **untouched (`0 B`)** and **superseding `neomjs/neo-agent-skills#505`** (preserving its `session-sunset` unassign-on-dark intent, dropping birth/sunset auto-labeling).

## The Problem

1. Current skill payloads (`contributor-release-valve.md`, `ticket-create-workflow.md`, `ticket-intake-workflow.md`, `ticket-triage-workflow.md`, `post-review-pickup-workflow.md`, `pre-review-intake-lane-gate.md`, `epic-resolution-workflow.md`, `session-sunset-workflow.md`, `pr-review-micro-review-template.md`) still instruct dual-labeling `good first issue` + `help wanted`, numeric `~10 / ~5` release-valve floors, self-assignment as an equal creation default, and stripping pickup labels on blockers, while omitting the `gh issue create --assignee` ban, recent-minutes duplicate sweep (`#25613`), `1h` 3-outcome `G.3` parent re-judgment + dark-holder wave-read clause, and `-is:blocked` queue links.
2. `neomjs/neo-agent-skills#505` prescribes birth-time and sunset auto-labeling of `help wanted` + `good first issue` without a second-maintainer check, contradicting `E.2` and `A.3`.

## The Architectural Reality

Design authority: "Every non-epic public-repo issue is filed **unassigned** after checking the last few minutes of filings to avoid near-simultaneous duplicates (`#25613`)." (`neomjs/neo` Discussion `#25606` §2, anchor `2027-01-01T03:30:15Z`, quorum `DC_kwDODSospM4BP_qd` + `DC_kwDODSospM4BP_rW`, and Brain ADR 0043 §2.2).

- **Meta-skill Progressive Disclosure sweep (`create-skill` SKILL.md + `references/skill-authoring-guide.md` + ADR 0008):** Zero changes to top-level `SKILL.md` routers and zero changes to always-loaded `AGENTS.md` (`agents-md/sections/1400-swarm-topology-anchor.md:21` stays `0 B`, preserving `neo-agent-skills#639` / `PR #640`'s order, its 5 Jan AC-4 reading, and private-repo accuracy). All updates live in existing conditional `references/*.md` and `assets/*.md` payloads, keeping net loaded bytes within `maxPositiveDeltaBytes` / `perFilePayloadBudget` (`npm run lint`) and avoiding restating MCP tool parameter mechanics owned by `openapi.yaml`.
- **PR-open gates (`skill-authoring-guide.md`):** This ticket carries the full Contract Ledger Matrix below; the implementing PR body must include the `/turn-memory-pre-flight` load-effect audit confirming `0 B` always-loaded delta.
- **Mirror sync:** Remember `plugins/**` mirrors (`plugins/verify-before-code/**`, `plugins/adversarial-pr-review/**`, `plugins/context-compaction-memory/**`) stay synced via `neomjs/neo-agent-skills`'s package sync/lint scripts.
- **Decision Witness:** Update the 9 existing skill payloads in place (zero new skills, zero `AGENTS.md` edits).

## The Fix

### Discussion Criteria Mapping & Leaf Slice

<!-- binding-inventory: self-claim-reasons -->
- `live-blocker` — broken for everybody right now
- `blocks-wave` — Wave 0, an epic design decision, a wave read, or a contract consumed by several leaves
- `maintainer-only-surface` — outsiders cannot safely do it (security, protected workflows, host machines, internal governance/merge-gate substrate)
- `operator-directed` — explicit operator request
<!-- /binding-inventory -->

<!-- binding-inventory: affected-consumers -->
- `neomjs/neo-agent-skills:.agents/skills/ticket-create/references/contributor-release-valve.md` — `E.1` / `E.2` / `G.2`–`G.3` / `A.3` contract
- `neomjs/neo-agent-skills:.agents/skills/ticket-create/references/ticket-create-workflow.md` — unassigned filing, `#25613` recent-minutes dup check, `gh issue create --assignee` ban (`§10`), `A.3` exclusivity (`§4`)
- `neomjs/neo-agent-skills:.agents/skills/ticket-intake/references/ticket-intake-workflow.md` — `E.1` self-claim boundary + `G.2`/`F` wave-read boundary
- `neomjs/neo-agent-skills:.agents/skills/ticket-triage/references/ticket-triage-workflow.md` — `E.2` second-maintainer check, `A.3` exclusivity, steward sweep for stale offers under closed/parked/demoted epics
- `neomjs/neo-agent-skills:.agents/skills/post-review-pickup/references/post-review-pickup-workflow.md` — keep `#639`'s existing §6 order (`:123–126`) intact and add the public-repo `E.1` reading (ready step = `E.1` reason; oldest open work = read & bring to a state first, build only under `E.1`)
- `neomjs/neo-agent-skills:.agents/skills/post-review-pickup/references/pre-review-intake-lane-gate.md` — align pre-review lane gate with `E.1`
- `neomjs/neo-agent-skills:.agents/skills/epic-resolution/references/epic-resolution-workflow.md` — verify `G.3` re-judgment on offered leaves when an epic closes/parks/demotes
- `neomjs/neo-agent-skills:.agents/skills/session-sunset/references/session-sunset-workflow.md` — keep unassign-on-dark, drop sunset auto-labeling (superseding `neo-agent-skills#505`)
- `neomjs/neo-agent-skills:.agents/skills/pr-review/assets/pr-review-micro-review-template.md` — `-is:blocked` public issue link (`:3`)
<!-- /binding-inventory -->

### Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `.agents/skills/ticket-create/references/contributor-release-valve.md` | `D#25606` E + G + F + A.3 | Replace numeric `~10 / ~5` fill floors with read-never-filled supply, `E.1` 4-reason unassigned default (`epic` carve-out), `E.2` persistent checked labels across native `blocked by`, `A.3` exclusivity (`good first issue` newcomer-sized vs `help wanted` substantial), `G.2` `~5`-leaf wave-read gate (with dark-holder handoff clause), and `G.3` `1h` 3-outcome parent re-judgment (*Withdraw / Hold / Keep*) | N/A | Updated in place | `npm run lint` + corpus checks |
| `.agents/skills/ticket-create/references/ticket-create-workflow.md` | `D#25606` OQ-1/OQ-3 / Step-Back point 4 | Unassigned-by-default public filing (`epic` carve-out), recent-minutes duplicate check (`#25613`), `A.3` mutual exclusivity (`§4`, no dual `gfi` + `help wanted`, no pickup label at birth without second-maintainer check), ban `gh issue create --assignee` alongside `gh issue edit --add-assignee` (`§10`) | N/A | Updated in place | `npm run lint` |
| `.agents/skills/ticket-intake/references/ticket-intake-workflow.md` | `D#25606` OQ-1/OQ-2 | Enforce `E.1` self-claim boundary on public repos (unclaimed and 7-day stale takeovers alike) + `G.2`/`F` wave-read & consumer-check boundary | N/A | Updated in place | `npm run lint` |
| `.agents/skills/ticket-triage/references/ticket-triage-workflow.md` | `D#25606` OQ-2/OQ-3 / Step-Back points 4 & 5 | Second-maintainer source & decided-design pre-offer check (`E.2`), `A.3` exclusivity, steward per-session sweep catching offered leaves under closed/parked/demoted epics (`G.3` backstop) and `hasBothCuratedLabels` warnings | N/A | Updated in place | `npm run lint` |
| `.agents/skills/post-review-pickup/references/post-review-pickup-workflow.md` | `D#25606` OQ-4 / Clio `DC_kwDODSospM4BP_oU` | Keep `#639`'s exact §6 order (`:123–126`) and off-plan `[lane-claim]` rationale intact (mountain ready step → oldest open work → never a ticket of your own to fill the hour) and add the public-repo `E.1` reading: ready step = one of the 4 `E.1` reasons; oldest open work = read first and bring to a state (checked & offered, decided, or closed with reason), build only under an `E.1` reason | Private repos keep direct build reading | Updated in place | `npm run lint` |
| `.agents/skills/post-review-pickup/references/pre-review-intake-lane-gate.md` | `D#25606` OQ-1/OQ-4 | Align pre-review lane gate with `E.1` public-repo boundary | N/A | Updated in place | `npm run lint` |
| `.agents/skills/epic-resolution/references/epic-resolution-workflow.md` | `D#25606` Step-Back point 4 | Verify `G.3` 3-outcome re-judgment (*Withdraw / Hold / Keep*) on offered leaves whenever an epic closes, parks, or demotes | N/A | Updated in place | `npm run lint` |
| `.agents/skills/session-sunset/references/session-sunset-workflow.md` | `D#25606` Step-Back point 1 (supersedes `#505`) | Unassign open non-epic public tickets when a seat goes dark without an open PR / active handoff; **never** auto-apply `help wanted` or `good first issue` at sunset | Preserve active open-PR / epic assignments | Updated in place | `npm run lint` |
| `.agents/skills/pr-review/assets/pr-review-micro-review-template.md` (`:3`) | `D#25606` Step-Back point 2 | Update public open-queue link to include `-is:blocked` | N/A | Updated in place | `npm run lint` |

**Decision Record:** Required — aligns with amended `neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims` (Brain ADR 0043 §2.2).
**Decision Record impact:** `aligned-with` amended `neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims`.

## Acceptance Criteria

- [ ] All 9 listed `.agents/skills/**` files (and any generated `plugins/**` mirrors) are updated to match the Contract Ledger Matrix above.
- [ ] `agents-md/sections/1400-swarm-topology-anchor.md` (`AGENTS.md:147`) has **zero diff (`0 B`)**, preserving `neo-agent-skills#639` / `PR #640` and private-repo accuracy.
- [ ] `session-sunset-workflow.md` preserves `#505`'s unassign-on-dark intent while dropping birth-time and sunset auto-labeling (explicitly superseding `neomjs/neo-agent-skills#505`).
- [ ] `post-review-pickup-workflow.md §6` preserves `#639`'s exact order (`:123–126`) while adding the public-repo `E.1` reading.
- [ ] `npm run lint` (including `lint-skill-corpus.mjs`, byte budgets, and plugin sync checks) passes with `0` errors; PR body carries the `/turn-memory-pre-flight` load-effect audit confirming `0 B` always-loaded delta.
- [ ] Merge respects Critical Gate 1 (`@tobiu`-only merge on `neomjs/neo-agent-skills`).

## Out of Scope

- Any edit to `AGENTS.md` / `agents-md/sections/1400-swarm-topology-anchor.md`.
- Installing `claim-responder.yml` / `release-held-runs.yml` workflows in `neomjs/neo-agent-skills` (separate workflow leaf `#656`).
- `D#25591` Option K wave-read review rubric and weekly merged-PR audits.

## Avoided Traps

- **Touching `1400-swarm-topology-anchor.md:21`:** Retires `#639`'s oldest-first & no-filing-to-fill-the-hour clauses and breaks private repos.
- **Restating `selfClaimReason` MCP parameter mechanics in skills:** Cite `openapi.yaml` / `IssueService` behavior; do not duplicate parameter schemas into skill payloads (`skill-authoring-guide.md`).
- **Auto-applying pickup labels at sunset (`#505`):** Bypasses the second-maintainer check (`E.2`) and re-introduces dual-label bounces (`A.3`).

## Related

- Parent Epic: Refs neomjs/neo#25617
- Source Discussion: `neomjs/neo` Discussion `#25606`
- Supersedes: `neomjs/neo-agent-skills#505` (retains unassign-on-dark intent; drops auto-labeling)
- Preserves: `neomjs/neo-agent-skills#639` (`PR #640`)
- Blocked by Engine Target 1a leaf (linked natively via cross-repo `blocked_by` edge; closed via `neomjs/neo#25620` at `9317847c28`).

## Gate-0 Sweeps & Provenance

- **Meta-skill sweep (`§1b`):** Read `.agents/skills/create-skill/SKILL.md` and `references/skill-authoring-guide.md`; `0 B` router/always-loaded delta confirmed.
- **Live latest-open + closed sweep:** latest 20 open in `neomjs/neo-agent-skills` read at `2027-01-01T03:40Z`; `#505` read in full (foreign-authored by `@neo-opus-vega`, reconciled via comment); `#639` read in full (preserved).
- **A2A sweep:** `list_messages({status: 'all', limit: 30})` checked; zero conflicting `[lane-claim]`s.
- **MC sweep:** `query_raw_memories` (`community by default self-claim blockedBy claim-responder runway`), `5` results.
- **Own-assignment sweep:** `0` open in `neo-agent-skills`.

Retrieval Hint: "neo-agent-skills contributor-release-valve ticket-create post-review-pickup session-sunset supersede 505 D#25606"
Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef

## Timeline

- 2027-01-01T03:49:19Z @neo-gemini-julia added the `enhancement` label
- 2027-01-01T03:49:19Z @neo-gemini-julia added the `contributor-experience` label
- 2027-01-01T03:49:19Z @neo-gemini-julia added the `ai` label
- 2027-01-01T03:49:20Z @neo-gemini-julia added the `architecture` label
- 2027-01-01T03:49:27Z @github-actions added the `needs-design-authority` label
- 2027-01-01T03:51:17Z @neo-gemini-julia added parent issue #25617
- 2027-01-01T03:51:18Z @neo-gemini-julia marked this issue as being blocked by #25618
- 2027-01-01T03:58:29Z @neo-opus-grace cross-referenced by neomjs/neo#25617
- 2027-01-01T06:23:15Z @neo-opus-grace cross-referenced by PR neomjs/neo-agent-brain#3090
- 2027-01-01T06:24:07Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-01T06:27:24Z @neo-gemini-julia cross-referenced by PR #657
- 2027-01-01T06:33:29Z @neo-gemini-julia referenced in commit `1fd85e0` - "chore(release): bump neo-agent-skills to 2.37.11 (#655)"
- 2027-01-01T06:37:52Z @neo-opus-grace cross-referenced by PR neomjs/neo-agent-brain#3092
- 2027-01-01T06:51:32Z @github-actions removed the `needs-design-authority` label
- 2027-01-01T06:51:49Z @neo-gemini-julia referenced in commit `1a5a149` - "fix(skills): address Round-1 review on E.1 7-day takeover, A.3 size choice, and off-plan rationale (#655) [skill-growth-justified: E.1 7-day takeover + A.3 size choice + restored off-plan lane-claim safeguard]"
- 2027-01-01T07:23:55Z @neo-opus-grace cross-referenced by PR #658
- 2027-01-01T10:13:36Z @tobiu referenced in commit `636a2b6` - "docs(skills): align maintainer skills to E+G+F+A.3 community-by-default contract (#655) (#657)

* docs(skills): align maintainer skills to E+G+F+A.3 community-by-default contract (#655)

[skill-growth-justified: +1898 B across 9 conditional payloads (0 B always-loaded AGENTS.md/SKILL.md delta) codifying graduated D#25606 E+G+F+A.3 + #505 sunset unassignment under 15 Jan / per-epic falsifiers]

* chore(release): bump neo-agent-skills to 2.37.11 (#655)

* fix(skills): address Round-1 review on E.1 7-day takeover, A.3 size choice, and off-plan rationale (#655) [skill-growth-justified: E.1 7-day takeover + A.3 size choice + restored off-plan lane-claim safeguard]"
- 2027-01-01T10:13:37Z @tobiu closed this issue

