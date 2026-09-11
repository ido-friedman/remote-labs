# Rent vs. Build Precedents — Physical Capacity Outside Life Sciences

Desk research answering one question: SYNTHESIS.md §1 and §11 item 7 conclude that "nobody has
found a single case of an external, arms-length, self-serve 'buy physical experiments over an
API' transaction, anywhere." That search only looked inside lab/life-sciences. This file checks
adjacent industries — semiconductor fab, astronomy, on-demand manufacturing, DNA synthesis,
big-science instruments, nanofab — for the same pattern: standardized, largely-automated,
often-programmatic rental of physical fabrication or measurement capacity.

Compiled 2026-09-09. Confidence markers inline: [confirmed] (primary source, direct), [reported]
(secondary/press, credible), [inferred] (reasoned from adjacent facts, not stated directly),
[unverified] (found but could not cross-check). Sources listed at end with URL + access date.

---

## 1. Semiconductor multi-project wafer shuttles

**This is the strongest analogue found in the entire pass — a 45-year-old, still-running,
proto-industry-creating instance of exactly the pattern SYNTHESIS.md §1 says has never been
observed.** [confirmed]

### MOSIS — the canonical case

- Founded 1981 at USC's Information Sciences Institute (ISI), funded by DARPA. [confirmed —
  Wikipedia, DARPA innovation timeline, Good Science Project]
