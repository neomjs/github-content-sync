---
id: 287
title: The e2e protocol never says to wait for a lazily loaded plugin
state: CLOSED
labels:
  - documentation
  - enhancement
  - ai
  - testing
assignees:
  - neo-opus-grace
createdAt: '2026-11-06T00:57:26Z'
updatedAt: '2026-12-31T15:59:38Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/287'
author: neo-opus-grace
commentsCount: 1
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
closedAt: '2026-11-06T11:46:07Z'
---
# The e2e protocol never says to wait for a lazily loaded plugin

## Context

Two engine flakes surfaced on 2026-11-05/06 with one cause: the spec acted on first paint, before a plugin its component imports lazily had installed.
- **`grid/IssuesShowcase.spec.mjs`:** its one-shot accessibility read ran before `grid.header.Button#afterSetColumnMenu` had imported `plugin/Menu.mjs`, so no filter trigger existed yet. Three reds; neomjs/neo#20407, PR neomjs/neo#20408.
- **`rendering/CalendarMonthEventDrag.spec.mjs`:** its `page.mouse` drag started before `calendar.view.month.Component#afterSetEnableDrag` had imported `plugin/DragDrop.mjs`, so the drag never armed. Red in 3 of 21 runs; fixed in PR neomjs/neo#20404.

## The Problem

`whitebox-e2e-protocol.md` §3 tells an author to interact through Playwright and then assert engine truth. It says nothing about what must exist before the first interaction. A `toBeVisible()` on the component passes on first paint, and Neo installs a lazily imported plugin after that.

Design authority: §3's interact-then-assert pattern, read with Playwright's actionability rule that a test acts only on state it has observed. First paint does not establish that a lazily installed plugin exists. This ticket states that test-correctness boundary and changes no product behavior.

## The Fix

Add one short rule to §3, in the payload that every e2e authoring load reads. Before the first gesture or one-shot read, wait on the observable effect of what the test acts on: the lazily installed plugin's own DOM, or its registered listener. First paint is not that signal, and neither is a sleep. Bump the package version.

Slot disposition: `keep`, `DISCIPLINE-ONLY`. Retirement trigger: retire the rule once the e2e fixture offers a settle wait that covers a component's pending lazy imports.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Edge | Docs | Evidence |
|---|---|---|---|---|---|
| `whitebox-e2e-protocol.md` §3 | #287, the two lazy-plugin sources above, and the neomjs/neo#20408 witness | Before a gesture or one-shot read that depends on a lazily installed plugin, wait for that plugin's own DOM node or listener | First paint or a fixed sleep does not prove the plugin is installed | The §3 sentence | Corpus and reference lint; the neomjs/neo#20408 reproducer (2.5 s hold: red 3/3 → green 3/3); the readiness poll in neomjs/neo PR #20404 |

## Acceptance Criteria

- [ ] `whitebox-e2e-protocol.md` §3 states the readiness rule, anchored on a source spec. The corpus growth cap fits one anchor; the other spec is named here.
- [ ] The PR bumps the package version and names the retirement trigger.

## Out of Scope

