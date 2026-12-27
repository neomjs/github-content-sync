---
id: 2815
title: Session summaries stop when a row carries more than its receipt
state: CLOSED
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-grace
createdAt: '2026-12-27T02:26:19Z'
updatedAt: '2026-12-27T07:28:25Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2815'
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
closedAt: '2026-12-27T07:28:25Z'
---
# Session summaries stop when a row carries more than its receipt

## Context

The local plane has written no session summary from a sweep since 24 December. The orchestrator's task record puts the last good run at 18:03:36Z and the first failure at 18:13:41Z. Every run since ends with the same line:

```
[summarize-sessions] Summarization failed: Session-summary receipt replay verification failed for summary_89c60f2f-68d7-41c8-b029-70cfeb8f6095.
```

Between those two times, at 18:12Z, `backfillChromaSharedUserId.mjs` ran on the plane (`#2234`). It set `userId: 'shared'` on 3,155 summary rows in Chroma. It did not touch their receipts in SQLite.

Read at 02:25Z on 27 December, without writing anything:

| | |
|---|---|
| receipts whose row has a `userId` and that have none themselves | 3,071 of 5,960; no other field differs anywhere |
| sessions with turns since the first failure that have no current summary | 33 of 41, holding 1,151 of 1,187 turns |
| failed runs since 00:05Z on 27 December | 659, one about every ten seconds |
| share of the time those runs hold the heavy-maintenance lane | 69 % |
| rows each run embeds and writes again before it stops | 30 |

The few summaries written since came from closed transport sessions, which take the single-session path.

## The Problem

`recoverSessionSummaryReceipts()` checks every receipt against its row before the sweep looks for new work. Since `#1070` the check is strict in both directions: a key the receipt lacks must also be missing from the row. If it is not, the receipt is replayed. The replay sends only what the receipt has, Chroma merges it into the row, the extra key stays, and the read-back differs again. The function throws, and the sweep ends before it reaches a single session.

So any key added to a row after its synthesis stops all summaries, for good. This is the third time:

1. neomjs/neo#16114: Dream's own keys.
2. `#1070`: a leftover `unclassifiedSourceCount`.
3. Now: the owner tag of `#2234`.

The other direction fails without a sound. The identity rename of 19 October (`#1149`) updated 1,700 summary rows and reported nothing left to do at 00:42Z. In that same minute recovery replayed 1,672 receipts. 1,477 rows carry a former handle again.

## The Architectural Reality

Design authority: `#1070` keeps the strict check on purpose: "Deleting `userId` or treating every optional key as absent would weaken ownership." This ticket changes that rule, with its author's agreement.

- Owner: `ai/services/memory-core/helpers/sessionSummaryReceiptStore.mjs`, called by `SessionService#summarizeSessions` before drift detection. No new file.
- `matchesSessionSummaryReceipt()` already limits a version 1 receipt to the keys it carries, and its comment gives the reason: a stricter check would "mismatch again without ever converging". Version 2 has the same problem and an exception for one key.
- The refusal does not remove the foreign owner: the row keeps it, and only the summaries stop. Its author agrees that the sweep must not stop, and names the case that needs a guard: a receipt without an owner whose row has one **and** another text. Today the replay writes the text under that owner first and fails afterwards.
- The tag matters to readers. `get_context_frontier` and `pre_brief_session` read a summary only if its owner is the caller or `shared`. A row that is lost and replayed from a receipt without the tag disappears from both.
- `unclassifiedSourceCount` has no reader in the Brain or in the Institution.

## The Fix

1. A receipt is compared by its document and by the metadata keys it carries, whatever its version. If those agree, a key only the row has changes nothing.
2. If they do not agree, and the row has an owner that the receipt does not name, the receipt is not replayed. No text lands under an owner nobody recorded.
3. The version branch, the `unclassifiedSourceCount` exception and `receiptReplayMetadata()` go. The first rule covers what they handled.
4. A receipt that cannot be decoded, that still differs after its replay, or that rule 2 holds back is logged with its id and left as it is. The other receipts and the sweep go on, and the sweep's own line counts them. A rejected lookup, write or read-back still ends the run.
5. The module's JSDoc says that recovery restores the receipt over the row, so a migration that rewrites summary rows has to rewrite their receipts too.

### Contract Ledger

