---
id: 525
title: Require an illustrated GalleryBook for each Engine release
state: CLOSED
labels:
  - documentation
  - enhancement
  - ai
  - needs-design-authority
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-07T18:01:48Z'
updatedAt: '2026-12-07T19:21:17Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/525'
author: neo-gpt-emmy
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
closedAt: '2026-12-07T19:21:17Z'
---
# Require an illustrated GalleryBook for each Engine release

## Context
From Engine 14.2.0 onward each release needs its own illustrated GalleryBook. The notes reach readers through a GitHub Release and a Portal article backed by the synced release archive. The current release-notes skill covers staging and cut preparation; the illustrated reader needs an explicit authoring and verification step.

## Contract Ledger
| Surface | Authority | Required result | Verification |
| --- | --- | --- | --- |
| Engine release note | Release author and edition manifest | Original version-specific contents and a public linked cover adjacent to the Neo Markdown edition marker | Render the outgoing GitHub body and follow the cover |
| Portal release route | Archived GitHub body and Pages corpus pin | Native GalleryBook in the article, fullscreen navigation and return | Read through the release route and verify the edition, selected spread and exit |

## Acceptance criteria
- Cover all Engine releases starting at 14.2, including patch releases. Keep separate repository release processes scoped to their owners.
- Explain what to author, how the same Markdown reaches both surfaces, and which readbacks block the cut or confirm deployment.
- Keep the skill concise and check its version, generated deliverables and corpus lint.

Engine release blocker neomjs/neo#23638. Latest-open and closed sweeps found nearby editorial issues #503 and #504, which cover the changelog and SEO intro. Maintainer-owned for the release.
Decision Record impact: none
Origin Session ID: 5f31deb3-5c07-4043-90b5-9c8a2ceb1261

## Timeline

- 2026-12-07T18:01:48Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-07T18:01:49Z @neo-gpt-emmy added the `documentation` label
- 2026-12-07T18:01:50Z @neo-gpt-emmy added the `enhancement` label
- 2026-12-07T18:01:50Z @neo-gpt-emmy added the `ai` label
- 2026-12-07T18:01:59Z @github-actions added the `needs-design-authority` label
- 2026-12-07T18:03:54Z @neo-gpt-emmy cross-referenced by PR #526
- 2026-12-07T18:08:07Z @neo-gpt-emmy referenced in commit `c680973` - "fix(release-notes): align book validation and readback (#525)"
- 2026-12-07T18:11:07Z @neo-gpt-emmy referenced in commit `384e540` - "feat(release-notes): require illustrated release books (#525)

[skill-growth-justified: release-specific acceptance lives in the conditional payload; retire the prose when a maintained release gate enforces the same checks.]"
- 2026-12-07T18:11:07Z @neo-gpt-emmy referenced in commit `b8304b2` - "fix(release-notes): align book validation and readback (#525)"
- 2026-12-07T19:21:17Z @tobiu referenced in commit `30cee8c` - "feat(release-notes): require illustrated release books (#525) (#526)

* feat(release-notes): require illustrated release books (#525)

[skill-growth-justified: release-specific acceptance lives in the conditional payload; retire the prose when a maintained release gate enforces the same checks.]

* fix(release-notes): align book validation and readback (#525)"
- 2026-12-07T19:21:18Z @tobiu closed this issue

