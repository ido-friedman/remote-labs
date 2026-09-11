# Cloud Lab Survivors — Deep Dive (2026)

Desk research extending [W1-graveyard.md](../W1-graveyard.md). That file surveys the whole graveyard
at similar depth; this file goes deep on just the entities closest to what this repo would build —
owned-facility, remote/API-addressable "cloud labs" that are still alive in some form in September
2026. Compiled 2026-09-09.

Confidence markers inline: **[confirmed]** (primary source, direct — company's own site/docs/filing),
**[reported]** (secondary/press, credible outlet, not independently cross-checked), **[inferred]**
(reasoned from adjacent facts, not stated directly by any source), **[unverified]** (found but could
not cross-check, or a single low-trust source). "Not found" is recorded as a finding, with the routes
tried, not silently omitted.

Research question running through all five: **can an external, non-human agent actually pay money and
get a physical experiment run, today, without a human salesperson in the loop?**

---

## 0. Summary table

| Entity | 2026 status | Public price list? | Sign-up flow? | API for external submission? | Named external customer (dated)? |
|---|---|---|---|---|---|
| Emerald Cloud Lab | Alive, operating [confirmed] | No — "contact sales" only [confirmed] | Sales-gated, 4 tiers, no self-serve [confirmed] | No public API/API key; SLL language is open-source (GPL v3) but execution requires a sales-approved account via desktop Command Center client [confirmed language part / inferred on access gate] | CMU (2021 deal, 2024 opening) [confirmed]; "7 of top 10 pharma" unnamed [reported, Fast Company 2024] |
| CMU Cloud Lab | Alive; external access reportedly opened ~March/April 2024 per a dated, independent student-press source (a conflicting "soft opening July 2024" secondary claim not reconciled); dedicated cloudlab.cmu.edu domain live as of a Sept-2024 Wayback snapshot but fails to resolve as of this pass [reported] | Yes-ish — reported per-month tiers by user type ($8–9K CMU / $12K non-CMU academic / $20K industry), re-confirmed by a second independent search pass but still traced to no primary CMU/ECL price page [reported, not upgraded despite two passes agreeing] | Training + subscription, tiered by affiliation; runs on ECL's own account/sales stack | Same non-answer as ECL for physical experiments (runs ECL's stack) [inferred]; but a real, separate, token-auth'd REST API (`cloudcompchem`, computation/DFT only, not physical, now archived) was found and confirmed [confirmed] | Itself is the named case; only one publication found (Coscientist, and even that likely ran on ECL's pre-CMU-building SF facility) despite 2+ years of reported operation [confirmed absence of a second paper this pass] |
| Strateos | Reported "Active" 2026, small (~27 employees) [unverified aggregator] | No | Demo request / login portal for existing accounts | **Resolved: no.** Developer Portal domain found (developers.strateos.com) but fails TLS handshake; its own linked GitHub client-library README states verbatim that "direct analysis and submission of Autoprotocol is currently restricted. Please contact sales@strateos.com" [confirmed, verbatim primary quote] | Eli Lilly (2020–2024, now ended — sold to Arctoris) [confirmed via W1 + this pass] |
| Arctoris | Alive, operating, hiring, net-expanding (Lilly-facility acquisition) [confirmed] | No | Contact form only | Only company using the word "API" in its own copy, but the sentence sits under "Data Science & Informatics" next to "data schemas" — placement favors data-delivery-only, not submission; no dev/API-reference page found at all [inferred, narrowed but not fully closed] | IBM Research, U. Cambridge + King's College London, 310.ai — all ~March 2026 per URL-slug dating (weak signal, not on-page dates) [reported]; Insilico Medicine, Molecule undated |
| Others (Europe/Asia/university) | Mixed — see §5. New this pass: iBioFAB/NSF iBioFoundry (US, university user-facility, case-by-case fee, "Cloud Biofoundry" natural-language access explicitly "Coming soon") and XtalPi (China, HKEX-listed 2228.HK, 300+ robotic workstations, sales-gated) | No public price list found for either new entrant [confirmed absence] | iBioFAB: application/proposal-based user program. XtalPi: "Contact us" [confirmed] | No self-serve/API submission found for either [confirmed absence this pass] | XtalPi: unnamed, "16 of top 20 pharma" [reported, company claim]. iBioFAB: none named. |

All six entities/clusters researched across this file converge on the same structural answer: **real
automated-lab capacity exists, in multiple countries and institutional forms, and in every single
case reached this pass the path from "external party" to "physical experiment actually running"
passes through a human gate — a sales call, a login-only portal, or an application/proposal review —
never a public price plus a self-serve or API-key signup.** This is no longer a per-company finding;
by the fifth and sixth independent confirmation (Arctoris, then iBioFAB/XtalPi) it is a pattern.

---

## 1. Emerald Cloud Lab (ECL)

**Headline: as of 2026-09-10, nobody can self-serve buy from ECL. There is no public price list, no
self-serve sign-up, and no documented public API key flow. Every account tier — including the
"Startup" tier — routes through a "Contact Sales" form.** This is the single most important finding
for this repo's thesis and is elaborated in §1.3 and §1.5.

### 1.1 Identity and 2026 status