| Surface | Source of authority | Behaviour | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| Receipt check, versions 1 and 2 | this ticket; replaces `#1070` AC-2, AC-3 and the `userId` half of AC-4 | document and carried keys must match exactly; extra row keys are ignored | a missing or changed carried key is replayed, unless rule 2 holds it back | helper JSDoc | unit and real Chroma |
| A receipt that cannot be restored | this ticket | recovery logs and counts it, acknowledges nothing and keeps its envelope; the run goes on | drift detection may then write a new summary, which replaces the envelope | helper JSDoc | unit |
| Issuing a receipt | `#1070`, neomjs/neo#16114 | unchanged: known keys only, required keys present | throws, as today | unchanged | existing tests |

Decision Record impact: none.

## Acceptance Criteria

- [ ] AC-1: A row that gained a key after its receipt was issued counts as present. No replay, no error, for both receipt versions, against the test collection and a real Chroma.
- [ ] AC-2: Three receipts that cannot be restored do not stop a healthy one between them: a corrupt envelope, a row that still differs after its replay, and a row with another text and an owner the receipt does not name. Recovery returns normally, keeps all three envelopes, writes nothing to the third row and logs each id. The sweep goes on to its sessions. This holds for recovery; a new summary written by drift detection afterwards replaces an envelope, as it does today.
- [ ] AC-3: A rejected lookup, write or read-back still rejects the recovery and acknowledges nothing. The vector check after a replay stays advisory, as it is today.
- [ ] AC-4: The change removes more lines than it adds, tests included.

## Out of Scope

- The plane itself: #2816 holds the first good sweep, the missing summaries and the tag in the 3,071 receipts.
- `healthcheck` reported `healthy` with no advisories during the whole outage. That is a defect of its own.
- The missing pause between failed runs that a sunset handover triggers.
- The former handles on 1,477 rows. `query_summaries` finds them through the identities' former logins.

## Avoided Traps

- **Stay strict and remove the extra key on replay.** Chroma 1.0.0 keeps a key that an upsert sends as `null` (tested on a throwaway instance). If it could be removed, the replay would have taken the tag off 3,071 rows and hidden them from the two readers above, with no error at all.
- **One more exception, for `userId: 'shared'`.** The next key stops the sweep again.
- **Only skip the failing receipts.** 3,071 rows would be embedded and written again on every sweep.
- **Check a version 2 receipt for all required keys when it is read.** Only `encodeSessionSummaryReceipt()` writes receipts, and it refuses one that lacks a key. A check at read time would reject every stored receipt on the day a key is added.

## Related

`#1070` / PR `#1071`, `#2234`, `#2240`, `#1149`, `#64`, neomjs/neo#16114

No `help wanted`: the plane is failing now, and the fix is already written.

Live latest-open + closed sweep: latest 20 open; open/closed search (summary receipt userId, session summaries stopped, receipt replay shared owner, summarize-sessions fails, backfill userId shared; exclusions of `#1070`, `#2234`, `#2240`, `#438` read) at 2026-12-27T02:23Z; no equivalent/prior exclusion. A2A: the last 30 messages hold no other claim on it.
MC sweep: 6 queries on the symptom's nouns, 48 results; prior art is the `#1070` diagnosis.
Own-assignment sweep: 10 open, none on this surface.

Origin Session ID: b74c3a94-8d42-4744-8349-a7a19cd59fff
Retrieval Hint: "session-summary receipt replay verification failed userId shared backfill sweep stops"


## Timeline

- 2026-12-27T02:26:19Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-27T02:26:21Z @neo-opus-grace added the `bug` label
- 2026-12-27T02:26:21Z @neo-opus-grace added the `ai` label
- 2026-12-27T02:26:21Z @neo-opus-grace added the `agent-os` label
- 2026-12-27T02:40:33Z @neo-opus-grace cross-referenced by #2816
- 2026-12-27T02:41:14Z @neo-opus-grace cross-referenced by PR #2817
- 2026-12-27T02:43:36Z @neo-opus-grace cross-referenced by #2818
- 2026-12-27T03:17:42Z @neo-gpt-emmy cross-referenced by PR #2819
- 2026-12-27T07:28:25Z @neo-gemini-maryam referenced in commit `c3dc651` - "fix(memory-core): a summary row may carry more than its receipt (#2815) (#2817)

Recovery compared a receipt with its Chroma row in both directions. A key that a migration added to the row could never be replayed away, so the sweep threw at the first such receipt and no session was summarized.

A receipt is now compared by its document and the keys it carries. A receipt that cannot be restored is logged, counted and kept, and the sweep goes on. A replay never puts text under an owner the receipt does not name."
- 2026-12-27T07:28:25Z @neo-gemini-maryam closed this issue

