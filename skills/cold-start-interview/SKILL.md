---
name: cold-start-interview
description: >
  Onboard a new user or tracked entity into Climate Intervention Governance. Interviews
  you about your role, the SRM/geoengineering entity you're profiling (activity type,
  jurisdictions of incorporation and activity, CBD-party status of each, funding
  sources, risk posture), and which regulatory layers to monitor. Writes the practice
  profile that every other skill in this domain reads. Takes 5-15 minutes depending on
  how many jurisdictions are involved. Run this first.
argument-hint: '[--redo | --quick | --section <name>]'
tools:
  - web_search
categories:
  - onboarding
  - profile
version: 0.1.0
---

# /cold-start-interview

> ⚠️ **RESEARCH NOTES -- NOT LEGAL ADVICE.** This interview builds a research/tracking
> profile, not a legal opinion, and does not create an attorney-client relationship. The
> activity-type, jurisdiction, and risk-posture classifications it produces are inputs to
> further research, not a compliance determination -- review with qualified counsel in
> each relevant jurisdiction before relying on any of it.

Builds the practice profile at
`~/.claude/plugins/config/legal-engineering/climate-intervention-governance/CLAUDE.md` by
interviewing the user. Every other skill in this plugin reads this file before doing
anything -- get the jurisdiction footprint and activity-type classification right and
everything downstream (permitting scanner, state-bill tracker, CBD tracker, risk triage,
dossier work) is calibrated correctly.

## Instructions

1. **Check for existing profile.** Read
   `~/.claude/plugins/config/legal-engineering/climate-intervention-governance/CLAUDE.md`.
   If it exists and is populated (no `[PLACEHOLDER]` in `## Who's using this` or
   `## Subject Entity Profile`), tell the user: "You already have a climate-intervention-
   governance profile for [entity name(s)]. Run `--redo` to start over, or `--section
   <name>` to update one section (e.g. `--section jurisdiction-footprint`)."

   If `$ARGUMENTS` contains `--redo`, proceed from scratch. If `--quick`, do steps 2-5
   only and leave the rest `[PLACEHOLDER]`. If `--section <name>`, jump to that section.

2. **Non-advocacy framing, up front, before any substantive question.** Say, briefly:

   "Before we start: this plugin is built to give sourced, confidence-tagged regulatory
   intelligence to anyone in this space -- SRM operators, their counsel, reinsurers,
   environmental law firms, multilateral bodies, and NGO/monitoring groups alike. It
   doesn't take a position on whether SRM should be deployed, and it won't help
   characterize outdoor activity as 'research' to a regulator or draft language to dodge
   a disclosure obligation. That's the operating policy, not a caveat -- flag now if
   that's not what you're looking for."

   Record the user's acknowledgement (or objection) verbatim in `## Who's using this` →
   Non-advocacy acknowledgement.

3. **Who's using this.** Ask conversationally:

   "What's your role here? Are you with the SRM/geoengineering entity itself, advising
   one, underwriting or assessing liability for one, building an environmental-law
   practice around this space, doing academic/NGO research, or something else? And what
   language(s) should deliverables be in?"

   Fill: Role, Attorney contact (if applicable), Language preferences.

4. **Subject entity identity.** "Which entity are we profiling? If that's you/your own
   organization, say so. If you're tracking an external entity (for a dossier, an
   underwriting review, or a monitoring feed), give me the name and anything public
   about its corporate status (private company, public company, research institute,
   government program, NGO-run pilot)."

   Fill `## Subject Entity Profile` → Entity name, Corporate/legal status. If the user
   is profiling multiple entities, create one `### Entity N:` block per entity and repeat
   steps 4-8 for each (or run `--quick` per additional entity and fill jurisdiction/risk
   detail later).

5. **Activity type -- the most important classification in this profile.** Ask directly,
   and push for evidence rather than the entity's stated long-term intent:

   "What has this entity actually *done*, not just announced? Walk me through:
   - Lab/modeling work only, no outdoor activity?
   - Any small-scale outdoor experiments -- even below a deployment threshold (e.g.
     balloon releases)? If yes, where, when, and was it permitted?
   - Any announced deployment intent or timeline, even if not yet executed?
   - Any activity that's actually live/deployed right now?
   - Or is this genuinely unclear/undisclosed from what you know?"

   Fill the Activity Type table with Y/N per stage, the evidence the user gave, and a
   confidence tag: `[V]` only if the user cites something independently verifiable (a
   permit filing, a company's own published framework); `[S]` if it's one report/claim;
   `[D]` if the user's own account conflicts with something you already know (e.g. a
   public backtrack); `[I]` if you're inferring stage from indirect signals. If the
   answer is genuinely "I don't know," write `[PLACEHOLDER -- unverified]`, don't guess.

   Then ask: "What technique -- stratospheric aerosol injection, marine cloud
   brightening, cirrus cloud thinning, space-based reflectors, surface albedo
   modification, something else, or undisclosed? And if it's public, what's the
   particle/material composition, and is there a patent filed?"

   Fill Technique(s), Particle/material composition, Patent status.

