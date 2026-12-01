---
name: company-exposure-dossier
description: >
  Packaged, repeatable regulatory/legal/lobbying/funding/field-test/whistleblower
  dossier on a named geoengineering or climate-intervention company. Routes each
  facet to the right tool or sibling skill, tags every claim with a 4-tier
  confidence rating, and produces a citation-verified dossier — not a legal
  opinion on the company's exposure.
argument-hint: '[company name] or [company name + jurisdiction of incorporation]'
tools:
  - case-law-search_search_sec_filings
  - case-law-search_get_sec_filing
  - case-law-search_sec_full_text_search
  - case-law-search_search_regulations
  - case-law-search_search_eu_law
  - case-law-search
  - case-law-search_search_cases
  - case-law-search_search_lobbying_disclosures
  - web_search
categories:
  - research
  - due-diligence
version: 0.1.0
---

# /company-exposure-dossier

Produces a repeatable "geoengineering-company dossier": regulatory/legal action status, lobbying activity, funding/cap-table, permit/field-test status, and employee/whistleblower signal — each fact routed to its best free or connected source, tagged for confidence, and citation-verified before it reaches the user. This is an intelligence product, not a legal opinion: it tells you what is publicly known and how well-corroborated it is, not whether the company has committed a violation. Once the facts are gathered, a three-perspective adversarial synthesis — Advocate, Adversary, Judicial Analyst — stress-tests that same evidence from both directions before the dossier is written, so the output doesn't just inherit whichever side's sources happened to surface first.

> **Tool-name note (resolved):** `case-law-search_search_lobbying_disclosures` is confirmed as the registered tool name for the LDA.gov client (`lda_gov.py`), following the existing `case-law-search_search_sec_filings` / `case-law-search_get_sec_filing` naming pattern — the assumption in this skill's `tools:` list and Section B of the routing table below matched what the registration pass actually wired into `server.py`; no change was needed. A companion `case-law-search_get_lobbying_filing` tool is also available for fetching a single filing by UUID.

## RESEARCH NOTES — NOT LEGAL ADVICE

This skill produces **research notes, not legal advice, not investment advice, and not a finding of wrongdoing.** Solar-radiation-management / climate-intervention governance is a fast-moving, largely soft-law, contested area — treaty applicability is disputed (see `multilateral-instrument-tracker`), national permitting regimes are being written in real time (see `permitting-scanner`), and allegations against named companies are frequently single-source, advocacy-originated, or unresolved. A stale or wrong claim in a dossier read by a reinsurer, law firm, or journalist is liability-adjacent. Every dossier this skill produces **must** carry this header verbatim, and every claim inside it must carry both a provenance tag and a confidence tag (below). Review with qualified counsel in each relevant jurisdiction before relying on, publishing, or acting on any claim in the dossier.

## Scope guardrail — companies, not people

This skill dossiers a **company or organization** as a legal/corporate entity — its filings, its lobbying record, its funding, its permit history, its formal legal exposure. It does not dossier the people who work there. A named individual (executive, board member, alleged affiliate) may appear only in their disclosed professional/corporate capacity, sourced and confidence-tagged the same as any other claim in this skill — never as the subject of personal-life detail, family information, or psychological/persuasion-targeting profiling.

This is not a hypothetical guardrail. An earlier research/outreach effort in this domain's own lineage was rejected specifically for producing a non-consensual psychological profile of a named private individual with no public connection to the company under review — concealment of intent plus personal-life profiling, not corporate-exposure research (see `knowledge/audits/2026-07-21-albedo-srm-governance-research.md` for the origin note). This plugin's non-advocacy, evidence-tagged design exists partly in reaction to that failure. If a request to this skill drifts toward an individual's personal life, psychology, or persuasion-targeting, stop and flag it rather than quietly narrowing scope and continuing.

## Confidence taxonomy (4-tier — use in addition to the plugin's provenance tags)

The plugin-wide provenance tags in `../../cross-border-wealth/references/guardrails.md` (`[Westlaw]`, `[web search — verify]`, `[model knowledge — verify]`, etc.) say **where** a fact came from. In a contested, soft-law, advocacy-heavy domain like SRM governance, that alone isn't enough — the same source type can range from a court filing to a single NGO press release. This skill tags every claim with **both**: a provenance tag (source) and one of these four confidence tags (corroboration strength):

