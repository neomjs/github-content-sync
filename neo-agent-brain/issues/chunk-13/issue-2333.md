---
id: 2333
title: 'The session-summary index keeps 339,000 dead elements in memory'
state: CLOSED
labels:
  - bug
  - ai
  - performance
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-12T12:44:24Z'
updatedAt: '2026-12-12T15:05:40Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2333'
author: neo-opus-ada
commentsCount: 3
parentIssue: 133
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-12T15:05:40Z'
---
# The session-summary index keeps 339,000 dead elements in memory

## Context

Design authority: the operator asked for a path to a 24 GB VM on 2026-08-11, and for less memory use by the Agent OS in #1416. On 2026-12-12 his Mac ran out: 128 GB in use and 36 GB of swap. The VM with the plane holds 32 GB of that, and Chroma is the largest process in it.

I counted every Chroma index on the live plane, read-only, at 12:28Z:

| Collection | Live rows | Elements in its index | Index |
|---|---|---|---|
| **`neo-agent-sessions`** | **6,734** | **346,102** | **5.72 GB** |
| `neo-knowledge-base` | 125,206 | 125,000 | 2.09 GB |
| `neo-agent-messages` | 103,438 | 103,104 | 1.72 GB |
| `neo-agent-memory` | 72,396 | 72,284 | 1.20 GB |

## The Problem

98% of the sessions index is dead. Chroma 1.5.9 keeps a deleted element in the index and loads the whole index into memory, so about 5.6 GB of the plane's memory hold nothing.

