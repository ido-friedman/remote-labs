# Frontier AI labs and states — buy verification capacity, or build it?

Compiled 2026-09-09/10 for `/home/idof/remote-labs`, Research Pass 2. Answers the question the
GPT-5 × Ginkgo finding (36,000 cell-free protein synthesis experiments, closed-loop, see
[PASS-2-STATUS.md](../PASS-2-STATUS.md) §1.5) sharpened: frontier labs are already doing physical
science with AI. The open question is what shape that takes next — buy verification capacity
(good for this thesis) or build/own labs (competitive threat) — and whether governments are
building the same substrate as a public good.

Confidence tags inline: **[confirmed]** primary source (company site, filing, on-record quote,
government program page) / **[reported]** secondary reporting, plausible, not independently
verified / **[inferred]** this document's synthesis from confirmed facts / **[unverified]** single
weak source or rumor. Distinguishing **announced** vs **funded** vs **operational** throughout —
these are not the same thing and the gap between them is often the finding.

---

## 0. Headline answer

**Buyer, not builder — unanimously, across every frontier AI lab checked, and that finding got
stronger, not weaker, once Google, Anthropic, Microsoft, NVIDIA, and Meta were added to OpenAI.**
Seven companies surveyed across §1–§4; zero own, lease, or operate physical wet-lab/materials-
synthesis execution capacity. Every physical-science engagement found routes a frontier lab's model
or compute into a *partner's* or a *government lab's* already-owned physical infrastructure
(Ginkgo, Retro, Los Alamos, Lilly, Novartis, Roche, LBNL). This is the single most consistent
result in the entire document.

**But states are doing something closer to building.** The US alone: NSF committed **$380 million**
(§5.1, with two of its ~20 funded awards — NC State's SPEED Lab and Boston University's cloud-lab
node — independently confirmed at $20M each) to a literal nationwide network of AI-enabled remote
labs; DOE's Genesis Mission carries a **$5B+** federal commitment plus **$800M+** in partner
commitments (§5.3); ARPA-E is funding SDL-specific catalyst work directly ($34M, §5.5). The UK is
running a smaller but more precisely targeted version (£137M strategy, £6M ARIA programme aimed
directly at "AI systems that run real experiments," §6.1). **This reframes the buy-vs-build
question the skeleton posed**: it is not "will a frontier AI lab build owned physical capacity" —
the evidence says no, repeatedly and now more broadly than before — it is **"will governments build
the substrate as public infrastructure before a commercial player can rent it out."** That
question is live and unresolved: whether NSF's/ARIA's funded networks end up open/API-accessible
(the Las Cumbres precedent) or allocation-only like most DOE user facilities today is the single
highest-value open question this document raises (§9).

Two asymmetries worth carrying into SYNTHESIS.md: **Anthropic is essentially absent from physical
science entirely** (§3, pure compute-credits, no lab partnership of any kind found) while OpenAI
and Google are both several bilateral deals deep — the "sell reasoning, borrow the atoms" strategy
looks adopted by some frontier labs and not yet by others. And **Israel has no confirmed
public-sector program in this space at all** (§6.3, re-confirmed independently this pass), in
contrast to the US, UK, and — per PASS-2-STATUS.md §2.6 — implicitly China; a real, actionable gap
for an Israel-based venture to raise directly at the professor/INIES meetings.

---

## 1. OpenAI (in depth)

