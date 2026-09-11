# Professor Meeting — Questionnaire

Prep doc for the Weizmann one-on-one. Built from [RESEARCH-PLAN.md](RESEARCH-PLAN.md) §3 and
sharpened by everything the desk research in [research/](research/) could and couldn't answer —
see [research/SYNTHESIS.md](research/SYNTHESIS.md) §11 for why this conversation now carries more
weight than any further web search. Written 2026-09-07.

---

## 0. Before you walk in

**The ask is not "let me build you a cloud lab."** It's:

> "What's the slowest part of your loop that *isn't* physics? Where does a week disappear to
> queueing, scheduling, or waiting on a person? I build distributed systems and I'd like to
> build you a scheduler for free."

**Offer:** free software, no IP claim, no equity conversation. You want a design partner and a
teacher, not a deal. Do not mention Yeda, tech transfer, or any formal arrangement — a formal
deal means the institute owns a slice of IP forever, in exchange for atoms you don't need yet.

**Your posture:** you know software and distributed systems, not their science. Ask like it.
Every question below is a version of "teach me how your loop actually works," not "validate my
thesis." If a question sounds like it's fishing for a yes, rephrase it as a request to explain.

**What you're carrying out of this meeting:** answers to K1 (does 100x throughput change
anything), K2 asked sideways (how much of a protocol is unwritten), and D3 (does their domain
work, or does accessibility just win outright). One good conversation can resolve more than the
entire desk-research pass did — see the running finding across every research file that nobody
has ever observed a scientist or company *choosing to rent* physical execution instead of
building it. This professor is one of the only people who can tell you why, first-hand.

---

## 1. Core questions

> **Lead question changed after a second research pass** — see
> [research/PASS-2-STATUS.md §6](research/PASS-2-STATUS.md). Pass 2's evidence (published closed
> loops converge in 10–30 runs, not thousands; a 0.1 change in screening-model validity beats a
> 10–100x throughput change) suggests the honest answer to the old lead question ("if you had
> 100x throughput...") is "not much," and asking it first wastes the meeting on a question the
> desk research has already mostly answered. The new lead question tests the part of the thesis
> that pass 2 *strengthened* — trust in a single result — instead.

1. **[new lead question]** When you don't believe a number, what do you do to check it, and what
   does that cost you in time?
2. From deciding to run an experiment to having the number in hand — what's the wall-clock
   time, and how much of it is the experiment actually running?
3. What's the most-contended instrument, and what does its queue look like?
4. When a run fails, how do you find out, and how long after?
5. How much of a protocol is written down vs. in a postdoc's head? *(Still unanswered anywhere
   in the literature — [research/W3-protocol-translation.md](research/W3-protocol-translation.md)
   — only a working scientist can answer it.)*
6. Who else could run your protocol and get your answer? Has anyone tried? *(Pass 2 found an
   entire PT/EQA industry answers this for regulated analytical labs but not for research labs —
   [research/topics/trust-accreditation-market.md](research/topics/trust-accreditation-market.md)
   — worth naming that contrast if it doesn't come up naturally.)*
7. **[demoted, kept for context]** If you could run 100x the experiments at the same cost, what
   would you actually do differently?

**What to listen for on #1 (the new lead question):** this is now the sharpest test of the
surviving thesis — machine-checkable trust in a single physical result, not throughput. A vague
or expensive answer ("I mostly just trust it," or "re-running it myself, which takes weeks") is a
strong positive signal for the reframed pitch.

**What to listen for on #7 (kept for context):** if the honest answer is "nothing, I'd still be
limited by what I can think of and interpret" — that's still worth hearing, but it's no longer a
surprise; pass 2's desk research already points that way.

---

## 2. Follow-ups the research pass couldn't close on its own

These sharpen the six above using specific gaps the desk research hit a wall on — ask them as
natural follow-ups inside the conversation, not as a second interrogation.

**On demand (K1) — following up on Q6:**
- "If you had 100x throughput, is there something specific you'd want to try that you've
  actually held back on because it wasn't worth the queue time?" *(Forces a concrete example
  instead of a hypothetical — concrete answers are much harder to be politely wrong about.)*
- "Has anyone — a company, a service, another lab — ever offered to run your experiments for you
  faster, for a price? Did you say no, and why?" *(This is the sharpest form of the demand
  question: every AI-for-science company found in the research chose to build a lab rather than
  rent one, without exception. If this professor has ever been offered "rent it" and said no,
  that's the single most valuable data point available anywhere right now.)*

**On protocol translation (K2) — following up on Q4:**
- "If I gave your written protocol to a postdoc in a different lab who'd never done this exact
  experiment, what's the first thing that would go wrong?" *(Makes the tacit-knowledge question
  concrete instead of asking for an unmeasurable percentage — no literature answer to this
  exists anywhere, per [research/W3-protocol-translation.md](research/W3-protocol-translation.md).)*
- "Has an AI tool ever read one of your methods sections and tried to turn it into steps? What
  did it get wrong?" *(If they've tried Coscientist-style tools or even ChatGPT for this, their
  answer is a direct, first-hand data point on the failure mode the research found — "plausible
  but wrong" output.)*

**On domain fit (D3, K3) — new:**
- "What does your lab actually do — walk me through one full experiment end to end, from
  hypothesis to number." *(Regardless of what W4 says about electrochemistry scoring well on
  paper, RESEARCH-PLAN.md's own prior is that if this professor's lab does something else, a
  real design partner beats a better-scoring domain — this question is how you find out.)*
- "What fraction of a run's cost is instrument time vs. reagents vs. a person's time?" *(Gets at
  the overhead:physics ratio directly, in their own domain, without you having to guess from a
  vendor spec sheet.)*

**On reproducibility (W6, the strongest differentiator found) — new:**
- "When you publish a result, has anyone ever tried to reproduce it? Did it work?"
- "If a second lab could run your exact protocol and hand you back both traces — theirs and
  yours, side by side — would that be worth anything to you? To a reviewer? To a funder?"
  *(This tests W6's core bet directly — nobody found is currently selling this as a product.)*

**On access (D1, D3) — new, low-key:**
- "Could an outside team pay for time on your instruments the way a core facility works, or is
  that not really how this lab operates?" *(Soft version of the core-facility question W8
  couldn't fully answer from Weizmann's own site — this professor may just know the answer.)*

---

## 3. What NOT to ask

- Anything that sounds like a pitch for equity, IP, or a formal collaboration agreement.
- Anything that requires them to evaluate your business plan — you're here to learn their loop,
  not get a yes/no on your thesis.
- Don't lead with "would you pay for X" — let the demand question emerge from #6 and its
  follow-ups instead. A hypothetical willingness-to-pay answer is close to worthless; a concrete
  "here's what I'd actually do with 100x" is not.

---

## 4. After the meeting

Update [RESEARCH-PLAN.md](RESEARCH-PLAN.md) §7 (open decisions) directly with what you heard,
specifically:
- D1 (moat vs. complement) — did anything they said tilt this toward "their lab is the minimum
  viable substrate" or "the software layer alone would already help them"?
- D3 (domain selection) — does their domain now dominate the decision, overhead:physics ratio
  scoring aside?
- The standing question from [research/SYNTHESIS.md](research/SYNTHESIS.md) §11 — did they
  confirm or contradict "nobody has ever chosen to rent instead of build"?
