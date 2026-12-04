# EPS scenarios

## Current model - 2026-11-19

**Estimates:** FY2026 diluted EPS downside/base/upside **10.97 / 12.21 / 13.05**, basic **11.11 / 12.38 / 13.23**. Selected-FX/FVTPL-adjusted base **11.98** is a sensitivity, not audited normalized EPS. Lock reported 9M parent earnings 559.889 and forecast Q4 only; use diluted shares 59.481 million. Q4 base revenue 958.255, GM 34%, opex 115, nonop 15, tax 25%, NCI 3 (TWD million). This replaces the old H2-forecast FY2026 9.38 / 12.15 / 14.26.

FY2027/FY2028 operating assumptions remain historical, low-confidence sensitivities; refreshing shares alone changes base EPS 13.86 / 14.53 to **13.83 / 14.49**, not an operating upgrade. Current dated inputs and full bridge: [2026-11-19 Q3 reassessment](model/2026-11-19-q3-refresh.md); [JSON](model/2026-11-19-q3-refresh.json). The old scenario-inputs.json is a dated prior model, not the current FY2026 forecast. October DPS estimates are historical and not renewed.

## Historical record before 2026-11-19 / 2026-11-19 前的歷史紀錄

> Current review: [2026-10-30 market selloff](model/2026-10-30-market-selloff-review.md). Use this review for the current conclusion and price comparison; older dated sections below retain their original evidence cutoff.

> Current dated supplement: [2026-10-12](model/2026-10-12-dividend-enrichment.md). Older dated sections below remain historical.

Reviewed 2026-10-12; numerical scenario assumptions initiated 2026-09-24 and retained. Amounts TWD million; shares million; EPS TWD/share. Analyst estimates, not management forecasts or verified consensus. [Inputs and full-precision outputs](scenario-inputs.json); actuals from [financials](02_financials.md). Forecast confidence is medium for 2026, low-to-medium for 2027 and low for 2028.

## Outputs

| Year / 年 | Case / 情境 | Revenue / 營收 | Rugged / 強固 | Commercial / 商用 | Other / 其他 | Diluted EPS / 稀釋 | Basic EPS / 基本 |
|---|---|---:|---:|---:|---:|---:|---:|
| 2026 | downside | 3,480 | 2,000 | 1,400 | 80 | 9.38 | 9.48 |
| 2026 | base | 3,800 | 2,250 | 1,465 | 85 | 12.15 | 12.28 |
| 2026 | upside | 4,100 | 2,500 | 1,510 | 90 | 14.26 | 14.41 |
| 2027 | downside | 3,480 | 2,000 | 1,400 | 80 | 8.01 | 8.10 |
| 2027 | base | 4,300 | 2,700 | 1,510 | 90 | 13.86 | 14.01 |
| 2027 | upside | 4,900 | 3,250 | 1,560 | 90 | 17.62 | 17.81 |
| 2028 | downside | 3,400 | 1,930 | 1,390 | 80 | 7.23 | 7.31 |
| 2028 | base | 4,620 | 2,970 | 1,555 | 95 | 14.53 | 14.69 |
| 2028 | upside | 5,500 | 3,800 | 1,600 | 100 | 19.71 | 19.92 |

## Assumptions and bridge

| Year / 年 | Case / 情境 | Period / 適用期間 | GM / 毛利率 | Opex / 營業費用 | Nonop / 業外 | Tax / 稅率 | NCI / 非控制淨利 |
|---|---|---|---:|---:|---:|---:|---:|
| 2026 | downside | H2 | 32.5% | 210 | -25 | 28% | 12 |
| 2026 | base | H2 | 35.0% | 210 | 25 | 25% | 12 |
| 2026 | upside | H2 | 37.0% | 220 | 35 | 23% | 15 |
| 2027 | downside | FY | 32.0% | 420 | 0 | 28% | 24 |
| 2027 | base | FY | 35.5% | 440 | 50 | 25% | 30 |
| 2027 | upside | FY | 37.0% | 470 | 60 | 23% | 35 |
| 2028 | downside | FY | 31.0% | 425 | 0 | 28% | 24 |
| 2028 | base | FY | 35.0% | 475 | 50 | 25% | 32 |
| 2028 | upside | FY | 37.0% | 525 | 60 | 23% | 40 |

`Revenue = rugged + commercial + repair/other`

`Parent net income = (revenue × gross margin − opex + net nonoperating) × (1 − tax rate) − noncontrolling profit`

