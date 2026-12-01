---
name: patent-landscape-mapper
description: >
  Search Google Patents, Espacenet, and USPTO Patent Public Search for a solar
  geoengineering / climate-intervention technology's patent family. Maps
  assignees, priority dates, jurisdictional coverage, and claim scope, then
  flags concentration/monopolization risk. Aware of the field's known small
  size (~6 relevant patent families per the 2018 baseline study), the
  2011-2012 SPICE patent conflict-of-interest precedent, and the unadopted
  Reynolds et al. voluntary patent-pledge/research-commons proposal. Not a
  freedom-to-operate (FTO) opinion.
argument-hint: '[technology or technique | company/assignee name | "map the SRM patent landscape" | --refresh]'
tools:
  - web_search
  - web_fetch
  - case-law-search_search_patents
categories:
  - intellectual-property
  - competitive-intelligence
version: 0.1.0
---

# /patent-landscape-mapper

Maps the patent family for a solar radiation management (SRM) technology or a specific company's SRM filings, then assesses whether the field is concentrating around one or two assignees in a way that could let a single patent holder gate the practical deployment path. The field is unusually small and unusually old at the top (a 1991 Hughes Aircraft patent is still the most-cited prior art) — that combination of *small* and *foundational* is exactly what makes concentration risk worth checking on every run, not just once. This is not a hypothetical concern borrowed from another industry: the 2011-2012 cancellation of the UK's SPICE stratospheric field trial, after two of its own researchers turned out to hold a pending patent on the trial's own delivery mechanism, is a real, documented instance of exactly this risk materializing (methodology in step 7).

## RESEARCH NOTES — NOT LEGAL ADVICE

> This skill produces a **patent landscape map**, not a legal opinion. In particular, it is **NOT**:
> - a **freedom-to-operate (FTO) opinion** — whether a specific planned activity would infringe a specific claim requires claim-by-claim analysis by a registered patent attorney/agent, in each jurisdiction of planned activity, against the current file-wrapper prosecution history. This skill's output is a starting map for that engagement, not a substitute for it.
> - a **patentability or validity opinion** — this skill does not assess whether a claim is novel, obvious, or would survive an invalidity challenge.
> - an **antitrust/competition-law conclusion** — "concentration risk" flags here are an IP-landscape signal (how many hands hold the live, broad claims), not a finding of unlawful monopolization under any jurisdiction's competition law. That determination requires competition counsel.
>
> Patent status changes continuously (grants, abandonments, oppositions, term expiry, licensing). **Re-run the search before relying on any result** — do not reuse a prior run's output as current status. Every claim below is tagged `[Source][Confidence]` per the plugin's confidence taxonomy (`references/guardrails.md`): **[V]**erified/multi-source, **[S]**ingle-source, **[D]**isputed/contested, **[I]**nferred/analytical.

## Instructions

1. **Load practice profile.** Read `~/.claude/plugins/config/legal-engineering/climate-intervention-governance/CLAUDE.md` for the user's role, jurisdictions of interest, and risk posture, if populated.

2. **Determine the query.** From $ARGUMENTS:
   - **Technique search:** "map SAI dispersal-aircraft patents" / "marine cloud brightening nozzle patents" → search by technology description
   - **Assignee search:** "what has Halcyon Aerosol Systems filed?" / "Hughes Aircraft geoengineering patents" → search by applicant/assignee
   - **Landscape refresh:** "map the SRM patent landscape" / `--refresh` → re-run a full-field scan against the known-field baseline (step 3) and report what's new since the last check
   - **Concentration check:** "is [assignee] cornering [technique]?" → run the full search, then weight step 6 heavily

   This skill's remit is **solar radiation management (SRM/solar geoengineering)** — stratospheric aerosol injection (SAI), marine cloud brightening (MCB), cirrus cloud thinning, space-based sunshades. Carbon dioxide removal (CDR) patents (direct air capture, ocean alkalinity enhancement, enhanced weathering) are a different, much larger and more active patent field — searchable with the same method below, but flag explicitly when a query crosses into CDR so the small-field framing in step 3 isn't misapplied to it.

