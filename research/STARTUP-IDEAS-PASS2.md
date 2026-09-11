# Startup Ideas, Pass 2 — Software Gaps Mined From the Research

Compiled 2026-09-11, on request, after Pass 2 of the remote-labs research completed (see
[PASS-2-STATUS.md](PASS-2-STATUS.md)). Scope: **software** ideas specifically — no lab ownership,
no hardware capex required to start — mined from what the research explicitly found unsold,
uncommoditized, or structurally avoided by well-resourced incumbents. This is a brainstorm, not a
plan; nothing here has been scored the way [PRODUCT-IDEAS-RANKED.md](PRODUCT-IDEAS-RANKED.md)
scored its four ideas, though the ranking in §3 borrows that file's method.

Every idea below traces to a specific file/section already in this repo. Where I extrapolate
beyond what a research file states directly, it's marked **[extrapolation]** — distinct from
researched fact.

---

## 1. Trust & verification infrastructure

### 1.1 Protocol pre-flight verifier — "DRC for wet-lab protocols"

**Pitch:** a machine-checkable linter that takes an LLM-generated or human-written lab protocol
and a target instrument's real capabilities/constraints, and flags ambiguity, missing steps,
infeasible parameters, and safety violations *before* anything is executed — the same role
design-rule checking (DRC) plays between a chip design and a fab.

**Evidence:** [topics/rent-vs-build-precedents.md](topics/rent-vs-build-precedents.md) §1 and §7
name this explicitly as the missing precondition: MOSIS's entire 45-year broker model was possible
*only* because Mead-Conway design rules let a fab machine-check a stranger's design without
trusting the stranger first. §7's own words: **"nobody has yet built the DRC-equivalent for a
wet-lab protocol"** — called "the sharpest single idea" found across the whole precedents file.
The gap it would close is independently confirmed from the language side:
[SYNTHESIS.md §3](SYNTHESIS.md) (citing W3-protocol-translation.md) found LLM protocol translation
fails in a specific, documented way — "plausible-but-wrong" output, omitted steps, wrong
parameters — and [does-volume-help.md §3](topics/does-volume-help.md) independently corroborates
this from an entirely different angle: the Sakana "AI Scientist" independent audit found a 42%
experiment failure rate from coding/logic errors, not novelty problems.

**Buyer:** any lab-automation vendor, SDL operator, or orchestration company that currently ships
protocols straight to hardware with no verification layer — i.e., every vendor surveyed in
[players/orchestration-vendors.md](players/orchestration-vendors.md) (Biosero, Artificial,
Synthace, Cellario) and every academic SDL. Sellable as middleware that plugs into someone else's
stack, not a competing orchestrator.