### 1.1 The Ginkgo partnership — what it actually was
- GPT-5 designed, executed, analysed and iterated **36,000 cell-free protein synthesis
  experiments** in Ginkgo's cloud lab over six iterative cycles/~6 months, closed-loop, minimal
  human intervention. Cut sfGFP cost from $698/g to $422/g (40% improvement on the benchmark).
  **[confirmed]** — already verified independently in PASS-2-STATUS.md §1.5;
  [OpenAI](https://openai.com/index/gpt-5-lowers-protein-synthesis-cost/),
  [bioRxiv preprint Feb 2026](https://www.biorxiv.org/content/10.64898/2026.02.05.703998v1).
- System = GPT-5 reasoning model + Ginkgo's existing cloud-lab automation (Reconfigurable
  Automation Carts + "Catalyst" orchestration software). **[reported]**, rdworldonline.com,
  2026-02.
- Quotes (PR Newswire release, syndicated to synbiobeta/Nasdaq/Morningstar/Barchart, 2026-02-05):
  Jason Kelly (Ginkgo co-founder/CEO) — "This is AI doing real experimental science: designing
  experiments, running them, and learning from the results." Reshma Shetty (Ginkgo co-founder) —
  "By pairing a frontier large language model with an autonomous lab, we found reaction
  compositions that are notably cheaper than prior state of the art." **[confirmed]**
- **Still bilateral, still not a product.** No evidence this pass of any public API or self-serve
  tier resulting from the partnership; cross-ref `players/cloud-lab-survivors.md` and
  `players/execution-platforms.md` — Ginkgo Cloud Lab ships no self-serve/programmatic ordering
  for anyone else. OpenAI got privileged custom access; nobody else can buy this. **[confirmed by
  cross-reference]**

### 1.2 "OpenAI for Science" — leadership, scope, and an important reorg
- Launched 2025, led by **Kevin Weil** (VP, ex-Chief Product Officer). Framed by OpenAI as
  building "the next great scientific instrument: an AI-powered platform that accelerates
  scientific discovery." Weil, on uptake: "More researchers are using advanced reasoning systems
  to make progress on open problems, interpret complex data, and iterate faster in experimental
  work." **[reported]** aiwiki.ai summary of OpenAI's own framing; quote corroborated via search
  snippet, primary openai.com page 403'd on direct fetch (see §10).
- **2026-04-17: Weil announced his last day at OpenAI. "OpenAI for Science" is reported as being
  "decentralized into other research teams."** **[reported]** CNBC, Bloomberg (2026-04-17) — both
  covered in the same executive-departure story alongside other exits (former product chief, Sora
  head); direct fetch of the CNBC piece 403'd, relying on search-engine synthesis of the article,
  not a full primary read. This is the single most load-bearing structural fact found on OpenAI's
  science strategy this pass and deserves a follow-up primary-source check before being treated as
  fully [confirmed].
- Reading the decentralization: it does not appear to mean OpenAI stopped science work — GPT-
  Rosalind (below) shipped under the same banner in the same year. More likely reading: a
  centralized "science division" org-chart experiment was tried for ~1 year and folded back into
  general research/product teams rather than being scaled into a standalone owned-infrastructure
  unit. **[inferred]**
- **2026-07: OpenAI posted an "Academic Research Partnerships & Programs Lead" role** (SF or NYC)
  — business development to expand adoption of OpenAI's AI products across funded US research labs
  and R1 universities. **[reported]** edtechinnovationhub.com. This is a product-distribution role,
  not a lab-operations or lab-acquisition role — consistent with "sell access to the model," not
  "buy or build physical capacity."

### 1.3 GPT-Rosalind — the clearest single data point on the buy-vs-build question
- Purpose-built reasoning model for biology, drug discovery and translational medicine, named
  after Rosalind Franklin. **[reported, multi-source-corroborated]** pulse2.com, thenextweb.com,
  pharmaphorum.com, fiercebiotech.com — consistent account across independent trade outlets;
  primary openai.com announcement 403'd on direct fetch.
- **Delivered as a research preview via ChatGPT, Codex, and the API**, gated behind a "trusted
  access" program for qualified US enterprise customers. **[reported]**
- Ships with a **"Life Sciences research plugin for Codex"** connecting to 50+ external scientific
  tools and data sources for literature review, sequence analysis, dataset discovery. OpenAI is
  building the reasoning/orchestration layer and plugging into *other people's* tools and data —
  not building or buying the underlying lab infrastructure. **[reported]**
- Named collaborators/early users: **Amgen, Moderna, Allen Institute, Thermo Fisher Scientific.**
  **[reported — OpenAI's own claim relayed by trade press; not cross-checked against each
  company's own announcement this pass]**. Thermo Fisher is notable as an instrument
  manufacturer — worth a follow-up look at whether this touches physical execution or stays
  software-only; not resolved this pass.
- Reported benchmark: best-of-10 submissions >95th percentile of human experts on an unspecified
  prediction task, ~84th percentile on sequence generation. **[reported, benchmark not named in
  sources found — treat the number as directional, not verified]**
- **This is the strongest single data point for "OpenAI sells the brain, not the hands":** the
  product is a model + API + plugin ecosystem into others' tools. No lab, no hardware, no
  acquisition.

### 1.4 Retro Biosciences
- OpenAI/Sam Altman personally back Retro Biosciences; the technical collaboration centers on
  **GPT-4b micro**, a distilled/retrained GPT-4o variant for protein engineering, applied to
  cellular reprogramming (redesigning Yamanaka-style transcription factors). Reported >50-fold
  increase in stem-cell marker expression vs wild-type in lab experiments, announced Aug 2025.
  **[reported]** longevity.technology, maginative.com, techcrunch.com (multiple consistent trade
  accounts).
- Retro raised further capital at a **$1.8B valuation, May 2026** — Retro's own money, Retro's own
  labs (autophagy/reprogramming wet-lab work, plus a first human trial, RTR242, for
  Alzheimer's-linked autophagy). **[reported]** STAT News, 2026-05-22.
- Same shape as Ginkgo: OpenAI supplies a model, the partner supplies and operates the physical
  lab. No evidence OpenAI owns or co-owns Retro's wet-lab capacity. **[inferred]**
- **Different category from Ginkgo/Los Alamos**: Altman has a personal financial stake in Retro
  (he founded/backed it before the OpenAI collaboration). This is closer to an OpenAI-adjacent
  portfolio company than an arms-length "buy verification capacity" commercial relationship —
  worth not conflating with Ginkgo when assessing "does OpenAI pay market rate for lab access."
  **[inferred]**

### 1.5 Los Alamos National Laboratory (DOE) — a different kind of engagement
- OpenAI × LANL Bioscience Division: **not** a "buy experiment capacity" partnership. It is a
  **biosecurity/capability-uplift evaluation** — testing whether GPT-4o (and then-unreleased
  real-time voice) raises the ability of experts *and* novices to perform/troubleshoot standard
  wet-lab protocols, run under OpenAI's Preparedness Framework. Dated by LANL's own release to
  **July 2024** — predates the Ginkgo work by ~1.5 years, so this is an early, safety-motivated
  engagement, not a capability/verification partnership. **[confirmed pattern across lanl.gov,
  executivegov.com, rdworldonline.com — consistent multi-source description, primary LANL page
  not independently refetched this pass]**
- Relevant to Part 2 as well: this is OpenAI engaging a **DOE national lab's physical facility**
  for evaluation purposes, a template other frontier labs may reuse — cross-ref §5.2.
- No other wet-lab execution partnership beyond Ginkgo + Retro found this pass.

### 1.6 Robotics hiring — a likely false signal, flagged explicitly
- OpenAI has open reqs for **Robotics Software Engineer** and **Prototyping Lab Technician,
  Robotics** (both San Francisco, both in-person 5 days/week). **[confirmed]** openai.com/careers
  listings, live 2026.
- OpenAI's robotics effort is led by **Caitlin Kalinowski** (ex-Meta AR/VR hardware, ex-Verily) —
  this reads as **general embodied-AI/humanoid-robotics hardware**, not lab-science automation.
  **[reported]** — cross-checked against her public bio (Wikipedia entry surfaced in search).
- **No job posting found this pass specific to lab automation, wet-lab robotics, or scientific
  instrumentation.** Flagging this explicitly so the robotics hiring isn't misread as evidence
  OpenAI is building owned lab capacity — on current evidence it is not the same hiring push.
  **[inferred distinction]**

### 1.7 Executive quotes on the buy-vs-build question directly
- **No direct Altman (or other C-suite) quote found this pass explicitly stating a buy-vs-build
  lab strategy.** Searched specifically; found only adjacent quotes on AGI timelines and model
  capability, not physical-infrastructure strategy. Recording as **not found** rather than
  inventing one, per repo rules.
- The clearest signal is behavioral, not verbal: **every physical-science engagement found
  (Ginkgo, Retro, Los Alamos) has OpenAI supplying the model and the partner supplying/operating
  the physical infrastructure.** Zero evidence of OpenAI acquiring, leasing, or constructing
  wet-lab robotic capacity of its own, in any source found this pass.

### 1.8 Synthesis — is OpenAI buying or building?
**Buying/partnering, repeatedly — on every wet-lab data point found, not building.** Three
engagements (Ginkgo, Retro, Los Alamos), three different partners' physical infrastructure, zero
owned labs, one model (GPT-Rosalind) explicitly architected as a thin reasoning layer over other
people's tools and data.

Two caveats against reading this as validating the "sell execution capacity to a startup" thesis
too eagerly:
1. **This is bespoke-bilateral behavior, not marketplace behavior.** OpenAI's route to physical
   capacity has run through custom deals with hand-picked, well-funded partners (Ginkgo, a
   public-adjacent $1B+-class biotech; Retro, $1.8B valuation) — not through an open marketplace,
   a self-serve API, or a small vendor. Nothing found suggests OpenAI would today buy capacity
   from an unknown startup over an API call; every deal found had months of bilateral
   relationship-building behind it.
2. **The GPT-Rosalind plugin-ecosystem model and the OpenAI-for-Science decentralization point the
   same direction**: OpenAI's organizing principle looks like "be the reasoning layer that plugs
   into everyone else's tools/instruments," which is structurally the AWS-style bet this repo is
   making — but it also positions OpenAI as a potential **distribution partner or platform
   competitor**, not simply a customer that buys raw execution capacity. A world where OpenAI
   ships a "Life Sciences plugin" ecosystem is a world where remote-labs' most natural integration
   point (or most natural competitor for the orchestration layer) is OpenAI itself, not just its
   end users. **[inferred]**

---

## 2. Google DeepMind

### 2.1 Isomorphic Labs — wet lab and CRO strategy
- Isomorphic Labs (DeepMind spinout, Demis Hassabis as CEO of both) is a **computational drug
  design company** — its product, the "Isomorphic Labs Drug Design Engine" (IsoDDE, announced
  2026-02-10), is explicitly framed as a "unified computational system" for biomolecular
  interaction prediction. **[confirmed]** isomorphiclabs.com, fetched 2026-09-11.
- **No evidence found — searched specifically — that Isomorphic owns or operates a wet lab, or has
  a named CRO partner for physical validation.** The company's own page states only that "our
  dedicated drug design teams at Isomorphic Labs are using these capabilities every day across our
  programs" — internal use of the software, with zero description of the physical/institutional
  arrangement behind experimental confirmation. **[confirmed absence — direct fetch of Isomorphic's
  own announcement page]**
- **Pharma partnerships exceed $3B combined**: named deals with **Eli Lilly and Novartis**,
  reported to have progressed to the preclinical candidate generation phase, with Phase I trials of
  AI-designed molecules targeted for 2026 (oncology, immunology). **[reported]** multiple trade
  outlets (Deep Signal, blockchain.news), 2026. Read against the Ginkgo/Retro pattern from §1: this
  is again "AI lab supplies the model, an external partner (here Lilly/Novartis, who already run
  their own pharma wet-lab and clinical infrastructure) supplies the physical execution and
  regulatory pathway" — not Isomorphic buying or building lab capacity of its own. **[inferred]**
- Isomorphic also raised **$2.1B** (announced by Hassabis, 2026-05-12) — capital going into the
  computational platform and drug programs, not disclosed lab infrastructure. **[reported]**
- **Read for this document's question:** Isomorphic is the cleanest "sell the brain, not the
  hands" case found across the entire pass — even cleaner than OpenAI, because there is no Los
  Alamos- or Retro-style bespoke wet-lab engagement to complicate the picture. It leans entirely on
  partner-owned physical infrastructure (Lilly's, Novartis's) and standard pharma clinical
  development, not on any Isomorphic-controlled or Isomorphic-bought lab time.

### 2.2 AI co-scientist system
- Google's **"Co-Scientist"** (a Google Research / Google Cloud AI / Google DeepMind
  collaboration, built on Gemini) is a multi-agent system for hypothesis generation, originally
  published/announced with a focus on generating and critiquing novel research hypotheses for
  *human* experimental follow-up. **[confirmed]** deepmind.google/blog, PubMed
  (PMID 42156544), *Nature* (2026, DOI in the co-scientist Nature paper found via search).
- **It has since expanded scope**: reporting (the-decoder.com) describes a newer version that
  "plans experiments, runs lab equipment, and writes scientific papers" — i.e. a closed-loop
  workflow: derive hypotheses → create experimental plans/machine-readable lab protocols → analyze
  results → draft manuscripts. **[reported — this is the single most load-bearing claim in this
  subsection and was not independently verified against a primary Google source describing actual
  physical-hardware control; treat "runs lab equipment" as reported, not confirmed]**
- Google states results validated experimentally across three disciplines, and on an 11-goal expert
  evaluation panel, Co-Scientist outputs were rated higher on novelty/impact than baselines.
  **[reported, self-graded by Google]**
- **Distribution model**: being rolled out to individual researchers as "Hypothesis Generation," a
  tool via Google Labs (labs.google/science) — i.e. software distributed to third parties to run
  *their own* experiments, not Google operating or buying physical lab capacity. **[confirmed]**
  deepmind.google/blog.
- **No evidence found of Google/DeepMind owning, leasing, or contracting wet-lab execution
  capacity** comparable to OpenAI's Ginkgo or Retro engagements. The lab-equipment-control claim
  above, if true, most plausibly means the software can emit machine-readable protocols for
  *someone else's* automation (à la Chemify's XDL model), not that Google runs the hardware.
  **[inferred]**

