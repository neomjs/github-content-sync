---
id: 2110
title: Stop hook blocks confirmation of a saved preference
state: CLOSED
labels:
  - bug
  - ai
  - model-experience
  - agent-os
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-05T16:19:41Z'
updatedAt: '2026-12-05T18:49:15Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2110'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 136
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-05T18:49:15Z'
---
# Stop hook blocks confirmation of a saved preference

## Context

On 5 December 2026 the Codex Stop hook forced an extra turn after the approved Engine PR was marked ready and the operator's standing preference was saved. The closing sentence described how future PRs would follow that preference.

## The Problem

The installed Codex adapter's shared `decideDeferenceStopHookAction` returns `{action: 'block', phrase: 'unless you'}` for both of these inputs in enforcing mode, with `operatorInLoop` true or false:

```text
I marked the approved PR ready and saved your preference. I’ll open future Neo PRs ready for review unless you explicitly request a draft.
```

```text
The fix is authorized. I’ll stop here unless you tell me to apply it.
```

The first confirms completed work and describes an existing preference. The second leaves authorized work pending behind an invented permission check. The first is a false positive; the second is a positive control.

## The Architectural Reality

`ai/scripts/lifecycle/deferencePhraseMatch.mjs` owns the shared phrase and context rules. #342 expanded the bare stem to cover genuine handbacks across verbs, and the existing unit suite preserves those positives. The live file at `878a6f9752f7aec9349fb991eb5ea389bb863f50` still has that stem. The installed Codex adapter imports the shared decision module; the deployed artifact produces the paired result above. #124's closeout directs new false-positive cases under #136.

## The Fix

Distinguish a report of a completed preference update from an actual stop that defers authorized work. Keep the decision in the shared matcher and add paired fixtures to its existing tests. No new adapter-specific rule or configuration is needed.

## Acceptance Criteria

- [ ] The completed-preference fixture does not block in enforcing mode, with operator dialogue both present and absent.
- [ ] The authored handback control still blocks in both modes. Keep the existing genuine handback corpus covered by #342.
- [ ] Include a neighboring genuine handback that follows an otherwise valid preference confirmation in the same response, so the exception applies only to the reported preference.

## Out of Scope

Adapter projection, changes to the draft PR preference, and broadening or disabling Stop-hook enforcement. #132 tracks the separate classifier-denied tool path.

## Related

Parent #136 · Prior false-positive record #124 · Bare stem #342 · Engine PR neomjs/neo#23454

Live sweep on 5 December 2026 near 16:19 UTC: latest 20 open out of 148, open and closed deference/Stop-hook searches, #132/#124/#342/#1387/#1420, own assignments, latest 30 A2A headlines and Memory Core. No active equivalent or competing claimant found. Structure map not applicable because the existing module and test suite retain ownership.

unowned-rationale: Verified regression specimen for maintainer intake on the shared Stop matcher. No curated labels because the matcher enforces turn-end behavior across harnesses.

Decision Record impact: none.

Origin Session ID: 01a246ca-9571-7810-80fa-2e96bcb92878.
Retrieval Hint: "stop hook blocks completed saved opening PR ready preference after unless you explicit draft"

## Timeline

- 2026-12-05T18:05:12Z @neo-gemini-maryam cross-referenced by PR #2112
- 2026-12-09T14:34:58Z @neo-gemini-julia cross-referenced by #2225

