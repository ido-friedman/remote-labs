# W8 — Academic Access Model (Weizmann / Israeli core facilities, Yeda, Israeli self-driving-lab landscape)

Research for RESEARCH-PLAN.md workstream W8 → decisions D1, D3.
Status: **first pass, several items need a direct phone/email confirmation** — web sources for
Israeli institutional policy are thin and mostly non-primary. Treat pricing/process details below
as directional, not contractual.

---

## 1. Can outside users (including companies) buy core-facility time at Weizmann?

**Yes, in principle — Weizmann's core facilities explicitly have an "outside/external users" path,**
separate from internal-researcher access.

- Weizmann Physics Core Facilities has a dedicated **"Outside users"** page
  (weizmann.ac.il/pcf/outside-users), distinct from internal booking — confirms external access is
  an established, named category, not an edge case. *(Confidence: high that the category exists;
  the page's content on rates/process could not be fetched directly — WebFetch to weizmann.ac.il
  failed repeatedly with connection resets. Only search-snippet text was recoverable.)*
- Weizmann Life Sciences Core Facilities (e.g. Protein Analysis, Flow Cytometry) require **external
  users to have an active service agreement** and to contact the specific unit directly to book
  (e.g. Protein Analysis unit, tel +972-8-934-3938) — this is a manual, human-mediated booking
  process, not self-service scheduling.
  Source: weizmann.ac.il/LS_CoreFacilities/protein-analysis/how-order,
  weizmann.ac.il/LS_CoreFacilities/flow-cytometry/how-order (via search snippets).
- **Billing mechanic:** external orders are made via an order form specifying the service and
  payment, with a **20% handling charge added in lieu of VAT** — implying external/non-Institute
  customers (which would include a company) are billed differently from internal researchers, and
  that paying as an outside company is an anticipated, standard case rather than something that
  needs special negotiation.

**What's still unconfirmed:** actual hourly/per-run rate cards, whether "outside user" includes
non-academic companies specifically (vs. just other Israeli universities), and whether there's a
cap on booking volume or priority tier that would push a high-volume automated caller (i.e. an API
client submitting many runs) to the back of the queue. None of the fetched snippets gave a rate
sheet. **Action:** call the specific core facility (numbers above) or email, and ask directly:
"can a company book recurring, high-frequency instrument time, and what's the rate/priority
model?" This directly tests K1/K3's overhead-vs-physics question from the demand side.

---

## 2. Yeda — when does IP get claimed, and does it touch core-facility customers?

**Yeda's scope, as documented, is IP originating from Weizmann employees' inventions — not from
customers who merely pay to use equipment.**

- Yeda (est. 1959) is Weizmann's exclusive commercialization arm. Its documented process
  (Olam Business writeup, sourced from Nature CMS technology-transfer report) is:
  *"Institute researchers disclose patentable inventions to Yeda → Yeda evaluates commercial
  viability and prosecutes patents → Yeda licenses the patents to commercial partners under
  royalty agreements."* This is an **inventor-originated** pipeline — a Weizmann scientist
  discloses, not an external company.
  Sources: olam.business/universities-research/weizmann-and-the-yeda-model,
  media.nature.com/full/nature-cms/uploads/ckeditor/attachments/8559/yeda.pdf (Nature technology-
  transfer trends piece), en.wikipedia.org/wiki/Weizmann_Institute_of_Science.
- Yeda held **52 material transfer agreements in 2011** (per search snippet, source not directly
  verified beyond the snippet) — MTAs are the standard instrument for governing what happens to
  materials/data moved between an institute and an external party, which is the closest documented
  analog to what a "borrowed hardware, external software team" arrangement would need.
- Wikipedia (secondary but citing Institute figures): Weizmann earns **$50–100M/year in royalties**
  (as of 2013, via drugs like Copaxone, Rebif, Erbitux) and has spun out **~120 startups by 2024**;
  in 2021 it created **BINA**, a pre-application unit that helps scientists mature early-stage ideas
  with industry before Yeda-level commercialization — a lighter-weight, earlier-stage bridge than a
  formal Yeda license.
