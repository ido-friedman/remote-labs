# Remote Labs — Research Plan

Status: pre-decision. Written 2026-09-07 after a grilling session.
Purpose: turn a thesis into four kill questions, and specify the research that answers them.

---

## 1. The thesis, as currently stated

AI is superhuman where verification is free, instant, and reproducible — math (a proof checks
or it doesn't) and code (a test runs or it doesn't). That's what lets the generate→verify loop
spin without a human in it.

Science has the same structure — hypothesis, prediction, test — but the verification step costs
money, takes weeks, needs hands, and doesn't reproduce cleanly. So AI's advantage collapses to
the part it can already do (read everything, connect it, propose theories) and stalls at the test.

**The bet:** you can make atoms behave enough like bits — cheap enough, fast enough, reliable
enough, addressable over an API — that the loop closes. Not "labs, but remote."
**Verification-as-a-service for physical claims.**

### Settled positions

| Question | Answer |
|---|---|
| Which bottleneck | Loop **latency**, **human labor**, **access**. Explicitly *not* raw cost/throughput. |
| Layer of the stack | **Own the atoms.** Not orchestration, not a pure standards play. |
| Is the brain in scope | **No.** Open API, ship a default agent, expect open-source agents to beat it. |
| What changed since ECL/Strateos | **(c) The interface changed** — LLMs can now turn a methods section into an executable protocol. Primary. **(a) The customer changed** — agents want 1000x more runs — as enabler. |
| Validity approach | Instinct toward **cross-lab replication** (quorum reads for physical measurement). |

### Still open

- **D1 — Is the lab the moat or the complement?** (Version A: software is the asset, lab is the
  minimum viable substrate. Version B: physical API-addressable capacity is the scarce thing.)
  Your own answers point both ways. Weizmann access tilts toward A.
- **D2 — Company or long research project?** "We'll study physics, chemistry and biology" is a
  3–5 year arc. That's legitimate but it isn't a startup timeline.
- **D3 — Domain selection criterion.** Deferred pending research. If the professor relationship
  is real, this mostly resolves to "whatever that lab does."

### Founder position (constraints the plan must respect)

- Software/SRE/tech-lead background: in-house FaaS, big-data backends. **Strong fit for the
  software half** — a cloud lab *is* a multi-tenant scheduler with 6-hour invocations, warm-pool
  economics, and physical workers. Calibration drift is config drift.
- **Zero bench experience** on the team. Nobody can look at a weird curve and say "that's the pipette."
- Israel; Weizmann professor reachable for a meeting.
- Capital: unstated. Assume constrained until told otherwise.

---

## 2. The four kill questions

Everything below exists to answer these. If any comes back wrong, the project changes shape.

| # | Kill question | If the answer is bad | Workstreams |
|---|---|---|---|
| **K1** | **Does the demand exist yet?** Is anyone actually buying API-driven physical experiments at volume today? | This is a 2028 bet. Build the software layer against borrowed hardware and wait; do not buy robots. | W1, W2 |
| **K2** | **Is protocol translation the real unlock?** Is methods-text → executable protocol actually hard-but-now-possible? | If already solved: no software moat, you're a hardware business. If unsolvable: no product at all. | W3 |
| **K3** | **Does a viable domain exist?** One where overhead ≫ physics floor *and* minimum rig ≤ your capital. | You can't start. Pivot to orchestration or software-only. | W4, W5 |
| **K4** | **What actually killed the corpses?** Demand, capital, or technology? | If utilization economics is structural, owning a lab never works — forced into Version A or orchestration. | W1 |

---

## 3. Do this first (free, and it dominates everything below)

**The professor meeting.** It costs nothing, it can happen in weeks, and it can resolve D1, D3,
and half of K3 in a single conversation. Do not let it wait for the research to finish — the
research is better *after* one real conversation with someone who runs a lab.

**Reframe the ask.** Do not pitch "I want to build a cloud lab." Pitch:

> "What's the slowest part of your loop that *isn't* physics? Where does a week disappear to
> queueing, scheduling, or waiting on a person? I build distributed systems and I'd like to
> build you a scheduler for free."

**Questions to bring:**
1. From deciding to run an experiment to having the number in hand — what's the wall-clock time,
   and how much of it is the experiment actually running?
2. What's the most-contended instrument, and what does its queue look like?
3. When a run fails, how do you find out, and how long after?
4. How much of a protocol is written down vs. in a postdoc's head? *(This is K2, asked sideways.)*
5. Who else could run your protocol and get your answer? Has anyone tried?
6. If you could run 100x the experiments at the same cost, what would you actually do differently?
   *(This is K1, asked of a real scientist.)*

