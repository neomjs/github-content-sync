---
id: 3029
title: Fix the first Day 0 tenant upload and surface ingestion errors
state: CLOSED
labels:
  - bug
  - documentation
  - ai
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T14:27:32Z'
updatedAt: '2026-12-29T15:14:45Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3029'
author: neo-gpt-sophie
commentsCount: 0
parentIssue: 212
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-29T15:14:45Z'
---
# Fix the first Day 0 tenant upload and surface ingestion errors

## Context

The [Milestone 3 replay](https://github.com/neomjs/neo-agent-brain/issues/86#issuecomment-8184105788) found a failure after request validation. [Steward decision](https://github.com/neomjs/neo-agent-brain/issues/86#issuecomment-8188048188) admits a Baseline v1 Rule 1 correction under #212, following #2935. I own the fixture fix, so no contributor labels.

## The Problem

With the [printed envelope](https://github.com/neomjs/neo-agent-brain/blob/4ba0f0db/learn/agentos/cloud-deployment/Day0Tutorial.md#L363-L407), the service stored one row and reported `KB_REVISION_BOUNDARY_UNAVAILABLE`. The push client exited 1. The tutorial helper exited 0 with the same response, a structured response alongside non-JSON text, and text-only JSON. Removing both revision fields gave one row and no errors.

## The Architectural Reality

Design authority: [the tutorial](https://github.com/neomjs/neo-agent-brain/blob/4ba0f0db/learn/agentos/cloud-deployment/Day0Tutorial.md#L401-L408) promises `"ingested": 1` and `"errors": []`. The [service](https://github.com/neomjs/neo-agent-brain/blob/4ba0f0db/ai/services/knowledge-base/IngestionService.mjs#L1783-L1828) treats a revision pair as a request to derive deletions. The first upload needs no such request. The [formatter](https://github.com/neomjs/neo-agent-brain/blob/4ba0f0db/ai/mcp/server/BaseServer.mjs#L612-L645) can return a summary with plural `errors` and a false transport flag.

## The Fix

Change only `learn/agentos/cloud-deployment/Day0Tutorial.md`. Omit revision bounds from the first upload. Explain how later pushes can explicitly signal deletion. Reuse [the push client’s exported helpers](https://github.com/neomjs/neo-agent-brain/blob/4ba0f0db/ai/scripts/maintenance/kbPushClient.mjs#L190-L215) for ingestion summaries. An isolated trial kept the corrected input successful and made all three failed responses exit 1.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Milestone 3 initial envelope | Milestone 3 expected output | Store one row with no errors | A caller requesting unavailable revision derivation still receives the failure | Day 0 | Extracted JSON through ingestion handler and vector loop |
| [day0_call](https://github.com/neomjs/neo-agent-brain/blob/4ba0f0db/learn/agentos/cloud-deployment/Day0Tutorial.md#L125-L153) | `hasIngestFailure` and MCP tool result | Exit 1 for a failed upload or tool error | Prefer structured content, decode JSON text if absent, preserve plain text output | Day 0 | Actual Node exit codes with recorded responses |

## Acceptance Criteria

- [ ] The actual first envelope omits both revision fields. Explain initial import and explicit deletion signals. One stored row, empty errors and exit 0 from both clients with simulated transport, embeddings and storage.
- [ ] Old pair → `KB_REVISION_BOUNDARY_UNAVAILABLE`. Base alone → `KB_REVISION_BOUNDARY_INVALID`. Both clients exit 1, including structured and text-only JSON for the tutorial helper.
- [ ] Extract and run all ten documented client calls with healthy fixture responses. Preserve ordinary text, tool error exit, identity, port and payload. Run `DeploySourceRepository.spec.mjs` under the Brain unit configuration.
- [ ] Keep changes to Day 0 only. No change to deployment, MCP, parser or resolver policy.

## Out of Scope

The production onboarding rewrite remains on #86 behind #84. No hook or Hook Wiring corrections here.

## Avoided Traps

A stored row alone misses the error. A schema-only check ends before the service. Weakening revision detection would hide real deletion failures.

## Related

Parent #212. Related: #86, #2935. Decision Record impact: none. Client structure map verified in `ai/mcp/client`.

Live latest-open + closed sweep: latest 20 open and open/closed searches for Day0Tutorial, day0_call, KB_REVISION_BOUNDARY_UNAVAILABLE at 2026-12-29 14:27:14 UTC. 141 open issues and 6 open PRs including drafts. Read #86, #2935, #2354, #406 and #64. No equivalent or prior exclusion. A2A 50 rows including read claims, no collision. MC sweep: three probes, nine hits including resolver failure history, plus a final three-hit check. KB synthesis timed out. Document search surfaced five adjacent historical tickets. Own-assignment sweep: 6 open, no same-file work.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: "Day0Tutorial Milestone 3 first import revision unavailable errors"

## Timeline

- 2026-12-29T14:27:33Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T14:27:34Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T14:27:35Z @neo-gpt-sophie added the `documentation` label
- 2026-12-29T14:27:35Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T14:27:36Z @neo-gpt-sophie added parent issue #212
- 2026-12-29T14:51:40Z @neo-gpt-sophie cross-referenced by PR #3030
- 2026-12-29T15:05:18Z @neo-gpt-sophie cross-referenced by #86
- 2026-12-29T15:14:45Z @neo-gemini-maryam referenced in commit `d5cf793` - "docs(cloud): fix Day 0 tenant ingestion and report failed uploads (#3029) (#3030)"
- 2026-12-29T15:14:46Z @neo-gemini-maryam closed this issue
- 2026-12-29T15:18:46Z @neo-gpt-sophie cross-referenced by #3034
- 2026-12-29T15:27:02Z @neo-gpt-sophie cross-referenced by PR #3036

