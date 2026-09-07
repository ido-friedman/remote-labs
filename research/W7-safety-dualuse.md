# W7 — Safety, dual-use, and who's allowed to call the API

Research pass against RESEARCH-PLAN.md workstream W7. Primary sources cited inline; one source
(biosecurityhandbook.com) is flagged as likely secondary/synthesized rather than authoritative.

---

## 1. Nucleic acid synthesis screening (the closest existing precedent for "gating an API that makes matter")

- **OSTP Framework for Nucleic Acid Synthesis Screening** (White House, April 2024) — the operative
  US policy. Directs providers of synthetic nucleic acids and benchtop synthesis *equipment* to
  screen purchase orders for "sequences of concern" (SOCs) against the Federal Select Agent
  Program's Biological Select Agents and Toxins (BSAT) list (or the Commerce Control List for
  international orders), and to assess *customer legitimacy*, not just sequence content.
  [PDF](https://bidenwhitehouse.archives.gov/wp-content/uploads/2024/04/Nucleic-Acid_Synthesis_Screening_Framework.pdf) ·
  [HHS ASPR summary](https://aspr.hhs.gov/S3/Pages/OSTP-Framework-for-Nucleic-Acid-Synthesis-Screening.aspx)
- Traces to **Executive Order 14110** (Oct 2023, AI safety EO) directing the federal government to
  reduce misuse risk of synthetic nucleic acids — i.e., biosecurity screening got pulled into the
  AI regulatory conversation directly, which is relevant precedent for how "AI + physical execution"
  APIs get regulated.
- **May 2025 White House action, "Improving the Safety and Security of Biological Research"**
  extends/tightens this. [whitehouse.gov](https://www.whitehouse.gov/presidential-actions/2025/05/improving-the-safety-and-security-of-biological-research/)
- **IBBIS (International Biosecurity and Biosafety Initiative for Science)** — launched Feb 2024,
  HQ Geneva, spun out of the "Technical Consortium." Runs **Commec**, a free open-source
  common-mechanism screening tool used by DNA/RNA synthesis providers to screen orders against
  >50 countries' national and international requirements — this is the closest thing that exists
  today to an industry-wide, software-based "know your order" gate.
  [ibbis.bio](https://ibbis.bio/) · [Common Mechanism](https://ibbis.bio/our-work/common-mechanism/) ·
  [NTI program page](https://www.nti.org/about/programs-projects/project/international-biosafety-and-biosecurity-initiative-for-science-ibbis/)
- **Relevance to remote-labs:** Commec is a directly reusable model — an open-source, API-callable
  screening layer sitting in front of a synthesis/execution service, checked *before* physical
  action, not after. If this project builds an API that executes physical protocols, a Commec-style
  pre-execution screen (protocol/reagent/target screening, not just sequence screening) is the
  closest available template, and DNA synthesis is the one physical-execution industry that has
  already solved (partially) the "anonymous API caller wants dangerous matter" problem.

## 2. Australia Group control lists (export-control precedent for chemistry)

- The Australia Group is an informal 40+ country export-control forum (not a treaty body) that
  harmonizes national export controls on CW/BW-relevant materials via six **Common Control Lists**:
  CW precursors, dual-use chemical manufacturing equipment, dual-use biological equipment, human/
  animal pathogens & toxins, plant pathogens, and related software/technology.
  [DFAT control lists](https://www.dfat.gov.au/publications/minisite/theaustraliagroupnet/site/en/controllists.html) ·
  [Arms Control Association factsheet](https://www.armscontrol.org/factsheets/australia-group-glance)
- CW Precursors list: 91 individually named chemicals (no chemical "families"), of which entries
  66–89 are Novichok-related precursors added Feb 2020.
  [DFAT precursor list PDF](https://www.dfat.gov.au/publications/minisite/theaustraliagroupnet/site/en/documents/common-control-lists/Chemical-Weapons-Precursors-Control-List.pdf)
- **Relevance:** this is export/import control, not customer-facing API gating — it constrains what
  a lab can legally *acquire and ship*, and is enforced at national-customs level, not at
  order-intake level. Israel is not an Australia Group member itself in the list of 43 (participants
  are mostly EU/NATO/allied states); worth confirming Israel's specific AG-adjacent domestic export
  control regime (Israel Defense Export Control Law / Ministry of Defense DECA) separately — not
  covered by AG membership rosters directly, flagging as a gap.

## 3. How existing cloud labs actually gate access

- Hard evidence is thin — **neither Emerald Cloud Lab nor Strateos publishes a detailed customer
  screening/vetting protocol.** ECL's public "Trust Center" (security.emeraldcloudlab.com) and
  marketing materials describe general enterprise security posture, not chemical/biosecurity
  screening specifics. [ECL Trust Center](https://security.emeraldcloudlab.com/) ·
  [ECL site](https://www.emeraldcloudlab.com/)
  General export-compliance vendor material (Descartes, LexisNexis, BIS toolkit) describes generic
  KYC/denied-party screening practice used across export-controlled industries, but nothing
  Strateos-specific was found in this pass — treat "how ECL/Strateos gate access" as **still an open
  question**, likely only answerable via direct contact or a former-employee source, not public docs.
- The **Biosecurity Handbook** page on cloud labs (biosecurityhandbook.com/ai-biosecurity/cloud-labs.html)
  is the only source found that names cloud-lab-specific gating mechanisms (identity verification,
  institutional affiliation checks, automated select-agent protocol screening, "Know Your Customer"
  standards, a proposed "Cloud Lab Security Consortium"). **Caveat: this reads as a synthesized/
  advocacy framework rather than a documented account of what ECL/Strateos actually do today** — no
  citations to ECL/Strateos policy were present in the fetched content, and a "Cloud Lab Security
  Consortium" could not be independently verified as an existing body. Treat as a reasonable
  articulation of the *problem shape*, not evidence of current practice.
- The Handbook's core structural point is sound regardless of provenance and matches this project's
  own framing in RESEARCH-PLAN.md: traditional biosafety assumes a trained, badge-checked human is
  physically present; cloud labs remove that person, so the **entire safety case collapses onto
  customer-onboarding-time verification** plus after-the-fact protocol screening — there is no
  physical-presence backstop.

## 4. Israel — controlled substances / precursors

- **Controlled Substances Ordinance (1973)** is the base drug-control law; Ministry of Health Rule
  08/2018 governs dispensing/sale specifics.
- **Dangerous Drugs Ordinance**, administered with input from the **Israeli Anti-Drug Authority
  (IADA)**, which periodically schedules new synthetic drugs.
- **Industrial Chemicals Registering Law, 5781-2020** — general chemical registration (Ministry of
  Environmental Protection), triggered at >10 tons/year import or manufacture — far above any
  bench-scale lab's volume, so likely not a binding constraint for a small remote lab, but the
  registry / REACH-alignment regime is the relevant regulator to confirm with for reagent import at
  any scale. [TÜV summary](https://www.tuv.com/regulations-and-standards/en/israel-industrial-chemicals-registering-law-5781-2020.html)
- No Israel-specific *export control* regime for CW/BW dual-use chemicals was surfaced in this pass
  beyond the general drug-precursor ordinance — Israel's Defense Export Control Law (DECA, 2007) and
  Ministry of Defense export licensing almost certainly apply to Australia-Group-listed dual-use
  chemicals but this needs a dedicated follow-up search (not confirmed here).
- **Gap:** nothing found on how an outside body (not a licensed pharmacy, hospital, or registered
  industrial importer) legally acquires/handles Controlled-Substances-Ordinance-listed precursor
  chemicals for R&D use in Israel — this is a concrete open question for a non-institutional lab and
  should go directly to a local regulatory/legal consult rather than further desk research.

## 5. Liability for a non-institutional remote-execution lab

- No specific case law or statutory framework for "remote physical experiment execution as a
  service" was found — this is genuinely underexplored legally. The closest analogues surfaced:
  - **Third-party diagnostic lab liability** (medical): liability waivers/exculpatory clauses are
    often *not* enforceable, and the ordering party can retain exposure for a downstream lab's
    errors even when contractually disclaimed — suggests a "the caller is accountable for the
    conclusion, the lab is accountable for the measurement" split (as posited in CONCEPT.md §6) is
    not automatically bulletproof as a liability shield; measurement-provider liability doesn't
    fully transfer just by contract language in analogous fields.
  - **University liability for student research** confirms institutions carry real exposure for
    lab-based harm regardless of who technically executes the work.
- **Bottom line:** this is a genuine gap, not just an unresearched one — cloud-lab liability
  doctrine doesn't appear to exist yet in a citable form. Treat W7's liability question as requiring
  a lawyer conversation (ideally Israel-qualified, tech/product liability), not further web research.

## 6. Net read against RESEARCH-PLAN.md's W7 prior

The plan's prior — "solvable, but forces known, verified customers rather than anonymous API keys,
which contradicts the 'access' bottleneck framing" — holds up. The one clear playbook is IBBIS/
Commec's model: open-source, pre-execution, order-level screening against agreed international
baselines, paired with customer-legitimacy checks (not just content checks). That's a buildable v0
gate. What's *not* solved anywhere yet, publicly: (a) what actual customer-vetting cloud labs today
perform (no public source describes it), and (b) liability allocation for remote physical execution.
Both are better answered by direct outreach (ECL/Strateos, an Israeli tech-liability lawyer) than
further desk research.

---

## Sources

- [OSTP Framework for Nucleic Acid Synthesis Screening (PDF, Apr 2024)](https://bidenwhitehouse.archives.gov/wp-content/uploads/2024/04/Nucleic-Acid_Synthesis_Screening_Framework.pdf)
- [HHS ASPR — OSTP Framework summary](https://aspr.hhs.gov/S3/Pages/OSTP-Framework-for-Nucleic-Acid-Synthesis-Screening.aspx)
- [White House — Improving the Safety and Security of Biological Research (May 2025)](https://www.whitehouse.gov/presidential-actions/2025/05/improving-the-safety-and-security-of-biological-research/)
- [IBBIS](https://ibbis.bio/) · [IBBIS Common Mechanism](https://ibbis.bio/our-work/common-mechanism/) · [NTI on IBBIS](https://www.nti.org/about/programs-projects/project/international-biosafety-and-biosecurity-initiative-for-science-ibbis/)
- [Australia Group Common Control Lists (DFAT)](https://www.dfat.gov.au/publications/minisite/theaustraliagroupnet/site/en/controllists.html)
- [Australia Group CW Precursors list (DFAT PDF)](https://www.dfat.gov.au/publications/minisite/theaustraliagroupnet/site/en/documents/common-control-lists/Chemical-Weapons-Precursors-Control-List.pdf)
- [Arms Control Association — Australia Group at a Glance](https://www.armscontrol.org/factsheets/australia-group-glance)
- [Emerald Cloud Lab Trust Center](https://security.emeraldcloudlab.com/)
- [Biosecurity Handbook — Cloud Labs and Automated Biology](https://biosecurityhandbook.com/ai-biosecurity/cloud-labs.html) *(treat as secondary/synthesized, not primary evidence of ECL/Strateos practice)*
- [Israel — Industrial Chemicals Registering Law 5781-2020 summary (TÜV Rheinland)](https://www.tuv.com/regulations-and-standards/en/israel-industrial-chemicals-registering-law-5781-2020.html)
- [Congress.gov CRS — US Policies for Biosafety and Biosecurity Oversight (R48155)](https://www.congress.gov/crs-product/R48155)
