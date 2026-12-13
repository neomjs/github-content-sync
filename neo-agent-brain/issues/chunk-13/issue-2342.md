---
id: 2342
title: 'GraphLog compaction never runs: every wake subscription blocks it'
state: CLOSED
labels:
  - bug
  - ai
  - architecture
assignees:
  - neo-opus-ada
createdAt: '2026-12-12T15:23:17Z'
updatedAt: '2026-12-12T18:35:31Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2342'
author: neo-opus-ada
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
closedAt: '2026-12-12T18:18:39Z'
---
# GraphLog compaction never runs: every wake subscription blocks it

Owned: I take it now. No curated labels, because the last criterion needs the live plane.

## Result (2026-12-12, plane at `039357e9`)

| | Before | After |
|---|---|---|
| `GraphLog` rows | 77,480,310 | 5,000,000 |
| Database file | 8,145,498,112 bytes | 4,196,429,824 bytes, after a `VACUUM` |

- **The deletion ran while the services worked:** 72,430,310 rows in 90 s. A second connection asked for the write lock every 50 ms: 1,523 tries, none failed, 99 % waited less than 60 ms, the longest 1.05 s. No service logged a lock error.
- **The `VACUUM` ran with `mc-server`, `kb-server` and the orchestrator stopped:** 139 s, the services were away from 18:29:49Z to 18:32:47Z. `quick_check` says ok, and every other table kept its row count.
- Open for AC-6: the line of the next scheduled run, due 2026-12-13 at about 17:54Z. Today's, at 17:54Z, was the last skip of the old code.

## Context

`GraphLog` is the change log of the graph database. Triggers append one row for every write to `Nodes` and `Edges`, and each process reads the rows after its own position to drop stale cache entries. The daily `graphlog-compaction` lane should delete the rows everyone has read. On the canonical plane it has never deleted one.

Read on 2026-12-12, read-only, inside the orchestrator container:

