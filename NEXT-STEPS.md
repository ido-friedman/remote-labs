# Next Steps

Action plan synthesizing [RESEARCH-PLAN.md](RESEARCH-PLAN.md)'s staged gates, everything found in
[research/](research/), and the ranking in [research/PRODUCT-IDEAS-RANKED.md](research/PRODUCT-IDEAS-RANKED.md).
Written 2026-09-07. This supersedes RESEARCH-PLAN.md §5's sequencing table with what's actually
known now — treat this as the live plan, RESEARCH-PLAN.md as the reasoning behind it.

---

## 0. What changed since RESEARCH-PLAN.md was written

RESEARCH-PLAN.md assumed the Weizmann professor was the one door in. Research since then found a
**second, faster door**: INIES (Bar-Ilan + Technion electrochemical energy storage institute)
already runs a live external-company access model with 6+ companies inside it, and it's
domain-matched to electrochemistry — the plan's own front-runner. That changes stage 0: there are
now two meetings to run in parallel, not one, and INIES may actually move faster than Weizmann
because it isn't a cold intro to a single professor, it's an institution already set up to take
outside companies. See [ISRAEL-PARTNERS.md](research/ISRAEL-PARTNERS.md) §1.

---

## 1. Meetings to set up now (parallel, no dependency between them)

### 1a. Weizmann professor meeting
Already planned. Bring [PROFESSOR-QUESTIONNAIRE.md](PROFESSOR-QUESTIONNAIRE.md) as-is. This is
still the meeting most likely to move D1/D3 and answer K1/K2 directly from a working scientist.

### 1b. INIES outreach (new, equal priority)
**Why first, not just added:** it's the only place found anywhere — Israel or globally — that
already lets an outside company be a customer. Getting in the door here tests D1 (Version A) at
essentially zero cost, and is a faster path to a real pilot than building anything.
**Ask:** same posture as the professor meeting — no pitch, no equity ask. Frame it as: "you
already let outside companies use INIES — I want to understand how that works, and whether a
free scheduling/orchestration layer on top of it would be useful to you or your resident
companies." This one conversation can validate the entire "self-serve execution API,
electrochemistry" idea (Idea A in PRODUCT-IDEAS-RANKED.md) against real, current users.
**Prep questions**, adapted from the professor questionnaire:
- How does a company become a resident/customer today — what's the actual process?
- What does scheduling/queueing across the 6+ companies currently look like? Is that painful?
- Would any of the 6+ resident companies want programmatic (API) access instead of however they
  book time today?
- Same core question as the professor meeting: if throughput were 100x, what changes?

### 1c. Gamry → Novonix/Avrion introduction (new, opportunistic)
Gamry already has a confirmed technical partnership with Novonix/Avrion — a real, paying
electrochemistry-testing buyer ([GLOBAL-PARTNERS.md](research/GLOBAL-PARTNERS.md) §1). Worth a
direct, low-key outreach to Gamry (not a cold pitch — ask about their partner program, mention
building on ToolkitPy) to see if a warm path to Novonix/Avrion opens up. Lower priority than 1a/1b
— this is upside, not a gate.

---

## 2. Desk research still open (do in parallel with the meetings, not instead of them)

Only items that are genuinely still web-researchable — everything that needs a live person is in
§1 or §3 instead. Pulled from [SYNTHESIS.md](research/SYNTHESIS.md) §11 and what the later
addenda didn't close:

1. **Insilico/Chai/EvolutionaryScale-style scan, one more pass on newer entrants.** The 2026 scan
   already found Ginkgo relaunched "Ginkgo Cloud Lab" (March 2026) with an AI protocol-compatibility
   agent — worth a dedicated look at whether it ships any self-serve API, since if it does, that's
   the first real Path C entrant found anywhere and directly affects urgency.
2. **Y Combinator's Neuromorphic (S26)** — flagged in [GLOBAL-PARTNERS.md](research/GLOBAL-PARTNERS.md)
   §5 as a company already doing something adjacent (robots operating existing wet labs via
   natural-language interfaces). Worth a dedicated deep-dive: competitor, complementary, or
   acquirable-relationship candidate?
3. **IQ Capital's published thesis** — read it directly and in full (not just the excerpt found).
   If they've already scoped Path C this precisely, understanding exactly what they think is
   missing is higher-leverage than more general market scanning.

---