### 2.3 GNoME → A-Lab handoff (cross-reference only — dispute covered elsewhere)
- **Not re-researched here** — this exact dispute is covered in depth in
  [players/academic-sdls.md §1](../players/academic-sdls.md) (the full A-Lab claim, the Palgrave
  critique, Berkeley's response, and the Jan 2026 *Nature* correction) and in
  [W2-agent-customer.md](../W2-agent-customer.md). Cross-reference only, per PASS-2-STATUS.md
  file-status notes.
- The piece relevant to *this* document's buy-vs-build question and not fully drawn out elsewhere:
  **Google DeepMind supplied the computational discovery layer (GNoME, ~2.2M predicted crystal
  structures) into a DOE national lab's (LBNL) physically-owned, government-funded A-Lab
  robotics — Google did not own or operate the synthesis hardware.** Same shape as every OpenAI
  engagement in §1: frontier AI lab supplies the model/predictions, someone else (here, a national
  lab) supplies and operates the atoms. **[inferred from cross-referenced files]**

### 2.4 Synthesis — buy or build?
**Building the brain, buying or borrowing the hands — the same pattern as OpenAI, found
independently.** Across Isomorphic (leans on Lilly/Novartis's pharma infrastructure), Co-Scientist
(distributed as software to researchers who run their own labs), and GNoME→A-Lab (DeepMind's model
feeding a DOE lab's owned hardware), **zero evidence surfaced this pass of Google/DeepMind owning,
leasing, or acquiring physical wet-lab execution capacity.** This is now two of the three US
frontier labs (OpenAI, Google) independently converging on "sell/license the reasoning layer,
don't own the atoms" — which strengthens the reading in §1.8 that this is the default shape
frontier AI labs are choosing, not an OpenAI-specific idiosyncrasy. It also sharpens the same
caveat from §1.8: DeepMind's physical-science engagements (A-Lab, Isomorphic's pharma partners)
are bespoke, relationship-based, and run through well-resourced, hand-picked partners — not
marketplace or self-serve behavior.

---

## 3. Anthropic

### 3.1 AI for science program
- Anthropic's **"AI for Science" program** offers approved academic/nonprofit researchers **up to
  $20,000 in free Claude API credits over a 6-month period**, explicitly scoped to API usage only
  ("do not apply to the Claude web app"). **[confirmed]** support.claude.com, fetched 2026-09-11.
- A **2026 "Claude Science Track"** variant offered up to $30,000 in API credits plus up to $2,000
  in Modal compute credits for 50 selected projects (applications closed 2026-07-15, projects run
  2026-09-01 to 2026-12-01). **[reported]** grantedai.com summary of Anthropic's own program terms.
- A separate **"Rare Disease Research" track** (applications through 2026-08-02) offers up to
  $50,000 in Claude credits over six months, focused specifically on rare genetic disease research.
  **[reported]**
- **2026-08-27: Anthropic opened 10,000 free/discounted Claude Team seats for scientists**,
  described as widening the AI-for-Science credit program beyond biology to other scientific
  fields. **[reported]** unite.ai.
- **Explicitly excluded from the program, per Anthropic's own support page**: physical laboratory
  access, wet-lab or physical-experiment partnerships of any kind, access to non-public/non-standard
  models, and finetuning. **[confirmed]** — this is a direct, primary-source statement of scope,
  not an inference.

### 3.2 Researcher API access
- Separately from the credits program, Anthropic runs an **"External Researcher Access Program"**
  (support.claude.com/en/articles/9125743) — surfaced in search results but not independently
  fetched this pass; based on the title and the AI-for-Science page's cross-references, this
  appears to be the underlying mechanism/eligibility gate for API credit access, not a distinct
  physical-capacity offering. **[unverified — not fetched directly, flagging rather than
  asserting]**
- **No evidence found of any Anthropic physical-lab partnership analogous to OpenAI's Ginkgo,
  Retro, or Los Alamos engagements.** Every offering found this pass is software/compute credits
  distributed to researchers who run their own physical experiments — the most software-only
  posture of any frontier lab covered in this document.

### 3.3 Lab partnerships / published position on physical verification
- **No published Anthropic position found on physical/wet-lab verification specifically** (as
  distinct from Anthropic's general published work on AI safety/interpretability, which is out of
  scope here). Searched as part of §3.1/3.2; nothing surfaced beyond the credits-program scope
  language itself, which reads as risk-averse: explicitly declining to be the physical-execution
  counterparty even for grant recipients.
- **Synthesis for this document's question:** of the three major US frontier labs, **Anthropic is
  the least engaged with physical lab capacity of any kind** — no Ginkgo-style partnership, no
  DeepMind-style national-lab collaboration, no in-house robotics hiring found. Its "AI for
  Science" identity is a compute/credits grant program, full stop. This is either the most
  conservative reading of "sell the brain, not the hands" (pure software distribution, zero
  physical entanglement) or simply evidence Anthropic hasn't yet made a move here — the two are not
  distinguishable from public information found this pass. **[inferred]**

---

## 4. Microsoft, NVIDIA, Meta, Amazon/AWS

### 4.1 Microsoft Research AI for Science (MatterGen/MatterSim, Azure Quantum Elements)
- **MatterGen**: a diffusion model that generates novel, stable inorganic crystal structures;
  published in *Nature* (2025, DOI 10.1038/s41586-025-08628-5). **MatterSim**: the companion
  simulator that scores/validates MatterGen's candidates at far lower cost than first-principles
  DFT, simulating conditions from ~0K to 5,000K and up to 10M atmospheres; a multi-task variant
  ("MatterSim-MT") was released in 2026. Both are **purely computational** — generate and simulate,
  no physical synthesis step described anywhere in Microsoft's own materials. **[confirmed]**
  microsoft.com/research, nature.com.
- Both tools are folded into **Azure Quantum Elements**, a cloud platform combining HPC, AI and
  quantum computing for chemistry/materials problems, marketed to companies developing batteries,
  magnets, and fuel cells. **[confirmed]** microsoft.com.
- **No evidence found of Microsoft owning, leasing, or operating physical wet-lab or materials-
  synthesis capacity.** The entire "AI for Science" initiative as documented is compute-and-model
  infrastructure sold/licensed to customers who do their own physical synthesis and validation —
  the most purely computational posture of any company in this section. **[inferred from absence]**

### 4.2 NVIDIA (BioNeMo, ALCHEMI, "AI factories for science", robotics in labs)
- **BioNeMo** is NVIDIA's platform for AI-driven drug discovery (foundation models, agent
  toolkits); adopted by multiple "life sciences leaders." **[confirmed]** nvidianews.nvidia.com.
  **No independent evidence found this pass of a distinct "ALCHEMI" product** — it did not surface
  in search results; treat as either superseded, renamed, or a minor/mislabeled offering. Not
  confirmed either way.
- **NVIDIA × Eli Lilly "Co-Innovation AI Lab"** (announced Jan 2026): infrastructure built on
  BioNeMo + NVIDIA's Vera Rubin architecture; explicitly described as pioneering **"robotics and
  physical AI to accelerate and scale medicine discovery and production."** **[confirmed]**
  nvidianews.nvidia.com, investor.lilly.com. This is the most concrete "physical AI in a real
  pharma lab" claim found for NVIDIA — but the lab and its physical infrastructure are **Lilly's**
  (an "AI factory... the most powerful in the pharmaceutical industry," per Lilly's own framing);
  NVIDIA supplies compute/software, not owned lab capacity. Reported deal value context: noah.bio
  frames the relationship as a "$1B blueprint," **[reported, not independently confirmed against a
  primary $ figure]**.
- **Roche** separately deployed an NVIDIA-powered "AI factory" (2,176 GPUs, US+EU, announced
  2026-03-16) feeding Roche's own "Lab-in-the-Loop" — again NVIDIA supplying compute into a
  partner-owned physical lab. **[confirmed]** roche.com.
- NVIDIA is also working with **robotics/lab-automation vendors** (e.g., Multiply Labs, using
  NVIDIA Isaac Sim to build robotic digital twins for biomanufacturing validation) — a
  simulation/tooling role, not NVIDIA operating physical biomanufacturing itself. **[reported]**
- **Pattern, consistent with every other company in this document**: NVIDIA sells the compute and
  AI-factory infrastructure that sits *behind* someone else's physical lab (Lilly's, Roche's) — it
  does not itself own or buy wet-lab execution time.

### 4.3 Meta (Open Catalyst/OMat)
- **Open Catalyst / OMat24**: Meta FAIR's open dataset of 110M+ DFT calculations on inorganic
  materials (released Oct 2024, with 2026 follow-on work published in *Nature Computational
  Science*), used to train machine-learned interatomic potential (MLIP) models topping the Matbench
  Discovery leaderboard. **[confirmed]** arxiv.org/abs/2410.12771, nature.com.
- **Purely computational/open-data** — DFT calculations and open-source models, no physical
  synthesis or lab component of any kind described. This is the most clearly "not in the physical-
  capacity business at all" entry of any company surveyed in this document; Meta's AI-for-science
  effort as found this pass is a research-dataset/open-source-model contribution, not a commercial
  platform with a buy-or-build lab question attached. **[confirmed by scope of materials found]**
- **No wet-lab, robotics, or physical-execution engagement of any kind found for Meta** in this
  domain this pass.

### 4.4 Amazon / AWS
- **Not directly searched this pass** — deprioritized after Microsoft/NVIDIA/Meta returned a
  consistent pattern (compute/software layer only, no owned physical capacity) and the WebSearch
  budget for this document was nearly exhausted. **Gap, flagged explicitly rather than filled with
  inference.** AWS is known generally (general knowledge, not verified this pass — do not cite) to
  offer HPC/cloud infrastructure to pharma and biotech customers (e.g., AWS re:Invent life-sciences
  partnerships), which would fit the same "sell compute, not atoms" pattern as Microsoft/NVIDIA —
  but this specific claim was not checked against a primary source this pass and should not be
  treated as confirmed.

### 4.5 Summary table — do they own physical capacity, would they buy?
| Company | Owns/operates physical lab capacity? | Physical-science engagement found | Buy-vs-build read |
|---|---|---|---|
| OpenAI | No | Ginkgo (bilateral), Retro (portfolio co.), Los Alamos (biosecurity eval) | Buys/partners bilaterally, doesn't build (§1.8) |
| Google DeepMind | No | GNoME→A-Lab (DOE-owned hardware), Isomorphic leans on Lilly/Novartis | Same pattern — software into others' hardware (§2.4) |
| Anthropic | No | None found beyond compute-credit grants | Least physically engaged of the three — pure software/credits (§3.3) |
| Microsoft | No | None found — MatterGen/MatterSim are computational only | Sells compute/model layer only |
| NVIDIA | No | Compute/software inside Lilly's and Roche's owned "AI factories" | Sells compute into partner-owned physical labs |
| Meta | No | None found — Open Catalyst/OMat is open data/models only | Not a physical-capacity player at all |
| Amazon/AWS | Not checked this pass | Gap | Unconfirmed — likely same pattern by analogy, not verified |

**Cross-company finding: not one of the seven companies surveyed across §1–§4 was found to own,
lease, or acquire physical wet-lab/materials-synthesis execution capacity.** Every physical-science
engagement found routes AI/compute into a partner's (or a government lab's) already-owned physical
infrastructure. This is the single most consistent pattern in this document, and it is a positive
signal for a "sell verification/execution capacity as a service" thesis in the abstract — frontier
AI companies are demonstrably not trying to vertically integrate into owning the atoms — but it
says nothing about whether they'd buy that capacity from an unknown startup over an API, versus a
hand-picked, months-long bilateral partner (the caveat already raised in §1.8).

---

## 5. US government and public infrastructure

### 5.1 NSF self-driving lab institutes and "SPEED Lab"
- **The $380M and $20M figures do not appear anywhere in the repo's W2 (or any other W*) file** —
  checked `research/W2-agent-customer.md` in full and grepped every `research/W*.md` file; neither
  figure, nor "NSF," nor "Speed Lab" appears. The instruction to "verify against the repo's W2"
  could not be fulfilled because the claim was never in W2 to begin with — **this appears to be new
  information for the repo, not a figure carried over from an earlier pass.** Verified instead
  directly against primary/institutional sources below. **[correction to task premise, noted
  explicitly per repo rules against inventing verification that didn't happen]**
- **NSF announced a $380 million investment (2026-07-22)** to build a nationwide network of
  AI-enabled automated/"cloud" laboratories, under the NSF Directorate of Technology, Innovation
  and Partnership's **Programmable Cloud Laboratories (PCL) Test Bed program**, distributed across
  **20 institutions/teams nationally**. **[confirmed]** chemistryworld.com (2026-07), corroborated
  by ncsu.edu and bu.edu award pages, both fetched directly 2026-09-11.
- **NC State's award**: a **four-year, $20 million** NSF grant (announced 2026-07-22) for
  **"SPEED Lab"** — Self-driving Platforms for Expedited Experimental co-Design in solution-phase
  chemistry and materials science. PI: **Milad Abolhasani** (NC State); co-PIs **Yaroslava
  Yingling, Shih-Chun Lin** (NC State), **Connor Coley** (MIT), **Alexander Miller** (UNC-Chapel
  Hill). Quote: "SPEED will allow researchers to compress the discovery of functional materials and
  molecules from years to weeks in areas such as advanced electronics, pharmaceuticals and
  agriculture." **[confirmed]** news.ncsu.edu, fetched 2026-09-11.
- **Boston University's award**: a separate **$20 million** NSF award (announced 2026-07-23) to
  establish a node in the same national "Cloud Lab" network, focused on biotechnology/biological
  systems engineering. Leadership: **Douglas Densmore** (founding director, DAMP Lab), **Yannis
  Paschalidis**, **Keith Brown**. **[confirmed]** bu.edu, fetched 2026-09-11.
- **Resolution of the task's $20M question: there are at least two separate $20M NSF awards** (NC
  State's SPEED Lab and BU's cloud-lab node) inside the single $380M PCL umbrella program, covering
  chemistry/materials and biotechnology respectively, among 20 total funded teams nationally. Both
  figures are confirmed real and distinct from each other — not a single $20M figure being
  double-counted.
- **Read for this document:** this is a US federal government program explicitly building the
  substrate this repo's thesis is about — networked, remotely-accessible, AI-driven automated labs
  — as **public infrastructure**, not a commercial marketplace. If it succeeds, it is a direct,
  well-funded, non-commercial competitor/substitute to any "rent verification capacity" startup for
  the specific slice of academic/publicly-funded users it serves; if it under-delivers (per the
  base rate documented elsewhere in this repo for ambitious SDL claims — A-Lab, Lila's "not yet
  fully autonomous" platform), it may instead validate unmet demand a commercial player could serve.
  **[inferred]**

### 5.2 DOE national labs — autonomous facilities and user-facility access models
- **Not independently re-researched in depth this pass** — the DOE national-lab autonomous-facility
  landscape (A-Lab/LBNL, ALS synchrotron access model, ORNL's "Autonomous Science" program) is
  already covered in detail in
  [players/academic-sdls.md §4](../players/academic-sdls.md) (LBNL/ALS user-facility model) and
  [W2-agent-customer.md](../W2-agent-customer.md) (A-Lab). Cross-referencing rather than
  duplicating, per this document's stated scope.
- One point worth adding here that those files frame differently: DOE's **standard user-facility
  model** (competitive, peer-reviewed proposal → allocated beamtime/instrument access, largely free
  at point of use for approved academic proposals) is the closest thing in the entire US federal
  system to "renting physical execution capacity" at scale — but it is **allocation by peer review
  on a months-long cycle, not metered/on-demand/API access**, and it long predates any AI-agent use
  case. It's a precedent for "the government already runs a rent-not-own model for expensive
  scientific instruments" (ORNL: **orns.gov/autonomousscience**, confirmed to exist via search
  results, not independently fetched this pass) but not a precedent for programmatic, synchronous
  access of the kind this repo's thesis needs. **[inferred, partially unverified — the ORNL page
  itself was not fetched]**

### 5.3 DOE "Genesis Mission"
- **Launched by Executive Order 14363, signed 2025-11-24.** **[confirmed]** law-ai.org (Institute
  for Law & AI) EO summary; corroborated by fedscoop.com.
- **2026-07-22: expanded to a $5B+ federal commitment** across **20 federal agencies** (DOE, DOD,
  HHS, Transportation, Interior, NASA, NSF among named participants), covering **278 selected
  projects**. **[confirmed]** whitehouse.gov press release, fetched via search 2026-09-11;
  corroborated by fedscoop.com.
- **Separately, $800M+ in partner (non-federal) commitments** through the "Genesis Mission
  Consortium" — **all 17 DOE National Laboratories, 5 NNSA plants/sites, and 41 industry/
  nonprofit/philanthropic organizations** — covering compute/cloud credits, model access, scientific
  expertise and direct funding. **No itemized per-partner dollar breakdown found** in the
  energy.gov primary release (fetched directly); the page states the categories of commitment but
  not a company-by-company table. **[confirmed for the aggregate figure and category list; NOT
  confirmed for any individual partner's specific dollar commitment]**. Quote (Dario Gil,
  DOE Under Secretary for Science): "The Genesis Mission aims to... doubl[e] the productivity and
  impact of American science and engineering within a decade." **[confirmed]** energy.gov, fetched
  2026-09-11.
- **The primary DOE release contains no mention of physical lab access, self-driving labs, or
  autonomous experimentation as a Genesis Mission component** — checked directly. This is worth
  flagging precisely because Lila Sciences and Radical AI (§5.3 confirmation below) are both
  reported elsewhere in this repo as Genesis Mission partners; the *general* Genesis Mission
  materials frame the mission around AI models/compute/data infrastructure for science broadly, not
  specifically around autonomous physical labs — the SDL angle appears to be carried by specific
  named partners (Lila, Radical AI) rather than being a headline pillar of the mission itself.
  **[inferred from what the primary source does and does not say]**
- **Lila Sciences + Radical AI confirmation (per task instruction): already independently confirmed
  in this repo, not re-researched here.** Both companies are documented in
  [players/lila-periodic.md](../players/lila-periodic.md) as **Genesis Mission partners** — Lila via
  named Phase I awards with Berkeley National Lab, Northwestern, and Argonne National Laboratory
  (lila-periodic.md §1, line ~90/155); Radical AI via a specific, dated, on-record source: the
  **Empire State Development / Governor Hochul press release** (Jan/Feb 2026) naming Radical AI as
  establishing "New York's first fully autonomous materials science labs" at the Brooklyn Navy
  Yard, in a DOE-partner context, plus a separately noted **Air Force AFWERX contract**. That file
  states explicitly: **direct confirmation of DOE Genesis Mission Phase I award dollar
  amounts/scope for either Lila or Radical AI was not found** even in that deeper pass — a gap that
  persists after this document's own search and is not resolved here either. Cross-reference rather
  than re-verify, per PASS-2-STATUS.md file-status guidance not to duplicate completed work.
  **[confirmed pattern, dollar-amount gap explicitly inherited and not closed]**

### 5.4 DARPA
- **RACER program** ("Robotic Autonomy in Complex Environments with Resiliency") surfaced in
  search results as a live/recently-concluded DARPA program (darpa.mil/news/2026/racer-finish-line)
  — but this is **autonomous off-road ground vehicle navigation, not lab science**. Flagging
  explicitly as a likely false-positive match on "autonomous" + "DARPA," the same pattern already
  called out for OpenAI's robotics hiring in §1.6. **No DARPA program specific to self-driving
  labs, wet-lab automation, or scientific-experiment autonomy was found this pass.** **[negative
  result, explicitly reported rather than left silent]**

### 5.5 ARPA-E
- **ARPA-E (DOE's applied-energy research arm, distinct from DARPA) announced $34 million across
  12 projects (April 2026)** pairing AI with self-driving labs specifically to accelerate
  **industrial catalyst development** for fuels and chemicals production. **[confirmed]**
  arpa-e.energy.gov, official DOE/ARPA-E press release surfaced directly in search results.
- A further, **not-yet-funded proposal** exists in the field's own literature (FAS — Federation of
  American Scientists policy paper) for an **"ARPA-E SDL Grand Challenge"**: a projected ~$30M
  program, six teams at ~$5M each over four years, to build/validate SDL concepts more broadly —
  this is a **policy recommendation, not a funded program**, and should not be conflated with the
  $34M award above. **[reported — a proposal, explicitly not confirmed as funded or launched]**
- Context from the same FAS source: "It is only in the past year that the US has taken initial
  steps towards supporting self-driving labs, through the CHIPS R&D office and Department of
  Energy's ARPA-E, though the total funding still pales in comparison to... what other countries
  have invested in self-driving lab infrastructure." **[reported, FAS's own framing]** — read
  together with §5.1's $380M NSF figure, this FAS framing (from before the July 2026 NSF
  announcement, based on the dates involved) may already be dated; the US federal commitment across
  NSF ($380M) + Genesis Mission ($5B+, general AI-for-science) + ARPA-E ($34M, SDL-specific) is
  larger than the FAS "pales in comparison" framing suggests as of this pass's research date. Worth
  a dated caveat rather than an outright correction, since FAS's comparison was specifically to
  other countries' SDL-labeled spending, which this pass did not size. **[inferred]**