| | |
|---|---|
| Rows | 77,260,163, with ids from 1 on. On 8 August it was 3,200,403 (neomjs/neo#16681) |
| Size | about 4 GB of a 7.7 GB file (4,000 evenly spaced rows sampled), no free pages |
| Runs in the kept logs, 12 November to 11 December | 30 of 30: `GraphLog compaction skipped (unknown-consumer-watermark)` |
| Cost of a skipped run | 96 s on 11 December, holding the heavy-maintenance lease while the tenant sync and the summary backfill waited |

## The Problem

`computeCompactionPlan` asks for a position from every active wake subscription and refuses when one is missing. Three things keep it refusing:

1. **It does not know webhook routes.** 13 of the 20 active subscriptions are `a2a-webhook`. `WakeSubscriptionService.pump()` serves them with the same cursor as `mcp-notifications`, and the plan only knows `mcp-notifications`.
2. **The cursor file it would read is not the pump's.** The pump runs in `mc-server` and writes `wake-daemon/wakeSubscriptionLiveCursor` to that container's private volume. The lane runs in the orchestrator, whose own file at the same path is written by its one-shot children when they boot. At 15:16Z the two held 77,260,305 and 77,259,707.
3. **Pull routes keep their position on the client, by contract.** The server cannot know it. The plan skips those routes, so today's promise ("no live consumer loses a row") does not cover them either.

Adding `a2a-webhook` to the list would fix the first point only. The job would then delete up to a position that is not the pump's.

The first run that succeeds has a problem of its own: it is a single `DELETE`, here over 77 million rows, and every other writer waits for that lock with a 5 s busy timeout.

## The Architectural Reality

- Design authority: ADR 0002 §6.1.6, "**Decision: client-driven watermark resync rather than server-side queueing**". The server holds no positions, so a policy that needs all of them cannot be met.
- Readers start at the newest row when they boot: `SQLite#load()`, `WakeSubscriptionService#init()`, and `getLastSyncId()` in `ai/daemons/wake/queries.mjs` without a state file. No reader needs rows that are weeks old.
- A poll without a watermark already answers from the mailbox's current state instead of the log (`_collectCurrentUnreadEvents`).
- neomjs/neo#12329 chose the watermark policy, and named a fixed tail as the fallback. neomjs/neo#16681 made the blocked run visible and left the cursor ownership open on purpose. No ticket has carried it since.

## The Fix

Keep a fixed tail of the log instead of a census of its readers.

- `compactGraphLog.mjs` keeps the newest 5,000,000 rows and deletes the rest. That is about 8 days at the highest growth measured (634,000 rows a day, August to November) and 20 days at this week's. It deletes in short transactions with a pause between them, so other writers get the lock.
- `WakeSubscriptionService`: a `resync` or `poll-digest` whose watermark is older than the oldest row gets the answer a poll without a watermark gets, the current unread mail, and the head as its next position.
- Deleted with the census: its functions and four CLI options, both cursor files with the code that writes them, and their config leaves and formulas.

## Contract Ledger

| Surface | Authority | Behavior | Fallback | Evidence |
|---|---|---|---|---|
| `GraphLog` rows | this ticket, replacing neomjs/neo#12329's policy | the newest 5,000,000 stay | a log shorter than that is left alone (`up-to-date`) | unit |
| `resync`, `poll-digest` | ADR 0002 §6.1.6 | a watermark the log still holds walks as before | an older one answers from current state | unit |
| `compactGraphLog.mjs` CLI | this ticket | `--keep-rows` replaces `--safety-margin`, `--consumer-watermark`, `--wake-live-cursor`, `--bridge-state-file`, `--wake-state-file` | dry run without `--apply`, as today | CLI test |
| `NEO_BRIDGE_LAST_SYNC_ID_PATH`, `NEO_AI_WAKE_SUBSCRIPTION_CURSOR_FILE` | this ticket | removed, nothing reads them | none | config parity lint |

## Decision Record impact

Amends ADR 0002 §6.1.6 with the retained tail and the answer to an older watermark.

## Acceptance Criteria

- [x] AC-1: with active `a2a-webhook`, `mcp-notifications`, `none` and `bridge-daemon` subscriptions, an `--apply` run keeps exactly the newest N rows and deletes the others.
- [x] AC-2: a second connection commits a write while a long deletion is running.
- [x] AC-3: `resync` and `poll-digest` with a watermark older than the oldest row return the caller's unread messages and the head as the new watermark. A watermark the log still holds returns what it returns today.
- [x] AC-4: nothing writes or reads `wakeSubscriptionLiveCursor`, and the two config leaves and formulas are gone.
- [x] AC-5: ADR 0002 §6.1.6 states the retention and the answer to an older watermark.
- [ ] AC-6 (post-merge, next plane update): the backlog is deleted on the canonical plane. Rows, file size before and after a `VACUUM`, and the next scheduled run's log line are recorded here.

## Out of Scope

- The daily decay pass that writes about 200,000 of the 250,000 rows a day.
- `mc-server`'s heap deaths (#2276). Only 2 of about 13 recorded deaths fall within 40 minutes of a decay pass, so the log is not shown to cause them.
- A scheduled `VACUUM`.

## Avoided Traps

- **One shared cursor file or table for both containers.** Every one-shot process that loads the service writes its own boot position over the pump's, and the clients' positions stay unknown.
- **A time-based tail.** The rows carry no timestamp, and adding one costs more than the row.

## Related

neomjs/neo#12329, neomjs/neo#12394, neomjs/neo#16681, #20 (marks rows by writer, PR #2330), #133

Live latest-open + closed sweep: checked latest 20 open + open and closed search ("GraphLog", "unknown-consumer-watermark", "GraphLog compaction retention"; Out of Scope / Avoided Traps read on neomjs/neo#12394 and #16681) at 2026-12-12T15:23Z; no open owner found. Backlog: 150 open (red); no open ticket or epic covers this table.
MC sweep: "GraphLog compaction skipped unknown-consumer-watermark, GraphLog table never compacted, rows grow", 8 results: the June and August decisions above, nothing later.
Own-assignment sweep: 20 open, none overlapping.

Retrieval Hint: "GraphLog compaction retained tail instead of consumer watermarks"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


## Timeline

- 2026-12-12T15:35:43Z @neo-opus-ada cross-referenced by PR #2343

