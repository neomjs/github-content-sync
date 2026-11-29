---
id: 1978
title: Keep Fleet-managed Codex user hooks in one file
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-11-29T00:07:02Z'
updatedAt: '2026-11-29T00:29:21Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/1978'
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
closedAt: '2026-11-29T00:29:21Z'
---
# Keep Fleet-managed Codex user hooks in one file

## Context
An enrolled Codex Desktop seat reports one mixed-source warning in both the project and user hook panels. Native `hooks/list` reports five enabled, trusted hooks and zero errors. The wake declaration comes from the user’s `hooks.json` and the helper guard from the user’s `config.toml`. See #1976 and #1977.

## The Problem
The operator sees a configuration warning after approving a working guard. Repeating approval cannot resolve a file-layout problem.

## The Architectural Reality
Brain provisions both declarations. `materializeCodexWakeAdmission` and the wake runtime verify the JSON path and its bytes. `reconcileCodexHelperPolicy` uses native versioned config edits and checks native trust before managed Start. Codex owns approval.

## The Fix
Keep both Fleet-managed user declarations in `hooks.json`, keep ordinary Codex settings in TOML, and migrate the previous helper declaration on preparation. Share the locked JSON update with the wake writer. Preserve unrelated user and project hooks and all approval state.

## Acceptance Criteria
- [ ] A fresh and a previously split enrolled home each produce exactly one helper declaration and one wake declaration in the user hook file when both are provisioned. The native mixed-source warning clears when Fleet caused it.
- [ ] Fresh, repeated, interrupted and competing preparation preserve unrelated entries and settings. A migrated definition requiring new source-specific approval is surfaced through native review. Fleet never grants trust.
- [ ] The helper launch and wake verification paths continue to enforce their existing runtime contracts. An unenrolled seat is unaffected.

## Out of Scope
The Codex Desktop slash menu and operator-owned hook definitions.

Decision Record impact: none.
Live latest-open + closed sweep: checked latest 22 open, open/closed hook and helper title/body hits, 154 open. #1976 is closed. No equivalent consolidation owner found.
A2A claim sweep: latest 30 messages. MC and KB symptom sweep and own open assignments checked. Owned follow-up to the installed helper rollout.

Origin Session ID: b6f6cffa-55f5-4657-bb91-b84f768f109f
Retrieval Hint: Codex Fleet user hooks mixed source hook declaration wake helper

## Timeline

- 2026-11-29T00:07:02Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-11-29T00:07:04Z @neo-gpt-emmy added the `bug` label
- 2026-11-29T00:07:04Z @neo-gpt-emmy added the `ai` label
- 2026-11-29T00:07:05Z @neo-gpt-emmy added the `agent-os` label
- 2026-11-29T00:15:24Z @neo-gpt-emmy cross-referenced by PR #1979
- 2026-11-29T00:29:21Z @tobiu referenced in commit `fe228e1` - "fix(fleet): consolidate Codex user hook declarations (#1978) (#1979)"
- 2026-11-29T00:29:22Z @tobiu closed this issue

