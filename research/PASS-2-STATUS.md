# Research Pass 2 — Findings, Status, and Handoff

Started 2026-09-08, current as of 2026-09-09. A second research pass commissioned to (a) find
topics the first pass never touched and (b) deep-dive each current player in the self-driving-lab
field.

**This file is self-contained.** If you are picking this work up cold — new session, new person —
read this and you have the state. Every claim below traces to a file in `topics/` or `players/`.

---

## 1. Bottom line

Pass 1 concluded the thesis rested on Claim 1 (agents want volume), with reproducibility (W6) as
the least-contested differentiator. **Pass 2 inverts that.** Five independent research threads,
searched separately and without knowledge of each other, converged on the same conclusion:

> The scarce thing is not throughput and not capacity. It is **machine-checkable trust in a single
> physical result.** That is Claim 3 (latency/overhead) plus W6 — not Claim 1.

| Claim | Status after pass 2 |
|---|---|
| "AI wants volume" (CONCEPT.md Claim 1) | **Does not survive as stated** |
| "Nobody sells reproducibility" (SYNTHESIS §6) | **False as written** — a ~$1.4–1.5B/yr industry sells it |
| "Nobody has ever rented physical capacity over an API" (SYNTHESIS §1) | **Survives, and is now much stronger** — but for a different reason than pass 1 gave |
| "Protocol translation is the unlock" (K2) | **Essentially answered — it works.** No longer the blocker |

---

## 2. The findings

### 2.1 The volume thesis does not hold
[topics/does-volume-help.md](topics/does-volume-help.md)

- **Scannell & Bosley 2016** (PLoS ONE): a 0.1 change in a screening model's predictive validity
  typically outweighs a **10–100x** change in throughput. Set against Eroom's Law — ~80-fold R&D
  productivity decline across exactly the decades HTS capacity exploded.
- Published closed loops converge in **10–30 experiments** for narrow, well-posed optimization
  (Torres et al. 2022 JACS: 15–24 of 1,728 configurations).
- Every AI-agent benchmark (LAB-Bench, ScienceAgentBench, MLE-bench, CORE-Bench, RE-Bench,
  RExBench) shows current systems solving a minority of realistic experiment-*design* tasks. An
  independent audit of Sakana's "AI Scientist" found a 42% experiment failure rate. **If the design
  half is weak, throughput on the execution half buys little.**
- Scientific-ML scaling laws are weak; datasets that scale cleanly (Open Catalyst, Matbench) are
  almost entirely computational, not physical.
- **Worst detail for the current domain pick:** electrochemistry's own literature treats physical
  experiments as a small confirmatory tail on large computational screens — one paper went
  **32M candidates → 18 physically tested**.
- The steelman survives only where the assay is near ground truth, the space is large and
  uncharacterized, and per-run cost is tiny relative to a hit: directed evolution, antibody
  maturation. Wet-lab biology, which this team cannot reach.

### 2.2 Reproducibility is already sold — narrowly, and not the way this repo needs
[topics/trust-accreditation-market.md](topics/trust-accreditation-market.md)

- Proficiency testing / external quality assessment already does what CONCEPT.md §6 proposes:
  identical samples to independent labs, agreement scored by z-scores, zeta-scores and Youden
  plots against a robust consensus value, sold as a subscription, often regulator-mandated.
  **RIQAS has 85,000+ participating labs; Bio-Rad EQAS 30,000+.**
- W6 and SYNTHESIS §6 missed this by searching only academic replication (RP:CB) and traceability
  tooling (Riffyn). PT/EQA, accreditation and CRMs were never in scope.
- **The narrow claim survives:** nobody sells real-time, per-invocation, machine-readable trust
  attestation over an API. PT/EQA is quarterly, per-lab not per-run, human-mediated, weeks of
  latency. That is the actual — smaller, still real — gap.
- **GLP requires a named human Study Director**, in direct tension with "no human in the loop" for
  submission-grade pharma data. No FDA guidance mentions self-driving labs at all.
- No evidence any cloud lab has ever held ISO/IEC 17025 accreditation. *Not fully closed —
  accreditor directories were not cross-checked. Highest-value single follow-up in this pass.*

### 2.3 Rent vs. build — the preconditions mostly are not met
[topics/rent-vs-build-precedents.md](topics/rent-vs-build-precedents.md)

- **Las Cumbres Observatory** is a working counterexample: documented REST API, published ILP
  scheduler, automatic re-execution on failure, commercial rate card ($450–500/hr), 15 years old.
  Scientific *measurement* bought arms-length and programmatically.
- But nearly all "rent physical execution" (MPW shuttles since 1981, Xometry, gene synthesis) is
  **fabrication to a fully-specified design**, not open-ended hypothesis testing. Nobody has built
  the DRC equivalent — machine-checkable pre-submission verification — for a wet-lab protocol.
  MOSIS worked because design-rule checking let a fab accept a stranger's design without trusting
  the stranger. **This is the sharpest single idea in the pass.**
