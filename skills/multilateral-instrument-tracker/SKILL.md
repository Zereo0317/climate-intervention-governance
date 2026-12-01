---
name: multilateral-instrument-tracker
description: >
  Track whether multilateral treaties, conventions, and soft-law instruments actually
  reach solar radiation management (SRM) / solar geoengineering activity -- the CBD's
  de facto moratorium, ENMOD, UNFCCC/Paris silence, the London Protocol 2013 Amendment,
  and the ICJ's 23 July 2025 Advisory Opinion on climate obligations. Answers "is this
  instrument in force, does its text engage this activity, what enforcement (if any)
  attaches" -- the treaty-mapper/pillar-two-tracker pattern applied to a domain that is
  mostly soft law and contested applicability rather than settled treaty rates.
argument-hint: '[instrument name | activity type | "full applicability scan" | "dossier: <company/project>" | --verify]'
tools:
  - web_search
  - web_fetch
  - case-law-search_search_eu_law
  - case-law-search_unified_search
  - case-law-search_search_cbd_decisions
categories:
  - treaty-applicability
  - compliance
version: 0.1.0
---

# /multilateral-instrument-tracker

Maps which multilateral instruments engage a given SRM/geoengineering activity, whether each
instrument is actually in force for that purpose, and what enforcement mechanism (if any)
attaches. Unlike a tax-treaty lookup, most answers here are "soft law, not yet in force, or
disputed" — the skill's job is to state that precisely rather than round it up to a firmer answer
than the sources support.

---

## RESEARCH NOTES — NOT LEGAL ADVICE

Every output of this skill is preliminary research, not legal advice, and does not create an
attorney-client relationship. SRM/geoengineering governance is a fast-moving, soft-law-dominated,
genuinely contested area of international law — a stale or overstated applicability claim is
liability-adjacent if a reinsurer, law firm, SRM company, or advocacy group relies on it.
**Review every applicability determination with qualified counsel in the relevant jurisdiction(s)
before acting on it.** This skill surfaces what the instruments say and what confidence the
underlying sources support; it does not, and cannot, adjudicate a live legal dispute.

---

## Instructions

1. **Load the practice profile.** Read
   `~/.claude/plugins/config/legal-engineering/climate-intervention-governance/CLAUDE.md` if it
   exists and is populated (client/matter context, risk posture, house style). If it's still a
   template or doesn't exist yet, proceed with a general answer and note that running the
   domain's cold-start interview would sharpen future output.

2. **Load the tracker.** Read
   `references/multilateral-instruments-srm.md` in full before answering — it is the maintained
   applicability tracker for this domain (six instruments/bodies × representative activity types
   in § 8, plus a regime × jurisdiction party-status matrix in § 9), each cell tagged with the
   4-tier confidence taxonomy below. Do not re-derive the underlying
   research from scratch each call; use the tracker as the source of truth and only fall back to
   fresh web search for (a) anything the tracker flags as needing re-verification, or (b) a query
   the tracker doesn't cover.

   For the CBD instrument specifically, `case-law-search_search_cbd_decisions` (shared westlaw-mcp
   server) can now fetch verified metadata + a direct PDF link for a *known* decision id
   (currently `X/33` and `XIII/14` -- the two geoengineering-moratorium decisions) straight from
   cbd.int, which is faster and more reliable than reading a web-search snippet. Use it to
   double-check a decision number before citing one externally: this tracker has twice cited the
   wrong COP16 decision number in past revisions before landing on the corrected **16/22** (see
   the correction history in `references/multilateral-instruments-srm.md` § 2) -- exactly the
   kind of citation error a direct primary-source check catches faster than re-reading a search
   snippet. Its curated set does not yet cover arbitrary decision numbers like 16/22, though --
   cbd.int exposes no general decision-search API -- so anything outside `X/33`/`XIII/14` still
   needs `web_search`/`web_fetch` against cbd.int/decisions directly.

