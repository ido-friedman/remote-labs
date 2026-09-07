# W8 Addendum — Weizmann rate-card access & Hebrew-language SDL search

Extends [W8-academic-access.md](W8-academic-access.md) (open items #1 and #4). Compiled 2026-09-07.

---

## 1. Weizmann core-facility rate cards — still unreachable, now via three independent routes

Three separate fetch attempts against `weizmann.ac.il` failed, ruling out a one-off network blip:

- Direct fetch of `weizmann.ac.il/pcf/outside-users` → `ECONNRESET`.
- `web.archive.org` snapshot of the same URL → fetch tool refuses `web.archive.org` entirely
  (environment-level restriction, not a Weizmann-specific block).
- Web search for third-party citations of Weizmann core-facility rates (grant docs, papers citing
  fee-for-service costs) → none surfaced.

**Read:** this has now failed identically across two separate research passes (W8 main pass and
this addendum), on two different access methods. That's stronger evidence of a persistent
block/reset specific to `weizmann.ac.il` from this environment, not transient network noise —
though it could equally be the site's own bot/scraper defenses rather than anything specific to
this project. Either way, **the rate-card question is not answerable by web research from here.**
Confirms W8's existing recommendation: this requires a direct phone call or email to the Physics
Core Facilities / Life Sciences Core Facilities offices (contact info already captured in
W8-academic-access.md §1), or asking the professor to forward the page/PDF directly.

---

## 2. Israeli self-driving-lab / lab-automation activity — Hebrew search confirms the absence is real, not a language gap

Ran a Hebrew-language search (`מעבדה אוטונומית בינה מלאכותית מדעי הכימיה טכניון ויצמן` —
"autonomous lab, artificial intelligence, chemistry sciences, Technion, Weizmann") plus a
follow-up English search targeting Weizmann specifically ("AI in science" autonomous
experimentation lab robotics closed loop).

**No Israeli self-driving-lab (autonomous, closed-loop, robotic-execution) group or startup was
found in either pass.** What did surface, for completeness — none of it is a self-driving lab in
the RESEARCH-PLAN sense (physical execution in the loop):

- **MEDA** — a multi-agent LLM + mathematical-search system from University of Haifa and Weizmann
  (Dr. Teddy Lazebnik, with David Kronengauz, Ard Zolty, Prof. Eran Segal), presented at an IEEE
  conference. It mines literature and formulates differential equations/mathematical models from
  text — a **computational, literature-to-model translation tool**, not a physical closed loop. No
  hardware execution involved. Relevant to W3 (protocol/text translation), not W8/W4.
- **Weizmann Institute for Artificial Intelligence** — has a general AI research center, an "AI in
  science" cross-disciplinary program, and competitive "AI Ignite" grants for scientists using AI
  in their research. No autonomous/robotic-execution facility mentioned in any indexed page.
  [Weizmann Compass — Artificial Intelligence](https://www.weizmann.ac.il/WeizmannCompass/sections/features/artificial-intelligence) ·
  [Core AI Research Center](https://www.weizmann.ac.il/math/waic/home) ·
  [AI Ignite | Weizmann USA](https://www.weizmann-usa.org/artificial-intelligence/)
- A Ynet article ("ניוטון, מאחוריך" — "Newton, watch your back") on Israeli AI aimed at discovering
  laws of nature — worth a manual read if pursuing this further, but the snippet gave no indication
  of physical/robotic execution rather than computational discovery.
  [ynet.co.il article](https://www.ynet.co.il/digital/technews/article/r1ni600bvzl)

**Conclusion:** W8's original finding stands and is now corroborated in Hebrew as well as English —
there is no evidence of an Israeli self-driving-lab (hardware-in-the-loop) group, academic or
commercial, as of this search. The absence looks real rather than a search-language artifact. This
doesn't rule out something unindexed or very recent/stealth, but two independent-language passes
finding nothing is a reasonably strong negative result for a first-pass desk search.

---

## Sources

- [Weizmann Compass — Artificial Intelligence](https://www.weizmann.ac.il/WeizmannCompass/sections/features/artificial-intelligence)
- [Weizmann Core AI Research Center](https://www.weizmann.ac.il/math/waic/home)
- [AI Ignite | Weizmann USA](https://www.weizmann-usa.org/artificial-intelligence/)
- [Ynet — "ניוטון, מאחוריך" (Israeli AI for laws of nature)](https://www.ynet.co.il/digital/technews/article/r1ni600bvzl)
- Search only, no primary fetch: MEDA system (Haifa/Weizmann, Lazebnik et al.), IEEE-presented —
  no direct paper URL recovered in this pass.
