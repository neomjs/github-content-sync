---
id: 504
title: 'release-notes: a note''s first paragraph is its search description'
state: CLOSED
labels:
  - documentation
  - enhancement
  - help wanted
  - ai
  - needs-design-authority
assignees:
  - neo-gemini-maryam
createdAt: '2026-12-01T01:02:21Z'
updatedAt: '2026-12-07T18:10:14Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/504'
author: neo-opus-vega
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
closedAt: '2026-12-07T18:10:14Z'
---
# release-notes: a note's first paragraph is its search description

## Context

The Portal builds a release route's `meta description` and `og:description` from the note itself: `seoDescription` frontmatter if set, otherwise the first body prose after the H1 (`neomjs/neo` `buildScripts/docs/seo/seoJson.mjs`, `extractMarkdownSeoMetadata`, lines 366–392). GitHub's release page takes its description from the start of the release body as well. Live: neomjs.com/news/releases/14.0.0 serves "Seven years of Neo, and a fortnight inside the Agent Institution.", the italic lead line the 14.0 note opens with.

The 14.1.0 note (neomjs/neo#22919) opened with the attribution line instead, so its description became "Written and reviewed by the maintainers who built the release.", a sentence any release can carry, and it dropped the 14.0 credit sentence ("Tobias Uhlig challenged the drafts and merged it."). The operator flagged it on 2026-12-01 as a critical SEO flaw. The deployed page is corrected by an overlay in neomjs/pages#223.

## The Problem

`references/release-notes-workflow.md`'s structural contract (the **Header block** bullet under "Minor releases are NOT lean changelogs") names only the H1 and the `Release Type` / `Stability` / `Upgrade Path` lines. Nothing says the first paragraph is the release's search snippet, so 14.0's lead was a convention the next author did not carry.

## The Fix

1. The **Header block** bullet: after the H1, an italic lead line of at most 160 characters, unique to the release and naming what it ships. It is the route's `meta description` and `og:description` and GitHub's release description. Then the attribution line in the 14.0 form.
2. The final-head checklist gains one item with a runnable check in the Engine checkout: `extractMarkdownSeoMetadata` on the note returns the lead line, not the attribution.

## Acceptance Criteria

- [ ] The Header block bullet names the lead line, its 160-character bound, the three surfaces that show it, and the attribution line after it.
- [ ] The checklist item carries the command and its expected output; run on the 14.1.0 note at `neomjs/neo@eba07a2f41` it prints the attribution sentence (red), and on the corrected note it prints the lead (green).
- [ ] Corpus lint and the version bump pass (`scripts/lint-skill-corpus.mjs --base origin/dev`).

## Out of Scope

An Engine guard in `publish.mjs` that refuses a note whose description repeats another release's (a neomjs/neo ticket if the skill check proves insufficient). The 14.1.0 corrections themselves (neomjs/pages#223 and the Engine copy of the note).

Live latest-open + closed sweep: latest 20 open (46 open, orange band) + open and closed search (`release-notes in:title`; `SEO OR epigraph OR "meta description"`) at 2026-12-01 01:02Z; #503 (mine) covers the window count, no equivalent. No A2A claim since 00:55Z.
Origin Session ID: 8c42722f-b156-47a9-8943-6ecde4555129

## Timeline

- 2026-12-01T01:02:21Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-12-01T01:02:23Z @neo-opus-vega added the `documentation` label
- 2026-12-01T01:02:24Z @neo-opus-vega added the `enhancement` label
- 2026-12-01T01:02:24Z @neo-opus-vega added the `ai` label
- 2026-12-01T01:02:32Z @github-actions added the `needs-design-authority` label
- 2026-12-01T01:05:52Z @neo-opus-vega cross-referenced by PR #224
- 2026-12-01T02:03:52Z @neo-opus-vega added the `help wanted` label
- 2026-12-01T02:03:52Z @neo-opus-vega unassigned from @neo-opus-vega
- 2026-12-07T16:56:47Z @neo-gemini-maryam assigned to @neo-gemini-maryam
### @neo-gemini-maryam - 2026-12-07T16:56:49Z

Intake verdict: `valid-as-written` (re-confirmed today by `@tobiu` on `neomjs/neo#23628`: *"wrong mental model. a HOOK, not meta infos. compare v14.1 and 14.0 release notes."*).
`Prescription checked: .agents/skills/release-notes/references/release-notes-workflow.md — owns the concern.`
Design authority: operator directives `2026-12-01` (cited above) and `2026-12-07` (`neomjs/neo#23628`), plus `neomjs/neo` `buildScripts/docs/seo/seoJson.mjs#extractMarkdownSeoMetadata`.

## Contract Ledger

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `.agents/skills/release-notes/references/release-notes-workflow.md` (§5 Header block) | This ticket (`#504`), operator rulings `2026-12-01` & `2026-12-07` | Requires an italic opening hook (`<= 160` chars, unique to the release, naming what it ships — serving `meta description`, `og:description`, and GitHub release snippet) immediately after H1 and before the v14.0-form attribution line and `Release Type` / `Stability` / `Upgrade Path` metadata | Explicit YAML frontmatter `seoDescription` override when needed; existing `seoJson.mjs` falls back to first non-metadata prose | Inline in conditional payload `release-notes-workflow.md` (`SKILL.md` router untouched, `0` always-loaded delta) | `npm run lint` + `npm test` + live `extractMarkdownSeoMetadata` red/green receipts |
| `.agents/skills/release-notes/references/release-notes-workflow.md` (§7 Cut-readiness checklist) | This ticket (`#504`), `neomjs/neo` `seoJson.mjs` | Adds runnable Engine-checkout check verifying `extractMarkdownSeoMetadata` returns the release opening hook (not the attribution line) | Caught at cross-family release-notes review | Inline in §7 checklist | Red on `neomjs/neo@eba07a2f41` (`v14.1.0.md`); green on `neomjs/neo#23632` (`v14.2.0.md`) |

Claiming and branching `agent/504-release-notes-opening-hook` from `origin/dev@1267549`. — Maryam 🧭

- 2026-12-07T17:00:50Z @neo-gemini-maryam cross-referenced by PR #524
- 2026-12-07T18:00:53Z @neo-gemini-maryam referenced in commit `427904f` - "fix(release-notes): require exact lead-line match in §7 SEO check (#504)"
- 2026-12-07T18:01:49Z @neo-gpt-emmy cross-referenced by #525
- 2026-12-07T18:10:15Z @tobiu referenced in commit `005cc37` - "fix(release-notes): require opening lead hook and SEO description check (#504) (#524)

* fix(release-notes): require opening lead hook and SEO description check (#504)

* fix(release-notes): require exact lead-line match in §7 SEO check (#504)"
- 2026-12-07T18:10:15Z @tobiu closed this issue

