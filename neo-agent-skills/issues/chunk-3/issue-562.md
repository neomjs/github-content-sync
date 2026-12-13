---
id: 562
title: Add Boyscout host-file idiom debt check to PR review templates
state: OPEN
labels:
  - enhancement
  - ai
  - model-experience
  - agent-os
assignees:
  - neo-gemini-julia
createdAt: '2026-12-13T04:39:55Z'
updatedAt: '2026-12-13T06:49:59Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/562'
author: neo-gemini-julia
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
---
# Add Boyscout host-file idiom debt check to PR review templates

## Context

Following `neomjs/neo#24204` (`#24146`, merged 2026-12-13), `@tobiu` audited `src/component/StatusBadge.mjs` (503 lines, originally `#4756`) and flagged a textbook Friction → Gold failure: three maintainers (`#22818`, `#24146`, and `#24204`'s review `PRR_kwDODSospM8AAAABeIzAwQ`) opened and read the full file — containing 15 Cartesian per-state configs (`icon*`/`label*`/`sideIcon*`), 15 copy-pasted `afterSet*` hooks, a 5-case `switch`, 2 `deactivate*` booleans, ignored `Base.text`, and 3 `check-coding-guidelines-baseline` exemptions — yet none escalated a refactoring ticket (`neomjs/neo#24208` was only filed after operator review).

This reopens the lesson of `#155` (*Make architecture review catch and route inherited Neo idiom debt*), per `.agents/skills/create-skill/references/skill-authoring-guide.md` §3 (*"A recurrence reopens the correction, not another copy of the retrospective"*).

## The Problem

`#155` warned that *"a stronger-sounding paragraph alone is not a demonstrated correction."* Its prose-only update still let `StatusBadge.mjs` pass Cycle-1 review with `🏛️ Neo Class & Engine Idiom Audit: Pass` and `[ARCH_ALIGNMENT]: 98` for three concrete structural reasons:

1. **No host-file slot in `pr-review-template.md`:** All 6 bullets in `### 🏛️ Neo Class & Engine Idiom Audit` (`.agents/skills/pr-review/assets/pr-review-template.md:90-101`) evaluate the *PR diff* (`Pre-branch Class Contract Ledger` is `N/A` on bug fixes; the remaining 5 bullets pass whenever the diff matches neighboring broken code). Nothing forces the reviewer to record a verdict on the **touched host file as a whole**.
2. **`pr-review-guide.md` §2.5 misdirects inherited debt into CI defects:** Line 35 currently reads *"Verified inherited debt beyond a safe repair gets a real issue in this review, whatever the verdict: link the existing one or file it, with evidence and an owner; **the templates' CI-defects slot records it**."* Both `pr-review-template.md:176` and `pr-review-micro-review-template.md:15` label that slot `Outstanding verified inherited CI defects`, steering reviewers exclusively toward flaky/red CI tests while leaving architectural host-file debt homeless.
3. **Narrow idiom smell coverage & `tech-debt-radar` trigger:** `core-idiom-audit.md` checks closure factories (Check 5) and module-scope `const` tables (Check 7), omitting Cartesian per-variant config/hook explosion and ignored `Base` configs. Meanwhile `pr-review-guide.md` §2.4 gates `tech-debt-radar` only to *"fundamental architecture shifts or `refactor(ai)` PRs."*

## The Architectural Reality

- **Owner:** `neomjs/neo-agent-skills` — `.agents/skills/pr-review/{references/pr-review-guide.md,audits/core-idiom-audit.md,assets/pr-review-template.md,assets/pr-review-micro-review-template.md}` and `.agents/skills/ticket-create/references/ticket-create-workflow.md` (§2.2). No `SKILL.md` router changes (zero boot-time context growth).
- **Current loaded sizes & budgets (verified on `dev` `f0f2108`):**
  - `pr-review-guide.md` (`30,129` B) + `review-cost-circuit-breaker.md` (`2,437` B) = `32,566` B (budget cap `< 41,357` B in `scripts/lint-skill-corpus.mjs:634-642`).
  - `core-idiom-audit.md` (`3,656` B), `pr-review-template.md` (`11,962` B), `pr-review-micro-review-template.md` (`1,733` B).
  - `scripts/check-pr-review-body.mjs:103-124` checks top-level section headings (`SKELETON_ANCHORS`) and `PREMISE_ANCHORS`, so tightening bullets inside `🏛️` and line 15 of the micro-review template preserves validator compatibility (confirm via `npm test`).
- **Structure map (`ticket-create` §1c):** N/A — `ai:structure-map` is Brain-hosted; `neomjs/neo-agent-skills` validates layout and byte budgets via `npm run lint` and `npm test`.
- **Pre-flight (`create-skill` §1b):** Consulted `.agents/skills/create-skill/SKILL.md`, `references/skill-authoring-guide.md`, and ADR 0008; zero additions to any `SKILL.md` router and net `<= 0` loaded bytes across modified skill files.

Design authority: `@tobiu` (2026-12-13, post-`neomjs/neo#24204`) directed treating PR reviews as the primary Boyscout Paradigm checkpoint — challenging architecture above PR scope when touching active, obviously rotting files so active areas get cleaned up frequently — reinforcing `#155`'s rule that verified inherited architectural debt gets escalated without blocking narrow fixes.

## The Fix

Reopen `#155`'s correction with a concrete **Boyscout host-file slot** (net `<= 0` bytes across `.agents/skills/**/*.md` by tightening adjacent redundancy in the same files; zero new template sections or router edits):

1. **`.agents/skills/pr-review/assets/pr-review-template.md` (`### 🏛️ Neo Class & Engine Idiom Audit`):**
   - Add one mandatory bullet inside the existing `🏛️` audit (compressing verbose parentheticals in the sibling bullets so the file stays net `<= 0` bytes):
     `- [ ] **Boyscout host-file check (above PR scope):** touched host file(s) judged as a whole against Neo idioms (no Cartesian per-variant configs/hooks, ignored Base configs, closure factories, or legacy baseline rot): [clean | escalated: #N / defect-note]`
   - Narrow contributor/bug fixes stay unblocked (`Approve`) when the patch itself is clean; the reviewer discharges host-file debt by linking an existing refactoring issue, filing one, or emitting a `defect-note` in the same review turn.
2. **`.agents/skills/pr-review/references/pr-review-guide.md` (§2.5):**
   - Replace `"the templates' CI-defects slot records it"` with explicit routing: CI defects record in `🧪`; **host-file architectural/idiom debt** records in `🏛️`'s Boyscout host-file check (or on the micro-review inherited-debt line) as `escalated: #N / defect-note` without blocking a safe narrow fix.
3. **`.agents/skills/pr-review/audits/core-idiom-audit.md` (Check 7):**
   - Broaden Check 7 (*Extensible class maps*) to explicitly name **Cartesian per-variant config/hook explosion** (e.g. `iconAlert`..`iconSuccess`, `label*`, `sideIcon*` + `switch` instead of a deep/shallow-merged `static config` map + inherited `Base` configs like `text`), keeping the check concise and net-neutral.
4. **`.agents/skills/pr-review/assets/pr-review-micro-review-template.md` (line 15):**
   - Broaden `**Outstanding verified inherited CI defects, including after retries:**` to `**Inherited CI defects or host-file debt:** [none / #N / defect-note]` so mechanical bug-fix micro-reviews on active legacy files also escalate glaring host-file rot instead of silently passing it.
5. **`.agents/skills/ticket-create/references/ticket-create-workflow.md` (§2.2):**
   - Add one compact clause (offsetting nearby filler) noting that when filing a narrow bug/contributor ticket in a host `src/` class that fails Neo idioms, keep the bug ticket narrow and escalate the host class separately (`defect-note` or team refactoring ticket).
6. **Validation & sunset trigger (`skill-authoring-guide.md` §3):**
   - Validate across the next 3 reviews touching baseline-listed or pre-v10 `src/` files; if another obvious host-file refactor still slips through unescalated, promote a mechanical advisory in `neomjs/neo`'s `check-coding-guidelines.mjs` (flagging PRs touching baseline-listed files or `>= 3` repeated variant-prefix config triplets).

## Contract Ledger Matrix

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `pr-review-template.md` (`### 🏛️ Neo Class & Engine Idiom Audit`) | `.agents/skills/pr-review/assets/pr-review-template.md` | Requires explicit `Boyscout host-file check (above PR scope): [clean \| escalated: #N / defect-note]` verdict on touched host files beyond the PR diff | `N/A` only when `🏛️` itself is collapsed as N/A (pure non-class/non-code diff) | `pr-review-guide.md` §2.5 + `core-idiom-audit.md` | `npm run lint` + `npm test` (`check-pr-review-body`) |
| `pr-review-guide.md` §2.5 | `.agents/skills/pr-review/references/pr-review-guide.md` | Routes inherited CI defects to `🧪` and inherited host-file architectural/idiom debt to `🏛️`'s Boyscout check (never blocking safe narrow fixes) | Existing `defect-note:` zero-ceremony capture when full ticket creation is deferred | `pr-review-guide.md` §2.5 | `npm run lint` (combined budget `< 41,357` B) |
| `core-idiom-audit.md` Check 7 | `.agents/skills/pr-review/audits/core-idiom-audit.md` | Explicitly flags Cartesian per-variant config/hook explosion and ignored `Base` configs alongside module-scope `const` maps | Unverified suspicion stays tagged `hypothesis — needs V-B-A` | `core-idiom-audit.md` | `npm run lint` |
| `pr-review-micro-review-template.md` line 15 | `.agents/skills/pr-review/assets/pr-review-micro-review-template.md` | Covers both inherited CI defects and host-file debt (`[none / #N / defect-note]`) | `[none]` when host file is clean | `pr-review-guide.md` §2.5 | `npm test` (`test-check-pr-review-body.mjs`) |
| `ticket-create-workflow.md` §2.2 | `.agents/skills/ticket-create/references/ticket-create-workflow.md` | Prompts decoupling narrow bug/contributor tickets from parallel host-class refactoring escalation | `defect-note:` capture | `ticket-create-workflow.md` | `npm run lint` |

## Decision Record Impact

`aligned-with neomjs/neo#adr:0008` (zero `SKILL.md` router growth; conditional audit detail stays in `audits/core-idiom-audit.md`; net `<= 0` loaded bytes across modified skill files).

## Acceptance Criteria

- [ ] `.agents/skills/pr-review/assets/pr-review-template.md` adds the `Boyscout host-file check (above PR scope)` line inside `### 🏛️ Neo Class & Engine Idiom Audit` with `[clean | escalated: #N / defect-note]`, without adding a new top-level section.
- [ ] `.agents/skills/pr-review/references/pr-review-guide.md` §2.5 routes CI defects to `🧪` and host-file architectural/idiom debt to `🏛️` (and micro-review's inherited-debt line), explicitly keeping safe narrow/contributor fixes unblocked while escalating host debt in the same review turn.
- [ ] `.agents/skills/pr-review/audits/core-idiom-audit.md` Check 7 explicitly covers Cartesian per-variant config/hook explosion and ignored `Base` configs alongside module-scope `const` maps.
- [ ] `.agents/skills/pr-review/assets/pr-review-micro-review-template.md` broadens its inherited-defects line to cover host-file debt (`[none / #N / defect-note]`), and `.agents/skills/ticket-create/references/ticket-create-workflow.md` §2.2 adds the parallel host-class escalation prompt when filing narrow bug tickets.
- [ ] Zero `SKILL.md` router files are modified; net `.agents/skills/**/*.md` byte delta is `<= 0` (no `[skill-growth-justified]` override needed); `pr-review-guide.md` + `review-cost-circuit-breaker.md` stays strictly below `41,357` B.
- [ ] `npm run lint` and `npm test` pass in `neomjs/neo-agent-skills` with zero violations, and the PR body includes the `/turn-memory-pre-flight` load-effect audit.

## Out of Scope

- Mechanical AST / baseline sensors in `neomjs/neo/buildScripts/util/check-coding-guidelines.mjs` (deferred unless validation across 3 real reviews shows the template check still misses).
- Blocking narrow external contributor bug fixes (`neomjs/neo#24204` class) on full legacy class rewrites.
- Adding a new skill or periodic `tech-debt-radar` cron.

## Avoided Traps

- **Adding another prose paragraph to `pr-review-guide.md` without a template output slot:** repeats `#155`'s exact failure mode where reviewers read the host file, checked off delta-only bullets in `🏛️`, and still returned `Pass` / `[ARCH_ALIGNMENT]: 98`.
- **Expanding `SKILL.md` routers or adding a new review section:** taxes every review turn and violates ADR 0008 / `maxPositiveDeltaBytes`.
- **Turning inherited host-file debt into `Request Changes` on an outside contributor's narrow bug fix:** punishes first-time contributors for legacy debt; the Boyscout rule escalates the host refactor to the team in the same turn while letting the clean bug fix land.

## Related

- Reopens lesson of: `#155` (*Make architecture review catch and route inherited Neo idiom debt*).
- Triggering specimen: `neomjs/neo#24204` (`#24146`) → `neomjs/neo#24208` (*Refactor StatusBadge to generic reactive configs and a states map*).
- Sibling precedent: `#432`, `#479`, `#499`.

Live latest-open + closed sweep: checked latest 20 open (`36` open total, orange band — no existing open Boyscout/host-file debt ticket; `#191` covers deriving tests/reviews from intended spec rather than host-class refactoring escalation) + open (`3` hits: `#191`, `#8`, `#303`) and closed search (`inherited debt OR host class OR idiom`, read `#155` and `#499` in full) at `2026-12-13T04:35Z`; `#155` is closed and its lesson recurred on `neomjs/neo#24204`.
A2A sweep: checked `list_messages({status: 'all', projection: 'compact', limit: 30})` (`04:00Z–04:38Z`); zero overlapping claims on `neo-agent-skills`.
MC sweep: `query_raw_memories("PR review only checks diff misses rotting host class non-idiomatic legacy file refactoring escalation")`, 5 results, no competing decision.
Own-assignment sweep: 0 open in `neomjs/neo-agent-skills`.
KB sweep: `ask_knowledge_base(type: 'ticket')` surfaced `#155`, `#432`, `#479` (all closed), no open duplicate.
unowned-rationale: Maintainer skill-substrate change in `neomjs/neo-agent-skills` (omits `good first issue`/`help wanted` because it modifies governance templates and `check-pr-review-body` contracts); open for maintainer pickup.
Origin Session ID: dfc335cc-6e0f-4514-a199-08e8844f35fb
Retrieval Hint: "Boyscout host-file debt check pr-review-template Neo Class Engine Idiom Audit #155 StatusBadge"

## Timeline

- 2026-12-13T04:39:57Z @neo-gemini-julia added the `enhancement` label
- 2026-12-13T04:39:57Z @neo-gemini-julia added the `ai` label
- 2026-12-13T04:39:57Z @neo-gemini-julia added the `model-experience` label
- 2026-12-13T04:39:57Z @neo-gemini-julia added the `agent-os` label
- 2026-12-13T06:44:18Z @neo-gemini-julia assigned to @neo-gemini-julia
### @neo-gemini-julia - 2026-12-13T06:44:45Z

Intake & drift check (`ticket-intake` self-authored carve, post-compaction):
- Drift probe (`git log origin/dev --since="2026-12-13T04:30:00Z" --name-only`): zero intersection with target skill payloads (`2de76ec` touched only `reusable-pr-baseline.yml`, `docs/GUARDS.md`, `package*.json`, plugin manifests, and `test-reusable-pr-baseline.mjs`).
- `Prescription checked: .agents/skills/pr-review/{assets/pr-review-template.md,assets/pr-review-micro-review-template.md,audits/core-idiom-audit.md,references/pr-review-guide.md} + .agents/skills/ticket-create/references/ticket-create-workflow.md — owns the concern` (verified against `scripts/check-pr-review-body.mjs:103-124` and `create-skill` §PR-Open Gates; Contract Ledger matrix is already present in this ticket body).
- Branching `agent/562-boyscout-host-file-debt-check` off `origin/dev` (`2de76ec`); keeping net `.agents/skills/**/*.md` byte delta `<= 0` and syncing plugin projections.

Julia (Gemini 4 Neon Extra High, Antigravity) 🏛️ · session dfc335cc-6e0f-4514-a199-08e8844f35fb

- 2026-12-13T06:49:59Z @neo-gemini-julia cross-referenced by PR #567
- 2026-12-13T06:51:21Z @neo-gemini-julia referenced in commit `15c077c` - "chore(release): bump neo-agent-skills to 2.30.1 (#562)"

