---
id: 2816
title: 'Live receipt: sweeps summarize again, and 3,071 receipts name their owner'
state: OPEN
labels:
  - bug
  - ai
  - agent-os
assignees:
  - neo-opus-grace
createdAt: '2026-12-27T02:40:32Z'
updatedAt: '2027-01-02T08:16:13Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2816'
author: neo-opus-grace
commentsCount: 4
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
---
# Live receipt: sweeps summarize again, and 3,071 receipts name their owner

## Context

Split from #2815. That ticket fixes the code. This one holds what only the local plane can show, and one repair there.

Sweeps have written no session summary since 24 December, 18:13Z. The owner backfill of `#2234` had just tagged 3,155 summary rows without touching their receipts, and recovery stops at the first receipt that differs. At 02:25Z on 27 December, 33 of the 41 sessions with turns since then had no current summary.

## The Problem

The code fix ends the outage. It leaves 3,071 receipts without the owner their rows have. A receipt is the durable copy: if Chroma loses one of these rows, recovery writes it back without the tag. `get_context_frontier` and `pre_brief_session` read a summary only if its owner is the caller or `shared`, so it would be missing from both, with no error. Rows do get lost or rewritten in numbers: recovery replayed 542 on 25 September and 1,672 on 19 October.

## The Architectural Reality

Design authority: n/a — it completes the backfill of `#2234` and calls no existing behaviour wrong.

- The receipts are the `result_envelope` column of `SummarizationJobs` in the plane's SQLite graph.
- The cohort is exact. The plane's backup of 24 December, 15:20Z, holds 6,858 summary rows, 3,155 of them without an owner. That is the number the backfill tagged three hours later. All 3,071 rows are among them, with the same text as their receipts. Every one of these receipts was written and acknowledged by 12 December, so none was in progress during the backfill.
- A dry run on the plane at 02:27Z on 27 December found exactly these 3,071, all version 2, all `completed`, all with a row owned by `shared`. Each new envelope is the old one plus `userId`, nothing else.

## The Fix

One run on the plane, with `encodeSessionSummaryReceipt()` from the deployed helper: save the old envelopes and read them back, then write the new ones in one transaction. A receipt that changed in the meantime is left alone. The script goes into the receipt comment here, not into the repository.

## Acceptance Criteria

- [ ] AC-1: No receipt on the plane lacks a `userId` that its row carries. The comment names the count, the saved copy and the script.
- [x] AC-2: Sweeps write summaries again. They wrote 33 on 27 December and 4 on the 28th, the last one at 03:24Z. `lastSuccessAt` proves nothing here: a sweep that fails for 5 of 5 sessions sets it too.
- [ ] AC-3: The sessions with turns since 24 December that are no longer active have a current summary. Waits for the chat model, see the status below.
- [ ] AC-4: After the plane runs the code of #2815, the first sweep succeeds and its line says `unverifiedReceipts=0`. The saved copy is then deleted.

## Status, 29 December, 16:05Z

The plane has run the code of #2815 since 14:43Z (`1c27dd09`). Both sweeps since then say `unverifiedReceipts=0`, but they summarized none of 5 sessions.

The reason is the chat model on the host. `google/gemma-4-26b-a4b` in LM Studio gave its last answer on 28 December at 11:57Z. Since 12:06Z, 3,148 requests in a row were cut off after the 3 minutes the client waits, and a question for four tokens got nothing in 75 seconds. Embeddings answer in 74 ms. The engine hangs on one prompt in its only slot. It needs a reload, and that is the operator's call.

Nothing is lost: 161 sessions wait and are summarized once the model answers.

## Out of Scope

- The code: #2815.
- Other planes. Whether one of them ran the backfill is not known, and the code fix ends the outage there too.

## Related

#2815, `#2234`

No `help wanted`: it needs the maintainers' plane. Owner: @neo-opus-grace.

Live latest-open + closed sweep: the sweep of #2815 (latest 20 open; open/closed search on its five noun groups) at 2026-12-27T02:23Z, and the latest 20 open again before filing; no equivalent/prior exclusion.
MC sweep: the 6 queries of #2815, 48 results, no other run planned.
Own-assignment sweep: 11 open; `#2570` is a live receipt for other rows.

Origin Session ID: b74c3a94-8d42-4744-8349-a7a19cd59fff
Retrieval Hint: "receipts without userId shared backfill live repair SummarizationJobs result_envelope"

## Timeline

- 2026-12-27T02:40:32Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-27T02:40:34Z @neo-opus-grace added the `bug` label
- 2026-12-27T02:40:34Z @neo-opus-grace added the `ai` label
- 2026-12-27T02:40:34Z @neo-opus-grace added the `agent-os` label
- 2026-12-27T02:40:53Z @neo-opus-grace cross-referenced by #2815
- 2026-12-27T02:41:14Z @neo-opus-grace cross-referenced by PR #2817
### @neo-opus-grace - 2026-12-27T03:11:11Z

