# Global Business Partners & Ecosystem Players

Scope: non-Israel partners, collaborators, and ecosystem players for the remote-labs project
(cloud labs / lab automation / self-driving labs / physical-experiment verification-as-a-service,
front-runner domain: electrochemistry/battery testing). Extends
[research/SYNTHESIS.md](SYNTHESIS.md), [research/FIELD-PRIMER.md](FIELD-PRIMER.md),
[research/W4-W5-domain-hardware.md](W4-W5-domain-hardware.md), and
[research/W4-addendum-electrochem-buyers-orbital.md](W4-addendum-electrochem-buyers-orbital.md).
Compiled 2026-09-07.

---

## 1. Instrument/hardware vendors with real partner programs

- **Opentrons — OEM Partnership program.** Explicitly exists to help partners build automated
  solutions using Python, APIs, and modular hardware "for total customization." Flex is
  positioned by Opentrons itself as the open-source heart of larger workcells, designed to
  integrate with third-party schedulers — i.e., Opentrons wants software companies to build on
  top of it, not just resell it. This is the single best-aligned hardware partner found: it's
  already the default instrument in academic self-driving-lab papers (per
  [W4-W5](W4-W5-domain-hardware.md)) and its OEM program is a plausible on-ramp for a hardware
  supply relationship or even co-marketing. [opentrons.com/oem-partnerships](https://opentrons.com/oem-partnerships) ·
  [opentrons.com/oem-partnerships/automated-workcells](https://opentrons.com/oem-partnerships/automated-workcells)
- **Gamry Instruments — informal but real integration partnerships.** No formal "partner
  program" page found, but Gamry has a track record of exactly this kind of collaboration:
  Protochips (electron-microscopy electrochemistry system), Bitrode (battery-cycler software
  integration), Greenlight Innovation (fuel-cell test stands), and — most relevant — a named
  **strategic collaboration with NOVONIX** to integrate Gamry's EIS with Novonix's Ultra-High
  Precision Coulometry systems (2026). Gamry's ToolkitPy is explicitly marketed for this kind of
  integration. **Read:** Gamry has already proven it will do exactly the kind of technical
  partnership this project would need, with the exact company (Novonix/Avrion) already confirmed
  as a real electrochemistry buyer in [W4-addendum](W4-addendum-electrochem-buyers-orbital.md) —
  worth a direct approach, not just a purchase. [gamry.com/electrochemistry-applications/gamry-partners](https://www.gamry.com/electrochemistry-applications/gamry-partners/) ·
  [Barchart — Novonix/Gamry collaboration](https://www.barchart.com/story/news/29901970/novonix-and-gamry-instruments-announce-strategic-collaboration-to-enhance-battery-testing-automation)

## 2. Standards/tooling layer companies with partner or integration programs

- **TetraScience — Tetra Partner Network.** An explicit, named partner ecosystem — "the largest
  integration network of lab instruments, informatics applications, CRO/CDMOs, analytics, and
  data science partners" per TetraScience's own positioning. Partners span global pharma to
  biotech startups. This is a plausible distribution/credibility channel: if this project builds
  an execution-trace or instrument-integration product (the gap flagged as most open in
  [SYNTHESIS.md §3](SYNTHESIS.md) and [W3-W6-addendum](W3-W6-addendum-execution-traces.md)),
  joining as a data-source/integration partner is a direct route to enterprise lab customers
  without needing to sell to them cold. [tetrascience.com/company/about](https://www.tetrascience.com/company/about)
- **Benchling — Partner Program (launched March 2023) + AWS Partner Network + startup track.**
  Benchling explicitly runs "Benchling for Startups" (core R&D platform at startup pricing,
  onboarding support for small teams) and a formal certified-partner program (currently
  services/implementation partners, not yet an open developer marketplace in the Opentrons
  sense). Also notable: Benchling has an existing Anthropic partnership letting scientists query
  Benchling data through Claude — a live example of exactly the kind of AI-plus-lab-data
  integration this project's positioning would sit next to.
  [benchling.com/startups](https://www.benchling.com/startups) ·
  [benchling.com/partnerships](https://www.benchling.com/partnerships) ·
  [Benchling — Partner Program launch](https://www.benchling.com/blog/introducing-the-benchling-partner-program)
- **Allotrope Foundation — paid consortium membership.** Membership (with license fees) gets
  training, technical support, and a seat in developing the Allotrope Data Format/Ontology —
  the one data standard [W3-protocol-translation.md](W3-protocol-translation.md) found with
  genuine commercial momentum. Joining early is a credibility move (same logic as joining
  IBBIS/Commec for biosecurity, per [W7](W7-safety-dualuse.md)) but has a real cost — worth
  weighing against just building Allotrope-compatible exports without formal membership at v0.
  [allotrope.org/join-us](https://www.allotrope.org/join-us)
- **SiLA Consortium — membership open to institutions, corporations, and individuals.**
  Nonprofit standards body for lab-device/data interfaces (SiLA 2 is the current, "state of the
  art" spec generation). Recently added Johnson & Johnson as a Core Member — signals real
  industry weight behind it. Membership benefits are explicitly framed as
  networking/advertising/sales, not just spec access — plausible as an early credibility/
  visibility move once there's something concrete (an instrument driver, an integration) to
  show. [sila-standard.com/join-us](https://sila-standard.com/join-us/)

## 3. CROs / make-on-demand vendors with API or white-label partner programs

**Gap — nothing found beyond what W2 already covers.** General web search for "CRO white-label
API partner" returns only generic custom-synthesis CRO service pages (Life Chemicals, Symeres,
Radleys, Criver, Chiroblock) — none advertise a white-label ordering API or a documented
third-party integration program. This is consistent with the pattern found throughout this
research pass: the enterprise-sales-mediated CRO layer simply hasn't built API partner surfaces
yet. **This is itself a data point, not just a gap** — it means there is no existing "plug into
CRO X's white-label API" shortcut; a startup here would be building the first one, not
integrating with one that already exists.

## 4. Complementary (non-competing) startups

- **Neuromorphic (Y Combinator, S26 batch)** — builds robots that move between workstations in
  an *existing* wet lab and operate its existing instruments, rather than requiring dedicated
  automation hardware; managed through natural-language interfaces (Slack, email, phone). This
  is structurally the closest live comparable to a pure-orchestration ("Version A," per D1 in
  [RESEARCH-PLAN.md](../RESEARCH-PLAN.md)) approach found anywhere in this research pass —
  it doesn't own instruments, it operates other people's. Worth tracking closely: it could be a
  direct competitor on the "software is the asset" thesis, or a potential integration partner if
  it ends up needing exactly the kind of execution-trace/verification layer this project's W6
  research identified as the open gap. [ycombinator.com/companies/neuromorphic](https://www.ycombinator.com/companies/neuromorphic)
- **MGI Tech / Genoria AI + Shanghai AI Laboratory — ProtoPilot & BioLab Bench** (announced July
  2026) — agents that translate experimental intent into physically executable actions on
  automated lab platforms. Chinese-market-facing, large-institution-backed, not an obvious
  startup partner, but a signal that this "translate intent → physical action" layer is being
  built by well-resourced players elsewhere too — relevant competitive context, not a partner
  candidate. [global-mgitech.com](https://global-mgitech.com/mgi-tech-and-shanghai-ai-laboratory-unveil-protopilot-and-biolab-bench-pioneering-physical-ai-for-life-sciences/)
- **General pattern confirmed, not new:** the broader 2026 "AI for science" wave is described
  industry-wide as relying on "lab-in-the-loop" partnerships between AI-design companies and
  robotic/automated execution platforms — consistent with everything W2 already found, but no
  *specific* additional named startup (beyond Neuromorphic and the MGI/Shanghai effort) surfaced
  as an obvious execution-partner candidate in this pass.

## 5. VCs and accelerators specifically active in this category

- **IQ Capital** — the same firm whose March 2026 industry analysis was already cited in
  [W7-addendum2](W7-addendum2-moe-eca-and-2026-update.md) for coining "Path C" (the decentralized,
  self-serve model this project is betting on). Their own investment thesis explicitly backs
  Periodic Labs and Lila Sciences, and frames the core industry problem exactly the way this
  project's research does: "the incentive structures for interoperability do not exist... this
  is unlikely to be solved by publishing a spec, but rather by embedding standardisation in the
  system that runs the lab." **This is the single most thesis-aligned VC found in this pass** —
  worth reading their full published thinking before any outreach, since they've already
  publicly reasoned through the exact gap (interoperability/standardization layer) this project
  is aiming at. [iqcapital.vc/insights/self-driving-labs-infrastructure-not-just-intelligence](https://www.iqcapital.vc/insights/self-driving-labs-infrastructure-not-just-intelligence)
- **Dimension** — invests specifically at the intersection of AI and life sciences, with stated
  focus areas including lab automation and "enterprise software that digitizes biology" — a
  plausible fit for a software-layer (not atoms-layer) pitch. No specific self-driving-lab deal
  confirmed in this pass — flagged as a gap requiring direct portfolio review.
  [crunchbase.com/organization/dimension-cdd0](https://www.crunchbase.com/organization/dimension-cdd0)
- **The Engine (MIT-affiliated)** — named specifically as a deep-tech pre-seed leader; MIT
  affiliation is relevant given TetraScience's own MIT-adjacent origin story (per earlier
  research) and general deep-tech/hard-science orientation. Check range: pre-seed/seed
  deep-tech checks broadly reported at $250K–$3M across accelerator-affiliated funds in this
  category. [waveup.com — Top Deep Tech VC Firms 2026](https://waveup.com/blog/top-deep-tech-and-hard-science-venture-capital-firms/)
- **Y Combinator** — confirmed as already funding at least one directly adjacent company
  (Neuromorphic, §4) in its S26 batch, and reported broader interest in "pharma's path to
  self-driving labs" as a 2026 trend area. A credible accelerator target given it's already
  placing bets in the exact category.
- **UK government signal (non-VC but funding-relevant):** the UK's Sovereign AI Unit issued an
  open call for autonomous-lab proposals in late 2025, and ARIA doubled its "AI Scientist"
  programme to £6M (12 funded projects). Non-dilutive/grant funding parallel to the NSF signal
  already found in [W2](W2-agent-customer.md) — UK grant programs are a second geography worth
  tracking alongside NSF.
  [waveup.com](https://waveup.com/blog/top-deep-tech-and-hard-science-venture-capital-firms/)
- **Gap:** Air Street Capital, Firstminute Capital searched directly — no confirmed self-driving-lab
  or lab-automation investment found for either in this pass; do not treat as targets without
  further portfolio-level research.

## 6. Standards bodies / consortia worth joining early

Covered together with §2 above where the body is vendor-run (Allotrope, SiLA). No additional
biosecurity-style consortium beyond IBBIS/Commec (already documented in
[W7-safety-dualuse.md](W7-safety-dualuse.md)) was found — Commec's model is specific to nucleic
acid synthesis and has no direct general-chemistry equivalent yet, which is itself consistent
with [SYNTHESIS.md §7](SYNTHESIS.md)'s finding that a general-purpose pre-execution screening
layer for chemistry doesn't currently exist as an off-the-shelf body to join.

---

## Net read

The clearest, most concrete finding in this pass: **Gamry already has a live technical
partnership with Novonix/Avrion** — the same company confirmed in
[W4-addendum](W4-addendum-electrochem-buyers-orbital.md) as a real, paying, enterprise-sales-
mediated electrochemistry buyer. That's a two-hop path (Gamry → Novonix's actual customer base)
worth more than any cold-outreach VC list. Second-clearest: **IQ Capital has already published
the exact thesis this project is testing**, in almost the same language CONCEPT.md uses — that
is either the best-aligned seed investor available, or evidence the thesis isn't as
contrarian/underexplored as the "neglected field" framing assumes, and worth reading closely
before treating it as pure validation.

---

## Sources

- [Opentrons — OEM Partnerships](https://opentrons.com/oem-partnerships)
- [Opentrons — Flex in Automated Workcells & Ecosystems](https://opentrons.com/oem-partnerships/automated-workcells)
- [Gamry — Why these companies partner with Gamry](https://www.gamry.com/electrochemistry-applications/gamry-partners/)
- [Barchart — Novonix and Gamry strategic collaboration](https://www.barchart.com/story/news/29901970/novonix-and-gamry-instruments-announce-strategic-collaboration-to-enhance-battery-testing-automation)
- [TetraScience — About / Tetra Partner Network](https://www.tetrascience.com/company/about)
- [Benchling — Startups](https://www.benchling.com/startups)
- [Benchling — Partner Program](https://www.benchling.com/partnerships)
- [Benchling — Introducing the Benchling Partner Program](https://www.benchling.com/blog/introducing-the-benchling-partner-program)
- [Allotrope Foundation — Join Us](https://www.allotrope.org/join-us)
- [SiLA Consortium — Join Us](https://sila-standard.com/join-us/)
- [Y Combinator — Neuromorphic](https://www.ycombinator.com/companies/neuromorphic)
- [MGI Tech / Shanghai AI Laboratory — ProtoPilot & BioLab Bench](https://global-mgitech.com/mgi-tech-and-shanghai-ai-laboratory-unveil-protopilot-and-biolab-bench-pioneering-physical-ai-for-life-sciences/)
- [IQ Capital — Self-driving labs = infrastructure, not just intelligence](https://www.iqcapital.vc/insights/self-driving-labs-infrastructure-not-just-intelligence)
- [Dimension — Crunchbase](https://www.crunchbase.com/organization/dimension-cdd0)
- [Waveup — Top Deep Tech & Hard Science VC Firms 2026](https://waveup.com/blog/top-deep-tech-and-hard-science-venture-capital-firms/)
