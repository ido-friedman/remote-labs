# Product Ideas, Ranked

Ties the product-idea brainstorm to the four-layer architecture in
[FIELD-PRIMER.md](FIELD-PRIMER.md) §3 (physical → driver/API → orchestration → decision, plus
the standards/tooling layer that sits alongside all four), scored against
[MARKET-SIZING.md](MARKET-SIZING.md), [ISRAEL-PARTNERS.md](ISRAEL-PARTNERS.md), and
[GLOBAL-PARTNERS.md](GLOBAL-PARTNERS.md). Compiled 2026-09-07.

---

## 1. The layer map

| Layer (per FIELD-PRIMER §3) | What it is | Who already owns it |
|---|---|---|
| **Physical** | The instrument itself | Vendors (Opentrons, Gamry, Tecan), and every lab that bought one |
| **Driver / API** | Software that talks to one instrument | Vendor-provided (Opentrons Python API, Gamry ToolkitPy) or reverse-engineered |
| **Orchestration** | Scheduling, queueing, multi-tenant access across instruments/labs | **Nobody, externally** — every player who has this built it for themselves only |
| **Decision** | The loop that picks the next experiment (active learning, Bayesian optimization) | Academic (A-Lab, Coscientist) and vertically-integrated players (Lila, Periodic Labs) |
| **Standards/tooling** (cross-cutting) | Data format, execution trace, compliance/screening | Thin and fragmented — Allotrope/ASM has traction, execution traces don't exist anywhere |

The single sentence that explains most of this document: **every layer below Decision has at
least one company owning it privately for itself; almost nothing is sold as a product that
crosses organizational boundaries.** That gap — not the physical layer — is where the research
consistently points.

---

## 2. Ideas, scored

Each idea is scored 1–3 (low/med/high) on: **Market** (is there a real, already-spending buyer),
**Partner path** (does a concrete, already-identified partner or channel exist), **Novelty**
(does research confirm nobody sells this today), **Capex** (lower is better — inverted so higher
score = cheaper to start).

### A. Self-serve execution API, single instrument class (electrochemistry)
**Layer:** Driver/API + Orchestration, single instrument class.
- **Market: 3.** Novonix/Avrion, EL-CELL, NEI Corporation already sell contract electrochemical
  testing — real, paying, non-hypothetical buyers ([W4-addendum](W4-addendum-electrochem-buyers-orbital.md)). CRO/discovery-services market alone is $29.7B ([MARKET-SIZING](MARKET-SIZING.md) §3).
- **Partner path: 3.** Two concrete paths just confirmed: **INIES** (Bar-Ilan+Technion, live
  external-company access, 6+ companies already inside, domain-matched) ([ISRAEL-PARTNERS](ISRAEL-PARTNERS.md) §1), and **Gamry's existing technical partnership with Novonix/Avrion** — a
  two-hop introduction path into a company already confirmed as a real buyer ([GLOBAL-PARTNERS](GLOBAL-PARTNERS.md) §1).
- **Novelty: 3.** No self-serve API found anywhere in this category, in Israel or globally —
  every existing seller is quote/sales-mediated.
- **Capex: 2.** Gamry ToolkitPy is the best-documented automation path found; still real bench
  capex to stand up even a minimal rig ([W4-W5](W4-W5-domain-hardware.md)).
- **Total: 11/12 — strongest idea on the list**, and the only one where market, partner, and
  novelty all independently landed at the top score this session.

### B. Execution-trace / provenance layer (instrument-agnostic middleware)
**Layer:** Standards/tooling, cross-cutting.
- **Market: 2.** No dedicated buyer confirmed yet, but the reproducibility crisis and every
  regulated-industry LES buyer are adjacent proxies ([W6](W6-reproducibility.md)); TetraScience's
  and Benchling's partner ecosystems show there's commercial infrastructure this could plug into
  ([GLOBAL-PARTNERS](GLOBAL-PARTNERS.md) §4).
- **Partner path: 2.** TetraScience's Tetra Partner Network and Benchling's Partner Program are
  concrete, named channels — but neither is a *customer*, just distribution ([GLOBAL-PARTNERS](GLOBAL-PARTNERS.md) §4).
- **Novelty: 3.** Confirmed nobody sells this — Riffyn was the closest candidate and got
  acquired by Siemens into a closed single-tenant product instead ([W3-W6-addendum](W3-W6-addendum-execution-traces.md)).
- **Capex: 3.** Pure software — lowest capex idea on the list, could start against borrowed
  hardware or even another lab's existing automation.
- **Total: 10/12.** Second-strongest, and the best fit for "software is the asset" (D1, Version
  A) if the professor meeting tilts that direction.

