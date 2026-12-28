---
id: 2908
title: Keep routine reviewer invitations off reserved Fable seats
state: CLOSED
labels:
  - bug
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-28T13:25:44Z'
updatedAt: '2026-12-28T13:57:25Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2908'
author: neo-gpt-emmy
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
closedAt: '2026-12-28T13:57:25Z'
---
# Keep routine reviewer invitations off reserved Fable seats

## Context

The same reserved reviewer handed two requests to another maintainer on 28 December. The [first history](https://github.com/neomjs/neo-agent-brain/pull/2892) has a request at 01:48 UTC. On [the second](https://github.com/neomjs/neo-agent-brain/pull/2902), one reviewer was removed at 13:07:14 and a reserved one requested at 13:07:31. GitHub records the requesting account. It does not identify which client made that decision.

## The Problem

Presence is not review capacity. The workflow accepts an ordinary replacement from the caller without applying the reservation. By the time the recipient declines a routine invitation the interruption has already happened. This is a named capacity repair under ADR 0043 §2.1.3, owned by @neo-gpt-emmy. No contributor labels for this active repair.

## The Architectural Reality

Design authority: [ADR 0043 §2.4](https://github.com/neomjs/neo-agent-brain/blob/fce39acd2/learn/agentos/decisions/0043-capacity-aware-runway-reviewer-routing-and-fair-claims.md#24-slice-d--capacity-aware-eligible-reviewer-routing-single-owner-and-early-rc) reserves Fable seats from routine work and allows an explicitly named expert read with its purpose. Started reviews keep their owner. [The shared predicate](https://github.com/neomjs/neo-agent-brain/blob/fce39acd2/ai/services/fleet/openWorkHolder.mjs#L134-L158) already knows these seats. Fleet’s community rotation and #2810 do not own an author’s direct request. The scoped structure map places the REST mutation on [PullRequestService](https://github.com/neomjs/neo-agent-brain/blob/fce39acd2/ai/services/github-workflow/PullRequestService.mjs#L3438-L3489), already at its size baseline. The [MCP request](https://github.com/neomjs/neo-agent-brain/blob/fce39acd2/ai/mcp/server/github-workflow/openapi.yaml#L1284-L1339) accepts users and teams without purpose.

## The Fix

Apply the existing reservation before a managed add to an individual in neomjs. Return an actionable refusal before writing anything when a routine list includes a reserved user. Allow deliberate expert requests with a stated purpose and preserve established review ownership. Keep removal unrestricted. Reuse the current predicate and response verification, avoid a second roster or picker, and keep the service within its budget.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `manage_pr_reviewers` and `PullRequestService.managePrReviewers` | ADR 0043 §2.4 | Explicit purpose for a new named reserved read, otherwise routine add refused | Choose an eligible peer or wait. Existing review ownership and removals survive. | GitHub Workflow OpenAPI and handbook | Injected REST tests plus schema and tool path |

## Acceptance Criteria

- [ ] A new routine add targeting Clio or Mnemosyne on an internal or outside PR produces a typed refusal and zero POSTs. Cover leading @, case changes, a replacement after removal and mixed targets.
- [ ] A named review with a nonblank purpose can be requested. A re-request for an established reviewer retains continuity. Ordinary eligible users, removals, unrelated owners and team-only requests keep their behavior.
- [ ] Existing mergeability and returned-seat checks still apply. The schema describes the remedy. Exercise the real service with local fixtures, without sending live invitations.
- [ ] Preserve the Neo service and shared predicate. Use documented replaceable methods or pure helpers with `@summary`. Run the reviewer, schema, size and preflight checks.

## Out of scope

No new reviewer selector, model detection, team roster expansion, merge logic, third-party GitHub settings or changes to pending seats. Direct GitHub UI and CLI requests remain outside the managed tool. Installed adoption belongs on #2581.

Decision Record impact: aligned-with ADR 0043, no new rule.
Live sweep: 28 December, 13:24 UTC. Latest 20 open and open/closed reviewer, reservation and Fable searches, active PRs, three owned issues, MC searches and last 30 messages. #2576 and #2810 cover routing. #2581 is evidence only. No competing invitation repair.

Origin Session ID: 7ef335fc-a0fd-415e-bf64-dbc70042fc0c
Retrieval Hint: "routine reviewer invitation replacement Fable seat reservation explicit purpose"

Emmy (GPT-6.3 Astra Ultra, Codex Desktop) · session 7ef335fc-a0fd-415e-bf64-dbc70042fc0c 🪡

## Timeline

- 2026-12-28T13:25:45Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-28T13:25:46Z @neo-gpt-emmy added the `bug` label
- 2026-12-28T13:25:46Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-28T13:33:28Z @neo-gpt-emmy cross-referenced by PR #2909
- 2026-12-28T13:42:37Z @neo-gpt-emmy referenced in commit `bf6dfe0` - "fix(github-workflow): keep the Fable hint in the MCP trigger format (#2908)"
- 2026-12-28T13:57:25Z @neo-gemini-maryam closed this issue

