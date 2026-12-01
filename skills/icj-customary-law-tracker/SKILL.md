---
name: icj-customary-law-tracker
description: >
  Research International Court of Justice (ICJ) advisory opinions, contentious-case
  judgments, and customary-international-law questions relevant to climate-intervention
  governance -- anchored on the 23 July 2025 Advisory Opinion on "Obligations of States in
  respect of Climate Change" and its (contested) application to unilateral solar radiation
  management (SRM) deployment. Fills the gap left by the plugin's existing case-law coverage
  (CourtListener US-only, Westlaw Classic, Taiwan Judicial Yuan, Singapore eLitigation), which
  has no international-tribunal source. Uses the icj_cij.py connector, now registered in the
  shared MCP server as case-law-search_search_icj / case-law-search_get_icj_case, and the case-research
  routing-table row added alongside it. Also briefs the companion ITLOS (21 May 2024, UNCLOS
  marine-pollution) and IACtHR (OC-32/25, jus cogens / rights-of-nature) climate advisory
  opinions as adjacent-but-distinct precedent -- reference depth, not full atlas-entry depth,
  and outside this skill's ICJ-specific connector.
argument-hint: '[case number | AO/judgment title | customary-international-law question | "search <query>"]'
tools:
  - case-law-search_search_icj
  - case-law-search_get_icj_case
  - web_search
categories:
  - research
  - litigation
  - international-law
version: 0.1.0
---

# /icj-customary-law-tracker

Researches International Court of Justice advisory opinions and contentious-case judgments,
with a focus on the customary-international-law backdrop relevant to climate-intervention
governance -- above all the 23 July 2025 Advisory Opinion on *Obligations of States in respect
of Climate Change* (ICJ Case No. 187). This is the international-tribunal counterpart to
`cross-border-wealth/skills/case-research/SKILL.md`, which routes to CourtListener (US),
Westlaw Classic, EUR-Lex (EU), Taiwan Judicial Yuan, and Singapore eLitigation -- none of
which reach the ICJ or customary international law. Gap #7 in the 2026-07-21 SRM-governance
research pass (`knowledge://audits/2026-07-21-albedo-srm-governance-research.md`, section 5).

> ## ⚠️ RESEARCH NOTES — NOT LEGAL ADVICE
> This skill produces **research notes, not legal advice**. Public international law in this
> area is unusually unsettled: ICJ advisory opinions are not binding judgments (Article 59 of
> the ICJ Statute governs contentious cases only -- an advisory opinion binds no one), the
> 23 July 2025 Opinion never names solar radiation management or geoengineering, and every
> reading that connects the Opinion's transboundary-harm/state-responsibility reasoning to SRM
> specifically is an **advocacy or scholarly extension**, not a judicial holding. Treat every
> "the ICJ says X about SRM"-shaped output from this skill as a starting point for counsel
> review, never as a citation you can hand a client as settled law. **Review every output with
> qualified public-international-law counsel before relying on it.**
>
> Prepend this short notice to every output this skill produces:
> `RESEARCH NOTES — NOT LEGAL ADVICE — ICJ advisory opinions are non-binding and this Opinion does not name SRM; any application to SRM below is an advocacy/scholarly reading, not a holding. Confirm with qualified counsel before acting.`

## Status: connector built and wired in

