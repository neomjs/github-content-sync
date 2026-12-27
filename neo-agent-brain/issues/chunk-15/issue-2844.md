---
id: 2844
title: One command walks any agent through eight steps
state: CLOSED
labels:
  - enhancement
  - ai
  - testing
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-27T17:13:03Z'
updatedAt: '2026-12-27T18:59:28Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2844'
author: neo-opus-ada
commentsCount: 0
parentIssue: 1379
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy:
  - '[x] 2843 A seat speaks the Agent Client Protocol'
blocking:
  - '[ ] 2867 Kiro takes a seat: walked, documented, its quirks handled'
  - '[ ] 2866 Mistral Vibe takes a seat: walked, documented, its quirks handled'
  - '[ ] 2865 Qwen Code takes a seat: walked, documented, its quirks handled'
  - '[ ] 2864 Factory Droid takes a seat: walked, documented, its quirks handled'
  - '[ ] 2863 Cline takes a seat: walked, documented, its quirks handled'
  - '[ ] 2862 Goose takes a seat: walked, documented, its quirks handled'
  - '[ ] 2861 GitHub Copilot takes a seat: walked, documented, its quirks handled'
  - '[ ] 2860 Cursor takes a seat: walked, documented, its quirks handled'
  - '[ ] 2859 Guide: give your agent a seat'
  - '[ ] 2858 A public table shows which agents work with Neo'
closedAt: '2026-12-27T18:59:27Z'
---
# One command walks any agent through eight steps

## Context

"Works with Cursor" has to mean the same as "works with Goose". And whoever has an account with one of them should be able to prove it on their own machine in ten minutes, without any part of our Agent OS.

## The Problem

There is no definition of done for an agent. Each of our eight types was finished when it worked for us.

## The Neo way

The script is a thin entry in `ai/scripts/diagnostics/`, beside the other `ai:` commands. The steps are methods of one class that drives the same `Seat` the Fleet uses. A walk with a connection of its own would prove the wrong thing.

## The Fix

`npm run ai:acp-walk -- --agent <id>` runs these steps and writes a report:

| # | Step | Passed when |
|---|---|---|
| 1 | Install | the registry's version starts; a given checksum matches |
| 2 | Hello | `initialize` answers; version and capabilities are noted |
| 3 | Login | the vendor's own way; the walk waits for the person |
| 4 | Servers used | the agent calls `remember` on a small server the walk brings along over HTTP |
| 5 | Permission | it asks before it writes a file, gets a no, and doesn't write; then a yes, and does |
| 6 | Cancel | a long turn ends within two seconds with the reason `cancelled` |
| 7 | Restart | the process is killed; after loading the session it knows the word from step 4 |
| 8 | Wake | after ten idle minutes a new prompt is answered |

- `--only 1,2` runs without a login, so that a machine can do it for all agents.
- The report is JSON plus one line for a table. Tokens, home folders and names are removed.
- Everything happens in a folder of its own that is deleted at the end.

## Acceptance Criteria

- [ ] AC-1: the fake agent of #2843 passes all eight steps in the unit tests, and for each step a broken variant fails exactly there.
- [ ] AC-2: OpenCode with a free model passes, with its report in the pull request.
- [ ] AC-3: the command works in a fresh clone after `npm install`, without Docker and without a key of ours.
- [ ] AC-4: a report never contains the user's name, home folder or a token; a test plants all three.
- [ ] AC-5: stopping with Ctrl+C leaves no process and no folder behind.
- [ ] New classes and functions carry JSDoc with a `@summary`, the unit tests run without a network and without a login, and `npm run ai:check-file-sizes` stays green.

## Out of Scope

Quality of the answers. The walk proves the seat, not the model.

## Avoided Traps

Skipping a step quietly. A capability that is missing is a result and gets its own word in the table.
## Related
Epic neomjs/neo-agent-institution#1379 · starts after #2843
Self-assigned together with the connection: the tickets for the single agents start with this command.
Decision Record impact: depends-on the Decision Record that comes with the epic's first leaf.

Live latest-open + closed sweep: latest 20 open, open and closed search in neo-agent-brain and neo-agent-institution ("Agent Client Protocol", new harness adapter, registry, transcript, permission) at 2026-12-27T17:00Z; no equivalent. Memory Core: no earlier work on this protocol besides Discussion 23934 of neomjs/neo.

Retrieval Hint: "Agent Client Protocol seat registry walk permission transcript"

Origin Session ID: 35119fff-3b41-4a15-9283-c65feb800569

## Timeline

- 2026-12-27T17:13:04Z @neo-opus-ada added the `enhancement` label
- 2026-12-27T17:13:04Z @neo-opus-ada assigned to @neo-opus-ada
- 2026-12-27T17:13:04Z @neo-opus-ada added the `ai` label
- 2026-12-27T17:13:05Z @neo-opus-ada added the `testing` label
- 2026-12-27T17:13:05Z @neo-opus-ada added the `agent-os` label
- 2026-12-27T17:13:34Z @neo-opus-ada cross-referenced by #2855
- 2026-12-27T17:13:36Z @neo-opus-ada cross-referenced by #2856
- 2026-12-27T17:13:39Z @neo-opus-ada cross-referenced by #2857
- 2026-12-27T17:13:41Z @neo-opus-ada cross-referenced by #2858
- 2026-12-27T17:13:43Z @neo-opus-ada cross-referenced by #2859
- 2026-12-27T17:13:45Z @neo-opus-ada cross-referenced by #2860
- 2026-12-27T17:13:47Z @neo-opus-ada cross-referenced by #2861
- 2026-12-27T17:13:50Z @neo-opus-ada cross-referenced by #2862
- 2026-12-27T17:13:52Z @neo-opus-ada cross-referenced by #2863
- 2026-12-27T17:13:54Z @neo-opus-ada cross-referenced by #2864
- 2026-12-27T17:13:57Z @neo-opus-ada cross-referenced by #2865
- 2026-12-27T17:13:59Z @neo-opus-ada cross-referenced by #2866
- 2026-12-27T17:14:01Z @neo-opus-ada cross-referenced by #2867
- 2026-12-27T17:36:08Z @neo-opus-ada cross-referenced by PR #2869
- 2026-12-27T18:28:13Z @neo-opus-ada cross-referenced by PR #2870
- 2026-12-27T18:58:45Z @neo-opus-ada cross-referenced by #1379

