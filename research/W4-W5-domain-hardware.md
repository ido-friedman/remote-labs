# W4/W5 — Domain Selection Matrix & Hardware Cost Floor

Desk research in support of K3 ("does a viable domain exist?"). Compiled 2026-09-07 via web
search against vendor pricing/spec pages, used-equipment marketplaces, core-facility rate cards,
and recent self-driving-lab papers. Confidence is marked per section — this is fast desk research,
not a procurement-grade BOM, and several numbers (esp. cycle time, cost/run) are order-of-magnitude
estimates rather than sourced figures.

---

## W5 — Hardware and the cost floor

### Liquid handling platforms

| Platform | List price (new) | Used/secondary | API / automation path | Source |
|---|---|---|---|---|
| Opentrons OT-2 | ~$10,000 entry, historically; a 2026 aggregator reports $15,950 (up ~78% since 2024) | Appears on eBay/LabX occasionally, no strong secondary market yet (still in production, mid-market) | **Yes** — open-source Python Protocol API, HTTP API, widely used in academic self-driving-lab papers. This is the reason it shows up in nearly every low-budget SDL paper. | [opentrons.com/robots/ot-2](https://opentrons.com/robots/ot-2), [GrabaRobot 2026 price guide](https://www.grabarobot.com/blog/opentrons-lab-automation-robot-price-guide-2026/) |
| Opentrons Flex | Base ~$24,950–26,400; cheapest pipette-equipped config ~$30,925; NGS workstation config ~$55,100 | Too new for a real used market yet | Yes — same Python API lineage as OT-2, plus gripper/robotic-arm extensions | [opentrons.com/robots/flex](https://opentrons.com/robots/flex), [GrabaRobot](https://www.grabarobot.com/blog/opentrons-lab-automation-robot-price-guide-2026/) |
| Tecan (Freedom EVO / Fluent) | New systems reportedly run well into six figures depending on config (no public list price found — quote-only) | Used Freedom EVO units on eBay/DOTmed/LabX in the **$4,700–$7,000** range for base units (arms/heads sold separately, often need refurbishment) | Tecan EVOware has a scripting/automation layer; API access is vendor-mediated, not open like Opentrons | [LabX Tecan listings](https://www.labx.com/product-a/tecan-liquid-handler), [DOTmed Tecan](https://www.dotmed.com/browse/equipment/laboratory/analytical-lab/liquid-handling/tecan/) |
| Hamilton (STAR/STARlet/Vantage) | Reported range **$100,000–$2,000,000** for full liquid-handling systems (Excedr cost guide, secondary source, not a vendor price list) | Used Hamilton units exist on LabX/DOTmed/EquipNet but pricing wasn't itemized in this pass | Hamilton has a documented VENUS/HSL scripting layer; used heavily in academic SDL papers (e.g. the S-Cell system referenced below) | [Excedr: How Much Does a Liquid Handler Cost](https://www.excedr.com/blog/how-much-does-a-liquid-handler-cost) — **confidence: medium, secondary source** |
| Chemspeed | No pricing found (quote-only, high end, chemistry-synthesis-oriented rather than pure liquid handling) | Not observed on general marketplaces in this pass | Vendor automation software (Autosuite); scripting exists but is more closed than Opentrons | — **confidence: low, gap** |
| General new automated liquid handlers (market-wide) | **$20,000–$200,000** depending on throughput/automation level | — | — | [Excedr](https://www.excedr.com/blog/how-much-does-a-liquid-handler-cost) — secondary source |

**Read:** Opentrons is the only platform in this set with a genuinely open, well-documented API and
an active secondary/DIY-SDL ecosystem — which is exactly why it's the default in nearly every
academic self-driving-lab paper found in this pass (see BRINE, SALSA below). Tecan/Hamilton/Chemspeed
are enterprise-grade, vendor-mediated, and 5–50x the cost; they're a stage-3+ purchase, not a
starting point. **This directly supports RESEARCH-PLAN.md's prior** that used equipment is
meaningfully cheaper and under-explored, and that API availability (not raw capability) is the
often-undocumented blocker.

### Potentiostats (electrochemistry)

| Vendor / line | Pricing | API / automation | Source |
|---|---|---|---|
| BioLogic SP-50e | Marketed explicitly as a "cost-effective education potentiostat" (±1A range, suited to battery/supercapacitor/fuel-cell work) — **no public price found**, quote-only | Not established in this pass | [biologic.net/products/sp-50e-potentiostat](https://www.biologic.net/products/sp-50e-potentiostat/) — **confidence: low on price, gap** |
| BioLogic SP-150/SP-300/VMP2 (used) | Used units surface on eBay/ArtisanTG; no consistent price extracted | — | [ArtisanTG BioLogic VMP2](https://www.artisantg.com/88172-1/BioLogic-VMP2) |
| Gamry Interface 1010E / Reference 600/3000 | No public price found (quote-only) | **Yes — ToolkitPy**, a real Python API explicitly pitched for integrating a potentiostat into a robotic/automated workflow (pumps, robotic arms, etc.) | [Gamry ToolkitPy brochure](https://www.gamry.com/assets/uploads/ToolKitPy-Brochure_final.pdf), [Gamry webinar](https://www.gamry.com/resources-2/webinars/celerating-automated-electrochemistry-workflows-through-python-api/) |
| "Hard Potato" (academic) | Open-source Python library to control multiple commercial potentiostats (vendor-agnostic) — evidence that programmatic control of potentiostats is an active, solved-enough academic pattern | — | [Anal. Chem. 2023](https://pubs.acs.org/doi/10.1021/acs.analchem.2c04862) |
| Open-source potentiostat (academic) | One paper reports an open-source potentiostat integrated into a synthesis platform generating **400 automated electrochemical measurements** — i.e., a full open-hardware substitute exists at a fraction of vendor cost | — | ALBATROSS / Device paper, see electrochemistry SDL section below |

**Read:** electrochemistry looks like the *best-documented* automation path of anything researched
here — Gamry ships a first-party automation-oriented Python API, and there's academic prior art
(Hard Potato) for vendor-agnostic control. This is a positive signal for RESEARCH-PLAN.md's prior
that electrochemistry scores well on API availability, reinforcing W4 below.

### Used equipment market

- **LabX** and **DOTmed** are the two major marketplaces for used/refurbished lab automation
  (liquid handlers, plate readers, MS systems). [labx.com/categories-a/liquid-handling](https://www.labx.com/categories-a/liquid-handling), [dotmed.com](https://www.dotmed.com/browse/equipment/laboratory/analytical-lab/liquid-handling/all/)
- Observed used Tecan Freedom EVO units: **$4,749–$6,995** (base units; arms/heads/software often
  sold separately or need re-licensing — real all-in cost is higher than the headline number).
- General new automated liquid handler market range: **$20,000–$200,000** (Excedr, secondary
  source — treat as directional, not authoritative).
- Hamilton full systems: reported **$100,000–$2,000,000** new (same secondary source).
- **Confidence: medium.** Real listings confirm used equipment is available at a meaningful
  discount (roughly 5–10x off new, consistent with the RESEARCH-PLAN.md prior), but itemized,
  apples-to-apples new-vs-used comparisons per model were not available without vendor quotes.

### Rent-vs-buy: core facility rates (proxy for "buy instrument time by the hour")

Pulled from public core-facility rate cards, mostly US academic mass-spec/HPLC cores (a reasonable
proxy for what renting analytical instrument time costs; Weizmann-specific rates weren't found and
would need to come from the professor meeting):

| Institution | Instrument | Internal rate | External rate |
|---|---|---|---|
| UCLA Molecular Instrumentation Center | MS, staff-assisted | $120/hr | $180.19/hr |
| UT Dallas Mass Spec Core | GCMS | $43/hr | $50 (academic) / $65 (industry) per hr |
| Columbia PBCF | Prep-HPLC | $10.50/hr | — |
| U Iowa HRMSF | High-res MS | $80/hr | higher (unspecified) |
| Harvard Center for Mass Spectrometry | Custom MS work | $86/hr | $164/hr (non-profit) / $238/hr (corporate) |
| U Wisconsin HPP | User-operated | $60–95/hr | $110–150/hr |
| U Wisconsin HPP | Staff-operated | $135–170/hr | $210–265/hr |
| Boston University CMD | UPLC-MS, unassisted | $4/sample | $7/sample |

Sources: [UCLA MIC](https://mic.chem.ucla.edu/ms/), [UT Dallas](https://cores.research.utdallas.edu/mass-spec-core/service-and-rates/), [Columbia PBCF](https://pbcf.chem.columbia.edu/content/user-fees), [U Iowa HRMSF](https://hrmsf.research.uiowa.edu/services-and-instruments), [Harvard CMS](https://massspec.fas.harvard.edu/pages/rates), [U Wisc HPP](https://labs.wisc.edu/hpp_web/services.html).

**Read:** external/industry hourly rates cluster **$50–265/hr** depending on instrument and whether
staff-operated; per-sample models (BU: $4–7/sample) exist for high-throughput unassisted runs and
are the closest public analogue to "buy a measurement, not a machine." **This is direct evidence
for W8/RESEARCH-PLAN.md's prior** that core-facility access as a paying customer is real,
priced, and far cheaper than owning equipment — a credible v0 rent-not-buy path. **Confidence:
medium-high** — these are real, current, published rate cards, but all US academic, not Israeli,
and rates for non-institutional/commercial customers may differ or be unavailable at some cores.

---

## W4 — Domain selection matrix

Scored qualitatively (High/Med/Low) from public sources; this is not a rigorous weighted model.
**Overhead:physics ratio is the primary filter per RESEARCH-PLAN.md** since the stated product is
latency.

| Domain | Overhead:physics ratio | Min viable rig capex | Cycle time (physics floor) | Readout machine-readability | Cost/run | Automation density | Buyer beyond a hypothetical agent | Safety/regulatory friction |
|---|---|---|---|---|---|---|---|---|
| **Electrochemistry / battery half-cells** | High (queue-dominated; single CV/EIS scan is minutes–hours) | Low-Med: Opentrons ($10–30k) + potentiostat (Gamry/BioLogic, price on request, historically low-to-mid $10ks) | Minutes to hours per scan; days for full cell cycling | **High** — potentiostats natively emit numeric curves (I-V, EIS); no image interpretation needed | Low-Med (reagents cheap, coin cells cheap) | Med — several 2024–2025 academic SDLs exist (BRINE, SALSA, ALBATROSS) built from largely commercial off-the-shelf parts, meaning the pattern is proven but not yet commoditized as a *service* | Battery/materials companies plausible; unclear near-term non-agent buyer found in this pass | Low-Med (flammable electrolytes, but well-understood glovebox/coin-cell handling) |
| **Catalysis screening** | High (heavy queueing on shared reactors/GC-MS) | Med-High (reactors + analytics) | Hours–days | Med (GC/MS is machine-readable but often needs expert interpretation) | Med-High | Med (pharma/chem industry HTE is fairly mature — risk of competing on price against amortized incumbents) | Yes — pharma/chem industry HTE groups are a real existing buyer class | Med (reactive chemicals, pressure/temperature) |
| **Plate-based biochemical assays (optical readout)** | Med-High | **Low** — plate readers found from **~$150 (frugal/open-source) to $15–20k (commercial lab-grade)**; open-source plate-reader designs claim ~10x cost reduction (<$3,500) vs commercial | Minutes–hours per plate; days for growth curves | **High** — absorbance/fluorescence readers emit numeric time-series natively | **Low** | **High** — this is the most automation-saturated domain in the set (BMG LABTECH, BioTek, Hamilton STAR-based systems like the S-Cell platform are established products); harder to differentiate on hardware | Academic/biotech broadly plausible | Low (mostly non-hazardous reagents, standard BSL-1/2) |
| **Analytical chemistry method development (HPLC/MS)** | Med (instrument-time-limited; queueing is real per core-facility rate cards above) | High (HPLC-MS systems are core-facility-grade capex; renting is far more viable — see W5 rate table) | Minutes–hours per run | High (chromatograms/spectra are natively numeric) | Low-Med per sample when renting core time ($4–65/sample or /hr observed) | High (extremely mature, core facilities already sell this by the hour — see rate table) | **Yes, directly evidenced** — core facilities already have a real external-user pricing model | Low-Med (some regulated/controlled reagents depending on application) |
| **Formulation / polymer screening** | Med | Med | Hours–days (may include cure/dry time, which sets a physics floor) | Med (often needs rheometer/DSC output interpretation, some numeric, some curve-fitting) | Med | Med | Materials/consumer-goods companies plausible | Low |
| **Microbial growth assays** | Med | Low (incubator + plate reader; overlaps with plate-based assay stack) | **Physics floor is real and un-deletable** — cells grow at a fixed rate regardless of scheduling (matches RESEARCH-PLAN.md's explicit warning that "nothing makes cells grow faster") | High (OD/fluorescence curves are numeric) | Low | Med-High | Academic/biotech | Low-Med (biosafety cabinet needs, but standard) |
| **Benchtop materials synthesis + characterization** | High (synthesis + characterization queueing, e.g. A-Lab-style XRD loops) | Med-High | Hours–days per synthesis+characterization cycle | Med (XRD/spectra numeric, but phase identification often needs expert/ML interpretation — this is literally what A-Lab automates) | Med | Low-Med (still mostly bespoke academic rigs, e.g. A-Lab, Chemputer) | Materials companies, academic labs | Med (furnaces, powders, some hazardous precursors) |
| **Photonics / optics bench** | Low-Med (alignment-heavy; much of the "overhead" is physical alignment, which is itself hard to delete via scheduling) | Med-High (precision optics/lasers are expensive and hard to make "warm-pool" shareable) | Minutes, but re-alignment after any change can dominate | Med (detector output is numeric, but free-space alignment drift is a real, physical, non-software problem) | Med-High | Low | Unclear — no strong evidence of an obvious buyer found in this pass | Low-Med (laser safety) |

**Sources for the table:** [open-source plate reader](https://www.biorxiv.org/content/10.1101/413781.full.pdf), [Plate-Q frugal reader](https://www.biorxiv.org/content/10.1101/2022.06.11.495768.full.pdf), [BMG LABTECH automation/SiLA](https://www.bmglabtech.com/en/workflow-automation/), [S-Cell automated growth platform, PMC](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12388276/), [BRINE electrochemical SDL](https://www.sciencedirect.com/org/science/article/pii/S2635098X25002736), [SALSA SDL add-on](https://pubs.rsc.org/en/content/articlehtml/2025/dd/d5dd00516g), [ALBATROSS electrolyte screening](https://arxiv.org/pdf/2512.13198), [self-driving lab cost-cutting via 3D printing](https://www.labmanager.com/how-self-driving-labs-can-cut-automation-costs-by-90-percent-35276), [Self-Driving Laboratories review, Chem. Rev. 2024](https://pubs.acs.org/doi/10.1021/acs.chemrev.4c00055), core-facility rate table above for HPLC/MS row.

**Confidence: low-medium overall on this table.** Qualitative scoring from public sources, not a
rigorous cost model; several cells (cost/run especially) are order-of-magnitude judgment calls, not
measured figures. Cycle-time and automation-density columns are better supported (existing papers,
existing commercial products) than cost/run and buyer-willingness-to-pay, which mostly rest on
absence-of-evidence rather than positive confirmation.

**Read against RESEARCH-PLAN.md's stated prior (electrochemistry looks strongest):** this pass is
broadly **consistent** with that prior. Electrochemistry combines (a) genuinely native
machine-readable output, (b) a real first-party automation API (Gamry ToolkitPy) — better
documented than any other domain's automation path found in this search — (c) a cheap-enough entry
rig (Opentrons + potentiostat, likely low-to-mid five figures), and (d) multiple 2024–2025 academic
self-driving-lab papers (BRINE, SALSA, ALBATROSS) proving the closed-loop pattern works today on
largely commercial hardware. Its main weak point in this data: no direct evidence of a
non-agent paying buyer was found in this pass (unlike HPLC/MS, where core facilities already sell
per-sample/per-hour access to real external customers today). Plate-based biochemical assays score
well on cost and machine-readability but lose on automation density — that market is already
saturated with commercial turnkey systems (BMG LABTECH, BioTek, Hamilton-based platforms), making
price competition harder. Microbial growth assays are explicitly capped by the physics floor
RESEARCH-PLAN.md already flags as disqualifying.

---

## Gaps / what wasn't resolved in this pass

- No Israel-specific pricing (import duty, Weizmann core-facility rates) — flagged in
  RESEARCH-PLAN.md as needing the professor meeting; not addressable via web search.
- Vendor list prices for BioLogic and Gamry potentiostats, and for Chemspeed systems, are
  quote-only; no public figure found for any of them.
- Cost-per-run figures throughout are largely inferred from reagent/consumable cost patterns
  described in papers, not itemized budgets — treat as directional only.
- Did not find a documented case of a lab renting *robotic/automation* time (as opposed to
  analytical instrument time) by the hour — the core-facility rate evidence is strong for
  analytical chemistry (HPLC/MS) specifically, weaker for whether e.g. a Tecan/Hamilton liquid
  handler can be rented hourly anywhere.
