# IQ Capital "Path C" — Full Deep-Dive

Extends [research/GLOBAL-PARTNERS.md](GLOBAL-PARTNERS.md) §5 and
[research/W7-addendum2-moe-eca-and-2026-update.md](W7-addendum2-moe-eca-and-2026-update.md) §2a,
which both flagged IQ Capital's published "Path C" thesis as the most directly relevant external
document found in this entire research pass. This is a full read of the primary source, not the
excerpt already cited. Source: [IQ Capital — "Self-driving labs = infrastructure, not just
intelligence"](https://www.iqcapital.vc/insights/self-driving-labs-infrastructure-not-just-intelligence).
Compiled 2026-09-07.

---

## 1. The three paths, in the article's own words

**Path A — Coordinated Standardisation (bottom-up).** Many smaller players solving discrete
stack pieces, connected through shared standards/interfaces — "the internet standards model:
slow, committee-driven, but eventually robust." Enabled by academic consortia, NIST specs,
instrument-maker APIs. Explicit limitation: "without a forcing function, the commons problem
means it is unlikely to deliver L4 or L5 at scale."

**Path B — Vertically integrated, closed-source.** Single, large-funded players building
complete physical lab infrastructure co-designed with AI, running their own experiments rather
than selling lab services — "demand is internally led." Moat is proprietary infrastructure; the
product is the discoveries themselves. Open challenge: "whether the discovery engine actually
delivers" enough ROI.

**Path C — Open, multi-tenant platforms.** "Synthesis, measurement, and characterisation offered
not as machines to be booked but as services to be called" — dynamically priced like cloud
compute, with protocol version control, multi-site orchestration, SLA-governed resource
allocation. Economics explicitly compared to AWS: "high fixed costs, low marginal costs,
improving margins as utilisation rises." This is, near verbatim, this project's own framing in
CONCEPT.md §7.

---

## 2. What the article says is missing for Path C

The article states plainly: **"There is no true Path C player today, and the honest question is
whether there is enough external demand to justify one."**

It locates the blocker at **demand, not technology** — matching this project's own K1/K4 findings
across [SYNTHESIS.md](SYNTHESIS.md). Its market-size caution is worth quoting directly, since it
cuts against the size-of-opportunity framing in this project's brainstorm: "Not every company is
running science experiments. The addressable market for experiment-as-a-service is narrower and
lumpier than the market for compute-as-a-service was."

Its proposed route to Path C is **B-to-C**, not a new entrant building C directly: "The most
likely route may be B to C. Companies like Periodic and Lila build closed infrastructure to serve
their own internal demand, prove the economics, then gradually open the platform to external
users as utilisation and capability mature." This is the sequencing challenge already flagged in
[W7-addendum2](W7-addendum2-moe-eca-and-2026-update.md) §2a — IQ Capital expects Path C to arrive
from the incumbents, not from a new entrant building it first.

---

## 3. Company assignments by path

**Path B (named explicitly):** Periodic Labs, Lila Sciences, and "possibly others" including a
hypothetical "Project Prometheus."

**Path A contributors (named):** Opentrons, Chemspeed, Tecan, Flow Robotics, North Robotics
(hardware/liquid-handling); Atinary (Bayesian optimization); Biosero, Labric (orchestration);
Synthace, Benchling, TetraScience, Elemental Machines (data layer); UniteLabs, Scispot (lab OS).

**L2–L3 mixed Path A/B hybrid (named):** Emerald Cloud Lab, Strateos, Arctoris, Culture
Biosciences, Intrepid Labs, Molecule One, Automata, Medra AI, Zeon Systems, Recursion, Edison
Scientific, **Chemify**.

**No company is named as a Path C candidate — the article's position is that none exist yet.**
This is independent, direct confirmation of this project's own repeated finding across W1, W2,
and every addendum: nobody, anywhere, currently sells self-serve, multi-tenant physical
experiment execution.

---

## 4. Timeline / urgency

The article frames the space as **near-term investable at the deployment level** ("Self-driving
labs are having a moment. Nature named them one of 2025's technologies to watch"), but is careful
to separate current activity (L1–L3, Path A/B, already funded and deploying — Periodic's $300M
seed, Lila's $235M round) from the breakthrough case (L4/L5, full standardization, which is where
Path C would live). The infrastructure/standardization problem is framed as the blocking factor
for *scale*, not as a reason the underlying concept is unproven.

**No statement anywhere frames this as a 2028+ bet** — the article's tone treats the opportunity
as live now, with the caveat that the differentiating moat is specifically at the infrastructure
layer (L4/L5), not at the application layer most current entrants occupy.

---

## 5. Investment-stage interest

The article closes with a direct, general solicitation: **"If you are building in this space, we
would love to hear from you."** There is **no explicit carve-out for pre-seed/seed** distinct from
their existing large-check portfolio (Periodic's $300M seed, Lila's $235M round) — the piece
treats the whole SDL ecosystem as investable without signaling check size or stage preference.
This means the earlier read in GLOBAL-PARTNERS.md ("best-aligned seed investor found") is **not
fully confirmed** — IQ Capital has shown willingness to write very large checks into Path B, but
has not stated an appetite for a pre-seed Path C bet specifically. Worth treating the open
solicitation as a real door, not a confirmed pre-seed thesis match.

---

## 6. Net read

This full read strengthens, rather than changes, the earlier finding: IQ Capital has
independently and publicly reasoned to the same three-path map and the same "nobody sells Path C
yet" conclusion this project's own research arrived at from a completely different angle (company
graveyard analysis, buyer interviews-by-proxy, partner mapping). Three things worth carrying
forward:

1. **The market-size caution is a real counter-argument, not just IQ Capital being conservative**
   — "narrower and lumpier than compute" is a specific, falsifiable claim worth testing directly
   against [MARKET-SIZING.md](MARKET-SIZING.md)'s numbers before assuming the AWS analogy holds
   at scale.
2. **IQ Capital expects Path C to arrive via B-to-C conversion from incumbents**, not a new
   entrant building it first — a direct, named challenge to this project's sequencing that should
   be raised explicitly with the professor, since it implies speed-to-a-real-pilot (e.g. via
   INIES) matters more than waiting to out-build Periodic/Lila at their own game.
3. **The stated investment door is real but general**, not a confirmed pre-seed appetite — treat
   outreach to IQ Capital as a cold-but-warm intro opportunity, not a validated funding source.

---

## Sources

- [IQ Capital — "Self-driving labs = infrastructure, not just intelligence"](https://www.iqcapital.vc/insights/self-driving-labs-infrastructure-not-just-intelligence) (primary source, read in full)
