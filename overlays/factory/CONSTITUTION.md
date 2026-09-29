# CONSTITUTION — {{REPO_NAME}}

<!--
Factory-profile overlay from religion-repo-template.
Repo constitutions may be stricter than the standard, never weaker.
Delete this banner once localized.
-->

**Repository:** `{{REPO_NAME}}`
**Tradition scope:** {{TRADITION}}
**Steward:** see `hummbl.repo.yaml` → `authority.steward`

---

## Purpose

{{DESCRIPTION}}

This repository is documentation about {{TRADITION}}. Its correctness condition is
that its claims can be independently checked against sources.

## Non-purpose

- Not an authoritative source for {{TRADITION}}. It is a personal working
  reference, not magisterial, conciliar, or official text.
- Not pastoral advice, and not a substitute for a priest, pastor, or qualified
  teacher.
- Not a vehicle for presenting one tradition as a subset of another.

---

## Article I — Sourcing

1. Every factual claim carries a provenance row: `claim`, `source`,
   `source_quote`, `verified_date`.
2. A claim missing any field is uncitable and must be presented as conjecture or
   removed.
3. Primary sources are preferred. A secondary source is context, never a
   substitute for a primary that resolves.
4. `verified_date` is the date a **reviewer other than the author** last confirmed
   the source resolves and the quote matches.

## Article II — Tradition integrity

1. Roman Catholic, Eastern Catholic, Eastern Orthodox, and Oriental Orthodox are
   distinct bodies. No repo in this series may describe one as a subset of
   another.
2. The stated `{{TRADITION}}` scope is binding on every file in the repository.
   Widening it requires an operator decision recorded in `docs/admission.md`.
3. Disputed questions are marked disputed. Silence is not resolution.

## Article III — Personal data

1. Names, family relationships, health information, and identifying detail about
   real people do not enter this repository.
2. `parish-records`-type repositories default to local-only with no remote.
3. Publishing redacted records is an operator decision, documented, with the
   redaction pass recorded.

## Article IV — Process

1. Conventional Commits, signed, no AI or vendor attribution in authorship or
   trailers.
2. Branch naming `type/agent/short-desc`. No direct pushes to `main`.
3. The author of a claim cannot be the verifier of that claim.
4. Changes to Article I scope, license, or personal-data handling require operator
   review before merge.

## Article V — Licensing

A license is declared explicitly and deliberately. CC0-1.0 must not be applied to
original devotional writing, prayer text, or personal reflections.

---

## Enforcement

This constitution is enforced by review, not by automation. A PR that violates an
article is `changes`, not `approve-with-comments`, until the violation is fixed or
the operator waives the article by name in the PR thread.
