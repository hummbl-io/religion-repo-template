# Contributing to {{REPO_NAME}}

**Tradition scope:** {{TRADITION}}

Read this before submitting a pull request.

## The one thing that matters most

This is a documentation repo about {{TRADITION}}. Its value is that its claims can
be checked. A well-organized claim without a source is worth less than no claim at
all, because it looks authoritative.

**Every factual claim needs a provenance row.** Dates, council decisions,
doctrinal definitions, attributions, and quotations all count as claims.

| Field | What goes in it |
|-------|-----------------|
| `claim` | The sentence as it appears in the repo |
| `source` | Primary-source URL or file path |
| `source_quote` | Verbatim text from the source — a quotation, not a paraphrase |
| `verified_date` | `YYYY-MM-DD` a reviewer last confirmed the source resolves and the quote matches |

A claim missing any field is not citable. Either complete the row or move the
material into a section explicitly marked as conjecture.

## Sourcing rules

- **Primary first.** Cite the council, the document, the edition, the critical
  text. If a secondary source quotes a reachable primary, cite the primary.
- **Name scripture translations.** Translation choice is doctrinally significant
  and not interchangeable. Give translation, tradition, and date.
- **Hagiography is a genre with its own rules.** A saint's *vita* or *passio* is a
  primary source about the cult of that saint. It is not automatically evidence for
  the events it narrates. Say which you mean.
- **Hagiographic dates are not consensus.** Where modern scholarship disagrees
  about a date, give the disagreement rather than picking the convenient figure.

## Tradition-respect rules

- **Do not describe one tradition as a subset of another.** Roman Catholic,
  Eastern Catholic, Eastern Orthodox, and Oriental Orthodox are distinct bodies.
- **Eastern Catholic is not the Latin Church.** All 23 Eastern Catholic Churches
  are in full communion with Rome and none of them is the Latin Church. If this
  repo is scoped to the Latin Church, say so and keep it there.
- **Oriental Orthodox is not Eastern Orthodox.** They separated after Chalcedon
  (451) and are not in communion with each other either.
- **Do not editorialise about other traditions.** Describe what a tradition holds,
  not whether it is wrong. If a question is contested, mark it contested.

## What needs operator review before merge

- Any change to the stated `{{TRADITION}}` scope.
- Any new section making doctrinal claims.
- Anything touching personal data.
- Any license change.

## Privacy and redaction

Parish registers, homilies, and pastoral notes contain personal data about people
who did not consent to publication.

- Do not add names, family relationships, health information, or identifying detail
  about real people.
- Homilies preached to an identifiable congregation: strip anything that identifies
  a person or family before committing.
- `parish-records` repos default to **local-only with no remote**. Publishing one
  is an operator decision, not a contributor decision.

## Commit conventions

- Conventional Commits, signed: `docs: add provenance row for X`,
  `fix: correct council date for Y`.
- No AI or vendor attribution in authorship or trailers.
- Branch naming: `type/agent/short-desc`.
- Never push directly to `main`.

## Entry and section format

Reference entries:

```
- [name](url) - One-line description. {{YEAR}}
```

Provenance rows: the table format in the README's Provenance section. Keep
`verified_date` honest — if you did not re-check the source this session, do not
update the date.

## Reviewer independence

The author of a claim cannot be the one who verified its source. Note the reviewer's
identity and the verification date in the row.
