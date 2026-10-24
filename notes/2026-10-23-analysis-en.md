# Weekly notes — 23 October 2026

Fifth file of the forward record. The ranking below is what the screener produced at Friday's US close, and the CSV that goes with it sits in `track-record/`. This file explains what the system measured. It is commentary, not the record, and no return is ever computed from it.

778 companies scored out of 805 active. 105 cleared the ranking floor of 60, the fewest of the record and down from 116, and 16 rows carry a low-coverage flag. Average coverage across the universe is 0.9770. Market health read 63.65 and the regime is classified Caution, with SPY 0.90% below its 50-day average and 4.97% above its 200-day, VIX at 19.45. A week earlier it was 64.19, so the market factor moved 0.54 and is not what moved anything here. The turn itself happened mid-week: 91.13 and Bull on Wednesday the 21st, 64.37 and Caution on Thursday.

## What the model is, in one paragraph

Thirteen criteria, each scored 0 to 100. Seven are O'Neil's CAN SLIM criteria and carry 0.70 of the weight; six are fundamental quality measures and carry 0.30. Twelve of the thirteen score a magnitude against a band that is a fixed number, so the same accounts produce the same score in any week. The thirteenth is relative strength, a cross-sectional percentile of the universe by construction, because that is what O'Neil's criterion is; at 0.13 it is also the heaviest single weight. The Investment Score is the weighted mean of the criteria that have data, with missing ones excluded and the remaining weights renormalised. Nine sectors carry weight overrides, so the exact weight on a factor depends on the company's sector. Nothing is imputed: a factor with no input produces no number, and the coverage figure on every row says how much of the model stood behind that score.

## How to read the numbers

Everything called a score below is a sub-score on that 0 to 100 scale. It says where a company sits on one criterion, and nothing about what the company is worth.

Every figure quoted as a magnitude is the one the sub-score was computed from, not a similar figure from the same report. Return on equity is the annualised trailing-twelve-month figure over average equity, not the per-quarter number stored beside it. The free-cash-flow margin is the median of up to four quarters, not the latest one. Growth figures are shown after the model's own clamps.

Every comparison in this file was checked against all ten rows, and every week-on-week change is measured against the 23 and 16 October CSVs in `track-record/`, not against the previous-score field the system stores, which compares with the last scoring run rather than with the last published snapshot.

## Three things about the list as a whole

**The company at the top of the list fell 19.33% on the week, and that is why it is at the top.** Comfort Systems closed at $1,160.86 against $1,439.07 a week earlier and its score rose 3.01, from 77.64 to 80.65. The arithmetic is entirely in one factor. Supply and demand went from 23.71 to 100.00 on Friday's volume of 1,367,300 shares against a 30-day average of 415,237, which is 3.3 times normal; at a weight of 0.09 that is +6.87 points. Against it, new highs fell 22.37 points as the stock went from 17.20% below its 52-week high to 43.98% below it, costing 2.46; relative strength fell 10 points, costing 1.30; the market factor and institutional ownership took another 0.10 between them. The four losses add to 3.86 and the one gain to 6.87. The difference is the 3.01.

Every previous file has carried the same sentence about this factor: one day's volume against a 30-day average is noisy, and the model does not know why the volume was there. This week that noise decided which company is first. It is worth leaving the arithmetic visible rather than describing the result as a company improving, because nothing about the company improved.

**Supply and demand is the widest-dispersed factor in the list by a distance.** Comfort Systems scores 100.00 and nothing else reaches 50: Qualys 45.60, Seagate 26.10, Dave 21.34, Micron 12.33, Fortinet 12.20, NVIDIA 10.28, Palantir 9.86, Expedia 1.61 and Allstate 0.49. The gap between first and second on that criterion is 54.40 points, wider than the entire spread of the ten Investment Scores, which is 6.70.

**The floor keeps dropping and the market factor is not the reason this time.** 105 companies above 60, against 116 last week, 145 the week before and 123 in the first file. There is no Elite tier for the third week and the universe holds 20 Strong, 165 Moderate, 359 Weak and 234 Avoid. Last week roughly 2.7 points of the fall came from the market reading alone; this week that reading moved 0.54, so what moved was the companies. The median score across the 778 fell 0.66.

## What changed from last week

One in, one out, the smallest turnover since the record began.

