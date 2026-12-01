---
name: srm-risk-triage
description: >
  Classify a solar radiation management (SRM) / climate-intervention project's
  activity by screening it first against applicable state/national ban
  statutes — the only bright-line, enforceable layer; a clear hit stops the
  triage immediately at the highest tier. Only if that screen doesn't resolve
  it does the analysis fall through to CBD Decision X/33's narrow research
  exception and ENMOD's disputed hostile-use threshold. Produces a risk tier
  and a required disclosure/permit-application posture, then routes to the
  multilateral-instrument-tracker and permitting-scanner skills for the
  regime-specific deep dive.
argument-hint: '[project/activity description | "triage Halcyon Aerosol Systems" | "full triage"]'
tools:
  - case-law-search_search_legislation
  - case-law-search_search_cases
  - case-law-search_search_regulations
  - web_search
categories:
  - risk-classification
  - compliance
version: 0.1.0
---

# /srm-risk-triage

Classifies a solar radiation management (SRM) / climate-intervention activity — stratospheric aerosol injection (SAI), marine cloud brightening (MCB), cirrus cloud thinning, space-based reflectors, or other albedo-modification technique — into a risk tier by screening it, in enforceability order, against the three frameworks that currently govern this space. The fast-moving state/national ban-statute patchwork runs first: it is the only bright-line, actually-enforceable layer, and a clear hit ends the triage immediately at the highest tier. Only if that screen doesn't produce a clear hit does the analysis fall through to the CBD's non-binding research exception and then ENMOD's disputed hostile-use threshold — both of which produce soft-law or contested-treaty nuance, never a bright-line answer on their own. The tier drives a required disclosure/permit-application posture and routes to the two regime-specific skills for the deep dive.

> ## ⚠️ RESEARCH NOTES — NOT LEGAL ADVICE
> This skill produces **research notes, not legal advice**. Solar geoengineering governance is an unusually unsettled area: the primary multilateral instrument (CBD Decision X/33) is soft-law COP guidance with no enforcement mechanism, ENMOD's applicability to civilian SRM is genuinely disputed among scholars (no adjudicated precedent either way), and the fastest-moving layer — US state ban statutes — changes at a pace this skill cannot guarantee to track in real time. **Review every output with qualified counsel licensed in each jurisdiction the activity touches before filing, disclosing, or proceeding.** A stale or wrong "is X permitted in jurisdiction Y" conclusion is liability-adjacent — treat every tier assignment as a starting point for counsel review, not a clearance.
>
> Prepend a short version of this notice to every triage output this skill produces: `RESEARCH NOTES — NOT LEGAL ADVICE — jurisdictions and treaty-applicability positions below are contested/soft-law and change quickly; confirm with qualified counsel before acting.`

## Downstream chain (SRM Governance P1)

This skill is the **entry point** of the climate-intervention-governance deliverable chain. The risk tier it produces feeds a fixed sequence that ends in the specific filings/disclosures a project actually needs:

**risk-tier (this skill) → `/climate-intervention-governance:multilateral-instrument-tracker` (CBD Decision X/33 §8(w) / Decision XIII/14 / ENMOD / London Protocol 2013 Amendment — regime-specific applicability deep dive) + `/climate-intervention-governance:permitting-scanner` (national/state/local permitting and experiment-approval deep dive for the named jurisdiction(s), the `jurisdiction-scanner`-pattern skill for this domain) → required disclosure/permit-application posture.**

Both downstream skills are built in this same batch alongside this one. Reference them by their intended path (`climate-intervention-governance/skills/multilateral-instrument-tracker/SKILL.md` and `climate-intervention-governance/skills/permitting-scanner/SKILL.md`); do not assume their exact internal mechanics. If either is not yet present in a given install, say so explicitly and fall back to the three-screen analysis in Steps 3–5 below rather than silently skipping the routing step.