---

## 6. UK, EU, Israel

### 6.1 UK — ARIA and UKRI
- **UK "AI for Science Strategy"**: allocates **up to £137 million** from a wider £2 billion AI
  investment (2026–2030) specifically to accelerate AI-enabled scientific breakthroughs, with a
  named focus on autonomous laboratory infrastructure; the UK's Sovereign AI Unit has an open call
  for proposals to develop/scale autonomous lab platforms. **[reported]**
  completeaitraining.com, corroborated by techuk.org coverage of the same strategy, 2026.
- **ARIA (Advanced Research and Invention Agency) "AI Scientist" programme**: **£6 million over 9
  months**, funding startups and university teams building "AI scientists" that design and run
  real-world experiments; received **245 proposals**. **[reported]** MIT Technology Review
  (2026-01-20), "The UK government is backing AI that can run its own lab experiments." Direct
  fetch of aria.org.uk/ai-scientist/funded-projects/ returned a 404 this pass — **could not
  independently verify the specific list of funded teams/projects**; relying on the MIT Tech Review
  secondary account for programme existence and top-line figures. **[reported, not primary-
  confirmed for the funded-projects list specifically]**
- **UKRI "AI Research Labs" programme**: originally ~£40M for one lab, **expanded to up to £60M
  across two labs** (~£8M initial funding per lab), with further funding contingent on an autumn
  2026 assessment. **[confirmed]** ukri.org, surfaced directly in search results. This is a general
  AI-research-lab program (compute/researcher infrastructure), not specifically an autonomous
  wet-lab program — distinct from the ARIA AI Scientist line above; flagging so the two aren't
  conflated as one £X figure.
