# Trust & Accreditation Market — Does an Industry Already Sell "Reproducibility"?

Desk research testing a specific challenge to W6-reproducibility.md and SYNTHESIS.md §6, which
concluded "nobody sells reproducibility" and treated it as the repo's most defensible
differentiator. That conclusion was reached by looking at academic replication projects (RP:CB),
DARPA prediction markets, and within-lab traceability tools (Riffyn). It did not look at
proficiency testing / external quality assessment, ISO/IEC 17025 accreditation, GLP/GMP data
integrity regimes, certified reference materials, or interlaboratory comparison programs — an
entire existing commercial and regulatory infrastructure built around exactly the question
CONCEPT.md §6 raises: can I trust a measurement, and how do I know lab A agrees with lab B.

Compiled 2026-09-09. Confidence markers inline: [confirmed] (primary source, direct), [reported]
(secondary/press, credible), [inferred] (reasoned from adjacent facts, not stated directly),
[unverified] (found but could not cross-check). Sources listed at end with URL + access date.

**Read this file's verdict alongside W6-reproducibility.md and SYNTHESIS.md §6 — it corrects,
not replaces, them. See "Corrections to existing research" below.**

---

## 1. Proficiency testing / external quality assessment (the crux)

**Sourcing note on this section:** the Eurachem PT-evaluation leaflet PDF and the LGC PT protocol
PDF could not be parsed by the fetch tool (returned raw binary/encoding errors both times tried —
see Coverage and gaps). The mechanics and statistics below are corroborated across multiple
independent secondary sources (Eurachem leaflet citation via search summary, CASRAI's CAP guide
fetched directly, ISO-13528 explainers from Spectroscopy Online/Bioblast/Metricgate/Shapypro, and
CAP's own procurement-guide summary) that all converge on the same description — marked
[reported] rather than [confirmed] throughout this subsection because no single primary standard
text (ISO 13528 itself sits behind an ISO paywall) was directly read.

### 1.1 How a scheme works mechanically [reported]

Standard mechanics, consistent across every provider checked (LGC/AXIO protocol docs, Eurachem
guidance, CAP):

1. **Sample prep and distribution.** The scheme provider prepares a homogeneous, stability-tested
   batch of test material (a spiked water sample, a blood/serum panel, a food matrix, etc.) and
   ships identical split portions to every enrolled lab, usually on a fixed round schedule
   (quarterly is common; some schemes are 2x/year, some monthly).
2. **Blind analysis.** Each lab analyzes its portion using its own routine method, staff, and
   equipment — explicitly "not special handling" (CAP guidance) — precisely so the result reflects
   real routine performance, not a best-effort demo run.
3. **Result submission by deadline**, typically through the provider's web portal (CAP uses
   "e-LAB Solutions Suite"), often with the lab's own estimated measurement uncertainty attached.
4. **Assigned/consensus value derivation.** The "true" value a lab is scored against comes from
   one of: (a) a formulation/gravimetric value (known because the provider made the sample), (b) a
   reference-method value from an expert/reference lab, or (c) most commonly, robust statistics
   over all participant results (median or robust mean, sometimes an iterative algorithm like
   Algorithm A from ISO 13528) — chosen specifically to resist distortion from outlier labs.
   [reported]
5. **Scoring and report-back.** Every participant gets a report with its own score plus
   de-identified aggregate statistics for the whole cohort.

### 1.2 The statistical machinery — this is the part CONCEPT.md §6 wants to build [reported]

This is ISO 13528 ("Statistical methods for use in proficiency testing by interlaboratory
comparison"), the standard underlying essentially every scheme:

| Score | Formula | What it controls for |
|---|---|---|
| **z-score** | `z = (x − X) / σ` where x = lab's result, X = assigned value, σ = a *fixed, pre-set* standard deviation for the round (fit-for-purpose, not the participants' own spread) | Basic deviation in SD units. `\|z\|` ≤ 2 = satisfactory, 2–3 = questionable/warning, > 3 = unsatisfactory/action. This ±2/±3 convention is the de facto industry-wide pass/fail line. |
| **z'-score (z-prime)** | Adds the assigned value's own uncertainty into the denominator | Corrects z when the consensus value itself is imprecise (small participant counts) |
| **zeta (ζ) score** | `ζ = (x − X) / √(u(x)² + u(X)²)` — uses the *lab's own* claimed measurement uncertainty u(x) combined with the assigned-value uncertainty u(X) | Whether a lab's result is consistent with the reference value **given the uncertainty the lab itself claims** — this is the closest existing analogue to "does lab A's measurement agree with lab B's within stated error bars," which is exactly the cross-lab agreement question CONCEPT.md §6 is trying to solve. |
| **En number** (used more in calibration/metrology PT) | `En = (x − X) / √(U(x)² + U(X)²)` using expanded uncertainties | Same idea as zeta, calibration-lab convention |
| **Youden plot** | Two similar-but-not-identical samples sent in the same round; each lab's two results plotted as an (x,y) point | Separates **random error** (points scattered around the centroid in a circle) from **systematic/method bias** (points strung out along the 45° line) — a single sample can't distinguish "this lab is noisy" from "this lab is biased," a Youden pair can. This is a genuinely elegant trick with no equivalent yet named anywhere in the remote-labs research files. |

Robust statistics (median, MADe, Algorithm A/S per ISO 13528 Annex C) are used throughout so a
handful of bad labs don't drag the consensus value off target — the whole apparatus is built to
answer "what does a large, diverse population of independently operated labs actually agree the
answer is," at scale, on a fixed cadence, across (per LGC alone) 2,700+ PT rounds a year.
[reported — ISO 13528 summaries via multiple independent secondary sources, LGC AXIO catalogue
copy]

### 1.3 Providers, scale, and cost [reported for scale figures; cost — see finding below]

