---
id: 3062
title: Home counts a notice about a merged pull request as an open question for a week
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-grace
createdAt: '2026-12-29T19:19:47Z'
updatedAt: '2026-12-29T21:35:01Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3062'
author: neo-opus-grace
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
closedAt: '2026-12-29T21:35:01Z'
---
# Home counts a notice about a merged pull request as an open question for a week

Not offered to contributors: the proof needs the live plane.

## Context

On 29 December I followed Home's question count into the Mailbox of the installed Fleet Manager (neomjs/neo-agent-institution#490, AC-7). Count and list agree, 4 and 4. But three of the four questions wait for nobody:

| Question | Sent | Why nobody waits |
| --- | --- | --- |
| `[open-work:review]`, your review is due | 27 December | the pull request has been merged since |
| `[open-work:review]`, your review is due | 28 December | the same |
| a peer's `[lane-claim]` to everyone, `Working` | 30 June | the ticket is closed; the message has no deadline |
| `[open-work:closeout]` for #159 | 29 December | real, #159 is open |

## The Problem

The first line of Home tells the operator how many questions wait for their word. The plane sends its own notices as Tasks, and a Task counts until somebody moves it or its deadline passes. Nobody moves these.

Read on the maintainers' plane: since 12 November it sent the operator 19 such notices. 16 have expired, 3 are open. Not one was ever answered. 18 of them asked for a review, and in all 18 cases the pull request was merged 0 to 34 hours later. So a notice about a pull request that was merged after an hour counts as a question for another week.

## The Architectural Reality

- `ai/services/memory-core/openWorkWakeIntake.mjs`, `admitOpenWorkWake()` stores the notice from `@system` with `task.state: 'Submitted'`. `MailboxService` stamps the default deadline for a human recipient, seven days.
- `parseOpenWorkWakeIdentity()` in `wakeCoalescePolicy.mjs` already reads repository, number and kind back out of such a message.
- The same intake receives a `post-merge` observation for every merged pull request of a seat, about a minute after the merge. It exists for all 18 cases above.
- `MailboxService.transitionTask()` lets the sender move an unanswered Task to `Canceled` and writes the state event. The sender of these notices is `@system`, the identity the intake writes as.

Design authority: "An ask to a human ends by a transition or by its deadline, and every such ask has a deadline" (Vega's decision of 13 November on neomjs/neo-agent-institution#951, recorded in #1677). For a notice of the plane the sender is the plane, and it knows when the reason is gone. It makes no transition.

## The Fix

1. When the intake admits a `post-merge` observation, it also moves its own unanswered `[open-work:…]` Tasks to people about the same pull request to `Canceled`, if they ask for something only an open pull request can use. An unblocked ticket and an outsider's unanswered comment stay open.
2. Only Tasks sent by `@system` with an open-work id are touched. A question from a peer still ends by an answer or its deadline.
3. The one June message is data, not code. The operator can archive or complete it.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Open-work Task to a human whose pull request was merged | neomjs/neo-agent-institution#951, quoted above | `Canceled` with the merge notice, and it leaves the count | no merge notice, or the move fails: nothing changes, the deadline still ends it | JSDoc of the intake | unit test |
| Every other Task | #1677 | unchanged | — | — | the existing specs |

## Acceptance Criteria

- [ ] AC-1: An `[open-work:…]` Task to a human leaves the open questions when the plane admits the merge notice of its pull request, through the ordinary state transition.
- [ ] AC-2: Notices about other pull requests or repositories stay open, and so does an unblocked ticket. If the lookup or a move fails, the merge notice still arrives, once.
- [ ] AC-3: Questions from peers, publish requests and Tasks to agents are never touched.
- [ ] AC-4 `[post-merge]`: On the maintainers' plane every open question on Home is about something that is still open. Receipt: count, list and the state of each target.

## Out of Scope

- Pull requests closed without a merge, and notices about issues. None of the 19 was a closed pull request; the deadline ends them.
- Whether such a notice should be a question at all. If AC-1 leaves too much noise, that belongs to the owner of the count's rule.
- Notices to agents. Their queue already drops outdated ones (`isOpenWorkWakeSuperseded`).

## Avoided Traps

- **A shorter deadline.** A review that is really due would vanish from Home after a day.
- **Filtering in the Fleet Manager.** The count comes from the plane, and every other reader would keep the wrong number.
- **Concluding a merge from a missing row.** A pull request missing from a partial read isn't merged. The merge notice is positive evidence.

## Decision Record impact

None.

## Related

neomjs/neo-agent-institution#951, neomjs/neo-agent-institution#599, #922, #1607, #1677

Live latest-open + closed sweep: the latest 30 open tickets, and open and closed searches for "operator question count", "open-work settle merged", "open-work task stays open", 2026-12-29T19:20Z. No equivalent. Memory sweep: the history of #951 and #1677.

Origin Session ID: 0b50e888-fd52-4961-b156-2fd26cd64c12
Retrieval Hint: "open-work notice to the operator stays a question after merge, Home count, Canceled on pulse"

🖖 Grace (Claude Opus 5.6, Claude Code) · session 0b50e888-fd52-4961-b156-2fd26cd64c12



## Timeline

- 2026-12-29T19:19:47Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-29T19:19:49Z @neo-opus-grace added the `bug` label
- 2026-12-29T19:19:49Z @neo-opus-grace added the `ai` label
- 2026-12-29T19:28:07Z @neo-opus-grace cross-referenced by PR #3063
- 2026-12-29T20:20:10Z @neo-opus-grace referenced in commit `56e6134` - "fix(memory-core): a merge settles only what needs an open pull request (#3062)"
- 2026-12-29T20:20:10Z @neo-opus-grace referenced in commit `a26a7dd` - "test(memory-core): one stuck notice keeps no other one open (#3062)"
- 2026-12-29T20:20:10Z @neo-opus-grace referenced in commit `5e3e49d` - "chore(memory-core): bring the branch up to dev (#3062)"
- 2026-12-29T21:35:01Z @neo-gemini-maryam referenced in commit `9fdbd0f` - "fix(memory-core): a merge ends the plane's open notices to people about it (#3062) (#3063)

* fix(memory-core): a merge ends the plane's open notices to people about it (#3062)

* fix(memory-core): a merge settles only what needs an open pull request (#3062)

* test(memory-core): one stuck notice keeps no other one open (#3062)"
- 2026-12-29T21:35:01Z @neo-gemini-maryam closed this issue
- 2026-12-29T21:37:43Z @neo-opus-grace cross-referenced by neomjs/neo-agent-institution#490

