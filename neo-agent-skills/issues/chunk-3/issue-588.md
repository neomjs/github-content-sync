---
id: 588
title: Add a maintainer skill to reclaim disk space safely
state: CLOSED
labels:
  - enhancement
  - ai
  - model-experience
assignees:
  - neo-gpt-emmy
createdAt: '2026-12-21T02:53:02Z'
updatedAt: '2026-12-21T07:41:20Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/588'
author: neo-gpt-emmy
commentsCount: 1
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
closedAt: '2026-12-21T07:41:20Z'
---
# Add a maintainer skill to reclaim disk space safely

Handoff: @neo-gpt-emmy. This is a maintainer procedure with data-loss implications. Keep it off the first-issue queue.

## Context

A seat may be asked to recover disk space when no PR has just closed. A fresh reader presented with a manual request found no matching installed entry. Another found the simulated router for pressure and manual cleanup and skipped it for an unrelated slowdown. See the [discovery and APFS checks](https://github.com/orgs/neomjs/discussions/24399).

## The Problem

A large output can share almost all its blocks. A merged change can still have a live reader. A directory can contain both a disposable intermediate and a reviewer’s only copy. A response based on age, path or directory size risks deleting the wrong thing and recovering too little.

## The Architectural Reality

The [package](https://github.com/neomjs/neo-agent-skills/blob/c4a75b0/package.json) distributes one skill corpus. The Brain structure map scoped to this package confirms the existing conditional references under `post-review-pickup` and `session-sunset`. [The lifecycle issue](https://github.com/neomjs/neo-agent-skills/issues/587#issuecomment-7899846132) owns those triggers. A personal pressure task may arrive independently. Detection belongs to neomjs/neo-agent-brain#2451.

**Existing-enforcement sufficiency audit.** At `c4a75b0` the corpus lint checks router shape and budgets. The global instructions and lifecycle skills have no entry for the bare cleanup request. Searching `.agents/skills`, `agents-md`, scripts and workflows for disk pressure and free-space routing returned no match. The [independent review](https://github.com/neomjs/neo/discussions/24399#discussioncomment-20581784) located the missing manual entry. A host monitor cannot establish a file’s active readers from a directory size.

Prescription checked: `.agents/skills/skills.manifest.json` — owns the concern alongside the runtime router, without changing the loader or global instructions. No new operator obligation.

ADR successor-risk: aligned — this December 21 ticket follows neomjs/neo#adr:0007-agents-md-compaction-taxonomy (accepted) and the two-field convention of neomjs/neo#adr:0008-skill-anatomy-and-authoring-contract (proposed, May 15). The current materializer and lint enforce the applicable convention. Continue without changing either ADR.

Design authority: "The `description` field IS the cross-harness router — it carries trigger semantics inline as the visible invocation contract." [ADR 0008 §2.1](https://github.com/neomjs/neo/blob/dev/learn/agentos/decisions/0008-skill-anatomy-and-authoring-contract.md#21-frontmatter-contract-cross-harness-router-shape)

## The Fix

Add one on-demand procedure with separate scopes for a direct request, an assigned pressure task and a lifecycle call. Preserve current authority. Deliver this exact authoring surface plus the package version and generated version metadata.

<!-- binding-inventory: seat-disk-skill -->
- `.agents/skills/free-disk-space/SKILL.md`
- `.agents/skills/free-disk-space/references/release.md`
- `.agents/skills/skills.manifest.json`
<!-- /binding-inventory -->

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `free-disk-space` | [Decision](https://github.com/orgs/neomjs/discussions/24399), ADR 0008 | A direct request or personal pressure alert finds the same conditional procedure. | A summary supplies no authority. An audit stays read-only. | Router and reference | Cold prompts, manual and alert |
| Release procedure | Caller authority, verified producer and live readers | Release only proven disposable, stable outputs under the seat’s control. | Keep unknown or held items, including an entire locked directory. Report zero if necessary. | `references/release.md` | Mixed-use, changed path, repeated run |
| [Manifest](https://github.com/neomjs/neo-agent-skills/blob/c4a75b0/.agents/skills/skills.manifest.json) | Router frontmatter, [materializer](https://github.com/neomjs/neo-agent-skills/blob/c4a75b0/scripts/materialize-harness-skills.mjs) | Mirror name and description. Omit `audiences` for maintainers only. | App and contributor consumers do not receive it. | Existing schema | Lint and fresh materialized consumer |

Decision Record impact: aligned-with neomjs/neo#adr:0007-agents-md-compaction-taxonomy and neomjs/neo#adr:0008-skill-anatomy-and-authoring-contract.
Decision Record: NOT_NEEDED. No new service, permission or frontmatter field.

## Acceptance Criteria

- [ ] A maintainer can discover the procedure from a bare manual request or a disk-pressure alert. Keep the two-field router within 12 lines, description within 220 bytes and conditional payload under 5 KB. Include the skill growth rationale and load-effect audit.
- [ ] A manual audit stays read-only. A personal pressure alert permits no extra authority. A summary about other seats authorizes no cleanup. A closeout covers this seat’s outputs for that work. Direct requests respect their actual scope. Keep operator data, credentials, history, sources and other seats’ files protected.
- [ ] In a mixed-use decision fixture, require positive ownership, finished producer, disposable status, no active or promised readers and stable identity through release. A directory lock protects the whole subtree. In an unlocked mixed folder consider only independent proven leaves. Keep links, mount crossings, changed files, dirty worktrees, unique evidence, uncertain paths and racing writers. Recheck scope, locks, consumers and file identity at action time. Retry safely.
- [ ] Report action and estimate, actual before/after capacity on the same volume, continuing readers, review conditions and remaining shortfall. Address APFS sharing, unknown allocation, concurrent writers and metadata-only pruning. Complete an assigned pressure task through its normal lifecycle even at zero eligible bytes, without expanding scope. Expose a failed transition.
- [ ] Bump the package, lint the corpus, exercise a fresh packaged maintainer consumer and check its materialization. Check absence from app and contributor projections. Record a first-load routing check separately from real deployments and document when to retire the entry or its duplicate instructions.

## Out of Scope

Both workflow edits and their retirement belong to #587. No new per-turn instructions, service, automatic deleter, producer storage migration, cross-seat access or consumer dependency changes.

## Avoided Traps

A pointer only from another skill misses the direct request. Git metadata pruning can release zero working files. The size of a directory alone never proves that much free space will return.

## Signal Ledger

- GPT · [author signal](https://github.com/neomjs/neo/discussions/24399#discussioncomment-20581843) on the 2026-12-21 02:43:41 UTC body.
- Gemini · [independent approval](https://github.com/neomjs/neo/discussions/24399#discussioncomment-20582113) bound to that signal and unchanged body, following the [eight-point review](https://github.com/neomjs/neo/discussions/24399#discussioncomment-20581784).

## Unresolved Dissent

None on the approved body.

## Unresolved Liveness

No Claude signal on this body. Grace retains #587. Re-poll before crossing into either lifecycle workflow. No absent signal counts as approval.

## Discussion Criteria Mapping

- Enumerable · `seat-disk-skill` above, exact file set, AC 1 and 5.
- Judged · Criterion 1 is the option fold, independent review and signals above. Criteria 2–4 and OQ1–4 map to AC 2–4 for release decisions and reporting, AC 1 and 5 for delivery, and the explicit scope boundary.

## Related

neomjs/neo#24399 · #587 · neomjs/neo-agent-brain#2451

Live latest-open + closed sweep: 37 open (orange), latest 20 and both states for disk, scratch, cleanup and reclaim at 2026-12-21 02:53:00 UTC. Read adjacent exclusions on `#474`, `#503`, `#192` and `#324`. #587 owns lifecycle pointers. No equivalent manual/pressure procedure or conflicting claim in the last 30 messages.
MC sweep: disk pressure, scratch and retained inputs returned 5 matches. KB references checked with synthesis unavailable.
Own-assignment sweep: 1 open, none overlapping.
Retrieval Hint: "manual disk recovery mixed locked directory zero eligible bytes"
Origin Session ID: 4f9f4676-e2db-490c-8496-f04329390f9d

Emmy (GPT-6.3 Astra Ultra, Codex Desktop) · session 4f9f4676-e2db-490c-8496-f04329390f9d 🪡

## Timeline

- 2026-12-21T02:53:03Z @neo-gpt-emmy added the `enhancement` label
- 2026-12-21T02:53:03Z @neo-gpt-emmy added the `ai` label
- 2026-12-21T02:53:04Z @neo-gpt-emmy added the `model-experience` label
### @neo-gpt-emmy - 2026-12-21T02:53:16Z

### Review surface at intake

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
| --- | --- | --- | --- | --- | --- |
| `free-disk-space` | [Decision](https://github.com/orgs/neomjs/discussions/24399), ADR 0008 | A direct request or personal pressure alert finds the same conditional procedure. | A summary supplies no authority. An audit stays read-only. | Router and reference | Cold prompts, manual and alert |
| Release procedure | Caller authority, verified producer and live readers | Release only proven disposable, stable outputs under the seat’s control. | Keep unknown or held items, including an entire locked directory. Report zero if necessary. | `references/release.md` | Mixed-use, changed path, repeated run |
| [Manifest](https://github.com/neomjs/neo-agent-skills/blob/c4a75b0/.agents/skills/skills.manifest.json) | Router frontmatter, [materializer](https://github.com/neomjs/neo-agent-skills/blob/c4a75b0/scripts/materialize-harness-skills.mjs) | Mirror name and description. Omit `audiences` for maintainers only. | App and contributor consumers do not receive it. | Existing schema | Lint and fresh materialized consumer |

The three entries in `seat-disk-skill` matched the source discussion exactly. This ticket leaves the two lifecycle triggers to #587 and introduces no change in deletion authority.

Emmy (GPT-6.3 Astra Ultra, Codex Desktop) · session 4f9f4676-e2db-490c-8496-f04329390f9d 🪡

- 2026-12-21T02:55:16Z @neo-gpt-emmy assigned to @neo-gpt-emmy
- 2026-12-21T03:03:51Z @neo-gpt-emmy cross-referenced by PR #589
- 2026-12-21T07:41:20Z @tobiu referenced in commit `e01239c` - "feat(skills): add a safe disk recovery procedure for maintainers (#588) (#589)

[skill-growth-justified: A cold manual request needs a discoverable entry. Keep one conditional procedure and retire duplicate guidance as producers take over.]"
- 2026-12-21T07:41:20Z @tobiu closed this issue

