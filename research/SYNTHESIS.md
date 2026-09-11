# Synthesis — Remote Labs Research Pass

Ties together all 14 files in `research/` (W1–W8 plus 6 addenda and one citation check)
against the four kill questions and seven open decisions in [RESEARCH-PLAN.md](../RESEARCH-PLAN.md).
Compiled 2026-09-07. This is a desk-research synthesis, not new investigation — every claim
below traces back to a specific file in this directory.

---

## 1. Bottom line

> **Superseded by a second research pass — see
> [PASS-2-STATUS.md](PASS-2-STATUS.md).** The finding below is correct as far as it goes but
> needs scoping: it holds specifically for **life sciences/chemistry execution**. Las Cumbres
> Observatory is a documented, 15-year-old counterexample one field over — a working REST API,
> published scheduler, commercial rate card, arms-length rental of physical *measurement*
> (telescope time). And MOSIS (since 1981) shows the actual precedent for "a stranger rents
> execution over an API from people who don't know them": a **machine-checkable pre-submission
> check (design-rule checking)** that let a fab accept a design from someone it had never
> vetted. Nobody has built the DRC equivalent for a wet-lab protocol — that gap, not the
> existence of rental-over-API as a category, is the sharper finding. See
> [topics/rent-vs-build-precedents.md](topics/rent-vs-build-precedents.md).

**The desk research converges hard on one thing: nobody has found a single case of an
external, arms-length, self-serve "agent buys physical experiments over an API" transaction,
anywhere, from any life-sciences/chemistry supplier, at any price.** Every company touching this
space — the dead generation and the current one — responded to wanting more physical throughput
by **owning** a lab, not by buying capacity from someone else. This shows up independently in W1,
W2, and three of the six addenda. It is the single most load-bearing finding in the whole pass,
because it cuts directly against Claim 1 of CONCEPT.md ("the demand is new") in its strongest
form — the demand for *physical experiments* looks real, but the demand for *buying them over an
API from a third party* has never been observed, not even once, including from companies with
every incentive and enough capital to do it if it worked.

That doesn't kill the thesis. It reframes it — and pass 2 answered the reframed question below in
full, then reframed it again. Pass 1 asked: "has anyone ever *chosen to rent* rather than
*build*, and if not, why not?" Pass 2 found the answer is **yes, constantly, at ~$93B/yr** (the
CRO industry) — that question was mis-specified, not unanswered (see §11 below). The question
that actually replaces it, per
[PASS-2-STATUS.md §2.7](PASS-2-STATUS.md#27-the-question-that-replaces-has-anyone-ever-rented):
the best-resourced attempts on three continents — a $550M Flagship company (Lila), a public
Chinese company with 300+ workstations (XtalPi), two 15-year-old marketplaces (Scientist.com,
Science Exchange), and a frontier AI lab with unlimited budget (OpenAI × Ginkgo) — all had the
incentive and the means to build metered, self-serve access, and each chose bilateral deals, FTE
billing, equipment sales, or human concierges instead. **Something about this market keeps
pulling suppliers toward human-mediated, relationship-priced delivery, and no file in this repo
yet explains why.** That is the standing question now, not "has anyone ever rented."

---

## 2. K1 — Does the demand exist yet?

**Verdict: real but uncaptured. No observed external buyer of API-driven physical execution.**

- Every well-funded AI-for-science player (FutureHouse, Lila Sciences, Periodic Labs, Recursion,
  Insilico) owns or is building its own lab. [W1](W1-graveyard.md), [W2](W2-agent-customer.md)
- The two exceptions found — Chai Discovery and EvolutionaryScale, which don't own labs —
  don't disprove this: EvolutionaryScale was *acquired by CZ Biohub specifically to fix that
  gap through ownership*, not through procurement. Even the exception resolves toward "own it."
  [W2-addendum-roboRXN-and-firms](W2-addendum-roboRXN-and-firms.md)
- Chemify — the single closest live comparable to this project's actual bet (owns atoms, aims
  to sell synthesis-as-a-service externally) — has real traction (8 of top 20 pharma, a Gates
  Foundation grant) but it is 100% enterprise sales / account management. No API, no developer
  portal, no self-serve ordering found anywhere. This is evidence *against* an agent-driven
  customer existing today, not for it. [W1-W2-addendum-chemify](W1-W2-addendum-chemify.md)
