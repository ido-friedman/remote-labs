# W2 addendum — RoboRXN, make-on-demand chemistry APIs, and three more AI-for-science firms

> **Superseded on one material point by a second research pass — see
> [players/execution-platforms.md](players/execution-platforms.md) §3.** This file's "still
> active" read on RXN for Chemistry / RoboRXN (§1 below) is now stale: pass 2 confirmed (GitHub
> `rxn4chemistry` README + the live product's own in-app banner) that **the hosted platform and
> all programmatic APIs go offline 2026-10-28.** The technology worked; the platform is being
> switched off — a business-model ending, not the technology failing.

Extends [W2-agent-customer.md](./W2-agent-customer.md) (gaps #1–3 in that file's "Gaps / what a
deeper pass should chase" list). Compiled 2026-09-07.

---

## 1. Is IBM's RoboRXN still operating and accessible to outsiders?

**Yes to both, with caveats.** RXN for Chemistry (the free retrosynthesis/reaction-prediction
service) and RoboRXN (the physical execution layer, IBM Research Zurich) remain active — a
ChemRxiv paper reporting "multi-year operation" of the cloud-hosted robot was still being
discussed in results dated April 2026, and the public web front end
([rxn.res.ibm.com/rxn/robo-rxn/welcome](https://rxn.res.ibm.com/rxn/robo-rxn/welcome)) is live.
Design intent was explicitly "the first remotely accessible, autonomous chemical laboratory" —
users log in via browser, draw a target molecule, get an AI-recommended synthesis route, and can
have RoboRXN execute it robotically with in-line LC-MS characterization.

**Caveat — access is not confirmed to be fully open self-serve.** No source found describes the
sign-up process, pricing, capacity limits, or whether external (non-partner, non-academic-
collaborator) users can actually queue a physical run today vs. only using the free predictive
(non-physical) RXN tools. ChemCrow's 2023 use of RoboRXN was a research collaboration, not a
demonstrated case of a random outside agent self-serving an account. Performance data available:
across 3,000+ autonomously executed actions, 83% of single-step reactions and all two-step routes
succeeded without parameter adjustment.

**Read for K1:** RoboRXN is the single clearest existing example of "physical experiment as a
cloud API," running continuously for years — but it's IBM Research's own platform, not a
third-party commercial service with disclosed unit economics or an open customer base. It's
evidence the *technology* works at multi-year, thousands-of-actions scale (undercutting a
"technology wasn't ready" explanation for the W1 graveyard), but not evidence of external paying
demand — IBM doesn't appear to sell this as a product line.

Sources: [IBM RXN for Chemistry — RoboRXN](https://rxn.res.ibm.com/rxn/robo-rxn/welcome) ·
[ChemRxiv — multi-year operation of a cloud-hosted commercial robot](https://chemrxiv.org/doi/full/10.26434/chemrxiv.15002359/v1) ·
[Chemistry World — IBM seeks to simplify robotic chemistry](https://www.chemistryworld.com/news/ibm-seeks-to-simplify-robotic-chemistry/4012359.article)

---

## 2. Do Enamine, WuXi, or Mcule report agent/LLM-originated order growth?

**No disclosed data found from any of the three.** Targeted search for Enamine's REAL API in
combination with agent/LLM order volume returned nothing — no press release, blog post, or
earnings-style disclosure ties AI-agent usage to Enamine's order volume. WuXi was not separately
searched this pass (flag as still open). Mcule discloses its API exists
(`https://mcule.com/api/v1/`, [documented](https://doc.mcule.com/api)) and offers a "pay only for
successfully synthesized compounds" make-on-demand model across 50+ synthesis suppliers, but no
agent-attributed order data was found either.

**One new, concrete signal not in the original W2 pass:** a third-party open-source **MCP
(Model Context Protocol) server for Chemspace** (`chemspace-mcp`, listed on glama.ai) exists —
i.e., someone has already built agent-facing tooling to let LLM agents query/order from a
make-on-demand chemical database via the same protocol used for general AI-agent tool-calling.
This is early and unofficial (third-party, not vendor-built), but it's a directly relevant weak
signal that the "agent orders compounds" pattern is being built *by the ecosystem* even without
vendor-disclosed volume data. Worth checking whether Enamine or Mcule themselves have or plan an
MCP/agent-native interface, and whether `chemspace-mcp` shows any real usage.

**Read for K1:** absence of disclosed agent-order data is not evidence of absence — these vendors
have no incentive to break out "agent-originated" as a category yet — but it means this remains
an open question rather than a confirmed data point either way. The MCP server is the most
concrete "someone is actively building the agent-ordering interface" signal found in either W2
pass.

Sources: [Mcule API docs](https://doc.mcule.com/api) · [Mcule platform](https://new.mcule.com/) ·
[chemspace-mcp (glama.ai)](https://glama.ai/mcp/servers/@lukasmki/chemspace-mcp/blob/9e0ad65ab6e6dbf4fc1c30accaca9bd4a347860f/README.md) ·
[Chemistry World — AI agents democratise computational chemistry](https://www.chemistryworld.com/news/ai-agents-set-to-democratise-computational-chemistry/4022465.article)

---

## 3. Physical-validation model: Insilico Medicine, Chai Discovery, EvolutionaryScale

| Company | Owns wet lab? | Notes | Confidence |
|---|---|---|---|
| **Insilico Medicine** | **Yes, and aggressively so.** Announced **LabClaw** (2026): an "AI thinking + automated execution + human supervision" system — 5 collaborative AI agents, 28 skill modules, spanning target discovery through wet-lab execution and reporting. Has also deployed a **bipedal humanoid robot ("Supervisor")** inside a fully robotic drug-discovery lab for data acquisition. This *reverses* the low-confidence W2 finding from the prior pass (which, sourced from a third-party comparison site, suggested Insilico leaned computational/partnership-based). | Corrects prior W2 entry — high confidence, sourced from Insilico's own press materials (EurekAlert/insilico.com). |
| **Chai Discovery** | **No owned wet lab found; uses external/partner wet-lab validation.** Reports going from AI design to wet-lab-validated results in under two weeks, with 16–20% hit rates across 52 antigens (24-well-plate format, bio-layer interferometry readout) and up to 68% wet-lab success rate for miniprotein design. The wet-lab execution partner/vendor is not identified in available materials — consistent with buying external bench capacity rather than owning it, but not confirmed either way. | Medium — validation cadence and results are well-documented; *who runs the wet-lab step* is not. |
| **EvolutionaryScale** | **No owned wet lab; runs external validation via partnerships and competitions.** As of Nov 2025, EvolutionaryScale was **acquired by Chan Zuckerberg Biohub** specifically to bring wet-lab/experimental capability in-house going forward — a direct admission it didn't have that capability as an independent company. Separately, EvolutionaryScale supplies protein language models (not wet-lab execution) to the 2025 Align Foundation "Protein Engineering Tournament," where six *other* named labs (Arnold Lab/Caltech, Rostlab/TUM, AI4PD, Aminoverse, Allozymes, DTU Biosustain) do the actual bench validation. | High — CZ Biohub acquisition rationale and tournament structure are both well-documented and consistent. |

**Read for K1 (updates the W2 pattern, doesn't overturn it):** Insilico now joins FutureHouse,
Lila, Periodic Labs, and Recursion in the "own it" column, strengthening that pattern. But Chai
Discovery and EvolutionaryScale are the **first clear counter-examples found across either W2
pass** — both are serious, well-funded AI-for-science companies that explicitly do *not* own
wet-lab capacity and instead route physical validation through external labs/partners/
competitions. EvolutionaryScale's CZ Biohub acquisition is the sharpest data point: it reads as a
company concluding that *not* owning wet-lab execution was a real gap worth resolving via
acquisition rather than continuing to buy access — which cuts against, not for, the idea of a
standing third-party rentable service, since the "fix" chosen was ownership, not procurement.

Sources: [Insilico — LabClaw press release (EurekAlert)](https://www.eurekalert.org/news-releases/1127117) ·
[Insilico — LabClaw announcement](https://insilico.com/news/tmikccj2f1-advancing-drug-discovery-from-automation) ·
[Chai Discovery — Zero-shot antibody design preprint](https://www.biorxiv.org/content/10.1101/2025.07.05.663018v1) ·
[Chai-1 preprint](https://www.biorxiv.org/content/10.1101/2024.10.10.615955v2) ·
[Genomely — CZ Biohub acquires EvolutionaryScale](https://genomely.substack.com/p/chan-zuckerberg-biohub-acquires-evolutionaryscal) ·
[BusinessWire — Align Foundation Protein Engineering Tournament](https://www.businesswire.com/news/home/20251022674952/en/The-Align-Foundation-AI-Models-Face-Real-World-Test-Global-Contest-to-Design-Plastic-Eating-Enzymes)

---

## Net update to W2's bottom line

Closes gaps #1–3 from the prior pass's open-threads list. Doesn't change K1's headline
conclusion (no arms-length agent-customer found buying physical experiments over an API at
volume), but adds nuance:

- **RoboRXN is the strongest existing proof the technology can run unattended for years at
  scale** — weakens any "technology wasn't ready" explanation, strengthens the demand-side
  explanation from W1.
- **The agent-ordering interface is being built by the ecosystem itself** (the `chemspace-mcp`
  server), independent of and ahead of any vendor disclosing real agent-driven volume — early
  signal, not evidence of scale yet.
- **Chai Discovery and EvolutionaryScale are genuine counter-examples** to "every AI-for-science
  company owns its own lab" — both buy/partner for physical validation rather than owning it.
  Worth flagging directly against RESEARCH-PLAN.md's D1 question (moat vs. complement): these two
  are existing, non-hypothetical companies who chose *not* to own the physical layer, which is
  closer to the "Version A" (software is the asset) end of that spectrum than any company found
  in the original W1/W2 passes.

## Sources

- [IBM RXN for Chemistry — RoboRXN](https://rxn.res.ibm.com/rxn/robo-rxn/welcome)
- [ChemRxiv — Lessons Learned from Multi-Year Operation of a Cloud-Hosted Commercial Robot](https://chemrxiv.org/doi/full/10.26434/chemrxiv.15002359/v1)
- [Chemistry World — IBM seeks to simplify robotic chemistry](https://www.chemistryworld.com/news/ibm-seeks-to-simplify-robotic-chemistry/4012359.article)
- [Futurum Group — IBM's New RoboRXN Chemistry Lab](https://futurumgroup.com/insights/ibms-new-roborxn-chemistry-lab-runs-on-ai-cloud-and-robotics/)
- [Mcule API documentation](https://doc.mcule.com/api)
- [Mcule platform](https://new.mcule.com/)
- [chemspace-mcp server (glama.ai)](https://glama.ai/mcp/servers/@lukasmki/chemspace-mcp/blob/9e0ad65ab6e6dbf4fc1c30accaca9bd4a347860f/README.md)
- [Chemistry World — AI agents democratise computational chemistry](https://www.chemistryworld.com/news/ai-agents-set-to-democratise-computational-chemistry/4022465.article)
- [EurekAlert — Insilico Medicine announces LabClaw](https://www.eurekalert.org/news-releases/1127117)
- [Insilico Medicine — LabClaw announcement](https://insilico.com/news/tmikccj2f1-advancing-drug-discovery-from-automation)
- [bioRxiv — Zero-shot antibody design in a 24-well plate (Chai Discovery)](https://www.biorxiv.org/content/10.1101/2025.07.05.663018v1)
- [bioRxiv — Chai-1: Decoding the molecular interactions of life](https://www.biorxiv.org/content/10.1101/2024.10.10.615955v2)
- [Genomely — Chan Zuckerberg Biohub Acquires EvolutionaryScale](https://genomely.substack.com/p/chan-zuckerberg-biohub-acquires-evolutionaryscal)
- [BusinessWire — The Align Foundation Protein Engineering Tournament](https://www.businesswire.com/news/home/20251022674952/en/The-Align-Foundation-AI-Models-Face-Real-World-Test-Global-Contest-to-Design-Plastic-Eating-Enzymes)
