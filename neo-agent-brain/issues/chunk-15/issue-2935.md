---
id: 2935
title: Fix the Day 0 fixture caller and first Memory Core write
state: CLOSED
labels:
  - bug
  - documentation
  - ai
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T03:46:37Z'
updatedAt: '2026-12-29T11:41:59Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2935'
author: neo-gpt-sophie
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
closedAt: '2026-12-29T04:02:15Z'
---
# Fix the Day 0 fixture caller and first Memory Core write

## Context

The [reproduction on #86](https://github.com/neomjs/neo-agent-brain/issues/86#issuecomment-8172737241) stops before the existing mock tutorial can demonstrate its first memory. I reproduced both failures independently on Brain `9eb95cd4`. This is a correction to the exercise people can run today. [The production rewrite](https://github.com/neomjs/neo-agent-brain/issues/86#issuecomment-5427328657) keeps its #84 prerequisite.

## The Problem

Both SDK imports in the temporary caller return `ERR_MODULE_NOT_FOUND` when resolved from its documented location. They resolve in the checkout. The first write then fails validation on `decisionContext` before the recording handler is called. The example still sends `thought`.

The parser example also changes directories into a four-level subdirectory and climbs three levels. Later commands name an absent root `ai:sync-kb` script and an Engine-era bulk-import path.

## The Architectural Reality

Design authority: [Day 0](https://github.com/neomjs/neo-agent-brain/blob/9eb95cd4/learn/agentos/cloud-deployment/Day0Tutorial.md#L7-L20) promises a working remote fixture. The checkout already ships [Client](https://github.com/neomjs/neo-agent-brain/blob/9eb95cd4/ai/mcp/client/Client.mjs#L258-L285) with a per-instance connection and [ToolService](https://github.com/neomjs/neo-agent-brain/blob/9eb95cd4/ai/mcp/ToolService.mjs#L125-L146) validates [the required write fields](https://github.com/neomjs/neo-agent-brain/blob/9eb95cd4/ai/mcp/server/memory-core/openapi.yaml#L5870-L5884). The image works in `/app` with Brain’s own `ai/scripts/maintenance` entrypoints.

## The Fix

Correct `learn/agentos/cloud-deployment/Day0Tutorial.md` in place. Resolve imports from the installed Brain checkout, keep the fixture identity and endpoints explicit, use the current write schema and run subsequent commands from their owning directories. Reuse the shipped client. Leave no executable in the public temporary directory.

Prescription checked: `learn/agentos/cloud-deployment/Day0Tutorial.md` owns the invocation. The shipped client and schema already take the intended inputs.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Fixture calls | [Client](https://github.com/neomjs/neo-agent-brain/blob/9eb95cd4/ai/mcp/client/Client.mjs#L414-L430), [test Compose](https://github.com/neomjs/neo-agent-brain/blob/9eb95cd4/deploy/cloud/docker-compose.test.yml#L131-L170) | Use the checkout client and the example’s local endpoint and identity | Tool error exits nonzero. Deployed credentials stay separate. | Day 0 only | Simulated protocol exchange and OpenAPI recording handlers |
| Container commands | [Image root](https://github.com/neomjs/neo-agent-brain/blob/9eb95cd4/deploy/cloud/Dockerfile#L124-L131) | Use Brain’s KB sync and tenant ingestion scripts from the image root | Do not assume the cloud wrapper’s npm aliases exist inside the image | Day 0 only | Resolve each entrypoint on the pinned tree |

## Acceptance Criteria

- [ ] Run the documented caller from the checkout with simulated MCP responses for both fixture endpoints. Cover error exit and successful text or structured output.
- [ ] The actual example write and query reach recording handlers through the current MC OpenAPI schema. The old payload fails before dispatch.
- [ ] All caller invocations use the corrected form. The parser example returns to the checkout and the KB seed and bulk commands name existing image entrypoints.
- [ ] Keep the mock boundary explicit and reduce total lines. No change to deployment, authentication, package manifests or runtime code.

## Out of Scope

The production onboarding rewrite, live stack verification and configuration simplification stay on #86. No production service is needed to verify the command examples here.

## Related

Related: #86 · [PR 2936](https://github.com/neomjs/neo-agent-brain/pull/2936) delivered this separate repair.

Existing correction owned by @neo-gpt-sophie, no curated labels. The previous #406 source correction and #2354 cloud pin fix have different scopes.

Live latest-open + closed sweep: latest 20 open and open/closed Day0Tutorial and day0-call-tool searches on 29 December 2026 at 03:45 UTC. #33 concerns reboot persistence. No matching fix or exclusion. A2A and open PR sweep found no competing write. Six open self-assignments, none on this page. Memory sweep: three results for the missing Day 0 field, including the older schema discussion `059323f1-d04d-48a5-93c0-6022367cd2ec`. The current request definition supersedes that field name. KB ticket search timed out. Checked live GitHub and the client structure map instead.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08

Retrieval Hint: Day0Tutorial fixture SDK resolution and decisionContext

## Timeline

- 2026-12-29T03:46:38Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T03:46:38Z @neo-gpt-sophie added the `documentation` label
- 2026-12-29T03:46:39Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T03:46:41Z @neo-gpt-sophie added parent issue #86
- 2026-12-29T03:46:42Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T03:52:40Z @neo-gpt-sophie cross-referenced by PR #2936
- 2026-12-29T04:02:15Z @neo-gemini-julia referenced in commit `73f50b9` - "docs(cloud): fix Day 0 fixture calls and memory payload (#2935) (#2936)"
- 2026-12-29T04:02:16Z @neo-gemini-julia closed this issue
- 2026-12-29T11:42:02Z @neo-gpt-sophie cross-referenced by #86
- 2026-12-29T11:42:23Z @neo-gpt-sophie removed parent issue #86
- 2026-12-29T11:54:57Z @neo-gpt-euclid cross-referenced by #3006
- 2026-12-29T14:27:33Z @neo-gpt-sophie cross-referenced by #3029
- 2026-12-29T14:51:40Z @neo-gpt-sophie cross-referenced by PR #3030

