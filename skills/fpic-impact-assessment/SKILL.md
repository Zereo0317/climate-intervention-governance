---
name: fpic-impact-assessment
description: >
  Conduct a Free, Prior and Informed Consent (FPIC) impact assessment for a
  solar radiation management (SRM) / stratospheric aerosol injection (SAI)
  project — field experiment, feedstock/launch-site footprint, or deployment
  plan. Applies OHCHR / ILO Convention No. 169 / UNDRIP FPIC doctrine and the
  IFC Performance Standard 7 operational framework BY ANALOGY, because no
  settled FPIC-for-SRM legal doctrine exists. Every invocation must render
  the doctrinal-status warning below — this is a research/best-practice tool,
  not a compliance certification.
argument-hint: '[SRM project or site | experiment/deployment plan | "full assessment"]'
tools:
  - case-law-search_search_cases
  - case-law-search_unified_search
  - web_search
  - web_fetch
categories:
  - indigenous-rights
  - impact-assessment
version: 0.1.0
---

# /fpic-impact-assessment

Conducts a structured Free, Prior and Informed Consent (FPIC) impact assessment for a solar radiation management (SRM) or stratospheric aerosol injection (SAI) project, applying the same PIA/DPIA-style methodology as `/cross-border-wealth:privacy-impact-assessment` — but to Indigenous-rights consent doctrine instead of data protection. **The structural pattern is borrowed; the underlying law is not equally settled.** Read the section below before running any part of this skill.

---

## ⚠️ Doctrinal status — render this before every deliverable, not just once

This is not a one-time disclaimer buried in the docs. **Step 1 of the Instructions below requires reproducing this banner, or a faithful summary of it, at the top of every output this skill produces.** Do not skip it because a prior invocation in the same session already showed it.