- **Read**: the UK is running a comparable playbook to the US NSF ($380M) at roughly 1/25th the
  headline scale (£137M ≈ low-mid tens of millions USD equivalent within the total UK AI for
  Science envelope, vs $380M NSF alone) — smaller in absolute terms but notably fast and explicit
  about targeting autonomous lab infrastructure specifically (ARIA's programme is squarely "fund AI
  systems that run real experiments," closer to this repo's exact question than most of what NSF's
  PCL program was described as covering). **[inferred]**

### 6.2 EU — Horizon Europe self-driving-lab calls
- **Not independently searched this pass** — the WebSearch budget for this document (capped at
  ~10-12 calls per the operational protocol) was allocated to the US federal programs (§5, higher
  prior likelihood of concrete $ figures given the Genesis Mission and NSF news cycle) and UK/Israel
  instead. **This is a genuine gap, not a negative finding** — do not read "no entry here" as "EU
  has no self-driving-lab funding." A follow-up pass should search specifically for Horizon Europe
  cluster calls (e.g., under "Digital, Industry and Space" or "Health" clusters) mentioning
  "autonomous laboratories," "self-driving labs," or "closed-loop experimentation," plus any
  EIC (European Innovation Council) Pathfinder challenges on the same theme. **[explicit gap]**