Qualys came back, from 14th to 3rd, on a price up 19.69% to $216.70. It closed 1.06% below its 52-week high, which saturates that criterion at 100.00, and it is the only one of the ten to do so.

Travelers left, from 9th to 23rd, with its score down 6.08 to 69.14 on a price that rose 2.24%. Last week it entered on two readings that were both about to decay: new highs at 100.00 and supply and demand at 74.99, the latter on a single day of volume at 2.4 times its average. Both have come back down. A company can leave this list without anything happening to it, and that is what happened here.

Comfort Systems and Fortinet swapped first and second. The other eight held their places or moved by one.

## Two returns on equity, thrown out for the same reason

Expedia and Seagate both have no return-on-equity score, both under the thin-equity branch of the guard, which requires average equity below 10% of assets *and* a ratio above 100%. Expedia: $1,022.5m average equity against $29,061m of assets, 3.52%, ratio 199.12%. Seagate: $857m against $9,972m, 8.59%, ratio 371.53%, and this is its fifth consecutive week excluded.

Allstate sits below full coverage for a different reason: it reports no gross profit line, so the gross-profitability factor has no input at all. An insurer has no cost of goods sold. Coverage 0.9706 against Expedia's 0.98 and Seagate's 0.98.

## The ten

### 1 · FIX — Comfort Systems USA · $1,160.86 · score 80.65

Mechanical and electrical contracting, around 22,700 employees. First on the list after the week set out above.

Quarterly EPS +91.74% on a $6.54 base, the annual series 97.6%, 62.1% and 32.0%, revenue growth a 50.26% median, return on invested capital 49.73%, return on equity 55.29%, net cash at −2.54× EBITDA on debt to equity of 0.10, debt safety 100. None of those moved this week: the earnings factors come from the quarter ending 30 June, the same one as last week.

New highs scores 26.71 on a close 43.98% below the 52-week high, the second worst reading of the ten. Relative strength is the 81.6th percentile on a 40.93% year. Accruals −13.14% of assets. Institutional ownership 95.75%. Gross profitability 37.72, on gross profit equal to 33.95% of assets against a margin on sales of 25.85%. Coverage 1.0.

### 2 · FTNT — Fortinet · $179.99 · score 78.86

Network security software, around 15,472 employees. The price rose 6.42% and the score fell 1.94, which is the mirror image of the name above it.

It closed 8.69% below its 52-week high against 14.20% a week ago, and relative strength is the 95.6th percentile on a 111.93% year, the third strongest here behind Micron and Seagate. What pulled the score down is supply and demand at 12.20, on 3.2m shares against a 4.0m average, and institutional ownership at 66.76% of the criterion on 71.49% held, down 2.71% on the quarter.

The deepest net cash position of the ten at −3.34× EBITDA on debt to equity of 0.32, debt safety 100. Free-cash-flow margin a 40.03% median, return on invested capital 77.36%, return on equity 117.44%, accruals −11.74% of assets. Quarterly EPS +45.61% on a $0.57 base scores 65.61, the third lowest of the ten after Dave and Qualys. Coverage 1.0.

### 3 · QLYS — Qualys · $216.70 · score 77.89

Cloud security and compliance software, around 2,718 employees. Back in the record from 14th, on the best week here: the price rose 19.69%.

It closed 1.06% below its 52-week high, the only saturated new-highs reading of the ten, and relative strength is the 91.8th percentile on a 69.43% year. The model types it cyclical, as it did three weeks ago.

The split behind that label is the same one: free-cash-flow margin a 47.71% median, return on invested capital 32.33%, return on equity 38.59%, net cash at −3.03× EBITDA and debt safety 100, against the weakest earnings block of the ten — quarterly EPS +15.38% on a $1.30 base scoring 35.38, an annual series of 16.3%, 14.8% and 46.3% scoring 68.16, and revenue growth of 11.04% scoring 45.83.

Institutional ownership reads 110.07%, above 100%: an artefact of share lending and double counting in the provider's data rather than a fact about ownership. Accruals −10.65% of assets. Coverage 1.0.

### 4 · MU — Micron · $877.55 · score 75.88

Memory and storage semiconductors, around 61,000 employees. The price was flat on the week, down 0.15%.

