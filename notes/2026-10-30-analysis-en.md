# Weekly notes — 30 October 2026

Sixth file of the forward record. The ranking below is what the screener produced at Friday's US close, and the CSV that goes with it sits in `track-record/`. This file explains what the system measured. It is commentary, not the record, and no return is ever computed from it.

782 companies scored out of 809 active. 118 cleared the ranking floor of 60, up from 105, and 12 rows carry a low-coverage flag. Average coverage across the universe is 0.9778. Market health read 62.84 and the regime is classified Caution, with SPY 1.44% below its 50-day average and 4.10% above its 200-day, VIX at 19.42.

Two things about this entry are unlike the five before it, and both come from the same event. The run refreshed the universe and the fundamentals, so **the September quarter is in the data** for the first time: nine of the ten below are scored on a quarter ending 31 August or 30 September, where every previous file scored almost everything on June. That is why six of the ten names are new. The universe also grew, from 778 scored out of 805 active to 782 out of 809 — the first time the denominator has moved.

## What the model is, in one paragraph

Thirteen criteria, each scored 0 to 100. Seven are O'Neil's CAN SLIM criteria and carry 0.70 of the weight; six are fundamental quality measures and carry 0.30. Twelve of the thirteen score a magnitude against a band that is a fixed number, so the same accounts produce the same score in any week. The thirteenth is relative strength, a cross-sectional percentile of the universe by construction, because that is what O'Neil's criterion is; at 0.13 it is also the heaviest single weight. The Investment Score is the weighted mean of the criteria that have data, with missing ones excluded and the remaining weights renormalised. Nine sectors carry weight overrides, so the exact weight on a factor depends on the company's sector. Nothing is imputed: a factor with no input produces no number, and the coverage figure on every row says how much of the model stood behind that score.

## How to read the numbers

Everything called a score below is a sub-score on that 0 to 100 scale. It says where a company sits on one criterion, and nothing about what the company is worth.

Every figure quoted as a magnitude is the one the sub-score was computed from. That required an extra step this week and the last section says which.

Every comparison in this file was checked against all ten rows, and every week-on-week change is measured against the 30 and 23 October CSVs in `track-record/`, not against the previous-score field the system stores, which compares with the last scoring run rather than with the last published snapshot.

## Three things about the list as a whole

**The second name on the list fell 24.40% on the week, and the factor that should have punished it hardest rewarded it instead.** Fortinet closed at $136.08 against $179.99, and its score fell 0.39. The decomposition is exact:

| | 23 Oct | 30 Oct | change | × weight | contribution |
|---|---|---|---|---|---|
| New highs | 85.51 | 48.38 | −37.12 | 0.11 | **−4.08** |
| Supply and demand | 12.20 | 59.08 | +46.88 | 0.09 | **+4.22** |
| Relative strength | 95.60 | 89.60 | −6.00 | 0.13 | −0.78 |
| Institutional | 66.76 | 77.49 | +10.73 | 0.08 | +0.86 |
| Quarterly EPS | 65.61 | 58.10 | −7.52 | 0.07 | −0.53 |
| Market | 63.65 | 62.84 | −0.81 | 0.10 | −0.08 |

Those six add to −0.39, which is the whole move. The fall from 8.69% below its 52-week high to 30.97% below it cost 4.08 points, and the volume that came with the fall — 8.7m shares against a 4.4m average — handed back 4.22.

This is the second consecutive week in which that happened. Last week Comfort Systems was first on the list with its price down 19.33%, on a supply-and-demand reading that went from 23.71 to 100.00. Seven days later that reading is 45.50, its score is down 6.41 and it sits 15th. Both cases are the same mechanism: the factor scores one day's volume against the 30-day average with no reference to which way the price went, so a collapse on heavy volume and a breakout on heavy volume are indistinguishable to it. O'Neil's criterion is about volume confirming direction — heavy on advances, light on declines — and these two are opposite signals being scored the same.

Every previous file in this record has described this factor as noisy. Two weeks of arithmetic say it is not only noisy; as implemented it does not measure the criterion it is named after. That is a question about the specification rather than about this week, and it is set down here to be answered in a version of the model, not in a note.

**Six in, six out, by far the largest turnover of the record, and the reason is the fundamentals rather than prices.** Eli Lilly came in from 15th, GE Vernova from 42nd, TSMC from 14th, Manhattan Associates from 17th, Lam Research from 21st and ASML from 79th — a 69-place climb against a previous record of 35. Out go Comfort Systems to 15th, Qualys to 12th, NVIDIA to 13th, Expedia to 11th, Dave to 22nd and Palantir to 25th. The four displaced names that fell out of the top ten did not fall far; what happened is that the September quarter arrived and reordered the earnings factors underneath everyone.