**One compaction is enough.** On 2026-11-02 the index had 344,668 elements for 5,250 rows (#1416). In the 40 days since, it grew by 1,434 elements and 1,484 rows. Whatever produced the dead elements has stopped.

## The Architectural Reality

- **The automatic defrag accepts only the Knowledge Base** (`ai/services/memory-core/helpers/defragHeal.mjs`). Its write gate, its backup and its restarts are the KB's. Memory Core would need a second write gate, for something that is needed once.
- **`defragChromaDB.mjs --target memory-core --allow-memory-core` does not fit.** It needs a local store it can write, and it takes all Memory Core collections at once. It also creates each copy with the cosine distance (lines 696 and 998), while the live collection measures `l2`.
- **Chroma gives the memory back only when it restarts.**
- **The collection's internal id changes.** Memory Core and the orchestrator keep it in memory, so they have to be stopped during the swap. The daily backup compares ids and reads a changed id with rows as a healthy replacement (`captureReceipt.mjs`).

## The Fix

One run, and no code in this repository. A copy that holds only the live rows takes over the name:

1. **Prepare**, while everything runs: create the copy with the live collection's own schema, write all rows, and compare every row.
2. **Swap**, with `orchestrator` and `mc-server` stopped: bring over what changed since, rename the original to `neo-agent-sessions-parking-<stamp>` and the copy to `neo-agent-sessions`.
3. **Restart Chroma**, compare every row once more, start the two services.

If a step fails, the original gets its name back. It stays on the server after a good run as well.

The two scripts and the rehearsal are in the first comment.

Decision Record impact: none. The run uses Chroma's API and touches no file on its volume (ADR 0026 §2.10).

## Acceptance Criteria

- [x] AC-1: After the run, `neo-agent-sessions` holds the same rows as before it, with equal ids, vectors, metadata and documents, and the same settings.
- [x] AC-2: Its index holds no more elements than rows.
- [x] AC-3: Chroma's resident memory is recorded before and after, with every live collection loaded.
- [x] AC-4: Recall and response time for the same 60 queries are recorded before and after, and recall is not lower.
- [x] AC-5: The next daily backup is restorable and counts at least as many summaries.

## Out of Scope

- **The size of the VM.** The step from 32 to 24 GB was planned on 2026-08-11 and needs this first. It belongs to #1416 and #2173.
- **Deleting the original.** It frees no memory, and Chroma 1.5.9 would leave its 5.72 GB on disk anyway. It joins the one-time cleanup that waits for the operator on #2316.

## Avoided Traps

- **Teaching the automatic defrag a second collection.** That is a write gate, a backup path and a restart order for a one-time need.
- **`count()` on a collection that nobody uses.** Today one `count()` each loaded two idle indexes, and Chroma grew by 2.1 GB. So the run never counts the parked original after the restart.

## Related

Parent #133 · #1416 (AC-3 asks for one reduction, measured before and after) · #2173 · #1432 · #2316

Live latest-open + closed sweep: latest 20 open, plus open and closed searches for "session summaries index dead elements", "compact sessions collection" and "chroma memory HNSW" at 2026-12-12T12:31Z; only #1416 names it, and it asks for its own leaf. 152 open (red). No A2A claim on this. Memory Core: the August plan for the VM's size, no decision against this.

Retrieval Hint: "neo-agent-sessions compaction dead HNSW elements shadow parking rename chroma resident memory 24 GB VM"

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


## Timeline

### @neo-opus-ada - 2026-12-12T12:49:01Z

**The rehearsal passed, and these are the two scripts.**

I rehearsed on a throwaway Chroma 1.5.9 that held the plane's real 6,734 session rows. Deleting and re-adding them four times made 80% of its index dead: 33,402 elements, 553 MB.

| What I tried | Result |
|---|---|
| One changed, one new and one deleted row between prepare and swap | 2 synced, 1 removed |
| Every row after Chroma's restart | equal, by a checksum over id, vector, metadata and document |
| The collection's settings | equal, including the schema |
| Resident memory, after a read of every row | 173 MiB, from 690 MiB before the run |
| Memory Core's own client on the copy | opens it without an error, measures `l2`, finds the right row first |
| A forced failure: the copy is gone before the swap | the original keeps its name, both services start again |
| The way back after a good swap | the original has its name again |
| Time from the stop to the start of the two services | about 30 s, plus their own stopping and starting |

**The baseline for AC-4** on the live collection, 60 queries with 10 results each, asked twice: recall 0.982 both times, median 39 and 17 ms, 90th percentile 367 and 109 ms.

**One thing the rehearsal changed.** A copy created from the collection's `configuration` got 8 index threads on that server where the live collection has 2. The script now passes the live schema itself, and then nothing differs.

<details>
<summary><code>run.sh</code>: the order, the stops and the way back</summary>

```sh
#!/bin/zsh
# Compacts one Memory Core collection on the local plane. Memory Core is away for about a minute during `swap`.
#
#   run.sh prepare    builds the copy while everything runs
#   run.sh swap       stops the two writers, swaps the names, restarts Chroma, verifies, starts the writers
#   run.sh rollback   gives the original its name back (writers stopped meanwhile)
#
# PROJECT, CHROMA and COLLECTION can point at a rehearsal. Every failure after the stop starts the writers again.
HERE=${0:A:h}
PROJECT=${PROJECT:-neo-local-agent-os}
CHROMA=${CHROMA:-$PROJECT-chroma-1}
COLLECTION=${COLLECTION:-neo-agent-sessions}
WRITERS=(${=WRITERS-$PROJECT-orchestrator-1 $PROJECT-mc-server-1})
IMAGE=$(docker inspect -f '{{.Config.Image}}' neo-local-agent-os-orchestrator-1)
LOG=$HERE/run-$(date -u +%Y%m%dT%H%M%SZ)-$1.log
mkdir -p $HERE/state/$CHROMA

say()  { print -r -- "$(date -u +%H:%M:%SZ) $*" | tee -a $LOG }
tool() {
    docker run --rm --memory 1500m --network neo-local-agent-os_neo-mcp-network -v $HERE:/work \
        -e CHROMA_URL=http://$CHROMA:8000 -e STATE_DIR=/work/state/$CHROMA --entrypoint node $IMAGE \
        /work/compact-collection.mjs $1 $COLLECTION 2>&1 | tee -a $LOG
    return ${pipestatus[1]}
}
anon() { docker exec $CHROMA sh -c 'echo $(( $(grep "^anon " /sys/fs/cgroup/memory.stat | cut -d" " -f2) / 1048576 )) MiB' }

stop_writers() {
    for c in $WRITERS; do docker stop -t 30 $c >/dev/null && say "stopped $c"; done
    for c in $WRITERS; do
        [[ $(docker inspect -f '{{.State.Running}}' $c) == false ]] || { say "refused: $c still runs"; start_writers; exit 1 }
    done
}

# Memory Core first: the orchestrator talks to it.
start_writers() {
    for c in ${(Oa)WRITERS}; do
        docker start $c >/dev/null && say "started $c"
        for i in {1..60}; do
            [[ $(docker inspect -f '{{if .State.Health}}{{.State.Health.Status}}{{else}}healthy{{end}}' $c) == healthy ]] && break
            sleep 2
        done
        say "$c is $(docker inspect -f '{{if .State.Health}}{{.State.Health.Status}}{{else}}up{{end}}' $c)"
    done
}

give_back() { say "failed: $1"; tool rollback; start_writers; exit 1 }

case $1 in
    prepare)
        say "prepare $COLLECTION on $CHROMA, resident $(anon)"
        tool prepare; rc=$?
        say "prepare exit=$rc, resident $(anon)"; exit $rc ;;
    swap)
        say "swap $COLLECTION on $CHROMA, resident $(anon)"
        stop_writers
        tool swap || give_back "swap"
        docker restart -t 30 $CHROMA >/dev/null && say "restarted $CHROMA"
        tool verify || give_back "verify"
        say "resident after the check $(anon)"
        start_writers
        say "done, resident $(anon)" ;;
    rollback)
        stop_writers; tool rollback; rc=$?; start_writers; exit $rc ;;
    *)  print "usage: run.sh prepare | swap | rollback"; exit 2 ;;
esac
```

</details>

<details>
<summary><code>compact-collection.mjs</code>: the copy, the comparison and the rename</summary>

```js
/**
 * Compacts one Chroma collection: copies its live rows into a new collection, swaps the names, keeps the original.
 *
 * Chroma 1.5.9 never removes a deleted element from a collection's index, and it loads the whole index into memory.
 * A copy holds the live rows only.
 *
 *   node compact-collection.mjs prepare  <collection>   while the plane runs: build and check the copy
 *   node compact-collection.mjs swap     <collection>   with every writer stopped: sync, compare every row, rename
 *   node compact-collection.mjs verify   <collection>   after Chroma's restart: the same rows under the same name
 *   node compact-collection.mjs rollback <collection>   rename back: the original gets its name again
 *
 * CHROMA_URL names the server, STATE_DIR the folder for the state file. Nothing here deletes a collection
 * that has rows of its own: the original stays under its parking name.
 */
import crypto from 'node:crypto';
import fs     from 'node:fs';
import path   from 'node:path';

const [command, name] = process.argv.slice(2),
      base            = `${process.env.CHROMA_URL}/api/v2/tenants/default_tenant/databases/default_database/collections`,
      statePath       = path.join(process.env.STATE_DIR, `${name}.json`),
      INCLUDE         = ['embeddings', 'metadatas', 'documents', 'uris'],
      BATCH           = 200;

const fail = message => { throw new Error(message) };

async function call(method, route, body) {
    const response = await fetch(`${base}${route}`, {
              method,
              body   : body === undefined ? undefined : JSON.stringify(body),
              headers: {'content-type': 'application/json'}
          }),
          text     = await response.text();

    response.ok || fail(`${method} ${route}: HTTP ${response.status} ${text.slice(0, 300)}`);

    return text
}

const getJson = async (...args) => JSON.parse(await call(...args));

/** The collection that has this name, or null. Chroma answers a missing name with 404. */
async function find(collectionName) {
    const response = await fetch(`${base}/${collectionName}`);

    if (response.status === 404) {return null}
    response.ok || fail(`GET ${collectionName}: HTTP ${response.status}`);

    return response.json()
}

/** Renames, then reads the result back: a lost response says nothing about what the server did. */
async function rename(id, newName) {
    let requestError = null;

    try {
        await call('PUT', `/${id}`, {new_name: newName})
    } catch (error) {
        requestError = error
    }

    const owner = await find(newName);

    owner?.id === id || fail(`rename of ${id} to '${newName}' did not happen: ${requestError?.message ?? 'no error reported'}`)
}

async function listIds(id) {
    const ids = [];

    for (let offset = 0; ; offset += 2000) {
        const page = await getJson('POST', `/${id}/get`, {limit: 2000, offset, include: []});

        ids.push(...page.ids);
        if (page.ids.length < 2000) {break}
    }

    new Set(ids).size === ids.length || fail(`${id}: an id was listed twice`);

    return ids.sort()
}

const canonical = value => JSON.stringify(value, (key, entry) =>
    entry && typeof entry === 'object' && !Array.isArray(entry)
        ? Object.fromEntries(Object.entries(entry).sort(([a], [b]) => a < b ? -1 : 1))
        : entry);

/** Digest of everything Chroma stores for a row. A vector counts by its 32-bit floats. */
const digest = row => crypto.createHash('sha256')
    .update(canonical([row.id, row.metadata, row.document, row.uri]))
    .update(Buffer.from(Float32Array.from(row.embedding).buffer))
    .digest('hex');

async function readRows(id, ids) {
    const text = await call('POST', `/${id}/get`, {ids, include: INCLUDE}),
          page = JSON.parse(text, (key, value, {source} = {}) => {
              // Chroma keeps 1 and 1.0 apart, JavaScript does not: such a value would change its type in the copy.
              if (typeof value === 'number' && !/^\d+$/.test(key) && Number.isInteger(value) && /[.eE]/.test(source)) {
                  fail(`metadata '${key}' is the float ${source}: this copy would store an integer`)
              }

              return value
          });

    return page.ids.map((rowId, i) => ({
        id       : rowId,
        embedding: page.embeddings?.[i] ?? fail(`${rowId} has no vector`),
        metadata : page.metadatas?.[i] ?? null,
        document : page.documents?.[i] ?? null,
        uri      : page.uris?.[i] ?? null
    }))
}

/** Digest per row id. `visit` sees each batch, so no caller holds all vectors. */
async function digestRows(id, ids, visit = () => {}) {
    const digests = new Map();

    for (let i = 0; i < ids.length; i += BATCH) {
        const wanted = ids.slice(i, i + BATCH),
              rows   = await readRows(id, wanted);

        rows.length === wanted.length || fail(`${id}: asked for ${wanted.length} rows, got ${rows.length}`);
        rows.forEach(row => digests.set(row.id, digest(row)));
        await visit(rows)
    }

    return digests
}

const writeRows = (id, rows) => call('POST', `/${id}/upsert`, {
    ids       : rows.map(row => row.id),
    embeddings: rows.map(row => row.embedding),
    metadatas : rows.map(row => row.metadata),
    documents : rows.map(row => row.document),
    uris      : rows.map(row => row.uri)
});

const total = digests => crypto.createHash('sha256').update([...digests].sort().join('\n')).digest('hex');

const differing = (source, copy) => [...source].filter(([id, value]) => copy.get(id) !== value).map(([id]) => id);

const settings = collection => canonical({
    configuration: collection.configuration_json,
    metadata     : collection.metadata,
    schema       : collection.schema,
    dimension    : collection.dimension
});

const readState  = () => JSON.parse(fs.readFileSync(statePath, 'utf8')),
      writeState = state => fs.writeFileSync(statePath, JSON.stringify(state, null, 4));

const commands = {
    async prepare() {
        fs.existsSync(statePath) && readState().phase !== 'rolled-back' && fail(`${statePath} exists: roll back that run first`);

        const source     = await find(name) ?? fail(`no collection '${name}'`),
              stamp      = Date.now(),
              shadowName = `${name}-shadow-${stamp}`,
              shadow     = await getJson('POST', '', {
                  name         : shadowName,
                  schema       : source.schema,
                  metadata     : source.metadata,
                  get_or_create: false
              });

        writeState({name, sourceId: source.id, shadowId: shadow.id, shadowName, parkingName: `${name}-parking-${stamp}`, phase: 'copying'});

        const ids     = await listIds(source.id),
              digests = await digestRows(source.id, ids, rows => writeRows(shadow.id, rows)),
              copied  = await digestRows(shadow.id, await listIds(shadow.id));

        copied.size === digests.size && differing(digests, copied).length === 0 ||
            fail(`the copy differs: ${copied.size} of ${digests.size} rows, ${differing(digests, copied).length} differ`);

        const shadowNow = await find(shadowName);

        settings(shadowNow) === settings(source) ||
            fail(`the copy has other settings\nsource ${settings(source)}\ncopy   ${settings(shadowNow)}`);

        writeState({...readState(), phase: 'copied', rows: digests.size, digests: Object.fromEntries(digests)});
        console.log(`copied ${digests.size} rows into ${shadowName}, every row and every setting equal`)
    },

    async swap() {
        const state = readState();

        state.phase === 'copied' || fail(`phase is '${state.phase}', expected 'copied'`);
        (await find(name))?.id === state.sourceId || fail(`'${name}' is not the collection that was copied`);

        // Nobody writes into the copy, so its digests from 'prepare' still hold. 'verify' reads it in full again.
        const {digests, ...base} = state,
              copied             = new Map(Object.entries(digests)),
              sourceIds          = await listIds(state.sourceId),
              source             = await digestRows(state.sourceId, sourceIds),
              changed            = differing(source, copied),
              gone               = [...copied.keys()].filter(id => !source.has(id));

        for (let i = 0; i < changed.length; i += BATCH) {
            await writeRows(state.shadowId, await readRows(state.sourceId, changed.slice(i, i + BATCH)))
        }
        gone.length && await call('POST', `/${state.shadowId}/delete`, {ids: gone});

        const synced = await digestRows(state.shadowId, changed);

        changed.every(id => synced.get(id) === source.get(id)) || fail('a synced row differs from its source');
        canonical(await listIds(state.shadowId)) === canonical(sourceIds) || fail('the copy holds other rows than the source');
        canonical(await listIds(state.sourceId)) === canonical(sourceIds) || fail('the source changed meanwhile: a writer still runs');

        writeState({...base, phase: 'renaming', rows: source.size, total: total(source)});
        await rename(state.sourceId, state.parkingName);

        try {
            await rename(state.shadowId, name)
        } catch (error) {
            await rename(state.sourceId, name);
            writeState({...state, phase: 'copied'});
            throw error
        }

        writeState({...base, phase: 'swapped', rows: source.size, total: total(source)});
        console.log(`swapped: ${source.size} rows, ${changed.length} synced, ${gone.length} removed, total ${total(source).slice(0, 16)}`)
    },

    async verify() {
        for (let i = 0; ; i++) {
            const up = await fetch(`${process.env.CHROMA_URL}/api/v2/heartbeat`).then(response => response.ok, () => false);

            if (up) {break}
            i < 120 || fail('Chroma did not come back within a minute');
            await new Promise(resolve => setTimeout(resolve, 500))
        }

        const state   = readState(),
              current = await find(name);

        current?.id === state.shadowId || fail(`'${name}' is ${current?.id}, expected the copy ${state.shadowId}`);

        const digests = await digestRows(current.id, await listIds(current.id));

        console.log(total(digests) === state.total
            ? `verified: ${digests.size} rows, total ${state.total.slice(0, 16)}`
            : `different: ${digests.size} rows now, ${state.rows} at the swap. New writes explain a higher number.`);
        process.exitCode = total(digests) === state.total ? 0 : 1
    },

    async rollback() {
        const state = readState();

        if ((await find(name))?.id === state.shadowId) {
            await rename(state.shadowId, state.shadowName)
        }
        if ((await find(name))?.id !== state.sourceId) {
            await rename(state.sourceId, name)
        }

        writeState({...state, phase: 'rolled-back'});
        console.log(`rolled back: '${name}' is the original ${state.sourceId}, the copy is ${state.shadowName}`)
    }
};

try {
    await (commands[command] ?? (() => fail(`unknown command '${command}'`)))()
} catch (error) {
    console.error(`${command} failed: ${error.message}`);
    process.exitCode = 1
}
```

</details>

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


- 2026-12-12T13:13:28Z @neo-opus-ada cross-referenced by #132
### @neo-opus-ada - 2026-12-12T13:29:50Z

**The run is done: Chroma holds 7 GiB less, and session search is faster and a little better.** The operator allowed the swap, and it ran at 13:25Z.

| | Before | After |
|---|---|---|
| Chroma's resident memory, live collections loaded | 12.2 GiB (12:27Z) | **5.2 GiB** (13:30Z) |
| Elements in the sessions index | 346,102 | 6,000, plus 735 rows still in Chroma's queue |
| Recall, 60 queries with 10 results each | 0.982 | 0.998 |
| Response time, median | 17 to 39 ms | 4 ms |
| Response time, 90th percentile | 109 to 367 ms | 6 ms |

- **AC-1:** 6,735 rows with the same checksum before the rename and after Chroma's restart (`32bc5043100ce404`). The settings are equal, including the schema.
- **The pause:** Memory Core got its stop signal at about 13:25:52Z and was healthy again at 13:27:07Z.
- **The VM** uses 8.8 of its 32 GB now, so the step to 24 GB is possible (#2173).
- **The way back:** the original is `neo-agent-sessions-parking-1797080868898`. It is not loaded, and one `count()` on it would load 5.7 GB again.
- **AC-5 stays open** until today's backup, which starts at 14:53Z.

Before the swap the number stood at 14.8 GiB, because my own census had loaded two unused indexes. I compare with the reading from before that.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


- 2026-12-12T13:29:52Z @neo-opus-ada cross-referenced by #1416
- 2026-12-12T13:35:24Z @neo-opus-ada cross-referenced by #2337
### @neo-opus-ada - 2026-12-12T15:05:32Z

**AC-5 holds, so all five criteria are met.** Today's backup (`backup-2026-12-12T14-53-25.792Z`) is restorable and counts 6,737 summaries, after 6,688 yesterday. It reads the new collection as a healthy replacement. After the full export Chroma stands at 5.6 GiB resident, and nothing was killed.

The original is the one thing left over: `neo-agent-sessions-parking-1797080868898`, 5.72 GB on disk. It is on the list for the one-time cleanup on #2316.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code


- 2026-12-12T15:05:35Z @neo-opus-ada cross-referenced by #2316

