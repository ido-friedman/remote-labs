# Cellint Bio — Deep Dive

Extends [research/ISRAEL-PARTNERS.md](ISRAEL-PARTNERS.md) §2 and [research/SCIENCE-ACCELERATORS.md](SCIENCE-ACCELERATORS.md)
§1/§4, which flagged Cellint Bio as a possible exception to the finding that no Israeli company
operates a lab-automation-as-a-service business. Compiled 2026-09-07.

---

## 1. What they actually build

Cellint Bio (Tel Aviv, founded January 2025 by Matan Hershko and Linur Yeter) sells an
**on-premise hardware device that installs inside a customer's own standard incubator** —
"seamlessly integrates into a standard incubator, no moving parts, no calibration required" —
plus a "Smart Control" software layer giving remote monitoring, real-time data visualization,
and predictive insights on cell-culture workflows. [cellint.bio](https://cellint.bio/)

This is **equipment sold/installed into a customer's lab**, not a centralized facility a customer
sends samples to. It marketed itself publicly as an "Automated Lab-as-a-Service platform" and a
fully automated, cloud-based Contract Research Organization positioned as "the cloud computing of
cell biology" — but the actual mechanism doesn't match a cloud lab's shape (own the instrument,
customer submits a job, gets a result back). It matches the shape found elsewhere in this
research pass under a different name: **automation-in-a-box sold to labs that keep doing their
own work faster**, the same category as Neuromorphic ([GLOBAL-PARTNERS.md](GLOBAL-PARTNERS.md)
§5) and Automata.

## 2. Self-serve / API access

**Not confirmed, and the evidence leans no.** The company's own site describes "remote access to
the entire system" as monitoring, control, and predictive insights through their platform
interface — consistent with a dashboard for the device's owner, not a programmatic API for an
external party to submit experiments. No API docs, developer portal, or third-party integration
surface was found anywhere in public materials. This matches the pattern in every other company
found in this entire research pass: none expose genuine self-serve, programmatic ordering of
physical experiments.

## 3. Domain, founders, funding

- **Domain:** general cell-culture / cell-based biological research — not electrochemistry. No
  overlap with this project's front-runner domain (W4/W5).
- **Founders:** Matan Hershko (CEO) and Linur Yeter, founded Jan 2025.
  [LinkedIn](https://il.linkedin.com/in/matan-hershko)
- **Funding:** Seed round, April 2026; investors include **Ignite DeepTech** and **Bullet
  Ventures** (specific amount not disclosed in sources found).
  [Startup Nation Finder](https://finder.startupnationcentral.org/company_page/cellint-bio) ·
  [PitchBook profile](https://pitchbook.com/profiles/company/1318744-36)
- **Accelerator:** Ignite DeepTech, second cohort (Intel-spinout, IIA-backed, equity-free program
  per [SCIENCE-ACCELERATORS.md](SCIENCE-ACCELERATORS.md) §1).
  [CTech coverage](https://www.calcalistech.com/ctechnews/article/syyees411wl) ·
  [YouTube cohort video](https://www.youtube.com/watch?v=YZKjvFoVM78)
- No named customers, case studies, or pricing were found in any source, including the company's
  own site — still early-stage, marketing-forward.

## 4. Verdict: competitor, complement, or validation?

**Not a direct competitor to this project's thesis, but a useful and slightly uncomfortable
data point.**

- **Not a competitor on domain** — cell culture vs. electrochemistry, no overlap.
- **Not a competitor on model** — Cellint sells hardware-in-a-box to labs (the customer still
  owns and runs the equipment); this project's thesis is an external, API-addressable execution
  layer where the customer never touches the instrument. These are structurally different
  businesses even if both get called "lab-as-a-service."
- **It is, however, a data point that the terminology "lab-as-a-service" and "cloud computing of
  X" is already being used in Israel for something that isn't actually a cloud lab in the
  ECL/Strateos/Chemify sense** — worth remembering when pitching, since a professor, investor, or
  IIA reviewer who's seen Cellint Bio's pitch may assume "lab-as-a-service" means "automation
  hardware I install," not "an API I call." The framing will need to work harder to distinguish
  itself.
- **It weakly reinforces, rather than contradicts, this pass's central finding.** Cellint Bio had
  every reason to build a true self-serve external-execution API if that were the easier or more
  fundable path, and instead built sell-the-box automation — the same choice every other company
  in this research made, in a new domain, by a founder with no visibility into the rest of this
  research.

## 5. Correction to ISRAEL-PARTNERS.md

ISRAEL-PARTNERS.md §2's flat statement — "no Israeli company was found operating a cloud-lab,
self-driving-lab, or lab-automation-as-a-service business" — is **too strong** and should be
corrected to note Cellint Bio exists and uses that exact language, while adding the nuance found
here: it is not a shared facility with external programmatic access, so the *specific* claim this
project's thesis rests on ("no Israeli company sells API-addressable physical execution to
outside customers") still holds.

---

## Sources

- [Cellint Bio official site](https://cellint.bio/)
- [Innovation Israel — Cellint Bio profile](https://innovationisrael.org.il/en/importWinner/517088605/)
- [Startup Nation Finder — Cellint Bio](https://finder.startupnationcentral.org/company_page/cellint-bio)
- [PitchBook — Cellint 2026 Company Profile](https://pitchbook.com/profiles/company/1318744-36)
- [Matan Hershko — LinkedIn](https://il.linkedin.com/in/matan-hershko)
- [CTech — Intel-backed Ignite DeepTech unveils new cohort (Cellint Bio)](https://www.calcalistech.com/ctechnews/article/syyees411wl)
- [Ignite DeepTech Cohort 2 — Cellint Bio (YouTube)](https://www.youtube.com/watch?v=YZKjvFoVM78)
