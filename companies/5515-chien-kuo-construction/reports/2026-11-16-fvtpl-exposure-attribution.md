# 2026-11-16 — FVTPL exposure and loss-attribution limits

Cutoff:2026-11-16. Currency:TWD; amounts below are million except share prices. Chien Kuo is a constructor with a separate treasury portfolio. FVTPL describes accounting through profit or loss, not an asset geography or a Taiwan-stock strategy. [Data, calculations and source hashes](2026-11-16-fvtpl-exposure-attribution.json).

## What the portfolio actually contains

The latest complete **retrieved category and named-position evidence is dated2026-06-30**, not September30. The Q3 inline filing establishes a September total of5011.012 and Q3 FVTPL net loss69.844, but does not supply the detailed named-security schedule used below. Rechecking the issuer download page still shows only Q1/H1 for2026, and the official Q3 PDF query returned no matching record. Do not label the H1 mix as current Q3 holdings, or infer that the company has never disclosed more than the retrieved evidence.

| H1 FVTPL category | 2026-06-30 amount | Share of FVTPL |
|---|---:|---:|
| Fund certificates | 4554.957 | 83.55% |
| Listed/OTC/emerging shares, current plus non-current | 530.540 | 9.73% |
| Unlisted ordinary shares | 287.705 | 5.28% |
| Private-equity funds | 78.559 | 1.44% |
| **Total** | **5451.761** | **100.00%** |

**Named examples, H1 pp.45-47:**Parent/CKTech domestic money-market funds total1662.046; these are not Taiwan-equity funds merely because they are domestically issued. Other holdings include Eastspring High Tech, Nomura High Tech, Fubon New Taiwan Merchant, Allianz multi-asset, BlackRock USD liquidity, PIMCO GIS Income, global bond/equity funds, iShares Semiconductor ETF and a Japan strategy/value fund. Fund domicile, manager location, denomination currency and underlying country risk are different dimensions; no precise Taiwan-equity look-through percentage is verified. Fund certificates can carry equity, rates, credit, FX and liquidity risk, so a large fund share does not itself establish low risk.

Golden Valley Venture Capital's named positions included **AuthenX/合聖科技7928 (165.933), 泰宗4169 (117.015), 恆勁6920 (64.992)** and Brain Navi. The CDIB private-equity position was64.357. The major-security schedule only names holdings of at least50; it is not the entire portfolio. 嘉新水泥 is classified FVOCI, and the named direct AT&T/NextEra/Morgan Stanley/Aramco/Panasonic bonds are amortised cost, so they must not be used to explain the FVTPL loss. Bond **funds** and direct bonds can have different accounting classifications.

## Which positions lost money?

**Verified:**The consolidated Q3 FVTPL net loss is69.844. It is a net total across the category and may mix realized and unrealized effects. No retrieved security-level Q3 return/P&L bridge establishes which holding generated how much of it. Do not call every holding a loser, attribute it all to Taiwan stocks, or sum selected price falls into actual consolidated profit.

**Subsidiary clue, not asset attribution:**H1 net income at Taiwan Golden Valley Venture Capital/No.2 was343.272/32.321;9M disclosed amounts were265.270/30.618. The combined difference is−79.705. The BVI Golden Canyon/Silver Shadow disclosed cumulative results instead increased by15.606/7.898. This points to the Taiwan VC bucket as an investigation priority, but is not a pure FVTPL loss: subsidiary net profit includes other income, expenses, tax and possible intercompany effects. The Taiwan VC merger effective2026-09-01 adds a comparability caveat. In particular, do not subtract or add subsidiary net profit to group FVTPL as independent earnings.

**Historical partial estimate:**The retained September15 calculation, using June holdings unchanged and September14 quotes, estimated an AuthenX decline44.54960 and 泰宗 decline40.35000. These were the largest negative contributions in that **partial fixed-holdings exercise**. It repriced only617.013, or11.3% of the June pool, and used secondary emerging-stock/selected-NAV data. Post-June trading, holdings, distributions, FX and private valuations were unverified. These names are therefore candidate explanations to investigate, **not confirmed Q3 loss positions or exact amounts**. The old model is neither refreshed nor relabeled actual.

The balance fell from5451.761 at June end to5011.012 at September end, a reduction440.749. That is not a440.749 market loss. Q3 cash acquisitions were1245.861 and disposal proceeds1597.750 (9M less H1), so turnover, settlements, FX and distributions also matter; cash turnover does not itself give a complete carrying-value roll-forward.

## Research implication and next evidence

The exposure is fund-heavy and geographically mixed, while reported earnings volatility can still be driven by a smaller equity/VC bucket. Exact attribution remains **Open under Q-2026-003**. Obtain the full September securities schedule, Q2→Q3 holdings/transaction movements, realized/unrealized gain/loss by security and fund distributions, plus tax. Asset-level losses need not equal the subsidiary net-income change. Without those inputs, neither a precise Taiwan-equity weight nor the entire loss's source can be verified.

No change to FY2026 core basic EPS5.11/diluted proxy5.08 or the conditional dividend interpretation: the core model already removes FVTPL. Portfolio losses remain relevant to reported earnings, retained earnings and liquidity. A balance-sheet asset value is not EPS or freely distributable cash.

## Sources

- *2026 H1 Consolidated Financial Statements*, Chien Kuo, approved2026-08-12, p.14, pp.45-47, p.51 and pp.7-8; accessed2026-11-16. [Official issuer PDF](https://www.ckgroup.com.tw/storage/app/uploads/public/6a7/ebc/ebc/6a7ebcebc9eae982827879.pdf), [retained identical bytes](../sources/earnings/2026Q2-chien-kuo-consolidated-financial-report.pdf). Categories, named holdings and investee-profit pages rendered and visually checked.
- *2026 Q3 Consolidated Inline XBRL*, Chien Kuo/MOPS, approved2026-11-13, balance sheet, non-operating-income note, investee tables and merger note; accessed2026-11-16. [Official filing](https://mopsov.twse.com.tw/server-java/t164sb01?step=1&CO_ID=5515&SYEAR=2026&SSEASON=3&REPORT_ID=C), [retained filing](../sources/earnings/2026Q3-mops-ixbrl.html).
- *2026-09-15 FVTPL-to-EPS Refresh*, internal calculation,2026-09-15, [retained historical model and original price/NAV provenance](../sources/market_data/2026-09-15-q3-fvtpl-mark.md), read2026-11-16. Historical secondary-source estimates, not current or quarter-end verification.
- [Issuer financial-report page](https://www.ckgroup.com.tw/zh-TW/report.html?type=2) and [official Q3 PDF query](https://doc.twse.com.tw/server-java/t57sb01?step=1&colorchg=1&co_id=5515&year=115&seamon=3&mtype=A&dtype=AI1), accessed2026-11-16. These establish retrieval limits, not the absence of securities or losses.