- IBM's RoboRXN — the one platform an external agent (ChemCrow) has actually used — ran with
  strong reliability (83% single-step success, 3,000+ actions) but had no self-serve external
  access or public pricing, and **pass 2 found the hosted platform and all programmatic APIs are
  shutting down 2026-10-28** — the one platform an external agent ever drove is being switched
  off. [W2-addendum-roboRXN-and-firms](W2-addendum-roboRXN-and-firms.md),
  [players/execution-platforms.md §3](players/execution-platforms.md)
- Enamine's REAL API is the closest thing to a live "programmatic chemistry" endpoint that
  exists — but it's catalog/quoting, not execution, and no vendor (Enamine, Mcule) discloses
  agent-originated order growth. A third-party `chemspace-mcp` server shows the ecosystem is
  building agent-facing tooling ahead of any vendor's own agent-facing product.
  [W2-agent-customer](W2-agent-customer.md), [W2-addendum](W2-addendum-roboRXN-and-firms.md)
- Government money is betting the infrastructure is worth building: NSF is funding $380M into
  self-driving-lab research institutes plus a dedicated $20M "Speed Lab" project explicitly
  aimed at remote-controllable instrumentation. This is real market-validation signal — and also
  a competitor/funding-source signal, since academia is racing to build the substrate itself.
  [W2-agent-customer](W2-agent-customer.md)

**What this means for the plan:** the customer this thesis needs — someone who would rather
call an API than build a lab — has not been observed once. The professor-meeting question
"if you had 100x throughput, what would you do differently" is now the single highest-leverage
open item in the whole project, because desk research has exhausted what it can say about K1.

---

## 3. K2 — Is protocol translation the real unlock?

**Verdict: real progress, not solved, and translation may not be the actual bottleneck.**

- No committee protocol-format standard (Autoprotocol, LabOP/PAML, AnIML) has real bench
  adoption — all dormant or thin. The two standards with genuine traction are Opentrons'
  Python API (cheap hardware, open SDK) and Allotrope/ASM (commercial momentum via Benchling,
  TetraScience). [W3-protocol-translation](W3-protocol-translation.md)
- Two 2026 papers (BenchBench-Protocol, a Dual-Agent Framework) confirm LLM protocol
  translation works but is unreliable, with a specific, documented failure mode:
  **plausible-but-wrong output** — omitted steps, wrong parameters. This directly supports
  needing a verification layer on top of translation, not trusting single-shot LLM output.
  [W3-protocol-translation](W3-protocol-translation.md)
- The tacit-knowledge fraction — how much of a real protocol lives only in a postdoc's hands —
  has **no measured answer anywhere in the literature.** This is not a desk-research gap, it's
  a genuine unknown that only a working scientist can answer. It is already the plan's own
  professor-meeting question #4, and this research pass didn't find a way around asking it
  directly. [W3-protocol-translation](W3-protocol-translation.md)
- The reverse direction — a portable, machine-readable, agent-facing execution trace of what
  *actually happened*, including deviations — is more open than translation itself. Nobody
  sells this. Commercial LES (lab execution system) tools solve compliance for regulated
  manufacturing, not portable execution traces. The closest active infrastructure is 2026
  AI-*software*-agent observability tooling (the Linux Foundation's TRACE spec, OpenTelemetry
  GenAI conventions) — worth borrowing schema conventions from, but it doesn't reach physical
  instruments yet. [W3-W6-addendum-execution-traces](W3-W6-addendum-execution-traces.md)

**What this means for the plan:** translation is the good case — genuinely better than 2019,
genuinely not solved, so there's room to build something real. But the execution-trace/
reproducibility gap (§5 below) is *more* open than translation, and nobody is contesting it.
That may be the sharper wedge than protocol translation itself.

---

## 4. K3 — Does a viable domain exist?

**Verdict: electrochemistry survives scrutiny, with a corrected read on who'd actually buy it.**

- W5 confirmed Opentrons OT-2/Flex ($10–31k) as the only liquid handler with a genuinely open
  API; Tecan/Hamilton/Chemspeed are enterprise-grade, quote-only, 5–50x pricier. Gamry ships a
  first-party Python automation API (ToolkitPy) — the best-documented automation path found for
  electrochemistry specifically. Core-facility HPLC/MS rental is real and published ($4–265/hr),
  strong evidence for a rent-not-buy v0. [W4-W5-domain-hardware](W4-W5-domain-hardware.md)
