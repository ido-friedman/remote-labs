# W4 Addendum — Electrochemistry Buyers & Orbital Materials Business Model

Extends research/W4-W5-domain-hardware.md and research/W1-graveyard.md. Compiled 2026-09-07.

---

## 1. Is there a real non-agent paying buyer for electrochemistry/battery half-cell data?

**Yes — confirmed, and it's a more mature market than W4 initially found.** A follow-up search
surfaced an established contract-testing layer that W4's first pass missed:

- **NOVONIX / Avrion Labs** (Novonix's battery-testing division rebranded to "Avrion Labs" —
  novonixgroup.com/research-development-services now 301-redirects to avrionlabs.com) runs a
  35,000 sq ft pilot-scale facility with **3,000+ testing channels**, thermal chambers, EIS, and
  Ultra-High Precision Coulometry (UHPC). Sells materials evaluation, custom cell prototyping
  (coin/cylindrical/pouch), and post-mortem/failure analysis on a project-quote basis. Customers:
  Tier 1 OEMs, automotive/electronics battery end-users, active/inactive material developers, and
  academic labs. [avrionlabs.com/research-development-services](https://avrionlabs.com/research-development-services/)
- **EL-CELL** — dedicated electrochemical test-equipment and application-lab company; sells
  contract half-cell/full-cell electrochemical measurement services (PAT-Tester high-precision
  potentiostats, dilatation/force measurement, gas pressure analysis) at high channel throughput.
  [el-cell.com/services/application-laboratory](https://www.el-cell.com/services/application-laboratory/)
- **NEI Corporation** — explicitly offers "full-service contract and by-the-sample cell level
  research at an affordable price," covering specific capacity, impedance, retention, ionic
  conductivity; includes custom electrode fabrication and coin/pouch cell assembly.
  [neicorporation.com/services/battery-rd/battery-testing](https://www.neicorporation.com/services/battery-rd/battery-testing/) ·
  [neicorporation.com/services/analytical/battery-characterization](https://neicorporation.com/services/analytical/battery-characterization/)

**Read:** this corrects W4-W5's earlier read ("no direct evidence of a non-agent paying buyer was
found"). A real contract-testing industry for electrochemistry/battery data already exists —
Tier 1 automotive OEMs and battery-material developers are established, current, paying customers
of exactly this kind of measurement. All three vendors found are **project-quote / no public
pricing**, consistent with the pattern seen for BioLogic/Gamry/Chemspeed in W5 — this segment of
lab services broadly doesn't publish rate cards, unlike the analytical-chemistry (HPLC/MS) core
facilities in W5's rate table. This strengthens electrochemistry's W4 score on "buyer beyond a
hypothetical agent" from Low/unclear to **confirmed, real, but enterprise-sales-mediated** (quote
requests, not self-serve API ordering) — i.e., the buyer exists, but not yet in the
programmatic/self-serve form this project's thesis needs; that gap (self-serve API vs.
quote-request sales) is itself the opportunity.

## 2. Is Orbital Materials an owned-atoms cloud-lab play, or an AI-model-plus-small-lab business?

**Confirmed: the latter.** Orbital rebranded from "Orbital Materials" to **"Orbital Industries"**
around its May 2026 $50M Series B (led by Plural, with Nvidia's NVentures). The company:

- Builds a proprietary foundation model (**LINUS**, underlying the open-sourced **Orb** model) for
  materials property prediction/screening — this is the core asset, not lab throughput.
- Used Orb computationally to **screen hundreds of thousands of candidate materials** to find a
  PFAS-free GPU coolant — i.e., the wet lab's role is validating a small number of AI-selected
  candidates, not running high-volume automated physical experimentation.
- Is now shipping **two productized outputs** — a PFAS-free data-center coolant and modular
  data-center hardware — positioning itself as a materials/hardware product company for the data
  center industry, not a lab-access or experiment-as-a-service business.
- Headquartered in London with a second base in San Francisco; ~50-person team. No self-driving-lab
  framing, no claim of large owned automated-experimentation capacity, and no evidence of external
  parties buying lab time or API-driven experiment access.
  [Fortune, 2026-05-28](https://fortune.com/2026/05/28/exclusive-orbital-industries-raises-50-million-series-b-funding-round-ai-to-discover-exotic-new-materials/) ·
  [orbitalindustries.com/news/blog/introducing-orb](https://www.orbitalindustries.com/news/blog/introducing-orb) ·
  [Data Centre Magazine](https://datacentremagazine.com/news/orbital-industries-taking-ai-beyond-data-centres)

**Read:** confirms W1's flag. Orbital Industries should **not** be compared alongside ECL/
Strateos/Chemify/Arctoris as an "owned-atoms cloud lab" — it's structurally closer to Periodic
Labs/Radical AI's "AI model + internal lab to validate/train it and ship a product" pattern, except
smaller and further from self-driving-lab framing than either of those. Recommend excluding it from
the W4 owned-cloud-lab comparison set entirely, or listing it separately as "AI-model-first,
lab-as-training-data-generator" — a third category distinct from both "vertically integrated
discovery company" (Lila/Periodic/Radical AI) and "sell atoms as a service" (ECL/Strateos/Chemify/
Arctoris).

---

## Sources

- [Avrion Labs (Novonix) — R&D Testing Services](https://avrionlabs.com/research-development-services/)
- [NOVONIX Group — Research & Development Services (redirects to Avrion Labs)](https://www.novonixgroup.com/battery-technology-solutions/research-development-services/)
- [EL-CELL — Electrochemical Testing Services](https://www.el-cell.com/services/application-laboratory/)
- [NEI Corporation — Lithium-ion Battery Cell Testing](https://www.neicorporation.com/services/battery-rd/battery-testing/)
- [NEI Corporation — Battery Characterization and Testing](https://neicorporation.com/services/analytical/battery-characterization/)
- [Fortune — Orbital Industries raises $50M Series B (2026-05-28)](https://fortune.com/2026/05/28/exclusive-orbital-industries-raises-50-million-series-b-funding-round-ai-to-discover-exotic-new-materials/)
- [Orbital Industries — Introducing Orb](https://www.orbitalindustries.com/news/blog/introducing-orb)
- [Data Centre Magazine — Orbital Industries: Taking AI Beyond Data Centres](https://datacentremagazine.com/news/orbital-industries-taking-ai-beyond-data-centres)
- [Toyota Ventures / Medium — Foundation Models for Materials Discovery: Orbital Materials investment](https://medium.com/toyota-ventures/foundation-models-for-materials-discovery-our-investment-in-orbital-materials-ce5d93847f61)
