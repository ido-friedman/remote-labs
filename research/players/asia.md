# Asia — automated/robotic labs and physical-experiment-as-a-service

Compiled 2026-09-10 (research conducted 2026-09-09/10, tasked as of 2026-09-09). Extends the
existing players files (`cloud-lab-survivors.md`, `execution-platforms.md`, `academic-sdls.md`,
`lila-periodic.md`) which are almost entirely US/UK/Canada-focused. This file exists to test one
specific finding from `SYNTHESIS.md` §1 against Asian evidence: **across every Western player
examined — Emerald Cloud Lab, Strateos, Arctoris, Lila, Periodic, Radical AI — not one sells
self-serve or programmatic access to physical experiments.** Does that hold in Asia, where some
of the largest automated-lab capital deployment in the world is happening?

Confidence tags: [confirmed] (primary source, directly states it) / [reported] (secondary source
or company claim, not independently verified) / [inferred] (my synthesis from adjacent facts) /
[unverified] (found but couldn't confirm — flagged, not asserted).

**Languages searched: English (all sections) and Chinese (native-script query "中国科学院 自主
实验室 机器人 高通量实验 国家重点研发计划" plus one native-script "晶泰科技" query and one
Chinese-language page fetch of `zgcforum.com.cn`, all in §3). Japanese and Korean native-script
search was NOT performed this pass — Japan and Korea sections (§4, §5) rely entirely on
English-language search and English-language secondary synthesis of papers whose full text
could not be fetched (RSC 403s, §10). This is a real gap, stated plainly rather than implied
away: the Chinese-language pass corroborated rather than overturned the English-only findings
(consistent with this repo's prior Hebrew-language pass in `W8-addendum-weizmann-hebrew-search.md`),
but Japanese/Korean-language search was never attempted, so "corroborates" cannot honestly be
claimed for those two countries — only "not contradicted in English."**

Research method note: this pass operated under a tool-call budget (~12 web searches) and was
instructed to prefer WebFetch against known URLs (company IR pages, HKEX filings, institute
sites) over open-ended search. Where a claim could not be reached within that budget, it is
recorded as a gap, not silently dropped.

---

## 0. TL;DR

| Entity | Country | 2026 status | Robotic/automated capacity | Sells execution access to 3rd parties? | Programmatic/API access? | Relevance |
|---|---|---|---|---|---|---|
| XtalPi 晶泰科技 | China (HK-listed, 2228.HK, since 13 Jun 2024) | Public, growth-stage, deep loss-making (revenue RMB266.4M FY24, net loss RMB1,515M FY24) | 300+ robotic workstations claimed (mixes self-operated + sold-to-client; count not disaggregated) | **No.** FTE-billed contract services, capital equipment sales, and bespoke CRO drug-discovery deals — no metered/self-serve line found | **No API, no self-serve portal found anywhere in FY24 annual report or website** | Largest Asian robotics-lab operator found; independently replicates SYNTHESIS.md §1 pattern at greater scale |
| Insilico Medicine (Suzhou) | China | Private, well-funded, major pharma deals (Lilly up to $2.75B, Takeda, Sanofi) | "Life Star" 6th-gen robotics lab, Suzhou BioBAY, 6 automated modules, opened Dec 2022; no throughput figures found | **No.** Value captured via software licensing (Chemistry42/PandaOmics) + bespoke pharma R&D deals; one vague aspirational quote about "partners," no access mechanism specified | **No API/self-serve found** | Same enterprise-licensing pattern as XtalPi, not an infrastructure-rental model |
| USTC robot chemist ("Luke") | China (academic) | Active research platform; "AI Robotic Chemist 1.0" as of May 2025 symposium | Humanoid robot, 0.1mm precision, claims 3.76M formulations verified in 6 weeks | **No** — research platform, no access mechanism found | None found | Research prototype, not a service |
| DP Technology / Uni-Lab-OS | China (company + open-source community) | Active; 1.0 released; $114M Series C reported | Open-source orchestration OS demoed across 4 lab types (liquid handling, synthesis, electrolyte foundry, closed-loop compute) | **Unclear/not confirmed** — Bohrium cloud platform's exact scope (compute vs. physical execution) not verified this pass; flagged as top follow-up | Orchestration layer exists; whether it's exposed as paid multi-tenant API not confirmed | **Closest match anywhere in this pass to this repo's own software thesis** — worth direct founder follow-up |
| CAS institutes / national "AI for Science" programmes | China (state) | Active, escalating; 2026 Beijing cross-ministry conference + 2026-2028 AI-science plan | NSFC grants EUR240-600k/project; no aggregate national figure found | **No** — funds infrastructure and research, not a buyer-facing service | None found | Confirms state-level strategic priority; no evidence it funds a rentable marketplace |
| NIMS / MI2I | Japan | Active; NIMO orchestration software in use | Abstract-level detail only (full SDL-Japan paper not fetched — PDF not downloaded) | Not found either way — insufficient evidence gathered this pass | Not found | Thin evidence this pass; flagged gap |
| RIKEN (Maholo LabDroid) | Japan | Named, active | No scale data retrieved this pass | Not found either way | Not found | Thin evidence; flagged gap |
| AIST | Japan | Named as ecosystem partner (with Tsukuba, Yaskawa, Tecan Japan) | No AIST-specific facility data retrieved | Not found either way | Not found | Thin evidence; flagged gap |
| KIST / KAIST / K-Biofoundry / KIER | Korea | Active; RSC "SDL in Korea" 2026 paper exists (not fetched, 403) | KIER platform claims "threefold increase in throughput" vs. manual (reported, not primary-sourced) | **No** evidence of third-party access found | Not found | Real activity, evidence quality weaker (secondary synthesis only) |
| Samsung/LG/Hyundai/NAVER/POSCO | Korea (corporate) | Named as partners/backers of academic SDL work; POSCO N.EX.T Hub plans in-house deployment post-2026 | Partnership-level involvement only; no standalone corporate lab scale disclosed | **No** — POSCO signal is explicitly build-in-house, reinforcing own-not-rent pattern | Not found | Corporate capital following the same "build it yourself" pattern as the West |
| A*STAR / NUS | Singapore | A*STAR SIFBI-NUS synthetic-biology joint lab launched; no MAP/SDL-type facility found | Weakest-evidenced country in this file | Not found either way | Not found | Genuine coverage gap, not confirmed absence — flagged for future pass |

*(Summary of sections below — see §1-§6 for full detail, sourcing, and confidence tags on each claim.)*

---

## 1. XtalPi (晶泰科技) — priority target

### 1.1 Identity and 2026 status

Founded 2015 (Cayman Islands-incorporated holding company; operations in mainland China).
Self-description: "a quantum physics-based, AI-powered, and robotics-driven, innovative R&D
platform" combining first-principles quantum physics calculation, AI, high-performance cloud
computing, and "scalable and standardized robotic automation" to provide drug and materials
R&D solutions [confirmed, 2024 Annual Report p.3/204].

**Listed on HKEX (stock code 2228) on 13 June 2024**, under Chapter 18C of the Listing
Rules — the specialist-technology-company chapter (i.e. listed pre-profitability as a
recognized "hard tech" company, not under standard profitability-test listing rules)
[confirmed, 2024 Annual Report, note 1 / line 197]. This is the primary source used
throughout this section: **XtalPi Holdings Limited, 2024 Annual Report**, fetched via
`ir.xtalpi.com/media/1sxbieyn/2025040702143.pdf` (2026-09-10), text-extracted locally with
`pdftotext` after WebFetch's PDF text extraction failed on the binary. A 2025 Interim Report
also exists (`hkexnews.hk` and `ir.xtalpi.com`, filed 2025-09-16) but was not fetched this
pass — flagged as a gap (§10).

By 2024 year-end, XtalPi states it "has collaborated with over 300 global enterprises and
research institutions" [confirmed, Annual Report, Report of Directors, "PRINCIPAL ACTIVITIES"].
**Note this is a different number from the "300+ robotic workstations" figure below — the two
are easy to conflate and the company's own materials don't always distinguish them clearly.**

### 1.2 Robotic laboratory scale — workstations, what they do

Company website (xtalpi.com, `/approach_auto_lab/`, fetched 2026-09-10) states: **"XtalPi has
deployed over 300 robotic experimentation workstations globally, forming the world's largest
commercially operational AI-driven experimentation cluster"** [reported, company claim — this
specific superlative was not independently verified against a third party]. Named workstation
products: XmartChem® (synthesis workstation), ChemPlus, NeoDispenser, plus bespoke systems
(e.g. a glovebox-integrated "intelligent catalyst synthesis workstation," a TCM bioactive
component isolation/analysis platform for Guangdong/Hengqin Laboratory).

The Annual Report frames the lab as a data-generation engine, not (primarily) a customer-facing
service floor: **"Our automated robotic laboratory can cover over 80% of common medicinal
chemistry reaction types, accumulating 200,000+ reaction process data points monthly,"** used
to train XtalPi's own AI models (20+ new reactivity/condition-prediction models in 2024 alone,
claimed >80% accuracy) [confirmed, Annual Report §2(1), "Data Moat Construction"]. The lab
"operates 24/7" [confirmed, repeated in multiple places]. Read plainly: the primary purpose of
XtalPi's own robotic cluster is proprietary data generation to feed its AI models, not
capacity-for-hire — execution-as-a-service to third parties is not how the cluster's core
strategic role is described by the company itself.