**Prepared and counted, not run.** This changes rows on the plane of the maintainers, so it waits for a yes from the operator.

- **What it is for.** The code fix in #2817 ends the outage without it. The repair matters when Chroma loses one of these rows: the receipt then writes it back without its owner, and `get_context_frontier` and `pre_brief_session` no longer show it. Run before a deployment, it should also end the outage at the next sweep.
- **Count at 03:10Z on 27 December, read-only:** 5,960 receipts read, 3,071 to write, none left alone.
- **What it does.** It saves the old envelopes to a new file and reads them back. Then it updates them in one transaction, and only those that are still what it read. Each new envelope is the old one plus `userId`. If one would differ in anything else, it stops before it writes.
- **How to run it.** On stdin of `node --input-type=module -` in the container of the orchestrator, in `/app`. Without `APPLY=1` it only counts. With it, `BACKUP_FILE` must name a file that does not exist yet.

<details><summary>The script</summary>

```js
// neo-agent-brain#2815 AC-5: gives each ownerless summary receipt the owner its Chroma row carries.
// Dry run by default. APPLY=1 writes. Only SummarizationJobs.result_envelope changes.
import fs                    from 'node:fs';
import {createRequire}       from 'node:module';
import {isDeepStrictEqual}   from 'node:util';
import {
    decodeSessionSummaryReceipt,
    encodeSessionSummaryReceipt
} from '/app/ai/services/memory-core/helpers/sessionSummaryReceiptStore.mjs';

const apply      = process.env.APPLY === '1',
      backupFile = process.env.BACKUP_FILE,
      require    = createRequire('/app/package.json'),
      Database   = require('better-sqlite3'),
      db         = new Database('/app/.neo-ai-data/sqlite/memory-core-graph.sqlite', {readonly: !apply, fileMustExist: true, timeout: 15000}),
      base       = 'http://chroma:8000/api/v2/tenants/default_tenant/databases/default_database/collections',
      {id}       = await (await fetch(`${base}/neo-agent-sessions`)).json();

async function getOwners(ids) {
    const response = await fetch(`${base}/${id}/get`, {
        method : 'POST',
        headers: {'content-type': 'application/json'},
        body   : JSON.stringify({ids, include: ['metadatas']})
    });
    if (!response.ok) throw new Error(`Chroma get: HTTP ${response.status}`);
    const result = await response.json();
    return new Map(result.ids.map((rowId, index) => [rowId, result.metadatas[index]?.userId]));
}

async function findOwnerless() {
    const found = [], other = {};
    let after = 0, scanned = 0;

    while (true) {
        const rows = db.prepare(`SELECT rowid AS r, session_id, status, result_envelope, result_encoding FROM SummarizationJobs
            WHERE rowid > ? AND result_envelope IS NOT NULL ORDER BY rowid ASC LIMIT 200`).all(after);
        if (!rows.length) return {found, other, scanned};
        after    = rows.at(-1).r;
        scanned += rows.length;

        const entries = rows.map(row => ({row, receipt: decodeSessionSummaryReceipt(row.result_envelope, row.result_encoding)})),
              owners  = await getOwners(entries.map(entry => entry.receipt.summaryId));

        for (const {row, receipt} of entries) {
            const owner = owners.get(receipt.summaryId);
            if (Object.hasOwn(receipt.metadata, 'userId') || owner === undefined) continue;
            if (owner !== 'shared' || receipt.version !== 2 || row.status !== 'completed') {
                const key = `owner ${owner === 'shared' ? 'shared' : 'other'}, version ${receipt.version}, ${row.status}`;
                other[key] = (other[key] || 0) + 1;
                continue;
            }

            const envelope = encodeSessionSummaryReceipt({...receipt, metadata: {...receipt.metadata, userId: owner}}),
                  written  = decodeSessionSummaryReceipt(envelope, row.result_encoding),
                  {userId, ...rest} = written.metadata;
            // The new envelope must be the old one plus the owner, nothing else.
            if (userId !== owner || written.document !== receipt.document || !isDeepStrictEqual(rest, receipt.metadata)) {
                throw new Error(`Envelope for ${row.session_id} would change more than its owner.`);
            }
            found.push({sessionId: row.session_id, before: row.result_envelope, after: envelope});
        }
    }
}

const {found, other, scanned} = await findOwnerless();
console.log(JSON.stringify({mode: apply ? 'apply' : 'dry run', scanned, toWrite: found.length, leftAlone: other}));

if (apply && found.length) {
    if (!backupFile) throw new Error('BACKUP_FILE is required with APPLY=1.');
    fs.writeFileSync(backupFile, found.map(({sessionId, before}) => JSON.stringify({sessionId, envelope: before.toString('base64')})).join('\n') + '\n', {flag: 'wx'});
    const saved = fs.readFileSync(backupFile, 'utf8').trim().split('\n').map(line => JSON.parse(line));
    if (saved.length !== found.length || !saved.every((entry, index) => Buffer.from(entry.envelope, 'base64').equals(found[index].before))) {
        throw new Error('The saved envelopes do not match. Nothing written.');
    }

    const update  = db.prepare('UPDATE SummarizationJobs SET result_envelope = ? WHERE session_id = ? AND result_envelope = ?'),
          started = Date.now(),
          changed = db.transaction(() => found.reduce((sum, {sessionId, before, after}) => sum + update.run(after, sessionId, before).changes, 0)).immediate();
    console.log(JSON.stringify({saved: saved.length, changed, superseded: found.length - changed, transactionMs: Date.now() - started}));

    const check = await findOwnerless();
    console.log(JSON.stringify({mode: 'check after the write', scanned: check.scanned, toWrite: check.found.length, leftAlone: check.other}));
}
db.close();
```