Carry the tier forward, do not re-derive it downstream: a 🟠 High or 🔴 Prohibited outcome here sets the floor for what the downstream skills must resolve before any filing or public disclosure ships (matches the plugin's cross-skill severity floor — a HIGH/CRITICAL finding cannot be silently downgraded downstream without explicit justification). This skill only needs to know the chain exists and emit the tier + posture the chain depends on.

## Instructions

1. **Load practice profile.** Read `~/.claude/plugins/config/legal-engineering/climate-intervention-governance/CLAUDE.md`. If not populated, note that a general answer follows and suggest `/climate-intervention-governance:cold-start-interview` (mirrors the `legal-pathways` and `cross-border-wealth` pattern — a populated profile, once it exists, should set the actor's risk posture, jurisdiction footprint, and disclosure defaults the same way the other two domains' profiles do).

2. **Identify the activity.** Gather:
   - **Technique:** stratospheric aerosol injection (SAI) | marine cloud brightening (MCB) | cirrus cloud thinning | space-based reflectors | other albedo modification
   - **Activity stage:** indoor modeling / desktop research & simulation → contained lab bench experiment → small-scale outdoor field test (uncontained release) → deployment intent / operational deployment
   - **Actor type:** academic/research institution | private company | government-sponsored program | individual/unaffiliated
   - **Scale & containment:** material/mass released, area affected, duration, reversibility, whether anything is released into the open atmosphere or ocean at all
   - **Jurisdiction(s):** where the activity physically occurs, plus jurisdictions of plausible transboundary effect (e.g., monsoon-belt states downwind of a stratospheric release)
   - **Government-collaboration status:** none sought | actively seeking | formal partnership secured
   - **Funding source:** private VC, philanthropic, government grant, or any military/defense-adjacent funding — flag even an unresolved allegation of this, do not wait for it to be confirmed to note it
   - **Public disclosure posture:** published methodology, particle/material composition, patents filed, prior environmental impact assessment completed

   If not clear from `$ARGUMENTS`, ask before screening.

3. **Screen 1 — state/national ban-statute exposure (run first: it is the only bright-line, actually-enforceable layer in this triage).**

   Run this screen before CBD/ENMOD, not after. Decision X/33 is non-binding COP guidance with no enforcement mechanism (Screen 2, below), and ENMOD's applicability to civilian SRM is genuinely disputed with no adjudicated precedent either way (Screen 3, below) — neither one produces a bright-line answer by itself. An enacted ban statute does: if it clearly covers the activity, the activity is illegal in that jurisdiction today, independent of how the CBD or ENMOD questions eventually resolve. Spending analytical effort on soft-law and contested-treaty nuance before checking for a flat statutory prohibition has the sequencing backwards — check the bright-line layer first, and only reach for the soft-law layers when the bright-line layer doesn't already answer the question.

   | Jurisdiction | Status | Confidence |
   |---|---|---|
   | Mexico | National ban (2023) — first of its kind, triggered by the Make Sunsets episode | `[V]` |
   | Tennessee, Florida, Louisiana (US) | Enacted state bans; Florida imposes felony liability + up to $100k | `[V]` |
   | ~37 US states | Reported active 2026-session bills, with cloud-seeding carve-outs surfacing in MT/TX | `[V as of the underlying research pass — this is the fastest-moving layer in the whole domain; re-verify the live count via `permitting-scanner` before quoting it]` |
   | US federal | "Clear Skies Act" (H.R. 4403, 2025) introduced, not enacted | `[V]` |
   | EU | April 2026 foreign-ministers joint statement calling for a moratorium — political, not binding | `[V]` |

   This table is a headline, not a substitute for a live jurisdiction-specific check — full statutory-text confirmation is `permitting-scanner`'s job (Step 7). But the headline is enough to act on when it produces a clear hit:

   > **Stop-on-hit rule.** If the activity's named jurisdiction has an *enacted* ban statute that clearly covers the activity (technique and release-into-the-open-environment, per the statute's own terms — e.g., an outdoor release in Florida or Tennessee), immediately assign **🔴 Prohibited/Highest** (per Step 6) and stop. Do **not** proceed to Screen 2 (CBD) or Screen 3 (ENMOD) for that jurisdiction — a bright-line enacted prohibition cannot be softened by a non-binding COP decision or a disputed treaty reading, so running those screens first, or at all, in a clear-hit case only spends analytical effort without changing the outcome. Go straight to Step 7's routing, with `permitting-scanner` as the priority next step.
   >
   > If this screen does **not** produce a clear hit — no enacted ban found for the named jurisdiction, the statute's scope is genuinely unclear as applied to this specific activity, or the jurisdiction is undetermined (no test location named yet) — proceed to Screen 2 and Screen 3 below. The tier then depends on the full activity-stage-plus-multilateral-nuance analysis in Step 6, and an active-but-not-yet-enacted ban bill still counts toward a higher tier there (see the 🟠 row) even though it didn't clear the stop-on-hit bar here.