- The original W4 pass found no *direct* non-agent buyer for electrochemistry data, which read
  as a weakness relative to HPLC/MS (which already has real external paying customers via core
  facilities). **The addendum corrects this:** Novonix/Avrion Labs, EL-CELL, and NEI Corporation
  all sell contract electrochemical/battery testing to Tier 1 OEMs and academic labs today. The
  gap isn't demand — it's that all of them are enterprise-sales/quote-mediated, no self-serve
  API. That's exactly the same pattern as K1 (§2), replayed one level down at the domain level:
  real demand, no one selling it as an API. [W4-addendum-electrochem-buyers-orbital](W4-addendum-electrochem-buyers-orbital.md)
- Orbital Materials should be **dropped** from the ECL/Strateos/Chemify comparison set. It
  rebranded to Orbital Industries (May 2026, $50M Series B) and is an AI-model-first company
  (its LINUS/Orb foundation model) using a small wet lab only to validate AI-screened
  candidates — not a cloud-lab business. Miscategorizing it would corrupt the graveyard/living
  comparison table. [W4-addendum-electrochem-buyers-orbital](W4-addendum-electrochem-buyers-orbital.md)

**What this means for the plan:** the domain-selection logic in RESEARCH-PLAN.md still holds —
electrochemistry scores well and now has confirmed real buyers — but the correct positioning
is "sell what Novonix/EL-CELL/NEI sell, as a self-serve API," not "invent a new buyer."

---

## 5. K4 — What actually killed the corpses?

**Verdict: demand, not technology, and not capital as a root cause.**

- Strateos gives the cleanest signal: a 2023 press release announcing a pivot from centralized
  shared cloud-lab to on-site deployments explicitly "to focus on customer demand" — a
  first-party admission the shared-queue model didn't have enough buyers.
  [W1-graveyard](W1-graveyard.md)
- Ginkgo consolidated Foundry facilities to cut cost — an admission of excess owned capacity
  versus demand. Zymergen's automation worked; capital ran out *because* revenue never showed
  up, not independently of demand. [W1-graveyard](W1-graveyard.md)
- ECL and Arctoris are the counter-evidence: both still run the original owned-cloud-lab model
  years later, unpivoted (if small/strained). So "zero demand" is too strong — the better read
  is **real but thin demand, insufficient for capital-heavy scale, survivable lean.**
  [W1-graveyard](W1-graveyard.md)
- Technology was not cited as a cause of death anywhere in the sample. RoboRXN's strong
  performance (83% single-step success) while it operated independently reinforces this — the
  automation side worked for years; nobody was blocked by robots not functioning. (RoboRXN's
  hosted platform and APIs are shutting down 2026-10-28 per pass 2 — a demand/business-model
  ending, not a technology failure; see §2 above.)
  [W2-addendum-roboRXN-and-firms](W2-addendum-roboRXN-and-firms.md)

**What this means for the plan:** this is the worst-case answer for the "own the atoms"
position specifically. If demand — not capital or technology — killed the last generation,
then owning a lab doesn't fix the thing that actually killed the last owned labs. The bet has
to be that the *customer* has changed (agents), not that this generation will execute better.

---

## 6. The reproducibility gap (W6 + addendum) — real, but narrower than pass 1 claimed

> **Rewritten after pass 2 — the premise below ("nobody sells reproducibility") is false as
> originally stated.** See [PASS-2-STATUS.md §2.2](PASS-2-STATUS.md).
> [topics/trust-accreditation-market.md](topics/trust-accreditation-market.md) found that
> proficiency testing / external quality assessment (PT/EQA) already does close to what this
> section proposes, at real commercial scale: identical samples sent to independent labs,
> agreement scored by z-scores/zeta-scores/Youden plots against a robust consensus value, sold
> as a subscription, often regulator-mandated. **RIQAS has 85,000+ participating labs; Bio-Rad
> EQAS 30,000+.** This was missed because W6 only searched academic replication (RP:CB) and
> within-lab traceability (Riffyn) — PT/EQA, accreditation, and certified reference materials
> (CRMs) were never in scope. The narrower claim survives: nobody sells **real-time, per-run,
> machine-readable** trust attestation over an API — PT/EQA is quarterly, per-lab not per-run,
> and human-mediated, with weeks of latency. That smaller gap is still real and still the
> thesis's most defensible differentiator; it's just not "nobody sells reproducibility" as
> flatly as originally written. Also: no evidence was found that any cloud lab has ever held
> ISO/IEC 17025 accreditation — flagged as not fully closed, the highest-value single follow-up
> from pass 2.

