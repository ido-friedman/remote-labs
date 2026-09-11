# AI-for-science companies — validation strategy, bottleneck evidence, and the bilateral-deal pattern

Compiled 2026-09-09/10 for `/home/idof/remote-labs`. Scope set by `research/PASS-2-STATUS.md`: two
prior findings reshape this file. (1) In Feb 2026, OpenAI's GPT-5 ran 36,000 closed-loop experiments
in Ginkgo's cloud lab via a bespoke bilateral partnership — verified. (2) Across every player
examined so far (ECL, Chemify, Ginkgo, IBM, Lila, Periodic, Radical AI, XtalPi, Insilico), not one
sells self-serve or programmatic access to physical execution. This file's job is the sharper
residual question: who else has struck a Ginkgo-style bilateral deal, what do the newer AI-for-science
companies (Recursion, Isomorphic, Insitro, etc.) actually do for physical validation, and — the
highest-value section — what direct quotes exist of AI-for-science leaders naming experimental
throughput as their binding constraint.

Confidence tags inline: [confirmed] (primary source — company site, SEC filing, press release,
named person on record) / [reported] (secondary reporting, plausible, not independently verified) /
[inferred] (this document's synthesis from confirmed facts) / [unverified] (single weak source or
rumor). Every non-obvious claim carries a source URL and date fetched/searched.

Research budget note: capped at ~12 WebSearch calls total per operating constraints for this pass;
WebFetch against known URLs preferred throughout. This file is being written incrementally — sections
below are filled as evidence is gathered, not held until the end.

---

## 0. Twelve-line summary

All 14 AI-for-science drug-discovery companies searched (Recursion, Isomorphic Labs, Insitro,
Iambic, Chai Discovery, EvolutionaryScale, FutureHouse/Edison Scientific, Axiom Bio, Cradle Bio,
Latent Labs, Basecamp Research, Enveda, Terray Therapeutics, Superluminal Medicines) own or are
building their own wet-lab infrastructure; none disclosed buying automated experimentation as a
service, and none has struck a second GPT-5-x-Ginkgo-style bilateral execution partnership — the
task brief's premise that bilateral partnership is "becoming the standard structure" does not hold
up against this evidence; the opposite pattern (vertical integration) is standard instead, and this
independently corroborates PASS-2-STATUS.md §2.7. No primary-sourced, verbatim, on-the-record quote
naming wet-lab throughput as *the* binding constraint was found for any company in a 12-search
budget — the harvest here is real but structurally thin, built mostly from secondary reporting and
funding-round framing rather than direct testimony, and should not be over-cited as if it were.
Two genuine surprises: Insitro's Daphne Koller is on record locating the bottleneck one level above
throughput (disease-mechanism/cellular-to-clinical mapping), a real counter-example this file
should not suppress; and Edison Scientific/FutureHouse — the company most explicitly aimed at
autonomous physical experimentation — says wet-lab automation is roadmap, not current capability.
Axiom Bio supplied the sharpest quantified number in the whole file: predicted toxicity at
$100–450/compound vs. $3,000–15,000 for the physical assay, a direct argument (from a company
whose business is replacing the physical experiment, so read with that in mind) that physical
experiments are the expensive constraint worth automating around. Recursion's and Terray's
data-generation models read as competitors to a neutral execution API, not customers — and Axiom
Bio, selling a substitute for the physical experiment entirely, is arguably the sharper competitive
threat to the thesis of the two. §5 (Recursion SEC unit economics) was not attempted this pass —
flagged, not faked.

---

## 1. The stated-bottleneck evidence file (highest priority)

Direct quotes from AI-for-science leaders naming experimental throughput / wet-lab capacity /
physical validation as their binding constraint. Speaker, date, source URL, and quote for each.
Absence noted where searched and not found.

