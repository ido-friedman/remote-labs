# Funds look-through: how much "remote / self-driving labs" can you buy in one fund?

Compiled 2026-12-29. Desk research, not investment advice.

## How to read the evidence

**No source page was opened directly.** The network settings blocked every fund, SEC and data host tried, through both `curl` and WebFetch. Every figure below comes from web-search extracts of the linked page.

- **[P]**: the linked page belongs to the issuer, index provider or SEC, but was seen only as an extract.
- **[S]**: secondary source (data aggregator or press), also seen only as an extract.
- **Calc**: my own sum of the cited weights.
- Most look-throughs cover the top 25 holdings or a partial list, so **the totals are floors, not full counts**, and dates differ between funds.

## Bottom line

1. **No good fund exists for this theme.** Searches found no ETF dedicated to self-driving labs, cloud labs or lab automation. That is an absence of results, not proof.
2. **Pure lab automation is about 1–2% of the funds where it could be dated.** In practice it means one stock, Tecan. ROBO may reach about 3% (Tecan plus Azenta), but only on undated data.
3. **What you can buy is a neighbour of the theme:** broad life-science tools (Thermo Fisher, Danaher, Agilent, Illumina) or genomics and AI-biotech.
4. **Highest exposure found is a US mutual fund, not an ETF:** Fidelity FSMEX, about 52% in named tools companies. It has about a third in two stocks, and sources conflict on whether it accepts new investors.
5. **Among UCITS ETFs there is a trade-off.** BTECH is the closest fit but tiny (about €25m) and swap-based. DOCT is large and cheap enough, but only about a sixth of its index was identified as on-theme.

## Categories

| Code | Meaning | Names counted |
|---|---|---|
| (a) | Lab automation / liquid handling as the main business | Tecan, Azenta |
| (b) | Broad life-science tools | Thermo Fisher, Danaher, Agilent, Waters, Mettler-Toledo, Illumina, 10x Genomics, Twist, PacBio, Qiagen, Bio-Rad, Bio-Techne, Bruker, Repligen, Revvity |
| (c) | AI drug discovery / techbio | Recursion, Schrödinger, Absci, Generate Biomedicines, Relay, XtalPi |
| Shown separately, not counted | Research services and data-led diagnostics | IQVIA, Lonza, Medpace, Charles River, Eurofins, WuXi, Tempus AI |

These assignments are my judgement. Two matter most:

