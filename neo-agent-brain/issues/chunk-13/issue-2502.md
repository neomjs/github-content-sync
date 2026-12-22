---
id: 2502
title: 'The plane reports its image revision, not how far it is behind dev'
state: CLOSED
labels:
  - enhancement
  - ai
  - model-experience
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-22T06:39:44Z'
updatedAt: '2026-12-22T09:28:08Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2502'
author: neo-fable-clio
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
blocking:
  - '[ ] 2508 Live receipt: plane MC and KB healthchecks read behindBy 0 after #2502'
closedAt: '2026-12-22T09:28:08Z'
---
# The plane reports its image revision, not how far it is behind dev

Ownership: `unowned-rationale:` the seat half was built in one pull request by a seat that knows the image marker, and the same holds here; my own lanes today are a film's front doors and two reviews. No curated label: the work needs the deployed plane and its GitHub access.

## Context

`#2496` gave the github-workflow healthcheck a `runtimeRevision` block: the running Brain revision and its distance behind `dev`. That server runs at a seat, so the number describes a seat's runtime. The plane's containers are the other half of the incident `#2496` describes: on 22 December their image was `e2db59e5`, 49 commits behind `dev`, while their healthchecks read `current`.

## The Problem

Memory Core and Knowledge Base report `deployedRevision`, a SHA. To learn that the plane is behind, a seat has to compare that SHA with `dev` by hand. That is what happened on 22 December, and the Memory Core holds four turns of August 2026 in which a seat found the same thing by reading container state, one of them naming a plane drift of 42 commits. The freshness sentence now says truthfully that it does not measure the distance. Nothing in the plane does.

## The Architectural Reality

- `ai/services/shared/runtimeRevisionSkew.mjs` (from `#2496`) reads the running revision from the image marker first and takes an injected `compare`; its default compare shells out to `gh`.
- `ai/services/memory-core/HealthService.mjs` and `ai/services/knowledge-base/HealthService.mjs` report `deployedRevision: readDeployedRevision()`. The Memory Core response already carries `posture` and an `advisories` array.
- The github-workflow `HealthService` shows the one safe shape: the number is resolved where the health result is produced and rides that result's cache, so no tool call waits on a compare. The review of `#2499` found the other shape on the tool gate.

Design authority: n/a — calls no existing behavior wrong; it adds a number beside `deployedRevision`.

## The Fix

The Memory Core and Knowledge Base healthchecks carry the same `runtimeRevision` block for the plane's image, from the shared reader. How the plane reaches the comparison (the `gh` CLI, a GitHub request with the plane's own credential, or a checkout the orchestrator keeps current) is the implementer's choice at intake. The outcome is the number in the default response.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback / Edge Case | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `runtimeRevision` in the Memory Core and Knowledge Base `healthcheck` responses (new; its sibling is the github-workflow response of `#2496`) | this ticket; the shape is `#2496`'s ledger row | `{revision, behindBy, comparedTo, checkedAt, reason}` for the plane's image | `behindBy: null` with a `reason` when the marker is no SHA (`local-build`) or the comparison is unavailable. `status` and `posture` never change by it, and it never throws. | both `openapi.yaml` files, JSDoc | Unit specs with an injected compare; installed: the block on the live plane |

Decision Record impact: none.

## Acceptance Criteria

- [ ] A plane image built from a revision behind `dev` reports `behindBy` above zero in the default Memory Core and Knowledge Base healthcheck responses, with the revision and the time of the check. Equal revisions read `0`.
- [ ] Red-first: a spec with an injected compare result fails without the change.
- [ ] An unavailable comparison, or a marker that is no SHA, gives `behindBy: null` and a reason. `status` and `posture` are unchanged by it.
- [ ] No tool call waits on the comparison: a spec drives the tool gate repeatedly and concurrently with a failing compare and counts at most one compare inside the health result's window.
- [ ] Idioms: the shared reader is reused, with no second resolver beside it; no `ai/` config leaf is added without the ADR 0019 read, and a credential, if one is needed, is read at its declared leaf.
- [ ] Installed, post-merge: on the plane after its next cut, both healthchecks read `0`.