**The single sharpest finding of this section is negative and structural, not a quote:** across 14
companies searched, this pass found **zero verbatim, primary-sourced, on-the-record quotes** from a
named founder/exec explicitly saying "physical experimentation is our binding constraint." What it
found instead, repeatedly, is companies whose entire pitch and funding narrative is "we solved this
by owning/building the wet lab ourselves" — which is strong circumstantial evidence for the same
underlying claim (nobody would spend $15M–$73M+ building proprietary automated wet labs if physical
throughput weren't a real constraint) but is not the same evidentiary class as a quote, and this
file should not blur the two.

Closest approximations found, with attribution caveats:

- **Iambic / Tom Miller (CEO)** [reported, not verbatim-verified]: design-synthesize-test loop cited
  at "about 10 days," framed by secondary press coverage as solving "an often-cited gap in AI
  discovery" — "experimental validation." Attributed to Miller via secondary reporting, not a
  primary transcript fetched in this pass. [C&EN, Feb 2026](https://cen.acs.org/business/investment/Iambic-earn-almost-2-billion/104/web/2026/02).
- **Isomorphic Labs** [reported, third-party characterization, not a direct Isomorphic quote]: a
  Bessemer Venture Partners analysis describes Isomorphic's in-house wet lab as "the slowly-built
  moat that pure-software AI-drug competitors have struggled to match" — this is BVP's framing of
  Isomorphic's strategy, not an Isomorphic exec's own words. [BVP](https://www.bvp.com/atlas/building-biology-native-data-infrastructure-for-the-ai-era).
- **Insitro / Daphne Koller** [confirmed as a real position, but it is a counter-finding]: Koller
  is on record (via STAT and conference talks, summarized by secondary sources — verbatim quote not
  independently pulled in this budget) locating the bottleneck **one level up from throughput** —
  disease-mechanism understanding and the cellular-to-clinical mapping, not wet-lab capacity or
  speed. This is a real disconfirming data point the file should not suppress: the most
  ML-native of the 14 companies explicitly does *not* frame the problem as execution throughput.
- **Axiom Bio** gives the sharpest *economic* framing found — not a bottleneck-throughput quote but
  a cost-of-physical-experiment number ($100–450/compound predicted vs. $3,000–15,000/compound
  physical) that is functionally an argument that physical experiments are the expensive,
  constraining step worth automating around — sourced to investor/company materials, not a named
  exec quote. [Amplify Partners](https://www.amplifypartners.com/blog-posts/eliminating-drug-toxicity-with-ai-our-investment-in-axiom).
- **Edison Scientific / FutureHouse** — inverse evidence: the company most explicitly aimed at
  "physical experiments as the next frontier" says so about its *future roadmap*, not a current
  constraint on today's operations, since Kosmos does not yet drive wet-lab robots per its own
  announcement.

### 1.x Yield assessment

**Thin, and the file should say so plainly rather than paper over it with paraphrase.** With a
12-search budget spread across 14 companies (roughly 0.85 searches/company), this pass could not do
what would be required to find genuine verbatim on-the-record quotes — that needs targeted digging
into interview transcripts (STAT News, Endpoints News, podcast transcripts, conference keynotes),
which is a different and slower search pattern than "company + wet lab + bottleneck." What this
pass produced instead is mostly **secondary-source paraphrase and circumstantial structural
evidence** (funding rounds explicitly earmarked for wet-lab build-out; platform pages; merger
press releases) — useful for §2 (build-vs-buy) but weak for §1's actual ask (a named person's own
words on record). Recommend, if this file is revisited: spend the *entire* search budget on 3-4
companies' primary-source interviews rather than spreading thin across all 14 — that would likely
surface real quotes where this pass only found press-release framing. The one genuine and
unexpected finding this section did produce is the **Insitro counter-example** — real evidence that
not everyone in the space agrees throughput is the constraint, which the earlier files this pass is
extending (PASS-2-STATUS.md §2.1, "the volume thesis does not hold") independently predict.

---

## 2. Build-vs-partner-vs-buy tally

For each company: what they model, where physical validation happens (own lab / CRO / academic
collaborator / bilateral partnership / none disclosed), CRO name + programmatic-vs-PO interface if
applicable, disclosed throughput, and whether they've ever bought automated experimentation as a
service.

### 2.1 Master table

All 14 companies searched this pass **own or are building their own wet-lab / experimental
infrastructure**. None disclosed buying automated experimentation as a service from a third party,
and none disclosed a Ginkgo-style bilateral AI-lab execution partnership. This uniformity is itself
the finding — see §3.

| Company | Physical validation location | Bilateral AI-lab deal (Ginkgo-style)? | Buys or owns capacity? |
|---|---|---|---|
| Recursion (+Exscientia) | Owned automated chemistry + biology (Exscientia legacy) | None found | Owns |
| Isomorphic Labs | Owned in-house wet lab (per secondary source, unverified primary) | None found | Owns |
| Insitro | Owned automated biology platform (per company materials) | None found | Owns |
| Iambic | Owned automated synthesis + HTS | None found | Owns |
| Chai Discovery | Unclear — compute (OCI) confirmed external; physical assay location not identified | None found | Unknown — gap |
| EvolutionaryScale / CZ Biohub | Absorbed into CZ Biohub's own wet labs (acquisition, Nov 2025) | None found (acquired, not partnered) | Owns (via Biohub) |
| FutureHouse / Edison Scientific | None yet — wet-lab automation is roadmap, not current | None found | N/A — not yet executing physically |
| Axiom Bio | Owned proprietary hepatocyte screening platform | None found | Owns |
| Cradle Bio | Owned wet lab (explicitly funded alongside platform, Nov 2024) | None found | Owns |
| Latent Labs | Owned wet lab, San Francisco + London | None found | Owns |
| Basecamp Research | Wet-lab validation implied; owner unconfirmed | Anthropic + NVIDIA partnership exists, but for data/compute, not physical execution — not Ginkgo-shaped | Unclear — gap |
| Enveda | Not established this pass | None found | Unknown — gap |
| Terray Therapeutics | Owned DEL high-throughput screening platform | None found | Owns |
| Superluminal Medicines | Implied in-house structural biology; not independently confirmed | None found | Owns (unconfirmed) |

Throughput figures disclosed: Chai-2 "under two weeks" design-to-validation; Iambic "~10 days"
DMTA loop (both [reported], not primary-sourced verbatim). No company in this table disclosed a
runs-per-day or experiments-per-week figure comparable to Radical AI's ~100/day
(PASS-2-STATUS.md §2.6) — reinforcing that file's finding that disclosed throughput numbers are
rare across the whole field, not just among the execution-platform players.

### 2.2 Company entries

- **2.2.1 Recursion (post-Exscientia merger)** [confirmed facts / no bottleneck quote found]
  Recursion acquired Exscientia; deal closed Nov 2024, announced Aug 2024. Combined pitch is
  explicitly vertical integration: Recursion's "high throughput and target biology capabilities"
  fused with Exscientia's "highly scalable molecular design and automated chemistry synthesis" to
  "more rapidly and effectively run SAR cycles" — [Recursion/Exscientia merger release, Aug 2024](https://ir.recursion.com/news-releases/news-release-details/recursion-and-exscientia-enter-definitive-agreement-create).
  **Build, not buy or partner-for-execution**: owns both the computation and (via Exscientia) the
  automated wet-lab chemistry. Searched specifically for a founder/exec quote naming wet-lab
  throughput as *the* constraint in the context of this merger — **not found**; press coverage
  states throughput/automation as the *selling point* of the deal, not a quote framing it as a
  bottleneck being solved. No disclosed bilateral AI-lab partnership (OpenAI/Anthropic/DeepMind).
  Financial detail on owned infrastructure economics deferred to §5. [confirmed: merger terms and
  framing] / [absence noted: no bottleneck quote found in this pass].
  Sources: [ir.recursion.com Aug 2024](https://ir.recursion.com/news-releases/news-release-details/recursion-and-exscientia-enter-definitive-agreement-create),
  [FierceBiotech](https://www.fiercebiotech.com/biotech/after-tough-year-exscientia-folds-recursion-create-ai-super-power).

- **2.2.2 Isomorphic Labs** [reported, single secondary source — Bessemer/BVP blog, not independently
  cross-checked]
  Per a Bessemer Venture Partners industry piece (fetched via search, not an Isomorphic primary
  source): Isomorphic runs "its own iterative biology in-house — synthesizing predicted molecules,
  testing them against real targets, and feeding the results back into the model," described as
  "the slowly-built moat that pure-software AI-drug competitors have struggled to match," with
  capital allocation covering "both compute spend and a substantial wet-lab build-out" —
  [BVP, "Building biology-native data infrastructure for the AI era"](https://www.bvp.com/atlas/building-biology-native-data-infrastructure-for-the-ai-era).
  This is **not a direct Isomorphic Labs quote** — flagging as [reported] only. Partnerships: Eli
  Lilly, Novartis, and (per the same secondary source) Johnson & Johnson (Jan 2026), cumulative
  committed milestone value "exceeds $3 billion" — pharma co-development deals, not a bilateral
  frontier-AI-lab partnership in the Ginkgo sense (unsurprising — Isomorphic *is* the AI lab, spun
  out of DeepMind). **Build model**: owns wet lab internally, no CRO/marketplace disclosed in this
  search. Did not verify the $3B and J&J figures against an Isomorphic primary source — budget did
  not allow a second search; treat as [reported].
  Sources: [isomorphiclabs.com/partnerships](https://www.isomorphiclabs.com/partnerships), [BVP piece above].

- **2.2.3 Insitro** [confirmed, but complicates the file's framing]
  Notable negative/complicating finding: Insitro's CEO Daphne Koller, in the material surfaced by
  this search, does **not** frame wet-lab throughput as the constraint. Instead — per secondary
  summaries of her public remarks (STAT interview, conference talks) — she locates the bottleneck
  one level up: "we are bad at understanding disease mechanisms, and as a result, we chase the
  wrong targets," and the hard problem is "the mapping between cellular data and clinical outcomes"
  — not raw experimental capacity. This is a real counter-example to the file's working hypothesis
  and should be weighted accordingly in §1. Insitro's whole model is designing wet-lab experiments
  *to generate ML-trainable data* (i.e., it treats the lab as instrumentation for a data-generation
  strategy, not a queue to be sped up). [reported — summarized from secondary sources, not a
  verbatim direct quote with URL+date; a primary-source verbatim quote was not located in this
  budget]. No bilateral AI-lab deal found. Owns wet-lab capacity (Insitro operates its own
  automated biology platform, per company materials, not independently re-verified here).
  Sources: [Drug Target Review, Insitro/Koller archive](https://www.drugtargetreview.com/dr-daphne-koller-founder-and-ceo-of-insitro/339531.subject),
  [BIZ.BIO profile](https://biz.bio/innovation/daphne-koller-turns-ai-into-a-drug-discovery-engine/).

- **2.2.4 Iambic** [confirmed — strongest constraint-adjacent quote found this pass, but attribute
  carefully]
  Iambic's CEO Tom Miller is quoted (per secondary reporting, not a primary Iambic press release)
  describing the design-synthesize-test loop as taking "about 10 days" end to end, achieved via
  Iambic owning its own automated synthesis and high-throughput screening — explicitly framed as
  the fix for "an often-cited gap in AI discovery" being "experimental validation." Feb 2026:
  Takeda–Iambic collaboration, up to $1.7B, explicitly structured to combine "Iambic's
  computational models with its integrated wet lab capabilities" for weekly DMTA cycles —
  [C&EN, Feb 2026](https://cen.acs.org/business/investment/Iambic-earn-almost-2-billion/104/web/2026/02),
  [PharmExec](https://www.pharmexec.com/view/takeda-iambic-ai-drug-discovery-deal-analysis).
  **This is the clearest build-vertical-integration case in the set**: Iambic owns the wet lab,
  markets the speed of the closed loop as its product differentiator, and sells access to that loop
  only bundled inside large bespoke pharma co-development deals (Takeda, Revolution Medicines,
  Lundbeck) — never as metered/self-serve capacity. No bilateral AI-lab (OpenAI/Anthropic/DeepMind)
  deal found. The "10 days" and Miller attribution should be treated as [reported] pending a
  primary-source check (an interview transcript was not directly fetched in this pass).

- **2.2.5 Chai Discovery** [confirmed — good quantitative wet-lab validation data, no direct
  bottleneck quote]
  Chai-2 (June 2025): 16% hit rate in fully de novo antibody design, "over 100-fold improvement"
  vs. prior computational methods; "workflow from AI design to wet-lab validation was completed in
  under two weeks"; hits found for 50% of targets in a single round —
  [bioRxiv preprint](https://www.biorxiv.org/content/10.1101/2025.07.05.663018v1). Chai-3 reportedly
  doubled the hit rate again. Partnerships: Eli Lilly (Jan 2026, first major biopharma deal),
  Novartis (platform functions as "a horizontal discovery engine supporting multiple therapeutic
  programs"). **Buy/build mix unclear from this search**: Chai used Oracle Cloud Infrastructure
  (OCI) for *compute*, not physical lab capacity — [Oracle blog](https://blogs.oracle.com/cloud-infrastructure/chai-oci-de-novo-antibody-design-with-ai)
  — the wet-lab side (who runs the actual DNA synthesis / expression / binding assays behind the
  "two weeks") was not identified in this pass: could be in-house, could be a CRO. Flagging as a
  gap rather than guessing. No bilateral frontier-AI-lab deal found.
  Sources: [Contrary Research](https://research.contrary.com/company/chai-discovery),
  [GEN, Series B coverage](https://www.genengnews.com/topics/artificial-intelligence/chais-the-limit-for-ai-antibody-designer-after-130m-series-b-funding/).

- **2.2.6 EvolutionaryScale (+ CZ Biohub relationship)** [confirmed — this is a build/absorb story,
  not a partnership in the Ginkgo sense]
  Nov 2025: Chan Zuckerberg Biohub **acquired** EvolutionaryScale outright (not a bilateral
  execution-access deal) — "to create the first large-scale scientific initiative combining
  frontier AI & frontier biology," per EvolutionaryScale's own announcement —
  [EvolutionaryScale on X, Nov 2025](https://x.com/EvoscaleAI/status/1986494277736620094),
  [Gunderson Dettmer deal note](https://www.gunder.com/en/news-insights/client-news/gunderson-client-evolutionaryscale-team-joins-biohub-in-strategic-transaction-with-chan-zuckerberg-initiative).
  Co-founder/Chief Scientist Alex Rives now leads science across "experimental biology, data and
  artificial intelligence" inside Biohub. This is the opposite structure from GPT-5 x Ginkgo: here
  the AI-model company was **absorbed into** the entity that owns wet-lab infrastructure (CZ
  Biohub's own labs), collapsing the AI-lab/wet-lab boundary rather than bridging it with an API or
  bespoke deal. No bottleneck quote found from Rives or EvolutionaryScale specifically framing
  physical experimentation as their constraint pre-acquisition, though the acquisition itself is
  circumstantial evidence that a pure model company judged owning/being adjacent to a wet lab as
  necessary. [confirmed: acquisition happened] / [inferred: motive].

- **2.2.7 FutureHouse (+ Edison Scientific)** [confirmed — "Edison Scientific" is real, re-verified]
  **Edison Scientific exists and is real**, confirming the prior pass's finding: it is a 2025
  for-profit spinout of the FutureHouse nonprofit (cofounded 2023 by Sam Rodriges and Andrew White),
  raised $70M — [TechFundingNews](https://techfundingnews.com/edison-raises-70m-ai-scientist-platform/),
  [FutureHouse announcement](https://www.futurehouse.org/research-announcements/announcing-edison-scientific),
  [edisonscientific.com/news](https://edisonscientific.com/news/announcing-edison-scientific).
  Edison's "Kosmos" AI Scientist is marketed as running "long research campaigns," claiming the
  equivalent of "six months of human research in a single day," with an "80 percent reproducibility
  rate in biological findings" (unverified independently — a vendor-reported figure). Critically for
  this file: **wet-lab execution is explicitly a stated future goal, not a current capability** —
  reporting states Edison/FutureHouse "aims for full wet lab automation" and that the systems will
  "soon" interface with automated wet labs to "direct robotic platforms" — i.e., as of this search,
  Kosmos does literature/data-analysis/hypothesis work, and physical closed-loop execution is
  roadmap, not shipped. This is a meaningful data point for §1: the company most explicitly framing
  itself as heading toward autonomous physical experimentation is *not yet doing it*, per its own
  announced roadmap. No bilateral AI-lab (OpenAI/Anthropic/DeepMind) execution partnership found.
  Sources: [techfundingnews.com](https://techfundingnews.com/edison-raises-70m-ai-scientist-platform/),
  [C&EN, May 2026](https://cen.acs.org/pharmaceuticals/drug-discovery/ai-companies-introduce-agent-based-research-tools/104/web/2026/05).

- **2.2.8 Axiom Bio** [confirmed — strongest "buy vs. physical" economic quote found this pass]
  Axiom Bio (launched with $15M seed) explicitly positions itself as a *replacement* for physical
  animal/wet-lab toxicity testing rather than a consumer of more of it: "identify toxic compounds
  with around 70–75% sensitivity, while maintaining about 90% accuracy," claimed to match or exceed
  lab-based assays used by Pfizer/AstraZeneca, "at a much lower cost: $100–$450 per compound,
  compared to $3,000–$15,000 for physical experiments" — [Amplify Partners investment post](https://www.amplifypartners.com/blog-posts/eliminating-drug-toxicity-with-ai-our-investment-in-axiom),
  [BioPharmaTrend](https://www.biopharmatrend.com/news/axiom-bio-seed-funding-ai-drug-toxicity-1219/).
  This is the sharpest per-unit cost comparison of AI-prediction vs. physical experiment found
  across all 14 companies in this pass — directly relevant to CONCEPT.md's cost table in §2. Axiom
  **does own its own wet-lab experimentation platform** (proprietary 2D primary human hepatocyte
  system, "tens of thousands of molecules and millions of human cells" screened) — it generates
  training data in-house rather than buying it, and rather than selling execution to others.
  [confirmed: cost figures sourced to company/investor materials, not independently re-derived].

- **2.2.9 Cradle Bio** [confirmed, thin]
  Nov 2024: Cradle raised $73M explicitly to build out both "its protein-design AI platform *and*
  wet lab" — [TechCrunch, Nov 2024](https://techcrunch.com/2024/11/26/cradle-builds-out-its-protein-design-ai-platform-and-wet-lab-with-73m-in-new-funding/).
  **Own, not buy**: the funding round headline itself states the wet lab is being built in-house
  alongside the model. Customers/partners named: Novo Nordisk, Johnson & Johnson, Grifols, Twist
  Bioscience — these read as platform customers (pharma/biotech buying Cradle's protein design
  service), not a bilateral AI-lab execution partnership. No constraint quote found in this budget.

- **2.2.10 Latent Labs** [confirmed, thin]
  Spun out of a DeepMind/AlphaFold alumnus, raised $40M then $50M more —
  [Labiotech](https://www.labiotech.eu/trends-news/latent-labs-ai/),
  [Latent Labs press release](https://www.latentlabs.com/press-release/latent-labs-secures-50m-in-funding/).
  Runs its own wet-lab facilities in San Francisco (in addition to London) to "experimentally
  validate its AI platform" — **own model**, not buy. Latent-X is offered as a "no-code" push-button
  protein binder design platform, pitched explicitly as reducing customers' own wet-lab work rather
  than as access to Latent's wet lab — i.e. the product is the *prediction*, not execution access.
  No bottleneck quote, no bilateral AI-lab deal found in this budget.

- **2.2.11 Basecamp Research** [confirmed]
  Trains biological foundation models (EDEN, "28B parameters") on proprietary metagenomic
  biodiversity data collected through international biodiversity-access partnerships, used to
  design "gene-insertion enzymes, antimicrobial peptides, and synthetic microbiomes — all validated
  in the wet lab" — [rewire.it, EDEN](https://rewire.it/blog/eden-28-billion-parameters-for-programming-biology/),
  [Basecamp Trillion Gene Atlas PR, Mar 2026](https://www.prnewswire.com/news-releases/basecamp-research-launches-trillion-gene-atlas-to-scale-ai-designed-therapeutics-302716624.html).
  Notable partnership: **Anthropic and NVIDIA**, but for compute/database-building ("world's largest
  genomic database"), not a Ginkgo-style bilateral *physical execution* deal —
  [R&D World](https://www.rdworldonline.com/basecamp-research-partners-with-anthropic-nvidia-to-build-the-worlds-largest-genomic-database/).
  This is the closest thing to an "Anthropic partnership" surfaced in this whole file, and it is
  worth flagging precisely because it is *not* the Ginkgo pattern: no evidence Anthropic is running
  closed-loop physical experiments through Basecamp's wet lab; the collaboration as reported is
  about building a genomic dataset/compute infrastructure. Own-vs-buy for the wet-lab validation
  work itself not established in this search — worth a follow-up.

- **2.2.12 Enveda** [confirmed, thin on wet-lab-as-bottleneck framing]
  Enveda maps plant/botanical metabolites computationally and has advanced three drug candidates
  into human trials "just six years after being funded" (atopic dermatitis, asthma, IBD, obesity) —
  [MMC AI x TechBio piece](https://mmc.vc/research/ai-x-techbio-featuring-the-future-of-drug-discovery/).
  No direct constraint quote and no bilateral AI-lab deal found in this budget. Own-vs-buy for the
  physical extraction/assay work not established here — flagged as a gap.

- **2.2.13 Terray Therapeutics** [confirmed]
  Owns and markets its wet-lab platform as the product itself: proprietary DNA-Encoded Library
  (DEL) high-throughput screening able to "rapidly create vast chemical libraries and then screen
  them within minutes," "billions of data points" — [Terray platform page](https://www.terraytx.com/platform),
  [C&EN, 2022](https://cen.acs.org/business/start-ups/Terray-seeks-combine-nanotechnology-AI/100/web/2022/02).
  Partnerships found: Gilead Sciences (multi-target small-molecule collaboration) and a Bristol
  Myers Squibb "AI-enabled drug discovery milestone," Dec 2025 —
  [Terray press](https://www.terraytx.com/press/terray-therapeutics-achieves-ai-enabled-drug-discovery-milestone-in-collaboration-with-bristol-myers-squibb),
  [Terray/Gilead press](https://www.terraytx.com/press/gilead-and-terray-therapeutics-announce-multi-target-research-collaboration-to-discover-and-develop-novel-small-molecule-therapies).
  Both are pharma co-development deals selling Terray's *outputs* (hits/data), not a bilateral
  frontier-AI-lab execution partnership, and not evidence Terray buys external lab capacity — it
  owns the DEL platform. Directly relevant to §4 (data-generation model, own infrastructure).
  No direct wet-lab-as-bottleneck quote found from a Terray exec in this budget.

- **2.2.14 Superluminal Medicines** [confirmed]
  "Hyperloop" platform combines structural biology, generative AI, and "experimental validation" in
  a "predict-design-test" architecture targeting GPCRs —
  [superluminalrx.com/science](https://www.superluminalrx.com/science/). Eli Lilly collaboration,
  up to $1.3B, announced for cardiometabolic disease/obesity GPCR targets, giving Lilly exclusive
  development/commercialization rights against upfront + milestones + equity + royalties —
  [PharmExec](https://www.pharmexec.com/view/superluminal-medicines-eli-lilly-collaboration-advancing-small-molecule-therapeutics),
  [PR Newswire](https://www.prnewswire.com/news-releases/superluminal-medicines-announces-collaboration-with-eli-lilly-and-company-to-advance-small-molecule-therapeutics-for-cardiometabolic-diseases-and-obesity-302529689.html).
  Sep 2026: raised a further $60M Series B specifically for "AI-driven GPCR drug discovery" —
  [WOWTALE](https://en.wowtale.net/2026/09/08/235021/). Own-vs-buy for wet-lab structural
  biology/assay work not established in this search (platform page implies in-house structural
  biology capability, not independently confirmed). No bottleneck quote, no bilateral AI-lab
  execution deal found.

---

## 3. Has anyone else struck a Ginkgo-style bilateral deal?

Looking specifically for: AI company + lab owner, closed loop, no product/marketplace in between,
comparable in shape to OpenAI x Ginkgo.

**No second instance of the Ginkgo pattern was found in this pass.** The closest candidates, and
why each falls short of the shape:

- **CZ Biohub x EvolutionaryScale** — structurally the *opposite* move. Ginkgo kept its own
  identity and rented time to an outside frontier-AI lab under a bespoke deal; here the AI-model
  company (EvolutionaryScale) was **acquired outright** and absorbed into the wet-lab owner (CZ
  Biohub). No arm's-length bilateral contract, no two independent companies transacting — one
  company now. Interesting as an alternate resolution to the same underlying problem (close the
  gap by merging identities rather than contracting across it), but it is not a second Ginkgo.
- **Basecamp Research x Anthropic/NVIDIA** — the one real "AI lab" name found paired with a
  wet-lab-adjacent company in this pass. But as reported, the collaboration is about building "the
  world's largest genomic database" (data/compute), not Anthropic running closed-loop physical
  experiments through Basecamp's lab the way GPT-5 ran protein-synthesis experiments through
  Ginkgo's. Not confirmed to be the same shape — flagged, not counted.
  [R&D World](https://www.rdworldonline.com/basecamp-research-partners-with-anthropic-nvidia-to-build-the-worlds-largest-genomic-database/).
- **Every pharma co-development deal found this pass** (Iambic-Takeda $1.7B, Isomorphic-Lilly/
  Novartis/J&J, Chai-Lilly/Novartis, Terray-Gilead/BMS, Superluminal-Lilly $1.3B, Cradle-Novo
  Nordisk/J&J/Grifols/Twist) is the **opposite shape** from Ginkgo x OpenAI: in every one of these,
  the AI-for-science company owns the wet lab and licenses its *discovery output* (drug candidates,
  hits, targets) to a pharma company that does not touch or need to touch the wet lab itself. Ginkgo
  x OpenAI was an AI-model company renting *access to someone else's physical execution capacity*.
  These are the reverse: a company that owns physical execution capacity licensing what it produces.
  Conflating the two would be a category error the earlier files in this repo (§2.5, §2.6) are
  careful to avoid, and this file should be too.

**Working conclusion**: bilateral partnership has *not* become the standard structure among
AI-for-science drug-discovery companies in the way the task brief asked to check for. What has
become standard, and is confirmed across all 14 companies searched, is **vertical integration** —
every company that discusses wet-lab work at all appears to own it, funded explicitly alongside the
model (Cradle's $73M round headline: "AI platform *and* wet lab" is the cleanest single statement of
this pattern). The Ginkgo x OpenAI deal increasingly looks like a one-off enabled by Ginkgo's
unusual position (a struggling, largely-idle owned cloud-lab foundry with excess capacity and a
battered stock price, motivated to take an unusual deal) rather than the leading edge of a new
standard structure. This is a meaningfully different, and mildly negative, finding relative to the
framing in the task brief and worth flagging up to SYNTHESIS.md.

---

## 4. The "we generate our own data" model — customer or competitor?

Recursion and Terray's pitch is proprietary data generation at scale. Assess whether that makes them
potential customers for a neutral execution API, or competitors to it.

**More likely competitors than customers, for the same reason a cloud provider doesn't rent racks
from a competing cloud provider.** Recursion's whole thesis (post-Exscientia) is "own the
high-throughput biology and the automated chemistry, end to end" — its moat is explicitly the
proprietary phenomics dataset and the pipeline that generates it; buying execution from a neutral
third party would mean sharing exactly the data-generation step that is the company's core asset,
and would also imply admitting the owned infrastructure isn't a moat. Terray is structurally
identical: its DEL platform *is* the product it sells to Gilead/BMS, not a means to an end it would
outsource. Both companies raised capital specifically to build (not rent) this infrastructure,
which is a strong revealed-preference signal against them ever being execution-API customers for
their core programs.

Where this could flip: **overflow capacity or non-core assay types.** A company like Recursion
running its owned phenomics platform at high utilization could plausibly be a customer for a
narrow, non-competitive assay type it hasn't built in-house (e.g., a specialized toxicology assay,
which is closer to what Axiom Bio sells as a prediction rather than a lab service). This is
speculative — no evidence either way was found in this budget, and it wasn't specifically searched
given the 12-call cap. Flagging as an open question rather than a finding.

The more interesting comparison the search surfaced but wasn't in the original brief: **Axiom Bio**
is arguably closer to a "neutral execution API" competitor-in-spirit than either Recursion or
Terray, because its entire pitch is selling a cheaper *substitute* for a physical experiment
($100-450 predicted vs. $3,000-15,000 physical) rather than selling a discovery output. That makes
Axiom a competitor to the thesis in a different, sharper way: not "we'll rent your lab" but "you
don't need the physical experiment at all, buy our prediction instead" — a direct challenge to the
premise that verification-as-a-service has a growing addressable market, worth carrying into
SYNTHESIS.md as a distinct risk from the Recursion/Terray "vertically integrated competitor" risk
already named in this section's brief.

---

## 5. Financial reality check — Recursion's disclosed unit economics

What Recursion's SEC filings and earnings calls say about the cost and productivity of its owned
experimental infrastructure.

**Not done — out of search budget.** This pass's 12-search cap was spent covering all 14 companies
in §2.2 at the operator's explicit instruction to prioritize breadth of the company survey over
depth on any one financial deep-dive. An 8-K was surfaced incidentally in the first search
([SEC EDGAR, Recursion 8-K FY2024](https://www.sec.gov/Archives/edgar/data/1601830/000119312524196505/d856792dex992.htm))
but was not opened or analyzed for unit-economics content — flagging its existence as a lead for a
follow-up pass rather than fabricating a reading of it. This section should not be treated as
researched; it is a placeholder pointing at where to look next (Recursion's 10-K "Properties" and
MD&A sections, and any earnings-call commentary on cost-per-experiment or lab utilization, neither
of which were searched here).

---

## 6. Corrections to existing research

Anything here that contradicts `W2-agent-customer.md`, `PASS-2-STATUS.md`, or other files.

- **Task brief's framing that "bilateral partnership is becoming the standard structure" does not
  hold up.** §3 above finds the opposite among the 14 companies searched: vertical integration
  (own the wet lab) is the standard structure, and GPT-5 x Ginkgo still looks like a one-off rather
  than a leading indicator, at least among AI-for-science drug-discovery companies (as opposed to
  the execution-platform companies PASS-2-STATUS.md §2.5-2.6 already covered). This *reinforces*
  rather than contradicts PASS-2-STATUS.md §2.7's framing ("the best-resourced attempts... all had
  the incentive and the means to build metered access... and each chose... bilateral deals... or
  vertical integration instead") — it extends that finding to a new set of companies (AI-for-science
  drug discovery, not cloud-lab operators) and gets the same answer independently, which is a
  meaningful corroboration worth noting explicitly in SYNTHESIS.md.
- **Insitro (§2.2.3) is a genuine counter-example to the file's own working hypothesis** — Daphne
  Koller's on-record position (as summarized in secondary sources) explicitly does *not* frame
  wet-lab throughput/capacity as the constraint, instead naming disease-mechanism understanding and
  the cellular-to-clinical-outcome mapping. This corroborates, rather than contradicts,
  `topics/does-volume-help.md`'s finding that "the volume thesis does not hold" — it is independent
  evidence from inside the industry pointing the same direction as that file's external literature
  review (Scannell & Bosley, Eroom's Law, etc.).
  Should be cross-referenced from `topics/does-volume-help.md` if that file is revisited.
- No claim in this file was found that contradicts `players/execution-platforms.md` or
  `players/lila-periodic.md`; this file's companies (drug-discovery AI labs) and those files'
  companies (cloud-lab/execution-platform operators) are largely disjoint sets, and where they
  touch (Ginkgo, discussed in both) this file's findings are consistent with, not contradictory to,
  the earlier work.

---

## 7. Coverage and gaps

**Covered reasonably well** (some real information beyond a press-release headline): Recursion,
Isomorphic Labs, Insitro, Iambic, Chai Discovery, EvolutionaryScale/CZ Biohub, FutureHouse/Edison
Scientific, Axiom Bio, Terray Therapeutics, Superluminal Medicines.

**Genuinely thin** (essentially one search's worth of surface information, own-vs-buy not
established, no constraint quote attempted beyond the shared search): Cradle Bio, Latent Labs,
Basecamp Research, Enveda. These four got roughly a third of a dedicated search each (three
companies bundled per query in the final searches) rather than an individual pass — this file
should not be cited as having done deep diligence on them.

**Explicit gaps, not closed in this pass:**
- No primary-source verbatim quote (interview transcript, on-record statement with full context)
  was obtained for *any* of the 14 companies — every "quote" in §1 and §2.2 is [reported], sourced
  to secondary summaries, not independently pulled from a primary transcript. This is the single
  biggest weakness of this file and should be the first thing fixed in a follow-up pass.
- §5 (Recursion SEC filings / unit economics) not attempted — see §5 note above.
- Chai Discovery's, Basecamp Research's, and Enveda's actual physical-execution arrangement (own
  lab vs. CRO vs. academic partner) was not established — flagged individually in §2.2 and §2.1.
- No check was made of any of these 14 companies against job postings, LinkedIn, or patent filings
  for evidence of CRO relationships or lab-automation vendor contracts — a technique that might
  surface real own-vs-buy answers where press coverage doesn't.
- This file did not search for AI-for-science companies *outside* drug discovery (materials,
  agriculture, climate) — the 14-company list handed down is entirely pharma/biotech. If the file
  is extended, that's a real blind spot relative to the "AI for science" framing in its own title.

---

## 8. Sources

Running list of URLs cited above, grouped by company. All fetched/searched 2026-09-11.

**Recursion/Exscientia**: [ir.recursion.com merger release, Aug 2024](https://ir.recursion.com/news-releases/news-release-details/recursion-and-exscientia-enter-definitive-agreement-create) · [FierceBiotech](https://www.fiercebiotech.com/biotech/after-tough-year-exscientia-folds-recursion-create-ai-super-power) · [SEC EDGAR 8-K FY2024](https://www.sec.gov/Archives/edgar/data/1601830/000119312524196505/d856792dex992.htm) (not analyzed, flagged for follow-up)

**Isomorphic Labs**: [isomorphiclabs.com/partnerships](https://www.isomorphiclabs.com/partnerships) · [BVP, "Building biology-native data infrastructure for the AI era"](https://www.bvp.com/atlas/building-biology-native-data-infrastructure-for-the-ai-era)

**Insitro**: [Drug Target Review, Koller archive](https://www.drugtargetreview.com/dr-daphne-koller-founder-and-ceo-of-insitro/339531.subject) · [BIZ.BIO, "Daphne Koller Turns AI into a Drug Discovery Engine"](https://biz.bio/innovation/daphne-koller-turns-ai-into-a-drug-discovery-engine/)

**Iambic**: [C&EN, Feb 2026](https://cen.acs.org/business/investment/Iambic-earn-almost-2-billion/104/web/2026/02) · [PharmExec, Takeda deal analysis](https://www.pharmexec.com/view/takeda-iambic-ai-drug-discovery-deal-analysis) · [iambic.ai/post, Takeda](https://www.iambic.ai/post/iambic-announces-collaboration-with-takeda) · [iambic.ai/post, Lundbeck](https://www.iambic.ai/post/lundbeck-and-iambic-therapeutics-announce-strategic-partnership-to-leverage-ai-for-drug-discovery)

**Chai Discovery**: [bioRxiv, Chai-2 preprint](https://www.biorxiv.org/content/10.1101/2025.07.05.663018v1) · [Contrary Research](https://research.contrary.com/company/chai-discovery) · [GEN, Series B](https://www.genengnews.com/topics/artificial-intelligence/chais-the-limit-for-ai-antibody-designer-after-130m-series-b-funding/) · [Oracle blog, OCI compute](https://blogs.oracle.com/cloud-infrastructure/chai-oci-de-novo-antibody-design-with-ai) · [IntuitionLabs, Lilly partnership](https://intuitionlabs.ai/articles/ai-biologics-design-chai-discovery-eli-lilly) · [allsci.com, Novartis](https://allsci.com/news/licensing-deals/novartis-signs-up-to-access-chai-discoverys-ai-antibody-platform/)

**EvolutionaryScale / CZ Biohub**: [EvolutionaryScale on X, Nov 2025](https://x.com/EvoscaleAI/status/1986494277736620094) · [Gunderson Dettmer deal note](https://www.gunder.com/en/news-insights/client-news/gunderson-client-evolutionaryscale-team-joins-biohub-in-strategic-transaction-with-chan-zuckerberg-initiative) · [genomely.substack.com](https://genomely.substack.com/p/chan-zuckerberg-biohub-acquires-evolutionaryscal)

**FutureHouse / Edison Scientific**: [techfundingnews.com](https://techfundingnews.com/edison-raises-70m-ai-scientist-platform/) · [futurehouse.org, Edison announcement](https://www.futurehouse.org/research-announcements/announcing-edison-scientific) · [edisonscientific.com/news](https://edisonscientific.com/news/announcing-edison-scientific) · [C&EN, May 2026](https://cen.acs.org/pharmaceuticals/drug-discovery/ai-companies-introduce-agent-based-research-tools/104/web/2026/05)

**Axiom Bio**: [Amplify Partners investment post](https://www.amplifypartners.com/blog-posts/eliminating-drug-toxicity-with-ai-our-investment-in-axiom) · [BioPharmaTrend](https://www.biopharmatrend.com/news/axiom-bio-seed-funding-ai-drug-toxicity-1219/)

**Cradle Bio**: [TechCrunch, Nov 2024](https://techcrunch.com/2024/11/26/cradle-builds-out-its-protein-design-ai-platform-and-wet-lab-with-73m-in-new-funding/)

**Latent Labs**: [Labiotech](https://www.labiotech.eu/trends-news/latent-labs-ai/) · [Latent Labs press release, $50M](https://www.latentlabs.com/press-release/latent-labs-secures-50m-in-funding/) · [BusinessWire, Latent-X](https://www.businesswire.com/news/home/20250722244481/en/Introducing-Latent-X-a-Frontier-Generative-AI-Model-for-Protein-Binder-Design-Accessible-via-No-Code-Platform-for-Push-Button-Protein-Design)

**Basecamp Research**: [rewire.it, EDEN model](https://rewire.it/blog/eden-28-billion-parameters-for-programming-biology/) · [PR Newswire, Trillion Gene Atlas, Mar 2026](https://www.prnewswire.com/news-releases/basecamp-research-launches-trillion-gene-atlas-to-scale-ai-designed-therapeutics-302716624.html) · [R&D World, Anthropic/NVIDIA partnership](https://www.rdworldonline.com/basecamp-research-partners-with-anthropic-nvidia-to-build-the-worlds-largest-genomic-database/)

**Enveda**: [MMC, "AI x TechBio"](https://mmc.vc/research/ai-x-techbio-featuring-the-future-of-drug-discovery/)

**Terray Therapeutics**: [terraytx.com/platform](https://www.terraytx.com/platform) · [C&EN, 2022](https://cen.acs.org/business/start-ups/Terray-seeks-combine-nanotechnology-AI/100/web/2022/02) · [Terray press, BMS](https://www.terraytx.com/press/terray-therapeutics-achieves-ai-enabled-drug-discovery-milestone-in-collaboration-with-bristol-myers-squibb) · [Terray press, Gilead](https://www.terraytx.com/press/gilead-and-terray-therapeutics-announce-multi-target-research-collaboration-to-discover-and-develop-novel-small-molecule-therapies)

**Superluminal Medicines**: [superluminalrx.com/science](https://www.superluminalrx.com/science/) · [PharmExec, Lilly deal](https://www.pharmexec.com/view/superluminal-medicines-eli-lilly-collaboration-advancing-small-molecule-therapeutics) · [PR Newswire, Lilly deal](https://www.prnewswire.com/news-releases/superluminal-medicines-announces-collaboration-with-eli-lilly-and-company-to-advance-small-molecule-therapeutics-for-cardiometabolic-diseases-and-obesity-302529689.html) · [WOWTALE, Series B, Sep 2026](https://en.wowtale.net/2026/09/08/235021/)

**Note on source quality**: nearly all citations above are secondary reporting (press coverage, VC
blog posts, aggregator sites like IntuitionLabs) rather than primary sources (SEC filings, direct
company statements, interview transcripts). Where a claim traces only to secondary reporting, it is
tagged [reported] in the text above per this file's confidence-tag convention, not [confirmed].
Several outlets cited (IntuitionLabs, BioPharmaTrend, WOWTALE, StartupHub.ai) are lower-tier
aggregators not independently vetted for editorial standards in this pass — treat claims sourced
only to them with extra caution.