- **Preconditions scorecard:** of 7 preconditions for renting beating building, ~1 met, 1 unknown,
  **5 unmet**. Most structural: lab hardware is cheap enough to own ($10–31k Opentrons) that "just
  build it" stays live in a way it never was for fabs or telescopes.
- **Margins invert the AWS assumption:** Xometry marketplace segment 34.7% gross margin; Protolabs
  owned-factory 49%; Twist vertically integrated 50.7%. Owning beats brokering, and none of it
  earns software margins. Bears directly on **D1** and the "Stripe for science" framing in **D2**.
- **Efabless/OpenMPW died March 2025** having met every precondition, stranding in-flight customer
  work — a sharper cautionary tale than Strateos, because it failed on funding, not demand.

### 2.4 The buyer side — outsourcing is normal; programmatic outsourcing is not
[topics/buyer-side-and-cros.md](topics/buyer-side-and-cros.md)

- The "nobody rents" sentence compresses three claims. **Outsourcing physical experiments** is a
  ~$93B/yr proven market (the CRO industry). **Building a marketplace for it** is also proven —
  Scientist.com (2007, acquired by GHO Capital 2025, counts Charles River as a *buyer*) and
  Science Exchange (2011, $1B+ cumulative GMV). Neither appeared in any prior file, despite being
  the closest existing comparables to this business model. **Self-serve execution** remains unobserved.
- **The hard version:** both marketplaces, over 15–19 years with real capital, drifted *toward*
  human mediation. Science Exchange's largest 2025 move was acquiring a concierge company;
  Scientist.com's API still stops at search/quote/compliance and needs an email to a human.
  "Two well-resourced attempts approached this boundary and retreated" is harder for the thesis
  than "nobody tried." The counter — both served *human* buyers — is real but unconfirmed: no
  agent-originated order growth is disclosed anywhere.
- **No agent can sign a contract**, hold budget authority, or clear a compliance qualification
  review. Near-term an agent is the requester behind a human, never the signatory.
- **BIOSECURE Act is a dated tailwind** — firms with WuXi-dependent contracts sit inside a live
  five-year grandfathering window with counsel advising transition planning. The only
  externally-imposed clock found in two research passes.

### 2.5 The existence proof — GPT-5 × Ginkgo, 36,000 experiments
[players/execution-platforms.md](players/execution-platforms.md)

**Independently verified by the parent session**, because the agent that found it self-caught two
fabrications during the same run. The claim holds up in full.

