# Orchestration vendors — is the lab's software layer already commoditized?

Compiled 2026-09-11. Tasked as the highest-decision-value item left in pass 2
(`PASS-2-STATUS.md` §3, "Not started"). This file tests whether the software orchestration
layer for lab automation — the layer that would sit under a thin-API business (D1 Version A:
this project owns only software, other people's hardware executes) — is already commoditized
and sold as infrastructure, or whether it is bespoke, siloed, and locked to each hardware
vendor. If orchestration is already a commodity multiple vendors compete to sell, that both
helps (proves the layer is buildable/sellable) and hurts (proves it's already built, by
better-resourced incumbents) the thin-API thesis. If it is not commoditized — every lab is a
bespoke integration — the thin-API bet needs a different theory of why *this* project's
orchestration layer wins where five funded vendors have not consolidated the market.

Confidence tags: [confirmed] (primary source, directly states it) / [reported] (secondary
source or vendor claim, not independently verified) / [inferred] (synthesis from adjacent
facts) / [unverified] (found but not confirmed — flagged, not asserted).

Research method note: operating under the same budget as the rest of pass 2 — hard cap of
~10-12 WebSearch calls, WebFetch preferred against known vendor/press URLs. No sub-agents.
File written with skeleton + TODOs first, filled incrementally.

---

## 0. TL;DR

| Vendor | Sells | Pricing disclosed? | External programmatic API? | Customer base | Openness |
|---|---|---|---|---|---|
| Biosero (GBG) | Software + integration services, hardware-agnostic | No — project-priced ($15–28M pharma contracts) | Integration API for customer's own team; no public dev API | Enterprise pharma (named-value contracts), some academic/COVID-era donations | Proprietary drivers; no standards-body participation found |
| Artificial | Cloud SaaS, software-only | No | Most open on paper: Python dialect, GraphQL/gRPC/REST, speaks SiLA at device layer | One unnamed pharma case study; funding figure unverified | Mixed — open device protocol (SiLA), proprietary orchestration core |
| Synthace (Antha) | Cloud SaaS, experiment-design layer (adjacent to, not squarely, orchestration) | No | Unconfirmed either way — real gap | Oxford BioMedica (named), Tecan partnership | No evidence of open standards adoption; least documented of the four |
| Cellario (HighRes Biosolutions — NOT Thermo Fisher/Siemens, correcting the task brief) | Software bundled with/anchored to HighRes hardware, some 3rd-party integration | No | Integration API for customer's own team; no public dev API | No named customers; widely cited as one of two dominant scheduling engines in biopharma (with Thermo's Momentum) | Proprietary; no standards-body participation found |
| OPC UA LADS | Not a vendor — free open device-interoperability standard (OPC Foundation + SPECTARIS + VDMA, released Jan 2024) | Free | N/A — it's the protocol layer other vendors' APIs would sit on | N/A | Fully open; adoption by named vendors not confirmed this pass |

Also relevant: **SiLA** (2008, open consortium standard, gRPC-based) — the more mature open
device-protocol effort, and the one concrete point of contact found between an open standard and
a commercial orchestration vendor (Artificial).

**Headline finding:** the orchestration layer is contested — four to five well-funded, multi-
year commercial efforts plus two open standards bodies — but not commoditized. Every commercial
vendor sells enterprise software (quote-only pricing, project-scale deals, no public self-serve
API), not infrastructure. See §8.

---

## 1. Biosero

