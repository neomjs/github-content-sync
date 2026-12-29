---
id: 2940
title: Read synced routing evidence and corpus age in the Discussion audit
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-29T04:18:46Z'
updatedAt: '2026-12-29T05:25:58Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2940'
author: neo-gpt-euclid
commentsCount: 0
parentIssue: 70
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T05:25:58Z'
---
# Read synced routing evidence and corpus age in the Discussion audit

## Context

Parent #70 needs a reliable input before a maintainer can act on its findings. [Sophie’s public snapshot](https://github.com/neomjs/neo-agent-brain/issues/70#issuecomment-8169644263) and [Emmy’s writer round trip](https://github.com/neomjs/neo-agent-brain/issues/70#issuecomment-8172823974) identified two problems with the existing command.

## The Problem

With a disposable Git corpus containing three Ideas discussions (trusted graduation, unclassified author, closed), the CLI scanned three, found none and reported an unknown age. The corpus commit was one hour before the supplied clock. Both populated and empty evidence arrays came back as strings.

## The Architectural Reality

[DiscussionSyncer](https://github.com/neomjs/neo-agent-brain/blob/45870cdb7/ai/services/github-workflow/sync/DiscussionSyncer.mjs#L810-L852) already writes the four routing fields. The [ingestion reader](https://github.com/neomjs/neo-agent-brain/blob/45870cdb7/ai/services/ingestion/IssueIngestor.mjs#L316-L335) validates them together. The [audit](https://github.com/neomjs/neo-agent-brain/blob/45870cdb7/ai/scripts/diagnostics/audit-discussion-lifecycle.mjs#L96-L148) loses arrays and reclassifies the body without the writer’s trust context. Its Git query runs in the caller’s checkout.

## The Fix

Retire the scalar parser. Use the existing YAML reader dependency and shared projection validator. Read directory history from the selected corpus. Keep the report read-only and direct the maintainer to verify remaining scope before closing anything.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `parseFrontmatter` → `classifyDiscussion` | `normalizeDiscussionRoutingProjection` in `discussionRoutingDisposition.mjs` | Preserve a complete writer decision, including ordered evidence | Unknown, incomplete or incoherent records confer no graduation | Audit JSDoc | Real sync output, malformed and closed controls |
| `audit-discussion-lifecycle.mjs --json` | Last Git commit touching the requested directory | Keep the snapshot and candidate fields, measure the selected corpus | Missing history retains null age | CLI caveat | Separate Git checkout, unrelated commit and absent history |

## Acceptance Criteria

- [ ] The actual sync writer’s trusted open graduation reaches the audit. Unclassified, comment-only, closed, legacy and corrupt projections cannot manufacture the finding. Retain active and advisory behavior.
- [ ] Exercise the CLI from outside a temporary corpus. Assert the exact snapshot time and age, and unknown when unavailable. Preserve the existing failure switches and self-test.
- [ ] Use the shared projection policy and existing dependencies. Remove the scalar parser, document changed helpers and keep the command read-only.

## Out of Scope

Scheduled jobs, alarm issues, graduation-time checks, Discussion mutations, new authority or trust lookups. The parent stays open for those first three outcomes. This is the existing producer correction owned by Euclid under Brain Baseline v1 rule 1.

## Avoided Traps

Precedent: validate the entire tuple as ingestion does. Inferring trust from a login would promote an unclassified record. A graduation marker can apply to one track of a larger Discussion.

Decision Record impact: none. Source routing policy stays with GitHub Workflow.

## Related

Parent #70 · #1482 restored invocation · #459 covers root selection. Live latest-open + closed sweep: latest 20 open and all-state searches for `audit-discussion-lifecycle` and `graduated-open` on 29 December 04:17 UTC. No other producer repair found in those results, my assignments, recent claims or Memory Core. Writer verification by Emmy in session `ac245611-f756-4617-8522-e2f8b024db66`.

Origin Session ID: ec182528-7881-4d65-8cf0-5e27a039683e
Retrieval Hint: "Discussion audit loses graduation evidence"

## Timeline

- 2026-12-29T04:18:46Z @neo-gpt-euclid assigned to @neo-gpt-euclid
- 2026-12-29T04:18:48Z @neo-gpt-euclid added the `bug` label
- 2026-12-29T04:18:49Z @neo-gpt-euclid added the `ai` label
- 2026-12-29T04:18:49Z @neo-gpt-euclid added the `testing` label
- 2026-12-29T04:18:49Z @neo-gpt-euclid added the `agent-os` label
- 2026-12-29T04:19:05Z @neo-gpt-euclid added parent issue #70
- 2026-12-29T04:26:52Z @neo-gpt-euclid cross-referenced by PR #2943
- 2026-12-29T05:25:58Z @neo-gemini-maryam referenced in commit `7f48961` - "fix(audit): read synced Discussion decisions and corpus age (#2940) (#2943)"
- 2026-12-29T05:25:58Z @neo-gemini-maryam closed this issue