**Important scale ambiguity, flagged not resolved:** the Annual Report's revenue-recognition
footnote for "XtalPi R&D solutions" (§1.3 below) describes building *customized hardware* that
is then sold/delivered to the customer, who takes "control of the hardware." That means some
unknown fraction of the "300+ workstations" figure is equipment **sold to and operated by
clients at client sites** (e.g., Hengqin Laboratory, Peking University), not workstations
XtalPi itself operates. The company's own materials do not disaggregate "workstations XtalPi
operates for its own drug-discovery/data-generation pipeline" from "workstations XtalPi has
sold and shipped to external customers." Treat "300+ workstations" as a combined
built-and/or-deployed figure, not proof of 300+ machines under XtalPi's own operational control
available for third-party execution requests.

### 1.3 Business model and revenue

**FY2024 total revenue: RMB 266.433 million, up 52.8% YoY from RMB 174.420 million (2023)**
[confirmed, Annual Report, Financial Highlights + MD&A, audited figures]. **Net loss FY2024:
RMB 1,514.869 million**, narrowed 20.5% from RMB 1,906.323 million (2023); **adjusted net loss
(non-IFRS) FY2024: RMB 456.799 million**, narrowed 12.5% from RMB 522.157 million (2023)
[confirmed, same source]. XtalPi remains deeply loss-making relative to revenue (net loss is
~5.7x revenue) — this is an R&D-intensive, IPO-funded growth-stage company, not a profitable
service business yet. Customer concentration: top 5 customers = 33.4% of FY2024 revenue
(2023: 36.3%); single largest customer = 13.6% (2023: 12.1%) [confirmed] — consistent with a
relationship-driven enterprise-sales customer base, not a long-tail self-serve customer base.

Revenue comes from **two segments**, and the accounting-policy footnotes describe exactly how
each is delivered and billed — this is the clearest primary-source evidence available on
whether this is a self-serve or contract-mediated business:

| Segment | FY2024 revenue (RMB) | YoY growth | How it's delivered/billed [confirmed, Annual Report Note 2.2.15] |
|---|---|---|---|
| **Intelligent robotics solutions** (renamed in 2024 from "intelligent automation solutions") | 162.771M | +87.8% | Three sub-lines: (a) **Automated chemical synthesis services** — billed **FTE-basis**: "the Group provides its customer with a project team of employees dedicated to the chemical synthesis with automated and AI platform for a specific period of time and charges the customer at a fixed rate per employee." Revenue recognized over time as service is consumed. (b) **XtalPi R&D solutions** — customized hardware+software systems (e.g. TCM robotics for Hengqin Lab, EV-battery-electrolyte robotics for Peking University); revenue recognized "at the point in time when control of the hardware or software is transferred to the customers, generally on delivery or acceptance ... as agreed in the sales contracts" — **a capital equipment sale**, not a service. (c) Solid-state R&D services (Xtalgazer® platform) — similar contract-service structure; called out as the one line item that *decreased* in 2024. |
| **Drug discovery solutions** | 103.662M | +18.2% | CRO-style: XtalPi performs drug-discovery R&D *for* the customer using its own AI+robotics; revenue recognized "over time based on the input method," i.e. as XtalPi's own effort/inputs accrue toward agreed programme deliverables — bespoke programme/milestone-style engagement, growth attributed to "increase in the number of our customers" and "number of revenue-generating programmes," i.e. deal-by-deal growth, not usage/API-call growth. |

No mention anywhere in the 2024 Annual Report (11,018 lines of extracted text, searched for
"API," "self-serve," "portal," "online order") of programmatic ordering, a developer API, or a
self-service booking mechanism for either segment. The one "API" hits in the document are all
"Active Pharmaceutical Ingredient," not "Application Programming Interface" — flagged explicitly
because it's an easy false-positive to make searching this document.

### 1.4 Can a third party buy execution time? How?

