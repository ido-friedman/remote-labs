# Neuromorphic (YC S26) — Deep Dive

> **Cross-checked by a second research pass — see
> [players/new-entrants-2026.md](players/new-entrants-2026.md) lines 45–61.** Unusually, this
> deep-dive is the more thorough of the two (it has forward-looking pivot-trigger analysis Pass 2's
> compressed survey format doesn't attempt) — but adopt Pass 2's hedge on the unverified
> "1,500–2,000+ tasks, 97%+ success" figures below: it tags them **[reported — company's own
> claim, no independent corroboration found]**, a caveat this file lacks.

Extends [research/GLOBAL-PARTNERS.md](GLOBAL-PARTNERS.md) §4, which flagged Neuromorphic as a
company worth a dedicated look. Compiled 2026-09-07.

---

## 1. What they build

An "embodiment-agnostic brain" — a bundle of sensors, compute, and software attachable to
different robot bodies — paired with an onboard LLM orchestrator that turns natural-language
instructions into workflows built from reusable robotic skills (navigate, pick up an object,
open a refrigerator, inspect an area). They are starting specifically with wet labs.
[ycombinator.com/companies/neuromorphic](https://www.ycombinator.com/companies/neuromorphic) ·
[neuromorphic.vision](https://www.neuromorphic.vision/)

## 2. Hardware model — they own the robots, not the lab

Neuromorphic runs a **hardware-as-a-service** model: they own and deploy the physical robots,
which then move between workstations inside a *customer's existing lab* and operate that lab's
existing instruments. The lab does not need retrofitting. This is structurally closer to staffing
a lab with a robotic contractor than to building or operating a lab of their own — they never
take ownership of the instruments or the space, only of the robot that operates within it.
[neuromorphic.vision](https://www.neuromorphic.vision/)

## 3. Founders and team

- **Vatan Aksoy Tezer** (CEO) — former Lead Robotics Engineer at Augmentus, core maintainer of
  the MoveIt motion-planning framework, has led robotics teams through Series A–C and deployed
  1,000+ robots across prior startups.
- **Ege Doğanay** (CTO) — robotics/AI researcher, Bilkent University background, research fellow
  at Nanyang Technological University, HackMIT 2024 winner.
- **Cem Toker** (COO) — second-time founder, Cambridge robotics research background, built LLM
  routing/training systems.

All three connected through FIRST Robotics Competition; Cem and Ege were teammates who recruited
Vatan as a mentor, then worked together for three years before founding the company.
[ycombinator.com/launches/...](https://www.ycombinator.com/launches/SUw-neuromorphic-building-an-embodiment-agnostic-brain-that-makes-robots-fast-to-deploy)

## 4. Funding

No funding amount disclosed in the YC profile or launch post — only that they are part of YC's
Summer 2026 batch, based in San Francisco, with Diana Hu as their YC partner.

## 5. Go-to-market — sales-led, not self-serve, not API

Every source is consistent on this: engagement is through founder-led sales (email, calendar
booking, "talk to founders"), not a self-serve product or API. Their stated ask is "warm intros to
wet lab, biotech, and physical-industry operators" — i.e., they are actively sourcing enterprise
pilot customers through their network, the same enterprise-sales-mediated pattern found for every
other company in this research pass. No self-serve or API ordering path exists anywhere in their
public materials. [neuromorphic.vision](https://www.neuromorphic.vision/)

## 6. Traction

Within one week of first contact, they deployed a robot into "a leading biotechnology company"
wet lab, described elsewhere as "the largest autonomous lab in the US," where it has run
autonomously 24/7 and completed 1,500–2,000+ tasks at a reported 97%+ success rate.
[neuromorphic.vision](https://www.neuromorphic.vision/) ·
[ycombinator.com/launches/...](https://www.ycombinator.com/launches/SUw-neuromorphic-building-an-embodiment-agnostic-brain-that-makes-robots-fast-to-deploy)

## 7. Assessment: competitor, complement, or structurally different?

**Structurally different — not a direct competitor to this project's thesis as currently
scoped.** Neuromorphic's customer is the lab itself, buying labor automation to run its own
existing operations faster/cheaper. This project's thesis is an external caller (an agent, or a
scientist without a lab) submitting a request and getting a measurement back over an API — a
marketplace/access model, not a labor-productivity tool sold to an incumbent lab. Neuromorphic
does not let outside parties submit work into the labs it operates in; it makes the lab's own
staff/throughput more efficient. This is the same enterprise-sales, no-self-serve-API pattern
found everywhere else in this research pass ([SYNTHESIS.md](SYNTHESIS.md) §1) — reinforcing
rather than contradicting the "nobody has built Path C yet" finding.

**Where it could become relevant:**
- If Neuromorphic's footprint (robots inside real, operating wet labs) grows, those labs become
  a distribution surface an execution-trace or orchestration layer (Product Ideas B/C in
  [PRODUCT-IDEAS-RANKED.md](PRODUCT-IDEAS-RANKED.md)) could plug into — Neuromorphic would be
  infrastructure underneath, not a rival product on top.
- If Neuromorphic ever pivots from "sell automation to the lab" to "let external parties submit
  jobs into the labs we've automated," it becomes a direct Path C competitor overnight — worth
  monitoring for that specific pivot signal, since the hardware/software foundation to do it
  would already exist.
- Their embodiment-agnostic, skill-based orchestration approach (LLM turns natural language into
  reusable robotic skills) is a live, funded example of exactly the kind of protocol-to-action
  translation layer discussed in [W3-protocol-translation.md](W3-protocol-translation.md) —
  worth watching for published failure modes or reliability data as a second data point beyond
  the academic papers already cited there.

---

## Sources

- [Y Combinator — Neuromorphic company profile](https://www.ycombinator.com/companies/neuromorphic)
- [Y Combinator — Launch: Neuromorphic, building an embodiment-agnostic "brain"](https://www.ycombinator.com/launches/SUw-neuromorphic-building-an-embodiment-agnostic-brain-that-makes-robots-fast-to-deploy)
- [neuromorphic.vision](https://www.neuromorphic.vision/)
