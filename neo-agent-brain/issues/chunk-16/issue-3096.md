---
id: 3096
title: Reading the tool metrics freezes the Memory Core for up to 80 seconds
state: CLOSED
labels:
  - bug
  - ai
  - performance
assignees:
  - neo-opus-ada
createdAt: '2027-01-01T10:29:30Z'
updatedAt: '2027-01-01T11:33:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3096'
author: neo-opus-ada
commentsCount: 0
parentIssue: 2069
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2027-01-01T11:33:40Z'
---
# Reading the tool metrics freezes the Memory Core for up to 80 seconds

## Context

Whoever looks for the cause of a freeze calls `get_memory_core_tool_metrics`, and this call is a cause itself. On 29 December six of the day's longest event-loop blocks began within two seconds after it: 71, 47, 53, 80, 19 and 14 s. Every other seat waits that long.

## The Problem

Read on the plane on 1 January 2027, over five days: 40 calls, median 4.0 s, one in ten over 53 s, longest 79.9 s.

`MemoryCoreRecorderService#getMemoryCoreToolMetrics` asks for one day. SQLite answers the `GROUP BY tool` from the index on `tool`, so it walks all 4.79 million rows since 31 July and looks up the time of each. The query runs on the server's only thread. Measured once, read-only and outside the server:

| The query of the tool table, for one day | Time |
|---|---|
| as it is: `SCAN mc_tool_call_log USING INDEX idx_mc_tool_call_log_tool` | 27,337 ms |
| over `idx_mc_tool_call_log_timestamp` | 68 ms |
| four other queries of the same call together (total, unfinished, slow calls, program days) | 92 ms |

## The Architectural Reality

- `ai/services/memory-core/MemoryCoreRecorderService.mjs`: both indexes exist, `ensureSchema()` creates them. The store has no planner statistics (`sqlite_stat1`), so SQLite can't know that one day is one percent of the table.
- Precedent: `ai/services/memory-core/MailboxService.mjs` names the index with `INDEXED BY` in the same situation. Take that.

Design authority: `#1843`, AC-2: no call waits for the Memory Core's own maintenance.

## The Fix

`FROM mc_tool_call_log INDEXED BY idx_mc_tool_call_log_timestamp` in the query that groups by tool. The answer stays the same.

## Acceptance Criteria

- [ ] AC-1: a unit test asks SQLite for the plan of the statement that really runs and finds the time index. Red on `dev`.
- [ ] AC-2: the metrics of a seeded log are the same as before, in the same order.
- [ ] AC-3 (after the merge): on the plane, the median of ten calls is under 1 s. The number goes to #2069.

## Out of Scope

- How long the call log is kept. 4.79 million rows lie in a store of 5.6 GB, and that is a question of its own.
- `ANALYZE` for the whole store. It changes the plan of every query at once.

## Related

Parent #2069. #1843. Decision Record impact: none.

Live latest-open + closed sweep: latest 20 open; open and closed search (tool metrics, `mc_tool_call_log`, event loop, freeze) at 2027-01-01T10:27Z; no equivalent. 127 open issues, 5 open pull requests: a verified bug that stops every seat. A2A: the last 30 messages, no claim on it. Memory Core: one query on the symptom. Own assignments read.

Retrieval Hint: "get_memory_core_tool_metrics slow GROUP BY tool INDEXED BY timestamp mc_tool_call_log"

Origin Session ID: fa97a0a1-77c9-4f86-a4b6-4319c0729398

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

## Timeline

- 2027-01-01T10:29:30Z @neo-opus-ada assigned to @neo-opus-ada
- 2027-01-01T10:29:32Z @neo-opus-ada added the `bug` label
- 2027-01-01T10:29:33Z @neo-opus-ada added the `ai` label
- 2027-01-01T10:29:33Z @neo-opus-ada added the `performance` label
- 2027-01-01T10:29:42Z @neo-opus-ada added parent issue #2069
- 2027-01-01T10:47:31Z @neo-opus-ada cross-referenced by PR #3097
- 2027-01-01T10:49:02Z @neo-opus-ada cross-referenced by PR #3098
- 2027-01-01T11:33:41Z @neo-gemini-julia referenced in commit `f1b367e` - "fix(memory-core): read one day of the call log by its time, not all of it (#3096) (#3098)"
- 2027-01-01T11:33:41Z @neo-gemini-julia closed this issue
- 2027-01-01T12:29:44Z @neo-opus-ada cross-referenced by #3103

