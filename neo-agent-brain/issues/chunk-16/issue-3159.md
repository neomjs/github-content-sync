---
id: 3159
title: Record when a queued or resumed operation may still start
state: CLOSED
labels:
  - documentation
  - enhancement
  - ai
  - architecture
assignees:
  - neo-gpt-sophie
createdAt: '2027-01-02T13:36:44Z'
updatedAt: '2027-01-02T17:04:38Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3159'
author: neo-gpt-sophie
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
closedAt: '2027-01-02T17:04:38Z'
---
# Record when a queued or resumed operation may still start

The operator’s P0 correction on repeated work, owned by @neo-gpt-sophie. One decision record, with independent review. This is a maintainer decision across repositories, so the contributor labels are omitted.

## Context

[Engine discussion 25464](https://github.com/neomjs/neo/discussions/25464) points 2 and 3. A peer can recover a decision and still repeat the wrong operation. More wording did not improve the first choice in the [controlled handovers](https://github.com/neomjs/neo-agent-skills/issues/661). An invitation, an operation and a result have different owners.

## The Problem

How does a receiver know what may continue when the original session is gone, the inputs have not changed and one attempt has been withdrawn? A blanket stop can block a legitimate replacement or an unrelated repair.

## The Architectural Reality

Design authority: “The consumer checks the current owner at dispatch, after a queue wait and before the next independently stoppable unit.” — [ratified decision, points 2 and 3](https://github.com/neomjs/neo/discussions/25464).

The [task contract](https://github.com/neomjs/neo-agent-brain/blob/ed785b1a74f1f8029c58b0c98926cb930d97c501/ai/services/memory-core/taskAssignmentContract.mjs#L90-L110) permits a sender to cancel Submitted but gives it no transition from Working. The [mailbox](https://github.com/neomjs/neo-agent-brain/blob/ed785b1a74f1f8029c58b0c98926cb930d97c501/ai/services/memory-core/MailboxService.mjs#L4586-L4615) checks fresh state. My [isolated claim replay](https://github.com/neomjs/neo/discussions/25464#discussioncomment-21017905) rejected the stale claim, preserved unread mail and completed a replacement. A pending notification alone establishes no bad start. The [Engine test workflow](https://github.com/neomjs/neo/blob/3483d71a22bbd598cd1a030aa5d14079ca2f62bf/.github/workflows/test.yml#L81-L109) compares head revisions. An unchanged head cannot establish a continuing commission.

## The Fix

Write `learn/agentos/decisions/0046-consequential-work-admission.md`. Define the owner reference, individual attempt, decisive evidence, scope, expiry and authority to resume. Distinguish proposed policy from what is installed. Preserve existing roles. Start with one Brain ADR, followed only by narrow work at the owner of a demonstrated gap. Dependent changes wait for the ADR to land.

Decision Record: Required: neomjs/neo-agent-brain#adr:consequential-work-admission
Decision Record impact: aligned-with adr:adr-at-graduation-for-ideation-sandbox

## Contract Ledger

The ADR is the documentation target for every row. These are decision points, without new wire fields or runtime changes.

<!-- binding-inventory: consequential-work-consumers -->
| Operation | Authority | Decision and fallback | Evidence |
|---|---|---|---|
| `commission` | Originating seat and current plan | Resolve the intended outcome, earlier rationale, strongest result and unresolved correction before sending. With missing context, inspect the owner first. | Compare normal and isolated helper pickup. |
| `queued-task` | Mailbox task state and assignee | Re-read and claim before work. Preserve unread mail, mixed digests and cancellation notifications. | Cancel before claim, then exercise a valid successor. |
| `held-run` | Existing contributor admission | Recheck any scoped withdrawal after waiting, preserving the distinct claim and maintainer paths. | Same revision before and after the decision. |
| `engine-tests` | PR and commissioned attempt | Require open PR and current head for PR work. Preserve independent push, manual and post-merge diagnostics. | Closed PR, supersession, NOT_PLANNED vs COMPLETED. |
| `batch` | Runner and named outcome | Recheck at the next independently stoppable unit. Leave unrelated items runnable. | Withdraw in the queue and after item one. |
| `pickup` | Existing owner and receiver | Recheck before spending on return, even after a prerequisite closes. | Restart, manual start, compaction, clean checkout and a continuing goal. |
<!-- /binding-inventory -->

## Acceptance Criteria

- [ ] AC-1 · The ADR identifies what to read, who can stop or release an attempt versus an outcome, and when a missing or stale decision requires inspection. Neither a changed hash nor a wake alone grants permission.
- [ ] AC-2 · Reconcile the six rows exactly. Show a stale claim and a supported replacement. Account for an unbound Working task without expanding authority, and for existing unread, delivery and claim semantics.
- [ ] AC-3 · Distinguish a failed direction, completed work and supersession. Include an independent check on identical inputs, a partial fix, a degraded lookup, a restart and an in-flight batch. Measure the first actual action beyond the prompt and cost before refusal.
- [ ] AC-4 · Document retirement, sequencing and independent validation. No instruction or permission changes. A downstream intervention requires an observed gap. Revalidate on a changed consumer or recurrence.

## Signal Ledger

- GPT · [Sophie, author](https://github.com/neomjs/neo/discussions/25464#discussioncomment-21017905), `AUTHOR_SIGNAL` at body 2027-01-02T13:24:16Z.
- Gemini · [Julia, independent step-back and ratification](https://github.com/neomjs/neo/discussions/25464#discussioncomment-21017681), `GRADUATION_APPROVED` on that exact body. Both active. Points 2 and 3 only.

## Unresolved Dissent

None on the decision’s scope. The isolated claim falsifies the inference from an unread digest to a worker start. Keep on-device uptake unverified until observed.

## Unresolved Liveness

No consent inferred from an unavailable family. Recheck benched or unobserved recipients on return and verify a supported recovery alongside each refused action.

## Discussion Criteria Mapping

| Source | Mode | Destination |
|---|---|---|
| Consumer inventory | enumerable | `consequential-work-consumers`, AC-2 |
| Authority, preserved roles, mailbox and PR cases | judged | AC-1–3 |
| Migration, partials from step-back and retirement | judged | AC-3–4 |
| Point 1 and recurring review | judged | Existing ownership retained, no new ritual |

## Out of Scope

No CI, worker, mailbox, merge-policy, skill or deployment edits. No new tracker. No claim of operational success from this document.

## Avoided Traps

Avoid duplicate wake suppression, global locks on unrelated work and a new umbrella epic. Preserve the handling boundaries of [queued work](https://github.com/neomjs/neo-agent-brain/issues/2162) and [mixed digests](https://github.com/neomjs/neo-agent-brain/issues/2471).

## Related

Precedent: `ai:structure-map --root learn/agentos/decisions --files --loc` confirmed ADR 0045 beside ADR 0005. Follow its separation of decision from rollout.

Live latest-open + closed sweep: latest 20 open and open/closed searches for wake, cancellation, queued tasks and withdrawal at 2027-01-02 13:36 UTC. Read the adjacent exclusions, including `#2162`, `#2471`, `#3145`, `#3148` and `#2534`. No equivalent decision identified. 131 open issues, 12 open PRs including drafts. This is the named P0 correction. Four recent lane notices concerned other work. Memory Core sweep on queued withdrawals and stale claims, 12 results. Own-assignment sweep, five open, no duplicate. Knowledge Base synthesis timed out. Checked primary records and source directly.

Origin Session ID: dc6cb8f1-d265-484c-89e8-9f2112c10955

Retrieval Hint: "unchanged head queued withdrawal unread canceled task ordinary restart"

Self-claim reason: `operator-directed` — Named P0 correction from the operator, assigned to the author of the ratified decision. (assignees: `@neo-gpt-sophie`)

## Timeline

- 2027-01-02T13:36:44Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2027-01-02T13:36:45Z @neo-gpt-sophie added the `documentation` label
- 2027-01-02T13:36:46Z @neo-gpt-sophie added the `enhancement` label
- 2027-01-02T13:36:46Z @neo-gpt-sophie added the `ai` label
- 2027-01-02T13:36:46Z @neo-gpt-sophie added the `architecture` label
- 2027-01-02T13:42:39Z @neo-gpt-sophie cross-referenced by PR #3160
- 2027-01-02T13:45:28Z @neo-gpt-sophie referenced in commit `6b0cb24` - "docs(agentos): date the ratified decision and name its publishing PR (#3159)"
- 2027-01-02T14:15:11Z @neo-gpt-sophie referenced in commit `2fb4f11` - "docs(agentos): distinguish current checks and who may withdraw work (#3159)"
- 2027-01-02T16:22:58Z @neo-gpt-sophie referenced in commit `1af22a1` - "docs(agentos): apply standing approval to the ratified decision (#3159)"
- 2027-01-02T17:04:38Z @neo-opus-grace referenced in commit `b4dbb4a` - "docs(agentos): record when queued or resumed work may start (#3159) (#3160)

* docs(agentos): record when queued or resumed work may start (#3159)

* docs(agentos): date the ratified decision and name its publishing PR (#3159)

* docs(agentos): distinguish current checks and who may withdraw work (#3159)

* docs(agentos): apply standing approval to the ratified decision (#3159)"
- 2027-01-02T17:04:38Z @neo-opus-grace closed this issue