3. **Load the known-field baseline before searching.** The SRM patent field is small enough that a prior baseline is worth checking every result against, not just accepting as still-current:

   | Family / lead document | Assignee | Priority / grant | Technique | Status (verify live) | Tag |
   |---|---|---|---|---|---|
   | US 5,003,186, "Stratospheric Welsbach seeding for reduction of global warming" | Hughes Aircraft Co. | Filed 1990, granted 26 Mar 1991 | SAI — metal-oxide (Welsbach) particle seeding | Expired (term long lapsed); underlying method now effectively public domain | [web search][V] — Google Patents, Justia Patents, and the Wikipedia "Welsbach seeding" article independently agree on number, assignee, and date |
   | US 2010/0127224 A1, "Atmospheric injection of reflective aerosol for mitigating global warming" | Ryan Neff (individual filer; no corporate assignee) | Priority 30 Sep 2008; filed 30 Sep 2009; published 27 May 2010 | SAI — silica-based aerosol (diatomaceous earth / fumed silica particles, ~5nm-10µm) | Abandoned 2012 (failure to respond to a USPTO office action); no claims ever granted | [Google Patents][V] — publication record and abandonment status cross-checked |
   | US 9,363,954 B2 (WIPO family WO2011073650A1), "Atmospheric delivery system" | Davidson Technology Ltd (inventors Peter Davidson, Hugh Hunt, Christopher Burgoyne) | Filed 15 Dec 2010; granted 14 Jun 2016 | SAI delivery apparatus — tethered balloon/dirigible + hose/conduit dispersing particles (incl. titanium dioxide) | Granted; in-force status/jurisdictional scope not independently re-confirmed this session | [Google Patents][V] on the patent record — **the SPICE conflict-of-interest patent, see step 7** |
   | WO2022186970A1 / EP4301126A1 (granted EP4301126B1, 29 Jan 2025), "Method of geoengineering to reduce solar radiation" | **Eastman Kodak Co.** | Priority 2 Mar 2021; filed 14 Feb 2022 | SAI — engineered porous polymer particle (non-sulfate) | EP granted and active; confirm US/other-jurisdiction status at runtime | [Google Patents][V] — WO and EP family records cross-checked, consistent dates |
   | Remaining unidentified families from the 2018 baseline's "six relevant" count | Not independently identified by publication number this session | — | The 2018 study's own breakdown is five SAI + one MCB family; none of the four SAI families named above have been confirmed as filling that MCB slot | — | not asserted — do not fabricate a publication number; re-pull the source paper before naming further families |
   | Halcyon Aerosol Systems — one patent application filed | Halcyon Aerosol Systems | Reported 2026; grant status unconfirmed | Unspecified (not identified in prior research) | Unconfirmed — re-search by name at runtime | `knowledge://audits/2026-07-21-albedo-srm-governance-research.md`[S] |

   **The "~6 relevant patent families" figure.** Reynolds, Contreras & Sarnoff, "Intellectual property policies for solar geoengineering," *WIREs Climate Change* (2018) [Wiley/SSRN/author site cross-checked][V], examined USPTO and international records and found 33 candidate international patent families, of which 13 were abandoned, 5 had expired, and 17 covered space- or surface-based techniques regarded as infeasible at scale — leaving **six** patent families judged actually relevant to SRM exploitation (four issued, two pending; five on stratospheric aerosol injection, one on marine cloud brightening). Treat "six" as **this 2018 study's count, not today's** [I] — the Kodak filing above post-dates it outright. Two of the newly-named families above plausibly sit inside that 2018 count rather than beside it: the Davidson/Hunt/Burgoyne delivery patent (granted 2016) is consistent with one of the study's "four issued" families, and the Neff application (abandoned 2012) more likely falls in the study's excluded 13-abandoned bucket than in its six — neither mapping is confirmed against the paper's own named list, which this session has not retrieved in full text, so hold both **[I]**. A newer overview, Ramos & Santos, "Are Climate Geoengineering Technologies Being Patented? An Overview," *Climate* 13(4):77 (MDPI, Apr 2025), exists and reportedly covers SRM patents including filings by large oil-producer corporations [web search][S] — its full text was not retrieved this session (paywalled/blocked on the attempted fetch); **pull it directly before quoting a current family count.**

   **The Reynolds patent-pledge / research-commons proposal.** The same 2018 paper (plus its 2016 precursor, "Solar Climate Engineering and Intellectual Property: Toward a Research Commons") proposes a **voluntary**, non-state "research commons": participants pledge to limit IP acquisition and to license commons-relevant patents on reasonable terms, in exchange for shared access to pooled data and patents [V — existence and mechanics, multiple independent sources]. As of this research, **no company, state, or research consortium has been identified as having formally adopted the pledge** [I — absence-based, re-check at runtime rather than assume it stays true]. Practical implication for this skill: never credit an assignee with "open" or "pledge-aligned" IP practice on the strength of the proposal existing — check for that specific assignee's own public commitment, and flag as unconfirmed if none is found.

   **Classification shortcut.** SRM/weather-modification patents cluster under CPC **A01G15/00**, "Devices or methods for influencing weather conditions" [V — CPC hierarchy + consistent classification on Google Patents results]. Filtering by this code plus SRM-specific keywords is a faster first pass than keyword search alone, but it is over-inclusive (cloud seeding for rainmaking shares the same code) — always add a technique keyword filter.

