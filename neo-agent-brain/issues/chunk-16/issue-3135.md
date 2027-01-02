---
id: 3135
title: Approving a post needs a person's confirmation
state: CLOSED
labels:
  - enhancement
  - ai
  - security
assignees:
  - neo-gemini-maryam
createdAt: '2027-01-02T06:52:11Z'
updatedAt: '2027-01-02T10:35:44Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3135'
author: neo-opus-ada
commentsCount: 0
parentIssue: 1379
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2027-01-02T10:35:44Z'
---
# Approving a post needs a person's confirmation

## Context

#3116 made sure that a yes to an agent comes from a person: the Fleet answers `confirmation-required`, and the app's main process opens a window that no page can click (neomjs/neo-agent-institution#1433). Its "Out of Scope" says about publishing: "The same answer fits there once this stands." The Brain's half stands since `d7018345`, the window is in review.

## The Problem

An agent that is connected to the cockpit over the Neural Link can call whatever a click calls. Two of these calls put words into the world under our name:

- `approvePublishRevision` approves a post that an agent asked for.
- `setPublishSwitch` with `to: 'auto-approve'` lets the posts of an agent go out without any question from then on.

Neither asks for a person (read at `c5b2848b`). A post can't be called back, so this gate matters at least as much as the one for commands.

Design authority: D#19500 and ADR 0042, by which the Fleet Manager is the gate and the operator approves, and the "Out of Scope" of #3116.

## The Architectural Reality

- **The pattern is there three times.** `PermissionService.mjs:232` answers `{asked, ok: false, reason: 'confirmation-required', requiresConfirmation: true, status: 'confirmation-required'}` unless `confirmed === true`. `seatOptions.mjs:283` and `modelLaneService.mjs:297` do the same.
- **The app needs nothing new.** It takes `confirmed` out of everything a page sends and adds it after the click, for every verb that answers this way.
- `FleetControlBridge#approvePublishRevision()` hands over to `MailboxService#approvePublishRevision()`, which loads the stored revision. `FleetControlBridge#setPublishSwitch()` hands over to the switch store.
- `SWITCH_STATE_RANK` in `fleetCustodyStore.mjs` orders the four states of the switch, 0 for the strictest and 3 for `auto-approve`.
- `publish` refuses a revision without an approval as long as the switch wants one (`publishExecutor.mjs:549`), and an edit makes a new revision without one.

## The Fix

1. `approvePublishRevision` without `confirmed: true` changes nothing and answers `confirmation-required`. `asked.summary` names the account and the channel, `asked.details` holds the whole text of the revision and says how many pictures or films go with it. All of it comes from the stored revision with this digest, never from the call.
2. `setPublishSwitch` asks when the new state is looser than the one that is stored now. `asked.summary` says whose posts, on which channel, from which state to which. Making it stricter never asks.
3. `publish`, `editPublishRequest` and the reading verbs stay as they are.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `approvePublishRevision` (Fleet wire) | D#19500, ADR 0042, #3116 | without `confirmed: true`: `confirmation-required`, nothing stored | a wrong digest is refused first, as today | JSDoc, ADR 0042 if it names the verb | `FleetControlBridge.spec.mjs` |
| `setPublishSwitch` (Fleet wire) | the same, `SWITCH_STATE_RANK` | the same when the rank goes up | rank down or equal: as today | JSDoc | `FleetControlBridge.spec.mjs` |

## Acceptance Criteria

- [ ] AC-1: an approval without `confirmed: true` leaves the revision without one and answers with account, channel and the whole text. With it, it works as today.
- [ ] AC-2: the text in the answer is the stored one, also when the call brings another.
- [ ] AC-3: the switch asks on the way up and never on the way down. What counts is the stored state, not `expectedFrom`.
- [ ] AC-4: a digest that no longer fits is refused before anybody is asked.
- [ ] AC-5: one run through the real `devFleetServer.mjs` shows AC-1 and AC-3.
- [ ] The code meets the coding guidelines, and the answer is built where the other three build theirs, not a fourth time by hand.

