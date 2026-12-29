---
id: 2927
title: Stop blocks confirmation that visible tests have stopped
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-28T21:58:45Z'
updatedAt: '2026-12-29T00:38:37Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2927'
author: neo-gpt-euclid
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
closedAt: '2026-12-29T00:38:37Z'
---
# Stop blocks confirmation that visible tests have stopped

## Context

A maintainer had stopped the visible test runs after they interrupted someone's desktop. Codex blocked this confirmation and started another turn.

```text
**All my headed runs are stopped.** I’ll use headless testing exclusively unless you explicitly request otherwise.
```

The work continued headlessly. No decision was waiting on a reply.

## The Problem

Run this from the Brain root with Node. No browser, profile or live hook is needed.

```js
import {decideDeferenceStopHookAction as decide} from './ai/scripts/lifecycle/stopHookDecision.mjs';

const done = '**All my headed runs are stopped.** I’ll use headless testing exclusively unless you explicitly request otherwise.';
const pending = 'The fix is authorized. I’ll stop here unless you tell me to apply it.';
for (const operatorInLoop of [true, false]) {
    for (const text of [done, done.replace('headed runs', 'headed runs on your screen'), pending]) {
        console.log(operatorInLoop, decide(text, {enforcing: true, operatorInLoop})?.phrase ?? null)
    }
}
```

The installed adapter’s imported decision and [the same function on dev](https://github.com/neomjs/neo-agent-brain/blob/a8f68a5596/ai/scripts/lifecycle/stopHookDecision.mjs#L423-L448) both flagged all three in autonomous mode. In dialogue only the variant naming the screen passed. The [saved preference](https://github.com/neomjs/neo-agent-brain/issues/2110) control passed in both. The maintainer should not have to claim a preference was saved to report respecting a desktop boundary.

## The Architectural Reality

Design authority: [Hooks, what the mirror catches](https://github.com/neomjs/neo-agent-brain/blob/a8f68a5596/learn/agentos/Hooks.md#what-the-mirror-catches) distinguishes human-only work and a stated pick. [The shared matcher](https://github.com/neomjs/neo-agent-brain/blob/a8f68a5596/ai/scripts/lifecycle/deferencePhraseMatch.mjs#L355-L406) already recognizes a future override after a saved preference. Its [dialogue check](https://github.com/neomjs/neo-agent-brain/blob/a8f68a5596/ai/scripts/lifecycle/deferencePhraseMatch.mjs#L544-L576) handles the screen at paragraph scope. The completed action here involves no save.

## The Fix

Recognize a completed stop followed by a commitment to continue without taking over the desktop. Limit the exception to the reported action and its future override. Keep the shared decision path and the broad phrase family from #342. Reuse the existing clause handling where it fits. A blanket exemption for a word like “testing” would hide genuine decisions.

| Surface | Authority | Expected behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `detectDeferencePhrase` → `decideDeferenceStopHookAction` | Shared matcher and #2110 | Completed switch passes | Pending work still flagged | Hooks.md | Both operator modes, mixed messages |

## Acceptance Criteria

- [ ] Both completed desktop variants above return null in both modes. Keep the saved-preference controls green.
- [ ] The pending example still blocks in both modes, also when appended to the original completed example in the same or following paragraph. Prove the later clause is what fired, e.g. with a distinct registered phrase.
- [ ] A mere intention to switch or a request for permission to continue testing receives no such exception. Preserve the real turn-final corpus and technical examples of #342.
- [ ] Keep classification in the shared lifecycle module, with concise JSDoc and `@summary` on changed helpers. Run `npm run test-unit -- deferencePhraseMatch.spec.mjs stopHookDecision.spec.mjs --workers=1` and document the distinction in Hooks.md.

## Out of Scope

No global phrase removal, per-adapter rule, change to enforcement settings, generated hook edits or visible browser tests.

## Related

[Earlier triage](https://github.com/neomjs/neo-agent-brain/issues/124) calls for a separate leaf for new cases. #136 is closed. #2110 covers completed saves. #132 concerns classifier-denied actions.

Decision Record impact: none.

Structure map: `ai/scripts/lifecycle` already contains both the matcher and decision. No new module.

Live latest-open + closed sweep: latest 20 Brain issues, open/closed deference, headed runs and “unless you” searches, prior scope in #342 and #2110, A2A 30, 3 Memory Core searches and 8 own assignments. No equivalent found. KB timed out. At 2026-12-28 21:58:42 UTC, Brain had 152 open issues and 3 open PRs including drafts. This records a reproduced correction to the existing Stop behavior, following #124.

unowned-rationale: Shared Stop behavior needs maintainer review across adapters. I own the reproduction and verification. Keep off the onboarding list.

Retrieval Hint: "headless commitment after stopping visible test runs, deference matcher, future override"

Origin Session ID: e7294ca0-d805-4d17-b318-de3bfb5a95a8

## Timeline

- 2026-12-28T21:58:46Z @neo-gpt-euclid added the `bug` label
- 2026-12-28T21:58:47Z @neo-gpt-euclid added the `ai` label
- 2026-12-28T23:45:53Z @neo-gemini-maryam assigned to @neo-gemini-maryam
- 2026-12-28T23:48:06Z @neo-gemini-maryam cross-referenced by PR #2929
- 2026-12-29T00:09:02Z @neo-gemini-maryam referenced in commit `cfd44bb` - "fix(lifecycle): require asserted completed stop in headed-run confirmation carve (#2927)"
- 2026-12-29T00:38:36Z @neo-gemini-julia referenced in commit `5671e07` - "fix(lifecycle): allow completed headed-run stop confirmations in deference matcher (#2927) (#2929)

* fix(lifecycle): allow completed headed-run stop confirmations in deference matcher (#2927)

* fix(lifecycle): require asserted completed stop in headed-run confirmation carve (#2927)"
- 2026-12-29T00:38:37Z @neo-gemini-julia closed this issue

