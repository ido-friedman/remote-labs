# Remote Labs — The Idea

A document to explain what this is and why, to someone hearing it for the first time.
Written to be readable by a scientist, an engineer, or a friend deciding whether to join.

---

## 1. The observation

AI has become genuinely superhuman in two domains: **mathematics** and **software**.

It's tempting to explain this by saying those domains are "logical" or "structured." That's not
it. The real reason is narrower and more useful:

**In math and code, verification is free, instant, and perfectly reproducible.**

- A proof either checks or it doesn't. A proof assistant answers in seconds and never disagrees
  with itself.
- Code either passes the test or it doesn't. You run it again, you get the same answer.

That property is what allows a *loop* to run without a human in it. The model proposes, the world
answers, the model updates, and it does this a million times overnight. Nobody has to be awake.
The cost of being wrong is a wasted second. The model doesn't need to be right — it needs to be
*correctable*, cheaply and often.

This is the actual engine behind everything impressive AI has done recently. Not raw intelligence.
**A fast, cheap, trustworthy verifier.**

---

## 2. The gap

Science has the same shape as math and code. Hypothesis, prediction, test. Propose, verify, update.
Structurally identical.

But the verification step is nothing like a proof checker:

| | Math / code | Physical science |
|---|---|---|
| Cost of one check | ~free | $10 – $10,000 |
| Time for one check | milliseconds | days to months |
| Reproducibility | perfect | frequently poor |
| Needs a human present | no | almost always |
| Checks per day | millions | a handful |

So when AI arrives at science, its advantage collapses onto exactly the half it can already do —
reading everything ever published, seeing connections no individual could hold in their head,
generating hypotheses, designing experiments — and then it stops dead at the test.

An AI that could propose ten thousand good experiments a day is, today, throttled to the speed of
whoever is holding the pipette.

**The bottleneck in AI-driven science is not thinking. It is verification.**

And the bottleneck is *widening*, not narrowing, because the thinking half is improving at the
pace of frontier models while the verification half is improving at the pace of human beings
scheduling instrument time.

---

## 3. The idea

Build the missing verifier.

Physical experiments, executed by machines, addressable over an API, with no human in the loop —
so that an AI (or a scientist, or a student with no lab) can submit a question and get back a
measurement.

Not "a laboratory, but you access it remotely." That already exists and it isn't the point. The
point is:

> **Verification-as-a-service for physical claims.**

The same way cloud computing wasn't "someone else's computer" — it was the moment compute became
something you could *call from code*, which changed what software people were able to attempt.

Concretely, the loop looks like:

```
   hypothesis  ──►  experiment design  ──►  [ API call ]  ──►  physical execution
        ▲                                                              │
        └──────────  updated belief  ◄──  measurement + trace  ◄───────┘
```

Everything left of the API call is getting cheap and fast very quickly. Everything right of it is
where this project lives.

---

## 4. What's actually being bet on

Three claims, in order of how load-bearing they are.

**Claim 1 — The demand is new.**
Nobody previously wanted ten thousand experiments a week. Pharma and academia are both optimized
for *few, careful, expensive* experiments, because a human has to design and interpret each one.
An AI agent is the first customer that genuinely wants volume, speed, and programmatic access.
That customer did not exist three years ago. This is the whole company, and it's also the thing
most likely to be wrong or early.

**Claim 2 — The interface is newly possible.**
Turning a scientific intention into machine instructions used to require a person. Language models
can now read a methods section and produce something executable. This is the specific technical
unlock, and it's why this is attemptable in 2026 and wasn't in 2019 — the robots were never really
the missing piece.

**Claim 3 — Latency is the product, and most of it is overhead.**
For many experiments, the six-week loop is not six weeks of chemistry. It's three days of
chemistry inside a six-week queue: waiting for instrument time, waiting for a person to be
available Tuesday, waiting for data to come off a machine, waiting for someone to write it up.
The physics floor can't be beaten — cells grow at the speed cells grow. **The overhead can be
deleted**, and it's usually the majority.

---

## 5. Why this is a distributed systems problem wearing a lab coat

This is worth stating plainly, because it's why a software person can credibly attempt it.

A cloud lab is a **multi-tenant scheduler**. The invocations take six hours instead of six
milliseconds and the workers are made of metal, but every hard problem is one software
infrastructure already has a name for:

- **Warm pools vs. cold starts** → keeping instruments primed and reagents staged, or paying the
  setup cost on every run.