**Seagate's return on equity is back after five weeks excluded.** The thin-equity guard needs two conditions at once — average equity below 10% of assets and a ratio above 100% — and only one now holds. The September quarter closes with equity at $3,453m on $10,326m of assets, 33.44%, against 21.73% in June and 12.31% in March. The ratio is still high, 259.35%, and still clamped to 100.00 on the factor's band, but the equity condition has stopped being met, so the guard does not fire. Coverage goes from 0.98 to 1.0. Nothing about the guard changed; the balance sheet grew out from under it.

## Two institutional readings that are not about the companies

TSMC scores 28.13 on institutional sponsorship, on 15.52% ownership, and ASML scores 34.56 on 20.34%. Both are foreign issuers trading in New York, and the figure the feed reports is for the US listing rather than for the company's total shares. Earlier files noted this for TSMC alongside other ADRs reading near zero on the same field; ASML is the second case to reach the top ten, which makes the pattern easier to see: the two lowest institutional readings in the list belong to the two companies in it that report in a currency other than the dollar.

Manhattan Associates reads 114.69%, above 100%, the artefact of share lending and double counting that has appeared in this record most weeks. The figure is given and not ranked on.

## The ten

### 1 · MU — Micron · $884.74 · score 80.17

Memory and storage semiconductors, around 61,000 employees. First for the first time, with the price up 0.82% on the week. Its score fell 3.51 against the previous scoring run and rose 4.29 against last Friday's published snapshot — the two differ because runs happened in between, which is why this file measures against the CSVs.

The strongest relative strength of the ten at the 99.6th percentile on a 295.34% year, and at the same time 29.48% below its own 52-week high, scoring 50.87. Those two criteria have disagreed about this company in every file of the record.

The August quarter is in: quarterly EPS growth runs past the model's 500% clamp on a $2.86 base, against a $1.69 base and the May quarter last week. Revenue growth is a 379.27% four-quarter median, return on invested capital 79.73%, return on equity 88.26%, free-cash-flow margin a 32.74% median, debt to equity 0.04 with net cash at −0.72× EBITDA. Accruals −2.40% of assets. Supply and demand 26.73. Coverage 1.0.

### 2 · FTNT — Fortinet · $136.08 · score 78.47

Network security software, around 15,109 employees. Second after the week set out above.

The September quarter brings quarterly EPS +38.10% on a $0.63 base, scoring 58.10 against 65.61 on the June quarter. Free-cash-flow margin a 47.15% median, return on invested capital 77.36%, return on equity 117.44%, accruals −11.74% of assets. Relative strength the 89.6th percentile on a 61.62% year.

Its debt-safety reading of 100.00 still rests on the June quarter, with debt to equity 0.32 and net cash at −3.34× EBITDA: the September statement carries no debt line, so the model falls back to the most recent one that does. An absent field is not an absent liability, which is the same footnote this record carried on Arista for three weeks. Coverage 1.0.

### 3 · LLY — Eli Lilly and Company · $1,417.54 · score 76.99

Pharmaceuticals, around 50,000 employees. New from 15th, on a price up 11.31%, and the first Healthcare name in the top ten since the first file.

It closed 2.22% below its 52-week high, which scores 96.30, and relative strength is the 91.3rd percentile on a 68.67% year. Supply and demand 65.84, the highest of the ten, on 5.2m shares against a 2.4m average.

Return on invested capital 45.04%, return on equity 86.10%, revenue growth a 38.61% median. The annual EPS series is 94.9%, 102.5% and −11.3%, scoring 90.00 — a loss-making year inside the window the annual criterion looks at.

Its two weakest readings are both about cash and leverage: the free-cash-flow margin is a 15.60% median, scoring 44.57, and debt safety is 38.97, the lowest of the ten, on debt to equity of 1.23 and net debt at 3.27× EBITDA. Quarterly EPS +16.24% on a $6.22 base scores 36.24. Coverage 1.0.

### 4 · GEV — GE Vernova · $857.87 · score 76.97

Power generation equipment, around 78,000 employees. New from 42nd, with the price up 5.26%, and the only name in the ten the model types as growth rather than compounder.

Quarterly EPS +192.77% on a $1.66 base, the annual series 217.8%, 453.6% and 84.1%, both scoring 100.00. Free-cash-flow margin a 44.39% median with accruals at −10.26% of assets, net cash at −7.62× EBITDA on debt to equity of 0.25, and return on equity 103.54%.