**What it sells.** Software-only lab orchestration, sold under the "Green Button Go" (GBG)
product line: GBG Scheduler (single-workcell execution/scheduling) and GBG Orchestrator
(multi-workcell, cross-instrument, cross-software coordination — LIMS, ELN, AI tools) with a
"Transportation Manager" module for tracks/conveyors/robotic transport
[confirmed, biosero.com product pages, fetched 2026-09-11]. Biosero is a hardware-agnostic
integrator: it does not manufacture liquid handlers or readers, it writes "Device Drivers" for
partner equipment and sells the coordination layer plus systems-integration services on top
([Green Button Go Orchestrator product page](https://biosero.com/products/green-button-go-orchestrator/), fetched 2026-09-11).

**Ownership and financial health.** Biosero is owned by BICO Group (Swedish public company,
formerly CELLINK), which acquired it for up to $165M
([BICO press release](https://bico.com/bico-in-the-press/bico-group-expands-into-software-with-up-to-165m-biosero-acquisition/)).
BICO's Lab Automation segment (Biosero is the core asset in it) fell 58% organically in Q2 2025
to SEK 48M, down from SEK 130M in Q2 2024, attributed to "fewer project starts and delays in
Biosero" — even as Biosero simultaneously announced a $15.2M pharma contract in the same period
([Investing.com on BICO Q2 2025](https://www.investing.com/news/company-news/bico-group-q2-2025-slides-reveal-steep-revenue-decline-lab-automation-challenges-93ch-4199143), Aug/Sept 2025;
[Biosero press release, $15.2M contract, Sept 2025](https://biosero.com/news-and-media/biosero-to-deliver-15m-integrated-lab-automation-solutions-for-a-global-pharma-customer/)).
BICO has been actively divesting other units (MatTek/Visikol sold to Sartorius for $80M, April
2025; Ginolis divested 2023) while stating lab automation is meant to be its remaining core
focus — a company betting its future on this segment while that segment's organic growth is
sharply negative is a real signal about market conditions, not just about Biosero specifically
[reported, multiple sources above].

**Pricing model.** Not disclosed publicly at any level of specificity. Deals are structured as
large project-based systems-integration contracts (the $15.2M and an earlier $28M pharma
contract are multi-year "solutions" engagements, not per-seat or metered software pricing)
[confirmed, press releases above]. No public price list, no self-serve tier found.

**Programmatic interface.** GBG Orchestrator explicitly advertises both a GUI (desktop
"Workflow Designer," web "Workflow Conductor") and a programmatic layer — "APIs for programmers
to inject advanced logic and controls into every workflow" [confirmed, product page]. This is
real, but it is API-as-extensibility-hook for the customer's own integration team, not a
published external developer API or SDK an outside AI agent could discover and call against an
unaffiliated lab. No public API reference documentation was found.

**Customer base.** Enterprise pharma, evidenced by two large named-value contracts (>$40M
combined across 2024–2025) with unnamed "global pharma" customers; earlier press (2020) shows
Biosero donating GBG licenses for COVID-19 response work, suggesting some academic/public-health
reach too [reported].

**Openness.** Proprietary. Device integration runs through Biosero-authored drivers, not an
open published schema; no evidence of a public data-format spec, open-source components, or
standards-body involvement (contrast with OPC UA LADS/SiLA below, neither of which Biosero's
public materials mention adopting). Locked-in in the conventional enterprise-software sense: you
buy the integration from Biosero.

## 2. Artificial (Artificial Inc / artificial.io)

**Naming collision, flagged explicitly.** There are two unrelated companies called "Artificial."
The lab-orchestration company this file is about is **Artificial, Inc.**, Palo Alto, CA,
B2B SaaS for biotech/life-sciences lab automation. A **separate, unrelated company**,
**Artificial Labs** (UK, insurance underwriting/broking software, unrelated field), currently
holds the `artificial.io` domain and raised a $45M Series B in Feb 2026
([artificial.io blog post](https://artificial.io/company/blog/artificial-labs-raises-usd45m-series-b-to-accelerate-global-growth/), confirmed
by direct fetch 2026-09-11 — the site is explicitly insurance-broking software, not lab
software). This is a real risk for anyone researching this space casually: search results and
even the domain itself conflate the two. All findings below are sourced from the Microsoft
customer-story page and an independent academic paper about the lab-software company, not from
artificial.io.

**What it sells.** Cloud-based, software-only lab orchestration platform that coordinates both
robotic and manual (human-performed) tasks — explicitly marketed as keeping a human in the loop
rather than assuming full robotic automation
([Microsoft Azure customer story](https://www.microsoft.com/en/customers/story/21715-artificial-linux-on-azure), fetched via search 2026-09-11).
Runs on Azure, including on-premises-connected deployments for customers with data-residency
requirements [reported, Microsoft case study].

**Programmatic interface — the most open of the vendors surveyed here on paper.** An academic
paper describing the platform (Artificial-affiliated authors; not independently peer-reviewed
confirmation of production use) states the system exposes a "simplified dialect of Python" for
programmatic orchestration, plus GraphQL, gRPC, and REST APIs with pre-built client libraries
for developers, and that it communicates with instruments over HTTPS/gRPC including SiLA — the
open lab-device interoperability standard (see §6) — alongside local APIs for ML frameworks
(scikit-learn, TensorFlow, PyTorch)
([arXiv:2504.00986, "Accelerating drug discovery with Artificial: a whole-lab orchestration and
scheduling system for self-driving labs"](https://arxiv.org/html/2504.00986), fetched 2026-09-11).
This is the clearest description found in this survey of a vendor offering a genuine external
programmatic interface rather than a GUI-first workflow designer with an API bolted on.
**Caveat:** the paper's only worked example is a single proof-of-concept — self-driving virtual
screening for a SARS-CoV-2 protease target using NVIDIA BioNeMo models — not a named production
customer deployment. No evidence was found this pass of an external, unaffiliated third party
(let alone an AI agent operated by someone outside the customer's own org) actually calling this
API against a live physical instrument.

**Hardware integration.** Instrument drivers for Tecan, Thermo, Hamilton, Agilent; also
integrates with — i.e., can sit *above* — competing schedulers including Cellario and Thermo's
Momentum, positioning itself as an orchestration layer over other vendors' scheduling layers
[reported, arXiv:2504.00986].

**Customers.** Microsoft's case study cites one unnamed "leading US pharmaceutical and
biotechnology company" using the platform to accelerate vaccine-delivery-mechanism work
[reported]. No customer list, logos, or case-study count beyond this was found. Total funding
reported by a secondary aggregator (startupintros.com) as $67.0M across 2 rounds — **not
independently confirmed**, flagged as [unverified].

**Pricing.** Not disclosed anywhere found.

**Openness.** Mixed and, on the evidence here, the most standards-friendly of the five: it
explicitly speaks SiLA (open, vendor-neutral) at the instrument layer and offers REST/GraphQL at
the top, rather than only a proprietary driver ecosystem. But the orchestration logic itself
("simplified dialect of Python") and the platform internals are proprietary SaaS — openness is
at the edges (device protocol, API surface), not in the core.

## 3. Synthace

**What it sells.** "Antha," a cloud software platform for programming/designing lab automation
experiments (liquid-handling protocols, DOE-style experiment design) without requiring the
scientist to write device-level code — biologist-facing, design-of-experiments-oriented, rather
than an operations/scheduling layer like Biosero or Cellario
([bio.dev tool listing](https://bio.dev/tools/antha-synthace); [Synthace/JMP customer story](https://www.jmp.com/en_us/customer-stories/synthace.html), both fetched via search 2026-09-11).
Positioned closer to "experiment design + automation programming" than to "whole-lab
orchestration/scheduling" — a materially different layer of the stack than Biosero/Cellario/
Artificial, worth flagging since the task description grouped it with orchestration vendors but
its own marketing centers on experiment design and DOE-driven automation.

**Status.** Independent, UK-based (Synthace Limited), still operating as of this search
(2026-09-11) — a search for a 2024 acquisition or Antha shutdown found no evidence of either;
company news page and product site (antha.com / synthace.antha.com) are both live [confirmed
via WebSearch, no corroborating negative evidence found]. This should be read as "no evidence
found of a shutdown or acquisition," not as strong positive confirmation of current scale or
health — company financials were not located this pass.

**Customers.** Oxford BioMedica is the one named case study surfaced, reporting a 3–10x increase
in viral vector titer using Antha in combination with JMP statistical software
[reported, JMP customer story]. Partnership with Tecan announced 2020 for purification
optimization in bioprocess development
([BusinessWire, June 2020](https://www.businesswire.com/news/home/20200611005366/en/Synthace-and-Tecan-Announce-Collaboration-to-Accelerate-Purification-Optimization-in-Process-Development-through-Augmented-Lab-Automation)).
No broader customer count, logo wall, or revenue figures found.

**Programmatic interface.** Not clearly documented in public sources found this pass. Antha is
described as working "with the dispensers and automation hardware already present in the lab,"
implying a device-integration layer exists, but no API reference, SDK, or statement about
external/third-party programmatic access (as opposed to the scientist's own no-code/low-code
authoring inside Antha) was found. Treated as **unconfirmed either way** — a real gap, not a
negative finding.

**Pricing.** Not disclosed. No evidence of a public price list or self-serve tier.

**Openness.** No evidence of open-sourcing, open data-format publication, or standards-body
participation (no SiLA/OPC UA LADS mention found). Apparent proprietary SaaS, same as the other
commercial vendors here, but with the least public technical documentation of the group —
which limits how confidently anything can be said about its openness one way or the other.

## 4. Cellario (Thermo Fisher / Siemens)

**Correction to the task brief.** Cellario is made and sold by **HighRes Biosolutions**, not
Thermo Fisher or Siemens. HighRes Biosolutions was founded 2004 by Louis Guarracina and is
reported acquired by **Axel Johnson** (a Swedish family-owned investment group), not by Thermo
Fisher or Siemens
([Tracxn company profile](https://tracxn.com/d/companies/highres-biosolutions/__xO9oSbyNfiUSKk2YicytVFuWMSFf189NYAC2TdC0WYo), via search 2026-09-11).
No evidence of a Thermo Fisher or Siemens ownership stake in Cellario/HighRes was found — this
appears to be a conflation with **Thermo Fisher's own, separate, competing product**, "Momentum"
Workflow Scheduling Software, which several search results describe as Cellario's direct
competitor rather than corporate sibling
([Thermo Fisher Momentum product page](https://www.thermofisher.com/order/catalog/product/MOMENTUM), via search 2026-09-11). Flagging this
clearly since the task brief's framing was wrong and it's worth correcting rather than silently
research-washing it into the write-up.

**What it sells.** Whole-lab orchestration software, two components: "Cellario OS" (foundational
orchestration/integration layer) and "Cellario Scheduler" (protocol execution engine)
([HighRes lab-orchestration page](https://www.highres.com/lab-orchestration), fetched 2026-09-11).
HighRes is also a hardware maker (AutoPod, FlexPod, Prime liquid handlers) — so unlike Biosero,
Cellario is **not** a hardware-agnostic pure-software play; it is a hardware vendor's software
layer that also, per its own marketing, integrates non-HighRes third-party instruments
("500+ lab instruments") [reported, HighRes site]. This makes Cellario simultaneously an
argument for and against commoditization: it proves a hardware vendor can sell orchestration
software as leverage across a wide instrument base, but the core motive is still to sell/anchor
HighRes hardware, not to be a neutral software layer.

**Programmatic interface.** HighRes's own marketing states Cellario exposes "flexible APIs to
integrate with your LIMS, ELNs, analytics platforms, and AI tools" and "well-defined APIs, and
comprehensive developer tools" [confirmed via direct fetch of highres.com/lab-orchestration,
2026-09-11]. As with Biosero, this reads as integration tooling for the customer's own
automation/IT team, not a published external developer API — no public API reference
documentation was found, and no evidence of an outside party (agent or otherwise) calling it
against an unaffiliated lab.

**Hardware integration.** 500+ lab instruments claimed; named integration partners include
Benchling, Cenevo, Scigilian, TetraScience alongside native support for HighRes's own hardware
line [reported, HighRes site].

**Customers.** No named customer list found this pass — SelectScience and AAAS product listings
describe the software generically without disclosing named accounts. Widely cited in lab-
automation trade press as one of the two dominant scheduling engines in biopharma automation
(the other being Thermo's Momentum), suggesting real market penetration even without named
logos [inferred from repeated trade-press framing, not a hard count].

**Pricing.** Not disclosed.

**Openness.** Proprietary; no evidence of open-sourcing or standards-body participation
(no SiLA/OPC UA LADS mention found in HighRes's own materials this pass).

## 5. OPC UA LADS (Lab Automation Device Standard)

**What it is.** Not a vendor — a **free, open, manufacturer-independent communication standard**
for laboratory and analytical devices, developed jointly by the OPC Foundation, SPECTARIS
(German trade association for optics/precision instruments), and VDMA (German mechanical
engineering trade association), released January 2024
([OPC Foundation LADS page](https://opcfoundation.org/markets-collaboration/lads/); [OPC Foundation reference spec](https://reference.opcfoundation.org/LADS/v100/docs/4), both fetched
2026-09-11). Built on OPC UA — the same industrial-automation interoperability standard used
widely in manufacturing (Industry 4.0) — over TCP/IP, using standard web transports.

**What problem it targets.** Exactly the fragmentation problem this file is investigating: "lab
environments comprise diverse specialized devices from multiple manufacturers... different
interfaces and data formats make it difficult to network these devices with each other and to
integrate them into existing IT infrastructures" [confirmed, direct quote from OPC Foundation
LADS page]. LADS defines a common device-level information model (monitoring & control,
notification, program/result management, asset management/maintenance) so any conforming
instrument can be discovered and driven the same way regardless of manufacturer.

**Adoption is the open question.** The OPC Foundation's own page did not disclose which vendors
have shipped LADS-conformant instruments, and no vendor adoption list was found this pass —
flagged as a real gap rather than inferred either way. The standard is young (released Jan 2024,
less than two years old as of this writing) and none of the four commercial vendors surveyed
above (Biosero, Artificial, Synthace, Cellario/HighRes) mention LADS specifically in their own
public materials found this pass — though Artificial does mention supporting **SiLA**, a
related-but-distinct open standard (see §6), which suggests the commercial orchestration layer
is at least somewhat standards-aware even where LADS specifically hasn't shown up yet.

**Cost/access.** Standard adoption is free; the OPC Foundation states selected development kits
are available [reported, search summary of opcfoundation.org and slas.org/resources/standards/
opc-ua-lads/]. This is a genuinely open, non-proprietary specification — the strongest "open"
data point in this survey, in contrast to every commercial vendor's proprietary driver
ecosystem.

**What it does NOT do.** LADS standardizes the *device-to-software* interface layer (how an
instrument exposes its state and controls). It does not itself provide scheduling, workflow
orchestration across multiple devices, or a hosted service — that remains the job of Biosero/
Cellario/Artificial/Synthace-type products, which could in principle sit *on top of* LADS-
conformant instruments rather than needing bespoke per-instrument drivers. In other words, LADS
is a candidate answer to "how would a thin orchestration layer avoid needing proprietary driver
relationships with every hardware vendor" — but its adoption curve, not its technical soundness,
is the unresolved variable.

## 6. Is there a real "operating system for the lab" convergence?

**Partial, and it's happening at the device-protocol layer, not the orchestration layer.**

Two open standards exist and are real, live, standards-body-governed efforts aimed exactly at
this problem:

- **SiLA** (Standardization in Lab Automation) — founded 2008 by device suppliers, systems
  integrators, and pharma/biotech companies as a not-for-profit consortium; SiLA 2 uses gRPC/
  HTTP2; open-source reference implementations exist in four languages; explicitly free and
  open, and is partnering with AnIML (Analytical Information Markup Language) for data capture
  ([SLAS SiLA resource page](https://www.slas.org/resources/standards/sila/); [SiLA vendor white
  papers](https://sila-standard.com/wp-content/uploads/2021/06/SiLA-for-instrument-vendors-WhitePaper.pdf), via search 2026-09-11).
- **OPC UA LADS** — newer (Jan 2024), backed by the OPC Foundation plus two German industrial
  trade associations, also free and open (§5 above).

Both are ~15+ years and ~2 years old respectively, both are free, and — critically — **one
commercial vendor in this survey (Artificial) explicitly states it speaks SiLA at the instrument
layer.** That is the convergence signal: a device standard exists, is maintained by a real
consortium including pharma companies as members (not just device vendors marketing at each
other), and at least one orchestration vendor already builds on it rather than around it.

But this does not add up to "operating system for the lab" in the sense of a single dominant
orchestration layer multiple hardware vendors are converging into, the way iOS or Android
converged mobile hardware. What exists instead:

- A **device-level interoperability standard** (SiLA/LADS) that, if adopted broadly, would let
  any orchestration vendor talk to any conformant instrument without a bespoke driver. This is
  the plumbing-standardization layer, analogous to USB or POSIX — necessary but not itself an OS.
- **No single dominant orchestration/scheduling layer.** Biosero (GBG), HighRes (Cellario), and
  Thermo Fisher (Momentum) are the three names that repeatedly surface as the market's actual
  scheduling engines, each proprietary, each tied to (or at minimum favoring) its own hardware
  and driver ecosystem, with no public evidence any one has become the de facto standard the way
  a cloud hypervisor or a mobile OS did. Artificial explicitly markets itself as a layer that can
  sit *above* Cellario or Momentum rather than replacing them — evidence the market itself
  treats scheduling as a fragmented, multi-vendor layer today, not a converged one.
- **Every vendor surveyed is proprietary at the orchestration/workflow level**, even where they
  adopt open standards at the device layer. None of the four commercial products found this pass
  publish an open workflow/data-format spec analogous to what SiLA does for device control.

So: convergence is real but partial and one layer down from where it would need to be to answer
"is the software layer commoditized." The device-protocol layer is converging (slowly, on open
standards). The orchestration/scheduling layer — the layer a thin-API business would actually
need to either build or rent — is still fragmented across several proprietary, enterprise-sales,
project-priced vendors with no public evidence of network effects or platform dominance by any
one of them.

## 7. Does any vendor's existence prove or disprove commoditization?

**Disprove, on balance — but not cleanly, and the evidence cuts both ways within individual
vendors.**

Arguments that the layer IS becoming commoditized:
- Five distinct efforts exist (four vendors + one open standard, plus SiLA as a sixth adjacent
  effort), all targeting overlapping problems, several with real revenue and real pharma
  customers. A market with this many serious, funded, multi-year attempts is not a market
  nobody has tried to commoditize.
- Two open, free, standards-body-governed protocols exist (SiLA since 2008, OPC UA LADS since
  2024) specifically aimed at eliminating the proprietary-driver bottleneck, and at least one
  commercial orchestration vendor already builds on one of them.
- Artificial's positioning — a layer that sits *above* Cellario and Momentum rather than
  replacing them — is itself evidence the market is stratifying into layers (device drivers →
  scheduling → cross-lab orchestration → AI-driven decisioning), which is what a commoditizing,
  specializing market looks like.

Arguments that it is NOT commoditized, or that commoditization has stalled short of where a thin
-API business needs it:
- **No public pricing exists for any of the four commercial vendors.** Commoditized software
  markets have public, comparable price lists (see: cloud compute, CRM seats). Enterprise-sales,
  quote-only, multi-year-project pricing (Biosero's $15–28M contracts) is the opposite signature
  — it says value is still captured through bespoke, high-touch, integration-heavy deals, not
  standardized units.
- **None of the four vendors publish an external developer API a genuine outside third party
  could self-serve against.** Every "API" found in this survey is integration tooling for the
  customer's own IT/automation team, not a public API product. This directly mirrors the finding
  in `execution-platforms.md` (PASS-2-STATUS.md §2.5) and `cloud-lab-survivors.md` about
  execution vendors: an "API" mentioned in marketing materials is not the same claim as
  "an unaffiliated external caller can hit this endpoint today."
- **BICO's Q2 2025 numbers** (58% organic decline in the segment containing Biosero, even while
  landing large contracts) suggest the market for this software is not scaling the way a
  commoditizing, expanding software category would — it's read here as a market with lumpy,
  large, slow enterprise deals rather than a proliferating self-serve customer base.
- **The device-protocol standards are real but young or thin on confirmed adoption.** LADS is
  under two years old with no vendor-adoption list found. SiLA is 15+ years old but this survey
  found only one commercial vendor (Artificial) explicitly claiming to speak it — not the broad
  multi-vendor adoption a mature, converged standard would show.

**Net read:** the market has enough independent, funded, multi-year attempts at a lab
orchestration layer that "nobody has tried to build this" is false — several serious players
have. But none of them look like a commoditized, low-margin, self-serve infrastructure layer the
way cloud compute or CI/CD did. They look like enterprise software sold the way enterprise
software was sold in 2005: project-priced, quote-only, integration-heavy, vendor-locked at the
workflow layer even where the underlying device protocol is open. That is a *different* kind of
evidence than "commoditized" — it is closer to "the market has been tried, repeatedly, and has
consistently landed on relationship-priced enterprise sales rather than commoditized
self-serve," which is the same pattern PASS-2-STATUS.md §2.7 found on the execution side.

## 8. Bottom line

**The orchestration layer is not commoditized enough, on the evidence gathered here, for D1
Version A (thin software layer, others own the hardware) to be viable as currently framed —
and this file's own finding rhymes exactly with §2.7 of PASS-2-STATUS.md on the execution side.**

The specific reasons:

1. **The software layer already has serious, funded, multi-year competition** — Biosero (BICO-
   owned, $165M acquisition, active pharma contracts), HighRes/Cellario (established since
   2004, hardware-anchored), Artificial (funded SaaS, genuinely open API surface on paper), and
   Thermo Fisher's own Momentum. A new entrant selling "software that orchestrates other
   people's lab hardware" is not filling an empty niche — it is a sixth or seventh attempt at a
   market four to five well-resourced players have been working for years, in some cases
   decades.
2. **None of those players sell it as commodity infrastructure.** Every one of them sells it as
   enterprise software: quote-only pricing, multi-million-dollar project engagements, integration
   services bundled with the software, no public API a genuine external third party can discover
   and call today. If the layer were commoditized, at least one of five serious attempts should
   show public pricing or a self-serve API by now. None does.
3. **The one clear opening is standards-based, not vendor-based**: OPC UA LADS and SiLA are real,
   free, open protocols that — if broadly adopted — would let a new orchestration entrant talk to
   instruments without needing bespoke driver relationships with every hardware manufacturer,
   which is the single biggest moat every incumbent here currently has. But adoption is thin
   (LADS is <2 years old with no confirmed vendor list; SiLA is old but this survey found only
   one commercial adopter). **A thin-API business today would still need to either build the
   driver layer itself (repeating the incumbents' core investment) or bet on a standards-adoption
   curve that hasn't happened yet.**
4. **This reframes, rather than kills, D1 Version A.** The finding is not "the orchestration
   layer is commoditized and therefore taken" (which would make a thin layer pointless) nor
   "nobody has thought of this" (which would make it wide open). It is closer to: the layer is
   *contested but not commoditized*, several incumbents have chosen enterprise-sales economics
   over infrastructure economics even after years of trying, and the open standards that could
   change that calculus exist but are early. That is a real opening for a thin-API entrant **only
   if** it either (a) rides the LADS/SiLA adoption curve as a genuinely open, self-serve
   alternative to the proprietary incumbents — the AWS-vs-on-prem-enterprise-software framing
   CONCEPT.md §7 already commits to — or (b) picks a narrow enough hardware/protocol slice that
   it doesn't need the full incumbent driver catalog on day one. Neither path is proven here; both
   are at least still open, which is a meaningfully different conclusion than "this layer is
   commoditized, so this business shape doesn't work," and also different from "this layer has
   never been tried, so the field is empty."
5. **The strongest single caution this file adds to the rest of the pass:** the same
   pattern PASS-2-STATUS.md §2.7 found on the execution side — well-resourced players
   repeatedly choosing relationship-priced, human-mediated, enterprise-sales delivery over
   metered self-serve infrastructure — shows up again here, one layer down, in the software that
   would sit under any execution API. That is now two independent layers of this stack (physical
   execution access, and the orchestration software above it) where the market has had the means
   and the motive to commoditize and has consistently not done so. Whatever is causing that
   pattern (§2.7's open question) is not specific to hardware economics — it reaches into pure
   software too, which argues against "the software layer is easy, it's the hardware/lab-space
   economics that are hard" as an explanation, and for something structural about how labs as
   customers buy, that the rest of this research pass should keep chasing.

---

## Sources

**Biosero**
- [Green Button Go Orchestrator product page](https://biosero.com/products/green-button-go-orchestrator/) (biosero.com, fetched 2026-09-11)
- [BICO Group expands into software with up-to-$165M Biosero acquisition](https://bico.com/bico-in-the-press/bico-group-expands-into-software-with-up-to-165m-biosero-acquisition/) (bico.com)
- [BICO Group Q2 2025 slides reveal steep revenue decline, Lab Automation challenges](https://www.investing.com/news/company-news/bico-group-q2-2025-slides-reveal-steep-revenue-decline-lab-automation-challenges-93ch-4199143) (Investing.com, Aug/Sept 2025)
- [Biosero to deliver $15.2M integrated lab automation solutions for a global pharma customer](https://biosero.com/news-and-media/biosero-to-deliver-15m-integrated-lab-automation-solutions-for-a-global-pharma-customer/) (biosero.com, Sept 2025)
- [BICO company Biosero has signed an agreement to develop laboratory automation solutions to a value of 28 MUSD](https://biosero.com/news-and-media/bico-company-biosero-has-signed-an-agreement-to-develop-laboratory-automation-solutions-to-a-value-of-28-musd/) (biosero.com)
- [BICO's 3rd exit: MatTek and Visikol sold for $80M](https://3dprint.com/317289/bicos-3rd-exit-under-ceo-maria-forss-mattek-and-visikol-to-be-sold-for-80m/) (3DPrint.com)

**Artificial**
- [arXiv:2504.00986 — "Accelerating drug discovery with Artificial: a whole-lab orchestration and scheduling system for self-driving labs"](https://arxiv.org/html/2504.00986) (fetched 2026-09-11)
- [Microsoft customer story — Artificial orchestrates labs and augments scientific research with Azure and Azure AI services](https://www.microsoft.com/en/customers/story/21715-artificial-linux-on-azure) (microsoft.com)
- [artificial.io — Artificial Labs raises $45M Series B](https://artificial.io/company/blog/artificial-labs-raises-usd45m-series-b-to-accelerate-global-growth/) (this is the UNRELATED insurance company that currently holds the artificial.io domain — fetched directly 2026-09-11 to confirm the mismatch)
- Funding figure ($67.0M / 2 rounds) for the life-sciences "Artificial, Inc." sourced only from startupintros.com — [unverified], not independently corroborated.

**Synthace**
- [Antha (Synthace) — bio.dev tool listing](https://bio.dev/tools/antha-synthace)
- [Synthace customer story — JMP](https://www.jmp.com/en_us/customer-stories/synthace.html)
- [Synthace and Tecan announce collaboration, June 2020](https://www.businesswire.com/news/home/20200611005366/en/Synthace-and-Tecan-Announce-Collaboration-to-Accelerate-Purification-Optimization-in-Process-Development-through-Augmented-Lab-Automation)
- Synthace company/news pages (synthace.com, antha.com, synthace.antha.com) — checked live 2026-09-11 via search, no acquisition/shutdown evidence found.

**Cellario / HighRes Biosolutions**
- [HighRes lab-orchestration page](https://www.highres.com/lab-orchestration) (fetched directly 2026-09-11; note: highresbio.com/software/cellario/scheduling-software 301-redirects here)
- [Tracxn — HighRes Biosolutions company profile](https://tracxn.com/d/companies/highres-biosolutions/__xO9oSbyNfiUSKk2YicytVFuWMSFf189NYAC2TdC0WYo) (acquisition-by-Axel-Johnson claim)
- [Thermo Fisher Momentum Workflow Scheduling Software](https://www.thermofisher.com/order/catalog/product/MOMENTUM) (competing product, cited to correct the task brief's Thermo Fisher/Siemens attribution)
- [SelectScience — Cellario Whole Lab Automation Software](https://www.selectscience.net/product/cellario-tm-whole-lab-automation-software)

**OPC UA LADS**
- [OPC Foundation — LADS market collaboration page](https://opcfoundation.org/markets-collaboration/lads/) (fetched directly 2026-09-11)
- [OPC Foundation reference spec — LADS v1.00, §4 General information](https://reference.opcfoundation.org/LADS/v100/docs/4)
- [SLAS — OPC UA LADS resource page](https://www.slas.org/resources/standards/opc-ua-lads/)

**SiLA**
- [SLAS — SiLA resource page](https://www.slas.org/resources/standards/sila/)
- [SiLA for instrument vendors — white paper (PDF)](https://sila-standard.com/wp-content/uploads/2021/06/SiLA-for-instrument-vendors-WhitePaper.pdf)
- [SiLA standards page](https://sila-standard.com/standards/)

**Not independently verified / flagged gaps**
- No vendor-adoption list found for OPC UA LADS.
- No pricing found, at any specificity, for Biosero, Artificial, Synthace, or Cellario.
- Synthace's external API existence is unconfirmed either way — not a negative finding, a gap.
- Artificial's $67.0M funding figure is single-secondary-sourced and unverified.
- `https://www.artificial.com/` returned an HTTP 522 (server error) on fetch attempt 2026-09-11
  and was not reachable this pass — if this is the correct life-sciences-Artificial domain, its
  own site content has not been directly verified here; all Artificial (lab software) claims
  above rest on the Microsoft case study and the arXiv paper only.
