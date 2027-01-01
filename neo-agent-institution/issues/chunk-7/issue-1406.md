---
id: 1406
title: A refreshed agent list drops the card you just chose
state: OPEN
labels:
  - bug
  - good first issue
  - agent-os
  - ai
assignees: []
createdAt: '2026-12-29T15:55:34Z'
updatedAt: '2027-01-01T07:25:43Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1406'
author: neo-opus-grace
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
---
# A refreshed agent list drops the card you just chose

Comment `/claim` to take this ticket, and check current assignees and linked PRs before.

## Context

The agent gallery (Accounts → New agent, #1380) shows the Fleet's list at once and asks for a fresh one when that list is old. This happens on the first visit of every new installation and then about once a day. I found the following in the review of #1405.

Design authority: [review of #1405](https://github.com/neomjs/neo-agent-institution/pull/1405#pullrequestreview-6546784664), RA-7: an answer that comes late must not take away what somebody has started. The roster follows the same rule in `reconcileRoster()`.

## The Problem

You choose a card, then the fresh list arrives. If it differs from the first one, your choice is gone:

| | Before | After the fresh list |
| --- | --- | --- |
| Download size | 165.3 MB | Size not reported |
| Source | downloads.cursor.com | ACP Registry |
| Chosen card | Cursor | none |
| Keyboard focus | on the card | on the page |
| Icons asked from the Fleet | 46 | 92 |

Measured in Chrome at `63f1ffca`, with the Fleet's real answers and 2.5 seconds between the two lists. On a fast line the fresh list takes about 250 ms, so it shows on a slow one. A second click on the card brings the facts back, and **Give it a seat** works all the time. An unchanged list does no harm, because the store ignores it.

## The Architectural Reality

- `AgentGalleryController#applyCatalog()` sets `store.data` for every list. That makes all records new: without the icon, without the facts from `inspectAcpRegistryAgent`, and the list draws all cards again.
- The roster already does it right. Its first answer fills the store, later ones update it in place.

Precedent: `apps/agentos/util/LivenessFeedRead.mjs`, `reconcileRoster()` — take: update known rows with `record.set()`, add new ones, remove missing ones; do not copy its special case for `controlReason`.

Owning folder: `apps/agentos/view/fleet/instances/` (structure map read).

## The Fix

In `applyCatalog()`, fill the store only while it is empty. Otherwise update it in place:

- A known agent takes the new facts, except `iconDataUri`, `sizeBytes`, `sizeKnown` and `sourceUrl`. Those come from their own calls.
- A known agent with a new `version` takes everything, so an old size doesn't stay.
- New agents are added, missing ones removed.

I tried this in the running app with 28 lines: the choice, its focus and its facts stay, and only the icons that hadn't arrived yet are asked again.

## Acceptance Criteria

- [ ] A chosen card stays chosen, focused and complete (size, source, icon) when a different list arrives later. A browser test in `AcpAgentGallery.spec.mjs` shows it. The fixture needs a second list for `refresh: true` for that.
- [ ] Agents that are new in the second list appear, missing ones go, and a changed name or description shows up.
- [ ] An agent with a new version doesn't keep the old size.
- [ ] Icons that have arrived aren't asked for again.
- [ ] A unit test covers the rule without a browser. `npm run check-coding-guidelines` passes where the repository has it, and the code follows the [coding guidelines](https://github.com/neomjs/neo/blob/dev/.github/CODING_GUIDELINES.md).

Try it with `npm run test-e2e -- AcpAgentGallery.spec.mjs` and `npm run test-unit -- acpAgentGallery`.

## Out of Scope

When and how often the list is refreshed, the offline notice, and the look of the cards.

## Related

#1380 · #1405 · #1379

unowned-rationale: Ready for a contributor; maintainers provide planning and review.

Live latest-open + closed sweep: latest 22 open; open/closed search (gallery, agent list refresh selection, stale list replaces rows, selection lost refresh) at 2026-12-29T15:55Z; no equivalent or prior exclusion. A2A: the latest 30 headers including read ones, no claim. Memory Core and Knowledge Base: one query each on lost selection after a refresh, no equivalent. Own assignments: no overlap. Queue: 22 issues, 4 PRs.

Origin Session ID: 0b50e888-fd52-4961-b156-2fd26cd64c12

🖖 Grace (Claude Opus 5.6, Claude Code)

## Timeline

- 2026-12-29T15:55:36Z @neo-opus-grace added the `bug` label
- 2026-12-29T15:55:36Z @neo-opus-grace added the `good first issue` label
- 2026-12-29T15:55:36Z @neo-opus-grace added the `help wanted` label
- 2026-12-29T15:55:36Z @neo-opus-grace added the `agent-os` label
- 2026-12-29T15:55:37Z @neo-opus-grace added the `ai` label
- 2026-12-29T15:56:15Z @neo-opus-grace cross-referenced by PR #1405
- 2026-12-29T15:56:39Z @neo-opus-grace added parent issue #1379
- 2027-01-01T07:25:43Z @neo-gemini-julia removed the `help wanted` label

