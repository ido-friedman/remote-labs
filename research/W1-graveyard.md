# W1 — The Graveyard and the Living

> **Extended and corrected by a second research pass — see
> [players/cloud-lab-survivors.md](players/cloud-lab-survivors.md) §6** ("Corrections to existing
> research (vs. W1-graveyard.md)"), which include a material one: the Lilly/Strateos "Life
> Sciences Studio" partnership cited below as a flagship proof point ended — Lilly sold the
> majority of that lab to Arctoris (2024-09-12). Read that section before citing this file's
> Strateos/Arctoris material as current.

Research for RESEARCH-PLAN.md workstream W1 (→ K4, K1). Compiled 2026-09-07 from public
reporting, company statements, and SEC filings. Not a primary-source deep-dive on internal
financials (private-company data is limited to what's disclosed publicly) — treat funding/headcount
figures as directionally reliable, not audited.

---

## The dead / struggling

### Emerald Cloud Lab (ECL)
- **Thesis:** fully remote, API/software-addressable, owned life-sciences lab. Customer submits
  experiments via software (Symbolic Lab Language), ECL's robots and technicians execute them.
  Closest prior-art match to this project's stated idea.
- **Layer of stack:** owns the atoms (owns and operates the physical facility and instruments).
- **Customers:** described by the company as "a relatively even mix of large pharmaceutical firms,
  biotech startups, and academic institutions" — claims relationships with 7 of the top 10 pharma
  companies, plus CPG makers and universities. [Fast Company, "Why Emerald Cloud Lab is one of the
  most innovative biotech companies of 2024"]
- **Pricing:** subscription-based; a biotech-startup account starts around $24,000/month, scaling
  to "a few thousand up to nearly a million dollars per month" depending on throughput/materials.
- **Funding:** ~$13.5M total raised per Crunchbase (Series C-II, "alive" status) — notably small
  next to Strateos/Zymergen/Ginkgo. Investors include Founders Fund. [Crunchbase]
- **Status:** still operating as of 2026, headquartered in Austin (relocated from South San
  Francisco). Employee accounts describe overhiring followed by cuts — operator shifts grew to
  "nearly 30 operators" then were "cut down severely to a bit over 20" — and financial strain
  attributed to a poorly managed SF→Austin move. [Glassdoor reviews — treat as anecdotal, not
  verified]
- **Read on cause:** ECL is the one company in this set that has *not* died or pivoted away from
  the owned-cloud-lab model — it's still running the same shape of business a decade in, just
  smaller and financially strained. That's weaker evidence for "demand doesn't exist" than
  Strateos/Zymergen, and stronger evidence for "the model is survivable but capital-inefficient
  and slow-growing," i.e., a real but thin market at current pricing.

### Strateos (formerly Transcriptic, merged with 3Scan in 2019)
- **Thesis:** remote-controlled, robotic "SmartLab" cloud lab for drug discovery — same shape as
  ECL. Built a co-branded facility with Eli Lilly ("Life Sciences Studio") to automate parts of
  Lilly's drug discovery pipeline. [Eli Lilly investor press release, 2020]
- **Layer of stack:** originally owned the atoms (centralized, shared cloud lab you queued jobs
  into), like ECL.
- **Funding:** raised a $56.1M Series B (Fierce Biotech), among other rounds; total funding in the
  tens of millions per Crunchbase.
- **The pivot — the single most important data point in this workstream:** in April 2023 Strateos
  publicly announced a strategic shift "to Focus on Customer Demand for On-Site Cloud Labs" —
  moving from operating a shared, centralized cloud lab that customers queue into, toward
  design-and-deployment engagements that build automated labs *on customers' own premises*.
  [BusinessWire, "Strateos Announces Strategic Shift to Focus on Customer Demand for On Site Cloud
  Labs," 2023-04-18]
  - Read plainly, this is a company admitting the centralized-shared-utilization model wasn't
    working commercially and re-platforming around selling automation-as-a-project instead of
    automation-as-a-service. That is a demand-shaped failure, not a technology failure: the robots
    worked (they were good enough to sell as a packaged on-site product), but not enough
    customers wanted to send work to somebody else's shared queue.
- **Later corporate history:** in December 2023, Strateos was reported acquired by/merged into
  Multiply Labs (robotic pharma manufacturing). Leadership churn followed (a "Girish
  Mathrubootham" CEO-to-Executive-Chairman transition was returned by search but conflicts with
  Strateos's known founders — likely a search-result mismatch with an unrelated company; **not
  independently verified**, flag for follow-up if this detail matters). The core, verifiable fact
  is the 2023 business-model pivot away from centralized cloud-lab operation.

### Zymergen
- **Thesis:** not a "cloud lab" in the ECL/Strateos sense — a synthetic-biology/automated-foundry
  company using high-throughput robotics + ML to engineer microbes and produce novel materials
  (first flagship product: Hyaline, an optical film). Included here per the research plan as an
  adjacent owned-automation cautionary tale.
- **Funding:** raised >$1B in venture funding pre-IPO, then $530M more in its April 2021 IPO at a
  ~$3B valuation. [Forbes; GEN]
- **Cause of death — technology/product-market fit, not raw capex:** the company had working
  automation and a working product in the lab, but disclosed in August 2021 that it no longer
  expected *any* product revenue in 2021 or 2022, reversing guidance from just three months
  earlier. Stock fell 76% in one day. Root causes reported: (1) target customers hit technical
  integration problems trying to actually use Hyaline in their manufacturing lines even though
  Zymergen saw no intrinsic defect in the product itself, and (2) the addressable market was
  smaller and slower-growing than modeled. [Forbes; GEN; manufacturingchemist.com "Where Zymergen
  went wrong"] The SEC later penalized the company for "unsupported hype" in its public statements
  about product readiness. [BCLP]
  - This is best read as a **translation-to-deployment failure** — a lab result that didn't survive
    contact with a real customer's process — plus **market-sizing failure**, not "the robots didn't
    work" and not simply "ran out of money" (the money ran out *because* revenue never showed up).
- **Endgame:** acquired by Ginkgo Bioworks for $300M (all-stock) in 2022, valuing Zymergen at a
  ~90% discount to its IPO valuation; laid off 80+ staff around the deal; Ginkgo absorbed Zymergen's
  foundry automation and ML tooling. Zymergen subsequently filed for bankruptcy, and Ginkgo
  completed acquisition of substantially all of Zymergen's assets out of that bankruptcy on
  2024-01-18. [Boston Globe; BioSpace; SEC 10-Q filings]

### Ginkgo Bioworks (the Foundry itself)
- **Thesis:** largest biological "foundry" — high-throughput, heavily automated strain engineering
  as a service, sold to biotech/pharma/ag/consumer partners, plus a COVID-testing business that
  briefly dominated revenue.
- **Layer of stack:** owns the atoms (foundry), sells cell-engineering programs + platform access,
  not raw instrument time.
- **Financial collapse:** stock down ~86% in 2024 alone (Nasdaq/MarketBeat reporting shows further
  declines into 2025, at one point down >90% from post-SPAC highs). Revenue cratered as COVID
  testing wound down: $38M vs. $81M in the comparable prior-year quarter — a >50% YoY drop driven
  almost entirely by the disappearance of pandemic-era testing revenue, not the core Foundry
  business collapsing on its own. [GenomeWeb; Fierce Biotech]
- **Layoffs/restructuring:** announced plans in 2024 to cut ≥35% of workforce (up to ~426 of 1,218
  employees) and to **consolidate Foundry operations into a smaller number of facilities**,
  targeting up to 60% reduction in related expenses. [GeneOnline; Fierce Biotech]
  - The explicit language of *consolidating foundry capacity* to cut cost is a direct, named
    admission of **excess owned capacity relative to demand** — i.e., empty/underutilized
    machines, the demand-side failure mode this research plan's prior predicted.
- **Read on cause:** mixed — the acute trigger was a demand-side shock unrelated to the core thesis
  (COVID testing revenue evaporating), but the response (shrinking owned Foundry footprint) reveals
  that even the non-COVID core business did not have enough steady-state demand to fill the
  capacity Ginkgo had built.

---

## The current generation

### Lila Sciences
- **Thesis:** "scientific superintelligence" — vertically integrated: builds its own AI models
  *and* its own automated/robotic labs, aiming to close the full hypothesis→experiment→data loop
  in-house and keep the resulting IP/discoveries, across multiple science domains.
- **Layer of stack:** both — orchestration/AI *and* owns the atoms. Explicitly vertically
  integrated, unlike this project's "own the substrate, open the API" framing.
- **Funding:** emerged from stealth March 2025 with a $200M seed (Flagship Pioneering-led, joined
  by General Catalyst, March Capital, ARK Venture Fund, others, including a subsidiary of Abu Dhabi
  Investment Authority). Six months later, a $235M Series A co-led by Collective Global and
  Braidwell at a ~$1.23B valuation. [Dakota; pharmaphorum; theaiinsider.tech]
- **Customer:** effectively itself — a Flagship Pioneering "ecosystem company" model where Lila
  generates and owns discoveries rather than selling lab access or API calls to third parties.

### Periodic Labs
- **Thesis:** "AI scientists" for materials discovery, closed-loop automated experimentation,
  targeting superconductors (moonshot) and thermal-management materials for chips (near-term
  revenue path).
- **Layer of stack:** vertically integrated — own lab (Menlo Park facility staffed with automation
  engineers and crystallographers running "thousands of experiments monthly"), own AI, proprietary
  data as the moat.
- **Funding:** $300M seed led by a16z, closed September 2025, ~$1.3B post-money valuation;
  participants include DST Global, Nvidia, Accel, Felicis. Founded by Liam Fedus (ex-OpenAI) and
  Ekin Doğuş Çubuk (ex-DeepMind). As of reporting through mid-2026, in talks for a further ~$500M
  round at a ~$7B valuation (unconfirmed as closed). [implicator.ai; theaiinsider.tech; CB
  Insights]
- **Customer:** self — same "own the discovery" model as Lila, not a service/API business.

### Radical AI
- **Thesis:** vertically integrated platform combining generative AI foundation models,
  high-throughput molecular quantum-mechanics simulation, and fully automated robotic labs for
  materials discovery, targeting energy, aerospace, semiconductors, defense, climate tech.
- **Layer of stack:** owns the atoms + the AI. Founded 2024; scaling into a 45,000-sq-ft facility
  in the Brooklyn Navy Yard.
- **Funding:** $55M Seed+ (July 2025, led by RTX Ventures, with NVIDIA's NVentures, Eni Next,
  AlleyCorp), followed by a reported $60M Series A — ~$65M total reported. [Dealroom;
  radical-ai.com; startupintros.com]
- **Leadership:** co-founded by Jorge Colindres; Gerbrand Ceder (ex-LBNL autonomous-lab PI) as
  Chief Science Officer.

### Orbital Materials
- **Thesis:** AI-first materials discovery — foundation model ("LINUS") for materials properties
  trained on public + simulated + own-lab experimental data, used to accelerate development for
  specific commercial targets (e.g., materials for data-center cooling/decarbonization).
- **Layer of stack:** primarily AI/model layer with an in-house lab to generate proprietary
  training data — smaller, more focused physical footprint than Lila/Periodic/Radical AI; the
  October 2025 reporting found no evidence of a "self-driving lab" framing specifically — it looks
  closer to "AI model + supporting wet lab" than "cloud lab."
- **Funding:** started with early funding from Fly Ventures; $16M Series A led by Radical Ventures
  (with Toyota Ventures) brought total to ~$21M; more recent reporting (Fortune, 2026-05-28) cites
  a $50M Series B for "Orbital Industries." Founded 2022 by Jonathan Godwin (ex-DeepMind), with
  James Gin-Pollock (CTO) and Daniel Miodovnik (COO).

### Chemify (Lee Cronin's spinout, University of Glasgow)
- **Thesis:** "chemputation" — a digital, machine-executable language (XDL) for chemistry that
  bridges AI-designed molecules and robotic synthesis; positions itself as a digital-chemistry
  *platform/hub* business, not purely an internal discovery engine.
- **Layer of stack:** owns the atoms (built "ChemiFarm," a $16M fully automated chemistry facility
  billed as containing "the world's largest curated library of validated chemical reactions") plus
  the software/orchestration layer (XDL).
- **Funding:** $43M initial round (Aug 2023, Triatomic Capital-led, plus $9M from the UK
  government's Innovation Accelerators programme) → >$50M Series B (2025, co-led by Wing Venture
  Capital and Insight Partners, with 8VC, Triatomic, Blueyard, Rockspring, Eos). [C&EN;
  BusinessWire; Insight Partners]
- **Customer model — the one closest to this project's stated bet:** explicitly stated goal is
  "a network of digital chemistry hubs and delivering on-demand molecule design and manufacturing
  to pharmaceutical, biotech and materials-science partners **everywhere**" — i.e., selling
  synthesis-as-a-service to external partners rather than only consuming its own output. Worth a
  deeper look as the closest live comparable to "own the substrate, sell an API."

### Arctoris
- **Thesis:** fully automated, robotic drug-discovery-as-a-service lab (target ID through candidate
  characterization), founded out of Oxford in 2016 — one of the older entrants, contemporaneous
  with ECL/Strateos rather than "current generation" in spirit, but still operating and still
  selling service/data-generation contracts (including dataset generation for AI model
  training/validation — an interesting adjacent revenue line).
- **Layer of stack:** owns the atoms, sells experiment/data output as a service — same basic shape
  as ECL/Strateos, at much smaller scale.
- **Funding:** small relative to the current generation — £3.2M seed (2019) growing to ~$16.4M
  total raised across 14 investors (Formic Ventures, GK Goh Holdings, UK Innovation Agency,
  Creative Destruction Lab, Acequia Capital, etc.) [BioSpace; Crunchbase]
- **Read:** Arctoris is the closest thing to a *surviving* ECL/Strateos-shaped business — same
  model, same era, much smaller capital base, no reported wind-down or pivot found in this search.
  Its persistence at small scale is more evidence for "thin real demand, not zero demand."

---

## Answering the key question: demand, capital, or technology?

Evidence points toward **demand**, with important nuance per company:

- **Strateos is the cleanest data point.** The company did not report the robots failing, and it
  did not go bankrupt outright — it explicitly re-platformed its whole business model in a public
  statement because customers wanted on-site automation, not shared cloud-lab queue time. That is
  a direct, first-party admission that the *centralized, shared, API-addressable* version of the
  product — the exact shape this project proposes — did not have enough buyers.
- **Zymergen is a demand/deployment failure, not a robotics failure.** The automation worked; what
  failed was (a) the product not surviving contact with customers' real manufacturing processes and
  (b) the addressable market being smaller than modeled. Capital ran out *as a consequence* of
  missing revenue, not as an independent cause.
- **Ginkgo's Foundry retrenchment is a direct, named admission of excess capacity** relative to
  non-COVID demand — the company explicitly consolidated Foundry facilities to cut cost, i.e.,
  they had built more owned capacity than steady-state customers could fill.
- **ECL and Arctoris are the counter-evidence**, and they matter: both are still operating the
  original shared-cloud-lab model, years in, without a reported pivot or shutdown. That doesn't
  prove demand is large — headcount and funding for both are small relative to their pharma
  ambitions, and ECL shows financial strain — but it does mean "demand is exactly zero" is too
  strong a claim. The more accurate read is: **real but thin demand at the prices/model these
  companies offered, insufficient to justify the capital intensity of owning the atoms at the scale
  investors funded (Strateos, Zymergen, Ginkgo), but enough to sustain smaller, leaner operators
  (ECL, Arctoris) indefinitely.**
- **Technology was not the reported cause of death anywhere in this set.** No company here
  attributed its struggles to "the automation doesn't work." Where technology comes up (Zymergen),
  it's specifically about the *last mile of deployment into a customer's process*, not the core lab
  automation.

**Implication for the plan (per RESEARCH-PLAN.md §1 "Changes the plan if"):** the cause in this
sample skews toward demand rather than capital or technology, which is consistent with — not a
refutation of — the project's central bet that the *customer* has to be new (an AI agent that
wants volume) rather than a repeat of the same pharma/academia buyer Strateos and Zymergen already
found to be thin. It does **not** resolve K1 (does that new agent-customer exist *today*) — that's
W2's job. It also strengthens the case for **starting lean like ECL/Arctoris rather than
capital-heavy like Strateos/Zymergen/Ginkgo**, and for the plan's existing instinct to prove the
software on borrowed hardware before owning capacity — the graveyard's dead companies died
capital-heavy and demand-poor; its survivors are capital-light and demand-thin but not zero.

---

## Gaps / follow-ups for other workstreams

- Independently verify the Strateos/Multiply Labs 2023 acquisition claim and the CEO-transition
  detail returned by search (it referenced a name — "Girish Mathrubootham" — inconsistent with
  Strateos's known founders/leadership; likely a search mis-association with an unrelated company).
  Worth a direct check of Strateos's own site/press before citing further.
- No direct interviews or first-party post-mortems found for Strateos or Zymergen beyond press
  coverage and SEC filings — a founder/employee interview (podcast, Twitter/X thread, LinkedIn
  post-mortem) would sharpen the demand-vs-technology read considerably if one exists.
- Orbital Materials' actual physical-lab footprint and whether it fits "owned cloud lab" at all is
  unclear from this pass — may be more accurately categorized as an AI-model company with a small
  supporting lab, not a self-driving-lab company in the ECL/Chemify sense. Recommend excluding it
  from direct comparison in W4 domain-selection unless clarified.
- Chemify is the strongest near-term comparable for this project's exact bet (own atoms, sell
  synthesis as a service to external partners) and deserves a deeper, dedicated look — pricing
  model, actual external customer names, and whether "on-demand molecule design and manufacturing"
  has landed real paying customers yet, or is still aspirational language from funding
  announcements.

---

## Sources

- [Emerald Cloud Lab — Fast Company, "Why Emerald Cloud Lab is one of the most innovative biotech companies of 2024"](https://www.fastcompany.com/91035186/emerald-cloud-lab-most-innovative-companies-2024)
- [Emerald Cloud Lab — Crunchbase Company Profile & Funding](https://www.crunchbase.com/organization/emerald-therapeutics)
- [Emerald Cloud Lab — Glassdoor reviews](https://www.glassdoor.com/Reviews/Emerald-Cloud-Lab-layoff-Reviews-EI_IE2088635.0,17_KH18,24.htm)
- [Strateos strategic shift announcement — BusinessWire, 2023-04-18](https://www.businesswire.com/news/home/20230418006219/en/Strateos-Announces-Strategic-Shift-to-Focus-on-Customer-Demand-for-On-Site-Cloud-Labs)
- [Strateos — Crunchbase Company Profile & Funding](https://www.crunchbase.com/organization/transcriptic)
- [Eli Lilly / Strateos Life Sciences Studio launch — Lilly investor relations](https://investor.lilly.com/news-releases/news-release-details/eli-lilly-and-company-collaboration-strateos-inc-launch-remote)
- [Strateos $56.1M Series B — Fierce Biotech](https://www.fiercebiotech.com/medtech/strateos-scores-56m-to-smarten-up-its-smartlab-platform-for-robotic-remote-r-d-work)
- [Zymergen CEO departure, revenue reversal — GEN](https://www.genengnews.com/news/zymergen-ceo-quits-shares-plunge-68-as-revenue-plans-derailed/)
- [Where Zymergen went wrong — Manufacturing Chemist](https://manufacturingchemist.com/where-zymergen-went-wrong-a-biomanufacturing-perspective-for-synthetic-biology-204177)
- [Zymergen SEC "unsupported hype" penalty — BCLP](https://www.bclplaw.com/en-US/events-insights-news/sec-penalizes-company-for-unsupported-hype.html)
- [Ginkgo Bioworks buys Zymergen for $300M — Boston Globe](https://www.bostonglobe.com/2022/07/25/business/ginkgo-bioworks-buys-zymergen-300-million/)
- [Zymergen bankruptcy asset acquisition — Ginkgo 10-Q FY2024, SEC](https://www.sec.gov/Archives/edgar/data/1830214/000162828024036231/dna-20240630.htm)
- [Ginkgo layoffs, Foundry consolidation — Fierce Biotech](https://www.fiercebiotech.com/medtech/ginkgo-bioworks-lay-many-400-employees)
- [Ginkgo Q1 revenue collapse — GenomeWeb](https://www.genomeweb.com/business-news/ginkgo-bioworks-ceo-plans-major-changes-q1-revenues-tank-53-percent-ramp-down-covid)
- [Lila Sciences $200M seed — pharmaphorum](https://pharmaphorum.com/news/scientific-superintelligence-firm-lila-launches-200m)
- [Lila Sciences $235M Series A — theaiinsider.tech](https://theaiinsider.tech/2025/03/11/lila-sciences-receives-200m-to-disrupt-ai-driven-autonomous-labs-for-scientific-discovery/)
- [Periodic Labs $300M seed — implicator.ai](https://www.implicator.ai/periodic-labs-raises-300-million-to-automate-science/)
- [Periodic Labs — CB Insights company profile](https://www.cbinsights.com/company/periodic-labs)
- [Radical AI $55M Seed+ — Dealroom](https://app.dealroom.co/news/note/self-driving-science-how-radical-ai-raised-55m-to-autonomise-materials-discovery-and-aims-to-build-mars)
- [Orbital Materials Series A — Radical Ventures](https://radical.vc/revolutionizing-materials-discovery-with-ai-why-we-invested-in-orbital-materials/)
- [Orbital Industries $50M Series B — Fortune](https://fortune.com/2026/05/28/exclusive-orbital-industries-raises-50-million-series-b-funding-round-ai-to-discover-exotic-new-materials/)
- [Chemify $43M funding — BusinessWire](https://www.businesswire.com/news/home/20230802317135/en/Chemify-Announces-$43-Million-of-Funding-to-Digitize-Chemistry)
- [Chemify Series B — Insight Partners](https://www.insightpartners.com/ideas/chemify-raises-more-than-50-million-in-oversubscribed-series-b-to-drive-global-expansion-of-digital-chemistry-and-discovery/)
- [Arctoris seed funding — BioSpace](https://www.biospace.com/arctoris-ltd-secures-seed-funding-of-3-2-million-to-advance-novel-drug-discovery-platform-powered-by-robotics)
- [Arctoris — Crunchbase Company Profile & Funding](https://www.crunchbase.com/organization/arctoris)
