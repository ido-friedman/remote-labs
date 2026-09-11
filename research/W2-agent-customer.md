# W2 — Does the agent-customer exist today?

> **Extended by a second research pass — see
> [players/ai-for-science-validation.md](players/ai-for-science-validation.md)** (this file's
> company table, deepened to 14 companies) and
> [players/academic-sdls.md](players/academic-sdls.md) §1.4 (the A-Lab correction below is
> overstated here — see the correction box in that section for the accurate, primary-sourced
> account before citing A-Lab anywhere).

Status: first pass, web research only. Answers K1 (does demand exist yet).

---

## Headline finding: no evidence found of anyone buying physical experiments
## programmatically, at volume, today

Across AI-for-science companies, published closed-loop demos, and CRO offerings, this pass found
**zero examples of a non-human agent submitting physical-experiment requests at volume through a
public API**, and no CRO with a documented self-serve programmatic ordering API for experiments
(as opposed to catalog reagent/compound purchasing, which is a different and much older thing).
This is consistent with the prior in `RESEARCH-PLAN.md` W2 ("the demand is real but early and
concentrated inside vertically-integrated players... your first ten customers may not exist") —
if anything the evidence found here is *more* pessimistic than the prior, because even the
vertically-integrated players' own automated loops are still human-designed-and-supervised, not
agent-driven end to end.

*Confidence: medium-low. This is an absence-of-evidence finding from web search, not a systematic
survey — it's plausible there's non-public programmatic order flow inside big pharma or defense
that doesn't surface in search results. Worth explicitly asking about at the professor meeting and
in any CRO conversation.*

---

## AI-for-science companies: physical validation approach

| Company | Owns wet lab? | Notes | Source |
|---|---|---|---|
| **FutureHouse** | Yes — 3,000 sq ft wet lab in SF (Dogpatch) | Nonprofit, ~15 staff, Eric Schmidt-backed. Explicit stance: "AI is a collaborator, not a replacement — humans still plan experiments and interpret results." Automating physical lab work described as "still primitive" even by the company itself; strength is in silico (literature review, protein annotation, hypothesis generation via agents named Crow/Falcon/Owl/Phoenix), not robotics. | [futurehouse.org/about](https://www.futurehouse.org/about), [IntuitionLabs guide](https://intuitionlabs.ai/articles/futurehouse-ai-agents-platform) |
| **Recursion Pharmaceuticals** | Yes, at large scale | Runs its own automated wet + dry "lab-in-the-loop," reportedly testing up to 2.2M samples/week. Fully vertically integrated (Recursion OS). This is the strongest existing proof that *someone* has built high-throughput automation feeding an ML loop — but it's entirely in-house, not a service anyone else can call. | [Pharmaceutical Technology](https://www.pharmaceutical-technology.com/analyst-comment/big-tech-meets-biotech-recursion-ai-gold-rush-pharma/), company materials |
| **Insilico Medicine** | Comparatively less — leans computational/partnership-based for wet validation rather than owning end-to-end automation, per comparison sources (not confirmed against Insilico's own materials in this pass) | Weaker source quality here — pulled from a third-party comparison site, not Insilico's own disclosures. Flag as low confidence, needs a direct check of insilico.com. | [comparethe.ai](https://www.comparethe.ai/blog/insilico-vs-recursion-2026) — low confidence |
| **Isomorphic Labs, Chai Discovery, EvolutionaryScale** | Not checked in this pass | Gap — not searched. Isomorphic is a DeepMind spinout focused on structure prediction / drug design, historically computation-only with pharma partners doing the wet-lab side (per general knowledge, unverified here — do not cite without checking). Needs a follow-up pass. |

**Read:** the pattern across every company actually checked is the same one the current-generation
W1 companies show: **build or buy your own automation, keep it in-house, don't sell access.**
Nobody found here is a *buyer* of a third party's programmatic lab-time — they're all building or
acquiring the capability themselves. That's the sharpest version of the "your first ten customers
may not exist" risk from the prior.

---

## Published closed loops (LLM/agent design + real hardware execution)

### A-Lab (Berkeley Lab / LBNL) — important correction to the prior

> **Correction (2026-09-11, knowledge-base audit):** the paragraph below overstates what happened
> — it reads as a full debunking ("not actually novel," "retracted"). The primary-sourced account
> in [players/academic-sdls.md](players/academic-sdls.md) §1.4 (fetched directly from Nature's
> Author Correction, DOI 10.1038/s41586-025-09992-y, and PMC12872444) is narrower and more
> accurate: the correction reclassifies novelty as "new to the prediction platform, not
> necessarily new to science," moving the headline count from 41/58 to **36/57** (36 of 40
> re-analyzed successes confirmed, 4 reclassified inconclusive, 1 dropped for training-data
> contamination) — a ~12% reduction, not a zeroing-out. **This is a correction, not a retraction**
> — no expression of concern or retraction exists on the paper. Read `academic-sdls.md` §1.4 for
> the full account before citing A-Lab anywhere; the paragraph below is kept for history but should
> not be cited as-is.

- Original Nature paper (Nov 2023, Szymanski et al.): claimed **41 novel inorganic compounds
  synthesized from 58 targets over 17 days** of autonomous operation, combining ML-guided target
  selection, robotic synthesis, and automated XRD characterization.
- **2024–2026 correction:** a critique led by UCL solid-state chemist Robert Palgrave found that
  the "novel" materials A-Lab claimed were **already present in the Inorganic Crystal Structure
  Database** — i.e., not actually novel. Nature issued a formal correction notice on 2026-01-19.
  ([Chemistry World](https://www.chemistryworld.com/news/new-analysis-raises-doubts-over-autonomous-labs-materials-discoveries/4018791.article), [C&EN](https://cen.acs.org/research-integrity/Nature-robot-chemist-paper-corrected/104/web/2026/01), [Nature paper](https://www.nature.com/articles/s41586-023-06734-w))
- **This directly matters for K2/W3, not just W1/K4:** the flagship public demonstration of an
  autonomous "propose → synthesize → verify" loop had its central novelty claim narrowed after
  independent scrutiny two years later — see the correction box above for the accurate scope of
  what was actually walked back. This is still concrete evidence for the risk CONCEPT.md §6 names
  ("connecting a tireless hypothesis generator to an uncharacterized measurement device...
  industrializes the production of false positives") — it happened to the most celebrated public
  example of exactly this kind of loop, published in the most prestigious venue, and it took ~2
  years of independent replication effort to catch, even at the narrower, corrected scope. Worth
  citing when making the case for W6 (reproducibility as the product) — **but cite
  `academic-sdls.md` §1.4's account, not the bullet above, to avoid overstating the finding.**

### Coscientist (CMU, Gabe Gomes lab)

- Published in Nature, Dec 2023 (arXiv preprint [2304.05332](https://arxiv.org/pdf/2304.05332)).
- Uses GPT-4 and Claude to plan and execute chemistry experiments via robotic APIs, end to end,
  from a plain-language prompt; each step is logged for traceability.
- Demonstrated on known reactions (the CMU release does not claim novel-compound discovery the way
  A-Lab did) — a materially more modest and, so far, unchallenged claim.
- ([CMU press release](https://www.cmu.edu/mcs/news-events/2023/1220-ai-coscientist-automates-discovery))
- **Read:** no run-count or funding-source figures surfaced in this pass — worth a deeper pull from
  the paper itself for W3 (how many runs, error rate, cost per run).

### ChemCrow

- arXiv 2304.05376, later Nature Machine Intelligence (May 2024). LLM (GPT-4) + 18 expert-designed
  tools, autonomously planned and executed synthesis of an insect repellent (DEET) and three known
  organocatalysts; guided discovery of one novel chromophore.
- Human eval: ChemCrow scored 9.24/10 vs. GPT-4 alone at 4.79/10 on relevant tasks.
- **Read:** again, synthesis of *known* compounds plus one modest novel-compound claim — not
  operating at volume, and the "novel chromophore" claim wasn't independently checked in this pass
  the way A-Lab's was. Given what happened to A-Lab, treat any single novelty claim from this
  literature as unverified until independently replicated.

### Chemputer / Chemify (Cronin, Glasgow)

- Covered in W1 — now a funded company (Chemify) rather than only an academic project. No specific
  run-count or agent-driven-order-volume figures surfaced in this pass.

---

## CRO programmatic ordering

- No evidence found of a Contract Research Organization (pharma/biotech services meaning — not
  "conversion rate optimization," which is what generic search results returned and had to be
  discarded) offering a public, documented API for submitting experiment requests programmatically.
  General CRO service descriptions (custom synthesis, bioconjugation, HTS) all read as
  quote-and-project-manage, human-mediated processes.
- Arctoris and Chemify (see W1) are the two companies in this research that frame themselves
  closest to "buy automated lab capacity as a service" — worth a direct, specific follow-up: do
  either actually expose a callable API, or is "automation" internal only, with an account-manager
  interface facing the customer? Not resolved in this pass.
- **This is a meaningful gap**, not a null result to over-read: search engines are a weak
  instrument for finding a niche, possibly non-public or recently-launched programmatic ordering
  API. A more targeted approach (Opentrons/SiLA developer community, direct outreach to Arctoris/
  Chemify sales, or asking the professor who else in the field is doing this) would be higher
  signal than more web search.

---

## What this changes in `RESEARCH-PLAN.md`

- The W2 prior ("demand is real but early and concentrated inside vertically-integrated players")
  holds up and, if anything, should be stated more starkly: in this pass, *every* company checked
  that does physical AI-driven science owns and internalizes its own automation. None sell access.
  Recommend strengthening the prior's language rather than softening it.
- New, concrete evidence for W6's importance: the A-Lab correction is a dated, citable case of
  exactly the failure mode CONCEPT.md §6 warns about, occurring in the single most prominent public
  autonomous-lab result to date. Recommend citing it directly in CONCEPT.md §6 or RESEARCH-PLAN.md
  W6 as evidence, not just an abstract risk.
- K1 remains open and, on this pass's evidence, trends pessimistic rather than confirming the bet —
  worth weighting the professor conversation (RESEARCH-PLAN.md §3, question 6: "if you could run
  100x the experiments... what would you actually do differently?") even more heavily, since desk
  research alone did not surface a real agent-customer.

## Gaps / what a deeper pass should chase

1. Isomorphic Labs, Chai Discovery, EvolutionaryScale — not checked at all this pass.
2. Direct check of whether Arctoris or Chemify expose any real callable ordering API vs.
   human-mediated service.
3. Job-posting signal ("lab automation engineer" hiring at AI-for-science companies) — not
   checked; was on the original W2 list and is a cheap, concrete next search.
4. Grant calls for self-driving labs (NSF, DARPA, DoE Genesis Mission — Radical AI is already a DoE
   Genesis Mission partner per W1, which is itself a "government as agent-scale customer" data
   point worth developing further).
5. Coscientist/ChemCrow run counts, cost-per-run, and funding sources — not found in this pass, and
   directly relevant to W3 as well as here.