- **What it did structurally:** MOSIS is the historical origin of the fabless/foundry split
  itself. Before MOSIS, if you wanted a custom chip you needed a relationship with a fab. MOSIS
  pooled many small, unrelated designs from different customers onto one shared wafer ("multi-
  project wafer") and brokered the fab relationship, so a single university researcher could get
  a few mm² of silicon without ever talking to a fab. This is the direct precedent for "verifier/
  broker sits between many small buyers and one expensive piece of physical capacity."
- **Growth:** wafers run grew from 258 (1981) to 1,790 (1985); lifetime total >60,000 designs
  fabricated across 12+ foundries. [confirmed — Good Science Project / DARPA]
- **The standardization that made it possible — this is the load-bearing fact:** Carver Mead and
  Lynn Conway (Caltech/Xerox PARC) developed manufacturer-independent, scalable ("lambda-based")
  design rules, codified in the textbook *Introduction to VLSI Systems* (1980), taught across
  US universities. This decoupled chip *design* from chip *manufacturing* — a designer could
  learn one rule set once and target any compliant fab, rather than needing bespoke knowledge of
  each fab's proprietary process. MOSIS accepted designs as CIF files (later GDSII), machine-
  checked them against the design rules (DRC — design rule check), packed conforming designs
  together, and translated the batch into fab-specific mask-generation format (MEBES). [confirmed
  — Good Science Project]
  - **This is the precise structural analogue to "protocol as the API."** The design-rule deck
    is a machine-checkable contract: if your submission passes DRC, the fab does not need a human
    to read your intent, negotiate scope, or manually adapt your file. Verification (DRC/LVS —
    layout-vs-schematic) is what makes *self-serve, asynchronous submission* possible at all. A
    physical-experiment API needs the equivalent: a machine-checkable conformance layer between
    "what the customer asked for" and "what the machine can safely and correctly run," not just a
    shared file format.
- **Ordering mechanics, historical → present:** originally ARPANET email + CIF file submission;
  by the 2000s–2010s, a MOSIS account + FTP upload of GDSII + web-based forms for project setup,
  fabrication requests, and a ticketing portal for support. **No evidence of a public REST/API
  interface was found at any point** — submission is authenticated file transfer plus structured
  web forms, not a programmatic API in the modern sense. [confirmed practice / inferred "no API"
  from absence of any API documentation across searches]
- **Pricing:** in 1988, a 2µm chip on a MOSIS run cost ≈$258 (~$650 in 2026 dollars) — versus tens
  of thousands of dollars for a dedicated wafer run at the time; MOSIS pricing models describe
  cost dropping to roughly 5–10% of individual/dedicated wafer pricing. Access itself was tiered:
  free for DARPA/DoD-funded contractors, subsidized-then-free for NSF grantees, full market price
  for commercial users. [confirmed — Good Science Project, citing historical MOSIS pricing]
- **Turnaround:** ~10 weeks early on, intentionally compressed toward ~8 weeks through the 1980s
  by batching more projects per run (turnaround itself was a deliberate lever traded against unit
  cost — directly analogous to the "utilization vs. latency" tradeoff CONCEPT.md §5 already
  names). [confirmed]
- **Status today — "MOSIS 2.0":** relaunched circa 2023 under USC ISI as part of California's
  DREAMS Semiconductor Superhub, CHIPS-and-Science-Act funded. Claims access to "seven university
  nanofabs, three DoW[Department of War]-volume fabs, and seven commercial foundries," coupon-size
  to 300mm wafers, sub-7nm nodes, 35+ MPW runs supported. No public pricing or turnaround figures
  found on the current site — routed to a contact form instead. [confirmed re: scope claims,
  unverified re: current pricing — MOSIS 2.0 site gives no numbers; this is a real gap]

### Europractice — the European analogue, and the clearest public price list found anywhere in this pass

- Pan-European MPW brokerage run through imec/Fraunhofer/CEA-Leti-affiliated infrastructure,
  playing the same broker role as MOSIS but aggregating access to commercial and academic
  foundries: TSMC, X-FAB, GlobalFoundries, IHP, UMC, STMicroelectronics, ams OSRAM, CORNERSTONE,
  Graphenea, imec. [confirmed — europractice-ic.com]
- **Ordering mechanics:** design registration (≥4 weeks before the GDS deadline) followed by
  GDSII submission by a published per-run deadline, via a structured online schedule/registration
  system. This is a **web form + calendar interface, not an API.** [confirmed]
- **Published 2026 price list (per mm², includes seal-ring; minimum chargeable area 1.25mm²):**

  | Node | Foundry | Price/mm² |
  |---|---|---|
  | 180nm | X-FAB XH018/XP018 | €1,080–1,126 |
  | 180nm | ams OSRAM CMOS | €1,500–1,650 |
  | 130nm | GlobalFoundries 130nm BCDlite | €1,600–1,760 |
  | 55/65nm | GlobalFoundries 55nm BCDlite | €4,700–5,170 |
  | 28nm | GlobalFoundries 28nm SLPe | €11,300–12,430 |
  | 65nm/28nm | TSMC | not published — online price-request form only |

  A ≥4-independent-design consolidated submission adds a $1,000 verification charge plus $6/extra
  die for sub-die sawing. [confirmed — europractice-ic.com/schedules-prices-2026]
- **Turnaround:** varies sharply by fab — IHP quotes 14 calendar days from registration to GDS
  deadline; GlobalFoundries quotes a 6-week GDS submission window after registration deadline.
  Most fabs deliver ~40–50 dies per design by default. Note this is *submission* turnaround, not
  submission-to-delivery — total cycle time (below, via TSMC) runs much longer. [confirmed]

### TSMC shuttles — capacity-owner, not a seller of record

- TSMC does not sell MPW slots directly to individual designers; access runs exclusively through
  authorized brokers — Europractice, CMP (France's Circuits Multi-Projets), MOSIS, and smaller
  regional aggregators. Typical registration lead time is 6–8 weeks ahead of a popular node's
  deadline. [reported — vlsishuttle.com, a commercial shuttle-broker site, not a primary TSMC or
  Europractice source; treat as indicative]
- **Turnaround (GDS submission → die delivery), per the same source:** 12–16 weeks for mature
  nodes (180/130/65nm), 14–18 weeks at 40nm, 16–20 weeks at 28nm. [reported, same caveat]
- **Indicative pricing (2026, per the broker source, not TSMC/Europractice directly):** 180nm
  ≈€3,000–6,000/mm²; 40nm ≈€6,000–15,000/mm²; 28nm ≈€12,000–14,000/mm² (~$13–16k/mm²); 16nm
  FinFET "significantly higher, quote-only." A typical 2–5mm² prototype at 28nm runs
  **$26,000–$80,000 all-in.** [reported — single non-primary source; TSMC prices are consistently
  quote-only/unpublished everywhere else this was checked, so treat these numbers as
  order-of-magnitude, not authoritative]
- Read: TSMC is the pure capacity owner in this chain and never touches the self-serve interface
  itself — Europractice/MOSIS/CMP are the actual "API" (such as it is) that customers interact
  with. This maps directly onto the "own the substrate, let someone else run the interface" layer
  split CONCEPT.md §7 is already weighing.

### Efabless / OpenMPW / chipIgnite — the open-source shuttle, and a direct counter-pattern

- Efabless ran **chipIgnite**, an MPW shuttle built entirely on **open-source PDKs** — SkyWater
  SKY130 (Google-sponsored, free shuttle access 2020–2023ish) and later GlobalFoundries GF180MCU
  — explicitly trying to do for hobbyists/startups what MOSIS did for universities in 1981, using
  fully open, machine-verifiable design rules and open tooling (OpenLane) instead of licensed
  proprietary PDKs. Worked with 50 academic institutions; 80 commercial designs taped out.
  [confirmed — Electronics Weekly, eeNews Europe]
- **It shut down in March 2025** after failing to close a funding round, despite the technology
  and the open-source-PDK model working exactly as designed. The shutdown stranded in-flight
  customer projects mid-fabrication — most visibly **Tiny Tapeout**, a teaching/hobbyist shuttle
  program riding on chipIgnite, which was left with one batch (TT08) awaiting packaging and
  another (TT09) stuck inside the SkyWater fab with no clear path to delivery. [confirmed —
  Hackster.io, eeNews Europe, Hacker News shutdown-notice thread]
- **Read — this belongs in §9 below:** this is a clean, recent, small-scale counter-pattern
  sitting *inside* the single strongest pro-pattern industry. Even with (a) the best-standardized
  machine-checkable interface of any industry surveyed, (b) prior proof the model works (MOSIS,
  40+ years), and (c) corporate/government subsidy (Google), a shuttle-broker business still died
  on funding — and did so in a way that orphaned in-flight customer runs, which is exactly the
  failure mode a "physical experiments over an API" business has to design against operationally
  (what happens to a customer's in-flight run if the company runs out of money mid-quarter).

## 2. Robotic telescope networks

**Las Cumbres Observatory (LCO) is the single closest match found anywhere in this pass to
"physical experiments, executed by machines, addressable over an API, no human in the loop" as
CONCEPT.md §3 literally defines the product.** It is a real, working, funded, decade-plus-old
counterexample to the "nobody does this" framing — in a different domain (photons, not
molecules), but structurally identical: submit a request over a documented REST API, a global
scheduler autonomously assigns it to hardware, no human touches your specific request, you get
data back. [confirmed]

- **Network scale (design, per the founding paper):** up to 2 × 2m Faulkes telescopes, 17 × 1m
  telescopes, and 23 × 40cm telescopes distributed globally across both hemispheres, explicitly
  built as a network rather than single sites so time-domain targets can be watched continuously
  as the Earth rotates. [confirmed — Brown et al. 2013, arXiv:1305.2437]
- **The API — real, documented, self-serve:** `developers.lco.global` publishes a token-
  authenticated REST API. You POST a "RequestGroup" (target, instrument, timing constraints,
  cadence/dither/mosaic helpers) to `observe.lco.global/api`, poll status (PENDING → COMPLETED /
  CANCELED / etc.), and pull reduced FITS data + metadata back from a separate `archive-api.lco.
  global`. Rate limits are published (archive API: 50,000 calls/24h authenticated, 1,000/24h
  anonymous) — the kind of concrete operational limit you only publish for a real API under real
  load. [confirmed — developers.lco.global]
- **Scheduling — published literature, not a black box:** LCO's scheduler treats the entire
  global network "as a single global entity" — a request specifies a telescope *class* (2m/1m/
  40cm), not a site, and an Integer Linear Programming solver assigns it to whichever compliant
  telescope is actually available, weighted by Time-Allocation-Committee-assigned priority.
  Failed observations (weather, hardware fault) are **automatically rebooked** on the next
  available telescope without human intervention — the one designed exception is "Rapid
  Response" requests, which are allowed to interrupt an already-running observation. Schedule
  regeneration takes "a few minutes" from submission. [reported — synthesized from Lampoudi &
  Saunders, "Telescope Network Scheduling — Rationale and Formalisms" and "An Integer Linear
  Programming Solution to the Telescope Network Scheduling Problem"; direct LCO documentation
  confirms the rebooking/global-entity behavior, not the ILP internals specifically]
  - This is close to a direct, working answer to CONCEPT.md §5's "quorum and correlated failure"
    and "warm pools vs. cold starts" framing — LCO had to solve exactly this, in production, for
    photons instead of pipettes, over a decade ago.
- **Pricing — real, published, two-tier:**
  - Competitive/free tier: standard academic route is a proposal to a Time Allocation Committee
    (TAC), same as any national observatory.
  - **Commercial self-pay tier, published rate card:** 1m telescopes: **$500/hr** for 20–99
    hrs/year (+ $3,500 flat admin fee), dropping to **$450/hr with no admin fee** at 100+
    hrs/year (up to 2,000 hrs/year available network-wide). 0.4m telescopes: **$300/hr**
    (20–99 hrs/yr, +$3,500 admin fee) or flat $300/hr at 100+ hrs/yr (up to 1,000 hrs/year
    available). Time-Critical priority observations carry a **+50% premium**. 2m telescope time
    is explicitly **not for sale**. [confirmed — lco.global/observatory/sales/networktime/]
  - **This is not instant self-serve checkout** — it's a semester-based sales contract (Semester
    A deals close by Dec 1, Semester B by June 1, invoiced at contract approval and each
    subsequent semester start). The commercial motion looks like enterprise cloud reserved-
    capacity purchasing, not a credit-card API signup. **But once under contract, execution is
    fully self-serve and automated** — you interact with the same RequestGroup API as everyone
    else, and no LCO staff touches your individual observation request. This split — sales-
    mediated *access*, fully automated *execution* — is a pattern worth naming on its own (see
    §8).
- **Utilization / users:** not found with confidence. LCO's own FAQ mentions giving "many...
  access to nine [telescopes] for free" for education but gives no usage/utilization numbers;
  no named-customer list or utilization rate was located in the time available. **Gap — flagged,
  not fabricated.** [unverified]
- **Read for §7 below:** the founder's own background is distributed systems (per CONCEPT.md
  §5/§8) — LCO is the single piece of prior art in this whole file that a distributed-systems
  person could read end-to-end and recognize immediately: a real scheduler paper, a real rate-
  limited REST API, a real "reschedule on node failure" story, and a real (if sales-gated) price
  list, all for buying discrete units of physical-instrument time from a third party rather than
  building your own telescope.

## 3. On-demand manufacturing with real APIs

This is the segment with the most direct dollar-and-cents evidence, because two of the four
players are public companies with audited financials, and it's the segment that most directly
answers "is physical-execution-as-a-marketplace a good business" (§10 below draws on this).

### Xometry — public, marketplace model, real published margin

- **Model:** Xometry is a demand-side marketplace — it does not own the manufacturing capacity.
  It takes a buyer's CAD file, quotes instantly (AI-driven pricing engine), and routes the job to
  one of **~5,000 suppliers** in its network. [confirmed — Xometry FY2025 results,
  investors.xometry.com]
- **Scale:** Marketplace segment revenue **$629.6M for full-year 2025**, up 29.6% year over year;
  Q4 2025 marketplace revenue $178M (+33% YoY); **81,821 active marketplace buyers** as of
  2025-12-31, up 20% from 68,267 a year earlier. [confirmed — Xometry FY2025 earnings release]
- **Gross margin — the key number for §10:** total company gross margin **39.1%** for FY2025
  (vs. 39.5% FY2024); the **marketplace segment specifically ran 34.7% gross margin** (vs. 33.5%
  FY2024), improving slightly on the company's account due to AI-driven pricing and a larger
  supplier network. [confirmed — Xometry FY2025 results / SEC 10-K, xmtr-20251231.htm]
- **Read:** this is a real, audited, at-scale example of "verification/matching-as-a-service for
  physical fabrication" — a customer submits a spec, gets a price and a part back, and never
  talks to the factory. It is the most structurally similar precedent to a pure execution
  marketplace found in this whole file. Its gross margin (mid-30s%) is dramatically lower than a
  typical software marketplace (which usually clears 70–90%+ take-rate gross margin), because
  most of the cost is the physical part itself, passed through from the supplier. **A physical-
  fabrication marketplace does not earn software-marketplace economics — it earns something
  closer to a logistics/distribution margin.**

### Protolabs — public, owns its factories, higher margin than Xometry's marketplace

- **Model:** unlike Xometry, Protolabs largely **owns and runs its own factories** (CNC, injection
  molding, 3D printing) rather than routing to a third-party network, though it also has an
  outsourced/network offering (Hubs, acquired 2021) alongside the owned-factory business.
  [confirmed — company FY2025 results]
- **Gross margin:** full-year 2025 non-GAAP gross margin **45.1%**, roughly flat year over year;
  the owned-factory segment specifically ("factory" gross margin) ran **49%**, up 70bps, credited
  to productivity/operational efficiency gains. The company also expanded owned U.S. metal-3D-
  printing capacity in 2025 (new Colibrium Additive M2 printers) in response to domestic demand.
  [confirmed — Protolabs FY2025 results, investors.protolabs.com]
- **Read — the counter-intuitive finding for §10:** owning the factory (Protolabs, ~45–49%
  gross margin) is *more* profitable at the gross-margin line than running a pure matching
  marketplace over someone else's capacity (Xometry marketplace segment, ~35%). This cuts against
  a naive "asset-light marketplace = better margin" assumption that an AWS-style "own the boring
  substrate, let others build on top" thesis (CONCEPT.md §7) might otherwise lean on by analogy
  to software. In on-demand physical fabrication specifically, **owning the capacity captures
  more margin than brokering access to someone else's**, at least at these two companies' current
  scale and mix.

### JLCPCB — real API, hobbyist-to-production pricing, Chinese PCB/assembly giant

- Publishes a real API at **`api.jlcpcb.com`** ("JLCAPI") alongside its instant web quote
  calculator — confirmed to exist and linked from JLCPCB's own help center, though full public
  API documentation (auth model, endpoint list) was not reachable in the time available.
  [confirmed existence, unverified detail]
- Known industry-wide (not independently re-verified here with a primary source in this pass) for
  extremely low prototype PCB pricing (commonly cited around **$2 for 5–10 pieces of a simple
  2-layer board**, scaling with layer count/area/quantity) and fast turnaround (commonly 24–48h
  fabrication before shipping) — flagged **[unverified in this pass]** since a primary-source
  price point wasn't directly captured; treat as widely-reported industry knowledge, not a
  confirmed 2026 figure.

### PCBWay — real API, but access-gated, not open self-serve signup

- Also publishes an online instant-quote calculator (board size, layers, quantity, surface
  finish, turnaround → instant price) and a documented API covering **quotation, order
  placement, and order-status tracking**. [confirmed — pcbway.com/api_cooperation.html]
- **Important nuance:** API access is not open self-serve signup — partners must email a named
  contact for approval before integration. This is a real programmatic interface, but gated by a
  human approval step at onboarding, not a "create an account, get a token, start calling" flow.
  [confirmed]

### Read across all four

The manufacturing-marketplace segment is the one place in this entire file with **audited,
apples-to-comparable gross margins for both the marketplace-model and owned-capacity-model
versions of the same business**, which is exactly the data SYNTHESIS.md's prior research pass
didn't have for anything. It directly informs §10.

## 4. DNA / gene / peptide synthesis

This is explicitly the domain SYNTHESIS.md's original research pass already covered in most
depth (W2 addenda on Enamine, RoboRXN, Chemify) and where it found the closest-but-still-
negative result — Enamine REAL API is catalog/quoting, not execution. Gene synthesis is
adjacent but distinct (make-to-order matter from a digital sequence, not screen-a-library) and
turns out to have the **best-documented true REST APIs found in this entire pass, life sciences
included.**

### Twist Bioscience — real API since 2019, clearest price-per-base trend line found

- **TAPI (Twist API)**, for ordering synthetic genes, oligo pools, and gene fragments, has existed
  since at least **January 2019** — Twist's own press release describes it as letting customers
  "integrate their internal software systems seamlessly with Twist's design and business
  systems." [confirmed — BusinessWire, 2019-01-07]
- **Price-per-base trend — a real curve, not a single data point:**
  - 2019: long genes priced at **$0.15/bp** [confirmed — BusinessWire 2019 release]
  - 2026: Gene Fragments **$0.07/bp**, Clonal Genes **$0.09/bp**, Complex Clonal Genes
    **$0.12/bp** [reported — current Twist pricing pages, via search synthesis, not directly
    fetched]
  - Read: roughly a **2x price decline on standard gene fragments over 7 years**, consistent
    with Twist's founding pitch (silicon-based synthesis, higher information density per chip)
    delivering on a real, ongoing cost curve — genuine "getting cheaper over time" evidence,
    which matters for whether this business shape scales toward commodity pricing the way cloud
    compute did. [inferred trend from the two confirmed endpoints above]

### IDT (Integrated DNA Technologies) — the most modern-looking API found in this entire pass

- **SciTools Plus API**: covers sequence design/analysis (OligoAnalyzer), order creation (via
  cXML), order tracking, and invoice/payment retrieval — i.e., the full quote-to-cash loop, not
  just catalog lookup. Explicitly built for embedding into a customer's own LIMS or procurement
  system. **Uses OAuth authentication and ships Swagger/Postman-explorable documentation** — this
  is the only interface found anywhere in this whole research pass (including the original
  SYNTHESIS.md pass) that looks like a normal modern SaaS developer API. [confirmed —
  idtdna.com/page/products/oem-services/integrations-and-portals/scitools-plus-api, via search
  synthesis]
- Access itself is not pure self-serve signup — onboarding starts with "request a free
  consultation with IDT's integration team" — another instance of the sales-gated-access /
  automated-execution split seen at LCO and PCBWay. [confirmed]

### GenScript — web ordering platform, not a public API; useful as a hard price anchor

- Ordering runs through **GenSmart 2.0**, a web platform (upload sequence, pick a vector, choose
  prep quantity) — no evidence of a public developer API was found for GenScript, unlike Twist
  and IDT. [confirmed re: GenSmart, inferred "no public API" from absence of any reference found]
- **Concrete, flat-rate 2026 pricing (FLASH Gene product, ≤3kb, includes synthesis + cloning +
  4µg plasmid prep):** $89 (1–800bp), $139 (801–1,500bp), $189 (1,501–2,300bp), $339
  (2,301–3,000bp); custom quote above 3kb. Turnaround **4 business days** for FLASH Gene.
  Premium Gene (larger/harder constructs) runs ≈$0.15/bp with 5–9+ day turnaround; GenBrick
  (large constructs, 8–200kb) ≈$0.39/bp, 10+ days. [confirmed — genscript.com]

### Read across the three

Gene synthesis is the strongest life-science instance of "make-to-order matter, ordered
digitally, executed by machines" — flat, published, instant-quote pricing (GenScript), a real
price-per-base cost curve trending down over 7 years (Twist), and the single best-documented true
developer API found anywhere in this pass, in any domain (IDT SciTools Plus). It sits right next
to the domain SYNTHESIS.md already searched (small-molecule/oligo catalog chemistry, Enamine
REAL) and found wanting — the difference is that gene synthesis vendors compete harder on
self-serve digital ordering because the product (a DNA sequence) is *itself* already a string of
bytes with no ambiguity to resolve, unlike a wet-lab protocol or a physical assay. This is a
precondition worth carrying into §8.

## 5. Mail-in / remote big-science instruments

**The clean finding here: there are exactly two access lanes, and they never merge.** Academic
lane = peer-reviewed proposal, free-at-point-of-use, months-long cycle, no self-serve. Industry
lane = quote-on-request commercial contract, faster, but still not self-serve/API — a human sales
process gates entry either way. Once inside either lane, execution can be highly automated. This
pattern repeats across every instrument type checked.

### Synchrotron mail-in crystallography

- **Diamond Light Source (UK):** samples are frozen (~‑190°C), mounted on pins, and shipped in a
  dry dewar ahead of the allocated session — true "mail-in," no travel required. **Access is
  peer-reviewed**: calls for proposals run twice yearly (spring/autumn), reviewed each May/
  October, and all use is governed by "Terms and Conditions for Peer Reviewed Facility User
  Access." [confirmed — diamond.ac.uk]
- **ESRF (France) — the most automated, and the one with an actual paid/commercial lane:**
  - **MASSIF-1 (beamline ID30-A1)** runs a **"fully automated, hands-free" data collection
    service through a queuing system**, including automatic X-ray-based centring to find the
    best diffracting part of a crystal — i.e., a real no-human-in-the-loop execution pipeline for
    a physical measurement, running in production. [confirmed — esrf.fr]
  - **Commercial/industry access is a named, separate product line**: contact an industrial
    services team with desired timeframe, shift count, and experiment type; **pricing is "on
    request"** (quote-mediated, not published/instant); non-specialist or difficult-experiment
    crystallographic expertise is billed separately at **€175/hour**; standard packages include
    "beamline operation assistance from until 10pm," implying a human safety net is still
    standard practice even on the automated line. Schedule runs in 5 blocks/year, published ~6
    weeks ahead. [confirmed — esrf.fr/Industry/book-beamtime/structural-biology-services]
  - Read: ESRF is the single cleanest example in this whole file of "fully automated physical
    measurement, queued and dispatched with no human executing your specific run" *coexisting*
    with "sales-quote-gated commercial access" — the same access/execution split seen at LCO
    (§2) and IDT (§4). The automation solved the physics-and-scheduling problem; it did not
    remove the human sales layer at the door.
- **APS (Advanced Photon Source, Argonne):** not independently re-verified in this pass beyond
  general knowledge that APS uses the same peer-review General User Program model as Diamond;
  **flagged as unverified for this file** — did not reach a primary APS source directly.
  [unverified]

### Cryo-EM national centres

- **NCCAT (National Center for CryoEM Access and Training, NYSBC):** access is via peer-reviewed
  proposal through "Proposal Central," explicitly framed as open/transparent nationwide access —
  same academic-lane pattern as synchrotron beamtime. **No pricing, turnaround, or remote/
  automated-collection details were found** on the page reached. [confirmed re: peer-review
  gating; unverified re: pricing/automation — genuine gap, not fabricated]
- General pattern (not independently re-confirmed per-center in this pass): NIH-funded US cryo-EM
  centers (NCCAT, and the Pacific Northwest Center for Cryo-EM) are understood to run on the same
  grant/peer-review model as synchrotrons, not commercial pay-per-use — consistent with, but not
  independently re-verified against, the pattern found for beamtime above. [inferred from pattern
  consistency, not directly sourced for cryo-EM specifically]

### NMR facilities

- **Not independently reached in this pass.** SYNTHESIS.md's own W4-W5 file already established
  that core-facility HPLC/MS rental is real and published ($4–265/hr) as "strong evidence for a
  rent-not-buy v0" — NMR core facilities are understood to follow the same university-core-
  facility hourly-rate pattern (self-service or staff-run instrument time billed by the hour to
  outside users, published rate cards common at the departmental level), but this file did not
  independently verify an NMR-specific rate card. **Flagged as a gap** — see §11. [unverified in
  this pass; existing repo finding cited for the adjacent HPLC/MS case only]

## 6. Shared nanofab

Thinnest section in this file — the lightest-touch pass, consistent with its position as lowest
priority in the task ordering. What was found still fits the pattern from §5.

- **NSF NNCI (National Nanotechnology Coordinated Infrastructure):** 16 NSF-funded university
  cleanroom/characterization sites plus a coordinating office, explicitly serving "academia,
  small and large companies, and government." [confirmed — nnci.net] **No standardized
  cross-site access procedure, pricing, or turnaround was found at the network level** — each
  site (e.g., Cornell CNF, Stanford SNF, Georgia Tech IEN) runs its own tool-time booking and
  rate card; a specific Cornell CNF rate-card page returned a 404 in this pass and wasn't
  recovered another way. **This is a real gap, not a negative finding** — individual NNCI site
  rate cards are known (from general domain knowledge) to be public and hourly, similar in
  structure to the HPLC/MS core-facility pattern SYNTHESIS.md's W4-W5 already confirmed, but no
  specific number was verified here. [unverified — flagged, not fabricated]
- **imec (Belgium):** access runs through an **Industrial Affiliation Program**, a membership /
  R&D-partnership model dating to **1991** — companies buy into a partnership program rather than
  renting discrete tool-hours through a public rate card. This is structurally different from
  MOSIS/Europractice/LCO/ESRF: it's a standing relationship, closer to a consortium membership
  than a metered API. [confirmed — imec-int.com, via search synthesis] Operationally, imec's
  200mm pilot line runs **24/7 continuous operation under a fully automatic manufacturing
  execution system (MES)** with human operators — i.e., heavily automated execution sitting
  behind a non-metered access model, the inverse combination from ESRF/LCO (automated execution,
  membership-not-metered access rather than quote-per-job). [confirmed] imec is also the anchor
  partner (with CEA-Leti, Fraunhofer, VTT, Tyndall) in the EU's new **NanoIC pilot line**, adding
  100+ tools across five sites over five years — a current, large, live investment in shared
  advanced-node fab capacity. [confirmed — imec press materials, 2026]
- **CEA-Leti (France):** confirmed only as a NanoIC pilot-line partner alongside imec; **no
  independent access-model or pricing detail reached** in this pass. [unverified — gap]
- **ASCENT+ (EU network):** surfaced in search as an EU-funded programme explicitly providing
  external (mostly academic) researchers access to imec/CEA-Leti-class nanoelectronics
  facilities — **not explored further**; flagged as the most promising unexplored lead for anyone
  extending this file. [unverified — named but not investigated]

**Read:** shared nanofab looks like the semiconductor-shuttle pattern's less-standardized cousin
— real external access exists and is decades-old, but it splits between (a) per-tool-hour rental
at the individual-university-site level (probably close to core-facility HPLC/MS pricing, per
the existing repo pattern, unconfirmed here) and (b) standing membership/partnership programs at
the flagship research institutes (imec, CEA-Leti), neither of which is a metered, quote-free,
self-serve API in the way MOSIS/Europractice at least approximate for wafer shuttles.

---

## 7. Does SYNTHESIS.md §1's finding survive?

**Plain answer: mostly, but not intact — and the way it cracks is diagnostic, not a technicality.**

SYNTHESIS.md §1's strongest form of the claim was: "nobody has found a single case of an
external, arms-length, self-serve 'buy physical experiments over an API' transaction, anywhere,
from any supplier, at any price." Scoped to life sciences/chemistry (where the original pass
looked — FutureHouse, Lila, Periodic, Recursion, Insilico, Chemify, RoboRXN, Enamine), that
finding holds up; nothing in this file contradicts it. **Scoped to CONCEPT.md's actual, broader
claim** — physical execution, addressable over an API, no human in the loop, bought arms-length
from a third party — **it does not survive intact. Two things break it:**