4. **Screen 2 — CBD Decision X/33 narrow research exception (reached only if Screen 1 didn't produce a clear hit).**

   This screen — like Screen 3 below — produces soft-law nuance, not a bright-line answer; that's why it runs after, not before, the ban-statute check.

   Decision X/33 ¶8(w) (COP10, 2010; reaffirmed by Decision XIII/14 at COP13, 2016; referenced again at COP16, 2024) calls, absent a science-based, global, transparent and effective control-and-regulatory mechanism for geoengineering, for **no climate-related geoengineering activities that may affect biodiversity to take place** — with an exception carved out for **small-scale, controlled scientific research** conducted in a controlled setting, that is duly assessed for environmental impacts and conducted in accordance with Article 14 of the Convention. `[V — decision text at cbd.int, cross-referenced against CBD COP13/COP16 secondary summaries]`. Geoengineering is defined in the decision as deliberate large-scale intervention to reduce solar insolation or increase atmospheric carbon sequestration that may affect biodiversity (fossil-source carbon capture is excluded from the definition). `[V]`

   Checklist to place a project relative to the exception — none of these has a fixed numeric threshold in the Decision text, apply qualitatively and say so:
   - [ ] **Small-scale?** No authoritative quantitative cutoff exists in the Decision itself. `[D — structural ambiguity in the instrument, not a research gap]`
   - [ ] **Controlled/contained?** I.e., not released at climatically relevant, uncontained scale.
   - [ ] **Genuinely research-purposed**, as distinct from a deployment-intent test dressed as research.
   - [ ] **Environmental-impact-assessed** before the activity, per Article 14.

   Caveats that change the analysis, not footnotes:
   - **Non-binding.** Decision X/33 is COP guidance, not treaty text; the CBD Secretariat has no enforcement mechanism that reaches an individual project or company. `[V]`
   - **The US never ratified the CBD.** For a US-domiciled or US-only actor, this decision creates no direct legal exposure — it is reputational/soft-law exposure and a data point for how international counterparties and Global-South delegations will view the actor, not a filing obligation. Flag this distinction explicitly whenever the actor's home jurisdiction is the US. `[V]`

5. **Screen 3 — ENMOD hostile-use threshold (reached only if Screen 1 didn't produce a clear hit).**

   The most contested of the three screens — its very applicability to a civilian activity is disputed, not just its outcome — which is exactly why it runs last, after the bright-line ban check and after the CBD screen's at-least-textually-clear exception language.

   ENMOD (Convention on the Prohibition of Military or Any Other Hostile Use of Environmental Modification Techniques, opened for signature 18 May 1977, in force 5 Oct 1978) binds State Parties not to engage in **military or any other hostile use** of environmental-modification techniques having **widespread, long-lasting, or severe** effects, as a means of destruction, damage, or injury to another State Party (Article I). `[V — ICRC legal factsheet + treaty text]`. The three thresholds are disjunctive (any one, not cumulative): widespread = an area on the scale of several hundred km²; long-lasting = a period of months, approximately a season; severe = serious or significant disruption or harm to human life, natural resources, or economic assets. `[V]`

   Applicability test: ENMOD's Article I test is keyed to **military-or-hostile use in the context of harm to another State Party** — on its face, civilian, non-hostile SRM research or deployment by a private company or academic actor is not captured. `[V for the treaty text itself; D for whether it could ever be extended by analogy to a civilian activity with severe transboundary effects — genuinely disputed among scholars, no adjudicated precedent found either way]`.

   The one fact pattern that flips this screen from "not applicable" to "investigate further": **any credible nexus to military/defense funding or a state-security purpose** — even an unresolved allegation. This is why a funding-source allegation is triage-relevant, not just reputational noise: flag it and route it to further verification via `multilateral-instrument-tracker`, do not resolve the allegation yourself and do not let an unresolved allegation silently default to "no ENMOD issue." `[I — an inferred structural point about how to triage, not a settled legal test]`

6. **Risk-tier classification.**

   If Screen 1's stop-on-hit rule already fired, the tier is fixed at **🔴 Prohibited/Highest** and this table is not needed — skip straight to Step 7's `permitting-scanner`-priority routing and Step 8's output block. The table below is for every case that fell through Screen 1 (no clear enacted-ban hit): combine Screens 2–3 into one tier keyed primarily to activity stage, with the screens setting how far a given stage can safely sit before it tips into the next tier up:

   | Tier | Activity pattern | Typical screen outcome |
   |---|---|---|
   | 🟢 **Minimal** | Indoor modeling, desktop research, computer simulation — no environmental release | Outside the Decision's geoengineering definition entirely (no deliberate manipulation of natural processes at scale); ENMOD not implicated; no permitting or disclosure trigger |
   | 🟡 **Moderate** | Contained lab bench experiment, or a small-scale outdoor test plausibly within the CBD narrow-research-exception's contours, no hostile/military funding nexus, no confirmed ban in the named jurisdiction | Likely inside the CBD exception (soft-law comfort, not certainty per the `[D]` threshold ambiguity above); ENMOD inapplicable on current facts; posture = verify via `permitting-scanner`, proactive disclosure recommended |
   | 🟠 **High** | Outdoor test or deployment intent named for a jurisdiction with an active or pending (not-yet-enacted) ban statute — the Screen 1 near-miss case; OR an uncontained/large-scale test whose scale sits outside "small-scale, controlled"; OR a test proceeding without the government collaboration the actor has publicly committed to | CBD exception doubtful — route to `multilateral-instrument-tracker` before proceeding; a permit is almost certainly required — route to `permitting-scanner` for the named jurisdiction; public disclosure alone is not a substitute for a permit |
   | 🔴 **Prohibited / Highest** | Deployment intent at climatically relevant, uncontained, sustained scale without government collaboration or permit; OR any confirmed (not merely alleged) hostile-use/military-security nexus | Outside the CBD exception on its face; possible ENMOD relevance if the military nexus is confirmed — **stop, do not proceed, escalate to counsel and both downstream skills before any further step** |

   *A clear enacted-ban hit reaches 🔴 directly via Screen 1's stop-on-hit rule (Step 3) and never needs this table — the two triggers in the 🔴 row above are the ways a fall-through case (one that cleared Screen 1 without a bright-line statute) can still land at 🔴 on the strength of the CBD/ENMOD analysis alone.*

   Note the asymmetric evidentiary bar: moving **down** the table (toward 🟢) requires affirmative, verified facts ("no material released," "confirmed contained," "no government-security funding found after inquiry"). Moving **up** the table (toward 🔴) only requires one credible, unresolved allegation on a load-bearing fact (military funding, an uncontained release) or a pending/not-yet-enacted ban bill in the named jurisdiction — mirroring the plugin's cross-skill severity floor: a HIGH/CRITICAL finding is never silently demoted, only escalated or explicitly justified down.

7. **Route downstream — do not re-derive, carry the tier forward.**
   - `/climate-intervention-governance:permitting-scanner` — national/state/local permitting-and-experiment-approval deep dive for the named jurisdiction(s), the `jurisdiction-scanner`-pattern skill for this domain. **Priority routing whenever Screen 1's stop-on-hit rule fired**: the tier is already set, but the deliverable still needs the exact statute, penalty tier, and scope confirmed against live text.
   - `/climate-intervention-governance:multilateral-instrument-tracker` — regime-specific CBD Decision X/33 §8(w) / Decision XIII/14 / ENMOD Article I / London Protocol 2013 Amendment applicability deep dive for the tier assigned above. **Optional and lower-priority when Screen 1 alone resolved the tier** — the CBD/ENMOD questions were never reached that pass and cannot lower a tier a bright-line statute already set; still worth running if the actor needs the multilateral-exposure picture for other reasons (e.g., a different, unbanned jurisdiction it also touches), but it is not a prerequisite for closing out a Screen-1 stop-on-hit case. Required routing, as before, whenever Screens 2–3 were actually reached (Screen 1 didn't produce a clear hit).

   Output of the combined chain is a **required disclosure/permit-application posture**: a stated recommendation of what filings or disclosures (if any) are needed before the activity's next step, and to whom — this is the deliverable this skill exists to set up, not to finish alone.

8. **Produce the triage output block:**
   - Activity summary (technique, stage, actor, scale, jurisdiction(s))
   - Tier assigned + one-line justification
   - Screen-by-screen findings, **in the order run** (state-ban / CBD / ENMOD), with confidence tags — if Screen 1's stop-on-hit rule fired, say so explicitly and mark Screens 2–3 **"not reached — resolved at Screen 1"** rather than silently omitting them; a reader needs to see that the tier came from a bright-line statute, not from an unreported CBD/ENMOD analysis
   - **Required disclosure/permit-application posture** — the deliverable
   - What this skill does **not** resolve, stated explicitly (per the plugin's decision-tree requirement: options, not decisions; risk/benefit; recommended next steps; explicit statement of what is unknown)
   - Routing: which downstream skill(s) to run next, and why

9. **Worked example — Halcyon Aerosol Systems.** Use this as the reference case whenever the user asks for an example, or invokes `"triage Halcyon Aerosol Systems"` directly. Facts below are as verified in the July 2026 research pass (`knowledge/audits/2026-07-21-albedo-srm-governance-research.md`) — re-verify before quoting externally, this is exactly the kind of fast-moving fact pattern this skill exists to re-check, not to freeze in time.

   **Facts:**
   - Announced outdoor-trial intent in April 2026, then **publicly backtracked**: a company representative told the New York Times the company would only run outdoor trials "in collaboration with a government." No unilateral outdoor test has been found in subsequent reporting. `[V]`
   - **No permit application, approval, or denial found in any country**, per the underlying research pass. `[V]`
   - Published a 14-page deployment/testing framework (Apr 2026), disclosed particle composition (amorphous silica + calcium carbonate, food-additive grade), and released two white papers plus six preprints (May 2026); one patent application filed, grant status unconfirmed. `[V]`
   - $75M raised total ($15M seed + $60M Series A led by Lowercarbon, Oct 2025); no confirmed new round since. `[V, current as of Oct 2025 — re-verify before quoting]`
   - An allegation from the **Kestrel Institute for Climate Strategy** ("KICS" — do not confuse with the unrelated Canadian Keystone Institute for Climate Solutions) claims Veridian MoD ties and Kestrel Basin testing risk (Feb 2025 press release). **Single-source, no independent corroboration, no on-record company response found.** `[S]`
   - A Meridian Frontier Capital / military-funding allegation exists with **no primary documentation found and no on-record rebuttal** from the company. `[S/D — disputed, unresolved]`
   - A Holland & Knight lobbying-disclosure lapse (missed LD-1/LD-2 filing, called a "clerical error") is verified via E&E News/Politico Pro (Nov 5, 2025) as a standard domestic-disclosure lapse, not a foreign-agent matter (no FARA filing found). The commonly cited **$260–370K fee figure could not be re-verified in the research pass — treat as unconfirmed pending a direct `lda.senate.gov` search.** `[V for the lapse itself; I/unverified for the fee figure]`
   - CIEL has repeatedly stated Halcyon's plans "would likely violate" the CBD moratorium — this is advocacy commentary, not a filed complaint or CBD Secretariat action. `[V that CIEL said this; not evidence of an actual violation]`

   **Triage output for Halcyon, at its current publicly-stated posture — screens run in the Step 3 → 4 → 5 order:**
   - **State-ban screen (Screen 1, run first):** no jurisdiction has been publicly named for a prospective outdoor test as of the research pass — there is nothing yet to check against the Step 3 table, so this screen cannot produce a clear hit and the stop-on-hit rule does not fire. Fall through to Screens 2–3. This absence of a named jurisdiction is itself the trigger condition for re-running Screen 1 the moment a location is named — and running it *first* at that point, before CBD/ENMOD, exactly as this skill's ordering requires.
   - **CBD screen (Screen 2):** currently outside the Decision's operative concern (no environmental release has occurred); the published testing framework and preprints are exactly the kind of transparency the "narrow research exception" language rewards, but transparency about *future* deployment intent is not the same as satisfying the exception's "small-scale, controlled" conditions for an *actual* test. `[D — this is the whole "moderate/high boundary" judgment call, flag for counsel, do not resolve it here]`
   - **ENMOD screen (Screen 3):** no confirmed hostile-use nexus — the Meridian Frontier Capital allegation is `[S/D]`, not confirmed. Do not treat it as resolved in either direction; route to `multilateral-instrument-tracker` for continued monitoring rather than closing the question.
   - **Tier: 🟡 Moderate, sitting at the 🟠 High boundary.** Current activity (indoor modeling, methodology publication, no unilateral outdoor release) is inside 🟡; the explicit April 2026 backtrack shows the company itself recognizes it would move to 🟠/🔴 the moment it runs an outdoor test — even a government-collaborated one — without first clearing the CBD-exception and permitting questions.
   - **Required disclosure/permit-application posture:** no permit filing is currently triggered (no active outdoor test). Recommended posture: proactive government and multilateral-body engagement, consistent with the company's own stated "government collaboration" requirement; the moment a specific test location is named, immediately re-run Screen 1 for that jurisdiction — if it clears the stop-on-hit bar, this whole analysis is superseded by an immediate 🔴; if it doesn't, run `permitting-scanner` for that jurisdiction and `multilateral-instrument-tracker` for CBD/ENMOD reporting expectations **before** any material is released, not after.
   - **What this triage does not resolve:** whether the KICS and Meridian Frontier Capital allegations are true; the exact fee paid to Holland & Knight; whether a government-collaborated test would itself satisfy the CBD narrow-research exception (a genuinely open interpretive question, `[D]`); which specific jurisdiction, if any, Halcyon will ultimately name for a test.

   **Sequencing note — why the reorder doesn't change this particular conclusion:** running the state-ban screen first doesn't change Halcyon's tier, because no jurisdiction is named yet — Screen 1 has nothing to check and falls through by construction, landing on the same CBD/ENMOD analysis this skill previously ran first, with the same result. What the reorder changes is not this case's outcome but *how fast a different case reaches its conclusion*: if an actor in Halcyon's position named an outdoor test site in, say, Florida or Tennessee, Screen 1 alone would now immediately classify 🔴 and stop — one step, no CBD or ENMOD analysis needed — instead of the old ordering, which would have worked through the full CBD exception checklist and the disputed ENMOD applicability question only to arrive at the same prohibition. The Halcyon case demonstrates the fall-through path; a named-and-banned-jurisdiction case would demonstrate the stop-on-hit path — this skill now handles both, and reaches the second one in a fraction of the analytical steps the old ordering required.

10. **Offer next steps:**
    > 1. **Run the deliverable chain** — `/climate-intervention-governance:multilateral-instrument-tracker` for the CBD/ENMOD/London Protocol deep dive, then `/climate-intervention-governance:permitting-scanner` for the named jurisdiction(s)
    > 2. **Company-exposure dossier** — full controversy/legal-status writeup in the style of the Halcyon worked example above, for a different named actor
    > 3. **FPIC/Indigenous-rights impact flag** — if the activity has any transboundary or Indigenous-territory nexus, flag for the (separately built) impact-assessment skill rather than resolving it here
    > 4. **Re-run with updated facts** — re-triage once a test location, funding-source resolution, or government-collaboration status changes
    > 5. **Something else**

## Confidence taxonomy (used throughout this skill's output)

This skill tags every factual claim with a 4-tier confidence grade, layered on top of the plugin's existing source-provenance tags (`[Westlaw]`, `[web search — verify]`, `[model knowledge — verify]`, `[user provided]`, `[settled — last confirmed YYYY-MM-DD]`):

- **`[V]` Verified / multi-source** — confirmed against a primary source (treaty/decision text, official filing, court record) or corroborated across two or more independent, credible sources.
- **`[S]` Single-source** — reported by one source only (a press release, one outlet), no independent corroboration found. Treat as a flag to investigate, not a fact to build a conclusion on.
- **`[D]` Disputed / contested** — genuinely open among credible parties (scholars, states, advocacy groups on different sides); do not resolve a `[D]` claim by picking a side, state the dispute and route it onward.
- **`[I]` Inferred** — this skill's own structural reasoning applied to the facts (e.g., "an unresolved funding allegation should still change the tier"), not a claim sourced from any external document. Label these as the skill's judgment, not as fact.

This taxonomy exists because the plugin's binary source-tag system (see `cross-border-wealth/references/guardrails.md`) is too coarse for a domain this contested — soft-law instruments, disputed treaty-applicability questions, and a state-legislature patchwork that moves faster than any single research pass can track. Applying it here is a domain-local adoption, not a change to the shared `guardrails.md` file (a separate cross-cutting update to that file, if it happens, is out of scope for this skill).

## Verification

All treaty/decision text, statute citations, and case facts above were checked against primary or near-primary sources (CBD decision text, ICRC's ENMOD legal factsheet, the underlying `2026-07-21-albedo-srm-governance-research.md` research pass and its own cited sources) as of July 2026. The state-ban-statute count (now Screen 1, run first — Step 3) and the Halcyon worked example (Step 9) are the two fastest-moving fact patterns in this skill — re-verify both via `web_search` and, once built, `permitting-scanner` before relying on either in a client-facing deliverable. Never present a `[S]` or `[D]`-tagged claim as if it were `[V]`.