Against that, the two readings that keep it fourth rather than first. Gross profit equals 11.10% of assets, which scores 12.33, the lowest quality reading in the list by a distance. And return on invested capital is 19.10%, scoring 61.38, the lowest of the ten on a criterion where eight of the others sit at 100.00 and the ninth at 95.00. It closed 28.23% below its 52-week high. Coverage 1.0.

### 5 · STX — Seagate · $644.58 · score 76.66

Hard drives and storage, based in Singapore, around 30,000 employees. The price rose 2.23%.

The September quarter brings quarterly EPS +199.22% on a $2.58 base, revenue growth a 61.01% median, return on invested capital 87.84%, a 30.72% median free-cash-flow margin and the return on equity discussed above. Relative strength the 98.4th percentile on a 141.43% year, second only to Micron.

It closed 43.62% below its 52-week high, scoring 27.30, the second lowest new-highs reading here. Debt safety 76.29 on debt to equity of 0.77, down from 1.78 in June, and net debt at 0.66× EBITDA. Institutional ownership 84.44%, down 4.49% on the quarter, the largest decline of the ten. Supply and demand 24.35. Coverage 1.0.

### 6 · TSM — TSMC · $406.13 · score 76.57

Semiconductor foundry, Taiwan, trading in dollars in New York and reporting in Taiwan dollars. New from 14th despite a price down 2.96%.

Quarterly EPS +68.71% on a TWD 87.21 base, revenue growth a 50.95% median, return on invested capital 33.89%, return on equity 42.14%, a 31.26% median free-cash-flow margin, net cash at −2.41× EBITDA. It closed 16.69% below its high and relative strength is the 77th percentile on a 34.99% year.

Supply and demand 59.33 on 21.9m shares against an 11.0m average, almost exactly twice. Gross profitability 35.99, on gross profit equal to 32.39% of assets against a margin on sales of 66.41% — the gap between those two figures is the size of the balance sheet, which is what the factor is built to see. Institutional sponsorship 28.13, discussed above. Coverage 1.0.

### 7 · MANH — Manhattan Associates · $248.39 · score 76.52

Supply-chain software, and at a $14.4bn market value the smallest company in the list. New from 17th, price up 4.28%.

It closed 2.21% below its 52-week high, scoring 96.32, the highest new-highs reading of the ten by a hair over Eli Lilly. Gross profit equals 89.96% of assets, scoring 99.96. Return on invested capital 77.74%, return on equity 96.38%, net cash at −1.74× EBITDA.

Accruals are −29.29% of assets, by a wide margin the most conservative reading this record has carried; the previous widest was −18.27%. That is operating cash flow running far ahead of reported profit, scaled by a balance sheet that is small relative to the business.

The earnings block is the weakest part: quarterly EPS +8.25% on a $0.97 base scores 28.25, the lowest of the ten, the annual series of 2.2%, 24.5% and 39.5% scores 85.99, and revenue growth of 9.31% scores 40.90. Its debt-safety reading also falls back to the June quarter. Coverage 1.0.

### 8 · LRCX — Lam Research · $239.11 · score 76.00

Semiconductor equipment, new from 21st, price up 3.92%.

Quarterly EPS +77.42% on a $1.24 base scores 97.42, revenue growth a 54.38% median, return on invested capital 51.96%, return on equity 70.12%, net cash at −1.09× EBITDA.

It closed 45.41% below its 52-week high, which scores 24.31, the lowest new-highs reading of the ten. Western Digital read lower, 19.89, in the 2 October file. Relative strength is nevertheless the 84.6th percentile on a 49.03% year. Supply and demand 54.50 on 18.7m shares against a 10.1m average.

Accruals are +3.31% of assets, one of only two positive readings in the list, and the free-cash-flow margin is a 20.84% median scoring 59.54. Institutional ownership 88.80%, up 1.20% on the quarter. Coverage 1.0.

### 9 · ALL — The Allstate Corporation · $259.87 · score 75.44

Property and casualty insurance, around 53,000 employees. The price rose 2.64% and the score fell 1.60 against the previous run.

It is the only name in the ten still scored on the June quarter: insurers report later, and nothing newer has arrived. Quarterly EPS +61.07% on a $7.86 base scores 81.07, the annual series is 123.9%, 500.0% and 77.0% with the middle figure at the clamp.

Supply and demand is 8.13, the lowest reading of the ten, on 1.5m shares against a 2.2m average. It closed 5.87% below its 52-week high, scoring 90.22, the third highest here.

