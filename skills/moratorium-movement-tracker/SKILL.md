---
name: moratorium-movement-tracker
description: >
  Track the Solar Geoengineering Non-Use Agreement's signatory growth and the
  wider NGO/advocacy landscape as three structurally distinct, timestamped
  stakeholder camps — abolitionist (CIEL, ETC Group/Geoengineering Monitor),
  moderate-conditional (Union of Concerned Scientists), and research-engagement
  (Keith/Wagner/SRM360) — and cross-checks the political-economy side via
  federal LD-1/LD-2 lobbying-disclosure filings. Detects signatory-count
  milestones, position shifts, cross-camp contradictions, and notable lobbying
  activity by SRM-adjacent entities.
argument-hint: '["refresh" | "compare camps" | "signatory delta" | stakeholder or company name]'
tools:
  - case-law-search_search_lobbying_disclosures
  - case-law-search_get_lobbying_filing
  - web_search
  - web_fetch
categories:
  - stakeholder-monitoring
  - ngo-tracking
version: 0.1.0
---

# /moratorium-movement-tracker

> **⚠️ RESEARCH NOTES — NOT LEGAL ADVICE**
> Solar geoengineering / SRM governance is almost entirely soft law: a
> non-binding CBD moratorium, contested treaty applicability, state-by-state
> statutory bans enacted mid-stream, and an advocacy landscape that moves
> faster than any of it gets codified. Every position and count in this
> skill's output is a snapshot of what a named stakeholder said publicly on a
> given date — not a legal determination, not evidence of a binding
> obligation, and not proof that a position hasn't since changed. **Review
> with qualified counsel before relying on any claim here for a filing,
> disclosure, compliance decision, or public statement**, and re-run this
> skill rather than trusting a cached prior output — this is exactly the kind
> of area where a stale claim becomes a wrong one.

This is the "who's saying what, since when" counterpart to a legal/regulatory
tracker: NGOs, scientific societies, and research-camp figures don't file
anything with a government, so there's no primary-source docket to poll the
way `jurisdiction-scanner` polls a permitting register. What exists instead is
a scatter of open letters, position statements, and blog posts that the
existing free trackers (SRM360, Geoengineering Monitor, the Non-Use Agreement
site itself) republish but don't structure, date-stamp, or diff over time —
see the competitive-landscape section of
`knowledge/audits/2026-07-21-albedo-srm-governance-research.md` §4. This skill
exists to close that specific gap: turn "the movement is growing" into a
dated, sourced, confidence-tagged data point you can diff run over run.

## Confidence taxonomy (use on every claim)

