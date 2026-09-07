# Meeting Agendas

Short, ready-to-use agendas for the two stage-0 meetings in [NEXT-STEPS.md](NEXT-STEPS.md) §1.
Full question banks and rationale live in [PROFESSOR-QUESTIONNAIRE.md](PROFESSOR-QUESTIONNAIRE.md)
(built for 1a) — this document is the condensed, walk-in-with-this version for both meetings,
sized to fit an actual one-on-one. Written 2026-09-07.

---

## Shared framing (use for both)

You're not pitching a company. You're a distributed-systems/SRE engineer who wants to understand
where their loop actually loses time, and offering to build a free scheduler for whatever you
find — no IP claim, no equity ask, no mention of a formal arrangement. If either conversation
starts to feel like a sales pitch, pull back to "teach me how this actually works."

**The one distinction both meetings exist to make.** The working model is "Stripe for science" —
a thin API layer over *other people's* existing capacity, profitable but mission-first. Stripe's
entire insight was that massive demand already existed and integration was the only thing
missing. Every file in this research pass found the opposite pattern here: nobody has ever
observed a scientist or company choosing to *rent* physical experiment capacity instead of
building it. That means there are two very different diseases hiding inside the same symptom
("nobody's built this yet"), and this conversation is the fastest way to tell them apart:

- **Integration friction** ("I'd use it if it existed, the current process is just annoying") —
  a Stripe problem. Solvable with a good API.
- **No latent demand** ("faster access wouldn't actually change what I do") — not a Stripe
  problem. No API fixes a want that isn't there.

Every "if you had 100x throughput" question below should be followed by a second question that
forces this distinction, not left as a single hypothetical. Don't accept "that would be great" as
an answer — push for the concrete example that tells you which disease you're looking at.

---

## Agenda A — Weizmann professor (45–60 min)

**Goal:** answer K1 (does 100x throughput change anything) and K2 sideways (how much of a
protocol is tacit), and get a read on D3 (does their domain dominate the decision).

| Time | Item |
|---|---|
| 0–5 min | Open with the reframe: "What's the slowest part of your loop that isn't physics? I build distributed systems and want to build you a scheduler for free." |
| 5–20 min | Walk one experiment end to end: deciding → designing → running → number in hand. Get wall-clock time and what fraction is queue vs. physics. Ask about the most-contended instrument and what happens when a run fails. |
| 20–30 min | The tacit-knowledge question, concretely: "If I gave your written protocol to a postdoc in another lab, what's the first thing that goes wrong?" Follow with: has an AI tool ever tried to read their methods and turn it into steps — what broke? |
| 30–40 min | The demand question, concretely: "If you had 100x throughput, what specifically would you do that you've held back on?" Then, the integration-vs-demand split: "If it existed today — a button that gave you that throughput on demand — would you use it, or would you still be limited by what you can think of and interpret?" Then: "Has anyone ever offered to run your experiments faster, for a price — did you say no, and why?" (If they said no to a real offer, dig into *why*: was the offer bad/expensive/untrustworthy — integration friction — or did they just not want more runs — no latent demand?) |
| 40–50 min | Reproducibility: has anyone tried to reproduce their published results? Would a second lab's independent trace, side by side with theirs, be worth anything — to them, a reviewer, a funder? |
| 50–60 min | Access, low-key: could an outside team pay for instrument time the way a core facility works? Close by asking what they'd want to see before trusting software with their queue. |

**Do not ask:** anything requiring them to evaluate your business plan, anything about equity/IP,
anything that sounds like a willingness-to-pay hypothetical instead of a concrete example.

**After:** fill in [PROFESSOR-QUESTIONNAIRE.md](PROFESSOR-QUESTIONNAIRE.md) §4's checklist and
update RESEARCH-PLAN.md §7.

---

## Agenda B — INIES (Bar-Ilan / Technion electrochemical energy storage institute) (30–45 min)

**Why this meeting exists:** INIES is the only place found anywhere — Israel or globally — that
already lets outside companies use its facility (6+ companies resident today). This is the
fastest available test of Idea A in [PRODUCT-IDEAS-RANKED.md](research/PRODUCT-IDEAS-RANKED.md)
(self-serve electrochemistry execution API) against real, current users — not a hypothetical.

**Goal:** understand the actual access mechanics today, and find out whether any resident company
would want programmatic access instead of however they book time now.

| Time | Item |
|---|---|
| 0–5 min | Same reframe as A, adapted: "You already let outside companies use INIES — I want to understand how that works today, and whether a free scheduling/API layer on top of it would help you or your resident companies." |
| 5–15 min | How does a company actually become a resident/customer today? What's the process, timeline, and cost structure? |
| 15–25 min | What does scheduling/queueing across the 6+ resident companies look like right now? Where's the friction — is it a shared calendar, a person coordinating, something else? Has anyone complained about it? |
| 25–35 min | Would any resident company plausibly want programmatic (API) access instead of the current process? Push for the integration-vs-demand split directly: is the current process a real annoyance residents complain about (integration friction — the Stripe case), or do residents seem satisfied with however much throughput they get today regardless of process (no latent demand — a harder problem no API fixes)? Is there anyone specific worth introducing me to who's felt this friction directly? |
| 35–45 min | Same core question as the professor meeting: if throughput across the institute's instruments were 100x, what would change for the residents — and would they actually use a self-serve button today if one existed, or is the current human-mediated process not really the bottleneck? |

**Do not ask:** for a formal partnership or facility-access agreement in this meeting — this is
still a listening meeting, same posture as A. If they offer a pilot on the spot, take it, but
don't ask for one.

**After:** apply the same "after the meeting" checklist as A — specifically, does this confirm or
weaken Idea A's ranking in PRODUCT-IDEAS-RANKED.md, and does it change the stage-1 domain
decision in RESEARCH-PLAN.md?

---

## Sequencing note

Run B before A if you can schedule it first — INIES's answer to "would a resident company want
API access" is the single fastest way to validate or kill Idea A, and knowing that going into the
Weizmann meeting lets you ask a sharper version of the domain-fit question there (§2 of Agenda A).
If A happens first, no change needed — the two conversations are designed to be independent.
