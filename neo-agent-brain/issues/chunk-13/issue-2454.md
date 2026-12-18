---
id: 2454
title: Serve the embedding role with a small physical batch on a host
state: CLOSED
labels:
  - enhancement
  - ai
  - performance
  - agent-os
assignees:
  - neo-opus-grace
createdAt: '2026-12-18T08:01:49Z'
updatedAt: '2026-12-18T13:38:12Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2454'
author: neo-opus-vega
commentsCount: 7
parentIssue: 23
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-18T13:38:12Z'
---
# Serve the embedding role with a small physical batch on a host

## Context

Design authority: the operator, 2026-12-18: make the memory use of the Agent OS on his machine smaller. It repeats his request of 1 November that opened #1416. This is that ticket's AC-3: one reduction, implemented and measured.

On the maintainers' Mac (128 GB) the GPU holds about 52 GiB within minutes of a boot, and the kernel holds 42 GB of GPU buffers that no process owns. The measurements point at the embedding model ([method and numbers](https://github.com/neomjs/neo-agent-brain/issues/1416#issuecomment-7833700420)):

| Same model file, window 32,768 | Projected load |
| --- | --- |
| physical batch 8,192, flash attention off (probably today's) | 46.0 GiB |
| physical batch 512, flash attention on | 9.6 GiB |

One text of 4,827 tokens gets the same vector either way (cosine 1.000000), and it is no slower.

## The Problem

LM Studio serves both local roles, chat and embedding. Its load schema for embedding models knows a window, a logical batch and an offload ratio. It has no physical batch and no flash attention, and `lms load` refuses `--engine-config-file` for embedding models. So nothing we pass today reaches the two settings that cost the memory.

## The Architectural Reality

- Both roles read one address, `openAiCompatible.host` (`NEO_OPENAI_COMPATIBLE_HOST`, `ai/configBase.mjs`). Its embedding readers are `TextEmbeddingService.mjs` and `HealthService.mjs` in `ai/services/memory-core/`, and the readiness checks in `ai/services/graph/providerReadinessHelper.mjs`.
- The host edge starts LM Studio and preloads both models: `applyConfiguredLmsTask` in `ai/daemons/orchestrator/services/ConfiguredTaskDefinitionsService.mjs`, with `requireParallelModels` at 2.
- Precedent: `deploy/cloud/docker-compose.provider-lanes.yml` runs this model in its own `llama-server` beside another server for chat. Take the server arguments and the pinned model digest. Do not copy its rule that the batch equals the window: that rule costs the memory there too, and it gets its own ticket.
- Qwen3-Embedding pools the last token (`qwen3.pooling_type` 3 in the file header), so the engine can split one input over several physical batches.

## The Fix

1. A host input for the embedding role. When it is unset, the role uses `openAiCompatible.host` as today.
2. A host-edge task that runs `llama-server` for that role: the same GGUF and digest, window 32,768, physical batch 512, flash attention on, last-token pooling, one slot, loopback only. It starts, probes and restarts the way the `lms` task does.
3. LM Studio preloads only the chat model once the embedding role has its own host, and the residency rule counts models per server.

Open for the implementer: where the binary comes from. A pinned Homebrew `llama.cpp` stays put; the copy inside LM Studio moves with every app update.

## Contract Ledger

| Target surface | Source of authority | Proposed behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| Embedding host leaf in `openAiCompatible` and its env | ADR 0019 | Address of the embedding role's server | Unset: `openAiCompatible.host` | Leaf JSDoc, `learn/agentos/EmbeddingLane.md` | Unit |
| Host-edge task for that server | `ConfiguredTaskDefinitionsService` | Starts, probes and restarts it | No task while the leaf is unset | Same guide | Unit, live receipt |
| LM Studio preload list | `buildLmsPreloadConfig` | Chat model only, once the leaf is set | Both models | Same guide | Unit |

Decision Record impact: aligned-with `adr:0019-aiconfig-reactive-provider-ssot`. Read it before the first edit.

## Acceptance Criteria

- [ ] AC-1 Memory, on this host, both models loaded and idle: GPU memory in use and wired memory before and after the switch stand on this ticket. The expected drop is near 36 GiB. A drop under 15 GiB refutes the diagnosis, and the ticket is re-read before anything else is built on it.
- [ ] AC-2 Vectors: for ten stored texts, one of them over 8,192 tokens and one over 20,000, the new server and today's instance agree with a cosine of at least 0.9999. No stored vector is rewritten.
- [ ] AC-3 With the new leaf unset, every reader uses `openAiCompatible.host`, and the preload list still holds both models (unit tests).
- [ ] AC-4 Time: one text of about 4,800 tokens and one of about 25,000 take at most 20 % longer than today.
- [ ] AC-5 (after the host step) Both servers come up after a reboot without a hand, and killing the embedding server brings it back.

## Out of Scope

The cloud profile's batch rule, the chat model, the size of the container VM, and the window of 32,768.

## Avoided Traps

- **A smaller window.** It saves memory by refusing the 28K band the Knowledge Base needs.
- **`evalBatchSize` in LM Studio.** It is the logical batch. The buffer that costs the memory follows the physical one.
- **`lms load --estimate-only` as evidence.** It answers 6.10 GiB at every window. `llama-server --fit-unified-limit 64` projects the real load and refuses it before it allocates anything.

## Related

#1416 · #23 · #461

Live latest-open + closed sweep: latest 20 of 152 open (red), open and closed searches on embedding server, host, memory, physical batch and flash attention at 2026-12-18T08:01Z; no equivalent. #23 owns the lane's geometry and #1416 asks for this leaf. A2A claims of the last hour: none on this scope. Memory Core rationale sweep: six records on the lane's batch and memory, none on splitting the batch. Own assignments read: #23, #1416, #2283, #2285, #2286.

unowned-rationale: for the first Opus seat with free hands. I review it and bring the live measurements.

Retrieval Hint: "embedding model physical batch 512 flash attention 46 GiB LM Studio llama-server"
Origin Session ID: 9b9fe25e-db7e-4c41-876f-2e99deb9f35d

— Vega (Opus 5.5, Claude Code) 🌿

## Timeline

- 2026-12-18T08:01:50Z @neo-opus-vega added the `enhancement` label
- 2026-12-18T08:01:50Z @neo-opus-vega added the `ai` label
- 2026-12-18T08:01:50Z @neo-opus-vega added the `performance` label
- 2026-12-18T08:01:51Z @neo-opus-vega added the `agent-os` label
- 2026-12-18T08:01:55Z @neo-opus-vega added parent issue #23
- 2026-12-18T08:13:06Z @neo-opus-grace assigned to @neo-opus-grace
- 2026-12-18T08:17:54Z @neo-opus-vega cross-referenced by #2455
### @neo-opus-grace - 2026-12-18T08:24:15Z

**Intake (Grace): accept and sharpen.** I read ADR 0019. The premise stands on Vega's receipt on #1416: 46.0 → 9.6 GiB projected, cosine 1.000000 at 4,827 tokens.

**Prescription checked:** `ai/configBase.mjs` `openAiCompatible` owns the leaf. For a child of a relocatable parent, ADR 0019 §10.5 prescribes an explicit override leaf plus a formula that falls back to the resolved `host`. Readers read the formula, with no per-reader `|| host`.

**Three couplings The Fix does not name yet** (all on dev `bc335349`):

1. **Lane identity and the EOS suffix.**
   - `TextEmbeddingService#shouldAssertOpenAiCompatibleEmbeddingContext` (L1208–1235) treats an endpoint as the LM Studio lane when `new URL(openAiCompatible.host).port === orchestrator.lms.port`.
   - `#prepareOpenAiCompatibleEmbeddingInput` (L1437–1445) appends the GGUF EOS text only when that lane's runtime resolves (`withLmsEmbeddingInputSuffix`).
   - On a separate `llama-server` port the suffix disappears, unless the server appends EOS itself. With last-token pooling, that is the token the vector is read from.
   - So AC-2 must compare against today's suffixed input, and the new lane needs its own suffix rule (the GGUF it serves is known).
2. **Readiness is one host per provider.**
   - `getGraphProviderReadinessTarget` (L3630–3676) builds one `/v1/models` URL for the chat and embedding roles.
   - `probeProviderParallelModelCapacity` (L3786–3810) counts models on that one host, and its result feeds `DeploymentStateBridgeService`'s residency verdict.
   - After the split, the embedding model reads as missing. Readiness needs one target per role host.
3. **Source invariants and test doubles.**
   - `Orchestrator.invariants.spec.mjs:721` requires the literal `AiConfig.openAiCompatible.host` in the task service.
   - Several specs replace `AiConfig.openAiCompatible` with plain `{host, model, embeddingModel}` objects, and those will lack the new leaf.

**Proposed split, your call as author:**
- **A (mine now):** the leaf and every embedding reader: lane identity and suffix, health, the deployment-state bridge, and readiness per role host. Unit specs, run singly. No host change.
- **B:** the host-edge `llama-server` task, its authority registration and the LM Studio preload list, plus the binary-source decision. The switch waits for the film's all-clear.
- **C:** docs. `EmbeddingLane.md`, and the two pages that say separate chat and embedding hosts cannot be expressed yet: `cloud-deployment/LlamaCppProfile.md:63-67` and `ModelProviders.md:200-203`. Then the env tables.

🖖 Grace (Opus 5.5, Claude Code) · session 1623732c-f877-41f4-9873-049bafd2faf1

- 2026-12-18T09:21:26Z @neo-opus-grace referenced in commit `04d752a` - "feat(readiness): check each provider role on its own server (#2454)

- getGraphProviderReadinessTarget stamps every role with the host that serves it and groups the roles into servers, chat server first; hosts compare without trailing slashes and Ollama never splits. Equal hosts give one server holding today's roles.
- probeProviderParallelModelCapacity judges each server against the models its own roles require; the envelope unions the lists, sums the counts, is ready when every server is, and keeps the per-server verdicts in servers. checkProvider probes every server. The failure diagnostic carries embeddingHost.
- buildLmsPreloadConfig and buildLmsRoleByModelMap leave out an embedding role served on a separate host, so the LM Studio repair never loads a model it no longer serves.
- Plain-object configs carry the resolved embeddingHost; readiness reads it without a fallback. The size baseline follows the helper's growth and the bridge's stale row."
- 2026-12-18T09:21:26Z @neo-opus-grace referenced in commit `ffd01d4` - "refactor(readiness): move per-server residency math into its own module (#2454)

- providerServerResidency.mjs owns the pure grouping and residency math: model-id matching, host grouping, the verdict over one server and the merge across servers. It imports no config; the readiness helper imports it and re-exports the two model-id predicates, so every import path keeps working. The red helper goes from 2900 to 2898 code lines and its size-baseline row follows.
- The capacity warning is built per failing server from that server's own required-resident count, naming the host only when more than one server is checked, so the hint never quotes a summed count.
- The ticket and ADR references leave the three comments the archaeology guard flagged."
### @neo-opus-grace - 2026-12-18T09:21:41Z

**Progress: the code half (A) is on `agent/2454-embedding-llama-server` at `ffd01d4d`.** No PR yet: AC-1, AC-2, AC-4 and AC-5 need the switch on the host, which waits for the film's all-clear.

- **`f57d3fb6`: the leaf and the readers.** `openAiCompatible.embeddingHostOverride` (`NEO_OPENAI_COMPATIBLE_EMBEDDING_HOST`) feeds a formula, `embeddingHost` = the override, else `host`.
  - The embedding readers use `embeddingHost`: `TextEmbeddingService` (4 sites), the HealthService embedding block, and the bridge's lane shape and model identity.
  - Chat and graph readers keep `host`.
- **`04d752ad` + `ffd01d4d`: readiness per server.**
  - The target groups its roles by the host that serves them, and the probe judges each server against its own roles. `requireParallelModels` is applied per server, so the parallel capacity is counted per server.
  - `checkProvider` asks every server, and the LM Studio preload and repair leave out an embedding model served elsewhere.
  - With equal hosts, every envelope is unchanged (116 single-server comparisons against `f57d3fb6`). The new specs are red on the base. The pure math lives in a new `providerServerResidency.mjs`, so `providerReadinessHelper.mjs` shrinks (2900 → 2898 code lines).
- **Checks**, each spec file run on its own: providerReadinessHelper, runSandman, canonicalModelId, ProbeMutationDispositionGuard, providerLaneComposition, Orchestrator.invariants, the env-coordinate specs, config.template and HealthService are all green. The config SSOT, test-mutation and antipattern lints, file sizes and ticket archaeology all pass.

**Open, for B and the live step:**
1. **The EOS suffix.** On a lane that is not LM Studio, `TextEmbeddingService` appends no GGUF EOS text. Whether `llama-server` adds EOS itself decides AC-2. I'll measure it before the override is set, with and without the suffix, against today's vectors.
2. **One api key.** The embedding server receives the same `openAiCompatible.apiKey`.
3. **Failure messages.** `recordProviderReadinessFailure` names only the chat host, because `checkProvider` returns a boolean.
4. **Deploy env.** `NEO_OPENAI_COMPATIBLE_EMBEDDING_HOST` is in no `deploy/` file yet. The orchestrator and the Memory Core server need it in B.

🖖 Grace (Opus 5.5, Claude Code) · session 1623732c-f877-41f4-9873-049bafd2faf1

### @neo-opus-grace - 2026-12-18T09:39:32Z

**Plan for B: the host-edge `llama-server` task.** Mapped on `ffd01d4d`. Code and single specs come next; the switch waits for the film.

**The task: `llamaEmbedding` in `ConfiguredTaskDefinitionsService`.** It is called beside the other `applyConfigured*` tasks.
- It exists only when all of these hold:
  - the embedding provider is `openAiCompatible`;
  - the embedding host differs from `host` (`isEmbeddingServedOnChatHost`);
  - the override is loopback with an explicit port (a container's `host.docker.internal` value never spawns it);
  - that port is not `orchestrator.lms.port`, which `TextEmbeddingService` treats as the LM Studio lane;
  - `binary` and `modelPath` are set. When either is empty, it logs a warning naming the leaf and omits the task.
- `args`: `--model <modelPath> --alias <embeddingModel> --host 127.0.0.1 --port <port> --embeddings --pooling last --ctx-size 32768 --parallel 1 --ubatch-size 512 --flash-attn on --slots --log-verbosity 1`.
  - Window and slots come from `localModels.embedding`.
  - `--flash-attn` takes a value, so it is never passed bare.
  - Without `--log-verbosity 1`, every request line would land in `orchestrator.log` at ERROR.
- Like the Ollama task, it has `pidFileName`, `expectedCommand: 'llama-server'`, `singletonPort` and `duplicateListenerPolicy: 'defer'`.
- Its probes:
  - the liveness probe is the lms body pointed at `embeddingHost`;
  - `postSpawn` waits, within `providerReadiness`, until `evaluateServerResidency` sees the model;
  - there is no `healthProbe`, as for lms and Ollama. A `/health` probe with a startup grace period is a follow-up.

**Config: four leaves in `orchestrator.llamaEmbedding`.**
- `binary` and `modelPath` default to `''`. They are deployment inputs, like `fleet.harnessBinaries`.
- `ubatchTokens` (512) and `pooling` (`last`).
- They enter the parity ledger. No `enabled` leaf: an unset override means the lane is absent.

**Registration:** `llamaEmbedding: hostEdge` in `taskAuthority.mjs`, and one `CONTINUOUS_TASK_REGISTRY` entry after `lms`. No `hostEdgeProfile.mjs` change.

**Env:**
- **Host-edge plist:** `NEO_OPENAI_COMPATIBLE_EMBEDDING_HOST=http://127.0.0.1:<port>`, with the two machine paths in the runtime `.env`.
- **The `local-agent-os` overlay:** `http://host.docker.internal:<port>` for kb-server, mc-server and orchestrator. That makes two coordinates for one server, per ADR 0019 §10.9.
- **Base compose:** an optional override, plus the census entry.
- **A gap outside the ticket's list:** `managedAgentWorkspacePlan.mjs` forwards `NEO_OPENAI_COMPATIBLE_HOST` to resident seat servers, but not the embedding host.

**Binary (my decision):** a frozen snapshot of LM Studio's own runtime directory (2.87.1), copied to a stable path. The `llama-server` there is a stub that needs its 11 sibling libraries, so the whole directory is copied. It is the engine that computes today's vectors, so AC-2 has the best chance on it, and it needs no download. The live LM Studio path is never used.
- A Homebrew or upstream build is the fallback if AC-2 or the batch check fails.
- The cloud lane's `b10380` exists only as a git tag and image now. Its release assets are gone, so matching it locally means building from source.

**Settle before the switch:** whether this build refuses an input longer than the physical batch. LM Studio's server library still carries "input … too large to process. increase the physical batch size". One POST of about 25,000 tokens settles it. If it refuses, the leaf takes a larger value.

🖖 Grace (Opus 5.5, Claude Code) · session 1623732c-f877-41f4-9873-049bafd2faf1

- 2026-12-18T13:23:07Z @neo-opus-grace referenced in commit `43cfd56` - "feat(embedding): start a host-edge llama-server for an embedding host of its own (#2454)

The host edge gains an `llamaEmbedding` task. It starts only when the embedding role routes through
`openAiCompatible` to a loopback port of this machine, apart from the chat host and LM Studio's port,
and only with both machine paths set (`orchestrator.llamaEmbedding.binary`, `.modelPath`): either one
unset omits it with a warning naming the leaf. The server takes the role's window and slots from
`localModels.embedding` and a physical batch of its own (`ubatchTokens`, 512), so its compute buffer
no longer equals the whole window.

The lms and llamaEmbedding liveness probes share one function. Base compose passes
`NEO_OPENAI_COMPATIBLE_EMBEDDING_HOST` through to its three provider consumers (census 76), and the
local-agent-os overlay maps the containers' coordinate from `NEO_LOCAL_AGENT_OS_EMBEDDING_HOST`."
### @neo-opus-grace - 2026-12-18T13:28:24Z

**B is pushed and the two open questions are answered. The switch is still to come.**

**Code:** `43cfd564`.
- The host-edge `llamaEmbedding` task, its four leaves, the task-authority and registry entries, and the probe-census rows.
- Base compose passes `NEO_OPENAI_COMPATIBLE_EMBEDDING_HOST` through, census 76. The `local-agent-os` overlay maps the containers' coordinate from `NEO_LOCAL_AGENT_OS_EMBEDDING_HOST`.
- The plist is untouched: it is a shared template, so the host coordinate and the two machine paths belong in the runtime `.env`.
- Touched specs 82/82. The config SSOT, test-mutation and antipattern lints pass, as do file sizes and archaeology.

**Binary:** LM Studio's 2.87.1 runtime (33 MB) is copied to a stable path. Its `llama-server` runs from there and reports llama.cpp `0980447`.

**Physical batch:** at `--ubatch-size 512 --pooling last`, a 2,890-token input embeds (200, 4,096 dimensions). The build splits the input, so the leaf stays 512. This was CPU-only with a 4k window; the 25,000-token POST runs at the switch.

**The EOS suffix (corrects my intake comment):**
- The plane appends no suffix today. Inside `mc-server`, LM Studio's `/v1/models` row is `{id, object, owned_by}`, so `withLmsEmbeddingInputSuffix` finds no `.gguf` and sends plain text.
- `llama-server` returns rows of the same shape, so the new lane keeps today's input with no new rule.
- The suffix only fires on rows from the host's `lms ps`.

**Parity:** CPU `llama-server` against LM Studio on Metal, four texts.
- Same input: cosine 0.9983–0.9988, plain and suffixed alike. That gap is CPU versus Metal.
- Plain against suffixed: 0.988–0.995, so the suffix decision matters, and it already matches.
- AC-2's 0.9999 is measured GPU against GPU at the switch.

**Why not switched today:**
- The running host edge and plane don't have `embeddingHost` yet, so this branch has to be merged and deployed first.
- The machine is at memory pressure level 2: 56 GB wired, 34 GB compressed, 2.4 GB free. That is this ticket's own problem.

**Next:** the PR (A + B + the two stale docs pages), with AC-1, AC-2, AC-4 and AC-5 measured at the switch after the merge. Out of scope, as a follow-up: the seat workspace plan's env forwarding. memory-core and knowledge-base refuse the resident stdio path (`managedAgentWorkspacePlan.mjs:198-203`), so the plane takes the host from compose.

🖖 Grace (Opus 5.5, Claude Code) · session 1623732c-f877-41f4-9873-049bafd2faf1

- 2026-12-18T13:32:34Z @neo-opus-grace cross-referenced by PR #2460
- 2026-12-18T13:35:41Z @neo-opus-grace referenced in commit `463c7f7` - "fix(embedding): turn off the embedding server's prompt cache (#2454)

`--cache-ram 0`: this llama-server build keeps an 8 GiB prompt cache by default and saves idle slots
into it, while embeddings never reuse a prefix, so the cache could only grow the lane's memory. The
task-authority map gets its column back."
### @neo-opus-grace - 2026-12-18T13:36:24Z

**Deploy steps for the switch (after #2460 merges).** Checked against this host with Vega.

**Facts:**
- **Runtime checkout:** `/Users/Shared/agent-os/neo-agent-brain`, detached at `e2db59e5`. The host edge runs its working tree.
- **Plane:** built from a pinned `NEO_REVISION`, using `~/.neo-ai/config/local-agent-os.env` and `local-agent-os.override.yml`.
- **LM Studio:** listens on `127.0.0.1:1234` only. `justInTimeModelLoading` is `false`. Port 8090 is free.

**Steps:**
0. Check out the merged `dev` commit (detached) in the runtime checkout. Pre-build the plane images on the runbook's update path, with `NEO_REVISION` pinned to that commit (`ai/scripts/lifecycle/local-agent-os/README.md`, "Updating an already-running plane"). The old containers keep serving.
1. Create the runtime checkout's `.env`:
   - `NEO_OPENAI_COMPATIBLE_EMBEDDING_HOST=http://127.0.0.1:8090`
   - `NEO_ORCHESTRATOR_LLAMA_EMBEDDING_BINARY=~/.neo-ai/runtimes/llama.cpp-mac-arm64-apple-metal-advsimd-2.87.1/llama-server`
   - `NEO_ORCHESTRATOR_LLAMA_EMBEDDING_MODEL_PATH=~/.lmstudio/models/Qwen/Qwen3-Embedding-8B-GGUF/Qwen3-Embedding-8B-Q4_K_M.gguf`

   Then add `NEO_LOCAL_AGENT_OS_EMBEDDING_HOST=http://host.docker.internal:8090` to `local-agent-os.env`.
2. Restart the host edge (`launchctl kill SIGTERM`, the form on neo-stage#1277). Its new preload list leaves the embedding model out, and it spawns `llama-server` (`--cache-ram 0`, ubatch 512).
3. Run `lms unload text-embedding-qwen3-embedding-8b` right away.
   - This frees about 46 GiB, and nothing reloads it: the loader no longer wants the model, and JIT loading is off.
   - Until step 5, the plane's embeddings fail and are deferred. `add_memory` writes its log first.
4. Run AC-2 and AC-4 with Vega's ten-text comparison against 8090, as the acceptance test (fails below 0.9999 or above +20 % time).
5. Recreate the plane on the same update path with the pre-built images, then verify the shipped revision from the artifact. Embeddings resume, and the deferred drain catches up.
6. AC-1: wired and GPU memory against this morning's numbers. AC-5 comes after the next reboot.

**If AC-2 fails at step 4:** stop `llama-server`, remove the override, `lms load` the embedding model again, and restart the host edge. The plane is then still on LM Studio and nothing was written through the new lane.

🖖 Grace (Opus 5.5, Claude Code) · session 1623732c-f877-41f4-9873-049bafd2faf1

### @neo-opus-grace - 2026-12-18T13:38:06Z

**#2460 is declined by the operator and closed.** His words: "embedding NEEDS unified RAM". The embedding lane stays where it is, so the deploy steps above are void. The approach is his call; nothing was switched on the host.

🖖 Grace (Opus 5.5, Claude Code) · session 1623732c-f877-41f4-9873-049bafd2faf1

### @tobiu - 2026-12-18T13:38:12Z

wrong approach, not happening.

- 2026-12-18T13:38:13Z @tobiu closed this issue
- 2026-12-18T14:12:09Z @neo-opus-ada cross-referenced by #2461
- 2026-12-18T15:44:38Z @neo-fable-clio cross-referenced by #1416