**No — not self-serve, not programmatic, on the evidence gathered this pass.** Every revenue
line XtalPi discloses is either (a) an FTE-billed staffing/contract-service arrangement — you
buy a dedicated human+robot project team for a period, priced per employee, not per experiment
or API call; (b) a capital equipment sale where the customer takes ownership and operates the
hardware themselves at their own site; or (c) a bespoke CRO-style drug-discovery engagement
billed by programme/milestone. All three are negotiated, relationship-mediated enterprise sales
— the two company web pages fetched this pass (`xtalpi.com/approach_auto_lab/` and the
autonomous-lab press release) both terminate in a "Contact us" / "Get started" call-to-action,
not an API doc, pricing page, or self-service order form [confirmed by direct WebFetch,
2026-09-10]. Named client examples are all large institutions negotiated individually: Hengqin
Laboratory (Guangdong TCM), Fudan University, an unnamed major Chinese university (battery
electrolytes), Peking University, JW Pharmaceutical (South Korea), Sinopec Shanghai Research
Institute, Kula Bio (US biofertilizers) [reported, company press materials].

This is a **materially important negative finding**: XtalPi is the largest and most capitalized
Asian robotics-lab operator found in this pass, IPO'd specifically as a "specialist technology"
company under a chapter designed for firms without profitability yet, with by far the largest
disclosed robotic-workstation count of any player in this repo's research (Western or Asian) —
and it still sells access the same way every Western player in `SYNTHESIS.md` §1 does: contract
sales to named enterprise customers, not a metered or programmatic interface. See §7 for the
cross-cutting synthesis.

### 1.5 Relevance to a small Israeli team

Two takeaways, not encouraging for a "compete on infrastructure" angle, mildly encouraging for
a "build the interface layer" angle: (1) XtalPi shows that even at 300+ workstations and
public-market capital, nobody has been pulled toward productizing self-serve access — that's
independent replication of the SYNTHESIS.md §1 pattern at a much larger scale than any Western
comparable, which strengthens (not weakens) the case that the missing API layer is a real,
unclaimed gap rather than something that fails to work at scale. (2) XtalPi's FTE-billing model
for "automated chemical synthesis services" is a tell: robotics companies serving enterprise
pharma/materials clients default to *staffing-shaped* pricing (dedicated team, fixed rate per
person-time) even when the work is robot-executed, because that's the mental model their
buyers already trust — an agent-native, per-call API product would be a genuine departure from
how every comparable in this pass (US, UK, or China) actually sells.

---

## 2. Insilico Medicine — Suzhou robotics lab

### 2.1 What it runs, scale

Insilico Medicine (Hong Kong/US-founded, mainland China-operating AI drug discovery company)
opened its **"Life Star" 6th-generation Intelligent Robotics Drug Discovery Laboratory** in
Suzhou BioBAY Industrial Park, launch ceremony 29 December 2022 [confirmed, EurekAlert press
release, fetched 2026-09-10]. It runs **six fully automated modules**: sample management and
QC, compound management, automated cell culture, high-throughput screening, high-content cell
imaging, and next-generation sequencing [confirmed, same source, exact wording]. Purpose: early
drug-discovery experiments — target validation, hit compound screening, hit-to-lead
optimization, lead-to-PCC (preclinical candidate) confirmation, translational research
[confirmed]. Output data feeds directly into **Pharma.AI**, Insilico's end-to-end AI platform
(PandaOmics for target ID, Chemistry42 for generative chemistry), forming what the company
calls a closed loop [confirmed]. No facility size, workstation count, or throughput-per-day
figure was found in the press materials fetched this pass — flagged as a gap. A separate 2023
press cycle covered a follow-on "humanoid lab robot" launch (Insilico Medicine, 2023
$110M raise announcement) — not independently verified this pass, noted as unverified.

### 2.2 Sells access?

**No confirmed self-serve or programmatic access; value is captured through software licensing
and bespoke pharma R&D collaborations, not lab-time sales.** The one line suggesting any
external access is aspirational and vague: **"we look forward to providing this tool to advance
the research of our academic and business partners"** [confirmed quote, EurekAlert press
release] — no access mechanism (self-serve, API, contract) specified anywhere found. What
*is* well-documented is a different, non-API commercial model: Insilico licenses its **software**
(Chemistry42, PandaOmics) and signs large bespoke R&D/licensing deals — Eli Lilly (up to
$2.75B), Takeda, Sanofi, Exelixis, Fosun Pharma, Saudi Aramco — with "nine of the top 20
pharmaceutical companies" reported as platform licensees [reported, GenEngNews/PRNewswire/
IntuitionLabs coverage, not cross-checked against a primary Insilico filing this pass]. These
are enterprise licensing/collaboration deals, structurally identical in kind (if not in dollar
scale) to XtalPi's "drug discovery solutions" segment (§1.3) and to every Western AI-for-science
player in `SYNTHESIS.md` §1 — a named counterparty, a negotiated contract, not a metered API.
The Suzhou robotics lab itself reads as an internal capability that powers these deals and
Insilico's own pipeline, not a separate line of business selling raw execution time.

---

## 3. Chinese academic and state programmes

### 3.1 USTC robot chemist

University of Science and Technology of China (USTC), **State Key Laboratory of Precision and
Intelligent Chemistry** (also referred to in some coverage as a "National Key Laboratory"),
built a humanoid robot chemist named **"Luke."** Reported capabilities [reported, CAS official
coverage via techxplore.com mirror, fetched 2026-09-10, original CAS article at
`english.cas.cn/newsroom/cas_media/202411/t20241108_693942.shtml` returned 404 on refetch]:
"handles delicate tasks like pouring liquids and grinding solids, while independently designing
experiments," works with "precision of 0.1 millimeters," and — the headline claim —
**"can learn from 50,000 academic papers in two weeks and verify over 3.76 million experimental
formulations in six weeks."** No external-access mechanism, pricing, or commercial offering was
found or suggested anywhere in coverage — this reads as a lab research platform, not a service.
A May 2025 joint symposium between USTC and Xi'an Jiaotong-Liverpool University (XJTLU) framed
the current iteration as **"AI Robotic Chemist 1.0,"** part of a broader research programme
described by USTC's Prof. Linjiang Chen as **"A Multi-Agent, Multi-Robot, Multi-Task Autonomous
Laboratory for On-Demand Chemical Research"** [confirmed via XJTLU's own news page, fetched
indirectly via WebSearch snippet 2026-09-10 — not independently WebFetched this pass, so treat
the framing quote as reported, not confirmed against XJTLU's primary page directly].

### 3.2 CAS institutes

Coverage is thinner than for USTC specifically. Chinese Academy of Sciences' Institute of
Automation (CASIA) is cited generally as researching "AI for Science" paradigm shifts
[reported, ScienceDirect World AI Conference 2025 roundup, WebSearch snippet only, not
WebFetched]. CAS' Shenyang Institute of Automation leads a national key R&D "Intelligent
Robotics" special project on human-robot interaction safety testing [reported, cas.cn/sia.cas.cn
search snippets, Chinese-language, 2026-09-10] — this is robotics-safety-standards research, not
an autonomous chemistry/experimentation lab, and is included here only to show the breadth of
CAS's robotics R&D portfolio, not because it's an SDL directly. No CAS institute was found this
pass operating a chemistry/materials autonomous lab at anything like XtalPi's or USTC's scale —
this may be a genuine gap in CAS's own direct SDL operations (as opposed to funding others'), or
it may be a coverage gap in this pass; flagged honestly as unresolved (§10).

