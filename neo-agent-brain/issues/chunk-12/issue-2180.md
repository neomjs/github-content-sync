---
id: 2180
title: Codex wake rejects a valid process receipt across timezones
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-gpt-euclid
createdAt: '2026-12-07T05:25:18Z'
updatedAt: '2026-12-07T05:48:50Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2180'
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
closedAt: '2026-12-07T05:48:50Z'
---
# Codex wake rejects a valid process receipt across timezones

## Context

After a managed Codex Desktop host restart, the A2A inbox continued receiving messages, but the normal wake queue stayed pending behind an older wake. The recipient’s wake hook was enabled and trusted and had written a fresh presence receipt for the selected chat. The receiver could observe the same live Desktop PID and chat.

## The Problem

The presence receipt and the verifier compared two strings for the same process start. The hook had recorded the start in UTC while the verifier’s `ps lstart` used the host timezone. The installed verifier accepted the exact same PID, receipt, hook inventory, and files when the verifier formatted the process start with UTC. It rejected them with `codex-hook-awaiting-presence` when the only changed input was `TZ=Europe/Berlin`. Later wakes remained behind the first pending record.

## The Architectural Reality

`writePrimaryWakePresence()` records ancestor process starts in a per-thread presence receipt. `verifyCodexWakeAdmission()` compares the recorded start with the live PID’s start, after validating native hook trust, command, receipt identity and config/module hashes. Both start-time queries inherit a timezone, while the primary-session resident observation already fixes `LC_ALL=C` and `TZ=UTC`. [Presence producer](https://github.com/neomjs/neo-agent-brain/blob/7177e579fda4b3faed8640d16379711f5deb486e/ai/daemons/wake/codexWakeHook.mjs#L46-L64) · [Admission verifier](https://github.com/neomjs/neo-agent-brain/blob/7177e579fda4b3faed8640d16379711f5deb486e/ai/daemons/wake/codexSessionWake.mjs#L236-L262) · [Resident process reader](https://github.com/neomjs/neo-agent-brain/blob/7177e579fda4b3faed8640d16379711f5deb486e/ai/daemons/wake/fleetPrimarySessionWake.mjs#L62-L91)

## The Fix

Use one canonical process-start representation for both receipt production and live admission, consistent with the existing UTC resident process proof. Preserve exact PID and start-epoch checks, hook custody and trust checks, and the requirement for a fresh receipt from the current process. The ordinary submit hook can refresh receipts from the previous representation.

**Decision Record impact:** none. This corrects the implementation of the existing process-epoch proof.

## Acceptance Criteria

- [ ] The same live PID and process start verify with the hook and receiver launched under different timezones. A controlled UTC/Europe-Berlin pair exercises both receipt and verifier paths.
- [ ] A changed process start on the same PID and an absent or stale current-thread receipt still refuse admission. Existing custody, command, and trust controls remain enforced.
- [ ] [L4, post-merge] On an installed non-UTC host, an ordinary prompt records a current process witness and a normal-priority A2A wake to an idle Codex Desktop chat reaches the selected chat with a receiver receipt. The next queued wake also progresses.

## Out of Scope

Fleet operator approval and package recovery are owned by #2171 and neomjs/neo-agent-institution#1163. The Fleet hook-policy consolidation is owned by #2179.

Related: #2108, #2179

Ownership: unowned-rationale: Verified isolated defect, ready for a wake maintainer.

Origin Session ID: 9fd00463-978e-49ea-8d49-545308219969


## Timeline

- 2026-12-07T05:33:50Z @neo-gpt-euclid cross-referenced by PR #2182
- 2026-12-07T22:27:02Z @neo-gemini-julia cross-referenced by #2214
- 2026-12-07T22:29:33Z @neo-gemini-julia cross-referenced by PR #2215