1. **Las Cumbres Observatory is a real, working, 15-year-old counterexample to the strong claim.**
   It has a documented REST API, a published ILP-based global scheduler, automatic re-execution
   on failure, and a real (if sales-negotiated) commercial price list for buying discrete units of
   physical-instrument time from a third party — and the *purpose* of that purchase is genuinely
   scientific measurement (point a telescope at a target, get back data that confirms or
   falsifies a prediction), not manufacturing-to-a-known-spec. If "anywhere, at any price, from
   any supplier" is read literally, LCO falsifies it. The honest reading of SYNTHESIS.md §1 is
   that it was never actually a claim about the universe — it was a claim about one industry,
   correctly established for that industry, that got stated in universal language.
2. **The much bigger pattern is that "rent physical execution" is not rare at all — it's a
   massive, normal, multi-billion-dollar-scale commercial category (semiconductor MPW shuttles,
   contract manufacturing, gene synthesis) — but almost all of it is fabrication-to-a-fully-
   specified-design, not experiment-to-test-an-open-hypothesis.** A chip design that has passed
   DRC/LVS is not a hypothesis anymore — it's a verified specification, and the fab's job is
   pure, low-ambiguity execution. Same for a CAD file sent to Xometry, or a DNA sequence sent to
   Twist: all the ambiguity-resolution happens on the buyer's side, before the request ever
   crosses the interface. What CONCEPT.md is actually proposing — submit an *underspecified
   scientific question*, have the machine (or an LLM in front of it) resolve it into an
   executable, verified protocol, run it, and return a result whose *correctness* the buyer can
   trust without having been present — has no clean precedent anywhere in this file except LCO,
   and even LCO's "hypothesis" (point here, expose this long, at this cadence) is far more fully
   specified going in than "test whether this molecule binds this target."