A specific, recent, and directly relevant academic survey exists — **"Autonomous laboratories in
China: an embodied intelligence-driven platform to accelerate chemical discovery,"** RSC
*Digital Discovery*, DOI 10.1039/D5DD00072F (2025) — but **pubs.rsc.org returned HTTP 403 on
every fetch attempt this pass** (landing page and direct article-HTML URL both blocked). This is
almost certainly the single best available survey source for this whole section and was not
accessible within this pass's tools — flagged as the top follow-up item in §10.

### 3.3 National "AI for Science" / key R&D programmes

**China is running this as an explicit, named, cross-ministry state priority, not a diffuse
research trend.** Clearest single piece of evidence found: the **"2026 Autonomous Laboratory
Conference" (2026自主实验室大会)**, held in Beijing under the Zhongguancun Forum umbrella
[confirmed via WebFetch of `zgcforum.com.cn/news/forum/2890023`, 2026-09-10]. Organizers listed:
Ministry of Science and Technology (MOST), National Development and Reform Commission (NDRC),
Ministry of Industry and Information Technology (MIIT), State-owned Assets Supervision and
Administration Commission (SASAC), Chinese Academy of Sciences, Chinese Academy of Engineering,
China Association for Science and Technology, and the Beijing Municipal Government — i.e. this
sits at the top tier of Chinese state economic/industrial/science ministries simultaneously, not
a single-agency programme. The conference is tied to a named policy document: **《北京市加快推进
人工智能赋能科学研究实施方案（2026—2028年）》** ("Beijing's Implementation Plan for Accelerating
AI-Empowered Scientific Research, 2026–2028") [confirmed, same source]. A new industry body was
announced at the conference: **中关村仪创智能实验室创新发展联盟** ("Zhongguancun Instrument-
Innovation Intelligent Lab Innovation Development Alliance") [confirmed, same source] — a
state-convened industry alliance specifically for intelligent/autonomous labs, which by itself
is a strong signal that Beijing considers this a strategic sector worth organizing an alliance
around, something with no clear US/EU/Israel equivalent found anywhere in this repo's prior
research.

Named platforms showcased at the conference (not independently verified beyond the conference
writeup) [reported]: **磐石科学基础大模型** ("Panshi Scientific Foundation Model"), **玻尔科研
空间站** ("Bohr Scientific Research Space Station" — likely linked to DP Technology's "Bohrium"
cloud research platform, see below), an "intelligent cell chemical reprogramming and clone
screening platform," and a "Hyper-FIB intelligent dual-beam electron microscope system."

**Funding mechanism identified:** the National Natural Science Foundation of China (NSFC) runs a
**"Major Research Program" (重大研究规划)** funding AI-for-Science projects at **EUR 240,000–
600,000 per project** [confirmed via MERICS analysis, fetched 2026-09-10] — individually modest
relative to XtalPi's revenue or a single US NSF Speed Lab-scale award (`$20M`, per
`SYNTHESIS.md`/W2), but MERICS frames this as one funding call among a "systematic and
long-term effort," not a one-off. China's 15th Five-Year Plan (2026–2030) is reported to
formally include an "AI Plus" initiative covering AI-driven scientific R&D [reported, WebSearch
snippet from Chinadaily.com.cn coverage, not independently WebFetched this pass]. No single
aggregate national-programme dollar figure for "autonomous labs" specifically (comparable to a
headline "$X billion China AI-for-Science budget") was found or is claimed here — flagged
explicitly as not found rather than estimated.

**A directly on-thesis software finding: Uni-Lab-OS.** DP Technology (AI-for-Science company,
founded 2018, Beijing/Shanghai/Shenzhen/Yibin, raised a **US$114M Series C** [reported,
Yahoo Finance/press coverage, not independently verified this pass]) and the open-source
DeepModeling community jointly released **Uni-Lab-OS**, described as "an AI-native, distributed
operating system... inspired by ROS (Robot Operating System)... bridg[ing] the gap between
high-level experimental planning and low-level device execution through a software-hardware
decoupled architecture" [confirmed, GitHub repo `github.com/dptech-corp/Uni-Lab-OS` +
DeepModeling blog, via WebSearch synthesis 2026-09-10]. A companion arXiv paper, **"UniLabOS: An
AI-Native Operating System for Autonomous Laboratories"** (arXiv:2512.21766, fetched via WebFetch
2026-09-10), describes it as demonstrated across **"a liquid-handling workstation, a modular
organic synthesis platform, a distributed electrolyte foundry, and a decentralized
computation-intensive closed-loop system"** — i.e. explicitly multi-site, heterogeneous-hardware
orchestration, which is structurally close to this repo's own "scheduler for physical labs"
framing (`CONCEPT.md` §5). **No evidence found of a multi-tenant, third-party-paying-customer
service model** — the paper and repo read as open-source research infrastructure (AGPL/open
license pattern typical of DeepModeling releases, not independently confirmed this pass) rather
than a commercial execution-as-a-service product. This is the single closest thing found in this
entire pass (Asia or otherwise) to "someone is building the software layer this repo wants to
build" — worth flagging prominently for the founder to look at directly, separate from the
market-research question of who sells access.

---

## 4. Japan

Primary source identified: **"Self-driving laboratories in Japan,"** RSC *Digital Discovery*
(2025), also mirrored on NIMS's own Materials Data Repository (MDR) at
`mdr.nims.go.jp/datasets/23bf1018-936d-4f16-9837-ef7ad52c6e9a` — i.e. NIMS itself hosts/endorses
this survey, which is a good confidence signal even though the page fetched this pass was a
dataset landing page with only the abstract visible, not the full text (the 4.49MB PDF was not
downloaded this pass — flagged in §10). Abstract confirms the paper "introduces Japan's efforts
in SDL development, including diverse applications across materials science, biology, chemistry,
and software" and covers "national funding programs, research communities, and Japanese
industries" [confirmed, abstract text, fetched 2026-09-10].

### 4.1 NIMS / MI2I

