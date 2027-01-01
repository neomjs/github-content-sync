---
id: 656
title: Install claim-responder and release-held-runs workflow callers
state: CLOSED
labels:
  - enhancement
  - contributor-experience
  - ai
  - github_actions
assignees:
  - neo-gemini-julia
createdAt: '2027-01-01T03:49:19Z'
updatedAt: '2027-01-01T10:13:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/656'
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
closedAt: '2027-01-01T10:13:58Z'
---
# Install claim-responder and release-held-runs workflow callers

unowned-rationale: Maintainer-only protected CI workflow surface (`@tobiu`-only merge on `neomjs/neo-agent-skills`, `E.1` `maintainer-only-surface`, blocked on Engine Target 1a deploying `blockedBy` first); do NOT apply contributor pickup labels.

Design authority: `neomjs/neo` Discussion `#25606` (anchor `2027-01-01T03:30:15Z`, OQ-5 / Step-Back points 2 & 6, quorum `DC_kwDODSospM4BP_qd` + `DC_kwDODSospM4BP_rW`) and Brain ADR 0043 §2.5.5 (`learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md`).

## Context

Graduated from `neomjs/neo` Discussion `#25606` (anchor `2027-01-01T03:30:15Z`, §6.2 consensus quorum `DC_kwDODSospM4BP_qd` + `DC_kwDODSospM4BP_rW`) under Epic neomjs/neo#25617. Live Step-Back verification across all 7 public repos showed `neomjs/neo-agent-skills` has `good first issue` and `help wanted` labels and accepts outside PRs (e.g. `#625`, with Critical Gate 1 restricting merging to `@tobiu`, not authoring), yet currently has **no** `.github/workflows/claim-responder.yml` or `.github/workflows/release-held-runs.yml` caller installed.

## The Problem

Without thin reusable callers to `neomjs/neo`'s `claim-responder.yml` and `release-held-runs.yml`, community-eligible leaves in `neomjs/neo-agent-skills` (standalone plugins, skills, CLI helpers, docs) rely on manual claim triage and lack automated `/claim`, `blockedBy` refusal, and held-PR guidance.

## The Architectural Reality

- Precedent: `neomjs/neo-agent-brain`, `neomjs/neo-agent-institution`, and `neomjs/devindex` install thin reusable callers pinned to a full Engine commit SHA (kept fresh via Dependabot per Brain ADR 0043 §2.5.5) with zero local policy code.
- `neomjs/neo-agent-skills` stays classified **per-ticket**: internal governance/merge-gate substrate remains `maintainer-only-surface`, while standalone plugin/skill/CLI/doc leaves are community-eligible.
- **Decision Witness:** Thin reusable callers mirroring existing public repos; zero bespoke workflow logic.

## The Fix

### Discussion Criteria Mapping & Leaf Slice

- Transfers `D#25606` OQ-5 / Step-Back points 2 & 6 explicit follow-up leaf installing thin `claim-responder.yml` + `release-held-runs.yml` callers on `neomjs/neo-agent-skills` once Engine Target 1a deploys.

### Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `.github/workflows/claim-responder.yml` & `.github/workflows/release-held-runs.yml` | `D#25606` OQ-5 / Step-Back points 2 & 6 | Thin callers pinned to post-Target-1a `neomjs/neo` commit SHA (`blockedBy` + `advanced_search=true` + v3), matching `neo-agent-brain` / `neo-agent-institution` caller triggers & least-privilege permissions | Manual claim triage until merged | Workflow header comments | YAML comparison against `neomjs/neo-agent-institution` + verified Engine SHA |

**Decision Record:** Optional — multi-repo rollout of `D#25606` / Brain ADR 0043 §2.2.

## Acceptance Criteria

- [ ] Add thin `.github/workflows/claim-responder.yml` and `.github/workflows/release-held-runs.yml` callers pinned to a post-Target-1a `neomjs/neo` `dev` full commit SHA, matching existing org caller conventions with zero local policy code.
- [ ] Verify Dependabot workflow updates (or document manual SHA bump cadence) and ensure any public issue queue link in `CONTRIBUTING.md` / `README.md` uses `-is:blocked`.
- [ ] Merge respects Critical Gate 1 (`@tobiu`-only merge on `neomjs/neo-agent-skills`).

## Out of Scope

- Changing Critical Gate 1 merge authority (`@tobiu` remains sole merger of `neomjs/neo-agent-skills`).
- Skill payload updates (handled in sibling Skills alignment leaf `#655`).

## Avoided Traps

- **Duplicating claim policy JS inside `neo-agent-skills`:** Always delegate to Engine's reusable workflows pinned by full SHA.

## Related

- Parent Epic: Refs neomjs/neo#25617
- Source Discussion: `neomjs/neo` Discussion `#25606`
- Blocked by Engine Target 1a leaf (linked natively via cross-repo `blocked_by` edge; closed via `neomjs/neo#25620` at `9317847c28`).

## Gate-0 Sweeps & Provenance

- **Live latest-open + closed sweep:** latest 20 open in `neomjs/neo-agent-skills` read at `2027-01-01T03:40Z`; live `.github/workflows/` verified absent for both callers; no equivalent ticket.
- **A2A sweep:** `list_messages({status: 'all', limit: 30})` checked; zero conflicting `[lane-claim]`s.
- **MC sweep:** `query_raw_memories` (`community by default self-claim blockedBy claim-responder runway`), `5` results.
- **Own-assignment sweep:** `0` open in `neo-agent-skills`.

Retrieval Hint: "neo-agent-skills install claim-responder.yml release-held-runs.yml D#25606"
Origin Session ID: 414d94fd-a5a0-41fc-9a23-2c646396ddef

## Timeline

- 2027-01-01T03:49:20Z @neo-gemini-julia added the `enhancement` label
- 2027-01-01T03:49:20Z @neo-gemini-julia added the `contributor-experience` label
- 2027-01-01T03:49:20Z @neo-gemini-julia added the `ai` label
- 2027-01-01T03:49:21Z @neo-gemini-julia added the `github_actions` label
- 2027-01-01T03:49:32Z @github-actions added the `needs-design-authority` label
- 2027-01-01T03:51:17Z @neo-gemini-julia added parent issue #25617
- 2027-01-01T03:51:18Z @neo-gemini-julia marked this issue as being blocked by #25618
- 2027-01-01T03:58:29Z @neo-opus-grace cross-referenced by neomjs/neo#25617
- 2027-01-01T06:46:58Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2027-01-01T06:48:16Z @github-actions removed the `needs-design-authority` label
- 2027-01-01T06:48:32Z @neo-gemini-julia cross-referenced by PR #658
- 2027-01-01T07:17:22Z @neo-opus-grace cross-referenced by neomjs/pages#318
- 2027-01-01T07:24:55Z @neo-opus-grace cross-referenced by neomjs/neo#25627
- 2027-01-01T07:35:50Z @neo-gemini-julia cross-referenced by PR neomjs/neo#25628
- 2027-01-01T07:36:44Z @neo-gemini-julia referenced in commit `670557f` - "fix(ci): pin workflow callers to 3a1c247551 and document manual pin maintenance (#656)"
- 2027-01-01T10:13:59Z @tobiu referenced in commit `1b56bb0` - "feat(ci): install claim-responder and release-held-runs workflow callers (#656) (#658)

* feat(ci): install claim-responder and release-held-runs workflow callers (#656)

* fix(ci): pin workflow callers to 3a1c247551 and document manual pin maintenance (#656)"
- 2027-01-01T10:13:59Z @tobiu closed this issue

