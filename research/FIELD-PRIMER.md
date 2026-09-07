# The Cloud Lab / Self-Driving Lab Field — A Primer

A background explainer, not a decision memo. Written for someone hearing about this field for
the first time — a scientist, an engineer, or a friend deciding whether to join — to sit
alongside [CONCEPT.md](../CONCEPT.md) and [RESEARCH-PLAN.md](../RESEARCH-PLAN.md), which assume
this context rather than explain it. Where a claim needs a source, it's cited inline; the deeper,
decision-oriented research behind specific facts lives in the other files in this directory
(referenced where relevant) — this document teaches the field, it doesn't re-litigate the bet.

Compiled 2026-09-07.

---

## 1. History: how we got here

### 1.1 The 1980s–90s: automation arrives, but only for the boring, repetitive part

Lab automation didn't start with AI or even with computers, really — it started with the simple
economics of pharma drug discovery. Testing whether a chemical compound does something useful
against a biological target is called a **screen**. In the 1970s and early 80s, a scientist ran
a screen by hand: pipette a compound into a dish, add the biological reagent, wait, read the
result, write it down. That's maybe a few hundred compounds a year per person.

The shift began with **96-well microplates** — a standardized plastic tray with 96 small wells
arranged in a grid — combined with early **liquid-handling robots** that could pipette into all
96 wells without a human hand. This is the birth of **High-Throughput Screening (HTS)**: instead
of testing one compound at a time, you test thousands, using robots to do the repetitive,
error-prone parts (measuring, pipetting, moving plates) while a human still designs the
experiment and interprets what comes out.