**What the original research pass's scope missed, concretely:** it never looked outside biology/
chemistry-adjacent AI-for-science companies, so it never saw (a) that "rent, don't build"
physical capacity is completely normal and has been for 45 years, just for a different category
of physical work (specified fabrication, not open-ended experimentation); (b) that the one
domain-agnostic hit (LCO) is subsidized/philanthropic-adjacent in its capital structure, not a
pure commercial venture, which is itself an important data point about what capital structure
this shape of business may need (§9, §10); and (c) that the reason the "experiment" version of
this pattern is unfound is not obviously "the market doesn't want it" — it may be closer to
**"nobody has yet built the DRC-equivalent for a wet-lab protocol,"** which is exactly
SYNTHESIS.md's own K2 finding (§3: LLM protocol translation is real but "plausible-but-wrong,"
no committee standard has bench adoption) restated from a different angle. **This file's research
converges with, and sharpens, CONCEPT.md §6's own thesis: trust/verification, not the API or the
robots, is the actual gap** — every strong "rent, don't build" precedent found here had the
verification problem solved *before* the rental marketplace could exist, not after.

## 8. The preconditions pattern

Extracted across all six industries in §1–6, then scored honestly against the lab/experiment case
CONCEPT.md describes. **This table is the single most load-bearing output of this file** — read
it before the summary.

