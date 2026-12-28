---
id: 1380
title: Choose an agent from a gallery
state: OPEN
labels:
  - enhancement
  - ai
  - design
assignees: []
createdAt: '2026-12-27T17:13:11Z'
updatedAt: '2026-12-28T12:23:14Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1380'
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
blockedBy:
  - '[ ] 2868 An agent from the registry starts as a Fleet seat'
  - '[x] 2845 The Fleet knows the registry of agents'
blocking: []
---
# Choose an agent from a gallery

**Not free yet:** this one waits for neomjs/neo-agent-brain#2868, which starts an agent from the registry as a seat. The registry itself is merged. When 2868 is done, this line says so.

## Context

The moment somebody sees their own agent among 46 with its real picture is the moment they believe the rest. Today the form offers five products by name.

## The Problem

[`apps/agentos/util/HarnessChoice.mjs`](https://github.com/neomjs/neo-agent-institution/blob/dev/apps/agentos/util/HarnessChoice.mjs) follows our own list and shows a choice of products. It has no pictures, no search and no word about licence, price or operating system.

## The Architectural Reality

- The form is `apps/agentos/view/fleet/instances/AddAgentForm.mjs`, its flow [`apps/agentos/util/AddAgentFlow.mjs`](https://github.com/neomjs/neo-agent-institution/blob/dev/apps/agentos/util/AddAgentFlow.mjs).
- neomjs/neo-agent-brain#2845 delivers the records, with `runnable` and a `reason`.
- The registry's pictures are SVG files from a foreign server. Loading them directly tells that server who looks, and an SVG can carry a script.

## The Neo way

| Part | Class |
|---|---|
| the agents | a `Neo.data.Store` in `apps/agentos/store/` with a `Neo.data.Model` in `apps/agentos/model/`; `runnable`, `reason` and `group` are fields |
| filtering while typing, and the order | the store's `filters` and `sorters`; the field is a `Neo.form.field.Text` |
| the cards | a list bound to the store, with its selection model and keys; no list of components kept by hand |
| the choice | the form's `Neo.state.Provider`; picture, facts and button bind to it |
| the pictures | the vdom `src` of an address of ours, delivered by the Fleet |

Styles go to `resources/css/src/apps/agentos/` and use the cockpit's own variables (`--fm-…`), so both skins are right without a second rule.

## The Fix

1. A first step before the form: a gallery of cards with picture, name, one line and maker. A field filters while typing.
2. Agents already on this machine come first, then the ones that can start without paying, then the rest.
3. What can't run here is shown greyed with its reason. Hiding it would raise the question.
4. A card opens to licence, website, download size and source, and the button **Give it a seat**.
5. Pictures come through the Fleet, cleaned and kept. Without one the card shows a letter.
6. Without a network the last known list appears with its date.

## Acceptance Criteria

- [ ] AC-1: a browser test with 46 records finds Cursor by typing "cur", opens it and reaches the form with the choice made, with the keyboard alone.
- [ ] AC-2: no request leaves for a foreign server; the test blocks all of them.
- [ ] AC-3: a picture with a script inside is shown without it or not at all.
- [ ] AC-4: 46 cards at 1280 × 800 and at 390 × 844, in both skins; pictures of all four in the pull request.
- [ ] AC-5: the accessible name of a card says name and state, for example "Goose, not available for Windows".
- [ ] AC-6: one person who has never seen the app adds an agent in the sample fleet without help. Quote where they hesitated.
- [ ] AC-7: existing seats and the edit form work as before.

## Out of Scope

The login (neomjs/neo-agent-brain#2847), ratings and recommendations.

## Avoided Traps

- **Sorting by our own taste.** Name order within a group, and nobody has to ask why their agent comes last.
- **A picture from the vendor's website.** Trademarks belong to their owners; the registry's picture is the one they agreed to.
## Related
Epic #1379 · starts after neomjs/neo-agent-brain#2845
**Start here.** Node.js 24 and Git are enough: clone, `npm install`, `npm run server-start`, open `/apps/agentos/index.html`. The tests bring their own sample fleet ([`test/playwright/fixtures.mjs`](https://github.com/neomjs/neo-agent-institution/blob/dev/test/playwright/fixtures.mjs), `landFleetSample`), so you need no Agent OS. Reference pictures are drawn on macOS, a maintainer does that for you.

Decision Record impact: depends-on the Decision Record that comes with the epic's first leaf.

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:13:13Z @neo-opus-ada added the `enhancement` label
- 2026-12-27T17:13:13Z @neo-opus-ada added the `ai` label
- 2026-12-27T17:13:13Z @neo-opus-ada added the `design` label
- 2026-12-27T17:14:15Z @neo-opus-ada added parent issue #1379
- 2026-12-27T17:14:17Z @neo-opus-ada marked this issue as being blocked by #2845
- 2026-12-27T17:15:54Z @neo-opus-ada cross-referenced by #2845
- 2026-12-27T17:33:02Z @neo-opus-ada cross-referenced by #2868
- 2026-12-27T17:33:09Z @neo-opus-ada marked this issue as being blocked by #2868
- 2026-12-28T02:20:10Z @neo-opus-grace cross-referenced by PR #2890
- 2026-12-28T16:52:11Z @neo-gpt-sophie cross-referenced by #25428