This domain's soft-law, contested, fast-moving character means the plugin's
existing binary source tags (`references/guardrails.md` §Citation Provenance
— `[Westlaw]` / `[web search — verify]` / etc., who provided the citation)
aren't enough on their own — they say *where a claim came from*, not *how
settled it is*. Every position or figure this skill records carries **both**:
a provenance tag from `guardrails.md`, **and** one of these four confidence
tags (the taxonomy the source research for this domain had to invent ad hoc —
see the research doc's own confidence tags):

| Tag | Meaning | Example |
|---|---|---|
| **[V]** Verified / multi-source | Confirmed by ≥2 independent sources, or a primary source with no conflicting account found | NUA open letter's individual-capacity disclaimer — stated identically on the signatories page and in CIEL's own reporting |
| **[S]** Single-source | Only one source found; plausible but not cross-checked | A specific signatory *count* pulled from one page view on one date |
| **[D]** Disputed / contested | Sources actively disagree, or a figure has visibly changed source-to-source without a clear reason | "400 signatories" (older CIEL piece) vs. "600+ signatories, 65 countries" (Jan 2026, per this domain's research doc) — **do not silently pick one; report both with dates** |
| **[I]** Inferred | Your own reasonable inference from adjacent facts, not a direct statement by the stakeholder | Treating a country's UN-forum statement of "support for a governance mechanism" as equivalent to "supports the Non-Use Agreement" — these are not the same claim; flag the gap |

**A [D]-tagged discrepancy is itself the finding, not a bug to resolve by
picking the bigger number.** Report both figures, both dates, both sources,
and let the reviewer judge which is current.

## The three camps (structural map)

[V] as of this skill's authoring (2026-07 research pass) — re-verify each
stakeholder's current public position before quoting it; advocacy positions
shift and get restated.

| Camp | Core stance | Representative stakeholders | Position on deployment | Position on research | Position on the CBD moratorium |
|---|---|---|---|---|---|
| **Abolitionist / moratorium** | No use, no exceptions, codify the moratorium into binding law | **CIEL** (Center for International Environmental Law — legal advocacy) · **ETC Group** ("geopiracy" framing) · **Geoengineering Monitor** (ETC Group + Biofuelwatch + Heinrich Böll Foundation collaboration — [V] three co-publishers, not two; correct a common two-org shorthand) | Opposed, unconditionally | Opposed to outdoor/field experiments; opposes even small-scale atmospheric trials without a governance mechanism in place first | Actively defends and seeks to strengthen it — CIEL: "a firm commitment from all governments to uphold the de facto global moratorium" [S — CIEL news site, single fetch] |
| **Moderate / conditional-research** | Oppose deployment now; support tightly-conditioned research under public oversight | **Union of Concerned Scientists** (UCS) | Opposed — "unacceptably high environmental, social, and geopolitical risks" [S] | Supports modeling/observational research and even small-scale atmospheric experiments **if**: legitimate governance mechanism exists, negligible environmental/social/legal risk, and meaningful public/stakeholder engagement precede it [S — UCS position resources, single fetch, cross-check against the primary position statement PDF if quoting externally] | Does not appear to take the CIEL/ETC "defend and expand" position, nor a "reject the moratorium" position — occupies a distinct middle lane; [I] this skill infers "moderate" from the research-conditions framing, UCS has not been observed taking an explicit position *on the CBD decision itself* |
| **Research-engagement** | Research ≠ deployment ≠ license to abandon mitigation; the two questions should be decoupled | **David Keith** (Keith Group, Harvard — "research ≠ deployment ≠ license to abandon mitigation") · **Gernot Wagner** (economist; reframes "moral hazard" as "mitigation deterrence," evidence mixed, no consensus) · **SRM360** (communications/education initiative; argues termination-shock risk is "manageable," disputed by others) · **Holly Jean Buck** (*After Geoengineering* — urges climate-justice movements to engage rather than reject; a bridging voice, arguably not fully in this camp — flag rather than force the categorization) | Not itself advocating deployment; explicitly separates the deployment question from the research question | Actively supports continued research, incl. outdoor/field experiments under some framings | Generally silent on defending the CBD decision specifically; several figures argue the moratorium chills even the research they'd support — [I] inferred tension, not a direct rejection of the CBD text found in this pass |

**What this table is not:** a claim that these are the only three positions,
or that every stakeholder fits neatly in one box (Buck is flagged above as a
bridging case for exactly this reason). Treat it as a starting scaffold to
attach dated evidence to — extend it, don't force-fit a new stakeholder into
the nearest camp if their actual statements don't match.

## Instructions

1. **Load practice profile, if populated.** Read
   `~/.claude/plugins/config/legal-engineering/climate-intervention-governance/CLAUDE.md`.
   If it's still template placeholders (or doesn't exist yet), proceed with a
   general-purpose run and say so in the output — don't block on it.

2. **Pull the current Non-Use Agreement snapshot.**
   - Primary source: `solargeoeng.org/non-use-agreement/signatories/` (individual
     academic/scholar signatories, explicitly "in their personal capacity and
     not on behalf of their institution" [V] — do not report this as
     institutional or governmental endorsement; that is a materially different
     claim).
   - Record: total signatory count, country count, the as-of date you observed
     it (the page itself does not always show a last-updated date — record
     *your* fetch date, not an assumed page date), and confidence tag.
   - **Known discrepancy to watch for** [D]: an earlier CIEL reference cites
     "more than 400 leading scientists," while the Jan-2026 figure used
     elsewhere in this domain's research is "600+ signatories, 65 countries."
     If your fresh pull lands closer to one figure than the other, say which,
     and do not silently treat the older figure as superseded without
     checking its own date.
   - Separately and explicitly, check whether any **country/government-level**
     statement of support has been added (e.g. the African Group's push for a
     governance mechanism, or individual states like Mexico, Colombia, Fiji,
     Pakistan, Vanuatu voicing support in a multilateral forum). **This is not
     the same signal as an academic signing the open letter** — track it as
     its own row, not folded into the signatory count.

3. **Pull each camp's latest public position.** For each stakeholder in the
   table above (and any new one the user names), search for their most recent
   dated public statement — press release, position paper, blog post, or
   official response to a live event (e.g. a Halcyon Aerosol Systems announcement,
   a CBD COP outcome, a new state bill). Prefer the stakeholder's own site
   over a third party's paraphrase. Record: stakeholder, camp, one-sentence
   position summary (never a verbatim quote over ~15 words — paraphrase and
   cite instead), last-confirmed date, confidence tag, source URL.

4. **Diff against the prior run, if a log exists.** Check
   `climate-intervention-governance/logs/moratorium-tracker-log.md` (create it
   on first run if absent — same pattern as the plugin's other `logs/`
   folders) for the most recent prior snapshot. Flag:
   - A signatory-count or country-count change since the last recorded run
   - A crossed round-number milestone (500 / 600 / 700 signatories; 50 / 65 /
     75 countries) — these tend to be the events that make it into press
     coverage
   - Any stakeholder whose position summary materially changed wording
     (opposition softened/hardened, a new condition added/dropped)
   - Any new **cross-camp contradiction** — e.g. two camps both citing the
     same event (a CBD COP decision, a Halcyon filing) for opposite
     conclusions

5. **Cross-check federal lobbying-disclosure activity (the political-economy
   signal the pure-advocacy sources miss).** NGOs in the abolitionist camp
   generally don't lobby-disclose at LDA-reportable thresholds; the more
   useful cross-check is whether an **SRM company or industry group** has new
   LD-1/LD-2 activity that the movement is likely to react to. Use the new
   `lda_gov` client (`westlaw-mcp/westlaw_mcp/clients/lda_gov.py`,
   `search_filings(client_name=..., registrant_name=...)`), now registered
   in `server.py` as:
   - `case-law-search_search_lobbying_disclosures` / `case-law-search_get_lobbying_filing` /
     `case-law-search_get_lobbying_filing_types` — confirmed registered (registration
     pass; verified via import + `case-law-search_health_check`'s `lda_gov` entry).
     Prefer these tools first.
   - **Fallback (always available, no registration needed):** `web_fetch`
     `https://lda.senate.gov/api/v1/filings/?client_name=<company>` directly —
     free, no API key required, verified working during this skill's build
     (see the client module's docstring for the exact confirmed parameters).

   **Worked example** (illustrative, re-run rather than trusting this as
   current): a 2026-07-23 pull of `client_name=Halcyon Aerosol Systems` returned 7
   LDA filings, registrant Holland & Knight LLP, with quarterly income of
   $60,000 (Q1 2025) + $90,000 (Q2 2025) + $110,000 (Q3 2025) + $110,000 (Q4
   2025) = **$370,000 disclosed for calendar-year 2025** — the Q1–Q3 2025
   filings were all posted late, on 2025-11-05/11-06, consistent with the
   "missed disclosure / clerical error" reporting this domain's research doc
   cites (E&E News/Politico Pro, Nov 5 2025). $370,000 sits at the *upper*
   bound of that document's flagged-as-unverified "$260-370K" range. **This
   resolves the upper figure; it does not independently corroborate the lower
   $260K figure or identify which reporting produced it** — treat the range
   as partially, not fully, resolved, and note that LDA filings can be amended
   after the fact.

6. **Build the output table.** Columns: Stakeholder | Camp | Position summary
   | Last confirmed | Confidence | Source. Append a second table for any
   lobbying-disclosure findings from step 5, and a short "Deltas since last
   run" section from step 4 (or "No prior run found — this is the baseline
   snapshot" on a first run).

7. **Log the run.** Append a dated entry to
   `climate-intervention-governance/logs/moratorium-tracker-log.md` with the
   snapshot values from steps 2-5, so the next run has something to diff
   against. Additive only — never overwrite a prior entry; if a figure needs
   correcting, add a `corrected YYYY-MM-DD:` line rather than editing history
   out (matching this workspace's knowledge-base discipline).

8. **Offer next steps:**

   > 1. **Full camp-by-camp deep dive** — pull every listed stakeholder's full
   >    current position statement, not just a summary
   > 2. **Company-exposure cross-check** — run this against a specific SRM
   >    company (lobbying filings + which camps have publicly named them)
   > 3. **HTML dashboard** — reuse `cross-border-wealth/skills/legal-dashboard`'s
   >    template to render the camp table + signatory trendline
   > 4. **CBD/state-law cross-reference** — hand the "Deltas since last run"
   >    off to whichever skill in this domain tracks the CBD moratorium /
   >    state-legislature bills, to check whether an advocacy shift lines up
   >    with a regulatory one
   > 5. **Something else**

## Verification

Every figure in this skill's output is tagged with **both** a
`guardrails.md`-style provenance tag and a `[V]/[S]/[D]/[I]` confidence tag —
neither substitutes for the other. A `[web search — verify]`-provenance,
`[S]`-confidence figure is the weakest combination this skill should ever ship
without flagging it explicitly to the user. Signatory counts, camp positions,
and lobbying figures all change; nothing here is evergreen. If a claim can't
be re-verified in the current run (source unreachable, page restructured),
say so and carry forward the last-verified value with its original date
rather than silently dropping it or silently treating it as still current.