4. **Search protocol.** `case-law-search_search_patents` (this plugin's shared westlaw-mcp server) is now the primary lookup for Google Patents — free, no key, structured results (title, snippet, priority/filing/publication/grant dates, inventor, assignee, publication number, direct PDF link), with `inventor`/`assignee`/`country`/`before`/`after`/`status`/`patent_type` filters plus a `publication_number` exact-match mode. It can return a retryable rate-limit error after rapid repeated calls — that's the endpoint's own documented behavior (Google's automated-query interstitial), not a bug; back off rather than treating it as a dead source. No dedicated MCP tool exists for Espacenet or USPTO Patent Public Search — use `web_search` / `web_fetch` directly against those two. Run all three sources; they disagree often enough (family grouping, legal-status lag) that a single source is not sufficient for anything load-bearing:

   | Source | URL | Strength | Weakness |
   |---|---|---|---|
   | Google Patents | patents.google.com | Fastest full-text search; forward/backward citation graph surfaces white space and blocking patents; "Also published as" shows the family at a glance | Legal-status field lags the issuing office; not authoritative for current prosecution state |
   | Espacenet | worldwide.espacenet.com | EPO's INPADOC patent family is the standard cross-jurisdiction family definition; has a dedicated "Legal status" event log per member | UI less full-text-search-friendly than Google Patents |
   | USPTO Patent Public Search | ppubs.uspto.gov/pubwebapp (replaced PatFT/AppFT/PubEAST/PubWEST, no login required) [uspto.gov][V] | Authoritative for US prosecution status and file-wrapper history | US-only; requires a PC/large-screen browser per USPTO's own current guidance |

   Search each source with: the technique in plain language, CPC A01G15/00 as a filter (step 3), and — for a landscape refresh — no assignee filter at all (to catch new entrants like Kodak, which would not appear under any "usual suspect" company search).

5. **Build the per-family record.** For every family found, capture:
   - Lead publication number + all family members (jurisdictions filed/published)
   - Assignee(s) — including any assignment-history change (original filer may differ from current holder)
   - Priority date, filing date, grant date (if any), current legal status per jurisdiction
   - Claim scope in plain language: does it claim a *composition* (e.g., a specific particle), a *method* (e.g., a dispersal technique), an *apparatus* (e.g., a delivery aircraft/nozzle), or *monitoring/measurement* only? Composition and method claims are the ones that can gate deployment; monitoring-only claims generally aren't a chokepoint.
   - Whether the claims, if enforced, would cover a *specific implementation* or the *general technique* — broad technique-level claims are the concentration-risk signal, not narrow implementation claims that competitors can design around.