| Provider | Scope | Scale (as found) | Per-lab annual cost |
|---|---|---|---|
| **LGC / AXIO Proficiency Testing** (UK-based, formerly LGC Standards) | Food & feed, beverage, environmental, clinical, pharma, consumer safety, forensic | 2,700+ PT rounds/year from 800+ sample types; 13,000+ partner labs in 160+ countries [reported, lgcstandards.com catalogue copy] | not found — quote-based |
| **CAP Surveys** (College of American Pathologists, US) | ~16 disciplines: clinical chemistry, hematology, microbiology, immunohematology, anatomic/molecular pathology | 754 programs, 1,000+ discrete tests (2014 figure); submission via CAP's own "e-LAB Solutions Suite" portal; scored per ISO/IEC 17043 principles [reported, CASRAI guide] | not found — membership + per-program fee, not published |
| **RIQAS / Randox** (UK) | Clinical chemistry/immunoassay EQA, global | **85,000+ participating labs in 145+ countries** — described as the largest international PT scheme by participant count [reported, Randox's own site via search summary] | not found |
| **Bio-Rad EQAS** (US) | Clinical lab EQA, global | 30,000+ active participants in 140+ countries [reported, Bio-Rad's own site via search summary] | not found |
| **ERA** (Environmental Resource Associates, acquired by Waters Corp. 2006) | Environmental (water/wastewater, drinking water, air/emissions, soil) and pharma PT; **its DMR-QA study is the direct annual proficiency check labs must pass to remain compliant under EPA's Discharge Monitoring Report program** | Monthly PT studies; ~$17M annual revenue at time of 2006 acquisition (dated figure, pre-Waters) [reported, deal-announcement press coverage] | not found |
| **FAPAS** (Fera Science, UK) | Food & feed PT | Not reached — fapas.com returned HTTP 403 on direct fetch; scale/cost not independently confirmed here | not found |

**Finding, not just a gap: per-lab cost is opaque industry-wide.** Every PT/EQA provider checked —
across clinical, environmental, and food sectors, US and UK-based — prices by quote rather than
publishing a rate card, exactly mirroring what W6/SYNTHESIS already found for ISO 17025
accreditation pricing (A2LA). This is a real, reproducible pattern across the entire trust
infrastructure this file surveys (PT schemes, accreditation bodies, CRM vendors — see §4), not a
one-off research gap. **Read as a market signal: the entire trusted-measurement industry sells
custom, negotiated, relationship-based contracts, not a self-serve price list — the opposite of
the API-with-published-pricing model CONCEPT.md envisions.** That gap in *how the product is sold*
may be as commercially relevant as any gap in *what the product covers* (§8 below).

### 1.4 Market size [reported]

Global "laboratory proficiency testing" market sized at **USD ~1.4–1.5 billion in 2024** by
multiple independent market-research firms (Grand View Research, IMARC, MarketsandMarkets,
Kings Research, GMInsights all cluster in this range), projected to reach **USD 2.1–2.5 billion by
2030–2034** at a ~5.8–6.65% CAGR. LGC and CAP are named as leading players across these reports.
[reported — these are paid-report marketing landing pages, not the underlying primary data; scale
and direction are corroborated by four+ independent firms converging on the same order of
magnitude, which raises confidence above a single source, but the exact figures should be treated
as industry estimates, not audited numbers.] This figure covers PT/EQA specifically — it excludes
CRM sales and accreditation-body revenue, which are separate, also-unsized-here markets (§4, §2).

## 2. ISO/IEC 17025 accreditation

### 2.1 What it requires [reported, Wikipedia + CASRAI secondary sources]

ISO/IEC 17025 ("General requirements for the competence of testing and calibration
laboratories") has two halves: **management requirements** (quality management system, document
control, management responsibility, continuous improvement, handling complaints) and **technical
requirements** (personnel competence and authorization records, environmental/facility conditions,
test/calibration methods and their validation, equipment calibration and maintenance, measurement
traceability to SI units via reference standards, sampling, and handling of test items). Labs are
**accredited**, not merely "certified" — the term is used deliberately to signal an accreditation
body has independently verified technical competence, not just that a paper quality system exists
(the ISO 9001 vs. 17025 distinction). An assessor conducts an on-site (or increasingly
hybrid/remote) audit against every clause, and re-assesses periodically to maintain status.

### 2.2 Cost and timeline [reported/inferred — no single authoritative all-in figure found]

| Item | Finding | Confidence |
|---|---|---|
| Accreditation-body direct fee (A2LA, US) | No published flat schedule; A2LA directs applicants to request a custom estimate. One secondary consulting-firm source ballparks **USD 3,000–10,000** for the accreditation body's own fees, scaling with scope/sites/disciplines. | [reported, single vendor-interested secondary source — treat as rough order of magnitude only] |
| Accreditation-body direct fee (ISRAC, Israel) | **1,500 NIS (~USD 400) flat examination fee**, covering document review plus three hours of consultation with the department head. ISRAC is explicitly barred by its own rules from providing implementation consulting beyond that. | [confirmed, fetched directly from israac.gov.il] |
| Timeline, existing QMS / narrow scope | 3–6 months | [reported] |
| Timeline, complex multi-discipline scope | 6–12+ months | [reported] |
| Timeline, no existing quality system (standing start) | 9–18 months (international secondary-source estimate); ISRAC's own language: "several months to over a year" | [reported/confirmed — ISRAC's own phrasing confirmed directly; the 9–18 month figure is a secondary-source estimate] |
| **All-in total cost** (internal QMS build-out, gap-analysis consultant, corrective actions, staff time, plus the accreditation body's fee) | **Not found anywhere.** Every source located quotes only the accreditation body's own direct fee, not the real cost a lab pays to get ready for assessment — which every practitioner source implies is the larger cost driver. This gap already exists in RESEARCH-PLAN/W6's own prior finding on A2LA pricing; it generalizes across the whole industry, not just A2LA. | not found — routes tried: A2LA's own FAQ/public documents, three secondary consulting-firm cost articles, ISRAC's own site |

### 2.3 Accreditors named in the task

- **A2LA** (American Association for Laboratory Accreditation) and **ANAB** — main US bodies.
- **UKAS** (United Kingdom Accreditation Service) — UK's sole national accreditation body.
- **ISRAC** — Israel's statutory national accreditation body (see §6 for full detail).
All operate under the same **ILAC Mutual Recognition Arrangement (ILAC MRA)**, meaning
accreditation from any signatory body is meant to be internationally recognized — a genuinely
useful piece of existing infrastructure if this project ever needed one accreditation to count
globally rather than per-market.

### 2.4 Has any cloud lab or automated lab ever been ISO 17025 accredited? [not found — see below]

**No evidence found, either way, after direct checks.** Specifically checked:
- Emerald Cloud Lab's own site (root page fetched; the specific `/faq` URL guessed returned
  HTTP 404, so the FAQ content itself was not reached) — no accreditation claim found on the pages
  reached.
- Strateos's own homepage (fetched directly, full text reviewed) — **no mention of ISO 17025, GLP,
  GMP, or CLIA anywhere.** Its trust claims are informal and testimonial-based (a quoted customer
  saying "we can upload the data and no one can tell if it's from our lab or yours") rather than
  third-party-certified. This is a meaningful negative finding: the company most structurally
  similar to this project's own plan, years into operation, is not visibly leaning on formal
  accreditation as a trust signal in its own marketing.
- General web search for "Emerald Cloud Lab" / "Strateos" + "ISO 17025 accredited" together
  returned nothing on point.

**What was not tried, for lack of remaining search budget:** cross-checking A2LA's, UKAS's, and
ANAB's own public directories of accredited laboratories by organization name. That is the
authoritative way to close this question definitively (a marketing page not mentioning
accreditation is weaker evidence than a directory search coming back empty) and is the single
highest-value specific follow-up this file identifies. **Flagging directly per the task's own
framing: this may be the actual missing licence to sell trusted measurement, and no file in this
repo before this one had asked the question at all.**

### 2.5 Could an automated/remote lab plausibly get accredited at all? [inferred]

Nothing found in ISO/IEC 17025 itself categorically excludes automation — the Wikipedia-level
summary of the standard's text does not address human-vs-automated operation either way. But the
standard's entire technical-requirements vocabulary (a documented "technical manager," named
"authorized signatories" per test method, personnel "competence" records tied to individual
trained staff, method validation performed and signed off by a person) structurally presumes a
human is accountable for each accredited activity. This reads as a **friction, not a flat
prohibition**: a remote/automated lab would very plausibly need to name human staff as the
accountable signatories/technical authority over the automated system's outputs, rather than
claiming the software itself is the accredited "analyst." No case study of how an automated lab
actually satisfied this in practice was found (see gap above) — this paragraph is reasoned
inference from the structure of the standard, not a confirmed finding.

## 3. GLP / GMP / 21 CFR Part 11 / ALCOA+

### 3.1 What each regime actually is [reported, Wikipedia + secondary sources]

- **GLP (Good Laboratory Practice, 21 CFR Part 58 in the US; OECD Principles internationally)** —
  governs *nonclinical* safety/toxicity studies (the animal and in-vitro safety testing that
  precedes human trials), not clinical trials (GCP) or manufacturing (GMP). Centers on a named
  **Study Director**: a single identified individual with overall responsibility for the technical
  conduct of the study, its interpretation, and its final report. Facilities become GLP-recognized
  by registering with a national **Compliance Monitoring Program**, which conducts inspections and
  study audits. **OECD Mutual Acceptance of Data (MAD)** is the payoff: a study run to GLP/OECD
  Test Guidelines in any one adherent country (OECD members plus adherents including Brazil,
  India, Singapore, South Africa) is accepted by regulators in all the others — "tested once,
  accepted everywhere," which eliminates duplicate testing cost for multi-market submissions.
- **GMP (Good Manufacturing Practice)** — governs manufacturing of the drug substance/product
  itself (not covered in depth here; flagged as a separate, higher bar than GLP for anything past
  discovery-stage, i.e. drug substance intended for the clinic or market).
- **21 CFR Part 11** — governs electronic records and electronic signatures specifically: they
  must be as trustworthy as paper equivalents. Concretely requires unique user authentication,
  computer-generated secure audit trails for any critical change, time-stamping, and cryptographic
  or equivalent linkage between an e-signature and the record it signs.
- **ALCOA+** — the data-integrity framework FDA/EMA inspectors actually check records against:
  **A**ttributable, **L**egible, **C**ontemporaneous, **O**riginal, **A**ccurate, plus **+**
  Complete, Consistent, Enduring, Available. This is not a separate regulation so much as the
  auditable checklist version of what GLP/GMP/Part 11 are trying to guarantee.

### 3.2 Could autonomous-lab data ever support an FDA/EMA submission? [mixed confidence — see below]

