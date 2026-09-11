# Knowledge-Base Audit — Pre-Commit Redundancy and Quality Pass

Compiled 2026-09-11, read-only audit of everything in the working tree ahead of the first commit
since d8ace13. Scope confirmed live via `git status --short` / `git diff --stat` at the start of
this audit, not taken from any file list handed in:

**Modified (tracked):** `CONCEPT.md`, `NEXT-STEPS.md`, `PROFESSOR-QUESTIONNAIRE.md`,
`RESEARCH-PLAN.md`, `research/SYNTHESIS.md`, `research/W6-reproducibility.md` (220 insertions / 60
deletions across the six).

**Untracked (new):** `CLAUDE.md`, `docs/` (3 files), `research/PASS-2-STATUS.md`,
`research/players/` (8 files), `research/topics/` (5 files), and — noticed mid-audit, not in the
original brief — `research/STARTUP-IDEAS-PASS2.md` (445 lines, timestamped after this audit began;
see §5). 19 untracked `.md` files in total.

No files were edited to produce this report. Every finding below is cited to a specific file and
line/section.

---

## 1. Redundancy and contradiction between Pass 1 and Pass 2

Checked every pair the brief named, plus three more found along the way. Verdicts below use the
brief's own taxonomy: **duplication** (restate, safely prunable), **elaboration** (Pass 2 deeper,
Pass 1 safely supersedable but not wrong), **complementary** (keep both), or **contradiction**
(the high-value case).

### 1.1 Ginkgo — elaboration, no contradiction
`research/GINKGO-CLOUD-LAB-2026.md` (80 lines) vs. `research/players/execution-platforms.md` §2
(190 lines). `execution-platforms.md` §5 (lines 638–645) explicitly self-audits this pair: "no
contradiction, only extension." Verified independently — every checkable fact matches exactly (18
pre-built protocols, no API/SDK/developer portal, EstiMate chat-to-quote flow, Model API launched
Sept 2024 at ~$0.18/M tokens with a 2,000-sequence free tier). Pass 2 adds real new material Pass 1
didn't have: the OpenAI/GPT-5 36,000-experiment collaboration (§2.2–§2.4) and the PNNL/DOE
systems-integration contracts (§2.5). **Action: none required. Optional: one-line pointer at the
top of the Pass-1 file to the Pass-2 section (see §5).**

### 1.2 Chemify — elaboration, no contradiction
`research/W1-W2-addendum-chemify.md` vs. `players/execution-platforms.md` §1. Same self-audit
pattern (§5, lines 627–636): "no contradiction, only extension." One numeric wobble already caught
and resolved *within* Pass 2 itself — an AI-search artifact rendered "six of the twenty largest
[pharma]" somewhere in this pass's own search results; both the addendum and this file's
primary-source fetch independently confirm **eight** is correct. Not a live contradiction between
the two files, already resolved. **Action: none.**

### 1.3 IBM RoboRXN — real, material staleness, not yet propagated
`research/W2-addendum-roboRXN-and-firms.md` (line 11: RXN for Chemistry and RoboRXN "remain
active") vs. `players/execution-platforms.md` §3, which found and independently confirmed (GitHub
`rxn4chemistry` README + the live product's own in-app banner) that **the hosted platform and all
programmatic APIs go offline 2026-10-28**. `execution-platforms.md` §5 (lines 607–625) says
explicitly: "the correction itself... should propagate back to any synthesis document (e.g.
`SYNTHESIS.md`, `CONCEPT.md`) that cites the prior addendum's 'yes to both' framing without this
update."

**It didn't propagate.** `research/SYNTHESIS.md`, edited *today* for Pass-2 corrections, still says
in two places:
- Line 66–69: "IBM's RoboRXN... **is still operating** with strong reliability (83% single-step
  success, 3,000+ actions) but has no self-serve external access."
- Line 164–167: "RoboRXN's **continued strong performance** (83% single-step success)..."

