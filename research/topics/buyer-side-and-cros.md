# Buyer-Side and CRO Landscape — Mapping Demand for Outsourced Physical Experiments

Desk research answering the demand-side mirror of SYNTHESIS.md §1's core finding. That finding —
"nobody has found a single case of an external, arms-length, self-serve 'agent buys physical
experiments over an API' transaction" — was built entirely from the supply side (AI-for-science
companies, cloud labs, CRO technology). This file starts from the buyer: pharma, biotech, and
academia already spend heavily on outsourced experimentation (CRO industry ~$80–93B, MARKET-SIZING.md
§3). The question is not whether labs rent capacity — they do, constantly — but whether that
renting has ever been programmatic, self-serve, and API-addressable, and if not, why not
(availability vs. sociology vs. procurement structure).

Task framing (2026-09-09): CONCEPT.md, SYNTHESIS.md §1, MARKET-SIZING.md §3 read as context.
Continuation of a prior run that was interrupted; one carried-over finding to reverify: Scientist.com
was reportedly acquired by GHO Capital Partners in late 2025.

Status: IN PROGRESS — sections filled incrementally. TODO markers show what's not yet done.
Confidence markers inline: [confirmed] (primary source, direct), [reported] (secondary/press,
credible), [inferred] (reasoned from adjacent facts, not stated directly), [unverified] (found but
could not cross-check).

---

## Bottom line up front

TODO — write last, after all sections below are filled.

---

## 1. Where the latency actually goes (procurement path)

The repo's product is latency. This is the demand-side test: for a real outsourced experiment
today, how much of the wall clock is procurement/paperwork versus physics.

**Hard numeric decomposition (weeks-in-procurement vs. weeks-on-bench, by named source) turned
out not to exist publicly** — this was searched directly (CRO MSA negotiation time, preclinical
CRO study timelines, biotech vendor-selection speed) and no source, including specialized
procurement-consulting blogs, publishes concrete week/month figures. What's consistently
available instead is **structural, qualitative agreement on where the delay sits** — from primary
sources on both the marketplace side (Science Exchange, who exist specifically to sell against
this delay) and the procurement-consulting side (independent of Science Exchange/Scientist.com).
Treat §1.4's numbers as order-of-magnitude framing, not audited figures.

### 1.1 Big pharma procurement path

**Who decides:** bench scientist or program lead identifies the need and (per the vendor-selection
literature below) forms a cross-functional technical team; a separate procurement/sourcing or
vendor-management function owns contracting. These are different organizational functions using
different systems — this split is itself named as a root cause of delay, not just a formality.
[confirmed pattern description, [Science Exchange blog — "Why Outsourced Preclinical Studies Take
So Long to Start"](https://www.scienceexchange.com/blog/outsourced-preclinical-studies-delays),
accessed 2026-09-09]

**The four gating steps, in sequence, each owned by a different function and "started from zero"
even for a familiar supplier** [confirmed, same source, direct quote]:
1. Confidentiality/non-disclosure agreement
2. Master services agreement — for regulated (GLP/GxP) work, scoped accordingly
3. Study-specific statement of work
4. Qualification review (vendor/quality qualification — audits, certifications)

**The headline claim, quoted directly because it is the single sharpest demand-side statement of
this repo's own thesis found anywhere in this research pass:** *"Sourcing the right lab takes
days. Getting to a started study takes months."* [confirmed, direct quote, Science Exchange blog,
accessed 2026-09-09] No numeric month-count is given. Science Exchange's own claimed fix (§2.2)
is a **6.5x reduction in supplier-onboarding time and a >50% reduction in contracting-cycle time**
via their platform — i.e., even the vendor whose entire business is selling against this delay
claims *compression*, not elimination, and the "after" state is still measured in a shortened
version of the same MSA/SOW/qualification process, not an instant checkout.

**Minimum order sizes:** not disclosed publicly by any CRO or marketplace found in this pass.
[gap — see Coverage and gaps]

### 1.2 Biotech startup procurement path

Same four-gate structure applies — CROs do not appear to run a lighter contracting process for
smaller customers; if anything the literature says the opposite. **Startups are structurally
worse-positioned to move fast through this process, not better:**

- A specialized cottage industry of biotech-vendor-procurement consultants exists (Seuss+, and
  others found in this search) whose entire pitch is that startups "often lack the internal
  bandwidth or pattern recognition required to design and run maximally effective RFPs for CRO or
  CDMO engagements, and mistakes made at this stage are among the most expensive and difficult to
  unwind." [confirmed, [Medium/Seuss+ — "Cost-Effective Vendor Selection: A Formalized Process for
  Biotechs"](https://medium.com/@seussplus/cost-effective-vendor-selection-a-formalized-process-for-biotechs-97af03869b0c), accessed 2026-09-09] The existence of this consulting niche is itself
  a data point: procurement friction is real enough, and general-purpose enough, to support paid
  specialists whose only job is shortening it.