- No FDA guidance document was found, as of the most recent secondary source checked (an industry
  blog dated to references through August 2026), that explicitly names "self-driving
  laboratories" or "autonomous experimentation platforms." **This was not independently confirmed
  against FDA.gov's own guidance-document index** — flagged [unverified], sourced only via a
  secondary industry blog (qpillars.com) summarizing the regulatory landscape, not read directly
  from FDA.gov. Treat with real caution; the correct way to close this is a direct search of FDA's
  guidance database, which time did not allow here.
- The same secondary source claims an "FDA/EMA joint Guiding Principles of Good AI Practice in
  Drug Development," dated January 2026, exists and states that "autonomous decisions in regulated
  environments still require human approval," with self-driving labs operating at "Level 3-4" of
  automation with "human approval gates at critical decision points." **A direct fetch attempt
  against a guessed FDA.gov URL for this document returned HTTP 404** — the document's existence
  and content could not be independently confirmed here. Flagged [unverified] throughout; this is
  exactly the kind of claim that needs primary-source confirmation before it goes into any pitch
  material.
- What *is* well-grounded (via GLP's own structure, §3.1): the **Study Director requirement is a
  standing, structural regulatory demand for one named, accountable human per study.** This is
  independent of whether any AI-specific FDA guidance exists yet — it's been true of GLP since
  before AI was a consideration, and nothing found suggests it has been waived for automated
  systems. A "no human in the loop" framing (CONCEPT.md's own words, §3 and §5) is in direct
  tension with GLP eligibility as currently structured — not necessarily fatal (a human
  *supervising and accountable for* an autonomous system still satisfies the letter of a
  Study Director requirement), but a real design constraint that CONCEPT.md does not currently
  name.
- **21 CFR Part 11 is the one piece of this stack that is naturally automation-friendly.** Audit
  trails, timestamps, unique authentication, and immutable change logs are exactly what a
  well-built software system produces by default — arguably easier for an API-native, fully
  logged autonomous lab to satisfy convincingly than for a traditional paper-adjacent human lab.
  This is the one sub-component of "regulatory-grade" where CONCEPT.md's software-native approach
  is plausibly a genuine advantage rather than a structural handicap.

### 3.3 What gates pharma procurement, concretely [inferred from the above]

Two different tiers, not one bar:
1. **Discovery/screening-stage data** (hit identification, early SAR, non-GLP tox screening) does
   **not** require GLP/GMP — this is exactly the tier Chemify, RoboRXN, Strateos, and ECL already
   sell into today (consistent with W1/W2's existing finding that this market is real but entirely
   enterprise-sales-mediated, not API-self-serve). An autonomous lab plausibly can sell here today
   without any of the accreditation/regulatory apparatus in this file, **provided** the buyer
   trusts the data quality by some other means (which loops back to §8 — this is precisely where a
   per-run trust artifact would matter most, because no external accreditation covers this tier).
2. **Submission-grade data** (safety/tox studies supporting an IND/NDA, drug substance release
   testing) requires GLP and/or GMP, on top of a baseline of ISO 17025-equivalent measurement
   competence, and — per §3.2 — a named human Study Director. **No evidence found, anywhere in
   this research pass, of a remote/automated/non-institutional facility ever having produced
   GLP-accepted submission data.** This is a "not found" finding, consistent with (and now
   sharpening) SYNTHESIS.md §7's existing note that liability doctrine for non-institutional
   remote execution doesn't appear to exist in citable form yet.

## 4. Certified reference materials

### 4.1 What exists [confirmed for NIST; reported for others]

- **NIST** runs the **Standard Reference Materials (SRM) program** — per W6-reproducibility.md's
  existing (still valid) finding, "the largest integrated national measurement transfer system in
  the world." A January 2025 catalog exists (not readably fetched here — PDF parsing failed, see
  gaps). NIST's own pricing-policy page [confirmed, fetched directly] states prices are set by
  **cost recovery**: actual production cost plus overhead/surcharge, re-priced roughly every
  January and July as costs change — i.e., SRM pricing is NIST's internal cost structure passed
  through, not a market/value price.
- **LGC** (UK) — also a major CRM producer/distributor in its own right (separately from its
  AXIO PT business, §1) — portfolio described as **100,000+ products** in its own marketing copy.
  Quote-based, no public price list found.
- **NPL** (UK National Physical Laboratory) and **PTB** (Germany's Physikalisch-Technische
  Bundesanstalt) — named in the task as CRM producers; **not independently reached in this
  research pass** beyond confirming they are the UK/Germany national-metrology-institute
  counterparts to NIST (same role, different country) — no scale or pricing data gathered.

### 4.2 Price per unit / per run — not found [gap, routes tried]

**No concrete per-unit CRM price was obtained from any source, despite four distinct routes
tried:** NIST's SRM pricing-policy page (methodology only, no example prices), NIST's main SRM
landing page (directs to shop.nist.gov, no prices shown), a direct fetch of shop.nist.gov's
product-list page (returned only site footer/navigation, no catalog data — the real catalog is
almost certainly behind a JS-rendered search interface a static fetch can't reach), and LGC's
product pages (quote-gated, consistent with §1's finding that this entire industry doesn't publish
prices). This mirrors §1.3's and §2.2's findings almost exactly: **the entire trusted-measurement
supply chain — PT schemes, accreditation, and now reference materials — is quote-gated, not
list-priced, industry-wide.** That pattern, repeated three times independently, is itself a
finding worth treating as reasonably solid despite no single number being pinned down.

One indirect, non-quantitative data point: CAP's own materials (via the CASRAI guide, §1)
mention that some of its "accuracy-based" survey samples — e.g., ones requiring IRB-approved
dosing of real donors with vitamin D2 — are described as **"much more expensive to produce"**
than routine PT samples, without a number. This confirms wide within-category price variance
(matrix complexity and production method drive cost) but does not give a usable figure.

**What CONCEPT.md §6's "known-answer standard alongside every result" would concretely cost per
run therefore cannot be sourced from public pricing anywhere found.** The honest answer is: this
number needs a direct vendor quote (LGC, NIST, Merck/Sigma-Aldrich, or a comparable CRM reseller)
for the *specific* analyte/matrix this project would actually use — it is not obtainable by desk
research, the same conclusion W6 already reached for A2LA accreditation pricing and now confirmed
to generalize across this entire market.

## 5. Interlaboratory comparison / round-robin as a paid service

### 5.1 The mechanical distinction from routine PT/EQA [inferred from ASTM standard titles + description]

This is a real, underappreciated distinction the task is right to ask about separately from §1:

- **PT/EQA (§1)** checks an **already-operating lab's ongoing competence** against a method that
  already exists and is already standardized — it's recurring, subscription-based, and the
  question is "is this lab still good at the thing it claims to do."
- **Interlaboratory study / round-robin (ASTM's own terms: E1301 "Standard Guide for Proficiency
  Testing by Interlaboratory Comparisons" and D7778 "Standard Guide for Conducting an
  Interlaboratory Study to Determine the Precision of a Test Method")** is more often used to
  **establish or validate the method itself** — i.e., "if ten different competent labs all run
  this brand-new test method, how much do their answers legitimately vary just from normal
  measurement noise, independent of any lab being 'wrong'?" This is frequently a **one-time or
  occasional exercise** run when a method is being standardized or revised, not a recurring
  subscription product, though the statistical machinery (ISO 13528, robust stats) is shared with
  PT/EQA and ASTM's own E1301 explicitly cross-references proficiency testing.
- Practically: PT/EQA tells you about the **lab**; a round-robin/ILS tells you about the
  **method**. CONCEPT.md's problem (is *this specific run's result* trustworthy) is closer in
  spirit to neither — it's a third thing, per-invocation rather than per-lab or per-method (see
  §8).

### 5.2 Who runs them, and for whom [reported/confirmed, thin]

- **ASTM International**, Technical Committee **E36** (Accreditation and Certification), publishes
  the standard guides (E1301, D7778) that other bodies and companies follow to run their own
  interlaboratory studies — ASTM itself is a standards-setting body, not primarily a PT-scheme
  operator in the way LGC/CAP/Bio-Rad are. Cost of participating in an ASTM-guide-based ILS was
  **not found** — no rate card exists because these are typically organized ad hoc by whichever
  standards subcommittee or industry consortium needs the method validated, not sold as a
  standing commercial product.
- **VAMAS** (Versailles Project on Advanced Materials and Standards) — an international
  government-level collaboration (member states include the US, UK, Germany, France, Japan,
  Canada, and others) whose Technical Working Areas run "intercomparison" projects to build
  harmonized measurement/testing standards specifically to "support world trade in products
  dependent on advanced materials technologies." [confirmed, fetched directly from vamas.org,
  though page content was thin] Participation is described as "voluntary and open to those with
  the expertise and resources to perform the measurements" — i.e., participating labs contribute
  their own time/resources rather than paying a fee to a central operator; **funding/cost model
  beyond that was not found** on the page reached.
