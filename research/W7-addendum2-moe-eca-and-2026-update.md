# Addendum 2 — MOE-ECA acquisition-side licensing, and a 2026-dated industry scan

Extends [research/W7-addendum-israel-export-import.md](W7-addendum-israel-export-import.md) §1 (the
unresolved MOE-ECA acquisition-side question) and [research/W1-graveyard.md](W1-graveyard.md) (dated
2026-09-07; this pass re-checks for anything newer). Compiled 2026-09-07.

---

## 1. Does MOE-ECA's civilian dual-use list gate domestic acquisition, not just export?

**Still not resolved — and the new draft bill doesn't close it either.** Direct search for
MOE-ECA regulations/guidance on acquisition-side control turned up nothing beyond what the
first addendum already found: the regime (both the current Import and Export Orders and the
March 2026 draft bill) is consistently framed around **export, brokering, transshipment, and
technical assistance** — never domestic purchase or possession. [Shibolet — Client Alert](https://www.shibolet.com/en/client-alert-israels-proposed-new-dual-use-export-control-law-a-paradigm-shift-for-exporters/) ·
[Bar Law — New Israeli Draft Bill](https://barlaw.co.il/practice_areas/regulation/client_updates/new-israeli-draft-bill-seeks-to-expand-control-of-dual-use-exports-and-strengthen-regulatory-enforcement-over-israeli-companies/)

**Bill status:** still a **draft**, not passed. Published for public comment 2026-03-26, comment
period closed 2026-04-25, and no source found (as of this pass) reports Knesset passage or an
effective date. It replaces two existing Import/Export Orders with primary legislation and adds
a catch-all for non-listed items (WMD/sanctions-evasion/terrorism concern), plus licensing for
brokering/transshipment/technical-assistance — all still export-side. [Bar Law](https://barlaw.co.il/practice_areas/regulation/client_updates/new-israeli-draft-bill-seeks-to-expand-control-of-dual-use-exports-and-strengthen-regulatory-enforcement-over-israeli-companies/)

**Net: the question stays open, but the shape of the answer is now more confident.** No
regulation, draft bill, or legal-firm client alert found anywhere frames Israeli dual-use
control as reaching domestic acquisition. Every source treats it as an export regime. This
raises confidence that a small Israel-based lab buying/holding Australia-Group-listed
precursors *domestically* is governed by the Controlled Substances Ordinance / IADA regime
(already flagged in W7 §4) and ordinary customs import rules, not by MOE-ECA licensing — but
this remains an inference from absence of counter-evidence, not a confirmed answer. Still
recommend a direct question to MOE-ECA or a trade-compliance lawyer before treating it as
settled.

---

## 2. 2026-dated industry scan: what's changed since the original research pass

This surfaces one finding that materially updates W1 and directly engages CONCEPT.md's own
"AWS bet" framing.

### 2a. There is no "Path C" (decentralized, AWS-like) player yet — and someone has now said so explicitly, in public, in 2026

A March 2026 industry analysis (techpolitik/IQ Capital, "Self-driving labs = infrastructure,
not just intelligence") frames the field exactly the way this project's own CONCEPT.md does —
three paths: **Path A** (software/orchestration atop fragmented hardware — Benchling,
TetraScience, UniteLabs, Scispot), **Path B** (vertically integrated, owns AI + lab — Periodic
Labs, Lila Sciences), and a hypothetical **Path C** (decentralized lab-time-as-a-service,
explicitly compared to AWS). The article's own words:

> "There is no true Path C player today, and the honest question is whether there is enough
> external demand to justify one."

This is the single most directly relevant sentence found in this entire research pass. It's an
independent, dated (2026), public confirmation — from an industry analyst, not this project —
of exactly the gap CONCEPT.md §7 identifies ("the AWS bet... own the boring substrate, publish
the API... a real disagreement with the best-funded players"). The article's own predicted path
to Path C is that vertically-integrated Path B companies (Periodic, Lila) eventually open their
platforms after proving internal economics — i.e., the AWS-like model, if it happens, is
expected to arrive *from* the incumbents, not from a new entrant building it first. That's a
direct challenge to this project's sequencing assumption and worth naming plainly.
[techpolitik/IQ Capital, "Self-driving labs = infrastructure, not just intelligence"](https://www.iqcapital.vc/insights/self-driving-labs-infrastructure-not-just-intelligence)

### 2b. Ginkgo Bioworks re-entered the cloud-lab market — March 2026, after the graveyard period W1 documented

**Ginkgo Bioworks launched "Ginkgo Cloud Lab" on 2026-03-02** — remote browser-based access to
a fleet of 70+ instruments (sample prep, liquid handling, analytical readout, storage,
incubation) built on its "Reconfigurable Automation Carts." The launch's centerpiece is an
AI agent, **EstiMate**, that takes protocols in natural language and returns a compatibility
assessment before execution — a live, shipping example of exactly the "methods-text →
executable protocol" translation layer this project treats as its interface unlock (K2).
**No public self-service developer API was found** — access is through the web browser
interface, and no source describes programmatic/agentic order submission or public pricing.
[Nasdaq press release](https://www.nasdaq.com/press-release/ginkgo-bioworks-launches-ginkgo-cloud-lab-powered-autonomous-lab-infrastructure-2026) ·
[PR Newswire](https://www.prnewswire.com/news-releases/ginkgo-bioworks-launches-ginkgo-cloud-lab-powered-by-autonomous-lab-infrastructure-302700458.html)

**This directly updates W1's graveyard read.** W1 characterized Ginkgo's 2024 Foundry
consolidation as "a direct, named admission of excess owned capacity relative to demand." Now,
two years later, Ginkgo is re-entering the *exact* centralized-cloud-lab-you-queue-into model
that Strateos explicitly pivoted away from in 2023 for lack of demand. Two readings, both worth
holding: (a) Ginkgo believes the demand picture has genuinely changed since 2023–24 (supporting
this project's Claim 1), or (b) Ginkgo — sitting on idle post-consolidation capacity and a
depressed stock price — is trying the shared-queue model again as a way to monetize existing
infrastructure, which says less about new demand and more about Ginkgo's balance sheet. No
customer names, pricing, or utilization data were found to distinguish between these two reads.
**Recommend treating "does Ginkgo Cloud Lab actually get paying external usage" as a new,
concrete, checkable signal for K1** — unlike the 2023-era graveyard companies, this one just
launched and is checkable going forward (watch for customer announcements, pricing pages,
Ginkgo's quarterly filings mentioning Cloud Lab revenue).

### 2c. Automata raised $45M Series C for lab orchestration software — reinforces the "Path A" pattern, not a counter-example

Automata (a lab-automation/orchestration company, not a lab owner) closed a $45M Series C in
early 2026 (led by Dimension, with a strategic investment from Danaher Corporation) to build
"the operating system for AI-ready labs" — modular robotics + orchestration software + data
infrastructure, explicitly positioned as "the operating layer between AI models and the
physical lab." It reports **five top pharma companies as customers, growth driven by repeat
deployments** — i.e., enterprise sales into large accounts, not self-serve API adoption by
many small/agentic customers. This is consistent with every other finding in this research
pass: real capital and real customers exist for lab automation, but always through
enterprise-sales-mediated deployments, never through a self-serve API. [SelectScience](https://www.selectscience.net/article/automata-raises-usd45m-series-c-to-build-the-operating-system-for-ai-ready-labs) ·
[BusinessWire](https://www.businesswire.com/news/home/20260129548625/en/Automata-Raises-$45M-Series-C-to-Build-the-Operating-System-for-AI-Ready-Labs)

### 2d. No shutdowns found

No cloud-lab or self-driving-lab company shutdown, bankruptcy, or down-round was found in this
2026-dated scan (Lila, Periodic Labs, Chemify, Arctoris, ECL, Radical AI). If anything, capital
is still flowing in: Lila Sciences' CEO made an open-market share purchase in June 2026; Periodic
Labs was reportedly in talks for a further ~$500M round at ~$7B valuation (unconfirmed as
closed, consistent with W1's prior finding). Also newly surfaced: a March 2026 *Nature* feature
on Alan Aspuru-Guzik's Acceleration Consortium (Toronto) — a fleet of 50 autonomous robots
funded by a Can$200M grant, described as the largest federal research grant ever awarded to a
Canadian university — a large new academic entrant not previously covered in W1/W2. [C&EN, "Self-driving labs are changing how chemists work"](https://cen.acs.org/physical-chemistry/computational-chemistry/Self-driving-labs-changing-chemists/104/web/2026/06)

---

## 3. Net read against the SYNTHESIS.md bottom line

This pass **reinforces, with a stronger and more current source, the synthesis's central
finding**: as of 2026, industry analysts independently confirm no decentralized, AWS-like,
self-serve physical-experiment API exists. It also adds one genuinely new, checkable, live data
point — Ginkgo Cloud Lab — that the project should watch rather than treat as settled, since it
launched after this research pass began and its actual customer/usage pattern isn't public yet.

---

## Sources

- [Shibolet & Co. — Client Alert: Israel's Proposed New Dual-Use Export Control Law](https://www.shibolet.com/en/client-alert-israels-proposed-new-dual-use-export-control-law-a-paradigm-shift-for-exporters/)
- [Bar Law — New Israeli Draft Bill Seeks to Expand Control of Dual-Use Exports](https://barlaw.co.il/practice_areas/regulation/client_updates/new-israeli-draft-bill-seeks-to-expand-control-of-dual-use-exports-and-strengthen-regulatory-enforcement-over-israeli-companies/)
- [techpolitik / IQ Capital — "Self-driving labs = infrastructure, not just intelligence"](https://www.iqcapital.vc/insights/self-driving-labs-infrastructure-not-just-intelligence)
- [Nasdaq — Ginkgo Bioworks Launches Ginkgo Cloud Lab (2026-03-02)](https://www.nasdaq.com/press-release/ginkgo-bioworks-launches-ginkgo-cloud-lab-powered-autonomous-lab-infrastructure-2026)
- [PR Newswire — Ginkgo Cloud Lab launch](https://www.prnewswire.com/news-releases/ginkgo-bioworks-launches-ginkgo-cloud-lab-powered-by-autonomous-lab-infrastructure-302700458.html)
- [SelectScience — Automata raises $45M Series C](https://www.selectscience.net/article/automata-raises-usd45m-series-c-to-build-the-operating-system-for-ai-ready-labs)
- [BusinessWire — Automata Raises $45M Series C](https://www.businesswire.com/news/home/20260129548625/en/Automata-Raises-$45M-Series-C-to-Build-the-Operating-System-for-AI-Ready-Labs)
- [C&EN — Self-driving labs are changing how chemists work (2026-06)](https://cen.acs.org/physical-chemistry/computational-chemistry/Self-driving-labs-changing-chemists/104/web/2026/06)
- [Startup Fortune — Lila Sciences is testing how much investors will pay for automated labs](https://startupfortune.com/lila-sciences-is-testing-how-much-investors-will-pay-for-automated-labs/)
- [Yahoo Finance — Lila Sciences tops $1.3B valuation with Nvidia backing](https://finance.yahoo.com/news/exclusive-ai-lab-lila-sciences-101645391.html)