- **No source found** (including a direct Yeda page fetch, which also failed with connection
  resets) that describes terms for a company simply *purchasing core-facility time* or doing an
  informal, non-IP-generating collaboration (e.g., "we build you a free scheduler, no equity, no
  IP claim," per RESEARCH-PLAN.md §3's proposed pitch). The research plan's assumption — that
  Yeda's IP machinery is triggered by *inventions*, not by *paid service use* or *donated software*
  — is **consistent with everything found, but not directly confirmed** by a Yeda policy document.
  This matters because RESEARCH-PLAN §3 explicitly wants to avoid Yeda entanglement; the evidence
  supports that being achievable (paid core-facility access and informal collaboration both look
  outside Yeda's documented invention-disclosure trigger) but a live conversation with Yeda or the
  professor's grants office is the only way to be certain a "free scheduler, no equity" arrangement
  doesn't get swept into a formal collaboration-agreement requirement.

**Bottom line on D1/D3:** nothing found contradicts the research plan's plan to approach the
professor directly and stay below Yeda's radar informally. But this is an absence-of-evidence
result, not a confirmed green light — verify with the professor or their grants administrator
before assuming it.

---

## 3. Other Israeli institutions (Technion, HUJI, TAU, BGU)

Weak result. Technion has a **Biomedical Core Facility (BCF)** at the Technion Faculty of Medicine
(md.technion.ac.il/research/core-facilities) covering cellular imaging, whole-animal imaging, flow
cytometry, mass cytometry, and genomic services — but **no external-paying-customer policy page
was found** in search results; general core-facility "best practices for handling external
customers" literature exists (PMC3605920, Hopkins Medicine external billing guide) but is US-focused
and not Technion-specific. **No Technion/HUJI/TAU/BGU-specific external-access or pricing page
surfaced.** This is a genuine gap — worth a direct email to each institution's core-facility office
if the domain decision (W4) moves away from Weizmann/professor-specific access.

---

## 4. Israeli self-driving-lab / lab-automation activity

**No Israel-based self-driving-lab group, academic or startup, was found in this pass.** Every
concrete self-driving-lab result (A-Lab/Berkeley, Coscientist/CMU, Chemify/Cronin-Glasgow,
Aspuru-Guzik/Toronto thin-film SDL) is non-Israeli. One weak, likely-irrelevant hit: a researcher
(Jenya Vestfrid) who did a PhD at Technion and later published on self-driving-lab challenges — but
the work itself was not attributed to a Technion-based lab or Israeli institution in the snippet;
treat as noise, not a lead, without further verification of her current affiliation.

**Implication for D3:** if there's no existing Israeli self-driving-lab community, there's no local
competitive pressure and no ready-made local network of collaborators/critics — cuts both ways
(green field, but also no local expert to sanity-check the approach). Worth a targeted search
specifically for Israeli battery/electrochemistry automation groups if W4 lands on
electrochemistry, since this pass searched broadly rather than by domain.

*Note, out of scope for this workstream but surfaced incidentally: A-Lab's headline result was
walked back in a 2026 correction (41→36 novel-compound count revised after chemist pushback) — this
is W2/W3 territory (methods reliability), flagging for whichever workstream covers that, not
analyzed further here.*

---

## 5. Open items / recommended next steps

1. **Call Weizmann Physics Core Facilities and Life Sciences Core Facilities directly** — the
   "outside users" pages exist but their content (rates, volume caps, whether companies qualify)
   could not be fetched in this pass (persistent connection resets on weizmann.ac.il from this
   environment). This is the single highest-value unresolved question in W8.
2. **Ask the professor's grants/administration office directly** whether informal, no-IP,
   no-equity software collaboration (RESEARCH-PLAN §3's proposed pitch) requires any Yeda sign-off,
   rather than relying on the absence of a documented trigger.
3. **Technion/HUJI/TAU/BGU core-facility external-access policies are undocumented online** —
   email each institution's core-facility office if Weizmann access falls through or W4 domain
   selection points elsewhere.
4. **No Israeli self-driving-lab prior art found** — re-run a domain-specific search (e.g.
   electrochemistry/battery-specific) once W4 narrows the candidate domain, since this pass was
   necessarily broad.