- **Danaher is in (b), but has real automation exposure.** It announced an autonomous lab at Abcam on 2026-10-07, using automation developed with Automata, in which it invested in January 2026 ([Danaher release](https://www.prnewswire.com/news-releases/danaher-accelerates-life-sciences-research-with-new-ai-powered-autonomous-lab-302900563.html) [P]; [HPCwire](https://www.hpcwire.com/off-the-wire/danaher-accelerates-life-sciences-research-with-new-ai-powered-autonomous-lab/) [S]). No revenue share for automation was found.
- **Twist and 10x are genomics tools.** They are linked to automated labs only indirectly. Without them, ARKG and HLTH fall sharply.

## Ranking by theme exposure found

| # | Fund | (a) | (b) | (c) | Total (Calc) | Holdings date | Cost | Size |
|---|---|---|---|---|---|---|---|---|
| 1 | FSMEX (US mutual fund) | none seen | 52.3% | none seen | **≥52%** | 2026-08-31 | 0.62% | $3.57bn |
| 2 | ARKG (US; UCITS version exists) | none seen | 20.5% | 12.5% | **≥33%** | 2026-12-07 | 0.75% | $1.76bn US; ~$120m UCITS |
| 3 | BTECH (UCITS) | unknown | 29.4% | none seen | **≥29%** (index) | undated, 2026 | 0.38% | ~€25m |
| 4 | HLTH (US) | none seen | 20.2% | 8.8% | **≥29%** | 2026-12-17 (one weight 12-08) | 0.75% | $48.2m |
| 5 | GNOM (US; UCITS version exists) | none seen | 18.0% | none seen | **≥18%** | 2026-11-25 | 0.50% | $110.8m |
| 6 | DOCT (UCITS) and HTEC (US), same index | 1.6% | 14.5% | none seen | **≥16%** (index) | 2026-08-31 | 0.49% / 0.68% net | $414m / ~$111m |
| 7 | ROBO (US and UCITS) | ~3% | 1.5% | none seen | **~4.5%, weak data** | mixed / undated | 0.95% / 0.80% | $1.73bn / $1.73bn |
| 8 | HEAL (Global X, US) | none seen | none seen | 3.5% | **≥3.5%** | 2026-12-01 | 0.50% | $31.2m |
| 9 | KURE (US) | none seen | none seen | 1.5% | **≥1.5%** | 2026-09-30 | 0.65% net | $112.3m |
| 10 | BOTZ (US and UCITS) | 1.1% | none seen | none seen | **≥1%** | 2026-11-27 | 0.68% / 0.50% | $2.81bn / $144.6m |
| – | AIHC | – | – | – | no holdings found | – | 0.75% | none found |

"None seen" means the name did not appear in the extract. It does not prove a zero weight. Positions 2–4 are too close, and too differently dated, to separate with confidence.

**On category (a) alone the order changes:** ROBO (~3%, weak data), then DOCT/HTEC (1.6–1.9%), then BOTZ (~1.1%).

## Fund by fund

### 1. FSMEX: Fidelity Select Medical Technology and Devices Portfolio

- **Counted, 2026-08-31:** Thermo Fisher 17.59, Danaher 14.04, Waters 4.27, Agilent 3.90, 10x 3.73, Illumina 3.19, Repligen 2.70, Revvity 1.48, Bruker 1.38 = 52.28% (Calc). Sources: [Fidelity Q&A](https://www.fidelity.com/bin-public/060_www_fidelity_com/documents/SHDOCS/FSMEX/hosts/sh_comm_pmqa.000354.RETAIL_pdf.pdf) [P] for the largest names; [StockAnalysis](https://stockanalysis.com/quote/mutf/FSMEX/holdings/) [S] for the rest.
- **Not counted:** West Pharmaceutical 4.08%, IQVIA 3.04% (same sources).
- **Fidelity's own sector figure:** Life Sciences Tools & Services about 67% at 2026-10-31; 61 holdings, top ten 64% ([Fidelity](https://fundresearch.fidelity.com/mutual-funds/summary/316390475) [P]). That sector is wider than my category (b).
- **Cost and size:** 0.62% (prospectus 2026-04-29); $3.57bn at 2026-10-31 ([Fidelity](https://fundresearch.fidelity.com/mutual-funds/summary/316390475) [P]).
- **Risks:** non-diversified. Thermo Fisher 19.52% and Danaher 13.01% at 2026-10-31 ([Morningstar](https://www.morningstar.com/funds/xnas/fsmex/quote) [S]), so about a third sits in two stocks. Five-year return to 2026-09-30 was -0.48% against 13.79% for the S&P 500 ([Fidelity](https://institutional.fidelity.com/app/funds-and-products/354/select-medical-technology-and-devices-portfolio-fsmex.html) [P]).
- **Access is unresolved:** a [Fidelity institutional page](https://institutional.fidelity.com/app/funds-and-products/354/select-medical-technology-and-devices-portfolio-fsmex.html) [P] carries "closed to new investors" text, while [Morningstar](https://www.morningstar.com/funds/xnas/fsmex/quote) [S] says open at 2026-12-19. The rule for non-US investors was not found.

### 2. ARKG: ARK Genomic Revolution

- **(b), 2026-12-07:** Twist 7.67, 10x 7.40, Illumina 4.34, PacBio 1.10 = 20.51% (Calc).
- **(c), 2026-12-07:** Absci 5.89, Schrödinger 3.04, Recursion 2.45, Generate 1.11 = 12.49% (Calc). The highest (c) figure found.
- **Not counted:** Tempus AI 8.42%, the largest holding. All from [Slickcharts](https://www.slickcharts.com/etf/ark-invest/ARKG) [S], 35 holdings.
- **Cost and size, US:** 0.75%, $1.76bn, portfolio date 2026-12-17 ([Morningstar](https://www.morningstar.com/etfs/bats/arkg/quote) [S]).
- **UCITS version:** IE000O5M6XO1, 0.75% ([justETF](https://www.justetf.com/en/etf-profile.html?isin=IE000O5M6XO1) [S]); $122.5m and 33 holdings at 2026-09-30 ([ARK Europe factsheet](https://europe.ark-funds.com/wp-content/uploads/2024/05/ARK-Factsheet-ARKG-Italian.pdf) [P]). The weights above are for the US fund; the UCITS fund may differ.
- **Risk:** actively managed and concentrated in small, volatile companies. This is a genomics bet with AI drug discovery attached, not a lab-infrastructure bet.

### 3. BTECH: Fineco AM MarketVector Bioproduction Tech and Tools Sustainable UCITS ETF

- **Best thematic fit among the ETFs.** The index takes companies with at least 50% of revenue from bioproduction and related lines, including laboratory technologies, contract research, contract manufacturing and clinical diagnostics ([MarketVector](https://www.marketvector.com/indexes/sector/marketvector-bioproduction-tech-and-tools-esg) [P]).
- **Counted (index weights):** Agilent 5.40, Thermo Fisher 5.01, Danaher 4.94, Waters 4.72, Illumina 4.30, Mettler-Toledo 3.46 = 27.83%, plus Repligen 1.52 ([MarketVector list](https://www.marketvector.com/equity-indices?orderBy=country&direction=DESC&page=4&perPage=500) [P]) = 29.35% (Calc).
- **Not counted:** Natera 5.50, Lonza 4.72, IQVIA 4.62, West 3.24. The index has 49–50 members; most were not visible, so the true tools share is probably higher. Tecan's membership is unknown.
- **Date:** the index snapshots are undated and show a next review of 2026-12-11, so they predate that review.
- **Cost, domicile, listing:** 0.38%, Ireland, Borsa Italiana (IE000RWFQT12), launched 2023-10-26 ([justETF](https://www.justetf.com/en/etf-profile.html?isin=IE000RWFQT12) [S]; [Borsa Italiana](https://www.borsaitaliana.it/borsa/etf/dettaglio.html?isin=IE000RWFQT12&mic=ETFP&lang=en) [P]).
- **Structure risk:** returns come from an unfunded total return swap, expected at 95–105% of assets ([supplement](https://finecoassetmanagement.com/documents/Supplements/IE000RWFQT12.pdf) [P]). The stocks actually held can be unrelated, such as ServiceNow and Tesla ([TipRanks](https://www.tipranks.com/etf/it:btech) [S]). The investor gets the index return but takes counterparty risk.
- **Closure risk, high:** €14.46m (class A) plus €10.82m (class J), about €25m at 2026-06-30 ([semi-annual accounts](https://finecoassetmanagement.com/wp-content/uploads/2026/10/Unaudited-Semi-Annual-Financial-Statements-Set-III.pdf) [P]). No closure notice was found.

### 4. HLTH: Tema Healthcare AI ETF

- **(b), 2026-12-17:** 10x 6.50, Illumina 4.61, Thermo Fisher 4.55, Twist 4.52 = 20.18% (Calc; [StockAnalysis](https://stockanalysis.com/etf/hlth/holdings/) [S]).
- **(c):** Relay 2.81, Generate 2.64, Absci 2.42 (same source and date), plus Schrödinger 0.97 at 2026-12-08 ([Tema holdings file](https://temaetfs.com/hubfs/Website/Holdings/HLTH-holdings-12082026.xlsx?temaHoldingsCacheBuster=1796868130439) [P]) = 8.84% (Calc).
- **Not counted:** Tempus AI 2.81%. Much of the rest is ordinary biotech and devices.
- **Cost and size:** 0.75%, launched 2026-07-21 ([Tema release](https://temaetfs.com/press/tema-launches-healthcare-ai-etf-hlth) [P]); $48.2m and 35 holdings at 2026-12-24 ([Tema](https://temaetfs.com/hlth) [P]).
- **Risk:** five months of history and still below $50m.

### 5. GNOM: Global X Genomics & Biotechnology

- **(b), 2026-11-25:** Bio-Techne 4.53, Qiagen 4.46, Illumina 3.15, 10x 3.02, Twist 2.82 = 17.98% (Calc; [StockAnalysis](https://stockanalysis.com/etf/gnom/holdings/) [S]). GenScript, 2.75%, would lift this to 20.7%.
- **Rest:** mostly drug developers (BioMarin, Praxis, Vertex, Moderna).
- **Cost and size:** 0.50%, $110.8m, 49 holdings at 2026-12-24 ([Global X](https://www.globalxetfs.com/funds/gnom) [P]). A [UCITS version](https://stockanalysis.com/quote/swx/GNOM/holdings/) [S] trades in London and on SIX; its cost and size were not checked.

### 6. DOCT and HTEC: ROBO Global Healthcare Technology and Innovation Index

Both funds track the same index, so the look-through is the same apart from timing.

**Index weights, 2026-08-31** ([VettaFi constituents](https://vettafi-docs.b-cdn.net/Factsheets/HTEC%20Index%20Constituents.pdf) [P], 62 members):

| Category | Names | Sum (Calc) |
|---|---|---|
| (a) | Tecan 1.59 | 1.59% |
| (b) | Twist 3.06, Thermo Fisher 2.12, Illumina 1.97, Danaher 1.66, Bio-Rad 1.62, Qiagen 1.49, Agilent 1.43, Revvity 1.17 | 14.52% |
| (c) | none in the extracts; Recursion, Schrödinger and Certara did not appear | – |
| Not counted | IQVIA 2.12, Tempus AI 2.12, Medpace 1.97, Charles River 1.92, Lonza 1.72, Eurofins 1.55 | 11.40% |

- **The index provider counts more generously.** The [HTEC factsheet](https://7764048.fs1.hubspotusercontent-na1.net/hubfs/7764048/Factsheets/ETF/HTEC%20ETF%20Factsheet.pdf) [P] gives "Process Automation" 14% and Genomics 18% at 2026-09-30. Only Tecan could be identified as a dedicated lab-automation company, so do not read that 14% as pure automation.
- **Most of the fund is something else:** medical instruments, robotic surgery, diagnostics and telehealth (same factsheet).

**DOCT check**

| Earlier claim | Result |
|---|---|
| TER 0.49% | Confirmed ([justETF](https://www.justetf.com/en/etf-profile.html?isin=IE00BK5BC677) [S]) |
| ~$414m | Confirmed: $414.0m at 2026-12-24 ([L&G](https://fundcentres.landg.com/en/uk/institutional/fund-centre/ETF/Healthcare-Technology-&-Innovation/) [P]) |
| ~74 holdings | Doubtful: L&G shows 61 index constituents at 2026-11-30 (same page); 74 is [StockAnalysis](https://stockanalysis.com/quote/swx/DOCT/holdings/) [S], 2026-12-17. Difference unexplained |

- Ireland-domiciled, physical full replication, launched 2019-07-02. Listed in London (DOCT, DOCG), Xetra (XMLH), Borsa Italiana and SIX ([L&G](https://fundcentres.landg.com/en/uk/institutional/fund-centre/ETF/Healthcare-Technology-&-Innovation/) [P]).
- **Weights at 2026-12-17:** Tecan 1.94, Thermo Fisher 2.21, Danaher 1.89, Twist 1.87, Illumina 1.86, Agilent 1.81 ([StockAnalysis](https://stockanalysis.com/quote/swx/DOCT/holdings/) [S]). These six sum to 11.6% (Calc), from the top 25 only.
- **Closure risk:** low on size.

**HTEC check**

| Earlier claim | Result |
|---|---|
| 0.68% | Confirmed as the *net* figure; gross is 0.80% ([factsheet](https://7764048.fs1.hubspotusercontent-na1.net/hubfs/7764048/Factsheets/ETF/HTEC%20ETF%20Factsheet.pdf) [P]). That document ends the waiver on 2026-08-31; an August 2026 trust prospectus shows waivers to 2027-08-31, but the extract did not tie the table to HTEC |
| ~$76m | Out of date: $76.5m at 2026-08-31 ([Schwab](https://www.schwab.wallst.com/schwab/Prospect/research/etfs/reports/reportRetrieve.asp?reportType=etfrc&symbol=HTEC) [S]), $110.7m at 2026-10-22 ([P&I](https://etf.pionline.com/fund/HTEC) [S]). Annual report: $53.3m at 2026-04-30 ([SEC](https://www.sec.gov/Archives/edgar/data/1452937/000121390026074288/ea0294824-01_ncsr.htm) [P]) |
| Tecan ~1.9% | Confirmed by a secondary source: 1.87% at 2026-10-13 ([StockAnalysis](https://stockanalysis.com/etf/htec/holdings/) [S]) |

- **Return history:** one year 44.7%, five years -0.4%, to 2026-09-30 ([AAII](https://www.aaii.com/etf/ticker/HTEC) [S], annualisation not stated). A strong recent year sits on a flat five years.

### 7. ROBO: ROBO Global Robotics and Automation

- **(a):** Tecan 1.56% ([Schwab](https://www.schwab.wallst.com/schwab/Prospect/research/etfs/schwabETF/index.asp?type=holdings&symbol=ROBO) [S]) and Azenta 1.56% ([YCharts](https://ycharts.com/companies/ROBO/holdings) [S]), about 3.1% (Calc). **Both undated.** Neither was in the top 25 at 2026-11-19, and a large Azenta sale was logged in December 2025 ([Quiver](https://www.quiverquant.com/etf/ROBO%20Global%20Robotics%20&%20Automation%20Index%20ETF) [S]), so this may be overstated.
- **(b):** Illumina 1.51% at 2026-11-19 ([StockAnalysis](https://stockanalysis.com/etf/robo/holdings/) [S]).
- **Healthcare overall:** 7% at 2026-09-30 ([factsheet](https://7764048.fs1.hubspotusercontent-na1.net/hubfs/7764048/Factsheets/ETF/ROBO%20ETF/ROBO%20ETF%20Factsheet.pdf) [P]).
- **Cost and size:** US 0.95%, $1.73bn at 2026-11-30 ([Fidelity](https://digital.fidelity.com/prgw/digital/research/quote/dashboard/summary?symbol=ROBO) [S]). UCITS (IE00BMW3QX54) 0.80%, $1,726m at 2026-08-31 ([L&G factsheet](https://www.justetf.com/servlet/download?isin=IE00BMW3QX54&documentType=MR&country=DE&lang=en) [P]).
- An industrial robotics fund, not a lab fund.

### 8. HEAL: Global X HealthTech

- **(c), 2026-12-01:** Recursion 1.96, Schrödinger 1.58 = 3.54% (Calc). Tempus AI 3.51% not counted ([StockAnalysis](https://stockanalysis.com/etf/heal/holdings/) [S]). The fund is otherwise digital health.
- **Cost and size:** 0.50%, $31.2m, 40 holdings at 2026-12-24 ([Global X](https://www.globalxetfs.com/funds/heal) [P]). Closure risk elevated.
- **Ticker trap:** the *iShares Healthcare Innovation UCITS ETF* also trades as HEAL (IE00BYZK4776, 0.40%, about $1.63bn at 2026-10-30, [BlackRock](https://www.blackrock.com/ch/individual/en/products/284216/ishares-healthcare-innovation-ucits-etf-fund) [P]). It is a different, broad fund of roughly 200 stocks. Its tools weight was not found, so it is unranked.

### 9. KURE: KraneShares MSCI All China Health Care

- **(c):** XtalPi 1.53% at 2026-09-30 ([KraneShares](https://kraneshares.com/healthcare-etf-china-may-control-a-key-bottleneck-in-ai-drug-discovery/) [P]).
- **Not counted (contract research and manufacturing):** WuXi Biologics 7.87% at 2026-12-23 ([KraneShares](https://kraneshares.com/etf/kure/) [P]); WuXi AppTec 5.44% at 2026-07-31 ([Fidelity](https://digital.fidelity.com/prgw/digital/research/quote/dashboard/summary?symbol=KURE) [S]).
- **Cost and size:** 0.65% net, 0.79% gross ([Fidelity](https://digital.fidelity.com/prgw/digital/research/quote/dashboard/summary?symbol=KURE) [S]); $112.3m at 2026-12-23 ([KraneShares](https://kraneshares.com/etf/kure/) [P]). Adds single-country risk.

### 10. BOTZ: Global X Robotics & Artificial Intelligence

- **(a):** Tecan about 1.08% at 2026-11-27 ([StockAnalysis](https://stockanalysis.com/etf/botz/holdings/) [S]); about 1.0–1.1% in the UCITS fund, September–October 2026 ([StockAnalysis](https://stockanalysis.com/quote/lon/BOTZ/holdings/) [S]).
- **Cost and size:** US 0.68%, $2.81bn at 2026-12-28 ([Global X](https://www.globalxetfs.com/funds/botz) [P]). UCITS (IE00BLCHJB90) 0.50% ([justETF](https://www.justetf.com/en/etf-profile.html?isin=IE00BLCHJB90) [S]), $144.6m and 58 holdings at 2026-12-24 ([Global X EU](https://globalxetfs.eu/funds/botz) [P]).
- Mostly Keyence, Fanuc, ABB and Intuitive Surgical.

### AIHC: Tuttle Capital AI Drug Discovery ETF

- **Not confirmed as trading.** A registration statement with a prospectus dated 2026-10-07 names the ticker, Cboe BZX and a 0.75% fee ([SEC](https://www.sec.gov/Archives/edgar/data/1511699/000089418926029261/ck0001511699-20261007.htm) [P]). No price, net assets, holdings or first trading day turned up in four searches. A sister fund, DLAY, did show a 2026-11-05 launch ([TradingView](https://www.tradingview.com/symbols/CBOE-DLAY/) [S]).
- **Strategy:** at least 80% in companies earning, or holding assets of, 50% or more from AI drug discovery (same filing). It targets category (c), not lab infrastructure.
- **Similar and apparently also unlaunched:** Guinness Atkinson AI Drug Discovery ETF, proposed ticker RXAI ([issuer](https://www.gafunds.com/rxai/) [P]), with a filing on 2026-12-09 that set a new effective date ([SEC](https://www.sec.gov/Archives/edgar/data/919160/000121390026127876/0001213900-26-127876-index.htm) [P]).

### Others looked at, not ranked

| Fund | Why not ranked |
|---|---|
| HELX, Franklin Genomic Advancements (US) | 0.50%, $31.0m at 2026-12-16 ([Franklin](https://www.franklintempleton.com/investments/options/exchange-traded-funds/products/29097/SINGLCLASS/franklin-genomic-advancements-etf/HELX) [P]). Led by diagnostics; of the tools names, only Twist (2.54%) was seen in the top 25 at 2026-07-30 ([StockAnalysis](https://stockanalysis.com/etf/helx/holdings/) [S]) |
| WDNA/WBIO, WisdomTree BioRevolution UCITS (IE000O8KMPM1) | 0.45%, about $43m at 2026-12-03 ([WisdomTree](https://www.wisdomtree.eu/en-gb/etfs/thematic/wdna---wisdomtree-biorevolution-ucits-etf---usd-acc) [P]). Led by drug makers; not enough holdings data |

## Risks that apply across the list

- **Small-fund closure.** One report says 92% of ETFs closed in 2025 had under $50m ([InvestmentNews](https://www.investmentnews.com/etfs/active-etfs-dominate-us-product-launches-as-closures-stay-in-check/267083), citing Cerulli [S]; attribution read from a search summary). That does not mean most small funds close. BTECH, HEAL, HELX, WDNA UCITS and HLTH were all below that line. Closure normally returns cash at net asset value, but at a time you do not choose and possibly with tax due (general knowledge, not sourced).
- **The theme can succeed while the fund does not.** Tecan's 2025 sales fell 1.6% in local currency, with academic and government demand hit by funding ([Tecan](https://www.globenewswire.com/news-release/2026/03/16/3255973/0/en/tecan-presents-2025-results-and-provides-details-on-program-to-reignite-profitable-growth.html) [P]).
- **Key players are missing.** This repo's [SYNTHESIS.md](../SYNTHESIS.md) centres on companies such as Lila, Periodic Labs and Chemify, none of which appeared in the holdings extracts.
- **Overlap.** Thermo Fisher, Danaher, Illumina, Twist and 10x recur across these funds. Buying several adds less diversification than it seems.
- **Access.** Retail investors in the EU and UK often cannot buy US-domiciled ETFs, because of disclosure rules (general knowledge, not sourced). Tax also depends on residence.

## What this means in practice

- **For diversified, low-hassle exposure:** DOCT is the most workable UCITS choice on size, cost and structure. Expect a healthcare-technology fund in which roughly one-sixth was identified as on-theme and under 2% is lab automation.
- **For the closest fit:** BTECH, if the small size and swap structure are acceptable.
- **For AI drug discovery:** ARKG has the most, with much higher concentration.
- **If none is acceptable,** that is a reasonable conclusion from this evidence. The theme is not yet available as a clean fund.

## Unverified / gaps

1. **No page or holdings file was opened.** Before acting, check the issuer's current holdings file for any fund of interest.
2. **Totals are floors.** Unseen rows could raise FSMEX, BTECH, GNOM, HEAL and BOTZ in particular. For the DOCT/HTEC index, I asked for names in batches and did not see all 62 rows.
3. **Several StockAnalysis pages had conflicting date labels** (an "updated" date alongside a much older age tag): FSMEX, ARKG, GNOM and ROBO.
4. **ROBO's Tecan and Azenta weights** are undated. An SEC filing for 2026-10-31 exists ([index](https://www.sec.gov/Archives/edgar/data/1452937/000204825126011358/0002048251-26-011358-index.htm) [P]) and would settle it.
5. **BTECH:** full index list, post-December-review weights, current size and swap counterparty not found.
6. **FSMEX:** open or closed status, and eligibility for non-US investors, unresolved.
7. **AIHC:** not finding evidence of trading is not proof that it has not launched.
8. **HTEC:** whether the 0.68% net cost still applies after 2026-08-31.
9. **DOCT:** 61 constituents versus 74 holdings unexplained.
10. **Risk metrics:** no consistent volatility or drawdown data, trading spreads or tracking differences.
11. **Other UCITS mutual funds:** one search of Candriam, Bellevue, Pictet, Polar Capital, Lombard and Janus Henderson found none with tools as the largest weight. This was not exhaustive.
