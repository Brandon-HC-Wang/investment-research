# 2026-11-16 — Historical FVTPL-adjusted cash payout

Cutoff:2026-11-16. Amounts:TWD million, except EPS/DPS. Facts come from the audited FY2025 consolidated statements with FY2024 comparatives and subsequent AGM approval; adjusted profit and payout are analyst estimates. [Inputs, formulas and source hashes](2026-11-16-historical-fvtpl-payout.json).

## Scope and economic interpretation

Chien Kuo's construction contracts produce project earnings; a separate treasury portfolio contributes financial returns. This task tests how much of the residual annual profit the historical cash appropriation represented. It does not establish a new operating forecast, competitive advantage or dividend promise.

Both **2024 and 2025 already had material FVTPL gains**, respectively279.307 and289.124. These gains are not automatically excluded from legally distributable profit. The question here is an analytical counterfactual. Only FVTPL is removed; interest/dividends, FX and other items remain, so the result is not pure construction profit or the complete multi-item FY2026 normalization.

Use the **earnings year**, with the corresponding dividend paid the following year:2024 earnings→2025 dividend;2025 earnings→2026 dividend. Exclude the504.000 cash capital return in2024 from ordinary dividends.

## Facts and payout calculations

The preferred comparable tax convention is **B**, consistent with the previous FY2026 analysis: subtract FVTPL from pretax profit and recalculate the entire residual at assumed20% tax. Method **A** answers a narrower subtraction question: subtract an assumed after-tax FVTPL contribution from actual reported net profit, retaining actual tax effects elsewhere. Neither reveals the undisclosed actual tax on each FVTPL holding.

| Metric | FY2024 | FY2025 |
|---|---:|---:|
| Corresponding cash payment year | 2025 | 2026 |
| Reported pretax profit | 810.979 | 1,101.785 |
| Reported tax | 129.222 | 198.143 |
| Reported parent net profit | 681.757 | 903.642 |
| Reported basic EPS | 2.91 | 4.48 |
| FVTPL gain removed, pretax | 279.307 | 289.124 |
| Corresponding cash DPS | 2.15 | 3.30 |
| Corresponding total cash dividends | 433.440 | 665.280277 |
| Reported-profit payout, total dividends/net | 63.58% | 73.62% |
| **B: residual profit, whole-base tax20%** | **425.3376** | **650.1288** |
| **B: FVTPL-adjusted total payout** | **101.90%** | **102.33%** |
| A: actual net minus FVTPL×80% | 458.3114 | 672.3428 |
| A: FVTPL-adjusted total payout | 94.57% | 98.95% |

Formulas:

- `B adjusted net = (reported PBT − FVTPL gain) × 80%`.
- `A adjusted net = reported parent net − FVTPL gain × 80%`.
- `Adjusted payout = corresponding total cash dividends ÷ adjusted parent net`.

For example,2025 B is `665.280277 ÷ [(1101.785 − 289.124) × 80%] =102.33%`;2024 A is `433.440 ÷ [681.757 − 279.307 × 80%] =94.57%`. FY2025 dividends use the exact approved665,280,277 TWD; FY2024 comparative433.440 is rounded in the financial report, sufficient for two-decimal percentage reporting.

The lower A ratios retain favorable actual-versus-standardized tax differences:2024 actual effective tax15.93%,2025 17.98%. FY2025 tax note includes a26.178 repatriated-funds substantive-investment refund and other adjustments; do not assign all tax benefits to FVTPL. Item-specific tax is unknown. If the excluded FVTPL gain had zero tax instead of20%, the A payout would be107.70%/108.26%; this is a sensitivity, not verified actual treatment. The two20% methods differ by design and must not be combined.

## Why the 2024 share denominator matters

The company reduced capital20%, returning504.000 and cancelling50.400 million shares; reference date2024-08-26, registration completed2024-09-13 (FY2025 report p.42). FY2024 basic EPS uses **234.374 million weighted shares**, while the following dividend uses about **201.600 million shares**. FY2025 EPS weighted shares were201.600 million.

Under A,2024 weighted-share adjusted EPS is1.9555, so naïve `2.15 ÷ 1.9555` gives109.95%, versus the comparable total payout94.57%. Under B,2024 weighted EPS is1.8148 and the naïve ratio118.47%; restating only for comparison to the dividend share basis gives an equivalent2.1098 per share, so `2.15 ÷ 2.1098 =101.90%`. This equivalent figure is not reported historical EPS and must not replace the audited EPS. Prefer total dividends/total net profit when discussing the share of annual earnings distributed. Even the unadjusted `2.15 ÷ 2.91 ≈73.88%` differs from actual aggregate63.58% for this reason.

## Implication and remaining uncertainty

The corresponding dividends were roughly the size of annual profit after removing FVTPL, under the stated tax assumptions; they were not simply a60%–70% appropriation of the FVTPL-excluded base. This is consistent with a financially supported distribution, but cannot trace individual dividend dollars to the portfolio. Retained earnings and actual tax/reserve/cash allocation also matter. A ratio above100% of an analyst-adjusted denominator does not mean the legal distribution exceeded legally available retained earnings.

Do not apply an assumed near100% payout automatically to the2026 core EPS5.11 estimate. That would require future parent liquidity, reserves, engineering commitments and board allocation, and the2026 estimate excludes more than just FVTPL. Q-2026-006 and Q-2026-007 remain Open. The earlier approximate2025 normalized EPS3.3 is specifically compatible with method A (3.3350); method B gives3.2248. This clarifies rather than silently rewrites the old estimate. Current FY2026 scenarios remain unchanged.

## Sources

- *2025 Consolidated Financial Statements with2024 Comparatives*, Chien Kuo,2026-03-11, retained English translation, pp.9-10,42,44,46,48,51; reread2026-11-16. [Issuer access route](https://www.ckgroup.com.tw/zh-TW/report.html?type=2); [retained copy](../sources/earnings/2025-chien-kuo-consolidated-financial-report.pdf). The FVTPL, tax, appropriation and weighted-share pages were rendered and visually checked.
- *2026 AGM Minutes*, Chien Kuo,2026-05-29, PDF pp.6-7,14-19, accessed2026-11-16; [official original](https://www.ckgroup.com.tw/storage/app/uploads/public/6a2/a13/edb/6a2a13edb7ca9515033655.pdf), [retained copy](../sources/earnings/2026-05-29-agm-minutes.pdf). Confirms both-year FVTPL adjustments and approved2025 appropriation. PDF pp.6,18 visually checked.
- *Dividend Information*, Chien Kuo, live page accessed2026-11-16, [issuer shareholder page](https://www.ckgroup.com.tw/zh-TW/shareholder.html): FY2024 DPS2.15 paid2025-07-31; FY2025 DPS3.30 paid2026-07-23.
