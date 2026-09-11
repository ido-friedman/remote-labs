# Execution platforms — deep dive on who sells physical execution to external parties

Compiled 2026-09-09. Extends and deepens (does not edit): `research/W1-W2-addendum-chemify.md`,
`research/GINKGO-CLOUD-LAB-2026.md`, `research/W2-addendum-roboRXN-and-firms.md`. Those three files
are survey-depth; this file is a deep dive on the commercial comparables that most directly compete
with or inform this repo's bet — "verification-as-a-service for physical claims," i.e. physical
experiments executed by machines, addressable over an API, no human in the loop.

Confidence tags used throughout: [confirmed] (primary source, directly states it) / [reported]
(secondary source or company claim, not independently verified) / [inferred] (my synthesis from
adjacent facts) / [unverified] (found but couldn't confirm — flagged, not asserted).

---

## 0. TL;DR table

| Player | 2026 status | Self-serve/API for physical execution? | Machine interface | Relevance to this project |
|---|---|---|---|---|
| Chemify | Growing: 200+ staff, Series B "more than $50M" (Oct 2025), Chemifarm #1 live since Jun 2025, #2 planned | **No.** No pricing page, no self-serve ordering. Enterprise BD sales only ("Partner With Us" / "Contact"). | **XDL** — real, versioned (2.0), GitLab-hosted, AGPLv3-licensed protocol language. No confirmed adoption outside Cronin's orbit. Not exposed as an API — a file format, not a hosted service. | Proves a mature, portable, hardware-abstracted synthesis-*language* can exist and reach publication-grade formalization — and that its own creator still sells the *service* around it exclusively through enterprise BD, not an API. |
| Ginkgo Cloud Lab / Datapoints | Cloud Lab launched 2026-03-02, active; Datapoints a separate, older, also-active division | **No** for both, as a product. **But** a non-public, schema-validated, agent-driven interface to the same underlying infrastructure was proven at real scale via a bespoke OpenAI/GPT-5 partnership (36,000 experiments, closed loop, ~6 months, no human in the scientific loop). | Pydantic-schema job validation → Ginkgo's proprietary **Catalyst** software → **RAC** hardware. Confirmed working via the OpenAI collaboration; not exposed to any other party. | **The strongest evidence found anywhere in this research pass that this project's core technical bet already works.** Simultaneously the clearest proof that even proven-working machine interfaces get partnership-gated, not productized, by default. |
| IBM RoboRXN / Accelerated Discovery | Still live today, but hosted platform + all APIs **confirmed shutting down 2026-10-28**; predictive layer continues only as self-hosted open code | Predictive layer: **yes**, genuinely (free sign-up, API key, `pip install rxn4chemistry`). Physical synthesis: **no**, "get in touch" only — and that path is going offline with everything else. | `rxn4chemistry` — PyPI, MIT-licensed, real SDK, actively maintained through Sept 2026. Synthesis-execution methods exist but were never confirmed self-serve against real hardware. | The best real-world proof unattended physical execution can run reliably for years at scale (3,000+ actions, 83% single-step success) — **and its dated, public sunset is the sharpest cautionary data point in this file** against an execution-is-easy reading of this project's bet. |
| Others found | Mixed — every deep-dived comparable (ECL, CMU, Strateos, Arctoris, Synthace, Automata, Culture Biosciences, Science Exchange, Lila, Periodic, Radical AI — see §4) confirms the same pattern; PostEra Manifold and Absci checked fresh this pass, both negative or trending negative | **None found**, anywhere, across the entire research pass, for physical execution specifically | Varies; PostEra has a documented predictive/matching API but routes physical synthesis through human-mediated third-party CROs, not itself | Zero-for-many across a wide, independently-researched set confirms the pattern is structural to the category, not an artifact of which companies happened to get checked. |

*(Table completed 2026-09-10, last, per this file's own instruction — see §§1–4 for full evidence and citations behind each cell.)*

---

## 1. Chemify (Lee Cronin, Glasgow)

### 1.1 Identity and 2026 status

Founded 2022 by Prof. Lee Cronin (University of Glasgow), commercializing ~two decades of Cronin
Group research (Chemputer/XDL, published in *Science* 2020). HQ Scotland (Glasgow); **200+
employees** as of this pass [confirmed, chemify.io/about, fetched 2026-09-10]. Leadership: CEO Lee
Cronin (Founder), CFO Martin Stephenson, COO Neil McCourt, CTO Knut Sauer. CBO Kevin McGowan hired
Aug 2024 explicitly "to scale commercial and business growth" [confirmed, prior pass — BusinessWire].

Funding: Series A $43M (date not reverified this pass — flagged, not asserted) + Series B
**"more than $50 million,"** oversubscribed, reported Oct 2025, led by Insight Partners with Wing
Venture Capital, BlueYard Capital, Triatomic Capital, 8VC among investors [reported — C&EN Oct
2025, Insight Partners announcement]. First **Chemifarm** opened **June 2025** in Maryhill,
Glasgow — Chemify's own description: "the world's most advanced automated synthesis facility"
[reported, company claim]. A Silicon Valley (US) facility is planned using Series B proceeds
[reported].

**Rebrand note, new this pass:** Chemify's current public website does not use "Chemputer" or
"XDL" anywhere on its top-level marketing pages. The commercial brand is **"Chemputation" /
"Chemputation Engine,"** and the language is now styled **"χDL"** ("chi-DL," pronounced "kai,"
from χημία, Greek for chemistry) [confirmed, chemify.io/technology, fetched 2026-09-10]. This is a
positioning/branding choice, not a technical distinction — the underlying GitLab repo and the
academic papers (including a Jan 2026 paper, see §1.2) still call it XDL.

### 1.2 XDL — the language itself (priority sub-target)

**Bottom line: XDL is real, versioned, documented, and AGPLv3-licensed — but remains a
single-lab research artifact with no confirmed adoption outside Cronin's orbit.**

- **Repo.** Canonical repo is on GitLab: `gitlab.com/croningroup/chemputer/xdl` ("Cronin Group /
  Chemputer / XDL") [confirmed via GitLab API + direct fetch, 2026-09-10]. Created 2020-01-14,
  `last_activity_at` **2026-03-02** (real, dated 2026 activity — not abandoned, though not under
  weekly development either). 14 stars, 10 forks, 1,862 commits, 12 tagged releases. A GitHub
  mirror exists at `github.com/mcrav/xdl`, but its own owner describes it as a personal snapshot
  ("this was a large part of my PhD work," forked "to snapshot the state of the code when I
  stopped working on it") — 4 stars, 0 forks, 0 issues, 0 PRs, dormant. Treat the GitLab repo as
  authoritative; the GitHub mirror is not evidence of an active second maintainer.
- **Versioned spec.** Yes, genuinely. Docs at `croningroup.gitlab.io/chemputer/xdl` document an
  **"XDL 2.0 Standard"** (file structure, steps, parameters, blueprints, iteration, monitoring,
  parallel execution) alongside a preserved legacy "0.5" version, built with Sphinx. Installed
  package version string observed directly: `xdl 2.0.1.dev12+g8fdf586b` [confirmed, fetched
  2026-09-10] — a git-describe dev build 12 commits past a 2.0.1 tag, i.e. actively versioned, not
  frozen art.
- **Licence.** Confirmed by fetching `LICENSE.txt` directly from the repo (2026-09-10): **GNU
  AGPLv3** — file header reads "ChemPU 1.0," copyright 2018–2022 The Cronin Group, University of
  Glasgow, "released for non-profit open-source use and distribution." Note: the GitLab API's own
  `license` field returns `null` for this repo (likely because the license file is named
  `LICENSE.txt` rather than the auto-detected `LICENSE`), which may explain inconsistent
  secondary-source license badges — the primary-source text is unambiguous. **AGPLv3 specifically
  matters here**: it is the copyleft variant that extends to network use, so anyone standing XDL up
  behind a network API — exactly the shape a competing commercial platform (or this project) would
  want — must open-source their modifications unless they negotiate a separate commercial license
  from Cronin Group/Chemify. That is a concrete legal friction point for third-party commercial
  adoption, not a hypothetical one.
- **Installation.** No PyPI package: `pypi.org/pypi/xdl/json` returns 404 "Not Found" [confirmed,
  checked directly 2026-09-10]. The documented install path is `git clone
  https://gitlab.com/croningroup/chemputer/xdl.git && pip install -e ./xdl`. Documented test
  targets are Python 3.6–3.8 on Ubuntu 18.04 ("manually tested to a degree" on Windows 10) — dated
  targets for a docs footer reading "© Copyright 2022," even though the package's own dev-version
  string shows continued activity past that. Real, if modest, adoption friction: no `pip install
  xdl`, no conda package found.
- **Adoption outside Cronin's orbit: not found.** The most recent XDL/Chemputer-specific paper,
  **"Achieving Operational Universality through a Turing Complete Chemputer"** (JACS Au, published
  online ~Jan 2026; also on arXiv as 2502.02872 since Feb 2025, and PMC12848720), is authored by
  Daniel Gahler, Dean Thomas, Slawomir Lach, and Leroy Cronin — **all School of Chemistry,
  University of Glasgow.** [confirmed via search metadata, 2026-09-10] I.e. the newest formal
  extension of the XDL/Chemputer formalism (a Turing-completeness result) is still entirely
  Cronin-group-internal. Targeted search for independent citations or third-party adoptions
  returned nothing beyond the Cronin group's own paper trail (the original *Science* 2020 paper,
  Mehr/Craven/Leonov/Keenan/Cronin, "A universal system for digitization and automatic execution of
  the chemical synthesis literature," DOI 10.1126/science.abc2986; and the 2026 JACS Au paper
  above). GitLab fork/star counts (14/10) show some outside technical curiosity but this pass did
  not individually audit each fork for genuine independent reuse vs. class exercises/personal
  mirrors — flagged as a specific gap, not claimed either way.
- **Read:** XDL is the closest thing found in this entire research effort to a portable,
  versioned, hardware-abstracted protocol format for physical chemistry — real spec, real repo,
  real (if restrictive) license, real recent academic formalization. But it is not an adopted
  standard, and — critically for this project — **it is not exposed as an API.** It is a file
  format you can act on only if you already have negotiated physical hardware access through
  Chemify's enterprise sales motion (§1.3). The existence of a mature protocol format with *no*
  API wrapped around it, sitting inside a company that instead sells enterprise BD engagements, is
  itself a data point: either nobody has tried API-first packaging of physical synthesis yet
  (opportunity), or someone concluded enterprise BD monetizes physical execution better than a
  metered API would (risk to this project's model) — this pass cannot distinguish between those
  two readings, but the same pattern recurs at Ginkgo (§2) and IBM (§3) below, which weakens the
  "nobody's tried it" reading somewhat.

### 1.3 What is for sale, to whom, and the exact purchase path

chemify.io has **no pricing page, no self-serve ordering, no product SKU list** [confirmed,
fetched 2026-09-10]. Top nav: Technology / Ways We Work / About / Careers / News & Media / Genesis
/ Contact / Partner With Us. The operative calls to action are **"Partner With Us"** (`/partner`)
and **"Contact"** (`/contact`) — explicitly framed as B2B partnership inquiry, not checkout.

Reconfirmed this pass (SOCI, 27 Jan 2026, fetched directly 2026-09-10): founder Lee Cronin states
Chemify is "working with **eight out of the top 20 pharma companies**, but there are also
opportunities in areas such as fragrances, catalysts and pigments" — no companies named. Two named,
verifiable partnerships (from prior pass, not recontradicted): **Lgenia** (TB drug discovery) and
the **Gates Foundation** ($1.6M grant, building on earlier funding, for TB/malaria small-molecule
discovery via the platform).

**Caution — number discrepancy found and resolved:** an AI-synthesized web-search summary (not a
primary source) rendered this as "six of the twenty largest" pharma companies. Direct fetch of the
SOCI primary source confirms the figure is **eight**, stated as a direct quote. Treat "six" as a
search-synthesis artifact, not a competing data point.

Purchase path, reconstructed from available evidence: prospective customer → Contact/Partner-With-
Us form → sales conversation → (inferred, undocumented) bespoke project/collaboration agreement,
presumably similar in shape to the Lgenia/Gates engagements. No self-serve quote tool of any kind
(contrast with Ginkgo's EstiMate, §2.2).

### 1.4 Machine interface (API/SDK/MCP), and can an autonomous agent submit a job unattended?

**No.** No public API, developer portal, or documented programmatic submission path for Chemify's
commercial service was found anywhere. What exists is XDL itself — a file format that, once a
customer has negotiated physical hardware access via the enterprise sales path above, lets a
procedure be described in a machine-readable, hardware-abstracted way. That is a protocol
*format*, not a hosted *service* with auth, queuing, or HTTP job submission. No MCP server, SDK, or
API-key system was found anywhere in Chemify's own materials — a direct contrast with IBM's
`rxn4chemistry` (§3.2), which has exactly that shape for its predictive layer. [inferred] Chemify's
own internal Chemifarm operations plausibly use XDL as an internal job-submission format behind the
scenes, given the architecture description, but nothing exposes that externally as of this pass.

### 1.5 Real usage evidence (named customers, run counts, publications, grants)

Reconfirmed and not extended beyond the prior pass: Lgenia (named biotech partner, TB), Gates
Foundation ($1.6M grant, TB/malaria), "eight of top 20 pharma" (unnamed), 200+ employees as an
operational-scale proxy, one Chemifarm live since June 2025. No published run counts, no customer
case studies with numbers, and no independent third-party publications using Chemify's commercial
service (as opposed to the Cronin group's own academic output) were found.

### 1.6 Business model and unit economics

Enterprise/project-based engagement (BD-led), not metered or API-priced. No disclosed price list,
per-run cost, or subscription tier anywhere. VC-backed (Series A $43M + Series B "more than $50M,"
≥$93M disclosed total) — i.e., currently funded by equity rather than shown to be
unit-economically self-sustaining. No gross margin, cost-per-synthesis, or facility-utilization
disclosure found in either pass.

### 1.7 Trajectory (hiring, facilities, press cadence)

Headcount to 200+; Chemifarm #1 live since June 2025 with a second (Silicon Valley) planned; two
funding rounds disclosed within roughly 18 months of each other; a dedicated commercial-scaling
executive hire (CBO, Aug 2024); steady trade-press cadence continuing into 2026 (SOCI feature Jan
2026, C&EN funding coverage Oct 2025). No signals of distress or slowdown found — this is the one
company in this file with an unambiguous "growing" trajectory read.

### 1.8 Relevance to this project

XDL demonstrates the *idea* of a portable, hardware-abstracted synthesis-description language is
real and can reach *Science*/JACS-Au publication-grade formalization (including a 2026
Turing-completeness result). But it is single-vendor-controlled, AGPLv3-licensed (real friction for
a third party wanting to build a competing API on top of it without reciprocal open-sourcing), has
no confirmed external adoption, and — the sharpest point for this project — **is not itself a
rentable, API-addressable service.** Chemify's own commercialization of its own protocol went the
enterprise-BD direction, not the self-serve-API direction this project is betting on. That is
either a gap this project could fill, or a signal that the physical-execution layer specifically
resists that packaging — this pass surfaces the fact but cannot adjudicate which reading is right.

---

## 2. Ginkgo Bioworks — Datapoints and Ginkgo Cloud Lab (2026)

### 2.1 Identity and 2026 status

Two separate Ginkgo products get folded into one TL;DR row in this file's original outline; they are
not the same thing and should not be conflated:

- **Ginkgo Cloud Lab** (`cloud.ginkgo.bio`) — launched **2026-03-02** [confirmed, PR Newswire /
  Nasdaq / Morningstar / Contract Pharma / GuruFocus / StockTitan all carried the same release,
  cross-checked 2026-09-10]. A browser-based front end onto Ginkgo's own autonomous wet-lab
  infrastructure: 70+ instruments (sample prep, liquid handling, analytical readouts, storage,
  incubation) built on proprietary **Reconfigurable Automation Carts (RACs)** and orchestrated by
  Ginkgo's **Catalyst** automation software. Framed explicitly as a transition away from
  traditional benchwork — the release states Ginkgo is consolidating its own R&D onto this
  infrastructure ("Nebula" lab, Boston) and decommissioning manual benches. CEO Jason Kelly, quoted
  in the release: "Autonomous labs are poised to scale and accelerate the high-mix work that a lab
  bench supports."
- **Ginkgo Datapoints** (`datapoints.ginkgo.bio`) — a distinct, older division, framed as a "Bio ×
  AI Data Provider" / "Discovery Data, Made Differently" CRO-like service: antibody developability
  screening, perturbation-response profiling, high-throughput screening, small-molecule ADME
  testing (branded "ADME-One"), plus a public-dataset/HuggingFace arm and an "open submissions"
  Virtual Cell Pharmacology Initiative for free compound data generation [confirmed, direct fetch
  2026-09-10]. Site navigation: Services / Datasets / Research / Events / Updates / Contact Us — no
  Cloud-Lab-style protocol library, no EstiMate-equivalent chat tool found.

A third, unrelated Ginkgo product should not be confused with either: the **Ginkgo Model API**
(launched Sept 2024, per the prior GINKGO-CLOUD-LAB-2026.md pass) — pure-compute protein/DNA-model
inference (starting with AA-0), genuine self-serve developer portal, published pricing (~$0.18/M
tokens), 2,000-sequence free tier. That product is real self-serve infrastructure, but it sells
*compute*, not physical lab time, and is out of scope for this file's question.

### 2.2 Does it ship self-serve or programmatic ordering? Pricing? Who is using it?

**Cloud Lab: no.** Reconfirmed independently this pass by a fresh direct fetch of cloud.ginkgo.bio
(2026-09-10) — three days after, and reaching the identical conclusion to, the prior
GINKGO-CLOUD-LAB-2026.md pass (2026-09-07). Nav bar: Protocols / EstiMate / About Us / Sign in / Get
Started. Ordering is one of: (a) browse a protocol library (18 pre-built protocols per the prior
pass) and request one, or (b) "bring your own protocol or build one from scratch" by chatting with
**EstiMate**, an AI agent that checks compatibility with the autonomous fleet and "generate[s] a
custom price per sample." Site copy promises "fully transparent protocols and pricing," but no
pricing table, rate card, or API pricing is published anywhere — "transparent" describes the
per-quote process, not a posted price. No API docs, developer portal, SDK, or self-serve
sign-up-to-checkout flow exists on the product's own site [confirmed, both passes]. **Datapoints:
also no** — fee-for-service, quote-based ("Contact Us" / "Request a data package"), no published
per-datapoint pricing, one narrow exception (free, non-commercial compound submissions to the
Virtual Cell Pharmacology Initiative, not a paid-execution API).

**Who is using it — the one genuine surprise this pass surfaced:** OpenAI. Not a customer in the
ordinary sense — a **research collaboration** in which OpenAI's GPT-5 was connected to the same
RAC/Catalyst autonomous-lab infrastructure that underlies Cloud Lab, and ran **36,000 unique
cell-free protein synthesis (CFPS) reaction compositions across 580 automated plates over six
rounds of closed-loop experimentation**, cutting sfGFP production cost to $422/gram (a 40%
reduction) and raising titer 27% [confirmed — OpenAI's own post, a bioRxiv preprint (DOI
10.64898/2026.02.05.703998v1, posted Feb 2026), and wide trade coverage (SynBioBeta, R&D World, The
Decoder, PR Newswire, Yahoo Finance), cross-checked 2026-09-10]. This is examined in full in §2.4
because it bears directly on this file's central question — but the short version: it demonstrates
the *capability* (an LLM autonomously driving physical lab hardware, closed-loop, at real scale)
works, while simultaneously confirming that **access to that capability was a negotiated
corp-to-corp partnership, not a product anyone could sign up for.** Separately, government customer
PNNL/DOE contracted Ginkgo to *build* autonomous lab facilities on-site (§2.5) — a
systems-integration engagement, not a Cloud Lab order.

### 2.3 What is for sale, to whom, and the exact purchase path

Cloud Lab: browser session → protocol selection or EstiMate chat → generated per-sample quote →
(purchase mechanics past the quote step, e.g. invoicing/contract paperwork, are not described
anywhere on the public site — not found). Marketed broadly ("academia to global biopharmaceutical
companies"), not restricted to enterprise-only outreach the way Chemify's site is (§1.3) — Cloud Lab
at least presents a self-guided front door, even though the transaction itself still terminates in a
human-reviewed quote rather than a checkout. Datapoints: "Contact Us" / "Request a data package" —
no self-guided front door at all, closer to a traditional CRO intake form.

### 2.4 Machine interface (API/SDK/MCP), and can an autonomous agent submit a job unattended?

**No public API, SDK, or MCP server for either product was found** — same conclusion as the prior
pass, reconfirmed directly. But the OpenAI/GPT-5 collaboration (§2.2) is the most concrete evidence
found in this entire research pass, across every file reviewed, that the *underlying* capability —
an autonomous agent submitting and iterating physical lab jobs with no human in the scientific loop
— is real and works at scale, so it earns a careful, separate look rather than a one-line dismissal.

Per the bioRxiv preprint's methods section [confirmed, fetched directly 2026-09-10]: "The interface
between OpenAI's GPT-5 LLM and Ginkgo Bioworks' cloud laboratory incorporated built-in validation
checks via a Pydantic schema to ensure that AI-designed experiments were properly specified."
GPT-5's experimental designs were "translated into programmatic specification of multi-instrument
biological workflows by Ginkgo's Catalyst software and executed on Ginkgo's [RAC] laboratory
automation platform." The loop: GPT-5 designs a batch of experiments (384-well-plate format) → a
Pydantic-schema validator checks the design is physically executable → Catalyst compiles it to
instrument-level instructions → RAC hardware executes → data returns to GPT-5 → GPT-5 analyzes,
forms new hypotheses, proposes the next round. Human involvement was "largely limited to reagent and
consumables preparation, loading and unloading" — i.e., physical logistics, not scientific
decision-making or per-experiment approval [confirmed, bioRxiv methods].

**This is real, unattended, agent-driven physical execution at nontrivial scale (36,000 reactions,
580 plates, 6 rounds, ~6 months).** It is the single strongest existing-in-the-wild proof this
research pass found that this project's core technical bet — an API/agent-addressable physical lab
with no human in the scientific loop — is not just plausible but already working, once. **But it is
not evidence of a rentable service.** Nothing in the preprint, OpenAI's post, or any press coverage
describes this interface as available to a second party. The Pydantic-schema layer is described as
built for this collaboration, sits on top of Ginkgo's proprietary Catalyst software (closed,
unpublished), and there is no changelog, repo, package registry entry, or sign-up path connecting an
outside developer to it [confirmed absence — targeted search found no such artifact]. Structurally
this is the mirror image of Chemify/XDL (§1.2/§1.4): a real, working, technically sophisticated
machine-interface layer that exists, but only inside a bespoke bilateral partnership between two
well-capitalized companies, with no visible path for a third party (let alone a self-signed-up
individual developer) to reach it. **Net answer: yes, mechanically proven, once, for one partner;
no, not as a product anyone else can buy access to.**

### 2.5 Real usage evidence (named customers, run counts, publications, grants)

- **OpenAI** — see §2.2/§2.4. 36,000 CFPS reactions, 580 plates, 6 closed-loop rounds, 40% cost
  reduction, 27% titer increase, bioRxiv preprint DOI 10.64898/2026.02.05.703998v1 (Feb 2026)
  [confirmed].
- **PNNL / US Department of Energy** — a **different kind of engagement**, worth not conflating
  with a Cloud Lab order: Ginkgo was contracted to *build* autonomous lab facilities on PNNL's
  site, not to run PNNL's samples through Cloud Lab's web front end. Confirmed via PNNL's own press
  releases [pnnl.gov, fetched via search 2026-09-10]: a **$4.7M contract** already delivered
  **AMP2**, a modular anaerobic workcell with **14 robots and 18 instruments**, live now, plus a
  second, larger **$47M award** ("M2PC," also referenced elsewhere as the "Genesis Project," per
  SynBioBeta) targeting **97 robots and 100+ instruments by 2030** — a forward-looking build
  target, not a present-day count. [confirmed: the contracts and current AMP2 scale are confirmed
  via PNNL's own site; the 97-robot figure is confirmed as a stated target but is explicitly dated
  **2030**, four years out from this research date, and should not be read as an existing
  capability.] This is systems-integration/build revenue for Ginkgo's automation business,
  structurally distinct from anyone routing work through cloud.ginkgo.bio.
- Cloud Lab's own homepage cites both the OpenAI and a DOE/PNNL-flavored case study in its own
  marketing copy [confirmed via direct fetch 2026-09-10] — i.e., Ginkgo itself is using the same two
  data points found independently here as its flagship proof points, which is corroborating (both
  sides tell the same story) rather than a case of marketing overstating independently-checked
  facts.
- Broader invitation language ("academia to global biopharmaceutical companies... put the Cloud Lab
  to the test") but no additional named commercial customers, no disclosed order volumes, and no
  independent publications from named third-party Cloud Lab users (as opposed to Ginkgo's own
  flagship partners) were found this pass.

### 2.6 Business model and unit economics

Both Cloud Lab and Datapoints are quote/contract-priced with nothing published — no rate card, no
per-sample or per-datapoint list price, no subscription tier. Datapoints' own language: "fee-for-
service, no royalties" (client owns the resulting data) — a CRO-style commercial structure, not a
metered API. The OpenAI collaboration's commercial terms (whether OpenAI paid list-equivalent
pricing, got a negotiated rate, or the arrangement was structured as joint R&D/marketing) were not
disclosed anywhere found in this pass — flagged as not found. Contrast point carried forward from
the prior pass and reconfirmed: Ginkgo's separate Model API *does* have real, published, self-serve
compute pricing — so the absence of a price list is a deliberate choice specific to physical
execution and data-generation services, not a general company-wide unwillingness to publish prices.

### 2.7 Trajectory (hiring, facilities, press cadence)

Notable sequencing: the OpenAI collaboration preprint (Feb 2026) and its accompanying press release
predate Cloud Lab's own public consumer-facing launch (2026-03-02) by roughly a month — i.e., Ginkgo
appears to have proven the underlying autonomous-lab technology via a marquee, well-resourced
partner first, generated a strong public benchmark result (40% cost reduction, bioRxiv-preprint-grade
publication) from that partnership, and only then opened a (still quote-mediated, still non-API)
public front door to the same underlying infrastructure a few weeks later. Read charitably, this is
a sensible de-risking sequence (prove it works before opening the doors); read skeptically, it means
the flagship evidence of the technology working was generated under bespoke, heavily-supported
conditions with a partner who could presumably absorb integration cost neither a self-serve customer
nor Ginkgo itself would want to repeat per-customer. Both readings are consistent with the facts;
this pass cannot adjudicate between them. Separately, the PNNL relationship (§2.5) shows Ginkgo
continuing to win large multi-year government automation-build contracts (the $47M/97-robot award
running to 2030) alongside the commercial Cloud Lab push — i.e., a company expanding on multiple
fronts, not retrenching. No layoffs, distress signals, or negative trajectory signals specific to
either Cloud Lab or Datapoints were found in this pass; both read as active, recently-launched or
actively-marketed product lines as of 2026-09-10.

### 2.8 Relevance to this project

Ginkgo is the most important single finding of this file for one reason: it is the only company
found anywhere in this entire research pass (across every file reviewed) with **direct, published,
primary-source evidence of an LLM autonomously driving unattended physical experiments, in a real
closed loop, at real scale, through something that functions like an API** (schema-validated job
submission, programmatic workflow compilation, hardware execution, data return, no human in the
scientific decision loop). That is close to a literal existence proof of this project's core
technical premise. But — and this is the sharper, more important half of the finding — **that
capability was reached only through a bespoke, bilateral partnership between two well-capitalized
companies, and is not, as of this research date, purchasable, rentable, or reachable by a third
party through any documented self-serve path.** Ginkgo's own consumer-facing product built on the
identical underlying infrastructure (Cloud Lab) still routes every order through a human-reviewed
quote. Combined with Chemify (§1) and IBM (§3), this makes three-for-three: every company in this
file with a real, working, sophisticated machine-interface layer for physical execution has kept
that layer either fully internal or partnership-gated, and sells the physical-execution layer itself
through quote-mediated human sales — never through the kind of self-serve API this project is
considering building. Read one way, that is a warning (three well-resourced, technically capable
companies independently arrived at "don't productize the API" — maybe there's a reason). Read the
other way, it is the opportunity this project exists to test: the demand and the technology both
appear real (Ginkgo/OpenAI proves the tech; Ginkgo's own "eight of top 20 pharma"-style language at
Chemify proves the commercial-demand equivalent), and **nobody has yet tried selling programmatic,
self-serve access to it.** This file does not resolve which reading is correct; it sharpens the
question by removing "the technology doesn't work yet" as a possible explanation.

---

## 3. IBM RoboRXN / IBM Accelerated Discovery

### 3.1 Current status in 2026 — does it still exist?

**Yes, as of today (2026-09-10) — but with a confirmed, dated shutdown of the hosted platform
seven weeks out. This is the single most important finding in this file.**

Three independent checks, all performed directly today (2026-09-10):

1. **GitHub README**, official Python API client `rxn4chemistry/rxn4chemistry`, fetched directly:
   > "**RXN for Chemistry** is reaching end of service on **October 28, 2026**. The hosted
   > platform and programmatic APIs will be taken offline on that date. A self-hostable version is
   > available on GitHub [→ `rxn4chemistry/rxn-sandbox`]."
2. **The live product itself**, now served from **`rxn.app.accelerate.science`** (browser-rendered
   directly, 2026-09-10), shows the identical banner verbatim at the top of its own sign-up
   landing page, under a masthead reading **"Accelerated Discovery / RXN for Chemistry,"** with
   working Sign up / Log in / Log in with Google buttons still live:
   > "RXN for Chemistry is reaching end of service on October 28, 2026. The hosted platform and
   > programmatic APIs will be taken offline on that date. A self-hostable version is available on
   > GitHub →"
3. **The older/legacy marketing domain**, `rxn.res.ibm.com/rxn/robo-rxn/welcome`, is also still
   live (HTTP 200 confirmed via direct curl and browser fetch, 2026-09-10) and still carries the
   original RoboRXN pitch verbatim ("the first remotely accessible, autonomous chemical
   laboratory"), including a working "activate the simulator key" self-serve flow for the
   *simulator*, and a "get in touch" gate for "the full system, including the automation hardware"
   or on-premise installation.

**Reorganization context, confirming the addendum's warning:** IBM has folded RXN for Chemistry
under the broader **"IBM Accelerated Discovery"** brand and moved it off `ibm.com` entirely, onto
an `accelerate.science` domain. No dedicated public announcement or press release explaining either
the Oct 28 2026 sunset or the domain migration was found in this pass — the only sources are the
product's own in-app banner and its GitHub README. Treat the **fact and date** of the shutdown as
[confirmed] (two independent live primary sources, same exact wording); treat the **reason** as
unstated / not found.

**What continues past Oct 28, 2026:** the **predictive/software layer only** — forward-reaction
prediction, single-step and multi-step retrosynthesis — via a newly created, self-hostable
replacement called **`rxn-sandbox`** (repo created **2026-08-06**, i.e. ~5 weeks before this
research date; Docker/Podman-based, runs locally, cross-listed on Hugging Face, documents an "MCP
Integration with OpenWebUI" usage path). Its own README scopes it explicitly to "forward reaction,
single-step retrosynthesis, and retrosynthesis tree generation" — **there is no mention of
RoboRXN, robotic execution, or physical hardware anywhere in it** [confirmed, fetched directly
2026-09-10]. Its GitHub license field reads "Other / NOASSERTION" (not a standard OSI badge) — read
the actual license file before assuming permissive terms if this ever matters operationally.

**What happens to physical/robotic execution specifically after Oct 28, 2026: not found, either
way.** The self-hosted replacement preserves only the part of the product that was always free/
predictive. Nothing found in this pass describes a continuation *or* an explicit discontinuation
notice specific to the robotic-hardware layer — just silence. This pass did not reach anyone at IBM
Research Zurich to ask directly; flagged as the sharpest open follow-up in this file.

### 3.2 Access model — can external agents still drive it?

**For the predictive layer: yes, genuinely, and this is the clearest self-serve machine-callable
API found anywhere in this entire research pass** (see §3.4). For **physical execution: no
confirmed self-serve path was ever found**, at any point in this project's research, and what
existed (human "get in touch") is about to go offline along with everything else.

The `rxn4chemistry` Python wrapper's methods do include synthesis-related calls (e.g.
`start_synthesis`) that appear designed to integrate with simulator/robot execution — but the
product's own marketing copy is explicit that full physical-hardware access requires "get in
touch," i.e. human-mediated, matching the pattern found at every other company in this research
pass (Ginkgo §2, Chemify §1). Whether `start_synthesis` was ever callable by an arbitrary
self-signed-up outside user against *real* hardware (vs. only the simulator, or only for
IBM-vetted partners) was **not confirmed either way** in this pass — the strongest available
evidence (the landing page's own copy: simulator = self-serve, "full system" = contact sales)
implies the self-serve path stopped at the simulator.

### 3.3 What is for sale, to whom, and the exact purchase path

- **Predictive layer:** free self-serve sign-up (Sign up / Log in / Log in with Google) at
  `rxn.app.accelerate.science`; API key self-service from the account profile page — genuinely
  zero-touch. No evidence of a paid tier at any point in this product's history.
- **Physical layer:** "get in touch" from the `rxn.res.ibm.com` marketing page — sales-mediated,
  no pricing ever disclosed, no purchase path independent of that contact form found.
- **Both are about to partially collapse.** Post Oct 28 2026, the hosted version of either
  disappears; what a new user gets going forward is a Docker container they run themselves,
  covering prediction only.

### 3.4 Machine interface (API/SDK/MCP), and can an autonomous agent submit a job unattended?

`rxn4chemistry` — an official IBM-maintained Python wrapper — **is on PyPI** (`pip install
rxn4chemistry`), **MIT-licensed**, 255 GitHub stars, not archived, pushed as recently as
**2026-08-06** with repo metadata last updated **2026-09-07** (three days before this research
pass) [confirmed via GitHub API, 2026-09-10]. Auth is a simple API key retrieved from a user
profile page after self-serve sign-up. Capabilities: retrosynthesis prediction, forward reaction
prediction, reaction-property prediction (atom mapping, yield estimation), free-text recipe
parsing, batch predictions — plus the synthesis-execution methods noted in §3.2. **This is the
single clearest example found anywhere in this entire research pass (across every file reviewed,
this one included) of a real, versioned, self-serve, pip-installable, machine-callable API in the
"physical-science-as-a-service" space — for the predictive/software half only.** An MCP path also
now exists via `rxn-sandbox`'s OpenWebUI integration, for the self-hosted successor.

**Net answer to "can an autonomous agent submit a job unattended?"** — to the RXN predictive API
(retrosynthesis, forward-reaction prediction): yes, mechanically, no human review step described.
To actual physical RoboRXN synthesis hardware: no self-serve evidence found at any point across
either research pass; the documented path is human sales contact, and that path — along with the
entire hosted product — is on a public countdown to shutdown as this is written.

### 3.5 Real usage evidence (named customers, run counts, publications, grants)

Prior-pass finding reconfirmed: a ChemRxiv paper on "multi-year operation of a cloud-hosted
commercial robot" (RoboRXN) was under discussion as recently as April 2026. **New this pass:** a
freshly surfaced ChemRxiv preprint, DOI `10.26434/chemrxiv-2026-q7xdt`, title referencing "Toward
fully autonomous closed-loop molecular [design/discovery]," posted **January 2026**, reports using
RoboRXN operationally to synthesize **26 compounds** across a range of reaction types and up to
four synthesis steps [reported — full PDF fetch was blocked by ChemRxiv's bot protection (HTTP
403) both via WebFetch and curl-with-browser-UA, so this is from indexed search-result text, not a
verified full-text read; DOI and Jan 2026 date should be treated as [unverified] pending direct
access]. Whether that paper's authors are IBM-internal researchers or external users of the
platform could not be determined from the snippet — flagged as an open question. Combined with the
prior pass's confirmed 3,000+ autonomous actions / 83% single-step success rate figures, the
weight of evidence is that the physical system kept running productively right up to its now-
announced sunset — a real, working, multi-year-proven system, not a stalled one, at the point IBM
chose to end it. No named external commercial customers (as distinct from research collaborators)
were found in either pass.

### 3.6 Business model and unit economics

No pricing ever disclosed for either the predictive API (free) or physical execution (quote-only).
No unit economics disclosed anywhere. This reads as having always been IBM Research's own platform
rather than a separately P&L'd commercial product line — consistent with the prior pass's read that
"IBM doesn't appear to sell this as a product line." The manner of the sunset (a GitHub README
notice and an in-app banner, no press release) is at minimum consistent with — though not proof
of — that having been the correct read all along: a product line with real paying customers is a
less likely thing to wind down this quietly.

### 3.7 Trajectory

Rebranded and re-homed under the "Accelerated Discovery" brand on a non-`ibm.com` domain at some
point before this pass. Confirmed, dated wind-down: hosted platform + APIs end **2026-10-28**.
Predictive functionality continues only as self-hosted open code (repo created 2026-08-06,
five weeks before this research date). The physical/robotic layer's future is entirely unstated.
This is the most concrete, precisely dated trajectory finding in this entire file for any company
— and unlike Chemify (§1.7, expanding) or Ginkgo (§2, holding steady/expanding per the prior
pass), it points sharply downward for the exact capability (cloud-hosted, API-adjacent physical
synthesis) this project cares most about.

### 3.8 Relevance to this project

RoboRXN was, by a wide margin, the best existing real-world evidence that unattended, multi-year,
thousands-of-actions physical synthesis execution via a cloud interface actually works reliably —
undercutting any "the robots aren't ready" explanation for this category's absence. **Its sunset is
a genuinely significant data point against a purely execution-is-easy reading of this project's
bet, and deserves to be stated plainly: the most technologically mature example of exactly this
project's core wager is being switched off, on a public countdown, by a company with essentially
unlimited resources to keep it running if it wanted to.** That does not resolve *why* — live
hypotheses include insufficient demand/revenue, a strategic refocus of IBM Research away from
physical-chemistry infrastructure specifically (note Accelerated Discovery's other named 2025–2026
work found in passing during this pass skews toward foundation models, climate/materials, and
partners like MIT/NASA/ESA/Dallara — i.e., possibly away from wet chemistry generally), or an
in-progress rebuild/relaunch under new architecture that simply hasn't been announced yet. This
pass cannot distinguish between them. But "the technology worked for years at real scale, and got
shut down anyway" is a sharper and more urgent version of the CONCEPT.md §7 graveyard warning than
anything else surfaced in this research pass, and probably warrants a dedicated follow-up (watch
for a relaunch announcement; try to reach the IBM Research Zurich team) rather than being filed
away as a routine status update.

---

## 4. Other comparables found (synthesis-, assay-, or measurement-as-a-service with a programmatic interface)

**Already covered elsewhere in this research pass, deep-dive depth — not re-litigated here.** Per
this file's brief, the following were examined in dedicated deep-dive files and reached the same
verdict (quote/human-sales-mediated, no self-serve or programmatic ordering for physical execution)
in every case: **Emerald Cloud Lab, CMU Cloud Lab, Strateos, Arctoris, Culture Biosciences, Science
Exchange, Synthace, Automata** — see `research/players/cloud-lab-survivors.md`. **Lila Sciences,
Periodic Labs, Radical AI** — see `research/players/lila-periodic.md`. Academic self-driving labs
(A-Lab, Coscientist, Acceleration Consortium, national-lab user facilities, Liverpool, NSF
institutes) — see `research/players/academic-sdls.md`. The framing repeated across all three: not
one of these sells self-serve or programmatic access to physical execution. ECL's case is the
sharpest prior example of this file's recurring pattern — open-source protocol language (SLL,
GPLv3), zero open access to execution — which is also, independently, exactly the shape found at
Chemify/XDL (§1) and Ginkgo/OpenAI (§2) in this file.

**New this pass, budget-limited (see §6 for what was not reached):**

- **PostEra (Manifold).** Not a physical-execution service — a software/matching layer. Manifold is
  retrosynthesis-prediction and molecule-search software that "predicts reaction routes and matches
  molecules with suppliers and reagents," connecting a designer's target molecule to **third-party
  CROs and suppliers globally** who then physically execute the synthesis
  [reported/confirmed-mixed: PostEra's own community forum and FAQ describe the matching/prediction
  function; which specific step, if any, a user can complete without human/CRO involvement was not
  fully resolved this pass — WebFetch of the live app (`app.postera.ai`) and its API docs
  (`api.postera.ai`) both failed with DNS resolution errors from this environment, so this is
  search-snippet-sourced, not a direct primary read, and should be treated as [unverified] pending a
  direct fetch]. A documented API exists (`api.postera.ai/api/v1/docs/`, referenced in search
  results, offering retrosynthesis-based scoring) and self-serve sign-up exists
  (`app.postera.ai/sign-up/`) — genuinely closer to self-serve than anything in §1–§3 for the
  *software* layer. But the physical synthesis step itself routes through human-mediated CRO
  partners, not an API-triggered PostEra-owned executor — structurally the same pattern as Science
  Exchange (marketplace, not owned execution; see cloud-lab-survivors.md §5.2), not a counterexample
  to this file's thesis. PostEra's own current homepage (fetched directly 2026-09-10) doesn't
  mention Manifold at all and instead foregrounds "Proton," an AI medicinal-chemistry platform,
  alongside named pharma partners (Merck KGaA, Amgen, Pfizer, NIH, Bluefin) — read as [inferred]
  evidence Manifold may be a secondary/legacy product line relative to current company focus, not
  confirmed.
- **Absci.** Explicitly moving **away** from being an externally-sold service: search results
  (fetched 2026-09-10, including a May 2026 and an Aug 2026 trade-press item) describe Absci as
  "transitioning from a service provider to developing its own therapeutic assets," using its
  integrated AI/wet-lab closed loop internally rather than selling access to it
  [reported]. No evidence of any external-facing API or self-serve access found or expected under
  this trajectory. Directionally the opposite of this project's bet — internalizing the closed loop
  rather than productizing it as a service.
- **Not reached this pass — genuinely not found, not ruled out:** Multiply Labs (named in this
  section's original TODO alongside Strateos — not independently checked this pass), Iambic,
  Artificial (Artificial.com), Latch Bio, LabTwin, Elemental Machines, Repositive. No claim is made
  about any of these either way; they are absent from this file because they were not reached, not
  because they were checked and found negative. Flagged explicitly in §6.
- **General-search finding, not company-specific:** a broad search for a 2026 "synthesis-as-a-
  service" or "assay-as-a-service" self-serve/API entrant surfaced no new named company beyond those
  already covered above. One piece of trade content found in passing (ChemCopilot, a chemical-PLM/AI
  vendor, blog post dated 2026) independently frames "custom programming required to get AI software
  talking to physical robotic hardware" as a still-unsolved integration bottleneck industry-wide as
  of 2026, and pitches its own product as a hardware-agnostic orchestration layer to solve it
  [reported, vendor self-description, directionally consistent with rather than proof of this file's
  finding — a vendor with a product to sell has an obvious incentive to describe the problem as
  unsolved]. Taken at face value, it is one more independent voice agreeing the API layer for
  physical execution does not yet broadly exist — but it should be weighted as marketing copy, not
  a neutral survey.

---

## 5. Corrections to existing research

**One real, material correction — IBM RoboRXN's status.** `W2-addendum-roboRXN-and-firms.md`
(compiled 2026-09-07, three days before this file) concluded "Yes to both" (RXN for Chemistry and
RoboRXN "remain active") with only a soft caveat about self-serve access being unconfirmed, citing
`rxn.res.ibm.com/rxn/robo-rxn/welcome` as live and an April-2026 ChemRxiv discussion. **This file
finds something that addendum did not: a confirmed, dated, public end-of-service notice — the
hosted platform and all programmatic APIs go offline 2026-10-28** — sourced directly from the
`rxn4chemistry` GitHub README and the live product's own in-app banner (§3.1), both fetched directly
2026-09-10. This is not a contradiction of the addendum's facts (the product genuinely was, and
still is today, live) so much as a **material update it didn't have**: either the shutdown notice
was posted in the three days between the two passes (possible but a tight window for a change this
large), or it was already live on 2026-09-07 and the prior pass's search-based approach didn't
surface it because it didn't fetch the GitHub README or the current in-app banner directly. This
file cannot distinguish between those two explanations, but the correction itself — **RoboRXN is not
merely "still active," it is on a public countdown to a hosted-platform shutdown** — should
propagate back to any synthesis document (e.g. `SYNTHESIS.md`, `CONCEPT.md`) that cites the prior
addendum's "yes to both" framing without this update. Everything else in the RoboRXN addendum
(3,000+ actions, 83% single-step success, "IBM doesn't appear to sell this as a product line," the
ChemCrow-was-a-research-collaboration-not-self-serve read) is reconfirmed, not contradicted, by this
pass.

**Chemify (`W1-W2-addendum-chemify.md`): no contradiction, only extension.** The addendum's core
finding — "eight out of top 20 pharma," Lgenia, Gates Foundation, CBO hire, enterprise/BD sales
motion, no API/developer portal found — is fully reconfirmed this pass via independent re-fetch of
the SOCI primary source and chemify.io. This file adds depth the addendum didn't attempt: the
XDL/GitLab/AGPLv3 licensing findings (§1.2), the "Chemputation"/χDL rebrand (§1.1), and the Series B
amount/investor detail (§1.1) — none of which conflicts with the addendum, all of which sharpens it.
One minor addressable discrepancy, already resolved in §1.3: an AI-search-synthesis artifact
rendered the pharma figure as "six of the twenty largest" somewhere in this pass's search results;
the addendum and this file's own direct primary-source fetch both independently confirm **eight** is
correct, so "six" should be treated as noise, not a competing data point, wherever it surfaces.

**Ginkgo (`GINKGO-CLOUD-LAB-2026.md`): no contradiction, only extension.** The prior pass's central
finding — no self-serve API, quote-mediated ordering via EstiMate, custom per-sample pricing, the
Model-API-is-a-different-product disambiguation, the "$39/run" figure unconfirmed — is fully
reconfirmed by this pass's independent re-fetch three days later (§2.2). This file's genuinely new
contribution is the OpenAI/GPT-5 finding (§2.2–§2.4) and the PNNL/DOE systems-integration contracts
(§2.5), neither of which was in the prior pass's scope, and neither of which changes the prior
pass's "no self-serve ordering" verdict — it sharpens *why that verdict is more surprising than it
first appears* (the underlying technology to do better is demonstrably already built and working).

## 6. Coverage and gaps

**What this file did reach**, at deep-dive depth with primary-source verification: Chemify/XDL
(§1) — thorough, including direct fetches of the GitLab repo, LICENSE.txt, PyPI, and the SOCI
primary source. Ginkgo Cloud Lab, Datapoints, the Model API distinction, and the OpenAI/PNNL
findings (§2) — thorough, with one direct-fetch failure noted below. IBM RoboRXN / Accelerated
Discovery (§3) — thorough, with three independent primary-source confirmations of the shutdown
date. A survey-depth pass over other comparables (§4), explicitly deferring the already-deep-dived
set (ECL, CMU, Strateos, Arctoris, Culture Biosciences, Science Exchange, Synthace, Automata, Lila,
Periodic, Radical AI, academic SDLs) to their own dedicated files rather than duplicating them.

**Specific gaps, named rather than papered over:**

- **XDL fork audit (§1.2).** The GitLab repo's 10 forks and GitHub mirror's activity were not
  individually audited for genuine independent reuse vs. class exercises/personal snapshots. The
  "no confirmed adoption outside Cronin's orbit" finding rests on citation search + the newest
  paper's all-Glasgow author list, not an exhaustive fork-by-fork check.
- **IBM Research Zurich was not contacted directly.** The fate of the physical/robotic RoboRXN
  layer specifically, post-2026-10-28, is genuinely unknown — not inferred, not assumed, just
  unstated anywhere found. This is flagged in §3.1/§3.8 as the sharpest open follow-up in the
  file and would be the single highest-value next research action if this file is revisited.
- **The Jan 2026 ChemRxiv preprint on RoboRXN (DOI `10.26434/chemrxiv-2026-q7xdt`, §3.5)** was
  never read in full — ChemRxiv's bot protection returned HTTP 403 to both WebFetch and a
  curl-with-browser-UA attempt. The "26 compounds" figure and even the DOI/date are sourced from
  indexed search-result snippets only and are marked [unverified] in §3.5; they should be treated
  as provisional until someone can reach the actual PDF (e.g. from an authenticated/institutional
  connection).
- **Ginkgo's PostEra-style direct-fetch failures (§4).** `app.postera.ai` and `api.postera.ai` both
  failed to resolve via WebFetch from this environment (DNS resolution errors, not a content
  block) — the PostEra Manifold write-up in §4 is built from search snippets and the (successfully
  fetched) top-level `postera.ai` marketing page, not a direct read of the app or API docs
  themselves. Flagged [unverified] in place; worth a retry from a different network path if this
  matters to a future decision.
- **Not reached at all, named explicitly rather than silently omitted (§4):** Multiply Labs
  (Strateos's acquirer — named in this section's own original TODO, never independently checked
  either in this file or, as far as this pass could tell, in `cloud-lab-survivors.md`), Iambic,
  Artificial (Artificial.com), Latch Bio, LabTwin, Elemental Machines, Repositive. No claim is made
  about any of these in either direction.
- **Ginkgo's own corporate financial health** (stock performance, revenue, headcount trend,
  layoffs) was not checked this pass — §2.7's "no distress signals found" is a within-this-file
  finding (nothing negative surfaced while researching the two products directly), not the product
  of a targeted financial-health search the way, e.g., Chemify's funding history was checked.
- **Search budget.** This pass used 9 of an approximately-10-WebSearch-call budget set by the task
  brief, preferring direct WebFetch against known URLs throughout (used ~13 times across the
  session, several failing — OpenAI's blog via 403, PostEra's app/API subdomains via DNS failure —
  and re-routed around rather than retried indefinitely). The gaps listed above are the direct
  consequence of that budget, not oversights within it.

---

## Sources

**Chemify / XDL (§1)**
- [Chemify — chemify.io](https://chemify.io) (Technology, About, Partner, Contact pages, fetched 2026-09-10)
- [GitLab — croningroup/chemputer/xdl](https://gitlab.com/croningroup/chemputer/xdl) (repo, LICENSE.txt, fetched via API + direct 2026-09-10)
- [XDL docs — croningroup.gitlab.io/chemputer/xdl](https://croningroup.gitlab.io/chemputer/xdl)
- [GitHub mirror — mcrav/xdl](https://github.com/mcrav/xdl)
- [PyPI — xdl (404, confirms no package)](https://pypi.org/pypi/xdl/json)
- "Achieving Operational Universality through a Turing Complete Chemputer" (Gahler, Thomas, Lach,
  Cronin; JACS Au, published online ~Jan 2026) — no JACS Au DOI was directly verified this pass;
  cited instead via its two independently-checkable identifiers: [arXiv:2502.02872](https://arxiv.org/abs/2502.02872) (posted Feb 2025) and [PMC12848720](https://pmc.ncbi.nlm.nih.gov/articles/PMC12848720/)
- [Science 2020 — Mehr, Craven, Leonov, Keenan, Cronin, "A universal system for digitization and automatic execution of the chemical synthesis literature," DOI 10.1126/science.abc2986](https://doi.org/10.1126/science.abc2986)
- [SOCI — "How Chemify is building a bridge to digital chemistry" (27 Jan 2026)](https://www.soci.org/news/2026/1/how-chemify-is-building-a-bridge-to-digital-chemistry)
- [Insight Partners — Chemify Series B announcement (Oct 2025)](https://www.insightpartners.com/ideas/chemify-raises-more-than-50-million-in-oversubscribed-series-b-to-drive-global-expansion-of-digital-chemistry-and-discovery/)
- [BusinessWire — Chemify hires Kevin McGowan as CBO (Aug 2024)](https://www.businesswire.com/news/home/20240814059159/en/Chemify-Hires-Kevin-McGowan-as-Chief-Business-Officer-to-Scale-Commercial-and-Business-Growth-of-Digital-Chemistry-Technology)

**Ginkgo Cloud Lab / Datapoints (§2)**
- [Ginkgo Cloud Lab — cloud.ginkgo.bio](https://cloud.ginkgo.bio) (fetched directly 2026-09-10)
- [Ginkgo Datapoints — datapoints.ginkgo.bio](https://datapoints.ginkgo.bio/) (fetched directly 2026-09-10)
- [PR Newswire — "Ginkgo Bioworks Launches Ginkgo Cloud Lab" (2026-03-02)](https://www.prnewswire.com/news-releases/ginkgo-bioworks-launches-ginkgo-cloud-lab-powered-by-autonomous-lab-infrastructure-302700458.html)
- [Nasdaq mirror of Cloud Lab launch release](https://www.nasdaq.com/press-release/ginkgo-bioworks-launches-ginkgo-cloud-lab-powered-autonomous-lab-infrastructure-2026)
- [Morningstar mirror of Cloud Lab launch release](https://www.morningstar.com/news/pr-newswire/20260302ne98336/ginkgo-bioworks-launches-ginkgo-cloud-lab-powered-by-autonomous-lab-infrastructure)
- [Contract Pharma — Cloud Lab launch coverage](https://www.contractpharma.com/breaking-news/ginkgo-bioworks-launches-ginkgo-cloud-lab/)
- [OpenAI — "GPT-5 lowers the cost of cell-free protein synthesis"](https://openai.com/index/gpt-5-lowers-protein-synthesis-cost/) (direct fetch blocked, HTTP 403; used via search-index text)
- [bioRxiv — GPT-5/Ginkgo CFPS preprint, DOI 10.64898/2026.02.05.703998v1 (Feb 2026)](https://www.biorxiv.org/content/10.64898/2026.02.05.703998v1)
- [SynBioBeta — "Ginkgo Bioworks' Autonomous Laboratory Driven by OpenAI's GPT-5 Achieves 40% Improvement..."](https://www.synbiobeta.com/read/ginkgo-bioworks-autonomous-laboratory-driven-by-openai-s-gpt-5-achieves-40-improvement-over-state-of-the-art-scientific-benchmark)
- [R&D World — "OpenAI's GPT-5 autonomously ran 36,000 protein synthesis experiments in Ginkgo Bioworks' cloud lab"](https://www.rdworldonline.com/openais-gpt-5-autonomously-ran-36000-protein-synthesis-experiments-in-ginkgo-bioworks-cloud-lab/)
- [The Decoder — "OpenAI and Ginkgo Bioworks build an autonomous lab where GPT-5 calls the shots"](https://the-decoder.com/openai-and-ginkgo-bioworks-build-an-autonomous-lab-where-gpt-5-calls-the-shots/)
- [PR Newswire — GPT-5/Ginkgo 40% improvement release](https://www.prnewswire.com/news-releases/ginkgo-bioworks-autonomous-laboratory-driven-by-openais-gpt-5-achieves-40-improvement-over-state-of-the-art-scientific-benchmark-302680619.html)
- [PNNL — "Department of Energy, PNNL Partner to Power the Nation's Bioeconomy"](https://www.pnnl.gov/news-media/department-energy-pnnl-partner-power-nations-bioeconomy)
- [EMSL/PNNL mirror of the same release](https://www.emsl.pnnl.gov/news/department-energy-pnnl-partner-power-nations-bioeconomy)
- [SynBioBeta — "Ginkgo Joins Genesis Project to Build a $47 Million Autonomous Robot Lab"](https://www.synbiobeta.com/read/ginkgo-joins-genesis-project-to-build-a-47-million-autonomous-robot-lab)
- [Ginkgo AI blog — "Introducing Ginkgo's Model API"](https://ai.ginkgo.bio/resources/blog/ginkgo-model-api-ai-research) (Model API, distinct product; carried over from prior pass)
- [PR Newswire — Ginkgo Model API launch (Sept 2024)](https://www.prnewswire.com/news-releases/ginkgo-bioworks-launches-new-protein-llm-and-model-api-built-on-google-cloud-technology-302249679.html)
- [BioPharmaTrend — "Ginkgo Opens Its Robot Lab to Researchers Through a Web Browser"](https://www.biopharmatrend.com/news/ginkgo-opens-its-robot-lab-to-researchers-through-a-web-browser-1516/)

**IBM RoboRXN / Accelerated Discovery (§3)**
- [GitHub — rxn4chemistry/rxn4chemistry](https://github.com/rxn4chemistry/rxn4chemistry) (README end-of-service notice, PyPI/license/activity metadata, fetched via GitHub API + direct 2026-09-10)
- [GitHub — rxn4chemistry/rxn-sandbox](https://github.com/rxn4chemistry/rxn-sandbox) (self-hostable successor, repo created 2026-08-06)
- [rxn.app.accelerate.science](https://rxn.app.accelerate.science) (live product, in-app shutdown banner, fetched 2026-09-10)
- [rxn.res.ibm.com/rxn/robo-rxn/welcome](https://rxn.res.ibm.com/rxn/robo-rxn/welcome) (legacy marketing page, still live, fetched 2026-09-10)
- [PyPI — rxn4chemistry](https://pypi.org/project/rxn4chemistry/)
- ChemRxiv preprint referencing RoboRXN, "toward fully autonomous closed-loop molecular
  [design/discovery]" (title truncated in source snippet), DOI `10.26434/chemrxiv-2026-q7xdt`
  (dated Jan 2026 per search index) — no working article-details URL was directly verified this
  pass (full text blocked, HTTP 403, via both WebFetch and curl-with-browser-UA); DOI resolves via
  [doi.org/10.26434/chemrxiv-2026-q7xdt](https://doi.org/10.26434/chemrxiv-2026-q7xdt) but that
  resolution itself was not confirmed to load — treat the whole entry as [unverified], per §3.5/§6
- [ChemRxiv — "Lessons Learned from Multi-Year Operation of a Cloud-Hosted Commercial Robot" (prior-pass finding, reconfirmed)](https://chemrxiv.org/doi/full/10.26434/chemrxiv.15002359/v1)
- [Chemistry World — "IBM seeks to simplify robotic chemistry"](https://www.chemistryworld.com/news/ibm-seeks-to-simplify-robotic-chemistry/4012359.article)

**Other comparables (§4)**
- [PostEra — postera.ai](https://postera.ai/) (fetched directly 2026-09-10)
- [PostEra Manifold — app.postera.ai/manifold/](https://app.postera.ai/manifold/) (direct fetch failed — DNS error; search-index text only)
- [PostEra Manifold FAQ — app.postera.ai/manifold/faq/](https://app.postera.ai/manifold/faq/) (direct fetch failed — DNS error)
- [PostEra Manifold API docs — api.postera.ai/api/v1/docs/](https://api.postera.ai/api/v1/docs/) (direct fetch failed — DNS error)
- [PostEra community forum — Manifold integration thread](https://discuss.postera.ai/t/manifold-integration-to-help-search-synthesize-billions-of-molecules-and-other-exciting-updates/2283)
- [Absci — closed-loop AI/wet-lab coverage (May 2026)](https://science-technology.news-articles.net/content/2026/05/08/absci-s-integrated-ai-wet-lab-closed-loop-system.html)
- [Absci — closed-loop AI/wet-lab coverage (Aug 2026)](https://science-technology.news-articles.net/content/2026/08/19/absci-s-closed-loop-ai-and-wet-lab-validation-synergy.html)
- [ChemCopilot — "Self-Driving Labs: The Rise of Autonomous Chemical Discovery in 2026" (blog, vendor source)](https://www.chemcopilot.com/blog/self-driving-labs-the-rise-of-autonomous-chemical-discovery-in-2026)

**Cross-referenced deep-dive files (not duplicated, see those files' own Sources sections)**
- `research/players/cloud-lab-survivors.md` — Emerald Cloud Lab, CMU Cloud Lab, Strateos, Arctoris, Culture Biosciences, Science Exchange, Synthace, Automata
- `research/players/lila-periodic.md` — Lila Sciences, Periodic Labs, Radical AI
- `research/players/academic-sdls.md` — academic self-driving labs
- `research/W1-W2-addendum-chemify.md`, `research/GINKGO-CLOUD-LAB-2026.md`, `research/W2-addendum-roboRXN-and-firms.md` — the three prior-pass files this file extends (see §5 for corrections/deltas)
