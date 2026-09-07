# Israel Partners, Ecosystem, and Market Players

Scope: Israel-based academic institutions, startups, funding bodies, equipment suppliers, and
investors relevant to the remote-labs project as potential partners, customers, or coopetitors.
Extends [research/SYNTHESIS.md](SYNTHESIS.md) and [research/W8-academic-access.md](W8-academic-access.md)
— W8 already covered Weizmann core-facility access and confirmed no Israeli self-driving-lab
academic groups or startups exist; this file does not repeat that. Compiled 2026-09-07.

---

## 1. Academic institutions beyond Weizmann — headline finding

**The National Institute for Electrochemical Energy Storage (INIES), Bar-Ilan University +
Technion, inaugurated June 3, 2025, is a materially better lead than anything found for
Weizmann specifically — if the domain lands on electrochemistry.**

- Jointly run by Bar-Ilan (host) and the Technion, NIS 130M facility, chaired scientifically by
  Doron Aurbach (a globally recognized electrochemist). Explicitly positioned as Israel's first
  national institute for electrochemical energy storage — batteries (Li-ion and alternative
  chemistries: magnesium, sodium, zinc), hydrogen fuel cells, and CO2 capture.
  [Bar-Ilan announcement](https://www.biu.ac.il/en/article/583574) ·
  [Times of Israel](https://www.timesofisrael.com/new-nis-130-million-center-will-pioneer-energy-storage-as-renewables-gain-ground/) ·
  [Wikipedia](https://en.wikipedia.org/wiki/Israel_National_Institute_for_Energy_Storage)
- **Already has an external-company access model, not just an internal-researcher one**: the
  institute states "more than six innovative companies are already active within the institute,
  working on battery storage, hydrogen technologies, and beyond," and explicitly offers "access
  to unique infrastructure, world-class analytical equipment, and top-level scientific
  expertise" as a service. [inies.org.il](https://inies.org.il/en/)
- A companion prototype lab — the Helmsley Charitable Trust Prototype Laboratory for fuel cells
  and batteries — launched at Bar-Ilan in March 2025, described as Israel's first
  university-based prototype lab for this specific domain.
  [Helmsley Trust](https://helmsleytrust.org/news-and-insights/israels-first-university-based-prototype-lab-for-fuel-cell-and-battery-technologies-launches-at-bar-ilan-university/)
- **Why this matters more than the Weizmann lead:** W8 found Weizmann's external-access terms
  (rate cards, whether companies qualify) unreachable after three attempts. INIES, by contrast,
  already publicly states it hosts outside companies today — this is the closest thing found
  anywhere in this research pass (Israeli or global) to a working "outside company pays to use
  a lab's infrastructure" precedent. **Recommend treating INIES/Aurbach as a primary target for
  outreach, at least equal priority to the Weizmann professor meeting, if electrochemistry is
  the chosen domain (W4's front-runner).**
- Technion also runs the **Israel National Research Center for Electrochemical Propulsion**
  (GTEP), covering high-energy-density batteries, metal-air batteries, EDLCs, and fuel cells —
  a second, longer-standing Technion electrochemistry research concentration, separate from
  INIES. [GTEP](https://gtep.technion.ac.il/israel-national-research-center-for-electrochemical-propulsion/)
- **Gap:** no external-access policy, rate card, or company-partnership terms found for GTEP
  specifically — only INIES documents an explicit outside-company model.
- **Gap:** no Technion/HUJI/TAU/BGU general core-facility external-access policy was found
  (confirmed already in W8) — this addendum doesn't close that; INIES is a domain-specific
  exception, not evidence the general pattern has changed.
- One incidental find: a **Technion-authored protocol exists in Opentrons' public Protocol
  Library** (`protocol-delivery.protocols.opentrons.com/protocol/1521-Technion-Israel-Institute-of-Technology`),
  meaning at least one Technion lab already owns and uses Opentrons hardware — a concrete,
  named potential contact/customer for a liquid-handling-based domain, though the specific PI/
  lab wasn't identified in this pass. Worth a follow-up search by protocol ID.

---

## 2. Israeli biotech/chemtech/materials startups — customers, partners, or coopetitors

- **AION Labs** (Rehovot, adjacent to Weizmann) — a venture studio launched by Pfizer,
  AstraZeneca, Merck, and Teva together with AWS and the Israel Biotech Fund, creating
  early-stage AI/computational-biology drug-discovery startups. This is a **direct potential
  partner or first-customer channel**: it's pharma-backed, physically co-located with Weizmann,
  and its entire model is "AI proposes, someone has to verify" — precisely this thesis's target
  customer profile, already assembled and funded. [itrade.gov.il](https://itrade.gov.il/usa/israeli-biotech-innovations-and-ai-driven-drug-discovery/)
- **StoreDot** — battery startup (5-minute EV charging via proprietary organic/inorganic
  compounds), $206.5M raised. Likely too large/vertically-integrated to be an early design
  partner, but a relevant coopetitor/signal for battery-domain demand in Israel specifically.
- **Vocai** — Israeli startup building CMOS-based multi-gas sensors for battery management;
  narrower fit, worth noting as part of the local battery-tech cluster.
- **CytoReason, Nucleai, Synaptiflora, ProPhet** — AI-for-biology/drug-discovery Israeli
  startups (immune-response modeling, spatial biology, microbiome, small-molecule design
  respectively). None found to own or operate physical automated labs — consistent with the
  broader pattern in [W2-agent-customer.md](W2-agent-customer.md): computational players stop
  at computation and rely on partners/CROs for physical validation. Each is a plausible
  long-term customer conversation once a domain is chosen, not a near-term partner.
- **Correction (2026-09-07, post-hoc):** **Cellint Bio** (Tel Aviv, founded Jan 2025, seed round
  April 2026 from Ignite DeepTech + Bullet Ventures) markets itself as "Automated Lab-as-a-Service"
  / "the cloud computing of cell biology" — so the flat claim below is not quite right. See
  [research/CELLINT-BIO-DEEPDIVE.md](CELLINT-BIO-DEEPDIVE.md) for the full writeup. The narrower
  claim still holds: the actual product is an on-premise device installed inside a *customer's
  own* incubator plus a remote-monitoring dashboard — sell-the-box hardware, not a centralized
  facility with external API access, no self-serve/programmatic ordering found, cell-culture
  domain (no overlap with electrochemistry). Net effect on the thesis is reinforcing, not
  threatening: another founder with every reason to build true self-serve external execution
  instead built the same enterprise-sales, sell-equipment-to-labs shape everyone else in this
  research pass built.
- **Gap (narrowed):** no Israeli company was found selling **API-addressable physical execution
  to outside customers from a centralized facility** — the specific niche this thesis targets
  remains genuinely empty in Israel, Cellint Bio included.

---

## 3. Government and non-dilutive funding

- **Israel Innovation Authority (IIA)** — the relevant general vehicle. The **Fast-Track Funding
  Program** (launched July 2026, NIS 1B pool) targets startups with shortened runway; a
  **Tnufa/Seed-stage track** offers up to NIS 2M pre-seed / NIS 6M seed for early deep-tech
  companies. [Fast-Track program](https://grantedai.com/grants/fast-track-funding-program-israel-innovation-authority-israel-innovation-authority-a5b2803d) ·
  [IIA English site](https://innovationisrael.org.il/en/)
- **Domain-specific precedent worth noting (not directly applicable, but a template):** IIA + the
  Directorate of Defense R&D (MAFAT) launched a NIS 150M call in June 2026 to fund shared
  R&D **infrastructure** in integrated photonics — structured as an establishment/deployment/
  accessibility grant covering 55–66% of approved budget for 3 years, after which the funded
  entity becomes a **for-profit R&D services company** serving industry and academia. This is
  structurally almost identical to what a remote-labs venture would want to pitch IIA for
  (shared, accessible physical R&D infrastructure, later monetized) — worth studying this
  specific call's structure as a model for a future proposal, even though it's scoped to
  photonics, not chemistry/biology. [natlawreview.com](https://natlawreview.com/press-releases/israel-innovation-authority-and-israeli-ddrd-launch-nis-150-million)
- **Gap:** no IIA program was found specifically targeting cloud-lab or self-driving-lab
  infrastructure (unsurprising, given the confirmed absence of any Israeli SDL activity) — the
  photonics call is the closest structural analog, not a direct fit.

---

## 4. Instrument suppliers and distributors in Israel

- **Tecan** — distributed in Israel by **Gamidor Diagnostics**, effective since July 1, 2023,
  providing technical/applied support locally. [Gamidor](https://gamidor.co.il/en/company-news/)
- **Opentrons** — **no Israeli distributor found.** Opentrons sells/ships directly in 40+
  countries per their own marketing; no regional Israeli partner surfaced in this search pass.
  This is a real open item for hardware sourcing/support if Opentrons-based liquid handling is
  the chosen entry point — likely means direct import + self-support rather than local service.
- **Gamry Instruments** — no Israeli distributor found; Gamry's own site directs
  no-local-distributor countries to contact them directly.
  [Gamry international contacts](https://www.gamry.com/contact-us/international/)
- **Net read:** electrochemistry-specific hardware (Gamry) and general liquid handling
  (Opentrons) both lack confirmed local Israeli distribution — direct import and self-service
  support should be assumed as the default plan, which matters for W5's cost-floor estimate
  (add shipping/import friction, not just list price) and ties into the unresolved ATA
  Carnet/green-route import questions already flagged in
  [W7-addendum-israel-export-import.md](W7-addendum-israel-export-import.md). Tecan, being
  locally distributed, is the one platform with a real local support story — but W4/W5 already
  found Tecan to be 5–50x pricier than Opentrons and enterprise/quote-only, so this doesn't
  change the domain-hardware recommendation, just the logistics picture for whichever platform
  is chosen.

---

## 5. Relevant VCs and angel investors

- **Deep Insight** — Israel's first dedicated deep-tech VC fund; stage-agnostic; explicit focus
  areas include advanced materials, bio-convergence, and future robotics — a strong structural
  fit for a hardware-adjacent, atoms-plus-software thesis.
  [Startup Nation Finder profile](https://finder.startupnationcentral.org/investor_page/deep-insight)
- **aMoon** — Israel's largest healthtech/life-sciences fund (~$1.1B AUM) — relevant primarily
  if the domain leans biological rather than electrochemical.
- **Earth & Beyond Ventures** — early-stage deep-tech/climate-tech/materials-science fund;
  plausible fit if the venture frames around energy-storage/materials rather than biotech.
- **VentureIsrael** — early-stage deep-tech fund, pre-seed through Series A, framed around
  "infrastructure of the next industrial era" — a values/framing match worth a closer look given
  this thesis's own "own the boring substrate" framing in CONCEPT.md §7.
- **Israel Biotech Fund** — co-founder of AION Labs (§2); relevant if the AION Labs relationship
  is pursued as a channel.
- **Gap:** no fund was found with a stated focus specifically on lab-automation or cloud-lab
  infrastructure (again consistent with the confirmed absence of this niche in Israel) — any
  pitch will need to map onto an adjacent category (deep tech, materials, or life-sciences) for
  an Israeli investor, since "cloud lab" is not yet a recognized local category.

---

## 6. Bottom line for the plan

1. **INIES (Bar-Ilan/Technion) is the single most actionable new lead in this pass** — it already
   runs the external-company access model this thesis is betting doesn't really exist anywhere.
   Getting Aurbach or the institute's industry-liaison contact on the phone should be treated as
   comparably urgent to the Weizmann professor meeting, and specifically tests whether "outside
   company can be a customer" (D1/D3) is true in a live, working example rather than a hypothetical.
2. Hardware sourcing for either electrochemistry (Gamry) or general liquid handling (Opentrons)
   has no confirmed Israeli distributor — budget for direct import and factor that into W5's
   cost-floor and W7's import-friction open items.
3. AION Labs is a plausible warm channel to AI-for-drug-discovery customers, physically
   co-located with the Weizmann relationship already in motion.
4. No Israeli fund specializes in this niche yet — expect to pitch as "deep tech" or "materials/
   life-sciences infrastructure" to funds like Deep Insight or Earth & Beyond, not as a
   recognized category.
5. The broader global finding from [SYNTHESIS.md](SYNTHESIS.md) §1 — nobody has ever chosen to
   rent physical execution over building it — holds in Israel too: no Israeli company was found
   selling lab automation/cloud-lab capacity as a service to anyone.

---

## Sources

- [Bar-Ilan University — National Institute for Energy Storage inauguration](https://www.biu.ac.il/en/article/583574)
- [Times of Israel — NIS 130 million energy storage center](https://www.timesofisrael.com/new-nis-130-million-center-will-pioneer-energy-storage-as-renewables-gain-ground/)
- [Wikipedia — Israel National Institute for Energy Storage](https://en.wikipedia.org/wiki/Israel_National_Institute_for_Energy_Storage)
- [INIES official site](https://inies.org.il/en/)
- [Helmsley Charitable Trust — Bar-Ilan prototype lab](https://helmsleytrust.org/news-and-insights/israels-first-university-based-prototype-lab-for-fuel-cell-and-battery-technologies-launches-at-bar-ilan-university/)
- [Technion GTEP — Israel National Research Center for Electrochemical Propulsion](https://gtep.technion.ac.il/israel-national-research-center-for-electrochemical-propulsion/)
- [Opentrons Protocol Library — Technion entry](https://protocol-delivery.protocols.opentrons.com/protocol/1521-Technion-Israel-Institute-of-Technology)
- [iTrade Israel — AI-driven drug discovery / AION Labs](https://itrade.gov.il/usa/israeli-biotech-innovations-and-ai-driven-drug-discovery/)
- [ensun — Battery storage companies in Israel](https://ensun.io/search/battery-storage/israel)
- [Israel Innovation Authority — English site](https://innovationisrael.org.il/en/)
- [Fast-Track Funding Program details](https://grantedai.com/grants/fast-track-funding-program-israel-innovation-authority-israel-innovation-authority-a5b2803d)
- [Israel Innovation Authority + MAFAT photonics infrastructure call](https://natlawreview.com/press-releases/israel-innovation-authority-and-israeli-ddrd-launch-nis-150-million)
- [Gamidor — Tecan distribution announcement](https://gamidor.co.il/en/company-news/)
- [Gamry Instruments — international distributor contact](https://www.gamry.com/contact-us/international/)
- [Deep Insight — Startup Nation Finder profile](https://finder.startupnationcentral.org/investor_page/deep-insight)
- [Earth & Beyond Ventures](https://www.earthandbeyond.ventures/)
- [VentureIsrael](https://ventureisrael.com/)