Founded 2010 as **Emerald Therapeutics** by D.J. Kleinbaum and Brian Frezza, originally an antiviral
therapeutics company (HPV/HIV). The founders built internal lab-management software to solve their
own frustration with disparate lab hardware/software; this became the cloud-lab product, launched
under the Emerald Cloud Lab name in 2014. In 2016, Emerald Cloud Lab and Emerald Therapeutics were
formally spun off into two separate, independent corporations — ECL is the software/automated-lab
company; Emerald Therapeutics continued as the (separate) therapeutics company. **[confirmed —
Wikipedia, cross-referenced against primary-source citations it carries; treat corporate-history
dates as reported, not independently re-verified against original filings this pass]**
(https://en.wikipedia.org/wiki/Emerald_Cloud_Lab, accessed 2026-09-10)

Still operating in September 2026: live website, footer copyright "© 2026 Emerald Cloud Lab, Inc.",
active navigation (How the ECL Works / Why Use the ECL / Scientific Instrumentation / Virtual Tour /
Get Started / Documentation / About Us / Careers / Team / Blog). **[confirmed]**
(https://www.emeraldcloudlab.com/, accessed 2026-09-10)

Instrument count over time (from Wikipedia, sourced to press at each date): 40 instruments (2014) →
106 (2017) → 150+ (July 2020). Current ECL marketing copy claims "over 200 instrument models."
**[confirmed for the 200+ claim, current site; reported/dated for the historical progression]**

### 1.2 Thesis and pivots (dated)

No pivot found. ECL has sold the same shape of product — owned, automated, remotely-programmed life
sciences lab, billed as a subscription — continuously since 2014. This is notable against the rest
of the graveyard set: Strateos explicitly pivoted business model in 2023 (§3.2); ECL did not. The
thesis as currently marketed: "fully automated, remotely controlled life sciences laboratory
accessible via software," positioned for "disciplines including analytical chemistry, biochemistry,
cell biology, structural biology, and synthetic biology," combining automated *and* manual
techniques, "all scriptable and reproducible." **[confirmed, current site copy]**

### 1.3 What is sold, and the exact purchase path

Four account tiers, found on the Get Started page: **Enterprise**, **Start Up Companies**,
**Academia & Non-Profit Investigators**, **Academic Classes & Administrators**. **[confirmed]**
(https://www.emeraldcloudlab.com/get-started/, accessed 2026-09-10)

**No pricing is published for any tier.** The page's own language: "We work with each customer to
find a price, plan, and solution that fits your business." **Every tier's call-to-action is
"Contact Sales"** — there is no self-serve checkout, no credit-card flow, no click-to-start trial
visible anywhere in the sign-up funnel reached this pass. **[confirmed]**

This is a direct update/correction to W1-graveyard.md, which reported (from a secondary source) a
concrete number — "a biotech-startup account starts around $24,000/month, scaling to a few thousand
up to nearly a million dollars per month." That number may well be real (it's a plausible sales-quoted
figure and is not contradicted by anything found this pass), but it is **not published anywhere on
ECL's own site** as of this pass — it can only have come from a briefed number in press (Fast
Company) or a sales conversation, not from a public price list. The correction is about *channel*,
not necessarily *accuracy*: there is no public price list to check the number against. See §6.

Once an account exists, the operational client is the **ECL Command Center**, a downloadable desktop
application (https://cc.emeraldcloudlab.com/ise/welcome) — not a browser-based dashboard and not
(as far as reached this pass) a bare REST endpoint. **[confirmed the download link exists; inferred
that this is the primary/only operational client from nav structure — did not download and run it]**

### 1.4 Symbolic Lab Language (SLL) and Constellation

**SLL** is a domain-specific extension of the **Wolfram Language** (i.e., built on top of
Mathematica) — ECL has been "Powered by Wolfram Language" since inception and has co-marketed with
Wolfram (Wolfram U webinar, Wolfram customer-story page, Wolfram Consulting case study all exist).
**[confirmed via multiple independent sources: bigmarker.com/wolfram-u listing, wolfram.com customer
story, wolframconsulting.com]**. SLL functions are grouped as "ECL commands that can be run to manage
samples, submit experiments, analyze data, and present results" — i.e., writing SLL code is the
mechanism for actually specifying and submitting a physical experiment. **[confirmed, ECL
documentation]** (https://www.emeraldcloudlab.com/documentation/functions/, accessed 2026-09-10)

**Constellation** is ECL's underlying database/object system: per ECL's own docs, "Types" are
"Ontologies that define the structure and connectivity of the many categories of information stored
in the ECL Constellation database," and "Objects" are "the catalog of frequently used public samples,
containers, and instruments available at ECL." In plain terms: Constellation is the object-relational
knowledge graph of every sample, container, instrument, protocol, and result at ECL; SLL is the
language you write against it. **[confirmed, ECL documentation]**

**Is SLL open? Yes, as of 2023-08-22** — ECL announced SLL was made open source, quote from
co-founder Brian Frezza: *"We believe making SLL open source will make it easier for the scientific
community to adopt highly automated cloud labs."* Carnegie Mellon's Sayeed Choudhury is quoted
calling it support for the "Year of Open Science." **[confirmed, PRNewswire release, dated
2023-08-22]** (https://www.prnewswire.com/news-releases/emerald-cloud-lab-makes-programming-language-for-conducting-remote-scientific-experiments-open-source-301906218.html)
The code lives at **github.com/emeraldsci**, main repo `SymbolicLabLanguage`, licensed **GPL v3**
(license stated directly in the repo description). As of this pass: 9 stars, **last updated
2026-05-01** — i.e., not abandoned, but a low-visibility project (no listed contributors reached,
minimal apparent external community activity). Two other repos in the org (`ecl-protos`, and a
`public-repo-test` last touched 2025-12-18) show only light activity. **[confirmed via direct GitHub
fetch, 2026-09-10]**

**Constellation itself is not described as open anywhere found this pass** — it is the proprietary
database/infrastructure layer; open-sourcing covered the language, not the lab's operating system or
its data.

### 1.5 The API question — can an external agent submit work with no human in the loop?

Split answer, and the split is the finding:

- **Technically/linguistically**: yes-ish. SLL is a real, open, general-purpose scripting language
  for describing experiments (sample handling, instrument calls, analysis), and nothing about the
  language itself requires a human to type it — an LLM agent could in principle generate valid SLL
  the same way one generates Python.
- **Commercially/operationally**: no. There is no self-serve account creation, no published API key
  flow, and no evidence found of a REST/HTTP API distinct from the Command Center desktop client tied
  to an approved account. To get SLL code *executed on real ECL hardware*, someone has to pass through
  the sales-gated account process in §1.3 first. That gate is a human — a salesperson qualifying an
  account — not a technical wall, but it is a wall. **[inferred from the consistent absence of any
  self-serve/API-key path across every ECL page reached this pass; this is a "not found" finding, not
  a confirmed negative — a hidden/undocumented API could exist for existing enterprise accounts that
  isn't publicly surfaced]**

Net: **ECL is the closest existing thing to this repo's target shape (owned facility + scriptable
language + reproducible execution), but the front door is a sales conversation, not an API call.**
An AI agent cannot today go from "I have a hypothesis" to "ECL ran my experiment" without a human
closing a sales deal first, however automated everything after that point may be.

### 1.6 Funding and distress signals

**Funding figures are a mess across sources and this is worth reporting as a finding in itself,**
not resolved to one number:

| Source | Figure | Notes |
|---|---|---|
| Wikipedia (citing 2014-era press) | Founders Fund gave "$13.5 million total by 2014" | **[reported, stale — 12 years old]** |
| CB Insights (via search snippet) | "$13.5M total raised" | Appears to just repeat the same stale 2014 figure |
| PitchBook (via search snippet, page itself paywalled) | "$152M" total | **[unverified — could not reach primary page, single low-trust snippet]** |
| Tracxn (via search snippet) | "$39.5M over 4 rounds" | **[unverified]** |
| Owler/ZoomInfo (via search snippet) | "$152M raised, 189 employees" | **[unverified, low-trust aggregator]** |

No two aggregators agree, and none of the higher figures could be traced to a primary source
(press release, SEC filing) this pass. **SEC EDGAR company search for Form D filings returns results
for "Emerald Therapeutics, Inc." (CIK 0001501852) only through 2014** — filings dated 2010-09-27,
2010-12-22 (amendment), 2012-03-29, 2014-02-21, nothing after. A separate EDGAR company-name search
for "Emerald Cloud Lab" returns **zero matches** — no entity registered under that exact name has
filed a Form D. **[confirmed, direct EDGAR fetch, 2026-09-10]** This is a genuine "not found": either
ECL has raised no further Reg D money since the 2016 corporate split (plausible — bootstrapped/private
growth is consistent with the small-and-lean read in W1-graveyard.md), or it raises under a different
legal entity name not tried this pass, or later rounds used an exemption that doesn't generate a
public Form D index entry in the way searched. Flag as unresolved.

Distress signals from W1-graveyard.md (Glassdoor: overhiring of operators to ~30 then cuts to "a bit
over 20"; financial strain attributed to a poorly managed SF→Austin relocation) were **not
independently re-checked this pass** — no fresh 2025/2026 Glassdoor pull was completed (see §7 gaps).

### 1.7 Physical footprint

W1-graveyard.md reported relocation from South San Francisco to Austin. Wikipedia (likely
reflecting older data) still lists South San Francisco as headquarters. **This pass could not
confirm current HQ location** — the About Us page returned a 404 at the URL guessed
(`/about-us/`), and no other page fetched this pass stated a current street address. **Flag as an
open item — needs a direct check of the ECL careers page or contact page, or a business-registry
lookup, before citing a specific 2026 city with confidence.** **[not found — routes tried:
emeraldcloudlab.com/about-us/ (404); no Google Maps/registry check attempted this pass]**

### 1.8 Named customers (dated)

- **Carnegie Mellon University** — the clearest, most concrete named customer relationship that
  exists for ECL, publicly announced 2021-09-02, delivered as the CMU Cloud Lab (see §2 in full).
  **[confirmed]**
- Fast Company (2024) reported ECL's own claim of "a relatively even mix of large pharmaceutical
  firms, biotech startups, and academic institutions," including relationships with "7 of the top 10
  pharma companies," without naming any of them specifically. **[reported, unnamed]** — carried over
  from W1-graveyard.md, not independently re-verified this pass.
- No additional individually-named commercial customer (a specific pharma company, specific biotech)
  was found on ECL's own site (no case-studies/customers page reached — the Blog was listed in nav
  but not fetched this pass). **Flag as a gap.**

### 1.9 Post-mortem read (demand / capital / technology)

ECL is not dead and has not pivoted — of the whole graveyard set, it's the strongest example of a
company that kept doing exactly the original thing for over a decade. Read against
W1-graveyard.md's demand/capital/technology framing: this is **consistent with "real but thin
demand, capital-light survival,"** and this pass adds a sharper mechanism for *why* it can survive
thin: **ECL never tried to serve a self-serve/high-volume market.** By keeping the entire funnel
sales-gated and enterprise-priced, it only ever needs a small number of large accounts (CMU-scale
institutional deals, big-pharma subscriptions) rather than needing thousands of small paying
customers. That's a viable strategy for "real but thin" demand — and it is also direct evidence
*against* this repo's assumption that a volume, self-serve, agent-addressable customer base is
straightforward to build on top of this kind of infrastructure: **the closest live precedent has had
12 years and chose not to build that front door.** Whether that's because the market wasn't there,
because sales-led enterprise deals are simply more profitable per account, or because the technical
cost of safe self-serve access (see CONCEPT.md §6, trust/calibration risk) was judged too high, is
not resolved by this pass and is a live strategic question, not a settled one.

---

## 2. CMU Cloud Lab

**Headline: CMU Cloud Lab is not a different technology — it is ECL's own platform, installed in a
CMU-owned building. It is nonetheless the single best real answer this pass found to "where could an
outsider get hands-on access," with a reported (not primary-confirmed) non-CMU academic price around
$12,000/month — well under typical ECL enterprise pricing.**

### 2.1 Identity and 2026 status

Announced 2021-08-30 as a CMU–ECL partnership to build "the world's first university cloud lab."
**[confirmed]** (https://www.cmu.edu/news/stories/archives/2021/august/first-academic-cloud-lab.html,
accessed 2026-09-10). Housed in a CMU-owned building on Penn Avenue, Pittsburgh. **[confirmed]**

**Timeline slipped substantially against the original plan** — a concrete, dated data point:
- 2021-08-30 announcement: construction to begin fall 2021, **completion targeted summer 2022**.
  **[confirmed]**
- 2022-08-09 (CMU MCS article): co-founder D.J. Kleinbaum quoted saying **"construction is expected
  to be completed in 2023"** — a one-year slip already visible a year in. That same article confirms
  the summer-2022 undergraduate research project on ECL operations modeling was done using **ECL's
  original South San Francisco facility**, not the (still unbuilt) CMU building. **[confirmed]**
  (https://www.cmu.edu/mcs/news-events/2022/0809_emerald-cloud-lab-optimization.html)
- 2023-11-20 (CMU News, "Experts in Automated Science Convene at Carnegie Mellon University"):
  describes the lab as **"soon to open"** — i.e., still not open, almost 18 months past the original
  target. **[confirmed, direct fetch, 2026-09-10]** (https://www.cmu.edu/news/stories/archives/2023/november/experts-in-automated-science-convene-at-carnegie-mellon-university)
- 2024-02-19 (**The Tartan**, CMU's independent student newspaper — not a CMU/ECL marketing channel):
  states the lab was "one month away from becoming the nation's first remote academic laboratory,"
  would open first to CMU PIs/faculty, then **"open for external use in late March or early April"**
  — this independently dates and resolves the year-ambiguity flagged in a prior pass of this file
  (the "late March or early April" figure recurs in secondary summaries without a stated year; this
  primary-ish, dated student-press source fixes it as **2024**. **[reported, but from a dated,
  independent, non-marketing source — upgraded confidence vs. prior pass]**
  (https://the-tartan.org/2024/02/19/cmu-cloud-lab-to-bring-remote-science-into-mainstream/,
  accessed 2026-09-10). The same article names three CMU faculty already planning to use it: Subha
  Das, Oles Isayev, John Kangas.
- A separate secondary summary (technical.ly, not independently re-fetched this pass — the direct
  fetch was blocked, see §7) instead describes a **"soft opening" in early July 2024** for
  CMU-affiliated users. **This does not cleanly reconcile with The Tartan's February 2024 account**
  (CMU-internal access "one month away" as of Feb 2024 would suggest March, not July) — **recorded
  as an open, unreconciled discrepancy between two secondary sources rather than picked one way**;
  possible explanations (untested) include "soft opening" vs. "full/official opening" being two
  distinct dated events, or one source being imprecise. **[reported, conflicting]**
- Independent corroboration that *something* was live online by late 2024: a dedicated site,
  **cloudlab.cmu.edu**, returns a confirmed Wayback Machine snapshot (HTTP 200) dated
  **2024-09-20**. **[confirmed via archive.org availability API, 2026-09-10]** As of this pass
  (2026-09-10), that same domain **fails to resolve at all** (DNS lookup error) — recorded as a
  "not found," not asserted as evidence the lab itself has closed (the CMU Cloud Lab's presence is
  otherwise well-attested via the cmu.edu-hosted MSAS pages and the `cloudlab-cmu` GitHub org, §2.4,
  §2.7 — only the standalone marketing domain appears gone). **[confirmed absence of DNS resolution,
  2026-09-10; cause not determined]**

### 2.2 Thesis and pivots (dated)

No pivot. Same as announced in 2021: give CMU researchers/students (and eventually broader
audiences) programmatic access to a real automated lab. CMU built an entire graduate program around
it — an **M.S. in Automated Science: Biological Experimentation**, housed in the Ray and Stephanie
Lane Computational Biology Department — which is a real institutional commitment beyond just building
access. **[confirmed, program exists per cmu.edu/cbd/msas URL structure found this pass; program
content/enrollment not independently reviewed]**

### 2.3 What is sold, and the exact purchase path (student vs. outside party)

Reported tiered monthly pricing (found via a web-search synthesis, **not verified against a primary
CMU or ECL page — treat as [reported], moderate-to-low confidence, worth re-verifying before citing
externally**):
- CMU-affiliated users: **~$8,000–9,000/month**
- Non-CMU academic researchers: **~$12,000/month**
- Industry clients: **~$20,000/month**

**This pass re-ran an independent search specifically hunting for a firmer, primary source for these
numbers and did not find one** — the same three figures recur across secondary aggregation, but the
apparent trail leads back to the same underlying reporting each time rather than to a CMU/ECL price
sheet. One promising-looking lead — "Coming Soon: The First University-Based Cloud Lab," a short
piece in the peer-reviewed journal *Engineering* (Elsevier/Chinese Academy of Engineering,
DOI via sciencedirect.com/science/article/pii/S2095809922007615) — could not be accessed this pass:
the ScienceDirect mirror returned HTTP 403, and the publisher's own mirror
(engineering.org.cn/engi/EN/10.1016/j.eng.2022.11.003) failed to return any content. **[not found —
routes tried: sciencedirect.com (403), engineering.org.cn (empty response); worth a dedicated
retrieval attempt via an institutional-access or browser tool in a follow-up pass, since a
peer-reviewed venue naming a specific price would be the strongest possible source for this
figure]**. Net: **the $8–9K/$12K/$20K figures should still be treated as [reported] only, not
upgraded to [confirmed], despite two independent search passes now landing on the same numbers.**

A US National Science Foundation grant reportedly subsidizes access for specific programs, including
high-school-student access. **[reported]**

Access mechanics: CMU-affiliated students/faculty/collaborators go through required training, then
get access; outside researchers "around the country, and most anyone with an internet connection,"
can reportedly access on a subscription basis. **[reported]** The original 2021 announcement framed
this as a phased rollout — CMU-exclusive at first, later extended to high school students,
researchers at smaller universities, and local biotech startups. **[confirmed for the stated intent;
reported for whether the phase-in has actually reached all these groups by 2026]**

**This is the best concrete "cost to an outsider" figure found in this entire research pass** — real
money, real monthly number, meaningfully below ECL's own enterprise-tier pricing reported in
W1-graveyard.md ($24K+/month) — consistent with CMU/NSF subsidy absorbing part of the true cost.

### 2.4 The API question

For *physical wet-lab* experiment submission: not separately resolved from ECL's own answer (§1.5).
CMU Cloud Lab runs on ECL's own platform (SLL + Constellation + Command Center, see §1.4–§1.5), so
whatever the CMU-specific access credential/account mechanism is, the technical submission layer is
almost certainly the same SLL/Command Center stack, just provisioned under a CMU-brokered account
rather than a direct ECL sales relationship. **[inferred]** The Tartan (§2.1) describes the
researcher experience as queuing "experiments from my computer even at home" via an "online
interface" — consistent with, but not proof of, the Command Center client rather than a bare REST
API.

**New this pass: a genuine, named, auth-gated REST API does exist in the CMU/ECL ecosystem — but for
computation, not physical lab work.** A CMU-affiliated GitHub organization, **github.com/cloudlab-cmu**,
hosts (among other repos) **`cloudcompchem`**, whose own README states its goal is "to provide a set
of code for creating computational chemistry tools to be run on the cloud at ECL in collaboration
with CMU," implemented as a Flask webserver with a primary `/energy` endpoint that runs DFT
(density-functional-theory) single-point-energy calculations and returns `401 Unauthorized` for a
missing/invalid auth token. **[confirmed, direct GitHub fetch of repo and README, 2026-09-10]** This
is a **computational**, not physical, endpoint — it calculates molecular energies, it does not drive
lab hardware — so it does not resolve this file's central physical-experiment question, but it is
concrete evidence that the CMU/ECL collaboration has built and operated at least one real,
token-authenticated HTTP API for programmatic use, which is more technical infrastructure of this
specific kind than was found for ECL, Strateos, or Arctoris directly. The repo is **archived**, last
pushed **2025-03-14** — no longer under active development as of this pass. The same GitHub org's
other public repo, **`Public-Protocols`**, states in its own description that "CMU researchers have
conducted research using ECL facilities" and that the Academic Cloud Lab has "already been used to
teach courses for both undergraduate and graduate students" — corroborating, from a CMU-side primary
source, the pre-building-opening research/teaching usage already inferred in §2.1/§2.7 from
timeline evidence alone. That repo's contents (Liquid Transfers, Mass Spectrometry, Organic
Synthesis, Training Materials) are real protocol/teaching code, last pushed 2023-01-10. **[confirmed,
direct GitHub fetch, 2026-09-10]**

### 2.5 Funding and distress signals

No distress signals found — this is a university capital project (part of a stated **$250 million**
broader CMU science-facilities investment context) plus an NSF grant for subsidized access, not a
VC-backed startup with a burn-rate risk profile. **[confirmed for the $250M figure, cmu.edu 2021
release]** ECL's own stated investment framing: "$100 million in software development over 10 years"
(i.e., sunk platform-development cost being cited as the value ECL brings, not new cash into CMU) plus
a **$40 million** construction cost for the building itself. **[confirmed]**

### 2.6 Physical footprint

CMU-owned building, Penn Avenue, Pittsburgh, Pennsylvania. **[confirmed]**

### 2.7 Publications that have come out of it

The single most relevant publication to this repo's whole thesis found in this entire research pass:

**Coscientist** (Gabe Gomes, PI, CMU Department of Chemistry, with PhD students Daniil Boiko and
Robert MacKnight) — an LLM-driven agent (built on GPT-4, with Claude also used) that autonomously
designs, plans, and executes chemistry experiments using tools including internet/documentation
search, code execution, and **experimental automation via a cloud lab**. Published in *Nature* as
"Autonomous chemical research with large language models," online 2023-12-20 (an earlier preprint
version, "Emergent autonomous scientific research capabilities of large language models," is on
arXiv, submitted April 2023: arxiv.org/abs/2304.05332). **[confirmed — Nature DOI
10.1038/s41586-023-06792-0, CMU press release dated 2023-12-20, PubMed 38123806]**

**Directly relevant nuance, worth being precise about:** the CMU researchers "partnered with Ben
Kline from Emerald Cloud Lab" — a **named ECL staff member** — to get Coscientist executing on real
ECL hardware. **[confirmed, named in CMU's own press release]** Given the Nature paper's December
2023 publication date is **before** the CMU building's reported mid-2024 opening, **Coscientist's
experiments almost certainly ran on ECL's original (South San Francisco-era) facility, not the
CMU-Pittsburgh building** — the same pattern as the 2022 undergraduate project in §2.1. **[inferred
from the timeline; not explicitly stated in the sources fetched this pass]** This matters because it
means the CMU Cloud Lab *building* itself does not yet have a clearly-documented flagship publication
of its own reached this pass — the flagship AI-agent result came from the CMU **people** (a CMU PI)
using ECL's **pre-existing** infrastructure with ECL's direct cooperation, which is a different (and
arguably more important) thing than "the CMU building produced this."

Read against this repo's central question: **Coscientist is the closest thing found in this entire
pass to a working demonstration of "an AI agent submits work to a cloud lab and gets a real physical
result back."** But it required a named human ECL staff member's direct involvement to make happen —
it was a bespoke research collaboration, not a standing self-serve capability available to any agent
on demand. That gap — bespoke-demo vs. standing-API — is precisely the gap this repo would need to
close.

**A dedicated search this pass for other publications produced from CMU Cloud Lab usage found none
beyond Coscientist.** **[not found — search tried: combinations of "Carnegie Mellon," "Cloud Lab,"
paper-acknowledgment language; results returned only Coscientist coverage and general CMU-Cloud-Lab
announcement/press pieces, no second research paper]** The clearest corroborating evidence that real
(non-flagship, non-press-covered) research and teaching happened is indirect rather than a citable
paper: the CMU-side GitHub org's `Public-Protocols` repo (§2.4) states plainly that "CMU researchers
have conducted research using ECL facilities" and that the lab has been used to teach both
undergraduate and graduate courses — real usage, but not evidenced here by any specific, citable,
second publication. For a facility whose whole premise is lowering the cost of running real
experiments, and which per §2.3 has now been operating in some form for two-plus years, **a
publication count of "one, and it needed a named vendor employee's help" is itself a data point**
worth weighing against the optimistic framing in CMU's own press material.

### 2.8 Named customers/users (dated)

CMU itself (2021 institutional partnership). Individually named researcher: Gabe Gomes (Coscientist,
2023). No additional named non-CMU external user of the CMU building specifically was found this
pass — a real gap, though the building itself is only ~2 years old as of 2026 if the mid-2024 opening
report is accurate.

### 2.9 Post-mortem read (demand / capital / technology)

CMU Cloud Lab is real, operating, and — per the task's framing — probably the single most promising
"can an outsider get in" answer among everything researched this pass, at a meaningfully lower price
than ECL's own commercial tiers. But three qualifications matter for this repo's thesis: **(1)** it
is not independent prior art — it's ECL's stack wearing a university's building, so it doesn't
diversify the "who else knows how to build this" question; **(2)** even with $40M+ of dedicated
capital, an experienced vendor, and a named, motivated institutional partner, the project still slid
roughly two years past its original public timeline — concrete evidence that **the overhead this repo
wants to delete (CONCEPT.md §4, Claim 3) is stubborn even under close to ideal conditions**; **(3)**
the most exciting AI-agent-driven result associated with the CMU ecosystem (Coscientist) needed a
named ECL human in the loop to broker real-hardware execution — reinforcing §1.5's finding that the
technical capability for agent-driven submission may already basically exist, while the
business/access layer remains the actual gate.

---

## 3. Strateos (formerly Transcriptic)

**Headline: still exists and still has a live website in September 2026, but smaller (~27
employees reported), with an unresolved public contradiction over whether it was acquired by
Multiply Labs in 2023, and — the biggest new finding of this pass — its flagship named customer
relationship (Eli Lilly's "Life Sciences Studio") ended in September 2024, with the physical
automation platform sold to and relocated to Arctoris (§4). Autoprotocol, the open protocol
language that would have been the technical answer to this repo's API question, is unmaintained:
its own documentation domain has an expired TLS certificate. The Developer Portal (§3.4–3.5) is now
resolved: its own developer library states in plain English that experiment submission is
sales-gated, not self-serve — the most direct, explicit confirmation of the sales-gate finding
found anywhere in this file, for any company.**

### 3.1 Identity and 2026 status — does it still exist at all?

Yes, still exists as of 2026-09-10: live website, active product marketing copy. **[confirmed,
direct fetch]** Per Strateos's own About page: company "established in 2012" (the Transcriptic
predecessor), describing itself as "the world's first automated R&D robotic cloud lab and private
lab control software platform." **[confirmed]** (https://strateos.com/about/, accessed 2026-09-10)

Third-party aggregator data (Tracxn, via search snippet, **[unverified]**): status "Active" as of
2026-07-13, ~27 employees as of 2026-04-30, ~$98.1M raised across 6 funding rounds — reconcilable
with W1-graveyard.md's cited $56.1M Series B as one round within that cumulative total.

**Unresolved ownership question:** multiple secondary aggregators (via search synthesis, echoing a
Tracxn/Multiply Labs profile) state **Strateos was acquired by Multiply Labs in 2023**. This pass
directly checked both companies' current, live websites for corroboration and found none:
- Strateos's own About page (fetched directly, 2026-09-10) describes itself in terms consistent with
  an independent company — "its own leadership team" — and does not mention Multiply Labs anywhere.
  **[confirmed absence]**
- Multiply Labs' own homepage (fetched directly, 2026-09-10) does not mention Strateos anywhere —
  not as an acquisition, subsidiary, or partner. **[confirmed absence]**

Net: the "acquired by Multiply Labs" claim is repeated by aggregators but **not corroborated by
either company's current public-facing site**. This could mean the deal fell through, was a
minority/asset-level transaction mischaracterized by aggregators as a full acquisition, was later
unwound, or is simply not marketed by either party — this pass cannot resolve which. **Flagged as an
open contradiction, not adjudicated.**

### 3.2 Thesis and pivots (dated)

Carried forward from W1-graveyard.md, not contradicted, and confirmed still structurally in effect
as of 2026: the **April 2023** public pivot ("Strateos Announces Strategic Shift to Focus on
Customer Demand for On-Site Cloud Labs," BusinessWire, 2023-04-18 — W1's citation, not re-fetched
this pass) is still visibly the organizing structure of the current site. Three product lines, as
marketed on the live 2026 homepage: **[confirmed, direct fetch]**
- **Control Our Lab** — remote access to Strateos's own facilities (the original shared-cloud-lab
  model; still exists, but is now one of three offerings rather than the whole business)
- **Control Your Lab** — software + design-build services so a customer runs automation on *their
  own* premises
- **Build Your Lab** — custom facility design/construction

This is now a multi-year-stable structure (2023→2026), not a one-off announcement — supporting a
firmer version of W1's read: the shared-queue model specifically has been permanently
de-emphasized, not just relabeled for a press cycle.

### 3.3 Autoprotocol legacy — is anything still live?

**Technically present, but unmaintained — a concrete distress signal, not just "old."**

- **autoprotocol.org has an expired TLS certificate** as of 2026-09-10 — the fetch failed with
  "certificate has expired." **[confirmed, direct fetch attempt]** A protocol-specification
  standard's own reference site being unreachable over HTTPS due to basic certificate neglect is
  about as concrete a "nobody is maintaining this" signal as exists.
- GitHub org **github.com/autoprotocol**: main repo `autoprotocol-python` (125 stars) last updated
  **2023-08-20**; `ascs` last updated 2021-05-19; `autoprotocol-utilities` last updated 2017-05-31;
  `autoprotocol-js` last updated 2016-06-27. **[confirmed, direct GitHub fetch, 2026-09-10]**

Read: Autoprotocol is not deleted and its code is still publicly reachable, but by any reasonable
definition it is a dead standard as of 2026 — no commits on the primary repo in over two years, and
the project can't keep its own certificate current. This is the clearest single data point in this
whole file that the *specific* technical vision of "an open, shared protocol language for
programmatically submitting lab work" — the closest historical precedent to what this repo would
need at the protocol layer — was tried, by a real company, with real adoption (125 GitHub stars is
non-trivial for a lab-automation DSL), and was not sustained.

### 3.4 What is sold, and the exact purchase path

No pricing published on the current site for any of the three product lines. **[confirmed]** Access
to "Control Our Lab" for an existing account goes through a login portal at **secure.strateos.com**;
new prospects are directed to "request a demo" via a contact form. **[confirmed, homepage fetch]**
No self-serve sign-up or credit-card flow was found — same sales-gated shape as ECL (§1.3).

Several specific pages could not be reached this pass and are recorded as **not found, routes
tried**: `/control-our-lab/` (404), `/products/` (404), `/press/` (500),
`/newsroom/` (loaded, but showed only one stale item, an April 2022 BusinessWire announcement about a
"Rapid Idea-to-Data Solution for Small Molecule Discovery" — nothing 2023–2026), `/leadership/`
(500).

**Developer Portal — resolved this pass.** The homepage footer (Resources section) links "Developer
Portal" to **https://developers.strateos.com/docs**. **[confirmed, direct fetch of strateos.com
footer nav, 2026-09-10]** The live domain itself is unreachable: both `https://developers.strateos.com/docs`
and the bare `https://developers.strateos.com/` fail with a TLS handshake error
(`error:1000009a:SSL routines:OPENSSL_internal:HANDSHAKE_FAILURE_ON_CLIENT_HELLO`) on direct fetch,
tried over both HTTPS and HTTP. **[confirmed, direct fetch attempts, 2026-09-10]** This is a
different failure mode than autoprotocol.org's expired certificate (§3.3) but the same family of
signal — a Strateos-owned developer-facing subdomain that no longer terminates TLS correctly. The
Wayback Machine's availability API confirms the page was live (HTTP 200) as recently as
**2023-12-09** (`http://web.archive.org/web/20231209040336/https://developers.strateos.com/docs`)
**[confirmed via archive.org availability API, 2026-09-10]**, but the archived page content itself
could not be retrieved this pass — the fetch tool available in this environment refused to load
web.archive.org directly (tool-level restriction, not a content-level 404). **Recorded as not
found — route tried: archive.org availability API (succeeded, confirms snapshot exists), direct
web.archive.org page fetch (blocked by tool).**

**However, the substance behind the portal was recovered via an independent route**, and it directly
answers §3.5. The Developer Portal's own README-linked material points to two things: the CLI docs
at `developers.strateos.com/docs/getting-started-with-the-cli`, and the open-source Python client
library at **github.com/strateos/transcriptic** ("Transcriptic Python Library" / TxPy), which is
still on GitHub and unaffected by Strateos's own domain/cert problems. **[confirmed, direct fetch]**
Repo stats: created 2015-10-23, 49 stars, 13 forks, 4 open issues, **not archived**, last commit
(`pushed_at`) **2024-01-05**. **[confirmed via GitHub API, 2026-09-10]** The README's own
"Permissions" section states, verbatim:

> "Note that direct analysis and submission of Autoprotocol is currently restricted. Please contact
> sales@strateos.com if you would like to do so."

**[confirmed, verbatim quote, fetched directly from the repo README via GitHub API, 2026-09-10]**
The independently-hosted docs mirror at **transcriptic.readthedocs.io** (not a Strateos-owned
domain, and — unlike developers.strateos.com — still live and TLS-healthy) repeats the identical
sentence. **[confirmed, direct fetch, 2026-09-10]**

### 3.5 The API question

**Resolved this pass — a confirmed no, and the most explicit confirmation of the sales-gate pattern
found anywhere in this file.** Strateos's own developer-facing documentation (§3.4) states directly,
in the README of its official Python client library, that "direct analysis and submission of
Autoprotocol is currently restricted" and directs would-be users to email sales@strateos.com.
**[confirmed, verbatim primary-source quote]** There is a real, open-source, installable technical
client (`pip install transcriptic`, CLI + Python + Jupyter interfaces) — so the *tooling* to submit
Autoprotocol programmatically exists and is publicly downloadable — but the *account/execution* layer
is explicitly, deliberately sales-gated, exactly like ECL (§1.5) and Arctoris (§4.4)'s "Contact us."
This closes the loop on the whole file's running question for Strateos specifically: **even the one
company whose legacy is an open protocol language, with a public GitHub client library, a PyPI
package, and a ReadTheDocs manual, still requires a human sales conversation before an external
account can execute a single physical experiment.** The technical layer was solved industry-wide over
a decade ago (this library dates to 2015); the business/access layer was not, and this pass found no
evidence it has been solved since. **[confirmed]**

### 3.6 Funding and distress signals

~$98.1M total raised across 6 rounds, ~27 employees, per Tracxn (**[unverified aggregator]**,
accessed via search snippet 2026-09-10). The unresolved Multiply Labs ownership question (§3.1) is
itself a distress-adjacent signal — whatever happened in 2023/2024, neither party currently
publicizes it.

**The largest new finding of this pass, and it is a distress signal specifically for Strateos:** the
company's most publicized named customer relationship — Eli Lilly's "Life Sciences Studio," the
flagship proof point cited in W1-graveyard.md as evidence the model could land a top-10 pharma
customer — **ended**. On **2024-09-12**, Arctoris announced it had acquired the majority of Eli
Lilly's Life Sciences Studio laboratory and was relocating the automation platform from San Diego to
Arctoris's Oxford, UK headquarters. **[confirmed — corroborated by at least 8 independent secondary
outlets found via one search: FierceBiotech, MarketScreener, LabBulletin, Pharmiweb,
BioPharmaTrend, PharmaIndustryReview, LabCritics, Synapse/Patsnap — high cross-source agreement,
though none of these is Strateos's, Lilly's, or Arctoris's own press release, so tagged [reported]
rather than [confirmed] pending a primary-source check]**. Background confirmed across the same
source cluster: the 11,500-sq-ft Science Studio was originally built as part of a **$90 million**
Lilly investment announced in **2017** to expand Lilly's San Diego research footprint; Strateos ran
it under the cloud-software arrangement W1-graveyard.md documents from the 2020 Lilly/Strateos
launch press release.

This is a direct, dated update to W1-graveyard.md, which characterized the Lilly/Strateos
relationship without visibility into its 2024 end — see §6.

### 3.7 Physical footprint

Current labs per Strateos's own About page: **San Diego, CA** and **Menlo Park, CA**. **[confirmed]**
Given §3.6, the San Diego footprint as of 2026 is presumably smaller than during the Lilly era, since
Lilly sold "the majority" of the Science Studio equipment to Arctoris in Sept 2024 — whether Strateos
retained a separate San Diego facility/lease independent of that specific building, or the "San
Diego" listed on the current About page is a reduced remnant, **was not resolved this pass**. Flag as
a gap.

### 3.8 Named customers (dated)

- **Eli Lilly**, 2020–2024 — the "Life Sciences Studio" partnership, now ended (§3.6). This
  materially changes how this name should be read compared to W1-graveyard.md: it is a *former*
  named customer, not an ongoing one, as of this pass's dated finding.
- No 2025/2026-dated named customer was found this pass.

### 3.9 Post-mortem read (demand / capital / technology)

This pass **sharpens W1-graveyard.md's read rather than overturning it**: Strateos remains the
cleanest demand-shaped case in the whole graveyard set, and the newly-found Lilly departure adds a
second, independent demand signal in the same direction as the 2023 strategic-pivot announcement —
**the single most prominent customer of the exact "shared, centralized, remote-controlled cloud lab"
model left it**, with the physical hardware moving to a competitor's site rather than staying in a
shared-queue arrangement. Combined with Autoprotocol's unmaintained state (§3.3), the specific
technical vision this repo is closest to — an open protocol for programmatic, queue-based lab
submission — is the part of Strateos's legacy that shows the clearest signs of having been
abandoned, even though the company as a whole persists in a smaller, on-site-automation-focused
form.

---

## 4. Arctoris

**Headline: the only one of the four target companies visibly expanding rather than just persisting
or contracting. In September 2024, Arctoris acquired the majority of Eli Lilly's former
Strateos-run "Life Sciences Studio" and relocated it from San Diego to Oxford, reportedly doubling
its lab capacity. Arctoris is also the only one of the four whose own marketing copy uses the word
"API" — though for data delivery, not confirmed for job submission.**

### 4.1 Identity and 2026 status

Describes itself as a "Partnership Research Organisation" providing automated wet-lab biology R&D
and data-generation services for biotech/techbio/pharma, built on a platform called **Ulysses®**.
**[confirmed, homepage fetch]** HQ: 120E Olympic Avenue, Abingdon, OX14 4SA, United Kingdom (Oxford
area). **[confirmed]** Founded 2016 as an Oxford spinout (carried from W1-graveyard.md, not
re-verified this pass). Site shows "©2026" copyright, active hiring/careers page, and a Cyber
Essentials certification badge (UK government-backed cybersecurity certification — plausibly
relevant to handling sensitive pharma data). **[confirmed]**

### 4.2 Thesis and pivots (dated)

No pivot found — same "automated, robotic drug-discovery/data-generation as a service" positioning
since founding, but with a clearly expanding scope. Current capabilities span biochemistry &
enzymology, biophysics, cell biology, structural biology (X-ray crystallography), protein science,
biologics (stated throughput: "up to 1,000 de novo proteins... generated and characterized each
month"), and strategic consulting, organized around Design-Make-Test-Analyze (DMTA) cycles.
**[confirmed, capabilities page fetch]** The dataset-generation-for-AI/ML line flagged in
W1-graveyard.md as "an interesting adjacent revenue line" is confirmed and now prominent in current
marketing: "AI/ML-ready structured datasets," full audit trails and sample tracking, and an explicit
customer-data-ownership promise — **"You own the resulting dataset outright."** **[confirmed]**

### 4.3 What is sold, and the exact purchase path

No public pricing found anywhere on the site. **[confirmed absence]** Engagement is "Contact us"
only — same sales-gated shape as ECL and Strateos. **[confirmed]**

### 4.4 The API question

**Arctoris is the only one of the four target companies whose own current marketing copy uses the
word "API."** The capabilities page states: **"Secure APIs and flexible data schemas"** for
integration with client systems. **[confirmed, direct fetch]** Important scope caveat: the language
found is in the context of **data delivery/integration** (getting results into a client's own
systems), not explicitly confirmed as covering **experiment submission** (requesting new physical
work).

**Narrowed this pass, though not fully closed.** The exact sentence sits inside the page's "Data
Science & Informatics" section, reading in full: **"Secure APIs and flexible data schemas ensure
frictionless integration with your informatics stack."** **[confirmed, direct fetch, 2026-09-10]**
Its placement — grouped with "data schemas" and "informatics stack integration," not with the DMTA/
experiment-execution capabilities described elsewhere on the same page — makes the **data-delivery-
only reading the more likely one**, though this is still a placement inference, not a direct
statement that the API cannot accept new experiment requests. No separate developer portal, API
reference, or docs subdomain was found for Arctoris (the news/capabilities pages reached this pass
carry no such link) — a contrast with Strateos, which at least has a named (if currently
TLS-broken) Developer Portal (§3.4). Either way, the initial engagement still requires "Contact us"
— there is no visible self-serve account creation, so even a submission-capable API would sit behind
the same sales gate as everything else in this file.

### 4.5 Funding and distress signals

**Funding figures for Arctoris are the most inconsistent of any company in this file** — worth
reporting as a finding in itself:

| Source | Figure |
|---|---|
| W1-graveyard.md (BioSpace/Crunchbase) | ~$16.4M total, 14 investors |
| PitchBook (via search snippet) | "$16.4M" (agrees with above) |
| Tracxn (via search snippet) | "$3.93M over 2 rounds from 9 investors" |
| LeadIQ (via search snippet, as of June 2026) | "$8M over 3 rounds" |

No two lower-tier aggregators agree with each other on either total or round/investor count, and
none of the higher figures were traced to a primary source this pass. **[unverified across the
board]**

**No distress signals found — if anything, the opposite.** Arctoris is hiring, holds a live
cybersecurity certification, and made a major capacity-expanding acquisition in September 2024 (see
§4.1, §4.6, and cross-reference §3.6). This is the only company of the four researched in depth this
pass showing net outward expansion in 2024–2026 rather than contraction or steady-state persistence.

### 4.6 Physical footprint

Oxford/Abingdon, UK headquarters. As of **2024-09-12**, Arctoris acquired the majority of Eli
Lilly's "Life Sciences Studio" automation platform (originally an 11,500-sq-ft facility built as
part of a $90M Lilly investment announced in 2017, most recently operated by Strateos — see §3.6)
and relocated the equipment from San Diego, California to Arctoris's Oxford site — reportedly
**doubling Arctoris's laboratory capacity** and establishing "one of the world's largest robotic
drug discovery platforms." **[reported — corroborated across ~8 independent secondary outlets
(FierceBiotech, MarketScreener, LabBulletin, Pharmiweb, BioPharmaTrend, PharmaIndustryReview,
LabCritics, Synapse/Patsnap) found via a single search this pass; no primary Arctoris/Lilly press
release directly fetched, so not upgraded to [confirmed]]** This is equipment relocation, not a new
Arctoris US facility — the footprint consolidates into Oxford rather than becoming multi-site.

### 4.7 Named customers (dated)

Found on Arctoris's own "News and Articles" listing. On a re-fetch this pass, most individual
article titles still rendered with **no on-page publication date**, but approximate dating was
recoverable from URL-slug patterns for three of them — flagged explicitly as a weaker signal than a
displayed date, since slug-based dating can be wrong (e.g. if a page was later edited or the slug
reflects a category rather than a publish date): **[reported, undated on-page; approximate dates
inferred from URL structure, 2026-09-10]**
- **IBM Research** — "Toward Fully Autonomous Closed-Loop Molecular Discovery: Collaboration with
  IBM Research" — URL pattern suggests **~March 2026**.
- **University of Cambridge** — "Advancing AI-Driven Drug Discovery Through Collaboration with the
  University of Cambridge" — URL pattern suggests **~March 2026**. This article also names a
  previously-unrecorded second partner in the same collaboration: **King's College London**
  ("researchers at the University of Cambridge and King's College London").
- **310.ai** — "310.ai and Arctoris Partner to Pioneer AI-Designed Proteins for Cardiac Therapy" —
  URL pattern suggests **~March 2026**.
- **Insilico Medicine** — COVID-19 drug discovery technology partnership (subject matter suggests
  ~2020–2021) — did not reappear on the re-fetched listing this pass; remains undated.
- **Molecule** — software collaboration for lab automation — did not reappear on the re-fetched
  listing this pass; remains undated.

All three ~March-2026 items cluster tightly together, which cuts two ways worth flagging honestly:
either Arctoris had a real burst of partnership announcements around that time (plausible, given
§4.1's other 2026-dated activity), or the URL-slug dating method itself is systematically wrong in a
way that would produce exactly this kind of false clustering. **Not resolved either way this pass.**

Plus the dated **Eli Lilly** transaction (2024-09-12, §4.6) — technically an acquisition
counterparty/seller relationship rather than a standard services customer, but a named, dated,
high-profile pharma relationship regardless.

### 4.8 Post-mortem read (demand / capital / technology)

W1-graveyard.md read Arctoris as "the closest thing to a surviving ECL/Strateos-shaped business...
its persistence at small scale is more evidence for thin real demand, not zero demand" — accurate as
far as it went, but written without visibility into the September 2024 Lilly transaction. **This
pass's update: Arctoris in 2026 looks less like "persisting at small scale" and more like "actively
consolidating capacity that a struggling peer let go of."** That reframe matters for the
demand-vs-capital-vs-technology question this whole file is organized around, and it cuts both ways:
- **Read A (demand-positive):** a real operator judged the former Lilly automation platform valuable
  enough to acquire, relocate, and double down on — evidence someone still believes in owned,
  automated wet-lab capacity as a business.
- **Read B (demand-neutral/negative):** this could equally be **consolidation of a shrinking pool of
  assets** — one surviving player picking up hardware that its own most prominent pharma customer
  and the operator running it (Strateos) could no longer make work together, at what was likely a
  distressed price. That is not the same thing as new net demand entering the market; it could be the
  opposite — fewer, larger players holding roughly the same (or a shrinking) amount of real pharma
  demand.

This pass cannot adjudicate between Read A and Read B from public information alone — it is exactly
the kind of ambiguity this repo's own research plan should carry forward rather than resolve
prematurely in either direction.

---

## 5. Other still-operating remote/cloud labs

Not an exhaustive market map — a targeted check of specific named candidates, prioritized toward
"could this plausibly compete with or inform this repo's model." Results below; several candidates
were not reached and are recorded as not-found rather than silently dropped.

### 5.1 Culture Biosciences (US) — the healthiest-looking "other" found this pass

Cloud-connected bioreactor/fermentation platform: proprietary **Stratyx** bioreactors (250 mL and 5 L
sizes) plus **Console** software for remote design/monitoring/analysis of cell-culture experiments,
applied to synthetic biology, protein therapeutics, and viral vectors. **[confirmed, direct fetch]**
Positions itself explicitly against the CRO framing: "feels like an extension of our own
fermentation lab, not like a CRO." Named customer: **Modern Meadow** (testimonial, undated).
Sales-gated (demo/contact only, no visible self-serve or pricing), but shows clear 2026-dated
activity (blog/resources dated August 2026). **[confirmed]** This is a **narrower, vertical-specific**
cloud lab (fermentation/bioprocess only, not general chemistry/biology like ECL), and on the evidence
reached this pass looks like the most straightforwardly healthy business in this entire file —
worth a closer look in a dedicated pass if the repo's domain search (W4-W5-domain-hardware.md)
touches bioprocess/fermentation.

### 5.2 Science Exchange (US) — marketplace, not owned-facility; different category, same customer

Not a cloud lab itself — a **B2B procurement/marketplace platform** connecting customers to "3,800+
R&D suppliers," i.e., it brokers access to other people's labs (including, plausibly, some of the
companies in this file) rather than owning atoms. **[confirmed, direct fetch]** Relevant to this
repo anyway because its access model is the most "self-serve-first" found in this entire research
pass: it advertises a self-serve "R&D Marketplace," alongside a sales-gated onboarding path *and*
explicit API/integration language ("Connect Science Exchange to your existing ERP, P2P, and identity
systems"). Named customers: **Amgen, Merck, Gilead, Incyte** (per site, undated). Actively hiring,
2026-dated content. **[confirmed]** Strategically this is closer to a competitor for the *demand
aggregation / marketplace* layer than for the *owned substrate* layer — worth flagging for
RESEARCH-PLAN.md's AWS-bet-vs-vertical-integration question (CONCEPT.md §7): Science Exchange is
existing proof that a software-only, non-owning marketplace layer over lab capacity is a viable,
funded, multi-year business, independent of whether any single owned cloud lab succeeds.

### 5.3 Synthace (UK) — alive, but confirms a pattern: NOT an owned cloud lab

Still operating in 2026 (site shows an ELRIG Drug Discovery conference listing for October 2026).
**[confirmed]** Explicitly a **software + embedded-specialist-services** company — automated
multivariate experiment design/execution software plus on-site support, deployed onto a *client's
own* lab equipment, not an owned facility customers send work to. Named customers (testimonials):
**AstraZeneca, Oxford Biomedica, Ipsen**. **[confirmed]** Sales-gated ("request a demo," pitch is
"start with a few starter projects"). This confirms the same pattern seen with Strateos's post-2023
"Control Your Lab" line and with Automata (§5.4): **a whole category of survivors chose "sell the
software/automation to labs that already exist" over "own a shared facility"** — the inverse of this
repo's current bet. Worth treating as a cluster, not an outlier.

### 5.4 Automata (UK) — same pattern as Synthace, hardware + software this time

Sells **LINQ**: a configurable robotic lab-automation bench (LINQ Bench, "800,000+ customizable
configurations") plus workflow-orchestration software (LINQ Cloud/Canvas) with a Python SDK and
"AI integration via MCP connectivity." **[confirmed, direct fetch]** Offers "remote access" to a
workcell — but that means remote access to hardware *the customer bought and owns/hosts*, not a
shared multi-tenant facility. Named partners/collaborators: **Francis Crick Institute, Royal Marsden
NHS Trust, Bit.bio, CellVoyant**. Sales-gated ("book a meeting," no public pricing). **[confirmed]**
Same category as Synthace: sell the automation stack, not shared facility time.

### 5.5 iBioFAB / NSF iBioFoundry (US, university-hosted) — the previously-missed domain, now reached

The prior pass's guessed domains (`ibiofab.illinois.edu`, `ibiofab.igb.illinois.edu`) were simply
wrong; the facility is real, active, and easy to find with an actual search rather than a guess. Two
related but distinct sites exist:

- **biofoundry.web.illinois.edu** — the lab's own page, inside the Carl R. Woese Institute for
  Genomic Biology at University of Illinois Urbana-Champaign, operating since 2014. Describes a
  6-degree-of-freedom robotic arm on a 5-meter track serving 20+ instruments, used for plasmid
  assembly, yeast genome editing, and antimicrobial discovery. **[confirmed, direct fetch]** Hosts
  **PlasmidMaker**, a "TRY NOW"-linked web tool for plasmid design and ordering — the only
  **potentially self-serve, non-sales-gated** tool of any kind found anywhere across this entire
  research pass, though its scope is narrow (DNA/plasmid ordering, a well-precedented e-commerce-like
  category akin to Twist Bioscience/IDT, not general experiment submission) and it was not actually
  tried/completed this pass to confirm it works without a sales conversation. **[reported, not
  transacted]**
- **ibiofoundry.illinois.edu** — a separate, NSF-funded ("NSF Cooperative Agreement DBI-2400058")
  **user facility**, related to but organizationally distinct from the page above, explicitly framed
  as a "Community access to the state-of-the-art automation" resource. **[confirmed, direct fetch,
  2026-09-10]** This is structurally different from every commercial player in this file: instead of
  a sales funnel, external access runs through a **User Program** — "Apply to access our
  instrumentation, workcells, and AI/ML tools" — plus a "Seed grant program," i.e. a proposal/
  application-reviewed gate rather than a sales-qualification gate. Fee-for-service access exists
  ("available to institutional and external users") but pricing is explicitly **case-by-case**: "We
  work with end users to determine the project scope and associated fees on a case-by-case basis" —
  no public price list, same pattern as every commercial entity in this file, just reached through an
  application instead of a sales call. **[confirmed, direct fetch of ibiofoundry.illinois.edu/sample-service/,
  2026-09-10]**

**The single most thesis-relevant sentence found anywhere in this file's non-US/university search**
appears on this site, under a section literally named **"Cloud Biofoundry,"** quoted verbatim:

> "Cloud Biofoundry: A suite of AI-native tools that broadens biofoundry access through remote
> operation and natural language-based biofoundry programming. **Coming soon.**"

**[confirmed, verbatim, direct fetch, 2026-09-10]** This is an NSF-funded academic biofoundry
explicitly describing — as a forthcoming, not-yet-live feature — natural-language programmatic access
to a real automated lab. It is the closest textual match found in this entire research pass (across
both this file and, by design, without re-litigating academic-sdls.md) to this repo's own framing of
the problem, and it is dated as **not live yet**. No launch date, pricing, or technical detail beyond
that one sentence was found. **Recommended flag for RESEARCH-PLAN.md: this specific "Coming soon"
claim is worth a calendar reminder to re-check**, since a live version would be extremely directly
relevant prior art (or a direct comparable/competitor) for this repo's exact thesis.

### 5.6 XtalPi (China/US) — the largest non-US finding, and the only publicly-traded comparable

**The single biggest gap-filling result of this pass's non-US search.** XtalPi is a large,
AI-plus-robotics drug-discovery company combining "cloud supercomputing-powered in silico tools"
with "clusters of robotic workstations," describing over **300 robotic experimentation workstations**
globally — by its own claim, "the world's largest commercially operational AI-driven experimentation
cluster." **[reported, company's own claim, direct fetch of en.xtalpi.com]** Headquartered in
**Shenzhen**, with a newer, larger automation facility in **Shanghai** (per a PRNewswire release,
not independently re-verified this pass). **[reported]**

**Founding year is inconsistently reported across sources found this pass and is flagged, not
resolved**: one search result states XtalPi "was founded in 2014 on the MIT campus," while a
financial-data source (via search synthesis) states "founded in 2015," headquartered in Shenzhen.
**[reported, conflicting — not adjudicated]**

**This is the only company in this entire file — across both this document and W1-graveyard.md —
that is publicly traded**, which makes its financial facts categorically more trustworthy than every
other funding figure in this file (all of which rely on private-market aggregators). XtalPi Holdings
Limited (formerly QuantumPharm Inc., renamed December 2024) IPO'd on the **Hong Kong Stock Exchange**
on **2024-06-13**, ticker **2228.HK**, raising a reported **$126.7 million**. **[reported, via
FinanceAsia deal-analysis coverage and multiple financial-data aggregators (Investing.com, CNBC,
TradingView, Yahoo Finance) cross-agreeing on ticker/listing date; not independently checked against
HKEX's own filing this pass]** As of **2026-09-05**, the stock traded at **7.33 HKD** per the same
search synthesis — included here as a real, dated, market-set data point rather than a claimed
valuation, though a share price alone (without share count) doesn't establish market cap and none is
asserted here.

**Access model: same sales-gated shape as everything else in this file.** Direct fetch of
en.xtalpi.com found "Get started" and "Contact us" as the primary calls-to-action, no disclosed
pricing, and no API/developer documentation for submitting experiments or requests. **[confirmed,
direct fetch, 2026-09-10]** The site's own language — "led through the drug discovery journey,"
"our team," fully-customizable engagements — reads as **services/CRO-oriented rather than a
self-serve platform**, i.e. closer to Arctoris's PRO (Partnership Research Organisation) framing than
to a shared-queue cloud lab a client operates directly. Named customers: unnamed but quantified —
"hundreds of companies, including 16 of the world's top 20 pharmaceutical companies" **[reported,
company's own claim]** — structurally the same unnamed-scale-claim pattern as ECL's "7 of top 10
pharma" (§1.8).

**Read against this repo's central question:** XtalPi is the clearest evidence found in this pass
that the "owned automation + AI, sold to pharma" category is not a US/UK-only phenomenon, and at a
scale (300+ workstations, public listing, hundreds of customers) larger than any single US/UK player
covered elsewhere in this file. It does not, however, change this file's central finding: **XtalPi's
own marketing shows no self-serve or API-driven path to physical experiment submission either** —
the pattern of "real automation, sales-gated access" recurs a sixth time (ECL, CMU, Strateos,
Arctoris, and now iBioFAB's paid tier and XtalPi), across every geography and institutional type
checked in this entire two-file research effort.

### 5.7 Not reached, or deliberately out of scope — recorded as not-found, not dropped

- **RIKEN** (Japan) — reached the RIKEN Center for Biosystems Dynamics Research lab-listing page,
  which confirms a "Laboratory Robotics Operations Team" (led by Koichi Takahashi) exists inside
  RIKEN BDR, but the page gave no evidence of a public-facing, external-party-addressable cloud-lab
  service comparable to ECL/Strateos/Arctoris. **[not found — internal robotics R&D capability
  confirmed; external-facing service offering not confirmed or denied]**
- **Acceleration Consortium** (Toronto) and other academic self-driving-lab programs (A-Lab,
  national-lab user facilities, NSF ~$380M SDL institutes network) are **explicitly out of scope
  here** — they're covered at proper depth in the companion file `academic-sdls.md` in this same
  directory (as of this pass, still mostly TODO/not-yet-researched itself — see that file directly
  rather than treating its absence here as a negative finding about those programs).
- **Chemify** (Cronin group spinout, Glasgow) — deliberately not re-researched here; already covered
  in depth in W1-graveyard.md and flagged there for a *further* dedicated deep-dive as "the strongest
  near-term comparable for this project's exact bet." That dedicated deep-dive has not happened in
  this file (out of this task's named scope, which was ECL/CMU/Strateos/Arctoris/others) — still an
  open item for a future pass, not resolved here.
- **Non-US coverage is now partially filled (§5.6, XtalPi/China), not still-empty as a prior pass of
  this file flagged, but it remains a single data point, not a survey.** No Singapore, Japan
  (beyond RIKEN's internal-only page), South Korea, or continental-Europe (beyond UK) commercial
  cloud lab was searched this pass. Flag as narrowed, not closed.

---

## 6. Corrections to existing research (vs. W1-graveyard.md)

1. **ECL pricing is not a public figure.** W1-graveyard.md states "a biotech-startup account starts
   around $24,000/month, scaling to... nearly a million dollars per month" without flagging that
   this number appears nowhere on ECL's own site. This pass confirms **zero public pricing exists**
   for any of ECL's four account tiers — every path leads to "Contact Sales." The $24K figure isn't
   contradicted, but it should be tagged [reported, sales-briefed or press-sourced], not treated as
   checkable against a public list, because no such list exists.

2. **ECL funding total should not be cited as "~$13.5M" without caveats.** W1 cites "~$13.5M total
   raised per Crunchbase." This pass traced that figure to 2014-era Founders Fund press (via
   Wikipedia) and found current aggregators wildly disagree: CB Insights repeats $13.5M, but
   PitchBook and Owler/ZoomInfo (via search snippets, unverified) claim $152M, and Tracxn claims
   $39.5M. SEC EDGAR shows no Form D filings after 2014 under "Emerald Therapeutics, Inc." and zero
   filings under "Emerald Cloud Lab" as a company name. **No reliable current total exists in this
   research; treat any single figure for ECL's total funding as unverified.**

3. **ECL headquarters location is unresolved, not confirmed-Austin.** W1 states ECL "relocated
   from South San Francisco to Austin" (sourced to Glassdoor reviews, flagged there as anecdotal).
   Wikipedia (likely reflecting older data) still lists South San Francisco. This pass could not
   reach a current About/contact page to adjudicate (404). **Do not treat the Austin relocation as
   confirmed** — it remains exactly as uncertain as W1 already flagged it, just now with an
   independent failed attempt to firm it up.

4. **New material not in W1 at all: SLL was open-sourced in August 2023** (GPL v3, github.com/emeraldsci,
   light-but-real activity through May 2026). W1 names SLL but does not mention licensing or
   openness. This is a substantive addition, not a contradiction — and it directly informs this
   repo's own build-vs-adopt question (could SLL, or its object model, be a starting point rather
   than building a scripting layer from scratch?).

5. **The Strateos/Multiply Labs question is narrowed, not resolved.** W1 flagged a "Girish
   Mathrubootham" CEO-transition detail as likely a search mis-association and recommended checking
   Strateos's own site. This pass did check: Strateos's own About page doesn't mention Multiply Labs
   at all, and Multiply Labs' own homepage doesn't mention Strateos at all. **The acquisition claim
   is real across multiple aggregators but corroborated by neither party's current public site** —
   a cleaner, more precise statement of the same underlying uncertainty W1 already flagged, not a
   resolution of it.

6. **Material correction: the Eli Lilly/Strateos relationship W1 cites as a positive proof point has
   ended.** W1 cites the 2020 Lilly/Strateos "Life Sciences Studio" launch as evidence Strateos could
   land a top-10 pharma customer, with no indication (because W1 was compiled 2026-09-07 without this
   detail surfacing) that the relationship terminated. This pass found, corroborated across ~8
   secondary outlets, that **Eli Lilly sold the majority of that lab to Arctoris on 2024-09-12**,
   relocating the equipment to Oxford, UK. Any future citation of the Lilly/Strateos deal as
   ongoing evidence of demand should be corrected to past tense, with the 2024 endpoint noted.

7. **Arctoris should probably be read as "expanding," not "persisting at small scale," as of
   2026.** W1's read — "its persistence at small scale is more evidence for thin real demand, not
   zero demand" — was accurate given what was visible at compile time, but this pass's Eli Lilly
   acquisition finding (§4.6) shows real, recent, capacity-doubling outward movement. See §4.8 for
   why this cuts both ways (real demand vs. consolidation of a shrinking pool) rather than simply
   strengthening the "demand exists" reading.

8. **CMU Cloud Lab is absent from W1-graveyard.md entirely.** W1's ECL entry does not mention the
   CMU partnership at all. Given CMU Cloud Lab is literally ECL's own platform installed in a
   university building, and per this task is plausibly "the one place an outsider might get
   hands-on access to a real cloud lab," this is a meaningful gap in the prior file, now filled by
   §2 of this document.

---

## 7. Coverage and gaps

**Process note:** this pass operated under a hard cap of ~10 WebSearch calls (all used) and relied
on direct WebFetch of guessed/known URLs after that, which succeeded often but not always — a
meaningful share of the gaps below are "URL not guessed correctly" or "page requires a JS-rendering
browser tool" rather than "information doesn't exist." Each is noted as such so a follow-up pass
knows whether to search harder or just fetch differently.

**ECL (§1):**
- Current headquarters city unresolved (Austin vs. South San Francisco vs. something else) —
  `/about-us/` 404'd; a careers-page or business-registry check would likely resolve this quickly.
- Total funding raised unresolved — aggregators disagree by more than 10x; no primary source
  (press release, SEC filing under a not-yet-tried legal name) found.
- No individually-named commercial (non-CMU) customer found — ECL's Blog was listed in nav but not
  fetched this pass; likely the fastest route to real named case studies.
- W1's Glassdoor-sourced distress-signal claims (overhiring/cuts, SF→Austin move mismanagement) were
  not freshly re-pulled this pass — carried forward from W1 without independent re-verification.
- Did not attempt to actually create an ECL account or download/run the Command Center client — the
  "no human in the loop" finding in §1.5 is based on the absence of any visible self-serve path
  across every page reached, which is strong but not a fully exhaustive test (an undocumented API
  for existing enterprise accounts could exist and simply not be publicly surfaced).

**CMU Cloud Lab (§2):**
- Opening date — **substantially firmed up this pass** via a dated, independent (non-CMU-marketing)
  primary-ish source, The Tartan (2024-02-19), which resolves the year-ambiguity on "late March or
  early April" as 2024. A residual, explicitly-flagged discrepancy remains against a second secondary
  source (technical.ly's reported "early July 2024 soft opening") — not reconciled, recorded as an
  open contradiction between two secondary accounts rather than adjudicated. The technical.ly page
  itself was still not directly fetched this pass (blocked/errored again).
- **Correction to a claim made by a prior pass of this file:** archive.org fetches are not uniformly
  "unavailable in this environment" — the **availability API** (`archive.org/wayback/available?url=`)
  works fine via direct fetch and was used successfully twice this pass (for developers.strateos.com
  and cloudlab.cmu.edu). What actually fails is fetching **rendered snapshot pages** on the
  `web.archive.org` host itself, which this pass's fetch tool explicitly refused. A follow-up pass
  should use the availability API freely (cheap, reliable, confirms whether/when a page existed) even
  though it can't get all the way to reading the archived page content with the same tool.
- Reported per-tier monthly pricing ($8–9K CMU / $12K non-CMU academic / $20K industry) — **searched
  again this pass, independently, and landed on the same figures without finding a primary source.**
  A specific, promising, higher-trust lead (a piece in the peer-reviewed journal *Engineering*,
  sciencedirect.com/science/article/pii/S2095809922007615) was identified but could not be accessed
  (403 on the ScienceDirect mirror, empty response from the publisher's own China-hosted mirror) —
  worth a dedicated retrieval attempt (institutional access, or a browser tool) before this figure is
  relied on externally. This remains the single most citation-worthy number in the whole file for
  this repo's purposes (cost to an outsider).
- API/access-mechanism — **partially resolved this pass**: no physical-experiment-submission API
  distinct from ECL's own SLL/Command Center stack was found (as expected, given CMU Cloud Lab runs
  ECL's platform), but a real, separate, token-authenticated REST API (`cloudcompchem`, for
  computational-chemistry DFT calculations, not physical lab work) was found via the
  `github.com/cloudlab-cmu` org and is now documented in §2.4. That same org's `Public-Protocols` repo
  gave the clearest primary-source confirmation found this pass that CMU researchers/students
  actually used ECL facilities for research and teaching before the CMU building itself opened.

**Strateos (§3):**
- Developer Portal — **resolved this pass** (§3.4–3.5): exact URL found (developers.strateos.com/docs),
  live domain fails TLS handshake, Wayback confirms a Dec-2023 snapshot exists but this environment's
  fetch tool refused to load web.archive.org content directly. The substantive answer was recovered
  via a different route instead (the linked GitHub client library's README), which states outright
  that Autoprotocol submission requires contacting sales. Residual gap: the archived portal *page
  itself* (as opposed to the linked GitHub library) was never actually read — a browser-capable tool
  or a different archive mirror could still retrieve it and might contain additional detail (e.g. a
  formal API reference, rate limits) not captured via the GitHub-library route.
- Multiply Labs ownership status unresolved either direction (§3.1, §6.5).
- Whether Strateos retains any San Diego footprint independent of the sold Lilly facility, unresolved.
- The Arctoris/Lilly transaction (§3.6, §4.6) is corroborated across ~8 secondary outlets but no
  primary press release (Lilly's, Strateos's, or Arctoris's own) was directly fetched — recommend
  fetching investor.lilly.com or Arctoris's own press page directly in a follow-up pass.

**Arctoris (§4):**
- Funding total unresolved — the widest spread of any company in this file ($3.93M to $16.4M across
  aggregators). Not re-attempted this pass; still open.
- Named-customer dating — **partially resolved this pass** (§4.7): approximate (URL-slug-based, not
  on-page) dates of ~March 2026 recovered for IBM Research, Cambridge (+ newly-found King's College
  London), and 310.ai. Insilico Medicine and Molecule did not reappear on the re-fetched listing and
  remain fully undated. The slug-based dating method itself is a soft spot — worth re-verifying by
  opening each article's individual page directly in a follow-up pass rather than trusting the
  listing/slug.
- Whether the "Secure APIs" language covers experiment *submission* or only *data delivery* —
  **narrowed but not fully closed this pass** (§4.4): the exact sentence sits inside a "Data Science &
  Informatics" section alongside "data schemas" and "informatics stack integration," which favors the
  data-delivery-only reading, but this is a placement inference, not a direct statement. No separate
  API-reference/developer-docs page was found for Arctoris at all (unlike Strateos, which at least
  has a named portal, even if currently broken) — still the single biggest open technical question
  for the company most likely, per its own language, to already have something API-shaped.

**Others (§5):**
- iBioFAB (Illinois) — **resolved this pass** (§5.5): the prior pass's domain guesses were simply
  wrong; an actual search found both `biofoundry.web.illinois.edu` (the lab itself) and the
  separate, NSF-funded `ibiofoundry.illinois.edu` (the formal user-facility program). Real external
  access exists via an application/proposal process, fee-for-service pricing is case-by-case/
  undisclosed, and a "Cloud Biofoundry" natural-language-programming feature is publicly announced
  as "Coming soon" — flagged for a future re-check once/if it ships.
- RIKEN: internal robotics-automation capability confirmed to exist; external-facing service
  offering neither confirmed nor denied. Not re-attempted this pass.
- Non-US coverage — **partially filled this pass** via XtalPi (§5.6), a large, publicly-traded
  (HKEX: 2228) China-headquartered AI+robotics drug-discovery operator with a reported 300+ robotic
  workstations, the only publicly-traded comparable found across this file or W1-graveyard.md. Still
  a single data point, not a survey — Singapore, Japan (beyond RIKEN), South Korea, and
  continental-Europe-beyond-UK remain unchecked. Narrowed from "the weakest part of this file's
  coverage" to "one solid example, breadth still thin."
- The RAND Corporation cloud-labs report was tried again this pass at two different URLs (the direct
  PDF, and a guessed HTML landing page at rand.org/pubs/perspectives/PEA3851-1.html) — **both
  returned HTTP 403 again.** This now looks like it may be RAND's site blocking this class of fetch
  tool generally, rather than a one-off failure — still worth a dedicated attempt via an actual
  browser tool in a follow-up pass, but downgrade expectations that a plain re-fetch will succeed.
  **[not found — routes tried: direct PDF (403, both passes), HTML landing-page guess (403, this
  pass)]**
- Chemify deliberately not re-covered here — see W1-graveyard.md, which already flags it for its own
  dedicated deep-dive that still hasn't happened anywhere in this repo as of this pass.

**Cross-cutting:** no interview, podcast, or first-person founder/employee account was found or
sought for any of the four target companies this pass (same gap W1 already flagged for
Strateos/Zymergen) — everything here is either the companies' own marketing copy or secondary press/
aggregator reporting. That is a real ceiling on how much this file can say about *why* things happened
versus *what* happened.

---

## Sources

Consolidated from the inline citations above, grouped by section. Where the inline text names a
source but no specific URL was captured at the time (common for aggregator "search snippet" findings
and for a few sources carried forward from W1-graveyard.md), that is noted explicitly rather than
backfilled with a guessed URL — consistent with this file's "not found is a finding" rule applied to
citation-completeness itself.

**§1 Emerald Cloud Lab**
- https://en.wikipedia.org/wiki/Emerald_Cloud_Lab (accessed 2026-09-10)
- https://www.emeraldcloudlab.com/ (homepage, accessed 2026-09-10)
- https://www.emeraldcloudlab.com/get-started/ (accessed 2026-09-10)
- https://cc.emeraldcloudlab.com/ise/welcome (Command Center download, accessed 2026-09-10)
- https://www.emeraldcloudlab.com/documentation/functions/ (accessed 2026-09-10)
- https://www.emeraldcloudlab.com/about-us/ — **404, not found**
- https://www.prnewswire.com/news-releases/emerald-cloud-lab-makes-programming-language-for-conducting-remote-scientific-experiments-open-source-301906218.html (dated 2023-08-22)
- https://github.com/emeraldsci (org; main repo `SymbolicLabLanguage`, GPL v3; also `ecl-protos`,
  `public-repo-test`) — checked 2026-09-10
- bigmarker.com/wolfram-u (Wolfram U webinar listing), wolfram.com (ECL customer-story page),
  wolframconsulting.com (case study) — named inline, exact paths not recorded
- SEC EDGAR company/Form D search for "Emerald Therapeutics, Inc." (CIK 0001501852) and "Emerald
  Cloud Lab" — direct fetch, exact query URL not recorded inline
- Funding-figure aggregators, named but reached only as search snippets (no URL captured): CB
  Insights, PitchBook, Tracxn, Owler/ZoomInfo
- Distress-signal claims (Glassdoor overhiring/cuts, SF→Austin move) — carried from W1-graveyard.md,
  not re-sourced this pass

**§2 CMU Cloud Lab**
- https://www.cmu.edu/news/stories/archives/2021/august/first-academic-cloud-lab.html (2021-08-30)
- https://www.cmu.edu/mcs/news-events/2022/0809_emerald-cloud-lab-optimization.html (2022-08-09)
- https://www.cmu.edu/news/stories/archives/2023/november/experts-in-automated-science-convene-at-carnegie-mellon-university (2023-11-20)
- https://the-tartan.org/2024/02/19/cmu-cloud-lab-to-bring-remote-science-into-mainstream/ (2024-02-19,
  CMU independent student newspaper)
- cloudlab.cmu.edu — dedicated site; live per Wayback snapshot dated 2024-09-20
  (http://web.archive.org/web/20240920174145/https://cloudlab.cmu.edu/, confirmed only via the
  archive.org availability API, snapshot content itself not retrieved); **DNS resolution fails as of
  2026-09-10**
- https://www.cmu.edu/cbd/msas/news/cloud-lab.html (2021-10-07, "Planned 'Cloud Lab'...")
- https://www.cmu.edu/cbd/ (CMU Computational Biology Dept. homepage — checked, no Cloud Lab content
  found there as of 2026-09-10)
- https://github.com/cloudlab-cmu (org: `Public-Protocols`, `.github`, `cloudcompchem`) — checked
  2026-09-10
- Nature: "Autonomous chemical research with large language models," DOI
  https://doi.org/10.1038/s41586-023-06792-0, online 2023-12-20; PubMed
  https://pubmed.ncbi.nlm.nih.gov/38123806/
- Preprint: https://arxiv.org/abs/2304.05332 (submitted April 2023)
- https://www.cmu.edu/news/stories/archives/2023/december/cmu-designed-artificially-intelligent-coscientist-automates-scientific-discovery
  — CMU's 2023-12-20 press release naming Ben Kline (ECL); identified via search this pass, page
  itself not independently re-fetched
- "Coming Soon: The First University-Based Cloud Lab," journal *Engineering* — attempted at
  https://www.sciencedirect.com/science/article/pii/S2095809922007615 (HTTP 403) and
  https://www.engineering.org.cn/engi/EN/10.1016/j.eng.2022.11.003 (empty response) — **not
  accessed, content not verified**
- Reported per-tier pricing ($8–9K/$12K/$20K) — traced only to search-engine synthesis across two
  independent search passes; no primary page identified

**§3 Strateos**
- https://strateos.com/about/ (accessed 2026-09-10)
- https://strateos.com/ (homepage/footer nav, accessed 2026-09-10)
- https://developers.strateos.com/docs and https://developers.strateos.com/ — Developer Portal;
  **TLS handshake failure on direct fetch (HTTPS and HTTP)**, 2026-09-10
- Wayback availability API confirms https://developers.strateos.com/docs returned HTTP 200 at
  timestamp 20231209040336 (http://web.archive.org/web/20231209040336/https://developers.strateos.com/docs)
  — snapshot content itself not retrieved (tool-level block on web.archive.org)
- https://github.com/strateos/transcriptic (Transcriptic Python Library / TxPy) — repo metadata and
  README fetched directly via GitHub API, 2026-09-10; README's "Permissions" section quoted verbatim
  in §3.4–3.5
- https://transcriptic.readthedocs.io/en/latest/ (independent mirror, live, checked 2026-09-10)
- autoprotocol.org — **expired TLS certificate**, checked 2026-09-10
- https://github.com/autoprotocol (org: `autoprotocol-python`, `ascs`, `autoprotocol-utilities`,
  `autoprotocol-js`) — checked 2026-09-10
- secure.strateos.com (login portal, named inline, not itself fetched)
- BusinessWire, "Strateos Announces Strategic Shift to Focus on Customer Demand for On-Site Cloud
  Labs," 2023-04-18 — carried from W1-graveyard.md's citation, not re-fetched this pass (no URL
  recorded in either pass)
- Multiply Labs' own homepage — direct fetch, 2026-09-10; exact URL (presumably multiplylabs.com) not
  recorded inline
- Tracxn (aggregator, ~27 employees / ~$98.1M raised figures, via search snippet, no URL captured)
- Eli Lilly/Arctoris transaction (2024-09-12) secondary-outlet cluster — named but not individually
  linked inline: FierceBiotech, MarketScreener, LabBulletin, Pharmiweb, BioPharmaTrend,
  PharmaIndustryReview, LabCritics, Synapse/Patsnap

**§4 Arctoris**
- https://www.arctoris.com/ (homepage) and https://www.arctoris.com/capabilities — fetched directly,
  2026-09-10; "Secure APIs and flexible data schemas..." quote is from the capabilities page
- https://www.arctoris.com/news — fetched directly, 2026-09-10 (article titles/approximate dates for
  IBM Research, U. Cambridge/King's College London, 310.ai)
- Funding aggregators, named via search snippet, no URL captured: BioSpace/Crunchbase (via
  W1-graveyard.md), PitchBook, Tracxn, LeadIQ
- Eli Lilly/Arctoris transaction — same 8-outlet cluster as §3, shared finding

**§5 Others**
- Culture Biosciences, Science Exchange, Synthace — own websites, direct-fetched by an earlier pass
  of this file; specific URLs were not recorded inline and were not independently re-fetched this
  pass (well-known company names: culturebiosciences.com, scienceexchange.com, synthace.com
  respectively, by general knowledge — **not independently re-verified this pass, flagged rather
  than asserted with a confidence tag**)
- https://www.automata.tech/ — confirmed as Automata's actual domain via search this pass (a direct
  DNS lookup on the bare `automata.tech` and on `automata.io` both failed; the real site requires the
  `www` subdomain)
- RIKEN Center for Biosystems Dynamics Research lab-listing page — direct fetch by an earlier pass;
  exact URL not recorded inline
- https://biofoundry.web.illinois.edu/ (iBioFAB) — fetched directly, 2026-09-10
- https://ibiofoundry.illinois.edu/ and https://ibiofoundry.illinois.edu/sample-service/ (NSF
  iBioFoundry) — fetched directly, 2026-09-10; "Cloud Biofoundry... Coming soon" quote is verbatim
  from the homepage
- https://en.xtalpi.com/ (homepage) — fetched directly, 2026-09-10
- https://www.financeasia.com/article/deal-analysis-xtalpis-quantumpharm-126-7m-ipo-on-hkex/496839 —
  XtalPi/QuantumPharm HKEX IPO deal analysis; identified via search this pass, not independently
  re-fetched
- XtalPi stock ticker/price data (2228.HK) — cross-referenced via search synthesis across
  Investing.com, CNBC (cnbc.com/quotes/2228-HK), TradingView, Yahoo Finance; none individually
  fetched this pass
- RAND Corporation cloud-labs report —
  rand.org/content/dam/rand/pubs/perspectives/PEA3800/PEA3851-1/RAND_PEA3851-1.pdf and
  rand.org/pubs/perspectives/PEA3851-1.html — **HTTP 403 on both, across two passes; never
  accessed**
- investor.lilly.com — identified as a recommended follow-up target for the Lilly/Arctoris
  transaction, not fetched this pass

**Cross-cutting**
- W1-graveyard.md (this repo's own prior research file) — referenced throughout §6 for corrections;
  internal repo document, not an external source
- academic-sdls.md (this repo's companion file, mostly not-yet-researched as of this pass) —
  referenced in §5.5/§5.7 as the correct location for Acceleration Consortium and other academic
  self-driving-lab programs, deliberately out of scope here