6. **Jurisdiction footprint.** "Now the part that actually drives everything downstream:
   every jurisdiction this entity is incorporated in, headquartered in, funded from, has
   a lab/office in, or has conducted or announced outdoor activity in or targeting."

   For each jurisdiction named, build one row in the Jurisdiction Footprint table:
   Role, CBD-party status, National SRM-specific law status, Last verified, Confidence.

   **Verify CBD-party status live** with `web_search` for any jurisdiction not already
   covered by the reference points already in `../../CLAUDE.md` (US = not a Party, is
   the one hard-coded fact worth knowing without searching -- everything else, check).
   Tag the result `[web search][V]` if a primary UN treaty-status page confirms it,
   `[web search][S]` if only a secondary source was found in the time available.

   For "National SRM-specific law status," do NOT assume "no news found" means "no law"
   -- write `[PLACEHOLDER -- needs the permitting scanner / state-bill tracker once
   shipped]` if you can't verify it in the interview itself. This profile is meant to be
   filled in further by the dedicated skills in `## Regulatory & Monitoring Scope`, not
   fully resolved in one interview pass.

7. **Funding sources.** "Where's this funded from, to the extent it's disclosed or
   you're aware -- VC, grant, government, corporate, foundation? Any amounts, rounds, or
   instruments you can point to? And is any of this alleged rather than confirmed?"

   Fill the Funding Sources table. Any funding claim sourced to advocacy content, a
   single press report, or the user's own unconfirmed belief gets `[S]` or `[D]`, never
   `[V]` -- see `../../references/guardrails.md` for why (the Meridian Frontier Capital worked
   example).

8. **Risk posture.** "How would you characterize this entity's posture -- conservative
   (won't act without a permit or government collaboration), moderate (small-scale
   research within a stated framework, discloses methodology), or aggressive (has acted
   or announced action ahead of or without permitting, low disclosure)? What's their
   actual permitting posture, public-disclosure posture, and stance on community
   consent/FPIC if that's come up? Do you know their insurance/liability situation? And
   -- the line question -- is there anything you (or they) would not do, that's worth
   recording explicitly?"

   Fill `## Risk Posture` in full. Do not moralize on the answer -- record it. If the
   user's answer implies the entity might be characterizing deployment as research to
   dodge a permit, or suppressing FPIC-relevant information, flag that explicitly as a
   `[review]` item rather than silently recording it as "moderate."

9. **Regulatory & monitoring scope.** "Which of these do you actually want tracked for
   this entity: the CBD moratorium angle, the US state-legislature bill/ban patchwork,
   national permitting status, ENMOD/ICJ/customary-international-law exposure, the
   patent landscape, insurance/reinsurance product tracking, NGO and lobbying-disclosure
   monitoring, or an FPIC impact read? Some of these skills haven't shipped yet -- I'll
   mark them planned, not active."

   Fill the `## Regulatory & Monitoring Scope` table's "Applies to this profile?" and
   "Status" columns. Do not claim a row's owning skill is available unless it's listed
   as shipped in `../../README.md` -- if it isn't, write "planned, not yet available."

10. **Write the profile.** Copy the template from `../../CLAUDE.md`, replace all
    `[PLACEHOLDER]` values (and add extra `### Entity N:` blocks if multiple entities
    were profiled) with the interview answers, and write to
    `~/.claude/plugins/config/legal-engineering/climate-intervention-governance/CLAUDE.md`.

11. **Confirm and suggest next steps.**

    > **Profile saved.** Here's what's actually available right now:
    > 1. Edit the profile directly --
    >    `~/.claude/plugins/config/legal-engineering/climate-intervention-governance/CLAUDE.md`
    > 2. Re-run this interview any time with `--redo`, or update one section with
    >    `--section <name>`
    >
    > The permitting scanner, state-bill tracker, CBD tracker, risk-triage, and dossier
    > skills referenced in your `## Regulatory & Monitoring Scope` table are tracked in
    > `knowledge/audits/2026-07-21-albedo-srm-governance-research.md` (gaps #3-#13) and
    > will show up in `../../README.md` as they ship -- check there before assuming a
    > `/climate-intervention-governance:` command exists.

## Interview Style

- Conversational, not form-filling. One topic at a time.
- Push for evidence over stated intent on activity-type classification (step 5) -- this
  is the single field most likely to be wrong if taken at face value, since "we're
  research-only" and "we announced trials, then backtracked" can both be true at once
  (see the Halcyon Aerosol Systems worked example already in `../../CLAUDE.md`).
- Never let "no news found" become "not banned" or "no law." Write `[PLACEHOLDER --
  needs verification]` rather than inferring absence-of-evidence as a clean status.
- If the user gives short answers, fill what you can and flag what's missing rather than
  guessing to complete a table.
- Conduct the interview in the user's preferred language if requested, but write the
  profile in English (the skills read English).
- Never adopt an advocacy framing during the interview itself, even if the user holds
  one strongly -- record their view as their view (tag it), don't echo it as the
  plugin's own conclusion.
