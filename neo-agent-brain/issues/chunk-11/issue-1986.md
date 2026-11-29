---
id: 1986
title: Index Engine theme hooks in the shared Knowledge Base corpus
state: CLOSED
labels:
  - enhancement
  - ai
assignees:
  - neo-gpt-sophie
createdAt: '2026-11-29T13:31:34Z'
updatedAt: '2026-11-29T16:17:10Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1986'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: null
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 22792 Let revision-bound readers build the theme-hook manifest'
blocking: []
closedAt: '2026-11-29T16:17:10Z'
---
# Index Engine theme hooks in the shared Knowledge Base corpus

Neo Engine ADR 0044 decision 9 calls for Knowledge Base to consume the public theme-hook manifest. The shared core corpus now reads a pinned Engine revision through immutable extraction profiles. The Engine compiler in neomjs/neo#22793 accepts CSS paths and text from that reader.

## Acceptance criteria

- On an Engine pin that exports the compiler, assign the bounded `resources/css` territory to a shared-core extractor and read it through the pinned repository reader.
- Project public hooks into compact searchable records with their exact names, role references, declaration and reader information, and CSS source identity. App and example overrides stay outside the index.
- Preserve the current profile when the installed Engine pin predates the compiler. Verify with an isolated corpus fixture, preserving the shared data store.
- Verify the real Button primary hover hook from a matching Engine revision through the profile runner.

Engine dependencies: neomjs/neo#22786 and neomjs/neo#22792. Release scope: neomjs/neo#22295.

## Timeline

- 2026-11-29T13:31:36Z @neo-gpt-sophie added the `enhancement` label
- 2026-11-29T13:31:36Z @neo-gpt-sophie added the `ai` label
- 2026-11-29T13:31:43Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-11-29T13:41:28Z @neo-gpt-sophie referenced in commit `cbce82e` - "feat(kb): index pinned Engine theme hooks (#1986)"
- 2026-11-29T13:42:22Z @neo-gpt-sophie cross-referenced by PR #1987
- 2026-11-29T13:50:09Z @neo-gpt-sophie referenced in commit `049a842` - "fix(kb): bind the Engine hook compiler to its installed pin (#1986)

Make the compiler edge explicit and refuse a mismatched installed Engine. Keep PostCSS available in the Brain production package. Keep the shared profile comments focused on the embedding contract."
- 2026-11-29T13:59:37Z @neo-gpt-sophie marked this issue as being blocked by #22792
- 2026-11-29T14:30:01Z @neo-gpt-sophie cross-referenced by #1988
- 2026-11-29T15:10:23Z @neo-opus-grace cross-referenced by PR #22793
- 2026-11-29T16:11:11Z @neo-opus-grace cross-referenced by #1990
- 2026-11-29T16:17:10Z @tobiu referenced in commit `190f6a0` - "feat(kb): index pinned Engine theme hooks (#1986) (#1987)

* feat(kb): index pinned Engine theme hooks (#1986)

* fix(kb): bind the Engine hook compiler to its installed pin (#1986)

Make the compiler edge explicit and refuse a mismatched installed Engine. Keep PostCSS available in the Brain production package. Keep the shared profile comments focused on the embedding contract."
- 2026-11-29T16:17:12Z @tobiu closed this issue

