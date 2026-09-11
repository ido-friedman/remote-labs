# New entrants 2024–2026 — YC batches, fresh funding, self-serve pitches

Compiled 2026-09-11. Scope: players NOT already covered by
[execution-platforms.md](execution-platforms.md), [lila-periodic.md](lila-periodic.md),
[cloud-lab-survivors.md](cloud-lab-survivors.md), [asia.md](asia.md), or
[academic-sdls.md](academic-sdls.md) — i.e. not Emerald Cloud Lab, Chemify, Ginkgo, IBM RoboRXN,
Lila/Periodic/Radical AI, XtalPi, Insilico, USTC, NIMS/RIKEN/AIST, KIST/KAIST, or
Scientist.com/Science Exchange.

Question this file exists to answer: does the most recent crop of funded/launched companies
(YC batches through S26, other 2024–2026 rounds) contain anyone who explicitly sells "rent lab
execution via API" or comparable self-serve programmatic physical access — the specific gap
[PASS-2-STATUS.md](../PASS-2-STATUS.md) §2.6/§2.7 says nobody currently fills?

Confidence tags: [confirmed] (primary source states it directly) / [reported] (secondary source,
not independently verified) / [inferred] (my synthesis) / [unverified] (found, not confirmed).

Operational note: hard cap ~10-12 WebSearch calls this pass, WebFetch preferred against known
URLs once found. No sub-agent spawning. No fabricated citations — every claim below is either
sourced with a real URL + date, or marked as unverified/not found.

---

## 0. TL;DR