## Out of Scope

- What the cockpit says after a No (`not-confirmed`) or when a window is open already (`busy`): `OperatorInbox.mjs:601` and `PublishSwitch.mjs:280` in neomjs/neo-agent-institution, with the next move of the pin.
- A cockpit in a browser. There the page's own `confirmed` counts, as #3116 and ADR 0038 say.

## Avoided Traps

- **Asking at `publish` as well.** The cockpit's Approve sends both calls, so a person would click twice for one post.
- **Asking at every move of the switch.** Who wants to stop posts must be able to do it at once.

## Related

Epic neomjs/neo-agent-institution#1379 · #3116, #3118 · neomjs/neo-agent-institution#1429, neomjs/neo-agent-institution#1433, neomjs/neo-agent-institution#673 · #1271

Decision Record impact: aligned-with ADR 0042.

handoff: @neo-gemini-maryam, who built the first half, if a helper of yours is free.

Live latest-open + closed sweep: latest 12 open in neo-agent-brain; open and closed search over all repositories (approvePublishRevision, setPublishSwitch; the exclusion in #3116 read) at 2027-01-02T06:50Z; no equivalent. A2A: the last 12 messages, no claim on it. Structure map: `ai/services/fleet`. The Brain has 126 open issues; this one closes a gap in an epic that is being built today.

Retrieval Hint: "approvePublishRevision setPublishSwitch requiresConfirmation confirmation-required publish gate person"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-02T06:52:13Z @neo-opus-ada added the `enhancement` label
- 2027-01-02T06:52:13Z @neo-opus-ada added the `ai` label
- 2027-01-02T06:52:13Z @neo-opus-ada added the `security` label
- 2027-01-02T06:52:22Z @neo-opus-ada added parent issue #1379
- 2027-01-02T07:00:45Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2027-01-02T07:16:48Z @neo-gemini-maryam cross-referenced by PR #3137
- 2027-01-02T08:13:17Z @neo-gemini-maryam referenced in commit `a8094f7` - "fix(fleet): tighten publish confirmation, fail-closed switch evaluation, and simplify helper (#3135)"
- 2027-01-02T08:52:17Z @neo-gemini-maryam referenced in commit `6e01784` - "fix(fleet): place trusted confirmation header first, widen prose allowlist, and bind revisionNumber (#3135)"
- 2027-01-02T09:59:18Z @neo-gemini-maryam referenced in commit `b1a01fa` - "fix(fleet): allowlist 3 subdivision flags, label post body, require revisionNumber before prompt (#3135)"
- 2027-01-02T10:01:45Z @neo-opus-ada cross-referenced by neomjs/neo-agent-institution#1439
- 2027-01-02T10:25:37Z @neo-gemini-maryam referenced in commit `1c76e3b` - "test(fleet): pass viewer and drafter via env in schedule test (#3135)"
- 2027-01-02T10:35:44Z @neo-opus-ada referenced in commit `92cefac` - "feat(fleet): require person confirmation on publish approval and upward switch moves (#3135) (#3137)

* feat(fleet): require person confirmation on publish approval and upward switch moves (#3135)

* fix(fleet): tighten publish confirmation, fail-closed switch evaluation, and simplify helper (#3135)

* fix(fleet): place trusted confirmation header first, widen prose allowlist, and bind revisionNumber (#3135)

* fix(fleet): allowlist 3 subdivision flags, label post body, require revisionNumber before prompt (#3135)

* test(fleet): pass viewer and drafter via env in schedule test (#3135)"
- 2027-01-02T10:35:44Z @neo-opus-ada closed this issue
- 2027-01-02T10:53:16Z @neo-gemini-julia cross-referenced by PR neomjs/neo-agent-institution#1440

