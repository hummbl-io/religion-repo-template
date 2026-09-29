# religion-repo-template

Conventions and scaffolding for the HUMMBL faith / religion series. Copy this tree,
substitute placeholders, write — done.

Two profiles ship in this repo:

- **light** (default) — the files at the top level. Documentation-only faith repo.
- **factory** (opt-in) — `overlays/factory/`. Adds the admission/constitution/receipt
  stack so the repo passes `hummbl-repo-factory`'s `validate_repository.py`.

---

## Series members

| Repo | Tradition / scope | Profile | Status |
|------|-------------------|---------|--------|
| `catholic` | Roman Catholic (Latin Church) | light | Local scaffold |
| `orthodox` | Eastern Orthodox | light | Not started |
| `bible-study` | Cross-tradition scripture study | light | Not started |
| `theology` | Systematic / moral theology | light | Not started |
| `homilies` | Preaching archive | light | Not started |
| `saints` | Hagiography | light | Not started |
| `parish-records` | Parish history and registers | light | Not started |

Archetype definitions: `ARCHETYPES.md`.

---

## How to scaffold a new faith repo

1. Copy this directory to `PROJECTS/<name>` (excluding `.git/`).
2. Rename `skeleton-README.md` → `README.md`.
3. Substitute placeholders (table below).
4. Apply the archetype section from `ARCHETYPES.md`.
5. Optionally copy `overlays/factory/*` into the repo root (factory profile).
6. `git init -b main && git add -A && git commit -m "feat: initial <name> scaffold"`

### Placeholders

| Placeholder | Meaning | Example |
|-------------|---------|---------|
| `{{REPO_NAME}}` | Repo slug | `catholic` |
| `{{TITLE}}` | Display name | `Catholic` |
| `{{TAGLINE}}` | One-line pitch | *Latin Church tradition, documented with sources* |
| `{{DESCRIPTION}}` | Scope sentence | `Notes, sources, and reference material on the Roman Catholic Church.` |
| `{{TRADITION}}` | Tradition scope | `Roman Catholic (Latin Church)` |
| `{{YEAR}}` | Copyright year | `2026` |

`REPO_NAME` appears in `AGENTS.md` and `SECURITY.md`; `TITLE`/`TAGLINE`/`DESCRIPTION`
appear in `skeleton-README.md` and `CONTRIBUTING.md`; `TRADITION` appears in
`AGENTS.md` and `CONTRIBUTING.md`.

---

## Profiles

### light (default)

| File | Purpose |
|------|---------|
| `README.md` | Series conventions and this file |
| `skeleton-README.md` | Per-repo README skeleton, including the provenance table. Rename to `README.md`. |
| `ARCHETYPES.md` | Per-archetype structure and required sections |
| `AGENTS.md` | Fleet governance boilerplate + tradition-respecting and sourcing rules |
| `CONTRIBUTING.md` | Source-provenance requirements, inclusion criteria |
| `SECURITY.md` | Private advisory reporting flow |
| `CODE_OF_CONDUCT.md` | Contributor Covenant 2.1 (verbatim, no placeholders) |
| `LICENSE` | Apache-2.0 short-form notice (fleet convention) |
| `.gitattributes` | Canonical LF normalization (never normalize binaries) |
| `.gitignore` | Keys, env, and fleet-internal exclusions |

### factory (opt-in) — INCOMPLETE

> **Status: does not pass `validate_repository.py` today.** 2 of the 5 files
> `validate_repository.py` requires are present. `docs/admission.md` was
> deliberately not written (operator declined this session);
> `docs/consolidation-plan.md` and `_receipts/bootstrap.jsonl` are not yet
> written. Do not apply this profile expecting a passing repo — it will fail
> validation until the remaining files exist.

`overlays/factory/` is intended to add what `validate_repository.py` requires and
the light profile omits:

| File | Purpose | Present |
|------|---------|---------|
| `CONSTITUTION.md` | Repo constitution — may be stricter than the standard, never weaker | yes |
| `hummbl.repo.yaml` | Repo manifest (`hummbl-repo-manifest@0.1`) | yes |
| `docs/admission.md` | Admission record | **no** |
| `docs/consolidation-plan.md` | Consolidation path declaration | **no** |
| `_receipts/bootstrap.jsonl` | Bootstrap receipt | **no** |

Apply by copying the contents of `overlays/factory/` into the repo root, then
substituting `{{REPO_NAME}}`, `{{DESCRIPTION}}`, `{{TRADITION}}`, and `{{YEAR}}`.

Also unverified: whether the stock manifest schema permits omitting `doctrine`,
`krineia`, `changelog`, and `codeowners` from the `docs` block. `hummbl-repo-manifest.schema.json`
was not reachable this session. Check it before applying.

---

## Two rules that are not optional

**1. Source every factual claim.** Dates, council decisions, doctrinal definitions,
attributions, and quotations are claims. Each carries a provenance row
(`claim` / `source` / `source_quote` / `verified_date`) in the README provenance
table or the relevant note. An unsourced claim is not "probably right" — it is
unreviewed. See `CONTRIBUTING.md`.

**2. Do not flatten traditions.** "Catholic" and "Christian" are not synonyms, and
neither is a superset of the other. Roman Catholic, Eastern Catholic, Eastern
Orthodox, and Oriental Orthodox are four distinct things with distinct
communions, liturgies, and doctrinal commitments. When a repo is scoped to one,
say so in `{{TRADITION}}` and keep it there.

---

## Conventions (all series repos)

- **Commits**: Conventional Commits, signed, no AI/vendor attribution in authorship
  or trailers.
- **Branches**: `type/agent/short-desc`; never push directly to `main`.
- **Default branch**: `main`.
- **License**: Apache-2.0 short-form notice by default. Use CC0-1.0 for
  reference-only tables and calendars with no original prose. Do **not** use CC0
  for original devotional writing, prayer text, or personal reflections — a public
  domain dedication is usually not what the author intends. Choose deliberately
  and record the choice in the README license section.
- **Citations**: link the primary source, not an aggregator. Patristic and
  magisterial texts link a stable edition or a reputable critical text.
- **Privacy**: parish records, homilies naming parishioners, and pastoral notes
  are personal data. See the redaction rule in `CONTRIBUTING.md`.

---

## Pre-publish checklist

1. [ ] Placeholders substituted; no `{{...}}` remains — `grep -r "{{" .`
2. [ ] `{{TRADITION}}` filled and consistent with every section's actual scope
3. [ ] Provenance table present; every factual claim has a row
4. [ ] Personal data redacted from any parish/pastoral content
5. [ ] License chosen deliberately and stated in the README
6. [ ] Operator review of theological and historical accuracy
7. [ ] Remote creation is a **separate** decision — stage private first