- **IUPAC** — named in the task as a body associated with interlaboratory/collaborative-trial
  method validation (this is accurate to IUPAC's real-world role in analytical chemistry method
  validation, per general domain knowledge) but **could not be independently confirmed here**: the
  specific IUPAC page targeted returned HTTP 404 on direct fetch, and no WebSearch budget remained
  to find the correct URL. Flagged as not reached, not as a negative finding.

### 5.3 Buyers [inferred]

Unlike PT/EQA (§1), where the buyer is unambiguously the individual operating lab paying an annual
fee to prove its own ongoing competence, the buyer of an interlaboratory study is typically **a
standards body, a regulator, an industry consortium, or a method's original developer** — i.e.,
whoever needs the method's precision/reproducibility characterized before it can be published as a
standard or accepted by a regulator. Participating labs mostly contribute in-kind (their own
analyst time and instrument time) rather than paying to join, which is the opposite direction of
money flow from PT/EQA. This was not found stated explicitly anywhere but follows directly from
how ASTM and VAMAS describe their own processes.

## 6. Israel specifics

### 6.1 ISRAC — Israel National Accreditation Authority [confirmed, fetched directly]

- Statutory corporation established under the **Israel Laboratory Accreditation Authority Law,
  1997**. Accredits both public- and private-sector calibration/testing labs and inspection
  bodies against ISO/IEC 17025, ISO 15189 (medical labs), ISO/IEC 17020 (inspection bodies), and
  ISO/IEC 17043 (PT providers themselves) — i.e., ISRAC is also the body that would accredit an
  Israeli PT provider, if one applied.
  - Signed the **ILAC Mutual Recognition Arrangement in 2001**, meaning ISRAC-accredited results
    are meant to carry international standing, not just domestic.
- **Application/examination fee: 1,500 NIS (roughly USD 400)**, covering initial document review
  plus three hours of consultation time with the relevant department head to clarify requirements.
- **Timeline: "several months to over a year"** depending on scope and the applicant's starting
  quality-system maturity — ISRAC's own stated range, consistent with the international pattern
  found in §2.2.
- ISRAC is **explicitly barred from providing implementation consulting** at any stage — it will
  clarify what's required and assess whether a proposed approach meets the standard, but won't
  advise on *how* to build the quality system. This means the real cost driver (building an
  ISO 17025-conformant QMS) has to be sourced elsewhere (internal effort or a paid consultant),
  same gap as found internationally in §2.2.
- No information found, on the pages reached, specifically addressing automated, robotic, or
  remote laboratories — ISRAC's process appears to be the generic ISO 17025 process with no
  Israel-specific carve-out or barrier found either way.

### 6.2 INPL — National Physical Laboratory of Israel [reported for most detail; primary source blocked]

