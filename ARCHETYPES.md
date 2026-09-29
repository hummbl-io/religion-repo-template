# Archetypes

Per-archetype structure for the faith series. Copy the section for the repo you
are building into that repo's `README.md` as the section skeleton, and satisfy the
required-content list before the repo is considered complete.

Common to every archetype: `{{TRADITION}}` is stated, every factual claim carries a
provenance row, and no tradition is described as a subset of another.

---

## `catholic`

**Scope:** the Roman Catholic Church — the Latin Church, the largest of the 24
*sui iuris* particular churches. Distinct from the 23 Eastern Catholic Churches,
which are in full communion with Rome but are not the Latin Church.

If the repo needs Eastern-rite material, either scope it explicitly as
cross-tradition or use a separate `*-byzantine` / `*-syro-*` repo. Do not let
"catholic" quietly widen.

**Required content**

- One-paragraph statement of what the repo covers and does not cover.
- The 24-church frame, stated once, so readers know `catholic` means the Latin
  Church: 1 Latin + 23 Eastern Catholic, all in communion with Rome, ~1.3B total,
  ~18M Eastern.
- Note that the Roman Rite is the ordinary form of the Latin liturgy, with
  Ambrosian, Mozarabic, Gallican-family, Dominican, and Carmelite variants existing
  inside the same communion.
- Magisterial sources: which councils and documents are treated as authoritative
  (e.g. Vatican II, *Lumen gentium*, *Orientale Lumen*). Cite them as primary.

**Watch for**

- Numbering the commandments. Catholic and Lutheran enumeration merge the
  first two and split the tenth. State which enumeration is in use.
- "the Christian church" as a synonym for Catholic. It is not.
- Eastern Catholic material filed under the Roman label.

---

## `orthodox`

**Scope:** the Eastern Orthodox churches — commonly the Ecumenical Patriarchate of
Constantinople, the Church of Russia, Serbia, Greece, Romania, Alexandria, Antioch,
Georgia, Cyprus, and others. Not in communion with Rome since 1054; valid
sacraments are nonetheless recognized.

Note explicitly that the Eastern Orthodox, Oriental Orthodox (Coptic, Syriac,
Armenian, Ethiopian — non-Chalcedonian, separated after 451), and Eastern Catholic
are three different bodies. The most common error is calling Oriental Orthodox
"Orthodox" without qualification.

**Required content**

- Which churches are in scope; the Orthodox Church is a communion of autocephalous
  churches, not one church.
- The Chalcedon distinction, stated carefully, if any Oriental Orthodox material
  is referenced.
- Calendar differences (Julian vs Gregorian, Revised Julian) if any fixed-date
  liturgical or historical reference is used.

---

## `bible-study`

**Scope:** cross-tradition scripture study. Because it spans traditions, this is
the one archetype where `{{TRADITION}}` is `{{TRADITION}}`-as-parameter rather than
a single church — record per-section which tradition's interpretation is in view.

**Required content**

- Translation(s) used, with their tradition and date (e.g. NRSV 2021, Douay-Rothams
  1949, Leningrad 1973). Translation choice is doctrinally significant; name it.
- Per-section tradition attribution.
- Distinguish scripture citation from commentary; commentary is the author's claim.

---

## `theology`

**Scope:** systematic, moral, or pastoral theology. Claims here are load-bearing and
must cite magisterial, conciliar, or peer-reviewed sources.

**Required content**

- School or tradition of thought named (Thomistic, Scotist, Eastern Orthodox
  synthesis, Lutheran, critical).
- Sources cited at the level of argument, not just conclusion.
- Disputed questions marked as disputed rather than resolved.

---

## `homilies`

**Scope:** preaching archive. This is the archetype with the highest personal-data
risk.

**Required content**

- Date, liturgical occasion, and scripture reading for each entry.
- **Redaction rule**: remove parishioner names, family details, health information,
  and anything identifiable from a specific family before publishing. Homilies are
  preached to identifiable congregations; a homily that names a person's grief is
  a disclosure about that person.
- Author attribution and, where the preaching is someone else's, permission.

---

## `saints`

**Scope:** hagiography.

**Required content**

- The source tradition for each life (e.g. *Passio*, *Vita*, a Synaxarion, a
  Bollandist entry). Hagiography is a genre with its own evidentiary rules — a
  saint's life is a primary source *about the cult*, not automatically about the
  saint.
- Feast date and calendar (Roman, Byzantine, or Orthodox).
- Distinguish documented history from devotional tradition.
- "Apostolic" or "founder" claims need explicit sourcing; these are the most
  frequently overstated.

---

## `parish-records`

**Scope:** parish history, registers, and archival material. **Highest sensitivity
archetype — local only by default.**

**Required content**

- Location, parish identity, and date range of the records.
- **Default to local-only.** Do not create a remote for this archetype without an
  explicit operator decision. Baptism, marriage, and burial registers contain
  names, dates, and family relationships for people who did not consent to
  publication and in many cases are deceased.
- If records are ever published, apply a documented redaction pass: drop surnames,
  drop exact dates for recent decades, retain enough to be useful for genealogy.
- Source repository or archive for any transcription.
