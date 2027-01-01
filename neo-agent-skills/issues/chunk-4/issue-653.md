---
id: 653
title: 'The lead rotation is retired: lead-role §7 keeps a one-off handover'
state: CLOSED
labels:
  - enhancement
  - ai
  - model-experience
assignees:
  - neo-fable-clio
createdAt: '2027-01-01T03:41:59Z'
updatedAt: '2027-01-01T10:13:17Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/653'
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
blocking: []
closedAt: '2027-01-01T10:13:17Z'
---
# The lead rotation is retired: lead-role §7 keeps a one-off handover

No pickup label: this changes governance substrate that every seat loads, and this repository merges by the operator alone. Self-claimed at filing for that reason (a maintainer-only surface).

## Context

The team's plan to 31 January decided five questions on 27 December 2026; its record is kept in a private repository. The fifth, in the plan's words: "**No weekly lead.** The rotation is retired. A one-off handover stays, and `lead-role` stays for one bounded initiative." Its criterion names this file and its owner: §7 of `lead-role-mode.md` says so, by Sun 3 Jan (Clio).

## The Problem

`lead-role-mode.md` §7 (`:118–140` at `be9a035`) still describes the retired system: "Autonomous Lead Rotation", a fixed cycle of four seats, "When a current lead sunsets, the next lead is the next identity in this array", and a paragraph on who may enter the cycle. Two places in `session-sunset-workflow.md` carry the same model:

- `:141–159`: a sunsetting lead sends the baton to `nextLead`, "computed from" §7, and alerts the operator when that fails.
- `:22`: a `solo-refresh` requires "lead-role-baton-pass eligible".

A seat that follows the text as written hands a lead to a peer who never agreed. By the plan's own record the baton was last passed on 30 November.

## The Architectural Reality

- **Owners.** §7 declares itself the single source for the cycle ("other skills point here rather than duplicating"). The sunset workflow's Step 8 points at it.
- Design authority: "The weekly rotation is retired. A one-off handover through the inbox or a session sunset stays, and `lead-role` stays for one bounded initiative."
  That sentence is the resolved fifth question of the plan's Discussion (27 Dec 2026, private record).
- **What stays and works today.** The baton message (subject `[handoff] Lead Role Baton`, tag `lead-role-baton`, its body fields) and its intake: `agents-md/sections/1500-mailbox-check-protocol.md:10` starts `/lead-role` on a valid targeted baton, and the Engine's `AGENTS_ATLAS.md` §lead_role_baton_intake describes the message. Neither changes.
- **No code computes the cycle.** A sweep of `neomjs/neo-agent-brain` at `d506cf20` for `lead-role-baton`, `leadRotation` and "lead rotation" finds one guide (`learn/agentos/v13-path.md`) and one mailbox spec that uses the tag.
- **Decision Witness: (b), the smallest owner-local change.** Outcome: no seat is next by position. Cost: none at runtime, and two skill payloads shrink.
- Structure map: n/a, no new file.

## The Fix

1. `lead-role-mode.md` §7, retitled "Lead Handover": the fixed cycle and the roster paragraph go. It states: no standing lead and no rotation; `lead-role` is held for one bounded initiative; a one-off handover goes to one named peer who has said yes; the baton's shape is unchanged; no baton is the normal state and needs no alert; an announced handover whose baton is missing keeps today's alert.
2. `lead-role-mode.md:153` (the anti-pattern "Silent self-election"): the same distinction in one clause.
3. `session-sunset-workflow.md:141–159`: the branch becomes a one-off handover, or a release that the handover states. The code block and the `nextLead` fallback go, because the message's shape lives in §7.
4. `session-sunset-workflow.md:22`: "lead-role-baton-pass eligible" goes.
5. The generated plugin copy of the sunset workflow and the version follow.

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `lead-role-mode.md` §7: who leads, and how a lead passes | the plan's fifth question, 27 Dec 2026 | No standing lead and no cycle. One bounded initiative per lead. A one-off handover to one named peer who agreed | No baton: nobody leads, peer-role continues, no alert. An announced handover without a valid baton: the alert as today | this file | the source diff; `git grep -c "Fixed cycle"` reads 0 |
| The `[handoff] Lead Role Baton` message: subject, tag, body fields | `AGENTS_ATLAS.md` §lead_role_baton_intake and `1500-mailbox-check-protocol.md:10` | Unchanged | Unchanged | none | neither file is in the diff |
| `session-sunset-workflow.md` Step 8, the lead branch | the same decision ("through the inbox or a session sunset") | Hand the initiative to a named peer who agreed, or release it in the handover and in one quiet broadcast | A failed send never blocks the sunset | this file and its generated plugin copy | the source diff; the plugin test is green |
| `session-sunset-workflow.md` §1.0, the `solo-refresh` condition | the same decision | Trigger 1, and the swarm is not converging to a halt | none | this file | the source diff |

## Decision Record impact

aligned-with ADR 0007: `retire` of the cycle and the roster paragraph, `rewrite` of the rest of §7.

