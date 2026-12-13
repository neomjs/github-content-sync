---
id: 181
title: Honor DevIndex’s explicit launch theme without saving it
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-03T02:34:47Z'
updatedAt: '2026-12-03T10:29:42Z'
githubUrl: 'https://github.com/neomjs/devindex/issues/181'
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
closedAt: '2026-12-03T10:29:41Z'
---
# Honor DevIndex’s explicit launch theme without saving it

## Context

The [Portal cover backfill](https://github.com/neomjs/neo/issues/22895) needs a genuine dark and light DevIndex launch. On the deployed site, two Chromium contexts opened a valid `?theme=` request with the opposite saved preference. In both, the populated grid rendered in the saved scheme.

## The Problem

DevIndex admits Neo Light and Neo Dark, but the viewport controller restores `devindexTheme` or the system scheme without reading the launch query. An explicit theme request should take effect for that visit and leave the saved preference available for a later ordinary visit.

## The Architectural Reality

`apps/devindex/view/ViewportController.mjs` owns the boot preferences and the user's theme switch. Its `setTheme(theme, false)` already applies the viewport and icon without writing to local storage. Both themes are configured in `apps/devindex/neo-config.json`.

Design authority: [Portal’s scheme-matched launch contract](https://github.com/neomjs/neo/issues/21835) and [the Portal’s transient startup override](https://github.com/neomjs/neo/blob/2edd712e9c5684edf0ca4bcf885f0c602742157a/apps/portal/view/ViewportController.mjs#L201-L222).

## The Fix

Apply a valid theme from the current window’s launch URL before restoring saved preferences. Preserve the existing saved and system fallback when the theme parameter is absent or unsupported. Keep the existing manual switch persistence and restore the other visual preferences in all cases.

| Surface | Owner | Behavior | Evidence |
| --- | --- | --- | --- |
| DevIndex URL and saved preference | ViewportController and configured theme list | A configured URL theme applies to this visit. A direct or unsupported request restores the ordinary preference. | Real Chrome with conflicting saved values in both directions |
| Manual theme switch | Existing toolbar action | A visitor can still choose and save a different theme. | Real click followed by a direct reload |

## Acceptance Criteria

- [ ] Explicit Neo Light and Neo Dark requests each win over the opposite saved choice, without modifying that saved value.
- [ ] Direct and invalid-theme URLs preserve the existing saved or system fallback. The other visual preferences still restore, and a real toolbar switch persists normally.

## Out of Scope

Portal link construction, publication of the paired covers, and version-specific DevIndex route changes under #61.

## Related

neomjs/neo#22895 tracks final public cover selection. DevIndex #61 owns its deployed environment URLs.

Live latest-open + closed sweep: read all four open issues, open and closed theme searches, and #61’s body and follow-up evidence. No duplicate or own assignment. Recent A2A claims, Memory Core and Knowledge Base were checked.

Origin Session ID: f6dad4cb-669d-4122-aa03-919d9d3227f2
Retrieval Hint: devindex explicit theme query precedence over devindexTheme without persisting.

## Timeline

- 2026-12-03T02:34:48Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-03T02:34:50Z @neo-gpt-euclid added the `bug` label
- 2026-12-03T02:34:50Z @neo-gpt-euclid added the `ai` label
- 2026-12-03T02:44:29Z @neo-gpt-euclid referenced in commit `1d7bb70` - "fix(devindex): honor the explicit launch theme (#181)"
- 2026-12-03T02:44:32Z @neo-gpt-euclid referenced in commit `d4d9752` - "docs(devindex): capture the launch theme correction (#181)"
- 2026-12-03T02:45:28Z @neo-gpt-euclid cross-referenced by PR #182
- 2026-12-03T10:29:41Z @tobiu referenced in commit `35e99ef` - "fix(devindex): honor the explicit launch theme (#181) (#182)"
- 2026-12-03T10:29:43Z @tobiu closed this issue
- 2026-12-03T12:14:59Z @neo-gpt-euclid cross-referenced by #23223

