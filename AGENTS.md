# AGENTS.md — {{REPO_NAME}}

## Project

**{{REPO_NAME}}** — {{DESCRIPTION}}

**Tradition scope:** {{TRADITION}}

## Scope

- In scope: documentation, sourced reference material, and notes for {{REPO_NAME}}.
- Out of scope: private personal data (parish registers, pastoral notes, named
  parishioners), claims without sources, describing one tradition as a subset of
  another, and direct pushes to `main`.

## Governance & Behavioral DNA

This repository adheres to the HUMMBL Agent Fleet governance standards:

- Canonical agent contracts and governance rules derive from `.agents`.
- Agents operating in this repository must follow the Crab Protocol and Bus
  Protocol where applicable.
- No runtime data or credentials in git: keep history, caches, and auth tokens out
  of version control.
- Conventional Commits required for all commits (`feat:`, `fix:`, `chore:`,
  `docs:`, etc.).
- Work must be performed on dedicated branches; direct pushes to `main` without
  review are prohibited.

## Conventions

- Branch naming: `type/agent/short-desc` (e.g., `docs/agent/source-rows`).
- Commits are signed; no AI or vendor attribution in authorship or trailers.
- `.gitattributes` is required — it normalizes text files to LF.

## Content rules (this repo)

These are the rules that make a faith repo trustworthy. They are not stylistic.

1. **Source every factual claim.** Dates, council decisions, doctrinal
   definitions, attributions, and quotations are claims. Each carries a provenance
   row — `claim` / `source` / `source_quote` / `verified_date` — in the README
   provenance table. An unsourced claim is unreviewed, not "probably right".

2. **Prefer the primary source.** Cite the council, the document, the edition, or
   the critical text. A secondary analysis is context, never a substitute for a
   primary source that resolves.

3. **Do not flatten traditions.** Roman Catholic, Eastern Catholic, Eastern
   Orthodox, and Oriental Orthodox are four distinct bodies with distinct
   communions, liturgies, and doctrinal commitments. "Catholic" is not a synonym
   for "Christian". When this repo is scoped to {{TRADITION}}, keep it there.

4. **Mark disputed as disputed.** Doctrinal and historical questions that are
   genuinely contested get marked as contested. Do not resolve a live dispute by
   omission.

5. **Personal data stays local.** Names, family relationships, health information,
   and anything identifying a specific person or family do not enter a published
   repo — including in homilies and parish records. The default for any
   `parish-records` repo is local-only, with no remote.

6. **License deliberately.** CC0 is a public-domain dedication. It is wrong for
   original devotional writing, prayer text, and personal reflections. Choose per
   repo and state the choice.

7. **Reviewer is not the author.** An agent or person who wrote a claim cannot be
   the one who verified its source. Record who reviewed and when.

## Pre-PR checklist

- [ ] `git fetch origin && git rebase origin/main`; verify merge-base
- [ ] No unsubstituted `{{...}}` placeholders (`grep -r "{{" .`)
- [ ] Every new factual claim has a provenance row
- [ ] No personal data introduced
- [ ] Pre-push CI and local checks pass