- Israel's national metrology institute, founded **1951** by Harry Zvi Tabor, under the
  **Ministry of Economy and Industry**. Holds Israel's national measurement standards for **time,
  mass, pressure/vacuum, and electrical resistance/capacitance** specifically (a narrower set of
  base quantities than, say, NIST's full scope).
  [confirmed for founding/ministry/scope, from search-summary of Wikipedia + gov.il metadata; the
  gov.il primary page itself returned HTTP 403 on direct fetch and was not independently read]
- Member of **BIPM** and party to the **CIPM Mutual Recognition Arrangement since October 2003** —
  i.e., Israel's core measurement standards are internationally traceable via INPL, same
  architecture as every other national metrology institute.
- **Reported (not independently confirmed via primary source) to "organize inter-laboratory
  comparisons in Israel (proficiency tests) in various fields of measurement, calibration and
  testing."** This is the single most relevant fact to this file's purpose — it suggests INPL
  itself acts as Israel's domestic PT/interlab coordinator, filling a role that LGC/CAP/Bio-Rad
  fill commercially elsewhere — but this could not be verified against INPL's own site (blocked)
  or cross-checked against a second independent source given remaining budget. Flagged
  [unverified] pending direct confirmation.

### 6.3 No standalone Israeli commercial PT provider found [gap, consistent with existing research]

No Israeli company or lab analogous in scale to LGC/AXIO, CAP, Bio-Rad EQAS, or RIQAS was found —
INPL's apparent role (§6.2) looks like a **national-lab-coordinated function**, not a commercial
EQA business. This is consistent with, and extends, SYNTHESIS.md §8's existing finding that "no
Israeli self-driving-lab academic group or startup was found, in English or Hebrew search": the
same emptiness now also appears to apply to Israel's trust/PT infrastructure specifically, not
just to self-driving labs. If accurate, this cuts two ways for the plan — less local competition
in trust-infrastructure-as-a-service, but also no local PT scheme to enroll in for Israel-specific
regulatory credibility; a lab based in Israel would likely need to enroll in an international
scheme (LGC, Bio-Rad, etc.) directly rather than a domestic one for most analytes.

---

## 7. Verdict on "nobody sells reproducibility"

**The general claim, as written in CONCEPT.md §5 ("the field is genuinely starving for this and
nobody sells it") and SYNTHESIS.md §6 ("nobody sells it... the most defensible, least-contested
part of the whole thesis"), is wrong.** An entire, mature, institutionalized industry sells
exactly the mechanism CONCEPT.md §6 describes — distribute the same sample to many independent
labs, collect blind results, compute a consensus value with robust statistics, score each lab's
agreement with it (z-scores, zeta scores, Youden plots), and repeat on a fixed cadence, as a paid,
recurring product. This is **proficiency testing / external quality assessment**, and by scale
alone it is not a niche: **~USD 1.4–1.5 billion/year globally in 2024** (§1.4), RIQAS alone
enrolls **85,000+ labs in 145+ countries**, CAP Surveys has run continuously since the 1940s, and
it is a **mandatory regulatory requirement**, not an optional nicety, in clinical labs (CLIA),
environmental labs (EPA's DMR-QA program, administered by ERA/Waters — §1.3), and food-safety labs
worldwide. Layer on top of that: ISO/IEC 17025 accreditation (§2) is a standing institutional
attestation of measurement trustworthiness, sold/audited for decades by A2LA, UKAS, ISRAC, and
peers; certified reference materials (§4) are literally "known-answer standards," sold by NIST,
LGC, NPL, and PTB since the mid-20th century; GLP/GMP/21 CFR Part 11 (§3) is the regulatory-grade
layer that determines whether pharma and regulators accept the data at all. None of this is
new, hidden, or small. **W6-reproducibility.md and SYNTHESIS.md §6 reached their "nobody sells
this" conclusion because they searched academic replication programs (RP:CB), prediction markets
(DARPA SCORE), and within-lab traceability tools (Riffyn) — and never looked at the proficiency
testing / accreditation / metrology industry at all.** That is a real, material search gap, now
closed.

**The narrow reading survives, though, and it is the operative one.** Nobody found in this
research sells: an on-demand, per-run, machine-readable attestation, delivered synchronously with
the measurement itself, to an arbitrary external caller (an AI agent, not an enrolled member lab),
covering the specific novel protocol/analyte an autonomous lab might run, priced and ordered
through a public API rather than a quote-gated relationship. That precise product — not
"reproducibility" or "trust" in general, but *real-time, per-invocation, machine-native trust
attestation* — has no existing seller found anywhere in this pass. Size it separately from the
PT/EQA industry: it's currently a $0 market because nobody's building it, which is either a red
flag (why hasn't a $1.5B/year industry with every incentive already built this) or the actual
opportunity (because the incumbents' entire business model — human-mediated, quarterly,
subscription, quote-priced — structurally can't produce it without rebuilding themselves from
scratch, and don't have to unless someone forces the comparison, per §8).

**Verdict, stated plainly: reproducibility/cross-lab trust is a large, old, mature commercial
market, not a greenfield. What is still a greenfield is compressing that market's exact
statistical machinery down to per-run, real-time, API-native delivery.** Both CONCEPT.md and
SYNTHESIS.md need to stop saying "nobody sells reproducibility" — it invites easy, correct
rebuttal from anyone who has worked in a clinical, environmental, or metrology lab — and start
saying something closer to the sentence above.

## 8. What proficiency testing does not do

PT/EQA answers a **population-level, periodic, per-method** question: "is this lab, in general,
still competent at this specific measurement?" CONCEPT.md §6 needs the answer to a different
question: "is this specific result, from this specific run, right now, trustworthy?" These are not
the same question at different scales — they're structurally different questions, and PT cannot
be squeezed into answering the second one. Concretely, six gaps:

| Gap | PT/EQA, as found | What an API-driven autonomous lab needs |
|---|---|---|
| **Cadence** | Quarterly is typical; some schemes monthly (ERA), some as sparse as 2x/year (CAP's stated minimum for non-regulated analytes) | Per-invocation — potentially thousands of runs/day, each needing its own trust signal |
| **Granularity** | Certifies a lab-method pair ("this lab is competent at serum glucose") | Certifies nothing about *today's specific instrument state, reagent lot, or calibration drift* — exactly the gap W6 already flagged for NIST traceability generally, and it applies identically to PT |
| **Latency** | Sample ships (physical mail, days) → analyzed → submitted by a deadline (weeks) → scored and reported back on the provider's schedule. ERA's own headline 2020s-era improvement was cutting report turnaround to "within two business days of a study close" — meaning it was *much* slower before that was considered an achievement. | A trust signal attached to the same API response as the measurement — seconds, not weeks |
| **Human mediation** | A person receives the sample, a person runs it "using routine methods, staff, and equipment" (CAP's own language), a person submits the result, a person reads the report and files corrective action | Machine-to-machine; no human in the loop by CONCEPT.md's own design (§3) |
| **Coverage** | Only the analytes/methods a scheme provider has chosen to offer — food, clinical, environmental, and a shrinking list of standard industrial analytes are well covered; novel electrochemistry protocols, custom automated-synthesis outputs, and similar are not, so far as this research found | Whatever an agent asks for, including genuinely novel protocol/analyte combinations with no existing scheme |
| **Output form** | A quarterly PDF/portal report about the lab's general standing | A signed, machine-readable artifact attached to one specific result object |

**Restated as the sharpest version of the gap:** PT/EQA is a slow, periodic, population-level
statistical instrument for keeping human-paced labs honest over quarters and years. It was
designed decades before anyone needed a trust signal that could travel with a single HTTP
response. Nothing found in this research — not PT/EQA, not ISO 17025 (§2, itself a periodic
audit), not CRMs (§4, a component you could use *within* a per-run check but that nobody currently
packages that way) — closes this specific gap today. This is the real, narrower, still-open
opportunity: not "build trust from nothing," but "take the same primitives (consensus values,
z/zeta-scores, reference standards, drift monitoring) these industries already validated over
decades and re-architect their *delivery cadence and interface* for a caller that can't wait a
quarter and isn't a human reading a PDF."

## 9. The regulatory ceiling

**Short answer: yes for discovery-stage data, today, without any of this file's apparatus — that
market already exists and is being served (Chemify, RoboRXN, Strateos, ECL, per W1/W2). No for
submission-grade data, and nobody has evidently done it yet from a remote/automated starting
point, and the path is not mapped by any regulator found.**

| Tier | Minimum bar | Cost | Timeline | Evidence anyone's done it remotely/autonomously |
|---|---|---|---|---|
| **Discovery/screening data**, sold to pharma for internal use, not a regulatory filing | None of this file's apparatus, strictly speaking — buyer trust is currently substituted by enterprise sales relationships and account management (W1/W2's existing finding) | $0 incremental | Immediate | Yes — this is the current market, already proven |
| **"We take quality seriously" credibility layer**, short of formal accreditation | Internal QMS + PT enrollment (§1) + CRM use (§4), no third-party accreditation | Quote-gated, not found (§1.3, §4.2) | Ongoing subscription, no fixed timeline | Not found either way |
| **ISO/IEC 17025 accreditation** — the general "this measurement process is trustworthy" bar | Accreditation-body fee (~$3–10k US ballpark, or 1,500 NIS/~$400 in Israel, per §2.2) **plus** an unquantified, likely larger internal QMS build cost | 3–6 months (existing QMS) to 9–18 months (standing start) | **No confirmed case found of a cloud/automated lab achieving this** (§2.4) — the single highest-value open question this file identifies | 
| **GLP** — required for nonclinical safety/tox data supporting a submission | ISO 17025-equivalent competence **plus** a named human Study Director with overall accountability **plus** Compliance-Monitoring-Program registration/inspection | Not found | Not found | **No evidence found, anywhere, of a remote/non-institutional facility producing GLP-accepted data** |
| **GMP** — required for drug substance/product manufacturing data | Full validated manufacturing quality system, batch records, etc. (not researched in depth here — flagged as a separate, higher bar than GLP, out of scope for this pass beyond noting its existence) | Not found | Not found | Not researched |

Three findings worth pulling out individually:

1. **The "no human in the loop" framing in CONCEPT.md §3/§5 is in direct tension with GLP's Study
   Director requirement** (§3.2–3.3) — not fatal (a human can be accountable *for* an automated
   system without being *in* every loop iteration), but currently unaddressed in CONCEPT.md, and
   worth naming explicitly rather than leaving implicit.
2. **21 CFR Part 11 (audit trails, e-signatures, timestamps) is the one regulatory-grade
   requirement that a software-native, fully-logged autonomous lab is naturally well-positioned
   for** — arguably better positioned than a legacy human-paced lab retrofitting compliance onto
   paper-adjacent workflows. This is a genuine, specific point in the plan's favor and should be
   said explicitly.
3. **No FDA guidance was found that names self-driving/autonomous labs at all** (§3.2, flagged
   [unverified] pending primary-source confirmation) — meaning the regulatory ceiling for this
   exact business model is currently *undefined*, not merely *high*. That is a materially
   different risk to carry into planning: "expensive but the path is known" (true of GLP for a
   conventional CRO) versus "the path itself doesn't exist yet and nobody has tested it with a
   regulator" (the apparent status here). This raises, rather than resolves, one of SYNTHESIS.md
   §11's own open questions (item 5: liability allocation for non-institutional remote execution)
   — the regulatory-acceptance question and the liability question look like the same underlying
   gap seen from two angles.

**Bottom line for the plan:** the regulatory ceiling does not block this project from having
paying customers — it blocks this project from selling into *regulated, submission-grade* use
cases without a real accreditation program of its own (time and cost both currently unquantified
precisely, but plausibly 6–18+ months and a genuinely material internal build once QMS,
consultant, and accreditation fees are all counted). That should be an explicit later-stage
milestone in RESEARCH-PLAN.md, not an assumption embedded silently in "pharma will buy this."

## 10. Cost of trust per run

**No industry benchmark for this exact number was found — it does not appear to exist publicly
anywhere, because nobody sells "one run's worth of trust" as a line item (§8: the whole industry
sells lab-level or method-level trust, not per-run trust).** Two adjacent, real numbers exist but
both answer a different question:

- RP:CB (already in W6-reproducibility.md): **$52,000–75,000 to independently replicate one
  published paper** (multiple experiments), ~25% of the original study's cost. This is "redo
  someone else's whole study," an order of magnitude bigger and slower than "attach a QC package
  to one API-served measurement."
- RPHB (already in W6): **~$3,000 per replication** in a cheap-to-rerun domain (health
  behavior/psychology). Same category mismatch — still a whole-study replication, not a per-run
  QC overhead.

Neither is usable as-is. Building a bottom-up estimate instead, directly from the components
CONCEPT.md §6 itself names (controls, known-answer standards run alongside, blanks, drift logs),
labeled clearly as **[inferred] — reasoned from structure, not sourced from a benchmark**:

| Component | What it costs, structurally |
|---|---|
| The measurement itself | 1x baseline marginal cost (consumables + instrument time for one run) |
| A blank (confirms no contamination/background signal) | +1x — effectively a second run |
| A control/duplicate (confirms precision) | +1x — a third run |
| A certified reference standard run alongside (confirms accuracy against a known answer) | +1x run cost, **plus** the amortized cost of the CRM unit itself consumed (unpriced — §4.2) |
| Drift logging (instrument state, calibration history, reagent lot tracking) | Near-zero marginal cost per run *if* instrumented from day one (it's a software/telemetry problem); real but one-time fixed cost to build the logging pipeline at all |

**Rough order of magnitude: a "trustworthy" run costs approximately 3–4x the marginal cost of a
bare, uncontrolled measurement** (the result, plus a blank, plus a control, plus a reference
standard), before amortizing the CRM unit's own purchase price (unknown, §4.2) or any
periodic external PT-scheme-equivalent check (unknown, §1.3) across runs. This 3–4x multiplier is
**not benchmarked against any real lab's actual QC overhead ratio** — that would be the natural
next number to chase (analytical-chemistry QA/QC cost-of-quality literature plausibly has
published overhead percentages, e.g. from EPA-method-compliant environmental labs that already run
blanks/duplicates/controls on every batch by regulatory requirement) but was not reached in this
pass given remaining budget. Treat the 3–4x figure as a structurally-reasoned starting point for a
pricing model, not a validated number — the single most useful next step to firm this up would be
either a direct quote from a CRM vendor for a specific analyte, or a conversation with a working
analytical chemist about actual QC-to-sample run ratios in their lab (the same "ask a scientist,
not the internet" pattern SYNTHESIS.md §11 already identified as the right move for several other
open questions in this project).

## 11. What this means for the plan

**"Trust is the actual product" (CONCEPT.md §6) survives this research, but the specific claim
underneath it — "nobody sells reproducibility" — does not, and the pitch needs to change shape,
not disappear.**

1. **Drop "nobody sells reproducibility" as a standalone claim.** It is checkable, and checks out
   false, by anyone who has worked adjacent to a clinical lab, an environmental lab, or a
   metrology institute — which plausibly includes the professor this project is about to meet, any
   life-sciences investor, and any regulatory consultant. Saying it invites an easy, credible
   rebuttal that costs credibility on everything else in the pitch.
2. **Replace it with the narrower, still-true, still-defensible claim (§7–§8): a large, mature
   industry sells lab-level and method-level trust, on a quarterly/human-mediated/quote-priced
   basis; nobody sells per-run, real-time, machine-readable trust attestation, delivered as a
   native part of an API response.** That's a smaller claim, but it's the one that's actually
   true, and it's more specific and more convincing for being smaller — it names precisely what's
   missing (cadence and interface) rather than claiming a whole field is empty (it isn't).
3. **This project is not just a competitor to the trust industry — it is plausibly also a
   customer of it**, at least at first. Buying PT-scheme enrollment (§1) for whatever analytes it
   runs, buying CRMs (§4) to run alongside results, and eventually pursuing its own ISO 17025
   accreditation (§2) for its methods are all real, not-yet-modeled cost and time commitments —
   quote-gated and currently unpriced in this repo (§1.3, §2.2, §4.2 all converge on "contact
   vendor directly"). RESEARCH-PLAN's cost model should carry a line item for this, not assume
   trust is purely a software layer built for free on top of raw measurements.
4. **The regulatory ceiling (§9) is a separate, real constraint from the trust-product question,
   and should be tracked separately.** Discovery-stage sales need none of this file's apparatus
   and can start immediately (consistent with how Chemify/RoboRXN/Strateos already operate).
   Submission-grade sales to pharma are gated behind accreditation, likely GLP, and a named human
   Study Director — nobody has evidently done this from a remote/automated starting point, and no
   regulator appears to have even defined the path yet. That should be an explicit, late-stage
   milestone in RESEARCH-PLAN.md, not folded silently into "and then pharma buys it."
5. **The strongest concrete product idea to fall out of this research pass**: build the per-run
   attestation object first — the thing genuinely nobody sells — using the *statistical language*
   this whole industry already agrees on (z-scores, zeta-scores, consensus values, Youden-style
   paired-sample bias/precision separation) so that a result from this project's lab is
   *legible to, and comparable against, existing PT/EQA infrastructure* rather than inventing a
   parallel, incompatible trust vocabulary. That compatibility is free credibility with exactly
   the audience (regulators, pharma QA departments, working scientists) who already trust the
   existing system and would otherwise have to be sold on a brand-new one from zero.

**Restated one more time, plainly: this is not "nobody sells trust, we will invent it." It is "an
entire industry sells trust, slowly and by the lab, and nobody has compressed it to the speed of
an API call — that compression, not the underlying statistical idea, is the product."** That is a
harder sentence to say in one line, but it is the one this research supports, and it is still,
on this file's own reading, the most defensible piece of the whole thesis — just not for the
reason originally written down.

---

## 12. Corrections to existing research

1. **W6-reproducibility.md's core question ("does anyone currently sell reproducibility as a
   service?") was answered "no" using a search that never included proficiency testing/EQA, ISO
   17025 accreditation, GLP/GMP, or certified reference materials.** Its specific findings about
   RP:CB, DARPA Replication Markets, NIST SRM traceability (single-instrument, not cross-lab), and
   Riffyn remain accurate and useful as far as they go — none of them are contradicted here. But
   the file's synthesis paragraph ("nobody has packaged 'independently reproduced, here's the
   trace' as a standing API product") is only true for the specific bespoke-replication framing it
   tested, and reads, uncorrected, as though it covers the whole space of "selling trust in a
   measurement." It doesn't. **Recommend W6 be updated to explicitly scope its "nobody sells this"
   conclusion to bespoke academic-style replication, and to cross-reference this file for the
   PT/EQA industry it missed.**
2. **SYNTHESIS.md §6 states the reproducibility gap is "the most defensible, least-contested part
   of the whole thesis" and "the part of the plan requiring the least new invention."** Both need
   qualification, not deletion: it is contested, by a ~$1.4–1.5B/year, decades-old industry (§7) —
   just not contested in the narrow form SYNTHESIS described (real-time, per-run, API-native
   delivery, §8). And it requires *more* invention than "declare it, version it, monitor it"
   (CONCEPT.md §5's language for config drift) implies — specifically, the work of compressing an
   industry's existing quarterly/cohort-level statistical machinery into a per-invocation,
   machine-readable cadence is a genuine, unsolved design problem, not a checklist item.
   **Recommend rewording SYNTHESIS.md §6 to reflect §7–§8 of this file.**
3. **CONCEPT.md §5's sentence "That last one points at something the field is genuinely starving
   for and nobody sells"** (referring to independent replication/quorum, in the context of a
   distributed-systems analogy) **is the specific sentence this file was commissioned to test.
   Verdict: false as written; true only under the narrow reading in §7.** Recommend rewriting to
   name the actual gap (real-time, machine-readable, per-invocation trust attestation) rather than
   "independent replication" or "reproducibility" unqualified, both of which name a mature,
   commercially served market.
4. **CONCEPT.md §6's proposed product is, component by component, a compressed/accelerated
   version of infrastructure that already exists**, not a novel invention: "known-answer
   standards run alongside" = certified reference materials (§4); "controls" and "blanks" =
   standard PT/EQA and analytical-QC practice (§1, §10); "instrument drift logs" = exactly what
   ISO 17025's calibration/traceability records already require, just not delivered per-run
   (§2, §8); "machine-readable trace of what actually happened" = the one genuinely new piece,
   because nothing found packages any of the above as a real-time API artifact. **This is not a
   flaw in the idea** — recombining validated trust primitives at a new time granularity for a new
   kind of buyer is a legitimate, specific product. But CONCEPT.md currently reads as though the
   components themselves are the innovation, when the research says the *compression and
   delivery format* is the innovation. Recommend making that distinction explicit in the text.
5. **No file anywhere in `/research` prior to this one appears to have looked at ISO 17025, GLP/
   GMP/21 CFR Part 11, CRM vendors, or ASTM/VAMAS/IUPAC interlaboratory programs at all** — this
   wasn't a thin pass, it was an absent one. RESEARCH-PLAN.md's kill-question framework currently
   folds "can we produce trustworthy data" into K1 (demand) and the W6 reproducibility question;
   given §9's finding that the regulatory ceiling is a separate, largely undefined gate with its
   own cost/timeline (accreditation, possibly GLP, a named human Study Director), **recommend
   RESEARCH-PLAN.md add accreditation/regulatory-ceiling as an explicit standalone item**, since
   it can independently block a specific customer segment (submission-grade pharma buyers)
   regardless of how K1 and the reproducibility questions resolve.
6. **Minor: SYNTHESIS.md §6 cites Riffyn's 2022 acquisition by Siemens as evidence the closest
   commercial candidate for cross-lab trust "got acquired away from it."** Nothing found in this
   pass contradicts that, but it's worth noting Riffyn was always scoped to *within-lab*
   traceability (per W6's own description), not cross-lab PT/EQA — so its acquisition is evidence
   about the traceability-tooling market specifically, not evidence about the much larger PT/EQA
   market this file covers, which was never in Riffyn's category to begin with. SYNTHESIS.md's
   point stands but should not be read as covering the ground this file covers.

---

## 13. Coverage and gaps

### Reached in reasonable depth

- PT/EQA mechanics and statistical machinery (z, z', zeta, En, Youden plots, robust statistics) —
  corroborated across multiple independent secondary sources, though not read from ISO 13528's own
  primary text (paywalled).
- Scale figures for LGC/AXIO, CAP Surveys, RIQAS/Randox, Bio-Rad EQAS, ERA/Waters.
- Global PT/EQA market size (~$1.4–1.5B, 2024, converging across 4+ independent market-research
  firms).
- ISO/IEC 17025 structure, timeline ranges, accreditors (A2LA/UKAS/ISRAC/ANAB), ILAC MRA.
- ISRAC specifics: fee (1,500 NIS), timeline, scope, consulting restriction — fetched directly
  from the primary source.
- GLP/GMP/21 CFR Part 11/ALCOA+ conceptual framework and the Study Director requirement.
- INPL's identity, founding, ministry, scope, and BIPM/CIPM status.
- Direct checks of Emerald Cloud Lab's and Strateos's own sites for accreditation claims (negative
  result on Strateos, confirmed by full-text review; ECL's specific FAQ page not reached).

### Not reached, or found but not confirmed — named explicitly, per task instructions

- **Per-lab annual cost for any specific PT scheme** (LGC/AXIO, CAP, Bio-Rad EQAS, RIQAS, FAPAS,
  ERA) — every provider quote-gates pricing; no rate card found despite direct fetch attempts.
  This is presented in the body as a finding (quote-gating is industry-wide), not just a gap.
- **FAPAS direct data** — fapas.com returned HTTP 403 on fetch. **IUPAC interlaboratory-study
  program specifics** — iupac.org page guessed returned HTTP 404; correct URL not found (no
  remaining search budget). Both flagged not reached, not as negative findings.
- **Definitive yes/no on whether any cloud/automated lab has ever held ISO 17025 accreditation** —
  checked ECL's and Strateos's own marketing sites (no mention found) but did **not** cross-check
  A2LA/UKAS/ANAB's public accredited-laboratory directories by organization name, which is the
  authoritative way to close this. **Flagged as the single highest-value specific follow-up this
  file identifies** — a directory search, not a general web search, is the right next tool.
- **Concrete per-unit price for any certified reference material** (NIST SRM, LGC, NPL, PTB) —
  four routes tried (pricing-policy page, SRM landing page, shop.nist.gov direct fetch, LGC product
  pages), all quote-gated or JS-rendered beyond static fetch's reach. NPL and PTB were not
  independently reached at all beyond confirming their existence/role.
- **Full 21 CFR Part 58 regulatory text** — ecfr.gov's fetch was redirected by bot-detection to an
  "unblock" interstitial page; Cornell LII returned only a table of contents, not section text.
  Relied on a Wikipedia-level secondary summary for GLP mechanics instead of primary regulatory
  text; the Study Director requirement is described accurately at a high level in this file but
  not quoted verbatim from the CFR.
- **The FDA/EMA "Guiding Principles of Good AI Practice in Drug Development" (cited by one
  secondary industry-blog source as dated January 2026)** — a direct fetch against a guessed
  FDA.gov URL returned HTTP 404; existence and content **not independently confirmed against a
  primary regulatory source**. Flagged [unverified] everywhere it's mentioned in this file —
  treat with real caution before citing externally.
- **All-in real-world cost of achieving ISO 17025** (consultant + internal QMS build + accreditation
  fees + corrective actions, combined) — every source found gives only the accreditation body's
  own direct fee, never the full cost a lab actually pays. Generalizes a gap RESEARCH-PLAN/W6
  already flagged specifically for A2LA to the whole accreditation industry.
- **VAMAS/ASTM/IUPAC funding models** — identified mechanism and purpose (method validation,
  largely in-kind participation) but not confirmed money flow beyond that inference.
- **Israel:** INPL's own gov.il services page returned HTTP 403 on direct fetch; its
  interlab-comparison role (§6.2) rests on a secondary search-summary characterization, not a
  primary-source read, and is flagged [unverified] pending direct confirmation. Whether any
  Israel-based *commercial* PT provider exists beyond INPL's own coordinating function was not
  conclusively ruled out, only not found.
- **Cost-of-quality / QC overhead benchmark** for §10's "3–4x" estimate — not sourced from any
  real lab's published overhead ratio; flagged throughout as [inferred] from CONCEPT.md's own
  described components, not from an industry benchmark. The natural next source to try would be
  EPA-method environmental-lab QA/QC literature (blanks/duplicates/controls are already mandatory
  per batch under many EPA methods, so a real ratio plausibly exists in print) or a direct
  conversation with a working analytical chemist.
- Two PDF primary sources (Eurachem's PT evaluation leaflet, ISRAC's English accreditation-process
  PDF) could not be parsed by the fetch tool in this environment (returned raw
  binary/encoding-error responses both times) — content in this file attributed to those documents
  is instead sourced from secondary summaries and clearly marked [reported], not [confirmed].

### Tool budget note

Used 13 WebSearch calls against an instructed ~12-call budget (one over, spent on the Israel and
GLP/FDA regulatory items judged highest-value against the task's own priority ordering). All
research after that point relied on WebFetch against URLs already surfaced by then, consistent
with the instruction to prefer WebFetch against known URLs. No sub-agents were spawned.

---

## Sources

All accessed 2026-09-09. Marked (fetch failed) where the tool could not retrieve usable content —
listed anyway per task instructions ("not found + routes tried is valuable").

**Proficiency testing / EQA mechanics and statistics**
- [Eurachem — Understanding PT Performance Assessment](https://www.eurachem.org/images/stories/leaflets/pt/pt_perf_assmnt/PT_Understand_Evaluation_V1_EN.pdf) (fetch failed — PDF not parseable by tool; content in this file is secondary-sourced, not from this document directly)
- [ISO 13528:2015/2022 sample text via iTeh standards store](https://cdn.standards.iteh.ai/samples/78879/63a7d287acda4f4fad482b038a6b75d3/ISO-13528-2022.pdf) (found via search, not independently fetched)
- [Z-Score in Proficiency Testing: Understanding ISO 13528 — Shapypro](https://shapypro.com/z-score-proficiency-testing-iso-13528/)
- [Proficiency z/z'/zeta Scores (ISO 13528) Calculator — Metricgate](https://metricgate.com/docs/proficiency-z-score-zeta-score-iso13528/)
- [Passing the Test: Understanding Proficiency Testing — Spectroscopy Online](https://www.spectroscopyonline.com/view/passing-the-test-understanding-proficiency-testing)
- [ISO 13528:2015 — Bioblast/Oroboros wiki](https://wiki.oroboros.at/index.php/ISO_13528:2015_Statistical_methods_for_use_in_proficiency_testing_by_interlaboratory_comparison)
- [LGC General Protocol Issue 8 (PT protocol)](https://www.lgcstandards.com/medias/sys_master/root/h63/hb4/9252640849950/PT-protocol-issue-8.pdf) (found via search, not independently fetched)
- [Fera/FAPAS Protocol for Proficiency Testing Schemes](https://fapas.com/sites/default/files/2017-05/FeraPTSprotocol_pt1_common.pdf) (found via search, not independently fetched)

**PT/EQA providers and scale**
- [LGC AXIO Proficiency Testing — LGC Standards](https://www.lgcstandards.com/PT/en/Proficiency-Testing/cat/280731)
- [LGC AXIO Proficiency Testing 2026 Catalogue](https://online.flippingbook.com/view/677027183/)
- [CAP Proficiency Testing Explained — CASRAI](https://casrai.org/guides/cap-proficiency-testing) (fetched directly)
- [CAP Proficiency Testing — cap.org](https://www.cap.org/laboratory-improvement/proficiency-testing) (fetched directly; page had little detail)
- [RIQAS Proficiency Testing Scheme — Randox](https://randox.com/core-disciplines/external-quality-assessment/riqas-external-quality-assessment)
- [Laboratory Proficiency Testing — Bio-Rad](https://www.bio-rad.com/en-us/a/qm/proficiency-testing-eqas)
- [Waters Corporation to Acquire Environmental Resource Associates (ERA)](https://ir.waters.com/newsroom/press-release-details/2006/Waters-Corporation-to-Acquire-Environmental-Resource-Associates-Inc-ERA-Leader-in-Environmental-Laboratory-Proficiency-Testing/default.aspx)
- [ERA Significantly Accelerates PT Turnaround Time — SelectScience](https://www.selectscience.net/article/waters-environmental-resource-associates-era-significantly-accelerates-turnaround-time-for-proficiency-testing-results)
- [fapas.com](https://fapas.com/) (fetch failed — HTTP 403)

**PT/EQA market size**
- [Laboratory Proficiency Testing Market — Grand View Research](https://www.grandviewresearch.com/industry-analysis/laboratory-proficiency-testing-market)
- [Laboratory Proficiency Testing Market — GMInsights](https://www.gminsights.com/industry-analysis/laboratory-proficiency-testing-market)
- [Laboratory Proficiency Testing Market — MarketsandMarkets](https://www.marketsandmarkets.com/Market-Reports/laboratory-proficiency-testing-market-144227949.html)
- [Laboratory Proficiency Testing Market — IMARC Group](https://www.imarcgroup.com/laboratory-proficiency-testing-market)
- [Laboratory Proficiency Testing Market — Kings Research](https://www.kingsresearch.com/report/laboratory-proficiency-testing-market-2738)

**ISO/IEC 17025 and accreditation bodies**
- [ISO/IEC 17025 — Wikipedia](https://en.wikipedia.org/wiki/ISO/IEC_17025) (fetched directly)
- [A2LA Accreditation: A Procurement Guide — CASRAI](https://casrai.org/guides/a2la-accreditation) (fetched directly)
- [A2LA — Frequently Asked Questions](https://a2la.org/faq/)
- [How Much Does ISO 17025 Accreditation Cost? — RJ Quality Consulting](https://rjqualityconsulting.com/iso-17025-accreditation-cost/)
- [ISO 17025 Certification: Cost, Timeline & Step-by-Step Process — Care Europe](https://care-europe.com/blog/iso-17025-certification-cost-timeline-process/)
- [ISO 17025 Explained — Anacruses](https://anacruses.co.uk/insights/iso-17025-laboratory-accreditation-explained/)
- [ISO/IEC 17043 — Wikipedia](https://en.wikipedia.org/wiki/ISO/IEC_17043) (fetch failed — HTTP 404)

**ISRAC (Israel)**
- [ISRAC and its Accreditation Process (English PDF)](https://www.israc.gov.il/_Uploads/dbsAttachedFiles/1-611002E(1).pdf) (fetch failed — PDF not parseable by tool)
- [ISRAC — About](https://www.israc.gov.il/?CategoryID=174) (fetched directly)
- [ISRAC — Testing Laboratory Accreditation (ISO/IEC 17025)](https://www.israc.gov.il/?CategoryID=222&ArticleID=328) (fetched directly — source of the 1,500 NIS fee figure)
- [ISRAC testing labs standard doc](https://www.israc.gov.il/_Uploads/dbsLabs/AK0078-15.pdf) (found via search, not independently fetched)

**INPL and Israel general**
- [National Physical Laboratory (Israel) — Wikipedia](https://en.wikipedia.org/wiki/National_Physical_Laboratory_(Israel))
- [The National Physical Laboratory — Israel Ministry of Economy and Industry](https://www.gov.il/en/departments/units/national-physical-laboratory) (fetch failed — HTTP 403)
- [Israel — BIPM](https://www.bipm.org/en/countries/il)

**GLP / GMP / 21 CFR Part 11 / ALCOA+ / FDA-AI**
- [Good Laboratory Practice — Wikipedia](https://en.wikipedia.org/wiki/Good_laboratory_practice) (fetched directly)
- [21 CFR Part 58 — Cornell LII](https://www.law.cornell.edu/cfr/text/21/part-58) (fetched directly — table of contents only, not full section text)
- [21 CFR Part 58 — eCFR](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-58) (fetch failed — bot-detection redirect)
- [What is ALCOA+? — Labguru](https://www.labguru.com/glossary/alcoa)
- [ALCOA & ALCOA+ Principles Explained — TotalLab](https://totallab.com/resources/alcoa-principles/)
- [21 CFR Part 11 Compliance for AI Systems — IntuitionLabs](https://intuitionlabs.ai/articles/21-cfr-part-11-compliance-ai-systems)
- [Self-Driving Labs in 2026: What Actually Works vs. What's Still Hype — QPillars](https://qpillars.com/blog/self-driving-labs-2026-what-works-vs-hype) (source of the [unverified] FDA/EMA Jan-2026 guiding-principles claim and "Level 3-4" characterization — not independently confirmed against a primary regulator source)
- [FDA — Artificial Intelligence in Drug Development](https://www.fda.gov/science-research/artificial-intelligence-and-medical-products/artificial-intelligence-drug-development) (fetch failed — HTTP 404 on this specific URL)

**Autonomous/self-driving labs and NIST**
- [NIST — Autonomous Laboratories](https://www.nist.gov/autonomous-laboratories) (fetched directly)
- [NIST — How Robots Could Teach Us to Trust AI (blog)](https://www.nist.gov/blogs/taking-measure/how-robots-could-teach-us-trust-ai) (fetched directly)
- [Autonomous 'self-driving' laboratories: a review of technology and policy implications — Royal Society Open Science](https://royalsocietypublishing.org/rsos/article/12/7/250646/235354/Autonomous-self-driving-laboratories-a-review-of)
- [Emerald Cloud Lab](https://www.emeraldcloudlab.com/) / [FAQ page guess](https://www.emeraldcloudlab.com/faq) (fetch failed — HTTP 404 on the guessed FAQ URL)
- [Strateos](https://strateos.com/) (fetched directly, full text reviewed — no accreditation claims found)
- [Emerald Cloud Lab — Wikipedia](https://en.wikipedia.org/wiki/Emerald_Cloud_Lab)

**Certified reference materials**
- [NIST — Standard Reference Materials Pricing Policy](https://www.nist.gov/srm/ordering-policies-and-pricing/pricing-policy) (fetched directly — methodology only, no example prices)
- [NIST — Standard Reference Materials (main page)](https://www.nist.gov/srm) (fetched directly — no prices shown)
- [NIST Store product list](https://shop.nist.gov/ccrz__ProductList) (fetched directly — footer/navigation only, catalog not reached)
- [LGC Standards — Certified Reference Materials](https://www.lgcstandards.com/US/en/Research-Tools/Cell-Line-Analytical-Standards-/Certified-reference-materials/cat/323682)
- [LGC Group — Reference Materials & Proficiency Testing Solutions](https://www.lgcgroup.com/what-we-do/reference-materials-research-chemicals-proficiency-testing/)

**Interlaboratory comparison / round-robin**
- [ASTM E36 Technical Committee Fact Sheet](https://mcsdocs.astm.org/committee-documents/E36_Fact_sheet2010.pdf) (found via search, not independently fetched)
- [Round-robin test — Wikipedia](https://en.wikipedia.org/wiki/Round-robin_test)
- [ASTM E1301 — Standard Guide for Proficiency Testing by Interlaboratory Comparisons](https://store.astm.org/e1301-95e01.html)
- [ASTM D7778 — Standard Guide for Conducting an Interlaboratory Study to Determine Precision](https://www.astm.org/Standards/D7778.htm)
- [VAMAS](https://www.vamas.org/) (fetched directly)
- [IUPAC — Interdivisional Committees](https://www.iupac.org/what-we-do/interdivisional-committees/) (fetch failed — HTTP 404 on this specific URL)

**Existing repo research referenced/corrected**
- [research/W6-reproducibility.md](../W6-reproducibility.md)
- [research/SYNTHESIS.md](../SYNTHESIS.md)
- [CONCEPT.md](../../CONCEPT.md)
