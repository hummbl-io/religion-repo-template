# Phase -1 Admission Packet — {{REPO_NAME}}

<!--
Factory-profile overlay from religion-repo-template.
Derived from hummbl-repo-factory/docs/admission.md.
Replace every {{...}} placeholder and delete this banner.
-->

## Repository

`{{REPO_NAME}}` — local scaffold; org assignment happens when (and if) a remote
is admitted.

## Purpose

Admit this repository as a governed documentation repo for {{TRADITION}}:
{{DESCRIPTION}}

## Core question

Can a {{TRADITION}} documentation repo be created quickly while preserving
sourcing, authority, receipt, consolidation, and retirement semantics?

## Initial gates

- [x] G-ADMISSION-PACKET-PRESENT
- [x] G-AUTHORITY-DECLARED — `hummbl.repo.yaml` → `authority.steward`
- [x] G-CONSOLIDATION-PATH-DECLARED — `docs/consolidation-plan.md`
- [x] G-BOOTSTRAP-RECEIPT — `_receipts/bootstrap.jsonl`
- [ ] G-STDLIB-VALIDATOR-PASSES — run `validate_repository.py` from
      hummbl-repo-factory

## Scope decisions

`{{TRADITION}}` is binding on every file. Widening it is an operator decision
recorded in this file — see `CONSTITUTION.md` Article II.

## Promotion rule

A remote may be created only after the name is admitted in
`registry/repo-names.yaml` (hummbl-io/agents) and the operator ratifies the
allocation. Until then this repo stays local.

## Retirement rule

If this repo stays a stub or duplicates a sibling faith repo, consolidate per
`docs/consolidation-plan.md` and record the redirect receipt.
