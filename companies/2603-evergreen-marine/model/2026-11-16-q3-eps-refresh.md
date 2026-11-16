# Evergreen Marine: Q3 reassessment and FY2026 EPS estimate

- **As of / cutoff:** 2026-11-16; Gregorian fiscal year ending 2026-12-31.
- **Units:** TWD billion in tables, TWD/share for EPS. JSON calculations use TWD million and million shares.
- **Estimate:** FY2026 diluted EPS **43.67 / 50.95 / 56.42** in downside / base / upside; communicate approximately **44 / 51 / 56**. Basic EPS is **43.71 / 51.00 / 56.47**. These are conditional analyst estimates, not company guidance or a probabilistic confidence interval.
- **Confidence:** 60% judgmental confidence for the FY2026 base assumptions, medium; low beyond 2026. No scenario probabilities assigned.
- **Reproduction:** [calculation JSON](2026-11-16-q3-eps-refresh.json), [source manifest](../sources/2026-11-16-q3-eps-refresh.json).

## Business model and competitive position

**Opinion:** Evergreen remains a scaled container carrier with a useful alliance network and fleet-efficiency potential, but limited control over industry pricing. Customers pay for scheduled slots and reliable port coverage. The causal engine is liftings × effective freight rate × route mix × FX, less fuel, port/handling, charter, depreciation, crew and financing costs. The Q3 filing identifies TWD337.862 billion of 9M external transportation revenue, 99.83% of consolidated revenue (S1, pp. 83-84). Earnings remain overwhelmingly exposed to container transport.

The prior scale, young-fleet and OCEAN Alliance evidence remains in [business](../01_business.md). This refresh does not establish a new moat or update fleet rankings. Alliance access helps service breadth and cost absorption; it does not guarantee utilization or freight rates. There is no dedicated shipping industry package in this repository; the company driver map and EPS/scenario standards are the applicable framework.

## Revenue: strong lagged realization, weaker forward spot signal

**Facts:** Q3 revenue was 146.776 and 9M revenue 338.449 (S1, p. 8). Official October revenue was 53.603, up 7.83% month on month and 96.13% year on year; January-October revenue was 392.052 (S2). The company attributed the increase to market supply/demand affecting freight rates. October was 9.56% above Q3's monthly average. Monthly 9M revenue of 338.448560 differs from reviewed financial revenue of 338.448554 by TWD0.006 million; retain both, use reviewed financial revenue for the EPS model, and leave the minor reconciliation open.

**Fact:** Drewry WCI was USD4,305/FEU on 2026-11-12, down 2% that week, with weakness across the Transpacific and Asia-Europe/Med trades (S3). **Inference:** October's strong recognized revenue and November's softer spot quotes can coexist because contracts, voyage progress and route mix transmit rates with a lag. WCI is not Evergreen's realized rate; do not map its percentage changes directly to company revenue. The base case allows sequential monthly easing after October.

## EPS drivers and forecast error

| Reported metric | 2026H1 | 2026Q3 | 2026 9M |
|---|---:|---:|---:|
| Revenue | 191.672 | 146.776 | 338.449 |
| Operating profit | 28.306 | 51.883 | 80.190 |
| Operating margin | 14.77% | 35.35% | 23.69% |
| Net non-operating income | 3.198 | 1.851 | 5.048 |
| Profit before tax | 31.504 | 53.734 | 85.238 |
| Tax expense | 6.471 | 6.663 | 13.134 |
| Effective tax rate | 20.54% | 12.40% | 15.41% |
| Parent net income | 24.337 | 46.615 | 70.953 |
| Basic EPS | 11.24 | 21.53 | 32.77 |
| Diluted EPS (H1 comparable estimate) | 11.23 | 21.51 | 32.74 |

S1, pp. 8-9, 53-56; H1 amounts derived as 9M less Q3. H1 diluted EPS is 24,337.452 / 2,167.110 rounded as a comparable-denominator estimate, not a reassertion of the H1 filing's diluted EPS.

**Correction:** The 2026-10-12 model already had Q3 revenue near 146.780 but assumed only 25% operating margin and 20% tax. Actual operating margin was 10.35 percentage points higher and tax 7.60 points lower. Q3 parent earnings exceeded its base model by about 16.159, approximately TWD7.46/share at the old diluted denominator. Revenue forecasting was close; margin and tax were materially too conservative. A-2026-001's 23-27% margin test is rejected, even though its revenue test passed.

At the common 2,167.110 million denominator, the old reported-style FY base becomes 36.76; replacing modeled Q3 earnings with actual adds 7.46 and revising Q4 adds 6.74, reaching 50.95. The previously published 36.65 was selected-gain-adjusted diluted EPS using 2,166 million shares, so it is not directly comparable to the new reported-style estimate.

