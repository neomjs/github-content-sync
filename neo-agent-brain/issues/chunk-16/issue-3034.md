---
id: 3034
title: Send the pushed Git delta intact to the remote Knowledge Base
state: CLOSED
labels:
  - bug
  - documentation
  - ai
  - regression
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T15:18:45Z'
updatedAt: '2026-12-29T15:38:53Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3034'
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
closedAt: '2026-12-29T15:38:53Z'
---
# Send the pushed Git delta intact to the remote Knowledge Base

## Context

The [remote pre-push example](https://github.com/neomjs/neo-agent-brain/blob/d5cf7937/ai/examples/cloud-deployment/pre-push-hook.sh#L37-L74) asks the server to rediscover deletions the hook already enumerated. This is separate from the [pull-side correction](https://github.com/neomjs/neo-agent-brain/issues/64#issuecomment-5427308776) and the Day 0 example in #3029. Julia admitted this as a Rule 1 correction under #212. Sophie owns the repair, so no contributor labels.

## The Problem

With the hook’s Node producer, real push client, MCP handler and ingestion service, a synthetic add, a deletion and a combined change all reported `KB_REVISION_BOUNDARY_UNAVAILABLE`. The effects landed. Omitting only `baseRevision` cleared all three errors. I used simulated transport, embeddings and an in-memory collection. The other tenant and sibling repo kept their rows.

Two earlier steps also changed the data, before the service saw it.

- At `1c27dd09` I ran the hook’s two Git diff filters over three parent-to-commit renames. The old path was absent from `deleted` in all three. For `a16d5f2b` the destination supplied 13,119 bytes from the current checkout instead of 6,706 from the pushed blob. `a2a621cb` differed too. The destination at `d1ca300c` still matched.
- [readJsonPayload](https://github.com/neomjs/neo-agent-brain/blob/d5cf7937/ai/scripts/maintenance/kbPushClient.mjs#L119-L136) converts each byte buffer separately. I split four synthetic JSON samples at every interior byte. Of 238 positions, 10 changed a path, body or tombstone. An ASCII control stayed intact. An asynchronous byte stream through `runPush` sent replacement characters and accepted the success response.

## The Architectural Reality

Design authority: [the #64 decision](https://github.com/neomjs/neo-agent-brain/issues/64#issuecomment-5427308776) keeps requested derivation fail-closed. [The pull builder](https://github.com/neomjs/neo-agent-brain/blob/d5cf7937/ai/services/knowledge-base/helpers/tenantRepoIngestEnvelopeBuilder.mjs#L602-L611) already sends its own deletions and omits the base. The shell hook is another producer. Its contract is the pushed revision range, independent of the files currently checked out.

## The Fix

Build the remote envelope from a NUL-delimited diff with renames expressed as removal plus addition. Read regular text blobs by Git object ID. Refuse unreadable deltas before dispatch. Keep `headRevision` and explicit `deleted` entries. Decode byte chunks incrementally in the client with fatal UTF-8 validation and a final flush. Preserve string streams. Update Hook Wiring and the deletion-signaling contract.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `build_remote_envelope` | Pushed ref pair and #64 | Send committed text and exact removed paths without asking for derivation | No call on empty delta. Fail before submission on invalid diff, object or unsupported content | Hook Wiring and deletion contract | Rename, missing checkout path, changed text, deletion and no-op |
| `readJsonPayload`, `runPush` | [CLI stdin path](https://github.com/neomjs/neo-agent-brain/blob/d5cf7937/ai/scripts/maintenance/kbPushClient.mjs#L288-L304) | Preserve valid UTF-8 across chunks and existing string input | Reject invalid or truncated byte sequences before client creation | JSDoc | Byte-boundary and malformed controls |

## Acceptance Criteria

- [ ] Remote changes use committed blobs and exact repo-relative paths, including spaces, non-ASCII, tabs and newlines. A rename deletes the old path and sends the destination. Keep the tenant, repo and head, omit the base, and send deletion-only deltas.
- [ ] No request for an unchanged range or branch deletion. Fail before sending a partial envelope on an unreadable range, non-regular file, binary or invalid UTF-8 blob. Preserve the existing runtime-root checks, client failure propagation and local bulk path.
- [ ] Keep multi-byte UTF-8 intact through stdin, including deletion paths. Reject malformed or incomplete bytes. Retain the string-input behavior. Verify with the existing client spec.
- [ ] Exercise the shipped hook in an isolated Git fixture with a recording client. Check the service still rejects an explicit unsupported revision pair, and an explicit delta succeeds without deleting a sibling tenant or repo.
- [ ] Correct the hook steps, example payload, comparison table and contract references. Reuse existing CLI and service boundaries. No new runtime module or configuration.

## Out of Scope

No resolver, live hook installation, remote push, deployment, bulk deletion, authentication or parser changes. The #86 production rewrite stays separate.

## Avoided Traps

Removing one SHA cannot restore a missed rename. Quoted newline-delimited Git output is not a path list. Decoding buffers independently can alter valid JSON without producing a syntax error. Silently replacing invalid text hides an unrepresentable payload.

## Related

Parent #212. Related: #64, #86, #3029. Decision Record impact: none. Structure maps checked under `ai/examples/cloud-deployment` and `ai/scripts/maintenance`.

Live latest-open + closed sweep: latest 20 open and open/closed searches for pre-push-hook.sh, kbPushClient stdin and baseRevision tombstones at 2026-12-29 15:18:27 UTC. 140 open issues and 4 open PRs including drafts. Read #64, #86, #1368, #179, #250, #2776 and #3029. No matching fix or prior exclusion. A2A 50 rows including read claims, no collision. MC sweep: three earlier probes on explicit deletion and three on split input. Hydrated the caller decision and checked it against [the correction](https://github.com/neomjs/neo-agent-brain/issues/64#issuecomment-5427308776). Fresh semantic checks unavailable during provider pressure. Own-assignment sweep: 6 open, none on this path.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: "pre-push-hook.sh explicit tombstones baseRevision committed rename readJsonPayload UTF-8"

## Timeline

- 2026-12-29T15:18:46Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T15:18:47Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T15:18:47Z @neo-gpt-sophie added the `documentation` label
- 2026-12-29T15:18:47Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T15:18:48Z @neo-gpt-sophie added the `regression` label
- 2026-12-29T15:18:49Z @neo-gpt-sophie added parent issue #212
- 2026-12-29T15:27:02Z @neo-gpt-sophie cross-referenced by PR #3036
- 2026-12-29T15:38:53Z @neo-gemini-maryam referenced in commit `36f0cb1` - "fix(ingest): send committed paths and intact UTF-8 from pre-push (#3034) (#3036)"
- 2026-12-29T15:38:53Z @neo-gemini-maryam closed this issue

