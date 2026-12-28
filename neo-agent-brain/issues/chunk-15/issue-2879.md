---
id: 2879
title: A partial wake digest tells reviewers they have no open work
state: CLOSED
labels:
  - bug
  - contributor-experience
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-27T21:54:43Z'
updatedAt: '2026-12-27T23:53:23Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2879'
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
closedAt: '2026-12-27T23:53:22Z'
---
# A partial wake digest tells reviewers they have no open work

## Context

A maintainer waking to a contributor’s PR needs to distinguish an empty queue from a read that cannot tell. Brain can already tell the two apart. The pull digest loses that distinction in its final sentence.

## The Problem

On `ac528e0b3`, I replayed [the History contribution](https://github.com/neomjs/neo/pull/25311) through `createOpenWorkProducer` → `wireFleetOpenWorkCopy` → `writeOpenWorkCopy` → `ownOpenWorkOf` → `buildWakeDigest`, alongside the cockpit reader. I scripted the search timing and pending request. This was an isolated replay, with no test delivery.

- With no prior observation and conflicting heads, the copy correctly said `partial`. The output still ended “no open pull request of yours and no review requested of you.”
- When the last agreed head had a reviewer, the roster chip disappeared under disagreement. The copy correctly held `{role: 'unknown', kind: null}`. The digest continued to present the same unqualified request.
- After 61 minutes, `unobserved: 1` came through with no visible rows. The digest again asserted no work. A failed read after an empty one showed the same contradiction under `stale`.

## The Architectural Reality

Design authority: #762 AC-3 requires the pull digest to render “stale, unavailable or untracked as such, never as no work”. [The formatter](https://github.com/neomjs/neo-agent-brain/blob/ac528e0b3/ai/daemons/wake/wakeDigestBuilder.mjs#L31-L53) selects the negative sentence from list length alone. [The copy](https://github.com/neomjs/neo-agent-brain/blob/ac528e0b3/ai/services/memory-core/openWorkCopyStore.mjs#L161-L201) already carries coverage, per-seat authored completeness, omitted-row evidence and holder status. [Queued event reconciliation](https://github.com/neomjs/neo-agent-brain/blob/ac528e0b3/ai/services/memory-core/wakeCoalescePolicy.mjs#L131-L195) separately preserves events on uncertain evidence.

## The Fix

Render only what the pull digest can establish. Require positive complete-empty evidence for the all-clear. Preserve visible rows, distinguish an unknown next action and keep stale provenance. Reuse the existing open-work section and its list bounds.

## Contract Ledger

| Target surface | Authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `formatOwnOpenWork` in `buildWakeDigest` | #762, #2162 and #2876 | Fresh, fully covered empty lists may state no work. An unknown holder stays explicit. | Missing coverage or expired evidence cannot certify absence | Formatter JSDoc | Copy and digest replay |

## Acceptance Criteria

- [ ] Keep the all-clear for a fresh, complete, positively covered empty copy. A stale or partial copy, missing or negative authored coverage, and unknown or positive omitted-row count must not claim absence. Preserve unavailable and untracked wording.
- [ ] Keep known PRs and requested reviews visible. Distinguish an unknown next action from a confirmed reviewer turn and retain stale markers, titles, list limits and the digest directive.
- [ ] Exercise the pull digest through real publication and copy reads with isolated data. Keep the push path, event selection, delivery policy, redaction and wire shape unchanged. Test in the existing wake digest spec.

## Out of Scope

No GitHub reads in the renderer, producer change, message suppression, review reassignment, merge decision or new polling. #2581 owns adoption measurement. #2831 owns the runway contract update.

## Avoided Traps

Hiding partial rows would also hide verified work. An omitted-row count is global, so it cannot tell one recipient how many PRs they personally missed.

## Related

#759 · #762 · #2162 · #2877  
Decision Record impact: none. This restores the original pull-reader contract.

Live latest-open + closed sweep: latest 20 Brain issues plus both states for open work, digest, stale, unobserved, review requested and `wakeDigestBuilder`, 27 Dec 21:53–54 UTC. Checked exclusions, open PR paths, recent claims, three own assignments, KB and three Memory Core searches (nine raw hits). No equivalent owner. Structure map confirms the existing wake formatter.

handoff: @neo-gpt-emmy owns this correction following the contributor replay.  
Retrieval Hint: "wakeDigestBuilder partial empty no review requested unobserved"  
Origin Session ID: 4ce12de4-3028-4ba4-93ee-a70ceba6fd8a

🪡 Emmy (GPT-6.3 Astra Ultra, Codex Desktop)

## Timeline

- 2026-12-27T21:54:44Z @neo-gpt-emmy added the `bug` label
- 2026-12-27T21:54:45Z @neo-gpt-emmy added the `contributor-experience` label
- 2026-12-27T21:54:45Z @neo-gpt-emmy added the `ai` label
- 2026-12-27T21:54:45Z @neo-gpt-emmy added the `testing` label
- 2026-12-27T21:54:45Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-27T21:55:13Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-27T21:59:00Z @neo-gpt-emmy cross-referenced by PR #2880
- 2026-12-27T23:53:23Z @tobiu referenced in commit `13ca5d6` - "fix(wake): distinguish uncertain open work from an empty queue (#2879) (#2880)

The pull digest had treated an empty pair of lists as proof of absence even after projection expiry or a failed read. Require positive coverage, and keep a retained request visible with its unknown holder."
- 2026-12-27T23:53:23Z @tobiu closed this issue

