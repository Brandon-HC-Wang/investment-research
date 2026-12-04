# Crete (3213) research log

## 2026-09-24 — Coverage initiated

- **Finding:** Rugged-computer product growth and mix improve operating earnings; prior-year FX losses also explain the EPS recovery. Cash conversion and the higher effective tax rate remain unresolved.
- **Evidence:** [Official source register](../../companies/3213-crete/sources/README.md), including 2025 and 2026 H1 reports, management presentation, monthly revenue and TPEx price data.
- **Model:** Base diluted EPS 12.15 / 13.86 for 2026 / 2027; current base value approximately TWD 140–165. Analyst assumptions, not company forecasts or a recommendation.
- **Confidence:** Medium evidence maturity, lower confidence in 2027 orders and margins.
- **Canonical impact:** Established the complete bilingual [company record](../../companies/3213-crete/08_thesis.md), scenario inputs, source artifacts and initial quarterly snapshot.
- **Next verification:** Q3 shipments, tax reconciliation, capacity commissioning, order terms and inventory-to-cash conversion by 2026-11-16; do not erase the revenue reconciliation gap.

## 2026-09-24 — Customer sources verified

Added [named-customer/channel evidence](../../companies/3213-crete/01_business.md): RODA's quantified sales and reseller role, customer-side MilDef procurement, the RODA rename, and company-presented defense logos. Distinguish direct invoicing from channel/end-user references and avoid double-counting group purchases. Q-2026-004 remains Open; EPS and valuation unchanged. Evidence register, business, growth, questions and timeline synchronized.

## 2026-09-29 — Research report reading edition

- Prepared a Traditional Chinese HTML reading edition and PDF from canonical company records at commit `54fd1ab`, using the repository's report template and UI specification. Delivery directory: `~/Documents/Investment/3213`.
- Information cutoff remains 2026-09-24; reported financials end at 2026 H1, monthly revenue at 2026-08, and the reference closing price is dated 2026-09-23. Generation on 2026-09-29 does not represent a live research refresh.
- Included business/customer evidence, financial quality, growth and conflict-attribution boundaries, EPS scenarios, risks, thesis, valuation, assumptions, timeline and source references. Retained source files and scenario inputs accompany the report.
- No earnings assumption, confidence, question status or valuation was revised. Canonical company records remain authoritative; this entry records report delivery only.

## 2026-10-12 — September revenue review

- **Evidence:** [Retained MOPS September and comparative division rows](../../companies/3213-crete/sources/monthly_revenue/2026-09-review-official-rows.json). September revenue TWD 353.396 million, exact-value YoY +49.28% / MoM -9.28%; Q3 monthly sum 1,109.130, +35.68% YoY / +9.96% QoQ. Original displayed rates and source hashes retained.
- **Interpretation:** System division -5.49% QoQ, channel +40.10%; system share 66.09% → 56.80%. Aggregate FY2026 revenue attainment is better supported, but sequential channel-led growth requires GM verification. Division categories do not directly establish rugged-product revenue.
- **Model:** Retain all numerical 2026–2028 scenarios; base diluted EPS 12.15 / 13.86 / 14.53 and base valuation approximately TWD 140–165. Base Q4 revenue requirement 954.493, monthly 318.164. At unchanged revenue, H2 GM 33% and tax 28.51% give sensitivity EPS 11.33, not a new forecast.
- **Confidence/status:** Margin assumption A-2026-002 stays Open, 60% → 55%; all other confidence percentages unchanged. Q-2026-001 through Q-2026-006 remain Open; Q-2026-007 added. Preserve the TWD 0.369 million monthly/reviewed revenue gap. No live price or consensus refresh.
- **Canonical impact:** Synchronized financials, growth, model, timeline, notes, questions, thesis, valuation, assumptions, metadata and sources in both languages. Added [pre-financial-release Q3 snapshot](../../companies/3213-crete/history/2026Q3.md); preserved prior Q2 snapshot and original scenario inputs.
- **Next verification:** October revenue 2026-11-10; Q3 product mix, GM/opex, tax, diluted shares, inventory/receivables and cash conversion by 2026-11-16.

- **Report delivery:** Updated Traditional Chinese HTML and 18-page PDF at `~/Documents/Investment/3213/茂訊研究報告_2026-10-12.html` and `.pdf`; dated supporting sources/model/record copies in `2026-10-12/`. Retained the 2026-09-29 edition. SHA-256 verified all delivered files. Checked 375/768/1024/1440px layouts, mobile light/dark themes, local links and all PDF pages; repository and model arithmetic validation passed.

## 2026-10-12 — Revenue recognition and financial-investment EPS check

Verified the H1 official PDF anew (same SHA-256) and re-read the retained audited revenue/dividend policies. Delivery/acceptance can concentrate ordinary rugged revenue; no quantified September special revenue is established. H1 FVTPL gain 2.962 is about 0.04 EPS at assumed 25% tax; FVTPL-only adjusted sensitivity 5.52 versus reported 5.56. FVOCI equity-sale transfers 182.342 / 76.004 do not enter EPS. Inventory recovery 28.125 and scrapping 40.718 net to expense 12.593; avoid asymmetric normalization. FVTPL classification does not determine dividend payment. Numerical forecasts/confidence unchanged; Q-2026-008 Open for batch recognition/replacement orders. Synchronized bilingual financials, model definitions, growth, thesis, timeline and source references. [Financials](../../companies/3213-crete/02_financials.md), [model](../../companies/3213-crete/04_eps_model.md).

## 2026-11-19 - Updated report delivery

Delivered a standalone Traditional Chinese HTML report and seven-page PDF to `~/Documents/Investment/3213`, dated 2026-11-19. Direct issuer Q3 PDF reports basic/diluted EPS 3.93/3.88 for Q3 and 9.54/9.41 for 9M. Q3 GM 33.95% triggers the old margin reassessment; inventory 1,941.434 and CFO -426.022 keep cash tests Open. Updated FY2026 diluted cases 10.97/12.21/13.05; retained 2027/2028 operating assumptions with refreshed shares give base 13.83/14.49 at low confidence. Historical DPS not renewed. October sales 298.255 and official 2026-11-18 close 114.50. Prior numerical history remains preserved. Sources and model/record copies are in the dated delivery subdirectory. [Canonical bilingual report](../../companies/3213-crete/reports/2026-11-19-research-report.md), [delivery manifest](../../companies/3213-crete/reports/2026-11-19-delivery-manifest.json).

SHA-256 verified 97 delivered files. Seven PDF pages, visual layout, HTML links, 375/768/1440px light/dark layouts, model arithmetic and bilingual decimal parity passed. Repository validation passed. All 17 committed snapshots across the two covered companies were preserved byte-for-byte; prior delivered reports remain untouched. Next research review 2026-12-11. Screen `forward-dividend-yield` was reported due, not refreshed.
