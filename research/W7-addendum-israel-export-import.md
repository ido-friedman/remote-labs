# W7 Addendum — Israel dual-use export control and equipment/reagent import friction

Extends [research/W7-safety-dualuse.md](W7-safety-dualuse.md) §2 and §4, and the Israel-specific gap
noted in [research/W4-W5-domain-hardware.md](W4-W5-domain-hardware.md). Compiled 2026-09-07.

---

## 1. Does DECA govern dual-use chemicals for a small non-institutional lab?

**Correction to W7's open question: DECA is largely the wrong agency.** DECA (Defense Exports
Control Agency, Ministry of Defense) is the licensing authority for **military-end-use** items —
Missile Technology Control Regime items, Wassenaar Munitions List items, and Wassenaar Dual-Use
List items destined for military end users. [DECA official page](https://english.mod.gov.il/Departments/Pages/DefenseExportsControlAgency.aspx)

**Civilian dual-use chemicals — including the Australia-Group-aligned CW-precursor list — are
administered separately, by the Ministry of Economy and Industry's Export Control Agency (MOE-ECA,
formerly the "Chemistry Administration"),** not DECA, since Jan 1, 2007. MOE-ECA maintains Israel's
"Chemical, Biological and Nuclear-Items List," a collation of the Australia Group, Nuclear Suppliers
Group, and Chemical Weapons Convention lists, plus the Wassenaar dual-use list for non-military end
uses. Israel is not an Australia Group member but voluntarily implements equivalent controls and
requires authorization for listed exports regardless. [gov.il — Export Control Agency, MOE](https://www.gov.il/en/pages/duexportcontrol-info) ·
[Lexology — Israel's Civilian Dual-Use Export Control List for 2021](https://www.lexology.com/library/detail.aspx?g=daeb1913-4702-4e5f-bb45-35ba170d621d)

**This is an export regime, not an import/domestic-R&D-use regime.** Everything found — DECA,
MOE-ECA, the Wassenaar/Australia Group-aligned lists — governs what may be *exported from* Israel
(goods, technology, technical assistance, brokering), not what a lab may *acquire and use inside
Israel* for research. No source found imposes an MOE-ECA or DECA license requirement on domestically
buying/importing small quantities of Australia-Group-listed precursor chemicals for R&D use. That
question — acquisition/import for domestic use — instead falls to: (a) the Controlled Substances
Ordinance / IADA scheduling regime already noted in W7 §4 for anything drug-precursor-adjacent, and
(b) ordinary customs/import clearance (§3 below). **Net revision to W7's flagged gap:** the "does
DECA apply" question was slightly mis-scoped — the real open item is narrower and more tractable:
whether MOE-ECA's civilian dual-use list creates an *acquisition-side* control (as opposed to only
an export-side one) for a lab that only ever buys domestically/imports and never re-exports. Not
resolved by this pass; still worth a direct question to MOE-ECA or a trade-compliance lawyer, but
now correctly scoped to the right agency (MOE-ECA, not DECA).

**Recency flag:** a new bill, *"Law for the Regulation of Foreign Trade: Control of Civil Dual-Use
and CBRN Exports, 5786-2026,"* was published for public comment 2026-03-26 (comment period closed
2026-04-25; no effective date announced as of this research pass, 2026-09-07). It adds a catch-all
control on *non-controlled* items where WMD/sanctions-evasion/terrorism concerns exist, and expands
licensing to brokering, transshipment, and technical-assistance activities — all still framed as
export control, not import/acquisition control. Worth re-checking whether this has passed by the
time of any Israel launch decision. [Shibolet & Co. — Q1 2026 update](https://www.shibolet.com/en/q1-2026-international-trade-regulation-update-key-developments-and-new-israeli-dual-use-export-control-bill/) ·
[Shibolet & Co. — "A Paradigm Shift for Exporters"](https://www.shibolet.com/en/client-alert-israels-proposed-new-dual-use-export-control-law-a-paradigm-shift-for-exporters/)

## 2. Practical read for this project

Since the project's model is *inbound* physical experiments (customers submit requests, the lab
acquires/uses reagents domestically, and only a data/measurement result crosses any border — not
the chemicals themselves), the export-control regime described in W7 §2 and above is likely **not
the binding constraint** unless the lab later ships physical samples or listed reagents/equipment
out of Israel, or provides "technical assistance" to a foreign end user in a way that trips the
catch-all. The binding constraints are more likely to be the domestic acquisition-side regimes: the
Controlled Substances Ordinance (already flagged in W7 §4) and ordinary customs/import clearance
(below) — plus, if any equipment or protocol know-how is later transferred abroad, MOE-ECA export
licensing would become live. This reframes W7's liability/gating question slightly: the sharpest
near-term compliance risk is *domestic acquisition of controlled precursors*, not export licensing.

## 3. General reagent and lab-equipment import friction into Israel

- **Classification:** Israel Customs uses the Harmonized System (HS); the Customs and Purchase Tax
  Tariff sets duty rates per HS code. Israeli Customs offers a free pre-ruling classification
  service — request requires a detailed goods description, technical catalog, and potentially a
  physical sample, lab test results, or authorization from a relevant government agency (relevant if
  a reagent is separately regulated, e.g. under the Controlled Substances Ordinance or Industrial
  Chemicals Registering Law). Misclassification or undervaluation risks penalties up to 300% of
  evaded tax. [trade.gov — Israel Import Requirements](https://www.trade.gov/country-commercial-guides/israel-import-requirements-and-documentation)
- **ATA Carnet (temporary, duty-free import):** explicitly covers "science equipment, raw materials
  and samples used for research and development" — goods can stay up to one year but must be
  re-exported to the country of origin (not consumed/used up), administered in Israel by the
  Federation of Israeli Chambers of Commerce (FICC). This fits reusable instruments better than
  consumable reagents, since reagents are used up rather than re-exported.
  [trade.gov — Israel Import Taxes and Duties, Exemption Routes and Temporary Importations](https://www.trade.gov/market-intelligence/israel-import-taxes-and-duties-exemption-routes-and-temporary-importations)
- **"Green route" duty/tax exemption:** available for non-commercial-purpose imports (e.g. equipment
  addressed to healthcare organizations); exact eligibility depends on the importing entity's
  classification — unclear whether a for-profit remote-labs company would qualify, or only
  nonprofit/institutional entities. **Gap:** not resolved here, needs direct confirmation with
  Israeli Customs or a customs broker.
- **Clearance time:** no specific timeframe found for small-business import clearance in this pass —
  flagged in the source material itself as needing direct contact with Israeli Customs or a broker.
  **Gap**, carried forward.
- **Consumable reagents** (the actual ongoing cost driver, vs. one-time equipment import) are not
  addressed by ATA Carnet (which requires re-export) — ordinary commercial import + duty applies,
  gated by HS classification and, for anything precursor/controlled-substance-adjacent, by the
  Controlled Substances Ordinance / IADA process already flagged in W7 §4.

## 4. Net read against RESEARCH-PLAN.md / W7 prior

The plan's W5 gap ("Israel-specific: import duty and lead times on instruments, reagent/chemical
import friction") is now partially filled: instrument import has a real, usable duty-free path (ATA
Carnet) for one-year temporary use, but ongoing reagent consumption does not, and controlled/precursor
chemicals face an additional domestic-acquisition licensing question that is still open. The
export-control regime (DECA/MOE-ECA/Australia Group-aligned lists) that W7 flagged as unconfirmed
turns out to be the wrong lever for a lab that only imports and uses reagents domestically — it
matters only if results, samples, equipment, or know-how are later sent abroad. **Remaining gaps,
both requiring direct contact rather than further desk research:** (a) whether MOE-ECA's civilian
dual-use list imposes any acquisition-side (not just export-side) control, and (b) actual customs
clearance time and green-route eligibility for a small for-profit lab.

---

## Sources

- [DECA official page (Ministry of Defense)](https://english.mod.gov.il/Departments/Pages/DefenseExportsControlAgency.aspx)
- [gov.il — Export Control Agency, Ministry of Economy and Industry](https://www.gov.il/en/pages/duexportcontrol-info)
- [Lexology — Israel's Civilian Dual-Use Export Control List for 2021](https://www.lexology.com/library/detail.aspx?g=daeb1913-4702-4e5f-bb45-35ba170d621d)
- [Lexology — Israeli Civilian Dual Use Export Controls, opportunity for amnesty](https://www.lexology.com/library/detail.aspx?g=0e7307d8-dbe5-459e-9586-7d6034e20325)
- [Shibolet & Co. — Q1 2026 International Trade Regulation Update](https://www.shibolet.com/en/q1-2026-international-trade-regulation-update-key-developments-and-new-israeli-dual-use-export-control-bill/)
- [Shibolet & Co. — Israel's Proposed New Dual-Use Export Control Law, "A Paradigm Shift for Exporters"](https://www.shibolet.com/en/client-alert-israels-proposed-new-dual-use-export-control-law-a-paradigm-shift-for-exporters/)
- [Arms Control Association — The Australia Group at a Glance](https://www.armscontrol.org/factsheets/australia-group-glance)
- [trade.gov — Israel Import Requirements and Documentation](https://www.trade.gov/country-commercial-guides/israel-import-requirements-and-documentation)
- [trade.gov — Israel Import Taxes and Duties, Exemption Routes and Temporary Importations](https://www.trade.gov/market-intelligence/israel-import-taxes-and-duties-exemption-routes-and-temporary-importations)