- GPT-5 designed, executed, analysed and iterated **36,000 cell-free protein synthesis experiments**
  in Ginkgo's cloud lab over six months, closed-loop, minimal human intervention. Cut sfGFP cost
  to **$422/g against a prior state of the art of $698/g** — 40% better on a standard benchmark.
  Preprint Feb 2026. [OpenAI](https://openai.com/index/gpt-5-lowers-protein-synthesis-cost/) ·
  [bioRxiv](https://www.biorxiv.org/content/10.64898/2026.02.05.703998v1) ·
  [PR Newswire](https://www.prnewswire.com/news-releases/ginkgo-bioworks-autonomous-laboratory-driven-by-openais-gpt-5-achieves-40-improvement-over-state-of-the-art-scientific-benchmark-302680619.html)
- **This closes K2.** The loop in CONCEPT.md §3 has been run at scale by a frontier model against
  real hardware. Protocol translation is not the blocker.
- **But it was a bilateral partnership, not a product.** Ginkgo still sells no self-serve or
  programmatic ordering. Nobody else can buy this. Ginkgo owned the atoms and the frontier lab
  came to *them* — a point for D1 Version B, against the thin-API-over-others'-capacity shape.
- **The result came in three rounds (~2 months), not 36,000 runs.** The win came from good design
  early, not from exhausting the budget — independently corroborating §2.1. The 36,000 is the
  press headline; the three rounds are the finding.
- **IBM RoboRXN shuts down 2026-10-28** — hosted platform and all APIs. The one platform an
  external agent (ChemCrow) ever drove is being switched off.
- **Chemify's XDL** is real, versioned (2.0), GitLab-hosted, AGPLv3 — with **zero confirmed
  adoption outside Cronin's own group**, and not exposed as an API.

### 2.6 The players — nobody sells it, on any continent
[players/lila-periodic.md](players/lila-periodic.md) ·
[players/cloud-lab-survivors.md](players/cloud-lab-survivors.md) ·
[players/asia.md](players/asia.md)

| Player | Sells physical execution programmatically? |
|---|---|
| Emerald Cloud Lab | No — no public price list, every tier via Contact Sales. SLL open (GPL v3), execution isn't |
| Chemify | No — XDL open, zero outside adoption, enterprise BD only |
| Ginkgo | No self-serve; OpenAI got a bespoke bilateral deal |
| IBM RoboRXN | Shutting down 2026-10-28 |
| Lila / Periodic / Radical AI | No — enterprise, vertically integrated |
| XtalPi | No — FTE-billed staffing + equipment sales |
| Insilico, USTC, NIMS/RIKEN/AIST, KIST/KAIST | No |
| Scientist.com / Science Exchange | Marketplace, human-mediated, no programmatic execution |

- **ECL is the key negative:** an open language does not imply open execution. Confirms CMU (2021
  deal, 2024 opening) as the one named customer, plus an unnamed "7 of top 10 pharma" press claim.
- **Lila's platform reportedly still requires human supervision** — "not yet fully autonomous" —
  despite $550M raised. Its four announced discoveries have **no paper, dataset, or independent
  replication**: the uncharacterized-pipeline failure mode CONCEPT.md §6 predicts, appearing in the
  best-funded player in the field.
- **Only one disclosed throughput figure exists in the entire research set:** Radical AI, ~100
  experiments/day. The absence of published runs/day everywhere else is itself a finding.
- **XtalPi** (HKEX 2228) has **300+ robotic workstations** — the largest disclosed footprint
  anywhere — and per its FY2024 audited annual report monetizes them via FTE-billed staffing and
  equipment sales only. Robotics segment RMB 162.8M, 61% of FY2024 revenue.
- **The structural argument, which is new and important:** the standard excuse for the negative
  result is VC timeline pressure. Chinese state capital is not bound by fund life, and still did
  not produce self-serve access. That removes the most convenient explanation.
- **Correction to W1-graveyard.md:** Lila's Series A was two closes ($235M Sept 2025 at $1.2B, plus
  $115M three weeks later, In-Q-Tel among new investors), not one. Reported up-rounds for Lila
  (~$8.5B pre) and Periodic (~$7–7.5B) are **not confirmed closed** — do not cite as fact.

### 2.7 The question that replaces "has anyone ever rented?"

The negative result is now far stronger than pass 1 recorded, and for a better reason. It is no
longer "we searched and found nothing." It is that **the best-resourced attempts on three
continents** — a $550M Flagship company, a public Chinese company with 300+ workstations, two
15-year-old marketplaces, and a frontier AI lab with unlimited budget — all had the incentive and
the means to build metered access, and each chose bilateral deals, FTE billing, equipment sales,
or human concierges instead. Meanwhile GPT-5 × Ginkgo proves the *technology* works.

So the gap is neither capability nor capital. **Something about this market keeps pulling suppliers
toward human-mediated, relationship-priced delivery, and no file in this repo yet explains why.**
That is the question that should head SYNTHESIS.md, replacing "has anyone ever rented" — which
pass 2 answered.

---

## 3. File status

### Complete
| File | Lines |
|---|---|
| [topics/does-volume-help.md](topics/does-volume-help.md) | 1139 |
| [topics/trust-accreditation-market.md](topics/trust-accreditation-market.md) | 849 |
| [topics/buyer-side-and-cros.md](topics/buyer-side-and-cros.md) | 815 |
| [topics/rent-vs-build-precedents.md](topics/rent-vs-build-precedents.md) | 729 |
| [players/execution-platforms.md](players/execution-platforms.md) | 762 |
| [players/lila-periodic.md](players/lila-periodic.md) | 736 |
| [players/asia.md](players/asia.md) | 696 |

`buyer-side-and-cros.md` has no consolidated Sources index — its agent was cut off. Citations are
inline with URLs and dates; only the end-of-file index is missing. Its §§1–9 are the agent's work;
the closing sections were written by the parent session from them.

### Running when this file was last updated — check the files themselves for current state
`players/academic-sdls.md` (was 1087 lines, 5 TODOs — the A-Lab dispute section is the highest-value
remaining item in the pass) · `players/cloud-lab-survivors.md` (was 1128 lines, 2 TODOs — chasing
what is behind Strateos' developer portal) · `topics/frontier-labs-and-states.md` (new — is OpenAI
a buyer or a builder; DOE Genesis Mission; Israeli grant programmes) ·
`players/ai-for-science-validation.md` (new — direct-quote evidence that anyone with money says the
wet lab is their constraint; whether bilateral partnership is becoming the standard structure)

### Not started, and not queued
`players/orchestration-vendors.md` — Biosero, Artificial, Synthace, Cellario, OPC UA LADS. Tests
whether the software layer is already commoditized, i.e. whether **D1 Version A** is viable at all.
The highest-decision-value item left. · `players/new-entrants-2026.md` — YC batches through S26,
2024–26 funding rounds.

### Data-quality note
The agent producing `execution-platforms.md` caught and corrected an invented DOI and a fake URL in
its own draft before finishing. Its headline finding was verified independently and is sound. Other
claims in that file have **not** been re-verified — check its citations before external use. Every
agent prompt after that point carries an explicit anti-fabrication warning.

---

## 4. Corrections owed to existing documents

**Applied 2026-09-11**, once the four remaining research files (orchestration-vendors,
new-entrants-2026, frontier-labs-and-states, ai-for-science-validation) completed and Pass 2 was
functionally done. All 11 items below are now reflected in CONCEPT.md, SYNTHESIS.md,
W6-reproducibility.md, RESEARCH-PLAN.md, NEXT-STEPS.md, and PROFESSOR-QUESTIONNAIRE.md. Item 1 was
found already moot — the current CONCEPT.md §1 carries no citation to fix (likely resolved in an
earlier untracked edit). Kept below as the historical record of what was queued.

1. **CONCEPT.md §1** — the `arxiv.org/abs/2608.16753` citation still doesn't support the sentence
   it's attached to (carried from pass 1, [citation-check](citation-check-2608.16753.md)).
2. **CONCEPT.md Claim 1** — decouple "AI wants volume" from "more experiments = better science."
   Reframe around fast, trustworthy iteration over a small, well-chosen sequence.
3. **CONCEPT.md Claim 2 / K2** — the interface question is answered. GPT-5 × Ginkgo ran the loop at
   scale. Restate as settled, and move the weight onto what remains unsolved.
4. **CONCEPT.md §6** — "Nobody currently produces it" is too strong. PT/EQA produces cross-lab
   agreement evidence commercially; what's absent is per-run, synchronous, machine-readable
   attestation.
5. **CONCEPT.md §6 / "no human in the loop"** — flag the GLP Study Director requirement as a hard
   constraint on regulated-market data.
6. **SYNTHESIS.md §1** — scope the "nobody rents" finding to life sciences; cite Las Cumbres as the
   out-of-scope counterexample and MOSIS as the standardization precedent. Replace the standing
   question with §2.7 above.
7. **SYNTHESIS.md §6** — rewrite. The premise is wrong; the narrowed version is still defensible.
8. **SYNTHESIS.md §11 item 7** — retire. "Has any company ever chosen to rent" is answered: yes,
   constantly, at ~$93B/yr. The question was mis-specified, not unanswered.
9. **W6-reproducibility.md** — add PT/EQA, ISO 17025 and CRMs, never searched in pass 1. Also
   Science Exchange is under-described there — it appears only as RP:CB execution capacity, but is
   a surviving commercial marketplace with $1B+ cumulative GMV.
10. **RESEARCH-PLAN.md §7 D1/D2** — record the margin evidence (owning beats brokering) and the
    Ginkgo-owned-the-atoms pattern as new input against the thin-API shape.
11. **NEXT-STEPS.md** — add the BIOSECURE grandfathering window to the timing logic. Update the
    professor questions per §6 below.

---

## 5. Operational notes for the next wave

The first attempt at this pass launched 13 agents at once and **lost all of it**. Two limits bind:
a session usage cap, and a **web-search budget shared across the whole conversation** (200 calls),
which 13 search-heavy agents exhausted in minutes. One agent also spawned its own sub-agents.

What fixed it, in order of importance:
- **Incremental writes.** File skeleton with TODO markers created *first*, sections filled and
  saved as the agent goes. This is why three "failed" agents still delivered 400–900 lines each
  instead of nothing. Keep this instruction in every prompt.
- **Batches of 4**, not 13.
- **Hard cap of ~10–12 WebSearch calls each**, WebFetch against known URLs preferred.
- **No sub-agent spawning.**
- **Resume, don't restart** — point a fresh agent at the partial file and tell it to fill the TODOs,
  and explicitly permit it to edit that one file.

---

## 6. What this pass has not resolved

The professor and INIES meetings in [NEXT-STEPS.md](../NEXT-STEPS.md) §1 remain the highest-leverage
open items, and nothing here substitutes for them. **But the questions to bring have changed.**

The lead question is no longer "if you had 100x throughput, what would you do differently" — pass 2
suggests the honest answer is "not much," and asking it wastes the meeting. Better:

> **"When you don't believe a number, what do you do to check it, and what does that cost you in
> time?"**

That tests the part of the thesis that survived. Two supporting questions, both now better
grounded than they were:

- *"How much of a protocol is written down versus in a postdoc's head?"* — still unanswered in the
  literature (pass 1 finding), still only answerable by a working scientist.
- *"Has anyone outside your lab ever run your protocol and got your answer?"* — this is the
  cross-lab agreement question, and §2.2 shows an entire industry exists to answer it for regulated
  analytical labs but not for research labs.