| Entity | Stage / funding | Sells today | API / self-serve? | Hardware-owning or software-only |
|---|---|---|---|---|
| [Neuromorphic](https://www.ycombinator.com/companies/neuromorphic) | YC S2026, funding amount not disclosed | Robots deployed *into* a customer's existing wet lab, one deployment per biotech client | No — Slack/email/phone interface, not an API | Hardware-owning (robots + onboard compute) |
| [Infera](https://www.ycombinator.com/companies/infera) | YC "P2026" (Spring 2026), funding amount not disclosed | Software translating NL experiment descriptions into instrument-ready runs on customer's own hardware; Boston-area academic lab/core pilots | Not stated as a public API; software layer, not execution capacity | Software-only |
| [Bramante](https://www.ycombinator.com/companies/bramante) | YC S2025 (Spring 2025), funding amount not disclosed | CDMO-style modular biomanufacturing (shipping-container bioreactor facilities) | No | Hardware-owning |
| [Enjamb Labs](https://www.ycombinator.com/companies/enjamb-labs) | YC "P2026" (Spring 2026), funding amount not disclosed | AI agents automating clinical/regulatory *software* workflows (Benchling, Veeva) — not physical execution | N/A — out of scope, no lab hardware involved | Software-only, not a lab-execution player |
| [Autoscience](https://www.globenewswire.com/news-release/2026/03/18/3258464/0/en/Autoscience-Raises-14M-to-Build-the-World-s-First-Automated-AI-Research-Lab.html) | $14M seed, announced 2026-03-18, led by General Catalyst | "Virtual AI laboratory" automating ML model R&D — computational, not physical wet-lab work | N/A — out of scope, no physical experiments | Software-only |
| [ChemLex](https://www.prnewswire.com/news-releases/ai-for-science-startup-chemlex-raises-usd-45m-launching-self-driving-lab-for-drug-discovery-in-singapore-302634775.html) | USD 45M raised, announced 2025-12-07, led by Granite Asia (on top of an earlier $26M Series A); founded 2022 | 24/7 autonomous synthesis-and-discovery service for pharma/materials clients, "70+ customers ... six of the world's top ten pharmaceutical companies" | Not found — no API or self-serve portal disclosed in press coverage | Hardware-owning (builds its own automated synthesis line and Singapore facility) |
| [Atinary](https://atinary.com/technology/sdlabs/) | ~$10M+ raised total, incl. a $5M seed led by AgFunder w/ Cherubic Ventures | "SDLabs" — no-code agentic orchestration layer sold to enterprises (Takeda, MIT, Firmenich) that sits on top of the *customer's own* robotics/instruments | API exists, but it's B2B integration tooling (into ABB Robotics, Agilent, Bruker, Chemspeed, Mettler Toledo hardware) — not a public metered execution API for outside callers | Software-only |

**No entrant found in this pass sells self-serve, programmatic, pay-per-run physical execution to an
arbitrary third-party caller.** See §4.

---

## 1. YC lab-automation / self-driving-lab batch companies

Searched via [ycombinator.com/companies/industry/biotech](https://www.ycombinator.com/companies/industry/biotech) (fetched 2026-09-11) and targeted queries for wet-lab robotics/automation startups. Batches found active in this space run **S2025 through the newest 2026 cohorts** (YC's naming has fragmented into more than two batches/year by 2026; the company pages list "S2026" and "P2026" — the latter appears to be a newer non-standard cohort label, not independently confirmed against YC's own batch taxonomy this pass).

### Neuromorphic (YC S2026)
[ycombinator.com/companies/neuromorphic](https://www.ycombinator.com/companies/neuromorphic) — fetched 2026-09-11.

- Builds an "embodiment-agnostic brain" (sensors + compute + software) that attaches to robot
  bodies and operates **inside a customer's existing wet lab**, moving between workstations,
  manipulating the lab's own instruments, running 24/7. [confirmed, primary source]
- Interaction model is deliberately *not* an API: robots are given Slack handles, email
  addresses, and phone numbers, managed like a new hire rather than through a dashboard or SDK.
  [confirmed]
- One customer claim: "within a week of our first conversation with a leading biotechnology
  company, we deployed our robot in their wet lab ... already completed over 1500 tasks."
  [reported — company's own claim, no independent corroboration found]
- Founders: Vatan Aksoy Tezer (CEO, ex-Augmentus/KABAM/Rapyuta, MoveIt maintainer), Ege Doganay
  (CTO), Cem Toker (COO). No funding amount disclosed on the YC page.
- **Reading against this repo's thesis:** this is the labor-substitution shape (replace the
  technician), not the API-execution shape (let an external caller submit a run). It sells into
  one lab at a time, bilaterally, exactly the pattern §2.6/§2.7 describe for every other player.

### Infera (YC "P2026" / Spring 2026)
[ycombinator.com/companies/infera](https://www.ycombinator.com/companies/infera) — fetched 2026-09-11.

- Software that converts a plain-English experiment description into a validated,
  instrument-ready run on lab equipment the customer already owns; handles protocol logic,
  vendor-specific scripts, data management, inventory tracking. Self-described as "the Claude
  Code for scientific instruments." [confirmed, primary source]
- Currently running pilots with **Boston-area academic labs and cores** across proteomics,
  genomics, flow cytometry, automation and screening — no customer names, no throughput numbers
  disclosed. [reported — company's own claim]
- Founders: Troy Zhang (CEO, Caltech, published cancer researcher), Chloe Sow (CTO, Harvard
  MechE/CS, Fred Hutch / Brigham and Women's background). No funding amount disclosed.
- Software-only; does not own or sell access to hardware. Closest of this batch to the
  orchestration-software thesis flagged as unstarted work in `players/orchestration-vendors.md`
  (PASS-2-STATUS.md §3) — not a lab-execution seller itself.

### Bramante (YC S2025 / Spring 2025)
[ycombinator.com/companies/bramante](https://www.ycombinator.com/companies/bramante) — fetched 2026-09-11.

- Builds modular, shipping-container biomanufacturing facilities (bioreactors + supporting
  equipment), positioned as CDMO capacity that can be stood up in ~2 weeks, pitched partly on
  US/China biomanufacturing supply-chain independence. [confirmed, primary source]
- No API, no funding amount disclosed, no customer names — launch post argues from market
  problem (79% of US biotech/pharma reportedly use Chinese contract manufacturers) rather than
  traction. [reported]
- This is capacity-building (build more CDMO plants faster), not programmatic access to
  execution — same "own the atoms, sell FTE/contract capacity" model as every incumbent CDMO.

### Enjamb Labs (YC "P2026" / Spring 2026) — noted, out of scope
[ycombinator.com/companies/enjamb-labs](https://www.ycombinator.com/companies/enjamb-labs) — fetched 2026-09-11.

- AI agents that automate clinical-data and regulatory-document workflows inside existing pharma
  software (Benchling, Veeva, Medidata, SAS) — trial design, statistical programming, FDA
  submission packages. [confirmed, primary source] No physical lab hardware or execution
  involved at all; included here only because it surfaced in the same search and to record that
  it was checked and excluded.

## 2. Other 2024–2026 funding rounds not yet in this repo

### Autoscience — $14M seed, 2026-03-18 (adjacent, not physical-lab)
[globenewswire.com press release](https://www.globenewswire.com/news-release/2026/03/18/3258464/0/en/Autoscience-Raises-14M-to-Build-the-World-s-First-Automated-AI-Research-Lab.html) — fetched via search 2026-09-11, cross-confirmed by matching coverage on Yahoo Finance, Morningstar, MobiHealthNews, R&D World, and HPCwire's BigDATAwire/AIwire.

- $14M seed led by **General Catalyst**, with Toyota Ventures, Perplexity Fund, MaC Ventures and
  S32 participating, announced 2026-03-18. [confirmed — reported consistently across multiple
  outlets, primary press release not independently re-verified beyond the aggregator excerpt]
- Builds a "virtual AI laboratory" of non-human AI Scientists/Engineers ("Carl") that invent,
  validate, and deploy machine-learning models — i.e. automates **computational** ML R&D, not
  wet-lab or physical experimentation. **Out of scope for this file's physical-execution
  question**, included only because it repeatedly surfaces in "autonomous lab" searches and
  should not be mistaken for a physical-science player.
- Notable prior claim: an AI-agent-authored paper that passed peer review, about a year before
  this raise. [reported, not independently verified this pass]

### ChemLex — USD 45M, 2025-12-07, Singapore
[PR Newswire release](https://www.prnewswire.com/news-releases/ai-for-science-startup-chemlex-raises-usd-45m-launching-self-driving-lab-for-drug-discovery-in-singapore-302634775.html) — fetched 2026-09-11.

- Founded 2022. Raised USD 45M (round name not stated in the release), led by **Granite Asia**,
  announced 2025-12-07 — on top of an earlier USD 26M Series A. Opening a global HQ and
  self-driving lab in Singapore; signed an MOU with Singapore's Experimental Drug Development
  Centre. [confirmed, primary source]
- Sells a "24/7 autonomous chemistry system" — a fully automated synthesis line that runs
  experiments, captures data in real time, and iterates — to pharma and materials-science
  customers. Claims **"more than 70 customers worldwide, including six of the world's top ten
  pharmaceutical companies."** [reported — company's own claim, customer names not disclosed,
  not independently corroborated]
- No API, self-serve portal, or metered/programmatic access model found in any press coverage
  surveyed (PRNewswire, Morningstar, EDB Singapore, TNGlobal, Pulse2, VentureBurn). Funding is
  earmarked for hardware engineering, software engineering, and chemistry hiring — i.e. scaling
  owned capacity, not building a self-serve access layer. [inferred from funding-use language]
- **This is the geographically closest new counterexample to the §2.6 table's Asia section** —
  a well-funded (through late 2025), new-to-this-repo entrant with real disclosed pharma
  customers, still selling FTE/contract-style access rather than programmatic execution. Extends
  the asia.md finding (which flagged Singapore as a coverage gap) rather than overturning it.

### Atinary — SDLabs, ~$10M+ raised
[atinary.com/technology/sdlabs](https://atinary.com/technology/sdlabs/) and [AWS Physical AI blog](https://aws.amazon.com/blogs/physical-ai/atinarys-ai-self-driving-labs-on-aws-accelerate-rd-for-takeda-and-mit/) — both surfaced via search 2026-09-11, not directly fetched (search-engine summaries only; treat detail below as [reported]).

- At least $10M raised total, including a $5M seed led by AgFunder with Cherubic Ventures,
  earmarked for scaling SDLabs and partnerships. [reported, amount/date not independently
  pinned down to a single primary source this pass]
- Sells a no-code, agentic orchestration layer ("SDLabs") that customers deploy on top of *their
  own* robotics and instruments (partners/integrations named: ABB Robotics, Agilent, AWS,
  Bruker, Chemspeed, Mettler Toledo) to run closed-loop optimization "up to 100x faster."
  Disclosed users include **Takeda** and **MIT**; a partnership with **Firmenich** was also
  found. [reported]
- Has an API, but it is integration tooling — connecting SDLabs to a customer's existing hardware
  and data sources — not a public metered-execution endpoint an outside party can call to buy a
  run on Atinary's own capacity. Software-only; does not appear to own lab hardware.
- Closer to the orchestration-software category (`players/orchestration-vendors.md`, not yet
  started per PASS-2-STATUS.md §3) than to a physical-execution seller — noted here because it
  is a 2024–2026-era funded entrant not yet in any file in this repo.

## 3. Anyone explicitly pitching "rent execution via API"?

No. None of the entrants found in §1–§2 pitch this. The single most relevant find this pass is
not a company but an independent VC analysis that names the exact gap this repo is testing:

[IQ Capital — "Self-driving labs = infrastructure, not just intelligence"](https://www.iqcapital.vc/insights/self-driving-labs-infrastructure-not-just-intelligence) — fetched 2026-09-11.

- The piece frames the sector around competing paths, one of which — a metered, self-serve,
  API-callable physical-execution layer that anyone can buy into — it labels **"Path C."**
  Quoted directly: **"There is no true Path C player today, and the honest question is whether
  there is enough external demand to justify one."** [confirmed, primary source, direct quote]
- This is an independent, non-repo confirmation of PASS-2-STATUS.md §2.6/§2.7, arrived at from
  a VC-market-map angle rather than a player-by-player search — and it frames the open question
  almost identically to this repo's own §2.7 ("is the gap capability, capital, or something
  about how this market prices trust").
- The same piece groups Emerald Cloud Lab, Strateos, Arctoris and Culture Biosciences together
  as existing "experiments-as-a-service" players — all already covered in
  `players/cloud-lab-survivors.md` and prior files, not new entrants, cited here only as
  corroboration that the piece's taxonomy matches this repo's.
- It also cites Periodic Labs ($300M seed) and Lila Sciences ($235M+) as the dominant capital in
  the space — both already covered in `players/lila-periodic.md`, out of scope here, but their
  reappearance as this pass's top funding figures (no new round above them found) suggests no
  entrant has yet out-funded them as of this pass.

## 4. Bottom line

**Confirms §2.6, and adds a sixth and seventh independent data point rather than overturning
anything.** Across a fresh YC cohort (S2025 through the newest 2026 batches) and the most
recent funding rounds findable in the self-driving-lab space, every new entrant that touches
physical execution sells it the same way the incumbents in §2.6 do: bilateral deployment into
one customer's lab (Neuromorphic), FTE/contract-style access to owned capacity (ChemLex,
Bramante), or software sold to enterprises that keeps orchestrating *their* hardware rather than
metering access to anyone's (Infera, Atinary). None expose a public, self-serve, pay-per-run API
that an arbitrary outside caller — human or agent — can hit to buy a physical result.

Two things are new and worth carrying forward, though neither changes the conclusion:

1. **The market itself has started naming the gap.** IQ Capital's "Path C" (§3) is an unprompted,
   outside-this-repo articulation of exactly the space this project is testing, published in the
   same window as this research. That the framing now exists in venture commentary — not just in
   this repo — is modest evidence the question is legible to capital allocators, independent of
   whether it strengthens or weakens the "should we build it" case.
2. **The newest wave leans toward labor substitution, not execution rental.** Neuromorphic's
   pitch (a robot with a Slack handle, not an API) is the sharpest example: even when a founding
   team explicitly rejects the dashboard/API metaphor in favor of "onboard it like an employee,"
   that is a *choice*, made by people building in 2026 with full knowledge of what an API-first
   pitch would look like. That a fresh cohort — unconstrained by legacy infrastructure the way
   ECL or Ginkgo are — still did not converge on the API-rental shape is a small additional data
   point against "nobody tried it because the old guard didn't think of it."

Caveat on completeness: this was a budget-capped pass (≤10 WebSearch calls used, see Sources).
YC's 2026 batch naming ("S2026," the apparently newer "P2026" label) was not independently
cross-checked against Y Combinator's own official batch taxonomy, and several funding figures
(Atinary's date/round specifics) rest on search-engine-summarized secondary sources rather than
directly fetched primary pages — flagged inline above, not treated as confirmed.

---

## Sources

**YC companies (§1):**
- [ycombinator.com/companies/industry/biotech](https://www.ycombinator.com/companies/industry/biotech) — fetched 2026-09-11.
- [ycombinator.com/companies/neuromorphic](https://www.ycombinator.com/companies/neuromorphic) — fetched 2026-09-11.
- [ycombinator.com/companies/infera](https://www.ycombinator.com/companies/infera) — fetched 2026-09-11.
- [ycombinator.com/companies/bramante](https://www.ycombinator.com/companies/bramante) — fetched 2026-09-11.
- [ycombinator.com/companies/enjamb-labs](https://www.ycombinator.com/companies/enjamb-labs) — fetched 2026-09-11.
- WebSearch: "YC Y Combinator 2025 2026 batch self-driving lab automation startup 'S25' OR 'W26' OR 'S26'" (2026-09-11).
- WebSearch: "'rent' OR 'API' lab execution startup 2025 2026 funding 'autonomous experimentation' YC" (2026-09-11).
- WebSearch: "YC startup robots wet lab Slack email onboard technician autonomous experiments 2025 2026" (2026-09-11).

**Autoscience (§2):**
- [globenewswire.com press release, 2026-03-18](https://www.globenewswire.com/news-release/2026/03/18/3258464/0/en/Autoscience-Raises-14M-to-Build-the-World-s-First-Automated-AI-Research-Lab.html) — surfaced via search 2026-09-11, cross-confirmed by matching Yahoo Finance, Morningstar, MobiHealthNews, R&D World, HPCwire coverage in the same search result set.
- WebSearch: "Autoscience AI research lab funding round 2026 automate machine learning R&D" (2026-09-11).

**ChemLex (§2):**
- [PR Newswire, 2025-12-07](https://www.prnewswire.com/news-releases/ai-for-science-startup-chemlex-raises-usd-45m-launching-self-driving-lab-for-drug-discovery-in-singapore-302634775.html) — fetched 2026-09-11 (primary source for funding amount, investor, date, founding year, customer claim).
- WebSearch: "self-driving lab startup Series A funding 2025 2026 'programmatic' OR 'API' physical experiments chemistry biology" (2026-09-11).
- WebSearch: "ChemLex self-driving lab Singapore drug discovery $45 million funding business model customers" (2026-09-11) — cross-confirmed via Pulse2, EDB Singapore, TNGlobal, VentureBurn, startupresearcher.com, Morningstar excerpts (Morningstar and startupresearcher.com direct WebFetch attempts returned HTTP 403/429 respectively; relied on PR Newswire primary + search-engine summaries of the others).

**Atinary (§2):**
- WebSearch: "Atinary R&D platform funding API self-driving lab chemistry customers" (2026-09-11) — [atinary.com/technology/sdlabs](https://atinary.com/technology/sdlabs/) and [AWS Physical AI blog on Atinary](https://aws.amazon.com/blogs/physical-ai/atinarys-ai-self-driving-labs-on-aws-accelerate-rd-for-takeda-and-mit/) not directly WebFetched — detail is search-engine-summarized, marked [reported] above rather than [confirmed].

**"Path C" / market framing (§3):**
- [IQ Capital, "Self-driving labs = infrastructure, not just intelligence"](https://www.iqcapital.vc/insights/self-driving-labs-infrastructure-not-just-intelligence) — fetched 2026-09-11, primary source for the direct "Path C" quote.
- WebSearch: "'lab as a service' OR 'experiments as a service' API startup 2026 funding round chemistry biology new" (2026-09-11).

**Total WebSearch calls this pass: 8** (within the ~10-12 budget). WebFetch used against known/discovered URLs where available; two attempts failed (startupresearcher.com HTTP 429, Morningstar HTTP 403) and were substituted with search-engine-summarized coverage of the same announcement from other outlets, flagged [reported] rather than [confirmed] throughout.