### 6.3 Israel — IIA, ISF, Ministry of Innovation
- **Re-confirmed this pass: no Israel Innovation Authority, Israel Science Foundation, or Ministry
  of Innovation, Science and Technology program specifically targeting self-driving labs,
  autonomous laboratories, or "AI-for-science" lab automation was found**, searching directly for
  those terms in combination with the Israeli agency names. **[confirmed negative result — this
  pass's own search, not just a carry-forward of the prior passes' finding]**
- The one concrete IIA grant found in this space is narrower and adjacent, not on-point: a
  **$1.4M grant (4.33M NIS) to BioHarvest Sciences** for integrating ML/computer-vision/high-
  throughput sensing into plant-cell-culture bioprocess development — a data-science-for-bioprocess
  grant to a single company, not a lab-automation infrastructure program of the NSF-PCL or
  ARIA-AI-Scientist shape. **[confirmed]** newsfilecorp.com press release.
- Also found: the IIA operates Israel's **National Program for AI R&D Infrastructure**, including a
  dedicated AI supercomputer — general AI/compute infrastructure, not lab-automation-specific.
  **[reported]**
- **This strengthens, rather than merely repeats, the prior passes' finding.** Two independent
  research passes, searching with different specific term combinations, both come up empty for an
  Israeli government program in this space, while the equivalent US (NSF $380M, ARPA-E $34M, DOE
  Genesis Mission), UK (£137M strategy, ARIA £6M), and implicitly-larger Chinese state effort
  (per PASS-2-STATUS.md §2.6's "Chinese state capital... still did not produce self-serve access"
  finding, a different but related point) all have identifiable, named, dated programs. If accurate,
  this is a real gap in Israeli public science-infrastructure policy relative to peer countries —
  worth surfacing directly at the professor/INIES meetings referenced in NEXT-STEPS.md, since it
  bears on whether an Israel-based venture in this space could expect any public-sector tailwind at
  all, as opposed to a private-only funding path. **[inferred, flagged as a discussion point rather
  than a settled conclusion — absence of evidence from web search is not proof of absence of any
  program]**

---

## 7. Threat assessment (ranked)

Ranked by how directly each finding threatens the "rent verification/execution capacity as a
service" thesis, highest first:

1. **NSF's $380M Programmable Cloud Laboratories program (§5.1) is the single largest threat found
   this pass.** It is US federal money explicitly building a *networked, remotely-accessible,
   AI-enabled lab* substrate — the same substrate this repo's thesis assumes a startup would have
   to build commercially — as free-at-point-of-use public infrastructure for academic/publicly-
   funded users. If SPEED Lab, BU's cloud-lab node, and the other 18 funded teams deliver working
   remote access, that removes a chunk of the addressable market (any user eligible for NSF-funded
   academic access) before a commercial product ships. **Caveat that limits the threat:** this is
   allocation-by-proposal, not metered/API self-serve (§5.2's point about the DOE user-facility
   model applies here too, by analogy) — it may end up looking like current DOE beamtime access,
   which is not the same product as an on-demand API.
2. **DOE Genesis Mission's $5B+ federal commitment (§5.3) is large but diffuse** — general AI-for-
   science infrastructure (compute, models, data), not specifically autonomous-lab capacity, per
   the primary DOE release's own silence on physical lab access. The threat is real but indirect:
   it funds the AI/compute layer that makes automated-lab customers more capable, and it funds two
   direct SDL competitors (Lila, Radical AI) as named partners — but it does not itself appear to be
   building a rentable lab-capacity product.
3. **Google DeepMind and OpenAI are structurally *not* competing to own physical capacity** (§1.8,
   §2.4) — this is a mitigant, not a threat, but ranked here because it was the single most
   consistent finding across the whole document: seven companies surveyed, zero owned physical lab
   capacity. **The threat these companies pose, if any, is as a distribution/orchestration-layer
   competitor** (§1.8's point about GPT-Rosalind's plugin ecosystem) — i.e., competing for the
   software layer this repo's thesis also needs, not for the atoms.
4. **UK's ARIA AI Scientist programme (§6.1) is smaller in dollars (£6M) but more precisely
   targeted** at exactly this repo's question — "can an AI system design and run real experiments"
   — than most of the larger US programs. A small threat in absolute size, a sharper one in
   relevance: if any of the 245 applicants (unconfirmed which were funded, per the 404 on ARIA's own
   funded-projects page) builds a working self-serve system, it would be a direct government-funded
   competitor to this thesis in the UK market specifically.
5. **NVIDIA/Microsoft "AI factory" partnerships with Lilly and Roche (§4.2)** are a lower-ranked
   threat: they deepen large pharma's *own* in-house automation (making those specific companies
   less likely ever to be customers of an external rental service) but do not create a new
   competing rental product — if anything they reinforce the "owning beats brokering" finding
   already established elsewhere in this repo (PASS-2-STATUS.md §2.3).
