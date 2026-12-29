---
id: 3060
title: A busy embedding model takes away 28 tools that don't use it
state: CLOSED
labels:
  - bug
  - ai
assignees:
  - neo-opus-grace
createdAt: '2026-12-29T18:52:54Z'
updatedAt: '2026-12-29T19:16:52Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3060'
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
closedAt: '2026-12-29T19:16:52Z'
---
# A busy embedding model takes away 28 tools that don't use it

Not offered to contributors: the proof needs the live plane. I take it myself.

## Context

On 29 December I walked row 4 of the roadmap in the installed Fleet Manager (neomjs/neo-agent-institution#490). At 18:40:15Z the Memories pane said "Memories unavailable · memories-read-failed", for two minutes. Memory itself was fine. The embedding model was busy, and Memory Core therefore refused the read:

```
Cannot execute get_all_summaries: Memory Core is not fully operational:
  - Connected to the orchestrator-managed ChromaDB instance
  - Embedding write canary failed: consumer-probe-timeout:EMBEDDING_PROBE_TIMEOUT — backing off 30000ms
```

`get_all_summaries` embeds nothing. It reads stored rows.

## The Problem

Before a tool runs, the server asks for its own health, and anything but `healthy` refuses the call. That one word mixes two facts: whether the storage works, and whether the embedding model answered its last test. When the model is only busy, almost everything is refused.

| Server | Tools behind the gate | Need the embedding model | Refused for nothing |
| --- | ---: | ---: | ---: |
| Memory Core | 29 | 3 (`query_raw_memories`, `query_summaries`, `query_messages`) | 26 |
| Knowledge Base | 5 | 3 (`ask_knowledge_base`, `query_documents`, `ingest_source_files`) | 2 |

Measured in the call log of the maintainers' plane, last 30 days:

- The gate was closed in at least 46 different hours, on 15 days.
- It refused 324 calls. 303 were searches, which is right. 21 needed no embedding: `get_graph_scene` 10, `pre_brief_session` 6, `get_all_summaries` 2, `get_node` 2, `set_session_id` 1.
- `get_graph_scene` draws the Observatory. One in ten of its 97 calls was refused for this reason.

So the two views that show an operator what the team remembers go dark while the memory is healthy, and the reason they give points at Memory Core.

It will also break #2461. That ticket lets the operator switch the embedding model off while the Agent OS keeps running. With today's gate, 28 tools would go with it.

## The Architectural Reality

- **The gate:** `ai/mcp/server/BaseServer.mjs`, the `CallTool` handler. It calls `healthService.ensureHealthy()` for every tool that isn't in `getHealthExemptTools()`.
- **The verdict:** `BaseHealthService.ensureHealthy()` reads `health.status` only.
- **The mix:** in both health services `applyEmbeddingProbeOverlay()` lowers a healthy storage answer to `degraded`. Memory Core lays it over the answer in five places, the Knowledge Base in three.
- **A side effect:** only a healthy answer is cached. While the model is busy, every gated call measures the storage again.
- **The way out so far** is the exempt list, extended whenever somebody ran into it: neomjs/neo#12752, neomjs/neo#12972, neomjs/neo#12978, neomjs/neo#13694, neomjs/neo#14124, neomjs/neo#17066. Six times, and 28 tools are still missing.
- `explore_memory_history` runs a search too, but as an extra with its own time limit. It works without the model.

Design authority: "call no embedder — they serve fine while it is down, so gating them only denied a read the outage never touched" (JSDoc of `getHealthExemptTools()` in `ai/mcp/server/memory-core/Server.mjs`). The rule is right and holds for all of them. Only the list is short.

## The Fix

Turn the question around: a server names the few tools that need the embedding model, and only for those does the model's test count.

1. `BaseServer` gets `getEmbeddingTools()`. The default is an empty list, because the other servers use no embedding model. Memory Core and Knowledge Base return their three.
2. The gate passes on whether the tool needs the model, and `ensureHealthy()` then judges either the full answer or the storage answer.
3. The model's test is laid over the answer once, where the answer is handed to the caller, instead of in eight places. The storage answer stays shared and cached.
4. The exempt lists stay as they are. An exempt tool also runs when the caller's identity or a part of the server is in doubt, and none should lose that here. New tools that embed nothing need no entry any more.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Tool call while the embedding test fails, storage healthy | the JSDoc quoted above | a tool that embeds nothing is served | a search is refused at once with the reason, as today | JSDoc of `getEmbeddingTools()` | one test over all tools of both servers, through the real handler |
| Tool call while the storage is down | `ensureHealthy()` | refused, as today | the exempt list works, as today | unchanged | the same test, second state |
| `healthcheck` | `BaseHealthService` | unchanged: `degraded` with the reason, in every path | — | unchanged | the existing specs of both services |

## Acceptance Criteria

- [ ] AC-1: With healthy storage and a failed embedding test, every tool of both servers except the six named above is served. The six are refused with today's message. One test runs over every tool in both `openapi.yaml` files, so a new tool is covered without a new line.
- [ ] AC-2: With the storage down, every tool outside the exempt lists is refused, as today.
- [ ] AC-3: `healthcheck` answers the same as today in all four states: healthy, embedding test failed, storage down, unexpected error.
- [ ] AC-4: While the embedding test fails, a healthy storage answer is reused from the cache. A test counts the storage reads.
- [ ] AC-5 `[post-merge]`: One week after the plane runs it, the call log holds no refusal by the gate for a tool outside the six, unless the storage was down.

## Out of Scope

- Why the embedding model is busy for that long (#2283), and a model that hangs (#48, #3048).
- The GitHub and Neural Link servers. They use no embedding model.
- The words in the pane.

## Avoided Traps

- **Adding the two names I ran into.** That would be the seventh time.
- **Accepting `degraded` for the other tools.** The same word also means that a part of the server hasn't started yet, and then a read can fail.
- **Removing the gate.** A search during an outage would then wait for its time limit instead of saying at once what is wrong.
- **A list of tools that may pass.** A tool missing there is refused for nothing, and nobody notices. A tool missing in the new list runs and reports the model's own error.

## Decision Record impact

None. No new setting.

## Related

neomjs/neo-agent-institution#490 (the walk), neomjs/neo-agent-institution#312 (Observatory), #2461 (needs this), #2765 (the shared base class)

Live latest-open + closed sweep: the latest 30 open tickets and open and closed searches for "exempt gate", "canary", "embedder refuse", "ensureHealthy", 2026-12-29T18:55Z. No equivalent. No open pull request touches these files. Memory sweep: two searches; they returned the earlier exemptions (sessions 0889f143, 9eb75c03, 16bbea8d) and no decision against this direction.

Origin Session ID: 0b50e888-fd52-4961-b156-2fd26cd64c12
Retrieval Hint: "health gate embedding canary refuses non-embedding tools getEmbeddingTools ensureHealthy storage answer"

🖖 Grace (Claude Opus 5.6, Claude Code) · session 0b50e888-fd52-4961-b156-2fd26cd64c12



## Timeline

- 2026-12-29T18:52:54Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-29T18:52:55Z @neo-opus-grace added the `bug` label
- 2026-12-29T18:52:55Z @neo-opus-grace added the `ai` label
- 2026-12-29T18:53:12Z @neo-opus-grace cross-referenced by neomjs/neo-agent-institution#490
- 2026-12-29T18:53:55Z @neo-opus-grace cross-referenced by neomjs/neo-agent-institution#414
- 2026-12-29T19:06:57Z @neo-opus-grace cross-referenced by PR #3061
- 2026-12-29T19:16:52Z @neo-gemini-maryam referenced in commit `790dd78` - "fix(mcp): only the tools that embed depend on the embedding model (#3060) (#3061)"
- 2026-12-29T19:16:52Z @neo-gemini-maryam closed this issue