6. **Concentration / monopolization risk assessment.** This is the skill's core output, not an afterthought. Tag each technique cluster (not each individual patent):

   - 🟢 **Fragmented** — no single assignee holds more than one of the live, technique-blocking claims in the cluster; multiple independent filers exist; and/or the foundational patent (e.g., Hughes Aircraft's seeding method) has expired into the public domain.
   - 🟡 **Watch** — a new or unexpected assignee has filed the first broad claim in an area with little prior filing history (the Kodak filing is a live example: first non-sulfate SAI particle-composition claim identified, by a company with no prior public SRM profile).
   - 🟠 **Concentrated** — two or fewer assignees hold live, unexpired, broadly-drafted claims covering a specific deployment method or composition in the jurisdiction(s) that matter to the user's question, and no substitutable public-domain or expired alternative was identified.
   - 🔴 **Single point of control** — one assignee's live, unexpired, broadly-drafted claims would, if enforced, block essentially the entire practical implementation path for the technique in a major jurisdiction (US/EU/China), and no research-commons pledge, license-of-right declaration, or public dedication by that assignee was found.

   For every 🟠 or 🔴 tag, explicitly check and state: (a) whether the assignee is publicly known to have made any open-licensing or pledge commitment (see step 3 — do not assume the Reynolds proposal covers them), (b) whether the claim has been opposed, challenged, or invalidated anywhere, (c) how much of the family's term remains before expiry moots the concern, (d) whether the concentration traces to the same individuals holding both a foundational technique patent and its practical delivery-mechanism patent — the SPICE fact pattern detailed in step 7.

7. **SPICE-pattern conflict-of-interest check.** Run this for every company, project, or named researcher this skill maps, not only when a query explicitly asks about conflicts of interest — it is a documented failure mode in this exact field, not a hypothetical:

   In 2010, two members of the UK-based SPICE (Stratospheric Particle Injection for Climate Engineering) research consortium — Peter Davidson and Hugh Hunt, joined on the filing by Christopher Burgoyne — filed the patent application that granted as US 9,363,954 B2, "Atmospheric delivery system" (Davidson Technology Ltd; see step 3 table), claiming the tethered balloon/hose delivery mechanism that SPICE's own publicly-funded outdoor field trial was built to test. When the pending filing came to light, it was flagged as a conflict between two of the project's own researchers' private IP position and the publicly-funded, multi-institution project they were part of running — and the field-trial component of SPICE was cancelled in 2012, with the patent conflict reported as a material factor in that decision. [S] — reported independently by Geoengineering Monitor, Scientific American, and phys.org; carried forward from prior research on this domain rather than independently re-fetched this session — re-verify before upgrading to [V].

   For any company, project, or researcher in scope, check and report:
   - Does any named researcher, founder, or technical lead hold — or have a pending application for — a patent reading on the delivery mechanism, particle composition, or method that their own project or trial is testing or proposes to test?
   - How does the filing date relate to the project's public-disclosure timeline? A filing that predates public knowledge of the project is the SPICE fact pattern; a conflict disclosed publicly before the project proceeds is a materially different, lower-severity situation.
   - Did the project have a funder (government grant, multilateral body, university) with a conflict-of-interest disclosure policy that would have required the filing to be disclosed — and was it?
   - State the result either way. "No SPICE-pattern conflict found" is itself a reportable finding, not a null result to omit — and it means "not found in this pass's search," not "does not exist."
   - This check reports a documented, dated fact pattern (who, what patent, what project, what date) against the one confirmed precedent in this domain. It is not an accusation, and the output must not imply wrongdoing beyond what the SPICE case itself establishes.

8. **State what wasn't checked.** Every landscape map should end with an explicit list: which sources were searched, which were not (e.g., a national patent office outside the big three that a specific jurisdiction of interest requires), and which claim-scope calls are the skill's plain-language reading rather than a patent attorney's construction.

9. **Offer next steps:**

   > **What next?**
   > 1. **Assignee dossier** — hand the assignee off to `/climate-intervention-governance:company-exposure-dossier` for the full regulatory/legal/lobbying/funding picture, with this run's IP facet as one input (reference by intended path; if that skill isn't present in a given install, say so and stop at the patent facet)
   > 2. **Refer for FTO opinion** — this skill's map is the starting point; a formal freedom-to-operate opinion needs registered patent counsel in [jurisdiction]
   > 3. **Track going forward** — re-run this search on a cadence and diff against this run's family list
   > 4. **Cross-check against the permitting picture** — `/climate-intervention-governance:permitting-scanner` for the named jurisdiction(s): does a concentration finding change who's positioned to deploy if that jurisdiction opens a permitting pathway?
   > 5. **HTML report** — patent family map with citation graph and concentration heat-tags
   > 6. **Something else**

## Verification

Every patent number, assignee, date, and status claim is verified via `web_search`/`web_fetch` against at least one of the three sources in step 4 before being included, tagged `[Source][Confidence]` per the plugin's four-tier taxonomy. Do not carry forward a prior run's legal-status determination — patent status is exactly the kind of fact that goes stale silently (a "pending" application can grant, abandon, or be withdrawn between runs). Where a source (like the 2025 Ramos & Santos overview in step 3) could not be fully read this session, say so explicitly rather than paraphrasing a search-snippet as if it were the verified full text.

The Ryan Neff (US 2010/0127224 A1) and Davidson/Hunt/Burgoyne (US 9,363,954 B2) family records and the SPICE conflict-of-interest narrative in step 7 were added to this skill from a prior, separately-conducted research pass on this domain, not independently re-verified via `web_search`/`web_fetch` in the session that integrated them here — re-confirm the patent records against Google Patents and the SPICE narrative against its three cited outlets (Geoengineering Monitor, Scientific American, phys.org) before treating either as freshly verified rather than carried-forward.