- The standard biotech vendor-selection sequence described: internal planning + cross-functional
  scoring team → identify candidate vendors (via awareness/prior experience/networking) →
  shortlist 4–5 vendors → send RFP → evaluate → negotiate/contract. [confirmed, same source
  family, [ramarketingpr.com — "Unveiling the biotech vendor selection process"](https://www.ramarketingpr.com/insights/biotech-vendor-selection-process/), accessed 2026-09-09] This is
  the RFP process, run by a company with no dedicated procurement department — the bench
  scientist or a small operations team is doing sourcing, contracting, and technical evaluation
  simultaneously, with less negotiating leverage than a pharma vendor-management office and no
  MSA-in-place shortcut for a first engagement with a new CRO.
- Net effect, [inferred] from the above rather than directly stated by one source: a startup's
  *decision* latency may be lower (no internal committee bureaucracy, one person can say yes) but
  its *execution* latency through the CDA→MSA→SOW→qualification chain is likely comparable or
  worse than pharma's, because it is doing so with less staff, less template paperwork already on
  file, and less priority in a CRO's queue than a large repeat pharma customer.

### 1.3 Academic lab procurement path

Least documented of the three, and structurally different (see §6 for the funding-source
dimension of this same question). From this repo's own existing research (not re-derived here):
Weizmann's core facilities have a named "outside users" path, but booking for external
users — which would include a company, and by extension the equivalent of a PI purchasing from
an external for-profit vendor in the other direction — is **explicitly manual**: contact the
specific facility unit directly by phone, obtain an active service agreement, submit an order
form; a **20% handling surcharge is added in lieu of VAT** for external billing.
[confirmed, previously researched, [W8-academic-access.md](../W8-academic-access.md) §1] No
rate card or turnaround-time commitment was reachable in that prior pass, by three independent
routes. This is consistent with the pharma/biotech pattern above — human-mediated, form-based,
per-request — but for academia the more decisive gate is upstream of process speed entirely: **can
the PI legally spend the grant money on a for-profit (and possibly foreign) vendor at all** — see
§6, which is the actual academic bottleneck, not queueing.

### 1.4 Wall-clock decomposition: procurement / queue / bench / reporting

No source found publishes a clean numeric split across these four buckets for a typical
discovery-stage outsourced experiment. What can be stated with the confidence tags below:

| Bucket | What's actually known | Confidence |
|---|---|---|
| Procurement (CDA → MSA → SOW → qualification) | "Months," explicitly contrasted against "days" to identify the right supplier. Compressible ~6.5x (onboarding) / ~2x (contracting) by a dedicated platform, per the vendor best positioned to know. | [confirmed] qualitative, [unverified] as exact multiple applied to real customers vs. marketing claim |
| Queue (waiting for the CRO's instrument/staff time once contracted) | Not separately quantified anywhere found. CONCEPT.md's own framing (§4, Claim 3) asserts this is "usually the majority" of a loop's time for in-house work; no external source confirms or denies this specifically for *outsourced* CRO work. | [inferred/unverified] |
| Bench (the actual experiment) | Domain-specific; see MARKET-SIZING.md and W4-W5-domain-hardware.md for physics-floor timing in electrochemistry specifically. Not re-derived here. | out of scope for this file |
| Reporting (data → interpretable result back to the buyer) | Not found publicly quantified by any CRO or marketplace in this pass. | [gap] |

**The one clean, load-bearing takeaway:** every source touching this question — independently, on
both the marketplace-vendor side and the procurement-consultant side — agrees the bottleneck is
the *paperwork/qualification* stage, not the bench. This is the demand-side mirror of CONCEPT.md
§4 Claim 3, and it survives contact with real industry sources. What it does **not** show is
whether an API removes this delay or merely relocates it — Scientist.com's own API stops exactly
at order-submission (§2.1) and still requires human account approval, and Science Exchange's own
claimed fix is a platform + concierge team, not the removal of CDA/MSA/SOW/qualification as legal
and quality-compliance requirements. **The paperwork exists for real reasons (IP protection, GLP
quality assurance, liability allocation) that an API does not obviously dissolve** — worth stating
plainly rather than assuming latency here is pure, deletable overhead the way CONCEPT.md §4
frames overhead in the *in-house* case.

---

## 2. Experiment marketplaces: Scientist.com and Science Exchange

The two existing "buy an experiment" marketplaces — the most direct comparables to this repo's
business model. Neither appears in prior research (Science Exchange appears only in its
Reproducibility Project: Cancer Biology role in W6-reproducibility.md, not as a marketplace
business).

### 2.1 Scientist.com

**Founded 2007 as "Assay Depot"** by Kevin Lustig (PhD, CEO), Chris Petersen, and Andrew Martin;
first public marketplace launched September 2008; rebranded Scientist.com in the late 2010s.
Launched private marketplaces for Pfizer and AstraZeneca in 2011–2012 — enterprise/private-label
from very early. HQ Solana Beach, California. [confirmed, [Wikipedia](https://en.wikipedia.org/wiki/Scientist.com_(company)) — accessed 2026-09-09]

**Funding — small relative to Science Exchange:** $1.8M family-and-friends (Oct 2007), $1.7M
(June 2011, Hollywood producer Jack Giarraputo and associates), $3.4M (March 2014, Bootstrap
Ventures), $24M Series-style round (May 2017, Leerink Transformation Partners + 5AM Ventures,
Heritage Provider Network participating). Total disclosed ≈ $30.9M — well under half of Science
Exchange's $77.6M. [confirmed, Wikipedia] Acquired three adjacent companies 2020–2021
(HealthEconomics.Com, InsideScientific, Notch8), expanding into data/services beyond pure
marketplace matching. [confirmed, Wikipedia]

**GHO Capital Partners acquisition — carried-over finding from the prior run, now independently
reverified: correct.** Agreement announced 2025-09-16; deal closed 2025-11-20. GHO Capital is a
London-based healthcare-specialist PE investor. Deal price undisclosed. Scientist.com continues
operating from Solana Beach under its existing executive team. [confirmed — [Ropes & Gray](https://www.ropesgray.com/en/news-and-events/news/2025/09/gho-capital-partners-enters-agreement-to-acquire-ai-powered-r-d-orchestration-platform-scientist-com), [GHO Capital](https://ghocapital.com/updates/gho-capital-acquires-scientist-com-the-leading-ai-powered-rd-orchestration-platform/), [BusinessWire](https://www.businesswire.com/news/home/20251120289047/en/Scientist.com-Completes-Acquisition-by-GHO-Capital-Partners-to-Accelerate-Global-RD-Orchestration) — accessed 2026-09-09]

**Scale at acquisition (self-reported, not independently audited):** AI "trained on $3B+ in
scientific procurement activity," 130+ global biopharmaceutical company clients (incl. Sanofi,
Pfizer, Bayer, Novartis — and, notably, **Charles River**, a CRO itself, as a customer of the
marketplace), 6,000+ supplier network. Positioned as "the leading AI-powered R&D orchestration
platform." No revenue or GMV figure disclosed anywhere found. [reported — company/deal-press
self-description, [scientist.com](https://www.scientist.com/), GHO press release]

**It has a real, documented API — this is the single most on-point finding in this file.**
[scientist-hq.github.io/scientist_api_docs](https://scientist-hq.github.io/scientist_api_docs/)
[confirmed, direct doc read, accessed 2026-09-09] exposes Providers, Wares, Quote Groups, Quoted
Wares, Proposals, Purchase Orders, Categories, Users, Organizations, Compliance Manifests,
Approvals, and Webhooks as entities. But:
- **It is overwhelmingly read/search-oriented** — querying suppliers, services, and quotes.
  Limited write scope exists (webhook management, compliance approvals, notes, ware-provider
  associations) but **the API does not support programmatically submitting a new order or
  initiating a service request** — the one step that would make this "buy an experiment over an
  API" in the sense this repo means it.
- **Access is not self-serve.** The docs state plainly: *"To request an account or the `developer`
  feature, please email professional.services@scientist.com."* API access requires an existing
  account relationship approved by Scientist.com staff, not a signup form.

**Ordering mechanics (per the Backoffice FAQ)** [confirmed, [backoffice.scientist.com/faq](https://backoffice.scientist.com/faq), accessed 2026-09-09]: buyer designs a custom study →
requests a quote → Scientist.com's own **"Research Concierge team"** helps the customer select
qualified suppliers → supplier submits a **non-binding estimate** → buyer and supplier
communicate and negotiate directly → purchase. This is RFQ (request-for-quote), human-concierge-
assisted, at every step. Pricing is not catalog/fixed for the custom-study path. No turnaround
time, minimum order size, or buyer-onboarding (procurement/legal/compliance) timeline is
disclosed publicly.

### 2.2 Science Exchange

**Founded 2011**, Y Combinator S11 batch, by **Elizabeth Iorns** (then an immunology assistant
professor at University of Miami, who conceived it after struggling to find collaborators),
**Ryan Abbott**, and **Dan Knox**. Site launched August 2011. [confirmed, [Wikipedia](https://en.wikipedia.org/wiki/Science_Exchange_(company)) — accessed 2026-09-09]

**Funding — larger and more VC-conventional than Scientist.com:** $170K pre-seed (June 2011: Yuri
Milner $100K, Ron Conway $50K, YC $20K) → $1.5M seed (Dec 2011, a16z) → $4M Series A (May 2013,
Union Square Ventures + O'Reilly AlphaTech) → $25M Series B (March 2016, Maverick Capital) → $28M
Series C (June 2017, Norwest Venture Partners) → $20M equity+debt (Oct 2019). Total ≈ $77.6M
across 7 rounds / 26 investors per aggregator data. [confirmed per-round via Wikipedia; total
figure [reported] via Tracxn-style aggregation, not independently re-summed against primary
sources by this pass] Business model: SaaS — **annual subscription** for marketplace access, not
per-transaction fee. [confirmed, Wikipedia]

**Scale:** network described as 3,500+ CROs/CMOs/academic labs historically, **3,800+ R&D
suppliers** as of the current (2026) site. Enterprise customers named across sources: Merck,
Amgen, Gilead, Astellas, AbbVie, Regeneron (historical) and Merck, Amgen, Gilead, Incyte (current,
2026). 93 employees, Palo Alto HQ, as of June 2022 (most recent headcount found; not necessarily
current). [confirmed, Wikipedia + [scienceexchange.com/about](https://www.scienceexchange.com/about), accessed 2026-09-09]

**March 2025 — Science Exchange acquired HappiLabs (correcting a misleading aggregator label).**
A Tracxn-style search summary initially surfaced this as a "Buyout/LBO with HappiLabs," which
reads as Science Exchange *being acquired*. Direct press confirms the opposite: **Science
Exchange was the acquirer.** HappiLabs (Chicago) was a decade-old scientific-procurement-support
company whose flagship product, **Virtual Lab Manager (VLM)**, is a *human* concierge service —
hands-on support with purchasing, budgeting, negotiation, and supplier management for biotech
labs. Deal value undisclosed; HappiLabs founder Tom Ruginis took a senior leadership role at
Science Exchange; the HappiLabs team was retained. [confirmed — [BusinessWire](https://www.businesswire.com/news/home/20250331683019/en/Science-Exchange-Acquires-HappiLabs-to-Expand-Scientific-Procurement-Capabilities), [FinSmes](https://www.finsmes.com/2025/03/science-exchange-acquires-happilabs.html), [Crunchbase](https://www.crunchbase.com/acquisition/science-exchange-acquires-happilabs--74d18e54) — accessed 2026-09-09]

**2025 year-in-review, self-reported** [reported — company self-disclosure, not audited,
[scienceexchange.com press](https://www.scienceexchange.com/press/science-exchange-2025-year-in-review-growth-milestone), accessed 2026-09-09]: 66% YoY growth in marketplace GMV; **cumulative
platform volume surpassing $1 billion** (all-time, first disclosed absolute GMV figure found for
either company); 21% customer growth; 48% growth in new-supplier onboarding; "200% increase in
operational capacity" (undefined metric). The current platform explicitly offers **both** a
self-serve marketplace (with ERP/P2P/identity-system integrations) **and** Virtual Lab Manager as
a parallel human-managed track — i.e., the 2025 growth strategy was to *acquire more human
concierge capacity*, not to automate the concierge function away. No public developer API
documentation was found for Science Exchange (unlike Scientist.com) in this pass — flagged as an
absence, not an exhaustively confirmed non-existence.

### 2.3 Reproducibility Project: Cancer Biology connection

W6-reproducibility.md already established that Science Exchange brokered execution capacity for
the Center for Open Science's Reproducibility Project: Cancer Biology (RP:CB), philanthropically
funded (Arnold Foundation, ~$1.3M), not commercially billed. This file adds two points of context:

- **Reproducibility was core to Science Exchange's identity from year two, not a one-off grant
  gig.** Science Exchange launched its own "Reproducibility Initiative" with PLOS in **August
  2012** — a full year before the 2013 COS/RP:CB partnership — and separately ran an
  "Independent Validation Program" with antibodies-online.com from July 2013. [confirmed,
  Wikipedia] This was a deliberate, repeated product bet, not an incidental grant.
- **It didn't survive as a named product line.** The current (2026) Science Exchange About page
  and 2025 year-in-review make zero mention of reproducibility, replication, or validation
  services — the current self-description is entirely procurement-orchestration language
  (marketplace, compliance, Virtual Lab Manager, spend analytics). [confirmed by absence,
  [scienceexchange.com/about](https://www.scienceexchange.com/about)] Whatever commercial
  traction the reproducibility angle had, it did not become durable enough to stay in the
  company's own pitch of itself over a decade later — independently reinforcing W6's finding
  that nobody currently sells reproducibility as a standing product, from *inside* the one
  company best positioned to have kept trying.

### 2.4 Did either succeed or quietly stall?

**Neither stalled in the failure sense.** Both are alive, transacting real money, and growing as
of 2026: Scientist.com was acquired by a specialist healthcare PE firm at a scale GHO Capital
calls "leading"; Science Exchange reports $1B+ cumulative GMV and 66% YoY growth, and had enough
cash/confidence to make an acquisition in March 2025. By ordinary startup-outcome standards, both
are successes — Scientist.com almost certainly returned capital to its investors via the GHO
deal, and Science Exchange is still independently operating and expanding 15 years in.

**But neither became what this repo's thesis needs.** Over a combined ~34 company-years, operating
independently, with different founders, different investors, and different funding levels, **both
converged on the identical structural answer**: request-for-quote plus human concierge plus
compliance/workflow automation, with API surfaces (where they exist at all) scoped to search,
catalog, and back-office integration — never to order execution. Neither ever shipped (findable)
self-serve, instant-buy, programmatic order placement. Science Exchange's single largest strategic
move of 2025 was **buying more human concierge capacity** (HappiLabs), not building it away. This
is the single most direct, most on-point piece of evidence available anywhere for what actually
happens when real capital and real founders try to build "buy a physical experiment over the
internet" as a company: it becomes a real, growing, venture-and-PE-backed business — and it
stabilizes as a quote-and-concierge layer on top of human-run CRO relationships, not a checkout
button that replaces them.

---

## 3. Why labs don't outsource — the sociology

If the reason researchers keep work in-house is credit, control, and tacit knowledge rather than
unavailability of capacity, no API fixes it. This section finds real evidence for exactly that
risk, from two independent source families (practitioner writing and management/innovation-
economics literature) that agree with each other despite very different audiences.

**Practitioner-level (bench researchers writing for bench researchers):**
[bitesizebio.com — "Outsourcing Research: Should Your Experiment Spend Some Time Away from
You?"](https://bitesizebio.com/32339/outsourcing-research/) [confirmed, direct read, accessed
2026-09-09] lays out both sides plainly:
- **Against outsourcing — skill/tacit-knowledge loss:** "performing and optimizing techniques
  create better researchers"; outsourcing means lab staff "miss out on problem solving experience
  which is vital to their professional growth." Troubleshooting — explicitly named as the hardest
  part of bench work — is exactly the part that builds expertise and transfers poorly to someone
  who never does the failing-and-fixing themselves.
- **Against outsourcing — ownership/pride:** "a sense of pride in performing all the work on a
  pet project" — an explicitly emotional, non-economic reason to keep work in-house.
- **Against outsourcing — trust/control:** it can be "scary and expensive to send your experiment
  away" — named directly, no further elaboration given, which itself suggests it's treated as
  self-evident to the target (bench-scientist) reader.
- **For outsourcing — hidden cost of "free" in-house labor:** "if the hapless postdoc spends 50
  hours grappling with the task, has the lab really saved any money?" — a sharp reframe: in-house
  isn't free, it's a different (and often hidden, since postdoc time isn't itemized) cost.
- **For outsourcing — speed for grant cycles, and zero setup time** since "the external provider
  already has all the materials and equipment in place" — this is CONCEPT.md's own overhead-vs-
  physics argument, independently arrived at by a lab-audience blog with no connection to this
  repo.

**Management/innovation-economics literature (pharma/biotech R&D outsourcing specifically):**
Search-level synthesis (full papers paywalled — [reported], not a primary read) of "Sourcing
knowledge: R&D outsourcing in UK pharmaceuticals" (Intl. J. Technology Management) and "Knowledge
integration using product R&D outsourcing in biotechnology" (Research Policy /
ScienceDirect) converges on:
- **A sharp, citable segmentation this repo should adopt:** traditional/established
  pharmaceutical companies' make-or-buy decisions are **mainly competency- or know-how-driven**
  (they outsource what they don't know how to do), while **emerging (biotech) companies'
  decisions are primarily capacity- or cost-driven** (they outsource what they can't afford to
  build in-house yet, even if they know how). These are different buyers with different triggers
  — a single sales/product pitch aimed at "pharma" undifferentiated from "biotech" is aimed at two
  populations that outsource for different reasons.
- Biotech R&D knowledge is characterized in this literature as **"complex, ambiguous and highly
  tacit"** — the specific reason outsourcing *development* work (as opposed to routine, modular,
  well-characterized assay work) is hard: the knowledge needed to do it isn't fully written down
  anywhere to hand to a vendor in the first place, independent of whether the vendor is trusted.
- **IP versus know-how is a real split, not a solved problem:** intellectual property belongs to
  the paying client by contract, but the *practical insight and troubleshooting know-how gained
  from actually doing the work* accrues to the vendor's own institutional memory — a hidden,
  uncontracted capability transfer *away* from the buyer, running in the opposite direction from
  the risk most buyers explicitly worry about (leaking IP outward). Buyers who understand this
  worry about "over-reliance on outsourcing" causing **erosion of internal expertise** at the
  institutional level, not just about a single project going wrong.
- Outsourcing intensity is reported as correlated with a parallel expansion of alliance networks
  with small firms and academic labs — i.e., outsourcing and academic/external collaboration are
  part of the same "open innovation" restructuring of pharma R&D, not two separate phenomena.

**Credit/authorship — a genuine gap in this pass, and worth naming precisely rather than
guessing.** No direct source was found describing authorship norms when a CRO runs an experiment.
[inferred, not confirmed:] the reason may be structural rather than sociological — CRO engagements
are explicitly **fee-for-service**, and CROs are essentially never co-authors on resulting
publications (unlike an academic collaborator, who is), which is arguably *why* pharma is
comfortable outsourcing to CROs at all: the relationship is deliberately structured to avoid any
credit-sharing question. That structure doesn't obviously carry over to **academic** in-house
work, where the norm (a student or postdoc runs the experiment and is a co-author) is exactly what
a pure fee-for-service API relationship would remove — a PI could get the data without a person
attached to it, but "who did the work" is also "who gets trained and gets a line on their CV,"
which is a large part of what a PhD or postdoc *is*, structurally, and something outsourcing
cannot supply.

**Net for the thesis:** at least three of the concerns named — tacit knowledge transfer,
ownership/credit (via the training-and-authorship structure of academic labor), and institutional
fear of "erosion of internal expertise" — are not availability problems and would not be resolved
by making capacity easier to reach over an API. They would need to be designed around explicitly
(e.g., positioning the product as freeing skilled people to do harder, more original work rather
than replacing what they do; being explicit that routine/modular/well-characterized measurement is
the target, not tacit development work) rather than assumed away.

---

## 4. The CRO landscape

Which CROs publish catalogs and prices for discovery-stage assay/chemistry work; typical
turnaround per assay. Checked by direct fetch of each company's own site, 2026-09-09.

| CRO | Discovery-stage catalog pricing public? | API / self-serve ordering? | Typical turnaround published? | Notes |
|---|---|---|---|---|
| WuXi AppTec | No | No | No | CRDMO — Chemistry / Biology / Testing divisions. Contact is literally routed to "wuxiconcierge@wuxiapptec.com" — the same human-concierge naming pattern found at Scientist.com. [confirmed, direct fetch] |
| Charles River Labs | Unknown — site blocks automated fetching (403 on two separate URLs, main domain and discovery-services subpage) | Unknown, same reason | Unknown | **Route tried, failed** — flagging rather than guessing. Independently, Charles River is named as one of *Scientist.com's own customers* ("Sanofi, Pfizer, Bayer, Novartis, and Charles River" — §2.1) — i.e. a top-3 global CRO itself sources some inputs through a human-mediated RFQ marketplace rather than a pure catalog, a small but telling texture point. |
| **Labcorp Drug Development** | **N/A — this entity no longer exists in this form.** | — | — | **Correction to the task brief:** Labcorp spun off its entire Drug Development segment as an independent public company, **Fortrea Holdings (NASDAQ: FTRE)**, completed 2023-07-03 (distribution effective 2023-06-30 11:59pm; trading began 2023-07-03). [confirmed, [Labcorp IR](https://ir.labcorp.com/news-releases/news-release-details/labcorp-completes-spin-fortrea), [Fortrea IR](https://ir.fortrea.com/news-releases/news-release-details/labcorps-planned-spin-fortrea-host-2023-investor-day), [SEC information statement](https://www.sec.gov/Archives/edgar/data/1965040/000162828023020696/exhibit991-10x12ba.htm) — accessed 2026-09-09] Fortrea's own self-description is **clinical** (Phase I–IV trial management, patient access, technology solutions) — not a discovery-stage assay/chemistry comparable at all. Labcorp itself retains diagnostics/central-lab business, not the CRO discovery-services business named in the task brief. |
| ICON plc | No | No | No | **Scoping correction, same shape as Fortrea:** ICON self-describes as a "Clinical Research Organisation (CRO) for Drug Development" — its earliest offering is "Early Clinical" (Phase I/IIa, i.e. first-in-human dosing), not preclinical discovery-stage bench work. Not really a same-category comparable to WuXi/Pharmaron/Curia/Evotec for this file's purpose; included because the task named it, but flagged as scoped to the wrong stage of the pipeline. [confirmed, direct fetch] |
| Evotec | No | No | No | Site names "Discovery & Preclinical Development" and "CRO Essentials & Integrated Services" as capability categories but gives no specifics, pricing, or process detail on the pages reached — contact via email/phone only. [confirmed, direct fetch] |
| Pharmaron | No | No | No | Broadest disclosed discovery-stage capability list of any CRO checked: synthetic/medicinal chemistry, heterocycles, target identification & validation, kinase profiling, biochemistry, integrated drug discovery, structural biology. Explicitly BD-conversation-mediated: "Connect with our Scientific Experts," bd@pharmaron.com. [confirmed, direct fetch] |
| Curia | No | No | No | Discovery capabilities include assay development & screening, cell-based assay dev/testing, custom synthesis/med chem, CADD, DMPK, structural biology/protein expression — close match to Pharmaron's breadth. Positioning language is explicitly anti-standardization: "tailor-made... time-saving solutions," "open communications between teams." [confirmed, direct fetch] |

**Pattern, stated plainly:** of six CROs where the site was reachable, **zero** publish discovery-
stage pricing, **zero** offer any self-serve or API ordering mechanism, and **zero** publish
standard turnaround times. Every single one routes the buyer to a human — a named contact email,
a "Connect with our Scientific Experts" form, or (WuXi) an explicitly-branded concierge inbox.
This directly re-confirms, via independent company-by-company inspection rather than general
search, what W2-agent-customer.md and GLOBAL-PARTNERS.md already found by broader search ("no CRO
anywhere runs a white-label/API partner program") — this file adds the specific evidence trail
per named company the task asked for, and adds two scoping corrections (Fortrea/Labcorp, ICON)
that the task's own company list didn't anticipate: **two of the seven named companies are
clinical-stage CROs, not discovery-stage comparables at all**, which matters for anyone reusing
this table later.

---

## 5. BIOSECURE Act / China de-risking

Potentially a large tailwind the repo hasn't noticed — Western pharma pushed toward alternative
capacity away from Chinese CROs. **This is real, dated, and moving in 2026** — confirmed via
Wikipedia, law-firm client alerts (Arnold & Porter, dated June 2026), and Fierce Pharma.

**Timeline** [confirmed, [Wikipedia — Biosecure Act](https://en.wikipedia.org/wiki/Biosecure_Act), accessed 2026-09-09; corroborated by [Arnold & Porter](https://www.arnoldporter.com/en/perspectives/advisories/2026/06/national-security-controls-and-the-life-sciences-sector) and search-aggregated law-firm alerts (Duane Morris, Foley Hoag, Arnold & Porter Dec-2025 note) dated Dec 2025–Jun 2026]:
- May 2024: introduced as H.R. 8333 (Reps. Wenstrup, Krishnamoorthy)
- Sept 9, 2024: passed House 306–81
- Dec 2024: not included in final 118th Congress legislation — stalled in Senate
- 2025: reintroduced folded into the FY2026 National Defense Authorization Act (NDAA)
- **Dec 18, 2025: signed into law** as part of the NDAA
- **June 8, 2026: DoD added WuXi AppTec to the "1260H list"** of "Chinese military companies
  operating in the United States" — the trigger mechanism that can lead to formal designation as
  a "biotechnology company of concern" (BCC). WuXi AppTec called the designation "mistaken and
  baseless" and says it will pursue remedies. [confirmed, multiple sources above]

**What it actually restricts:** the enacted 2025/26 version is narrower than the original 2024
bill — it does **not** name WuXi AppTec, WuXi Biologics, BGI, MGI, or Complete Genomics directly
in the statute. Instead it defines a BCC by reference to the DoD's existing 1260H list, which DoD
then populated to include WuXi AppTec in June 2026. Once formally designated a BCC, the Act
**prohibits federal agencies from entering into, extending, or renewing contracts** with entities
using that company's biotech equipment/services in performing the contract. A **five-year
grandfathering/transition provision** covers arrangements executed before the prohibition takes
effect. [confirmed, Arnold & Porter June 2026 advisory]

**Scope caveat directly relevant to this repo:** the restriction as written binds **federal
agencies and federal-fund recipients** contracting with a BCC — i.e., its direct legal force is
on US-government procurement and grant-funded work, not on a private pharma company's own
commercial contracts with WuXi. The *commercial* effect (private pharma also avoiding WuXi to
de-risk their own supply chains and future federal-grant eligibility) is a secondary,
reputational/anticipatory effect, not something the statute directly compels for purely private
transactions. Worth being precise about this distinction rather than assuming the Act bans
private pharma-WuXi contracts outright — it doesn't, on the text found.

**Evidence the tailwind is already real, not just anticipated:** WuXi AppTec announced in
**December 2024** — over a year before the Act was even signed — that it would **sell its Oxford
Genetics and Advanced Therapies units to a US private equity firm**, reportedly because the
pending legislation was already deterring potential clients. [confirmed, Wikipedia — Biosecure
Act, citing contemporaneous reporting] This is a concrete, dated, pre-enactment instance of the
"de-risking" effect changing real corporate structure, which is stronger evidence than the
forward-looking client-advisory language ("consider negotiating a transition plan away from
designated entities," per Arnold & Porter) that dominates the 2026 legal commentary.

**What was not found:** no source in this pass discloses a specific dollar figure or contract
volume of Western pharma work that has actually moved from WuXi (or other Chinese CROs/CDMOs) to
alternative (US/EU/other-Asian) capacity as a direct result. The law-firm advisories are
uniformly forward-looking ("evaluate," "consider," "recommend") rather than reporting realized
volume shifts. **This is a real, dated, structurally significant regulatory tailwind — but its
magnitude as a demand-diversion event for alternative discovery-stage capacity (including a
hypothetical API-native competitor) is not yet quantifiable from public sources.** Worth flagging
to the founding team as a live, moving situation to re-check periodically (WuXi's designation
itself is contested as of this writing) rather than a settled fact to build a pitch deck slide on.

---

## 6. Academic procurement — can a PI pay a for-profit foreign company?

Gates whether academics can ever be paying customers of this repo's product.

### 6.1 NIH

**The single most load-bearing, and most favorable, factual finding in this whole section: NIH
explicitly distinguishes a procurement/vendor relationship from a "foreign component," and a pure
vendor relationship does not trigger the heavier foreign-component compliance machinery.**
[confirmed, cross-corroborated search synthesis of NIH's own Grants Policy Statement language as
mirrored by multiple university sponsored-programs offices (UNC OSP, U Wisconsin RSP, UCLA RPC,
Cornell, Arizona, Purdue) plus NIH Guide Notice NOT-OD-26-084, "Reminder: Definition of Foreign
Components" — accessed 2026-09-09; primary grants.nih.gov page itself returned 403 to direct
fetch, so this rests on consistent multi-institution secondary reporting of the same NIH policy
language rather than a single primary-source read]:

- **"Foreign component"** is defined as performance of any significant scientific element or
  segment of the project outside the US, by the recipient or by a researcher employed by a
  foreign organization — collaborations anticipated to result in co-authorship, use of a foreign
  site's facilities/instrumentation, receipt of financial support/resources from a foreign
  entity, foreign human-subjects/animal work, etc.
- **"Foreign vendors (i.e., relationships that result in a procurement agreement) do not
  constitute a foreign component."** Buying a good or service from a foreign for-profit company
  through an ordinary procurement/vendor agreement is a different regulatory category from a
  foreign collaboration or subaward.
- **Explicit anti-gaming guardrail:** "departments and Principal Investigators must not
  reclassify foreign subrecipients as contractors (vendors or suppliers) solely to avoid
  disclosure requirements." The distinction is tested on substance (is this genuinely a defined,
  priced, arms-length purchase of a service, or is it really a collaboration/subaward dressed up
  as a purchase order), not on the label alone.

**What this means for the repo's model:** a US-based, NIH-funded PI paying this repo's product
for a discrete, priced, fee-for-service physical measurement — with no co-authorship, no shared
facility use, no collaborative design input — is structurally exactly the kind of relationship
NIH treats as ordinary procurement, not a foreign component requiring special disclosure/approval.
This is a genuine, favorable, and previously-unresearched finding for the thesis. It also implies
a design constraint: the product should be positioned and contracted as fee-for-service vendor
procurement, not as "collaboration" or "co-development," to stay inside this favorable category —
consistent with the CRO industry's own long-standing practice (§3's inferred point about CROs
avoiding authorship for the same structural reason). **Not independently verified against the
primary NIH Grants Policy Statement PDF or 2 CFR 200 text itself in this pass — flagged for a
follow-up primary-source check before relying on this for a real compliance decision**, and this
says nothing about BIOSECURE-Act-style company-of-concern restrictions (§5), which apply
regardless of vendor-vs-subrecipient classification once a company is formally designated a BCC.

### 6.2 ERC (European Research Council)

**Procurement/subcontracting is permitted in principle, with process conditions — no explicit
non-EU/non-Associated-Country restriction on the subcontractor's location was found.**
[confirmed for the general Horizon Europe subcontracting rule, [FFG — "Subcontracting in Horizon
Europe"](https://www.ffg.at/en/europe/heu/legal-financial/theme_subcontracting) and related
Horizon Europe guidance documents, accessed 2026-09-09; ERC-specific text not independently
isolated from general Horizon Europe rules in this pass — flag as [reported] at the
Horizon-Europe-program level, not confirmed ERC-specific]:

- Subcontracting means outsourcing project tasks to external third parties, where the
  beneficiary institution cannot perform them itself.
- For subcontracting costs to be eligible, **the outsourced tasks must be explicitly described in
  Annex 1 of the Grant Agreement** and budgeted for — i.e., you cannot decide mid-grant, on your
  own initiative, to start buying a new kind of external service; it has to be planned into the
  proposal (or added via a formal amendment) up front. This is a real friction point distinct
  from NIH's more retrospective vendor/foreign-component test.
- The award of a subcontract must follow **transparency, equal treatment, and best-value-for-
  money (or lowest-price) principles**, with no conflict of interest — i.e., a competitive-ish
  procurement process is expected, not a sole-source pick, though this is far short of a full
  public-tender requirement.
- Subcontracting costs are reimbursed at 100% of eligible direct costs but are excluded from the
  25% indirect-cost flat-rate base.
- ERC explicitly **welcomes PIs hosted by private for-profit research centres** as grant holders
  — a data point about ERC's general posture toward for-profit involvement, though not directly
  about paying an external for-profit vendor.
- **No explicit rule restricting subcontractor nationality/location was found** in this pass —
  but this is an absence-of-evidence result from a general (not ERC-specific) search, not a
  confirmed "no restriction exists." Given the pre-planning requirement above, the practical gate
  for an ERC-funded PI is less "is this legal" and more "did I describe this exact kind of
  external purchase in my Annex 1 workplan" — a proposal-writing-stage constraint, not a
  procurement-stage one.

### 6.3 ISF (Israel Science Foundation)

**Genuine gap — the most direct evidence against the repo's professor-connection assumption found
in this pass, though the failure is of search coverage more than of the underlying rule being
unfavorable.** Three routes were tried: (1) a general web search for ISF procurement/contractor
rules, which surfaced only ISF program-eligibility pages, not procurement mechanics; (2) a
CASRAI ISF grants guide, fetched directly — covers tracks, eligibility, and application process
only, explicitly does not address vendor/procurement rules; (3) an ISF administrative-guidelines
PDF (the ISF–DFG bilateral "Main Guideline Principles," dated 1/2025, fetched and read directly)
— this covers proposal eligibility, PI rules, and administrative submission mechanics for a
specific joint Israel-Germany funding track, and **does not address procurement, contracting, or
vendor rules at all**. Two points from that document worth carrying forward even though it isn't
the right document: **"Proposals submitted by researchers from research divisions of commercial
industrial companies will not be funded"** (ISF funds academic PIs, not company R&D divisions —
consistent with every other funder in this file) and **"The ISF has no interest in intellectual
property and royalties deriving from the products of funded research project"** (ISF-level IP
disclaimer — distinct from, and doesn't override, Yeda's institution-level IP machinery already
covered in W8-academic-access.md §2).

**What this means:** ISF's general/public-facing materials do not appear to specify procurement
rules the way NIH's Grants Policy Statement or Horizon Europe's subcontracting rules do. The most
likely explanation, [inferred] rather than confirmed: **procurement mechanics for ISF grants are
delegated to the host institution's own purchasing/finance policy**, not specified centrally by
ISF — which would make this the same kind of question W8 already flagged as needing direct
contact rather than more web research (W8-academic-access.md §1, §5). This file does not resolve
that gap; it narrows it slightly (confirms ISF's own central documents don't answer it) and
re-confirms W8's existing recommendation to ask the professor's grants administrator directly,
now with an added specific question: **"can you pay an external for-profit vendor — Israeli or
foreign — out of ISF grant funds for a discrete measurement service, and what's the process?"**

### 6.4 Israeli institutional purchasing / core-facility recharge models

**Important direction-of-relationship distinction this file adds, that W8 did not need to make:**
W8-academic-access.md answered *"can a company buy Weizmann's core-facility capacity"* (yes, via
an "outside users" path, 20% handling surcharge in lieu of VAT, manual per-facility booking by
phone/order-form — W8 §1). **That is the opposite direction from what this repo actually needs**,
which is *"can a Weizmann (or other Israeli-university) PI pay an external for-profit company —
this repo — using grant funds."* No source in either W8 or this pass answers that second
question. It remains open, and — consistent with W8's own conclusion for the adjacent question —
is very unlikely to be resolvable by further web research; Israeli university purchasing-
department policy (procurement thresholds, whether a competitive quote/tender process is legally
required above some shekel threshold for a public-adjacent institution, whether a first-time
foreign vendor needs additional vetting) is exactly the kind of internal-only administrative
detail that does not appear in public search results for any institution, Israeli or otherwise —
compare §6.1–6.2 above, where even NIH and Horizon Europe's rules (fetched from public policy
pages, not internal-only documents) were only reachable via secondary mirrors, not primary text.
**Action, matching W8's existing recommendation:** this needs a direct question to the professor's
department administrator or the university's own purchasing/finance office — "if I want to pay an
external company for a measurement service, what's the process and what's the threshold above
which a tender is required" — not more search.

---

## 7. Reference price table

Actual published price points. HPLC figures are reused from this repo's own prior research
(W4-W5-domain-hardware.md) rather than re-derived, per that file's sourcing. The other three rows
were searched fresh this pass, including direct attempts against the two vendors closest to
"catalog chemistry" (Mcule/SynthAgora, Enamine REAL) — both still came back quote-gated.

| Item | Price | Source | Confidence |
|---|---|---|---|
| HPLC run / analytical MS run | **$4–265/hr** depending on instrument and staffing (external/industry rate), or **$4–7/sample** for unassisted UPLC-MS (Boston University CMD) | [confirmed, already sourced in W4-W5-domain-hardware.md §"Rent-vs-buy: core facility rates" from UCLA MIC, UT Dallas, Columbia PBCF, U Iowa HRMSF, Harvard CMS, U Wisconsin HPP, BU CMD rate cards] | high — real, current, published academic core-facility rate cards, though US-only, none Israeli |
| Assay plate (per plate, HTS-style) | **Not found.** No core-facility or vendor rate card with a public per-plate or per-well price was located in this pass. | — | gap |
| Compound synthesized (custom/make-on-demand, per compound) | **Not found as a public number**, despite two direct attempts against the vendors best positioned to have one: Mcule's SynthAgora (50+ synthesis suppliers, "pay only for successfully synthesized compounds" — but no price shown, quote-based) and Enamine's REAL Database (13.6B-molecule make-on-demand virtual library — "Request a quote" only, no price shown). [confirmed by direct fetch, both accessed 2026-09-09] | — | **This null result is itself informative** — see note below |
| Battery cell cycled (per cell, per test) | **Not found.** Novonix/Avrion Labs, EL-CELL, and NEI Corporation all confirmed (W4-addendum-electrochem-buyers-orbital.md) to sell contract electrochemical/battery testing to real paying customers — but explicitly on a **project-quote basis**, no public per-cell or per-channel-hour rate. | [confirmed absence, W4-addendum-electrochem-buyers-orbital.md, not re-derived] | gap |

**The null results are the finding, not a failure to search hard enough.** Even the two chemistry
vendors in this entire research pass that look most like an e-commerce catalog — Mcule/SynthAgora
and Enamine REAL, both explicitly "make-on-demand," both API-adjacent (Enamine's REAL API is the
closest thing to programmatic catalog chemistry that exists per W2-agent-customer.md) — still
gate the actual price behind a quote request rather than showing it on the page. **Public,
standing, per-unit pricing for discovery-stage physical work does not appear to exist anywhere in
this research pass except at the analytical-instrument-core-facility layer (HPLC/MS), which is
the most standardized, most commoditized, least custom-negotiation-dependent service checked.**
That's a strong, structural signal about what's required before self-serve pricing becomes
possible at all: the service has to be standardized enough that a price doesn't need a human to
set it case-by-case. Core-facility analytical runs meet that bar; custom synthesis, battery
testing, and (almost certainly) discovery-stage assay work do not, today.

---

## 8. Restating the "nobody rents" finding correctly

SYNTHESIS.md §1 states the finding as one sentence: nobody has found a case of "agent buys
physical experiments over an API." That sentence is true as written, and this file's research
does not overturn it — Scientist.com's API, the closest thing found anywhere to this exact
product, still does not support programmatic order submission (§2.1), and no vendor discloses
agent-originated order volume (consistent with W2-addendum-roboRXN-and-firms.md §2, which checked
Enamine/Mcule/WuXi specifically and found nothing). **But stated as one sentence, the finding
invites a wrong inference** — that nobody has tried, or that the physical-experiment-rental market
is thin. Both are false, and this file's job is to unbundle the sentence into three separate
claims that were previously compressed into one:

**Claim A — "Does anyone want to outsource physical experiments to a third party?"**
**False that nobody does — trivially, overwhelmingly true that they do.** The CRO industry is
real, audited-adjacent, and ~$93B globally in 2026 (MARKET-SIZING.md §3). This was never
seriously in question and this file adds nothing new here except texture: even the CROs
themselves outsource to each other and to marketplaces (Charles River is a named Scientist.com
customer, §2.1/§4).

**Claim B — "Has anyone built a marketplace/discovery layer that makes finding and quoting that
capacity easier than cold-calling CROs one at a time?"**
**False that nobody has — two people did, starting in 2007 and 2011, and both built real,
surviving, growing companies.** Scientist.com was acquired by a healthcare-specialist PE firm in
2025 at a scale it calls "leading." Science Exchange reports $1B+ cumulative GMV and had the cash
to make an acquisition of its own in March 2025. This is the part of the "nobody rents" framing
that most needed correcting, and it's the task's own instruction that surfaced it: these two
companies are "the most direct comparables to this repo's business model that exist," and until
this file, neither appeared anywhere in this repo's research.

**Claim C — "Has anyone built self-serve, API-native, human-out-of-the-loop order *execution* —
the specific thing this repo means by 'verification-as-a-service for physical claims'?"**
**Still no — and this file leaves that finding meaningfully stronger, not just re-confirmed,
because of what Claim B turned out to be true.** The task asked to distinguish "nobody has built
this" from "somebody built this and it didn't work." Neither framing is quite right. The accurate
one is a third case the task didn't anticipate: **somebody built this, twice, independently, and
it worked commercially — by turning into something else.** Both companies, given 15–19 years,
real capital, and (for Scientist.com specifically) an actual API surface to extend, moved *toward*
more human mediation as they matured, not away from it. Science Exchange's single largest 2025
strategic move was buying a human concierge company. Scientist.com's API, after roughly a decade
of existing, still stops at search/quote/compliance and requires an email to a human to even get
access. This is a categorically stronger data point against Claim C than "we searched and found
no example" — it is "two independent, well-resourced attempts approached this exact boundary and
neither crossed it, and the revealed market feedback pulled them further away from it, not closer."

**What would make Claim C's negative result wrong, and why it might still be:** the honest
counter-argument, which is CONCEPT.md's own Claim 1, is that Scientist.com and Science Exchange
were built for *human* buyers — bench scientists and procurement managers who plausibly *want* a
relationship, want a concierge, want to feel a person vetted the supplier before money moves. An
AI agent buyer, by hypothesis, wants none of that: no hand-holding, no relationship, just a
well-specified request and a price. If that buyer is real, these two companies' 15–19-year drift
toward more human mediation is evidence about what *human* buyers want, not evidence about what an
*agent* buyer would want, and doesn't disprove Claim C for the new customer CONCEPT.md is betting
on. **But this file did check for that signal on the one API that already exists for close to this
purpose, and found nothing:** no disclosed agent-originated order growth on Scientist.com (nor on
Enamine/Mcule, per the existing W2-addendum pass). The agent-buyer thesis remains a live,
unfalsified hypothesis — it has simply not yet been *confirmed* by revealed behavior on the one
piece of infrastructure that could show it fastest if it were happening today.

**Precise restatement to replace the single sentence in SYNTHESIS.md §1:** *Outsourcing physical
experiments is a large, proven, decades-old market. Building a marketplace to make that outsourcing
easier to discover and quote is also a proven, if modest, market — two companies did it and both
are commercially alive in 2026. What remains genuinely unobserved, anywhere, by anyone, including
the two companies best positioned and most incentivized to have built it, is self-serve execution
with no human in the approval loop — and the fifteen-to-nineteen-year trajectory of the two closest
attempts moved away from that outcome, not toward it, which is a harder fact for the thesis to
explain than a simple gap.*

---

## 9. Ranked list of plausible first customers

Reasoning about who can actually sign a contract — or avoid needing to. Ranked by how many of
this file's identified gates (§1 procurement chain, §6 funding-source approval, §3 sociological
resistance) each candidate can sidestep, not by market size.

**1. An academic PI, on a free / no-payment / no-equity basis — RESEARCH-PLAN.md §3's existing
plan, and this file independently converges on it being the correct entry point for reasons
beyond "the professor is reachable."** This is the only candidate that fully exits §1's
CDA→MSA→SOW→qualification chain (there's no formal vendor contract to negotiate for an informal
collaboration) **and** §6's entire academic-procurement-authority question (NIH's foreign-
component test, ERC's Annex-1 pre-planning requirement, ISF's undocumented rules, and Israeli
institutional purchasing thresholds are all questions about *paying* a vendor — none of them are
live if nothing is being paid). The professor conversation RESEARCH-PLAN.md already prioritizes
turns out, from this file's angle, to be not just the cheapest way to learn K1 but the only
segment where the two biggest structural gates found in this entire research pass do not apply
at all. The cost is real too: a free pilot doesn't test willingness-to-pay, and doesn't resolve
whether a *paying* academic customer is reachable later without confronting §6 for real.

**2. A biotech-startup founder or CSO, as a paying customer.** Single decision-maker (§1.2 — one
person can say yes, no internal committee), private capital (no NIH/ERC/ISF gate at all — §6
simply doesn't apply to non-grant-funded spending), and per §3's literature finding, biotech
buyers are primarily **capacity/cost-driven**, which is the easiest sell of the two pharma-
literature buyer types identified — they're not being asked to admit a know-how gap, just to
save money/time on something they already know they need done. **The catch:** §1.2 also found
startups are *not* faster through the actual CDA→MSA→SOW→qualification chain than pharma —
sometimes slower, given no template paperwork on file and no CRO-queue priority. A realistic
paying-customer sales cycle here still likely runs months unless the product is explicitly
designed to pre-empt that chain (pre-built compliance/qualification packet, insurance or
liability structure that substitutes for a lengthy audit, a fixed low-friction fee schedule that
removes the RFQ/negotiation step entirely — none of which any CRO or marketplace checked in this
file has done, per §4's and §2's pattern of zero standing pricing anywhere except core-facility
analytical work).

**3. A large pharma company's internal innovation/pilot-budget team, specifically pitched around
BIOSECURE Act transition risk (§5).** Harder to reach cold than #1 or #2, but carries a real,
dated, externally-imposed urgency that neither of the first two candidates has: firms with
existing WuXi-dependent contracts are inside a live five-year grandfathering window and have
been explicitly advised by counsel (Arnold & Porter, June 2026) to "consider negotiating a
transition plan away from designated entities." A pitch framed as "de-risking capacity, not a
new vendor relationship" is a different (and easier) internal sell than ordinary vendor
onboarding, and pharma's own make-or-buy driver (§3, competency/know-how-driven) means this
pitch needs to show a *capability* pharma doesn't have, not just a cost saving — BIOSECURE-driven
urgency is exactly this: capacity pharma is being pushed to find *somewhere*, on a clock it
didn't choose. Still fully subject to §1.1's full CDA/MSA/SOW/qualification chain and pharma
vendor-management bureaucracy — this is a slower, bigger, harder-won deal than #1 or #2, but with
a genuine, dated reason to move that this file did not expect to find.

**4. A CRO or marketplace itself, as a channel/supply partner rather than an end customer.**
The least obvious candidate and the one this file's research surfaced almost by accident:
Charles River — a top-3 global CRO — is itself a named customer of Scientist.com's marketplace
(§2.1), meaning even large CROs buy some inputs through a human-mediated RFQ layer rather than
sourcing everything themselves. This suggests a real, if unconventional, entry point: becoming a
listed supplier inside Scientist.com's or Science Exchange's existing 6,000+/3,800+-strong
network (§2.1, §2.2), riding their existing buyer relationships and compliance/qualification
infrastructure instead of building a competing front door. **This is a strategic fork worth
naming explicitly, not just a sales tactic:** it trades speed-to-first-revenue (plug into demand
that already exists and is already vetted) against identity (the product becomes a *supplier in
somebody else's marketplace*, not the API-native layer CONCEPT.md envisions) — the same
Version-A-vs-Version-B tension SYNTHESIS.md §10 (D1) already names for the lab-as-moat question,
showing up again one layer up the stack, on the go-to-market side rather than the infrastructure
side.

**What every candidate above has in common, worth stating once rather than four times:** none of
them is an AI agent. This file, like every file before it in this repo (SYNTHESIS.md §2, §11
item 1), did not find an agent capable of independently signing a procurement contract, securing
budget authority, or clearing a compliance/qualification review — the human-in-the-loop gates
documented throughout §1 and §6 apply to whoever the buyer is. **CONCEPT.md's Claim 1 customer —
an agent that "genuinely wants volume, speed, and programmatic access" — cannot yet be the
signatory of a first contract, no matter which of the four segments above it is embedded in;** it
can at most be the requester *behind* a human who still has to clear the same paperwork chain
this file documents. That doesn't invalidate Claim 1 as a longer-run bet, but it does mean the
near-term go-to-market question is unavoidably "which human can say yes fastest," not "which
agent." The four rankings above answer exactly that question, in that order.

---

## Corrections to existing research

Written by the parent session after this file's research agent was cut off by a session limit;
based on §§1–9 above, which are the agent's own work.

1. **SYNTHESIS.md §1 — scope, not truth.** The sentence is literally true but compresses three
   separate claims that have three different answers (§8). Replace it with §8's precise
   restatement. The finding that needs preserving is narrower and *harder* for the thesis than
   the original: not "nobody built this" but "two well-resourced attempts approached this exact
   boundary over 15–19 years and both drifted away from it."

2. **SYNTHESIS.md §11 item 7 — answered, and should be retired as a standing question.** The
   question "has any company, ever, chosen to rent physical experiment capacity instead of
   building it in-house" was carried as open across six files. The answer is yes, constantly, at
   ~$93B/yr — that is what the CRO industry is. The question was mis-specified, not unanswered.

3. **W6-reproducibility.md — Science Exchange is under-described.** It appears there only as
   execution capacity for the Reproducibility Project: Cancer Biology. It is in fact a surviving
   commercial marketplace reporting $1B+ cumulative GMV, with a 3,800+ supplier network, which
   made its own acquisition in March 2025. Its RP:CB role is a footnote to the company, not the
   company.

4. **New facts not in any existing file.** Scientist.com — the closest existing comparable to this
   repo's business model — was acquired by GHO Capital Partners in 2025; it operates a 6,000+
   supplier network and counts Charles River, a top-3 CRO, as a buyer. Neither Scientist.com nor
   Science Exchange appeared anywhere in this repo's research before this file.

5. **CONCEPT.md Claim 1 — a near-term constraint the thesis does not account for.** No agent can
   currently sign a procurement contract, hold budget authority, or clear a compliance
   qualification review (§9). For the foreseeable go-to-market, an agent can be the requester
   behind a human, never the signatory. This does not invalidate Claim 1 as a longer-run bet, but
   it means the first-customer question is "which human says yes fastest," not "which agent."

6. **BIOSECURE Act — a dated tailwind nobody had noticed.** §5 finds firms inside a live five-year
   grandfathering window on WuXi-dependent contracts, with counsel advising transition planning.
   This is the only externally-imposed deadline found anywhere in two research passes, and it
   belongs in NEXT-STEPS.md's timing logic.

---

## Coverage and gaps

**Reached:** §§1–9 in full — procurement paths for all three buyer types, wall-clock decomposition,
both marketplaces, the outsourcing sociology, CRO landscape, BIOSECURE, academic procurement rules
for NIH/ERC/ISF/Israeli institutions, a reference price table, and both cross-cutting syntheses.

**Not reached:**
- **Consolidated Sources section.** The agent was cut off before compiling it. Sources are cited
  inline throughout with URLs, access dates and confidence markers — the citations are present,
  only the end-of-file index is missing.
- **Hard numeric procurement-vs-bench decomposition.** Established as *not publicly available*
  rather than merely unreached (§1). No source, including specialist procurement-consulting
  publications, publishes concrete week/month figures. §1.4's numbers are order-of-magnitude
  framing, not audited data — treat accordingly.
- **ISF rules on paying foreign for-profit vendors** (§6.3) — undocumented publicly; needs a direct
  query to the foundation.
- **Agent-originated order volume** — no vendor discloses it. Consistent with the prior
  W2-addendum finding on Enamine/Mcule. The one signal that would most quickly confirm or kill
  Claim 1 is not published by anyone who has it.

**Method constraint:** run under a ~12-call WebSearch budget, with WebFetch against known URLs
preferred. Depth was prioritized over breadth accordingly.