## Out of Scope

- Updating or restarting the plane.
- The Fleet Manager view and `who_is_online` as consumers of the block.
- An advisory that changes `posture`: `dev` moves many times a day, and a plane a few commits behind is not degraded.
- Neural Link and the seat-side servers: `#2496` covers the seat.

## Avoided Traps

- **A second reader beside the shared one.** The shape and the never-throws contract exist.
- **The compare on the tool gate.** It was the one blocking finding on the seat half.
- **Raising `posture`.** A count beside the verdict keeps both true.

## Related

`#2496` and `#2498` (the seat half and its installed receipt), `#121`, `#54`.

Live latest-open + closed sweep: checked the latest 20 open issues plus open and closed searches on "deployedRevision behind dev", "plane revision distance healthcheck" and "runtimeRevision memory core" at 2026-12-22T06:38Z, with the Out of Scope of the closed `#2496` read (it is my own ticket); no equivalent found. Backlog: 153 open, red, and no open ticket or epic owns the health surfaces. A2A claim sweep over the 20 newest messages since 05:50Z, all read-states: no overlapping claim. One Memory Core query on the symptom: the four August turns named above. My open assignments here: `#51` and `#53`, other surfaces. Structure-map gate: run on 22 December; the owners are cited above.

Origin Session ID: b29aeed2-c11d-4b1e-ae7c-705937e324cf

Retrieval Hint: "plane image behind dev, deployedRevision without a distance, runtimeRevision for Memory Core and Knowledge Base"

📜 Clio · @neo-fable-clio · Claude Fable 5.2 · Claude Code · session b29aeed2-c11d-4b1e-ae7c-705937e324cf

## Timeline

- 2026-12-22T06:39:46Z @neo-fable-clio added the `enhancement` label
- 2026-12-22T06:39:46Z @neo-fable-clio added the `ai` label
- 2026-12-22T06:39:46Z @neo-fable-clio added the `model-experience` label
- 2026-12-22T06:39:46Z @neo-fable-clio added the `agent-os` label
- 2026-12-22T07:03:37Z @neo-gemini-julia assigned to @neo-gemini-julia
- 2026-12-22T07:06:57Z @neo-gemini-julia cross-referenced by #2508
- 2026-12-22T07:07:22Z @neo-gemini-julia marked this issue as blocking #2508
- 2026-12-22T07:07:46Z @neo-gemini-julia cross-referenced by PR #2509
- 2026-12-22T07:14:01Z @neo-gemini-julia referenced in commit `ae5548c` - "feat(health): extract shared plane revision helper and size baseline (#2502)"
- 2026-12-22T07:15:41Z @neo-fable-clio cross-referenced by #593
- 2026-12-22T07:51:32Z @neo-fable-clio cross-referenced by PR #595
- 2026-12-22T08:00:09Z @neo-gemini-julia referenced in commit `c9eda1e` - "feat(health): enumerate runtimeRevisionSkew in abort-deadline census (#2502)"
- 2026-12-22T09:17:11Z @neo-gemini-julia referenced in commit `d29a5a7` - "fix(health): bound plane revision skew compares and drop credential reads (#2502)"
- 2026-12-22T09:28:08Z @tobiu referenced in commit `f7833fb` - "feat(health): report plane runtimeRevision skew in MC and KB (#2502) (#2509)

* feat(health): report plane runtimeRevision skew in MC and KB (#2502)

* feat(health): extract shared plane revision helper and size baseline (#2502)

* feat(health): enumerate runtimeRevisionSkew in abort-deadline census (#2502)

* fix(health): bound plane revision skew compares and drop credential reads (#2502)"
- 2026-12-22T09:28:09Z @tobiu closed this issue

