# Open Discussion Threads

*Topics we explicitly flagged during the conversation as "revisit later" and never fully closed out — captured here with why each came up and how it would slot into the existing diagram files and JSON dataset.*

---

## 1. Founding Confession and Creedal Texts

**What it is:** The actual primary-source text of the documents that formally define several major traditions — most notably the **Schleitheim Confession** (1527, the foundational Anabaptist statement of faith), the **Augsburg Confession** (1530, the Lutheran confessional standard, still recited by LCMS/ELCA/WELS pastors alike), the **Thirty-Nine Articles** (1571, Anglicanism's doctrinal backbone), and the **Westminster Confession** (1646, the Presbyterian/Reformed standard produced during the brief period England itself was officially Presbyterian).

**Why it came up:** When we covered the full text of the Nicene Creed, you asked follow-up questions about it directly — but when the Anabaptist discussion reached the point of founding documents, you said explicitly: *"I've intentionally been skipping the actual text of the founding statements for now, I will revisit that."* The same gap exists for the Lutheran, Anglican, and Reformed confessions, none of which we ever quoted or walked through clause by clause the way we did the Nicene Creed.

**How it ties into the structure:** These are the textual anchors for four "root" nodes already in File 2 (`H` Lutheran, `I` Reformed, `J` Anglican, and `anabaptist_movement` in the JSON) — each node's `notes` field currently describes the confession by reference ("Augsburg Confession, 1530") without any of the actual content. A dedicated pass could either (a) enrich those `notes` fields with direct excerpts and clause-by-clause discussion, similar to how the Nicene Creed thread unfolded, or (b) spin up a short companion reference document quoting and annotating each confession side by side, which would also make an interesting basis for a fifth relationship type — comparing where these documents agree, diverge, or directly contradict each other on the same questions (justification, sacraments, church governance).

---

## 2. Further Pre-Nicene Doctrinal Reversions — ✅ RESOLVED

**What it is:** The recurring historical pattern where a much later movement — often centuries removed and with no institutional link to the original dispute — independently reopens a question the early Church councils had already argued about and closed. We identified this explicitly as a named pattern after the Socinianism discussion, and it recurred several more times afterward: Unitarianism (rediscovering the Arian/Socinian Christological question via Enlightenment rationalism), the Doukhobors (rejecting both Nicene content *and* clerical structure at once), and Oneness Pentecostalism (an independent modern revival of 3rd-century Modalism/Sabellianism).

**Why it came up:** You asked me directly to flag this as a thread: *"That's genuinely fascinating, remind me to ask more about other reversions like this later, I don't want to get distracted... again."* We ended up covering several strong examples organically as the conversation continued, but never went back to do a dedicated, systematic sweep asking "what other groups, anywhere in this whole tree, are doing this same thing?" — for instance, whether any group has independently reopened the *Nestorian* (two-persons) or *miaphysite* (one-nature) questions specifically, rather than the more commonly-revisited Arian/Trinitarian ones.

**How it ties into the structure:** This is really a *cross-cutting analytical lens* rather than a single entity, so it doesn't map to one diagram node — it would be best captured as a new relationship type in the JSON (we already used `"influence_not_descent"` for two cases: Arianism→JW, Arianism→Unitarianism) formalized as `"doctrinal_reversion"`, applied consistently across the dataset, with a short written essay identifying every instance and which specific ancient dispute each one reopens.

**Resolution:** `doctrinal_reversion` is now a formal relationship type in the JSON. The two existing Arianism cases (→JW, →American Unitarianism) were retyped from `influence_not_descent` to `doctrinal_reversion`. Two new cases were added with full entities: **Doukhobors** (a genuine double reversion — echoes both Arian-family Christology and the pre-Nicene question of decentralized, non-hierarchical community) and **Oneness Pentecostalism**, now linked to a newly-added **Modalism/Sabellianism** entity representing the actual 3rd-century dispute it revives (distinct from, and older than, the more commonly-reopened Arian question). One genuine gap remains open: no confirmed modern reversion of the *Nestorian* (two-persons) or *miaphysite* (one-nature) questions specifically has been identified — this is flagged honestly in the JSON's schema notes rather than papered over with an invented example.

---

## 3. Further "Influence, Not Descent" Cases — ✅ RESOLVED

**What it is:** Relationships where one tradition shaped another's theology, practice, or survival without any actual institutional split or merger occurring — distinct from the parent→child descent edges that make up the bulk of the diagrams. We built a small "watch list" of these during the Beta Israel discussion and added to it as we went: the Mar Thoma Church's Anglican-missionary influence, the Church of the East's survival being enabled by Zoroastrian Persian political shelter, and Wesleyan Holiness theology's influence on the Baptist-adjacent stream that also feeds Pentecostalism.

**Why it came up:** You raised the idea of adding Beta Israel as a "parent node" for Ethiopian Orthodoxy given the plausible shared Hebraic influence, and I pushed back that an edge implying descent would overstate a genuinely contested and non-institutional relationship. You agreed to leave it off the diagram but asked to keep watching for other cases with the same shape, and we explicitly deferred a fuller sweep: *"for now I'm ok leaving it off and just appreciating it as an interesting historical note."*

**How it ties into the structure:** The JSON dataset already has an `"influence_not_descent"` relationship type with two entries. A dedicated pass would mean going back through the whole conversation (and likely surfacing new cases we haven't named yet — Pietism's relationship to Catholic mysticism, discussed but never formally logged, is a good candidate) and populating this relationship type much more completely, since right now it's under-represented relative to how often the pattern actually came up in conversation.

**Resolution:** Swept the dataset and added three new `influence_not_descent` relationships:
- **Moravian Church → Methodist** — Wesley's 1738 Aldersgate conversion was directly catalyzed by Moravian contact, but Methodism's actual institutional parent is Anglicanism, not the Moravian Church. (This required adding **Pietism** and **Moravian Church** as entities in their own right — both were discussed at length in the main summary but had never been added to the JSON; adding them also fixed a pre-existing dangling reference, since an old `"influence"` relationship already pointed to `pietism` as an entity id that didn't exist yet.)
- **Holiness Movement → Baptist Movement** — Holiness "entire sanctification" revivalism spread into Baptist-tradition camp-meeting and Keswick-style piety without any mainstream Baptist body splitting off as its own "Holiness" denomination the way Methodism did.
- **Pietism → Roman Catholic Church** — Pietism's own devotional forerunner (Arndt's *True Christianity*, 1605) drew directly on medieval Catholic mystics (Tauler, the *Theologia Germanica*, Thomas à Kempis) with no institutional link at all — the case flagged above.

**Two items deliberately left out, on purpose, not by oversight:**
- **Church of the East's Sassanid Persian political shelter** — this is real and already well-captured in the `church_of_the_east` entity's own notes, but it isn't a case of one *Christian tradition* influencing another, which is what this relationship type is for. Forcing a "Zoroastrian Persia" entity into a Christian-schism dataset to check a box would be a worse fit than just leaving it as narrative context.
- **Beta Israel → Ethiopian Orthodoxy** — this was the original case that started the whole thread, and you explicitly chose to leave it off the diagram/dataset as "an interesting historical note" rather than a tracked relationship. That choice still stands; it's not added here.

One more thing surfaced in passing during the sweep, flagged for awareness rather than acted on: **Catholic Charismatic Renewal**'s `parent_id` in the JSON currently points to `charismatic_movement` (i.e., modeled as institutional descent from Pentecostalism), even though CCR never left Catholic communion and is governed entirely by Rome — arguably a case where the *tree* structure itself, not just a missing relationship, slightly overstates a spiritual-influence case as descent. Left untouched for now since correcting it would mean restructuring the existing Pentecostalism subgraph in the mermaid files, which wasn't part of this pass.

---

## 4. SSPX and the Vatican II Traditionalist Fault Line — ✅ RESOLVED

**What it is:** The Society of St. Pius X — the traditionalist Catholic breakaway founded by Archbishop Marcel Lefebvre specifically objecting to Vatican II's liturgical and ecumenical reforms, existing in an irregular canonical status with Rome since 1988 (excommunications lifted 2009, full reconciliation still unresolved).

**Why it came up:** SSPX was mentioned once in passing, early on, as a Catholic parallel to Orthodox Old Calendarism. Later, when we did the "modern Catholic developments" pass, you explicitly asked to hold off: *"I want to hedge on this a little bit, I don't want to dig into SSPX or society specific issues as I want to talk about that."* — meaning you want it as its own dedicated conversation, not folded into the general modern-Catholicism overview the way everything else was.

**How it ties into the structure:** This would be a new node in File 1/2's Catholic branch — a schism off `roman_catholic_church`, parallel in structure to how Old Catholicism split off over papal infallibility, except reacting in the *opposite* direction (against liturgical/ecumenical liberalization rather than for it). It's also a clean, direct parallel to the Old Calendarist/True Orthodox thread already in the dataset — both are "we are the true keepers of the tradition against a modernizing hierarchy" schisms, which would make a good comparative discussion once we get to it.

**Resolution:** Fully closed out in a dedicated session. We covered: the Catholic-society vs. religious-order distinction; the actual content of Vatican II's four core documents (*Sacrosanctum Concilium*, *Dignitatis Humanae*, *Unitatis Redintegratio*, *Nostra Aetate*) and the specific tension points (religious liberty vs. the *Syllabus of Errors*, the "hermeneutic of continuity vs. rupture" framing); and the full traditionalist spectrum — FSSP → SSPX → Society of St. Pius V → CMRI (sedevacantism) → Palmarian Catholic Church (rival papacy) — plus the mirror-image liberal case (Roman Catholic Womenpriests) and the internal-discipline case (Franciscans of the Immaculate, 2013 receivership). The "reconciliation status tracks the size of the founding claim about the papacy, not the intensity of the grievance" pattern is now captured as a named `schism_severity_gradient` relationship in the JSON. All six new entities (`sspx`, `society_st_pius_v`, `cmri`, `palmarian_catholic_church`, `franciscans_of_the_immaculate`, `roman_catholic_womenpriests`) are in `christianity_dataset.json`, a full "Vatican II and the Traditionalist Fault Line" section is in `Christian_History_Comprehensive_Summary.md` between the Old Catholic Schism and Modern Catholicism sections.

---

### Quick reference: status of everything else once flagged as "later"

Everything else raised mid-conversation as a "circle back to this" item was, in fact, circled back to and closed out before the end of the session — modern Anglican developments, the full Eastern Catholic Churches overview, modern developments in Anabaptism/Restorationism/Reformed/Lutheran, and the diagram's two structural corrections (Congregationalist/Baptist parentage, Restorationism's parent branch) were all completed. Of the four items originally flagged as open threads, #2 (doctrinal reversion sweep), #3 (influence-not-descent sweep), and #4 (SSPX/Vatican II) are now resolved. **Item #1 (founding confession texts) is the one remaining genuinely open thread.**
