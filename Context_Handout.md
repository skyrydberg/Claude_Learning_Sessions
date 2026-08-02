# Context Handout: Christianity Schism & Documentation Project

*Paste this at the start of a new conversation to pick this project back up without re-explaining everything.*

## What this project is

A long-running collaborative effort mapping the branching structure of Christian history — every major schism, reunion, and reform movement — across two complementary artifacts, plus a growing companion reference of primary source texts. Four files exist:

1. **`christianity_dataset.json`** — a structured entity/relationship graph, 166 entities, 34 cross-cutting relationships.
2. **`Christian_History_Comprehensive_Summary.md`** — the narrative prose summary.
3. **`Open_Discussion_Threads.md`** — a running log of flagged-for-later items and their resolution status.
4. **`Christian_Documentary_History_Tracker.md`** — new this session: a full companion document of primary-source texts (confessions, bulls, treatises, liturgies), organized by a 5-domain functional taxonomy rather than by date or branch alone.

## The JSON dataset — schema

Each entity has: `id`, `name`, `aka`, `category`, `origin_family`, `location`, `year`, `status`, `parent_id`, `cause_type`, `cause_description`, `notes`. Categories in use include `schism`, `reunion`, `reform_movement`, `founding_event`, `council_resolution`, `schism_branch`, `national_church`.

A separate `relationships` array holds cross-cutting connections that don't fit the parent/child tree, each typed. Established types: `influence_not_descent`, `doctrinal_reversion`, `schism_severity_gradient`, `canonical_irregularity`, `recurring_schism_pattern`. A `schema_notes` object documents what each type means and why it exists — check this before inventing a new relationship type.

**This session's JSON changes:** added `synod_of_beth_lapat`, `ancient_church_of_the_east`, `malabar_independent_syrian_church`; substantially enriched `mar_thoma_syrian_church`, `jacobite_syrian_christian`, `church_of_the_east`, and several Oriental Orthodox entities that had blank `cause_description`/`notes` fields (`coptic_orthodox`, `coptic_catholic_church`, `syriac_orthodox`, `syriac_catholic_church`, `see_of_etchmiadzin`, `armenian_catholic_church`, `ethiopian_catholic_church`); corrected the `jacobite_syrian_christian`/`malankara_orthodox_syrian` relationship from parent-child to siblings (both are 1912 co-forks of one earlier body); added the 1965 lifting-of-anathemas note to `eastern_orthodox_constantinople`.

## The Documentary History Tracker — taxonomy

A **Speech-Act Functional Classification**: documents are grouped by what they *do*, not just when they happened.

- **Domain 1 — Dogma & Symbolics**: creeds, conciliar definitions, confessions. Branch-first, chronological within branch.
- **Domain 2 — Governance, Canon Law & Edicts**: papal/patriarchal bulls and civil/state decrees. Pure chronology, branch-agnostic.
- **Domain 3 — Boundary Alterations**: documents whose own text performs a schism or reconciliation. Structured as **Dyads** (severing + genuine reconciling counterpart — currently 4: Ephesus/1994, Chalcedon/1973-84-90, Reformation justification/1999 JDDJ, 1054/1965) followed by **Severances** (schism with no reconciling counterpart — currently 9, numbered separately). A key finding from building this domain: reconciliations mostly answer *ancient conciliar* disputes, not later manifesto-style schisms, which almost never get formally resolved.
- **Domain 4 — Theological Argument & Testimony**: treatises, revelatory texts, martyrologies. Branch-first, chronological within branch.
- **Domain 5 — Cultus & Liturgy**: prayer books and liturgical texts. Pure lineage order.

Plus front matter: a full chronological master timeline (every document, one line, sorted by date regardless of domain) and a branch index (for following one tradition straight through).

**Illocutionary-force test established for Domain 3 membership:** a document only counts as a "severance" if its own text performs the break (e.g., the Springfield Presbytery's Last Will, the Coonan Cross Oath). Persuasive documents whose severance was a downstream *consequence* rather than the text's own act (the 95 Theses, Zwingli's 67 Articles, the *Declaration and Address*, the Auburn Affirmation) belong in Domain 4 instead — this correction got applied partway through and should be kept in mind for any new document being classified.

## Standing link conventions

- Stable links go directly under each document's title, before the flavor text.
- English translation preferred; if none exists, link the canonical-language text and say so explicitly.
- Genuinely undigitized or non-existent texts get flagged honestly rather than forced (examples: the Coonan Cross Oath was spoken, not written; Divine Worship: The Missal is commercially licensed with no free text; the 1928 English Prayer Book and several Syriac patristic texts — Babai, Severus, Philoxenus — are simply under-digitized).
- Domain 2 has a handful of links (the four newest Vatican documents, one or two others) built on a confirmed-elsewhere vatican.va URL pattern but not individually click-verified — flagged as a standing spot-check item, not urgent.

## Open items not yet resolved

- **Open Discussion Thread #5** (in `Open_Discussion_Threads.md`): whether/how to eventually represent primary texts and formative events *inside* the JSON schema itself, versus keeping them entirely in the separate Documentary Tracker as currently done. No decision made yet.
- A few Domain 2 links noted above still want a spot-check pass.

## Conversational conventions established this session

- Deep dives generally proceed branch-by-branch, chronologically within a branch, using web search liberally to verify specific dates/quotes/names rather than relying on memory alone.
- Corrections are owned openly when caught (e.g., a str_replace edit once accidentally dropped an entity's fields — caught via re-validation, fixed, disclosed).
- Every JSON edit gets validated afterward (entity count, duplicate IDs, dangling `parent_id`/relationship references, consistent key sets) before being called done.