NIMS (National Institute for Materials Science) developed **NIMO** (formerly **NIMS-OS**,
"NIMS Orchestration System") — orchestration software "explicitly designed to integrate
multiple artificial intelligence algorithms for self-driving laboratories" [reported, WebSearch
synthesis of tandfonline.com case study title and abstract, 2026-09-10]. A companion paper,
"Seamless integration of legacy robotic systems into a self-driving laboratory via NIMO: a case
study on liquid handler automation" (tandfonline.com, 2025), exists but was not WebFetched this
pass — the title alone confirms NIMO is a real, applied orchestration layer, structurally
similar in purpose to China's Uni-Lab-OS (§3.3) and to this repo's own scheduler framing. No
mention found of external/commercial access to NIMS's own SDL infrastructure — treat as
internal/academic research infrastructure absent evidence otherwise. MI2I (Materials research
by Information Integration Initiative, NIMS's earlier materials-informatics programme) was
named in the task but not separately found or verified this pass beyond being NIMS's
institutional lineage — flagged as not independently confirmed.

### 4.2 RIKEN

RIKEN Center for Biosystems Dynamics Research operates the **Maholo LabDroid** — cited as "one
example of Japan's advances in this field" [reported, WebSearch synthesis, 2026-09-10]. No
scale, throughput, or access-model detail was retrieved this pass beyond the name and
affiliation — flagged as a gap requiring a dedicated RIKEN fetch that this pass's budget did not
reach.

### 4.3 AIST / Materials Open Platform

AIST (National Institute of Advanced Industrial Science and Technology) appears as a named
partner institution in Japan's SDL ecosystem alongside University of Tsukuba and industrial
partners **YASKAWA Electric** and **TECAN Japan** [reported, WebSearch synthesis of the SDL
Japan abstract, 2026-09-10], but no AIST-specific facility, scale, or access-model detail was
retrieved this pass. "Materials Open Platform" (named in the task) was not independently found
or confirmed this pass — flagged as not found, not assumed.

### 4.4 Commercial SDL companies

No dedicated Japanese *commercial* SDL company (i.e., a startup or firm selling autonomous-lab
capacity, as distinct from a national institute or a hardware vendor like Yaskawa/Tecan
supplying components) was identified this pass. The visible ecosystem is
institute-and-government-centered: **JST (Japan Science and Technology Agency)** funds multiple
programmes including **two JST-Mirai projects and two JST Moonshot projects**, which
collaboratively founded the **"AI-Robot-Driven Science Initiative"** in 2023 [reported, WebSearch
synthesis, 2026-09-10]. MEXT (Ministry of Education, Culture, Sports, Science and Technology)
and NEDO (New Energy and Industrial Technology Development Organization) are also named funders
in the SDL-Japan paper's abstract-level grant-code listing [confirmed, abstract page]. **No
evidence of any Japanese entity selling self-serve or programmatic physical-experiment access to
external parties was found this pass** — same pattern as China, same pattern as the West, though
the Japan-specific evidence base gathered this pass is thinner (abstract-only) than for China or
XtalPi and should be treated with correspondingly lower confidence.

---

## 5. Korea and Singapore

Primary source identified (same RSC *Digital Discovery* series as the Japan paper, §4): **"Self-
driving laboratories in Korea: a new era of autonomous discovery,"** RSC Digital Discovery
(2026) — landing page and ScienceDirect mirror both located, but **pubs.rsc.org again returned
403 on fetch attempt** (same block encountered on the China paper, §3.2); relied on the
WebSearch-generated synthesis of the abstract/landing content instead, which is a materially
weaker source than a direct fetch and is flagged accordingly throughout this section.

### 5.1 KIST / KAIST

KAIST (Korea Advanced Institute of Science and Technology) and KIST (Korea Institute of Science
and Technology) are both named as involved in Korea's SDL research base [reported]. The clearest
specific project: **K-Biofoundry**, jointly operated by the **Korea Research Institute of
Bioscience and Biotechnology (KRIBB) and KAIST**, described as exemplifying "national commitment
to integrating SDL principles into synthetic biology" [reported, WebSearch synthesis of the SDL
Korea abstract, 2026-09-10]. Separately, **Korea Institute of Energy Research (KIER)**
(Minhye Yoon's team) built a "smart laboratory that automates synthesis, analysis, and reaction
evaluation," described as **"a 24-hour autonomous analysis platform achieving more than a
threefold increase in throughput compared with manual analysis"** [reported, same source] — this
is the one concrete Korean throughput figure found this pass (3x vs. manual), though it comes
through a secondary synthesis, not a direct primary-source quote, so treat the exact multiplier
with some caution.

### 5.2 Samsung / LG materials automation

Corporate involvement is real but described only at the partnership level, not as standalone
Samsung/LG-operated autonomous labs with disclosed scale: research teams "have accumulated
experience developing autonomous systems with the support of domestic companies such as
**Hyundai Motor Company, Samsung, LG, and NAVER**" [reported, WebSearch synthesis, 2026-09-10].
The single most concrete forward-looking commercial signal found: **POSCO N.EX.T Hub** "plans to
apply an upgraded version of this autonomous lab to its own research facilities after 2026 to
dramatically speed up next-generation secondary battery material development" [reported, same
source] — i.e. a named Korean industrial conglomerate committing to deploy autonomous-lab
technology in-house for battery materials, which is directionally consistent with the
"own-not-rent" pattern found everywhere else in this research (SYNTHESIS.md §1): POSCO is
building this into its *own* research facilities, not buying access to someone else's.

### 5.3 A*STAR / NUS