> **General FPIC doctrine is real and well-established.** ILO Convention No. 169 (Indigenous and Tribal Peoples Convention, 1989) Arts. 6, 7, 15, 16, and UNDRIP (adopted 13 Sept 2007) Arts. 10, 19, 29(2), 32(2), plus OHCHR guidance, establish FPIC as a recognized international human-rights standard for state and business conduct affecting Indigenous peoples' lands, territories, and resources. `[web search][V]` — corroborated across ILO, OHCHR, and independent academic/legal-commentary sources.
>
> **"Well-established" is not the same as "unanimous," and that gap is itself relevant to how much weight an FPIC-by-analogy argument can carry.** UNDRIP was adopted by the UN General Assembly on 13 September 2007 by recorded vote, not by consensus: 143 in favor, 4 against, 11 abstentions. The four "no" votes were Australia, Canada, New Zealand, and the United States; all four later reversed position and issued statements endorsing the Declaration, but a later political endorsement is a policy statement, not a ratification, and does not by itself create a binding domestic obligation. `[web search][V]` — vote tally and the four dissenting states are corroborated across the UN General Assembly voting record and independent legal/academic commentary. This matters here specifically because two of the four original dissenters — the United States and Canada — are jurisdictions this assessment is likely to touch directly (see the domestic-framework comparison in step 6); the instrument being analogized from was itself contested by states central to the analysis, not adopted by a settled global consensus. Treat this as a second, independent reason to keep the "by analogy" framing explicit, on top of the SRM-specific gap described next.
>
> **A distinct "FPIC applies to SRM/geoengineering" doctrine does NOT exist as settled international law.** No peer-reviewed legal framework, treaty text, court holding, or treaty-body decision establishing that FPIC doctrine legally attaches to solar geoengineering was located. The linkage between FPIC and SRM found in the underlying research is advocacy/movement literature — Geoengineering Monitor, ETC Group, Climate Justice Alliance, Indigenous Environmental Network, and academic "recognition"-framing work (e.g., Hourdequin) — applying FPIC **by analogy**, not a holding of any court, treaty body, or codified state practice. `[web search][D]` — this is a live advocacy position, not an adjudicated or codified rule, and credible sources disagree on whether/how it applies.
>
> **This skill runs the assessment anyway, because it is useful risk-informed practice — but it must never be presented as a compliance certification.** Every output is a **best-practice consent-and-engagement risk analysis modeled on FPIC principles**, not a determination that FPIC law legally binds an SRM actor. Where the assessment leans on advocacy sources for the SRM-specific linkage, apply the legal-engineering plugin family's **"flag but don't use"** rule — the third option of the "No Silent Supplement" three-value rule documented in `cross-border-wealth/references/guardrails.md` (or this plugin's own `references/guardrails.md`, if the scaffold has one by the time this runs): surface the position, tag it, and do not let it silently function as settled legal authority in the Options/Risk sections of the deliverable.
>
> **A structural mismatch, not just a citation gap:** FPIC doctrine assumes a bounded rights-holder community with an identifiable territorial or resource nexus (ILO 169 Art. 1's self-identification + traditional-territory test). Stratospheric aerosol injection is engineered to have diffuse, non-territorially-bounded, quasi-global atmospheric effects (precipitation and monsoon-pattern shifts, e.g., South Asia/Sahel exposure flagged in the ethics literature). Advocacy sources themselves note this tension — e.g., the observation that "every community and every person would be impacted," which is in tension with FPIC's premise of a discrete, consultable rights-holder group. `[web search][I]` — this is an analytical inference from the doctrine's own structure, not a stated holding; flag it, don't smooth over it.

---

## Instructions

1. **Render the doctrinal-status banner.** Reproduce the boxed content above (or a faithful, non-truncated summary covering both bullets — settled general doctrine vs. unsettled SRM-specific linkage) at the top of the output, before any analysis. This applies on every invocation, including follow-up turns in the same conversation.

2. **Load practice profile.** Read `~/.claude/plugins/config/legal-engineering/climate-intervention-governance/CLAUDE.md`. If not populated, proceed with a general assessment and note that findings are not tailored to a specific practice's risk posture.

3. **Scope the assessment.** Determine:
   - Project/entity under review (e.g., a specific SRM company's field-test site, a feedstock/particle-sourcing operation, a proposed deployment corridor)
   - Project phase: outdoor field experiment, pre-deployment monitoring infrastructure, or full deployment
   - Whether the project has a **discrete physical/territorial footprint** (launch site, monitoring station, feedstock extraction) vs. **diffuse atmospheric effects only** — this distinction drives the threshold test in step 4
   - Sponsor/operator and its stated governance posture (e.g., self-imposed frameworks, published deployment/testing principles)

4. **Threshold triage — does a genuine FPIC-adjacent analysis apply here?**

   | Test | Applies FPIC-adjacent analysis by strong analogy? | Basis |
   |---|---|---|
   | Physical footprint on/near land under Indigenous traditional ownership or customary use (launch site, feedstock sourcing, monitoring infrastructure, access roads) | **Yes** — closest doctrinal fit | ILO 169 Arts. 6–7, 15–16; IFC Performance Standard 7 triggers (impacts on lands/natural resources under customary use, relocation, or significant impact on critical cultural heritage) `[web search][V]` for PS7 triggers as written; `[web search][I]` for their application to an SRM site specifically, since PS7 (2012) does not name geoengineering |
   | Relocation, resettlement, or exclusion-zone effects from ground infrastructure | **Yes** | Same as above |
   | Diffuse atmospheric/climatic effects only (precipitation shift, monsoon disruption) with no identifiable territorial nexus to the project's physical footprint | **No established doctrine says FPIC attaches** — this is the doctrinal white space flagged above | `[web search][D]` — advocacy literature asserts it should; no treaty, court, or state practice says it does |
   | Effects on non-Indigenous but still directly affected local/downwind populations | **Outside FPIC's scope entirely** — FPIC is an Indigenous-and-tribal-peoples-specific doctrine (ILO 169 Art. 1 self-identification test), not a general-public consent right | `[web search][V]` on FPIC's scope; do not conflate with general stakeholder consultation, which is a separate (and separately valuable) exercise |

   State plainly which row(s) apply and why. If only the diffuse-effects row applies, say so explicitly and reframe the deliverable as a stakeholder-engagement risk analysis rather than an FPIC assessment — do not silently keep the FPIC framing where the doctrinal basis is this thin.

5. **Rights-holder / stakeholder mapping:**

   | Community | Territorial/physical nexus to project | Self-identifies as Indigenous/tribal (ILO 169 Art. 1)? | Impact type | Consultation to date | Consent mechanism (if any) |
   |---|---|---|---|---|---|
   | [name] | [launch site / monitoring station / feedstock area / none — diffuse only] | [Yes/No/Unclear] | [physical / cultural-heritage / diffuse-atmospheric] | [none / informal / formal] | [none / MOU / community protocol] |
   | ... | ... | ... | ... | ... | ... |

6. **Four-part FPIC-analogous test** (applying general doctrine to the project's facts — only for rows in step 4 marked "Yes"):

   - **Free** — Is engagement free of coercion, inducement, or exploitation of economic vulnerability? Any research-stipend or land-access-fee arrangement disclosed and independent of consent outcome?
   - **Prior** — Does engagement precede irreversible commitments (site selection, permitting applications, capital deployment)? Or is consent being sought after the decision is effectively made — the most common failure mode documented in extractive-industry FPIC litigation and commentary?
   - **Informed** — Is information provided in accessible language/format, including honest disclosure of scientific uncertainty (termination-shock risk, particle composition, monitoring/reversal plans)? Independent technical advice available to the community, not just sponsor-provided material?
   - **Consent** — Is there a genuine opportunity to say no, including to project modification or halt? Note per IFC PS7 guidance that FPIC does not require unanimity, but does require a good-faith process capable of producing a "no." `[web search][V]`

   Tag each element 🟢 met / 🟡 partial / 🔴 not met / ⚪ not applicable (diffuse-effects-only project), with the evidentiary basis for the tag.

   **Domestic-framework calibration for the Consent prong:** which standard an operator is actually held to depends heavily on jurisdiction, and the clearest illustration is the contrast between the two frameworks most likely to be in play for a US- or Canada-linked project. In the United States, tribal engagement runs through Executive Order 13175 (2000), which imposes a *consultation* duty on federal agencies dealing with tribal governments generally — a general tribal-policy instrument with no SRM-specific application on record, requiring meaningful, timely input rather than a consent-or-veto right; a project can fully satisfy it without ever producing a genuine opportunity to say no. `[web search][V]` for E.O. 13175's text and its consultation-not-consent character. Canada's framework is stronger on its face: Bill C-15, the UNDRIP Act (Royal Assent 21 June 2021), legislates an obligation on the federal government to take measures to align Canadian law with UNDRIP and to prepare and maintain an implementation action plan — a statutory alignment commitment, not merely internal policy — though it still stops short of converting UNDRIP Art. 32(2)'s FPIC language into a directly enforceable right on its own. `[web search][V]` for Bill C-15's mechanism and scope. Practical effect on this step's tagging: a US-sited project should not be scored 🟢 on Consent merely for having run an E.O. 13175-style consultation, since that instrument was never designed to test for a real "no"; a Canada-sited project sits under a stronger statutory trajectory but still needs the same case-by-case evidentiary check, not a presumption of compliance from the statute's existence alone. `[web search][I]` — this is an analytical comparison of the two frameworks' relative strength for calibration purposes, not a holding that either legally requires FPIC for SRM specifically.

7. **Illustrative case reference — SCoPEx (2021–2024), cite carefully:**

   The clearest real-world, multi-source-documented episode of Indigenous opposition affecting an SRM-adjacent field experiment is Harvard's Stratospheric Controlled Perturbation Experiment (SCoPEx): a planned 2021 test-flight in Kiruna, Sweden was called off after Saami Council-led opposition, and Harvard halted the project entirely in March 2024 following renewed Saami Council and international Indigenous-group pressure and an independent advisory-committee review. `[web search][V]` — corroborated across the Saami Council's own statement, MIT Technology Review, the Harvard Crimson, Grist, and SRM360.

   **Caveat this every time it is cited:** this was **reputational and political pressure on a private university research project**, not a judicial or treaty-body FPIC determination — UNDRIP and ILO 169 create obligations that run to **states**, and Harvard is not a state actor. Do not present SCoPEx as legal precedent that FPIC law applies to SRM; present it as evidence that FPIC-style consent expectations carry real practical/reputational force for SRM actors regardless of whether a legal obligation exists. `[web search][I]` for the "practical force" characterization — reasoned from the outcome, not from any court's holding.

   If assessing a company with a live outdoor-testing posture (e.g., a firm that announced field trials and then, per its own public statements, conditioned any deployment on government collaboration/international decision-making rather than proceeding unilaterally), note that as a **self-imposed governance commitment**, not a legal FPIC compliance state — track whether the commitment is actually honored as the project proceeds. `[web search][S]` — track company-specific claims like this against subsequent reporting each time the assessment is re-run; a single company statement is not corroborated fact until checked again.

8. **Risk assessment matrix:**

   | # | Risk | Likelihood | Severity | Overall Risk | Affected Interest |
   |---|---|---|---|---|---|
   | R-001 | Field infrastructure sited on/near land under customary Indigenous use without consultation | [L/M/H] | [L/M/H] | [🟢/🟡/🟠/🔴] | Territorial/cultural-heritage rights (FPIC-adjacent, strong analogy) |
   | R-002 | Advocacy characterization of "FPIC violation" for diffuse atmospheric effects treated internally as if legally binding | [L/M/H] | [L/M/H] | [🟢/🟡/🟠/🔴] | Legal/reputational — mischaracterizing unsettled doctrine as settled law is itself a risk |
   | R-003 | Consent sought only after site selection/permitting is effectively locked in | [L/M/H] | [L/M/H] | [🟢/🟡/🟠/🔴] | "Prior" element of FPIC-analogous test |
   | R-004 | No independent technical-advice channel for affected community re: termination-shock/reversal risk | [L/M/H] | [L/M/H] | [🟢/🟡/🟠/🔴] | "Informed" element |
   | ... | ... | ... | ... | ... | ... |

9. **Mitigation measures — framed as best practice, not compliance closure:**

   | Risk # | Mitigation | Type | Residual Risk | Owner | Note |
   |---|---|---|---|---|---|
   | R-001 | Pre-siting community protocol / traditional-territory screening before site selection | Process | [🟢/🟡] | Project sponsor | Modeled on IFC PS7, not a legal filing |
   | R-003 | Move consent-seeking ahead of permitting-application submission | Process/timeline | [🟢/🟡] | Project sponsor | — |
   | ... | ... | ... | ... | ... | ... |

   Because no compliance regime exists for FPIC-SRM, there is no filing, deadline, or regulator to satisfy — the deliverable is a risk-reduction plan, not a compliance checklist. Say this explicitly in the report; do not let the table format imply a filing obligation that doesn't exist.

10. **Report structure:**
    - Work-product header (below)
    - Doctrinal-status banner (step 1, verbatim or faithful summary)
    - Threshold triage result (step 4) and why
    - Rights-holder/stakeholder map
    - Four-part FPIC-analogous test results (or "not applicable — diffuse effects only, reframed as stakeholder-engagement analysis")
    - Risk matrix and mitigations
    - Explicit statement of what this assessment does NOT establish: it does not certify legal FPIC compliance, does not substitute for engagement led by the affected communities' own representative institutions, and does not resolve the underlying doctrinal dispute over whether FPIC law reaches SRM at all
    - Sources consulted, each composed-tagged `[Source][Confidence]` per the convention in `cross-border-wealth/references/guardrails.md`

11. **Offer next steps:**
    > 1. **Full FPIC-analogous impact report** — formal document for internal governance/investor-diligence file
    > 2. **Rights-holder engagement plan** — draft an outreach/consultation protocol for [specific community], led by their own representative institutions
    > 3. **Threshold re-triage** — re-run step 4 if the project's physical footprint changes (e.g., a launch site is added or relocated)
    > 4. **Chain into risk classification** — if this plugin's SRM governance risk-classification/triage skill exists, hand this assessment's risk tags to it rather than re-deriving them
    > 5. **Track a specific company's self-imposed commitments** — re-verify a claim like "no unilateral testing without government collaboration" against current public reporting before relying on it again
    > 6. **Something else**

---

## Work-product header (prepend to every deliverable)

> ⚠️ RESEARCH NOTES — NOT LEGAL ADVICE — REVIEW WITH QUALIFIED COUNSEL, AND WITH THE AFFECTED COMMUNITIES' OWN REPRESENTATIVE INSTITUTIONS, BEFORE ACTING
> Generated: [date] | Domain: Climate-Intervention Governance — FPIC/Indigenous-Rights Impact Assessment | Project/Matter: [reference]
> This assessment applies Free, Prior and Informed Consent (FPIC) doctrine **by analogy** to a solar radiation management (SRM) context. No settled international-law rule establishes that FPIC doctrine legally applies to SRM — see the doctrinal-status banner above. This is risk-informed best-practice analysis, not a compliance certification, and not a substitute for consent processes actually led by the affected communities.

## Guardrails applied

- **Citation provenance + confidence taxonomy:** every claim above carries `[Source][Confidence]` per the composed-tag convention documented in `cross-border-wealth/references/guardrails.md` (e.g., `[web search][V]`, `[web search][D]`, `[web search][I]`, `[web search][S]`) — apply the same convention here even before/unless this plugin gets its own copy of that reference file.
- **Flag but don't use (No Silent Supplement, option 3):** advocacy positions asserting FPIC legally applies to SRM are surfaced and tagged, never injected into the Options/Risk sections as if they were settled law.
- **Cross-skill severity floor:** a 🔴 finding here (e.g., siting on customary land without consultation) cannot be silently downgraded by a downstream dashboard or dossier skill.
- **Premise verification:** if a user or upstream skill states a community's Indigenous status, territorial nexus, or that "FPIC applies" as settled fact, verify against the threshold test in step 4 before building on it — never assume the characterization is correct.
