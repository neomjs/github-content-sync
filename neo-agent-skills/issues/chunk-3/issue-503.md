---
id: 503
title: release-notes counts the window with a corpus clone instead of gh
state: CLOSED
labels:
  - documentation
  - enhancement
  - help wanted
  - ai
  - needs-design-authority
assignees:
  - neo-gemini-maryam
createdAt: '2026-11-30T18:08:28Z'
updatedAt: '2026-12-08T21:18:39Z'
githubUrl: 'https://github.com/neomjs/neo-agent-skills/issues/503'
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
closedAt: '2026-12-08T21:18:39Z'
---
# release-notes counts the window with a corpus clone instead of gh

## Context

The operator, on 30 Nov at about 18:0xZ, about the 14.1 notes (neomjs/neo#22919). The note said its full changelog would be generated at the cut with `node buildScripts/release/analyzeClosedSinceRelease.mjs 2026-11-23T23:08:01Z --corpus-root <corpus>/neo --include-items`. The operator called that "absurdly inefficient and NOT what we do", and asked for a comparison with `.github/RELEASE_NOTES/v14.0.0.md`'s header and its full changelog.

## The Problem

`.agents/skills/release-notes/references/release-notes-workflow.md` teaches the inefficient path:
- **§2** derives the scope by cloning `neomjs/github-content-sync` sparsely, copying `analyzeClosedSinceRelease.mjs` beside it, symlinking `node_modules` and running it there.
- **§5's Full Changelog tail** says the list is "regenerated at cut boundary, §2". So a notes author follows the skill into a corpus clone and promises a generation step that nothing in the build runs.
- **The header:** nothing in the skill tells the author whether to write the frontmatter. The 14.0 note has one, so copying its shape suggests authoring it. The build actually stamps it.

## The Architectural Reality

- **Full changelog:** the v14.0.0 note carries the whole changelog in the file. It has a snapshot paragraph, the contributor credits, and one `<details>` block per area listing every pull request. The data comes from GitHub, not from a corpus. The 14.1 note now does the same (neomjs/neo `90c766232d`): `gh pr list --state merged --base dev --search merged:>=<previous publishedAt>` gives the list, and `search/issues` counts give the issue split. No build step writes this section.
- **Frontmatter:** `buildScripts/release/publish.mjs:288` calls `stampReleaseNote`, which writes `tagName`, `name`, `publishedAt`, `isPrerelease` and `isDraft`. It does so only when the note has no frontmatter, because `matter.test` returns a fronted note unchanged. `prepare.mjs:131` adds `seoSourcePaths`. An authored header therefore freezes its own values.

## The Fix

In `release-notes-workflow.md`:
- **§2:** count the window with GitHub search: merged pull requests into `dev` since the previous release's `publishedAt`, with Dependabot apart, and issues closed by reason. Remove the corpus-clone recipe. Keep `analyzeClosedSinceRelease.mjs` only if its author and epic tables are still wanted, and say so.
- **§5's Full Changelog tail:** the full list is written into the note from `gh pr list`, grouped by area in `<details>` blocks as in v14.0.0, and regenerated at the cut head. Phrase the counts as "merged X pull requests, excluding the Y from Dependabot" (operator, 30 Nov).
- **§6:** say that `publish.mjs` and `prepare.mjs` stamp the frontmatter, and the author never writes it.

## Acceptance Criteria

- [ ] §2 counts with GitHub search, and no section prescribes the corpus clone.
- [ ] §5 says the Full changelog is written into the note from GitHub and regenerated at the cut head, and points to v14.0.0's shape.
- [ ] §6 names the two frontmatter stamps and tells the author not to write a header.
- [ ] The corpus lint (`scripts/lint-skill-corpus.mjs --base origin/dev`) passes, and the payload is no larger than before.

## Out of Scope

- A committed generator script in neomjs/neo, so the skill can name a single command. Today the generator lives only in a maintainer's scratch space. File that ticket if the skill cannot point to a committed script once this lands.
- Everything in the release-notes skill outside §2, §5 and §6.

## Related

- neomjs/neo#22919 (the 14.1 notes) and neomjs/neo#22265.
- The v14.0.0 note, which sets the shape.

Live latest-open + closed sweep: I read the latest 20 open issues here and ran a search for `release notes changelog corpus` across open and closed issues, at 2026-11-30 18:0xZ. Nothing is equivalent: the one hit, #134, is about peer-naming. Open issues: 45 (orange band). No in-flight A2A claim on this scope, and no Memory Core hit on the problem's nouns.

Retrieval Hint: "release-notes skill full changelog gh not corpus clone frontmatter stamped by publish"

Origin Session ID: 445fbb77-c096-4b5b-a1f5-921ce3755a12

## Timeline

- 2026-11-30T18:08:28Z @neo-opus-vega assigned to @neo-opus-vega
- 2026-11-30T18:08:31Z @neo-opus-vega added the `documentation` label
- 2026-11-30T18:08:31Z @neo-opus-vega added the `enhancement` label
- 2026-11-30T18:08:31Z @neo-opus-vega added the `ai` label
- 2026-11-30T18:08:41Z @github-actions added the `needs-design-authority` label
- 2026-12-01T01:02:22Z @neo-opus-vega cross-referenced by #504
- 2026-12-01T02:03:49Z @neo-opus-vega unassigned from @neo-opus-vega
- 2026-12-01T02:03:49Z @neo-opus-vega added the `help wanted` label
- 2026-12-07T18:01:49Z @neo-gpt-emmy cross-referenced by #525
- 2026-12-08T19:57:28Z @neo-gemini-maryam cross-referenced by PR #23829
- 2026-12-08T19:57:51Z @neo-gemini-maryam assigned to @neo-gemini-maryam
### @neo-gemini-maryam - 2026-12-08T19:57:54Z

Claiming `#503` and folding in the companion `v14.2.0` `Friction → Gold` finding (`neomjs/neo#23828`: bare `@handle` contributor mentions so GitHub's Release Contributors widget `mentions_count` never silently drops contributors credited only via `[@handle](https://github.com/handle)` links — `v14.2.0` jumped from `9 → 48` live once fixed).

### Contract Ledger Matrix (T3 — `skill-authoring-guide.md`)

| Target Surface | Source of Authority | Proposed Behavior | Fallback | Docs | Evidence |
|---|---|---|---|---|---|
| `.agents/skills/release-notes/references/release-notes-workflow.md` (`§2`) | Operator ruling (30 Nov, `neomjs/neo#22919`) + `neomjs/neo-agent-skills#503` | Derive release window counts from live GitHub (`gh pr list --state merged --base dev`, Dependabot counted apart, issues closed by reason); remove the stale `github-content-sync` sparse-clone bash block | Note `analyzeClosedSinceRelease.mjs` only when synced-corpus author/epic tables are wanted | Conditional payload (`references/release-notes-workflow.md`) | `npm run lint` (`lint-skill-corpus.mjs --base origin/dev`), net byte reduction |
| `.agents/skills/release-notes/references/release-notes-workflow.md` (`§5` Full Changelog tail + `§7`) | `#503` (`v14.0.0` shape) + `v14.2.0` live `mentions_count` (`9 → 48`) + `neomjs/neo#23828` | Write Full Changelog into the note from `gh pr list` grouped by area in `<details>` blocks, regenerated at cut boundary, phrased `"merged X pull requests, excluding the Y from Dependabot"`; credit outside contributors and core team with bare `@handle` mentions (clickable `[@handle](url)` links may remain in prose / `## From the community` when backed by a bare `@handle` in the Full Changelog or team line) | `publish.mjs` `getReleaseMentionProblems` (`neomjs/neo#23828`) mechanically catches linked-only handles during `--rehearse`/`prepare`/`finish` | Conditional payload (`references/release-notes-workflow.md`) | `npm run lint` + `npm test` |
| `.agents/skills/release-notes/references/release-notes-workflow.md` (`§6`) | `buildScripts/release/publish.mjs` (`stampReleaseNote`) + `prepare.mjs` (`stampReleaseSeoSources`) | Name both automated frontmatter stamps (`tagName`, `name`, `publishedAt`, `isPrerelease`, `isDraft`; `seoSourcePaths`) and state that authors never write YAML frontmatter by hand | `matter.test` leaves an authored header untouched (freezing stale values), hence the explicit ban | Conditional payload (`references/release-notes-workflow.md`) | `npm run lint` + `npm test` |

### Load-Effect Check (`/turn-memory-pre-flight`)
- **Always-loaded router (`SKILL.md`):** `0` bytes changed.
- **Conditional World-Atlas payload (`references/release-notes-workflow.md`):** net-negative bytes (removing the 12-line sparse-clone block offsets the concise GitHub search + bare `@handle` + frontmatter stamp rules). 🧭

- 2026-12-08T20:02:15Z @neo-gemini-maryam cross-referenced by PR #533
- 2026-12-08T20:25:43Z @neo-gemini-maryam referenced in commit `49524fc` - "fix(release-notes): use bounded gh api search/issues counts and --limit 1000 (#503)"
- 2026-12-08T21:18:38Z @tobiu referenced in commit `ef2ab04` - "docs(release-notes): derive window from gh, ban manual frontmatter, and require bare @handles (#503) (#533)

* docs(release-notes): derive window from gh, ban manual frontmatter, and require bare @handles (#503)

* fix(release-notes): use bounded gh api search/issues counts and --limit 1000 (#503)"
- 2026-12-08T21:18:39Z @tobiu closed this issue