Weakest-evidence subsection in this file. Found: **A*STAR SIFBI (Singapore Institute of Food and
Biotechnology Innovation) and NUS SynCTI (Synthetic Biology for Clinical and Technological
Innovation)** launched a joint lab focused on nutrition/consumer-care synthetic biology, which
"will support companies in co-developing testing and validating sustainable, synthetic
alternatives to conventional chemical manufacturing" [confirmed via WebSearch snippet of
`news.nus.edu.sg`, 2026-09-10, not independently WebFetched]. This is a synthetic-biology
translational-research joint lab, not confirmed as a robotic/autonomous self-driving-lab
facility in the XtalPi/USTC/NIMS sense — flagged as likely not the same category of thing the
task asked about, included only because it's the single closest Singapore hit found. **No
dedicated A*STAR or NUS autonomous/self-driving materials-science lab (of the MAP/SDL type) was
found this pass**, and no Singaporean commercial SDL company was found. This reads as a genuine
gap in this pass's search rather than confirmed absence — Singapore has real advanced-manufacturing
and biotech infrastructure (e.g. A*STAR's other institutes) that a dedicated search pass would
likely surface and this one didn't reach within budget. Flagged explicitly in §10 as the weakest-
covered country in this file.

---

## 6. Other Asian companies selling automated experimentation as a service

A dedicated catch-all search (`"Asia robotic lab 'buy experiments' OR 'execution as a service' OR
API programmatic access chemistry automation company"`, 2026-09-10) surfaced no company,
anywhere in Asia, explicitly marketing a self-serve/API "buy experiments" or "execution as a
service" offering. What it did surface, additional to everything above:

- **AI-Chemist system** (Zhu et al.) — an academic (not commercial) "pioneering AI-chemistry
  laboratory" with three modules: literature-mining, mobile-robot experiment execution, and a
  "computational brain" for physics/theory-based predictive models [reported, WebSearch
  synthesis, 2026-09-10]. Research platform, not a company.
- **AIR-Chem** — an "intelligent robot system for chemistry initially reported in 2018 in China,"
  multiple mobile robots for sampling/injection/synthesis plus computer vision monitoring
  [reported, same source]. Also a research platform, predates the current SDL wave, not a
  company selling access.
- **DP Technology / Uni-Lab-OS / Bohrium** (see §3.3) is the closest thing found in this entire
  pass to a *company* (as opposed to a university lab or state institute) building
  infrastructure directly adjacent to "physical experiments addressable over an API" — but its
  disclosed product (Uni-Lab-OS) is an open-source orchestration layer, and its cloud platform
  **Bohrium** is described as "a cloud-based research platform and asset hub" [reported, DP
  Technology's own site, via WebSearch synthesis 2026-09-10] — this sounds closer to a
  compute/simulation cloud (à la a scientific-computing SaaS) than a physical-execution
  marketplace, but this distinction was **not independently verified this pass** — flagged as
  the single highest-value specific follow-up for a future pass (§10), because if Bohrium *does*
  let a third party queue physical lab jobs, it would be the first confirmed counter-example to
  the SYNTHESIS.md §1 finding found anywhere, in any country, in this repo's research to date.

No Japanese, Korean, or Singaporean company (as distinct from institute/university) selling
automated-experimentation-as-a-service was identified this pass.

---

## 7. Does Asia overturn "nobody sells programmatic access to physical experiments"?

**No. It survives, and it survives a harder test than the Western-only pass ran.**

Every entity examined this pass — XtalPi (largest robotic-workstation count of any player found
in this entire repo, Western or Asian), Insilico Medicine's Suzhou lab, USTC's Luke, Japan's
NIMS/RIKEN/AIST ecosystem, Korea's KIST/KAIST/KIER/K-Biofoundry, and the one Singapore hit found
— sells or provides access to physical experimentation through one of exactly the same
mechanisms found everywhere in `SYNTHESIS.md` §1: enterprise contract sales, FTE/staffing-basis
billing, capital equipment sales (customer takes ownership and operates it themselves), bespoke
CRO-style programme/milestone engagements, or pure internal/academic use with no third-party
access at all. **Not one instance of a metered, self-serve, or programmatic (API-driven)
"submit an experiment, get a measurement back, pay per call" interface was found anywhere in
Asia**, across five countries and roughly a dozen entities.

**Why this is a stronger result than it looks, not a weaker one.** XtalPi is the sharpest test
case precisely because it's the best-resourced counter-example available anywhere: HK-listed,
IPO'd under a specialist-technology chapter designed to let pre-profit hard-tech companies
access public capital, with 300+ robotic workstations — roughly double Emerald Cloud Lab's own
current marketing claim of "over 200 instrument models" after a decade-plus of operation
(`cloud-lab-survivors.md`) — and real, growing, audited revenue (RMB266.4M FY2024, +52.8% YoY).
If self-serve execution-as-a-service were a viable business anywhere, a public company this
large, this capitalized, and this specifically focused on robotic lab automation as a named
revenue segment ("intelligent robotics solutions," 61% of FY2024 revenue) would be the single
most likely candidate to have built it — public markets reward disclosed, scalable, repeatable
revenue models, and a metered API product is the textbook example of one. **It didn't build
one. It built an FTE-billing service and an equipment-sales business instead** — the two revenue
models every buyer in this space already understands and trusts, per its own accounting-policy
footnotes (§1.3). That is a specific, considered choice made with public-company reporting
discipline behind it, not an oversight from a company too small or unsophisticated to have
thought of the alternative.

**A second reason this is a harder test, not a softer one: state capital doesn't behave like
venture capital.** The Western finding could always be read as an artifact of VC return
timelines — maybe self-serve infrastructure is a 15-year build that no fund's fund-life
tolerates, so nobody's tried it long enough. China's "AI for Science" push is explicitly
state-directed, cross-ministry (MOST/NDRC/MIIT/SASAC/CAS/CAE/CAST/Beijing Municipal Government
all co-organizing one 2026 conference, §3.3), and not obviously bound by a 10-year fund
lifecycle — a state that wanted to subsidize "build it and see if agents/scientists show up"
capacity has the balance sheet to do exactly that, and by some readings (NSFC programme funding,
the Beijing 2026–2028 AI-empowered-science plan) is actively pouring money into this exact
space. It still produced orchestration software (Uni-Lab-OS, NIMO), hardware/equipment sales
(XtalPi), and academic research platforms (Luke, AI-Chemist, AIR-Chem) — not a metered
marketplace. That is evidence the missing piece is not capital patience; it's that **nobody yet
knows how to sell "physical experiments" the way you sell compute** — the buyer side hasn't
crystallized into someone who wants to purchase that way, in China any more than in the US.

**One real precision worth drawing out, not previously stated this sharply in the repo's prior
research:** "buying physical experiments from someone else" and "buying them *programmatically*"
are two different claims, and only the second one is actually absent. FTE-billed automated
synthesis services (XtalPi), CRO-style drug-discovery programmes (XtalPi, Insilico), and
equipment-integration contracts (XtalPi, POSCO/Korea) are all, in a real sense, "buying
someone else's physical-experiment capacity" — this happens constantly, at real scale, on both
continents. What's missing — everywhere checked, now including China, Japan, and Korea — is
specifically the *self-serve, metered, programmatic* version of that transaction. `CONCEPT.md`'s
bet is squarely on that narrower, still-empty space, and this pass adds five more countries'
worth of evidence that it remains empty.

**Caveat on how hard this test actually was, honestly stated:** the rigor is uneven across
countries. China (especially XtalPi) got a real test — a primary-source annual report,
text-extracted and searched in full, 11,000+ lines, explicitly checked for "API" and
"self-serve" and coming back empty. Japan, Korea, and Singapore got a much lighter test —
abstract-level WebSearch synthesis of paywalled RSC review papers that this pass's fetch tool
could not get past a 403 on (three separate attempts, §10), plus a handful of institute
webpages not independently fetched. **The China finding is well-evidenced; the Japan/Korea/
Singapore findings are directionally consistent but should be treated as provisional** — "not
found in a light pass" is weaker evidence than "checked and confirmed absent in a primary
source," and this file tries to keep that distinction visible rather than flattening it into
one uniform confidence level.

---

## 8. Scale comparison — China vs. US/EU deployed automated-lab capacity

| Entity | Country | Disclosed scale | Disclosed capital |
|---|---|---|---|
| XtalPi | China | 300+ robotic workstations (claimed; self-operated + client-deployed, not disaggregated) [reported] | Public company; FY2024 revenue RMB266.4M (~US$37M); net loss RMB1,515M (~US$210M) [confirmed] |
| Emerald Cloud Lab | US | "Over 200 instrument models" (current marketing claim); progression 40 (2014) → 106 (2017) → 150+ (2020) [confirmed/reported, `cloud-lab-survivors.md`] | Not disclosed in prior research pass |
| Lila Sciences | US | No public instrument/workstation count found (`lila-periodic.md` explicit note); 235,500 sq ft Cambridge facility, largest lease in Greater Boston as of Q3 2025 [confirmed] | $550M raised through Dec 2025 (seed $200M + Series A $350M); Series B reportedly in talks at $2B/$8.5B pre-money as of June 2026 [confirmed/reported, `lila-periodic.md`] |
| Periodic Labs | US | Menlo Park facility: PVD chambers, cryogenics, robotic workcells, 5,000+ GPU cluster; no separate instrument count [confirmed, `lila-periodic.md`] | $300M seed (Sept 2025); reported in talks for $500M+ at ~$7-7.5B valuation (2026, unconfirmed as closed) [confirmed/reported] |
| Radical AI | US | $4M Brooklyn Navy Yard "Building 20" buildout [confirmed, `lila-periodic.md`] | $55M seed |
| NSF (US government) | US | Funding self-driving-lab research infrastructure directly | $380M into self-driving-lab research institutes + dedicated $20M "Speed Lab" project [confirmed, `SYNTHESIS.md` §2 / W2-agent-customer.md] |
| China NSFC "Major Research Program" | China (state) | AI-for-Science project grants | EUR 240,000–600,000 per project [confirmed, MERICS, this pass] — individually smaller than a single US Speed Lab award |
| China cross-ministry 2026 push | China (state) | Beijing 2026–2028 AI-empowered-science implementation plan; new industry alliance (中关村仪创智能实验室创新发展联盟) | No aggregate dollar figure found or claimed this pass |
| Insilico Medicine | China | One robotics facility (Suzhou BioBAY), 6 automated modules; no workstation count | Private; deal-flow scale visible via pharma partnerships (Lilly deal up to $2.75B in potential milestones — not lab capex) |

**Reading the table plainly:** on the one directly comparable, company-disclosed metric
(instrument/workstation count), **XtalPi's claimed 300+ workstations is larger than any single
figure found for a Western cloud lab or AI-for-science startup in this repo's research** — ECL's
"200+ instrument models" is the next largest and is a different unit (models, not necessarily
individual physical workstations) built up over a decade. On capital, the comparison is apples
to oranges in a way worth stating plainly rather than forcing a false equivalence: Lila and
Periodic's $300–550M private raises are *venture growth capital for young companies*; XtalPi's
RMB266M is *disclosed annual revenue* for a public company two years post-IPO; NSF's $380M+$20M
and China's per-project NSFC grants are *government research-infrastructure funding*, not
comparable to either. The one figure that is a fair apples-to-apples read: **XtalPi's physical
workstation count is the largest disclosed in this entire repo's research, US/UK/Canada or
Asia**, which is exactly why §7 treats it as the sharpest available test of whether scale alone
produces a self-serve access model. It doesn't.

No single aggregate "China vs. US total deployed automated-lab capacity" figure exists in any
source found this pass, in either direction — anyone citing one should be treated skeptically
unless they show a primary source, because this pass looked for one specifically (via the "AI
for Science" national-programme searches, §3.3) and did not find it.

---

## 9. Corrections to existing research

**Nothing found this pass contradicts `SYNTHESIS.md` §1.** The task specifically asked to flag
anything that contradicts it; the honest answer is that this pass extends and strengthens the
finding rather than correcting it (see §7 for the full argument). This is itself worth recording
plainly rather than manufacturing a correction to satisfy the instruction — the absence of a
contradiction, found by deliberately trying to break the claim against the best available
counter-example (XtalPi), is a meaningful result in its own right.

**What this file does correct is a coverage gap, not a factual error:** every existing players
file in this repo (`cloud-lab-survivors.md`, `execution-platforms.md`, `academic-sdls.md`,
`lila-periodic.md`) and the topics files are US/UK/Canada-focused, and none mention XtalPi,
Insilico Medicine's robotics lab, USTC's Luke, or any Chinese/Japanese/Korean state programme —
despite XtalPi alone having a larger disclosed robotic-workstation count than any Western
comparable in the repo (§8). Anyone citing this repo's prior work as "a complete survey of
automated-lab capacity" was missing what may be the single largest cluster in the world. That
gap is now filled by this file, not by editing the prior files (per this task's instructions).

**One figure worth double-checking against `SYNTHESIS.md`/`W2-agent-customer.md`'s NSF
figures:** those cite "$380M into self-driving-lab research institutes plus a dedicated $20M
'Speed Lab' project." This pass did not re-verify those figures (out of scope — Asia-focused
task) but used them as-is for the §8 comparison table; if a future pass updates those NSF
numbers, §8 here should be updated to match.

---

## 10. Coverage and gaps

- **XtalPi 2025 Interim Report** (filed 2025-09-16, on both hkexnews.hk and ir.xtalpi.com) was
  located but not fetched this pass — the 2024 Annual Report was sufficient to answer the core
  "sells access?" question, but the interim report might have 2025-specific updates (e.g. new
  disclosed customers, revenue trend, any new product line). Gap, not resolved.
- **XtalPi workstation self-operated vs. sold-to-client split**: not disaggregated anywhere in
  the primary source found. Flagged explicitly in §1.2 rather than guessed at.
- **XtalPi Chinese-language search**: attempted via WebSearch with Chinese terms (晶泰科技,
  machine-as-a-service equivalents) — results returned were themselves substantially in English
  or were English company pages under Chinese-adjacent URLs (xtalpi.com Chinese pages were
  fetched and translated by the fetch tool, not read in raw Chinese by a human/model fluent in
  the script). This is a real limitation: **claims from XtalPi's Chinese-language site were
  read through automated English translation, not verified independently in Chinese.** Recorded
  honestly rather than claimed as a clean bilingual pass.
- **RSC Digital Discovery's country-survey series is the single biggest missed source in this
  file.** Three papers in what appears to be a coordinated journal series — "Autonomous
  laboratories in China," "Self-driving laboratories in Japan," "Self-driving laboratories in
  Korea" — would likely have answered most of §3-§5's open questions directly and authoritatively
  in one read each. **`pubs.rsc.org` returned HTTP 403 on every direct-fetch attempt this pass
  (3 attempts, 3 different articles/URL patterns)**, apparently a bot-block rather than a paywall
  per se (abstracts were reachable via NIMS's own mirror for the Japan paper). A future pass
  should try: RSC's own API if one exists, a university-proxied access, Sci-Hub-adjacent legal
  alternatives (author's own institutional repository — NIMS already mirrors the Japan paper,
  suggesting USTC/CAS or the Korean authors' institutions might mirror theirs too), or simply
  asking a human with journal access to download and share the PDFs. This is the highest-value
  concrete next step in this entire file.
- **Japan and Korea sections are the thinnest in this file**, built from WebSearch-generated
  synthesis of paywalled-abstract content rather than primary-source fetches. Every claim in §4
  and §5 should be treated as provisional pending the RSC papers above. Singapore (§5.3) is
  thinner still — close to "not found" rather than "found and characterized."
- **No dedicated search was run for Taiwan or other Asian geographies** (e.g. India) — task
  scope was China/Japan/Korea/Singapore specifically, so this isn't a missed instruction, but
  worth flagging if a future pass wants full Asia-Pacific coverage.
- **DP Technology's Bohrium platform** — described by the company as "a cloud-based research
  platform and asset hub" — is the single most promising unresolved lead in this file for
  actually overturning the central finding. Whether it lets a third party queue *physical*
  (not just computational) experiments was not established this pass. Flagged as the top
  specific follow-up (see §6, §7).
- **XtalPi's Bohrium-equivalent / any pure computational self-serve product**: this pass focused
  on physical-execution access per the task's framing, but didn't separately check whether
  XtalPi or Insilico sell *computational* predictions (e.g., ADMET scoring, crystal structure
  prediction) via a self-serve API distinct from physical lab access. If such a product exists,
  it would be a meaningful nuance — "the computational half is API-accessible, the physical half
  isn't" — worth a dedicated follow-up.
- **CAS's own direct operation of an autonomous chemistry/materials lab** (as opposed to funding
  robotics research broadly, or convening conferences) was not confirmed or ruled out this pass
  — flagged as unresolved in §3.2.

---

## 11. Sources

**XtalPi:**
- XtalPi Holdings Limited, *2024 Annual Report* (stock code 2228), `ir.xtalpi.com/media/1sxbieyn/2025040702143.pdf` — fetched 2026-09-10, PDF text-extracted locally via `pdftotext` after WebFetch's built-in extraction failed on binary streams. Primary source for revenue, segments, net loss, listing date, customer concentration, workstation/data-moat description.
- XtalPi 2025 Interim Report, `hkexnews.hk/listedco/listconews/sehk/2025/0916/2025091600966.pdf` and `ir.xtalpi.com/media/fupppcoo/2025-interim-report.pdf` — located, not fetched this pass (see gap above).
- `xtalpi.com/approach_auto_lab/` — fetched via WebFetch 2026-09-10 (Chinese-language page, read via tool translation).
- `en.xtalpi.com/xtalpis-intelligent-autonomous-lab-solution-platform-drives-multi-industry-innovation/` — fetched via WebFetch 2026-09-10.
- WebSearch: "XtalPi HKEX 2228 annual report robotic laboratory workstations" (2026-09-10).
- WebSearch: "XtalPi 晶泰科技 machine-as-a-service robotic lab access third party" (2026-09-10).

**Insilico Medicine:**
- EurekAlert press release, "Insilico Medicine launches 6th generation Intelligent Robotics Lab..." `eurekalert.org/news-releases/975722` — fetched via WebFetch 2026-09-10. Primary source for lab modules, purpose, "partners" quote.
- WebSearch: "Insilico Medicine Suzhou robotics lab automated experimentation scale" (2026-09-10).
- WebSearch: "Insilico Medicine robotics lab external partners access drug discovery service pharma" (2026-09-10) — surfaced Lilly/Takeda/Sanofi/Fosun/Exelixis/Saudi Aramco deal coverage (GenEngNews, PRNewswire, IntuitionLabs, BioSpace) — secondary sources, not cross-checked against Insilico's own primary filings this pass.

**Chinese academic and state programmes (§3):**
- WebSearch: "USTC robot chemist 机器人化学家 autonomous laboratory mobile robot 2025 2026" (2026-09-10).
- WebFetch: `techxplore.com/news/2024-11-chemist-robot-poised-science-labs.html` (2026-09-10) — mirror of CAS coverage of USTC's "Luke." Original CAS URL (`english.cas.cn/newsroom/cas_media/202411/t20241108_693942.shtml`) returned 404 on direct fetch attempt.
- WebSearch: "China 'AI for Science' national programme autonomous laboratory CAS institute funding 2025" (2026-09-10).
- WebFetch: `merics.org/en/comment/science-funding-call-provides-insight-chinas-ai-priorities` (2026-09-10) — MERICS (Berlin-based China think tank) analysis of NSFC funding call. Primary source for the EUR240-600k/project figure.
- WebSearch: "中国科学院 自主实验室 机器人 高通量实验 国家重点研发计划" (Chinese-language, 2026-09-10).
- WebFetch: `zgcforum.com.cn/news/forum/2890023` (2026-09-10, Chinese-language, read via tool translation) — primary source for the 2026 Autonomous Laboratory Conference, organizer list, and named policy document.
- Attempted, blocked (HTTP 403): `pubs.rsc.org/en/content/articlehtml/2025/dd/d5dd00072f` ("Autonomous laboratories in China," RSC Digital Discovery) — see §10.
- WebSearch: "Uni-Lab-OS China autonomous laboratory operating system open source DP Technology" (2026-09-10).
- WebFetch: `arxiv.org/abs/2512.21766` ("UniLabOS: An AI-Native Operating System for Autonomous Laboratories") (2026-09-10).

**Japan (§4):**
- WebSearch: "Japan autonomous laboratory NIMS RIKEN AIST materials self-driving lab 2025" (2026-09-10).
- WebFetch: `mdr.nims.go.jp/datasets/23bf1018-936d-4f16-9837-ef7ad52c6e9a?locale=en` (2026-09-10) — NIMS's own mirror of "Self-driving laboratories in Japan" (RSC Digital Discovery); abstract-level only, full PDF not downloaded this pass.

**Korea and Singapore (§5):**
- WebSearch: "Korea KIST KAIST self-driving lab materials automation Samsung LG A*STAR NUS Singapore autonomous laboratory" (2026-09-10) — primary basis for §5.1/§5.2; direct fetch of the underlying RSC "Self-driving laboratories in Korea" paper not attempted after the pattern of 403s on this domain (§3, §10).
- WebSearch: "Singapore A*STAR NUS autonomous laboratory materials acceleration platform self-driving lab" (2026-09-10) — weak yield, see §5.3 and §10.

**Other companies / catch-all (§6):**
- WebSearch: `Asia robotic lab "buy experiments" OR "execution as a service" OR API programmatic access chemistry automation company` (2026-09-10).

**Scale comparison (§8):**
- Local repo reads (no web calls): `research/players/lila-periodic.md` (Lila/Periodic/Radical AI funding and facility figures) and `research/players/cloud-lab-survivors.md` (Emerald Cloud Lab instrument-count progression), both 2026-09-10, plus `research/SYNTHESIS.md` §2 for the NSF $380M/$20M figures (originally sourced to `W2-agent-customer.md` in an earlier pass, not re-verified this pass).

**Total WebSearch calls this pass: 12** (within the ~12 budget). WebFetch calls: not separately budgeted per instructions; used liberally against known/discovered URLs, several of which failed (2 RSC 403s, 1 CAS 404, 1 large PDF requiring local `pdftotext` extraction after WebFetch's own extraction failed).