The strongest relative strength of the ten at the 99.6th percentile on a 324.95% twelve-month gain, and at the same time 30.05% below its own 52-week high, scoring 49.91 on new highs. Those two criteria have disagreed about this company in every file so far.

Quarterly EPS growth runs past the model's 500% clamp on a $1.69 base and is scored at 500%; revenue growth is a 345.72% four-quarter median, the highest here. Return on invested capital 58.21%, return on equity 66.64%, net cash at −0.52× EBITDA. Accruals −0.72% of assets, the closest to neutral in the list. Institutional ownership 80.04%, down 3.12% on the quarter. Supply and demand 12.33.

The earnings factors come from the quarter ending 31 May, which is the most recent quarter the database holds for this company. Coverage 1.0.

### 5 · NVDA — NVIDIA · $210.96 · score 74.70

Semiconductors, around 42,000 employees, and by far the largest company the record has carried.

Return on invested capital 87.75%, the highest magnitude in the list, with return on equity 117.21%, a 45.01% median free-cash-flow margin and gross profit equal to 70.64% of assets, which scores 78.49.

Relative strength is the 60.9th percentile and below the 70th the model subtracts 15 points, so the sub-score is 45.90. The twelve-month gain behind it is 15.96%. Supply and demand is 10.28 on 80.0m shares against a 105.7m average.

Accruals are +18.27% of assets, the only large positive reading in the list: reported profit running ahead of operating cash flow, scaled by the balance sheet. Quarterly EPS +128.70% from the quarter ending 31 July on a $1.08 base, the annual series 66.0%, 145.5% and 500.0%. It closed 13.32% below its high. Coverage 1.0.

### 6 · EXPE — Expedia Group · $289.01 · score 74.55

Travel services, around 16,000 employees. The price was unchanged on the week, up 0.02%.

Quarterly EPS +179.69% on a $2.61 base, the annual series 9.9%, 70.7% and 145.5%, return on invested capital 32.24%. It closed 15.37% below its 52-week high and relative strength is the 77.4th percentile on a 34.82% year.

Debt safety scores 99.32 on debt to equity of 4.70 together with net debt at −0.95× EBITDA, which is a net cash position. The two are not in conflict: the equity base is small enough for the ratio to be large while the cash still exceeds the debt. It is the same small equity base that removes the return on equity.

Supply and demand 1.61 on 1.1m shares against a 2.0m average, the second lowest here. Free-cash-flow margin a 16.50% median, accruals −10.94% of assets. Institutional ownership reads 108.64%, the same artefact as Qualys, and the factor saturates at 100.00. Coverage 0.98.

### 7 · STX — Seagate · $630.49 · score 74.50

Hard drives and storage, based in Singapore, around 30,000 employees. The price fell 1.33%.

It closed 44.85% below its 52-week high, scoring 25.25, the lowest new-highs reading of the ten. Relative strength is the 99th percentile on a 179.89% year, second only to Micron.

Quarterly EPS +150% on a $2.30 base, the annual series 109.8%, 333.1% and 162.5%, return on invested capital 67.01%, revenue growth a 48.49% median, free-cash-flow margin a 26.06% median, accruals −4.91% of assets.

The return on equity is excluded for the fifth week running. Debt safety 66.87 on debt to equity of 1.78 and net debt at 1.32× EBITDA. Institutional ownership 84.59%, down 6.64% on the quarter, the largest decline of the ten, though Western Digital carried larger falls in the first two files. Coverage 0.98.

### 8 · DAVE — Dave Inc. · $354.60 · score 74.47

Consumer finance software, which the data classes as Technology and application software, around 280 employees. The price fell 3.48% and the score 1.68.

Its quarterly-earnings score is 0.00 for the second week, on EPS of −22.06% against a $0.68 base, while the annual series of 217.1%, 213.5% and 62.7% scores 92.00. The two criteria disagree as loudly as anywhere in the record.

Gross profit equals 98.30% of assets, which saturates gross profitability at 100.00 and is the highest such reading the record has carried. Free-cash-flow margin a 52.43% median with accruals at −18.27% of assets, the most conservative reading of the ten. Return on invested capital 44.51%, return on equity 104.78%. Relative strength the 85.2nd percentile on a 47.16% year.

