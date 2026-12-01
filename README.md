<div align="center">
  <img src="assets/readme/banner.png" alt="Climate Intervention Governance" width="800">

  <br />

  # Climate Intervention Governance

  Neutral regulatory & governance-intelligence tracking for solar radiation management (SRM) and related climate-intervention technologies

  <p align="center">
    <a href="#quickstart">Quickstart</a>
    ·
    <a href="#skills">Skills</a>
    ·
    <a href="#reference-data">Reference Data</a>
    ·
    <a href="#use-with-ai-agents">Use with AI Agents</a>
    ·
    <a href="#examples">Examples</a>
    ·
    <a href="#mcp-wiring">MCP Wiring</a>
    ·
    <a href="CLAUDE.md">Practice Profile</a>
    ·
    <a href="LICENSE">License</a>
  </p>

  [![License: MIT](https://img.shields.io/badge/license-MIT-00C586.svg)](LICENSE)
  [![Skills](https://img.shields.io/badge/skills-12-4c1.svg)](skills/)
  [![Status](https://img.shields.io/badge/status-research_prototype-lightgrey.svg)](#community--support)
  [![Posture](https://img.shields.io/badge/posture-neutral%2Fnon--advocacy-orange.svg)](CLAUDE.md)

</div>

📎 _Origin: grew out of an internal SRM/geoengineering governance research pass (July 2026) that found a soft-law-dominated, contested-fact domain with no existing product combining news/discourse monitoring with legal/regulatory tracking for SRM specifically._

## About Climate Intervention Governance

Climate Intervention Governance is a Claude Code plugin that treats the fragmented,
fast-moving legal/regulatory landscape around **solar radiation management and related
albedo-modification techniques** — stratospheric aerosol injection (SAI), marine cloud
brightening (MCB), cirrus cloud thinning, space-based reflectors, and surface/ground
albedo modification — as a governance-intelligence problem, not an arbitrage target.

It tracks what's actually banned, permitted, disputed, or simply silent for a given SRM
technique in a given jurisdiction, for whoever needs an accurate picture: SRM operators
and their counsel, reinsurers assessing liability exposure, environmental law practices,
multilateral bodies and Global South delegations, and NGO/monitoring groups alike.

**Core principle: neutral governance intelligence, not advocacy, and not evasion.** This
plugin does not help an entity characterize deployment as "research" to dodge a permit,
does not adopt a position in the live moral-hazard/justice/termination-shock ethics
debate, and does not treat "no news found" as "not banned." See [`CLAUDE.md`](CLAUDE.md)
→ *Domain Scope & Philosophy* for the full statement.

### ⚠️ Research notes only — not legal advice

Every deliverable this plugin produces carries a "RESEARCH NOTES — NOT LEGAL ADVICE"
header by default (see [`CLAUDE.md`](CLAUDE.md) and
[`references/guardrails.md`](references/guardrails.md)). Review with qualified counsel in
each relevant jurisdiction before relying on any output for a permitting, compliance,
underwriting, or disclosure decision.

### Why use it

- **Confidence-tagged, not confidence-washed.** Every non-trivial factual claim carries a
  four-tier taxonomy — `[V]`erified / `[S]`ingle-source / `[D]`isputed / `[I]`nferred —
  so a single-source allegation never renders the same as a verified primary-source fact.
- **Covers the layer that's actually moving.** CBD decisions and treaty questions shift on
  a multi-year cadence; the US state-legislature layer moves every session. Skills are
  prioritized (P0/P1/P2) to match — the fast-moving layer gets first-class tracking, not
  the more prestigious one.
- **Serves both sides of the table without taking one.** An SRM operator and its NGO
  critics are both plausible users of the same tracker. Editorial neutrality is a stated
  policy in [`CLAUDE.md`](CLAUDE.md), not a marketing line.
- **Silence is never treated as permission.** No jurisdiction has ever affirmatively
  permitted outdoor SRM — an empty cell in a jurisdiction matrix means "no rule found,"
  and every skill says so explicitly rather than letting the gap read as a green light.
- **Built on real regulatory data sources.** CourtListener, Congress.gov, LegiScan,
  Senate LDA, EUR-Lex, the ICJ document archive, and patent databases — not just a
  language model's memory of "what SRM law probably looks like."

**Available as:**

- 🔌 _A Claude Code plugin — 12 skills, hooks, and cookbooks, installable from this
  repo's own marketplace (see [Quickstart](#quickstart))._
- 🌐 _A standard MCP toolchain — the servers wired into [`.mcp.json`](.mcp.json) (Exa
  search, a web-fetch reader, sequential-thinking, and AustLII Australian case law) are
  ordinary protocol-level MCP servers, usable from Claude Desktop, Cursor, or any other
  MCP-compatible client — not exclusive to Claude Code. See [MCP Wiring](#mcp-wiring)._

## Quickstart

### Prerequisites

- [Claude Code](https://claude.com/claude-code) (or any MCP-compatible agent client for
  the MCP-server layer alone — see [Use with AI Agents](#use-with-ai-agents))
- Optional, free-tier API keys for deeper coverage: LegiScan (state bills), Senate LDA
  (lobbying disclosures), CourtListener, Congress.gov — the plugin works with none of
  these configured, falling back to web search/fetch, and gets more precise as you add
  them (see `userConfig` in [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json)).

### Step 1: Install the plugin

```bash
# Add this repo as a Claude Code plugin marketplace (one-time)
claude plugin marketplace add Zereo0317/climate-intervention-governance

# Install the plugin
claude plugin install climate-intervention-governance@climate-intervention-governance
```

### Step 2: Build your practice profile

```bash
/climate-intervention-governance:cold-start-interview
```

This asks who you are (operator, counsel, reinsurer, NGO, academic, journalist…), which
entity/jurisdictions you're tracking, and writes the answers into
[`CLAUDE.md`](CLAUDE.md) — every skill reads that file before doing anything, so fixing
something there fixes it everywhere.

### Step 3: Run a skill

```bash
/climate-intervention-governance:state-legislature-tracker "Texas"
/climate-intervention-governance:permitting-scanner "France"
/climate-intervention-governance:company-exposure-dossier "<company name>"
```

## Skills

All 12 skills shipped as of the 2026-07-25 reconciliation pass:

| Skill | What it does | Priority |
|---|---|---|
| `cold-start-interview` | Onboard: role, subject entity's activity type, jurisdiction footprint + CBD-party status, funding sources, risk posture, monitoring scope | — |
| `permitting-scanner` | National outdoor-experiment permitting/legal-status scanner, 8-dimension scored matrix | P0 |
| `state-legislature-tracker` | US state-legislature SRM/geoengineering bill/ban tracker (LegiScan + seed table); distinguishes genuine SRM bans from traditional cloud-seeding carve-outs | P0 |
| `multilateral-instrument-tracker` | CBD-moratorium / multilateral-instrument applicability tracker | P1 |
| `srm-risk-triage` | SRM governance risk-classification/triage | P1 |
| `icj-customary-law-tracker` | ICJ / customary-international-law tracker (23 July 2025 Advisory Opinion and its contested reach) | P1 |
| `patent-landscape-mapper` | IP/patent landscape mapper | P2 |
| `liability-insurance-tracker` | Liability/insurance-reinsurance market tracker | P2 |
| `moratorium-movement-tracker` | NGO/moratorium-movement + lobbying-disclosure (LDA.gov) tracker | P2 |
| `fpic-impact-assessment` | Free, Prior and Informed Consent (FPIC) / Indigenous-rights impact assessment | P2 |
| `company-exposure-dossier` | Company-specific controversy/legal-status dossier workflow (litigation, lobbying, funding, permits, personnel signal) | P2 |
| `srm-jurisdiction-dashboard` | Generates HTML dashboards — multilateral-instrument matrix, national permitting map, US state-by-state tracker, EU statement timeline — with confidence-badge rendering | — |

**0 agents** ship in the top-level `agents/` directory (it's an empty placeholder); the
plugin's automation instead lives in [`cookbooks/`](cookbooks/) — see [Use with AI
Agents](#use-with-ai-agents) below.

## Reference Data

| Reference | Content |
|---|---|
| [`references/guardrails.md`](references/guardrails.md) | Domain-local citation-provenance tags + the four-tier confidence taxonomy (`[V]`/`[S]`/`[D]`/`[I]`), with SRM-specific source tags and worked examples |
| [`references/national-srm-status.md`](references/national-srm-status.md) | US federal + state SRM ban/carve-out status, Mexico's ban, EU non-binding instruments, multilateral-overlay table |
| [`references/multilateral-instruments-srm.md`](references/multilateral-instruments-srm.md) | Per-instrument deep dives (CBD, ENMOD, UNFCCC/Paris, London Protocol, ICJ AO), cross-instrument applicability matrix |
| [`references/case-atlas.md`](references/case-atlas.md) | Case-atlas entry for the 23 July 2025 ICJ Advisory Opinion |
| [`references/worked-example-halcyon-dossier.md`](references/worked-example-halcyon-dossier.md) | Condensed worked example of a `company-exposure-dossier` output, showing the expected tagging discipline and tone |

## Use with AI Agents

### Claude Code

This plugin's native fit. Beyond the 12 skills above, it ships:

- **Hooks** ([`hooks/hooks.json`](hooks/hooks.json)) — a `SessionStart` notice ("research
  notes only, not legal advice") and a `PreToolUse` privacy/privilege classifier
  ([`hooks/privacy-check.sh`](hooks/privacy-check.sh)) that runs before `Write`, `Edit`,
  `WebFetch`, and MCP tool calls, tagging content as privileged / confidential / public
  (including SRM-specific patterns: unpublished patent filings, pre-permit correspondence,
  undisclosed funding, government-relations strategy).
- **Cookbooks** ([`cookbooks/moratorium-monitor/`](cookbooks/moratorium-monitor/)) — a
  scheduled headless-agent config that tracks Solar Geoengineering Non-Use Agreement
  signatory growth, NGO position-statement shifts across the three advocacy camps, and
  federal lobbying-disclosure activity via four `haiku`-model subagents (`signatory-
  tracker`, `position-statement-watcher`, `lobbying-scanner`, `movement-alerter`). One
  subagent's tool list includes `case-law-search_search_lobbying_disclosures` alongside
  `WebFetch` — until the MCP placeholder below is resolved, it runs on the `WebFetch`
  fallback only.

### Any MCP Client

[`.mcp.json`](.mcp.json) wires in four servers that speak plain MCP — nothing about them
is Claude-Code-specific, so any MCP-compatible host (Claude Desktop, Cursor, etc.) can
point at the same config:

| Server | Transport | Purpose |
|---|---|---|
| `exa` | remote (SSE) | Exa AI search — NGO publications, expert commentary, law-firm publications, academic papers, regulatory news, any language |
| `fetch` | local (`uvx mcp-server-fetch`) | Reads any URL and converts it to clean text — CBD Secretariat decisions, bill pages, permitting-authority notices, NGO/monitor reports |
| `auslaw` | local (`npx github:russellbrenner/jurisd`) | AustLII — Australian case law and legislation, with PDF OCR |
| `sequential-thinking` | local (`npx @modelcontextprotocol/server-sequential-thinking`) | Structured multi-step reasoning for multi-jurisdiction comparisons and genuinely disputed treaty-applicability questions |

See [MCP Wiring](#mcp-wiring) for the two servers that **aren't** live yet, and why.

## Examples

**Example 1 — Tracking a state bill before it passes**

```text
Goal: Confirm whether a specific US state has an enacted or pending SRM/geoengineering
ban before advising on field-test timing.

User: "Has Tennessee's SRM ban actually taken effect, and is there anything pending
       in Texas?"

Agent response:
"Tennessee: enacted — an outright ban on stratospheric aerosol injection and related
 activities, in force. [LegiScan][V]
 Texas: no enacted SRM ban found; the state's existing weather-modification statute has
 a cloud-seeding carve-out that does NOT extend to SRM/SAI — these are two structurally
 different things even though press coverage sometimes conflates them.
 [LegiScan][S — re-check current-session status before relying on this]"

# What happens under the hood:
- Classifies each bill as a genuine SRM/SAI ban vs. a traditional weather-modification
  statute with a cloud-seeding carve-out — never conflating the two
- Prefers LegiScan (if configured) for primary-source bill text; falls back to WebFetch
  against public trackers (srm360.org, factually.co) otherwise
- Tags every status claim [Source][Confidence]; a jurisdiction with no bill found is
  reported as "no rule found," never as "permitted"
```

**Example 2 — Company exposure dossier**

```text
Goal: Build a sourced, confidence-tagged dossier on a named SRM company before a
reinsurer underwrites (or an NGO publishes on) its activity.

User: "Give me everything on [SRM startup] — litigation, lobbying, funding, permits,
       and any employee/whistleblower signal."

Agent response (condensed):
"No lawsuit or government investigation found (absence-of-evidence, not a clearance).
 A lobbying-disclosure lapse is verified across two independent outlets; the commonly
 cited fee figure could not be re-verified and should be confirmed against
 lda.senate.gov before external use.
 A funding round is verified via multi-outlet coverage; a separate funding-tie
 allegation from a single outlet remains disputed, with no primary documentation found.
 No permit was ever sought or granted in any country; an announced outdoor-trial plan
 was later publicly walked back in an on-record statement."

# What happens under the hood:
- Runs all five facets (litigation, lobbying, funding, permits, personnel signal) and
  flags naming collisions before they get conflated with the subject
- Routes the permitting and multilateral-instrument facets to the sibling
  `permitting-scanner` and `multilateral-instrument-tracker` skills rather than
  re-deriving them
- Produces a claims inventory + citation-verification table with an explicit confidence
  mix (e.g. "3 [V] / 7 [S] / 1 [D] / 0 [I]") so reliability is visible at a glance
- See `references/worked-example-halcyon-dossier.md` for the full worked version of
  this example, using a fictional named company modeled on a real July 2026 research pass
```

## Domain Covered

- **SRM/albedo-modification techniques:** stratospheric aerosol injection (SAI), marine
  cloud brightening (MCB), cirrus cloud thinning, space-based reflectors, surface/ground
  albedo modification.
- **Out of scope for now:** carbon dioxide removal (CDR), ocean alkalinity enhancement,
  and other climate-intervention categories under a different legal architecture — the
  plugin flags and scopes down rather than silently applying SRM-specific rules to them.

## Key Design Principles

1. **Confidence over confidence-washing.** A single-source allegation and a verified
   primary-source fact must never render the same on the page.
2. **Silence is not permission.** An empty cell in a jurisdiction matrix means "no rule
   found," not "clear to proceed."
3. **Track where the change is actually happening.** The fast-moving US state-legislature
   layer is P0; the more prestigious multilateral/treaty layer is P1 — resourcing follows
   the pace of change, not prestige.
4. **Serve both sides of the table without taking one.** Editorial neutrality is enforced
   by the Decision Posture and non-advocacy rules in [`CLAUDE.md`](CLAUDE.md), not left as
   a marketing line.
5. **Doctrinal white space gets flagged, not filled in.** Where an advocacy organization
   asserts a legal doctrine that hasn't actually been established — FPIC-for-SRM is the
   running example — the plugin says the doctrine doesn't exist yet rather than
   manufacture the missing precedent.

## MCP Wiring

Four servers in [`.mcp.json`](.mcp.json) are live standard MCP servers (see the table in
[Use with AI Agents](#use-with-ai-agents)). Two more are documented placeholders, not
working servers — pointing either at a broken path or a silently-wrong URL would be worse
than being upfront that they aren't wired in yet.

**case-law-search** — the shared legal-research wrapper (CourtListener, Congress.gov,
Federal Register, eCFR, EUR-Lex, SEC EDGAR, LegiScan, Senate LDA, ICJ archive) — is
**not currently wired in**, and `.mcp.json` says so explicitly via a
`_PLACEHOLDER_westlaw_classic` documentation key.

**Why:** this plugin was extracted from a monorepo where that server lived in a sibling
`westlaw-mcp` folder (`../westlaw-mcp`, shared with two other plugins). That folder isn't
part of this standalone repo, and — confirmed 2026-07-29 — the underlying toolset has no
cloud-reachable endpoint anywhere yet; it exists only as an internal stdio subprocess
inside a different, unrelated system. Pointing `.mcp.json` at either the old relative path
or a placeholder URL would both be dishonest in different ways, so neither happened.

**What this means in practice:** every skill that would use this server
(`state-legislature-tracker`, `moratorium-movement-tracker`, `icj-customary-law-tracker`,
`multilateral-instrument-tracker`, `patent-landscape-mapper`) already documents a
`web_search`/`web_fetch` fallback — that fallback is simply the default path today. The
related API-key fields in [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json)
(`COURTLISTENER_API_KEY`, `CONGRESS_API_KEY`, `LEGISCAN_API_KEY`, `LDA_API_KEY`) are kept
and safe to configure now — they'll be picked up automatically once a real endpoint
exists. Standing one up is an open item for the maintainer; see [`CLAUDE.md`](CLAUDE.md)
for the full context.

**Vaquill AI** is the second placeholder, added 2026-07-29. A previous `vaquill-legal`
entry pointed at `https://mcp.vaquill.com/sse`, which never resolved — and even corrected
to the right domain, that URL shape was wrong: Vaquill's real hosted product
([vaquill.ai/mcp](https://www.vaquill.ai/mcp)) is a local `uvx vaquill-mcp` package
authenticated with a `VAQUILL_API_KEY` from app.vaquill.ai, not a bare HTTP/SSE URL. It
also covers the US Code/CFR/52 state codes only — not the "8M+ court opinions" the old
description claimed. `.mcp.json`'s `_PLACEHOLDER_vaquill_legal` key has the exact entry to
restore once a key exists; `VAQUILL_API_KEY` is now scaffolded in `plugin.json`'s
`userConfig` the same way the Westlaw-related keys are. No skill or agent in this repo
depends on it by name.

**Also note:** some `skills/*/SKILL.md` and `references/*.md` files still contain
design-provenance mentions of this plugin's old monorepo siblings (`cross-border-wealth`,
`legal-pathways`) — e.g. "adapted from `cross-border-wealth/references/guardrails.md`."
Every one of those files is functionally self-contained on its own; the mentions are
historical citations to where a pattern originated, not live dependencies. See
[`CLAUDE.md`](CLAUDE.md) → *Repository — Standalone Plugin* for the full note.

## Community & Support

This is a privately maintained research tool
(`Zereo0317/climate-intervention-governance`), not an open-source community project —
there's no public Discord or contributor program to link here.

- **Issues & questions:** open a GitHub issue on this repo (visible to invited
  collaborators).
- **Maintainer:** Zereo0317 ([zereo@seges.ai](mailto:zereo@seges.ai)).
- **Legal/regulatory corrections welcome:** this domain moves fast — if you find a stale
  or wrong jurisdiction status, open an issue citing the primary source.

## License

MIT License, with a research-only disclaimer — see [`LICENSE`](LICENSE). This software
does not constitute legal advice and creates no attorney-client relationship; consult
qualified counsel in each relevant jurisdiction before relying on any output for a
permitting, compliance, underwriting, or disclosure decision.
