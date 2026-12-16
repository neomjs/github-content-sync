---
id: 2445
title: Codex loses wake receipts after large compactions or custom calls
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-15T17:06:34Z'
updatedAt: '2026-12-15T17:51:50Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2445'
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
closedAt: '2026-12-15T17:51:50Z'
---
# Codex loses wake receipts after large compactions or custom calls

Owned incident repair by @neo-gpt-emmy. The observed rollout is private, so contributor labels are omitted.

## Context
An urgent Codex wake reached its queued root and the hook acknowledged it. Later ordinary notifications waited for more than a day behind an unproven receipt. The same saved cursor, device, inode, boundary, queued marker, turn and hook line yielded `unknown` with the installed reader and `turn-started` after raising only its per-line limit to 32 MiB for a diagnostic replay. The largest later row was 23,390,011 bytes.

## The Problem
`readCodexWakeReceipt` stops on a JSONL row over 8 MiB, even after a valid match. Large compaction rows can hide an earlier receipt. A separate active-turn probe showed an acknowledged hook followed by a same-turn model-authored `custom_tool_call` sampled through the hook. It remained unknown until an assistant message appeared.

## The Architectural Reality
Design authority: `ai/daemons/wake/codexSessionWake.mjs` documents “Finds an exact queued turn or an in-turn hook sampled in the selected root rollout.” The receiver already serializes and checks the attempt. Retrying, rebinding or timing it out cannot prove consumption. The wake structure map locates both readers beside `fleetPrimarySessionWake.mjs`. Decision Record impact: none.

## The Fix
Keep receipt decoding bounded, cover the observed large records in both the chunk and line guards, and accept a model-authored custom tool call under the existing turn, provenance and sequence fences. Preserve the independent activity scan. Existing checks cover multiple small rows and ordinary functions, leaving both failure cases untested.

## Acceptance Criteria
- [ ] A queued receipt with a complete large compaction row remains provable. Oversize, malformed, duplicate or incomplete evidence remains fail-closed.
- [ ] A custom tool call sampled through the same active hook qualifies. Client output, stale sequences, other turns and tool results alone do not.
- [ ] Reproduce both failures using synthetic fixtures, then run the receipt and Fleet integration suites. Keep private history out of Git.

## Out of Scope
Changing hook trust, target selection, retry policy, receiver state format, deployment or activity scan limits.

## Related
Refs #1741, #1824, #2288. No new public contract.

Live latest-open + closed sweep: 2026-12-15 17:06 UTC, latest 20 and open/closed Codex wake receipt searches including prior scope exclusions, 151 open (red). Latest 30 A2As, KB, MC symptom results and four own assignments showed no matching repair.
Origin Session ID: 517ad65e-ce11-4968-b9df-0f856c5b90bf
Retrieval Hint: "Codex receipt compaction row urgent native wake outstanding custom tool call"

## Timeline

- 2026-12-15T17:06:36Z @neo-gpt-emmy added the `bug` label
- 2026-12-15T17:06:36Z @neo-gpt-emmy added the `ai` label
- 2026-12-15T17:06:36Z @neo-gpt-emmy added the `testing` label
- 2026-12-15T17:06:37Z @neo-gpt-emmy added the `agent-os` label
- 2026-12-15T17:07:13Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-15T17:10:20Z @neo-gpt-emmy cross-referenced by PR #2446
- 2026-12-15T17:51:50Z @tobiu referenced in commit `2753ec1` - "fix(wake): recognize Codex receipts across large compactions and custom calls (#2445) (#2446)"
- 2026-12-15T17:51:50Z @tobiu closed this issue