- The closest precedent for "selling reproducibility" **in academic research specifically** is
  the Reproducibility Project: Cancer Biology (COS + Science Exchange + eLife) — grant-funded,
  ~$52–75k/paper, only 46% of effects replicated. This has only ever been funded as one-off
  academic grants, never packaged as a standing commercial/API product.
  [W6-reproducibility](W6-reproducibility.md) Note: Science Exchange, the CRO used for execution
  here, is under-described in that file as pure replication-execution capacity — it is actually
  a surviving commercial marketplace with $1B+ cumulative GMV; see
  [topics/buyer-side-and-cros.md](topics/buyer-side-and-cros.md).
- Riffyn — the closest commercial candidate for within-lab traceability — was **acquired by
  Siemens in 2022** and folded into their single-tenant Opcenter MES suite. The acquisition
  itself is evidence against Riffyn becoming a cross-lab trust product; its owner moved it the
  opposite direction. [W3-W6-addendum-execution-traces](W3-W6-addendum-execution-traces.md)
- DARPA's Replication Markets is scoped to social/behavioral science **by explicit program
  charter**, not by a discovered technical limit — no physical-science follow-on exists.
  [W3-W6-addendum-execution-traces](W3-W6-addendum-execution-traces.md)
- **GLP requires a named human Study Director** — in direct tension with "no human in the loop"
  for submission-grade pharma data. No FDA guidance mentions self-driving labs at all. This is a
  hard constraint on the regulated-market version of this pitch.
  [PASS-2-STATUS.md §2.2](PASS-2-STATUS.md)

**What this means for the plan:** this remains the most defensible, least-contested part of
the whole thesis, narrowed to its true shape: not "nobody sells trust," but "nobody sells
*synchronous, per-invocation, machine-readable* trust." An entire commercial PT/EQA industry
(~$1.4–1.5B/yr) already proves institutions will pay for cross-lab agreement evidence — it's a
market to position against, not a market that doesn't exist. It is also the part of the plan
requiring the least new invention — closest to "declare it, version it, monitor it" work the
founder already knows how to do.

---

## 7. Safety, regulation, and Israel-specific friction (W7 + addendum)