By the 1990s, HTS platforms had matured into fully integrated systems: robotic liquid handlers,
**plate readers** (instruments that measure light, fluorescence, or absorbance across every well
at once), and early software to track it all. Plates shrank from 96 wells to 384, then to 1536,
cutting reagent cost and multiplying throughput again. By the mid-1990s a single drug-discovery
project might screen tens of thousands of compounds against one target — a scale that would have
been unthinkable by hand a decade earlier.
([Technology Networks — "The Evolution of High-Throughput Screening"](https://www.technologynetworks.com/drug-discovery/articles/the-evolution-of-high-throughput-screening-from-manual-to-ultra-hts-411233))

**The important thing to notice about this era:** automation replaced *hands*, not *judgment*.
A human still decided what to screen, still interpreted the plate of results, and still designed
the next experiment. The robot was a faster pipette, not a collaborator. This is the ceiling the
next generation tried to break through.

### 1.2 The 2010s: the "cloud lab" wave — remote access, not just automation

The next big idea wasn't "make the robot faster," it was **"let someone who isn't in the building
run the experiment at all."** This is the cloud lab: a facility you never physically visit. You
write your experiment in software, submit it over the internet, robots and (often) human
technicians execute it, and your data comes back to you — the same relationship you have with a
cloud compute provider like AWS, except the "compute" is a physical measurement.

**Emerald Cloud Lab (ECL)** is the clearest and most-cited example, and it's the closest existing
thing to this project's own stated idea. It was founded in 2010 by Brian Frezza and D.J.
Kleinbaum, two Carnegie Mellon-trained scientists frustrated that pharma R&D costs kept rising
while output slowed. They built ECL as a remote-access biology/chemistry lab: you design
experiments in ECL's software (a domain-specific language called **Symbolic Lab Language**), ship
your samples to ECL's facility, and their robots and staff execute your protocol.
([ECL Blog — "Founding ECL"](https://blog.emeraldcloudlab.com/founding-ecl/);
[Wikipedia — Emerald Cloud Lab](https://en.wikipedia.org/wiki/Emerald_Cloud_Lab))

**Transcriptic** (later rebranded **Strateos**) built essentially the same thing on the same
premise around the same time: a shared, remote-controlled "SmartLab" you queue jobs into.
Strateos went further into enterprise partnership — it built a co-branded, on-site automated
facility with Eli Lilly (the "Life Sciences Studio") to run parts of Lilly's own discovery
pipeline. ([research/W1-graveyard.md](W1-graveyard.md) has the full funding and pivot history.)

**Ginkgo Bioworks** took a related but distinct approach: rather than selling generic lab access,
it built a giant automated "foundry" specifically for engineering microbes — you don't rent
Ginkgo's robots directly, you contract Ginkgo to run a synthetic-biology program for you, using
their in-house automation.

What all three shared: **owning the atoms** (the physical facility and instruments) and betting
that a large, steady stream of customers — mostly pharma and academia — would rather submit jobs
remotely than run experiments themselves. This is the model this project is explicitly
considering reviving, which is why understanding exactly what happened to this generation matters
so much (§4 and §5 below).

### 1.3 The 2020s: "self-driving labs" — automation gets a brain

The most recent wave adds something the 2010s cloud labs didn't really have: **a machine that
decides what to run next, not just a machine that runs what you tell it.** This is the
**self-driving lab (SDL)** — sometimes called an autonomous lab or a closed-loop lab. Instead of
a human designing each experiment and submitting it, software picks the next experiment based on
what previous experiments showed, executes it via robots, reads the result, and picks the next
one — a loop that can run for days or weeks without a human in it.

Academic groups proved this works well before it became a commercial pitch. Berkeley's
**A-Lab** (2023) autonomously synthesized 41 new inorganic materials in 17 days, choosing its own
targets from computational databases and refining its own synthesis recipes when a first attempt
failed (§2.3 below has the technical detail). Carnegie Mellon's **Coscientist** (2023) used GPT-4
to design, plan, and execute real chemistry reactions end to end. Lee Cronin's group in Glasgow
built the **Chemputer** — essentially a "chemical programming language" (χDL) that lets a
recipe be executed identically on any compatible robotic hardware — and spun it out commercially
as **Chemify**.

What's different in the 2020s wave isn't really the robots — liquid handlers and plate readers
haven't changed that much since the 2000s. It's two things: **decision-making software** (usually
Bayesian optimization or, more recently, LLM-based agents) that can propose the next experiment
without a human in the loop, and — very recently, 2024 onward — **language models that can read
a written methods section and turn it into something closer to executable instructions**, which
is the specific claimed unlock behind this project's own thesis (see CONCEPT.md §4, Claim 2).

---

## 2. Core concepts and terminology

This section defines the vocabulary the rest of the primer (and the rest of this project's
research files) assumes.

**Cloud lab.** A physical laboratory you access entirely remotely — you never touch the
equipment. You submit an experiment as structured data/code, the facility's robots (and often
human technicians backing them up) execute it, and results come back digitally. The defining
feature is *remote submission of real physical work*, not automation per se — a lab can be
heavily automated and still require you to be physically present, and a cloud lab could in
principle (rarely in practice) be executed manually by staff on your behalf.

**Self-driving lab (SDL) / autonomous lab.** A lab where a decision-making algorithm — not a
human — chooses which experiment to run next, in a loop, based on the results of previous
experiments. A cloud lab is about *access*; a self-driving lab is about *autonomy of choice*. The
two are independent axes: you can have a cloud lab where a human still designs every experiment
(most of the 2010s wave), and you can have a fully self-driving lab that only its own research
group can access (most of the current academic SDL work). This project's ambition sits at the
intersection: remote, API-addressable, *and* capable of running closed loops.

**Closed-loop experimentation.** The specific pattern where "propose → execute → measure →
update belief → propose again" happens without a human making each intermediate decision. The
"loop" is closed when the measurement feeds back into what to try next automatically. This is the
mechanism CONCEPT.md §1–3 describes as already working for math and code and stalling for
physical science — an SDL is an attempt to close that same loop for physical experiments.

**Active learning / Bayesian optimization.** The algorithms that usually drive the "what
experiment next" decision in a self-driving lab. Bayesian optimization treats each experiment as
a costly query into an unknown function (e.g., "reaction yield as a function of temperature and
catalyst ratio") and uses a probabilistic model to pick the next query that's most likely to
either find a good result or reduce uncertainty the most — the same idea used for hyperparameter
tuning in machine learning, applied to real reagents. This is why SDL papers report things like
"discovered higher-performing structures with 18x fewer experiments" — the algorithm is choosing
informative experiments instead of an exhaustive grid.
([Emergent Mind — Self-Driving Laboratories overview](https://www.emergentmind.com/topics/self-driving-laboratories))

**Liquid handler.** A robot that pipettes precise volumes of liquid into wells, tubes, or plates
— the single most common piece of lab automation hardware, and usually the first thing any
automated lab buys. Ranges from cheap, open, hobbyist-adjacent platforms (Opentrons) to
enterprise systems costing tens to hundreds of thousands of dollars (Tecan, Hamilton).

**Plate reader.** An instrument that measures an optical property (absorbance, fluorescence,
luminescence) across every well of a plate simultaneously — the standard way an automated
biochemistry experiment reports its result as a number rather than something a human has to look
at.

**LIMS vs. LES.** Easy to confuse, genuinely different jobs. A **Laboratory Information
Management System (LIMS)** is sample-centric: it tracks what samples exist, where they are, what
tests have been run on them, and their chain of custody. A **Laboratory Execution System (LES)**
is workflow-centric: it makes sure a procedure is executed the same way every time, step by step,
usually in regulated manufacturing/QC settings where deviation has to be documented. Roughly:
LIMS answers "what happened to this sample," LES answers "was this procedure followed correctly."
Neither, on its own, produces the thing CONCEPT.md §6 calls for — a portable, machine-readable
record of what a robot *actually did*, including deviations, that another system could consume.
([Technology Networks — "ELN, LIMS, CDS, and LES: What's the Difference?"](https://www.technologynetworks.com/informatics/articles/eln-lims-cds-les-whats-the-difference-313834);
[LabKey — "What is a Laboratory Execution System?"](https://www.labkey.com/what-is-a-laboratory-execution-system/))

**Protocol / methods translation.** The problem of turning a human-readable description of an
experiment (a methods section in a paper, a postdoc's lab notebook, a verbal explanation) into
something a machine can execute — precise volumes, timings, instrument settings, in a format a
robot's control software understands. This is the specific technical bet in CONCEPT.md's Claim 2
and the subject of [research/W3-protocol-translation.md](W3-protocol-translation.md).

**Digital twin (of a lab).** A software model of a lab's physical state — which instruments
exist, their current calibration, what's loaded where — kept in sync with reality, so that
software can reason about what's actually possible right now without physically checking. Mature
in manufacturing; immature in life-science/chemistry labs specifically.

**Orchestration layer vs. owned instrumentation.** Two different bets about where a company sits
in this stack. **Orchestration** means you build the software that schedules, translates
protocols, and coordinates *other people's* instruments — you never own a robot. **Owning
instrumentation** means you buy or build the physical capacity yourself and sell access to it.
This is exactly decision D1 in RESEARCH-PLAN.md — whether the lab is the moat or just the minimum
viable substrate for proving the software.

---

## 3. The technical architecture of a self-driving lab

Strip away the marketing and every SDL — academic or commercial — is built from the same handful
of layers. This section walks through them using real published systems as concrete examples.

### 3.1 The four-layer stack

```
   ┌─────────────────────────────────────────────┐
   │  4. Decision layer                            │  what to run next
   │     (Bayesian optimization / LLM agent /      │
   │      active learning)                         │
   ├─────────────────────────────────────────────┤
   │  3. Orchestration / scheduling layer          │  when, on what instrument,
   │     (job queue, instrument reservation,        │  in what order
   │      warm-pool management)                    │
   ├─────────────────────────────────────────────┤
   │  2. Instrument driver / API layer             │  the actual robot commands
   │     (vendor SDKs, protocol languages like       │
   │      Autoprotocol, χDL, Opentrons Python API)  │
   ├─────────────────────────────────────────────┤
   │  1. Physical layer                            │  liquid handlers, plate
   │     (robots, sensors, reagents, consumables)   │  readers, furnaces,
   │                                                │  robotic arms, potentiostats
   └─────────────────────────────────────────────┘
```

Data flows back up through the same layers: raw instrument output → structured measurement →
fed into the decision layer → next experiment chosen → pushed back down.

**Layer 1 — the physical layer** is what most people picture when they hear "lab automation":
the actual liquid handlers, plate readers, furnaces, and robotic arms. This layer is old and
mostly solved — the same core instrument categories have existed since the 1990s HTS wave (§1.1).
What's changed recently is less the hardware itself and more which of it exposes a real software
API (§4.2 below covers this — it's a bigger practical blocker than people expect).

**Layer 2 — instrument driver / API layer** is the software interface that turns an abstract
instruction ("dispense 50µL of reagent X into well A1") into the specific commands a given
vendor's hardware understands. This is where **protocol languages** live: Opentrons' Python API,
Cronin's χDL (Chemical Description Language), the (mostly dormant) Autoprotocol standard. See
[research/W3-protocol-translation.md](W3-protocol-translation.md) for which of these actually
have adoption.

**Layer 3 — orchestration / scheduling** is the part CONCEPT.md §5 explicitly frames as "a
distributed systems problem wearing a lab coat": deciding which job runs on which instrument,
when, managing queues, keeping instruments "warm" (reagents staged, calibration current) versus
paying setup cost from cold every time — literally the same problem as a cloud compute scheduler,
except an "invocation" takes six hours instead of six milliseconds and a "worker" is made of
metal and occasionally needs its pipette tips replaced.

**Layer 4 — the decision layer** is what makes something a *self-driving* lab rather than just an
automated one. This is where Bayesian optimization or an LLM-based agent looks at accumulated
results and decides what to try next, closing the loop without a human in the middle.

### 3.2 Concrete example: A-Lab (Berkeley)

A-Lab is the clearest published illustration of all four layers working together. It searches for
new inorganic materials:

1. **Target selection** (top of the decision layer): candidate materials come from computational
   databases — the Materials Project and Google DeepMind's GNoME dataset of DFT-calculated
   phase-stability predictions — filtered for targets that are plausible, stable, and not yet
   made in the lab.
2. **Recipe proposal**: a machine-learning model trained on published synthesis literature
   proposes a first synthesis recipe (which precursor powders, what temperature, how long).
3. **Robotic execution** (layers 1–3): UR5e robotic arms handle powder dosing, load samples into
   box furnaces for heating, then move them to an X-ray diffraction (XRD) instrument for
   characterization — a fully automated chain from raw powder to measured result, no human
   touching anything in between.
4. **Analysis and re-planning** (back to the decision layer): the XRD pattern is analyzed by
   another ML model (trained on the Materials Project and the Inorganic Crystal Structure
   Database) to check whether the target material actually formed. If yield is below 50%, an
   **active-learning algorithm** proposes a *new* recipe, reasoning about which alternative
   reaction pathway has the best chance of reaching the target — and the loop repeats.

Over 17 days of continuous, human-free operation, A-Lab attempted 58 target materials and
successfully synthesized 41 of them — more than two novel materials a day, a rate no
human-paced lab operates at.
([Berkeley Lab News Center — "Meet the Autonomous Lab of the Future"](https://newscenter.lbl.gov/2023/04/17/meet-the-autonomous-lab-of-the-future/);
[Nature — "An autonomous laboratory for the accelerated synthesis of inorganic materials"](https://www.nature.com/articles/s41586-023-06734-w))
(A 2026 replication effort revised the confirmed count downward to 36 — noted in
[research/W8-addendum-weizmann-hebrew-search.md](W8-addendum-weizmann-hebrew-search.md) as an
out-of-scope flag; worth knowing the number has a documented correction.)

### 3.3 Concrete example: Coscientist and ChemCrow — LLMs at the decision layer

A-Lab's decision layer is classical ML (trained models + active learning), not a language model.
Coscientist (CMU) and ChemCrow are the examples where an **LLM itself** sits at the top of the
stack, reasoning in natural language about what experiment to run and calling tools to execute
it. Coscientist used GPT-4 and Claude together to plan, code, and execute six chemistry tasks
including optimizing a palladium-catalyzed cross-coupling reaction, end to end.
ChemCrow combined GPT-4 with 18 chemistry-specific tools and used **IBM Research's RoboRXN**
platform as its physical executor to autonomously synthesize DEET and several organocatalysts —
notably, RoboRXN is one of the only cases found anywhere in this project's research where an
*external* party (not IBM itself) used someone else's physical-execution platform as a service,
which is exactly the transaction this project's whole thesis is betting will become common. It's
still not self-serve or publicly priced (see
[research/W2-addendum-roboRXN-and-firms.md](W2-addendum-roboRXN-and-firms.md)).

### 3.4 Human-in-the-loop vs. fully autonomous

Almost nothing in this field is 100% unattended in practice. Even A-Lab's "autonomous" 17-day run
had human oversight and occasional manual intervention available; most SDLs run with a human able
to intervene on failures, refill consumables, or override a proposed experiment that looks unsafe
or wasteful. The realistic design space is a spectrum, not a binary:

- **Fully manual, remotely submitted** (early cloud labs like ECL/Strateos as originally
  conceived): a human designs every experiment; the lab just removes the requirement to be
  physically present.
- **Human-in-the-loop autonomous**: an algorithm proposes the next experiment; a human approves,
  vetoes, or adjusts before it runs. Common in early-stage or safety-sensitive SDL deployments.
- **Fully closed-loop**: the algorithm proposes and executes without per-experiment human
  approval, with humans monitoring in aggregate rather than per-run (A-Lab, AlphaFlow).

Where a given project sits on this spectrum is a safety and trust decision as much as a technical
one — see §7 below and [research/W7-safety-dualuse.md](W7-safety-dualuse.md).

---

## 4. The business landscape today: who's who and what bet each one is making

This is a map, not an exhaustive directory — grouped by *strategic position*, because the
position matters more than the company name. Full funding/founding detail for each lives in
[research/W1-graveyard.md](W1-graveyard.md); this section explains what each category means and
why the groupings matter.

### 4.1 Dead or struggling: the 2010s "owned cloud lab" generation

**Emerald Cloud Lab, Strateos (formerly Transcriptic), Zymergen, Ginkgo Bioworks' Foundry.**
All four bet on owning a physical facility and selling remote access or automated-service
contracts to it. All four are dead, pivoted, or badly strained today (§5 below covers why in
detail). The critical thing to understand about this group: **their technology largely worked.**
The automation ran, the robots executed protocols, the science got done. What they struggled to
find was enough steady-state paying demand to justify the capital cost of owning all that
capacity — which is precisely why "does the demand exist yet" (kill question K1 in
RESEARCH-PLAN.md) is the single most important open question for anyone considering this space
again.

### 4.2 Current generation: vertically integrated "own the atoms and the AI"

**Lila Sciences, Periodic Labs, Radical AI, Chemify, Arctoris.** This is the well-funded,
currently-active group. What unites them: each owns *both* its physical lab capacity *and* its
own AI/decision layer, and — critically — each intends to **keep the discoveries it makes**
rather than sell access to outsiders. Lila Sciences ($200M seed + $235M Series A, Flagship
Pioneering) and Periodic Labs ($300M seed, ex-OpenAI/DeepMind founders) are the best-funded,
both explicitly aiming at "AI scientist" positioning across broad domains. Chemify — Lee Cronin's
spinout — is the one closest to this project's own stated bet: it explicitly says it wants to
sell "on-demand molecule design and manufacturing" to external pharma/biotech partners, not just
consume its own output. But even Chemify's actual sales motion today is enterprise account
management, not a self-serve API — see
[research/W1-W2-addendum-chemify.md](W1-W2-addendum-chemify.md).

The strategic bet this whole group is making — every discovery generated in-house stays
in-house, value accrues to whoever finds the answer — is the one CONCEPT.md §7 explicitly
contrasts with this project's alternative bet: "own the boring substrate, publish the API, let
other people's agents get rich on top." That's a real, deliberate disagreement with the
best-funded players in the field, not an oversight.

### 4.3 Vertically integrated AI-for-science companies (the discovery side)

**FutureHouse, Recursion, Insilico Medicine, Chai Discovery, EvolutionaryScale.** A related but
distinct group: companies whose core product is AI-driven biological/chemical discovery, for
which physical validation is a necessary supporting function rather than the product itself.
Recursion runs one of the largest automated wet labs in biotech (up to 2.2M samples/week) purely
to feed its own drug-discovery models. FutureHouse converted a SF warehouse into its own wet lab
so its AI agent ("Robin") could validate its own hypotheses. Notably, **every single one of these
that touches physical experiments chose to own the lab rather than buy capacity externally** —
including the two exceptions, Chai Discovery and EvolutionaryScale, which don't own labs;
EvolutionaryScale was specifically **acquired by CZ Biohub to fix that gap through ownership**,
not by finding a vendor to rent from. This pattern — real desire for more physical throughput,
zero observed instances of buying it externally — is the single most load-bearing finding across
this entire research project (see [research/SYNTHESIS.md](SYNTHESIS.md) §1 and §2).

### 4.4 The standards / tooling layer

**Opentrons, Benchling, TetraScience, Allotrope Foundation, Riffyn (pre-acquisition).** This
layer doesn't run experiments at all — it sells the software connective tissue. Opentrons makes
cheap ($10–31k), genuinely open-API liquid handlers, which is why it shows up repeatedly across
this project's research as the one hardware platform accessible to a small team. Benchling and
TetraScience both build on the **Allotrope Simple Model (ASM)**, an open data-format standard for
converting raw instrument output into a common structure — this is real, live commercial
infrastructure with actual adoption (unlike most of the *protocol*-format standards, which are
mostly dormant — see [research/W3-protocol-translation.md](W3-protocol-translation.md)). Notably,
Anthropic released open-source tooling in March 2026 for converting instrument data into ASM
format, built on Benchling's own open-source `allotropy` parser — a sign this layer is actively
being commoditized rather than fought over.
([Benchling — "Introducing Benchling Connect"](https://www.benchling.com/news/benchling-connect-launches-instrument-connectivity-and-data-management))
Riffyn, the closest thing to a company selling *within-lab traceability* as a product, was
acquired by Siemens in 2022 and folded into their single-tenant manufacturing-execution suite —
evidence that even the tooling layer's best precedent for cross-lab trust got pulled toward
single-tenant enterprise rather than becoming an open service (see
[research/W3-W6-addendum-execution-traces.md](W3-W6-addendum-execution-traces.md)).

### 4.5 Why the groupings matter

Every category in §4.1–4.4 answers "own the atoms vs. orchestrate vs. pure AI-model-plus-lab" a
different way, and this project's own position (own the substrate, publish an open API, don't
keep the discoveries) doesn't cleanly match *any* existing group. That's either a genuine gap in
the market or a warning sign that nobody's tried this specific shape because it doesn't work —
which is exactly what kill question K1 and decision D1 exist to resolve.

---

## 5. Why the field has struggled

Three failure modes recur across the 2010s generation, and they're worth understanding as
distinct mechanisms rather than one vague "it didn't work out."

**1. Utilization economics.** A lab that promises fast turnaround has to keep capacity idle,
waiting for the next job — the same tension every cloud-compute or ride-hailing business faces,
except a liquid handler costs vastly more per hour of idle time than a spare server. Selling
*speed* means deliberately owning unused capacity; selling *low price* means keeping utilization
high, which means queues. A cloud lab has to pick one, and the 2010s generation generally couldn't
charge enough for speed to make owning idle capacity pencil out. CONCEPT.md §5 frames this
explicitly as a business-model decision, not an engineering one.

**2. The demand problem.** This is the dominant finding across this project's own research (see
[research/W1-graveyard.md](W1-graveyard.md) and [research/SYNTHESIS.md](SYNTHESIS.md)). Strateos
gives the cleanest first-party evidence: in April 2023 the company publicly announced it was
abandoning its centralized, shared cloud-lab model — the exact shape ECL and this project both
pursue — in favor of building automated labs *on customers' own premises*, explicitly "to focus
on customer demand."
([BusinessWire, 2023-04-18](https://www.businesswire.com/news/home/20230418006219/en/Strateos-Announces-Strategic-Shift-to-Focus-on-Customer-Demand-for-On-Site-Cloud-Labs))
Read plainly: the robots worked well enough to sell as a packaged product, but not enough
customers wanted to send their work into someone else's shared queue. Ginkgo's later
"consolidate Foundry facilities to cut cost" announcement is the same admission from a different
angle — excess owned capacity relative to actual demand. ECL and Arctoris, both still running the
original model years later (if strained), are the counter-evidence that keeps this from being
"zero demand" — the more accurate read is *real but thin* demand at the prices/models these
companies offered.

**3. Capital intensity outrunning revenue.** Zymergen is the clearest case: the automation
worked, but the product didn't survive contact with customers' real manufacturing processes and
the addressable market was smaller than modeled — so revenue never arrived on schedule, and the
very large amount of capital raised (>$1B pre-IPO) ran out *as a consequence* of missing revenue,
not as an independent failure. This is a subtler distinction than it sounds: capital intensity is
dangerous specifically *because* it forces you to bet on demand materializing on a schedule real
demand curves rarely follow — it amplifies the demand problem rather than being a separate cause.

**The throughline:** across every documented case in this research, **technology was never cited
as the reason something died.** No company blamed "the robots didn't work." The failure mode was
consistently downstream of that — not enough people wanted to buy what the working robots
produced, at the price needed to justify owning them.

---

## 6. Where the frontier actually is in 2026: what's genuinely new vs. what's been tried before

**Genuinely new since the 2010s generation died:**

- **LLMs can now read a methods section and produce something closer to executable
  instructions.** This didn't exist in any usable form in 2016–2019, when ECL and Strateos were
  built. Two 2026 papers (BenchBench-Protocol and a Dual-Agent translation framework) confirm
  this works — but also confirm it's unreliable in a specific, documented way: **plausible-but-
  wrong output** (omitted steps, wrong parameters) rather than obvious failure. See
  [research/W3-protocol-translation.md](W3-protocol-translation.md) for the detail. This is the
  technical unlock CONCEPT.md's Claim 2 is betting on, and the research pass broadly supports it
  as real progress — genuinely better than 2019, genuinely not solved.
- **Agentic AI as a plausible new category of "customer."** The claim that an AI agent wants
  volume and programmatic access in a way no previous buyer did (CONCEPT.md's Claim 1) is
  *conceptually* new — this specific kind of buyer literally didn't exist in 2016. But — and this
  is the sharpest finding in the whole research pass — **no external, arms-length instance of an
  agent (or anyone else) actually buying physical experiments over a self-serve API has been
  found anywhere**, including from companies with every financial incentive to find one if it
  existed. See [research/SYNTHESIS.md](SYNTHESIS.md) §1–2 for the full evidence trail. The
  concept is new; the transaction has never been observed.
- **Government funding is now explicitly targeting this infrastructure.** NSF is funding a $380M
  network of self-driving-lab research institutes plus a dedicated $20M project aimed
  specifically at "remote control of automated instrumentation" — real signal that serious
  non-dilutive money believes this substrate is worth building, separate from whether a
  commercial buyer exists yet.

**What hasn't changed, and was tried before without changing the outcome:**

- **The core hardware.** Liquid handlers, plate readers, robotic arms — this layer looks
  structurally the same as the 2000s HTS wave. Nothing about the robots themselves is why the
  2010s generation struggled or why a new attempt would succeed differently.
- **Protocol/data standards as a strategy.** Multiple committee-driven standards (Autoprotocol,
  LabOP/PAML, AnIML) have existed for years and never achieved real bench adoption — building a
  new rival standard is a well-worn dead end, not a fresh idea.
- **"Sell shared, remote lab access to pharma/academia."** This is literally what ECL and
  Strateos already tried, at scale, with real funding and real technology, and it's the segment
  that produced the field's clearest demand-side failure (Strateos's own 2023 pivot statement).
  Repeating this exact go-to-market without a genuinely different buyer is repeating the
  experiment that already returned a negative result.

**The honest summary for a newcomer:** the interface side of this field has moved in the last
few years in a way it hadn't in over a decade. The demand side has not been observed to move at
all — every company that could plausibly demonstrate the new kind of buyer exists has chosen to
build its own lab rather than prove a third party could sell it capacity. Whether that's because
nobody's tried the self-serve API version yet, or because it fundamentally doesn't work, is the
open question this whole project's research (see [research/SYNTHESIS.md](SYNTHESIS.md) §11,
follow-up question #7) keeps circling back to.

---

## 7. Glossary

| Term | Meaning |
|---|---|
| **HTS (High-Throughput Screening)** | Testing large numbers of compounds/samples rapidly using automated liquid handling and plate-based assays; the original 1990s pharma automation wave. |
| **Liquid handler** | A robot that pipettes precise liquid volumes into wells/tubes/plates. |
| **Plate reader** | An instrument that measures an optical signal (absorbance/fluorescence/luminescence) across an entire microplate at once. |
| **Cloud lab** | A physical lab accessed entirely remotely — you submit experiments as data/code, robots (and often staff) execute them, results return digitally. |
| **Self-driving lab (SDL) / autonomous lab** | A lab where an algorithm, not a human, chooses the next experiment based on prior results, in a closed loop. |
| **Closed-loop experimentation** | The propose → execute → measure → update → propose-again cycle running without a human deciding each step. |
| **Bayesian optimization** | An algorithm for choosing the most informative next experiment when each one is costly, by modeling uncertainty about an unknown function. |
| **Active learning** | The broader ML concept Bayesian optimization is one instance of: choosing which data point (experiment) to acquire next to learn fastest. |
| **LIMS (Laboratory Information Management System)** | Sample-centric software: tracks what samples exist, where, and their test history. |
| **LES (Laboratory Execution System)** | Workflow-centric software: ensures a procedure is followed the same way every time, common in regulated manufacturing/QC. |
| **ELN (Electronic Lab Notebook)** | Digital replacement for the paper lab notebook — records what a scientist did and observed. |
| **Protocol / methods translation** | Converting a human-written experimental description into machine-executable instructions. |
| **Execution trace** | A machine-readable record of what a robot/instrument *actually did* during a run, including any deviation from what was planned — distinct from just the final result. |
| **Digital twin** | A software model of a physical lab's current state (instruments, calibration, contents) kept synchronized with reality. |
| **Orchestration layer** | Software that schedules and coordinates experiments across instruments — can run against owned or third-party hardware. |
| **Warm pool / cold start** | Whether an instrument is kept staged and ready (warm) or has to be set up from scratch before a run (cold) — directly analogous to serverless compute. |
| **Config drift (lab context)** | An instrument gradually falling out of calibration without anyone noticing — the physical-world analog of a server silently diverging from its declared configuration. |
| **Quorum / correlated failure** | Running the "same" experiment on two instruments that share a vendor, calibration source, and reagent lot isn't true independent replication — they can fail identically, the way two servers in one availability zone can. |
| **Autoprotocol, SiLA 2, LabOP/PAML, AnIML** | Committee-designed protocol/data-format standards for lab automation — largely dormant, low real-world adoption (see [W3](W3-protocol-translation.md)). |
| **Allotrope / ASM (Allotrope Simple Model)** | An open, commercially-adopted data standard for converting raw instrument output into a common structured format. |
| **Opentrons OT-2 / Flex** | Low-cost ($10–31k), genuinely open-API liquid-handling robots — the accessible hardware entry point referenced throughout this project's research. |
| **Potentiostat** | An instrument that controls and measures voltage/current in an electrochemical cell — the core instrument for electrochemistry/battery experiments. |
| **CRO (Contract Research Organization)** | A company that runs experiments on behalf of a paying client, typically via traditional enterprise sales, not a self-serve API. |
| **DFT (Density Functional Theory)** | A computational method for predicting material/molecular properties from first principles — used (e.g., by A-Lab) to propose candidate materials before any physical synthesis. |
| **XRD (X-ray Diffraction)** | A characterization technique that identifies a material's crystal structure — A-Lab's primary automated readout. |

---

## Sources

- [Technology Networks — "The Evolution of High-Throughput Screening: From Manual to Ultra HTS"](https://www.technologynetworks.com/drug-discovery/articles/the-evolution-of-high-throughput-screening-from-manual-to-ultra-hts-411233)
- [The Scientist — "An Overview of High Throughput Screening"](https://www.the-scientist.com/an-overview-of-high-throughput-screening-71561)
- [Lab Manager — "High-Throughput Screening in Pharma Using Automated Liquid Handling"](https://www.labmanager.com/high-throughput-screening-in-pharma-using-automated-liquid-handling-35197)
- [ECL Blog — "Founding ECL"](https://blog.emeraldcloudlab.com/founding-ecl/)
- [Wikipedia — Emerald Cloud Lab](https://en.wikipedia.org/wiki/Emerald_Cloud_Lab)
- [Berkeley Lab News Center — "Meet the Autonomous Lab of the Future"](https://newscenter.lbl.gov/2023/04/17/meet-the-autonomous-lab-of-the-future/)
- [Nature — "An autonomous laboratory for the accelerated synthesis of inorganic materials"](https://www.nature.com/articles/s41586-023-06734-w)
- [Ceder Group, Berkeley/LBL — "Autonomous experimentation for accelerated materials discovery"](https://ceder.berkeley.edu/research-areas/autonomous-experimentation-for-accelerated-materials-discovery/)
- [Emergent Mind — Self-Driving Laboratories topic overview](https://www.emergentmind.com/topics/self-driving-laboratories)
- [Royal Society Open Science — "Autonomous 'self-driving' laboratories: a review of technology and policy implications"](https://royalsocietypublishing.org/rsos/article/12/7/250646/235354/Autonomous-self-driving-laboratories-a-review-of)
- [Technology Networks — "ELN, LIMS, CDS, and LES: What's the Difference?"](https://www.technologynetworks.com/informatics/articles/eln-lims-cds-les-whats-the-difference-313834)
- [LabKey — "What is a Laboratory Execution System?"](https://www.labkey.com/what-is-a-laboratory-execution-system/)
- [Benchling — "Introducing Benchling Connect"](https://www.benchling.com/news/benchling-connect-launches-instrument-connectivity-and-data-management)
- [Benchling — "Creates Open Source Library of Lab Instrument Data Converters"](https://www.benchling.com/news/benchling-open-source-library-lab-instrument-data-converters)
- [BusinessWire — "Strateos Announces Strategic Shift to Focus on Customer Demand for On Site Cloud Labs" (2023-04-18)](https://www.businesswire.com/news/home/20230418006219/en/Strateos-Announces-Strategic-Shift-to-Focus-on-Customer-Demand-for-On-Site-Cloud-Labs)
- This project's own prior research: [W1-graveyard.md](W1-graveyard.md), [W2-agent-customer.md](W2-agent-customer.md), [W2-addendum-roboRXN-and-firms.md](W2-addendum-roboRXN-and-firms.md), [W3-protocol-translation.md](W3-protocol-translation.md), [W3-W6-addendum-execution-traces.md](W3-W6-addendum-execution-traces.md), [W1-W2-addendum-chemify.md](W1-W2-addendum-chemify.md), [SYNTHESIS.md](SYNTHESIS.md)
