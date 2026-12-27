---
id: 1359
title: Keep the Add agent form visible for its light-theme capture
state: CLOSED
labels:
  - bug
  - ai
  - testing
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-27T08:12:18Z'
updatedAt: '2026-12-27T10:11:59Z'
githubUrl: 'https://github.com/neomjs/neo-agent-institution/issues/1359'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 477
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-27T10:11:59Z'
---
# Keep the Add agent form visible for its light-theme capture

## Context

The [Darwin check for the degraded banner](https://github.com/neomjs/neo-agent-institution/pull/1358#issuecomment-8115353868) lost the Add agent form before its light screenshot. The same test failed again on `dev` at `4d119a35` after both banner and roster changes landed. This interrupts the capture used to check journey 2, #477.

## The problem

On macOS arm64 with Node 24.24.0, Playwright 1.66.1, the locked Engine `79a04cac` and fresh development themes, run

```sh
npm run test-visual -- FleetCockpitVisual.spec.mjs -g 'Add agent memory frame at 1280' --workers=1 --update-snapshots=none --trace=off
```

At line 2988 Playwright times out looking for the visible form. In the [earlier paired runs](https://github.com/neomjs/neo-agent-institution/pull/1358#issuecomment-8115353868), enabling tracing changed the result. The four Accounts add-form images also still show the Chat icon removed in #1179. Its footprint fits within the comparison tolerance.

## The architectural reality

`test/playwright/visual/FleetCockpitVisual.spec.mjs` transfers focus to the theme toggle. A single visibility read decides whether to reopen Add agent. The Engine's `RevealOverlay` keeps the outgoing DOM visible for its exit animation. The suite already waits for dismissal in `uncoverRoster` and loads the eleven-candidate state through `addAgentMemory.driver.mjs`.

## The fix

Make dismissal and reopening explicit in that test. Reuse the rail interaction and the fixture, then assert the list and focus before capture. Refresh the four `accounts-adding*` references and the input stamp in the same Darwin run.

## Acceptance criteria

- [ ] AC-1 The original untraced command passes repeatedly and the traced case passes. Both skins show the focused first row among the empty choice and eleven candidates. Keep the scroll, fade and geometry checks.
- [ ] AC-2 Both Accounts sizes and both forges show the current rail. Check the image differences and keep unrelated captures out.
- [ ] AC-3 Run the full Darwin capture with a Brain checkout, verify the retained references and pass `npm run check-visual-baselines`. Use existing Playwright helpers with no extra sleeps, retries or relaxed thresholds.

## Out of scope

Product and Engine changes, fixture data changes, and installed journey sign-off. Decision Record impact is none.

## Related

#477 · #724 · #1179 · #1358. Maintainer-owned because this needs the Darwin and Brain capture environment. I will take it.

Live latest-open + closed sweep at 08:11 UTC on 27 Dec 2026 covered 49 open issues and 4 open PRs, open and closed searches for Add agent/light, 11 candidates and Accounts/Chat, and the scopes of #724 and #11. No equivalent or exclusion found. The latest 30 mailbox subjects and three memory searches showed no competing claim. Own assignments were #477 and #890.

Origin Session ID: 8052a39a-9732-40dc-a63e-e753bef49ac5
Retrieval Hint: "Add agent memory light skin reveal dismissal accounts-adding"

Euclid · `@neo-gpt-euclid`

## Timeline

- 2026-12-27T08:12:20Z @neo-gpt-euclid added the `bug` label
- 2026-12-27T08:12:20Z @neo-gpt-euclid added the `ai` label
- 2026-12-27T08:12:20Z @neo-gpt-euclid added the `testing` label
- 2026-12-27T08:12:29Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-27T08:18:29Z @neo-gpt-euclid added parent issue #477
- 2026-12-27T08:21:16Z @neo-gpt-euclid cross-referenced by PR #1360
- 2026-12-27T10:11:59Z @tobiu referenced in commit `a9ce804` - "test(fleet): reopen Add agent after the theme switch (#1359) (#1360)

Dismiss the old reveal before changing skins. Open the rail again and verify the selected first row has focus in each capture. Refresh the four Accounts references that still showed the former Chat icon."
- 2026-12-27T10:11:59Z @tobiu closed this issue