A standalone client, `westlaw-mcp/westlaw_mcp/clients/icj_cij.py`, has been built against the
**verified live markup** of `icj-cij.org` (a Drupal 9/10 site with a Views-based document
search at `/index.php/advanced-search` and per-case pages at `/case/{n}`) -- there is no
formal REST or SPARQL API for the ICJ the way EUR-Lex has its CELLAR endpoint
(`cross-border-wealth`'s `eurlex.py` is the structural template this client follows). It is
now registered in `server.py` as `@mcp.tool()`s `case-law-search_search_icj` and
`case-law-search_get_icj_case` (registration pass, confirmed via import + tool-count check). Prefer
those tools first; if a session's MCP server is on an older build without them, fall back to
`web_search` and, where this plugin's own `.mcp.json`-registered `fetch` MCP server is
available, directly fetch `icj-cij.org` URLs with it.

## Downstream / cross-domain relationships

- **Companion to `cross-border-wealth/skills/case-research/SKILL.md`** -- see "Proposed
  addition to case-research's routing table" below. That file is **not edited by this skill**;
  a separate registration agent applies the row.
- **Companion to `cross-border-wealth/skills/case-atlas/SKILL.md`** -- this domain's atlas
  entry lives at `climate-intervention-governance/references/case-atlas.md` (System 01, the
  23 July 2025 Advisory Opinion). Same four-section briefing format (Briefing / Analysis /
  Reading Guide / Sources) plus a Research Prompt, per that skill's convention.
- **Companion to `climate-intervention-governance/references/multilateral-instruments-srm.md`
  §6** -- that reference document already carries the full substantive applicability analysis
  of the AO against SRM activity types (the cross-instrument matrix). **This skill is the
  retrieval/research tool; that document is the synthesized tracker.** Don't duplicate its
  analysis here -- point to it, and use this skill to go get primary-source material (the full
  Opinion text, separate/dissenting opinions, subsequent state practice citing it) that
  supports or updates that tracker.
- **Companion to `climate-intervention-governance/skills/srm-risk-triage/SKILL.md`** -- when
  that skill's ENMOD/CBD/state-ban triage needs the customary-international-law backdrop
  (its Screen 2 discussion references the AO indirectly via the tracker), route here for the
  primary-source retrieval.

## Addition to case-research's routing table (applied)

`cross-border-wealth/skills/case-research/SKILL.md` step 4 has a routing table mapping query
type to primary/fallback tools. The registration pass added these two rows there:

| Query Type | Primary Tool | Fallback |
|---|---|---|
| ICJ advisory opinions & judgments (search) | `case-law-search_search_icj` | `web_search` (`site:icj-cij.org`) or the `fetch` MCP directly against `icj-cij.org/index.php/advanced-search` |
| ICJ case full record (opinions, declarations, orders for one case) | `case-law-search_get_icj_case` | `web_search` + `fetch` on `icj-cij.org/case/{case_number}` |
| International/customary law, non-ICJ tribunals (ITLOS, PCA, regional human-rights courts) | *(out of scope for this connector -- flag and fall back)* | `case-law-search` → `web_search` |
| Customary-international-law / opinio juris questions an ICJ AO bears on | `case-law-search_search_icj` results cross-referenced against ARSIWA (Articles on Responsibility of States for Internationally Wrongful Acts, ILC 2001) commentary | `web_search` |
| Applying an ICJ holding to a technology/domain the opinion doesn't name (e.g., SRM) | model synthesis, mandatorily tagged `[I] Inferred / advocacy interpretation` -- never presented as a holding | N/A -- this is a judgment call, not a lookup (see step 6) |

## Instructions

1. **Load practice profile.** Read
   `~/.claude/plugins/config/legal-engineering/climate-intervention-governance/CLAUDE.md`. If
   not yet populated (the domain's cold-start interview may not have run), say so and give a
   general answer, same as `srm-risk-triage` does.

2. **Classify the query.** From `$ARGUMENTS`, determine which of these it is:
   - **(a) Known case/opinion lookup** -- a case number (e.g., "187"), a case name, or a date
     ("the 23 July 2025 opinion").
   - **(b) Open search/discovery** -- a topic or keyword query across ICJ documents.
   - **(c) Customary-international-law doctrinal question** -- e.g., "what does due diligence
     mean for transboundary environmental harm," independent of any one case.
   - **(d) Application question** -- "does the AO cover SRM," "would a unilateral deployer be
     liable under this," or anything asking the skill to extend a holding to facts the Court
     did not decide. **Flag (d) as the highest-risk-of-overclaiming category** and handle it
     under step 6, never by answering as if it were (a).

3. **Route to tools** per the table above. Prefer `case-law-search_search_icj` / `case-law-search_get_icj_case`
   as primary. If those tools are unavailable in a given session, fall back to `web_search`
   scoped to `site:icj-cij.org` plus general search, and use the `fetch` MCP (registered in
   this plugin's `.mcp.json`) to pull the specific `icj-cij.org` page once a candidate URL is
   identified.

   For a *known* case, the deterministic URL patterns (verified live, 2026-07-23) are:
   - Case landing page: `https://www.icj-cij.org/case/{case_number}`
   - Advisory opinions for that case: `https://www.icj-cij.org/case/{case_number}/advisory-opinions`
   - Judgments for that case: `https://www.icj-cij.org/case/{case_number}/judgments`
   - Full-text PDF of a specific document: `https://www.icj-cij.org/sites/default/files/case-related/{case_number}/{case_number}-{YYYYMMDD}-{doc_type_code}-{seq}-{lang}.pdf`
     (e.g. the AO's own text: `.../case-related/187/187-20250723-adv-01-00-en.pdf`; a judge's
     separate opinion is the same case number and date with a higher sequence number, e.g.
     `-adv-01-01-`, `-adv-01-02-`).

4. **For each source found:**
   - Record the full citation: opinion/judgment title, ICJ case number, date, and (for
     advisory opinions) the UN organ and resolution that requested it.
   - Verify against `icj-cij.org` directly -- do not rely on a secondary summary alone for
     anything quoted as a holding.
   - Note whether it is the majority Opinion/Judgment text, or a separate/dissenting/individual
     opinion (these are persuasive at most, and several ICJ judges wrote separately on the
     23 July 2025 Opinion -- treat a quote from a separate opinion as that judge's view, never
     as "the Court held").
   - Tag provenance: `[ICJ-CIJ]` (retrieved directly from icj-cij.org), `[web search — verify]`,
     `[model knowledge — verify]`, `[settled — last confirmed YYYY-MM-DD]`.

5. **Apply the domain's confidence taxonomy** (below) to every substantive claim, layered on
   top of the provenance tag from step 4. This is not optional in this domain -- see
   `references/multilateral-instruments-srm.md`'s header for why the plugin's ordinary binary
   source-tagging (`cross-border-wealth/references/guardrails.md`) is too coarse here.

6. **Separate holding from application -- the core discipline of this skill.** For any (d)-type
   query (step 2), produce two clearly separated blocks, never merged into one sentence:
   - **What the Court actually held** `[V]` -- stated only from the Opinion/Judgment text or
     directly-sourced commentary, with citation.
   - **What advocates or scholars argue it implies for [the named technology/fact pattern]**
     `[I] Inferred / advocacy interpretation` -- named to its source (e.g., "CIEL argues..."),
     never restated as if the Court said it. If asked to render a verdict on whether the
     extension is correct, decline and instead lay out the argument's strength and the
     counter-arguments, then route to counsel.

7. **Produce the research memo**, matching `case-research`'s structure:

   **Question presented:** [the research question, precisely stated]

   **Short answer:** [2-3 sentences -- and if it's a (d)-type question, the short answer must
   itself state the holding/application split, not just the application]

   **Analysis:** [structured by issue, every proposition tagged with both provenance and
   confidence]

   **Key authorities:**
   | Authority | Citation | Date | Holding (verified) | Advocacy/scholarly extensions (if any) | Source |
   |---|---|---|---|---|---|
   | [opinion/judgment] | [ICJ Case No. + title] | [date] | [one-line holding, `[V]`] | [named extension, `[I]`, attributed] | [provenance tag] |

   **Open questions:** what remains unresolved, and explicitly whether any tribunal has yet
   applied this holding to the fact pattern asked about (as of 2026-07-23, none has applied the
   23 July 2025 Opinion to an SRM-specific case).

8. **Cross-reference the case atlas.** If the 23 July 2025 Advisory Opinion (or any future ICJ
   entry added to this domain's atlas) is relevant, note the connection and point to
   `references/case-atlas.md`. If the query instead concerns marine-based SRM (e.g. marine cloud
   brightening) or a jus cogens / rights-of-nature angle, route to "Companion Advisory Opinions"
   below (ITLOS 2024 / IACtHR OC-32/25) instead of treating the ICJ AO as the only relevant
   instrument.

9. **Offer next steps:**

   > **What next?**
   > 1. **Go deeper** — pull the full Opinion/Judgment text and any separate/dissenting
   >    opinions and analyze the reasoning in detail
   > 2. **Apply to a named actor** — run the holding/application split (step 6) against a
   >    specific company or activity (e.g., feed into `srm-risk-triage`)
   > 3. **Cross-check the substantive tracker** — verify a claim in
   >    `references/multilateral-instruments-srm.md` §6 against the primary Opinion text
   > 4. **HTML report** — formatted research memo with linked citations
   > 5. **Something else**

## The 23 July 2025 Advisory Opinion — grounding facts for this skill

*(Full analysis lives in `references/multilateral-instruments-srm.md` §6 and the atlas entry
in `references/case-atlas.md`; this is the short grounding block so the skill doesn't have to
re-derive these facts on every run.)*

- **Case:** *Obligations of States in respect of Climate Change*, ICJ Case No. 187. `[V]`
- **Requested by:** UN General Assembly Resolution 77/276, adopted by consensus 29 March 2023
  with a record 132 co-sponsors (a Vanuatu-led initiative backed by a coalition of Pacific and
  other vulnerable states), asking two questions on States' obligations under international law
  regarding climate change and the legal consequences for States causing significant harm. `[V]`
- **Decided:** unanimously delivered 23 July 2025 -- the first time the ICJ has ruled on the
  international legal framework applicable to climate change. `[V]`
- **Primary sources:**
  - Full Opinion (English): `https://www.icj-cij.org/sites/default/files/case-related/187/187-20250723-adv-01-00-en.pdf`
  - Summary (English): `https://www.icj-cij.org/sites/default/files/case-related/187/187-20250723-sum-01-00-en.pdf`
  - Case page (all documents; 12 separate opinions/declarations from Judges Sebutinde, Tomka,
    Yusuf, Xue, Bhandari, Cleveland, Charlesworth, Aurescu, Tladi, Nolte, and Brant, including
    two joint declarations, per direct parse of the case page on 2026-07-23):
    `https://www.icj-cij.org/case/187`
  - ICJ Press Release 2025/36.
- **Core holding (verified across the Opinion's summary and independent legal commentary --
  DLA Piper, Jones Day, EJIL:Talk!, IISD Earth Negotiations Bulletin):** States have binding
  climate obligations under both treaty law (UNFCCC, Paris Agreement, and others) and
  customary international law, including a **duty to prevent significant transboundary
  environmental harm** and a duty to cooperate, both owed **erga omnes** (to the international
  community as a whole). Failure to exercise due diligence -- including failing to regulate
  emissions or harmful activity within a State's control -- **"may constitute an internationally
  wrongful act,"** potentially triggering state responsibility and reparation obligations. `[V]`
- **Legal status:** an advisory opinion, not a judgment in a contentious case -- not directly
  binding on any State under Article 59 of the ICJ Statute (which applies only to judgments
  between parties to a contentious case). It is nonetheless an authoritative judicial statement
  of existing customary international law, expected to be cited heavily in future litigation,
  domestic courts, and treaty negotiations -- the clearest confirmed instance so far is the
  African Court's own March 2026 climate advisory-opinion process, on which CIEL has
  separately filed observations. `[V]` (**Correction**: an earlier draft also cited a
  supposed "22 October 2025 ICJ Advisory Opinion, Case No. 196" as a climate follow-on --
  that case number/date are real but belong to an unrelated ICJ matter, *Obligations of
  Israel in relation to the Presence and Activities of the United Nations, Other
  International Organizations and Third States in and in relation to the Occupied
  Palestinian Territory*, which is not a climate case. That was a fabricated citation and
  has been removed; do not re-add it without independently confirming the case's actual
  subject matter on icj-cij.org first.)
- **Does the Opinion name SRM or geoengineering?** **No.** Confirmed both by direct review of
  the summary/commentary and by two independent web searches finding no SRM-specific language
  in the Opinion. The Opinion addresses greenhouse-gas emissions and the climate system
  generally. `[V]`
- **CIEL's reading.** The Center for International Environmental Law -- which participated in
  the ICJ process through legal submissions, State briefings, and coordination with global
  partners -- has argued (in its Spring 2026 solar-geoengineering brief and related materials)
  that the Opinion's due-diligence, precaution, and state-responsibility framework applies to
  solar geoengineering: that States must prevent foreseeable harm, regulate private actors, and
  that precaution counsels against deploying a technology capable of serious and irreversible
  environmental harm. This is CIEL's application of the AO's general reasoning to SRM -- **the
  Opinion itself does not say this** (see the point above). Tag any restatement of this
  connection `[I] Inferred / advocacy interpretation`, attributed to CIEL by name, never as
  "the ICJ ruled." `[S]`/`[I]` -- CIEL's own published position is `[S]` as a single
  organizational source; the *legal conclusion* it draws from the AO is `[I]`, an advocacy
  extension, consistent with how `references/multilateral-instruments-srm.md` §6 tags the same
  reading.
- **A separate, independently sourced reading exists too**, and pulls in the opposite
  direction on one point: commentary from SRM-research-adjacent voices (e.g., Jan McDonald,
  quoted in SRM360's reaction piece) reads the Opinion's "all means at their disposal" language
  as potentially *supporting* responsible SRM research and governance rather than only cutting
  against deployment, while separately agreeing the Opinion's transboundary
  notification-and-consultation reasoning "weighs strongly against any kind of unilateral or
  minilateral SRM deployment." **Both readings agree unilateral/unconsented deployment is
  disfavored; they diverge on what the Opinion implies for governed, consensual research.**
  Present both, tagged `[I]`, and do not adopt either as "the" reading. `[S]`/`[I]`

## Companion Advisory Opinions — ITLOS (2024) and IACtHR (2025)

The 23 July 2025 ICJ Opinion did not arrive in isolation. Two other tribunals delivered
climate-obligation advisory opinions in the same eighteen-month window, and both are relevant
background for SRM-governance research even though **neither one names SRM or geoengineering
either** (same caveat as the ICJ AO above -- not independently re-verified paragraph-by-paragraph
against the primary text, so treat "silent on SRM" as a strong working assumption rather than a
pinpoint-cited negative). Both sit **outside `case-law-search_search_icj` / `case-law-search_get_icj_case`'s
scope** -- that connector only reaches `icj-cij.org`, per the "International/customary law,
non-ICJ tribunals (ITLOS, PCA, regional human-rights courts)" row already in the routing table
above -- so route requests about either one to `web_search` scoped to the tribunal's own domain,
or the shared `fetch` MCP once a candidate URL is identified.

- **ITLOS Advisory Opinion, 21 May 2024** (*Request for an Advisory Opinion submitted by the
  Commission of Small Island States on Climate Change and International Law (COSIS)*, ITLOS
  Case No. 31). Requested by COSIS in December 2022; delivered unanimously 21 May 2024 --
  roughly fourteen months before the ICJ Opinion, and generally understood to have informed it.
  Held that anthropogenic greenhouse-gas emissions absorbed by the ocean constitute "pollution
  of the marine environment" under UNCLOS Article 1(1)(4), and that States Parties to UNCLOS
  carry specific, binding obligations under Part XII to prevent, reduce, and control that
  pollution -- the first time any international court or tribunal addressed climate-change
  obligations under the law of the sea specifically. `[V]` -- independently corroborated this
  pass against the Tribunal's own opinion text
  (`https://www.itlos.org/fileadmin/itlos/documents/cases/31/Advisory_Opinion/C31_Adv_Op_21.05.2024_orig.pdf`)
  plus multiple independent secondary sources (Herbert Smith Freehills Kramer, CIEL, Open
  Society Justice Initiative, ASIL, the ICLQ/Cambridge Core).
  - **Relevance to SRM (this skill's own inference, not a holding of ITLOS):** UNCLOS's
    marine-pollution framing is the closer doctrinal hook for *marine* SRM/albedo techniques --
    above all marine cloud brightening (MCB) -- than the ICJ AO's more general transboundary-harm
    reasoning is, and it sits adjacent to the London Protocol 2013 Amendment's separate
    marine-geoengineering permitting track that this plugin's CBD/moratorium coverage already
    tracks. The Opinion itself never mentions MCB, SRM, or geoengineering -- tag any restatement
    of this connection `[I] Inferred / advocacy interpretation`, exactly as the ICJ AO/CIEL
    reading above is tagged, never as "ITLOS ruled on MCB."

- **IACtHR Advisory Opinion OC-32/25** (also rendered AO-32/25 on the Court's own English-language
  cover page; *Climate Emergency and Human Rights*, requested by Chile and Colombia, 9 January
  2023; delivered 3 July 2025 -- three weeks before the ICJ AO). Held, among other findings, that
  the duty to prevent severe and/or irreversible harm to the climate system approaches the status
  of a **jus cogens** norm (a peremptory norm of international law, non-derogable and binding
  independent of treaty ratification), and recognized Nature itself as a subject of rights within
  the Inter-American human-rights system. `[V]` for the Opinion's existence, requesting States,
  dates, and core jus cogens / rights-of-nature holdings -- independently corroborated this pass
  against the Court's own text (`https://www.corteidh.or.cr/docs/opiniones/seriea_32_en.pdf`) plus
  multiple independent secondary sources (AIDA, ASIL, Verfassungsblog, IGSD). Several commentators
  frame this as the **first international-court recognition of Nature as a rights-holder** -- that
  specific superlative is `[S]`, reported consistently but not independently checked against a
  competing claim this pass.
  - **Relevance to SRM (this skill's own inference, not a holding of IACtHR):** a jus cogens
    characterization of the duty to prevent irreversible climate/environmental harm is, if
    anything, a *stronger* customary-international-law claim than the ICJ AO's own
    due-diligence/transboundary-harm reasoning -- a jus cogens norm binds even a persistent
    objector and cannot be contracted around by treaty. Whether that framing extends to unilateral
    SRM deployment is exactly the same kind of advocacy/scholarly extension the ICJ AO section
    above describes, and just as untested: **the Opinion does not name SRM**, and no tribunal has
    yet applied its jus cogens finding to a geoengineering fact pattern. Tag any such extension
    `[I]`. Note also the **jurisdictional-scope difference**: OC-32/25 binds only the States
    Parties to the American Convention on Human Rights that have accepted the Court's advisory
    jurisdiction (a regional subset, not a global bench) -- it is not global customary law in the
    sense the ICJ AO claims to state, even though its jus cogens language is doctrinally stronger.

**Gap this closes:** `references/multilateral-instruments-srm.md` §6 does not currently mention
either companion opinion. Flag this for whoever next maintains that file rather than silently
patching it in from here -- same discipline this skill already applies to its own relationship
with that tracker (see "Downstream / cross-domain relationships" above).

## Confidence taxonomy (used throughout this skill's output)

Matches the taxonomy already established for this domain in
`references/multilateral-instruments-srm.md` and `references/national-srm-status.md` --
applied here consistently rather than re-invented:

| Tag | Meaning |
|---|---|
| **[V] Verified / multi-source** | Confirmed against the primary ICJ text (Opinion, Judgment, Order, or Press Release) or corroborated across two or more independent, credible legal-commentary sources; not seriously contested. |
| **[S] Single-source** | Found in one credible source only (one commentary, one NGO statement); not independently cross-checked. Flag for a second check before it is relied on in a paying deliverable. |
| **[D] Disputed / contested** | Multiple qualified sources (scholars, states, advocacy groups) actively disagree on the legal conclusion, not just the facts. State both positions; never resolve the dispute for the reader. |
| **[I] Inferred / advocacy interpretation** | No direct ICJ text states this; it is a reasonable extension, an advocacy group's or commentator's reading, or a negative inference. Always label as inference, never as holding. This is the default tag for **any** claim connecting the 23 July 2025 Opinion to SRM specifically, because the Opinion itself is silent on SRM. |

A `[D]` or `[I]` tag is not a defect in this skill's output -- in this domain it is frequently
the most important finding, because it is exactly where a client's actual legal exposure is
least predictable. Never silently upgrade a `[D]`/`[I]` claim to `[V]` downstream (the
plugin's cross-skill severity floor, `cross-border-wealth/references/guardrails.md`, applied
to confidence instead of risk severity).

## Verification

- Every citation is verified against `icj-cij.org` directly before being presented as a
  holding.
- A quote from a separate, dissenting, or individual opinion is always attributed to the named
  judge, never presented as "the Court held."
- Any claim that the Opinion addresses SRM, geoengineering, or any other technology it does not
  name is automatically `[I]`-tagged and attributed to its advocacy/scholarly source -- this
  skill does not generate that connection on its own authority.
- The reviewer note lists: which tool path was used (connector, once wired, vs. today's
  `web_search`/`fetch` fallback), which documents were actually opened vs. summarized from a
  secondary source, and confidence tags applied.
- Grounding facts above were checked directly against `icj-cij.org` (case page, advisory
  opinions listing, and the site's document-search results for "climate") on 2026-07-23, plus
  independent legal-commentary and CIEL/SRM360 secondary sources for the SRM-application
  claims. Re-verify before quoting any of this externally -- both the underlying case law
  (further ICJ/African Court climate opinions are actively in progress, see the grounding
  section above; the ITLOS and IACtHR companion opinions are already decided -- see "Companion
  Advisory Opinions" -- but may still attract new citing state practice or litigation) and the
  advocacy debate around it are moving targets.