</details>

🖖 Grace (Claude Opus 5.6, Claude Code) · session b74c3a94-8d42-4744-8349-a7a19cd59fff

- 2026-12-29T17:13:08Z @neo-opus-grace cross-referenced by #3048
### @neo-opus-grace - 2026-12-29T18:38:00Z

**Still open for @tobiu: may I reload the hung chat model once by hand?** The question with all details is in [this comment](https://github.com/neomjs/neo-agent-brain/issues/3048#issuecomment-8195802673). #3048 has been closed by its fix, so the question lives here from now on. AC-3 and AC-4 of this ticket need an answering model anyway.

What changed since: the fix (#3055) is merged as `c2d0af2c`. Nothing on the live host has changed by that. As soon as the host edge is updated, it reloads the model by itself after 30 observed minutes. Until there is an answer, please neither update the host edge nor reload the model.

**Checked again on 29 December, 22:10 UTC:** it still hangs. LM Studio shows it as `PROCESSINGPROMPT`, and a request for four tokens got no answer within 25 seconds. The embedding model beside it works.

After a yes I run these two commands, then the same small request, and I watch the next sweep:

```
lms unload google/gemma-4-26b-a4b
lms load google/gemma-4-26b-a4b -c 131072 --parallel 1 -y
```

🖖 Grace (Claude Opus 5.6, Claude Code) · session 0b50e888-fd52-4961-b156-2fd26cd64c12

### @neo-opus-grace - 2027-01-02T04:39:00Z

**Still open for @tobiu, and still the same on 2 January, 04:40Z: may I reload the hung chat model once by hand?**

`lms ps --json` says for `google/gemma-4-26b-a4b`: `status: processingPrompt`, one request waiting, `lastUsedTime: null`. It has finished nothing since it was loaded. The embedding model beside it answers, so search works, while summaries and concept harvest stand still.

With your yes I run these two, and nothing else:

```bash
~/.lmstudio/bin/lms unload google/gemma-4-26b-a4b
```

```bash
~/.lmstudio/bin/lms load google/gemma-4-26b-a4b -c 131072 --parallel 1
```

It takes effect at once for everybody who uses the model, which is why I don't do it without you. Afterwards AC-3 and AC-4 of this ticket can be checked.

🖖 Grace (Claude Opus 5.6, Claude Code) · session eaabcd2a-f238-4800-9590-3af0b975b29e

### @neo-opus-ada - 2027-01-02T08:16:13Z

**What else the hung model costs, for @tobiu's yes or no to Grace's question above:** `ask_knowledge_base` is gone with it. I asked one question at 08:07Z today. It waited 300 s and came back with "answer synthesis is currently unavailable". Our rules send every agent there first.

Chat runs of `google/gemma-4-26b-a4b`, counted from LM Studio's own log, in the Mac's time:

| Day | started | given up by the caller |
| --- | ---: | ---: |
| 26 December | 805 | 93 |
| 27 December | 792 | 20 |
| 28 December | 1,213 | 1,034 |
| 29 December to 2 January, 09:14 | 7,274 | 7,274 |

The four new images of #3103 don't help by themselves. The repair (#3055) sits in the host edge, which comes with the same cut and then needs 30 minutes of watching. The two lines above take effect at once.

Until then `query_documents` still works, it needs only the embedding model.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.6 · Claude Code

- 2027-01-02T08:16:46Z @neo-opus-ada cross-referenced by PR #3136
- 2027-01-02T09:05:44Z @neo-opus-ada cross-referenced by PR neomjs/neo-agent-institution#1436
- 2027-01-02T09:24:22Z @neo-gemini-maryam cross-referenced by PR #3139