3. **Determine the query type** from `$ARGUMENTS`:
   - **Instrument lookup** — "Is the CBD moratorium binding?" / "Has the London Protocol
     amendment entered into force?" → answer from the tracker's per-instrument section.
   - **Activity-type applicability scan** — "Does anything cover outdoor stratospheric aerosol
     injection?" / "What applies to a marine cloud brightening pilot?" → answer from the
     tracker's cross-instrument applicability matrix (§ 8).
   - **Jurisdiction party-status lookup** — "Is the EU a CBD Party?" / "Has China accepted the
     London Protocol 2013 Amendment?" / "What's Mexico's national SRM law?" → answer from the
     tracker's regime × jurisdiction applicability matrix (§ 9). If the jurisdiction isn't one
     of the rows already there, say so rather than guessing or inferring from a similar
     jurisdiction, and offer a fresh `web_search` to fill the gap.
   - **Company/project dossier component** — "Dossier: [Company]" → apply the matrix to the
     named actor's disclosed activities, following the worked-example discipline in step 6.
   - **Full applicability scan** — walk every instrument in the tracker against a described
     activity, in order (CBD → ENMOD → UNFCCC/Paris → London Protocol → ICJ AO → C2G-vacuum
     note).
   - **`--verify`** — re-run the monitoring checklist (tracker § 10) via fresh web search /
     `web_fetch` against primary sources (`cbd.int`, `imo.org`, `unfccc.int`, the ICJ's own
     publication of the Advisory Opinion) and report what changed since the tracker's last
     "substantively reviewed" date.

4. **The 4-tier confidence taxonomy — use it on every claim, not just the tracker's.** This
   domain needs finer grain than the plugin's usual binary source-tagging
   (`cross-border-wealth/references/guardrails.md`'s `[Westlaw]` / `[model knowledge — verify]`
   system), because even a claim from a solid primary source can have genuinely contested
   *application*. Tag every substantive claim:

   | Tag | Meaning | Downstream handling |
   |---|---|---|
   | **[V]** Verified / multi-source | Confirmed by multiple independent authoritative sources; not seriously contested | State directly, cite the source |
   | **[S]** Single-source | One credible source, not independently cross-checked | State with the single-source flag; recommend verification before reliance |
   | **[D]** Disputed / contested | Qualified sources actively disagree on the legal conclusion | Present both readings, name who holds which, state it's unresolved — never pick a side as "the" answer |
   | **[I]** Inferred / advocacy interpretation | No direct authority states this; a reasonable extension, an advocacy group's reading, or a negative inference from absence of evidence | State explicitly as inference/advocacy reading, not as a holding or rule |

   **A [D] or [I] tag is often the most important finding in this domain** — it marks exactly
   where a client's exposure is least predictable. Never silently upgrade a [D]/[I] claim to [V]
   in a downstream deliverable (this is the plugin's cross-skill severity floor, applied to
   confidence instead of risk severity — see `cross-border-wealth/references/guardrails.md`).

5. **For each instrument in scope, assess:**
   - **Legal form** — binding treaty text, COP decision (soft law), advisory opinion, or NGO
     convener (not an instrument at all — flag if the user is conflating one with the others).
   - **Status** — in force generally? in force *for this specific provision or amendment*? (the
     London Protocol Protocol itself is in force; its 2013 geoengineering Amendment is not.)
   - **Scope** — what activities does the *text* actually describe, independent of what
     commentators say it should cover.
   - **Enforcement mechanism** — is there a body that could actually act on a violation? (Answer
     for every instrument here except the ICJ AO's general state-responsibility framework is
     effectively none.)
   - **Reservations / carve-outs** — e.g., the CBD moratorium's small-scale-research exception;
     the London Protocol Amendment's ocean-fertilization-only Annex 4 listing.
   - **Confidence tag**, per the taxonomy above.