| # | Precondition (had to be true before renting beat building) | Where it shows up | Status for "verification-as-a-service for physical claims" |
|---|---|---|---|
| 1 | **The request is fully specified and machine-checkable before it crosses the interface** — the buyer resolves all ambiguity, the seller just executes and verifies conformance. | DRC/LVS against a PDK (MOSIS/Europractice/TSMC); a CAD file + material spec (Xometry/Protolabs/JLCPCB); an exact base sequence (Twist/IDT/GenScript); RA/Dec + exposure + instrument config (LCO); a pre-grown, pre-frozen crystal (Diamond/ESRF mail-in). | **Not met.** No DRC-equivalent exists for a wet-lab protocol. SYNTHESIS.md's own W3 finding: LLM protocol translation works but fails "plausibly-but-wrong" (omitted steps, wrong parameters) — the field cannot yet machine-verify that a submitted protocol means what the submitter thinks it means. |
| 2 | **Verifying the output is cheap/fast/automatable relative to the cost of running the job.** | DRC/LVS is sub-second software against a $10K–$500K wafer run; a telescope pointing/tracking check is automatic; a gerber-file check is automatic. | **Not met — this is CONCEPT.md §6's own thesis.** A miscalibrated pipette or a bad reagent lot is not machine-detectable today. Nobody sells the trace/verification layer (SYNTHESIS.md §6). |
| 3 | **Demand is poolable** — many small, similarly-shaped requests that batch efficiently onto shared infrastructure. | Many designs per shared wafer (MOSIS); many observation requests per shared telescope-hours queue (LCO); many parts across a 5,000-supplier network (Xometry). | **Partially met, narrowly.** Real for core-facility HPLC/MS and contract electrochemistry (SYNTHESIS.md W4-W5, W4-addendum) — but not established for general wet-lab protocols, which are far less standardized in shape than a GDSII file or a base sequence. |
| 4 | **Minimum efficient scale of the capacity is far above what an individual buyer could themselves own** — forecloses "just build it" as a live alternative. | A leading-edge fab or a globally-distributed telescope network is uneconomic/impossible for a single design house or university to own. | **Not met — a real disanalogy.** SYNTHESIS.md's own W4-W5 finding: an Opentrons OT-2/Flex liquid handler costs $10–31K and is easily ownable by a single lab. The "just buy it" alternative that doesn't exist for chip fabs or telescope networks is genuinely available to most of this thesis's likely early customers. |
| 5 | **A neutral, often subsidized, pre-existing standard-setter defined the interface before a commercial marketplace tried to monetize it.** | Mead-Conway design rules (Caltech/DARPA, published as a textbook) predate MOSIS's marketplace; LCO's scheduler is published, peer-reviewed literature; Europractice is an EU-consortium. | **Not met.** No committee protocol standard (Autoprotocol, LabOP/PAML) has real adoption (SYNTHESIS.md W3). Opentrons' open Python API and Allotrope/ASM are the closest nascent moves, and both are commercial/vendor-driven, not neutral-broker-driven. |
| 6 | **High-volume, repeat demand from the same class of buyer, sustained over time**, not one-off purchases. | Chip designers order shuttle runs every product cycle; astronomers need cadenced/repeat observations no single telescope can offer; every molecular biology lab orders genes constantly. | **Unknown — this is K1, still the plan's single highest-leverage open question** (SYNTHESIS.md §2, §11 item 1). Nothing in this file resolves it; it remains a professor-meeting question, not a desk-research one. |
| 7 | **The broker/marketplace layer itself is backed by capital with a timeline that matches a capital-intensive, thin-margin infrastructure business** — not pure venture-return-timeline capital. | MOSIS: DARPA/CHIPS-Act, university-hosted. Europractice: EU consortium. LCO: philanthropic-endowment-backed (Wayne Rosing) plus commercial revenue. imec: 1991-era institutional R&D-partnership model, not VC. | **Unresolved / a real strategic choice CONCEPT.md §8 hasn't made yet.** Every durable "rent, don't build" broker found in this file that is *not* Xometry/Protolabs/gene-synthesis (i.e., every one with LCO/MOSIS-shaped economics) runs on patient, often public or philanthropic capital — see §9 and §10. |

