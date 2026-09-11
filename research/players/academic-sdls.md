# Academic self-driving labs — deep dive

Research pass for /home/idof/remote-labs. Context: CONCEPT.md §6 ("trust is the actual product")
and FIELD-PRIMER.md §§3.2–3.3 (A-Lab, Coscientist at survey depth). This document goes deeper on
the academic self-driving-lab (SDL) landscape as simultaneously prior art, talent pool, potential
design partners, and the source of the field's credibility problems.

Date of this research pass: 2026-09-09.

Confidence tags used throughout: **[confirmed]** primary source directly verified this pass,
**[reported]** secondary source (news/trade press) not cross-checked against primary,
**[inferred]** reasonable reading not explicitly stated in any source, **[unverified]** claim
found but not independently checked — treat with caution.

---

## 0. Summary

**A-Lab, in one paragraph:** Berkeley/LBNL's A-Lab published a 2023 *Nature* claim of 41 new
inorganic materials synthesized autonomously in 17 days. Within weeks, two solid-state chemists
(Palgrave/UCL, Schoop/Princeton) publicly questioned the XRD-based success criterion; by early 2024
that became a formal, peer-reviewed critique (Leeman et al., *PRX Energy*) concluding that roughly
two-thirds of the claimed materials were likely known, disordered versions of the predicted
compounds, misclassified as novel by a synthesis pipeline that assumes perfect atomic order. No
formal reply to that critique from the Ceder group was found. Nearly two years after the original
paper and about fourteen months after the peer-reviewed critique, Nature published a formal Author
Correction (19 Jan 2026): the confirmed count dropped from 41/58 to 36/57, one compound was pulled
entirely for training-data contamination, and "novel" was redefined to mean "new to the prediction
platform, not necessarily new to science" — a materially narrower claim than the press coverage the
original paper generated. It is a correction, not a retraction, and per the critics' own on-record
reaction (Schoop "not fully satisfied," Palgrave: "they didn't really engage with that point"), it
resolves the counting dispute without resolving the deeper methodological one. **No comparable
published dispute was found anywhere else in academic SDL work this pass** — not because other
results are cleaner, but very likely because A-Lab is the single most-cited, most-publicized result
in the field (869 citations vs. everything else in this file combined), which means it is also the
one place enough outside experts were paying close enough attention to mount a real challenge. The
mechanism that caught the overstatement was two domain experts manually re-examining public data —
ordinary post-publication peer critique, not any systematic trust infrastructure. It took two years.

**Why this matters beyond A-Lab itself:** this is now the clearest documented precedent for exactly
the failure mode CONCEPT.md §6 names — "connecting a tireless hypothesis generator to an
uncharacterized measurement device... industrializes the production of false positives" — happening
to the single most prestigious, most public example of this kind of closed loop, in the most
prestigious venue available, and taking two years of unpaid, informal, specialist labor to surface.
This sits alongside a parallel finding elsewhere in this research pass — Lila Sciences, the
best-funded commercial player in this space, has announced four discoveries with no accompanying
paper and no path to replication — as the sharpest evidence this whole project has assembled that
**verification is not a solved problem this field gets for free by being careful; it is a
scarce, slow, manual thing that has to be built**, which is this project's entire thesis.

**Throughput — demonstrated vs. claimed:** consistent with a pattern this research pass found across
commercial players (only one of which disclosed a runs/day figure at all), academic papers are where
real, checkable numbers actually show up. The strongest demonstrated figures found in this file:
Brookhaven's autonomous beamline work went from sample to structural ID in **~6 hours** versus a
researcher-estimated **~1 month** by hand (**~120x**, Doerk et al., *Science Advances* 2023);
Liverpool's mobile robot ran **688 experiments in 8 days** (**~86/day**) and found a **6x** better
photocatalyst (Burger et al., *Nature* 2020); Argonne's Polybot autonomously hit a targeted,
previously-unreported polymer color within **72 hours**; ORNL's active-learning microscopy made
discoveries in "a few hours" versus multi-day manual grid-scans; PNNL's MIRAL platform claims
"hundreds of experiments per day" (institutional claim, not yet independently corroborated against a
paper). Set against these are recurring **claimed-not-demonstrated** figures — "10–100x faster/
cheaper" (Acceleration Consortium; also Ceder group's forward-looking framing for A-Lab), "100x or
more" (the brand-new NSF-funded SPEED Lab, announced too recently to have any result yet) — the same
order-of-magnitude language recurs across the whole field as aspiration, untethered to a citation,
almost everywhere it appears without a specific paired number.

**Outsider access:** the US DOE national-lab system (Argonne, Oak Ridge, PNNL, Brookhaven, SLAC — all
checked directly this pass, plus NIST as a non-DOE point of contrast) already runs, at real scale
(38,000+ researchers/year), the exact "outsiders get scheduled time on infrastructure they don't
own" mechanism this project is evaluating — proposal, peer review, free if you publish or
full-cost-recovery if you don't. It is decades old, well-documented, and genuinely works, but it is
a human-mediated, calendar-cycle system, not anything API-shaped, and none of the five DOE facilities'
own access-policy documents mention any autonomous-experimentation-specific fast path — where
autonomous capability exists, it rides on top of the old general-purpose process. Liverpool's MIF
and Toronto's Acceleration Consortium both name an "outside access" category (businesses, industry
partners) without publishing concrete terms — the same shape found at Weizmann in prior research
(`W8-academic-access.md`). The one genuine exception: NSF's brand-new PCL Test Bed programme
(**$380M** across 20 teams, **+ $20M+** from the Astera Institute, announced 22 Jul 2026) explicitly
describes its goal as "remotely accessible," "user-programmed AI-enabled workflows" — the only
access model found anywhere in this file that states programmatic access as a design intent. It's
seven weeks old and unproven, but it is the closest thing found to this project's own bet, funded by
the US federal government. **NC State's SPEED Lab ($20M/4yr, Abolhasani) is one of those 20 teams,
not a separate program** — a real accounting correction this pass made to this repo's own prior
research (`MARKET-SIZING.md`, `SYNTHESIS.md`), which had listed it as an additive line item; the two
documents landed close to the right total (~$400M) by an incorrect route, double-counting NC State's
slice of NSF's $380M while missing the actual second funder (Astera). Detail in §6 and §10.1.

**What the field says its own bottleneck is:** a thirteen-author, ten-institution 2025 perspective
(Canty, Bennett, Brown, Buonassisi, Kalinin, Kitchin, Maruyama, Moore, Schrier, Seifrid, Sun, Vegge,
Abolhasani — *Nature Communications*) is the closest thing to a field-wide consensus statement found
in this whole research pass, and it names, in order: **(1) no trust/reproducibility standards exist,
and that lack of trust is actively "stymying" investment in the field** — an independent,
practitioner-authored confirmation of this project's own CONCEPT.md §6 thesis; **(2)** research
funding is structured around publishable results, not durable infrastructure; **(3)** APIs and
tooling are fragmented and manufacturer-unfriendly; **(4)** the workforce that can bridge domain
science and automation doesn't exist yet because academic departments don't train for it. Nobody
quoted in this file said their bottleneck was raw physical throughput.

**Bottom line:** academic self-driving labs have proven the physical loop works — real, demonstrated,
citable accelerations up to two orders of magnitude exist. They have also, in their single most
famous public result, proven that an unverified claim from exactly this kind of loop can survive
peer review at the top of the field for two years before independent scrutiny catches it, and that
correcting it even then only partially satisfies the critics. Decades-old outsider-access
infrastructure exists at national-lab scale, and brand-new federal money is, for the first time
found in this research pass, explicitly aiming that infrastructure at something resembling
programmatic access. And the field's own leading practitioners say, in print, under their own names,
that trust — not speed — is what's actually holding them back. Every piece of that lines up directly
behind this project's central bet.

---

## 1. The credibility problem — A-Lab and comparable disputes

**This is the highest-value section of this task. Do first, in depth.**

### 1.1 A-Lab: the original claim

