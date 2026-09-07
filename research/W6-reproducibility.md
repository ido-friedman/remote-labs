# W6 — Reproducibility as the Product: Research Findings

Question: does anyone currently sell reproducibility as a service, and does "independently
reproduced, here are both traces" have an existing buyer?

## 1. It has been tried, at meaningful scale, and it is a nonprofit/grant model — not a company

**The Reproducibility Project: Cancer Biology (RP:CB)** is the closest real-world precedent to
"reproducibility as a service." It was a partnership between the **Center for Open Science (COS)**,
the commercial CRO **Science Exchange**, and **eLife** as publishing partner. Science Exchange
brokered the actual replication experiments out to independent contract labs; COS ran the
scientific/statistical process; eLife published registered reports and results.
([cos.io](https://www.cos.io/rpcb), [cos.io news](https://www.cos.io/about/news/cos-science-exchange-and-elife-release-first-results-cancer-reproducibility-project))

- Scope: attempted replication of 193 experiments from 53 high-impact cancer biology papers
  (2010–2012), run over ~8 years.
- Outcome: only 46% of effects replicated; replicated effect sizes were on average 85% smaller
  than the originals; raw data was publicly available for only 2% of the original experiments,
  and many papers didn't report enough statistical detail to even design a replication.
  ([eLife: "Reproducibility in Cancer Biology: What have we learned?"](https://elifesciences.org/articles/75830))
- Cost: reported average cost of **$52,574 per paper** actually spent, with an estimated
  **~$75,000 all-in** once uncounted admin/donated-reagent costs are included — roughly **25% of
  the cost of the original study**. ([IFP: "How Much Should We Spend on Scientific Replication?"](https://ifp.org/how-much-should-we-spend-on-replication/))
- Funding: **$1.3M grant from the Laura and John Arnold Foundation** launched it; COS is
  otherwise funded by foundation/agency grants (Templeton, Arnold, etc.), not customer revenue.
  ([cos.io](https://www.cos.io/about/news/reproducibility-initiative-receives-grant-validate-50-landmark-cancer-studies))

**Takeaway:** the closest thing to "buy an independent replication" that has existed used a CRO
(Science Exchange) purely as *execution capacity*, funded by philanthropic grants, not by a paying
customer who wanted the trust artifact. Nobody was billed for reproducibility; a foundation paid
for a public good. This is evidence *for* the RESEARCH-PLAN prior that nobody currently sells
this — but it's also evidence that the execution side (routing replication work to labs) is a
solved logistics problem once someone pays for it.

## 2. COS runs smaller-scale replication programs at far lower unit cost

The **Replicability Project: Health Behavior (RPHB)** — a later, smaller COS program — budgets
around **$3,000 per replication**, two orders of magnitude cheaper than cancer biology, because
health-behavior/psychology studies are far cheaper to physically rerun than cell/animal biology.
([cos.io/rphb](https://www.cos.io/rphb)) This is a strong data point for RESEARCH-PLAN's W4
"overhead:physics" framing: replication cost scales with the physics floor of the domain, not
with some fixed "trust tax." Cheap-to-rerun domains make routine replication economically
plausible; biology-heavy domains don't.

## 3. Prediction markets are being used as a *cheaper substitute* for actual replication

**DARPA's SCORE program** ("Systematizing Confidence in Open Research and Evidence") and the
associated **Replication Markets** project used prediction markets and forecaster surveys to
estimate which social-science claims would replicate, without physically rerunning most of them.
Markets predicted replication outcomes with **~73% accuracy**; ~3,000 claims were assessed across
monthly rounds in 2019–2020. Forecasted replication rates varied significantly by field: highest
in economics (58%), lowest in psychology/education (42%).
([Replication Markets, arXiv](https://arxiv.org/pdf/2005.04543), [PMC7428244](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7428244/))

**Relevance:** this is a real, government-funded attempt to answer "should we trust this result?"
*without* paying for physical reproduction — because physical reproduction is expensive. It
validates the RESEARCH-PLAN thesis that trust is a real unmet need worth funding (DARPA paid for
this), but it also shows the cheapest available substitute today is *betting markets on
plausibility*, not actual independent measurement. If Remote Labs makes physical replication cheap
enough, it could out-compete forecasting-as-a-trust-proxy on the domains where cost allows it.

## 4. Metrology/traceability infrastructure for "trustworthy measurement" already exists — for single
instruments, not cross-lab claims

**NIST** already runs the reference infrastructure that lab-grade trust nominally rests on:
Standard Reference Materials (SRMs), a Calibration Program, and Standard Reference Data, forming
"the largest integrated national measurement transfer system in the world."
([nist.gov/standards-measurements](https://www.nist.gov/standards-measurements),
[nist.gov/metrology/metrological-traceability](https://www.nist.gov/metrology/metrological-traceability))
Any instrument can, in principle, be certified traceable to a NIST SRM. What NIST does **not**
provide: a way to prove that a *specific run, on a specific day, on a specific instrument*, was
actually within calibration and control — that's a per-lab quality-system/documentation problem,
not a NIST product. This confirms RESEARCH-PLAN's framing: the *reference materials* layer is
commoditized and already exists; the *live drift telemetry / provenance trace per run* layer does
not, and is exactly the gap Remote Labs' "config drift" framing targets.

## 5. Self-driving-lab literature explicitly names this gap and has no product answer yet

Recent reviews of self-driving labs (SDLs) explicitly flag verification/reproducibility as the
open problem, not a solved one:

- "Verification is the central unresolved problem for autonomous research systems... automated
  experiment runners can produce outputs that appear quantitative without being scientifically
  meaningful." ([arXiv 2605.18661, "AI for Auto-Research: Roadmap & User Guide"](https://arxiv.org/pdf/2605.18661))
- "Reference experiments and calibration materials should be defined to benchmark reproducibility
  across laboratories... such standards would allow different SDLs to validate external workflows
  and align their platforms in terms of experimental fidelity" — stated as a **future need**, not
  an existing standard. ([Materials Horizons, "Toward self-driving laboratory 2.0"](https://pubs.rsc.org/en/content/articlehtml/2026/mh/d5mh01984b))

**Chemify/Cronin's XDL + ChemTorrent** is the closest existing technical building block:
XDL encodes protocols as machine-executable, shareable files, and the ChemTorrent P2P model
lets labs "execute and verify protocols before redistributing them," aiming at decentralized
protocol trust. This is infrastructure for cross-lab protocol *portability*, which is a
prerequisite for cross-lab replication, but it is not itself a reproducibility-as-a-service
product or business — no evidence of anyone paying for "here are two independently-run traces of
the same protocol" as a deliverable.

## 6. Adjacent commercial products solve traceability *within* one lab, not trust *across* labs

**Riffyn** (Riffyn SDE / Riffyn X) is a commercial cloud platform that gives full data provenance
and "traceable genealogy" of materials/samples/reagents across a process flow, joining data across
experiment steps for analysis. ([Nature Scientific Data evaluation](https://www.nature.com/articles/sdata2018195))
This is the internal-observability half of RESEARCH-PLAN's W6 pitch (config versioning, drift
telemetry) already commercialized — but scoped to one organization's own pipeline, not to
independent cross-operator verification or to selling "trust" to an external buyer (e.g., an AI
agent that didn't run the experiment itself). No evidence found of Riffyn or comparable ELN/LIMS
platforms selling cross-lab replication or reproducibility guarantees as a product.

## Synthesis, relative to the RESEARCH-PLAN prior

The prior stated: *"this is your most defensible long-term position... the field is starving for
this and nobody is selling it."* The research is consistent with that, with two refinements:

1. **It's not that nobody has tried** — RP:CB and Replication Markets both prove real institutions
   (Arnold Foundation, DARPA) will pay real money for trust/replication infrastructure. The gap is
   that both existing efforts are **grant-funded public goods**, run as one-off research programs,
   not **repeatable commercial products** sold to an ongoing paying customer (let alone an AI
   agent). Nobody has packaged "independently reproduced, here's the trace" as a standing API
   product.
2. **Cost data (RP:CB $52–75k/paper vs. RPHB ~$3k/study) is direct, quantitative support** for
   RESEARCH-PLAN's domain-selection logic (W4): reproducibility-as-a-service is only economically
   viable in domains with a low physics floor. This is a concrete number to plug into the W4
   domain-selection matrix rather than a qualitative guess.

## Sources

- [Reproducibility Project: Cancer Biology — cos.io](https://www.cos.io/rpcb)
- [COS/Science Exchange/eLife results announcement](https://www.cos.io/about/news/cos-science-exchange-and-elife-release-first-results-cancer-reproducibility-project)
- [eLife: "Reproducibility in Cancer Biology: What have we learned?"](https://elifesciences.org/articles/75830)
- [eLife: "Investigating the replicability of preclinical cancer biology"](https://elifesciences.org/articles/71601)
- [COS news: $1.3M Arnold Foundation grant](https://www.cos.io/about/news/reproducibility-initiative-receives-grant-validate-50-landmark-cancer-studies)
- [IFP: "How Much Should We Spend on Scientific Replication?"](https://ifp.org/how-much-should-we-spend-on-replication/)
- [Replicability Project: Health Behavior — cos.io](https://www.cos.io/rphb)
- [Replication Markets (arXiv 2005.04543)](https://arxiv.org/pdf/2005.04543)
- [DARPA SCORE field-level replication forecasts (PMC7428244)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7428244/)
- [NIST — Measurements and Standards](https://www.nist.gov/standards-measurements)
- [NIST — Metrological Traceability](https://www.nist.gov/metrology/metrological-traceability)
- [arXiv 2605.18661 — "AI for Auto-Research: Roadmap & User Guide"](https://arxiv.org/pdf/2605.18661)
- [Materials Horizons — "Toward self-driving laboratory 2.0"](https://pubs.rsc.org/en/content/articlehtml/2026/mh/d5mh01984b)
- [Riffyn SDE evaluation — Nature Scientific Data](https://www.nature.com/articles/sdata2018195)
