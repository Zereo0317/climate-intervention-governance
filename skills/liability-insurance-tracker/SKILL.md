---
name: liability-insurance-tracker
description: >
  Monitors whether SRM/solar-geoengineering liability cover exists, is being
  scenario-modeled, or remains unpriced — via trade press (Artemis.bm,
  Reinsurance News, Insurance Day), reinsurer public research (Swiss Re SONAR,
  Lloyd's Futureset, Munich Re Geo Risks), and academic liability/parametric-
  insurance literature. Free/WebSearch monitoring tier; the market-gap this
  tracks is the strongest underserved paid-demand signal found in the
  Albedo governance research. Not an underwriting or pricing tool.
argument-hint: '["full scan" | insurer/reinsurer name | "market gap check" | company name | jurisdiction | segment name]'
tools:
  - web_search
  - web_fetch
  - case-law-search_search_sec_filings
  - case-law-search_sec_full_text_search
categories:
  - insurance
  - monitoring
version: 0.1.0
---

# /liability-insurance-tracker

Tracks the state of the market for SRM (solar radiation management / solar-geoengineering) liability insurance and reinsurance — because as of this writing **no such market exists yet**, and that absence is itself the finding worth monitoring, not a dead end.

> ⚠️ **RESEARCH NOTES — NOT LEGAL, INSURANCE, OR ACTUARIAL ADVICE**
> Generated: [date] | Domain: Climate-Intervention Governance (SRM/Geoengineering) | Scope: liability & insurance/reinsurance market-status monitoring
> This skill tracks whether SRM/geoengineering liability coverage exists, is being scenario-modeled, or remains unpriced. It does **not** price risk, does **not** recommend a coverage position or placement, and its output is **not legal, insurance, or actuarial advice**. This is a fast-moving, disputed, soft-law-adjacent domain (see Confidence Tagging below) — a stale or wrong "no coverage exists" / "X now covers this" claim is liability-adjacent if a reinsurer, law firm, or SRM company relies on it. Review any finding with qualified legal and insurance/actuarial counsel before acting on it.

## Why this is the skill it is (read before running)

This is a genuinely novel domain for this plugin — nothing in `cross-border-wealth` (DAC6/CRS/FATCA/Pillar Two) or `legal-pathways` (licensing/immigration) covers insurance or reinsurance market structure at all, so there is no adjacent skill to extend. It is built as a **monitoring-tier** skill: everything it does runs on free `web_search`/`web_fetch` against public trade press, insurer/reinsurer public research, and open academic literature, plus free SEC EDGAR full-text search against US-registrant filings. It is explicitly **not** an underwriting-grade tool — see [Upgrade Path](#upgrade-path-documented-not-built-underwriting-grade) for what that would require.

**The market-gap signal this exists to track** (per `knowledge://audits/2026-07-21-albedo-srm-governance-research.md`, §4): *"No law firm found marketing an SRM/geoengineering practice group. No reinsurer found with a standing SRM-liability product — trade press says insurers are 'quietly preparing.' This is the strongest underserved paid-demand signal identified [in the whole Albedo research]."* This skill exists to keep that finding current, not to file it away as a one-time data point — the day a real product appears (or a reinsurer publicly declines to write one) is itself a signal worth surfacing immediately.

## Confidence Tagging (4-tier — use for every claim)

This domain needed a finer-grained tag set than the plugin's existing 8-value citation-provenance list (`[Westlaw]`, `[web search — verify]`, `[model knowledge — verify]`, etc. — see `references/guardrails.md` in `cross-border-wealth/`) because so much of the source material is contested, advocacy-authored, or single-outlet trade press. Tag every factual claim in this skill's output with **both**: the standard provenance tag *and* one of these four:

| Tag | Meaning | Example in this domain |
|---|---|---|
| **[V]** Verified / multi-source | Confirmed by 2+ independent sources, or pulled directly from a primary-source document (insurer's own report, court filing, regulator text) | Swiss Re's own SONAR report, fetched directly from swissre.com |
| **[S]** Single-source | Reported by exactly one outlet/document, not yet independently corroborated | A single trade-press article naming an insurer's internal stress-test, with no second outlet or primary confirmation found |
| **[D]** Disputed/contested | Sources actively conflict, or a claim is advocacy framing presented as settled fact | An NGO asserting SRM is legally "uninsurable" as a matter of doctrine — that's argument, not a holding |
| **[I]** Inferred | No source affirmatively states this; it's a reasonable inference from an absence of hits | "No standing SRM liability product exists" inferred from a clean search sweep across all seed sources, not from any source that says "we confirmed zero insurers offer this" |

Write tags as `[S, web search — verify]` when combining both systems. **Never silently drop the tag when passing a finding to another skill or into a dossier** — this is the plugin's cross-skill severity floor applied to confidence, not just risk severity.

## Instructions

1. **Load practice profile.** Read `~/.claude/plugins/config/legal-engineering/climate-intervention-governance/CLAUDE.md`. If not populated, proceed with a general scan and note that findings aren't yet scoped to a specific client/matter.

2. **Scope the run** from `$ARGUMENTS`:
   - **"full scan"** (default if no argument) — sweep all seed sources below for anything published since the last run (or the last 90 days if no prior run is recorded).
   - **Insurer/reinsurer name** (e.g. "Swiss Re", "Lloyd's", "Munich Re") — deep-dive that entity's public SRM-related output only.
   - **"market gap check"** — the fast path: answer only "does a standing SRM liability product exist anywhere, yes/no, as of today" with the strongest available sourcing. This is the check to run before quoting the market-gap thesis externally (e.g. in a pitch or dossier).
   - **Company name** (e.g. "Halcyon Aerosol Systems") — check whether that specific SRM company discloses any liability coverage, indemnification structure, or named insurer relationship in its own public materials (deployment framework, white papers, funding announcements, permit filings).
   - **Jurisdiction** — narrow to insurers/reinsurers/regulators domiciled in or regulating that jurisdiction (e.g. Lloyd's/UK, Bermuda-domiciled ILS capacity).
   - **Segment name** (e.g. "direct-operator", "D&O", "products liability", "sovereign", "parametric", or the carbon-market guardrail itself) — deep-dive one exposure type from the six-segment taxonomy in step 3 across all seed sources, instead of sweeping the whole market. Use this scope when the question is inherently segment-specific (e.g. "would our D&O policy already exclude this" is a different question from "does any SRM liability market exist at all").

3. **Segment the exposure — six distinct types, not one undifferentiated market.** SRM liability isn't a single yes/no question; it's several exposures that would each need separate underwriting logic, separate causation analysis, and separate evidence. Track each independently — a status change in one segment does not imply a status change in another. (This corrects an earlier limitation of this tracker, which classified "the market" as one state and, in doing so, quietly collapsed a candidate product design into what should have been a maturity signal instead — see step 4.) The six:

   | Segment | What it would actually cover | Where the evidence currently points |
   |---|---|---|
   | **(a) Direct-operator liability** | Third-party bodily-injury, property, or agricultural-damage claims against an SRM operator arising from its own stratospheric aerosol injection or marine cloud brightening activity. | This is the segment the InsuranceNewsNet baseline (22 Aug 2025, cited in the table in step 6) actually describes: Lloyd's, Swiss Re, and Munich Re "quietly preparing," not underwriting `[V]`. Causation attribution — tracing a specific harm to a specific operator's plume — is the named blocker in industry commentary `[S — attributed to a named expert in trade press, not independently corroborated this pass]`. |
   | **(b) Directors & officers (D&O)** | Board/executive liability for an SRM company's own deployment decisions — distinct from the operator's direct third-party exposure in (a). | No SRM-specific D&O product identified in any source reviewed. If written at all today, it would most likely sit inside a general D&O policy carrying SRM-specific exclusions rather than a bespoke line — that's a reasonable inference, not a confirmed underwriting practice `[I]`; flag `[review]` before treating it as fact. |
   | **(c) Products / supply-chain liability** | Claims against hardware manufacturers and suppliers in the deployment chain — dispersal-aircraft or balloon operators, particle/aerosol suppliers, sensor and monitoring vendors. | No evidence found in either direction. This is the thinnest-researched segment of the six; log it as an open gap each run rather than defaulting it to 🔴 by assumption. |
   | **(d) Sovereign / transboundary liability** | A state's liability to another state (or to an affected population) for cross-border SRM harm — monsoon disruption, drought attribution, downstream agricultural loss. | Live in the state-responsibility / customary-international-law discourse (the 23 Jul 2025 ICJ Advisory Opinion is the anchor event), but that's a *legal-liability* question, not an *insurance-market* one — no insurance or reinsurance product addresses it today. Track the legal doctrine itself in this plugin's international-law/ICJ skill; don't duplicate that analysis here. |
   | **(e) Parametric-alternative risk-transfer products** | Not liability insurance at all — a proposed structure where a deploying state or operator pre-funds index-triggered payouts (tied to a physical/meteorological index) so a claimant is compensated without proving causation. | Exists only as an academic design proposal — the *Global Policy* (Wiley) paper already in this skill's Coverage-Status table in step 6, modeled on the Pacific Catastrophe Risk Assessment and Financing Initiative — not as a fielded product. A real-world pilot of this design would upgrade *this segment's* status only; it would not by itself move (a)-(d). |
   | **(f) Guardrail — carbon-market insurance is not this** | Nothing — this row exists to rule a lookalike *out*, not to describe coverage. Voluntary-carbon-market and carbon-removal insurance products (e.g. a Lloyd's coverholder's carbon-purchase-protection cover) are real, live, and bindable today, for an entirely different technology and risk: carbon-credit non-delivery, not solar-radiation-management harm. | Flagged explicitly because it's the easiest research mistake in this domain: a trade-press or web search for "geoengineering insurance" or "climate intervention cover" will surface carbon-market products that have nothing to do with SRM. **Never log a carbon-market insurance hit as evidence for segments (a)-(e), and never let one drive this skill's headline finding toward 🟢.** |

   Not every source maps cleanly to one segment — Swiss Re's SONAR report, for instance, frames SRM generically under a "climate intervention" theme without breaking it out by exposure type. Log those as spanning multiple segments ("cross-segment" in the Segment column of the table in step 6) rather than force-fitting them into one.

4. **Classify status per segment**, using this shared four-tier ladder applied independently to each of the six segments above rather than to "the market" as a whole:

   | Status | Meaning | Escalation |
   |---|---|---|
   | 🔴 **No product** | No standing policy, treaty, facultative cover, or bound structure found for this segment, and nothing beyond a bare proposal (see ⚪) either. This is the baseline finding for every segment as of 2026. | Routine — expected state; log the "still true" confirmation with date, per segment. |
   | 🟡 **Scenario-modeling / stress-testing** | A carrier, reinsurer, or market body is studying this segment's exposure as an emerging risk (SONAR-style report, Lloyd's Futureset scenario work, internal Geo Risks research) but is **not** underwriting or structuring it. | Routine — expected/growing state; note who, what venue, and whether the source frames the risk generically (as SONAR tends to) or ties it to this specific segment. |
   | ⚪ **Proposed / conceptual only** | A design or mechanism for covering this segment has been publicly floated — academic literature, an ILS structuring note, a policy proposal — but no carrier, cedant, or state has modeled, priced, or piloted it. | Routine — track as a leading indicator. This is where segment (e) sits today, but any of the other segments could independently reach this tier too; it's a maturity level, not a synonym for "parametric." |
   | 🟢 **Active underwriting / bound** | A carrier is actually writing cover for this segment, or a specific SRM company or state discloses it has obtained or structured such cover. | **HIGH PRIORITY** — this reverses the market-gap thesis for that segment specifically. Flag immediately, do not wait for the next scheduled digest. A 🟢 in one segment does not imply 🟢 elsewhere — update only the segment(s) actually evidenced, and preserve the others' independent status. |

5. **Seed sources to check every run** (trade press + primary reinsurer research + academic/legal literature + SEC filings — expand this list as new outlets surface, don't treat it as closed):

   ### Trade press (search each for "geoengineering", "solar radiation management", "SRM", "climate intervention liability", "stratospheric aerosol injection")
   - **Artemis.bm** (artemis.bm) — the ILS/catastrophe-bond/reinsurance-capital trade press named in this skill's brief. No dedicated SRM coverage was found in this pass's search sweep [I, web search — verify] — re-check each run; this outlet's beat (ILS structuring, cat bonds, alternative capital) is exactly where segment (e) — a parametric-SRM instrument — would first be reported if one launches.
   - **Reinsurance News** (reinsurancene.ws)
   - **Insurance Day** (insuranceday.com / Lloyd's List Intelligence)
   - **InsuranceNewsNet** — carried the most substantive single article found on this topic to date: "Why insurers are quietly preparing for geoengineering fallout," published **22 Aug 2025** [V — fetched and confirmed directly]. It names Lloyd's, Swiss Re, and Munich Re specifically and states explicitly: *"In the insurance space, no one is rushing to write a 'geoengineering liability' policy"* — industry is "quietly mapping the landscape," not underwriting. Treat this as the current baseline 🔴 confirmation for segment (a) (direct-operator liability) specifically until superseded — it doesn't by itself say anything about segments (b)-(e).
   - **Conflation check while reading trade press:** a "geoengineering insurance" or "climate intervention cover" search will sometimes surface voluntary-carbon-market or carbon-removal insurance stories instead of SRM stories — that's segment (f)'s guardrail territory (see step 3). Confirm an article is actually about solar-radiation-management/albedo-modification liability before logging it as a finding for any of segments (a)-(e).

   ### Reinsurer/market public research (check for new annual editions each run)
   - **Swiss Re Institute SONAR** (swissre.com/institute/research/sonar) — annual emerging-risk report. SONAR 2023 first flagged SRM explicitly under "Solar radiation management – risks from reversing climate change" (published 14 Jun 2023) [V, primary source]. SONAR 2025 continued the theme under a "climate change intensification" macro-theme among 16 tracked emerging risks [V, primary source — swissre.com/institute/research/sonar/sonar2025.html]. **Check for a SONAR 2026 edition on each run** — this is the single most citable primary-source touchpoint in the whole domain. SONAR frames the risk generically rather than by segment — log it as cross-segment evidence for the 🟡 status tier, not as proof about any one of (a)-(e) specifically.
   - **Lloyd's Futureset / Emerging Risks programme**, run with the **Cambridge Centre for Risk Studies** — scenario-based stress-testing of portfolios against climate-intervention shocks. Lloyd's flagged geoengineering insurability concerns as far back as 2008. [S — sourced via the InsuranceNewsNet secondary report above; the underlying Lloyd's/Cambridge publications were not independently pulled and fetched in this pass — re-verify against lloyds.com/news-and-insights/futureset before quoting externally.]
   - **Munich Re Geo Risks Research** group — discusses abrupt climate change and human-triggered weather alteration in terms the secondary source describes as reading "like thinly veiled geoengineering scenarios." [S — same caveat as above; not independently confirmed against a primary Munich Re publication this pass.]
   - **A.M. Best / S&P Global / Fitch** — check free press-release tiers only for any ratings commentary or special report mentioning geoengineering/SRM exposure. Paid reports are out of scope here (see Upgrade Path).

   ### Academic / legal literature (leading indicators of how coverage might eventually be designed or litigated)
   - "Parametric Insurance for Solar Geoengineering: Insights from the Pacific Catastrophe Risk Assessment and Financing Initiative," *Global Policy* (Wiley) [V, peer-reviewed]. Proposes index-triggered payouts (a parametric structure) as a way around the core underwriting obstacle — that harms from SRM would be genuinely difficult to attribute/price under conventional loss-based general-liability wording. This is the clearest concrete design proposal found for how segment (e) could eventually be structured. Classify any real-world pilot of this design as segment (e) moving ⚪→🟢 specifically — that alone would not move segments (a)-(d).
   - Horton, "Liability for Solar Geoengineering: Historical Precedents, Contemporary Doctrine" (NYU Environmental Law Journal) [V, law-review — legal doctrine, not market data, but frames what an insurer would actually be underwriting against: jurisdiction over atmosphere-scale harm, and whether harms are "accidental" (insurable) or "expected" (typically excluded under standard general-liability wording)].
   - Track any new law-review or working-paper output specifically addressing SRM liability attribution or insurability — this is a small, trackable literature, not a firehose.

   ### SEC filings — risk-factor disclosure language (10-K/20-F, US-registrant (re)insurers only)
   - **`case-law-search_sec_full_text_search`** — searches the actual body text of SEC filings, not just their metadata, so it can find risk-factor language naming "solar radiation management," "geoengineering," "stratospheric aerosol injection," or "climate intervention" inside a 10-K's or 20-F's Item 1A. This is a materially different kind of signal from trade press: a US-registrant (re)insurer naming SRM as a disclosed risk factor carries its own securities-law exposure for being wrong or incomplete, so it's a sturdier data point than a quoted executive in an article. Run this search every scan — a clean sweep is itself worth logging with a date, exactly the way the 🔴 baseline is logged elsewhere in this skill; a first hit anywhere would be a segment-specific finding significant enough to flag under step 4's HIGH PRIORITY escalation rule.
   - **`case-law-search_search_sec_filings`** — use this first to confirm you have the right entity/CIK for a named US-registrant (re)insurer before or alongside the full-text search. Catastrophe-exposed US-listed (re)insurers such as Everest Group, RenaissanceRe, Arch Capital, Axis Capital, or Argo Group are plausible candidates to check purely because they're SEC filers with climate/cat-risk books — their appearing in this list is not itself evidence they've disclosed anything about SRM; that has to come from an actual filing hit.
   - **Coverage limitation — state this plainly whenever this source is used:** SEC EDGAR only reaches SEC registrants. Swiss Re (SIX Swiss Exchange, FINMA-regulated) and Munich Re (Frankfurt, BaFin-regulated) do not file 10-Ks or 20-Fs and will never surface here no matter what they disclose elsewhere; Lloyd's is a marketplace of syndicates, not a single filer, so it has no consolidated filing either. A clean SEC EDGAR sweep means "the US-listed/SEC-registered slice of the industry hasn't disclosed this," not "the industry has said nothing" — don't let the two blur together in a finding.

   ### Company-specific angle
   - For any named SRM company (Halcyon Aerosol Systems is the verified working example in this domain's research — see `knowledge://audits/2026-07-21-albedo-srm-governance-research.md` §3), check its own public deployment framework, white papers, and funding disclosures for any mention of liability coverage, indemnification, or a named insurer relationship. **None found for Halcyon Aerosol Systems as of the last check (2026-07-21).** [I — absence-of-mention, not a source affirmatively denying coverage; re-check on every run since a company could disclose this at any time, e.g. as a condition of a government-collaboration deal.]

6. **Produce the Coverage-Status table** — the primary deliverable of every run, now with a Segment column so each finding is pinned to one of the six exposure types (or "cross-segment") from step 3:

   | Source | Date | Claim | Segment | State (🔴/🟡/⚪/🟢) | Confidence | Link |
   |---|---|---|---|---|---|---|
   | InsuranceNewsNet | 2025-08-22 | No insurer writing a standalone geoengineering-liability policy; Lloyd's/Swiss Re/Munich Re studying only | (a) Direct-operator | 🔴 | [V] | insurancenewsnet.com/innarticle/why-insurers-are-quietly-preparing-for-geoengineering-fallout |
   | Swiss Re Institute | 2023-06-14 | SONAR 2023 flags SRM as an emerging risk theme | Cross-segment | 🟡 | [V] | swissre.com/institute/research/sonar/sonar2023 |
   | Swiss Re Institute | 2025 | SONAR 2025 continues SRM/climate-intervention coverage among 16 emerging risks | Cross-segment | 🟡 | [V] | swissre.com/institute/research/sonar/sonar2025.html |
   | *Global Policy* (Wiley) | — | Parametric-insurance design proposed for SRM as an alternative to loss-based underwriting | (e) Parametric-alternative | ⚪ | [V] | onlinelibrary.wiley.com/doi/full/10.1111/1758-5899.12864 |

   (The rows above are this skill's own last-verified baseline as of 2026-07-23 — replace/extend on every run, never silently delete a row; if a source can no longer be re-confirmed, mark it `[stale — last confirmed YYYY-MM-DD]` rather than removing it. A first SEC EDGAR full-text-search sweep — hit or clean — has not yet been logged here; the next run that executes step 5's SEC filings check should add it as a new row rather than leaving the method undemonstrated.)

7. **State the headline finding plainly, then break it out by segment if the segments diverge.** After the table, one sentence: *"As of [date], no standing SRM/geoengineering liability insurance or reinsurance product has been identified in any of the six tracked segments; the market remains at the scenario-modeling stage. This confirms/updates the market-gap thesis in the Albedo business case."* — or, if a 🟢 finding surfaced, lead with that instead, name the specific segment it applies to, and mark it HIGH PRIORITY per step 4. If one segment's status differs from the rest (e.g. (e) sitting at ⚪ while (a)-(d) sit at 🔴), say so by name rather than flattening six independent findings back into one undifferentiated headline — that granularity is the reason this tracker moved to a six-segment model.

8. **Offer next steps:**
   > 1. **Company-exposure cross-reference** — if a specific SRM company is in view, hand this coverage-status finding to that company's dossier workflow (if run separately) so the "does this company carry liability cover" question is answered in one place, not two.
   > 2. **Segment deep-dive** — re-run the sweep scoped to one exposure type from step 3 (e.g. D&O specifically) when the underlying question is segment-specific rather than market-wide.
   > 3. **SEC EDGAR risk-factor re-sweep** — re-run `case-law-search_sec_full_text_search` for SRM/geoengineering language across US-registrant (re)insurer 10-K/20-F filings, and log the result — hit or clean sweep — as a new Coverage-Status row.
   > 4. **HTML tracker digest** — render the coverage-status table as a small dashboard, following this plugin's existing report-template pattern (`cross-border-wealth/references/report-template.html`) for visual consistency across the marketplace.
   > 5. **Re-run on a cadence** — this is a low-volume, slow-moving beat; monthly is enough given trade-press publishing frequency in this niche. A 🟢 finding in any segment is the one thing that justifies an out-of-cycle alert.
   > 6. **Something else**

## Upgrade Path (documented, not built): underwriting-grade

Everything above runs on free `web_search`/`web_fetch` against public trade press, public reinsurer research, and open academic literature, plus the free SEC EDGAR full-text search (`case-law-search_search_sec_filings` / `case-law-search_sec_full_text_search`) against US-registrant filings. That is enough to answer *"does a market exist, how is it evolving, and has anyone started disclosing it as a risk"* — it is **not** enough to price risk, assess a specific carrier's capacity, or model market share. Note the asymmetry: SEC EDGAR is free precisely because it's a disclosure record, not a market-data product — it tells you whether an insurer has *said* something, not what it would actually charge. An underwriting-grade version of this tracker would additionally need:

- **A.M. Best** — financial-strength ratings and market data on candidate cedants/reinsurers, to assess who actually has balance-sheet capacity to write a novel, atmosphere-scale liability line if one emerges.
- **Lloyd's syndicate-level data** (via Lloyd's Market Association / Lloyd's own paid data services) — to see syndicate-level capacity allocation and whether any syndicate has quietly opened a binder or line for climate-intervention risks, which would not necessarily surface in trade press before it does in syndicate filings.
- **S&P Global Market Intelligence** — reinsurance placement and treaty data, to detect a real placement before it's publicly announced.

None of these are wired into this skill. If a client engagement needs underwriting-grade output, say so explicitly and treat the free-tier findings above as the starting hypothesis to be tested against paid data, not as a substitute for it.

## Verification

Every claim in this skill's output is tagged with **both** a plugin-standard provenance tag and a 4-tier confidence tag (see [Confidence Tagging](#confidence-tagging-4-tier--use-for-every-claim)). Before this skill's output is used externally (a pitch, a dossier, a client-facing digest):

1. Re-run the "market gap check" scope to confirm the 🔴 baseline hasn't shifted since the cited date.
2. Re-fetch the Swiss Re SONAR page directly (don't rely on a cached summary) — it's the strongest primary source in this domain and the cheapest to re-verify.
3. For any `[S]`-tagged claim (currently: the Lloyd's and Munich Re specifics, sourced only via the InsuranceNewsNet secondary report), attempt to locate and cite the underlying primary publication before quoting the claim externally — this mirrors how the source knowledge doc itself flagged the Holland & Knight fee figure as needing direct verification before reuse.
4. Never present a `[D]` or `[I]`-tagged claim as settled fact in client-facing output — carry the tag through.
5. Before citing a "no coverage found" result for any of segments (a)-(e), confirm the underlying search didn't actually pick up a carbon-market or carbon-removal insurance hit instead — segment (f)'s guardrail exists because this specific conflation is the easiest mistake in the domain, and it would quietly invert this skill's headline finding if it slipped through into client-facing output uncaught.
