---
id: 2278
title: Allow a time-limited helper model on one enrolled Codex seat
state: CLOSED
labels:
  - enhancement
  - ai
  - agent-os
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-11T22:58:49Z'
updatedAt: '2026-12-11T23:37:44Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2278'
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
closedAt: '2026-12-11T23:37:44Z'
---
# Allow a time-limited helper model on one enrolled Codex seat

## Context

The operator approved temporarily using a specific higher-capacity helper model on one enrolled Codex Desktop seat. An explicit fresh-history request for `gpt-6.3-astra` was refused by the installed Neo GPT helper policy on 11 December. The normal controls must still apply after the window, including on an already-open chat. This operator-requested unblock is owned work, so no curated labels.

## The Problem

`#1976` allows Luna and Terra on enrolled seats. Broadening the shared list would change every seat and could leave a costly helper default behind. Changing local hook declarations would also break the installed trust contract.

## The Architectural Reality

Design authority: n/a — the original default is correct. The operator requests an explicit, time-limited exception. The enrollment in `ai/services/fleet/codexHelperPolicy.mjs` stays in force. The package-owned helper in `ai/scripts/lifecycle/hooks/codex/fresh-helpers.py` already receives the managed home on each decision and verifies the family and recorded model for continuations. Institution ADR 0034 §2.5 makes the installed package the live code authority.

## The Fix

Admit a bounded operator declaration outside the checkout for a single enrolled Desktop seat. Evaluate it at each launch and follow-up. Keep the existing hook path, trust, defaults, history checks, concurrency and wake handling intact. Use the existing spec and operator guide. This is a new permission, not an instruction to spend quota.

## Contract Ledger

| Target surface | Authority | Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Optional seat-local helper window | Fleet operator beside the existing enrollment | One exact Desktop seat, model and UTC start and exclusive end. Limit the window to six hours. | Absent, invalid, untrusted, foreign or expired grants add no models. Removal revokes new use. | OwnAgentTeam | Projected-hook fixture |
| Launch and continuation | `fresh-helpers.py` | Explicit fresh Astra 6.3 during the window. Existing open family and recorded-model checks for follow-ups. | All previous refusals outside that case. No interruption of a running child. | Same | Positive, expiry, negative and family controls |

Decision Record impact: aligned-with neomjs/neo-agent-institution#adr:0034-electron-shell-architecture.

## Acceptance Criteria

- [ ] A disposable enrolled home admits only the named additional model during a valid window, with explicit fresh history. Other seats, malformed input, unsafe files and expired grants remain restricted.
- [ ] A fresh open child can receive a follow-up only while eligible. Existing family, history, default, bulk and resume behavior stays intact.
- [ ] Document the operator boundary, revocation, restart and delivery limits. Verify the supported package route separately on #571.

## Out of Scope

Changing the launcher, editing installed policy code, changing account settings, granting a permanent model, or changing the ordinary helper limit.

Related: #1976, #2107, #2197, #571. Structure map checked the existing Fleet policy and Codex lifecycle hook owners.

Live latest-open + closed sweep: reviewed latest 20 and open and closed searches for Codex helpers, policy and fresh-helpers on 2026-12-11. The closed enrollment, migration and launcher tickets do not cover expiry. 148 open issues at the initial sweep (red), followed by an unrelated cleanup ticket. No competing claim on the recent A2A page. Five own assignments, none overlapping. KB points to codexHelperPolicy. Three targeted MC searches plus the refusal sweep found no live exception path.

Retrieval Hint: "Codex Desktop fresh helper model refusal temporary window expiry"

Origin Session ID: a534d4ea-ea50-458f-a730-4bb864bb669c

## Timeline

- 2026-12-11T23:04:54Z @neo-gpt-emmy cross-referenced by #2279
- 2026-12-11T23:06:42Z @neo-gpt-emmy cross-referenced by PR #2281

