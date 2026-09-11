# Does volume help? Testing the thesis that more experiments → better science

Research task: stress-test the repo's central load-bearing assumption (CONCEPT.md Claim 1;
RESEARCH-PLAN.md K1 / risk #4) that an AI running 10,000 experiments does better science than one
running 100 — i.e., that experiment throughput, not experiment selection, is the bottleneck.
Compiled 2026-09-09. Instructed to challenge the thesis, not support it.

Status: complete. All five directions researched; see Coverage and gaps for what remains thin.

---

## Bottom line up front

**No, not as generally stated — the volume thesis survives only inside a narrow, checkable regime,
and that regime is not obviously where electrochemistry sits.**

Across five independent literatures the same structural finding recurs: experiment throughput pays
off when (a) the screen/assay used is close to true ground truth, not a weak proxy for it, (b) the
search space is large and genuinely uncharacterized (no decent predictive model exists yet), and
(c) per-experiment cost is very low relative to the value of a hit. Where any of those three fail,
more experiments stop helping and can actively hurt. Drug-discovery HTS — history's largest
capital bet on exactly this thesis — ran for six decades alongside an ~80-fold collapse in R&D
efficiency (Eroom's Law), and the sharpest formal account of why, Scannell & Bosley (2016),
shows mathematically that a 0.1 absolute change in a screening model's predictive validity
routinely outweighs a 10-100x change in brute-force throughput. Closed-loop optimization campaigns
in real chemistry and materials science converge in 10-30 experiments once a usable model exists,
not thousands — the marginal value of the Nth experiment approaches zero fast in exactly the
regime ("optimize this known thing") most industrial physical-science work actually is. Every
benchmark that tests whether AI agents can *design* good experiments, not just execute them, shows
current systems solving a minority of realistic tasks, degrading further as realism increases, and
the one detailed independent audit of a flagship "automate all of science" system found a 42%
experiment failure rate and self-contradicting result interpretation. Scientific-ML scaling laws
exist but are weak (low exponents, sometimes inverted), and the datasets large enough to show clean
scaling are almost all computational (DFT, sequence databases), not physical-experimental — the
physical step stays scarce and small even inside "big data" materials-discovery pipelines. The
steelman domains that do reward volume — directed evolution, antibody affinity maturation — satisfy
all three conditions structurally (survival/binding *is* the ground truth, libraries of 10⁹-10¹²,
sub-cent per-unit cost) and are wet-lab biology domains this team has no stated access to. On the
evidence gathered here, electrochemistry mostly does not look like that: where it's cheap and
well-characterized, Bayesian optimization closes it in dozens of runs; where it's hard (long-term
stability, new-formulation discovery), current practice keeps physical experiments as a small
confirmatory tail on a large *computational* screen. **The thesis should be restated narrower: not
"AI wants volume," but "AI wants fast, cheap, trustworthy iteration on a small, well-chosen
sequence of experiments" — which shifts the business's center of gravity from throughput
(Claim 1) toward latency-and-trust (Claim 3 and W6), and away from selling experiments-per-month
toward selling cycle-time and credibility per measurement.**

---

## 1. The HTS historical precedent

**Short answer: yes, this is a direct threat to the thesis, and the strongest single piece of
evidence in this report. Scannell & Bosley (2016) is not a caricature-able "throughput doesn't
matter" paper — it is a formal decision-theoretic argument, with numbers, that says quality of
experiment selection dominates volume of experiments across most of the parameter space relevant
to drug discovery, and it says so directly against the backdrop of a 60-year, ~80-fold productivity
collapse that happened during the exact decades brute-force screening capacity exploded.**

### The backdrop: Eroom's Law

