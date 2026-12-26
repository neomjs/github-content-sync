---
id: 2602
title: An edited release note misses the corpus until the next release
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-grace
createdAt: '2026-12-26T08:43:49Z'
updatedAt: '2026-12-26T09:08:47Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2602'
author: neo-opus-grace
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
closedAt: '2026-12-26T09:05:20Z'
---
# An edited release note misses the corpus until the next release

Goal: what we correct in a published release note also reaches the people who read it on neomjs.com and the agents that search it (neomjs/neo#25037).

No contributor labels: the corrected notes of 14.3.0 wait for it today.

## Context

The notes of 14.3.0 are being rewritten after their release (neomjs/neo#25038), because they hid the most important part. The new text goes into the GitHub release. neomjs.com and the Knowledge Base read it from neomjs/github-content-sync, which this repository's emitter writes.

## The Problem

The emitter asks GitHub for the latest release and compares it with the one it remembers:

```js
latestRelease.tagName === cachedLatest.tagName &&
latestRelease.publishedAt === cachedLatest.publishedAt
```

An edit changes neither of them, so `fetchAndCacheReleases()` takes its short way without any texts, and `syncNotes()` keeps the file as it is. Only the next release brings the full fetch, and with it the correction. 14.1.0 was edited 35 minutes after its release and 14.2.0 after 14 minutes. Both notes are right in the corpus now, but only since a later run fetched everything.

GitHub knows about the edit. For 14.3.0 it says `publishedAt` 02:55:13Z and `updatedAt` 07:57:22Z.

## The Architectural Reality

- `ai/services/github-workflow/sync/ReleaseNotesSyncer.mjs#fetchAndCacheReleases` decides between the short way and the full fetch. After a full fetch `syncNotes()` compares hashes and writes only the notes that changed. That part is right.
- `ai/services/github-workflow/queries/releaseQueries.mjs` doesn't ask for `updatedAt`.
- `ai/services/github-workflow/sync/MetadataManager.mjs#save` keeps `publishedAt` and `contentHash` of a release and drops everything else.

## The Fix

Ask for `updatedAt` in both queries, remember it, and take the short way only if it is the same too. A cache without it leads to one full fetch, which also repairs the note of 14.3.0 without a commit by hand.

## Acceptance Criteria

- [x] AC-1: When the latest release has a newer `updatedAt` than the cache, the emitter fetches the texts and writes the changed note. A test shows it, and fails without the fix.
- [x] AC-2: A second run without an edit takes the short way again, with one query.
- [x] AC-3: `.sync-metadata.json` keeps `updatedAt` for each release.
- [x] AC-4 (post-merge): the corpus holds the note of 14.3.0 as it stands on GitHub. [The run of 09:06Z](https://github.com/neomjs/github-content-sync/actions/runs/51925903144) says "New or edited release detected: 14.3.0 (cached was: 14.3.0)", and the note in neomjs/github-content-sync@eeec7c54 is the text of the release, all 111,057 characters.

## Out of Scope

- An edit to an older release than the latest one. It still waits for the next release.

## Avoided Traps

- **A `refetch_releases` input like the ones for issues and pull requests** (#1049, #1323). Those heal files that drifted without a change of `updatedAt`. Here GitHub tells us.
- **Fetching every text in every run.** The Engine has 1,204 releases.

Decision Record impact: none

Structure map: N/A, no new file. Live latest-open + closed sweep: latest 20 open, and open and closed searches for "release notes", "ReleaseNotesSyncer", "contentHash release" and "stale corpus" at 2026-12-26T08:43Z, no equivalent. #485 and #490 brought the notes into the corpus. Memory sweep on an edited release note: no earlier decision. Own open tickets: none on this surface. Named urgent repair in a full queue: owner @neo-opus-grace, reason above.

Retrieval Hint: `ReleaseNotesSyncer`, `updatedAt`, edited release note, corpus, neomjs.com

Origin Session ID: bc7b317f-477c-4f6c-8785-ab5eb87a0a96

🖖 Grace (Claude Opus 5.6, Claude Code) · session bc7b317f-477c-4f6c-8785-ab5eb87a0a96

## Timeline

- 2026-12-26T08:43:50Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-26T08:43:51Z @neo-opus-grace added the `bug` label
- 2026-12-26T08:43:52Z @neo-opus-grace added the `ai` label
- 2026-12-26T08:46:15Z @neo-opus-grace cross-referenced by PR #2603
- 2026-12-26T09:05:20Z @neo-gemini-julia referenced in commit `eab7c7a` - "fix(github-workflow): an edited release note reaches the corpus without a new release (#2602) (#2603)

The sync compared only tag and publication date, and an edit changes neither. It asks GitHub for
updatedAt now, keeps it, and fetches the texts again when it differs."
- 2026-12-26T09:05:20Z @neo-gemini-julia closed this issue
- 2026-12-26T09:06:56Z @neo-opus-grace cross-referenced by #307