Return on invested capital 36.31% on trailing net income rather than EBIT, because that denominator is not interpretable for a balance-sheet business, and return on equity 46.11%, which carries 0.08 of the weight here against 0.02 elsewhere for the same reason. Accruals +0.67% of assets. No gross profit line — an insurer has no cost of goods sold — so that factor has no input and coverage is 0.9706, the only row below 1.0 in the list.

### 10 · ASML — ASML Holding · $1,565.90 · score 75.41

Semiconductor lithography, Netherlands, trading in dollars in New York and reporting in euros. New from 79th, the largest single-week climb the record has carried, on a price down 0.38%.

Quarterly EPS +135.88% on a EUR 5.49 base, revenue growth a 55.16% median, return on invested capital 55.24%, return on equity 65.64%, and the highest free-cash-flow margin of the ten at a 55.72% median with accruals at −15.68% of assets. Net cash at −1.12× EBITDA on debt to equity of 0.09.

It closed 21.50% below its 52-week high and relative strength is the 82.9th percentile on a 46.11% year. The annual EPS series is 28.5%, −6.6% and 28.2%, scoring 83.78 — the negative year in the middle is what keeps that criterion off the ceiling. Institutional sponsorship 34.56 on 20.34% ownership, discussed above. Coverage 1.0.

## How this snapshot was produced

Friday's run was rejected by the fidelity gate and this snapshot is the second attempt, produced on Saturday 31 October.

The Friday run executed at 13:09 local time, before the US market opened. The live fetch returned the newest daily bars that existed at that hour, which were Thursday's, and the gate caught it on the universe price-freshness check: **9 of 778 scored companies carried a price dated 30 October**, a coverage of 0.0116 against a floor of 0.97. The date was not closed and nothing was published.

That same early run left behind a second problem the gate could not see. It wrote a market reading for 30 October — the row is correctly dated, and both of the checks added on 19 October pass it, because one verifies that the row carries the run date and the other that the stored market factor reproduces from it. Neither looks at whether the numbers inside the row are that date's close. They were not: the row held SPY at 769.36 and VIX at 18.66 for a Bull regime and a health score of 90.48, which were Thursday's figures, by the same mechanism that put Thursday's closes on 755 of that run's rows.

Recomputing the reading from the index and volatility closes on or before 30 October gives SPY 755.72, VIX 19.42, Caution, and a health score of **62.84** — a difference of 27.64 points on a factor that is identical for every company in the universe, and a change of regime. The two faults needed different repairs, and separating them is the point. Prices do refresh on a later run: Saturday's run fetched Friday's real closes and universe freshness went from 0.0116 to 0.9757. The market reading does not refresh. When a run's date is not the day it executes, the scoring pass reads the stored row instead of fetching — its own log marks the regime `as-of` and leaves the VIX blank, where the live path prints both. So re-running on its own would have corrected every price and left the market factor sitting on Thursday's 90.48, and the gate would have passed that on all fifteen checks, because a carried-forward row is not what those checks look for when the row is correctly dated. The reading had to be corrected before the run rather than by it. The backfill tool could not do it either, because it only ever filled dates with no row at all; it now takes an explicit `--redo` for a date whose row exists and is wrong, and refuses a date the gate has closed.

With the reading corrected, the full run on Saturday read its inputs live — the run date was the most recent trading day and Saturday is not a trading day — refreshed the universe and the fundamentals, and passed all fifteen checks with zero failures and zero warnings. Universe price freshness 97.57%, relative strength reproducing from stored prices on all stored rows, 0.00% discrepancy on both reconciliation layers. The seal log for 30 October holds a single close with no reopening before it.

One more thing had to be corrected before this file could be written, and it is about the tooling rather than the snapshot. The sheet that prints the magnitude behind each sub-score decides how to read the fundamentals by asking the same function the scoring pass asks. That function answers for the moment it is called, not for the moment the run happened, and the two agree only inside the same window. This snapshot was scored on Saturday with the weekend window open, so it read live; the sheet was first run on Monday, when the window had closed, so it read point-in-time through the 75-day lag and printed a different set of quarters beside the same scores — several as no data at all. The scores were never in question; the gate had reconciled them live at zero discrepancy. What was wrong was the figure printed next to them, which is the one promise every file in this record makes. The sheet now takes an explicit instruction for how to read, and the figures above were produced with it set to live, matching the run.

## What is not here

No target prices, no ratings, no position sizing, and no view on whether any of these should be bought or held.

The screener ranks companies against criteria written down in full and reproducible from the CSV and the papers in this repository. It does not forecast prices, it has not been shown to anticipate returns, and the record that would let anyone judge that is six files long.

Not investment advice. Independent researcher, not a regulated adviser. No positions in any company named.