## Q4 and full-year scenarios

| Assumption / result | Downside | Base | Upside |
|---|---:|---:|---:|
| October revenue, reported | 53.603 | 53.603 | 53.603 |
| November revenue, estimated | 42.000 | 51.000 | 56.000 |
| December revenue, estimated | 37.000 | 48.000 | 55.000 |
| Q4 revenue | 132.603 | 152.603 | 164.603 |
| Q4 operating margin | 22% | 30% | 35% |
| Q4 operating profit | 29.173 | 45.781 | 57.611 |
| Q4 net non-operating income | 1.000 | 1.800 | 2.000 |
| Q4 profit before tax | 30.173 | 47.581 | 59.611 |
| Q4 tax rate | 20% | 16% | 13% |
| Q4 tax expense | 6.035 | 7.613 | 7.749 |
| Q4 non-controlling interests | 0.450 | 0.500 | 0.550 |
| Q4 parent net income | 23.688 | 39.468 | 51.312 |
| Q4 diluted EPS contribution | 10.93 | 18.21 | 23.68 |
| FY2026 revenue | 471.052 | 491.052 | 503.052 |
| FY2026 parent net income | 94.641 | 110.421 | 122.264 |
| **FY2026 diluted EPS** | **43.67** | **50.95** | **56.42** |
| FY2026 basic EPS | 43.71 | 51.00 | 56.47 |
| Selected-gain-adjusted diluted EPS | 43.32 | 50.60 | 56.06 |

Formula: `FY diluted EPS = [70,952.535 + ((53,603.471 + Nov + Dec) × Q4 operating margin + Q4 net nonop) × (1 − Q4 tax rate) − Q4 NCI] / 2,167.110`, in TWD million and million shares. Do not add rounded quarterly EPS to obtain full-year EPS.

**Downside mechanism:** Demand and effective-rate realization fall faster, leaving November/December revenue 21.6%/31.0% below October; fixed voyage costs reduce Q4 margin to 22%. **Base mechanism:** Lagged high-rate cargo supports revenue, then November/December ease 4.9%/10.5% from October; 30% margin is 5.35 points below Q3 and the 16% tax rate is near the 9M rate, above Q3's 12.4%. **Upside mechanism:** Capacity restraint/disruption keeps recognized rates firm and monthly revenue near 55-56, preserving Q3-like margin and tax economics. None of these outcomes is verified by October revenue alone.

Base non-operating income of 1.8 is close to Q3's 1.851, retaining interest and equity-method profit net of finance cost. FX gains, disposals and revaluations are not deliberately repeated in Q4. Fuel, voyage costs, depreciation and mix are embedded in margin rather than fabricated TEU inputs. Shares are held at reported 9M basic 2,165.043 / diluted 2,167.110 million; full-year employee compensation dilution can change.

## Earnings quality and normalization

**Facts:** Q3 operating profit of 51.883 represented 96.6% of pre-tax profit. Q3 FX gain was only 0.187 and FVTPL gain 0.000415. Nine-month PPE disposal gains / FX gains / FVTPL gains were 0.394255 / 0.523853 / 0.001346; OCI translation and valuation changes are excluded from EPS (S1, pp. 8-9, 49-50).

**Estimate:** For comparability, subtract those three disclosed 9M gains, 0.919454 pre-tax, at an assumed 16% tax and unchanged NCI: parent adjustment 0.772341, or TWD0.3564/diluted share. Base selected-gain-adjusted EPS is 50.60. The actual tax and minority allocation of each gain are not disclosed here; this is a sensitivity. FX and fleet disposals can recur, so the adjustment does not assert that all are one-offs. Keep ordinary depreciation, financing costs and freight-cycle earnings.

**Opinion:** The dominant adjustment for valuation remains the shipping cycle, not these small gains. Do not label 50.60 sustainable mid-cycle EPS. Retain TWD22-28 only as a low-confidence valuation sensitivity pending a per-TEU model.

## Cash, capital allocation and visibility

**Facts:** 9M CFO was 105.300. Cash PPE purchases 18.364 plus other non-current-asset additions 56.122 leave 30.814 before lease principal; after lease principal of 23.576, only 7.238 remains, before dividends, other investing flows and financing. The simple `CFO − PPE` result of 86.936 materially overstates cash after vessel prepayments and leases (S1, pp. 11-12). These are cash screens, not a maintenance/growth capex split.