`EPS = parent net income / weighted-average shares`

For 2026, apply the forecast bridge only to H2 revenue, then add actual H1 parent profit 329.540. Divide the full-year sum by assumed full-year diluted shares 59.316 or basic shares 58.685; do not add rounded half-year EPS. For 2027 and 2028 apply parameters to the full year. Diluted shares match H1 reported dilution as a conservative modeling convention; actual employee-compensation dilution may change.

The 2026 base H2 bridge is revenue 2,063.992 → gross profit 722.397 → operating profit 512.397 → pretax 537.397 → parent profit 391.048; full-year parent profit 720.588 and diluted EPS 12.15. The 2027 base is revenue 4,300 → gross profit 1,526.500 → operating profit 1,086.500 → pretax 1,136.500 → tax 284.125 → minority profit 30 → parent profit 822.375 → diluted EPS 13.86.

Downside combines shipment deferral, lower rugged mix, component-cost pressure and weaker nonoperating income; 2026 H2 nonoperating -25 can represent recurring net income 25 offset by FX loss 50. The 2027 downside nonoperating 0 could include recurring income 40 offset by FX loss 40. Upside needs completed capacity, faster deliveries and retained pricing. Base tax 25% is above the 2025 effective rate but below H1 2026; it is explicitly unresolved, not an assumed statutory reset. Depreciation, compensation, inventory provisions and expansion staffing remain within margins/opex.

## Earnings quality and sensitivity

Actual H1 includes a small FX gain; removing it at assumed 25% tax reduces modeled 2026 EPS by about 0.04. No FVOCI equity-disposal gains enter EPS. No unsupported tax benefit or new AI/drone profit is added. Future nonoperating income includes ordinary investment returns after finance costs; forecast FX is neutral in the base, adverse in the downside.

At the 2027 base, a 1 percentage-point gross-margin change affects EPS by about 0.54; a 5 percentage-point tax-rate increase reduces EPS by about 0.96. Holding H2 2026 tax at 28.51% instead of 25% reduces full-year EPS by about 0.32. The company discloses approximately 14.895 of after-tax sensitivity to a 1% parallel currency movement at the H1 balance sheet, equivalent to roughly 0.25 per diluted share if fully attributable; this is a static exposure, not a currency forecast.

Cash-flow feasibility is conditional: H1 working-capital absorption means growth requires inventory conversion, prepayments or existing liquid assets. No new equity issuance or debt is assumed. The 2028 figures are a duration stress test and are not used for the headline valuation. Review assumptions in [the register](assumptions.md) and [open questions](07_open_questions.md).

## 2026-10-12 — September review and mix/tax sensitivities

**Decision:** Retain all 2026–2028 scenario inputs and EPS outputs initiated on 2026-09-24. Base diluted EPS remains 12.15 / 13.86 / 14.53. Stronger aggregate revenue evidence alone cannot verify the product mix, 35% H2 margin or 25% tax assumptions. The numerical model is unchanged; the current [input file](scenario-inputs.json) adds monthly evidence and reproducible sensitivity outputs. The original [2026-09-24 inputs](history/2026-09-24-scenario-inputs.json) are retained separately.

**Sensitivity estimates:** Hold FY2026 revenue 3,800, actual H1 parent profit 329.540, H2 revenue 2,063.992, H2 opex 210, nonoperating 25, NCI 12 and diluted shares 59.316 fixed. Apply margin and tax to H2 only.

| H2 gross margin | H2 effective tax | FY2026 diluted EPS | Change from base |
|---|---:|---:|---:|
| 35% | 25% | 12.15 | — |
| 34% | 25% | 11.89 | -0.26 |
| 33% | 25% | 11.63 | -0.52 |
| 35% | 28.51% | 11.83 | -0.32 |
| 33% | 28.51% | 11.33 | -0.82 |

These are controlled sensitivities, not additional published scenario forecasts. A one-point H2 gross-margin decrease costs about 0.26 EPS. The unchanged base H2 opex 210 allows only 32.691 more than H1; if ramp/retail costs require an additional 10, EPS falls about 0.13 at 25% tax. An extra 100 of revenue contributes about 0.44 EPS only if it earns the same 35% margin with no incremental opex or NCI. Channel-led growth need not meet that condition. Do not infer Q3 reported EPS from monthly revenue or from this half-year bridge.

A-2026-002 remains Open, with confidence reduced from 60% to 55% due to the mix warning; all other assumption confidence and scenario amounts are unchanged. Verify Q3 product/GM/opex and tax before revising the earnings bridge. [Questions](07_open_questions.md).