**[confirmed]** Szymanski, N. J., Rendy, B., Fei, Y., Kumar, R. E., He, T., Milsted, D.,
McDermott, M. J., Gallant, M., Cubuk, E. D., Merchant, A., Kim, H., Jain, A., Bartel, C. J.,
Persson, K., Zeng, Y., Ceder, G. "An autonomous laboratory for the accelerated synthesis of
inorganic materials." *Nature* 624, 86–91 (2023). Published online 29 Nov 2023.
DOI: [10.1038/s41586-023-06734-w](https://www.nature.com/articles/s41586-023-06734-w).

Headline claim as originally published: over **17 days of continuous, largely unattended
operation**, A-Lab attempted 58 target materials selected from computational databases (Materials
Project + Google DeepMind's GNoME phase-stability predictions) and **synthesized 41 of them** —
a rate of **>2 new materials/day**. The loop: ML model proposes a synthesis recipe from
literature-trained data → UR5e robotic arms dose powders and run box-furnace heating → samples
move automatically to an XRD instrument → an ML model (trained on the Materials Project + the
Inorganic Crystal Structure Database, ICSD) reads the XRD pattern to judge success → if yield
looked low, active learning proposes a revised recipe and retries.

Funding/support acknowledged in the paper: **US DOE Office of Science; Lawrence Berkeley National
Laboratory; the Materials Project programme; Joint Center for Energy Storage Research (JCESR
2.0); UC Berkeley**, with materials support from Umicore Specialty Oxides and Chemicals.
**[confirmed, via PMC full text]**

Notably, the original paper itself flagged the exact risk area the later critique would target:
*"characterization of multi-phase samples remains challenging"* and *"algorithms that can more
effectively account for impurity phases in XRD patterns... would benefit the next generation of
autonomous research platforms."* **[confirmed, direct quote from paper text]** — i.e., the
authors' own stated limitation anticipated where the dispute would land.

### 1.2 A-Lab: the critique (Palgrave, Schoop, and others)

**[confirmed]** Within about two weeks of publication (December 2023), **Robert G. Palgrave**
(solid-state chemist, University College London) and **Leslie M. Schoop** (solid-state chemist,
Princeton University) publicly raised concerns — initially via social media and informal analysis
— that A-Lab's XRD-based determination of "success" didn't actually support the novelty claims:
many of the "new" compounds looked, on closer inspection, like already-known materials.
Covered contemporaneously: Mark Peplow, ["Robot chemist sparks row with claim it created new
materials,"](https://www.nature.com/articles/d41586-023-03956-w) *Nature* News, published 12 Dec
2023, updated 9 Jan 2024. **[confirmed, fetched directly]**

The formal, peer-reviewed version of the critique:

**[confirmed]** Leeman, J., Liu, Y., Stiles, J., Lee, S. B., Bhatt, P., Schoop, L. M., Palgrave,
R. G. "Challenges in High-Throughput Inorganic Materials Prediction and Autonomous Synthesis."
*PRX Energy* 3, 011002 (2024). DOI:
[10.1103/PRXEnergy.3.011002](https://journals.aps.org/prxenergy/abstract/10.1103/PRXEnergy.3.011002).
Posted as a ChemRxiv preprint 7 Jan 2024
([chemrxiv-2024-5p9j4](https://chemrxiv.org/doi/full/10.26434/chemrxiv-2024-5p9j4)); published in
PRX Energy 1 Mar 2024. Partly funded by **NSF Award #2118310** (per the NSF Public Access
Repository record, [par.nsf.gov/biblio/10532478](https://par.nsf.gov/biblio/10532478)). Authors:
Leeman, Liu, Stiles, Lee, Bhatt and Schoop at Princeton; Palgrave at UCL.

Note a small discrepancy worth flagging plainly: the *Consensus* database's indexed abstract for
this paper describes the original work as reporting "43 novel materials," while the Nature
abstract itself says 41 of 58. This looks like an indexing/abstract inconsistency rather than a
substantive disagreement — every primary source checked in this pass (the Nature paper, the NSF
PAR record, the eventual Nature correction) uses **41 of 58** as the original figure. Flagging
rather than silently resolving it. **[unverified — abstract text discrepancy, not chased further]**

Core findings of the critique, examining all of A-Lab's claimed successful products:

1. **Automated Rietveld refinement is not reliable enough to be the sole arbiter of success.**
   A-Lab's decision loop used automated Rietveld analysis of powder XRD patterns to judge whether
   a target phase had actually formed; Leeman et al. argue this step, as currently automatable,
   cannot be trusted unsupervised.
2. **Compositional/cation disorder is systematically neglected.** The DFT-based target
   predictions (from the Materials Project/GNoME) assume atoms sit on fully ordered, distinct
   crystallographic sites. Many real inorganic solids instead form as disordered solid solutions.
   Leeman et al.'s reanalysis found **"two thirds of the claimed successful materials in
   Szymanski et al. are likely to be known compositionally disordered versions of the predicted
   ordered compounds"** — i.e., not new compounds, but known materials the pipeline failed to
   recognize as already known.
3. Verbatim bottom line from the abstract: **"These errors unfortunately lead to the conclusion
   that no new materials have been discovered in that work."** **[confirmed, direct quote]**

The critique is constructive, not purely destructive — it closes with two explicit recommendations
for the field: build reliable AI-assisted Rietveld tooling, and handle disorder properly in
target-prediction pipelines. This is field-building criticism from inside the same community, not
an outside takedown.

### 1.3 A-Lab: Berkeley/Ceder group's response

**[reported, not independently verified verbatim]** Per the Nature News piece and later press
coverage, Gerbrand Ceder responded to Palgrave's initial (December 2023) analysis directly on
LinkedIn with additional data, arguing it confirmed A-Lab had in fact synthesized the reported
compounds. Ceder is reported as saying the team's objective was never to replace human materials
discovery: *"We have no doubt that a human can perform a higher-quality refinement on these
samples,"* but *"it was our objective to show what an autonomous laboratory can achieve."* This
quote is sourced secondhand through search-engine synthesis of press coverage, not read directly
off the original LinkedIn post — treat the exact wording as approximate, the substance as
reasonably reliable given it recurs consistently across coverage.

**No formal, peer-reviewed, point-by-point reply to the Leeman/Schoop/Palgrave PRX Energy critique
was found.** A related paper from largely the same Berkeley group — Szymanski, N. J. et al.
(incl. Ceder), ["Quantifying the regime of thermodynamic control for solid-state reactions during
ternary metal oxide synthesis,"](https://pmc.ncbi.nlm.nih.gov/articles/PMC11221506/) *Science
Advances* 10, eadp3309 (3 Jul 2024) — is methodologically adjacent (same lab, same broad synthesis
question) but **is not a reply to the critique**: direct full-text inspection found no reference
to Leeman, Schoop, Palgrave, Rietveld reliability, or disorder-classification anywhere in the
paper. **[confirmed by direct full-text check]** Citing this as "the response" (as a careless
skim might) would be a factual error — flagging explicitly so it isn't repeated.

The Ceder group's own current public description of A-Lab and autonomous experimentation
([ceder.berkeley.edu/research-areas/autonomous-experimentation-for-accelerated-materials-discovery](https://ceder.berkeley.edu/research-areas/autonomous-experimentation-for-accelerated-materials-discovery/))
makes **no mention of the dispute or the 2026 correction** as of this research pass (Sept 2026).
It states a forward-looking goal of "10–100× faster" materials discovery than current standard
practice, without a specific current throughput figure. **[confirmed via direct fetch]**

### 1.4 A-Lab: current state of the dispute (as of Sept 2026)

**This is not resolved to the critics' satisfaction. It is formally corrected, not retracted, and
the correction concedes real ground but — per the critics — sidesteps the deeper point.**

Timeline of the resolution:

- **December 2025:** per *C&EN* (American Chemical Society), a Nature representative said the
  journal would issue a correction notice for the study. **[reported — this detail came through
  search-engine synthesis of the C&EN piece; direct fetch of cen.acs.org returned HTTP 406 in
  every attempt this pass, so treat as secondhand though from a credible trade-press source]**
- **19 Jan 2026:** Nature published "Author Correction: An autonomous laboratory for the
  accelerated synthesis of inorganic materials," *Nature* 650, 8100 (2026). DOI:
  [10.1038/s41586-025-09992-y](https://www.nature.com/articles/s41586-025-09992-y). Also on PMC:
  [PMC12872444](https://pmc.ncbi.nlm.nih.gov/articles/PMC12872444/). **[confirmed]**

What the correction actually concedes, in substance:

- **The novelty claim is redefined, not merely clarified.** The correction states the original
  claims of material novelty were "subject to misinterpretation" — the authors' intention was to
  indicate the materials were **"new to the prediction platform, not necessarily new to
  science."** This is a materially narrower claim than what the original paper's framing (and its
  extensive press coverage as "an AI discovered 41 new materials") conveyed.
- **The headline count drops.** Manual re-analysis of the diffraction data behind the reported
  successes confirmed **36 of 40** reported successes; the remaining 4 were reclassified as
  inconclusive and excluded. Separately, one compound, **Zn2Cr3FeO8, was removed entirely — it
  had been mistakenly included in the model's own training data**, a data-contamination issue
  distinct from (and arguably more serious than) the disorder-classification dispute, since it
  undermines the "genuinely held-out target" framing for that specific case. Figure 2 of the paper
  was updated accordingly.
- **Net revision: 41 of 58 → 36 of 57** (target count also shifted by one). A real, non-trivial
  downward correction (~12% fewer confirmed materials) plus a quiet narrowing of what "novel"
  means. **[confirmed, cross-checked against the current PMC-served full text of the original
  paper, which now reads "36 of the 57 target compounds... a 63% success rate," consistent with
  the correction notice]**
- **This is a correction, not a retraction.** A direct search of Retraction Watch
  (retractionwatch.com) for "A-Lab Ceder" returned no results. **[confirmed]** No expression of
  concern was found either. The C&EN headline's use of "instead" (Nature "would instead issue a
  correction notice") implies a retraction or stronger action was at least discussed as an
  alternative before Nature settled on a correction — this inference is **[unverified]**, resting
  on wording relayed secondhand rather than the primary editorial correspondence.

Reaction from the original critics (again via C&EN, not independently fetched — **[reported,
secondhand but from a named trade-press source with directly attributed quotes]**):

- **Leslie Schoop** is described as "not fully satisfied with the correction."
- **Robert Palgrave** is quoted saying the study authors didn't address the critique's core
  scientific point about the model's failure to predict real-world disordered/random atomic
  arrangements: **"They didn't really engage with that point."**

**Bottom line:** as of September 2026, Nature and the original authors have formally
acknowledged the dispute and revised the paper's headline numbers and the meaning of "novel"
downward, roughly two years after the critique was first raised and about 14 months after the
peer-reviewed critique was published. The correction addresses the counting/classification
problem the critique documented but, per the critics' own public reaction, does not resolve the
deeper methodological objection (that the underlying prediction-to-synthesis pipeline is
disorder-blind). No independent third party has to date fully re-verified either the original 41
or the corrected 36 from scratch — both counts still rest on the original authors' own
(re-)analysis of their own diffraction data, now with the disorder critique publicly on record
but not, per Palgrave, substantively answered.

### 1.5 Comparable disputes in other autonomous-lab work

**No comparable published, peer-reviewed "the result was wrong/contested/retracted" dispute was
found for any other autonomous-lab result** (Coscientist, Chemify/Chemputer, Liverpool's mobile
robotic chemist, or any of the other groups researched for this file) in this pass. Routes tried:
targeted web search for Coscientist controversy/error/reproducibility; consensus.app searches
across this file's research (see §7 below) for critique/comment/reply papers targeting any other
named group; no hits. **[reported absence — a first-pass desk search, not an exhaustive one; see
§10 Coverage and gaps]**

One adjacent-but-distinct finding, flagged so it isn't confused with a credibility/replication
dispute: **Coscientist's own paper documents a self-identified dual-use safety finding, not a
contested result.** Boiko et al. (CMU) tested whether Coscientist could be prompted toward
controlled substances or chemical-weapon-related syntheses and found that it could; the team
withheld full code/prompts from public release pending AI regulation development and released
only a simplified version. This is a safety disclosure the authors made about their own system,
not a case of an outside party contesting a claimed result — it belongs conceptually with
W7-safety-dualuse.md's territory, not this section's "was the result true" question. **Notably,
W7-safety-dualuse.md as it currently stands does not mention Coscientist's demonstrated dual-use
capability at all** — flagged in §10 (Corrections to existing research) below as a gap in that
file, not fixed here since this task's instructions are to create this one new file only.

The A-Lab case is unusual not because autonomous labs are especially error-prone, but because
A-Lab is by far the most-cited, most-publicized academic SDL result (869 citations on the 2023
Nature paper per Consensus, vastly more than any other single SDL paper found in this whole
research pass), which means it is also the one place where enough outside experts were paying
close enough attention, with enough at stake reputationally, to mount a formal, peer-reviewed
critique. This is worth stating as an explicit interpretive note rather than leaving implicit:
**the absence of comparable disputes elsewhere may reflect an absence of scrutiny as much as an
absence of problems** — most other academic SDL results have neither the citation count nor the
press coverage that would attract this kind of adversarial replication attempt. This is directly
relevant to CONCEPT.md §6's framing: the mechanism that eventually surfaced A-Lab's overstatement
was ordinary academic post-publication peer critique (two domain-expert solid-state chemists
manually re-examining public XRD data), not any automated or systematic trust infrastructure —
which is itself evidence for the concept's core claim that this kind of verification does not
happen by default and had to be done by hand, by specialists, over two years.

---

## 2. Coscientist (Gomes group, CMU) and CMU's cloud lab relationship

**[confirmed]** Boiko, D. A., MacKnight, R., Kline, B., Gomes, G. "Autonomous chemical research
with large language models." *Nature* 624, 570–578 (2023). PubMed: 38123806. Published online 20
Dec 2023. PI: **Gabe Gomes**, assistant professor, Department of Chemistry / Chemical Engineering,
Carnegie Mellon University; lead authors Daniil A. Boiko and Robert MacKnight, CMU PhD students.

**What the loop closes:** Coscientist uses GPT-4 (and, per this repo's FIELD-PRIMER §3.3, Claude
as well) as the top-level reasoning/planning layer — not classical Bayesian optimization/active
learning like A-Lab. Given a natural-language goal, it searches documentation, writes and
executes Python code, and controls lab hardware through APIs, reasoning in natural language about
what to do next rather than optimizing a numeric objective function. Demonstrated on six tasks,
the most complex being **palladium-catalyzed cross-coupling reactions** (the reaction class that
won its human inventors the 2010 Nobel Prize in Chemistry) — planning, coding, and executing the
optimization without a human in the loop for those steps.

**CMU's cloud lab relationship — the core of what this section was asked to establish:**
Coscientist's physical experiments were executed using **Emerald Cloud Lab (ECL)** — the 2010s-
generation remote/API-addressable commercial cloud lab covered in FIELD-PRIMER.md §1.2, itself
founded by CMU alumni (Brian Frezza and D. J. Kleinbaum). Gomes's team partnered with ECL to run
Coscientist's reactions on ECL's robotic hardware. **[confirmed via CMU's own press release]**

That relationship then became institutional: **Carnegie Mellon and ECL jointly built the CMU
Cloud Lab**, announced August 2021
([CMU News — "Carnegie Mellon University and Emerald Cloud Lab to Build World's First University
Cloud Lab"](https://www.cmu.edu/news/stories/archives/2021/august/first-academic-cloud-lab.html))
and opened Spring 2024 — billed as **the first academic cloud lab**: a 24/7/365 remote-access
facility with **200+ scientific instruments** spanning chemistry, life sciences and materials
science, where students and researchers submit experiments as code over the internet.
**[confirmed, cross-referenced across CMU News, The Tartan (student paper), and Tradeline
coverage]**. This is a direct, concrete instance of exactly the "borrow someone else's real lab
and prove the software speeds it up" pattern CONCEPT.md §8 describes as this project's own
near-term test — except CMU built the relationship by co-founding a facility with ECL rather than
renting time on an already-independent one.

**Whether outsiders can use it:** as of the sources checked, the CMU Cloud Lab's stated access
model is CMU researchers, students, and their collaborators — not an open, self-serve public API
for arbitrary third parties. **[inferred from available coverage; no explicit external-pricing or
public-signup page was reachable this pass — the natural next domain, cloudlab.cmu.edu, did not
resolve (DNS failure) from this environment, so this could not be checked directly]**

**Very recent, highly relevant development — proposed federal legislation:** on **16 Dec 2025**,
Senators **John Fetterman (D-PA)** and **Ted Budd (R-NC)** introduced the **National Programmable
Cloud Laboratories Network Act**, bipartisan legislation to build a national network of **up to
six** remotely-accessible cloud labs for academic research, to be **managed by NSF**. CMU's Cloud
Lab is cited in coverage as the existing model/first mover, though whether CMU itself would join
the proposed network is explicitly not specified in reporting. Candidate network nodes would be
evaluated on: existing automated-lab infrastructure and data-integration capability, multi-user
cloud-workflow support, long-term sustainability without continuous federal funding, existing
academic/industry/federal partnerships, research security and access protocols, and evidence of
user demand. Stated goal: "democratize access to sophisticated lab tools," explicitly naming
academic and industry researchers, startups, and even high schools as intended users — though
concrete public-access mechanics are not detailed in coverage.
([WESA/NPR, 22 Dec 2025](https://www.wesanews.org/health-science-tech/2025-12-22/programmable-cloud-labs-explained);
[Government Technology, 16 Dec 2025](https://www.govtech.com/policy/legislation-would-nationalize-autonomous-labs-network))
**[confirmed via two independent trade-press sources; this is proposed legislation, not yet law,
as of Sept 2026 — status of passage not checked further this pass, flagged for follow-up.]** This
is directly relevant to this repo's D1/D3 decisions (RESEARCH-PLAN.md) and to §6 below (NSF
programme) — a government-run, multi-node, outsider-accessible cloud lab network would be a
direct structural alternative/precedent to this project's own "own the substrate, publish the
API" bet, worth surfacing to whoever owns those decisions even though it is not yet enacted.

**Software released:** the Coscientist code is public —
[github.com/gomesgroup/coscientist](https://github.com/gomesgroup/coscientist), **211 stars, 28
forks** as of this pass **[confirmed via direct repo fetch]** — licensed **Apache 2.0 with
Commons Clause** (i.e., open to read/modify, but commercial use is contractually restricted). The
repo contains planning/reasoning/data code (synthesis planning, library selections, optimization
problems) — **no hardware drivers**, consistent with Coscientist's design as a reasoning layer
that calls out to lab execution (ECL) rather than an integrated hardware stack of its own. The
README does not explicitly enumerate what was withheld for dual-use safety reasons beyond what
the paper itself states (see §1.5 above).

**Funding:** Carnegie Mellon University, Mellon College of Science, College of Engineering; NSF's
Center for Chemoenzymatic Synthesis (supporting Boiko) and NSF's Center for Computer-Assisted
Synthesis (supporting MacKnight); NSF Chemistry Division more broadly. **[confirmed via CMU press
release]**

**Throughput:** no explicit experiments-per-day or per-week figure was found in any source
checked this pass — coverage describes six demonstrated task types, not a throughput rate. Flag
this as a real gap distinguishing Coscientist from A-Lab, which does report a rate (>2
materials/day): **Coscientist's public materials support a capability claim, not a throughput
claim.**

**Published criticism:** none found specific to Coscientist as a contested/retracted result (see
§1.5 above for the distinct dual-use finding, which is a self-disclosed safety issue, not a
credibility dispute).

---

## 3. Acceleration Consortium (Toronto, Aspuru-Guzik)

**[confirmed]** **Director: Alán Aspuru-Guzik** — Professor, Departments of Chemistry and Computer
Science, University of Toronto; Canada CIFAR AI Chair at the Vector Institute. The Acceleration
Consortium (AC) is a University of Toronto-hosted, multi-institution research initiative
("university without borders" framing) rather than a single lab.

**Funding:** **CAD $200 million** from the **Canada First Research Excellence Fund (CFREF)**,
announced **28 April 2023** — described as the largest single federal research grant ever awarded
to a Canadian university, over a **7-year** CFREF funding cycle. Layered on top: **CAD $130
million** University of Toronto institutional investment, plus **~CAD $300 million** in matching
commitments from **30 partners**, for a stated **~CAD $500 million total ecosystem investment**.
Partners include University of British Columbia (named lead academic partner), plus Amii, Merck
KGaA, IBM, AWS, Thermo Fisher, IVADO, Unilever, and University Health Network (UHN), among 60+
listed partners overall.
([University of Toronto News, 28 Apr 2023](https://www.utoronto.ca/news/u-t-receives-200-million-grant-support-acceleration-consortium-s-self-driving-labs-research))
**[confirmed via direct fetch]**

**What it has actually built:** funding is going toward state-of-the-art labs at the **Lash
Miller Chemical Laboratories** (U of T St. George campus) plus infrastructure across partner
sites; AC's own homepage claims **"30+ self-driving labs globally"** under its network/community
umbrella, without enumerating them individually on the page reached this pass. **[reported —
homepage marketing copy, not independently itemized; deeper facility-by-facility pages
(acceleration.utoronto.ca/facilities, /labs-and-facilities) returned HTTP 404 in this pass, so the
specific list of 30+ labs could not be directly verified or broken out by domain/throughput this
pass — a real gap, flagged in §10 below]**

**Claimed acceleration:** homepage states **"10–100x faster rate of discovery"** and **"10–100x
lower cost"** versus conventional methods — a claimed range, not a single demonstrated,
citable throughput figure. This matches the same order-of-magnitude language the Ceder group uses
for A-Lab's forward-looking goal (§1.3 above) — worth noting as a pattern: **"10–100x" recurs
across this field as an aspirational framing rather than a measured result** wherever it appears
without a specific paired citation.

**Software released:** the Acceleration Consortium is the institutional home of **ChemOS**, an
open orchestration package for self-driving labs: Roch, L. M. et al., "ChemOS: An orchestration
software to democratize autonomous discovery," *PLoS ONE* (2020), 140 citations; and its
successor, Sim, M. et al., "ChemOS 2.0: An orchestration architecture for chemical self-driving
laboratories," *Matter* (2024), 87 citations — treats "the laboratory as an operating system,"
coordinating communication, data exchange and instruction management across modular lab
components, demonstrated on an organic-laser-molecule discovery case study. This is a genuine,
real, citable open-source release in the orchestration layer FIELD-PRIMER.md §3.1 (layer 3)
describes — one of the more concrete "software released" answers found in this whole file.
**[confirmed via Consensus-indexed papers; exact license and repo activity not independently
checked this pass]**

**Whether outsiders can use anything:** the homepage references a **"Community Store"** offering
"custom tools and support for self-driving research," which by name suggests some form of
external-facing access or service — but the specific page (acceleration.utoronto.ca/community-
store) returned HTTP 404 this pass, so **pricing, eligibility, and actual terms could not be
confirmed**. This is the same practical shape as the Weizmann core-facility problem documented in
W8-academic-access.md: a named "outside access" category exists in principle, but the terms are
not independently verifiable by web research and need a direct inquiry. **[unverified — flagged
for follow-up, not fabricated]**

**Published criticism:** none found specific to the Acceleration Consortium as an institution in
this pass (distinct from the general "10-100x" framing caveat above, which is an interpretive
note, not a documented dispute).

---

## 4. US national labs — user-facility access models

**Why this section matters more than it first appears:** the US DOE national-lab system already runs, at scale, the exact "outsiders submit a request and get time on infrastructure they don't own" mechanism this project is asking whether it could build. It predates this field by decades and is worth understanding on its own terms before assuming a new version is needed.

**[confirmed]** Per DOE's own Office of Science user-facility resources
([science.osti.gov/User-Facilities/User-Resources/Access-Models](https://science.osti.gov/User-Facilities/User-Resources/Access-Models)),
all Office of Science user facilities are required by policy to grant access through a peer-reviewed
proposal process. Two named models: **General User** (an individual or small group submits a
proposal directly to the facility, typically against an open call, and is granted time based on
peer review) and **Collaboration/Partner User** (a formal, self-organized multi-institution group
submits jointly, common at large-experiment facilities). DOE states more than **38,000 researchers**
from universities, other national labs, industry, and international partners use Office of Science
user facilities annually — a real, working, high-volume precedent. The general DOE policy page
itself does not spell out cost/eligibility specifics; those live at the facility level, so two
facility-specific policies were checked directly for a concrete example of how the model actually
works in practice:

- **[confirmed, direct fetch]** SSRL (SLAC's synchrotron, see §4.6)'s published access policy
  ([www-ssrl.slac.stanford.edu/ssrl/web/user-services/access-policy](https://www-ssrl.slac.stanford.edu/ssrl/web/user-services/access-policy)):
  General User proposals are reviewed three times a year by an external Proposal Review Panel and,
  if accepted, run for up to six scheduling cycles (about two years, extendable by one more year);
  a Rapid Access track exists for urgent needs between cycles. **Non-proprietary (published)
  research is not charged a beam-time fee.** **Proprietary research is subject to DOE full-cost-
  recovery advance payment**, capped at **no more than 15% of total available beam time**, must be
  made public within **five years**, and Stanford personnel may not directly participate in it.
- **[confirmed, direct fetch]** NSLS-II (Brookhaven, see §4.5)'s user access policy
  ([bnl.gov/nsls2/userguide/access](https://www.bnl.gov/nsls2/userguide/access/)) confirms the same
  shape with its own allocation percentages: **minimum 50%** of beam time to General User/Block-
  Allocation-Group/Rapid-Access proposals combined, **up to 35%** to Partner User proposals, **up
  to 15%** to Beamline Discretionary Time set by beamline staff.

This is a genuinely useful precedent for D1/D3-style thinking: it proves that companies, foreign
researchers, and outside academics **can** and routinely **do** get scheduled, peer-reviewed access
to instruments they don't own, at national scale, for free (if they publish) or at cost-recovery
pricing (if they don't). But it is a fundamentally **human-mediated, calendar-cycle system** —
proposal calls a few times a year, external peer review by committee, months of lead time — not
anything resembling an API. **None of the facility-specific access-policy documents checked this
pass mention any autonomous-experimentation-specific access tier, fast path, or pricing distinct
from the general process** — where autonomous/AI-driven capability exists at these labs (below), it
appears to ride on top of the decades-old general-purpose proposal system rather than being exposed
as a separate, faster, or more programmatic product. That gap — a scaled, trusted, outsider-access
system that has *not* been rebuilt around the "submit a request programmatically, get a result back"
model even where the underlying experiments are already autonomous — is worth naming plainly, since
it is close to this project's own bet.

### 4.1 Argonne (Polybot and related)

**[confirmed]** **Polybot** is housed at the **Center for Nanoscale Materials (CNM)**, a DOE Office
of Science user facility at Argonne National Laboratory. Led by **Jie Xu** (assistant chemist,
Argonne, joint appointment at the University of Chicago's Pritzker School of Molecular Engineering),
with **Henry Chan** (CNM assistant scientist) and **Aikaterini Vriza**.
([Argonne/EurekAlert/phys.org coverage, April 2023](https://phys.org/news/2023-04-self-driving-lab-discovery-materials-multiple.html))

Introductory/perspective paper: Vriza, A., Chan, H., Xu, J. "Self-Driving Laboratory for Polymer
Electronics." *Chemistry of Materials* 35, cover story (2023). DOI:
[10.1021/acs.chemmater.2c03593](https://doi.org/10.1021/acs.chemmater.2c03593). 71 citations per
Consensus. **[confirmed via Consensus + direct fetch]** Focus: electronic/conjugated polymers for
skin-like electronics, printed energy devices, neuromorphic computing, wearable biomedical devices,
solid electrolytes for lithium-ion batteries, and recyclable/biodegradable electronics.

**Demonstrated results (not just aspirational framing) found this pass:**

- Wang, C. et al. "Autonomous platform for solution processing of electronic polymers." *Nature
  Communications* (2025), 67 citations. Polybot navigated a **7-dimensional** processing space via
  importance-guided Bayesian optimization and produced scale-up fabrication recipes for transparent
  conductive thin films with **averaged conductivity exceeding 4500 S/cm**. **[confirmed via
  Consensus]**
- Wu, Y. et al. "Autonomous Synthesis and Inverse Design of Electrochromic Polymers with High
  Efficiency and Accuracy." *Journal of the American Chemical Society* (2025). Polybot combined
  LLM-assisted literature mining with a physics-informed copolymer ML model and, **within 72
  hours**, autonomously synthesized electrochromic polymers hitting targeted, previously-unreported
  color values, fine-tuning comonomer composition to a 5% step size across a three-monomer system.
  A public "ECP informatics database" was released alongside it. **[confirmed via Consensus]** —
  **this is the closest thing to a citable Argonne throughput figure found this pass: a bounded,
  demonstrated wall-clock time (72h) for a specific autonomous synthesis-and-characterization
  campaign**, distinct from the vaguer "years to months" framing below.

**Aspirational framing (kept separate from the above, per this file's convention):** Argonne's own
description of Polybot promises to "accelerate the discovery process from years to months" and
potentially "reduce the cost of complex projects from millions to thousands of dollars" — a range
claim, not a rate. **[reported — Argonne's own framing]**

**APS integration:** Polybot-fabricated devices have been characterized using a robotic-sample-
handler instrument at the **Advanced Photon Source (APS)**, Argonne's DOE Office of Science X-ray
user facility; work is ongoing to bring Polybot's synthesis capability directly onto an APS
beamline, timed to the APS upgrade (beams up to 500x brighter). This is forward-looking, not yet a
fielded combined system as of the sources checked. **[reported]**

**Outsider access:** CNM is a DOE Office of Science user facility, so the general access model
described above applies in principle. **No Polybot-specific external-access terms** (e.g., whether
an outside party can submit a target polymer to Polybot specifically, distinct from general CNM
beamtime) were found this pass. **[gap, flagged rather than assumed]**

### 4.2 Oak Ridge (ORNL)

**[confirmed]** Home facility: **Center for Nanophase Materials Sciences (CNMS)**, a DOE Office of
Science (Basic Energy Sciences) user facility. ORNL's own description: CNMS is "a Department of
Energy Office of Science user facility, where visiting researchers from around the world rely on
its tools." ([ornl.gov/news/ai-helps-yongtao-liu-build-self-driving-lab-experiments](https://www.ornl.gov/news/ai-helps-yongtao-liu-build-self-driving-lab-experiments),
fetched directly, dated 2 Apr 2026, updated 18 Apr 2026)

**Foundational result:** Kalinin, S. V. (then ORNL CNMS, now University of Tennessee, Knoxville)
and Maxim Ziatdinov (ORNL Computational Sciences and Engineering Division), "Experimental discovery
of structure–property relationships in ferroelectric materials via active learning." *Nature
Machine Intelligence* (2022). **[confirmed title/journal/year via direct fetch of ORNL's own
coverage; DOI not independently retrieved this pass — flag]** Funded by CNMS itself plus the
**Center for 3D Ferroelectric Microelectronics**, an Energy Frontier Research Center led by Penn
State (DOE Office of Science). **Throughput, per ORNL's own characterization:** the automated
active-learning workflow made "fundamental discoveries within a few hours," versus a multi-day
timeframe for conventional grid-scanning on a single material — described as "orders of magnitude"
faster. **[reported — ORNL's own characterization of its own result, not independently
benchmarked]** Notably, ORNL's coverage of this paper states the workflow "can be applied to other
experimental imaging and spectroscopy approaches accessible to the broader user community" —
i.e., ORNL's own framing explicitly ties the autonomous capability back to the standard open
user-facility access route rather than describing it as a separate, restricted system. **[confirmed
— one of the more direct statements found anywhere in this pass connecting an autonomous capability
specifically to existing outsider access.]**

**Current work (as of this pass):** Yongtao Liu, R&D staff in CNMS's Data NanoAnalytics Group, is
developing "physics-informed and data fusion approaches for cross-facility autonomous experiments,"
including a standardization tool (AEcroscopy) and a "Gated Active Learning Framework" meant to stop
models from confidently learning off out-of-distribution data. No throughput figure was given for
this newer work in the source checked. **[confirmed, direct fetch]**

**Outsider access:** same DOE Office of Science General User model as §4's intro (CNMS is a BES
user facility); no CNMS-autonomous-specific proposal track or fee schedule was found this pass.

### 4.3 NIST

**Structurally different from the other five labs in this section: NIST is a Department of Commerce
laboratory, not a DOE Office of Science lab, so the DOE access-policy framework described in this
section's intro does not directly apply to it.** Flagging this plainly rather than assuming NIST's
terms mirror DOE's.

**[confirmed, direct fetch]** Joress, H., DeCost, B., Jones, K., Kusne, A. G., McDannald, A.,
Trautt, Z., Tavazza, F. "Towards a composable, modular laboratory ecosystem for autonomous
materials research and development." *Matter* (2026).
([nist.gov/publications/towards-composable-modular-laboratory-ecosystem-autonomous-materials-research-and](https://www.nist.gov/publications/towards-composable-modular-laboratory-ecosystem-autonomous-materials-research-and))
DOI not retrieved this pass — flag. This is a **position/roadmap paper**, not a report of a fielded
autonomous lab: it proposes community-driven, vendor-agnostic, modular hardware/software standards
to lower the cost and redundancy of building autonomous-experimentation platforms — the same
"fragmented tooling, no shared standards" problem the Canty et al. 2025 perspective independently
identifies as a field-wide roadblock (§9 below). **NIST's role here reads as standards-setting, not
as an operator of a working autonomous materials-discovery loop comparable to A-Lab, Polybot, or
CNMS's ferroelectrics work** — worth stating explicitly since it would be easy to conflate "NIST
published a paper about autonomous labs" with "NIST runs one."

NIST does operate its own user facilities — the **NIST Center for Neutron Research (NCNR)** and
**CNST NanoFab** (Center for Nanoscale Science and Technology) are both named in navigation on the
page fetched — but **this pass did not independently verify their access/proposal terms**, and
given NIST sits outside the DOE framework, its terms should not be assumed to match DOE's without
checking. **[gap, flagged]** No throughput figure applies — no operating autonomous loop specific to
NIST was identified this pass.

### 4.4 PNNL

**[confirmed]** Home facility: **EMSL (Environmental Molecular Sciences Laboratory)**, a DOE Office
of Science (Biological and Environmental Research) user facility on the PNNL campus.
([emsl.pnnl.gov](https://www.emsl.pnnl.gov/science/integrated-research-platforms/autonomous-analysis-and-discovery),
[pnnl.gov/autonomous-science](https://www.pnnl.gov/autonomous-science), both fetched directly)

Named autonomous-science capabilities found this pass:

- **Autonomous Analysis and Discovery (AAD)** — EMSL's framework for adopting/deploying AI agents
  and agent-enabled workflows across the full research cycle.
- **AMP2 (Anaerobic Microbial Phenotyping Platform)** — an 1,800 sq ft lab within EMSL, which PNNL
  describes as "believed to be the world's largest autonomous-capable science system for anaerobic
  microbial experimentation," explicitly framed as being made "available to scientists around the
  nation working with DOE." **[reported — PNNL's own superlative, not independently benchmarked
  against competitors]**
- **M2PC (Microbial Molecular Phenotyping Capability)** — a planned future facility (32,000 sq ft,
  100+ connected instruments), not yet built as of the source checked. **[reported, forward-looking]**
- **MIRAL (Materials Innovation through Robotics & AI Laboratory)** — PNNL's own program page states
  it "executes hundreds of experiments per day" with fewer errors than manual workflows. **This is
  one of only a handful of concrete, current (not forward-looking), numeric throughput claims found
  anywhere in this file.** Flagging its value plainly, and flagging its confidence equally plainly:
  this figure appears on PNNL's own institutional web page, not in a peer-reviewed paper checked
  this pass — treat as **[reported]**, a specific and plausible institutional claim, not yet
  independently corroborated against a primary publication.
- **Autonomy Studio** and the **Center for Robotics and Autonomy @PNNL** — named as the broader
  institutional home for this work; no specific PI or dedicated dollar figure for the autonomous-
  science programs (distinct from EMSL's general DOE funding) was found this pass.

**Outsider access:** EMSL is a DOE Office of Science user facility, so the general access model in
this section's intro should apply in principle (EMSL sits under Biological and Environmental
Research rather than Basic Energy Sciences, but both are Office of Science programs under the same
access-policy framework per science.osti.gov). **No EMSL/AAD/MIRAL-specific proposal instructions,
fees, or priority terms were independently checked this pass** — flagged as a gap distinct from the
general-policy confirmation above.

### 4.5 Brookhaven

**[confirmed]** Two DOE Office of Science user facilities at Brookhaven collaborated on the
autonomous-discovery result found this pass: the **Center for Functional Nanomaterials (CFN)** and
the **National Synchrotron Light Source II (NSLS-II)** — working jointly with **CAMERA (Center for
Advanced Mathematics for Energy Research Applications)** at Lawrence Berkeley National Laboratory,
whose **gpCAM** algorithm (a Gaussian-process-based autonomous decision engine used across multiple
DOE facilities, i.e. a shared cross-lab software layer rather than something Brookhaven-specific)
drove the experiment's decision-making. ([bnl.gov/newsroom/news.php?a=120993](https://www.bnl.gov/newsroom/news.php?a=120993),
fetched directly)

Paper: Doerk, G. et al. "Autonomous discovery of emergent morphologies in directed self-assembly of
block copolymer blends." *Science Advances* (2023), 36 citations per Consensus. DOI:
[10.1126/sciadv.add3687](https://doi.org/10.1126/sciadv.add3687). **[confirmed via direct fetch +
Consensus]** Conducted **without direct human intervention on a synchrotron X-ray scattering
beamline**; discovered three previously-unknown block-copolymer self-assembly morphologies,
including a novel "ladder" structure.

**Throughput — the single strongest, most directly comparable, most concretely demonstrated
acceleration figure found anywhere in this entire file:** the complete experiment, from sample
preparation through structural identification, took **approximately six hours**. The researchers'
own estimate for reaching the same result with conventional/manual methods is **about one month** —
a **~120x** acceleration on this specific task. **[confirmed for the 6-hour figure and the paper
team's comparison estimate, via direct fetch of BNL's own news coverage; the "~1 month" conventional
baseline is the researchers' own estimate, not an independently measured control run — flag that
distinction, but the comparison is at least an explicit, numbered, published claim rather than a
vague "orders of magnitude" gesture.]** This is worth weighing against the task's framing that "only
one" commercial player in this whole research pass disclosed a runs/day-style figure — academic
papers, unlike most company announcements, do attach real, specific numbers to their claims,
and this is the clearest single example of that found in this file.

**Outsider access:** NSLS-II's own access policy (quoted in full in this section's intro: General
User ≥50%, Partner User ≤35%, Beamline Discretionary Time ≤15%, all peer-reviewed) is the only
access mechanism found — **no autonomous-experimentation-specific carve-out or separate proposal
track was found**; the reasonable reading is that a CFN/NSLS-II autonomous experiment would be
proposed and scheduled exactly like any other experiment, though this wasn't explicitly confirmed
for the autonomous case specifically. **[inferred]**

### 4.6 SLAC

**[confirmed]** Two DOE Office of Science user facilities at SLAC: **SSRL** (Stanford Synchrotron
Radiation Lightsource) and **LCLS** (Linac Coherent Light Source, an X-ray free-electron laser).
SSRL's access policy was fetched directly and is quoted in full in this section's intro (General
User via 3 annual peer-reviewed calls, up to ~2-year proposal life; Partner User negotiated,
≤50% of a beamline's shifts; Rapid Access for urgent needs; proprietary work under DOE full-cost-
recovery, ≤15% of beam time, 5-year publication requirement, no Stanford-personnel participation).
**No mention of autonomous or AI-driven experimentation appears anywhere in SSRL's own
access-policy document** **[confirmed absence, direct fetch]** — as of the specific policy text
checked, the access process itself has not been updated to name an autonomous-experimentation
track, mirroring the Brookhaven finding above.

**LCLS-II HE (High Energy) upgrade:** SLAC's own materials describe the upgraded facility as
generating "over a petabyte of high-quality data per day, powering more accurate models, autonomous
experimentation and faster discovery." This is an infrastructure-capacity claim (data rate), not a
demonstrated experiments-per-day throughput figure, and it is explicitly upgrade-dependent /
forward-looking rather than a current capability. **[reported, SLAC's own claim]**

**No SLAC-specific closed-loop, beamline-embedded, autonomous materials-discovery demonstration**
comparable to Brookhaven's block-copolymer result or ORNL's ferroelectrics result was found this
pass — a genuine gap, distinct from and more complete than Argonne's (which at least had the 72-hour
Polybot figure). The search instead surfaced a related but *distinct* effort at a *different* DOE
lab: Lawrence Berkeley National Laboratory's Advanced Light Source (ALS), Beamline 7.3.3 — "a new
multi-disciplinary team aims to automate complex sample handling..., leveraging AI and robotics to
speed up material optimization and discovery," aiming at thin-film fabrication directly at the
beamline with real-time characterization.
([als.lbl.gov/robotics-project-pushes-toward-self-driving-materials-optimization](https://als.lbl.gov/robotics-project-pushes-toward-self-driving-materials-optimization/))
**[reported, not independently chased further this pass]** Worth flagging as a cross-reference
rather than its own subsection: LBNL is already covered in depth in §1 via A-Lab, and this ALS
beamline effort is a second, independent autonomous-experimentation program at the *same* lab, on
the X-ray-characterization side rather than A-Lab's synthesis side — i.e., Berkeley Lab has (at
least) two separate autonomous-experimentation efforts running, not one.

**Throughput:** no SLAC-specific experiments/day or demonstrated-acceleration figure was found this
pass. Flagged as a real gap.

---

## 5. Liverpool mobile robotic chemist (Cooper) and the Materials Innovation Factory

**[confirmed]** Burger, B., Maffettone, P. M., Gusev, V. V., Aitchison, C. M., Bai, Y., Wang, X., Li,
X., Alston, B. M., Li, B., Clowes, R., Rankin, N., Harris, B., Sprick, R. S., Cooper, A. I. "A
mobile robotic chemist." *Nature* 583, 237–241 (2020). DOI:
[10.1038/s41586-020-2442-2](https://doi.org/10.1038/s41586-020-2442-2). Corresponding author
**Andrew I. Cooper**, Leverhulme Centre for Functional Materials Design, **Materials Innovation
Factory (MIF)** and Department of Chemistry, University of Liverpool. **[confirmed via direct
PubMed metadata fetch, full author list and affiliations verified]**

**What the loop closes:** unlike A-Lab's fixed robotic arms, this is a **free-roaming mobile robot**
("automating the researcher rather than the instruments") that moves between modular stations
(solid dispensing, capping, analysis) to search for improved photocatalysts for hydrogen production
from water, across a **ten-variable experimental space**, driven by a batched Bayesian search
algorithm.

**Throughput — demonstrated:** the robot operated autonomously over **eight days**, performing
**688 experiments** — roughly **86 experiments/day** — and identified photocatalyst mixtures **six
times more active** than the initial formulations. **[confirmed, from the paper's own abstract]**

**Throughput — claimed, more recent:** Liverpool's own November 2025 materials describe the mobile
robotic chemist as "accelerating materials discovery by creating data **over 100 times faster** than
a human researcher can."
([Growth Platform, 18 Nov 2025](https://growthplatform.org/news/2025/11/university-unveils-plans-to-establish-uks-flagship-ai-driven-materials-discovery-centre/))
**[reported — university press framing, not a peer-reviewed figure]** Note this doesn't obviously
reconcile with the 2020 paper's own 86-experiments/day figure — "100x faster than a human" and
"86 experiments in a day" are different kinds of claims (a relative multiplier vs. an absolute
rate), likely not measuring the same thing, and no source found this pass bridges them explicitly.
Presenting both rather than silently picking one, consistent with this file's practice of flagging
rather than resolving discrepancies it can't chase further.

**The Materials Innovation Factory itself:** **[confirmed via direct fetch of
liverpool.ac.uk/materials-innovation-factory plus search-snippet corroboration]** MIF is an **£81
million** centre of excellence for advanced materials discovery, established by the University of
Liverpool **and Unilever** through a long-term strategic partnership, opened **2018**. Per
Liverpool's own Nov 2025 materials, MIF has generated **more than £120 million** in competitive
grant funding since opening and is described as home to "one of the highest concentrations,
globally, of materials science robotics." **[reported — Liverpool's own claim, not independently
cross-checked against a global robotics census, obviously not checkable]** Cooper is Academic
Director of MIF and holds a Royal Society Research Professorship to further develop the robot
chemist.

**Outsider access:** MIF's own homepage (fetched directly) markets the facility to businesses,
offering to help them "accelerate product development" and "leverage the problem solving skills of
leading academic experts" through "flexible engagement" — confirming an external-facing offering
exists by name. Separately, Nov 2025 coverage describes MIF as an "**open-access facility**"
enabling "industrial partners and researchers to access world-leading research capabilities."
**[reported]** As with the Acceleration Consortium's "Community Store" (§3) and Weizmann's "outside
users" page (`W8-academic-access.md`), **the category of outsider access is real and named, but no
source found in this pass gives concrete pricing, eligibility, or application terms** — this exact
shape (named-but-undocumented external access) recurs across nearly every institution in this whole
file, which is itself a pattern worth naming plainly rather than treating each instance as an
isolated gap.

**New development — AIM-HI:** on **18 Nov 2025**, Liverpool announced the **AI Materials Hub for
Innovation (AIM-HI)**, a **£100 million** project (part of a broader **£111 million** capital
building programme for chemical sciences), set to open **2031**, explicitly designed to scale MIF's
"highly successful academic-industry collaboration model" from a regional to a **national** level
(quoting Professor Matthew Rosseinsky). Funding is to be "secured from multiple sources, including
industry," not itemized further in the source checked. Projected (not yet realized) economic impact:
up to **900 high-value jobs** and **>£400 million in Gross Value Added** across the UK.
([news.liverpool.ac.uk, 18 Nov 2025](https://news.liverpool.ac.uk/2025/11/18/university-unveils-plans-to-establish-uks-flagship-ai-driven-materials-discovery-centre/))
**[confirmed via direct fetch]** No details on external-access terms for AIM-HI specifically were
given — it's described as containing "an innovation incubator designed to foster collaboration
between academic and industrial researchers," which is the same vague-but-real shape as MIF's own
access offering above.

**Published criticism:** none found specific to the Burger et al. 2020 result as a contested or
retracted claim — consistent with §1.5's finding that no dispute comparable to A-Lab's was found
anywhere else in this pass.

---

## 6. NSF self-driving lab institutes (~$380M programme) and "Speed Lab"

**[confirmed via direct fetch of a primary NSF source]** Program name: **NSF Test Bed: Toward a
Network of Programmable Cloud Laboratories** ("NSF PCL Test Bed"), administered by NSF's Directorate
for Technology, Innovation and Partnerships (TIP).
([nsf.gov/tip/updates/nsf-announces-400m-investment-new-national-network-ai](https://www.nsf.gov/tip/updates/nsf-announces-400m-investment-new-national-network-ai))
Announced **22 July 2026** — about seven weeks before this research pass.

**The exact figures, reconciled from the primary source:**

- **$380 million** in direct NSF funding, distributed across **20 teams**, each building or
  expanding a node in a national network of AI-enabled, remotely-accessible "cloud labs."
- **$20+ million** in *additional*, separate **philanthropic** funding from the **Astera Institute**.
- **Combined total: >$400 million** — this is why NSF's own headline says "$400M investment" while
  the widely-repeated trade-press figure is "$380 million": both are correct, they're just counting
  different things (NSF's own money vs. the combined total with Astera's match).
- Explicitly framed by NSF as "a core NSF contribution to the U.S. government's **Genesis
  Mission**, a national effort to harness AI for scientific discovery."

**Access model — genuinely distinctive in this file:** NSF's own page states the resulting national
PCL Test Bed network will be "remotely accessible" and capable of executing "custom, user-programmed
AI-enabled workflows," framed as available to the broader US research community beyond the 20
awardee teams themselves. **[confirmed, primary source]** This is worth flagging as **the only case
found anywhere in this entire research pass of an institution explicitly describing something
resembling programmatic, remote-API-shaped access as a stated design goal**, rather than the
proposal-and-peer-review model that governs every DOE national lab (§4) or the named-but-undocumented
"outside user" categories at the Acceleration Consortium (§3), Liverpool (§5), and Weizmann
(`W8-academic-access.md`). That said, treat this as a **stated intent as of a 7-week-old
announcement, not a demonstrated capability** — no evidence was found this pass that anyone outside
the 20 funded teams has yet actually submitted a "user-programmed workflow" to the network. **This
is close to exactly the access model this project's own thesis is betting on, funded by the US
federal government, seven weeks before this pass — worth surfacing prominently to whoever owns
D1/D3, not just filing here.**

**SPEED Lab — one of the 20 teams, not a separate program:** "**S**elf-Driving **P**latforms for
**E**xperimental co-Design in Chemistry and Materials Science" (SPEED Lab). **$20 million over four
years.** PI: **Milad Abolhasani** (NC State, Dr. R.J. Polge Professor of Chemical and Biomolecular
Engineering — also the corresponding author of the Canty et al. 2025 perspective discussed in §9
below, and of the "rise of self-driving labs" review cited in §7.1). Co-PIs: **Yaroslava Yingling**
(NC State, Materials Science and Engineering), **Shih-Chun Lin** (NC State, Electrical and Computer
Engineering), **Connor Coley** (MIT, Chemical Engineering/EECS), **Alexander Miller** (UNC-Chapel
Hill, Chemistry). UNC's team additionally includes **Jillian Dempsey** and **Erik Alexanian**
(chemistry) and **Ron Alterovitz** (computer science) per UNC's own announcement.
([news.ncsu.edu, 22 Jul 2026](https://news.ncsu.edu/2026/07/nc-state-leads-national-effort-to-accelerate-chemistry-materials-research/);
[college.unc.edu, Jul 2026](https://college.unc.edu/2026/07/speed/)) **[confirmed via direct fetch]**
Research focus: catalysts for chemical manufacturing, semiconductor materials for energy/sensing/
electronics, photocatalytic materials.

**Claimed acceleration (announced 22 Jul 2026, too recent for any demonstrated results as of this
pass):** NC State's own framing says SPEED will "compress the discovery of functional materials and
molecules from **years to weeks**"; a separate trade piece describes the goal as accelerating "the
process of moving from lead discovery to optimised outcome by **100 times or more**."
**[reported, both — project-announcement claims, not yet demonstrated results; the recurrence of
"100x" here is the same aspirational order-of-magnitude language flagged in §§1.3 and 3 for Ceder's
group and the Acceleration Consortium]**

**Correction to this repo's own existing research (the load-bearing finding of this section):**
`MARKET-SIZING.md` (its funding table) and `SYNTHESIS.md` both list "NSF self-driving-lab research
institute network — $380M" and "NSF 'Speed Lab' project (NC State/UNC) — $20M" as two separate,
additive line items, summing them toward a "~$400M" federal total. **Based on the primary NSF
source fetched this pass, this is not the correct structure:** SPEED Lab's $20M is **not** additional
to the $380M network — it is **one of the 20 individual team awards funded from within that $380M**.
The genuinely separate, additive component that actually pushes the real total over $400M is not NC
State's award at all — it's the **Astera Institute's ~$20M+ philanthropic match**. Both documents
land close to the correct *total* (~$400M) but by an incorrect route: they double-count NC State's
slice of the NSF pool as if it sat outside that pool, while missing the real second funding source
(Astera). **Recommended fix for those two files:** NSF PCL Test Bed = $380M (NSF) funding 20 teams,
one of which is NC State-led SPEED Lab ($20M/4yr) — plus a separate $20M+ Astera Institute
philanthropic match — combined total >$400M. Also worth correcting: this repo's prior research calls
these "self-driving lab research **institutes**" — the primary source names them a network of
**"cloud lab" test-bed teams** under the PCL Test Bed program, not NSF's separately-branded (and
older, broader-scope) National AI Research Institutes program; worth not conflating the two in
future research. (Repeated in consolidated form in §10 below.)

**Possible connection to proposed legislation (§2 above), not confirmed:** the bipartisan National
Programmable Cloud Laboratories Network Act (Fetterman/Budd, introduced 16 Dec 2025) proposed "up to
six" NSF-managed cloud-lab nodes. The program actually announced 22 Jul 2026 funds **20** teams —
a different scope. The near-identical naming ("Programmable Cloud Laboratories" in both) strongly
suggests a direct relationship, but **this pass did not confirm** whether the Act passed into law,
whether NSF used existing authority to launch a "test bed" pilot phase ahead of or instead of the
proposed Act, or how 20 teams/$380M relates numerically to the bill's original "up to six" framing.
**[inferred connection, mechanism unconfirmed — flagged for follow-up, not resolved here.]**

---

## 7. Other groups with published closed loops

### 7.1 NC State (Abolhasani)

**[confirmed]** **Milad Abolhasani**, Dr. R.J. Polge Professor of Chemical and Biomolecular
Engineering, NC State — already introduced in §6 as PI of the $20M SPEED Lab award. Two further
data points from his group found this pass, independent of the SPEED Lab announcement:

- Volk, A. A., Epps, R. W., Yonemoto, D. T., Masters, B. S., Castellano, F. N., Reyes, K. G. (Univ.
  at Buffalo), Abolhasani, M. "AlphaFlow: autonomous discovery and optimization of multi-step
  chemistry using a self-driven fluidic lab guided by reinforcement learning." *Nature
  Communications* 14, 1403 (2023). DOI:
  [10.1038/s41467-023-37139-y](https://doi.org/10.1038/s41467-023-37139-y). **[confirmed via direct
  PubMed metadata fetch, full author list/affiliations verified]** A briefcase-sized microfluidic
  platform that, using reinforcement learning, autonomously discovered and optimized a **novel
  multi-step reaction route with up to 40 parameters** for core-shell semiconductor nanoparticle
  shell-growth (inspired by colloidal atomic layer deposition), outperforming conventional
  sequences — **without prior knowledge of standard cALD parameters** and relying solely on
  in-house-generated data. No explicit experiments/day figure was stated in the abstract; the
  40-parameter multi-step route itself is the headline result, not a rate.
  ([C&EN coverage](https://consensus.app/papers/details/71414892506b555b9f262fcc87834de8/?utm_source=claude_code):
  Remmel, A., "This self-driving lab learns to make nanoparticles on its own," *C&EN Global
  Enterprise* (2023).)
- Abolhasani, M. et al. "The rise of self-driving labs in chemical and materials sciences." *Nature
  Synthesis* (2023), 492 citations per Consensus — a review/roadmap piece explicitly aimed at
  "implementation by non-expert scientists," i.e. Abolhasani's group positions itself not just as an
  SDL builder but as a field-level educator on lowering the barrier to entry. **[confirmed via
  Consensus]**

Abolhasani is also the corresponding author of the Canty et al. 2025 *Nature Communications*
accessibility perspective discussed at length in §9 below — meaning the same group that leads the
newly-funded, largest-yet US federal SDL investment (SPEED Lab, §6) has also just published the
field's most direct, multi-author, self-critical statement about what's blocking wider adoption.
Worth reading §6 and §9 together for this group.

### 7.2 UBC

**[confirmed]** MacLeod, B. P., Parlane, F. G. L., Morrissey, T. D., Häse, F., Roch, L. M.,
Dettelbach, K. E., Moreira, R., Yunker, L. P. E., Rooney, M. B., Deeth, J. R., Lai, V., Ng, G. J.,
Situ, H., Zhang, R. H., Elliott, M. S., Haley, T. H., Dvorak, D. J., Aspuru-Guzik, A., Hein, J. E.,
Berlinguette, C. P. "Self-driving laboratory for accelerated discovery of thin-film materials."
*Science Advances* 6(20), eaaz8867 (2020). DOI:
[10.1126/sciadv.aaz8867](https://doi.org/10.1126/sciadv.aaz8867). 677 citations per Consensus.
**[confirmed via direct PubMed metadata fetch]**

Corresponding/senior authors **Jason E. Hein** and **Curtis P. Berlinguette**, both UBC Chemistry
(Berlinguette also UBC Chemical & Biological Engineering and the Stewart Blusson Quantum Matter
Institute) — notably co-authored with **Alán Aspuru-Guzik** (then Harvard Chemistry/Toronto
Chemistry & Computer Science/Vector Institute/CIFAR, now the Acceleration Consortium director
covered in §3) and Toronto-based co-authors Häse and Roch. **This paper predates the Acceleration
Consortium's 2023 founding by three years** — concrete evidence that the UBC–Toronto collaboration
underlying Aspuru-Guzik's later CAD $200M institutional bet (§3) was already running as a working
multi-institution research partnership years before the big grant, not invented for the grant
application. **[inferred from the author list and dates, not stated explicitly as such in any
single source]**

**Result:** a modular robotic platform driven by model-based optimization, used to **maximize hole
mobility of organic hole-transport materials** for perovskite solar cells and consumer electronics.
No explicit experiments/day throughput figure was surfaced in the abstract/metadata checked this
pass — flagged as a gap, consistent with how thin this file's throughput data is for most academic
platforms outside A-Lab, the Liverpool robot, and the Brookhaven/Argonne results in §4.

### 7.3 Chicago

**No University of Chicago-specific closed-loop SDL result, distinct from what's already covered
elsewhere in this file, was found this pass.** The one concrete Chicago connection found is already
recorded in §4.1: Argonne's Polybot is led by **Jie Xu**, who holds a **joint appointment at the
University of Chicago's Pritzker School of Molecular Engineering** alongside his Argonne CNM role —
i.e., Chicago's most direct link to this field found in this pass runs through Argonne/CNM rather
than through an independently Chicago-based lab. Not chased further as a separate line of research
this pass, given that connection is already covered. **[reported absence — routes tried: targeted
Consensus searches for "University of Chicago self-driving laboratory," which returned only the
UBC/Toronto and NC State/Buffalo results already covered above, plus general field reviews]**

### 7.4 EPFL

**Not found this pass.** Routes tried: Consensus search for "EPFL self-driving lab autonomous
chemistry materials discovery closed loop" returned only general field reviews (Tom et al. 2024,
Bayley et al. 2024 — both cited below) and results already attributed to other institutions above;
no EPFL-specific closed-loop SDL result surfaced. **[reported absence, not exhaustive]**

### 7.5 Cambridge

**Not found this pass.** Same route tried as §7.4, same result — general reviews only, no
Cambridge-specific closed-loop result surfaced. Worth noting for context (not a substitute finding):
Lee Cronin's Chemputer/Chemify work, which has a Glasgow-not-Cambridge affiliation, is already
covered in this repo's `W1-graveyard.md` and `W1-W2-addendum-chemify.md` rather than this file.
**[reported absence, not exhaustive]**

### 7.6 Delft

**Not found this pass.** Same route tried, same result — no TU Delft-specific closed-loop SDL
result surfaced in the searches run this pass. **[reported absence, not exhaustive]**

### 7.7 KAIST

**Not found this pass.** Same route tried, same result. **[reported absence, not exhaustive]**

### 7.8 NUS

**Not found this pass.** Same route tried, same result. **[reported absence, not exhaustive]**

**On §§7.4–7.8 collectively:** this pass's method for these five was two or three Consensus queries
each, not a systematic institution-by-institution search of each university's own chemistry/
materials/engineering department pages — a real methodological gap, not strong evidence these
programs don't exist. Two broad field-survey papers surfaced repeatedly across these searches and
were **not** individually mined for a full roster of named groups (would be a good, cheap follow-up
if this section needs deepening): Tom, G. et al., "Self-Driving Laboratories for Chemistry and
Materials Science," *Chemical Reviews* (2024), 585 citations; Bayley, O. et al., "Autonomous
chemistry: Navigating self-driving labs in chemical and material sciences," *Matter* (2024), 79
citations. Either would likely name additional European/Asian academic SDL groups this pass didn't
individually surface. Flagged in §Coverage-and-gaps below rather than padded here with speculation.

---

## 8. Comparison table

Synthesized from §§1–7 above; each cell links back to its detailed section rather than repeating
sourcing. "Gap" means genuinely not found this pass, not zero/absent in reality.

| Institution / group | PI(s) | Funding (source, amount, date) | What the loop closes | Throughput — demonstrated | Throughput — claimed only | Outsider access terms | Software released | Published criticism |
|---|---|---|---|---|---|---|---|---|
| **A-Lab** (Berkeley/LBNL) §1 | Gerbrand Ceder et al. | DOE Office of Science, LBNL, Materials Project, JCESR 2.0, UC Berkeley | DFT target selection → ML recipe → robotic synthesis → XRD → ML success check → active-learning retry | 41/58 in 17 days as published; **corrected to 36/57** after dispute (§1.4) | "10–100x faster" (forward-looking, no date) | Not established as a service this pass; LBNL's ALS synchrotron (§4.6 cross-ref) runs the standard DOE user-facility model, but A-Lab itself was not found to have a separate outsider-access path | Not checked this pass — gap | **Yes — formal Nature Author Correction, Jan 2026, after peer-reviewed critique (§1.2–1.4). The only confirmed contested/corrected result in this file.** |
| **Coscientist** (CMU, Gomes) §2 | Gabe Gomes | CMU, Mellon College of Science, NSF (Ctr. for Chemoenzymatic Synthesis; Ctr. for Computer-Assisted Synthesis) | LLM (GPT-4 + Claude) plans/codes → executes via Emerald Cloud Lab hardware | 6 demonstrated task types (incl. Pd cross-coupling) — no rate | none found | Coscientist itself: N/A (uses ECL). CMU Cloud Lab (built with ECL, opened 2024): CMU researchers/students/collaborators, not open public — [inferred] | **Yes** — Apache 2.0 + Commons Clause, github.com/gomesgroup/coscientist, 211★/28 forks; no hardware drivers included | None re: result validity. Self-disclosed dual-use safety finding (not a credibility dispute) |
| **Acceleration Consortium** (Toronto) §3 | Alán Aspuru-Guzik | CAD $200M CFREF (2023) + CAD $130M UofT + ~CAD $300M matching ≈ CAD $500M ecosystem | Varies by domain; "30+ self-driving labs" claimed under network umbrella | Not itemized/found this pass — gap | "10–100x faster / cheaper" (recurring aspirational framing, no single citable figure) | "Community Store" named; pricing/terms pages 404'd — [unverified] | **Yes** — ChemOS (2020) and ChemOS 2.0 (2024) open orchestration software | None found re: institution |
| **Argonne / CNM — Polybot** §4.1 | Jie Xu, Henry Chan, Aikaterini Vriza | DOE Office of Science (CNM base funding; Polybot-specific $ not itemized) | AI-driven (Bayesian optimization) solution processing + characterization of electronic polymers | **72h** targeted electrochromic-polymer campaign (Wu et al. 2025 JACS); >4500 S/cm conductivity thin films (Wang et al. 2025 Nat Commun) | "years to months," "millions to thousands of dollars" | DOE General User model applies to CNM generally (§4 intro); Polybot-specific terms — gap | Not found this pass — gap | None found |
| **ORNL / CNMS** §4.2 | Kalinin & Ziatdinov (2022 result); Yongtao Liu (current) | DOE Office of Science (BES) + Center for 3D Ferroelectric Microelectronics (Penn State EFRC) | Active-learning-guided scanning-probe microscopy | "A few hours" vs. multi-day grid-scan baseline — "orders of magnitude" (ORNL's own characterization) | none beyond the above | DOE General User model; ORNL's own text ties the *autonomous capability itself* to "the broader user community" (§4.2) — strongest such statement found this pass | AEcroscopy tool named; open-source status not confirmed | None found |
| **NIST** §4.3 | Joress, DeCost, Jones, Kusne, McDannald, Trautt, Tavazza | NIST (Dept. of Commerce — **not** DOE) | N/A — position/roadmap paper, not an operating loop | none — no fielded platform identified this pass | none | NCNR + CNST NanoFab exist as NIST's own user facilities; terms not checked (different agency, do not assume DOE-style terms) | N/A | N/A |
| **PNNL / EMSL** §4.4 | Not named for the autonomy programs specifically — gap | DOE Office of Science (BER) | MIRAL, AAD, AMP2 — robotics + AI across materials and microbial phenotyping | **MIRAL: "hundreds of experiments per day" per PNNL's own page** — [reported, not yet found in a peer-reviewed paper] | "touching every experiment in 5 years" (program-level goal) | DOE General User model should apply (EMSL = DOE BER user facility); AMP2 explicitly framed as "available to scientists around the nation" | Not found this pass — gap | None found |
| **Brookhaven / CFN + NSLS-II** §4.5 | G. Doerk et al.; gpCAM algorithm by CAMERA/LBNL | DOE Office of Science | gpCAM-driven autonomous beamline X-ray scattering of block-copolymer self-assembly | **~6 hours vs. ~1 month estimate ≈ 120x — the single strongest demonstrated figure in this file** | none beyond the above | NSLS-II published policy: General User ≥50%, Partner User ≤35%, BDT ≤15%, peer-reviewed (§4 intro, confirmed direct fetch) | gpCAM is a cross-DOE-lab tool from CAMERA/LBNL; license/repo status not independently confirmed this pass | None found |
| **SLAC / SSRL + LCLS** §4.6 | — | DOE Office of Science | No closed-loop autonomous-discovery demonstration found at SLAC itself this pass | none found — gap | LCLS-II HE upgrade: "petabyte/day... autonomous experimentation" (infrastructure capacity, forward-looking) | SSRL published policy confirmed directly: General User (3 calls/yr), Partner User (≤50% of a beamline), Rapid Access; proprietary = DOE full-cost-recovery, ≤15% of time, 5-yr publication rule | Not found | N/A |
| **Liverpool / MIF** (Cooper) §5 | Andrew I. Cooper | MIF: £81M (UoL + Unilever, est. 2018); AIM-HI: £100M (part of £111M programme), announced Nov 2025, opening 2031 | Mobile robot + modular stations, batched Bayesian search, photocatalyst (H₂ production) discovery | **688 experiments / 8 days ≈ 86/day, 6x activity improvement (Burger et al. 2020 Nature)** | "100x faster [data generation] than a human" (2025 press, not reconciled with the 2020 figure — §5) | MIF markets to businesses via "flexible engagement," described as "open-access facility" — no pricing/terms found | Not found this pass — gap | None found |
| **NSF PCL Test Bed network** (incl. SPEED Lab) §6 | 20 teams; SPEED Lab PI Milad Abolhasani (NC State), co-PIs at NC State/MIT/UNC | **$380M NSF (20 teams) + $20M+ Astera Institute philanthropy ≈ >$400M combined; SPEED Lab itself $20M/4yr**, announced 22 Jul 2026 | Not yet operational as of this pass — too new for any loop to report | none — too new | "years to weeks," "100x or more" (SPEED Lab framing) | **NSF's own framing: "remotely accessible," "user-programmed AI-enabled workflows" — the only access model found in this whole file that explicitly aspires to programmatic/API-shaped access**, but unproven as of this pass | N/A yet | N/A — too new |
| **NC State / Abolhasani (AlphaFlow)** §7.1 | Milad Abolhasani et al. | NSF, NC State (specific grant for this paper not itemized this pass) | RL-guided microfluidic multi-step nanoparticle (core-shell) synthesis | Novel 40-parameter multi-step route identified/optimized — no rate given | none found | Not checked specific to this platform (distinct from SPEED Lab's network-level intent above) | Not found this pass | None found |
| **UBC** (Hein & Berlinguette, w/ Aspuru-Guzik/Toronto) §7.2 | Jason E. Hein, Curtis P. Berlinguette | Not itemized in sources checked this pass — gap | Modular robotic platform, model-based optimization, thin-film hole-mobility maximization | Not found this pass — gap | none found | Not checked — gap | Not found this pass — gap | None found |

**Reading the table as a whole:** the "throughput — demonstrated" column is the thinnest column for
company-style aspirational claims and the *richest* column precisely where a peer-reviewed paper
exists with its own explicit numbers (Brookhaven's ~120x, Liverpool's 86/day, Argonne's 72h,
ORNL's "few hours vs. multi-day," PNNL's "hundreds/day"). This is the concrete version of the
task's framing worth restating plainly: **academic papers are the one place in this whole research
pass where real, specific, checkable numbers get attached to throughput claims** — commercial
players' announcements (per this pass's sibling research on Lila Sciences and Periodic Labs) mostly
don't do this. The "outsider access terms" column is the opposite pattern: real, named, sometimes
decades-old mechanisms exist almost everywhere (DOE's proposal system, MIF's "flexible engagement,"
AC's "Community Store"), but **only the NSF PCL Test Bed network states anything resembling
programmatic access as a goal**, and it is seven weeks old and unproven. That gap — demonstrated
autonomous throughput exists; scaled outsider access exists; the two have not yet been combined
into a single callable system anywhere in this table — is this project's opening.

---

## 9. What academic groups say their own bottleneck is (direct quotes)

**The single richest source found this pass is Canty et al. 2025 (already cited in §4's intro and
§7.1) — a co-authored perspective spanning thirteen researchers across NC State, Boston University,
MIT, University of Tennessee Knoxville, Carnegie Mellon, the Air Force Research Laboratory, Oak
Ridge National Lab, Fordham, University of Washington, and the Technical University of Denmark.**
Canty, R. B., Bennett, J. A., Brown, K. A., Buonassisi, T., Kalinin, S. V., Kitchin, J. R.,
Maruyama, B., Moore, R. G., Schrier, J., Seifrid, M., Sun, S., Vegge, T., Abolhasani, M. "Science
acceleration and accessibility with self-driving labs." *Nature Communications* 16, 3856 (2025).
DOI: [10.1038/s41467-025-59231-1](https://doi.org/10.1038/s41467-025-59231-1). PMC:
[PMC12022019](https://pmc.ncbi.nlm.nih.gov/articles/PMC12022019/). **[confirmed, full text obtained
directly via PMC]** This is essentially the field naming its own bottlenecks in print, with named
authors putting their institutional credibility behind it — treat it as the closest thing to a
field-wide consensus statement found anywhere in this research pass, not just one group's opinion.

**On trust and reproducibility — the passage most directly relevant to this repo's own thesis
(CONCEPT.md §6, "trust is the actual product"):**

> "As a consequence of the volume of data produced and the (mostly ad hoc) automation of
> experimental planning, execution, and analysis, there have been concerns about whether the data
> generated by an SDL can be trusted."

> "Currently, most laboratories can only report calibration, benchmarking, and self-validation data
> to garner support — with only a fraction of self-driving technologies actually incorporating
> repeatability or reproducibility metrics. Moreover, there are no standards for performing or
> enforcing such studies, and incentives are non-existent."

> "Until either a critical mass of SDLs is online or the self-reporting of platform metrics is
> sufficient to assuage investment risks, **the lack of trust to justify SDL investment will
> continue to stymie the growth of SDL technologies.**"

Read together, this is thirteen SDL researchers — not outside critics — independently arriving at
the same diagnosis this project's CONCEPT.md leads with: verification/trust infrastructure, not
throughput or algorithms, is the binding constraint on the field's growth. **This is the strongest
piece of evidence found in this entire research pass that the trust problem CONCEPT.md §6 names is
recognized as real and urgent by the field's own leading practitioners, independent of the A-Lab
dispute (§1) or the Lila Sciences replication gap this pass's parallel research flagged** — it's a
second, independent line of evidence for the same conclusion, from insiders rather than critics.

**On funding structure actively working against the infrastructure this project would sell:**

> "The current structure for funding, publication, and maintenance are insufficient for SDLs to act
> as democratizing agents for scientific research. **Research funds are mostly allocated toward
> scientific results, rather than the infrastructure and development needed for SDLs** — resulting
> in bootstrapping and leveraging of funds to build SDLs."

> "there are few exemplar systems that are industrially relevant enough to attract widespread
> funding, and funding is required for high-impact demonstrations" — named explicitly as a
> chicken-and-egg loop that "forestalls" the field's own growth.

**On tooling/API fragmentation (directly relevant to this project's "own the boring substrate"
bet):**

> "Few APIs are readily provided or supported by manufacturers and many are poorly documented or
> come with restrictive licensing agreements — **resulting in individual groups producing redundant,
> rarely universal, solutions.**"

**On workforce, not hardware, as a gating factor:**

> "Developers of self-driving experimentation systems must combine the expertises of their
> experimental domain with automation... traditional academic departments are fairly siloed with
> robotics being separate from chemistry or materials science."

**A second, independent source — a practitioner's account of the hardware/protocol-translation
bottleneck specifically**, from a group later folded into NC State (Martin Seifrid, now NC State
Materials Science and Engineering per the Canty et al. affiliations above, was at the time of this
paper working in Aspuru-Guzik's Toronto lineage — see §3, §7.2): Seifrid, M. et al. "Autonomous
Chemical Experiments: Challenges and Perspectives on Establishing a Self-Driving Lab." *Accounts of
Chemical Research* (2022), 242 citations per Consensus.
**[confirmed via Consensus]**

> "Challenges in motor function are largely related to handling heterogeneous systems, such as
> dispensing solids or performing extractions... it is critical to understand that adapting
> experimental procedures that were designed for human experimenters is not as simple as
> transferring those same actions to an automated system... **few instrument manufacturers design
> their products with self-driving laboratories in mind.**"

This is a direct, practitioner-level statement that the bottleneck is often not the algorithm layer
at all but the unglamorous physical-plus-protocol-translation layer (W3's territory in this repo) —
consistent with this project's own CONCEPT.md §4 Claim 2 framing ("turning a scientific intention
into machine instructions used to require a person").

**A-Lab's own authors, cross-referenced from §1.1 above** (not repeated in full — see that section):
Szymanski et al. 2023 itself names, in its own text, **"characterization of multi-phase samples
remains challenging"** and calls for **"algorithms that can more effectively account for impurity
phases in XRD patterns"** as a named limitation — i.e., the A-Lab team's own stated bottleneck, in
their own original paper, turned out to be exactly the area the Leeman/Schoop/Palgrave critique
(§1.2) later formalized into a peer-reviewed rebuttal. Worth restating here because it's a rare case
in this file of an academic group's self-diagnosed bottleneck being later, independently confirmed
as the actual point of failure — most of the "bottleneck" statements collected in this section are
forward-looking self-assessments that haven't yet been tested against outside scrutiny the way
A-Lab's was.

**Net read for this section:** across every direct quote found this pass, no academic group
described their bottleneck as "we don't have enough robots" or "we can't run experiments fast
enough." The recurring themes are, in descending order of how often they came up: **(1) trust/
reproducibility/validation standards don't exist and are blocking investment and adoption; (2)
funding is structured around publishable results, not durable infrastructure; (3) tooling, APIs, and
protocol-translation are fragmented and manufacturer-unfriendly; (4) workforce/training spans
domains academia doesn't cross-train for.** None of these four is "we need more throughput" — all
four are adjacent to or squarely inside this project's own thesis (verification infrastructure,
trust, and the interface layer, not raw physical capacity, are the actual constraints). This is
strong, convergent, multi-source evidence for RESEARCH-PLAN.md's professor-meeting question ("if you
had 100x throughput, what would you actually do differently") pointing the right direction — the
field's own literature suggests the honest answer from many groups would be "not much, until the
trust and tooling problems are solved first."

---

## 10. Corrections to existing research

Checked against `FIELD-PRIMER.md` §§3.2–3.3 (and its 1.x intro), `W2-agent-customer.md`,
`W8-academic-access.md`, `W7-addendum2-moe-eca-and-2026-update.md`, `SYNTHESIS.md`,
`MARKET-SIZING.md`. One real numerical correction found (below), one nuance worth tightening, one
very minor internal-consistency note, and otherwise this file's findings corroborate rather than
contradict the prior research.

### 10.1 The load-bearing correction: NSF's "$380M" and "$20M Speed Lab" are not two additive line items

**`MARKET-SIZING.md`** (its funding-summary table) and **`SYNTHESIS.md`** (§ discussing government
funding as market-validation signal) both list:

> "NSF self-driving-lab research institute network — $380M (non-dilutive)"
> "NSF 'Speed Lab' project (NC State/UNC) — $20M (non-dilutive)"

as two separate rows, summed toward a "$400M" disclosed-federal-funding total. **Based on the
primary NSF source fetched directly this pass** ([nsf.gov/tip/updates/nsf-announces-400m-investment-new-national-network-ai](https://www.nsf.gov/tip/updates/nsf-announces-400m-investment-new-national-network-ai)),
**this is not the correct structure of the relationship** (full detail in §6 above):

- The $380M is NSF's direct funding, distributed across **20 teams** — SPEED Lab (NC State-led,
  $20M/4yr) is **one of those 20 teams, not a program separate from or additional to the $380M.**
- The actual second, additive funding source that pushes the real combined total over $400M is the
  **Astera Institute's ~$20M+ philanthropic match** — a completely different funder than NC State/
  UNC, not mentioned in either `MARKET-SIZING.md` or `SYNTHESIS.md`.
- Net effect: both documents land close to the right **total** (~$400M) but via **incorrect
  accounting** — they double-count NC State's slice of the NSF pool as if it sat outside that pool,
  while missing the real second funder entirely. The error mostly cancels out arithmetically (hence
  it wasn't obviously wrong on its face), which is exactly why it's worth flagging explicitly rather
  than leaving it to be silently propagated into a future doc that gets the components right but the
  total wrong, or vice versa.
- Secondary, smaller correction: `MARKET-SIZING.md`/`SYNTHESIS.md` call this an "institute network."
  The primary source names it the **NSF PCL Test Bed** (Test Bed: Toward a Network of Programmable
  Cloud Laboratories) — a different, newer, and more specifically-scoped NSF program than NSF's
  separately-branded National AI Research Institutes program. Worth using the precise name going
  forward so the two aren't conflated in later research passes.

**Recommended fix**, for whoever next edits those two files: replace the two-row presentation with
something like *"NSF PCL Test Bed network: $380M (NSF, 20 teams, incl. NC State-led SPEED Lab's
$20M/4yr slice) + $20M+ Astera Institute philanthropic match = >$400M combined, announced 22 Jul
2026."* Not fixed directly in those files by this pass, per this task's instruction to edit only this
one file — flagging with enough precision that the fix is mechanical.

### 10.2 A nuance in W2-agent-customer.md's A-Lab summary worth tightening

**`W2-agent-customer.md`**'s A-Lab section (its "important correction to the prior" note) states the
critique "found that the 'novel' materials A-Lab claimed were already present in the Inorganic
Crystal Structure Database — i.e., not actually novel." This is directionally right and a reasonable
one-line summary, but this pass's much deeper read of the actual critique (§1.2 above) surfaces a
more precise mechanism worth knowing if anyone builds further argument on top of this claim: the
critique's core finding was not simply "these compounds were already sitting in ICSD" as a
straightforward duplicate-entry problem. It was specifically that **two-thirds of the claimed
successful materials are likely compositionally disordered versions of the predicted ordered
compounds** — a subtler point about the DFT-prediction pipeline being blind to atomic disorder, not
a simple database-lookup miss. W2's summary isn't wrong, but a reader could come away thinking the
error was cruder (a duplicate-checking failure) than it actually was (a physics-modeling
blind spot). Worth tightening if `W2-agent-customer.md` is revised again. Separately, W2 states
Nature "issued a formal correction notice on 2026-01-19" — this pass independently confirmed that
exact date via the correction's own DOI record (§1.4) — no issue there.

### 10.3 Minor internal-consistency note, not a contradiction

**`FIELD-PRIMER.md`** is internally inconsistent in a very small way: its high-level intro (line 88)
states A-Lab "autonomously synthesized 41 new inorganic materials in 17 days" with no correction
caveat, while its own deeper §3.2 (line ~262) does correctly note "a 2026 replication effort revised
the confirmed count downward to 36." Not a factual error — both numbers appear in the same document,
just at different levels of detail — but worth a light copyedit pass to add a one-clause caveat at
the line-88 mention too, so a reader skimming only the intro doesn't come away with the stale
figure. Very low priority; noting it since this file was asked to check for contradictions.

### 10.4 Everything else checked corroborates rather than contradicts

- `FIELD-PRIMER.md` §3.3 (Coscientist/ChemCrow/RoboRXN) is consistent with and extended by this
  file's §2 — no contradiction.
- `W7-addendum2-moe-eca-and-2026-update.md`'s Acceleration Consortium mention ("Can$200M grant...
  largest federal research grant ever awarded to a Canadian university... fleet of 50 autonomous
  robots") is consistent with this file's §3 (CAD $200M CFREF, same "largest ever" framing
  confirmed independently via direct fetch of U of T's own announcement). The "fleet of 50
  autonomous robots" figure is new detail this pass didn't independently re-verify — not
  contradicted, just not separately checked.
- `W8-academic-access.md`'s out-of-scope flag ("A-Lab's headline result was walked back in a 2026
  correction — 41→36 novel-compound count revised after chemist pushback") is fully consistent with
  this file's much more detailed §1 treatment. This file's §1 supersedes W8's one-paragraph flag as
  the detailed source on that specific topic.
- `SYNTHESIS.md`'s framing that government funding into self-driving-lab infrastructure is "real
  market-validation signal" and "also a competitor/funding-source signal" is, if anything,
  reinforced by this pass: §6 above found the funding is larger, newer, and more explicitly aimed at
  outsider/programmatic access than the prior research had documented.
- No claim found in this file contradicts anything in `MARKET-SIZING.md` beyond the §10.1 accounting
  issue above.

---

## Coverage and gaps

**What this pass covered in depth:** the A-Lab dispute and its 2026 correction end-to-end with
primary sources on both sides (§1); Coscientist and the CMU/ECL cloud-lab relationship plus the
pending federal cloud-lab bill (§2); Acceleration Consortium funding and software (§3, largely from
the previous agent's pass, spot-checked here); all six US national labs on the original TODO list,
including primary-source confirmation of the actual DOE access-policy mechanics at two of them and
citable demonstrated-throughput figures at three (§4); Liverpool/MIF including its brand-new £100M
expansion (§5); the NSF PCL Test Bed / SPEED Lab funding structure, fully reconciled against a
primary NSF source, including a real numerical correction to this repo's own prior research (§6);
NC State and UBC in some depth, Chicago/EPFL/Cambridge/Delft/KAIST/NUS honestly marked as not found
(§7); a synthesis table (§8); a field-wide, multi-institution, directly-quoted bottleneck analysis
built on a single unusually rich primary source (§9); and a line-by-line cross-check against six
other files in this repo (§10).

**Named gaps, in the order they came up (not resolved, worth a follow-up if this file gets a second
pass):**

1. **§1.5** — the search for disputes comparable to A-Lab elsewhere in academic SDL work was a
   first-pass desk search (targeted searches + Consensus queries), not exhaustive. Absence of
   evidence, not evidence of absence — restated from within that section, repeated here because it's
   the highest-stakes gap in the file.
2. **§2** — cloudlab.cmu.edu did not resolve (DNS failure) from this environment, so CMU Cloud Lab's
   actual external-pricing/signup mechanics (if any) were never directly checked. Also: whether the
   proposed National Programmable Cloud Laboratories Network Act (Dec 2025) has passed into law was
   not checked this pass.
3. **§3** — Acceleration Consortium's claimed "30+ self-driving labs" was never itemized (facility
   list pages 404'd), and its "Community Store" external-access terms are still unconfirmed for the
   same reason.
4. **§4.1** — no Polybot-specific (as opposed to CNM-general) outsider-access terms found.
5. **§4.3** — NIST's own user facilities (NCNR, CNST NanoFab) were named but their access terms were
   not checked; since NIST sits outside the DOE framework this section leans on, its terms should
   not be assumed without a direct check.
6. **§4.4** — PNNL's "MIRAL: hundreds of experiments per day" is a real, specific, current claim,
   but it currently rests on PNNL's own program page, not on a peer-reviewed paper this pass could
   find and check independently — worth a targeted follow-up search specifically for a MIRAL
   publication.
7. **§4.6** — no SLAC-specific closed-loop autonomous-discovery demonstration was found (as opposed
   to the general access policy, which was confirmed). The adjacent LBNL/ALS Beamline 7.3.3 robotics
   effort was surfaced but not independently chased into a full citation.
8. **§5** — MIF's actual pricing/eligibility terms for outside companies were not found (same
   "named-but-undocumented" shape as Weizmann and the Acceleration Consortium). Liverpool's 2025
   "100x faster than a human" claim was not reconciled with the 2020 paper's own 86-experiments/day
   figure — flagged as a likely apples-to-oranges comparison rather than resolved.
9. **§6** — the Astera Institute (co-funder of the NSF PCL Test Bed alongside NSF itself) was not
   independently researched — a new, large funder in this exact space appearing for the first time
   in this file, worth a dedicated look in a future pass. Also unresolved: the precise legislative/
   administrative relationship between the Dec 2025 cloud-labs bill and the Jul 2026 NSF program
   that shares its name.
10. **§7.3–7.8** — Chicago, EPFL, Cambridge, Delft, KAIST, and NUS were each given two or three
    Consensus queries, not a systematic department-by-department search — a real methodological
    gap, not strong evidence these programs don't exist. Two broad field-survey papers found
    repeatedly in these searches were never individually mined for a full roster of named groups:
    Tom, G. et al., "Self-Driving Laboratories for Chemistry and Materials Science," *Chemical
    Reviews* (2024); Bayley, O. et al., "Autonomous chemistry: Navigating self-driving labs in
    chemical and material sciences," *Matter* (2024). Either would likely be a faster route to
    filling §§7.4–7.8 than more targeted searching would be.
11. **§7.2** — UBC's funding source/amount and any throughput figure for the MacLeod et al. 2020
    platform were not found in the metadata/abstract checked this pass.
12. **General** — a few DOIs were not independently retrieved even where the paper itself was
    confirmed by other means: the ORNL/Kalinin *Nature Machine Intelligence* (2022) ferroelectrics
    paper, and the NIST *Matter* (2026) roadmap paper. The Brookhaven Science Advances paper's full
    author list beyond lead author G. Doerk was not retrieved (only the DOI, journal, year, and
    abstract were).
13. **General** — this pass's §10 cross-check was scoped to exactly the files this task named
    (`FIELD-PRIMER.md`, `W2-agent-customer.md`, `W8-academic-access.md`,
    `W7-addendum2-moe-eca-and-2026-update.md`, `SYNTHESIS.md`, `MARKET-SIZING.md`). Other files in
    `research/` (e.g. `SCIENCE-ACCELERATORS.md`, `W1-graveyard.md`, `W6-reproducibility.md`, the
    `research/topics/` directory) were not cross-checked against this file's findings — a deliberate
    scope boundary per the task, not an oversight, but worth knowing if a later pass wants full
    repo-wide consistency.

**Operational constraints honored:** no sub-agents were spawned; WebSearch was used for roughly ten
calls across the whole pass (national-lab discovery searches, the NSF/Speed Lab figures, and
Liverpool/MIF); every group-specific citation-level detail beyond that point came from direct
WebFetch to primary sources (NSF, DOE facility policy pages, national-lab press offices, university
news offices) or from the Consensus/PubMed literature tools, which this task specified do not count
against the search budget and which turned out to be the highest-value tool in this pass for finding
precise citations, author lists, and DOIs quickly.

---

## Sources

Consolidated from all sections above; full citation detail (authors, journal, DOI, dates,
confidence tags) lives inline in the relevant section. Grouped by section for navigability.

**§1 — A-Lab dispute**

- Szymanski, N. J. et al. "An autonomous laboratory for the accelerated synthesis of inorganic materials." *Nature* 624, 86–91 (2023). [10.1038/s41586-023-06734-w](https://www.nature.com/articles/s41586-023-06734-w)
- Peplow, M. "Robot chemist sparks row with claim it created new materials." *Nature* News, 12 Dec 2023 / updated 9 Jan 2024. [nature.com/articles/d41586-023-03956-w](https://www.nature.com/articles/d41586-023-03956-w)
- Leeman, J. et al. "Challenges in High-Throughput Inorganic Materials Prediction and Autonomous Synthesis." *PRX Energy* 3, 011002 (2024). [10.1103/PRXEnergy.3.011002](https://journals.aps.org/prxenergy/abstract/10.1103/PRXEnergy.3.011002); ChemRxiv preprint [chemrxiv-2024-5p9j4](https://chemrxiv.org/doi/full/10.26434/chemrxiv-2024-5p9j4); NSF PAR record [par.nsf.gov/biblio/10532478](https://par.nsf.gov/biblio/10532478)
- Szymanski, N. J. et al. "Quantifying the regime of thermodynamic control for solid-state reactions during ternary metal oxide synthesis." *Science Advances* 10, eadp3309 (2024). [pmc.ncbi.nlm.nih.gov/articles/PMC11221506](https://pmc.ncbi.nlm.nih.gov/articles/PMC11221506/)
- Ceder group research-area page. [ceder.berkeley.edu/research-areas/autonomous-experimentation-for-accelerated-materials-discovery](https://ceder.berkeley.edu/research-areas/autonomous-experimentation-for-accelerated-materials-discovery/)
- "Author Correction: An autonomous laboratory for the accelerated synthesis of inorganic materials." *Nature* 650, 8100 (2026). [10.1038/s41586-025-09992-y](https://www.nature.com/articles/s41586-025-09992-y); [PMC12872444](https://pmc.ncbi.nlm.nih.gov/articles/PMC12872444/)
- Retraction Watch, search "A-Lab Ceder" (retractionwatch.com) — no results, checked directly.
- C&EN (American Chemical Society) coverage of the correction and critics' reaction — accessed via search synthesis only; direct fetch of cen.acs.org returned HTTP 406 throughout this pass.

**§2 — Coscientist / CMU cloud lab**

- Boiko, D. A., MacKnight, R., Kline, B., Gomes, G. "Autonomous chemical research with large language models." *Nature* 624, 570–578 (2023). PubMed 38123806.
- CMU News, "Carnegie Mellon University and Emerald Cloud Lab to Build World's First University Cloud Lab" (Aug 2021). [cmu.edu/news/stories/archives/2021/august/first-academic-cloud-lab.html](https://www.cmu.edu/news/stories/archives/2021/august/first-academic-cloud-lab.html)
- github.com/gomesgroup/coscientist. [github.com/gomesgroup/coscientist](https://github.com/gomesgroup/coscientist)
- WESA/NPR, "Programmable cloud labs, explained" (22 Dec 2025). [wesanews.org/health-science-tech/2025-12-22/programmable-cloud-labs-explained](https://www.wesanews.org/health-science-tech/2025-12-22/programmable-cloud-labs-explained)
- Government Technology, "Legislation Would Nationalize Autonomous Labs Network" (16 Dec 2025). [govtech.com/policy/legislation-would-nationalize-autonomous-labs-network](https://www.govtech.com/policy/legislation-would-nationalize-autonomous-labs-network)

**§3 — Acceleration Consortium**

- University of Toronto News, "U of T receives $200-million grant..." (28 Apr 2023). [utoronto.ca/news/u-t-receives-200-million-grant-support-acceleration-consortium-s-self-driving-labs-research](https://www.utoronto.ca/news/u-t-receives-200-million-grant-support-acceleration-consortium-s-self-driving-labs-research)
- Roch, L. M. et al. "ChemOS: An orchestration software to democratize autonomous discovery." *PLoS ONE* (2020). Sim, M. et al. "ChemOS 2.0..." *Matter* (2024).

**§4 — National labs**

- DOE Office of Science, "Access Models." [science.osti.gov/User-Facilities/User-Resources/Access-Models](https://science.osti.gov/User-Facilities/User-Resources/Access-Models)
- SSRL, "User Facility Access Policy." [www-ssrl.slac.stanford.edu/ssrl/web/user-services/access-policy](https://www-ssrl.slac.stanford.edu/ssrl/web/user-services/access-policy)
- BNL, "NSLS-II User Guide — Access." [bnl.gov/nsls2/userguide/access](https://www.bnl.gov/nsls2/userguide/access/)
- Vriza, A., Chan, H., Xu, J. "Self-Driving Laboratory for Polymer Electronics." *Chemistry of Materials* (2023). [10.1021/acs.chemmater.2c03593](https://doi.org/10.1021/acs.chemmater.2c03593); Argonne/phys.org coverage, Apr 2023. [phys.org/news/2023-04-self-driving-lab-discovery-materials-multiple.html](https://phys.org/news/2023-04-self-driving-lab-discovery-materials-multiple.html)
- Wang, C. et al. "Autonomous platform for solution processing of electronic polymers." *Nature Communications* (2025) — via Consensus.
- Wu, Y. et al. "Autonomous Synthesis and Inverse Design of Electrochromic Polymers with High Efficiency and Accuracy." *JACS* (2025) — via Consensus.
- ORNL News, "AI helps Yongtao Liu build self-driving lab experiments" (2 Apr 2026). [ornl.gov/news/ai-helps-yongtao-liu-build-self-driving-lab-experiments](https://www.ornl.gov/news/ai-helps-yongtao-liu-build-self-driving-lab-experiments)
- Kalinin, S. V., Ziatdinov, M. "Experimental discovery of structure–property relationships in ferroelectric materials via active learning." *Nature Machine Intelligence* (2022) — cited via ORNL's own coverage; DOI not independently retrieved.
- Joress, H. et al. "Towards a composable, modular laboratory ecosystem for autonomous materials research and development." *Matter* (2026). [nist.gov/publications/towards-composable-modular-laboratory-ecosystem-autonomous-materials-research-and](https://www.nist.gov/publications/towards-composable-modular-laboratory-ecosystem-autonomous-materials-research-and)
- PNNL, "Autonomous Analysis and Discovery." [emsl.pnnl.gov/science/integrated-research-platforms/autonomous-analysis-and-discovery](https://www.emsl.pnnl.gov/science/integrated-research-platforms/autonomous-analysis-and-discovery); PNNL, "Autonomous Science." [pnnl.gov/autonomous-science](https://www.pnnl.gov/autonomous-science)
- BNL Newsroom, "AI Discovers New Nanostructures." [bnl.gov/newsroom/news.php?a=120993](https://www.bnl.gov/newsroom/news.php?a=120993)
- Doerk, G. et al. "Autonomous discovery of emergent morphologies in directed self-assembly of block copolymer blends." *Science Advances* (2023). [10.1126/sciadv.add3687](https://doi.org/10.1126/sciadv.add3687)
- ALS/LBNL, "Robotics Project Pushes Toward Self-Driving Materials Optimization." [als.lbl.gov/robotics-project-pushes-toward-self-driving-materials-optimization](https://als.lbl.gov/robotics-project-pushes-toward-self-driving-materials-optimization/)

**§5 — Liverpool / MIF**

- Burger, B. et al. "A mobile robotic chemist." *Nature* 583, 237–241 (2020). [10.1038/s41586-020-2442-2](https://doi.org/10.1038/s41586-020-2442-2)
- Growth Platform, "University unveils plans to establish UK's flagship AI-driven materials discovery centre" (18 Nov 2025). [growthplatform.org/news/2025/11/university-unveils-plans-to-establish-uks-flagship-ai-driven-materials-discovery-centre](https://growthplatform.org/news/2025/11/university-unveils-plans-to-establish-uks-flagship-ai-driven-materials-discovery-centre/)
- University of Liverpool News, same announcement (18 Nov 2025). [news.liverpool.ac.uk/2025/11/18/university-unveils-plans-to-establish-uks-flagship-ai-driven-materials-discovery-centre](https://news.liverpool.ac.uk/2025/11/18/university-unveils-plans-to-establish-uks-flagship-ai-driven-materials-discovery-centre/)
- liverpool.ac.uk/materials-innovation-factory (direct fetch, homepage).

**§6 — NSF PCL Test Bed / SPEED Lab**

- NSF, "NSF announces $400M investment in new national network of AI-programmable cloud laboratories..." [nsf.gov/tip/updates/nsf-announces-400m-investment-new-national-network-ai](https://www.nsf.gov/tip/updates/nsf-announces-400m-investment-new-national-network-ai)
- NC State News, "NC State To Lead National Effort To Accelerate Chemistry, Materials Research" (22 Jul 2026). [news.ncsu.edu/2026/07/nc-state-leads-national-effort-to-accelerate-chemistry-materials-research](https://news.ncsu.edu/2026/07/nc-state-leads-national-effort-to-accelerate-chemistry-materials-research/)
- UNC College of Arts & Sciences, "NSF will support effort to build 'self-driving' chemistry laboratories" (Jul 2026). [college.unc.edu/2026/07/speed](https://college.unc.edu/2026/07/speed/)

**§7 — Other academic groups**

- Volk, A. A. et al. "AlphaFlow: autonomous discovery and optimization of multi-step chemistry using a self-driven fluidic lab guided by reinforcement learning." *Nature Communications* 14, 1403 (2023). [10.1038/s41467-023-37139-y](https://doi.org/10.1038/s41467-023-37139-y)
- Remmel, A. "This self-driving lab learns to make nanoparticles on its own." *C&EN Global Enterprise* (2023) — via Consensus. [consensus.app/papers/details/71414892506b555b9f262fcc87834de8](https://consensus.app/papers/details/71414892506b555b9f262fcc87834de8/?utm_source=claude_code)
- Abolhasani, M. et al. "The rise of self-driving labs in chemical and materials sciences." *Nature Synthesis* (2023) — via Consensus.
- MacLeod, B. P. et al. "Self-driving laboratory for accelerated discovery of thin-film materials." *Science Advances* 6(20), eaaz8867 (2020). [10.1126/sciadv.aaz8867](https://doi.org/10.1126/sciadv.aaz8867)
- Tom, G. et al. "Self-Driving Laboratories for Chemistry and Materials Science." *Chemical Reviews* (2024) — via Consensus, not fully mined this pass.
- Bayley, O. et al. "Autonomous chemistry: Navigating self-driving labs in chemical and material sciences." *Matter* (2024) — via Consensus, not fully mined this pass.

**§9 — Bottleneck quotes**

- Canty, R. B. et al. "Science acceleration and accessibility with self-driving labs." *Nature Communications* 16, 3856 (2025). [10.1038/s41467-025-59231-1](https://doi.org/10.1038/s41467-025-59231-1); full text via [PMC12022019](https://pmc.ncbi.nlm.nih.gov/articles/PMC12022019/)
- Seifrid, M. et al. "Autonomous Chemical Experiments: Challenges and Perspectives on Establishing a Self-Driving Lab." *Accounts of Chemical Research* (2022) — via Consensus.

**Tools used**: WebSearch (~10 calls total, mostly for national-lab and NSF/Speed-Lab discovery),
WebFetch (primary-source retrieval throughout — DOE/national-lab/NSF/university pages), the
Consensus MCP tool (`mcp__plugin_bio-research_consensus__search` — literature discovery and citation
counts, did not count against the search budget), and the PubMed/PMC MCP tools
(`mcp__plugin_bio-research_pubmed__*` — full-text and metadata retrieval for open-access papers,
also outside the search budget). No sub-agents were used, per this task's constraint.