## 3. Direct-contact items that are not web-researchable (queue these, don't keep searching)

These came up repeatedly across the research pass and every addendum confirmed they need a person,
not a search query:

1. **Israel-qualified tech/product liability lawyer** — remote physical execution liability has no
   citable doctrine anywhere ([W7-safety-dualuse.md](research/W7-safety-dualuse.md) §5). Get a
   referral, even for a single paid consult, before any pilot runs a real experiment for a real
   customer.
2. **MOE-ECA direct query** — whether Israel's dual-use chemical export-control list gates
   domestic *acquisition*, not just export, remains unresolved after two research passes
   ([W7-addendum2](research/W7-addendum2-moe-eca-and-2026-update.md)). This is a phone call or
   email to the regulator, not more search.
3. **Weizmann core-facility rate card** — unreachable via three independent web routes
   ([W8-addendum](research/W8-addendum-weizmann-hebrew-search.md)). Ask directly at the professor
   meeting (§1a) or via a follow-up email to Weizmann's core-facility office.

---

## 3a. New timing signal from pass 2: BIOSECURE Act grandfathering window

Added 2026-09-11 — see [research/PASS-2-STATUS.md §2.4](research/PASS-2-STATUS.md) and
[research/topics/buyer-side-and-cros.md §5](research/topics/buyer-side-and-cros.md). The
BIOSECURE Act is pushing Western pharma away from WuXi-dependent Chinese CRO capacity. Firms with
existing WuXi-dependent contracts sit inside a **live five-year grandfathering window** and have
been explicitly advised by counsel (Arnold & Porter, June 2026) to start negotiating transition
plans now. This is **the only externally-imposed clock found across two full research passes** —
everything else in this plan is "whenever the professor/INIES conversations happen to land."
Practically: if a pilot customer or design partner ever needs to be pitched with real urgency
rather than "no rush," pharma capacity displaced by BIOSECURE is the one dated, real deadline to
reference — not because Remote Labs is positioned to serve that specific demand yet (it isn't,
Remote Labs has no regulated-pharma capability), but because it's evidence that *some* capacity
buyers are being forced off their default supplier on a clock they didn't choose, which is exactly
the kind of forcing function K1 has otherwise never observed.

## 4. Decision gates (unchanged from RESEARCH-PLAN.md §5, restated with what now triggers them)

| Gate | What passes it | What we now know that's new |
|---|---|---|
| **Stage 0** | Professor meeting *and* INIES conversation both happened; both confirm or deny overhead≫physics and the 100x-throughput question | INIES adds a second, faster data point than the plan originally had |
| **Stage 1** | One domain, one experiment class, named and defended | Electrochemistry now has confirmed real buyers (Novonix/EL-CELL/NEI) and a confirmed access precedent (INIES) — the strongest case this domain has had yet |
| **Stage 2** | Cost floor known two ways (own vs. rent) | W5's Gamry ToolkitPy path + Israel import-friction addendum give most of this already; INIES may also answer the "rent" side directly |
| **Stage 3** | Software built against borrowed hardware; one scientist uses it twice unprompted | INIES's resident companies are a plausible pilot audience for this, not just the professor's lab |
| **Stage 4** | Working closed loop + one scientist who wants it | Unchanged — only real usage decides this |

**No capex before stage 4, still.** Nothing above changes that discipline — it just gives stage 0
two doors instead of one, and makes electrochemistry a stronger stage-1 pick than it was when
RESEARCH-PLAN.md was first written.

---

## 5. Suggested order of operations (next 2–4 weeks)

1. Send the INIES outreach and the Weizmann professor request in the same week — they don't block
   each other.
2. While waiting on responses: close the two remaining desk-research items in §2 (Ginkgo Cloud
   Lab's API status, Neuromorphic/YC deep-dive) — both are fast and could change urgency.
3. Get the liability-lawyer referral moving now (§3.1) — legal consults have their own lead time
   and don't depend on either meeting's outcome.
4. After both meetings: update RESEARCH-PLAN.md §7 (open decisions) directly, using the "after the
   meeting" checklist already in [PROFESSOR-QUESTIONNAIRE.md](PROFESSOR-QUESTIONNAIRE.md) §4 —
   apply the same checklist to the INIES conversation.
5. Only then decide whether stage 1 (pick one domain, defend it) is ready to close, or needs a
   third conversation.