Scannell, Blanckley, Boldon & Warrington, "Diagnosing the decline in pharmaceutical R&D
efficiency," *Nature Reviews Drug Discovery* 11:191–200 (2012). DOI:
[10.1038/nrd3681](https://doi.org/10.1038/nrd3681), PMID 22378269. [confirmed, from abstract]

- Headline fact: the number of new drugs approved per inflation-adjusted billion USD of R&D
  spending **halved roughly every 9 years from 1950 to 2010 — an ~80-fold decline** — even as
  "huge advances in many of the scientific, technological and managerial factors that should tend
  to raise the efficiency" of R&D occurred over the same period. This is literally "Moore's Law
  backwards," which the paper names Eroom's Law. [confirmed]
- The paper proposes four causes: the "better than the Beatles" problem (each new drug must beat
  an ever-improving standard of care, so the bar rises with every success), the "cautious
  regulator" problem, the "throw money at it" tendency, and — most relevant here — the **"basic
  research–brute force bias"**: industry's tendency to substitute reductionist, brute-force
  screening for the harder, scarcer work of finding models with real predictive validity for
  clinical outcomes. [confirmed, named in abstract] I do not have the full body text of this paper
  (paywalled, no PMC full text found), so the elaboration of each cause beyond the abstract is
  [unverified in this pass] — treat the four-name list as reliable, the detailed argument under
  each name as not independently checked here.
- Why this matters for the volume thesis: this productivity collapse ran through exactly the period
  when compound libraries grew from thousands to millions of molecules and automation pushed assay
  throughput from dozens to hundreds of thousands of tests per day. Brute-force capacity rose by
  orders of magnitude while output per dollar fell by nearly two orders of magnitude. Correlation
  isn't proof of causation here — Scannell et al. themselves do not claim HTS *caused* the decline,
  only that brute-force gains failed to prevent it — but it is the historical fact any "more
  experiments = better science" story has to explain away.

### The core paper: Scannell & Bosley 2016

Scannell, J.W. & Bosley, J., "When Quality Beats Quantity: Decision Theory, Drug Discovery, and
the Reproducibility Crisis," *PLoS ONE* 11(2): e0147215 (2016). DOI:
[10.1371/journal.pone.0147215](https://doi.org/10.1371/journal.pone.0147215), PMC4749240, PMID
26863229. Full text obtained via PubMed/PMC. [confirmed — direct quotes below are from the article
full text]

**What the model does.** It represents drug R&D as a chain of classifiers (Discovery → Preclinical
→ Clinical Trials → FDA). At each stage, therapeutic candidates get a score from a "predictive
model" (PM) — e.g., a binding-affinity readout from an HTS assay — and candidates that clear a
threshold advance. The key variable is **predictive validity (PV)**: the correlation coefficient ρ
between what a screening/disease model measures and the true clinical outcome it's supposed to
predict. The other variable is **throughput/stringency**: how many candidates you can screen, and
how high a bar you set. The metric of interest is positive predictive value (PPV) — of the
candidates you advance, what fraction are real positives — and the number of candidates that must
be screened per true positive found.

**The central quantitative result, quoted directly:**

> "For much of the parameter space illustrated, an absolute 0.1 change in ρ, the correlation
> coefficient, has a larger effect on PPV than a ten-fold or 1 log unit change in throughput."

> "…changes in the predictive validity of screening and disease models that many people working in
> drug discovery would regard as small and/or unknowable (i.e., an 0.1 absolute change in
> correlation coefficient between model output and clinical outcomes in man) can offset large
> (e.g., 10 fold, even 100 fold) changes in models' brute-force efficiency."

**Stacking more assays with mediocre validity is worse, not better.** Holding stringency constant,
the paper compares a single classification step at ρ=0.9 against two steps at ρ=0.7 each and three
steps at ρ=0.6 each — i.e., trading one very good measurement for several so-so ones (a decent
proxy for "many candidates through many quick assays" vs. "fewer candidates through one trusted
assay"). Result: the single high-validity step wins on **both** PPV and true-positive rate, while
needing far less brute force — 14 candidates screened per true positive at one step (ρ=0.9), vs. 33
at two steps (ρ=0.7 each), vs. 70 at three steps (ρ=0.6 each). In a four-step comparison: at
ρ=0.9 across all steps, ~22 candidates are screened per true positive; at ρ=0.3, ~739 candidates
are needed per true positive for the same stringency — a **33x** brute-force cost purely from lower
validity, with no throughput change. [confirmed, direct figures from full text]

**The paper's own stated policy conclusion:**

> "In practical terms, there is little point in investing to increase the throughput of a poor PM
> or the stringency of the classifier based on that PM. It makes more sense to invest to achieve
> high PV first. Furthermore, increasing the throughput of a good PM or the speed or stringency of
> R&D decisions only makes sense if such changes do not cause a meaningful reduction in PV."

**The historical illustration the authors themselves reach for favors low-throughput, high-validity
science, not HTS:**

> "During the Golden Age of therapeutic innovation, some drug R&D resembled phenotypic screening in
> man. Throughput was low, mechanistic understanding was limited, experimental design and conduct
> …often left much to be desired when compared with modern standards, but the decision variables
> (i.e., observations of clinical responses in humans) had high PV for the reference variable…
> There are, after all, only in the order of 1,000 approved drug molecules whose effects in man can
> be observed by physicians."

**Their bottom-line hypothesis for the whole 60-year decline:**

> "We hypothesize that the rate of creation of valid and reliable PMs may be the major constraint on
> industrial R&D efficiency today."

And their practical recommendation for working scientists — stated as directly opposed to "run
more":

> "[Scientists] should give more weight to their own expert judgement of PV, even if this means
> screening an order of magnitude fewer therapeutic candidates or writing far fewer papers."

**Bonus relevance to this repo's §6 (trust as the product):** the paper's Part 2 links Eroom's Law
to the reproducibility crisis through the *same* mechanism — as high-PV models get "used up" (they
solve their disease and render both themselves and the disease commercially/academically
uninteresting), the remaining stock of actively-used models has progressively lower validity, so
noise and researcher bias dominate results more visibly over time. This is a structural argument
for why a firehose of cheap, low-validity measurements industrializes false positives — which is
close to CONCEPT.md's own §6 argument, arrived at independently from a completely different
direction (pharma R&D economics vs. this repo's "agent can't smell a miscalibrated pipette").

**Being fair to the paper's actual epistemic status (per instructions, not a caricature):** this is
a **theoretical/simulation result**, not a direct empirical measurement of how real historical PV
values moved. The authors are explicit that PV is essentially unmeasurable with precision even in
mature, well-studied therapy areas ("It is impossible to measure PV with high precision, even in
mature therapy areas… PV estimates will be, at best, educated guesses"), and they repeatedly call
their central claim about *why* Eroom's Law happened a **hypothesis**, not a proven fact: "It is
our hypothesis, therefore, that much of the decline in R&D efficiency has been caused by the
progressive exhaustion of [high-PV models]." So the correct summary is: (a) the decision-theoretic
result — quality beats quantity across most of the relevant parameter space — is a rigorously
derived, mathematically confirmed property of their model, for the "rare positives, multi-stage
funnel" regime that does resemble real drug discovery; (b) the claim that *this specific mechanism*
explains the *real* Eroom's Law is a plausible, argued, but not independently verified hypothesis
about history. Both parts matter and should not be collapsed into one another.

### The other side — a fair hearing for HTS

Macarron et al., "Impact of high-throughput screening in biomedical research," *Nature Reviews Drug
Discovery* (2011), 1237 citations per Consensus. [reported, abstract via Consensus] This paper
exists specifically to rebut the idea that HTS caused the productivity decline, arguing HTS is a
necessary and legitimate part of the toolkit and that blaming it "stifles the creativity that drug
discovery demands" is a myth worth dispelling. Notable mainly as confirmation that by 2011 "HTS hurt
productivity" was already a live, contested claim serious people felt obliged to argue against — not
a fringe reading invented for this report.

Kubinyi, "Drug research: myths, hype and reality," *Nat Rev Drug Discov* (2003), 337 citations per
Consensus. [reported, abstract via Consensus] Attributes early combinatorial-chemistry/HTS
disappointment specifically to "inappropriate compound selection" — screening libraries optimized
for synthesizability/"screenability" rather than drug-likeness or lead-likeness. This is itself a
**validity/design failure**, not a volume failure — the library was big but aimed at the wrong
target — which is consistent with, not contradictory to, Scannell & Bosley's framing, thirteen years
early and from practitioners rather than theorists.

### Corroborating productivity literature (weaker sourcing — flagged)

- Paul et al., "How to improve R&D productivity: the pharmaceutical industry's grand challenge,"
  *Nat Rev Drug Discov* 9:203–214 (2010). DOI: [10.1038/nrd3078](https://doi.org/10.1038/nrd3078),
  PMID 20168317. Industry-wide (Lilly-authored), stage-by-stage productivity analysis. I have title
  and abstract only (full text paywalled, not fetched in this pass) — the abstract confirms the
  paper is centrally about *probability of technical/regulatory success at each stage*, i.e., a
  quality/validity framing consistent with Scannell & Bosley, but I have not verified specific
  numbers (e.g., commonly-cited cost-per-approved-drug or attrition figures sometimes attributed to
  this paper) directly from the text in this pass. [reported, abstract-level only]
- Kola & Landis, "Can the pharmaceutical industry reduce attrition rates?" *Nat Rev Drug Discov*
  3:711–715 (2004). DOI: [10.1038/nrd1470](https://doi.org/10.1038/nrd1470), PMID 15286737. This is
  the source usually cited elsewhere for pharma's very high clinical-stage attrition rate. PubMed's
  abstract field was empty for this record and I did not fetch the full paywalled text, so **I am
  not stating a specific attrition percentage here** — flagging this as a citation I could confirm
  exists and is on-topic, but whose specific numbers I have not verified in this pass.
  [unverified numeric claim — citation itself confirmed]

### Reading this section back onto the repo's thesis

If Scannell & Bosley's model regime — rare positives, multi-stage funnel, expensive-to-measure
ground truth — describes AI-driven physical science generally (and CONCEPT.md's own framing, "an
AI that could propose ten thousand good experiments a day," is explicitly a rare-positives,
high-volume-search setting), then the mechanism this paper describes applies directly: **an
agent that runs 10,000 poorly-selected experiments through a low-validity pipeline will do worse,
not better, than one that runs far fewer experiments chosen by a high-validity process** — and no
amount of additional throughput fixes that, it can only make it more expensive to discover. This
does not mean throughput is worthless (§5 covers where it demonstrably pays off) — it means
throughput is not the thing to optimize first, and a business built on selling throughput without
also solving for validity is, on this argument, selling the less important half.

---

## 2. Sample efficiency of active learning / Bayesian optimization in real experimental campaigns

**Short answer: for narrow, well-posed optimization of a single known objective over a
moderate-dimensional space, published campaigns converge in the tens of experiments, not
thousands — a direct, concrete threat to the volume thesis in that regime. But that regime is
narrower than "AI-driven science" in general, and the moment the problem becomes open-ended
discovery over a large combinatorial space with an unknown target, published campaigns still run
into the hundreds of experiments with hit rates that stay in the low single digits even at the
end. Both things are true in the literature simultaneously, for different problem shapes.**

### The strong sample-efficiency evidence

- Torres et al., "A Multi-Objective Active Learning Platform and Web App for Reaction
  Optimization," *J. Am. Chem. Soc.* (2022), 147 citations. [reported, Consensus abstract] Bayesian
  optimization applied to real Ni/photoredox-catalyzed enantioselective cross-coupling reactions:
  "Starting with no previous experimental data, the Bayesian optimizer identified reaction
  conditions that surpassed the previously human-driven optimization campaigns **within 15 and 24
  experiments**, for each substrate, **among 1728 possible configurations**." That is convergence
  in ~1–1.5% of the full combinatorial space, beating a human-optimized baseline.
- Hanaoka, "Bayesian optimization for goal-oriented multi-objective inverse material design,"
  *iScience* (2021), 30 citations. [reported, Consensus abstract] Goal-oriented multi-objective BO
  "could achieve goals within only **around ten experiments on average**, and showed **over
  1000-fold acceleration** relative to random sampling for the most difficult case" in virtual
  inverse-design benchmarks grounded in realistic material design problems.
- Angello et al., "Closed-loop optimization of general reaction conditions for heteroaryl
  Suzuki–Miyaura coupling," *Science* (2022), 150 citations. [reported, Consensus abstract] Found
  conditions that doubled average yield vs. a widely-used human-developed benchmark, via a workflow
  combining data-guided down-selection with uncertainty-minimizing ML — abstract does not give a
  specific experiment count, so no number is claimed here, but it's a second independent Science/JACS-tier
  result in the same direction: automated, actively-guided search beating a human-optimized
  baseline in a chemistry campaign.
- MacLeod et al., "Self-driving laboratory for accelerated discovery of thin-film materials,"
  *Science Advances* (2019), 677 citations — the "Ada" platform, model-based optimization
  autonomously maximizing hole mobility of perovskite-relevant organic materials. [reported,
  Consensus abstract; specific experiment count not in the abstract]

### Where the "few experiments suffice" story does NOT hold up

- Fei et al., "Agentic LLM Reasoning in a Self-Driving Laboratory for Air-Sensitive Lithium Halide
  Spinel Conductors" (arXiv, 2026), 5 citations. [reported, Consensus abstract] A campaign of **352
  samples** across a genuinely open compositional space (19 metals, 171 pairwise combinations).
  Even with an agentic AI actively choosing what to run next, using both abductive and inductive
  reasoning: the fraction of compositions with both good ionic conductivity and phase purity rose
  from **1.33% in the first 75 agent-proposed samples to 5.33% in the final 75** — real
  improvement, but the endpoint hit rate is still ~1-in-20, and the campaign still needed hundreds
  of runs. This is the closest published analogue to "an agent doing open-ended physical discovery"
  in the self-driving-lab literature, and it does not look like convergence-in-tens-of-experiments —
  it looks like continued, substantial value from throughput even under active learning.
- Szymanski et al., "An autonomous laboratory for the accelerated synthesis of inorganic
  materials," *Nature* (2023), 869 citations — the A-Lab. [reported, Consensus abstract] Over 17
  days of continuous operation, realized **41 of 58** targeted novel compounds (a ~71% success
  rate), using ML/active learning to plan and interpret synthesis attempts drawn from a much larger
  computationally-screened candidate pool (Materials Project / GNoME-scale data). This is a case
  where active learning and throughput are both doing real work together, not a case where
  active learning made throughput unnecessary — the paper's own framing is about closing the
  gap between computational screening rate and experimental realization rate, i.e. it exists
  *because* physical throughput was the bottleneck relative to computational candidate generation.

### A caution about how well "BO needs only N experiments" generalizes

Sahinidis, "Data-driven optimization: efficient adaptive learning for self-driving laboratories"
(FOPAM 2026 conference talk/abstract). [reported — conference abstract, 0 citations as of this
search, treat as a preliminary/lower-confidence source, not a peer-reviewed journal finding] Reports
a large black-box-optimization benchmark: 42 solvers compared across 502 problems spanning 1–300
dimensions. Headline, surprising claim: **"BO solves only about 9% of problems within a
2,500-evaluation budget,"** while a newer partitioning-based algorithm (BAM) reaches an 81% success
rate on the same suite; a minimal complementary set of eight non-BO solvers reaches 88%. The talk
argues most self-driving labs today default to BO not because it's proven best, but because it's
the standard tool, and that BO specifically "struggles in precisely the regimes that matter most for
real materials campaigns: tight experimental budgets, dozens of process parameters, mixed-integer
choices, hard physical constraints, and noisy expensive measurements." **Why this matters for this
report:** most of the celebrated "few-experiments-to-convergence" results above (Torres, Hanaoka)
are lower-dimensional, cleanly-parameterized, single-or-few-objective problems — closer to the part
of the benchmark space where BO does well. The literature's best sample-efficiency numbers may be
telling us about the easy end of the experimental design problem, not the general case. [inferred
— this synthesis connecting the benchmark critique to the rest of the sample-efficiency literature
is my own reading, not a claim made by Sahinidis directly]

### What this section supports and doesn't support

**Supports the "volume doesn't help much" reading:** for a well-defined, moderate-dimensional,
single-objective optimization over a known design space — e.g., "maximize yield of this specific
reaction" or "maximize this material's known figure of merit" — the published literature
consistently shows convergence in the tens of experiments, not thousands, and consistently beats
human-designed baselines doing so. If most of what a customer wants from "verification-as-a-service"
looks like this (tune a known process, optimize a known reaction), **the marginal value of the
1,000th experiment in a campaign is close to zero, and a business selling raw throughput is selling
into a regime where the literature says throughput stops mattering after roughly 10–30 runs.**

**Supports the "volume still helps" reading:** for open-ended discovery — searching a large,
poorly-characterized compositional or molecular space for previously-unknown good candidates, which
is closer to CONCEPT.md's framing of "propose ten thousand good experiments" — published campaigns
still run into the hundreds of experiments, hit rates stay low (low single-digit percent) even
after active learning has been running for a while, and the papers doing this at all (A-Lab, Fei et
al.) are explicitly framed around closing a throughput gap, not a validity gap. **The volume thesis
survives specifically in this regime** — but note this is a narrower and more specific claim than
"more experiments = better science" in general; it is "more experiments help specifically when the
search space is large, poorly characterized, and multi-objective, and stops helping once the
problem reduces to tuning something already well understood."

**The uncomfortable synthesis:** these two readings are not in tension, they are describing
different points on the same curve. Sample efficiency is high (few experiments needed) exactly
when a good predictive/parametric model of the system already exists — which is the same condition
Scannell & Bosley (§1) call high predictive validity. Sample efficiency is low (many experiments
needed, and throughput matters) exactly when no good model exists yet and the campaign is partly
*building* one. This reframes the whole question: **the product that matters is not "more
experiments" in the abstract, it's throughput specifically in the pre-model-exists phase of a
domain** — which is a real, valuable, but much narrower claim than the thesis as currently stated
in CONCEPT.md.

---

## 3. Benchmarks for AI scientists — design vs. execution

**Short answer: this is the second-strongest threat to the thesis found in this report. Across
every benchmark found — biology research tasks, ML engineering, data-driven scientific discovery,
computational reproducibility, and independent evaluation of the flagship "automate all of science"
system — current AI systems solve a minority of realistic research tasks, degrade sharply as
realism increases, and the specific evidence on idea/experiment generation says models are better
at sounding plausible than at being feasible. If the design half of the loop is this weak, giving
that design process 10,000x more physical throughput mostly means running 10,000x more mediocre
experiments faster, not doing better science.**

### Benchmarks measuring realistic research-task performance

- **LAB-Bench** — Laurent et al., "LAB-Bench: Measuring Capabilities of Language Models for Biology
  Research" (arXiv, 2024), 168 citations. FutureHouse. [reported, Consensus abstract] Over 2,400
  multiple-choice questions on practical biology research capabilities (literature recall,
  figure interpretation, database navigation, DNA/protein sequence manipulation), scored against
  human expert biology researchers. Public subset at huggingface.co/datasets/futurehouse/lab-bench.
- **LABBench2** — Laurent et al. (arXiv, 2026), 5 citations. [reported, Consensus abstract] The
  successor benchmark, ~1,900 tasks, designed to be more realistic than the original. Central,
  quantified finding: **"LABBench2 provides a meaningful jump in difficulty (model-specific accuracy
  differences range from -26% to -46% across subtasks)"** relative to LAB-Bench — i.e., the same
  frontier models lose 26 to 46 percentage points of accuracy when the task gets closer to real
  research conditions. This is a directly quantified illustration of benchmark-to-reality gap in
  exactly the domain (biology research capability) most relevant to this repo.
- **BioML-bench** — Miller et al. (bioRxiv, 2025), 14 citations. [reported, Consensus abstract]
  First benchmark for end-to-end biomedical ML tasks (protein engineering, single-cell omics,
  biomedical imaging, drug discovery) requiring an agent to parse a task, build a pipeline, and
  submit graded predictions. Finding, quoted: **"agents underperform relative to human baselines,
  and biomedical specialization does not confer a consistent advantage."**
- **MLE-bench** — Chan et al. (OpenAI, arXiv, 2024), 367 citations. [reported, Consensus abstract]
  75 real Kaggle ML engineering competitions, scored against Kaggle's public leaderboards. Best
  setup (o1-preview + AIDE scaffolding) achieves **at least a Kaggle bronze medal in 16.9% of
  competitions.** Follow-up work (Toledo et al. 2025, 56 citations) improved MLE-bench-lite medal
  rate from 39.6% to 47.7% through better search-strategy/operator design — real progress, but
  still under half.
- **ScienceAgentBench** — Chen et al. (arXiv, 2024), 168 citations. [reported, Consensus abstract]
  102 tasks extracted from 44 peer-reviewed publications across four disciplines, validated by nine
  subject-matter experts, unified to a Python-program output format. Best agent (three attempts)
  solves **32.4% of tasks independently, 34.3% with expert-provided knowledge**; OpenAI o1-preview
  with self-debug reaches 42.2% but at >10x the cost of other models. Authors' own conclusion,
  quoted: **"our results underscore the limitations of current language agents in generating code
  for data-driven discovery, let alone end-to-end automation for scientific research."**
- **CORE-Bench** — Siegel et al. (arXiv, 2024), 108 citations. [reported, Consensus abstract] 270
  tasks from 90 papers (CS, social science, medicine) testing **computational reproducibility** —
  can an agent reproduce a study's results given its own code and data. This is a lower bar than
  novel discovery. Best agent: **21% accuracy on the hardest tier.** A 2026 follow-up
  ("Life After Benchmark Saturation," Nadgir et al., arXiv) finds accuracy has since saturated on
  the original benchmark but surfaces construct-validity concerns (agents finding shortcuts) and
  introduces a harder OOD suite — worth flagging as a case where benchmark saturation didn't mean
  the underlying capability actually generalized. [reported, Consensus abstract]
- **RE-Bench** — Wijk et al. (METR, arXiv, 2024), 139 citations. [reported, Consensus abstract] 7
  open-ended ML research-engineering environments, with 71 eight-hour attempts from 61 distinct
  human experts as the comparison baseline — the most rigorous human-vs-AI comparison found in this
  pass. Central nuanced result, quoted: **"the best AI agents achieve a score 4x higher than human
  experts when both are given a total time budget of 2 hours per environment. However, humans
  currently display better returns to increasing time budgets, narrowly exceeding the top AI agent
  scores given an 8-hour budget, and achieving 2x the score of the top AI agent when both are given
  32 total hours."** Agents "can generate and test solutions over ten times faster than humans, at
  much lower cost." **This is the one result in this section that cuts the other way** — it says
  AI's real, measured comparative advantage over skilled humans specifically *is* speed/throughput
  at short horizons, which is close to what CONCEPT.md Claim 3 wants to be true — but it also says
  that advantage inverts once humans are given time to think, meaning AI is winning on a
  quantity-over-quality trade within the engineering-design task itself, not by being a better
  researcher per unit of research.
- **RExBench** — Edwards et al. (arXiv, 2025), 15 citations. [reported, Consensus abstract] 12
  realistic "extend this paper's method and test a new hypothesis" tasks. Best agent: **~33%
  success autonomously, below 44% even with human-written hints.** Authors' conclusion: agents
  "are still short of being able to handle realistic research extension tasks without substantial
  human guidance."

### Idea/experiment generation specifically (the "design" half)

- **IdeaBench** — Guo et al., KDD (2025), 55 citations. [reported, Consensus abstract] 2,374
  influential papers + 29,408 references, LLMs profiled as domain researchers generating new ideas
  in context. Central finding, quoted: **"while LLMs excel at generating novel ideas, they may
  struggle with generating feasible ideas."** This is close to a direct answer to the task's
  framing question: novelty is not the bottleneck, feasibility is — and feasibility is precisely
  what a physical experiment is supposed to test.
- **LiveIdeaBench** — Ruan et al., *Nature Communications* (2026), 3 citations. [reported, Consensus
  abstract] Tests divergent scientific ideation from single-keyword prompts across 1,180 keywords,
  22 domains, 40+ models. Finds idea-generation quality is "poorly predicted by standard metrics of
  general intelligence" — i.e., getting a smarter base model does not straightforwardly buy better
  experimental ideas, they may need distinct training strategies.

### The flagship claim and its independent evaluation

- **The AI Scientist** — Lu et al. (Sakana AI). Original arXiv preprint (2024), 1,081 citations;
  reportedly since published in *Nature* (2026 per Consensus, 222 citations) as "Towards end-to-end
  automation of AI research." [reported, Consensus abstracts] Full pipeline: generates ideas,
  writes code, runs experiments, writes up results, and runs its own simulated peer review, at a
  claimed **cost of under $15 per paper**. Headline claim: a generated manuscript "passed the first
  round of peer review for a workshop of a top-tier machine learning conference," which the authors
  themselves note **had a 70% acceptance rate** — i.e., a low bar, and the authors' own framing
  flags this rather than hiding it.
- **Independent evaluation** — Beel et al., "Evaluating Sakana's AI Scientist: Bold Claims, Mixed
  Results, and a Promising Future?", *ACM SIGIR Forum* (2025), 34 citations. [reported, Consensus
  abstract, but detailed enough to treat as a substantive independent replication attempt] This is
  the single most directly relevant critique found for the "is the design half weak" question, with
  concrete numbers:
  - Literature review relies on "simplistic keyword searches rather than profound synthesis,"
    leading to **incorrect novelty assessments** — the system called well-established ideas (e.g.,
    micro-batching for SGD) novel.
  - **5 of 12 proposed experiments (42%) failed outright due to coding errors.**
  - Experiments that did run "often produced logically flawed or misleading results" — one case
    reported an *accuracy* improvement for an experiment whose stated goal was *energy efficiency*,
    while using *more* compute, contradicting its own objective.
  - Code changes were shallow — each iteration added only **8% more characters on average**,
    "suggesting limited adaptability."
  - Manuscripts were thinly sourced: **median of 5 citations per paper**, and only 5 of 34 total
    citations sampled were from 2020 or later.
  - **Hallucinated numerical results** appeared in several manuscripts.
  - Reviewers' overall quality judgment, quoted verbatim: output "aligns with that of an unmotivated
    undergraduate student rushing to meet a deadline" — while still noting this is a real
    milestone given the near-total absence of research automation a few years prior, achieved at
    "$6–$15" per paper and "3.5 hours of human involvement."

### Reading this section back onto the repo's thesis

Every benchmark in this section is measuring some mix of "can the AI design a good experiment,"
"can it correctly execute/analyze one," and "can it correctly interpret and report the result" —
i.e., the parts of the loop CONCEPT.md places to the *left* of the API call, which the document
explicitly claims are "getting cheap and fast very quickly." The evidence collected here is mixed
on execution/analysis (CORE-Bench: 21% on hard reproducibility tasks; MLE-bench: <50% even after
improvement) but is most damning specifically on **design and feasibility judgment** — IdeaBench's
"excel at novel, struggle at feasible" finding and the AI Scientist independent evaluation's finding
of logically incoherent, self-contradicting experimental outcomes are not throughput problems, they
are judgment problems. **Building a firehose that lets a design process of this measured quality
run 100x more physical trials does not fix the 42% coding-error rate, the shallow lit review, or
the self-contradicting result interpretation — it reproduces those failures 100x faster and more
cheaply, which is a real capability (matches Claim 3's speed argument) but is a different and much
smaller claim than "does better science."** This directly corroborates §1's Scannell & Bosley
argument from a completely different literature: low predictive validity in the thing doing the
selecting is not rescued by higher throughput in the thing doing the measuring.

---

## 4. Scaling laws for experimental data

**Short answer: yes, scaling relationships exist in scientific ML, but three things complicate the
naive "more tokens improve LLMs, so more experiments improve science" analogy: (1) almost all the
genuinely large scientific datasets that show clean scaling are computational/simulated
(DFT, protein sequence databases), not physical bench experiments — the physical experiment stays
scarce and expensive regardless of how much simulated data exists; (2) even where scaling holds,
measured exponents in chemistry/materials are on the low end and some published curves flatten or
even invert; (3) the field's actual revealed response to data scarcity is overwhelmingly "use
sample-efficient methods" (transfer learning, active learning, few-shot), not "collect more raw
experimental data" — which is itself evidence about where practitioners think the marginal value
lies.**

### Where scaling clearly exists — but the data is computational, not physical

- **Matbench** — Dunn et al., *npj Computational Materials* (2020), 486 citations. [reported,
  Consensus abstract] 13 materials-property tasks ranging from **312 to 132,000 samples**. Finding:
  "crystal graph methods appear to outperform traditional machine learning methods given **~10⁴ or
  greater data points**" — i.e., there is a real, identifiable scale threshold where a qualitatively
  different (more data-hungry) model class starts winning. Note the absolute scale: the *largest*
  Matbench task is 132k samples — several orders of magnitude below what "scaling laws" means in
  the LLM literature, and most Matbench data originates from DFT calculation, not physical
  experiment.
- **Open Catalyst 2020 (OC20)** — Chanussot et al. (arXiv, 2020), 868 citations. [reported,
  Consensus abstract] 1,281,121 DFT relaxations (~264,900,500 single-point evaluations). "In almost
  every task, no upper limit on model size was identified, suggesting that even larger models are
  likely to improve on initial results" — i.e., as of 2020 this dataset had not saturated model
  performance. **This is simulated (DFT) data, not physical experimental data.**
- **Open Catalyst 2022 (OC22)** — Tran et al., *ACS Catalysis* (2022), 367 citations. [reported,
  Consensus abstract] 62,331 DFT relaxations (~9.85M single-point calculations) on oxide
  electrocatalysts. Joint training with OC20 gave concrete, quantified transfer gains: **~36%
  improvement** in the most general energy-prediction task, **~19%** improvement in OC20 total
  energy predictions, **~9%** improvement in OC22 force predictions. Again computational, not
  physical, data.
- **The pattern worth naming explicitly:** the two most-cited "big data" materials-ML resources
  found in this pass (OC20/OC22, and by extension the GNoME-scale computational screening that
  feeds systems like A-Lab, §2) get their scale from **cheap simulation**, not physical experiment.
  This is consistent with, not contrary to, this report's other findings: A-Lab (§2) exists
  precisely because there's a huge, cheaply-generated computational candidate pool and a *scarce*
  physical-realization step — the throughput bottleneck the self-driving-lab literature is racing
  to fix is specifically the physical-verification step, exactly where CONCEPT.md also locates it.
  [inferred synthesis — the individual facts are confirmed per-source above, the connective
  argument is mine]

### Scaling in chemistry/protein ML — present, but weaker and sometimes inverted

- **Frey et al., "Neural scaling of deep chemical models,"** *Nature Machine Intelligence* (2023),
  186 citations. [reported, Consensus abstract] Tested models over 1B parameters, pretrained on up
  to 10M datapoints. Found real empirical neural-scaling relations: **scaling exponent of 0.17**
  for language models in chemistry (largest dataset tested) and **0.26** for equivariant graph
  neural network interatomic potentials. Scaling laws hold, but note these exponents are modest —
  meaningful gains require large multiplicative increases in data, consistent with "scaling works
  but is expensive," not "scaling works easily."
- **Chen et al., "Data Scaling and Generalization Insights for Medicinal Chemistry Deep Learning
  Models,"** *J. Chem. Inf. Model.* (2025), 6 citations. [reported, Consensus abstract] Derived an
  empirical scaling relationship (using internal + public medicinal-chemistry data) that "explains
  81% of the variance in model performance across various assays and data regimes" for ADMET-type
  endpoints — good evidence a scaling relationship exists and is now being actively characterized
  for real drug-discovery assay data, though the abstract does not give the curve's flattening point.
- **Lee et al., "Are neural scaling laws leading quantum chemistry astray?"** (arXiv, 2025), 2
  citations. [reported, Consensus abstract] A direct, pointed counter-example: even the **largest**
  foundation models trained on the **largest and most diverse** available quantum-chemistry
  datasets (including dissociating diatomics) **fail to reproduce the textbook H₂ bond-dissociation
  energy curve**, and cannot reproduce the trivial repulsive Coulomb curve of two bare protons —
  i.e., fail to learn a law of physics a first-year student is taught directly, despite huge data
  and model scale. Authors' conclusion, quoted: **"scaling alone is insufficient for building
  reliable quantum chemical models."** This is a direct, specific rebuttal to the "just add more
  data" intuition, in a domain adjacent to the electrochemistry lean this repo is currently
  considering.
- **Protein language models — mixed and partly inverted:**
  - Cheng et al. (bioRxiv, 2024), 40 citations — 939M sequences, 300+ models up to 10.7B
    parameters, 5–200B tokens. [reported, Consensus abstract] Found real scaling laws, but also
    **diminishing returns** for causal-LM training and **overfitting** for masked-LM training when
    repeatedly training on the same (UniRef) database — the fix required adding more *diverse*
    (metagenomic) data, not just more data of the same kind.
  - Serrano et al. (arXiv, 2024), 11 citations — [reported, Consensus abstract] found pLM size
    scales **sublinearly** with compute budget, with a training-loss plateau, and — striking for
    this report — a **35M-parameter model trained well matched perplexity of ESM-2 (15B) and
    xTrimoPGLM (100B)** on a single data pass, i.e., 100-1000x fewer parameters with comparable
    quality through better training, not more scale.
  - Hou et al., *Nature Computational Science* (2026), 2 citations — [reported, Consensus abstract]
    the sharpest counter-scaling result found in this pass: for the specific task of predicting
    **protein fitness** (central to directed evolution and protein engineering, see §5), **"language
    model performance declines beyond a certain size."** Bigger models push predicted sequence
    likelihood outside the moderate range that actually tracks real fitness landscapes. Scale can
    make this specific, practically important prediction task *worse*, not better.

### The field's revealed preference: sample-efficiency methods, not brute-force collection

- Gangwal et al., "Current strategies to address data scarcity in AI-based drug discovery,"
  *Computers in Biology and Medicine* (2024), 99 citations. [reported, Consensus abstract] States
  plainly that "data-gulping DL approaches, without sufficient data, may collapse to live up to
  their promise," and surveys the field's actual toolkit for the scarce-experimental-data problem:
  transfer learning, active learning, one/few-shot learning, multi-task learning, data
  augmentation/synthesis, federated learning. **Notably absent from this list as the primary
  fix: "run more experiments."**
- Pallikkavaliyaveetil et al., "Small Data, Big Challenges," *Advanced Drug Delivery Reviews*
  (2025), 31 citations. [reported, Consensus abstract] Frames scarce experimental data as
  structural, not incidental: **"Limited data is not an anomaly but an inherent characteristic of
  the [drug discovery and development] process. Significant financial costs, time, and
  confidentiality concerns limit the scale of available datasets."**
- Cai et al., "Transfer Learning for Drug Discovery," *J. Med. Chem.* (2020), 319 citations.
  [reported, Consensus abstract] Same framing: "sparse availability of labeled data is a major
  barrier," addressed via transfer learning rather than data volume.

### Reading this section back onto the repo's thesis

The clean "more data → better model" story from LLMs partially transfers to scientific ML, but with
a critical substitution the thesis needs to reckon with: **the scaling that demonstrably works
(OC20/OC22, large computational screens) is scaling of computation, not of physical experiments.**
Nobody has shown a clean, unflattening scaling curve driven by physical experimental throughput
specifically — the datasets that are large enough to show scaling behavior got large by being
cheap to generate (simulate a DFT relaxation; sequence a protein that already exists), not by
running more $10–$10,000 physical trials. Where the literature specifically measures physical/wet
lab-adjacent scientific prediction tasks (medicinal chemistry ADMET, protein fitness), scaling is
present but weak (low exponents), sometimes requires diversity rather than volume, and in at least
one important case (protein fitness prediction) inverts at scale. **This weakens Claim 1 further:**
not only might a well-chosen 100 experiments beat a poorly-chosen 10,000 (§1, §2), there isn't yet
good evidence that raw physical-experiment volume is even the right kind of "more data" to be
selling — the evidence instead points toward validity, diversity, and sample-efficient methods as
the actual value drivers, with physical throughput mattering most as an input to *building* a good
predictive model in a new domain (consistent with §2's synthesis) rather than as a standalone,
scalable product.

---

## 5. The steelman — where IS throughput the binding constraint?

**Short answer: real, and findable in the literature — directed evolution, antibody affinity
maturation, and process-chemistry HTE are the strongest cases. But look closely at each and a
pattern repeats: throughput pays off specifically where (a) the assay used to screen IS the thing
you actually care about or a very high-validity proxy for it (not a weak correlate), (b) the search
space is genuinely combinatorial/high-dimensional with no good predictive model yet, and (c) the
per-experiment cost is very low relative to the value of a hit. Where any of those three fail, the
same domains stop being throughput stories — including, on the evidence found here, large parts of
electrochemistry.**

### Directed evolution / enzyme engineering — the strongest case found

- Markel et al., "Advances in ultrahigh-throughput screening for directed enzyme evolution,"
  *Chem. Soc. Rev.* (2019), 173 citations. [reported, Consensus abstract] States plainly that
  diversity-generation methods now reach **libraries of >10¹² enzyme variants**, and that
  "the time investment for conventional agar plate or microtiter plate-based screening assays
  represents **a major bottleneck** in directed evolution and limits the improvements that are
  obtainable in reasonable time" — i.e., an explicit, direct statement (unlike anything found in
  §1's HTS literature) that screening throughput specifically is the binding constraint, not
  validity — because the screen (does the cell/phage survive, fluoresce, or catalyze the reaction)
  usually *is* very close to the real property being selected for.
- Li et al., "Growth-coupled high throughput selection for directed enzyme evolution," *Biotechnol.
  Adv.* (2023), 25 citations. [reported, Consensus abstract] Growth-coupled selection (GCHTS) links
  survival itself to the desired enzyme property, reaching **>10⁹ variants per experiment**, "limited
  only by transformation efficiency." Note the mechanism: this isn't volume substituting for
  validity, it's volume **enabled by** near-perfect validity (survival = ground truth, by
  construction) — the same logic as §1's argument, pointed the other direction. High-validity assay
  + high throughput is exactly the regime where both this report's threat-cases and its steelman
  agree throughput should win.
- Chen et al., "Ultrahigh-throughput screening-assisted in vivo directed evolution for enzyme
  engineering," *Biotechnol. Biofuels Bioprod.* (2024), 22 citations. [reported, Consensus abstract]
  Concrete outcome numbers: ~600-fold increase in targeted mutation rate; a **48.3% improvement** in
  α-amylase activity after iterative microfluidic droplet screening; **1.7-fold** higher resveratrol
  titer via FACS-based screening of a biosynthetic pathway.

### Antibody affinity maturation — strong, but with an internal caveat that matters

- Kennedy et al., "Monoclonal antibodies: technologies for early discovery and engineering," *Crit.
  Rev. Biotechnol.* (2018), 79 citations. [reported, Consensus abstract] In vitro display
  technologies (phage, mammalian, cell-free) screen combinatorial libraries directly on
  binding/function — again, assay ≈ ground truth.
- Hu et al., "Effective Optimization of Antibody Affinity by Phage Display Integrated with
  High-Throughput DNA Synthesis and Sequencing," *PLoS ONE* (2015), 87 citations. [reported,
  Consensus abstract] 7,749 degenerate oligonucleotides synthesized across two microchips, generating
  5 scFv libraries with **4×10⁶ DNA sequences**; deep sequencing of selected/unselected pools
  identified a mutant with **158-fold increased affinity** (Kd = 25.5 pM). A genuinely large-N,
  throughput-driven success.
- Saka et al., "Antibody design using LSTM based deep generative model from phage display library
  for affinity maturation," *Sci. Rep.* (2021), 168 citations. [reported, Consensus abstract] **The
  important caveat, inside the steelman domain itself:** using an ML sequence-generation model
  trained on the same phage-display data, and comparing directly against "frequency based
  screening" (i.e., the throughput-based baseline) on the *same dataset*, the ML-guided approach
  found sequences with **over 1800-fold higher affinity** than the parental clone — and beat the
  pure-frequency/throughput baseline. **Even inside the single strongest steelman domain in this
  report, smarter selection on top of the data beat naive throughput on the same experimental
  budget.** This is the same lesson as §1 and §2, recurring inside the best possible counter-case.

### Process chemistry HTE — real, sustained industrial adoption, but for a narrower job than "discovery"

- Alhambra et al., "The Evolution of High-Throughput Experimentation in Pharmaceutical Development,"
  *Org. Process Res. Dev.* (2019), 374 citations. [reported, Consensus abstract] Confirms HTE is now
  standard in industrial process chemistry: "most major pharmaceutical companies have created
  dedicated HTE groups within their process development teams." Important distinction from §1's
  HTS: **this is optimization of a known reaction/route to a known target molecule**, not discovery
  of new active compounds — much closer to §2's "narrow, well-posed optimization" regime, where the
  volume-doesn't-help critique is weaker specifically because the objective is already well-defined.
- Ahlbrecht et al., "Which Reaction Conditions Work on Drug-Like Molecules? Lessons from 66,000
  High-Throughput Experiments," *ACS Central Science* (2026), 1 citation. [reported, Consensus
  abstract] A real, large (66,000-reaction) proprietary industrial HTE dataset, mined
  retrospectively with a statistical method to extract generalizable condition-selection rules for
  Buchwald-Hartwig and Suzuki-Miyaura couplings. **Important nuance:** this is a historical archive
  built up over time and mined for reusable insight, not a per-campaign experiment count — it
  illustrates that physical HTE data has cumulative, compounding value as a shared corpus, separate
  from its value in any single optimization run.
- King-Smith et al., "Probing the chemical 'reactome' with high-throughput experimentation data,"
  *Nat. Chem.* (2024), 37 citations. [reported, Consensus abstract] Same pattern: disclosure and
  statistical mining of 39,000+ proprietary HTE reactions to find generalizable, previously-hidden
  structure-reactivity relationships. **Strategic implication for this repo, flagged here and picked
  up in the final section:** the value in these cases isn't "throughput lets you solve today's
  problem faster," it's "a large accumulated corpus of real physical outcomes, pooled across many
  campaigns, has standalone value as training data" — which is a different product than
  per-customer speed, and one only a party sitting across many customers' experiments (i.e., a
  service provider, not any single customer) is positioned to build.
- Stevens et al., "Leveraging High-Throughput Experimentation to Drive Pharmaceutical Route
  Invention... Branebrutinib," *Org. Process Res. Dev.* (2022), 10 citations. [reported, Consensus
  abstract] A real named-drug case study: parallel HTE across a proposed 4-step commercial synthesis
  route enabled rapid evaluation of multiple route options and de-risked an aggressive new
  disconnection strategy.

### Perovskites and electrolytes — genuinely mixed, and directly relevant to this repo's lean

- Miftahullatif et al., "Machine-Learning-Driven in-Device Optimization of All-Printed Perovskite
  Solar Cells," *ACS Energy Letters* (2025), 7 citations. [reported, Consensus abstract] Screen-printed
  platform enables **up to 81 unique devices per batch**, "accelerates experimental throughput over
  100×," achieving a 5.75-fold stability/efficiency improvement — a genuine HTE win in a perovskite
  stability context.
- Zhang et al., "Advancing perovskite photovoltaic technology through machine learning-driven
  automation," *InfoMat* (2025), 43 citations. [reported, Consensus abstract] Review confirms
  automation/ML is actively reshaping this field, specifically because stability is a
  multi-variable, poorly-modeled problem — an open-discovery-shaped problem in this report's terms.
- **But in solid-state battery electrolytes specifically, the pattern inverts toward computation,
  not physical throughput, being the scaled resource:** Chen et al., "Accelerating Computational
  Materials Discovery with Machine Learning and Cloud HPC," *JACS* (2024), 113 citations. [reported,
  Consensus abstract] Computationally screened **>32 million candidates**, predicted ~500,000
  potentially stable materials, narrowed to **18 promising new candidates**, and only then
  synthesized and experimentally characterized the **top few** (the NaxLi3-xYCl6 series is
  explicitly named; the total physically-tested set is small, on the order of the "18 promising
  candidates," not thousands). Similarly, Hong Zhang et al., "High-throughput screening of
  efficient ionic liquid additives for aqueous zinc-ion batteries assisted by machine learning," *J.
  Energy Storage* (2026), 3 citations: screened **2,025 ionic-liquid ion pairs computationally**,
  and validated **two** winning additives experimentally, both of which matched the model's
  predicted ranking. **In the electrolyte/battery-materials literature found in this pass, the
  physical experiment count at the end of the funnel is consistently small (single digits to
  tens), even when the upstream computational screen is enormous** — the opposite ratio from
  directed evolution, where the physical screen itself is the >10⁹-scale step.
- O'Sullivan, "Bayesian Optimization Strategies for Electrochemical Technology Development," *ECS
  Meeting Abstracts* (2024), 1 citation. [reported — conference abstract, preliminary, low-confidence
  source] Applied Meta's open-source Ax/BoTorch platform to optimize oxide redox charge capacity on
  a rhodium electrode; found the BO-guided (GPEI) search reached the known maximum faster than
  quasi-random (Sobol) initial exploration. Small, early-stage study, but directly on point: it
  confirms BO/active-learning tooling (the same class of tool driving §2's low-experiment-count
  results) is already being applied specifically to electrochemistry, by outside groups, using
  off-the-shelf open-source software (Ax/BoTorch) — not proprietary tooling this repo would need to
  build from scratch.

### Software worth naming (per the task's request)

ChemOS — Roch et al., *Science Robotics* (2018), 152 citations, and "ChemOS: An orchestration
software to democratize autonomous discovery," *PLoS ONE* (2020), 140 citations; ChemOS 2.0 — Sim
et al., *Matter* (2024), 87 citations, demonstrated on an organic-laser-molecule discovery case
study. [reported, Consensus abstracts] BoTorch — Balandat et al. (arXiv, 2019), 102 citations,
explicitly framed around "sample-efficient global optimization," with the paper's own experiments
"demonstrat[ing] the improved sample efficiency of BoTorch relative to other popular libraries" —
i.e., the tool's own selling point in its founding paper is sample efficiency (doing more with
fewer experiments), which is the opposite emphasis from a throughput-as-product thesis. These are
all real, maintained, adopted orchestration/optimization layers — evidence against building a
proprietary optimization stack from scratch, and mild evidence that the actively-developed tooling
ecosystem is oriented around minimizing experiment count, not maximizing it.

### What's specific about the domains where throughput genuinely wins

Reading across directed evolution, antibody engineering, and process-chemistry HTE together, three
conditions recur and look like the actual criteria (not "which field," but "which shape of
problem"):

1. **The screen is (close to) the ground truth, not a weak proxy for it.** Survival, binding,
   catalytic turnover measured directly — not an in vitro correlate of an in vivo/clinical outcome
   three inference-steps removed. This is precisely the high-predictive-validity condition from §1;
   these domains satisfy it structurally, HTS-for-drug-discovery mostly did not.
2. **The space is large, combinatorial, and not yet well modeled**, so there is no shortcut around
   sampling it — consistent with §2's finding that throughput matters most in the
   pre-good-model-exists phase of a domain.
3. **Per-experiment cost is very low relative to a hit's value** — a microtiter well or a phage
   clone costs fractions of a cent; a hit enzyme or antibody can be worth millions. This ratio is
   nowhere near true for most physical-science experiments this repo is considering (an
   electrochemistry cell run, an HPLC method development run), which cost real dollars each and
   whose "hit value" is far less asymmetric.

**Electrochemistry specifically does not cleanly satisfy any of the three as generally as directed
evolution does.** Where an electrochemical measurement *is* close to ground truth and cheap per run
(e.g., single-variable cyclic voltammetry sweeps, the O'Sullivan case above), BO converges fast on
few dozen runs — a §2-style result, not a throughput story. Where the real target is a poorly
modeled, multi-variable, expensive property like long-term stability or degradation, current
practice (the battery-electrolyte papers above) still runs the large search computationally and
saves physical experiments for a small confirmatory set — the opposite of "sell an agent 10,000
physical runs."

---

## 6. Domain × is-throughput-binding × evidence × confidence

| Domain | Throughput binding? | Evidence | Confidence |
|---|---|---|---|
| Drug-discovery HTS / hit-finding (target-based screening) | **No** — predictive validity dominates | Scannell & Bosley 2016 (PLoS ONE); Scannell et al. 2012 Eroom's Law (Nat Rev Drug Discov); Kubinyi 2003 | High (theory); Medium (historical causal attribution — authors themselves call it a hypothesis) |
| Narrow reaction/process parameter optimization (known objective, ≤~10 variables) | **No** — converges in ~10–30 experiments | Torres et al. 2022 (JACS): 15–24 of 1728 configs; Hanaoka 2021 (iScience): ~10 experiments avg, >1000x vs. random; Angello et al. 2022 (Science) | High |
| Open-ended materials/compositional discovery (large, uncharacterized space, multi-objective) | **Yes, substantially** | A-Lab, Szymanski et al. 2023 (Nature): 41/58 over 17 days; Fei et al. 2026 (arXiv): 352 samples, hit rate 1.33%→5.33% | Medium-High |
| Directed evolution / enzyme engineering | **Yes, strongly** | Markel et al. 2019 (Chem Soc Rev): explicit "bottleneck" language, >10¹² libraries; Li et al. 2023 (Biotechnol Adv): >10⁹/experiment; Chen et al. 2024: 48.3%, 1.7x gains | High |
| Antibody affinity maturation (display technologies) | **Yes, but smart selection beats naive throughput on the same budget** | Hu et al. 2015 (PLoS ONE): 4×10⁶ sequences, 158x affinity gain; Saka et al. 2021 (Sci Rep): ML-guided beat frequency-based baseline, 1800x gain | High |
| Process-chemistry HTE (route/condition optimization for a known target) | **Partially** — real industrial value, but a narrower "optimize the known" job, not discovery | Alhambra et al. 2019 (OPRD); Stevens et al. 2022 (OPRD, branebrutinib); Ahlbrecht et al. 2026 (ACS Cent Sci, 66k-reaction archive) | High |
| AI-agent experiment *design* quality specifically | **Throughput is moot if this is the bottleneck** — current systems solve a minority of realistic tasks and degrade further under realism | LAB-Bench/LABBench2 (-26 to -46 pts under realism); ScienceAgentBench (32.4%); MLE-bench (16.9%→ up to 47.7%); CORE-Bench (21% hardest tier); RExBench (33-44%); IdeaBench ("struggle with feasible"); Beel et al. 2025 AI Scientist audit (42% experiment failure) | High |
| Solid-state battery electrolyte / inorganic-materials screening | **No** — computation is the scaled resource; physical step stays small | Chen et al. 2024 (JACS): 32M candidates → 18 physically tested; H. Zhang et al. 2026 (J Energy Storage): 2,025 candidates → 2 physically tested | Medium-High |
| Perovskite solar-cell composition/stability screening | **Partially yes** — genuine HTE automation gains in a multi-variable, poorly-modeled property | Miftahullatif et al. 2025 (ACS Energy Lett): 81 devices/batch, >100x throughput; Zhang et al. 2025 (InfoMat) review | Medium |
| Single/few-variable electrochemical characterization (e.g., CV sweeps, known figure of merit) | **No** — BO converges fast, same shape as narrow chemistry optimization above | O'Sullivan 2024 (ECS Meeting Abstracts, Ax/BoTorch on Rh electrode) | Low-Medium (preliminary conference abstract) |
| Protein fitness prediction / protein language models | **No** — scaling can invert | Hou et al. 2026 (Nat Comput Sci): performance *declines* beyond a certain model size; Serrano et al. 2024 (arXiv): 35M model matches 100B model | Medium |
| Scientific ML generally (data-scaling behavior) | **Mixed** — scaling exists but weak, and the large datasets are mostly computational not physical | Frey et al. 2023 (Nat Mach Intell): exponents 0.17–0.26; Matbench (Dunn et al. 2020): threshold ~10⁴ points; OC20/OC22: computational, not physical | Medium |

---

## 7. What this means for the plan

**This is a blunt section by design, per the research brief. It is a reading of the evidence
above, not new data.**

### The electrochemistry lean is not well supported by a volume argument — but might survive on a different argument

RESEARCH-PLAN.md's W4 prior for electrochemistry cites "real dollar value per run, natively
machine-readable output, days not weeks, cheap failures, and a genuine access story" — notably,
**not** "agents will want to run thousands of electrochemistry experiments." That framing turns out
to be the right instinct and this research sharpens why: nothing found here supports
electrochemistry-in-general as a volume-hungry domain. Split it in two:

- **Where an electrochemical measurement is a fast, cheap, high-validity read of a well-defined
  quantity (a CV sweep, a known figure of merit, a handful of process variables)** — the one direct
  case found (O'Sullivan 2024, Ax/BoTorch on a rhodium electrode) looks exactly like §2's
  narrow-optimization regime: a Gaussian-process-guided search that converges fast. This is real,
  valuable, and buildable — but it is a **tens-of-experiments-per-campaign** business, not a
  thousands-of-experiments one. If the whole value proposition depends on the customer wanting
  10,000 runs, this slice of electrochemistry will not deliver that customer.
- **Where the real target is a hard, multi-variable, poorly-modeled property (stability,
  degradation, discovering a new formulation)** — the closest analogues found (solid-state
  electrolyte screening, §5) show current best practice running the combinatorial search
  *computationally* and reserving physical experiments for a small confirmatory tail (18 of 32
  million; 2 of 2,025). If this generalizes, the paying need in this slice is not "run my 10,000
  physical experiments," it's "run my carefully-selected handful of physical experiments with
  enough rigor that I can trust the confirmation" — which is a validity/trust product, not a
  volume product.

Neither slice is a volume business. Both slices are compatible with a **fast, trustworthy, cheap
iteration** business — which is a real product, just a smaller and differently-shaped one than
"verification-as-a-service" evokes if that phrase is read as "we sell throughput."

### Claim 1 needs to be decoupled from "more experiments is better science" — it is currently conflating two different claims

CONCEPT.md's Claim 1 says an AI agent "genuinely wants volume, speed, and programmatic access."
This research cannot speak to whether agents *want* volume (that's K1/W1/W2's empirical question
about actual demand, not this report's question). What it can speak to is whether volume, if
wanted and delivered, would produce better science — and the answer across five independent
literatures is: **only in a specific, identifiable regime, and CONCEPT.md's own framing example
("an AI that could propose ten thousand good experiments a day") smuggles in the hard part.** The
word doing all the work is "good." An agent whose design/selection process has the measured quality
shown in §3 (a minority of realistic tasks solved; a flagship system with a 42% experiment failure
rate and self-contradicting result interpretation) is not proposing ten thousand *good* experiments
a day — it is proposing ten thousand experiments of unknown, probably mediocre, average quality,
and this report's §1 and §2 both show that running more of those does not compensate, and can
actively harm the caller by returning a large, confident, wrong answer (this is exactly CONCEPT.md
§6's own "industrializes false positives" concern, arrived at independently via Scannell & Bosley's
reproducibility-crisis mechanism). **Recommend restating Claim 1** along these lines: *an AI agent
is a new kind of customer that wants fast, cheap, programmatic access to physical measurement — not
because it wants to run more experiments than a human would choose to, but because it wants to run
its (currently limited) sequence of well-chosen experiments without human-paced scheduling
overhead in the loop.* That is a real, still-differentiated claim — but it is much closer to
CONCEPT.md's own Claim 3 (latency, mostly overhead) than to a volume claim, and it means the
business's growth lever is cycle-time-per-experiment and trust-per-measurement, not
experiments-serviced-per-month.

### Claim 3 comes out comparatively stronger, but was not directly tested here and still needs its own check

Because Claim 1 weakens, Claim 3 — "latency is the product, and most of it is overhead" — becomes
more load-bearing by elimination, not because this research tested it directly. Nothing gathered
here measures what fraction of a real experimental loop is queue/scheduling overhead versus physics
floor; that is squarely RESEARCH-PLAN.md's professor-meeting question and W1/W2's job. What this
report adds is a reason to prioritize that check even more highly: if Claim 1 (volume) turns out to
be doing less work than the current document implies, the entire commercial case increasingly rests
on Claim 3 alone, and Claim 3 has not yet been stress-tested with primary evidence anywhere in this
repo's research corpus as of this writing.

### Direct read on K1 and risk #4

- **K1 ("does the demand exist yet?")** — this report does not resolve K1, but it changes what a
  "yes" would mean. Even if W1/W2 find agents that want to submit thousands of runs, that finding
  would confirm demand for volume without confirming that volume is scientifically the right thing
  to be selling. A company could satisfy real, measured K1-demand and still be helping customers do
  worse science faster — which is a business risk (unhappy customers, bad outcomes attributed to
  the platform) distinct from the demand risk K1 was designed to catch. **Recommend adding a
  sub-question to K1's follow-up: when agents ask for volume, are they asking for it because they
  have a validated, high-throughput-appropriate search problem (§5's three conditions), or because
  "run more" is the default instinct in the absence of a better one?** The second case is a
  liability dressed as demand.
- **Risk #4 ("latency may not be worth what you think... if the honest answer to 'what if you had
  100x runs' is 'nothing changes'")** — this report is substantial indirect evidence that risk #4
  is not a hypothetical edge case but the modal outcome for a large share of realistic experimental
  problems (§2's narrow-optimization regime, which converges in tens of runs regardless of how many
  more are offered). It should be promoted from "risk to flag" to "expected result to plan around,"
  specifically for any domain or customer whose problem is closer to "tune a known system" than
  "search an uncharacterized one."

### The honest bottom line for the plan

The thesis survives, but only in a form narrower than currently written: **throughput-as-product is
a real business in a specific, checkable regime (open-ended, poorly-modeled, high-validity-screen,
low-per-unit-cost search) that is not obviously where most of electrochemistry sits, and is much
more clearly where directed evolution / protein and antibody engineering sit — domains this team
has no stated access to or expertise in.** Latency-and-trust-as-product survives more of this
critique intact, is closer to what the domain evidence in §5 and §6 actually rewards, and is
already closer to where RESEARCH-PLAN.md's own W6 (reproducibility) and this repo's founder
background (distributed systems, not wet-lab science) point. **The recommended edit is not "abandon
electrochemistry," it's "stop selling volume and start selling fast, trustworthy iteration on a
small number of well-chosen runs" — and to treat any customer who specifically wants raw volume
without a §5-shaped justification as a yellow flag worth investigating, not a confirmation of
product-market fit.**

---

## Coverage and gaps

**What this pass did:** all five requested directions were researched using PubMed/PMC (full text
obtained for the single most important source, Scannell & Bosley 2016) and Consensus (abstract-level
evidence, ~20 searches, each returning 3 results due to the free-tier cap noted by the tool). Zero
WebSearch/WebFetch calls were used — the bio-literature MCP tools had sufficient coverage of this
question, including its computer-science/ML-benchmark parts, that the reserved web budget was not
needed. That is itself worth noting as a minor process finding.

**What's weakly sourced and should not be over-trusted:**

- **Scannell et al. 2012 (Eroom's Law)** — only the abstract was obtained; the paywalled full text
  (detailing the four named causes) was not fetched. The headline 80-fold/9-year figure and the
  four cause-names are reliable (from the abstract directly), but the detailed argument under each
  cause is not independently verified in this pass.
- **Paul et al. 2010 and Kola & Landis 2004** — cited for context only; specific numbers sometimes
  attributed to these papers elsewhere (e.g., cost-per-approved-drug, clinical attrition
  percentages) were deliberately **not** stated here because they were not confirmed directly from
  text obtained in this pass. If a specific attrition/cost figure is needed for the main thesis
  documents, fetch the full text before citing a number.
- **Several Consensus-sourced items are conference abstracts or very recent/low-citation preprints**
  and are flagged inline as such: Sahinidis 2026 (FOPAM talk, 0 citations, the "BO solves only 9%"
  claim), O'Sullivan 2024 (ECS Meeting Abstract, 1 citation, electrochemistry BO case). Both are
  used because they are directly on-point and no stronger alternative was found in this pass, but
  both should be treated as preliminary, not settled, findings if this section is relied on for a
  major decision.
- **Every Consensus result in this report is abstract-level** (title, authors, year, venue, citation
  count, abstract text) unless explicitly marked as full-text (only Scannell & Bosley 2016). Numbers
  quoted from abstracts are the authors' own summary claims, not independently re-derived from
  methods/results sections. Where a specific number appears in an abstract, it is reported as such;
  where I could not find a specific number, none is invented.
- **The AI Scientist / Beel et al. 2025 critique** is reported from its Consensus abstract, which is
  unusually detailed (it reads like a structured results summary) — treated here as a substantive
  source, but the full paper was not independently fetched to confirm methodology (e.g., how the
  "12 proposed experiments" were selected, whether this was one run or aggregated across runs).

**What was not reached / would strengthen this report if added:**

- **Dragonfly** (CMU BO package) specifically was not found/covered — Ax, BoTorch, and ChemOS were
  covered as named platforms; Dragonfly's own case studies were not retrieved separately. Given
  BoTorch/Ax/ChemOS already triangulate the same "sample efficiency is the design goal" point, this
  is a low-priority gap.
- **No direct primary-source read of Kola & Landis 2004** for the specific clinical-attrition
  percentage widely attributed to it elsewhere — flagged above, not fixed in this pass.
- **No search specifically for negative/failed self-driving-lab case studies** (campaigns that
  needed far more experiments than expected, or where active learning underperformed random
  search) beyond the Sahinidis 2026 benchmark critique. A dedicated search for "self-driving lab
  failure" or "Bayesian optimization underperforms" case studies would sharpen §2 and §5 further and
  was not done here due to time/budget allocation across all five directions.
- **This report does not test RESEARCH-PLAN.md's Claim 3 or K1/W1/W2 directly** — it was scoped
  specifically to the volume/throughput assumption (K1's underlying premise, risk #4), not to
  demand-existence (K1 itself) or overhead-vs-physics-floor (Claim 3). Section 7 says this
  explicitly; flagging again here so this report is not mistaken for having covered those questions.
- **No cost modeling** — this report does not translate "10-30 experiments to converge" or "18
  physical validations from 32M computational candidates" into what that means for unit economics
  of a verification-as-a-service business (e.g., whether a 10-30-experiment-per-campaign business
  can support the fixed costs of owned lab infrastructure described in RESEARCH-PLAN.md W5). That
  synthesis is left for whoever integrates this report with W5's cost-floor findings.
- **Consensus's free-tier cap of 3 results per search** means each query here saw only the top 3
  matches by its ranking algorithm; a paid account or a broader tool might surface additional
  relevant papers (particularly more failure-mode / negative-result papers, which tend to be
  under-represented in citation-ranked search generally, a known bias worth naming explicitly since
  it likely affects this report's balance toward published/successful campaigns over failed ones).

---

## Sources

Full text obtained directly (PubMed/PMC); all others are Consensus abstract-level results
(title/authors/year/venue/citation-count/abstract), linked via their consensus.app detail page
where no DOI was independently obtained in this pass — see Coverage and gaps for what that implies
about confidence.

**§1 — HTS historical precedent**
- Scannell, J.W. & Bosley, J. (2016). "When Quality Beats Quantity: Decision Theory, Drug
  Discovery, and the Reproducibility Crisis." *PLoS ONE* 11(2): e0147215. DOI:
  [10.1371/journal.pone.0147215](https://doi.org/10.1371/journal.pone.0147215). PMID 26863229,
  PMC4749240. [full text obtained]
- Scannell, J.W., Blanckley, A., Boldon, H., Warrington, B. (2012). "Diagnosing the decline in
  pharmaceutical R&D efficiency." *Nature Reviews Drug Discovery* 11(3):191–200. DOI:
  [10.1038/nrd3681](https://doi.org/10.1038/nrd3681). PMID 22378269. [abstract only]
- Macarron, R. et al. (2011). "Impact of high-throughput screening in biomedical research." *Nature
  Reviews Drug Discovery*. [Consensus](https://consensus.app/papers/details/1d977e31b78250ae94a24f5c24896df3/?utm_source=claude_code)
- Kubinyi, H. (2003). "Drug research: myths, hype and reality." *Nature Reviews Drug Discovery*.
  [Consensus](https://consensus.app/papers/details/2b2cc9e576795210a3662e326be17385/?utm_source=claude_code)
- Paul, S.M. et al. (2010). "How to improve R&D productivity: the pharmaceutical industry's grand
  challenge." *Nat Rev Drug Discov* 9(3):203–214. DOI:
  [10.1038/nrd3078](https://doi.org/10.1038/nrd3078). PMID 20168317. [abstract only]
- Kola, I. & Landis, J. (2004). "Can the pharmaceutical industry reduce attrition rates?" *Nat Rev
  Drug Discov* 3(8):711–715. DOI: [10.1038/nrd1470](https://doi.org/10.1038/nrd1470). PMID
  15286737. [PubMed record had no abstract text; citation unverified for specific numbers]

**§2 — Sample efficiency of active learning / BO**
- Torres, J.A.G. et al. (2022). "A Multi-Objective Active Learning Platform and Web App for
  Reaction Optimization." *J. Am. Chem. Soc.*
  [Consensus](https://consensus.app/papers/details/6282f6aa2e8f5fd28f3bb3b0987faaca/?utm_source=claude_code)
- Hanaoka, K. (2021). "Bayesian optimization for goal-oriented multi-objective inverse material
  design." *iScience*.
  [Consensus](https://consensus.app/papers/details/d425a8b555fc547ba1e9ef9a7554d027/?utm_source=claude_code)
- Angello, N.H. et al. (2022). "Closed-loop optimization of general reaction conditions for
  heteroaryl Suzuki-Miyaura coupling." *Science*.
  [Consensus](https://consensus.app/papers/details/5693fc65a6205d6c87d036a16fd30124/?utm_source=claude_code)
- MacLeod, B. et al. (2019). "Self-driving laboratory for accelerated discovery of thin-film
  materials." *Science Advances*.
  [Consensus](https://consensus.app/papers/details/fe02c171bde35cb0b8db64fd9704ccba/?utm_source=claude_code)
- Fei, Y. et al. (2026). "Agentic LLM Reasoning in a Self-Driving Laboratory for Air-Sensitive
  Lithium Halide Spinel Conductors." arXiv.
  [Consensus](https://consensus.app/papers/details/46ba8afa7e6c56608fba7c172ce4156f/?utm_source=claude_code)
- Szymanski, N. et al. (2023). "An autonomous laboratory for the accelerated synthesis of inorganic
  materials." *Nature*.
  [Consensus](https://consensus.app/papers/details/4d76f10e626151fd84ee62dc3fd2076c/?utm_source=claude_code)
- Sahinidis, N. (2026). "Data-driven optimization: efficient adaptive learning for self-driving
  laboratories." FOPAM 2026 conference talk/abstract. [Preliminary/low-confidence source — 0
  citations at time of search]
  [Consensus](https://consensus.app/papers/details/91952261ad7857b79c80543c8503ed86/?utm_source=claude_code)

**§3 — AI-scientist benchmarks**
- Laurent, J.M. et al. (2024). "LAB-Bench: Measuring Capabilities of Language Models for Biology
  Research." arXiv. [Consensus](https://consensus.app/papers/details/3c231cc9373d5c5089d0171ec6c68475/?utm_source=claude_code)
- Laurent, J.M. et al. (2026). "LABBench2: An Improved Benchmark for AI Systems Performing Biology
  Research." arXiv. [Consensus](https://consensus.app/papers/details/15a8f8c2cb655666aa72e948f57db966/?utm_source=claude_code)
- Miller, H.E. et al. (2025). "BioML-bench: Evaluation of AI Agents for End-to-End Biomedical ML."
  bioRxiv. [Consensus](https://consensus.app/papers/details/bb31c3341412569bbea77769eead85f2/?utm_source=claude_code)
- Chan, J.S. et al. (2024). "MLE-bench: Evaluating Machine Learning Agents on Machine Learning
  Engineering." arXiv (OpenAI). [Consensus](https://consensus.app/papers/details/b943fa4a184f5783811d029733643024/?utm_source=claude_code)
- Toledo, E. et al. (2025). "AI Research Agents for Machine Learning: Search, Exploration, and
  Generalization in MLE-bench." arXiv. [Consensus](https://consensus.app/papers/details/644b313940015e5e8aff79031e76c223/?utm_source=claude_code)
- Chen, Z. et al. (2024). "ScienceAgentBench: Toward Rigorous Assessment of Language Agents for
  Data-Driven Scientific Discovery." arXiv. [Consensus](https://consensus.app/papers/details/d1646930bfbe5d7d9d384cb83ca31808/?utm_source=claude_code)
- Siegel, Z.S. et al. (2024). "CORE-Bench: Fostering the Credibility of Published Research Through
  a Computational Reproducibility Agent Benchmark." arXiv. [Consensus](https://consensus.app/papers/details/2afec860ece950538c91c7b0d7c447ba/?utm_source=claude_code)
- Nadgir, N. et al. (2026). "Life After Benchmark Saturation: A Case Study of CORE-Bench." arXiv.
  [Consensus](https://consensus.app/papers/details/b6b0273c22a952268c1357505f20b458/?utm_source=claude_code)
- Wijk, H. et al. (2024). "RE-Bench: Evaluating frontier AI R&D capabilities of language model
  agents against human experts." arXiv (METR).
  [Consensus](https://consensus.app/papers/details/883a23ffe01d5709a123a50023c46d8f/?utm_source=claude_code)
- Edwards, N. et al. (2025). "RExBench: Can coding agents autonomously implement AI research
  extensions?" arXiv. [Consensus](https://consensus.app/papers/details/e6f1c5569f9157069399578e05e9bfa1/?utm_source=claude_code)
- Guo, S. et al. (2025). "IdeaBench: Benchmarking Large Language Models for Research Idea
  Generation." Proc. 31st ACM SIGKDD (KDD).
  [Consensus](https://consensus.app/papers/details/593b3bcacccd5cd89fc1d88b8b6b67fb/?utm_source=claude_code)
- Ruan, K. et al. (2026). "Evaluating LLMs' divergent thinking capabilities for scientific idea
  generation with minimal context." *Nature Communications*.
  [Consensus](https://consensus.app/papers/details/8832144bac255faaa830e44c40cb4aa6/?utm_source=claude_code)
- Lu, C. et al. (2024). "The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery."
  arXiv. [Consensus](https://consensus.app/papers/details/9d03c5c56bd454338ff4f876066a6d8a/?utm_source=claude_code);
  published version (2026) "Towards end-to-end automation of AI research," *Nature*.
  [Consensus](https://consensus.app/papers/details/9f1753d006d85b0fa97d161df8bc951a/?utm_source=claude_code)
- Beel, J. et al. (2025). "Evaluating Sakana's AI Scientist: Bold Claims, Mixed Results, and a
  Promising Future?" *ACM SIGIR Forum*.
  [Consensus](https://consensus.app/papers/details/9ae1d1c49e205c71b1e20a7fc4942e34/?utm_source=claude_code)

**§4 — Scaling laws for experimental/scientific data**
- Dunn, A. et al. (2020). "Benchmarking materials property prediction methods: the Matbench test
  set and Automatminer reference algorithm." *npj Computational Materials*.
  [Consensus](https://consensus.app/papers/details/ee30e934635b561b90e17a68fca3ce66/?utm_source=claude_code)
- Chanussot, L. et al. (2020). "The Open Catalyst 2020 (OC20) Dataset and Community Challenges."
  arXiv. [Consensus](https://consensus.app/papers/details/93b0937c4f2950bcaa0eae37aa9db8fd/?utm_source=claude_code)
- Tran, R. et al. (2022). "The Open Catalyst 2022 (OC22) Dataset and Challenges for Oxide
  Electrocatalysts." *ACS Catalysis*.
  [Consensus](https://consensus.app/papers/details/27ced245b5295c329a7e2c8e7f0df14c/?utm_source=claude_code)
- Frey, N.C. et al. (2023). "Neural scaling of deep chemical models." *Nature Machine
  Intelligence*. [Consensus](https://consensus.app/papers/details/1655543cf52f539eada7055f8deeb770/?utm_source=claude_code)
- Chen, J. et al. (2025). "Data Scaling and Generalization Insights for Medicinal Chemistry Deep
  Learning Models." *J. Chem. Inf. Model.*
  [Consensus](https://consensus.app/papers/details/1929d8f3421f5d8e8d5b3eaa8515a14c/?utm_source=claude_code)
- Lee, S. et al. (2025). "Are neural scaling laws leading quantum chemistry astray?" arXiv.
  [Consensus](https://consensus.app/papers/details/c57fb20412cc5978a3de397b99fcee72/?utm_source=claude_code)
- Cheng, X. et al. (2024). "Training Compute-Optimal Protein Language Models." bioRxiv.
  [Consensus](https://consensus.app/papers/details/8cd50ea18f2057d7b71622b9dde73e16/?utm_source=claude_code)
- Serrano, Y. et al. (2024). "Are Protein Language Models Compute Optimal?" arXiv.
  [Consensus](https://consensus.app/papers/details/7492585b89ab59df97f26faf8abd27d6/?utm_source=claude_code)
- Hou, C. et al. (2026). "Understanding language model scaling for protein fitness prediction."
  *Nature Computational Science*.
  [Consensus](https://consensus.app/papers/details/0558128dedf55a04a33b4765f1cc0caa/?utm_source=claude_code)
- Gangwal, A. et al. (2024). "Current strategies to address data scarcity in artificial
  intelligence-based drug discovery: A comprehensive review." *Computers in Biology and Medicine*.
  [Consensus](https://consensus.app/papers/details/6115c4c117a759d09448973ca4fefedd/?utm_source=claude_code)
- Pallikkavaliyaveetil, N. et al. (2025). "Small Data, Big Challenges: Machine- and Deep-Learning
  Strategies for Data-limited Drug Discovery." *Advanced Drug Delivery Reviews*.
  [Consensus](https://consensus.app/papers/details/80375034e27a5f17ac895c26737321e2/?utm_source=claude_code)
- Cai, C. et al. (2020). "Transfer Learning for Drug Discovery." *J. Med. Chem.*
  [Consensus](https://consensus.app/papers/details/3b2305f731385ea284124a000a818786/?utm_source=claude_code)

**§5 — The steelman**
- Markel, U. et al. (2019). "Advances in ultrahigh-throughput screening for directed enzyme
  evolution." *Chem. Soc. Rev.*
  [Consensus](https://consensus.app/papers/details/2a323cd50cd2551c95d0367c8811dc08/?utm_source=claude_code)
- Li, Z. et al. (2023). "Growth-coupled high throughput selection for directed enzyme evolution."
  *Biotechnol. Adv.* [Consensus](https://consensus.app/papers/details/98da3d23ab1e5ad8be57631a2ce0ccbd/?utm_source=claude_code)
- Chen, S. et al. (2024). "Ultrahigh-throughput screening-assisted in vivo directed evolution for
  enzyme engineering." *Biotechnol. Biofuels Bioprod.*
  [Consensus](https://consensus.app/papers/details/9423d2636bf8574495e5c65e11917705/?utm_source=claude_code)
- Kennedy, P. et al. (2018). "Monoclonal antibodies: technologies for early discovery and
  engineering." *Crit. Rev. Biotechnol.*
  [Consensus](https://consensus.app/papers/details/511e782ccc4e5e3d8bcc5b8f9a044b6d/?utm_source=claude_code)
- Hu, D. et al. (2015). "Effective Optimization of Antibody Affinity by Phage Display Integrated
  with High-Throughput DNA Synthesis and Sequencing Technologies." *PLoS ONE*.
  [Consensus](https://consensus.app/papers/details/abaf74808fda5bf789c21f6ee2d60827/?utm_source=claude_code)
- Saka, K. et al. (2021). "Antibody design using LSTM based deep generative model from phage
  display library for affinity maturation." *Sci. Rep.*
  [Consensus](https://consensus.app/papers/details/37378ae0350f59eab54562e48c95154d/?utm_source=claude_code)
- Alhambra, C. et al. (2019). "The Evolution of High-Throughput Experimentation in Pharmaceutical
  Development and Perspectives on the Future." *Org. Process Res. Dev.*
  [Consensus](https://consensus.app/papers/details/54b64e84915a54d186064e20f9008fb4/?utm_source=claude_code)
- Shevlin, M. (2017). "Practical High-Throughput Experimentation for Chemists." *ACS Med. Chem.
  Lett.* [Consensus](https://consensus.app/papers/details/8e32f51c7fe75916a8e31b32df0d857d/?utm_source=claude_code)
- Ahlbrecht, J. et al. (2026). "Which Reaction Conditions Work on Drug-Like Molecules? Lessons from
  66,000 High-Throughput Experiments." *ACS Central Science*.
  [Consensus](https://consensus.app/papers/details/993ec17d2ef457b2a8acba2ef34fa0fc/?utm_source=claude_code)
- King-Smith, E. et al. (2024). "Probing the chemical 'reactome' with high-throughput
  experimentation data." *Nat. Chem.*
  [Consensus](https://consensus.app/papers/details/0b96440f64da510c80bb3d5ce9439483/?utm_source=claude_code)
- Stevens, J.M. et al. (2022). "Leveraging High-Throughput Experimentation to Drive Pharmaceutical
  Route Invention: A Four-Step Commercial Synthesis of Branebrutinib (BMS-986195)." *Org. Process
  Res. Dev.* [Consensus](https://consensus.app/papers/details/79365713efae5cb489eccfcf74ab6d9a/?utm_source=claude_code)
- Miftahullatif, E.B. et al. (2025). "Machine-Learning-Driven in-Device Optimization of All-Printed
  Perovskite Solar Cells." *ACS Energy Letters*.
  [Consensus](https://consensus.app/papers/details/edac7e46a4b458b8ae87e6902080752a/?utm_source=claude_code)
- Zhang, J. et al. (2025). "Advancing perovskite photovoltaic technology through machine
  learning-driven automation." *InfoMat*.
  [Consensus](https://consensus.app/papers/details/92863af456ce563798d617c17a4f9bdd/?utm_source=claude_code)
- Chen, C. et al. (2024). "Accelerating Computational Materials Discovery with Machine Learning and
  Cloud High-Performance Computing: from Large-Scale Screening to Experimental Validation." *J. Am.
  Chem. Soc.* [Consensus](https://consensus.app/papers/details/a2ef3d72221350ee89419e7970140783/?utm_source=claude_code)
- Zhang, H. et al. (2026). "High-throughput screening of efficient ionic liquid additives for
  aqueous zinc-ion batteries assisted by machine learning." *J. Energy Storage*.
  [Consensus](https://consensus.app/papers/details/aeabffa568ef59be92affe44cfc3f582/?utm_source=claude_code)
- O'Sullivan, E. (2024). "Bayesian Optimization Strategies for Electrochemical Technology
  Development." *ECS Meeting Abstracts*. [Preliminary/low-confidence source]
  [Consensus](https://consensus.app/papers/details/6bf5ccd0679f57fe887fb8e1de7b8c90/?utm_source=claude_code)
- Roch, L. et al. (2018). "ChemOS: Orchestrating autonomous experimentation." *Science Robotics*.
  [Consensus](https://consensus.app/papers/details/b87cec4893875b8f833bdc1def134a01/?utm_source=claude_code);
  (2020) "ChemOS: An orchestration software to democratize autonomous discovery." *PLoS ONE*.
  [Consensus](https://consensus.app/papers/details/34add158786d5dfebdc046636fc2d6a3/?utm_source=claude_code)
- Sim, M. et al. (2024). "ChemOS 2.0: An orchestration architecture for chemical self-driving
  laboratories." *Matter*. [Consensus](https://consensus.app/papers/details/b83d16b0e7745729a9ea6886291ff1c5/?utm_source=claude_code)
- Balandat, M. et al. (2019). "BoTorch: Programmable Bayesian Optimization in PyTorch." arXiv.
  [Consensus](https://consensus.app/papers/details/9fdc75ae530f5398a7aa96984505ebfa/?utm_source=claude_code)

**Tools used:** PubMed/PMC (full-text and metadata retrieval), Consensus (semantic literature
search, abstract-level, free-tier capped at 3 results/query — see Coverage and gaps for the bias
this may introduce). Zero WebSearch/WebFetch calls used.