Cash of 223.842 coexists with 9M long-term loan proceeds of 86.845, repayments of 26.773 and bond proceeds of 9.433: net borrowing inflow 69.505, plus other cash movements. Cash growth is not solely internally generated. Borrowings including current maturities and bonds were 134.865, lease liabilities 90.766, and parent equity 608.694, or book value TWD281.15/share. Unpaid newbuild commitments were USD7.1946 billion at 2026-09-30 (S1, pp. 6-7, 12, 67). These are multi-year commitments, not all immediately payable, and must not be double-counted as recognized debt. The company also approved USD243.334 million of new containers on 2026-11-12 (S1, p. 67).

**Limitation:** The prior 53-vessel delivery schedule is dated evidence, not a newly verified remaining-order count. Do not infer new-vessel returns from Q3 margin. The October FY2027/FY2028 base diluted EPS sensitivities of 26.48/26.93 are retained unchanged at low confidence, alongside their original downside/upside inputs in the JSON. FY2025 reported basic EPS was 31.68. A high FY2026 does not establish compounding from that baseline.

The 2026-10-12 DPS 11.27-18.33 and point 17.97 are historical conditional estimates; this earnings revision does not renew them. Parent remittances, funding dates, reserves and legal distributable earnings remain unverified. Do not mechanically multiply the higher EPS by the prior payout ratio to declare a current dividend forecast.

## Risks, tests and valuation implications

1. **Rate realization compresses while fixed costs remain:** at base revenue, every one-point Q4 operating-margin change alters FY EPS by about 0.59; a five-point decline costs about 2.96. A TWD10 billion revenue decline costs about 1.16 EPS at a constant 30% margin and 16% tax, but actual fixed-cost deleveraging could be worse. Broad Suez normalization is an adverse scenario, not a verified current state.
2. **Reinvestment absorbs cycle cash:** weak rates plus vessel/container funding can raise finance cost and reduce payout despite positive EPS. Monitor CFO after prepayments and leases, debt, depreciation, cost per TEU and utilization. A one-point Q4 tax increase lowers EPS about 0.22; 20% versus base 16% costs about 0.88.

**Confirmation:** November/December revenue near 51/48 and FY filing Q4 operating margin near 30%, with no material tax/dilution surprises. **Rejection/rebuild:** November below 45, December below 40, Q4 margin below 25%, tax above 20%, or material dilution triggers an immediate model refresh. Revenue triggers are early warnings; the interacting variables determine final EPS.

**Thesis:** Near-term earnings are stronger than the prior record; sustainable 2027-2030 returns remain unproven. P/B remains the primary asset/cycle anchor, normalized P/E the cross-check. Updated book value is not a price target or liquidation value. No current share-price comparison or new multiple/target is adopted; September valuation tables and October dividend screens are historical. See [valuation](../09_valuation.md).

## Sources and limitations

- **S1:** Evergreen Marine / PwC, *2026Q3 Consolidated Financial Report*, board/review date 2026-11-12, pp. 4-12, 41-43, 49-56, 67, 83-84; [official listing](https://doc.twse.com.tw/server-java/t57sb01?step=1&colorchg=1&co_id=2603&year=115&seamon=3&mtype=A&dtype=AI1), accessed 2026-11-16; [retained filing](../sources/earnings/2026Q3-evergreen-consolidated-financial-report.pdf). The complete PDF was obtained from a mirror; the official listing independently verifies its filename, 3,534,539-byte size and upload date. Official PDF downloads were interrupted; complete-byte parity was not verified. Retrieval details are in the source manifest. This is a reviewed interim report with a qualified conclusion concerning some unreviewed equity-method investees, not an audited annual report. Unreviewed equity-method carrying value was 11.075 billion, 1.09% of assets (pp. 4-5); do not erase this scope limitation.
- **S2:** TWSE, *Listed companies monthly revenue*, company 2603 / month 11510, company publication 2026-11-09 and endpoint output date 1151115; [OpenAPI](https://openapi.twse.com.tw/v1/opendata/t187ap05_L), accessed 2026-11-16; original endpoint bytes retained. Uses the official 392.052025 YTD total; rounded press summaries are secondary only.
- **S3:** Drewry, *World Container Index - 12 Nov*, 2026-11-12, detailed assessment; [source](https://www.drewry.co.uk/supply-chain-advisors/supply-chain-expertise/world-container-index-assessed-by-drewry), accessed 2026-11-16; original HTML retained.

Unresolved questions: route-specific liftings/rate/cost bridge, tax geography and Q4 persistence, the TWD6,000 revenue difference, updated delivery schedule, and parent cash timing. See [open questions](../07_open_questions.md). No live bookings, contract rates or management full-year EPS guidance were obtained.