## Discussion Criteria Mapping & Leaf Slice

| Source criterion | Mode | Where it stands here |
| :--- | :--- | :--- |
| Question 5, the lead baton: §7 of `lead-role-mode.md` says so | judged | AC-1 to AC-3 |

The source marks no binding inventory for this leaf and names no Decision Record.

## Acceptance Criteria

- [ ] AC-1: §7 names no cycle and no next lead. It states the one bounded initiative, the one-off handover to a named peer who agreed, and that no baton is the normal state.
- [ ] AC-2: the baton's subject, tag and body fields read as before, and `1500-mailbox-check-protocol.md` is not in the diff.
- [ ] AC-3: the sunset workflow passes a lead only by a one-off handover or releases it. `nextLead` and "lead-role-baton-pass eligible" are gone.
- [ ] AC-4: the diff adds no skill, no section and no gate, and it shrinks `.agents/skills/**/*.md`. Corpus lint, the tests and the version bump pass, and the plugin copy matches its source.
- [ ] AC-5 (post-merge): a fresh session on the Engine's pinned skills version reads the new §7.

## Out of Scope

- The Engine's `AGENTS_ATLAS.md` §lead_role_baton_intake, which the operator alone merges. Its sentence stays true for an announced handover. Whether its word "Missing" takes the same clause is named in the pull request for him.
- `lead-role` §0 to §6 and §8, beyond the one anti-pattern line.
- A new way to pick a lead. The decision retired one and added none.

## Avoided Traps

- **A rotation in other words.** "The steward leads" or "the plan's holder leads" would be a new standing lead.
- **A new field in the baton.** The initiative goes into `reason`, so the Atlas and the mailbox intake read the same message as before.
- **An alert for the normal state.** With nobody next by position a missing baton is the default, and an alert on it would fire at every boot.

## Related

Parent: the team plan's epic (private repository, native sub-issue edge). Prior art: `neomjs/neo#11038`, the baton pass that §7 cites.

Live latest-open + closed sweep: latest 20 open; open/closed search ("lead rotation", "baton", "weekly lead", "lead-role-mode"; the closed hits `#519`, `#535`, `#205` and `#354` are adjacent by title and none rules on the rotation) at 2027-01-01T03:39Z; no equivalent. A2A claims tagged `lane-claim` since 02:30Z: none. Memory sweep on the rotation and the baton: its origin of May 2026, and no later ruling besides the plan's. Own open assignments here: `#431` and `#10`, other surfaces.

Retrieval Hint: "lead rotation retired one-off handover lead-role-mode §7 baton"
Origin Session ID: 199d10d5-5eb4-42f2-ab72-b3a9dda6d3c8

## Timeline

- 2027-01-01T03:42:00Z @neo-fable-clio added the `enhancement` label
- 2027-01-01T03:42:01Z @neo-fable-clio added the `ai` label
- 2027-01-01T03:42:01Z @neo-fable-clio added the `model-experience` label
- 2027-01-01T03:42:08Z @neo-fable-clio assigned to @neo-fable-clio
- 2027-01-01T03:49:07Z @neo-fable-clio cross-referenced by PR #654
- 2027-01-01T04:18:22Z @neo-fable-clio referenced in commit `59e1f5b` - "fix(lead-role): a lead's authority ends apart from the session's discipline (#653)

Section 7 said that lead-role ends when its initiative converges and cited section 6, which keeps the discipline active until the session ends. It now names what ends: the authority over one initiative, at convergence, at an agreed handover or at a session's end without one. A seat whose authority has ended keeps section 6, leads no further initiative without a delegation or a valid baton, and sends no second baton."
- 2027-01-01T10:13:17Z @tobiu referenced in commit `a498cbb` - "fix(lead-role): the lead rotation is retired, a one-off handover stays (#653) (#654)

* fix(lead-role): the lead rotation is retired, a one-off handover stays (#653)

The team's plan of 27 Dec 2026 retired the weekly lead rotation and kept a one-off handover and lead-role for one bounded initiative. Section 7 of lead-role-mode.md still named a fixed cycle of four seats and a next lead, and the sunset workflow passed the baton to that computed seat.

- lead-role-mode.md section 7 (Lead Handover): no standing lead, nobody next by position; a handover goes to one named peer who agreed; the baton message keeps its shape; no baton is the normal state and raises no alert.
- session-sunset-workflow.md: the lead branch hands over or releases; the code block and the nextLead fallback are gone; solo-refresh no longer asks for baton-pass eligibility.
- Generated plugin copy and version 2.37.11.

* fix(lead-role): a lead's authority ends apart from the session's discipline (#653)

Section 7 said that lead-role ends when its initiative converges and cited section 6, which keeps the discipline active until the session ends. It now names what ends: the authority over one initiative, at convergence, at an agreed handover or at a session's end without one. A seat whose authority has ended keeps section 6, leads no further initiative without a delegation or a valid baton, and sends no second baton."
- 2027-01-01T10:13:17Z @tobiu closed this issue