| Tag | Meaning | Bar to meet |
|---|---|---|
| **[V] Verified / multi-source** | Corroborated by 2+ independent, credible sources, at least one of which is primary (filing, court record, regulator, or the company's own statement) | High confidence — safe to state as fact with citation |
| **[S] Single-source** | Reported by exactly one source, however credible, with no independent corroboration found | State as "reported by X," never as settled fact |
| **[D] Disputed/contested** | Sources actively conflict, or the subject company (or another credible party) disputes the claim | State both sides; do not resolve the dispute yourself |
| **[I] Inferred** | Not directly stated by any source — your own analytical inference from surrounding facts | Show the reasoning chain; label explicitly as inference |

Every claim in the dossier carries `[provenance-tag][confidence-tag]`, e.g. `[web search][S]` or `[SEC EDGAR][V]`.

## Instructions

1. **Load practice profile.** Read `~/.claude/plugins/config/legal-engineering/climate-intervention-governance/CLAUDE.md`. If not yet populated, proceed with a general-purpose dossier and note the profile gap in the reviewer note.

2. **Scope intake.** From `$ARGUMENTS`, establish:
   - Company legal name, as precisely as stated (e.g., "Halcyon Aerosol Systems, Inc.")
   - Jurisdiction of incorporation, if known (default assumption for a US climate-tech startup: Delaware — state this assumption explicitly, don't silently assume)
   - What triggered the request (competitive research, reinsurer due diligence, journalist background, NGO monitoring) — this shapes emphasis but never shapes the facts reported
   - Any named individuals the user wants covered (executives, board members, alleged affiliates) — scoped strictly to their disclosed professional/corporate role; see the companies-not-people scope guardrail above

3. **Naming-collision check — mandatory, do this before any other research.** Climate-intervention company and organization names collide often (an illustrative worked case — see `references/worked-example-halcyon-dossier.md`: "KICS" is used by both the Kestrel Institute for Climate Strategy and the Canadian Keystone Institute for Climate Solutions; "Halcyon Aerosol Systems" the SRM startup is unrelated to the Canadian public company "Halcyon Solar Energy," ticker HALCX). Before running any search:
   - Search the exact company name plus 1-2 disambiguators (industry, HQ city, founder name if known)
   - Note any similarly-named entities found and flag them explicitly in the dossier so a reader doesn't conflate them
   - If an allegation or filing references an acronym or short name (e.g., "KICS"), resolve which full entity it actually refers to and state that resolution explicitly — never pass an ambiguous acronym through unresolved

4. **Route each dossier facet to its best source.** This mirrors `case-research`'s routing-table pattern — one row per facet, a primary source and a fallback:

   | Dossier facet | Primary tool/skill | Fallback |
   |---|---|---|
   | A. Litigation / government investigations | `case-law-search_search_cases`, `case-law-search` | web_search (news, court-record aggregators) |
   | A. National permitting / field-test approval or denial | `/climate-intervention-governance:permitting-scanner` (sibling skill, built in this run) | web_search (national environmental-agency permit portals) |
   | A. Multilateral-instrument applicability (CBD moratorium, ENMOD, London Protocol) | `/climate-intervention-governance:multilateral-instrument-tracker` (sibling skill, built in this run) | web_search |
   | B. US federal lobbying disclosures (LD-1/LD-2) | `case-law-search_search_lobbying_disclosures` (LDA.gov client, built in this run — see tool-name note above) | web_search (lda.senate.gov manual search, opensecrets.org) |
   | C. Funding / cap table (US private company) | `case-law-search_sec_full_text_search` / `case-law-search_search_sec_filings` for **Form D** exempt-offering notices (discloses raise amount, exemption type, related persons — not valuation or full cap table) | web_search (Crunchbase company profile, press releases, PitchBook mentions in press) |
   | C. Corporate registry status (Delaware or other) | web_search (Delaware Division of Corporations entity search, OpenCorporates.com) | note as manual-lookup-required if no free hit — do not fabricate a file number |
   | D. Permit / field-test status | same as A (permitting-scanner) — cross-reference, don't re-research | — |
   | E. Employee headcount trend / departures / whistleblower signal | web_search (news, public LinkedIn headcount figures, NGO campaign trackers, Glassdoor/Blind mentions) | none — this facet is web-search-only by nature; expect mostly `[S]` or absence-of-evidence results |

5. **For each facet, work the sources and record, per claim:**
   - The claim, stated precisely (not compressed to the point of losing the qualifier — "alleged," "reported," "the company disputes this" all matter)
   - Full citation/source (outlet, date, filing number, docket number)
   - Provenance tag (plugin standard) + confidence tag (4-tier, above)
   - Whether the company has made any on-record response, and if so, what it said
   - If a claim cannot be corroborated after a genuine attempt, say so explicitly — do not silently drop it, and do not silently upgrade a `[S]` to `[V]` because it "seems plausible"

6. **Absence-of-evidence discipline.** For each facet, explicitly search for the *negative* finding, not just the positive one: "no lawsuit found," "no permit application found in any country," "no employee departures found." An absence-of-evidence finding is itself a data point and belongs in the dossier with the same rigor as a positive finding — state what was searched, not just that nothing turned up (a null result from a narrow search is not the same as "nothing exists").

7. **Build the claims/allegations inventory** — this reuses `regulatory-gap-analysis`'s gap-matrix pattern, adapted from compliance gaps to contested claims:

   | # | Claim | Facet | Source | Provenance | Confidence | Company response | Status |
   |---|---|---|---|---|---|---|---|
   | C-001 | [claim, precisely stated] | [A-E] | [outlet/filing, date] | `[tag]` | `[V/S/D/I]` | [quote or "none found"] | [open / refuted / unresolved / no corroboration found] |

8. **Citation verification pass** — apply `citation-verification`'s discipline to every source cited in the inventory: does the source actually say what the dossier claims it says (not a paraphrase drift, not dicta mistaken for a holding, not a headline that overstates the body text)? Produce the verification table and confidence summary in that skill's format (verified / user-provided / model-knowledge counts, overall reliability score).

9. **Three-perspective adversarial synthesis.** Steps 4-8 gather and verify facts; this step stress-tests how those facts get *read*, which is exactly where a single-pass dossier tends to drift one-sided — favorable framing creeps in when a drafter unconsciously credits the company's own account, unfavorable framing creeps in when advocacy sources are simply the loudest hits in a search. Run the completed claims/allegations inventory through three deliberately adversarial passes over the same evidence. No new fact-gathering happens in this step — every argument below must trace back to a `C-###` row in the inventory; if an argument needs a fact that isn't in the inventory yet, add it there first, sourced and confidence-tagged, before using it here.

   1. **Advocate.** Per facet (A-E), build the strongest good-faith case that exposure is low or well-managed: credit disclosed/on-time filings, separate formal action (complaint, opened investigation, enforcement letter) from advocacy commentary or press allegation, cite precedent where a comparable allegation didn't escalate, and pre-empt the Adversary's likely reading. Tag each argument `ADV-001`, `ADV-002`, etc., with a strength score (Strong 8-10 / Moderate 5-7 / Weak 1-4).
   2. **Adversary.** Per facet, build the strongest good-faith case that exposure is material or underappreciated: surface procedural near-misses (missed filings, publicly backtracked plans, unresolved single-source allegations), treat an absence-of-evidence finding as a research-scope statement rather than a clearance, and contest each Advocate argument directly where the evidence allows. Tag each argument `OPP-001`, `OPP-002`, etc., with a severity score (Critical 8-10 / Significant 5-7 / Minor 1-4).
   3. **Judicial Analyst.** Weigh each ADV/OPP pair neutrally — the one place in this skill where even-handedness is a hard product requirement, not just good practice, since the same dossier may be read by the company itself and by its critics. Per facet, name the swing factor (the single fact or filing that would flip that facet's rating if it surfaced) and assign a probability, `P(Material) + P(Immaterial) = 1.0`, as a point estimate rather than a hedge range. Roll the five facet-level probabilities into one **Composite Exposure Rating: Low / Moderate / Elevated / High**, driven by the weakest link (the highest-`P(Material)` facet), not a simple average — name that critical-path facet explicitly.

   Format the two synthesis tables consistently with this skill's other tables:

   | Facet | Argument ID | Strength/Severity | Confidence tag | Basis |
   |---|---|---|---|---|
   | [A-E] | [ADV-### or OPP-###] | [1-10 + label] | `[V/S/D/I]` | [one-line basis, tied to a `C-###` row] |

   | Facet | P(Material) | P(Immaterial) | Swing factor | Confidence |
   |---|---|---|---|---|
   | [A-E] | [0.00-1.00, point estimate] | [1.0 - P(Material)] | [the fact/filing that would flip this facet's rating] | `[V/S/D/I]` |

   This synthesis sits on top of the claims/allegations inventory — it does not replace it, and it introduces no evidence steps 4-8 didn't already surface.

10. **Produce the dossier**, in this order:
   1. RESEARCH NOTES — NOT LEGAL ADVICE header (verbatim, above)
   2. Company identity & naming-collision check
   3. A. Regulatory/legal action status
   4. B. Lobbying activity
   5. C. Funding & cap table
   6. D. Permit/field-test status
   7. E. Employee/whistleblower signal
   8. Claims/allegations inventory (full table)
   9. Citation verification summary + reliability score
   10. Adversarial synthesis — argument map (Advocate vs. Adversary, by facet)
   11. Probability assessment + Composite Exposure Rating
   12. Reviewer note (plugin standard format)

   **Reviewer note** (same shape as the rest of the plugin):
   > **⚠️ Reviewer note**
   > - **Sources:** [which tools/skills actually returned results vs. were unavailable]
   > - **Facets covered:** [A-E] · **Facets with no corroborated findings:** [list]
   > - **Confidence mix:** [N `[V]` / N `[S]` / N `[D]` / N `[I]`]
   > - **Naming collisions flagged:** [list, or "none found"]
   > - **Currency:** [dossier reflects sources as of [date] — a live company can change status the same day]
   > - **Before relying:** [specific verification steps the reader should take before external use — e.g., "confirm the LDA fee figure directly against lda.senate.gov"]

11. **Reference the worked example.** `references/worked-example-halcyon-dossier.md` in this domain shows exactly what this skill's output looks like end-to-end, using the already-completed Halcyon Aerosol Systems research as the case study. Point new users there before their first run.

12. **Offer next steps:**
    > **What next?**
    > 1. **Deep dive** — full case-law/filing pull on any single claim in the inventory (routes to `/cross-border-wealth:case-research` for opinions, `case-law-search_get_sec_filing` for filings)
    > 2. **Re-run a facet** — re-check one facet only (e.g., just lobbying) for a currency refresh
    > 3. **Monitor** — set up recurring re-checks for this company (feeds an Agent Subscription if connected)
    > 4. **Compare** — run the same dossier on a second company for a side-by-side
    > 5. **HTML report** — formatted dossier with linked citations, using `../../cross-border-wealth/references/report-template.html` as the base
    > 6. **Something else**

## Guardrails specific to this skill

- **Never state an unresolved allegation as fact.** "X alleges Y" and "Y is true" are different sentences; this skill only ever writes the first unless `[V]` is met.
- **Never resolve a `[D]` disputed claim on the dossier's own authority.** State both positions and their sources; let the reader (and, where relevant, counsel) weigh them.
- **Never conflate similarly-named entities.** The naming-collision check in step 3 is not optional.
- **Never invent a filing number, docket number, or dollar figure.** If a widely-reported figure cannot be re-verified against a primary source in this pass, say so explicitly and name the primary source the reader should check (matching how the source research for this skill flagged its own unverified lobbying-fee figure — see the worked example).
- **This skill does not accuse.** It reports what is publicly known, with confidence tags. Editorializing about whether a company "is guilty of" anything is out of scope and must not appear in dossier output.
- **Companies, not people.** This skill dossiers the company; named individuals appear only in their disclosed professional capacity, sourced and confidence-tagged like everything else. Never build out personal-life detail, family information, or a psychological/persuasion-targeting profile of a named individual — see the Scope guardrail near the top of this skill.
- **The synthesis stage adds no new facts.** Every `ADV-###` / `OPP-###` argument in step 9 must trace back to a `C-###` row in the claims/allegations inventory. A fact that first appears inside an argument card instead of the inventory hasn't been sourced or confidence-tagged, and doesn't belong in the dossier.