- IBBIS/Commec (open-source, pre-execution order screening against >50 countries' requirements)
  is the closest reusable template for gating an API that makes matter — the DNA-synthesis
  industry has partially solved "anonymous API caller wants dangerous matter."
  [W7-safety-dualuse](W7-safety-dualuse.md)
- Neither ECL nor Strateos publishes how they actually vet customers — this remains unanswered
  and is not resolvable by more web research. [W7-safety-dualuse](W7-safety-dualuse.md)
- Liability doctrine for remote, non-institutional physical experiment execution doesn't appear
  to exist yet in citable form anywhere. [W7-safety-dualuse](W7-safety-dualuse.md)
- **Correction from the addendum:** DECA governs *military*-end-use exports; civilian dual-use
  chemicals (the Australia-Group-aligned list) are actually administered by the Ministry of
  Economy's Export Control Agency (MOE-ECA), not DECA. Both regimes are **export-side only** —
  no source found imposes import/acquisition-side licensing on domestically buying precursor
  chemicals for R&D. The real open question is narrower than originally framed: does MOE-ECA's
  list also gate *acquisition*, not just export — still unresolved.
  [W7-addendum-israel-export-import](W7-addendum-israel-export-import.md)
- A new dual-use export control bill is in progress in Israel (public comment closed April
  2026, not yet in effect) — worth rechecking before launch.
  [W7-addendum-israel-export-import](W7-addendum-israel-export-import.md)
- Import mechanics: ATA Carnet gives duty-free *temporary* import for equipment (must be
  re-exported within a year, doesn't cover consumable reagents); a "green route" duty
  exemption exists for non-commercial imports, but eligibility for a for-profit lab is
  unconfirmed. [W7-addendum-israel-export-import](W7-addendum-israel-export-import.md)

---

## 8. Weizmann / academic access (W8 + addendum)

- Weizmann has a documented outside-user path (20% external-handling surcharge) but actual
  rate cards were **unreachable via three independent routes** (direct fetch, web.archive.org,
  third-party citation search) — confirmed to need a direct phone/email, not more desk
  research. [W8-academic-access](W8-academic-access.md), [W8-addendum](W8-addendum-weizmann-hebrew-search.md)
- Yeda's documented IP trigger is researcher invention disclosure, not paid facility use or
  donated software — tentatively supports the "free scheduler, no IP claim" pitch, though not
  a guarantee. [W8-academic-access](W8-academic-access.md)
- **No Israeli self-driving-lab academic group or startup was found, in English or Hebrew
  search.** This looks like a genuinely empty space in Israel (all SDL prior art is CMU/
  Berkeley/Glasgow/Toronto), not a search-language artifact — the Hebrew-language addendum
  pass corroborates the English-only finding rather than overturning it.
  [W8-addendum-weizmann-hebrew-search](W8-addendum-weizmann-hebrew-search.md)

---

## 9. One correction to CONCEPT.md itself

- The citation `arxiv.org/abs/2608.16753`, used in CONCEPT.md §1 as unverified support for "AI
  is superhuman at math," is actually Terence Tao's ICM 2026 essay "Mathematics in the age of
  AI" — an explicitly conditional, forward-looking essay, not an empirical claim that AI is
  currently superhuman at math. It doesn't support the sentence as written. Either swap in a
  benchmark citation or reframe the sentence to what the source actually shows.
  [citation-check-2608.16753](citation-check-2608.16753.md)

---

## 10. Status of the open decisions (D1–D7)

| # | Decision | Where this research pass leaves it |
|---|---|---|
| D1 | Lab as moat (B) or complement (A)? | Leans slightly toward **A**: the sharpest, least-contested asset found across all 14 files is the execution trace / reproducibility layer (§6), which is software, not atoms. But this is not resolved — still needs the professor conversation and a stage-3 pilot. |
| D2 | Company or long research project? | Unchanged — no new evidence either way. Still gated behind K1, which is now sharper but not answered: "has anyone ever chosen to rent" remains unobserved either way. |
| D3 | Domain selection criterion | Electrochemistry survived scrutiny with corrected buyer evidence (§4) — but W8 found no Israeli SDL activity at all, so "reachable at Weizmann" (if the professor is real) may still dominate this on the ground. |
| D4 | Study three sciences vs. recruit a scientist | Untouched by this research pass — deferred behind D2 as planned. |
| D5 | API unit of work: primitives vs. intents | Untouched — deferred behind domain selection as planned. |
| D6 | Latency SLA / utilization appetite | Untouched — deferred behind domain selection as planned. |
| D7 | Data ownership | Untouched, but now sharper: since no self-serve API precedent exists anywhere (§2), there's no market convention to copy — this will need to be decided from principle, not benchmarked against a comparable. |

---

## 11. The burning follow-up questions

Ranked by how much they could change the plan, and marked by whether they're answerable by
more desk research or require a live conversation.

1. **[professor meeting, not desk research] If a real scientist had 100x the experimental
   throughput, what would they actually do differently?** This is the plan's own kill question
   #6, and it is now the single highest-leverage open item in the whole project — K1's desk
   research is exhausted (§2), and only a real conversation can move it further.
2. **[professor meeting] What fraction of a real protocol is tacit — never written down?** No
   literature answer exists (§3). This is K2's crux and cannot be resolved by more search.
3. **[direct outreach to Weizmann] What do the actual core-facility rate cards and scheduling
   policy look like?** Confirmed unreachable by three independent web routes (§8). This gates
   D3 and the entire stage-2 costing exercise in RESEARCH-PLAN.md §5.
4. **[direct outreach to ECL/Strateos, or a former employee] How do existing cloud labs
   actually vet customers?** No public source describes this anywhere (§7) — needed before W7's
   gating design can move from "here's a template" (IBBIS/Commec) to an actual policy.
5. **[legal consult, Israel-qualified] What is the actual liability allocation for a
   non-institutional lab executing remote physical experiments?** No citable doctrine exists
   (§7). The "caller owns the conclusion, lab owns the measurement" split in CONCEPT.md §6 is
   not confirmed to hold up as a liability shield.
6. **[legal/regulatory consult, MOE-ECA specifically] Does Israel's civilian dual-use export
   control list also gate domestic *acquisition* of precursor chemicals, not just export?** The
   addendum narrowed this question but didn't close it (§7) — it's the one open regulatory item
   most likely to gate whether a small lab can even acquire certain reagents at all.
7. **[RETIRED, 2026-09 — answered by pass 2] Has any company, ever, chosen to rent physical
   experiment capacity over an API instead of building it in-house?** Yes, constantly, at
   ~$93B/yr — the CRO industry (outsourcing physical experiments) is a proven market, and
   marketplaces for it are proven too (Scientist.com $1B+ GMV, Science Exchange). This question
   was mis-specified, not unanswered — see
   [PASS-2-STATUS.md §2.4](PASS-2-STATUS.md). The question that replaces it, now the standing
   open item: **why has nobody built self-serve, *programmatic* execution on top of that proven
   outsourcing demand** — both marketplaces above spent 15–19 years drifting *toward* human
   mediation instead. See [PASS-2-STATUS.md §2.7](PASS-2-STATUS.md) for the full reframing.
