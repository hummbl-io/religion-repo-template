# Security Policy — {{REPO_NAME}}

## Reporting a vulnerability

**Do not open a public issue for a security problem.**

Report privately via one of these routes:

1. GitHub Security Advisories — "Report a vulnerability" on
   `hummbl-io/{{REPO_NAME}}` (preferred, if the repo has a remote).
2. Email the repository owner directly.

Include: what you found, how to reproduce it, and the impact you believe it has.
You will get an acknowledgement. Please do not include real personal data in the
report — if the issue involves parish records or pastoral notes, describe the class
of data rather than quoting it.

## Scope

This is a **documentation repository**. It contains prose, reference tables, and
provenance rows. The realistic risk surface is therefore small, and mostly not
about the code.

| In scope | Out of scope |
|----------|--------------|
| Anything that would let an attacker publish a false claim as a sourced one | General content accuracy disputes — raise those as docs issues |
| Personal data committed to a public repo (parish registers, homilies naming parishioners) | Theological or historical disagreement |
| Workflow or CI compromise if this repo gains one | Missing or imperfect provenance rows — raise as docs issues |
| A source URL that resolves to attacker-controlled content | |

## Personal-data incidents are the realistic one

The most likely security issue in a faith repo is **committed personal data** —
a name, a family relationship, a health detail from a homily or a parish record,
or a transcription of a register. If you find one:

1. Do not open a public issue. Report it privately.
2. Do not attempt to purge it yourself with a force-push. Contact the owner; the
   repo may have other clones, and a rewritten history does not undo a disclosure.
3. The owner decides on redaction and disclosure.

## Supported versions

Documentation repositories are not versioned for support purposes. A fix applies to
the current state of `main`.