Debt safety 70.23 on debt to equity of 1.29 and net debt at 1.08× EBITDA. Institutional ownership reads 110.15%, up 9.73% on the quarter, the largest increase of the ten; the figure is above 100% and the factor saturates at 100.00. Coverage 1.0.

### 9 · ALL — The Allstate Corporation · $253.19 · score 74.04

Property and casualty insurance, around 53,000 employees. The price rose 2.14% and the score fell 2.85, the largest fall of the ten.

Supply and demand is 0.49, on 1.2m shares against a 2.2m average: the lowest reading of any criterion in the list except Dave's quarterly earnings, which is 0.00. A week ago the same criterion scored 41.32.

Quarterly EPS +61.07% on a $7.86 base scores 81.07, and the annual series is 123.9%, 500.0% and 77.0%, the middle figure at the model's clamp. Return on invested capital 36.31% on trailing net income rather than EBIT, because that denominator is not interpretable for a balance-sheet business, and return on equity 46.11%, which carries 0.08 of the weight here against 0.02 elsewhere for the same reason.

It closed 8.29% below its 52-week high. Relative strength the 76.4th percentile on a 32.17% year. Free-cash-flow margin a 17.91% median with accruals at +0.67% of assets. Revenue growth 10.82% scores 45.20. No gross profit line, so coverage is 0.9706.

### 10 · PLTR — Palantir · $196.75 · score 73.95

Data and analytics software, around 4,401 employees. The price rose 5.76% and the score fell 1.19.

Relative strength is the weakest of the ten for the second week: the 53.2nd percentile on a 9.01% twelve-month gain, and below the 70th the model subtracts 15, so the factor carrying the heaviest weight in the model scores 38.20. It was 31.00 last week and 43.00 the week before.

What keeps it in the list is the rest. Quarterly EPS +213.83% on a $0.14 base, the annual series 228.1%, 110.0% and 155.6%, revenue growth a 92.83% median, free-cash-flow margin 54.47% — the highest of the ten — return on invested capital 32.19%, return on equity 38.42%, net cash at −1.98× EBITDA on debt to equity of 0.02, and debt safety 100. Accruals −3.28% of assets. It closed 7.60% below its 52-week high, the second nearest here.

The small base under the quarterly figure is worth stating plainly: a move from $0.14 produces a large percentage without needing to be a large amount. Coverage 1.0.

## How this snapshot was produced

The run was carried out on Saturday 24 October, and the specification's weekend rule applied: the run date was the most recent trading day and the day of execution was not a trading day, so the inputs were read live rather than through the 75-day reporting lag. 88.2% of the universe carries a quarterly-earnings score.

No run had taken place on Friday the 23rd itself, which means no market reading existed for that date — the live fetch belongs to the run of the day it describes. The first attempt at this snapshot therefore scored every company with Thursday's reading, 64.37, carried forward one day.

The fidelity gate rejected it:

> `score_M · lectura de la fecha — score_M comes from the row of 2026-10-22, carried forward 1 day: the market reading for 2026-10-23 was never written`

and refused to close the date. That check was added on 19 October, five days earlier, after the same failure went undetected in the 16 October snapshot and, before that, across six dates in July. This is the first time it has fired on its own.

The sequence after that is the one the control is built for: the reading for 23 October was computed from the index and volatility closes on or before that date, by the same formula the live path uses, giving 63.65; the companies were re-scored; the gate passed all fifteen checks; the date closed. The seal log for 23 October holds a single entry, a close with no reopening before it, because the date was never sealed in the first place. Last week the equivalent fix required lifting a seal that should not have been set, which is what the gate prevented this time.

The gate passed with zero failures and zero warnings. Universe price freshness 98.20%, relative strength reproducing from stored prices on all 771 rows, 0.00% discrepancy on both reconciliation layers. Each of the three runs recorded in the log carries the commit hash of the code that produced it, which is new this week and is set out in the specification's changelog.

One field in this file is not point-in-time: the descriptive block on each company — headcount, market capitalisation, business description — comes from the current profile record rather than from the date.

## What is not here

No target prices, no ratings, no position sizing, and no view on whether any of these should be bought or held.

The screener ranks companies against criteria written down in full and reproducible from the CSV and the papers in this repository. It does not forecast prices, it has not been shown to anticipate returns, and the record that would let anyone judge that is five files long.

Not investment advice. Independent researcher, not a regulated adviser. No positions in any company named.