Neither mentions the shutdown. `CONCEPT.md` doesn't mention RoboRXN at all. This is exactly the
"two files disagree on the same fact" case the brief flagged as highest-value — except here it's
one file (`SYNTHESIS.md`) disagreeing with a second file (`execution-platforms.md`) that it sits
five directories away from and was edited the same day without cross-checking.
**Action: update SYNTHESIS.md lines 66–69 and 164–167 with the 2026-10-28 shutdown date. This is
the single most concrete, cheapest high-value fix outside CONCEPT.md itself (see §3).**

### 1.4 Neuromorphic — near-duplicate, Pass 1 is actually the deeper file here
`research/NEUROMORPHIC-DEEPDIVE.md` (95 lines) vs. `players/new-entrants-2026.md` lines 45–61 (a
17-line player-card entry). Unusually for this repo, the relationship inverts: both draw on the
same two sources (YC profile, YC launch post) and reach identical conclusions (hardware-as-a-service,
sales-led not API, "labor substitution not execution rental"), but the **Pass-1 deep-dive has more
analysis** — a forward-looking "competitor, complement, or structurally different?" section with
named pivot triggers to watch for — that Pass 2's compressed survey format doesn't attempt. One
precision gap worth noting, not a contradiction: `NEUROMORPHIC-DEEPDIVE.md` states "1,500–2,000+
tasks... 97%+ success rate... 'the largest autonomous lab in the US'" as fact; `new-entrants-2026.md`
quotes the same claim more conservatively ("over 1500 tasks") and explicitly tags it **[reported —
company's own claim, no independent corroboration found]**, a hedge the Pass-1 file lacks. **Action:
none required; if touching this file, adopt Pass 2's hedge on the unverified numbers.**

### 1.5 Cloud lab survivors (W1) — the richest corrections set in the repo, none propagated
`research/W1-graveyard.md` (287 lines) vs. `players/cloud-lab-survivors.md` §6, "Corrections to
existing research (vs. W1-graveyard.md)" (lines 948–999), 7 numbered items. Two are cosmetic
(ECL HQ location still unresolved either way; Strateos/Multiply Labs acquisition "narrowed, not
resolved"). Two are substantive:

- **ECL's "~$13.5M total raised" (W1 line 23) should not be cited standalone.** Cloud-lab-survivors
  traced it to 2014-era press and found current aggregators in open disagreement: CB Insights
  repeats $13.5M, PitchBook/Owler claim $152M, Tracxn claims $39.5M. No SEC Form D filings exist
  under either company name to adjudicate. W1 states one figure with no caveat.
- **Material: the Eli Lilly/Strateos "Life Sciences Studio" partnership, which W1 (lines 36–39)
  cites as Strateos's flagship top-10-pharma proof point, ended.** Cloud-lab-survivors §6 item 6
  (corroborated across ~8 outlets): Lilly sold the majority of that lab to **Arctoris** on
  **2024-09-12**, equipment relocated to Oxford. W1's read of Arctoris ("persistence at small
  scale... more evidence for thin real demand") is consequently outdated too (§6 item 7) — Arctoris
  absorbed real capacity, it didn't merely persist.

Neither correction is in `PASS-2-STATUS.md` §4's 11-item list (that list only touches the
CONCEPT/SYNTHESIS/W6/RESEARCH-PLAN/NEXT-STEPS chain, not W1-graveyard.md's own body), and
W1-graveyard.md itself is untouched in this session. **Action: add the Lilly→Arctoris correction to
SYNTHESIS.md or a future PASS-2-STATUS §4 item — it's at least as material as several of the 11
that did make the cut — and add a pointer at the top of W1-graveyard.md to
`players/cloud-lab-survivors.md` §6.**

**Separately, funding figures:** W1-graveyard.md (lines 119–122) states Lila's "$235M Series A...
at a ~$1.23B valuation" as if final. `players/lila-periodic.md` §5 (lines 576–580, self-documented
as a correction) shows this was the *initial close* only (2025-09-13); a $115M extension three
weeks later (2025-10-10, new investors including In-Q-Tel) brought the round to **$350M total**,
and a further $2B/$8.5B-pre round is *reported in talks, not confirmed closed* — do not cite as
fact. `PASS-2-STATUS.md` §2.6 already flags this by name as "Correction to W1-graveyard.md." Low
stakes for the thesis argument, but a reader citing W1 alone would understate Lila's raise by
$115M and miss that the $1.23B figure is stale by nearly a year. **Action: low priority, cheap
fix — one sentence in W1-graveyard.md or a pointer to lila-periodic.md.**

### 1.6 A-Lab (W2) — the sharpest factual contradiction found in this audit
`research/W2-agent-customer.md` (lines 46–63) vs. `players/academic-sdls.md` §1 (lines 112–282,
primary-sourced to the correction's own DOI and PMC full text). This is the best example in the
whole repo of "two files give different facts for the same claim":

- **W2-agent-customer.md's characterization:** "a critique... found that the 'novel' materials
  A-Lab claimed were **already present in the Inorganic Crystal Structure Database — i.e., not
  actually novel.** Nature issued a formal correction notice on 2026-01-19." Read plainly, this
  says the discovery was debunked.
- **academic-sdls.md's characterization, sourced directly to Nature's Author Correction (DOI
  10.1038/s41586-025-09992-y, PMC12872444, fetched and quoted directly):** the correction states the
  original novelty claims were "subject to misinterpretation" — the materials were **"new to the
  prediction platform, not necessarily new to science,"** a narrower redefinition, not a blanket
  debunking. The headline count moved from 41/58 to **36/57** (36 of 40 re-analyzed successes were
  *confirmed*, 4 reclassified inconclusive, 1 dropped for training-data contamination) — a ~12%
  reduction, not a zeroing-out. And critically: **this is a correction, not a retraction** — a
  direct Retraction Watch search returned nothing, no expression of concern exists.

W2's gloss overstates what happened; academic-sdls.md's account, backed by the primary document, is
the accurate one. This matters beyond pedantry: W2-agent-customer.md itself recommends citing the
A-Lab episode "directly when making the case for W6 (reproducibility as the product)" — i.e., this
file's mischaracterization is positioned to be reused as evidence elsewhere. **Action: correct
W2-agent-customer.md's A-Lab paragraph (or add a prominent pointer to academic-sdls.md §1.4) before
this gets cited again.**

### 1.7 W2-agent-customer.md vs. players/ai-for-science-validation.md — elaboration, no contradiction
W2's company table (FutureHouse, Recursion, Insilico — lines 29–34) is reconfirmed and substantially
deepened by `ai-for-science-validation.md` (14 companies including Recursion/Exscientia,
FutureHouse/Edison Scientific, §§2.2.1–2.2.7). No numeric disagreement found on the companies both
files cover. **Action: none.**

### 1.8 W6-reproducibility.md vs. topics/trust-accreditation-market.md — well-integrated, one gap
Covered in depth under §3 below (this is also one of the 11 tracked corrections). Short version:
the PT/EQA/ISO/CRM material landed cleanly in W6 §7. The Science Exchange re-description that the
same correction item called for did **not** land in W6 itself — see §3.

### 1.9 Untouched by Pass 2 — not a redundancy concern
`research/CELLINT-BIO-DEEPDIVE.md` has zero mentions anywhere in `players/` or `topics/` — genuinely
untouched territory, stands alone, no action needed. `research/INFERA-DEEPDIVE.md` and
`players/new-entrants-2026.md`'s Infera entry overlap lightly but with complementary detail (the
deep-dive has instrument categories and a "~6 instruments/3+ vendors" pilot detail; new-entrants has
a broader pilot-site and discipline list) — not contradictory, both worth keeping.
`research/IQCAPITAL-PATHC-DEEPDIVE.md` isn't player-shaped at all; see §5.

### 1.10 A positive control
The CRO industry's "~$93B/yr" market-size figure is used identically across `MARKET-SIZING.md`
(Pass 1), `topics/buyer-side-and-cros.md` (Pass 2, which cites `MARKET-SIZING.md` §3 by name as its
source), and `SYNTHESIS.md` (edited today). No drift. Worth stating plainly: the problems found
above are specific and localized, not a sign the whole corpus is unreliable — most cross-references
checked out fine.

---

## 2. Broken or stale cross-references

Ran a full scripted sweep (not just the six diffed files) of every `.md` file about to be
committed — 25 files, 141 relative-path-style links resolved against the linking file's own
directory, 539 external (http/https) links excluded. Result: **one broken pattern, two
occurrences, both in the same file.**

- `research/topics/frontier-labs-and-states.md` line 720 and line 823, both:
  `[rent-vs-build-precedents.md](../rent-vs-build-precedents.md)`. This file lives in
  `research/topics/`; `rent-vs-build-precedents.md` is a **sibling** in the same directory
  (`research/topics/rent-vs-build-precedents.md`), not a file in `research/`. The `../` prefix is
  correct elsewhere in this same file for genuine parent-directory targets (`../players/lila-periodic.md`,
  `../players/academic-sdls.md`, `../W2-agent-customer.md` — all three verified correct) — this
  looks like the same up-one-level habit misapplied to the one sibling-file link. **Fix: drop the
  `../` in both places** (`rent-vs-build-precedents.md`, no prefix).

Everything else checked out:
- The brief's own examples — `[PASS-2-STATUS.md §2.7](PASS-2-STATUS.md#27-the-question-that-replaces-has-anyone-ever-rented)`
  in `SYNTHESIS.md` and `[topics/rent-vs-build-precedents.md](topics/rent-vs-build-precedents.md)`
  — both resolve correctly, including the anchor fragment (`#27-the-question-that-replaces-...`
  matches GitHub's slug of the heading `### 2.7 The question that replaces "has anyone ever
  rented?"` exactly: digits joined, punctuation stripped, spaces to hyphens).
- All new links added today across `CONCEPT.md`, `NEXT-STEPS.md`, `PROFESSOR-QUESTIONNAIRE.md`,
  `RESEARCH-PLAN.md`, `SYNTHESIS.md`, `W6-reproducibility.md` resolve to real files.
- All cross-links inside `players/*.md` and `topics/*.md` other than the one above resolve.
- CLAUDE.md → `docs/agents/*.md` links (§6) all resolve.

Two links that are *not* broken but worth a one-line mention: `NEXT-STEPS.md` line 4 and
`PROFESSOR-QUESTIONNAIRE.md` line 4 both link to `[research/](research/)` — a directory, not a
file. This renders fine (GitHub shows a folder listing) and predates today's edits, so it's a
pre-existing style choice, not a regression. Not worth fixing.

---

## 3. Do the 11 corrections in PASS-2-STATUS.md §4 actually land?

Checked all 11 against `git diff` for the six modified files (i.e., both the "before" and "after"
text, not just the after). **10 of 11 landed correctly and completely. 1 is half-applied. The
process of applying them also left two new self-contradictions inside CONCEPT.md that §4 didn't
anticipate because they're outside the six sections it targeted.**

| # | Item | Verdict |
|---|---|---|
| 1 | CONCEPT.md §1 citation | Confirmed moot — `grep` finds no `2608.16753` string anywhere in current CONCEPT.md. Correctly recorded as already-resolved. |
| 2 | CONCEPT.md Claim 1 rewrite | Landed correctly; figures match source (0.1 validity / 10–100x throughput, 10–30 experiment convergence) exactly. **But see the new contradiction below.** |
| 3 | CONCEPT.md Claim 2/K2 | Landed correctly (GPT-5 × Ginkgo, 36,000 experiments, 40% cost cut, 3 rounds). |
| 4 | CONCEPT.md §6 "nobody currently produces it" | Landed correctly (PT/EQA, RIQAS 85k+, Bio-Rad EQAS 30k+). |
| 5 | CONCEPT.md §6 / GLP caveat | Landed — placed at the opening definition (line ~66–68) rather than inside numbered §6, but content is correct and cross-referenced. |
| 6 | SYNTHESIS.md §1 scope + Las Cumbres/MOSIS + §2.7 | Landed correctly and thoroughly. |
| 7 | SYNTHESIS.md §6 rewrite | Landed correctly. |
| 8 | SYNTHESIS.md §11 item 7 retirement | Landed correctly. |
| 9 | W6-reproducibility.md: PT/EQA/ISO/CRM **and** Science Exchange re-description | **Half-applied — see below.** |
| 10 | RESEARCH-PLAN.md §7 D1/D2 margin evidence | Landed correctly, with exact figures (34.7% / 49% / 50.7%) and explicit "leaning toward B, against the plan's original AWS-style intuition." **But see the new contradiction below.** |
| 11 | NEXT-STEPS.md BIOSECURE + PROFESSOR-QUESTIONNAIRE.md question update | Both landed correctly and thoroughly. |

### 3.1 Item 9, half-applied
The correction had two parts: "add PT/EQA, ISO 17025 and CRMs... **Also Science Exchange is
under-described there** — it appears only as RP:CB execution capacity... but is a surviving
commercial marketplace with $1B+ cumulative GMV." Part one landed cleanly: W6-reproducibility.md
§7 (new, lines 111–151) is a thorough, well-sourced addition covering PT/EQA, ISO 17025, CRMs, and
the GLP tension. Part two did not land — W6-reproducibility.md §1 (lines 8–33) is **byte-for-byte
unchanged**: Science Exchange is still introduced purely as "*execution capacity*" for the RP:CB
replication project, with no mention of its $1B+ GMV or marketplace status. The only place that
correction actually appears is a *note in a different file* — SYNTHESIS.md §6 (line ~197–199,
added today): "Note: Science Exchange... is under-described in **that file** [W6] as pure
replication-execution capacity — it is actually a surviving commercial marketplace..." — i.e.,
SYNTHESIS.md correctly flags that W6 is still wrong, rather than W6 being fixed. **Action: add 1–2
sentences to W6-reproducibility.md §1 (around line 28–33) describing Science Exchange's actual scale
and marketplace status, sourced from `topics/buyer-side-and-cros.md` §2.2.**

### 3.2 New finding: applying the 11 corrections left CONCEPT.md self-contradictory
This is the most important finding in this audit. The edit touched CONCEPT.md §4 ("What's actually
being bet on," lines 93–127, containing Claims 1–3) and §6 ("Trust is the actual product," lines
156–186) — but **not** §7 ("Where the world currently stands," lines 189–213) or §8 ("What this
project is, honestly," lines 217–236), later in the same file. Both untouched sections still assert
the pre-Pass-2 framing that §4 was just rewritten specifically to retire:

- **§7, lines 198–201** (unchanged): "...in 2016 there was no customer who wanted ten thousand
  experiments a week. Verifying this is the single most important piece of research to do, because
  **the entire thesis is the claim that this specific fact has now changed.**" This restates the
  *original* Claim 1 ("AI wants volume, and now that's true") as still being "the entire thesis" —
  directly contradicting the revised §4 Claim 1 immediately above it in the same document, which
  states plainly that "an AI agent wants ten thousand experiments a week... doesn't survive
  scrutiny."
- **§7, lines 209–213** (unchanged): "The alternative bet — the one this project leans toward — is
  the AWS bet: own the boring substrate, publish the API, let other people's agents get rich on
  top..." This contradicts RESEARCH-PLAN.md §7 D1, revised the same day, which found the margin and
  Ginkgo-owned-the-atoms evidence "leaning toward B (own the atoms), **against the plan's original
  AWS-style intuition.**" CONCEPT.md still states the AWS-style bet as the project's current
  leaning; RESEARCH-PLAN.md, edited in the same sitting, says the evidence now leans the opposite
  way.
- **§8, lines 233–235** (unchanged): "...if a real scientist with 100x the experimental throughput
  would genuinely do nothing differently — then the bottleneck was never verification, and it's
  much better to learn that from one conversation than from one building full of robots." This
  frames the "100x throughput" question as the project's central falsification test — but
  PROFESSOR-QUESTIONNAIRE.md was edited the same day specifically to **demote** that exact question
  from lead position, on the explicit grounds that Pass 2's desk research already suggests the
  honest answer is "not much" and "asking it wastes the meeting."

Grepped the other three edited root docs for the same leftover framing (`ten thousand`, `wants
volume`, `the demand is new`) — none found outside CONCEPT.md, so this is localized to one
document, not a repo-wide pattern. But it's the flagship document, it contradicts itself on the
single most central claim in the whole thesis, and it does so in a section literally titled "What
this project is, honestly." **Action: rewrite CONCEPT.md §7 lines 198–201 and 209–213, and §8 lines
233–235, to match the revised §4/§6 framing (or explicitly mark them as "the original framing, kept
for history" if that's the intent — nothing currently signals that). This is the top item in the
punch list below.**

---

## 4. Leftover TODOs

`git grep -n TODO` (tracked) plus a manual grep across all untracked files: **11 hits across 7
files.** Checked every one.

**One genuine, live, unresolved TODO:**
- `research/topics/buyer-side-and-cros.md` line 25. The file's very first content section, "Bottom
  line up front" (opened at line 23), contains only: `TODO — write last, after all sections below
  are filled.` The file's own closing "Coverage and gaps" section confirms §§1–9 are fully written
  ("Reached: §§1–9 in full") — only this opening summary and the end-of-file Sources index (already
  known and disclosed) were never filled in. Line 16's `Status: IN PROGRESS` is correspondingly
  stale — `PASS-2-STATUS.md`'s own file-status table classifies this file as **Complete** (815
  lines). Net effect: an 815-line, fully-researched file whose promised executive summary is empty.
  **Action: write the bottom line (PASS-2-STATUS.md §2.4 already has tight, ready-made summary
  prose that could be adapted directly) and change "IN PROGRESS" to reflect actual status.**

**Everything else is narrative, not a live marker** — matches the brief's prediction that some hits
would just be mentions of the concept:
- `PASS-2-STATUS.md` lines 203–204, 267, 273 — describing other files' historical TODO counts and
  the pass's own "skeleton + TODO markers, filled incrementally" methodology. Not live.
- `players/execution-platforms.md` lines 587, 681 — honest "not reached this pass, named explicitly
  rather than silently omitted" disclosures about Multiply Labs/Iambic/etc., referencing "this
  section's original TODO" as a historical marker. Good practice, not a defect.
- `players/orchestration-vendors.md` line 20 — one-line methodology note ("File written with
  skeleton + TODOs first"); no literal TODO placeholders remain anywhere else in the file.
- `players/academic-sdls.md` line 1257 — "all six US national labs on the original TODO list" —
  narrative, describing now-completed coverage.
- `players/cloud-lab-survivors.md` line 934 — describes `academic-sdls.md` as "still mostly
  TODO/not-yet-researched itself." **This one is mildly stale** (not a "TODO" itself, but adjacent):
  academic-sdls.md's own "Coverage and gaps" section (lines 1252+) shows it's since been completed
  in depth (A-Lab dispute end-to-end, all six national labs, Liverpool/MIF, NSF PCL Test Bed).
  Low-priority, one-sentence fix if anyone's in the file anyway.

---

## 5. Structural: flat research/ vs. topics/ and players/ subdirectories

**Recommendation: don't do a big reorg. The split is mostly a defensible generation boundary. Two
light-touch fixes are worth doing; a wholesale move is not.**

The flat layout in `research/` is not arbitrary clutter — `W1` through `W8` (plus their addenda)
encode RESEARCH-PLAN.md's own numbered workstream scheme (K1–K4 kill-questions → W1–W8 research
streams), actively referenced by number throughout RESEARCH-PLAN.md, CONCEPT.md, and
PROFESSOR-QUESTIONNAIRE.md ("W6," "K2," etc.). Moving these into `topics/`/`players/` would sever a
numbering scheme that's still load-bearing — several of them (W3, W6, W7, W8) aren't superseded by
Pass 2 at all; they're primary sources Pass 2 itself cites and builds on. **Leave W1–W8 and their
addenda exactly where they are.**

The genuinely ambiguous case is the five single-subject Pass-1 deep-dives that sit outside the
W-numbering: `GINKGO-CLOUD-LAB-2026.md`, `NEUROMORPHIC-DEEPDIVE.md`, `CELLINT-BIO-DEEPDIVE.md`,
`INFERA-DEEPDIVE.md`, `IQCAPITAL-PATHC-DEEPDIVE.md`.
- Three of five (Ginkgo, Neuromorphic, Infera) are unambiguously player-shaped, and two already
  have direct Pass-2 companions in `players/`. **Recommend physically moving these three into
  `research/players/`** now that the directory exists — cheap (3 files), and it makes `players/`
  the one place to look for "everything about company X" going forward.
- `CELLINT-BIO-DEEPDIVE.md` has no Pass-2 counterpart (§1.9) — moving it is a matter of taste, not
  urgency; leave it unless doing the other three anyway.
- `IQCAPITAL-PATHC-DEEPDIVE.md` is **not** player-shaped — it's a primary-source read of an
  external VC's framework essay that defines the "Path A/B/C" vocabulary used consistently across
  *both* passes (verified: appears in 8 files spanning Pass 1 and Pass 2, no drift in meaning
  anywhere). It belongs at `research/` root as a cross-cutting reference, alongside SYNTHESIS.md
  and MARKET-SIZING.md, not filed under either subdirectory. Worth noting: no file anywhere
  hyperlinks to it by name, even though its vocabulary is used constantly — a nice-to-have, not a
  priority.

**More valuable than moving files: the cross-linking is entirely one-directional.** Every Pass-2
file that supersedes or corrects a Pass-1 file says so, clearly, in its own "Corrections to
existing research" section (§1.3, §1.5, §1.6 above). But none of the superseded Pass-1 files link
forward — they were written and committed before Pass 2 existed, and nothing has touched them
since. A reader who opens `W1-graveyard.md`, `GINKGO-CLOUD-LAB-2026.md`,
`NEUROMORPHIC-DEEPDIVE.md`, `W2-agent-customer.md`, or `W2-addendum-roboRXN-and-firms.md` cold has
no way to discover a deeper or corrected Pass-2 version exists one directory over. **Recommend a
one-line banner at the top of each of these five files** — "Extended/corrected by Pass 2, see
`players/X.md` §Y" — which costs minutes and is the actual fix for the redundancy problem, more so
than any directory move.

Keep true cross-cutting/meta docs at `research/` root regardless of what else moves: `SYNTHESIS.md`,
`PASS-2-STATUS.md`, `MARKET-SIZING.md`, `FIELD-PRIMER.md`, `PRODUCT-IDEAS-RANKED.md`,
`GLOBAL-PARTNERS.md`, `ISRAEL-PARTNERS.md`, `SCIENCE-ACCELERATORS.md` — none of these is a single
topic or player.

**Aside — a file that appeared mid-audit:** `research/STARTUP-IDEAS-PASS2.md` (445 lines) showed up
in `git status` partway through this session (filesystem timestamp 2026-09-11 11:07, after this
audit's first `git status` check), and was not part of the task's original file inventory —
evidently a concurrently-running process finished writing it during this audit. It reads as
legitimate, finished work: it explicitly scopes itself against `PRODUCT-IDEAS-RANKED.md`
("nothing here has been scored the way PRODUCT-IDEAS-RANKED.md scored its four ideas, though the
ranking in §3 borrows that file's method"), cites sources properly, and introduced no broken links
in the sweep in §2. It fits the "cross-cutting doc, keep at root" pattern above. **Flagging its
existence mainly so the user knows to glance at it before committing — it wasn't in anyone's mental
model of what's in this tree yet.**

---

## 6. CLAUDE.md / docs/agents/ sanity check

Unrelated to the research thesis, quick pass as requested.

- `CLAUDE.md` links to all three `docs/agents/*.md` files by exact relative path
  (`docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`, `docs/agents/domain.md`) — all
  three exist exactly as written. No dead references.
- `docs/agents/domain.md`'s claim that `CONTEXT.md`, `CONTEXT-MAP.md`, and `docs/adr/` are "not yet
  created" — **verified true**, confirmed via direct directory listing: none exist anywhere in the
  repo as of this audit.
- Internal consistency: `CLAUDE.md` line 9 ("Default five canonical labels") and
  `docs/agents/triage-labels.md` (whose right-hand "actual label" column is currently identical to
  the left-hand default column, with an explicit "edit the right-hand column to match whatever
  vocabulary you actually use" instruction) agree with each other — both correctly describe an
  as-yet-uncustomized state, not a contradiction. `docs/agents/issue-tracker.md`'s "PRs as a request
  surface: no" reads as an intentional template default. (Not checked: whether the five labels
  actually exist on the live GitHub repo — that's a runtime/`gh`-API check, outside a read-only
  audit of the working tree.)
- **On whether research/'s volume now argues for creating CONTEXT.md:** `domain.md`'s own examples
  (`src/ordering`, `src/billing`, an ADR titled "event-sourced orders") show this convention is
  scoped to **software-codebase** domain modeling. This repo currently has no `src/` and no code at
  all — there's no codebase domain model to document in the sense the skill means, so creating
  CONTEXT.md now would be a category mismatch, and `domain.md`'s own rule ("proceed silently...
  creates them lazily when terms or decisions actually get resolved") argues against forcing it.
  That said, there's a real adjacent observation worth naming: the research corpus already has a
  stable, load-bearing vocabulary (Claims 1–3, D1–D5, K1–K4, W1–W8, Path A/B/C) and is already
  producing dated, numbered decision records by hand — `PASS-2-STATUS.md` §4, "Corrections owed to
  existing documents," *is* an ADR log in everything but name and directory (and §3.2 above shows
  exactly the kind of drift an ADR-style discipline would have caught). **Not a blocker now — but
  if/when this project gets a `src/` tree, standing up `docs/adr/` and backfilling today's 11
  corrections plus the CONCEPT.md self-contradiction (§3.2) as the first entries would be a natural,
  cheap first use, not a new practice invented from scratch.**

---

## Prioritized punch list

1. **Fix CONCEPT.md's self-contradiction (§3.2).** §7 (lines 198–201, 209–213) and §8 (lines
   233–235) still assert the pre-Pass-2 framing — "the entire thesis is the claim that [wanting
   10,000 experiments/week] has now changed," "the AWS bet... this project leans toward," "100x
   throughput" as the decisive test — directly contradicting the revised §4 Claims and
   RESEARCH-PLAN.md's revised D1, both edited today in the same sitting. Highest-value fix in this
   audit: it's the flagship document, it's visibly self-contradictory to any careful reader
   (including the professor this is being prepared for), and the fix is a rewrite of three short
   passages, not new research.
2. **Fix the two broken links in `research/topics/frontier-labs-and-states.md`** (lines 720, 823):
   `../rent-vs-build-precedents.md` → `rent-vs-build-precedents.md`.
3. **Correct W2-agent-customer.md's A-Lab paragraph (§1.6)** — it currently reads as "materials were
   not actually novel, full stop," when the primary-sourced correction (in `academic-sdls.md` §1.4)
   shows a narrower story: 36/57 confirmed under a redefined novelty standard, a correction not a
   retraction. This file explicitly recommends itself be cited elsewhere as W6 evidence, so getting
   it right matters before that happens.
4. **Propagate the RoboRXN shutdown date into SYNTHESIS.md** (§1.3) — lines 66–69 and 164–167 still
   describe it as "still operating" with no mention of the confirmed 2026-10-28 hosted-platform
   shutdown that `players/execution-platforms.md` §5 explicitly asked to have propagated.
5. **Add the six one-line "extended/corrected by Pass 2" banners (§5)** to `W1-graveyard.md`,
   `GINKGO-CLOUD-LAB-2026.md`, `NEUROMORPHIC-DEEPDIVE.md`, `W2-agent-customer.md`, and
   `W2-addendum-roboRXN-and-firms.md` — cheaper and higher-value than any directory reorganization,
   and it's the actual fix for "a reader could hit the stale version and never know a better one
   exists," which is the underlying risk behind most of §1 and §3.

Smaller, optional cleanups if anyone's already in these files: W6-reproducibility.md's Science
Exchange description (§3.1), buyer-side-and-cros.md's empty "Bottom line up front" (§4), and the
Lilly→Arctoris and Lila-funding corrections to W1-graveyard.md (§1.5).