6. **Worked-example / dossier discipline.** When applying the matrix to a named company or
   project (e.g., a "does Instrument X reach Company Y's disclosed activity" query):
   - Separate **"is the instrument's text engaged"** from **"has any body ruled or enforced
     against this actor."** For essentially every instrument in this tracker, the honest answer
     to the second question is "no body exists that could" — say that explicitly, don't let it
     get absorbed into a vague "may be in violation."
   - If the basis for an applicability claim is advocacy commentary (e.g., an NGO statement that
     a company's plans "would likely violate" the CBD moratorium), attribute it by name, tag it
     [S]/[I] as appropriate, and state plainly that it is not a Secretariat finding, filed
     complaint, or judicial/quasi-judicial determination.
   - Never use the word "violates" for a soft-law or not-yet-in-force instrument without a
     qualifier — there is no legal violation without a binding, in-force obligation. Use
     "engaged," "falls within the scope of," or "acts contrary to the political consensus of"
     instead, and reserve "violates" for genuine binding-and-in-force breaches.

7. **Governance-vacuum flag.** C2G (Carnegie Climate Governance Initiative) closed permanently
   31 Dec 2023. **Never suggest routing a client to C2G** for governance dialogue, comment, or
   convening — it does not exist anymore. If the query is "who should we talk to about SRM
   governance," name the vacuum explicitly (no neutral convener has filled the role) rather than
   defaulting to the most familiar pre-2024 name. List the non-neutral bodies that do exist
   (SRM360, CIEL, ETC Group/Geoengineering Monitor, the Solar Geoengineering Non-Use Agreement
   initiative) with their institutional orientation stated, not presented as neutral.

8. **Produce the applicability answer** in this shape:

   ```
   Activity: [description]

   | Instrument | Engaged? | Status | Enforcement | Confidence |
   |---|---|---|---|---|
   | CBD moratorium | Yes/No/Partial | Soft law, standing | None | [tag] |
   | ENMOD | Yes/No/Disputed | In force (hostile-use only) | Never-used Consultative Cttee | [tag] |
   | UNFCCC/Paris | No | Silent | N/A | [tag] |
   | London Protocol 2013 Amdt | Yes/No/N-A (scope) | Not in force (6/~54 ratified) | IMO once in force | [tag] |
   | ICJ AO (23 Jul 2025) | Backdrop-relevant | Declaratory of customary law | State responsibility (general) | [tag] |

   Bottom line: [one paragraph — what's actually engaged, what enforcement (if any) is real,
   what's advocacy interpretation vs. settled]
   ```

9. **Offer next steps:**

   > **What next?**
   > 1. **National permitting cross-check** — hand off to the domain's national
   >    permitting/experiment-approval scanner for the specific jurisdiction(s) where the
   >    activity would occur (multilateral engagement doesn't tell you what's actually
   >    prohibited domestically — that's almost entirely a national/state-law question in this
   >    domain).
   > 2. **Company/project dossier** — build the full exposure dossier (legal-status + funding +
   >    controversy layers), using this tracker's output as the multilateral-law component.
   > 3. **Deep dive on one instrument** — full text-and-travaux analysis of a single instrument.
   > 4. **`--verify`** — refresh this tracker's monitoring checklist against primary sources now.
   > 5. **HTML dashboard** — render the applicability matrix as an interactive status dashboard
   >    (reuse `cross-border-wealth/references/dashboard-template.md` pattern).
   > 6. **Something else**

## Verification

Every claim in `references/multilateral-instruments-srm.md` is dated and confidence-tagged.
Ratification counts, COP decision numbers, and "in force" statuses are exactly the kind of fact
that goes stale fastest in this domain — before quoting any of them externally (to a client, in
a published dossier, in marketing copy), re-check against the primary source named in the
tracker's monitoring checklist (§ 10 of that file), not against this skill's cached understanding
of it. When a `--verify` pass changes a tracked fact, update the reference file in place (correct
in place + date the correction, per the workspace's additive-not-destructive update discipline)
rather than silently changing the number.