**Why the gap persists (structural, not just neglect):** precondition #1 in
rent-vs-build-precedents.md §8 ("request is fully specified and machine-checkable before it
crosses the interface") is unmet industry-wide because no neutral, pre-existing standard-setter
did for wet-lab protocols what Mead-Conway did for chip layout (precondition #5, also unmet) — the
closest attempts (Autoprotocol, LabOP/PAML) are dormant, per W3-protocol-translation.md. Building
the verifier *is* building that missing standard, which is exactly why nobody has done it: it's
infrastructure work with no immediate revenue, the kind that historically got built by a
DARPA-funded university lab (MOSIS itself), not a startup.

**Risk:** the verifier needs a formal capability model per instrument class to check against —
that's real, possibly years-long domain work, and it only pays off once enough of the space is
covered to be useful for a realistic protocol. Early versions would necessarily be narrow
(one instrument class, one assay family), and a narrow verifier is a much smaller product than the
pitch. Also: Chemify's XDL (2.0, GitLab-hosted, AGPLv3) is the closest existing attempt at a
machine-checkable protocol format and has **zero confirmed adoption outside Cronin's own group**
([PASS-2-STATUS.md §2.5](PASS-2-STATUS.md)) — a direct, cautionary precedent for "build the
standard and hope people adopt it."

---

### 1.2 Real-time machine-readable trust attestation API

**Pitch:** compress what proficiency testing / external quality assessment (PT/EQA) already does
— send identical samples to independent labs, score agreement with z-scores/zeta-scores/Youden
plots against a robust consensus value — down from a quarterly, human-mediated, per-lab cadence to
a synchronous, per-run, machine-readable artifact attached to a single API response. Sell it as
neutral infrastructure any automated lab can bolt on, not just this project's own backend.

**Evidence:** [topics/trust-accreditation-market.md](topics/trust-accreditation-market.md) is the
whole case for this. §7's verdict, stated plainly: "an entire industry sells trust, slowly and by
the lab, and nobody has compressed it to the speed of an API call — that compression, not the
underlying statistical idea, is the product." §1.4 sizes the adjacent PT/EQA industry at
**~USD 1.4–1.5B/yr**; RIQAS alone enrolls 85,000+ labs. §8's six-gap table (cadence, granularity,
latency, human-mediation, coverage, output form) is close to a spec for what the API-native version
would need to do differently. §11 point 5 calls this "the strongest concrete product idea to fall
out of this research pass" — direct language, not my inference.

**Buyer:** any operator of automated/robotic lab capacity who needs to sell trust to a skeptical
downstream customer — pharma QA departments, regulators, or (per CONCEPT.md's own framing) an AI
agent that can't smell a miscalibrated pipette. Also, per §11 point 3 of that file, **this
project would likely be a customer of the underlying PT/EQA and CRM industry itself**, not just a
disruptor — buying reference materials and scheme enrollment to build the attestation on top of.

**Why the gap persists:** §1.3, §2.2, and §4.2 of the same file independently find the *entire*
adjacent industry (PT providers, ISO 17025 accreditors, CRM vendors) prices by quote, not by
publishing a rate card — "the entire trusted-measurement industry sells custom, negotiated,
relationship-based contracts... the opposite of the API-with-published-pricing model." That's the
same structural pattern PASS-2-STATUS.md §2.7 found on the execution side, one layer up: an
industry that could productize this has every incentive to and hasn't, likely because its own
business model (human-mediated, quarterly, subscription) can't produce a per-run version without
rebuilding itself from scratch.

**Risk:** no cloud lab has ever held ISO/IEC 17025 accreditation (§2.4, flagged as not fully
closed — the highest-value unresolved question in that file), and GLP requires a named human Study
Director (§3.2) — meaning the regulated, highest-willingness-to-pay tier (pharma submission-grade
data) is gated behind accreditation work this product doesn't remove, only sits alongside. Also:
"cost of trust per run" has no industry benchmark anywhere (§10) — pricing this correctly from a
standing start is itself unsolved.

---

### 1.3 Compliance-automation SaaS for automated/robotic labs (ISO 17025 + GLP readiness)

**Pitch:** a Vanta/Drata-style compliance-automation product, but for lab accreditation instead of
SOC 2 — continuously assembles the audit trail, equipment calibration records, and
personnel/authorization documentation ISO/IEC 17025 assessors check, purpose-built for automated
and remote-operated labs where this is structurally harder to produce than in a traditional
human-paced lab.

**Evidence:** trust-accreditation-market.md §2.5 [inferred in the source file, not confirmed by a
case study]: ISO 17025's technical-requirements language structurally presumes a named human
"technical manager" and "authorized signatories" — a real, specific friction for an automated lab
trying to get accredited, distinct from a flat prohibition. §3.2 point 2 flags the one genuine
silver lining: **21 CFR Part 11 (audit trails, e-signatures, timestamps, immutable change logs) is
"naturally automation-friendly"** — arguably easier for a fully-logged autonomous system to satisfy
than a legacy paper-adjacent lab retrofitting compliance. That's the product: turn the thing
automation is already good at (logging everything) into the artifact accreditors and regulators
actually want to see.

**Buyer:** any lab-automation vendor or SDL operator trying to reach the "we take quality
seriously" tier (§9's middle row) or full ISO 17025/GLP accreditation, not just this project.

**Why the gap persists:** trust-accreditation-market.md §2.2 found the real cost driver of
accreditation — building the QMS itself — is undocumented anywhere publicly, and accreditation
bodies (A2LA, ISRAC) are explicitly barred from providing implementation consulting. There's a
structural gap between "the standard" and "how do I actually build the system that satisfies it,"
which is exactly the shape of gap SaaS compliance-automation companies have filled in other
industries (SOC 2, HIPAA) — but nobody has done it for lab accreditation specifically, plausibly
because automated/robotic labs seeking accreditation at all are still rare (§2.4: no evidence any
cloud lab has ever been accredited).

**Risk:** small addressable market today, by construction — it's selling into a category
(automated labs seeking formal accreditation) that barely exists yet. This is a bet on the category
growing, not a product for a market that's already there.

---

## 2. Orchestration / integration tooling

### 2.1 SiLA/OPC-UA-LADS-native open orchestration layer

**Pitch:** build the orchestration/scheduling layer on top of the two real open device-protocol
standards (SiLA, OPC UA LADS) instead of a proprietary driver catalog — positioned as the open
alternative to Biosero/Cellario/Momentum the way Linux positioned against proprietary Unix, or
OpenLane positioned against licensed chip-design tooling.

**Evidence:** [players/orchestration-vendors.md](players/orchestration-vendors.md) is the whole
case. §8's bottom line: the orchestration layer is "contested but not commoditized" — four to five
well-funded, multi-year commercial efforts (Biosero, Artificial, Synthace, Cellario/HighRes) plus
Thermo's Momentum, and **none of them publish pricing or a genuine external self-serve API** (§7).
§5–§6: two real open standards exist — SiLA (2008, gRPC-based, 15+ years old) and OPC UA LADS
(Jan 2024) — and one commercial vendor (Artificial) already builds on SiLA at the device layer,
which the file calls "the one concrete point of contact found between an open standard and a
commercial orchestration vendor." §8 point 3 names this directly as the one credible wedge: "ride
the still-early LADS/SiLA standards-adoption curve rather than competing head-on with incumbents'
proprietary driver catalogs."

**Buyer:** labs and SDL builders who don't want to be locked into Biosero/Cellario's proprietary
driver ecosystems, especially any lab trying to be Version-A "software is the asset"
(RESEARCH-PLAN.md D1) rather than owning atoms.

**Why the gap persists:** §7 of orchestration-vendors.md is explicit — adoption of both standards
is thin (LADS is under two years old with no confirmed vendor-adoption list; SiLA is old but this
pass found only one commercial adopter). Building on an early standard is a chicken-and-egg
problem: the standard needs adopters to become worth building on, and vendors won't adopt it until
it has momentum. That's a real, structural reason this is still open, not evidence nobody's
thought of it.

**Risk:** identical to 1.1's risk, one layer up — betting on a standards-adoption curve that
hasn't happened yet, competing against incumbents (BICO/Biosero: $165M acquisition; HighRes:
established since 2004) with real capital and pharma relationships, even though those incumbents'
own segment revenue is shrinking (BICO's Lab Automation segment fell 58% organically in Q2 2025 —
orchestration-vendors.md §1 — which cuts both ways: less competitive pressure, but also evidence
the category isn't obviously growing).

---

### 2.2 Instrument driver marketplace / crowd-verified device-driver registry

**Pitch:** **[extrapolation, building on researched facts]** a registry of verified SiLA/LADS
device drivers — contributed by vendors, integrators, or the community, verified against a
conformance test suite — so any orchestration product (including 2.1, or a competitor) doesn't
need to build bespoke integrations with every instrument vendor from scratch. Modeled on how
package registries (npm, PyPI) or Zapier's app directory lower the integration cost for everyone
building on top.

**Evidence:** the specific pain this solves is named directly in orchestration-vendors.md §8 —
"the single biggest moat every incumbent here currently has" is the proprietary driver
relationship with each hardware vendor. §1–§4 confirm every commercial vendor (Biosero, Cellario,
Artificial) maintains its own bespoke driver set as a moat, not a shared resource.

**Buyer:** orchestration vendors themselves (including new entrants like 2.1), instrument vendors
wanting wider software compatibility without negotiating bilateral integrations with every
orchestration company, and SDL builders.

**Why the gap persists:** this is infrastructure that benefits everyone but that no single
incumbent has an incentive to build, since their proprietary driver catalog is their moat — the
same collective-action problem that made Mead-Conway's *published* (not proprietary) design rules
a university/DARPA project rather than a company (rent-vs-build-precedents.md §1, precondition #5).

**Risk:** classic two-sided marketplace cold-start problem, compounded by the fact that the
parties who'd benefit most from a shared registry (instrument vendors) currently earn from
proprietary integration deals with orchestration vendors, so their incentive to contribute is
weak until the registry already has scale.

---

## 3. Trust/compliance ideas that generalize past lab science

### 3.1 Reusable vendor-qualification "passport" — compliance-credential sharing network

**Pitch:** a shared, reusable vendor-qualification credential — audits, certifications, quality
documentation — that a buyer can trust without re-running a full qualification review from zero
for every new supplier relationship. Modeled on how KYC-sharing utilities work in fintech, or how
SOC 2 trust-center platforms (Vanta, SafeBase) let a software vendor show one audit to many
customers instead of repeating it per deal.

**Evidence:** [topics/buyer-side-and-cros.md §1.1](topics/buyer-side-and-cros.md) documents the
exact mechanism this attacks: every outsourced physical-experiment engagement — pharma or biotech
— goes through four gating steps (CDA → MSA → SOW → qualification review), **each "started from
zero even for a familiar supplier."** The single sharpest demand-side quote found anywhere in
either research pass, from Science Exchange's own blog: *"Sourcing the right lab takes days.
Getting to a started study takes months."* Science Exchange's own fix (a platform + concierge
team) claims only a 6.5x reduction in onboarding time and >50% reduction in contracting-cycle
time — compression, not elimination (§1.1) — because the underlying paperwork (CDA/MSA/SOW/
qualification) still gets redone per relationship, just faster.

**Buyer:** biotech/pharma procurement teams (the buy side) and CROs/suppliers (the sell side) —
this is a two-sided credentialing network, not a single-customer tool. §1.2 independently confirms
the pain is worse for startups specifically: no template paperwork on file, less negotiating
leverage, less CRO-queue priority than a repeat pharma customer.

**Why the gap persists:** §1.4's own read is important and worth stating honestly — "the paperwork
exists for real reasons (IP protection, GLP quality assurance, liability allocation) that an API
does not obviously dissolve." This isn't pure friction to be automated away; some of it is genuine
risk allocation. But the *qualification review* component specifically (auditing a supplier's
quality system) is exactly the kind of thing that, once done once to a recognized standard, should
be reusable — which is precisely the ISO 17025 / ILAC Mutual Recognition Arrangement model already
proven at the lab-accreditation level (trust-accreditation-market.md §2.3): "accreditation from any
signatory body is meant to be internationally recognized." Nobody has built the equivalent
reusable-credential layer at the individual-vendor-relationship level.

**Risk:** this requires two-sided adoption and real legal/liability engineering (a shared
credential is only as trustworthy as its weakest verifier) — a much longer sales cycle and higher
trust bar than a typical SaaS product, closer to a market-infrastructure play. Precedent from
buyer-side-and-cros.md §2.4 is sobering: two well-capitalized attempts at adjacent
marketplace/concierge problems (Scientist.com, Science Exchange) spent 15–19 years and drifted
*toward* more human mediation, not away from it.

---

### 3.2 Procurement copilot for the buyer side (not the supply side)

**Pitch:** rather than trying to make CROs/suppliers self-serve (which two well-resourced
marketplaces spent 15–19 years failing to do — see §5 below), build an AI copilot that sits on the
*buyer's* side: drafts CDAs/MSAs/SOWs from templates, tracks qualification status across many
supplier relationships, and chases the paperwork faster than a biotech's own thin ops team can.

**Evidence:** buyer-side-and-cros.md §1.2 documents a real, paid "cottage industry" of biotech
vendor-procurement consultants (Seuss+ and others) whose whole pitch is that startups "often lack
the internal bandwidth or pattern recognition required to design and run maximally effective
RFPs" — direct evidence buyers will pay to move faster through this chain even without fixing the
supply side. §9's ranked-customer list independently arrives at "a biotech-startup founder or CSO"
as the #2 most reachable buyer segment, precisely because a startup's *decision* latency is low
(one person can say yes) even though its *execution* latency through the paperwork chain is often
worse than a large pharma's.

**Buyer:** biotech startups and small biotech ops/BD teams — the same segment RESEARCH-PLAN.md and
buyer-side-and-cros.md §9 already flag as the most reachable near-term customer, but for
procurement workflow rather than lab execution itself.

**Why the gap persists:** this is a narrower, more tractable version of 3.1 — it doesn't require
two-sided network adoption, just automating one side's existing paperwork, which is a much more
conventional (and de-risked) AI-copilot SaaS shape. It likely hasn't been built specifically for
this niche because the existing players in the space (Scientist.com, Science Exchange) are
marketplaces monetizing the supply side, not tools serving the buyer's internal workflow — a
different business model with a different natural builder.

**Risk:** smaller, more defensible niche than 3.1, but also a smaller prize — this is a workflow
tool, not infrastructure, and workflow tools face constant risk of being absorbed as a feature by
a larger platform (a CRO marketplace, an ELN/LIMS vendor, or a general contract-lifecycle-
management tool like Ironclad) rather than remaining a standalone company.

---

## 4. Data-network-effects plays

### 4.1 Pooled experimental-outcome data mining, sold back as insight

**Pitch:** aggregate de-identified experimental-outcome data across many customers' automated lab
runs (with consent/appropriate anonymization) and mine it for generalizable, reusable
condition-selection rules — sold back to the field as a product distinct from any single
customer's own campaign data.

**Evidence:** [does-volume-help.md §5](topics/does-volume-help.md) finds two real, published
examples of exactly this pattern already working at the retrospective-mining level: Ahlbrecht et
al. (*ACS Central Science*, 2026) mined a **66,000-reaction** proprietary industrial HTE dataset to
extract generalizable condition-selection rules for named coupling reactions; King-Smith et al.
(*Nat. Chem.*, 2024) mined **39,000+** proprietary HTE reactions for previously-hidden
structure-reactivity relationships. The file's own read: **"the value in these cases isn't
'throughput lets you solve today's problem faster,' it's 'a large accumulated corpus of real
physical outcomes, pooled across many campaigns, has standalone value as training data' — which is
a different product than per-customer speed, and one only a party sitting across many customers'
experiments... is positioned to build."** That's a direct statement that this needs a
service-provider position (seeing many customers' data), not a single lab's own archive.

**Buyer:** the same pharma/materials-science customers already running HTE campaigns internally,
sold a benchmarking/insight product built from pooled, anonymized peer data — closer to a
Truveta/health-data-network model than a typical SaaS product.

**Why the gap persists:** this needs scale (many customers' worth of pooled runs) before it has
any value, which is a cold-start problem — and the two examples found are single-company internal
retrospective analyses, not a cross-company pooled product. Nobody sits across enough customers'
automated-lab data yet to build this; it's a second-order business that depends on a first-order
execution or orchestration business reaching scale first.

**Risk:** IP/competitive-sensitivity concerns are severe in this specific data category (this is
literally the R&D data pharma companies compete on) — buyer-side-and-cros.md §3's finding on IP-
vs-know-how tension ("the practical insight and troubleshooting know-how gained from actually
doing the work accrues to the vendor's own institutional memory" as an under-discussed risk buyers
already worry about) suggests customers would need real, carefully-designed incentives (differential
privacy, opt-in benchmarking cohorts, revenue share) to contribute data at all.

---

## 5. Honest counter-evidence: what the newest crop of founders actually built

Not a product idea — a pattern worth naming because it should discipline all the ideas above.

[players/new-entrants-2026.md §4](players/new-entrants-2026.md) found that the newest wave of
funded companies (YC S2025 through the newest 2026 batches, plus fresh non-YC rounds) — founders
building in 2026 with full knowledge of what an API-first pitch would look like — **did not
converge on the self-serve API shape either.** Neuromorphic (YC S2026) explicitly rejected the
API/dashboard metaphor and gives its robots a Slack handle, email, and phone number instead —
"onboard it like an employee." ChemLex raised $45M with 70+ customers and no API found in any
coverage. Atinary and Infera both build software that orchestrates a *customer's own* hardware,
not metered access to anyone's. An independent, outside-this-repo VC analysis (IQ Capital, quoted
directly in new-entrants-2026.md §3) names this exact gap **"Path C"** and writes: *"There is no
true Path C player today, and the honest question is whether there is enough external demand to
justify one."*

**Why this matters for every idea above:** several of these ideas (1.1, 1.2, 2.1, 3.1) are bets
that the *reason* nobody has built self-serve infrastructure is that nobody has tried the right
shape yet — a standards-based wedge, a compressed-cadence trust product, a reusable credential.
The new-entrants evidence is a real caution against that framing: it's not that founders haven't
thought of the API shape, it's that a fresh cohort, unconstrained by legacy systems, keeps
choosing something else anyway. That's either evidence the API shape is genuinely wrong for how
labs/buyers want to interact (a reason for caution) — or evidence that the specific idea shapes
above (narrower, infrastructure-layer, not "the whole lab as a service") haven't been tried yet,
since Neuromorphic/ChemLex/Atinary are all still whole-service or whole-orchestration plays, not
narrow verification/attestation/credential layers. Worth holding both readings, not resolving to
the comfortable one.

---

## 6. Ranked top 5

Scored qualitatively on the same three axes PRODUCT-IDEAS-RANKED.md used (market signal, partner/
buyer clarity, novelty), plus how directly Pass 2's new evidence supports each:

1. **1.1 — Protocol pre-flight verifier ("DRC for wet-lab protocols").** Highest novelty (explicitly
   named as the field's missing piece, in the file that itself calls it "the sharpest single idea in
   the pass"), clearest structural reason for the gap (no neutral standard-setter has done this
   work), and — unlike ideas that require two-sided network adoption — sellable to a single customer
   (one orchestration vendor, one SDL) without needing the whole market to move first.
2. **1.2 — Real-time trust attestation API.** Explicitly named by its own source file as the
   strongest concrete idea to fall out of the research; backed by a real, sized adjacent industry
   ($1.4–1.5B/yr PT/EQA) to benchmark against and potentially interoperate with, not invent demand
   for from zero. Weaker than 1.1 on structural moat — the underlying statistical machinery (z/zeta
   scores) is public domain, so the defensibility is in execution and trust-building, not IP.
3. **2.1 — SiLA/LADS-native open orchestration.** Real, if early, open-standards tailwind to ride;
   directly named as "the one credible wedge" by its own source file. Higher execution risk than 1.1
   or 1.2 because it competes head-on with funded incumbents (even if those incumbents' segment
   revenue is currently shrinking).
4. **3.1 — Vendor-qualification passport.** The single sharpest, most directly-quoted demand-side
   pain point found anywhere in either research pass ("days to find, months to start") — but the
   hardest to build (two-sided network, real liability engineering) and the pattern most similar to
   two prior attempts (Scientist.com, Science Exchange) that drifted toward human mediation over
   15–19 years, which is a genuine, not hypothetical, cautionary precedent.
5. **3.2 — Procurement copilot (buyer-side).** Lowest execution risk of the five — a conventional
   AI-copilot SaaS shape, no two-sided adoption problem, sells into a segment
   (buyer-side-and-cros.md §9) already independently ranked as the most reachable near-term
   customer. Smaller ceiling than 3.1, and more exposed to being absorbed as a feature by a larger
   platform rather than remaining a standalone company.

**Not ranked but worth flagging separately:** 1.3 (compliance automation) and 4.1 (data pooling)
are both real but explicitly second-order — they need either a bigger accredited-lab category (1.3)
or an already-at-scale execution business (4.1) to exist first. They're better read as *expansions*
of one of the top 5, once it has traction, than as standalone first bets.

---

## 7. What changed since PRODUCT-IDEAS-RANKED.md

PRODUCT-IDEAS-RANKED.md (compiled 2026-09-07, before Pass 2) ranked four ideas: (A) self-serve
electrochemistry execution API, (B) execution-trace/provenance layer, (C) CRO/make-on-demand
aggregator, (D) instrument drift-observability SaaS. Pass 2 sharpens or reframes three of the four:

- **Idea B (execution-trace/provenance layer) was directionally right but wrongly scoped.**
  PRODUCT-IDEAS-RANKED.md scored it on "nobody sells this" (Novelty: 3). Pass 2
  (trust-accreditation-market.md) found that's false as a blanket claim — an entire $1.4–1.5B/yr
  industry sells the coarse version. The idea survives and is arguably *stronger* now, but the
  correct pitch is §1.2 above: compress an existing industry's cadence, not invent trust from
  nothing. This is the single biggest correction Pass 2 makes to the original product brainstorm.
- **Idea C (CRO aggregator) went from the weakest-evidenced of the four ("closer to plausible than
  validated") to having the single best demand-side quote in either research pass** — but also
  gained the sharpest cautionary precedent (Scientist.com and Science Exchange both tried something
  close to this, for 15–19 years, with real capital, and both drifted toward more human mediation,
  not less). Pass 2 makes this idea more evidenced in both directions at once — see §3.1/§3.2 above
  for the two ways to attack it (network-infrastructure vs. single-side copilot) that didn't exist
  as a distinction in the original brainstorm.
- **Idea D (drift-observability SaaS) is now better understood as a component of §1.2, not a
  standalone product.** PRODUCT-IDEAS-RANKED.md flagged it as the best founder-fit but weakest
  validated path. trust-accreditation-market.md §8 confirms why: drift logging is one of six
  components of a real trust attestation (alongside blanks, controls, reference standards), not a
  sellable unit on its own — nobody wants to buy "drift telemetry" in isolation, they want the
  attestation it feeds into.
- **A genuinely new idea class Pass 2 surfaced that wasn't visible in the original brainstorm at
  all: the orchestration-software layer itself (§2 above) is a distinct, researchable gap.**
  PRODUCT-IDEAS-RANKED.md's own layer map (§1) named "Orchestration" as owned by "nobody,
  externally" but the original pass never researched software orchestration vendors directly —
  players/orchestration-vendors.md is new in Pass 2 and is the source for everything in §2.
- **Idea A (electrochemistry execution API) is untouched by this document** — it's a physical/
  hardware-backed idea, out of scope for this software-only brainstorm by the user's own framing,
  though rent-vs-build-precedents.md's margin findings (owning beats brokering, §10 of that file)
  are relevant context for anyone still weighing it against the software-only ideas above.

---

## Sources

All ideas above trace to files already in this repo — no new research was conducted for this
document. See inline citations throughout. Primary sources mined:
[topics/trust-accreditation-market.md](topics/trust-accreditation-market.md),
[topics/rent-vs-build-precedents.md](topics/rent-vs-build-precedents.md),
[topics/buyer-side-and-cros.md](topics/buyer-side-and-cros.md),
[topics/does-volume-help.md](topics/does-volume-help.md),
[players/orchestration-vendors.md](players/orchestration-vendors.md),
[players/new-entrants-2026.md](players/new-entrants-2026.md),
[PRODUCT-IDEAS-RANKED.md](PRODUCT-IDEAS-RANKED.md), [PASS-2-STATUS.md](PASS-2-STATUS.md).
Not re-mined in full for this pass (already well summarized in PASS-2-STATUS.md and cited above at
the summary level only): players/cloud-lab-survivors.md, players/academic-sdls.md,
FIELD-PRIMER.md, MARKET-SIZING.md.
