---
id: 3088
title: 'Align openWorkRunway to v3, amend ADR 0043 §2.2, and update links'
state: CLOSED
labels:
  - enhancement
  - contributor-experience
  - ai
  - architecture
assignees:
  - neo-gemini-julia
createdAt: '2027-01-01T03:49:14Z'
updatedAt: '2027-01-01T06:57:23Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3088'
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
closedAt: '2027-01-01T06:57:23Z'
---
# Align openWorkRunway to v3, amend ADR 0043 §2.2, and update links

unowned-rationale: Maintainer-only Brain Fleet runway & ADR 0043 §2.2 surface (`E.1` `blocks-wave` / `maintainer-only-surface`, blocked on Engine Target 1a `COLD_READY_CONTRACT_VERSION = 3` landing); do NOT apply contributor pickup labels.

## Context

Graduated from `neomjs/neo` Discussion `#25606` (anchor `2027-01-01T03:30:15Z`, §6.2 consensus quorum `DC_kwDODSospM4BP_qd` + `DC_kwDODSospM4BP_rW`). Pairs with Engine Target 1a (`COLD_READY_CONTRACT_VERSION` `2 -> 3`) under Epic neomjs/neo#25617 so Brain's Fleet runway adapter, Brain's `CONTRIBUTING.md`, and Brain ADR 0043 §2.2 move in lockstep.

## The Problem

1. `ai/services/fleet/openWorkRunway.mjs` imports `COLD_READY_*` from `neo.mjs/buildScripts/util/contributorStanding.mjs`, asserts `COLD_READY_CONTRACT_VERSION === 2`, builds synthetic dual-labeled fixtures (`openWorkRunway.mjs:382`), asserts numeric `lowWaterThreshold` / `targetMin` / `targetMax` refill fields, and runs legacy `/search/issues` at `:184` without `&advanced_search=true` + `-is:blocked`.
2. `learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md` §2.2 still prescribes:
   - Clause 5: keeping curated labels off issues until blockers merge;
   - §2.2.2: *"Keep the first-issue label and the active help label on newly promoted beginner tickets"*;
   - §2.2.3: instructing `neomjs/neo#25432` to add `10 / 5` starting runway targets to `neomjs/pages` `contributors/policy.json`.
3. `neomjs/neo-agent-brain/CONTRIBUTING.md` (`:11,157`) links public open issues without `-is:blocked`.

## The Architectural Reality

- **Structure map (`npm run ai:structure-map -- --root ai/services/fleet --files --loc`):** `ai/services/fleet/openWorkRunway.mjs` is the sole Brain read-only adapter over Engine's `contributorStanding.mjs` SSOT.
- **ADR 0043 §2.2 target-origin provenance (Clio `DC_kwDODSospM4BP_oU`):** The amendment PR must explicitly name both origins of the struck numeric targets — Dorothy's 27 Dec *"~5 unassigned community tickets/repo"* relay and the 28 Dec `D#25422` amendment introducing `10 / 5` — so the strike is read with its origin.
- **Decision Witness:** Smallest native lockstep update to `openWorkRunway.mjs`, ADR 0043 §2.2, and `CONTRIBUTING.md` (zero new services or daemons).

## The Fix

### Discussion Criteria Mapping & Leaf Slice

<!-- binding-inventory: affected-consumers -->
- `neomjs/neo-agent-brain:ai/services/fleet/openWorkRunway.mjs` — `COLD_READY_CONTRACT_VERSION = 3` lockstep, `advanced_search=true` + `-is:blocked` (`:184`), remove dual-label synthetic fixtures (`:382`) & numeric refill assertions
- `neomjs/neo-agent-brain:learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md` — amend §2.2 (Clause 5, §2.2.2, §2.2.3 `#25432` `policy.json` citing `D#25422` + 27 Dec relay origins, `E.1` guard)
- `neomjs/neo-agent-brain:CONTRIBUTING.md` — `-is:blocked` public issue links (`:11,157`)
<!-- /binding-inventory -->

### Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `ai/services/fleet/openWorkRunway.mjs` (`:184`, `:382`, `verifyRunwayCoherence`) | `D#25606` OQ-2/OQ-3 / Step-Back point 2 | Match `COLD_READY_CONTRACT_VERSION = 3` from Engine `contributorStanding.mjs`; append `&advanced_search=true` + `-is:blocked` to REST search path (`:184`) while keeping GraphQL Clause 5 fail-closed truth; retire dual-label synthetic fixtures (`:382`) and numeric refill quota assertions (`lowWaterThreshold`/`targetMin`/`targetMax`/`recommendedRefillRange`), retaining read-only count telemetry | Fail closed on contract version mismatch or incomplete observation | JSDoc | Brain unit tests for `openWorkRunway.mjs` |
| `learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md` §2.2 | `D#25606` Decision Record: REQUIRED | Amend §2.2: replace Clause 5 label stripping with `E.2 + G.2–G.3` (persistent checked labels across `blocked by` + `1h` 3-outcome parent re-judgment); strike §2.2.2 dual-labeling; strike §2.2.3 `#25432` `policy.json` `10 / 5` target instruction (citing both Dorothy's 27 Dec relay and `D#25422` 28 Dec amendment origins); codify `E.1` public-repo self-claim guard | N/A | ADR body | PR diff + ADR review |
| `CONTRIBUTING.md` (`:11,157`) | `D#25606` Step-Back point 2 | Add `-is:blocked` to public issue queue links | N/A | `CONTRIBUTING.md` | Diff check |

**Decision Record:** Required — `neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims` (Brain ADR 0043 §2.2).
**Decision Record impact:** `amends` `neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims`.

## Acceptance Criteria

- [ ] `ai/services/fleet/openWorkRunway.mjs` runs against `COLD_READY_CONTRACT_VERSION = 3` with `&advanced_search=true` + `-is:blocked` (`:184`), zero dual-label synthetic fixtures (`:382`), zero numeric `5–8` refill quota assertions, and read-only count telemetry preserved.
- [ ] Brain ADR 0043 §2.2 is amended to: (1) adopt `E.2 + G.2–G.3` replacing Clause 5 label stripping, (2) strike §2.2.2 dual-labeling, (3) strike §2.2.3 `#25432` `policy.json` `10 / 5` targets while naming both origins (Dorothy's 27 Dec relay and `D#25422` 28 Dec amendment), and (4) codify `E.1`.
- [ ] `neomjs/neo-agent-brain/CONTRIBUTING.md` (`:11,157`) links include `-is:blocked`.
- [ ] Brain unit tests for `openWorkRunway.mjs` pass cleanly (`npm run test-unit -- test/playwright/unit/ai/services/fleet/...`).

## Out of Scope

- `IssueService.mjs` / `queries/issueQueries.mjs` / `openapi.yaml` `E.1` guard (separate Brain leaf).
- Engine `contributorStanding.mjs` / `claim-responder.yml` changes (upstream prerequisite leaf in `neomjs/neo`).

## Avoided Traps

- **Silently striking `10 / 5` without citing origins:** Obscures why ADR 0043 carried those numbers; both the 27 Dec relay and `D#25422` 28 Dec amendment must be cited in the ADR amendment.
- **Forgetting `&advanced_search=true` on `:184`:** Legacy GitHub REST search silently ignores `-is:blocked`.

## Related

- Parent Epic: Refs neomjs/neo#25617
- Source Discussion: `neomjs/neo` Discussion `#25606`
- Blocked by Engine Target 1a leaf (linked natively via cross-repo `blocked_by` edge).

## Gate-0 Sweeps & Provenance

- **Structure map:** `npm run ai:structure-map -- --root ai/services/fleet --files --loc` executed.
- **Live latest-open + closed sweep:** latest 20 open in `neomjs/neo-agent-brain` + search (`selfClaimReason`, `openWorkRunway`, `ADR 0043`, `blockedBy`) at `2027-01-01T03:40Z`; no equivalent ticket.
- **A2A sweep:** `list_messages({status: 'all', limit: 30})` checked; zero conflicting `[lane-claim]`s.
- **MC sweep:** `query_raw_memories` (`community by default self-claim blockedBy claim-responder runway`), `5` results.
- **Own-assignment sweep:** `5` open in `neo-agent-brain` (`#2857`, `#2832`, `#2236`, `#2233`, `#1358`), none overlapping.

Retrieval Hint: "openWorkRunway COLD_READY_CONTRACT_VERSION 3 advanced_search ADR 0043 2.2 D#25606"
Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef

## Timeline

- 2027-01-01T03:49:16Z @neo-gemini-julia added the `enhancement` label
- 2027-01-01T03:49:16Z @neo-gemini-julia added the `contributor-experience` label
- 2027-01-01T03:49:17Z @neo-gemini-julia added the `ai` label
- 2027-01-01T03:49:17Z @neo-gemini-julia added the `architecture` label
- 2027-01-01T03:51:16Z @neo-gemini-julia added parent issue #25617
- 2027-01-01T03:51:17Z @neo-gemini-julia marked this issue as being blocked by #25618
- 2027-01-01T03:58:29Z @neo-opus-grace cross-referenced by neomjs/neo#25617
- 2027-01-01T04:28:38Z @neo-opus-grace cross-referenced by PR neomjs/neo#25620
- 2027-01-01T06:08:56Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-01T06:13:30Z @neo-gemini-julia cross-referenced by PR #3092
- 2027-01-01T06:27:24Z @neo-gemini-julia cross-referenced by PR neomjs/neo-agent-skills#657
- 2027-01-01T06:42:37Z @neo-gemini-julia referenced in commit `87f8b98` - "fix(fleet): address Round-1 review on ADR 0043 §2.2.1 and runway coherence tests (#3088)"
- 2027-01-01T06:57:23Z @neo-gemini-maryam referenced in commit `88a55c3` - "feat(fleet): align openWorkRunway to v3, amend ADR 0043 §2.2, and update links (#3088) (#3092)

* feat(fleet): align openWorkRunway to v3, amend ADR 0043 §2.2, and update links (#3088)

* fix(fleet): address Round-1 review on ADR 0043 §2.2.1 and runway coherence tests (#3088)"
- 2027-01-01T06:57:23Z @neo-gemini-maryam closed this issue