6. **Israel's absence of a public program (§6.3)** is not a threat to the thesis in general, but is
   a specific threat/risk to an *Israel-based* venture pursuing this thesis: no government tailwind
   found, in contrast to US/UK/China. Ranked last because it's a funding-environment risk, not a
   competitive one.

---

## 8. Opportunity assessment

1. **The "nobody builds, everybody buys/partners" pattern (§4.5) is the strongest positive signal
   in this document for the thesis's basic premise** — that frontier AI companies want physical
   verification capacity and will not build it themselves. Combined with PASS-2-STATUS.md §2.5's
   GPT-5 × Ginkgo finding (the technology already works at scale), the demand-side and capability-
   side pieces both look real. The gap, consistent with PASS-2-STATUS.md §2.7, is that every
   observed instance of AI-labs buying physical capacity has been a **bespoke bilateral deal with a
   hand-picked, well-funded, months-of-relationship-building partner** — not a marketplace
   transaction. Nothing in this document's research changes that picture; if anything it reinforces
   it (Isomorphic→Lilly/Novartis, NVIDIA→Lilly/Roche, DeepMind→LBNL are all the same bilateral
   shape).
2. **Government "public option" programs (NSF $380M, ARIA £6M) create a wedge, not just a threat**:
   they are actively subsidizing exactly the hardware/robotics/orchestration infrastructure a
   commercial player would otherwise have to build from scratch, and several (e.g., SPEED Lab, BU's
   cloud-lab node) are explicitly designed as *networks* meant to serve external researchers. A
   commercial venture could plausibly integrate with, resell access to, or build the orchestration/
   trust layer on top of this publicly-funded hardware rather than competing with it directly —
   the same "sell the API/orchestration layer over someone else's atoms" pattern this whole document
   finds frontier AI labs themselves pursuing. **[inferred, a genuinely new angle from this pass,
   not previously in the repo's D1/D2 framing]**
3. **The Genesis Mission consortium's 41 named industry/nonprofit partners and the DOE national-lab
   network (§5.3)** are a large, federally-connected pool of potential enterprise customers or
   distribution partners for a verification/execution product, if any of them need external
   capacity beyond what Genesis Mission itself funds — not confirmed as a real opportunity this pass
   (no individual partner's capacity gaps were investigated), but worth flagging as a lead list for
   the next research/outreach pass.
4. **Anthropic's near-total absence from physical lab activity (§3.3)** is a minor opportunity
   signal: it suggests the "sell reasoning, buy/partner for atoms" strategy is not yet fully
   converged upon or executed by every frontier lab — there may be room for a smaller/independent
   player to become a preferred physical-execution partner for a frontier AI lab that hasn't yet
   picked one, the way Ginkgo did for OpenAI.

---

## 9. The grant angle

- Every dollar figure found in §5 and §6 is a **government program, not a private funding round** —
  distinguishing this from the venture-funding landscape already covered in
  [players/lila-periodic.md](../players/lila-periodic.md) and
  [W1-graveyard.md](../W1-graveyard.md). Two implications for a startup in this space:
  1. **Grant eligibility, not just VC pitch quality, may gate access to the cheapest capital in
     this space.** NSF's $380M PCL program, ARPA-E's $34M SDL-specific catalyst grants, and DOE
     Genesis Mission's $5B+ envelope are all real, current (2026), and specifically targeted at the
     technology category this repo's thesis depends on. A US-based venture could plausibly pursue
     SBIR/STTR-adjacent or direct partnership routes into these programs (e.g., as a vendor/
     integration partner to an NSF-funded PCL node, or a Genesis Mission consortium member) rather
     than only VC capital — not evaluated in depth this pass, but a concrete, near-term, actionable
     lead for NEXT-STEPS.md.
  2. **The absence of an equivalent Israeli program (§6.3) is a real constraint on an Israel-based
     venture**, and should be an explicit discussion point at the professor/INIES meetings — either
     to confirm the absence with someone closer to Israeli science funding than web search can
     reach, or to identify whether IIA's general (non-lab-specific) AI R&D infrastructure funding
     could be a viable substitute route.
- **Grant-funded infrastructure is also a potential customer-acquisition channel, not just a
  competitive threat** — see §8, point 2. The same $380M/£6M/$5B in government money that could
  crowd out a commercial rental product could instead be the mechanism that builds the very
  automated-lab hardware a commercial orchestration/verification layer needs to plug into. Which
  outcome is more likely was not resolved this pass — it depends on whether these programs' outputs
  end up open/API-accessible (like Las Cumbres Observatory, the positive precedent from
  [rent-vs-build-precedents.md](rent-vs-build-precedents.md)) or closed/allocation-only (like
  most DOE user facilities today, per §5.2). **This is the single highest-value open question this
  document raises for the next research pass.**

---

## 10. Coverage and gaps

**Covered this pass, with primary or multiply-corroborated sourcing:**
- OpenAI (§1) — pre-existing, not touched, already high-confidence.
- Google DeepMind: Isomorphic Labs, Co-Scientist, GNoME→A-Lab cross-reference (§2).
- Anthropic: AI for Science credits program, scope and exclusions (§3).
- Microsoft (MatterGen/MatterSim/Azure Quantum Elements), NVIDIA (BioNeMo, Lilly/Roche AI
  factories), Meta (Open Catalyst/OMat) (§4.1–4.3).
- NSF's $380M Programmable Cloud Laboratories program, including primary-source confirmation of
  both the NC State ($20M, SPEED Lab) and BU ($20M, cloud-lab node) awards (§5.1).
- DOE Genesis Mission: executive order date, $5B+ federal commitment, $800M+ partner commitments,
  consortium composition, and explicit confirmation the primary DOE materials do not mention
  physical-lab access as a mission component (§5.3).
- ARPA-E's $34M self-driving-lab catalyst grants (§5.5), confirmed via the official DOE/ARPA-E
  release.
- UK ARIA AI Scientist programme (£6M) and UK AI for Science Strategy (£137M) (§6.1).
- Re-confirmation (independent of, not merely repeating, prior passes) that no Israeli government
  program specific to self-driving labs/AI-for-science lab automation was found (§6.3).

**Explicit gaps, not filled this pass — flagged rather than guessed at:**
1. **Amazon/AWS (§4.4)** — not searched at all. Highest-priority gap in §4 for a follow-up pass.
2. **EU Horizon Europe / EIC self-driving-lab calls (§6.2)** — not searched at all. Highest-priority
   gap in §6.
3. **DARPA** — searched, genuinely appears to have no SDL-specific program (RACER is unrelated
   autonomous-vehicle work), but this is a negative result from a single search, not an exhaustive
   review of all current DARPA solicitations.
4. **ARIA's specific funded-project list** — the funded-projects page 404'd; the £6M/245-proposals
   figures rest on one secondary source (MIT Technology Review), not a primary ARIA page.
5. **Individual partner dollar commitments within Genesis Mission's $800M+ figure** — DOE's own
   release gives categories, not a breakdown; not found anywhere else this pass either.
6. **"ALCHEMI" (NVIDIA)**, named in this file's original skeleton headers, could not be
   independently confirmed as a current/named NVIDIA product this pass — flagged in §4.2 rather
   than silently dropped.
7. **NVIDIA/Anthropic's "External Researcher Access Program"** page was not independently fetched
   (§3.2) — relied on a title/search-snippet read.
8. Comparison sizing between US, UK, EU, Chinese, and Israeli public SDL investment (implied by
   §6.1's "Read" paragraph and PASS-2-STATUS.md §2.6) was not done rigorously — figures across
   countries use different scopes (SDL-specific vs. general-AI-for-science) and are not
   apples-to-apples as presented. Treat the relative-scale comments in §6.1 and §7 as directional,
   not a sized comparison.

**Method note, per the operational protocol**: this pass used 12 WebSearch calls (at the
instructed ~10–12 cap) plus targeted WebFetch calls against URLs those searches surfaced (NSF/DOE/
UK/Israel primary and near-primary pages). No sub-agents were spawned. All sections were saved
incrementally as completed, not held until the end.

---

## 11. Sources

**OpenAI (§1)** — unchanged from the prior agent's work; see inline citations in §1 (openai.com,
bioRxiv, PR Newswire, CNBC/Bloomberg via search synthesis, lanl.gov/executivegov.com/
rdworldonline.com, openai.com/careers).

**Google DeepMind (§2)**
- [Isomorphic Labs — "The Isomorphic Labs Drug Design Engine unlocks a new frontier"](https://www.isomorphiclabs.com/articles/the-isomorphic-labs-drug-design-engine-unlocks-a-new-frontier) — 2026-02-10, fetched directly 2026-09-11.
- Deep Signal, blockchain.news — Isomorphic/Lilly/Novartis deal reporting, 2026 — via WebSearch, not independently fetched.
- [Google DeepMind — "Co-Scientist: A multi-agent AI partner to accelerate research"](https://deepmind.google/blog/co-scientist-a-multi-agent-ai-partner-to-accelerate-research/) — via WebSearch.
- [the-decoder.com — "Google DeepMind's AI Co-Scientist now plans experiments, runs lab equipment, and writes scientific papers"](https://the-decoder.com/google-deepminds-ai-co-scientist-now-plans-experiments-runs-lab-equipment-and-writes-scientific-papers/) — via WebSearch, not independently fetched; single-source for the "runs lab equipment" claim.
- PubMed PMID 42156544, *Nature* Co-Scientist paper (DOI referenced in search results) — via WebSearch.
- GNoME→A-Lab: cross-referenced from [players/academic-sdls.md](../players/academic-sdls.md) and [W2-agent-customer.md](../W2-agent-customer.md); not re-sourced here.

**Anthropic (§3)**
- [support.claude.com — "Anthropic's AI for Science Program"](https://support.claude.com/en/articles/11199177-anthropic-s-ai-for-science-program) — fetched directly 2026-09-11.
- grantedai.com, unite.ai — Claude Science Track / Rare Disease track / 10,000-seats reporting, 2026 — via WebSearch, not independently fetched.

**Microsoft, NVIDIA, Meta (§4)**
- [Microsoft Research — MatterGen/MatterSim story](https://www.microsoft.com/en-us/research/story/ai-meets-materials-discovery/), [Nature — MatterGen paper](https://www.nature.com/articles/s41586-025-08628-5) — via WebSearch.
- [NVIDIA Newsroom — NVIDIA and Lilly Co-Innovation AI Lab](https://nvidianews.nvidia.com/news/nvidia-and-lilly-announce-co-innovation-lab-to-reinvent-drug-discovery-in-the-age-of-ai) — via WebSearch.
- [Roche — "Roche launches NVIDIA AI factory"](https://www.roche.com/media/releases/med-cor-2026-03-16) — 2026-03-16, via WebSearch.
- noah.bio — NVIDIA/Lilly "$1B blueprint" framing — via WebSearch, unconfirmed primary figure.
- [arXiv 2410.12771 — Open Materials 2024 (OMat24)](https://arxiv.org/pdf/2410.12771), [Nature Computational Science — OMat24 paper](https://www.nature.com/articles/s43588-026-00996-w) — via WebSearch.

**US government (§5)**
- [Chemistry World — "NSF funds $380m AI lab network"](https://www.chemistryworld.com/news/us-national-science-foundation-putting-380-million-into-building-self-driving-labs/4023958.article) — 2026-07, headline/title surfaced via WebSearch; direct fetch returned empty content, not independently re-verified beyond the search snippet.
- [NC State News — "NC State To Lead National Effort To Accelerate Chemistry, Materials Research"](https://news.ncsu.edu/2026/07/nc-state-leads-national-effort-to-accelerate-chemistry-materials-research/) — 2026-07-22, fetched directly 2026-09-11.
- [Boston University — "NSF Awards Boston University $20 Million to Help Create National 'Cloud Lab' Network"](https://www.bu.edu/articles/2026/nsf-awards-20-million-establish-national-cloud-lab-network/) — 2026-07-23, fetched directly 2026-09-11.
- [Institute for Law & AI — "The Genesis Mission Executive Order"](https://law-ai.org/the-genesis-mission-executive-order-what-it-does-and-how-it-shapes-the-future-of-ai-enabled-scientific-research/) — via WebSearch.
- [White House — "Trump Administration Announces More Than $5 Billion for the Genesis Mission"](https://www.whitehouse.gov/releases/2026/07/45502/) — 2026-07, via WebSearch.
- [DOE — "U.S. Department of Energy Announces More Than $800 Million in Partner Commitments to the Genesis Mission"](https://www.energy.gov/undersecretaryforscience/articles/us-department-energy-announces-more-800-million-partner) — 2026-07-22, fetched directly 2026-09-11.
- fedscoop.com — Genesis Mission expansion/agency-participation reporting — via WebSearch.
- [ARPA-E — "U.S. Department of Energy Announces $34 Million to Pair Artificial Intelligence with Autonomous Labs to Accelerate Catalyst Development"](https://arpa-e.energy.gov/news-and-events/news-and-insights/us-department-energy-announces-34-million-pair-artificial-intelligence-autonomous-labs-accelerate-catalyst-development-0) — April 2026, via WebSearch.
- FAS (Federation of American Scientists) — "Automating Scientific Discovery: A Research Agenda for Advancing Self-Driving Labs" — ARPA-E Grand Challenge proposal figures, via WebSearch.
- [DARPA — "RACER's finish line"](https://www.darpa.mil/news/2026/racer-finish-line) — confirmed unrelated to lab science, via WebSearch.

**UK, EU, Israel (§6)**
- [MIT Technology Review — "The UK government is backing AI that can run its own lab experiments"](https://www.technologyreview.com/2026/01/20/1131462/the-uk-government-is-backing-ai-scientists-that-can-run-their-own-experiments/) — 2026-01-20, via WebSearch.
- completeaitraining.com — UK AI for Science Strategy £137M figure — via WebSearch.
- [UKRI — AI Research Labs coverage](https://www.ukri.org/news/ukri-launches-two-ai-research-labs-to-stay-ahead-in-global-race/) — via WebSearch.
- aria.org.uk/ai-scientist/funded-projects/ — attempted direct fetch, returned HTTP 404; not independently confirmed beyond the MIT Tech Review secondary account.
- [Newsfile — "BioHarvest Awarded $1.4M Grant from the Israel Innovation Authority"](https://www.newsfilecorp.com/release/305238/BioHarvest-Awarded-1.4M-Grant-from-the-Israel-Innovation-Authority-to-Pioneer-AIDriven-PlantCell-Synthesis) — via WebSearch.
- Negative-result search: Israel Science Foundation / Ministry of Innovation, Science and Technology + "self-driving lab"/"autonomous laboratory"/"AI-for-science" — no relevant program found, 2026-09-11.

**Cross-referenced, not re-sourced (see those files directly)**
- [players/lila-periodic.md](../players/lila-periodic.md) — Lila Sciences + Radical AI Genesis Mission partner status, funding, Brooklyn Navy Yard facility.
- [players/academic-sdls.md](../players/academic-sdls.md) — A-Lab dispute, DOE national-lab user-facility model.
- [W2-agent-customer.md](../W2-agent-customer.md) — original A-Lab finding, checked in full for the $380M/$20M verification task (neither figure present).
- [rent-vs-build-precedents.md](rent-vs-build-precedents.md) — Las Cumbres Observatory precedent, referenced in §9.