- **Utilization vs. latency** → the reason every CRO is slow is that they survive on utilization,
  and a busy machine has a queue. Selling speed means deliberately owning idle capacity. This is
  a business model decision, not an engineering one.
- **Config drift** → an instrument slowly falling out of calibration is a server drifting from its
  declared state. Same problem, same fix: declare it, version it, monitor it, alert on it.
- **Observability** → a run that fails at hour five is an incident. Right now, in most labs, you
  find out on Thursday.
- **Reproducibility** → pinning a version. A run should be re-executable by ID, against a recorded
  physical configuration.
- **Quorum and correlated failure** → running the same experiment twice on two identical rigs you
  bought from the same vendor and calibrated yourself is two replicas in the same availability
  zone. It buys the appearance of independence and none of the substance.

That last one points at something the field is genuinely starving for and nobody sells.

---

## 6. Trust is the actual product

An agent submitting ten thousand runs **cannot smell a miscalibrated pipette.** It cannot notice
that the reagent lot changed, or that a sensor has been drifting for a week. It will take whatever
numbers come back and fit a confident, beautiful model to your equipment's failure mode.

This is not a hypothetical risk. It is the default outcome of connecting a tireless hypothesis
generator to an uncharacterized measurement device. Done carelessly, this technology
industrializes the production of false positives — and does it at a scale and confidence no
human-paced lab could achieve.

So the honest framing isn't "a lab you can call from code." It's:

> **A measurement you can trust, returned with the evidence that you should trust it.**

Every result ships with the controls, the known-answer standards run alongside it, the blanks, the
instrument drift logs, and a machine-readable trace of what *actually* happened including every
deviation from what was asked. The caller is accountable for the conclusion. The lab is
accountable for the measurement.

That trace — an honest, complete, machine-readable record of a physical event — may be worth more
than the result. Nobody currently produces it, and it's the raw material for the thing science
most badly needs: **independent reproduction, at scale, as a routine service rather than a heroic
one-off study.**

---

## 7. Where the world currently stands

Short version: **this field is neither empty nor new, and it has a graveyard.**

**The previous generation tried almost exactly this and mostly failed.** Emerald Cloud Lab built a
remote, API-addressable, owned facility — the same shape as this idea. Transcriptic/Strateos, the
same. Ginkgo Bioworks built the largest biological foundry in the world and was repriced to
near-zero. All had more money and more domain expertise than a new team will start with.

The likeliest cause of death is not technical. **They built supply against demand that did not
exist.** They had working robots and empty machines, because in 2016 there was no customer who
wanted ten thousand experiments a week. Verifying this is the single most important piece of
research to do, because the entire thesis is the claim that this specific fact has now changed.

**The current generation is well-funded and moving.** Lila Sciences and Periodic Labs both raised
very large rounds in 2025 on adjacent theses, and academic self-driving labs — A-Lab at Berkeley,
Coscientist at CMU, Cronin's Chemputer at Glasgow — have been publishing closed loops for years.
Most of the current generation is vertically integrated: they build their own labs *and* their own
AI, and keep the discoveries.

**Which sets up the strategic question this project has to answer.** The vertically integrated bet
is that value accrues to whoever makes the discovery. The alternative bet — the one this project
leans toward — is the AWS bet: own the boring substrate, publish the API, let other people's
agents get rich on top, and take a cut of everything. That's a real disagreement with the
best-funded players in the space, and it needs to be held deliberately rather than by accident.

---

## 8. What this project is, honestly

At this stage: **a thesis, a research plan, and a professor who'll take a meeting.** Nothing has
been built and nothing has been decided.

The founding team is strong on exactly the half of the problem that is a distributed systems
problem, and has zero bench experience — which means the first real partner should be a scientist,
and the first version should run on **borrowed hardware**, proving the software speeds up someone
else's real lab before a single robot is purchased.

The near-term test is small and concrete: find one lab where the loop is mostly queue rather than
chemistry, build them a scheduler for free, and see whether closing that loop makes anyone do
science they wouldn't otherwise have done.

If it does, that's the whole idea in miniature, and everything else is scale.

If it doesn't — if a real scientist with 100x the experimental throughput would genuinely do
nothing differently — then the bottleneck was never verification, and it's much better to learn
that from one conversation than from one building full of robots.

---

*See [RESEARCH-PLAN.md](RESEARCH-PLAN.md) for the four kill questions this rests on and the
research needed to answer them.*
