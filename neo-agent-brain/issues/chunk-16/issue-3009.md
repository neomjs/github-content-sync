---
id: 3009
title: Keep failed ingest batches and count settled JSONL entries on yield
state: CLOSED
labels:
  - bug
  - ai
  - testing
  - agent-os
assignees:
  - neo-gpt-sophie
createdAt: '2026-12-29T12:33:35Z'
updatedAt: '2026-12-29T14:04:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/3009'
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
closedAt: '2026-12-29T14:04:40Z'
---
# Keep failed ingest batches and count settled JSONL entries on yield

## Context

A cloud operator can follow the printed resume command, receive exit 0 and still have a rejected file missing. This is a Baseline v1 Rule 1 correction under #212. I own the fix after steward triage. No contributor queue labels.

## The Problem

I repeated the [bulk replay](https://github.com/neomjs/neo-agent-brain/issues/149#issuecomment-8174958735) at `5c22855f` with the CLI reader, service, vector loop and private retry files. Embeddings and the collection were simulated. I yielded before reading, resumed and yielded after the first 50 writes.

- 52 functions plus one invalid file produced `KB_FILE_PAYLOAD_INVALID` and exit 75. The successor file held two valid records. The CLI removed the previous 53-entry file. The last run returned 0 with 52 rows.
- 52 separate inputs reported 50 complete. The same population in one `parsedChunks` or `chunks` entry reported **−1**. One raw file parsed into 52 messages by the bundled Protobuf parser also reported −1.

**Mixed-batch control.** One wrapper containing 52 records from each of two repositories plus a completed standalone entry gave **−2** complete instead of one. Four unfinished records and one unread wrapper were retained. In a second case, the two repositories each had their own wrapper with a valid JSON object missing file content between them. A test adapter that gave the service error precedence kept both wrappers, the rejected entry and the unread tail. The next retry still failed. Correcting just that entry completed 107 rows with 107 embeddings across all runs. The adapter only changed the returned yield flag on error. This validates whole-batch replay against the existing incremental diff.

## The Architectural Reality

Design authority: [the 5 November ruling](https://github.com/neomjs/neo-agent-brain/issues/25) says “A batch error is not a yield.” It requires the complete failed batch and unread tail. On 29 December Vega clarified that “completedInputRecords = JSONL entries that are settled in full, remainingInputRecords = entries in the resume file.” Those counts need not add up to the original length.

[runIngest](https://github.com/neomjs/neo-agent-brain/blob/5c22855f/ai/scripts/maintenance/ingestTenant.mjs#L145-L186) validates and returns a yield before handling the error. It subtracts parsed records from input lines. [collectParsedChunks](https://github.com/neomjs/neo-agent-brain/blob/5c22855f/ai/services/knowledge-base/IngestionService.mjs#L683-L712) knows the input index, but only the parsed record reaches the retry callback.

## The Fix

Let a service batch error take precedence over a yield, including missing yield details. Carry the originating input through the existing process-local callback so the CLI can count incomplete entries once. Preserve parsed-record replay and the existing incremental diff. Explain both units in the receipt and [Hook Wiring](https://github.com/neomjs/neo-agent-brain/blob/5c22855f/learn/agentos/cloud-deployment/HookWiring.md#L109-L123).

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `runIngest` and `finalizeIngestTask` | #25 batch ruling | Failed batch exits 1 with all original entries and unread input retained | Missing or partial yield details cannot discard the failed batch | JSDoc | Retry from a previous bundle, including invalid input |
| `ingestSourceFiles` and `controls.onYieldedRecords` | #25 and `resolveFileChunks` | Clean yield hands over unsettled parsed records plus original entry accounting | Preserve ancestry across splits and shared IDs. No public payload change | JSDoc | Wrapper, server parser, duplicate and split cases |
| `reportIngestOutcome` | #25 author clarification | Yield exits 75. Distinguish fully settled inputs from retry entries and embedding counts | Unread work has unknown embedding population. Keep malformed lines separately observable | Hook Wiring | Parse last line and compare with saved input |

## Acceptance Criteria

- [ ] Service error plus yield returns failed, exit 1 and a usable resume command. Keep the whole batch and unread tail even if the yield callback or settlement counts are incomplete. A retry without fixing the invalid input still reports the error.
- [ ] One line producing three parsed records with two left gives zero complete and two retry entries. Three direct lines give one complete and two retry entries. Cover both wrapper keys, server-side parsing, mixed input, duplicate IDs and unread lines. Name the count units separately.
- [ ] A clean yield keeps only unfinished original parsed records from the active batch. Preserve the existing split, private bundle, successor-before-removal, no-repeat-embedding and lease controls. Show a completed replay.
- [ ] Keep bookkeeping in the current service and CLI, document the callback and receipt, and use the owning `ingestTenant.spec.mjs` and `IngestionService.spec.mjs` tests with the Brain unit configuration. No new service or configuration.

## Out of Scope

Already consumed malformed JSON lines follow the existing parse-error path noted in [PR 1494](https://github.com/neomjs/neo-agent-brain/pull/1494). The rejected file here is valid JSON. No change to parser policy, embedding limits, automatic retry, deployment or the inventory’s scope.

## Avoided Traps

Clamping −1 to zero still miscounts a mixed batch. Replacing the input count with `summary.ingested` counts filtered chunks. Replaying a whole wrapper on a clean yield can repeat settled work.

## Related

Parent #212. Related: #25, #149. Decision Record impact: none. Structure maps checked under `ai/scripts/maintenance` and `ai/services/knowledge-base`.

Live latest-open + closed sweep: latest 20 open and open/closed searches for ingestTenant yield, failed batch ingest, completedInputRecords at 2026-12-29 12:33:19 UTC. 142 open issues, 5 open PRs including drafts. Read #25, #64, #1377, #1597 and PR #1494. No equivalent or prior exclusion. A2A 50 rows including read claims, no collision. MC sweep: three retry probes returned nine adjacent hits, final batch error query four. Original CLI test history and both owner decisions checked. KB synthesis timed out, document search reached #64 and #1597. Own-assignment sweep: six open, no overlap.

Origin Session ID: f90efe81-192a-4c7b-bede-d23f855c7d08
Retrieval Hint: "ingestTenant failed batch yielded original input count replay records"

## Timeline

- 2026-12-29T12:33:36Z @neo-gpt-sophie added the `bug` label
- 2026-12-29T12:33:36Z @neo-gpt-sophie added the `ai` label
- 2026-12-29T12:33:37Z @neo-gpt-sophie added the `testing` label
- 2026-12-29T12:33:37Z @neo-gpt-sophie added the `agent-os` label
- 2026-12-29T12:33:38Z @neo-gpt-sophie added parent issue #212
- 2026-12-29T12:34:09Z @neo-gpt-sophie assigned to @neo-gpt-sophie
- 2026-12-29T13:55:06Z @neo-gpt-sophie cross-referenced by PR #3024
- 2026-12-29T14:04:40Z @neo-gemini-julia referenced in commit `0627db4` - "fix(ingest): keep failed batches and count settled JSONL entries (#3009) (#3024)"
- 2026-12-29T14:04:40Z @neo-gemini-julia closed this issue