### C. Orchestration/aggregator API over existing CRO and make-on-demand inventory
**Layer:** Orchestration, cross-vendor.
- **Market: 2.** Real inventory exists behind Enamine, Mcule, Novonix etc. — but no confirmed
  buyer specifically wants an aggregator; this is closer to Version A pure-orchestration than a
  validated demand signal.
- **Partner path: 2.** Opentrons' OEM Partnership program is explicitly built for software
  companies to build on top of it ([GLOBAL-PARTNERS](GLOBAL-PARTNERS.md) §2) — a real on-ramp,
  though for liquid handling, not the chemistry-ordering side this idea targets.
- **Novelty: 3.** Confirmed no CRO anywhere runs a white-label/API partner program — genuinely
  open ([GLOBAL-PARTNERS](GLOBAL-PARTNERS.md) §3, §6).
- **Capex: 3.** No atoms owned at all — cheapest possible starting position.
- **Total: 10/12.** Ties with B on paper, but weaker on confirmed demand — closer to "plausible"
  than "validated."

### D. Instrument calibration/drift observability SaaS
**Layer:** Standards/tooling, cross-cutting (sells into the physical layer without owning it).
- **Market: 2.** Every lab with automation is a plausible buyer (core facilities, CROs, ECL/
  Strateos-style shops) — large addressable count, but no direct evidence anyone would pay for
  it as a standalone product; it's currently bundled into LES/LIMS tools, not sold separately.
- **Partner path: 1.** No specific channel or introduction path surfaced in either partner
  research pass.
- **Novelty: 2.** Directionally novel (nobody sells "config drift for instruments" as a
  standalone SKU) but adjacent commercial LES/compliance tooling already exists and could easily
  bundle this in as a feature, not a wedge.
- **Capex: 3.** Pure software, cheapest to prototype.
- **Total: 8/12.** Best match to the founder's actual background (SRE/config-drift is literally
  the stated expertise), but the weakest validated partner/customer path of the four.

---

## 3. Ranking

1. **A — Self-serve electrochemistry execution API.** The only idea where market, partner path,
   and novelty all scored top marks independently, and it has two live, named next steps: talk
   to INIES, and pursue the Gamry→Novonix/Avrion introduction. This is also the only idea with a
   concrete non-Weizmann pilot-customer path already identified — INIES's 6+ resident companies
   are a warmer, faster route to a first design partner than waiting on the Weizmann meeting
   alone, since INIES already runs the "outside company can be a customer" model this thesis
   needs and nobody else researched, anywhere, has been found doing.
2. **B — Execution-trace/provenance layer.** Best long-run differentiator (§6 of SYNTHESIS.md
   already called this out independently), lowest capex, and now has two named distribution
   channels (TetraScience, Benchling) it didn't have before this session. Weaker near-term
   revenue story than A — sells trust, not a measurement, so it needs either A's data flowing
   through it or an unrelated first customer.
3. **C — CRO/make-on-demand aggregator.** Cheapest to start, genuinely open gap, but the softest
   demand signal of the top three — nobody has confirmed wanting this specifically, only that
   the supply-side gap (no CRO API) is real.
4. **D — Drift observability SaaS.** Best founder-fit, worst validated path — deprioritize until
   A or B produces a real customer relationship to sell this into, since it's currently a feature
   idea more than a company.

**Read against D1 (moat vs. complement):** A leans toward B, "physical capacity as the scarce
thing" (own the atoms, electrochemistry specifically) — B and C both lean toward A, "software is
the asset." That the top-ranked idea and the second-ranked idea sit on opposite sides of D1 is
itself informative: it suggests the ranking should not be read as "pick one," but as "A is the
fastest real pilot; B is the eventual differentiator layered on top of whatever A's execution
generates." That sequencing — start on atoms via a warm, already-open door like INIES, generate
the first execution traces from real runs, then productize the trace layer once there's real data
flowing through it — resolves D1 by *doing*, in the exact way RESEARCH-PLAN.md §5 stage 3
recommends, rather than by picking in the abstract.

**One flag against all of this:** IQ Capital has already published almost this exact thesis
(their own "Path C" framing, AWS analogy included) while actively backing Periodic Labs and Lila
([GLOBAL-PARTNERS](GLOBAL-PARTNERS.md) §3, [W7-addendum2](W7-addendum2-moe-eca-and-2026-update.md)). That cuts two ways: it's the best-aligned potential seed investor found in this entire
research pass, or it's evidence the "neglected" framing in this conversation's opening premise is
less true than it feels — sophisticated capital is already circling this exact idea. Worth
raising directly with the professor and treating as a live competitive signal, not background
noise.