**Score, in one line: roughly 1 of 7 preconditions clearly met (poolability, narrowly, in specific
sub-domains), 1 unknown (demand volume — the plan's own open K1), and 5 clearly unmet.** That is
not a reason the thesis is wrong — CONCEPT.md's own Claim 2 is explicitly a bet that an LLM can
newly satisfy precondition #1, and Claim 1 is explicitly a bet that precondition #6 has newly
become true. But it does mean the analogues in this file are evidence *for the shape of the
business once the preconditions are met*, not evidence that the preconditions are already met
today.

## 9. The counter-pattern — where renting atoms was tried and failed

Two clean failures were found, in two different industries, and they fail for related but
distinguishable reasons — both worth holding next to each other.

**Efabless / OpenMPW / chipIgnite (semiconductors, this file's own finding, §1 above).** This is
the sharpest counter-pattern in the whole file precisely *because* it sits inside the strongest
pro-pattern industry. Efabless had essentially everything §8's checklist asks for: the best-
standardized, fully open-source machine-checkable interface of any industry surveyed (open PDKs —
SkyWater SKY130, GF180MCU), 40+ years of proof the broker model works (MOSIS), and real
short-term subsidy (Google-sponsored free shuttles). It still **shut down in March 2025** after
failing to close a funding round — despite real, apparently-growing demand (50 academic
institutions, 80 commercial tapeouts) — and the shutdown **stranded in-flight customer work**:
Tiny Tapeout's TT08 batch sat awaiting packaging and TT09 sat stuck inside the SkyWater fab with
no clear path to delivery. **Lesson:** meeting every technical/interface precondition does not
protect a rent-the-atoms broker from an ordinary startup-funding failure — and when a physical-
execution broker fails, the failure mode is categorically worse than a SaaS company shutting
down, because customers have real, non-returnable work-in-progress physically located inside a
facility they don't own and, once the company is gone, can't get to.

**Strateos, formerly Transcriptic (biology — already in this repo's W1-graveyard.md, cross-
referenced here rather than re-researched).** The other clean broker-model failure: a centralized,
shared, queue-into cloud lab that publicly announced in April 2023 it was pivoting "to Focus on
Customer Demand for On-Site Cloud Labs" — i.e., abandoning the rent model for a build-it-for-you-
on-your-own-premises model, a first-party admission that the shared-broker version didn't have
enough buyers. Where Efabless failed on *capital* despite apparently real demand, Strateos failed
on *demand* despite working technology — two different failure causes converging on the same
outcome (the broker/rental layer doesn't survive), in two unrelated industries.

**The pattern across both:** the industries where the broker model has survived for decades
(MOSIS, Europractice, LCO, imec) are **not run as venture-scale growth businesses** — they run on
government contracts, university hosting, EU-consortium funding, or philanthropic endowment.
Every for-profit, venture-funded attempt at the identical broker role found in this pass
(Efabless in chips; Strateos/ECL in biology, per the existing repo research) has either died or
is "surviving but capital-inefficient and slow-growing" (SYNTHESIS.md's own read on ECL). **This
is a real, cross-industry signal that "rent the atoms, as a broker, for a fee" may structurally
want patient/public/institutional capital rather than venture capital** — which bears directly on
SYNTHESIS.md's open decision D2 ("company or long research project?," §10) and on CONCEPT.md
§7's "AWS bet" framing: AWS itself was built inside a company with enormous non-venture internal
capital (Amazon's retail cash flows) patient enough to fund years of infrastructure capex before
the cloud business was profitable — not analogous to a seed-stage startup's capital structure at
all.

## 10. The margin question

Three real, audited-or-filed companies give a direct answer to "what gross margin does this
business shape actually earn," plus two important non-answers (LCO, MOSIS) that show why the
question is easy to answer wrong.

| Company | What it actually sells | Gross margin | Trend |
|---|---|---|---|
| **Xometry** (marketplace segment) | Matches buyer CAD files to a ~5,000-supplier fabrication network; owns none of the capacity | **34.7%** (FY2025), 33.5% (FY2024) | Improving slowly (+1.2pt) |
| **Xometry** (total company) | Marketplace + some owned/"Supplied" capacity blended | **39.1%** (FY2025), 39.5% (FY2024) | Roughly flat |
| **Protolabs** (factory segment) | Owns and runs its own CNC/injection-molding/3D-printing factories | **49%** (FY2025) | Improving (+0.7pt), credited to productivity gains |
| **Protolabs** (total company, non-GAAP) | Owned factories + Hubs (outsourced network, acquired 2021) blended | **45.1%** (FY2025) | Roughly flat |
| **Twist Bioscience** (total company, GAAP) | Owns its own silicon-based DNA synthesis manufacturing | **50.7%** (FY2025), up from **42.6%** (FY2024) | **Improving fast (+8.1pt in one year)** — but company is explicitly still GAAP loss-making at the net line |

**Reading these together, two findings matter more than any single number:**

1. **Owning the capacity beats brokering someone else's, on gross margin, in every comparable
   pair found.** Protolabs' owned-factory segment (49%) beats Xometry's pure-marketplace segment
   (34.7%) by ~14 points. Twist — fully vertically integrated, owns its manufacturing outright —
   posts the highest margin of the three (50.7%) and is improving fastest. **This cuts directly
   against a naive version of CONCEPT.md §7's "AWS bet"** (own the boring substrate, publish the
   API, take a cut, let other people's agents get rich on top): that framing implicitly assumes
   brokering is the higher-margin, better position, the way it clearly is in cloud compute (AWS's
   own margins dwarf what a colocation reseller earns). **In physical fabrication, the evidence
   in hand says the opposite: owning captures more margin than brokering.** This is a real, if
   narrow (three-company), data point the repo did not have before.
2. **None of these numbers are software-marketplace economics, regardless of ownership model.**
   34–51% gross margin is a solid, real, industrials/advanced-manufacturing margin profile — not
   the 70–90%+ gross margins that justify software-style valuation multiples. **If this thesis
   needs software-style margins to be fundable at venture scale, the fabrication-marketplace
   comparables say it won't get them** — this business shape, done well, looks like a good
   industrial company, not a good software company, at the gross-margin line. That doesn't kill
   the thesis (Xometry and Twist are both real, large, going-concern public companies), but it's
   a straight answer to "is this a good business" at the unit-economics level, independent of
   whether the demand question (K1) resolves favorably.

**The two numbers that are NOT commercial margin evidence, even though they look like the
strongest analogues (§7, §8):** LCO's price list ($450–500/hr for 1m telescope time) is real, but
LCO itself is not proof this shape clears healthy commercial margins — its capital structure is
philanthropic-endowment-backed, and no cost-of-service or margin figure was found or is likely to
be public, because margin isn't the objective function it's optimized for. Same for MOSIS
(DARPA/CHIPS-Act-funded, university-hosted) — 45 years of operation prove the *technical and
operational* model works indefinitely; they prove nothing about whether the same activity clears
a commercial margin bar, because neither was ever required to. **Anyone citing LCO or MOSIS as
"proof this is a good business" is equivocating between two different claims — proof it works
operationally, versus proof it earns money — and this file's evidence says those are answered by
completely different companies (LCO/MOSIS for the first, Xometry/Protolabs/Twist for the
second).**

---

## 11. Coverage and gaps

**Reached solidly (primary or near-primary source, cross-checked where possible):** MOSIS history
and standardization mechanism; Europractice 2026 published price list; Efabless/OpenMPW shutdown
and its cause; the existence and shape of LCO's API, scheduler literature, and commercial rate
card; Xometry and Protolabs gross margins direct from earnings releases/10-K; Twist Bioscience's
API existence, price-per-base trend, and gross margin trend; GenScript's flat-rate pricing;
Diamond's peer-review gating; ESRF's dual academic/commercial access lanes and MASSIF-1
automation; the broad shape of imec's membership model.

**Explicitly not reached, or reached thin — named rather than papered over:**

- **MOSIS 2.0 current commercial pricing and turnaround** — the current site routes all pricing
  to a contact form; no number found for what a run costs today, only historical (1980s) figures.
- **TSMC's own pricing, from a primary source** — every direct route (Europractice, TSMC) returns
  "quote on request." The only numbers found came from a single commercial shuttle-broker site
  (vlsishuttle.com), flagged [reported] inline, not confirmed independently.
- **JLCPCB and PCBWay's actual API documentation** (auth model, endpoint list, rate limits) —
  existence confirmed for both, contents not reached. PCBWay's exact standard-order pricing
  (e.g., $/board at a given quantity/spec) was not captured, only that an instant-quote calculator
  exists.
- **GenScript API** — no public developer API was found (ordering is via the GenSmart web
  platform), but this is an absence-of-evidence finding, not a confirmed "GenScript has no API."
- **Peptide synthesis specifically** — the task named this alongside DNA/gene synthesis; this file
  did not reach any peptide-synthesis vendor (e.g., Bachem, PolyPeptide Group, CEM, Vibrant) at
  all. **Full gap**, not attempted due to time/budget, not because nothing was found.
- **LCO utilization rate and named customer/institution list** — not found; only the general
  claim of free access for some education programs.
- **The LCO scheduler's algorithmic internals** — characterized via search-engine synthesis of
  paper abstracts (Lampoudi & Saunders), not by directly reading the papers full-text. Treat the
  "ILP, weighted by TAC priority" description as [reported], not [confirmed] from primary text.
- **APS (Advanced Photon Source)** — not independently reached at all; included in §5 only as an
  explicitly [unverified] general-knowledge claim about following Diamond's peer-review pattern.
- **Cryo-EM pricing, turnaround, and remote/automated-collection status** — NCCAT's peer-review
  gating was confirmed; nothing else about it was. The Pacific Northwest Cryo-EM Center was never
  checked at all.
- **NMR core facilities** — zero primary sources reached; this entire sub-section rests on
  pattern-inference from SYNTHESIS.md's own already-confirmed HPLC/MS finding, not new evidence.
- **NNCI site-level pricing** — the network-level page carries no pricing; the one specific site
  page attempted (Cornell CNF) 404'd and wasn't recovered another way. No NNCI site's actual rate
  card was seen in this pass.
- **CEA-Leti's own access model and pricing** — appeared only as an imec/NanoIC partner, never
  independently reached.
- **ASCENT+**, the EU nanoelectronics access network — surfaced once in search results as
  plausibly the most relevant unexplored lead for shared nanofab access, and was not followed up.
  Flagged explicitly for anyone extending this file.
- **Market-scale totals** (e.g., total addressable revenue of the MPW-shuttle industry, or of gene
  synthesis as a category) were not compiled anywhere in this file — every figure above is
  company- or program-specific, not a market-sizing exercise.

**Methodological caveats that apply across the whole file:** several WebFetch calls hit
JavaScript-rendered or otherwise thin-content pages (MOSIS 2.0, PCBWay, IDT) and returned less
than the live page likely contains — absence of a detail in this file sometimes reflects a tooling
limit, not necessarily the detail's absence from the source. `mosis.com` itself no longer resolves
(DNS failure) — MOSIS's current web presence is entirely under `mosis2.com`, worth knowing if
anyone rechecks this. The WebSearch budget for this task (~12 calls) was modestly exceeded (13–14
calls used) because the last two searches (Twist's gross margin trend, imec's access model)
materially changed §9/§10's conclusions and were judged worth the overage; no further searches
were run after that.

---

## Sources

**Semiconductor shuttles**
- [MOSIS — Wikipedia](https://en.wikipedia.org/wiki/MOSIS) — accessed 2026-09-09
- [MOSIS semiconductor service — DARPA innovation timeline](https://www.darpa.mil/about/innovation-timeline/mosis-semiconductor-service) — accessed 2026-09-09
- [MOSIS: The 1980s DARPA "Silicon Broker" — Good Science Project](https://goodscienceproject.org/articles/mosis-the-1980s-darpa-silicon-broker/) — accessed 2026-09-09
- [The vision of MOSIS 2.0 — USC Viterbi](https://viterbischool.usc.edu/news/2024/06/the-vision-of-mosis-2-0/) — accessed 2026-09-09
- [MOSIS 2.0 — About Us](https://www.mosis2.com/about-us) — accessed 2026-09-09
- [EUROPRACTICE — Schedules & Prices 2026](https://europractice-ic.com/schedules-prices-2026/) — accessed 2026-09-09
- [TSMC MPW Schedule 2026 — VLSIShuttle](https://www.vlsishuttle.com/en/mpw/tsmc-mpw-schedule-2026) — accessed 2026-09-09 [non-primary broker source, flagged inline]
- [Efabless marks chip manufacturing milestone — Electronics Weekly](https://www.electronicsweekly.com/news/research-news/efabless-marks-chip-manufacturing-milestone-2024-07/) — accessed 2026-09-09
- [Tiny Tapeout hit as eFabless closes — eeNews Europe](https://www.eenewseurope.com/en/tiny-tapeout-hit-as-efabless-closes/) — accessed 2026-09-09
- [Open Source Silicon Project Tiny Tapeout Hits Trouble as Efabless Shuts Its Doors — Hackster.io](https://www.hackster.io/news/open-source-silicon-project-tiny-tapeout-hits-trouble-as-efabless-shuts-its-doors-9ac7fab1649d) — accessed 2026-09-09
- [Efabless – Shutdown Notice — Hacker News discussion](https://news.ycombinator.com/item?id=43222168) — accessed 2026-09-09

**Robotic telescope networks**
- [Las Cumbres Observatory API documentation](https://developers.lco.global/) — accessed 2026-09-09
- [LCO — Observatory overview](https://lco.global/observatory/) — accessed 2026-09-09
- [LCO — Network Time (sales/pricing)](https://lco.global/observatory/sales/networktime/) — accessed 2026-09-09
- [LCO — Scheduling](https://lco.global/observatory/scheduling/) — accessed 2026-09-09
- [LCO — Observing FAQ](https://lco.global/education/observing/faq/) — accessed 2026-09-09
- [Brown et al., "Las Cumbres Observatory Global Telescope Network," arXiv:1305.2437](https://arxiv.org/abs/1305.2437) — accessed 2026-09-09
- [Lampoudi & Saunders, "Telescope Network Scheduling — Rationale and Formalisms" — Semantic Scholar](https://www.semanticscholar.org/paper/Telescope-Network-Scheduling-Rationale-and-Lampoudi-Saunders/94bdc5e4a9a5975b7cd1115147bfe4ca91d03d24) — accessed 2026-09-09 [abstract-level, not full text]

**On-demand manufacturing**
- [Xometry — Reports Record Fourth Quarter and Strong Full Year 2025 Results](https://investors.xometry.com/news-releases/news-release-details/xometry-reports-record-fourth-quarter-and-strong-full-year-2025) — accessed 2026-09-09
- [Xometry, Inc. — Form 10-K FY2025 — SEC EDGAR](https://www.sec.gov/Archives/edgar/data/1657573/000119312526066959/xmtr-20251231.htm) — accessed 2026-09-09
- [Protolabs — Financial Results for the Fourth Quarter and Full Year 2025](https://investors.protolabs.com/node/13241/pdf) — accessed 2026-09-09
- [JLCPCB — PCB Price help article](https://www.jlcpcb.com/help/article/pcb-price) — accessed 2026-09-09
- [JLCPCB — What is JLCAPI](https://jlcpcb.com/help/article/what-is-jlcapi) — accessed 2026-09-09
- [PCBWay — API Cooperation](https://www.pcbway.com/api_cooperation.html) — accessed 2026-09-09

**DNA/gene synthesis**
- [Twist Bioscience Enhances Genes Product Offering... Offers Access to Its API — BusinessWire, 2019-01-07](https://www.businesswire.com/news/home/20190107005466/en/Twist-Bioscience-Enhances-Genes-Product-Offering-with-Longer-Genes-and-Offers-Access-to-Its-Application-Programming-Interface) — accessed 2026-09-09
- [IDT — SciTools Plus API for Nucleic Acid Design](https://www.idtdna.com/page/products/oem-services/integrations-and-portals/scitools-plus-api) — accessed 2026-09-09
- [GenScript — Gene Synthesis](https://www.genscript.com/gene_synthesis.html) — accessed 2026-09-09
- [Twist Bioscience Corp — Form 8-K FY2025 exhibit — SEC EDGAR](https://www.sec.gov/Archives/edgar/data/1581280/000158128025000020/twst-20250930xex991.htm) — accessed 2026-09-09

**Big-science instruments**
- [Diamond Light Source — Applying for Beamtime](https://www.diamond.ac.uk/Users/Apply-for-Beamtime.html) — accessed 2026-09-09
- [Diamond Light Source — Peer Review](https://www.diamond.ac.uk/Users/Apply-for-Beamtime/Peer-Review.html) — accessed 2026-09-09
- [ESRF — Structural Biology industry/commercial services (incl. MASSIF-1)](https://www.esrf.fr/Industry/book-beamtime/structural-biology-services) — accessed 2026-09-09
- [NCCAT — National Center for CryoEM Access and Training](https://nccat.nysbc.org/) — accessed 2026-09-09

**Shared nanofab**
- [NNCI — National Nanotechnology Coordinated Infrastructure](https://www.nnci.net/) — accessed 2026-09-09
- [imec — press materials on Industrial Affiliation Program / NanoIC pilot line](https://www.imec-int.com/en/press/imec-inaugurates-nanoic-pilot-line-accelerating-innovation-sub-2nm-systems-chip) — accessed 2026-09-09 [via search synthesis, not directly fetched]

**Cross-referenced from the existing repo (not re-researched here)**
- SYNTHESIS.md §1, §2, §3, §4, §5, §6, §10, §11 — this repo, compiled 2026-09-07
- W1-graveyard.md (Strateos pivot, ECL status) — this repo
- W4-W5-domain-hardware.md (Opentrons pricing, HPLC/MS core-facility rates) — this repo
