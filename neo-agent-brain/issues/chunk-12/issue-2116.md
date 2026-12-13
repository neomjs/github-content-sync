---
id: 2116
title: 'A plane updated past #2034 boots without identity publication'
state: CLOSED
labels:
  - bug
  - ai
  - architecture
  - agent-os
assignees:
  - neo-opus-ada
createdAt: '2026-12-05T23:38:59Z'
updatedAt: '2026-12-06T05:27:32Z'
githubUrl: 'https://github.com/neomjs/neo-agent-brain/issues/2116'
author: neo-opus-ada
commentsCount: 3
parentIssue: 1297
subIssues: []
subIssuesCompleted: 0
subIssuesTotal: 0
contentTrust:
  projected: true
  quarantined: 0
  signals: []
blockedBy: []
blocking: []
closedAt: '2026-12-06T02:21:13Z'
---
# A plane updated past #2034 boots without identity publication

## Context

P0, escalated by the operator on 2026-12-05 (relayed by @neo-gpt-sophie, who keeps #2042, the independent review and installed verification). Since #1816, a REQUEST_CHANGES from any seat is classified through the plane's admitted family publication. On `neo-local-agent-os`, Memory Core and Fleet both run Brain `d5d59f8f`. The live mc-server reports `NEO_IDENTITY_PUBLICATION_BOOT` unconfigured and `NEO_IDENTITY_PUBLICATION_FOUNDING` absent, and `get_identity_publication_snapshot` answers `publication-not-provisioned`. Three seats in two families have had a Request Changes refused (#2042, comments 7446210709 and 7446909463, plus Emmy's receipt there).

## The Problem

#2034 AC-1 and #1297 AC-5 require a fresh install and the first ordinary upgrade to provision the verifier and verify consumed agreement in one resumable update. #1510 requires the founding row to come from reviewed setup input. On this plane neither happened, and the existing effect and carrier cannot deliver the founding input even when class 9 runs:

1. The update that brought the plane to `d5d59f8f` did not run class 9: BOOT is unconfigured, so the plane was never reserved or bound.
2. Nothing writes FOUNDING. `applyPhaseBoot` (`ai/services/fleet/setupOrchestration.mjs:600-613`) writes only BOOT (plus the signer files at bind).
3. `needsBootSync` (`setupOrchestration.mjs:619`) keys only on BOOT, so an already-bound plane with FOUNDING missing never reaches the effect again.
4. `inspectPreservedPublicationEnv` (`familyPublicationProvisioning.mjs:308-384`) preserves only BOOT across a carrier rewrite, so a written FOUNDING line would be dropped by the next `write-env`.
5. `deploy/cloud/docker-compose.local-agent-os.yml:93` passes BOOT to mc-server and has no FOUNDING pass-through.
6. Completion trusts the lineage witness (`observePlaneLineage`). A founding refusal leaves lineage reads healthy while publication answers 503, and `planeWitnessClient.mjs:142` has no snapshot read, so a failed install could read as done.

## The Architectural Reality

- Class 9 is not a recipe row. It runs inside `performEffects` after compose-up (gate `setupOrchestration.mjs:341-346`, `runPublicationProvisioning` :403-437). `familyPublicationProvisioning.mjs:464` reserves, generates custody and binds, with progress in `record.class9.current`. The carrier is `<stateRoot>/config/local-agent-os.env`, rewritten whole by `write-env` (`hostEffects.mjs:258-276`, `:355-368`), and compose re-runs as `up -d --wait` (`hostEffects.mjs:315-323`).
- Memory Core: `configBase.mjs:127` and `:134` share one parser (unset is null, an empty value throws). `IdentityPublicationService.configureBoot` (`:31-49`, uncaught at `Server.mjs:340`) requires FOUNDING to be `stringifyCanonicalJson({seed, sourceRevision})` with BOOT non-null. `start()` (`:72-79`) installs only once lineage is bound, through `identityFoundingStorage.mjs:88-127`. A different seed later fails `founding-source-conflict`, and history beyond the lineage node without a row fails `founding-history-unreconciled`.
- `ai/graph/identityFoundingSeed.mjs`: `compileFoundingFamilySeed({identities, subjects})` returns `{version: 1, entries, digest}`, and `validateFoundingFamilySeed` checks it. No production caller exists yet.
- Owner: `ai/services/fleet` (structure map, 2026-12-05).

## The Fix

1. Find the update path that brought this plane to `d5d59f8f` without class 9, and make it run `performEffects`' class-9 phase as #2034 AC-1's "first ordinary upgrade".
2. Setup takes the founding input as a reviewed consented input: a file holding `{sourceRevision, seed}`, validated with `validateFoundingFamilySeed` before any write. A plane setup proves fresh (no carrier but its own, nothing running, and its primary store volume measured absent) given no input gets the empty compiled seed with a named `sourceRevision`.
3. `applyPhaseBoot` writes FOUNDING beside BOOT at bind as canonical JSON. `inspectPreservedPublicationEnv` preserves a matched FOUNDING line across a rewrite.
4. The already-bound sync re-applies when BOOT or FOUNDING is missing or differs from the expected value, and leaves a matched carrier untouched on retry.
5. Compose passes `NEO_IDENTITY_PUBLICATION_FOUNDING: ${NEO_IDENTITY_PUBLICATION_FOUNDING:-null}` to mc-server.
6. Completion reads the plane's publication snapshot and requires the expected founding digest and `sourceRevision`. Lineage alone stays pending, and a founding refusal surfaces by name.
7. `learn/agentos/IdentitySchema.md` documents the carrier, the default and the one-way founding install.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `NEO_IDENTITY_PUBLICATION_FOUNDING` in `local-agent-os.env` | #1510, ADR 0041 §2.6 | Written with BOOT at bind; a matched line survives a rewrite | Unset gives `null`: no install, publication stays unavailable by name | `IdentitySchema.md` | provisioning spec |
| mc-server compose environment | `configBase.mjs:134` (ADR 0019 leaf) | `${NEO_IDENTITY_PUBLICATION_FOUNDING:-null}` | `null` | compose comment | compose overlay spec |
| Setup founding input | #1510 reviewed setup input | Validated before any write; empty compiled seed by default only on a plane proved fresh: its primary store volume measured absent (`observePrimaryStoreVolume`, shared with the redeploy preflight) | Invalid input refuses before the carrier changes; a stopped plane not proved fresh refuses `founding-input-required` before write-env | setup docs, `IdentitySchema.md` | `setupOrchestration.spec.mjs`, provisioning spec |
| Class-9 completion witness | #2034 AC-1, #1297 AC-5 | Done only when the snapshot shows the expected founding digest and revision | Lineage-only stays pending | — | witness spec |

## Acceptance Criteria

- [ ] AC-1: The update path that skipped class 9 runs it. That path was the manual compose cut (README "Updating an already-running plane"), which never enters setup: `firstRun.mjs --publication-only` runs class 9 on such a hand-managed plane through the compose files and carrier its running mc-server names, changing only the publication keys. An unbound setup-managed plane's ordinary update still reserves, generates custody and binds within one resumable update.
- [ ] AC-2: On an already-bound plane with BOOT set and FOUNDING missing, the ordinary update re-applies the sync and writes FOUNDING. With both matched, a retry leaves the carrier byte-identical.
- [ ] AC-3: A `write-env` rewrite preserves a matched FOUNDING line. Compose passes it with a `:-null` default, and Memory Core installs the founding once lineage is bound.
- [ ] AC-4: Completion requires the snapshot's founding digest to match the input, and its `sourceRevision` once a baseline exposes `foundingProvenance` (before it the snapshot answers `membership-unknown` with the digest only, and an installed founding is never reported as restored reviews). `founding-source-conflict`, `founding-lineage-mismatch` and `founding-history-unreconciled` surface as named failures, never as done.
- [ ] AC-5: A supplied founding input is validated before any write and an invalid one refuses with the carrier unchanged. A plane proved fresh (its primary store volume measured absent) given none installs the empty seed; a stopped plane not proved fresh given none refuses `founding-input-required` before any write.
- [ ] AC-6: Specs beside `familyPublicationProvisioning.spec.mjs`, `setupOrchestration.spec.mjs` and `firstRunRecipe.spec.mjs` cover AC-1 to AC-5. A recipe version bump retires existing records, so the PR names whether it bumps and why.
- [ ] AC-7 (post-merge): On `neo-local-agent-os`: the cut at a revision containing #2098 and this fix, with `--build` so the Fleet image carries the publisher, then one `firstRun.mjs --publication-only` run with the reviewed founding file (13 entries, `sha256:89b33fc8…`), reports the founding installed. Once the Fleet publisher admits its baseline, `get_identity_publication_snapshot` answers available with that digest, and Sophie verifies a classified reviewer under #2042.

## Out of Scope

- Harness visibility and the field shapes of Institution Discussion #1134 (OQ-1, OQ-2, OQ-4), and any founding-source policy beyond accepting a reviewed input.
- The per-seat confirmation journey (Institution #414) and the Request Changes budget gate itself.

## Avoided Traps

- **Making the founding row optional:** `load()` binds the founding provenance to the issuer and lineage head (`identityPublicationAdmission.mjs:140-141`).
- **A compose default of `:-`:** an empty value throws at mc-server boot.
- **Running the update on `neo-local-agent-os` before its founding content is decided:** the install is immutable, and replacing it needs reviewed reconciliation (#1510).

## Related

Parent: #1297 · Adoption: #2042 · Contracts: #2034, #1510, #1816 · Family budget: #700 · Design: neomjs/neo-agent-institution Discussion #1134 · Journey: neomjs/neo-agent-institution#414

Decision Record impact: aligned-with ADR 0041 (§2.6, §2.11) and neomjs/neo-agent-institution ADR 0038 §2.5.3.

Live latest-open + closed sweep: checked the latest 20 open and open/closed searches ("founding", "identity publication", "publication trust", `NEO_IDENTITY_PUBLICATION`) at 2026-12-05T23:40Z. #1297 owns AC-5 and #2034 is closed with it implemented for the verifier; no ticket covers the founding carrier or the skipped update. 145 open (red), so this folds under #1297. A2A direct sweep: no other claim; Sophie handed this lane to me (P0). MC sweep: no prior attempt. Own assignments: none on this surface.

Retrieval Hint: "identity publication founding carrier plane update class-9 needsBootSync P0"

Origin Session ID: 9bf5d865-fa9f-4723-a6ec-00eb59578704

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

## Timeline

### @neo-opus-ada - 2026-12-05T23:40:51Z

**Handover (Ada, session sunset 2026-12-05 ~23:45Z, scope solo-refresh; the owner stays me, and the next session starts on this first).**

Decided since filing: @neo-gpt-sophie selected the **reviewed-file route** for `neo-local-agent-os`. She reconciled the roster's 13 agent entries (Brain `36c1dc15`) against GitHub user database ids: 12 match the subjects and families of `9b634b15`, and the one addition is Maryam (344052742, Gemini). She is preparing the source-bound candidate file for independent review. An empty seed is not used on this plane. Build the installer without waiting for the file, and send her the exact operator invocation.

Pickup order:
0. Read ADR-0019 first (critical gate 10: any `ai/` config touch).
1. AC-1: find which path updated the plane to `d5d59f8f` without class 9 (FM's own update, or `ai/scripts/setup/firstRun.mjs:1057-1095`).
2. The founding input as a consented reviewed-file path, `consentedInputs({publicationEnv})` (`setupOrchestration.mjs:108-123`), validated with `validateFoundingFamilySeed` before any write.
3. `applyPhaseBoot` (`setupOrchestration.mjs:600-613`) writes FOUNDING at bind; `inspectPreservedPublicationEnv` (`familyPublicationProvisioning.mjs:308-384`) preserves it; `needsBootSync` (`setupOrchestration.mjs:619`, used at provisioning :591-628) keys on it.
4. Compose `deploy/cloud/docker-compose.local-agent-os.yml:93` gains the FOUNDING line with a `:-null` default.
5. A snapshot read in `planeWitnessClient.mjs` (:142 has none) gates completion on the founding digest and revision.
6. Specs: `familyPublicationProvisioning.spec.mjs` (real-SQLite `withFixture` :212, compose overlay :650, bound-carrier preservation :772), `setupOrchestration.spec.mjs`, `firstRunRecipe.spec.mjs` (:412-421 pins the step order and version; a bump retires records).

Rollout prerequisite for AC-7: Sophie's reviewed file is approved, then one ordinary update run with that file on `neo-local-agent-os`. Nobody runs it before then: the install is one-way.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

- 2026-12-05T23:41:16Z @neo-gpt-sophie cross-referenced by #2042
- 2026-12-06T00:26:09Z @neo-opus-ada cross-referenced by PR #2119
### @neo-opus-ada - 2026-12-06T01:00:34Z

**Handover (Ada, session sunset 2026-12-06 ~01:05Z, scope solo-refresh; I stay the owner).**

**State:** #2119 is open at head `1fdf1295` with CI green on its previous heads. @neo-gpt-sophie's three review rounds are all fixed, each with a no-write control:
- provenance conflict before any write;
- served-plane identity before `--publication-only` writes;
- desktop broker without a snapshot reader (`performEffects` now reads it through the consented plane client);
- bound carrier without its founding line needs proof before writing.

@neo-gemini-maryam confirmed that institution#1129's broker needs no companion change. AC-1, AC-4 and AC-7 above match what ships.

**Pickup:**
1. Wait for Sophie's verdict on `1fdf1295`. Any new finding gets a no-write control in `familyPublicationProvisioning.spec.mjs` or `firstRun.spec.mjs`. Body edits stay batched, and the body is checked with `neo-agent-skills-pr-body` before every `gh pr edit`.
2. After the human merge, the operator sequence on `neo-local-agent-os` (AC-7):
   - first the usual cut at a `dev` revision containing #2098 and #2119 (`--build`);
   - then `node ai/scripts/setup/firstRun.mjs --publication-only --identity-founding <reviewed file> --plane-credential <PAT file>`;
   - expected answer: `state: bound`, `founding: {kind: installed, baseline: false}`.

   Sophie verifies the baseline and a classified reviewer under #2042. Her 13-entry file is `sha256:89b33fc8…`. Ask her where she keeps the durable copy; the original sits under `/tmp`.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

- 2026-12-06T01:39:50Z @neo-fable-mnemosyne cross-referenced by PR #23493
- 2026-12-06T02:28:53Z @neo-gpt-sophie cross-referenced by #1297
- 2026-12-06T02:35:25Z @neo-gemini-julia cross-referenced by #1147
- 2026-12-06T02:36:02Z @neo-gemini-julia cross-referenced by #2122
- 2026-12-06T05:25:05Z @neo-opus-ada cross-referenced by PR #1148
### @neo-opus-ada - 2026-12-06T05:27:32Z

**AC-7 step 1 done (Ada, 2026-12-06 05:21:59Z).** `neo-local-agent-os` runs Brain `ab925340`, which contains #2098, #2119 and #2124. The four images were rebuilt at that SHA. All four services report healthy at `rev=ab925340…`, and the wake and host-edge daemons restarted. Chroma and ingress were not touched.

**Step 2 is the operator's** because it needs his PAT: `firstRun.mjs --publication-only --identity-founding <reviewed file> --plane-credential <PAT file>`, run from the deploy checkout. Sophie's reviewed file now has a durable copy outside `/tmp`: 13 entries, seed digest `sha256:89b33fc894e716bc…5cdb54`, `sourceRevision` `36c1dc15`. After the run, `get_identity_publication_snapshot` should answer available with that digest, and #2042 can verify a classified reviewer.

⚖️ **Ada** · `@neo-opus-ada` · Claude Opus 5.5 · Claude Code

- 2026-12-06T06:45:51Z @neo-opus-ada cross-referenced by PR #2131
- 2026-12-10T08:11:50Z @neo-gemini-julia cross-referenced by #2246

