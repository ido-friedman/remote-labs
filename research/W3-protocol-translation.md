# W3 — Is protocol translation actually the unlock?

Research for [RESEARCH-PLAN.md](../RESEARCH-PLAN.md) workstream W3 → kill question K2.
Compiled 2026-09-07.

---

## 1. Existing protocol/data standards — alive, adopted, or zombie?

| Standard | Status | Evidence |
|---|---|---|
| **Autoprotocol** | **Zombie.** JSON format for describing biological protocols, created by Strateos/Transcriptic. `autoprotocol-python` repo last pushed 2023-08-20; `autoprotocol-js` last pushed 2016; `autoprotocol-utilities` last pushed 2017. Still cited as a foundation by newer standards (LabOP/PAML build on it) but no independent forward motion. Real-world use is essentially confined to Strateos' own (struggling) cloud lab and some Ginkgo Bioworks internal tooling. [Autoprotocol docs](https://developers.strateos.com/docs/autoprotocol), [GitHub org](https://github.com/autoprotocol) |
| **SiLA 2** | **Alive but narrow.** Standard for device-to-software communication (gRPC-based), shipped v1.0 in 2019 after founding in 2008 — an 11-year gestation. Peer-reviewed description exists (Bauer et al., SLAS Technology 2022). As of 2025–2026 search results, adoption is described as "only a handful of instruments from competitors" and "no prediction when [it] will achieve widespread adoption." Alive at the standards-body level (SiLA Consortium still active), thin at the instrument-fleet level. [PubMed record](https://pubmed.ncbi.nlm.nih.gov/35639108/) |
| **LabOP / PAML** (Laboratory Open Protocol language / Protocol Activity Markup Language) | **Research-stage, effectively dormant as of the "LabOP" branding.** Built on UML + Autoprotocol + SBOL RDF + PROV-O. `Bioprotocols/labop-specification` repo: pushed_at 2023-01-16, not touched since (checked via GitHub API 2026-09-07); `Bioprotocols/labop` (Python implementation) last pushed 2024-10-07 — slightly more recent but still stalled. Academic project (BBN/RTX, Ginkgo-affiliated researchers), published at JETC'23 and bioRxiv. No evidence of production deployment outside the research group. [bioRxiv paper](https://www.biorxiv.org/content/10.1101/2022.07.05.498808v1), [GitHub org](https://github.com/bioprotocols) |
| **AnIML** (Analytical Information Markup Language) | **Alive at standards-body level, weak field adoption.** ASTM XML standard in development since 2003–2004, intended to replace JCAMP-DX. Described in its own literature as having "strong support from industry, government and instrument suppliers, but... its application within a working laboratory has not been well publicised." A 2026 arXiv paper proposes a formal OWL ontology for it, i.e. people are still trying to make it more usable — a sign it hasn't achieved the self-sustaining adoption a mature standard would have. [animl.org](https://www.animl.org/), [AnIML ontology paper](https://arxiv.org/pdf/2604.01728) |
| **Allotrope / ASM** (Allotrope Simple Model) | **The most alive of the data-interchange standards.** Foundation formed 2012 by pharma + device vendors specifically to solve analytical-instrument data exchange. As of 2025–2026, commercial momentum is real: Benchling ships an open-source library of instrument-data converters into ASM; TetraScience sells ASM generation "at scale" and is using AI to accelerate converter creation, explicitly framing standards-conversion as a commodity service layer. This is direct evidence supporting the plan's note that "the standards layer is being commoditized." [Benchling blog](https://www.benchling.com/blog/open-source-data-standards-allotrope), [TetraScience](https://www.tetrascience.com/blog/tetrascience-accelerates-allotrope-simple-model-asm-generation-with-ai) |
| **Opentrons Python API** | **Alive and the closest thing to a real de facto standard.** Not a committee standard — a vendor SDK — but open source, designed to read "like a lab notebook," and its low hardware price point (OT-2/Flex) put programmable automation within reach of ordinary labs rather than only screening cores. Protocols are shared/published/reproduced in practice because the API is simple and the hardware is cheap. This is the standard that actually has bench-level adoption, precisely because it's tied to affordable hardware rather than being a paper spec. [docs.opentrons.com](https://docs.opentrons.com/v2/) |
| **protocols.io** | **Alive, large corpus, adoption now threatened by pricing.** Real usage: Harvard Medical School institutions saw 179% user growth, 628% growth in private protocols, 4,650% growth in public protocols over 2020–2023 (institutional case study). But Springer Nature (acquired 2023) raised institutional subscription prices >700% for 2025, and some institutions have already dropped it — a live adoption-reversal risk for the biggest human-readable protocol repository. [Harvard HMS report](https://datamanagement.hms.harvard.edu/news/countways-protocolsio-pilot-extended-three-years) |

**Bottom line for D-questions:** No committee-driven protocol *format* standard (Autoprotocol, LabOP/PAML, AnIML) has real bench-level adoption. The two standards with genuine traction are a data-interchange format backed by commercial money (Allotrope/ASM) and a vendor SDK backed by cheap hardware (Opentrons). This matches the plan's prior: **don't build a rival protocol format** — if anything, target Opentrons-API-compatible output and treat ASM as the data-out layer, since both already have real adoption and real commercial tooling around them.

---

## 2. State of the art: methods-text → executable protocol translation

Two 2026 papers directly address this and both confirm the plan's prior that single-LLM translation is unreliable, with a specific and well-characterized error mode.

**BenchBench-Protocol** (arXiv 2608.23898, "Evaluating Real-World Wet-Lab Protocol Reasoning and Modification"): 149 tasks built from *real* protocol modifications scientists made in Benchling, graded by a rubric validated by PhD bench scientists (3+ years experience). Findings:
- Best model (Claude Opus 5) scores only **59.2%** on normalized rubric performance; other models range 34.1–47.1%.
- Even at best-of-10 attempts, models capture only 19.6–39.5% of available credit — the benchmark is "unsaturated," meaning there's a lot of headroom the models aren't close to using.
- Models are specifically worse on tasks requiring **tacit knowledge / intuition about what an expert would consider the "best" approach** — i.e. exactly the tacit-knowledge problem the research plan flags as the crux.
- Models do comparatively better on "reasoning from evidence to conclusion" than on protocol troubleshooting/adaptation — suggesting the weak point is procedural judgment, not scientific reasoning per se.

**Dual-Agent Framework for Cross-Model Verified Translation of Natural-Language Protocols into Robotic Laboratory Platform** (arXiv 2606.20120): motivated explicitly by the observation that "a single end-to-end LLM often struggles to produce reliable multi-step plans and cannot guarantee the executability of its outputs" when translating protocol text into robot commands. Their fix is architectural — split generation and verification into separate agent roles with cross-checking, rather than trusting one model's output. Documented single-LLM failure modes: **omitted steps, parameter inconsistencies, failure to reflect equipment specifications** — errors that would "pass undetected" without a second verifying pass. (Full text behind a binary PDF I couldn't extract cleanly; findings taken from the abstract/search-indexed summary — worth a follow-up direct read.)

**LAB-Bench / LABBench2** (referenced, not primary-sourced here): a broader biology-research-task benchmark including a ProtocolQA-style component testing whether models can troubleshoot protocols — corroborating evidence but not independently verified in this pass.

**Read on this:** translation is real progress over 2019 (nothing like this existed then) but is **not solved**, and the specific failure mode is exactly "plausible but wrong" — omitted steps and parameter errors that look like valid protocol text and would not be caught by a naive text-similarity check. This validates the plan's instinct that **verification/cross-checking of the translation itself is a necessary product component**, not an implementation detail — a single-LLM "read the paper, run the robot" pipeline is not credible as of this research pass.

---

## 3. The tacit knowledge problem

Confirmed as a real, named, literature-recognized phenomenon, not just a plausible-sounding intuition:

- Industry commentary (jove.com, technologynetworks.com) on biopharma reproducibility explicitly names it: **"Assay transfer often fails on tacit steps omitted from standard operating procedures."** The formal term "tacit knowledge" comes from expertise literature and is used specifically to describe unwritten, undocumented technique.
- A 2026 biorxiv preprint ("Multimodal AI agents for capturing and sharing laboratory practice") frames this as *the* open problem worth building tooling for: labs' critical expertise "is often tacit knowledge that is rarely documented and lost to academic turnover," and proposes capturing it via visual/multimodal recording of hands-on practice (timing, handling, setup, technique) rather than text.
- A related 2026 paper ("Experiment-as-Code Labs: A Declarative Stack for AI-Driven Scientific Discovery") makes the same point from the automation-engineering side: scripted protocols that call vendor APIs directly "implicitly inherit undocumented assumptions about timing, defaults, and execution order," and even "unambiguous" steps diverge because real instruments have hidden stabilization/geometry behavior not captured in any written protocol.
- The classic NLP-side paper on this (arXiv 1805.00195, "An Annotated Corpus for Machine Reading of Instructions in Wet Lab Protocols") is the base dataset most of the newer translation benchmarks build on — it establishes that even *parsing* written protocol text into structured actions is nontrivial, before you even get to the unwritten parts.

**No hard quantitative figure found** for "what fraction of a real protocol is unwritten" — this doesn't appear to be a number anyone has actually measured (unsurprising, since by definition tacit knowledge isn't in the artifact you'd measure it from). Treat the plan's framing as directionally correct but not falsifiable via desk research; this is squarely a question for the professor meeting (RESEARCH-PLAN.md §3, question 4).

---

## 4. The reverse direction: machine-readable execution traces (including deviations)

This is the weakest-covered area commercially — consistent with the plan's claim that "nobody sells this."

- **Commercial LES (Laboratory Execution System) products** (e.g. Apprentice.io) exist and do capture structured execution data — "auto-calculate results," "flag deviations in real-time," full sample-level traceability — but these are built for **GMP-regulated manufacturing QC** (pharma/biotech/food & beverage/semiconductor), not for AI-agent-facing, portable, machine-readable protocol-execution traces. They serve compliance/audit, not "here's a re-executable, shareable record of what actually happened including every deviation from what was asked."
- Academic work is closer to what the plan describes: a 2026 paper on **R-LAM** (Reproducibility-Constrained Large Action Models) describes every executed action producing "a provenance record appended to a global execution trace, represented as a directed acyclic graph... storing the complete action schema, execution status, outputs, environment hashes, and timestamps" — architecturally exactly the asset the plan calls out in §D1/W3 as undersold. This is a research proposal, not a shipping product.
- No evidence found of a company selling "independently reproduced, here are both traces" as a product, or of a marketplace/API for execution-trace data as a distinct commercial offering.

**Read on this:** the plan's instinct holds up — the *forward* direction (protocol translation) has real research activity, benchmarks, and commercial interest; the *reverse* direction (portable, machine-readable, deviation-inclusive execution traces as a sellable artifact) has almost none, outside of compliance-flavored LES tools that aren't built for this purpose and academic DAG-provenance proposals that aren't shipped. If Version A ("software/trace is the asset") from D1 is right, this is closer to greenfield than the protocol-translation side is.

---

## 5. What this changes in the plan

- **Do not build a new protocol format.** Every committee-driven format (Autoprotocol, LabOP/PAML, AnIML) is dormant or thin at the bench level. Target Opentrons' API (real adoption, cheap hardware) for execution and Allotrope/ASM (real commercial momentum) for data-out.
- **K2 is a qualified yes, not a clean yes.** Translation is genuinely better than 2019 and genuinely not solved. The specific, now well-documented failure mode is *plausible-but-wrong* output (omitted steps, wrong parameters) — meaning a viable product needs a verification/cross-check layer on the translation step itself, not a single LLM call. This is consistent with, and now evidenced for, the plan's "the real unlock is the loop running without a human deciding each next step" reframing.
- **Tacit knowledge is real but unmeasured.** Treat it as a live risk to validate in the professor meeting, not as a desk-research-answerable question.
- **The execution-trace/reproducibility product (W6) looks more open than the translation product (K2).** Commercial LES tools solve a different problem (compliance) for a different buyer (regulated manufacturing); nobody found is selling portable, agent-facing execution traces. This strengthens the case for D1-Version-A (software/trace as the asset) as the less-contested entry point.

---

*Sources are linked inline. Two items are secondary-sourced and flagged for follow-up: the dual-agent translation paper (2606.20120) full text — WebFetch returned a binary PDF that wouldn't extract, findings taken from indexed abstract/summary only — and LAB-Bench/LABBench2, referenced but not independently fetched.*