## 2026-10-12 — FVTPL-only versus operating-only EPS sensitivities

H1 reported diluted EPS is 5.56. To avoid presenting a sensitivity as an audited adjusted EPS, retain actual parent earnings 329.540 and diluted shares 59.316; assume a uniform marginal tax rate 25% and unchanged minority attribution. These assumptions differ from reported effective tax 28.51%; category-specific actual tax is unavailable.

`Illustrative adjusted EPS = (329.540 − selected pretax income × (1 − 25%)) / 59.316`

| Definition | Pretax income removed, TWD million | H1 diluted EPS estimate |
|---|---:|---:|
| Reported, calculated from disclosed numerator/shares | 0 | 5.56 |
| Exclude FVTPL gain only | 2.962 | 5.52 |
| Exclude FVTPL gain and FX gain | 6.237 | 5.48 |
| Exclude all net nonoperating income | 37.338 | 5.08 |

The last row also removes interest/dividend income that may recur: it is an operating-only sensitivity, not the preferred fully normalized EPS or distributable EPS. None is a dividend forecast. The 204.019 FVTPL balance is not a gain. FVOCI equity-disposal gains 182.342 in H1 and 76.004 disclosed for July–August are not in EPS and must not be subtracted again. The base forecast does not capitalize these equity transfers.

Inventory recovery 28.125 has a standalone assumed-tax EPS benefit about 0.36, while scrapping 40.718 costs about 0.51: paired net cost about 0.16. Routine inventory expenses remain in reported/model earnings; these component sensitivities do not justify an automatic add-back or repeat-rate assumption. See [financial detail](02_financials.md).

All original scenario amounts remain unchanged. Removing H1 FVTPL alone from FY2026 base reported EPS would give an illustrative 12.11 instead of 12.15, holding everything else fixed; that does not remove H2 forecast investment income or establish a full-year normalized forecast. No new high-confidence dividend assumption is made.

## 2026-10-12 — Eight-company dividend enrichment

Current task estimates: FY2026E normalized diluted EPS 12.07; FY2027E/FY2028E 13.86/14.53. Estimated 2027 ordinary cash DPS 7.93-9.15, point 8.54, downside 6.11. Remove H1 FVTPL 2.962 and FX 3.275 at estimated 25% marginal tax; unchanged NCI. FVOCI equity disposal gains are already outside EPS. Retain ordinary interest and associate profit; do not remove inventory and scrap costs. [dated EPS/dividend/cash supplement](model/2026-10-12-dividend-enrichment.md) contains the reproducible drivers, tax/NCI/share bridges and cash budgets. Earlier points remain historical and are superseded for this task; the underlying reported model for Crete/Capital/Lang is retained as the baseline.

## 2026-10-22 — Controlled ceasefire-related stresses

Forecasts remain unchanged: FY2026 reported-style / normalized base diluted EPS 12.15 / 12.07; FY2027/FY2028 base 13.86 / 14.53. Relative to the existing 2027 base, rugged revenue 10% / 20% lower gives EPS 12.65 / 11.44 at unchanged 35.5% consolidated GM. A 20% rugged shortfall plus GM 33.5% gives 10.49. All hold commercial/other revenue, opex, nonop, tax, NCI and shares fixed. These are controlled sensitivities, not revised forecasts or estimates of war-specific sales. Undisclosed product margins constrain precision. [Dated scope and formula](model/2026-10-22-ceasefire-sensitivity.md), [inputs](model/2026-10-22-ceasefire-sensitivity.json).

## 2026-10-30 — Market selloff does not mechanically revise EPS

Retain FY2026 reported-style / normalized base 12.15 / 12.07, FY2027/FY2028 13.86 / 14.53, controlled 2027 stress 10.49 and existing 2027 operating downside 8.01. No probability or new base is assigned from the price movement. FY2027 revenue 4,300 and diluted EPS 13.86 imply 48.93% / 89.66% growth versus FY2025 revenue / diluted EPS; these require execution, not simply a low forward P/E. MilDef orders are not added to Crete revenue. The [dated review](model/2026-10-30-market-selloff-review.md) recomputes full-precision earnings/multiple sensitivities. Rebuild the H2 bridge on Q3 GM below 34% or a material tax/collection shortfall; sustained GM below 32% challenges the base. Ordinary inventory costs stay in EPS, while FVOCI equity marks remain outside it.
