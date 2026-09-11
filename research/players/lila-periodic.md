# Lila Sciences & Periodic Labs — Deep Dive (2026)

Compiled 2026-09-09 for `/home/idof/remote-labs`, extending the survey-depth notes in
[W1-graveyard.md](../W1-graveyard.md) on the two best-funded new-generation "AI science factory"
players. Confidence tags inline: [confirmed] (primary source: company site, SEC/press release,
named reporter with on-record details) / [reported] (secondary reporting, plausible, not
independently verified) / [inferred] (this document's synthesis from confirmed facts) /
[unverified] (single weak source or unconfirmed rumor).

---

## 1. Lila Sciences

### 1.1 Identity
- **Founded:** internal accounts diverge slightly. Contrary Research (investment-research firm) dates
  formal establishment to **March 2022**, as a merger of two separate Flagship-incubated AI projects
  — one in materials science, one in biology. Flagship's own company page (fetched separately) frames
  it as a 2023 origin. Both are plausibly true under different definitions (internal project start vs.
  formal entity formation) — treat "2022-2023, Flagship-internal" as the founding window. [reported:
  research.contrary.com/company/lila-sciences, fetched 2026-09-09; conflicts partially with a separate
  flagshippioneering.com fetch this pass gave "2023" — not resolved further]
- **Emerged from stealth:** March 2025, alongside its $200M seed announcement. [confirmed — matches
  W1-graveyard.md]
- **HQ / sites:** **Cambridge, MA** (Flagship's home base) is the confirmed primary site — Lila signed
  a **235,500-sq-ft lab lease in Cambridge in Q3 2025**, reported as the largest lab lease in Greater
  Boston that quarter. Expansion to **San Francisco** and **London** is planned/underway (matches
  job-board geographic listings). [confirmed lease size and location: Contrary Research, fetched
  2026-09-09; SF/London status is expansion-stage, not yet confirmed operating at Lila-scale]
- **Founders / leadership (materially fuller picture than W1-graveyard.md had):**
  - **Geoffrey von Maltzahn** — CEO. Flagship General Partner; per Contrary Research, co-founded ~10
    companies with a combined ~$10B in realized market cap.
  - **Noubar Afeyan** — Chairman. Flagship founder & CEO (this role is standard across nearly all
    Flagship "ecosystem companies," not Lila-specific).
  - **Molly Gibson** — President. Former co-founder/CSO/CIO of Generate:Biomedicines; PhD, computational
    and systems biology.
  - **Jake Feala** — SVP, Autonomous Platform. Former computational biology lead at
    Generate:Biomedicines; PhD, bioengineering.
  - **Ben Kompa** — Head of AI-Lab Innovation. PhD, ML/biotech, Harvard 2022; named a 2026 MIT
    Technology Review "35 Innovators Under 35."
  - **Alexandra Sneider** — Head of Corporate Development. Chemical engineer; former Flagship
    Principal.
  - **Scott Robertson** — Chief Commercial Officer. Former investment banker; ex-CCO of Solugen.
  - **George Church** — **Chief Scientific Officer.** Harvard Medical School genetics professor,
    700+ publications, 150+ patents, pioneer of next-gen sequencing and MAGE technology — the single
    most independently famous name attached to either company in this file.
  - **Andrew Beam** — CTO. Former Harvard Medical School Assistant Professor; co-founder of
    Generate:Biomedicines.
  [confirmed: research.contrary.com/company/lila-sciences, fetched 2026-09-09 — a paid-research
  secondary source, not a primary company filing, but far more detailed than anything else found;
  individual bio claims not independently cross-checked against each person's own LinkedIn/CV this
  pass]
- **Headcount:** **249 employees as of December 2025** per Contrary Research — a real, dated figure,
  materially more useful than this pass's earlier job-board-aggregation estimate (kept below for
  context since it's a different, more recent-dated signal).
- **Headcount signal (secondary, later-dated):** 100+ simultaneous job postings aggregated across
  Indeed/ZipRecruiter/Glassdoor for Cambridge, MA as of mid-2026 (counts are noisy — job boards
  double-post and re-list), directionally consistent with continued growth past the 249 figure.
  [reported: job board aggregation, 2026-09-09]
- **Status:** active, aggressively fundraising (see §1.5); publicly the best-capitalized company in
  this space by a wide margin; received a **$1.9M Massachusetts Life Sciences Center tax incentive**
  (June 2025) tied to a commitment of 100+ new life-sciences roles — an independent, government-side
  corroboration that real in-state hiring/build-out is happening, not just fundraising PR. [confirmed:
  Contrary Research, fetched 2026-09-09]

### 1.2 Thesis (their own framing)
Lila describes itself as building **"Scientific Superintelligence"** — combining frontier AI with
autonomous, robotic laboratories so that hypothesis generation, experiment design, physical execution,
and learning-from-data happen in one closed loop "in real time," aiming at "faster discovery for every
field where breakthrough science matters." Flagship's own framing: "Lila is building the capabilities
to apply AI to every aspect of the scientific method, enabling scientists to bring forth solutions in
human health and sustainability at a pace and scale never experienced before." [confirmed: lila.ai and
flagshippioneering.com/companies/lila-sciences, fetched 2026-09-09]

### 1.3 Layer of the stack
**Vertically integrated — explicitly all three layers.** Lila owns the AI models (trained on academic
literature across materials, chemistry, life sciences), owns/operates the automated labs that generate
new experimental data to test those models, and productizes the combination. This matches
W1-graveyard.md's read; no correction needed. [confirmed]

### 1.4 What they sell, to whom, how a buyer buys it
Two named commercial products, per lila.ai (fetched 2026-09-09) [confirmed for existence of the two
offerings; deal mechanics below are inferred, not disclosed]:
- **"Catalyst"** — described as "an operating system for science" that plugs into and enhances an
  existing research program (i.e., sold into a partner's existing R&D org, not a standalone tool).
- **"Creation"** — a partnership model where Lila co-develops new discoveries/products with a
  partner and shares in the resulting IP/product economics — structurally similar to Flagship's
  standard "ecosystem company" co-creation model, just aimed outward at non-Flagship partners.
- **Target industries named:** Advanced Materials, Therapeutics, Chemicals, Oil & Gas, Energy &
  Environment, Aerospace & Defense, Biotech.
- **Named engagements:** Phase I awards under the U.S. Department of Energy's **"Genesis Mission,"**
  plus named collaborators **Caltech, Lawrence Berkeley National Lab, Northwestern, and Argonne**
  National Laboratory. [confirmed: lila.ai, fetched 2026-09-09 — exact scope/dollar value of these
  DOE awards not given on the page and not independently chased further this pass]
- **How it actually works, per Contrary Research:** a scientist/partner defines an objective (their
  example: "discover a sustainable catalyst"), and Lila's platform — branded internally as **"AI
  Science Factories" (AISFs)**, running on what Lila calls the **"Autonomous Science" platform** —
  designs experiments, executes them via robotics, analyzes results, and iterates. Customers today are
  **"initially limited to privileged enterprise partners"**; Lila's own long-term stated vision extends
  this to academic labs and individual researchers, but that is explicitly future-facing, not current
  state. Three planned revenue streams per the same source: (1) licensing discoveries to enterprise
  partners, (2) enabling external startups to build on the platform, (3) spinning out new companies
  from Lila's own discoveries (the classic Flagship model, redirected). [reported: Contrary Research,
  fetched 2026-09-09 — company's own words quoted by Contrary as "partnerships with large enterprises"
  and "meaningful relationships with initially a small number of entities to avoid distraction"]
- **Important caveat on capability, not just business model:** Contrary Research states the current
  platform **"requires human supervision; not yet fully autonomous."** This matters for this project's
  central question independent of the sales motion — even the most vertically integrated, best-funded
  player in the space has not disclosed a fully unattended closed loop as of this research date.
  [reported, single secondary source — not independently corroborated against a Lila statement, but
  no Lila source found this pass claims full autonomy either, which is itself consistent]
- **Self-serve or programmatic ordering: none found, and the "enterprise partners only" framing plus
  the human-supervision caveat both point away from one existing soon.** Both named products (Catalyst,
  Creation) read as enterprise partnership/licensing deals, sold and negotiated like a strategic
  collaboration, not a metered or self-serve API. No pricing page, no signup flow, no API docs found on
  lila.ai in this pass.

### 1.5 Funding
Now fully reconstructed with primary/near-primary sources — this resolves the ambiguity flagged in
W1-graveyard.md's original $235M-vs-unclear figure (see §5 Corrections):

| Round | Date | Amount | Valuation | Lead / notable investors | Source |
|---|---|---|---|---|---|
| Seed | 2025-03 | $200M | not disclosed at seed | Flagship Pioneering-led; General Catalyst, March Capital, ARK Venture Fund, Altitude Life Science Ventures, Blue Horizon Advisors, State of Michigan Retirement System, Modi Ventures, an ADIA (Abu Dhabi Investment Authority) subsidiary | [confirmed, matches W1] |
| Series A — initial close | 2025-09-13 | $235M | **$1.2B** | Co-led **Braidwell** and **Collective Global** | [confirmed: Bloomberg, "AI Unicorn: Lila Sciences Raises $235 Million in Latest Round," 2025-09-13] |
| Series A — extension | 2025-10-10 | +$115M (Series A total: **$350M**) | **>$1.3B** | New: **NVentures** (Nvidia), **Analog Devices**, **IQT** (In-Q-Tel — the U.S. intelligence community's venture arm; a notable strategic-investor signal), **Dauntless Ventures**, **Catalio Capital Management**, **Pennant Investors**, Peter Diamandis' Abundance Membership investors | [confirmed: lila.ai/news/announcing-the-close-of-our-series-a; corroborated by FierceBiotech headline "Lila Sciences adds Nvidia-backed $115M to series A, bringing total haul to $350M," both fetched/found 2026-09-09] |
| Series B (in talks, not yet confirmed closed) | 2026-06-03 (reported) | **$2B** | **$8.5B pre-money** | anchored by **CalPERS** (California Public Employees' Retirement System) and **Nvidia's NVentures** | [reported: Bloomberg via Investing.com, "Lila Sciences Said in Talks for Funds at $8.5 Billion Valuation," 2026-06-03] |

**Total raised as of December 2025 (i.e., before any Series B closes): $550M.** [confirmed: Contrary
Research] The IQT (In-Q-Tel) participation is worth flagging on its own — it's the CIA-affiliated
strategic venture fund, present in very few civilian-facing AI-for-science rounds, and signals
national-security-adjacent interest in Lila's platform independent of the DOE Genesis Mission
commercial-looking engagement.

This makes Lila the single largest-valued company covered in this file or in W1-graveyard.md, by a
wide margin over Periodic Labs — roughly 3x Periodic's ~$1.3B seed-stage valuation as of late 2025,
though the two are converging in 2026 as both raise up-rounds (see §4 comparison table).

### 1.6 Physical footprint
- **Cambridge, MA** — primary site. Signed a **235,500-sq-ft lab lease in Q3 2025**, reported as the
  largest single lab lease in Greater Boston that quarter — a real, checkable real-estate signal of
  serious physical build-out, independent of funding-round PR. As of December 2025, this single
  Cambridge facility was still "in development" as an "AI Science Factory," i.e., not yet fully
  operational at the time of that report. [confirmed: Contrary Research, fetched 2026-09-09]
- **San Francisco, London** — expansion sites, per job-board geographic listings; not confirmed
  operational/built-out yet, status unclear. [reported, 2026-09-09]
- Labs are described as equipped with "state-of-the-art robotics and instrumentation tailored to three
  domains: materials science, life science, chemistry" — but, per the same source, the **platform
  still requires human supervision and is not yet fully autonomous** (see §1.4). [reported: Contrary
  Research]
- No public instrument-count or runs/day figure found in any source this pass. Contrast with Periodic
  Labs, which discloses somewhat more physical-plant detail (see §2.6), and especially with Radical AI
  (§3), which has publicly disclosed a "~100 experiments/day" target for its single facility — Lila has
  disclosed nothing comparable despite being the larger, better-funded operation.
- Named institutional lab collaborators (not necessarily Lila's own physical sites): Caltech, Lawrence
  Berkeley National Lab, Northwestern, Argonne National Laboratory, via the DOE Genesis Mission
  program. [confirmed: lila.ai]

### 1.7 Evidence of real output
- **DOE Genesis Mission Phase I awards** — real, named, federal-program engagement, but "Phase I
  award" typically signals early/seed-stage government funding, not a completed discovery. [confirmed
  existence; scope/output not verified this pass]
- **Massachusetts Life Sciences Center tax incentive ($1.9M, June 2025)**, tied to a commitment of
  100+ new life-sciences jobs — independent, government-side corroboration of real hiring/build-out.
  [confirmed: Contrary Research]
- **Self-announced discoveries, not independently published or peer-reviewed as of December 2025**,
  per Contrary Research's writeup — treat every item below as a **company claim relayed by a
  secondary source, unverified**, not a confirmed result:
  - A genetic-medicine construct claimed "3x more efficient than COVID vaccines," with the underlying
    mRNA sequence reportedly discovered by non-experts in 4 months using the platform.
  - "Hundreds" of novel antibodies, peptides, and binders across unnamed therapeutic targets.
  - Non-platinum-group-metal catalysts for green hydrogen production, claimed at "1000x lower cost"
    than platinum-based solutions.
  - Novel carbon-capture materials claimed to improve on commercial products for capacity, thermal
    stability, and kinetic binding.
  - **None of these four claims come with a paper, dataset, preprint, or named independent
    replication. [unverified]** — this is exactly the category of claim CONCEPT.md §6 warns about:
    impressive-sounding output from an uncharacterized, self-reported pipeline, with no visible trace
    or third-party check.
- No named commercial customers outside the DOE program found. No peer-reviewed publications found
  attributable to Lila as *author* in this pass. One incidental, independently-sourced confirmation via
  direct PubMed lookup: a 2026-06-21 bioRxiv preprint on enhancer-promoter gene-activation dynamics
  (Yang, Pinholt, et al., MIT/Broad Institute/Koch Institute, PMID 42367879, DOI:
  [10.64898/2026.06.21.733446](https://doi.org/10.64898/2026.06.21.733446)) lists co-author Jacob
  Kæstel-Hansen's "present address" as **"Lila Sciences Inc., Cambridge, MA, 02141, USA."** This is
  **not Lila-authored research** — it's an MIT/Broad/Koch Institute paper where one contributor
  subsequently joined Lila — but it independently corroborates a real Cambridge street-level presence
  (zip 02141) and that Lila is hiring directly out of top-tier academic genomics/imaging labs.
  [confirmed via PubMed, per PubMed's own attribution requirement]
- Ben Kompa's MIT Tech Review 35-under-35 (2026) is evidence of individual scientific credibility, not
  company output. [confirmed but weak as company-level evidence]
- **Read: heavy on funding/valuation news and self-reported discovery claims, light on independently
  verifiable scientific output.** This may understate real progress — Lila may simply be earlier in
  its publication cycle than it is in its lab work — but as of this research date there is a real,
  citable gap between what Lila claims and what a third party can check.

### 1.8 Hiring signal
Aggregated job-board listings (ZipRecruiter/Indeed/Glassdoor, Cambridge MA, 2026-09-09) show a large,
actively growing org (three-digit simultaneous listing counts, though board double-counting inflates
this — treat as "large and growing," not a precise headcount) spanning:
- **ML Engineers** (distributed/scalable training, large-scale training systems)
- **Robotics Engineers**
- **Associate Scientist / Scientist I** roles
- **Protein Science — Developability** and **Lab Operations Associate**
- **Environmental Health & Safety Specialist** (a real-lab-operations signal — you don't hire EHS
  staff for a research paper factory)
- **Director of Program Management**, **Operations Associate**
[reported: ZipRecruiter/Indeed/Glassdoor aggregation via WebSearch, 2026-09-09]

**Read:** the mix (ML infra + wet-lab science + EHS + program management) reads as a company scaling
*simultaneous* AI and physical-lab capacity across multiple domains (life sciences AND materials AND
chemistry) at once, consistent with the "vertically integrated, multi-domain platform" self-description
— a materially broader hiring footprint than Periodic Labs' single-domain (materials/superconductors)
focus. The EHS and protein-science postings in particular confirm real, physical, regulated lab
operations exist today, not just an AI research org with a demo lab.

### 1.9 Weaknesses / what would kill them
- **Multi-domain breadth is also a focus risk.** Life sciences + chemistry + materials + energy +
  aerospace/defense simultaneously is a much larger bet than Periodic's single-domain
  (superconductors/thermal materials) focus — more surface area to be right about, more ways to
  spread the team thin.
- **Platform reportedly still requires human supervision** (Contrary Research, as of the period
  covered) — the "autonomous" in "Autonomous Science platform" is, on current public evidence,
  aspirational-to-partial rather than fully achieved. If true, this is the single most important
  finding in this file for this project: even the best-funded, most vertically integrated player has
  not demonstrated the fully-unattended closed loop that is this project's own stated bar.
- **Thin public evidence of output relative to capital raised**, and the discovery claims that do
  exist (genetic-medicine construct, green-hydrogen catalyst, carbon-capture material, antibody
  library — see §1.7) are unverified company statements with no paper or independent replication. At
  an implied $8.5B+ valuation, this is the widest claim-to-evidence gap of any company in this file.
- **Fully vertically integrated + no self-serve/API product** means Lila's success does not depend on
  (and gives no evidence about) whether third-party demand for *programmatic, self-serve* experiment
  access exists — the question this project cares about most. Lila's thesis is compatible with that
  demand never materializing.
- **Governance/incentive structure:** as a Flagship "ecosystem company," Lila's key relationships
  (Afeyan as founder/chair pattern, Flagship's standard IP/spinout economics) mean strategic and
  financial control sit substantially with Flagship — a structural dependency, not fully independent.
- **Concrete, cited infrastructure-cost pressure** (Contrary Research): frontier-model training runs
  ~$110M at GPT-4-class scale; US data-center costs rose from an average $426M to $499M per facility
  (Oct 2024-2025), cost per sq ft up 47%; and Contrary's own assessment is that "Lila raised less
  funding than competitors relative to capital intensity" — i.e., simultaneously running frontier-scale
  compute *and* three domains of physical lab buildout is expensive in a way this analysis flags as a
  real strain, not just a hypothetical one.
- **Lab-automation integration is cited as industry-wide unsolved**, not Lila-specific: Contrary cites
  instrument-connectivity survey data showing only 37% of small-pharma and 58% of large-pharma
  instruments are well-integrated (60%+ connected) even at incumbent firms — a reminder that "connect
  the lab" is a hard, unglamorous problem across the whole industry, not something Lila's capital
  alone solves quickly.
- **Talent-market pressure:** named as competing directly with OpenAI/Anthropic/Mistral-level
  compensation for the same overlapping ML talent pool that Periodic Labs and other competitors are
  also drawing from.
- Standard mega-round risk: multiple up-rounds within 18 months of founding (seed → Series A → Series
  A extension → Series B talks) is a pattern that has preceded down-rounds or stalled follow-ons
  elsewhere in AI in 2024-2026 if output claims don't keep pace with valuation.

### 1.10 Relevance to this project
**Not a customer, not a natural acquirer at this stage — mainly a competitor-by-adjacency and a
cautionary data point on business model.** Lila is the clearest existing example of the "vertically
integrated" bet this project explicitly argues against in CONCEPT.md §7-8: own the AI, own the atoms,
keep the discoveries, sell partnership deals rather than metered API access. If Lila is right that
value accrues to whoever makes the discovery, this project's "AWS-for-verification" bet is wrong. If
Lila's breadth (5+ simultaneous domains) proves unmanageable, or if its enterprise-partnership sales
motion turns out to have the same "thin demand at the price/model offered" problem that killed
Strateos, that is supporting evidence for this project's opposite bet. Worth tracking Lila's DOE
Genesis Mission engagement specifically — government Phase-style funding programs could be a
template for how this project's own execution layer gets early non-dilutive validation.

---

## 2. Periodic Labs

### 2.1 Identity
- **Founded:** May 2025. [confirmed: Contrary Research, TechCrunch, fetched 2026-09-09]
- **HQ:** Menlo Park, California — confirmed with physical-lab detail (see §2.6), not just a mailing
  address. [confirmed: WebSearch aggregation incl. pr.ai/Portal of Robotics and AI directory,
  2026-09-09]
- **Founders:**
  - **Liam Fedus** — former VP of Research at OpenAI, co-creator of ChatGPT, co-author of the Switch
    Transformer (2021, while at Google Brain), led post-training/RLHF work. [confirmed: Contrary
    Research, TechCrunch]
  - **Ekin Doğuş Çubuk** — PhD Physics, Harvard; led the materials-discovery team at Google
    DeepMind; principal researcher on **GNoME**, which predicted ~2.2M new crystal structures
    (published 2023). [confirmed: Contrary Research, TechCrunch]
- **Team composition (talent sourcing):** per a March-2026 third-party hiring analysis, roughly 6
  people ex-Google/DeepMind, 4 ex-OpenAI, plus materials-science practitioners from national labs and
  Tesla. [reported/inferred — third-party blog analysis (davidtsong.com), methodology not disclosed,
  treat headcount-by-source breakdown as directional not audited]
- **Headcount:** **39 employees as of 2026-03-26** per the same third-party analysis, with hiring
  running ~3-4 people/month; no more recent headcount figure found in this pass (i.e., this number is
  ~5.5 months stale relative to this report's 2026-09-09 research date). [reported, single source,
  not independently corroborated]
- **Status:** active; in the midst of closing a large up-round (see §2.5); already selling to at least
  one paying customer (see §2.4).

### 2.2 Thesis (their own framing)
Periodic's own framing, drawn from Contrary Research's interview-sourced writeup and a16z's investment
post: internet text has been exhausted as a training substrate for physical-science reasoning — "the
data needed to teach a model physics or chemistry does not exist on the internet," and published
literature itself is a biased sample because it omits negative/failed results. Their fix is to build
both the AI *and* the autonomous lab so the model can run real experiments and learn directly from
physical outcomes — in their words, treating **"nature as the reward function"** and turning the lab
into "the reinforcement learning environment." Near-term flagship target: discovering a
higher-temperature superconductor; nearer-term revenue target: thermal/heat-dissipation materials
problems for semiconductor manufacturers. [confirmed: research.contrary.com/company/periodic-labs and
a16z.com/announcement/investing-in-periodic-labs, both fetched 2026-09-09 — matches and extends
W1-graveyard.md]

### 2.3 Layer of the stack
**Vertically integrated**, same as W1's read — own AI (trained/fine-tuned in-house, including
"mid-training" on customer proprietary data), own lab (Menlo Park, physical instruments, robotic
workcells), own the resulting materials-science IP. No correction to W1 needed here.

### 2.4 What they sell, to whom, how a buyer buys it
- **Product framing (Contrary Research, a16z):** an **"intelligence layer"** for advanced-manufacturing
  and materials-R&D firms — model access paired with the ability to mid-train on a customer's own
  proprietary data, i.e., a bespoke/customized model-plus-lab-output engagement per customer, not a
  packaged product.
- **Named buyer segments:** semiconductor manufacturers (heat-dissipation/thermal materials — the
  concrete, disclosed near-term use case), plus stated early traction in **space and defense**.
  [confirmed: a16z fetched 2026-09-09; specific company names not disclosed]
- **Revenue status:** Contrary Research states Periodic already has "early semiconductor industry
  customers already generating revenue" at under 12 months old — real if accurate, but this is a
  third-party research report's characterization, not a company-disclosed revenue figure.
  [reported, not independently verified against a primary source]
- **Sales model: explicitly enterprise, not self-serve.** Contrary Research states plainly: "enterprise
  -focused (not self-serve)... exact pricing structure not disclosed." No API docs, pricing page, or
  signup flow found on any Periodic Labs channel in this pass (official site domain issue — see below
  — limited what could be checked directly).
- **Self-serve or programmatic ordering: none found.** Same answer as Lila — this is the single most
  relevant finding for this project's central question: neither of the two best-funded players in
  this space sells anything close to metered, self-serve, programmatic experiment access. Both sell
  bespoke enterprise engagements.
- **Notable operational flag:** periodiclabs.com (a plausible-looking domain) currently redirects to a
  GoDaddy "domain for sale" parking page — **not evidence of anything wrong with the company**, just
  a squatted/unclaimed lookalike domain; the real site is **periodic.com**. [confirmed by direct
  WebFetch, 2026-09-09 — flagging so this doesn't get miscited as a company-health signal]

### 2.5 Funding
| Round | Date | Amount | Valuation | Investors | Source |
|---|---|---|---|---|---|
| Seed | 2025-09-30 | $300M | $1.3B post | Lead: a16z. Also DST Global, Nvidia, Accel, Felicis; angels Elad Gil, Jeff Dean, Eric Schmidt, Jeff Bezos | [confirmed: TechCrunch 2025-09-30, a16z.com — matches W1] |
| "Series A" / extension (reported in talks) | 2026-03-25 | at least "hundreds of millions" | ~$7B | not fully named | [reported: Bloomberg, "AI Science Startup Periodic Labs Is in Deal Talks at About $7 Billion Valuation," 2026-03-25] |
| Same round, advanced talks | 2026-05-07/09 | $500M | $7.5B | Lead reportedly **AMP** (Anjney Midha's firm); reported oversubscribed | [reported: Forbes 2026-05-07, letsdatascience.com summary 2026-05-09 — "Periodic Labs and AMP declined to comment"] |
| Same round, per aggregator | 2026-06 (labeled "Series A" by aggregator) | — | **$7.5B** reached | — | [reported/unverified: WebSearch AI-summary citing unspecified aggregator — could not confirm with a primary close announcement in this pass; treat as "in advanced talks / possibly closed" rather than confirmed-closed] |

**Net read:** valuation moved from $1.3B (Sept 2025) to a reported/in-talks $7-7.5B by mid-2026 — a
~5.5-6x jump in under a year, but **this pass could not find a primary-source press release
confirming the $500M/$7.5B round actually closed** (as opposed to "in advanced talks"). Flag this
explicitly as unconfirmed-closed; do not cite the $7.5B figure as a closed round without a primary
source. Contrary Research (an investment-research firm, not the company) independently lists the
$500M/$7B round as "not yet confirmed as closed" as of its own writeup — corroborates treating this as
open/in-progress rather than done.

### 2.6 Physical footprint
By far the most physically-detailed disclosure of any company in this file or W1-graveyard.md:
- **Menlo Park, CA** facility. [confirmed]
- **Deliberately chose powder synthesis as the starting method** — mixing precursor powders in
  controlled ratios, heating to target temperatures — explicitly because it's operationally simpler
  than frontier robotics; founders compared the automation complexity to "coffee-making robots already
  deployed in airports," i.e., a deliberately low-robotics-risk entry point into materials synthesis.
  [confirmed: Contrary Research, fetched 2026-09-09]
- **Instrumentation:** PVD (physical vapor deposition) chambers, cryogenics equipment, robotic
  workcells, "dozens of instruments" per aggregated WebSearch summary. [reported, 2026-09-09]
- **Compute:** 5,000+ GPU cluster for model training/inference, run alongside the physical lab — a
  named "dual-burn" cost structure (GPU spend + physical lab capex/opex simultaneously) flagged in
  founder interviews as a real capital-intensity risk. [reported: davidtsong.com hiring-analysis blog,
  attributed to "founder interviews" — not independently traced to a primary transcript this pass]
- **Capability chain claimed end-to-end:** literature review (model-driven) → quantum-mechanical
  simulation → material synthesis → characterization/measurement → feedback into the model. [confirmed
  framing: Contrary Research]
- No runs/day figure disclosed anywhere found in this pass.

### 2.7 Evidence of real output
- **One genuine, independently-verifiable, peer-reviewed publication found, via direct PubMed
  lookup (not press coverage):** Sanna, Cerqueira, **Cubuk, E.D.**, Errea & Fang, "Search for
  thermodynamically stable ambient-pressure superconducting hydrides in the GNoME database,"
  *Communications Physics* 9, 94 (2026-02-27). Co-founder Ekin Doğuş Çubuk is listed with affiliation
  "Periodic Labs, San Francisco, CA USA." [confirmed via PubMed, PMID 41853132, DOI:
  [10.1038/s42005-026-02552-4](https://doi.org/10.1038/s42005-026-02552-4) — per PubMed's own
  attribution requirement, sourced from PubMed]
  - **Read this precisely, not generously:** this is a **computational/theoretical screening study**
    (machine learning + ab initio DFT methods scanning Çubuk's own former GNoME crystal-structure
    database for candidate hydride superconductors), not an autonomous-lab experimental synthesis
    result. It identifies 25 candidate cubic hydrides with predicted critical temperatures up to
    ~17K — real, published, peer-reviewed science, but (a) a prediction, not an experimentally
    confirmed material, (b) far below both "ambient-temperature" and even the ~135K ambient-pressure
    benchmark the company's own materials cite as the field's best result, and (c) co-authored
    primarily with European academic physicists (Max Planck Halle, University of Coimbra, University
    of the Basque Country) — this reads as continuation of Çubuk's pre-Periodic GNoME-adjacent
    academic collaborations, not a demonstration of Periodic's autonomous-lab pipeline in action. It
    is genuine evidence the founding team remains scientifically active and publishing, but it is
    **not** evidence of the company's core "AI scientist + autonomous lab closes the loop" claim.
  - **Minor discrepancy flagged:** this paper's affiliation line says "Periodic Labs, San Francisco,
    CA USA," while every other source in this file (Contrary Research, WebSearch aggregation, pr.ai
    directory) says the lab/HQ is **Menlo Park, CA**. Possibly both are true (SF office + Menlo Park
    lab), possibly a loose affiliation string. Not resolved this pass — flagged in §6.
- Beyond this one paper, **no other peer-reviewed publications, named discoveries, or confirmed
  superconductor synthesis results found as of 2026-09-09.** Contrary Research separately states no
  major breakthroughs were disclosed "as of June 2026" and that "the superconductor goal remains
  aspirational rather than achieved." [confirmed absence via direct search: WebSearch for "Periodic
  Labs superconductor discovery paper 2026" surfaced no matching experimental discovery publication;
  a second superconductor-adjacent arXiv paper (arxiv.org/pdf/2510.25971, "Superconductor discovery in
  the emerging paradigm of Materials Informatics") reads as unrelated general-field literature, not a
  Periodic Labs output — excluded from citation as their work]
- PubMed search for author-adjacent Periodic Labs affiliations beyond Çubuk was not exhaustively
  performed this pass (PubMed is a biomedical database; Periodic's actual domain — physics/materials —
  is primarily indexed on arXiv, which this pass could not query directly — see §6).
- **One unnamed semiconductor customer**, reported as already paying, with a live heat-dissipation
  use case. [reported, not independently named/confirmed]
- **Scientific advisory board named and checkable:** Zhi-Xun Shen (Stanford, superconductivity
  experimentalist), Steven Kivelson (Stanford, theorist), Mercouri Kanatzidis (Northwestern, synthesis
  chemist), Carolyn Bertozzi (Stanford, Nobel laureate chemist). Real, named, individually verifiable
  people lending credibility — the strongest "evidence of seriousness" found for Periodic Labs, short
  of an actual discovery. [confirmed: Contrary Research, fetched 2026-09-09; not independently
  cross-checked against each individual's own public statements in this pass]
- **Read:** stronger operational/physical-plant transparency than Lila, but equally thin on
  independently verifiable scientific output — both companies are, as of this research date, pre-
  -proof-point on the actual "did the AI-run lab discover something real" question that is the whole
  premise of the category.

### 2.8 Hiring signal
Best hiring-signal data of any company in this file, via a dedicated third-party analysis of Periodic
Labs' Ashby job board (davidtsong.com, dated 2026-03-26 — **note: ~5.5 months stale** relative to this
report; Periodic's live Ashby board at jobs.ashbyhq.com/periodic-labs could not be read directly in
this pass because its listing content is client-side-rendered and WebFetch only returned the page
header). Treat the counts below as a March-2026 snapshot, not current:
- 18 open roles total, split ~11 "atoms" (lab/hardware) vs. 7 "bits" (AI/infra) — i.e., hiring skewed
  toward physical execution, not model research, at that point in time.
- Breakdown by domain: Thin-Film Materials & Synthesis (5), Autonomous Lab Infrastructure (4), Frontier
  LLM Training (3), Supercompute & Infrastructure (3), Lab Software & Data Systems / MES (2), Product &
  Scientist Tooling (1).
- **The single Product/Tooling hire (chat interfaces, dashboards, "internal and customer settings")
  is the earliest visible commercialization signal** — i.e., productization work had barely begun as
  of March 2026.
- Building lab automation **in-house rather than buying commercial systems** — read by the analysis as
  a signal that off-the-shelf lab automation doesn't give the tight AI/lab integration they want.
  [inferred, third-party interpretation, not a company statement]
- Named senior hires in the Jan-Mar 2026 wave: Nicholas Bergantz (20 years robotics), Jun Feng (ex-
  Applied Materials director, semiconductor process engineering), a robotics hire from OpenAI, Stephan
  Hoyer (ex-Google, weather/climate AI models) — read as a push toward reliable closed-loop autonomous
  operation, i.e., the "hardest part" of the execution stack. [reported, single third-party source]

**Bottleneck read:** hiring emphasis on in-house lab automation engineers and semiconductor-process
veterans over software/product hires suggests the bottleneck **as of March 2026 was reliable unattended
physical execution**, not model capability or demand generation — consistent with this project's own
thesis that verification/execution, not AI reasoning, is the hard remaining piece. This should be
refreshed against the live Ashby board before being relied on for a go/no-go decision — it is stale by
construction (a March snapshot cited in September).

### 2.9 Weaknesses / what would kill them
- **Single moonshot target (room/high-temperature superconductivity) has resisted the entire field for
  decades**; best ambient-pressure result to date is ~135K. A long stretch with no breakthrough could
  strain a narrative-driven valuation that's already run ~6x in under a year. [confirmed context:
  Contrary Research]
- **Unproven generalization.** Founders themselves treat it as an open question whether a model
  trained on superconductor-hunting transfers to other materials problems (magnetism, fluids, etc.) —
  if it doesn't generalize, Periodic needs a separately-built pipeline per problem domain, undermining
  the "compounding platform" story used to justify the valuation. [confirmed: Contrary Research,
  attributed to founders]
- **Dual-burn cost structure** (frontier-scale GPU compute + physical lab capex/opex at once) is
  capital-intensive in a way pure software AI labs and pure wet-labs individually are not.
- **Crowded, well-funded, well-connected competitive set** chasing overlapping talent and overlapping
  materials-discovery theses (Lila Sciences, Radical AI, plus incumbents Google DeepMind/GNoME and
  Microsoft MatterGen+Azure Quantum Elements) — see §4 comparison table.
- **Valuation risk relative to public comps:** Contrary Research flags that at a ~$7B ask, Periodic
  trades at a much steeper multiple than public AI-adjacent science comparables (Recursion
  Pharmaceuticals: ~$1.7B market cap on ~$66M revenue; Schrödinger: ~$1.1B market cap on ~$256M 2025
  revenue) — a reminder that Periodic's own revenue is, on current public evidence, far smaller than
  either.
- **No self-serve/API business** means, like Lila, Periodic's trajectory tells this project nothing
  about whether programmatic third-party demand exists — it's built and financed entirely on bespoke
  enterprise deals and one moonshot target.

### 2.10 Relevance to this project
**Closest namesake-level competitor in spirit, but not in business model — more useful as a technical
proof point than a market signal.** Periodic Labs is the sharpest evidence available that frontier AI
labs (ex-OpenAI, ex-DeepMind talent) believe the constraint on AI-driven science is exactly what
CONCEPT.md claims: verified, real-world physical data, not more reasoning capability ("nature as the
reward function" is close to a restatement of this project's own §1-2 argument). That is a strong
outside confirmation of this project's core observation. But Periodic is not a competitor for the
*service* this project wants to build — it doesn't sell lab access, it sells a bespoke intelligence
product built on top of a lab it owns and doesn't share. If Periodic's single-domain, powder-synthesis-
first, deliberately-low-robotics-complexity approach proves out operationally, it's a valuable existence
proof that closed-loop autonomous execution is achievable in 2026 with current robotics — useful
technical validation even though Periodic will never be a customer or a channel for this project. Worth
monitoring whether Periodic's semiconductor/thermal-materials revenue line scales into something that
looks like repeatable, chargeable-by-the-run business — if it does, that's a pricing/packaging data
point this project could learn from even without any direct relationship.

---

## 3. Close sibling: Radical AI (2026 update)

No second Flagship Pioneering "ecosystem company" with an AI-drives-the-lab framing comparable to
Lila's was found in this pass (see §6 Coverage and gaps — not exhaustively searched). Instead, the
clearest close sibling encountered is **Radical AI**, already flagged in W1-graveyard.md — this
section is a 2026 update with substantially more concrete detail than W1 had, found incidentally while
researching Periodic Labs (Contrary Research's own competitive-landscape section named Radical AI as
pursuing "nearly identical full-stack approach" to Periodic).

- **Facility confirmed and dated:** Radical AI is building a **$4M facility in Building 20 at the
  Brooklyn Navy Yard**, New York — announced/celebrated by NY Governor Kathy Hochul in a state economic
  -development press release (late Jan/Feb 2026). Up to **$2M in Excelsior Jobs Program tax credits**
  from Empire State Development is tied to a commitment to create **115 new jobs**. [confirmed: Empire
  State Development press release via esd.ny.gov, and corroborating local/trade coverage (NY YIMBY,
  Brooklyn Paper, Area Development, BKReader), all dated Jan-Feb 2026, found via WebSearch 2026-09-09]
- **Runs/day disclosed — the only company in this file or W1-graveyard.md with a concrete public
  number:** the Brooklyn facility is stated to run **"approximately 100 AI-driven experiments per
  day."** [confirmed as a stated target/design figure in the state press release — this is a company
  or state-relayed claim, not independently audited, but it is a specific, checkable number rather
  than vague "high-throughput" language]
- **Speed claim:** state/company materials claim the lab will "accelerate materials science research
  by up to 370 times compared to traditional methods." [company claim, unverified, textbook marketing
  multiplier — treat with the same skepticism as Lila's unverified discovery claims in §1.7]
- **Government/defense engagement, now confirmed and specific:** Radical AI is named as a **Department
  of Energy partner in the White House "Genesis Mission"** — the same federal program Lila Sciences
  has Phase I awards under (see §1.4) — and separately holds an **Air Force AFWERX contract to develop
  high-entropy alloys for hypersonic flight**. [confirmed: Empire State Development press release,
  2026]
- **This means both Lila and Radical AI are independently confirmed DOE Genesis Mission partners** —
  worth flagging as a pattern: U.S. government science-acceleration programs are already funding
  multiple vertically-integrated "AI + autonomous lab" companies in this exact space, which is either
  a tailwind (validates the category, non-dilutive funding exists) or a crowding signal (the
  government is hedging across several vertically-integrated bets rather than picking one), depending
  on read.
- **Funding (updated):** $55M seed led by RTX Ventures, with NVentures (Nvidia), Noa, Eni, Infinite
  Capital, AlleyCorp participating — this pass's search did not re-surface the "$60M Series A" figure
  W1-graveyard.md reported; treat that figure as unconfirmed this pass (not contradicted, just not
  re-found — see §6).
- **Relevance to this project:** same as Lila/Periodic — vertically integrated, not a self-serve/API
  model, no evidence found of programmatic third-party access. But the disclosed **100 runs/day**
  figure is a genuinely useful external data point for this project's own capacity-planning
  assumptions (§5 of CONCEPT.md's "warm pools vs. cold starts" framing) — it's real-world evidence of
  what a single, well-funded, purpose-built automated materials lab can plausibly throughput in 2026,
  even if Radical AI's own business model doesn't share access to that throughput externally.

---

## 4. Comparison table

| | **Lila Sciences** | **Periodic Labs** | **Radical AI** (sibling) |
|---|---|---|---|
| Founded | ~2022-23 internally (Flagship); public 2025-03 | 2025-05 | 2024 |
| HQ | Cambridge, MA (+ SF, London planned) | Menlo Park, CA | Brooklyn Navy Yard, NY (new facility 2026) |
| Founders / key leaders | von Maltzahn (CEO), Afeyan (Chair), Gibson (Pres.), Church (CSO), Beam (CTO) | Fedus (ex-OpenAI VP Research), Çubuk (ex-DeepMind, GNoME) | Jorge Colindres; Gerbrand Ceder (CSO, ex-LBNL) |
| Total raised (to last confirmed close) | $550M (seed $200M + Series A $350M) | $300M (seed) | $55M (seed) |
| Latest valuation | $8.5B pre-money *in talks*, not confirmed closed (2026-06) | $7-7.5B *in talks/advanced*, not confirmed closed (2026-03/05) | not disclosed post-seed |
| Domain focus | Multi-domain: life sciences, chemistry, materials | Single: materials, superconductors + chip thermal materials | Materials (energy, aerospace, semiconductors, defense) |
| Layer of stack | Vertically integrated (AI + atoms) | Vertically integrated (AI + atoms) | Vertically integrated (AI + atoms) |
| Sells to | Enterprise partners (Catalyst, Creation); DOE Genesis Mission | Enterprise (semiconductor mfrs, early space/defense traction) | DOE Genesis Mission partner; Air Force AFWERX contract |
| Self-serve / API ordering | **None found** | **None found** | **None found** |
| Disclosed physical footprint | 235,500 sq ft Cambridge lease (largest in Greater Boston, Q3 2025) | Menlo Park lab: PVD chambers, cryogenics, robotic workcells, 5,000+ GPU cluster | $4M Brooklyn Navy Yard "Building 20" buildout |
| Runs/day disclosed | **None found** | **None found** | **~100/day** (only disclosed figure in this set) |
| Headcount | 249 (Dec 2025); job-board signal of continued large-scale hiring | 39 (Mar 2026, third-party estimate, stale) | not found this pass |
| Verified output (papers/discoveries, third-party checkable) | **None found** — several company-announced, unpublished discovery claims | **None found** — superconductor goal explicitly "aspirational, not achieved" per Contrary Research | **None found** |
| Strongest external credibility signal | George Church (CSO) individually famous/verifiable | Named scientific advisory board (Shen, Kivelson, Kanatzidis, Bertozzi) individually verifiable | Gerbrand Ceder's LBNL autonomous-lab track record |

**Single biggest shared fact across all three: none sell anything resembling metered, self-serve,
programmatic experiment access.** All three are vertically integrated, enterprise-sales,
own-the-discovery businesses. This is the most load-bearing finding in this file for CONCEPT.md's
central bet (§7-8): as of September 2026, the best-funded players in "AI + autonomous lab" have,
between them, essentially zero public evidence of the specific "AWS-for-verification" / API-callable
business model this project is considering. That's evidence the model is either (a) a genuine open
niche nobody's filled yet, or (b) something these sophisticated, well-capitalized teams have
deliberately avoided for reasons this research did not uncover (IP capture economics being the most
likely, per each company's own stated "keep and license/spin out the discovery" framing) — CONCEPT.md
§7 already names this as the deliberate strategic disagreement to hold.

---

## 5. Corrections to existing research (vs. W1-graveyard.md)

No hard factual contradictions found — W1-graveyard.md's survey-depth notes held up under a deeper
pass. The following are **extensions, resolutions of flagged uncertainty, and one structural nuance**,
not reversals:

1. **Lila Series A was incomplete in W1, not wrong.** W1 reported "a $235M Series A co-led by
   Collective Global and Braidwell at a ~$1.23B valuation" as if that were the final round. It was the
   *initial close* (2025-09-13, confirmed $1.2B valuation). Three weeks later (2025-10-10) Lila
   announced a **$115M extension** with new investors (NVentures, IQT, Analog Devices, Dauntless
   Ventures, Catalio Capital Management, Pennant Investors), bringing the Series A to **$350M total**
   and total capital raised to **$550M**. W1 could not have known this if compiled before/around that
   date — this file supersedes it on this specific figure.
2. **Periodic Labs' "in talks for ~$500M at ~$7B" (W1's caveat: "unconfirmed as closed") is still
   unconfirmed as closed as of this pass**, several months later (last direct evidence: Bloomberg
   2026-03-25 "in deal talks"; Forbes/aggregators 2026-05-07/09 "advanced talks... oversubscribed...
   declined to comment"; one WebSearch-summarized aggregator claims a $7.5B figure was "achieved" by
   June 2026, but no primary close announcement was found to back that, and Contrary Research's own
   research report — dated after March 2026 — still lists it as "not yet confirmed as closed." **Do
   not upgrade this to "closed" without a primary source.** W1's original hedge was correct and should
   stay in place.
3. **New, not-in-W1: the domain periodiclabs.com is a parked/for-sale GoDaddy page, not the company.**
   The real site is **periodic.com**. Minor, but worth flagging so a future pass doesn't cite the wrong
   domain or read a parked page as a company-health signal.
4. **New, not-in-W1: Lila's leadership bench is far deeper than "Flagship ecosystem company" implied**
   — notably **George Church as Chief Scientific Officer**, a globally recognizable genomics figure,
   plus a full named C-suite (von Maltzahn CEO, Gibson President, Beam CTO, Robertson CCO). W1 had no
   individual leadership names for Lila at all.
5. **New, not-in-W1: both Lila and Radical AI are independently confirmed U.S. Department of Energy
   "Genesis Mission" partners.** W1 did not mention the Genesis Mission at all for either company —
   this is a live federal program actively co-funding multiple vertically-integrated players in this
   exact space, and is likely relevant to W7 (safety/dual-use) and W8 (academic access) workstreams
   too.
6. **Radical AI's reported "$60M Series A" (W1) could not be re-confirmed this pass** — not
   contradicted, just not re-surfaced by this pass's searches, which instead found extensive fresh
   detail on a **$4M Brooklyn Navy Yard facility** (Building 20, up to $2M in NY state Excelsior tax
   credits, 115 planned jobs) that is consistent with W1's "45,000-sq-ft Brooklyn Navy Yard facility"
   claim (same location, more specific building/dollar detail, no contradiction) plus new detail: a
   disclosed **~100 experiments/day** target and a named **Air Force AFWERX contract** for high-entropy
   alloys.
7. **Structural nuance on "vertically integrated" (W1's framing, which this file confirms rather than
   corrects):** W1 already correctly tagged Lila and Periodic as vertically integrated with "customer:
   effectively itself." This pass adds the specific mechanism — Lila's "Catalyst" (platform access into
   an existing partner program) and "Creation" (co-development/spinout, IP-sharing) are *enterprise
   partnership* products, and Periodic's "intelligence layer" is a bespoke per-customer engagement —
   neither is a counter-example to W1's framing, both add texture to *how* "vertically integrated, not
   self-serve" actually looks in a term sheet/product sense.

---

## 6. Coverage and gaps

**Routes tried that came up empty or blocked (worth knowing so a future pass doesn't repeat them):**
- Lila's and Periodic's own careers pages (lila.ai/careers, jobs.ashbyhq.com/periodic-labs) are
  client-side-rendered SPAs — WebFetch returned only page shells/headers, no actual job listings.
  Hiring-signal data instead came from (a) job-board aggregators (ZipRecruiter/Indeed/Glassdoor) for
  Lila, noisy but directionally useful, and (b) a single third-party blog's analysis of Periodic's
  Ashby board dated 2026-03-26 — **stale by ~5.5 months relative to this report.** A future pass
  should re-pull both boards with a tool that executes JS, or check them via Google's cache/Wayback
  Machine for a fresher snapshot.
- Bloomberg's own articles for both companies' largest funding stories (Lila $8.5B talks, Periodic
  $7B talks) returned 403s directly — both were relayed only through secondary aggregators
  (Investing.com's republish for Lila; WebSearch's AI summary for Periodic). If these exact figures
  matter for a go/no-go decision, worth a direct Bloomberg subscription check.
- Forbes (Periodic $500M/$7.5B) and TechFundingNews (Periodic $7B) both 403'd; relied on
  letsdatascience.com's summary and Contrary Research's independent corroboration instead.
- One WEF press release (weforum.org, June 2026, "New Technology Pioneers Are Building the
  Infrastructure for the Next Era of AI") surfaced in search and looked like a plausible place to find
  a second Flagship-style sibling or an industry grouping — 403'd on fetch, not chased further under
  the search-call budget for this pass.
- No arXiv-native search tool was available this pass (only PubMed/bioRxiv, which are
  biomedical-focused); Periodic Labs' core domain is physics/materials, which lives on arXiv more than
  PubMed. The one Periodic-affiliated paper found (§2.7) was only reachable because it happened to
  land in a PubMed-indexed physics journal (Communications Physics). **There are likely more
  Periodic-affiliated arXiv preprints this pass did not find** — a direct arxiv.org author-search for
  Ekin Doğuş Çubuk, Liam Fedus, and newer hires (a WebSearch aside surfaced possible Periodic
  affiliations for researchers named "Bahdanau" and "Agarwal" that were not chased down) would be the
  single highest-value follow-up to sharpen §2.7.
- Patent filings (USPTO/WIPO) were not checked for either company — a meaningfully different
  "real output" signal than publications or press claims, and one neither company can easily spin.
  Flagged as the best next independent-verification step for a future pass.

**Unresolved discrepancies, flagged rather than silently picked:**
- **Periodic Labs HQ: Menlo Park vs. San Francisco.** Contrary Research and most aggregated sources
  say Menlo Park, with specific physical-plant detail (PVD chambers, cryogenics) attached to that
  claim. A February 2026 peer-reviewed paper (§2.7) lists co-founder Çubuk's affiliation as "Periodic
  Labs, San Francisco, CA." A low-quality aggregator (startuphub.ai) also says San Francisco. Possibly
  both are true (lab in Menlo Park, office/mailing address in SF) — not resolved this pass.
- **Periodic Labs' large 2026 round: reported "in talks" at $7B (March), "advanced talks" at $7.5B
  with AMP leading (May), and a bare "reached $7.5B" claim from an unspecified aggregator (June) that
  this pass could not trace to a primary close announcement.** Treat as **not confirmed closed** as of
  2026-09-09 — see §5 correction #2. This is the single most important open item if this file is used
  to time any outreach or competitive read.
- **Lila's founding year: 2022 (Contrary Research's "internal merger of two projects") vs. 2023
  (Flagship's own press release language, and most press coverage).** Both cited; not adjudicated.
- A low-quality aggregator (startuphub.ai) reported Periodic's total funding as "$605M" at a "~$1.5B"
  valuation — inconsistent with every better-sourced figure in this file ($300M raised / $1.3B seed
  valuation, pending a $500-2000M round not yet confirmed closed). **Rejected as unreliable and not
  used in §2.5** — flagged here only so it isn't mistakenly re-surfaced and treated as corroboration
  by a future pass.
- Radical AI's "$60M Series A" (per W1-graveyard.md) was not re-confirmed or contradicted this pass —
  simply not re-found.

**Not attempted at all this pass (explicitly out of scope given the ~10-WebSearch budget):**
- Independent LinkedIn/CV cross-checks of any named leadership bio (all leadership detail in this
  file traces to lila.ai, flagshippioneering.com, or Contrary Research's own research — a
  paid-research secondary source, high-quality but not primary).
- A systematic second pass for other Flagship "ecosystem companies" with AI-drives-the-lab framing
  beyond Lila — the skeleton for this file anticipated finding one; none was found, and Radical AI
  (not a Flagship company) was used as the "close sibling" instead, per the task's looser instruction
  to "add any close sibling encountered."
- Direct confirmation of DOE Genesis Mission Phase I award dollar amounts/scope for Lila or Radical
  AI, or independent confirmation of Periodic's claimed semiconductor customer's identity or actual
  paid-revenue figures — all remain single-secondary-source, unnamed, or company-claimed.
- Any interview, podcast transcript, or first-person founder statement was not directly
  read/transcribed in full (a Cognitive Revolution / a16z podcast episode with both Periodic founders
  surfaced in search and looked promising — title only, not fetched this pass).

---

## Sources

**Lila Sciences — primary/company**
- [Lila Sciences — homepage](https://www.lila.ai) — fetched 2026-09-09
- [Lila Sciences — careers page](https://www.lila.ai/careers) — fetched 2026-09-09 (JS-rendered, limited content retrieved)
- [Lila Sciences — Series A close announcement](https://www.lila.ai/news/announcing-the-close-of-our-series-a) — fetched 2026-09-09
- [Flagship Pioneering — Lila Sciences company page](https://www.flagshippioneering.com/companies/lila-sciences) — fetched 2026-09-09
- [Flagship Pioneering — press release unveiling Lila Sciences](https://www.flagshippioneering.com/news/press-release/flagship-pioneering-unveils-lila-sciences-to-build-superintelligence-in-science) — surfaced via WebSearch 2026-09-09, not independently fetched

**Lila Sciences — reporting/secondary**
- [Bloomberg via Investing.com — "Lila Sciences in talks for $2B funding at $8.5B valuation"](https://www.investing.com/news/stock-market-news/lila-sciences-in-talks-for-2b-funding-at-85b-valuation--bloomberg-93CH-4724927) — 2026-06-03, fetched 2026-09-09
- [Bloomberg — "Lila Sciences Said in Talks for Funds at $8.5 Billion Valuation"](https://www.bloomberg.com/news/articles/2026-06-03/lila-sciences-said-in-talks-for-funds-at-8-5-billion-valuation) — 2026-06-03, title/date only (403 on direct fetch)
- [Bloomberg — "AI Unicorn: Lila Sciences Raises $235 Million in Latest Round"](https://www.bloomberg.com/news/articles/2025-09-13/ai-unicorn-lila-sciences-raises-235-million-in-latest-round) — 2025-09-13, via WebSearch summary
- [FierceBiotech — "Lila Sciences adds Nvidia-backed $115M to series A, bringing total haul to $350M"](https://www.fiercebiotech.com/biotech/lila-sciences-adds-115m-series-bringing-total-haul-350m-and-securing-backing-nvidia) — title/headline only (403 on direct fetch), corroborated by lila.ai's own post
- [Contrary Research — "Lila Sciences Business Breakdown & Founding Story"](https://research.contrary.com/company/lila-sciences) — fetched 2026-09-09 (paid-research secondary source; richest single source in this file for Lila leadership, physical footprint, weaknesses)
- Job-board aggregation (ZipRecruiter, Indeed, Glassdoor — Lila Sciences, Cambridge MA) — via WebSearch 2026-09-09, no single canonical URL

**Periodic Labs — primary/company**
- [Periodic Labs — homepage](https://periodic.com) — fetched 2026-09-09 (note: periodiclabs.com is a squatted/parked GoDaddy domain, NOT the company — see §2.4)
- [Periodic Labs — Ashby jobs board](https://jobs.ashbyhq.com/periodic-labs) — attempted 2026-09-09, JS-rendered, only page header retrieved

**Periodic Labs — reporting/secondary**
- [TechCrunch — "Former OpenAI and DeepMind researchers raise whopping $300M seed to automate science"](https://techcrunch.com/2025/09/30/former-openai-and-deepmind-researchers-raise-whopping-300m-seed-to-automate-science/) — 2025-09-30, fetched 2026-09-09
- [a16z — "Investing in Periodic Labs"](https://a16z.com/announcement/investing-in-periodic-labs/) — fetched 2026-09-09
- [Contrary Research — "Periodic Labs Business Breakdown & Founding Story"](https://research.contrary.com/company/periodic-labs) — fetched 2026-09-09 (paid-research secondary source; richest single source in this file for Periodic's business model, physical footprint, weaknesses, competitive landscape)
- [Bloomberg — "AI Science Startup Periodic Labs Is in Deal Talks at About $7 Billion Valuation"](https://www.bloomberg.com/news/articles/2026-03-25/ai-science-startup-periodic-labs-is-in-deal-talks-at-about-7-billion-valuation) — 2026-03-25, title/date only via WebSearch
- [Forbes — "Former OpenAI Researcher To Raise $500 Million For AI Science Startup"](https://www.forbes.com/sites/iainmartin/2026/05/07/former-openai-researcher-to-raise-500-million-for-ai-science-startup/) — 2026-05-07, title/date only (403 on direct fetch)
- [Let's Data Science — "Periodic Labs Seeks $500 Million Science Funding"](https://letsdatascience.com/news/periodic-labs-seeks-500-million-science-funding-c123b746) — fetched 2026-09-09 (note: this source's "Sept 2023" seed date is wrong/typo — corrected to Sept 2025 using better-sourced TechCrunch/Contrary dates)
- [Dealroom — "Periodic Labs eyes $7B valuation, fivefold jump in six months"](https://app.dealroom.co/news/note/periodic-labs-eyes-7b-valuation-fivefold-jump-in-six-months) — title only (403 on direct fetch)
- [pr.ai (Portal of Robotics and AI) — Periodic Labs, Menlo Park thread](https://pr.ai/threads/periodic-labs-inc-menlo-park-california-usa.26785/) — via WebSearch 2026-09-09, HQ corroboration
- [David Song — "Periodic Labs — Hiring Analysis"](https://davidtsong.com/periodic-labs) — fetched 2026-09-09, dated 2026-03-26 (independent blog, methodology not disclosed — treat hiring breakdown as directional, ~5.5 months stale relative to this report)
- [StartupHub.ai — Periodic Labs profile](https://www.startuphub.ai/startups/periodic-labs) — fetched 2026-09-09; **low confidence / likely unreliable** ($605M/$1.5B figures inconsistent with every better source — not used, see §6)

**Periodic Labs — primary scientific literature**
- Sanna, Cerqueira, Cubuk, Errea, Fang. "Search for thermodynamically stable ambient-pressure superconducting hydrides in the GNoME database." *Communications Physics* 9, 94 (2026-02-27). PMID: 41853132. DOI: [10.1038/s42005-026-02552-4](https://doi.org/10.1038/s42005-026-02552-4). According to PubMed (via mcp__plugin_bio-research_pubmed), retrieved 2026-09-09.

**Lila Sciences — primary scientific literature (incidental)**
- Yang, Pinholt, Toppen, et al. "Live-cell imaging of enhancer-promoter dynamics reveals transient contact-driven gene activation." bioRxiv (2026-06-21). PMID: 42367879. DOI: [10.64898/2026.06.21.733446](https://doi.org/10.64898/2026.06.21.733446). Co-author J. Kæstel-Hansen's affiliation lists "Lila Sciences Inc., Cambridge, MA, 02141" — address corroboration only, not a Lila-authored result. According to PubMed (via mcp__plugin_bio-research_pubmed), retrieved 2026-09-09.

**Radical AI (sibling, §3)**
- [Empire State Development — "Governor Hochul Celebrates Radical AI Establishing New York's First Fully Autonomous Materials Science Labs At The Brooklyn Navy Yard"](https://esd.ny.gov/esd-media-center/press-releases/governor-hochul-announces-radical-ai-establishing-new-yorks-first-fully-autonomous-materials) — Jan/Feb 2026, primary state-government source, via WebSearch summary 2026-09-09
- Corroborating trade/local coverage, titles surfaced via WebSearch, not individually fetched: [New York YIMBY](https://newyorkyimby.com/2026/02/radical-ai-to-build-research-lab-at-brooklyn-navy-yard.html), [Brooklyn Paper](https://www.brooklynpaper.com/hochul-radical-ai-lab-brooklyn-navy-yard/), [Area Development](https://www.areadevelopment.com/newsitems/1-28-2026/radical-ai-brooklyn-new-york.shtml), [BKReader](https://www.bkreader.com/business-innovation/radical-ai-opens-nys-first-autonomous-materials-lab-11801540)
- [Dealroom — "Self-Driving Science: How Radical AI Raised $55M..."](https://app.dealroom.co/news/note/self-driving-science-how-radical-ai-raised-55m-to-autonomise-materials-discovery-and-aims-to-build-mars) — carried over from W1-graveyard.md, not re-fetched this pass

**Existing internal research (context, not re-cited per claim)**
- [/home/idof/remote-labs/CONCEPT.md](../../CONCEPT.md) — read in full 2026-09-09, frames this project's central bet against which both companies are judged in §1.10/§2.10/§4
- [/home/idof/remote-labs/research/W1-graveyard.md](../W1-graveyard.md) — read in full 2026-09-09, baseline this file extends and corrects (see §5)