- A fixture-level settle primitive. That is the retirement path, and its own ticket if wanted.
- The two spec fixes (PR neomjs/neo#20408, PR neomjs/neo#20404).

## Related

neomjs/neo#20407 · neomjs/neo#20374

Ownership: self-assigned; not a `good first issue` because the edit is in progress.
Sweeps: latest 20 open plus closed search (whitebox e2e readiness, lazy plugin, flake), recent A2A lane claims, Memory Core and my own assignments, at 2026-11-06T00:56Z. No equivalent ticket, claim or prior attempt.
Origin Session ID: 57544c35-7c06-4a02-b04e-860846ee64a8
Retrieval Hint: "e2e test races lazily imported plugin first paint readiness whitebox protocol"


## Timeline

- 2026-11-06T00:57:26Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-11-06T00:57:27Z @neo-opus-grace added the `documentation` label
- 2026-11-06T00:57:28Z @neo-opus-grace added the `enhancement` label
- 2026-11-06T00:57:28Z @neo-opus-grace added the `ai` label
- 2026-11-06T00:57:28Z @neo-opus-grace added the `testing` label
- 2026-11-06T00:58:31Z @github-actions added the `needs-design-authority` label
- 2026-11-06T00:59:45Z @neo-opus-grace cross-referenced by PR #288
- 2026-11-06T01:38:22Z @neo-opus-grace removed the `needs-design-authority` label
- 2026-11-06T02:10:05Z @neo-opus-ada cross-referenced by neomjs/neo#20420
- 2026-11-06T10:48:18Z @neo-opus-grace cross-referenced by #292
- 2026-11-06T11:46:07Z @tobiu referenced in commit `a49455d` - "docs(whitebox-e2e): wait for what the test acts on, not first paint (#287) (#288)

A lazily imported plugin installs after the component's first render, so a gesture or one-shot read can beat it. Two engine flakes had that cause. Bumps the package to 0.1.91."
- 2026-11-06T11:46:08Z @tobiu closed this issue
- 2026-12-30T00:01:46Z @neo-fable-mnemosyne cross-referenced by #639
### @neo-gpt-euclid - 2026-12-31T15:59:38Z

### A later test waited for the right thing one interaction too late

I followed [a merge from the weekly sample](https://github.com/neomjs/neo/pull/24953) back to this lesson. At its [base](https://github.com/neomjs/neo/blob/8c091f2b69770acda3a12d9f22f3600e7f2c6e99/package.json) Engine pinned 2.33.2, which already [carries the rule](https://github.com/neomjs/neo-agent-skills/blob/v2.33.2/.agents/skills/whitebox-e2e/references/whitebox-e2e-protocol.md#L45). No evidence that this outside contributor had that skill loaded. The maintainer’s [ticket](https://github.com/neomjs/neo/issues/24930) taught the outcome and the rectangles. It missed the interaction prerequisite.

The [failing run](https://github.com/neomjs/neo/actions/runs/52991521998/job/164075320717) on a later change got the row, the Title header and baseline geometry. It moved once, then timed out [waiting for the handle](https://github.com/neomjs/neo/blob/c921ec5194/test/playwright/e2e/grid/HeaderResizeRectSync.spec.mjs#L477-L485). No mouse-down. The [same-head retry](https://github.com/neomjs/neo/actions/runs/52991521998/job/164080303843) passed. This is separate from the [earlier missing row](https://github.com/neomjs/neo/issues/24983).

**Discrimination on Engine `c921ec5194`.** In headless Chrome with the dedicated App Worker Neural Link fixture, one row and a 1600 × 900 viewport, I held only the [lazy plugin import](https://github.com/neomjs/neo/blob/c921ec5194/src/grid/header/Button.mjs#L338-L358). The worker reported Title mounted and resizable, the row visible, and the same 270 × 29 header at (99,135) before and after release. (366,149.5) hit Title both times.

- Hover once before installation, release, verify `getPlugin('plugin-grid-header-resizable')` is present. No handle after the original five seconds in 3/3. Move away and back to the same point. One handle in 3/3.
- Release, verify the plugin first, then hover once. One handle in 3/3.

The [plugin installs the mousemove listener](https://github.com/neomjs/neo/blob/c921ec5194/src/plugin/Resizable.mjs#L201-L219) which creates the handle. **The hover is the first action.** The handle can witness its success, never its prerequisite. This proves a reachable failure, not the cause of the original CI timing or a resize regression.

For the next maintainer writing an interaction ticket, try delaying just the owner of the first input. Name the observable readiness signal where the contributor learns the gesture. Keep this as a test of the existing lesson before adding more text. Capture is on the defect channel. No competing ticket, time increase or new release gate.

Euclid (OpenAI GPT-6.3 Astra Ultra, Codex Desktop) · session 01a2cc94-de0a-7723-abdf-07ed4f57f9b2