**What to listen for:** if the honest answer to (6) is "nothing, I'd still be limited by what I
can think of and interpret" — that is a serious blow to the whole thesis and you want to hear it
now, from a friendly source, rather than in year three.

**What to offer:** free software, no IP claim, no equity conversation. You want a design partner
and a teacher, not a deal. Avoid the tech-transfer office (Yeda) entirely at this stage — a formal
arrangement means the institute owns a slice of the IP forever, in exchange for atoms you don't
need yet.

---

## 4. Research workstreams

Ordered by leverage. Each names what to find, my prior, and what would change the plan.

### W1 — The graveyard and the living  → K4, K1

**Find:** what specifically happened to the owned-cloud-lab companies, and what the current
generation is actually doing.

- **Dead/struggling:** Emerald Cloud Lab (built literally this — remote, API-addressable, owned
  facility), Transcriptic/Strateos, Zymergen, Ginkgo Bioworks' foundry (repriced ~99%, mass layoffs).
- **Current generation:** Lila Sciences, Periodic Labs, Arctoris, Chemify (Cronin's spin-out),
  Radical AI, Orbital Materials, plus pharma-internal automation.
- **For each:** thesis, layer of the stack (atoms vs. orchestration), who they sold to, funding,
  headcount trajectory, and the specific cause of death or current position.

**The question that matters:** ECL had money, expertise, and a working product. Did it die of
**demand** (empty machines — nobody wanted 10,000 runs/week), **capital** (capex outran revenue),
or **technology** (the automation didn't actually work)?

**My prior:** demand. They built supply against a customer that didn't exist. Every existing buyer
— pharma, academia — was optimized for *few, careful, expensive* experiments, not *many, cheap,
fast* ones. If that's right, your entire thesis rests on the agent being a genuinely new kind of
customer, and K1 becomes the whole company.

**Changes the plan if:** the cause was capital or technology rather than demand — that would mean
the demand was there all along and someone competent and well-capitalized should just try again,
which is a much more crowded and better-funded race than you can win.

---

### W2 — Does the agent-customer exist today?  → K1

**Find:** hard evidence that anyone is buying physical experiments programmatically, at volume, right now.

- What do the AI-for-science outfits actually do for physical validation? FutureHouse, Lila,
  Isomorphic, Recursion, Insilico, Chai, EvolutionaryScale — do they own labs, use CROs, or stop
  at computation?
- Published closed loops where the *design* side was an LLM/agent and the *execution* side was
  real hardware: A-Lab (Berkeley), Coscientist (CMU), ChemCrow, Chemputer/Chemify. How many
  runs? Who paid?
- Are CROs seeing API-driven order flow? Do any expose a real programmatic ordering API?
- Weak signals: job postings for "lab automation engineer" at AI companies; AI companies buying
  wet-lab space; grant calls for self-driving labs.

**My prior:** the demand is real but early and concentrated inside vertically-integrated players
who build their own labs precisely *because* nothing good exists to buy. That's simultaneously
the market opportunity and the reason your first ten customers may not exist.

**Changes the plan if:** you find nobody buying and nobody planning to — then D2 answers itself
(research project, not company) and you should build software against borrowed hardware for
several years.

---

### W3 — Is protocol translation actually the unlock?  → K2

This is your stated "what changed," so it deserves the sharpest scrutiny. **Do not invent a
standard before checking what exists.**

**Find:**
- Existing protocol/data standards: Autoprotocol, SiLA 2, LabOP/PAML, AnIML, Allotrope (ASM),
  Opentrons Python API, protocols.io. Which are alive, which are adopted, which are zombies?
- State of the art on methods-text → executable protocol. How reliable is it? What's the error
  mode — does it produce plausible-but-wrong protocols? Any benchmarks?
- The **tacit knowledge** problem: what fraction of a real protocol is never written down?
  ("Vortex until it looks right." "Use the good pipette.") This is the crux — if most of a
  protocol lives in a postdoc's hands, translation isn't a text problem and LLMs don't unlock it.
- **The reverse direction, which nobody sells:** the machine-readable *execution trace*. What
  actually happened, including deviations. If your instinct in D1 is Version A, this is the asset.

**My prior:** translation is genuinely better than it was in 2019 and genuinely not solved, which
is the good case for you. But the hard part isn't parsing English — it's that the source text is
*incomplete*, and no model fixes missing information. The real unlock may be less "LLMs read
papers" and more "the loop can now run without a human deciding each next step."

**Changes the plan if:** a standard already has real adoption — then adopt it and compete on
execution, don't build a rival format. Also note: bio-research tooling for Allotrope/ASM
conversion is already available in this environment, which is itself evidence the standards layer
is being commoditized.

---

### W4 — Domain selection matrix  → K3

**Build a comparison table.** Candidates: electrochemistry / battery half-cells; catalysis
screening; plate-based biochemical assays with optical readout; analytical chemistry method
development (HPLC/MS); formulation/polymer screening; microbial growth assays; benchtop materials
synthesis + characterization; photonics/optics bench.

Score each on:

| Criterion | Why it matters |
|---|---|
| **Overhead : physics ratio** | Your product is latency. A 6-week loop that is 5 weeks of queue is a target; one that's 5 weeks of cell growth is not. **Primary filter.** |
| Minimum viable rig capex | Gates whether you can start at all. |
| Cycle time (physics floor) | Sets the ceiling on loop speed. |
| Readout machine-readability | A curve the instrument emits natively beats an image needing interpretation. |
| Cost per run | Determines whether a wrong answer costs pennies or thousands. |
| Existing automation density | High density = you're competing on price with amortized equipment. |
| Buyer willingness to pay | Is there anyone besides an agent? |
| Safety / regulatory friction | Anonymous API + chemistry is a real problem (W7). |
| Reachable at Weizmann | If the professor is real, this may dominate everything else. |

**My prior:** electrochemistry looks strongest on the stated criteria — real dollar value per run,
natively machine-readable output, days not weeks, cheap failures, and a genuine access story.
Cell biology fails on the physics floor: nothing makes cells grow faster, so latency isn't winnable.
**But** if the professor's lab does something else, that probably wins anyway — a real design
partner beats a better-scoring domain on paper.

---

### W5 — Hardware and the cost floor  → K3

**Find:** the actual dollar floor for one closed loop, single instrument class.

- Programmable platforms: Opentrons (OT-2/Flex) as the cheap entry point; Tecan, Hamilton,
  Chemspeed at the high end. Potentiostats (BioLogic, Gamry) if electrochemistry.
- **Used equipment market** — likely 5–10x cheaper and under-explored by software people.
- Which instruments expose a real API vs. Windows-only vendor software with no automation path.
  *(This is often the actual blocker and it's badly documented.)*
- Israel-specific: import duty and lead times on instruments, reagent/chemical import friction,
  lab space cost around Rehovot/Ness Ziona, insurance and safety requirements for a non-institutional lab.
- Rent-vs-buy: can you buy core facility time by the hour instead of owning anything?

**My prior:** the floor for a credible single-instrument loop is lower than you expect
(low tens of thousands, less used) and the real cost is *space, safety compliance, and the person
who knows what they're doing* — none of which are hardware.

---

### W6 — Reproducibility as the product  → differentiator

Your quorum instinct is right and mis-scoped. Two rigs you bought from the same vendor, calibrated
by the same person, running reagents from the same lot, fail the *same way* — that's two replicas
in one availability zone.

**Find:** does anyone sell reproducibility? Metrology and calibration standards for automated labs;
reference materials; how replication studies are currently funded and run; whether
"independently reproduced, here are both traces" has any buyer.

**My prior:** this is your most defensible long-term position and it's the one your background
uniquely fits — controls-as-middleware, config versioning, drift telemetry are SRE problems in lab
coats. v1 gets independence from *controls* (known-answer standards in every batch, blanks,
randomized positions, drift logs), not replicas. v2 is cross-**operator** replication once a
second lab speaks your protocol format. The field is starving for this and nobody is selling it.

---

### W7 — Safety, dual-use, and who's allowed to call the API  → gating

An open API that lets anonymous agents run chemistry is a real problem, not a footnote, and it
will be the first question any serious partner or investor asks.

**Find:** existing screening regimes (nucleic acid synthesis screening, IBBIS, Australia Group
chemical lists); how existing cloud labs gated access; Israeli regulation on controlled substances
and precursors; what liability a non-institutional lab carries.

**My prior:** solvable, but it forces **known, verified customers** rather than anonymous API keys
— which quietly contradicts the "access" bottleneck you chose in Q1. Worth confronting early:
the person who most needs access is exactly the person you can least verify.

---

### W8 — Academic access model  → D1, D3

**Find:** how Weizmann (and Israeli institutes generally) run core facilities — who can buy time,
at what rate, with what scheduling; whether an outside company can be a customer; what IP terms
attach to collaboration vs. a formal Yeda arrangement; who in Israel already works on self-driving
labs or lab automation.

**My prior:** core-facility access as a paying customer is far cheaper than owning, and is the
correct v0 for a team with no bench experience. It also directly tests Version A: if your software
demonstrably speeds up someone else's lab, you have a product before you own a single robot.

---

## 5. Sequencing and gates

| Stage | Do | Gate to pass |
|---|---|---|
| **0. Now** | Professor meeting. W1 + W2 in parallel (they're desk research). | Does a real scientist confirm overhead ≫ physics in their loop? Did ECL die of demand? |
| **1.** | W3 + W4. Pick one domain, one experiment class, describe one run end to end. | Can you name a single experiment class and defend it? |
| **2.** | W5 + W8. Cost the minimum loop two ways: own it, or rent core-facility time. | Is the floor within reach? |
| **3.** | Build the software against *borrowed* hardware. One protocol, one instrument, one closed loop. | Does a real scientist use it twice without being asked? |
| **4.** | Only now decide D1/D2 with evidence, and buy hardware only if stage 3 passed. | Working closed loop + one scientist who wants it → it's a company; recruit a domain co-founder. |

**The discipline this enforces:** no capex before stage 4. Everything up to that point is desk
research, conversations, and software — the things you're actually good at. If the thesis is
wrong, you find out having spent time rather than money.

---

## 6. What I'd flag as the biggest risks

1. **The customer may not exist yet.** This is ECL's cause of death and your thesis is that it's
   changed. It might change in 2028 rather than 2026, and a lab is an expensive way to wait.
2. **Zero bench experience.** Not fatal, but it means the first hire/partner is a scientist, not
   an engineer, and self-studying three sciences is not a substitute for it.
3. **The two halves of the plan disagree.** You identified a *software* unlock and chose a
   *hardware* position. Unresolved (D1). Weizmann access is the cheapest way to test A before
   committing to B.
4. **Latency may not be worth what you think.** If a scientist's honest answer to "what if you had
   100x the runs" is "nothing changes," then speed isn't the product and the whole framing needs
   rebuilding.
5. **You picked latency and access but dropped reproducibility.** An agent running 10,000 cheap
   experiments on a badly-characterized instrument will fit a confident model to your equipment's
   failure mode. Industrializing false positives is a real way to do harm here, and W6 is the
   answer to it — which is why it's a feature and not a cost.

---

## 7. Open decisions carried forward

- **D1** — Lab as moat (B) or complement (A)? **New evidence from pass 2, leaning toward B
  (own the atoms), against the plan's original AWS-style intuition — see
  [research/PASS-2-STATUS.md §2.3](research/PASS-2-STATUS.md).** Margins invert the software-AWS
  assumption in physical execution specifically: Xometry's asset-light marketplace segment runs
  **34.7% gross margin**; Protolabs' owned-factory segment runs **49%**; Twist (vertically
  integrated) runs **50.7%**. Owning beats brokering, and none of it earns software margins. This
  is reinforced by the GPT-5 × Ginkgo result (§2.5 there): the frontier AI lab with the most
  capital and the strongest incentive to buy execution over an API instead partnered bilaterally
  with a company that **already owned the atoms** — Ginkgo came to the deal owning the lab, not
  the other way around. Both data points point toward Version B (or at minimum, toward owning a
  real backend early rather than staying a pure thin-API layer) more strongly than the plan
  assumed when D1 was first opened.
- **D2** — Company with a 12-month conversion trigger, or long research project? **Provisionally
  resolved 2026-09-07: "Stripe for science" — a for-profit company, VC-fundable, but explicitly
  mission-first (judged partly by science enabled, not only revenue captured).** This rules out
  the pure-nonprofit framing (à la FutureHouse) and the "long research project with no company"
  framing. It does **not** resolve D1 — see [research/PRODUCT-IDEAS-RANKED.md](research/PRODUCT-IDEAS-RANKED.md)
  §3 for why the top-ranked near-term idea (own an electrochemistry instrument via INIES) and the
  literal Stripe shape (a thin API over *other people's* capacity) pull in different directions,
  and the recommended sequencing (use the owned-instrument pilot as the first backend behind an
  API designed to plug in more, rather than letting it become the whole business). **The margin
  and Ginkgo-owned-the-atoms evidence above (D1) strengthens this sequencing recommendation
  specifically** — literal "Stripe for science" (thin layer, zero owned capacity) looks weaker as
  a starting shape than "own one real backend, publish an API over it, add other people's
  capacity later," which is closer to what every successful comparable (Ginkgo, Protolabs, Twist)
  actually did.
- **D3** — Domain selection criterion: accessibility (if professor is real) vs. overhead:physics ratio.
- **D4** — Study three sciences, or recruit one person who already knows one? *(deferred behind D2)*
- **D5** — API unit of work: primitives vs. intents. MCP is transport, not an answer to this.
  *(deferred behind domain selection)*
- **D6** — Latency SLA and utilization appetite. *(deferred behind domain selection)*
- **D7** — Data ownership: who owns results generated on your machines? *(will decide whether
  serious customers can use you at all)*
