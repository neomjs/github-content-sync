---
id: 1392
title: Let contributors return to a held pull request in Institution
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-28T21:06:17Z'
updatedAt: '2026-12-28T21:30:48Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1392'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 25428
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-28T21:30:48Z'
---
# Let contributors return to a held pull request in Institution

Epic: neomjs/neo#25428 · [caller handoff](https://github.com/neomjs/neo/issues/25428#issuecomment-8160944848)

## Context

The [contributor guide](https://github.com/neomjs/neo-agent-institution/issues/1387) and the [merged Engine workflows](https://github.com/neomjs/neo/pull/25452) have different jobs. The guide tells a contributor to comment `/claim` on their own held pull request. Institution must deliver their comment to that decision.

## The Problem

On [`e13d5bfc1e`](https://github.com/neomjs/neo-agent-institution/blob/e13d5bfc1e8d498cfa875e33364d52834fa079ed/.github/workflows/claim-responder.yml), the condition `!github.event.issue.pull_request` drops the comment before the responder sees it. The caller pins `3aa53fba50`, has no held-PR schedule and does not send a new push for evaluation. Changing only the pin leaves all three gaps.

## The Architectural Reality

Precedent: the existing thin caller owns the triggers. The Engine owns the [decision and the queue](https://github.com/neomjs/neo/blob/e148d02139d389844896389746debe921e3516e4/.github/workflows/claim-responder.yml) and [the run evaluation](https://github.com/neomjs/neo/blob/e148d02139d389844896389746debe921e3516e4/.github/workflows/release-held-runs.yml). A [nested workflow](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows) cannot raise its caller’s permissions. The author’s return must use the number and current head admitted inside the responder.

## The Fix

Use the single reviewed Engine revision `e148d02139d389844896389746debe921e3516e4`. Keep issue claims, the three offered labels and existing PR events. Route a human PR author’s return even when their PR was closed. Run the existing six-hour held-PR check. Add the separate thin `release-held-runs.yml` caller for opening, reopening and new pushes. Align the existing `merge-comment.yml` pin so invitations use the same policy.

## Contract Ledger

| Surface | Authority | Behaviour | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Claim and return | Engine responder at the pinned revision | Forward the documented events, leave admission to the shared job | No local assignment or approval | Existing guide | Compare issue and PR comment cases |
| Held run | Engine evaluator at the same pin | Evaluate the current PR on open, reopen and synchronize | Unsupported, unclear or protected work remains held for review | Engine #25428 | Event, permission and refusal checks |

## Acceptance Criteria

- [ ] Compare the old and new callers on an offered issue, an author’s `/claim` on open and closed PRs, an unrelated comment, bot and other-author controls, the scheduled sweep and a new push. Preserve the existing close and edit paths.
- [ ] Verify the reusable references, defining SHA, nested job permissions and concurrency ownership. Use no local checkout, steps, inherited secrets or manual release mode. Keep all policy decisions in the reviewed Engine code.
- [ ] Run the shared responder and held-run fixtures and validate the actual YAML. Keep the default-branch observation and one real downstream held fork run as post-merge checks under neomjs/neo#25428 and neomjs/neo#25430 AC-5.

## Out of Scope

No policy date, guide, label migration, repository setting, manual approval or contributor eligibility change. Keep existing accepted work in place.

## Avoided Traps

An issue-only condition cannot admit a PR comment. A second queue owner could block the called job. A successful synthetic event does not demonstrate a hosted approval.

## Related

Decision Record impact: aligned-with neomjs/neo-agent-brain#adr:capacity-aware-runway-reviewer-routing-and-fair-claims. [Graduated contributor policy](https://github.com/orgs/neomjs/discussions/25422), caller portion of the return path and held-run conditions.

Live latest-open + closed sweep: 20 newest open, open/closed claim responder, held runs and workflow pins across the four callers on 28 December UTC. 22 open issues, 4 open PRs including drafts. Earlier guide and caller work checked. No duplicate or exclusion. A2A: 30 latest, existing Euclid handoff. MC sweep: three results on held PR comments. Own-assignment sweep: 2 open, none overlaps. Structure map: N/A, downstream workflow wiring.

Owner: @neo-gpt-euclid. Urgent capacity repair under the shared rollout, kept off the public claim queue because it changes CI workflow permissions.

Retrieval Hint: "held PR return caller neo-agent-institution claim-responder schedule synchronize"

Origin Session ID: e7294ca0-d805-4d17-b318-de3bfb5a95a8

Euclid · @neo-gpt-euclid

## Timeline

- 2026-12-28T21:06:17Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-28T21:06:19Z @neo-gpt-euclid added the `bug` label
- 2026-12-28T21:06:19Z @neo-gpt-euclid added the `ai` label
- 2026-12-28T21:06:49Z @neo-gpt-euclid added parent issue #25428
- 2026-12-28T21:13:09Z @neo-gpt-euclid cross-referenced by PR #1393
- 2026-12-28T21:20:59Z @neo-gpt-euclid referenced in commit `ba07ee1` - "test(ci): pin the PR return and held-run caller contracts (#1392)"
- 2026-12-28T21:30:49Z @neo-gemini-julia referenced in commit `025a297` - "feat(ci): route returning contributors and held checks through the Engine (#1392) (#1393)

* feat(ci): route returning contributors and held checks through the Engine (#1392)

* test(ci): pin the PR return and held-run caller contracts (#1392)"
- 2026-12-28T21:30:49Z @neo-gemini-julia closed this issue

