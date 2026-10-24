# Weekly notes — 16 October 2026

*Corrected on 24 October 2026. Two sentences in this file attributed Micron's May quarter to the 75-day reporting lag. They were wrong. That is the most recent Micron quarter the database holds, and a live read a week later returns the same one, so the lag had nothing to do with it. The lag's actual reach on this snapshot was three companies out of 805. Nothing in the ranking changes; what changes is the explanation of one row and the size claimed for an effect. The original wording is in the commit history.*

Fourth file of the forward record. The ranking below is what the screener produced at Friday's US close, and the CSV that goes with it sits in `track-record/`. This file explains what the system measured. It is commentary, not the record, and no return is ever computed from it.

778 companies scored out of 805 active. 116 cleared the ranking floor of 60, down from 145 a week ago, and 16 rows carry a low-coverage flag. Average coverage across the universe is 0.9768. Market health read 64.19 and the regime is classified Caution, with SPY 0.54% *below* its 50-day average and 5.73% above its 200-day, VIX at 19.99. A week earlier the same reading was 91.65 and Bull. That figure is identical for every company in the universe, so it lowers the level of every score and cannot touch the order.

## What the model is, in one paragraph

Thirteen criteria, each scored 0 to 100. Seven are O'Neil's CAN SLIM criteria and carry 0.70 of the weight; six are fundamental quality measures and carry 0.30. Twelve of the thirteen score a magnitude against a band that is a fixed number, so the same accounts produce the same score in any week. The thirteenth is relative strength, a cross-sectional percentile of the universe by construction, because that is what O'Neil's criterion is; at 0.13 it is also the heaviest single weight. The Investment Score is the weighted mean of the criteria that have data, with missing ones excluded and the remaining weights renormalised. Nine sectors carry weight overrides, so the exact weight on a factor depends on the company's sector. Nothing is imputed: a factor with no input produces no number, and the coverage figure on every row says how much of the model stood behind that score.

## How to read the numbers

Everything called a score below is a sub-score on that 0 to 100 scale. It says where a company sits on one criterion, and nothing about what the company is worth.

Every figure quoted as a magnitude is the one the sub-score was computed from, not a similar figure from the same report. Return on equity is the annualised trailing-twelve-month figure over average equity, not the per-quarter number stored beside it. The free-cash-flow margin is the median of up to four quarters, not the latest one. Growth figures are shown after the model's own clamps, so a quarterly earnings jump the provider reports above 500% appears here as the 500% the model actually scored.

Every comparison in this file — highest, lowest, nearest, widest — was checked against all ten rows, and every week-on-week change is measured against the 16 October and 9 October CSVs in `track-record/`, not against the previous-score field the system stores, which compares with the last scoring run and not with the last published snapshot.

## Three things about the list as a whole

**It was a hard week for the names that were in the list, and the list moved to the ones that were not.** Six of the ten fell on the week and four rose. Seagate lost 18.39% of its price, Comfort Systems 16.12%, Micron 14.59%, Fortinet 13.16%, Palantir 11.01% and NVIDIA 6.61%. Allstate gained 8.04%, Travelers 5.64% and Expedia 5.37%. Three of the four new entries are among the four names that rose. Relative strength and the distance from a 52-week high are price criteria, so a list built partly on them follows price. The model did not anticipate the rotation; it recorded it after the fact, which is the only thing a snapshot taken at Friday's close can do.

**Technology stops being almost the whole list.** Six of the ten are Technology against 29.6% of the universe, where the three previous entries all had nine. The rest are two Financial Services, one Industrials and one Consumer Cyclical. The top twenty-five holds fourteen Technology, three Basic Materials, two Industrials, two Financial Services, two Healthcare, one Consumer Cyclical and one Communication Services. Nothing in the model penalises or rewards correlation and it is not equipped to: it scores companies one at a time and sorts.

**No Elite tier for the second week running, and the whole distribution moved down.** The ranking floor took the largest fall of the record, from 145 companies above 60 to 116. Part of that is the market factor: it fell 27.46 points on a 0.10 weight, which takes roughly 2.7 points off every score in the universe at once and cost 41 companies their place above the floor without moving a single rank. The rest is the week itself.

## What changed from last week

Four in, four out, the largest turnover of the record.

Allstate went from 25th to 4th, Expedia from 14th to 6th, Dave from 11th to 7th and Travelers from 44th to 9th. Allstate and Travelers are the first Financial Services names in the record.

Arista fell from 5th to 17th, TSMC from 8th to 11th, Qualys from 9th to 14th and Dell from 10th to 19th. Palantir stayed in but fell from 2nd to 10th, and its relative strength is now the weakest of the ten.

## Two returns on equity, thrown out for different reasons

Two of the ten have no return-on-equity score, both under the thin-equity branch of the guard, which requires average equity below 10% of assets *and* a ratio above 100%.

Expedia is the clearer case, and it is the one the guard was written for. Its average equity is $1,022.5m against $29,061m of assets, 3.52%, and the ratio computes to 199.12%. The comment in the configuration that documents the guard names this company by name as one of the three it had to catch, alongside Colgate at 1.4% of assets with a 434% ratio and Clorox at 1.2% and 286%. It is in the top ten for the first time and the factor behaves as specified.

Seagate is excluded for the fourth week running. Average equity $857m against $9,972m of assets, 8.59%, ratio 371.53%, because the window opens at negative $453m and closes at $2.17bn.

Neither exclusion is imputed or replaced. The remaining twelve factors renormalise, Expedia carries coverage 0.98 and Seagate 0.98. Allstate and Travelers also sit below 1.0, at 0.9706, for an unrelated reason: neither reports a gross profit line, so the gross-profitability factor has no input at all. An insurer has no cost of goods sold, which is a fact about the accounts and not about the business.

## The ten

### 1 · FTNT — Fortinet · $169.13 · score 80.80

Network security software, around 15,472 employees. Top of the list for the second week on a week its price fell 13.16%. It closed 14.20% below its 52-week high, against 0.10% a week ago, which is the single largest change in that criterion among the ten.

Relative strength is still the 94.8th percentile on a 103.43% year. The deepest net cash position here at −3.34× EBITDA on debt to equity of 0.32, with debt safety scoring 100. Free-cash-flow margin a 40.03% median, return on invested capital 77.36%, return on equity 117.44% annualised. Accruals −11.74% of assets.

Quarterly EPS +45.61% on a $0.57 base scores 65.61, the second lowest of the ten on that criterion. Supply and demand 39.40 on 5.7m shares against a 3.9m average. Institutional ownership 71.40%. Coverage 1.0.

### 2 · FIX — Comfort Systems USA · $1,439.07 · score 77.64

Mechanical and electrical contracting, around 22,700 employees. Quarterly EPS +91.74% on a $6.54 base, the annual series 97.6%, 62.1% and 32.0%, revenue growth a 50.26% median, return on invested capital 49.73%, return on equity 55.29%, net cash at −2.54× EBITDA on debt to equity of 0.10, debt safety 100.

Accruals −13.14% of assets, the second most conservative reading of the ten: more cash than the income statement shows. Institutional ownership 95.81%.

It closed 30.55% below its 52-week high after a 16.12% fall on the week, scoring 49.08 on new highs. Supply and demand 23.71 on 374,900 shares against a 343,090 average. Its weakest quality reading is gross profitability at 37.72, on gross profit equal to 33.95% of assets against a margin on sales of 25.85%. Coverage 1.0.

### 3 · MU — Micron · $878.84 · score 77.58

Memory and storage semiconductors, around 61,000 employees. The strongest relative strength of the ten at the 99.6th percentile, on a 334.36% twelve-month gain that is also the highest here.

And it closed 29.95% below its own 52-week high, scoring 50.08, after a 14.59% fall on the week. A company can be the universe's strongest performer over a year and a third off its own peak at the same time.

Quarterly EPS growth runs past the model's 500% clamp and is scored at 500%, on a $1.69 base; revenue growth is a 345.72% four-quarter median, the highest here. Return on invested capital 58.21%, return on equity 66.64%, net cash at −0.52× EBITDA. Accruals −0.72% of assets, the closest to neutral in the list. Institutional ownership 79.74%.

The quarter behind the earnings factors is the one ending 31 May, which is the most recent quarter the database holds for this company. Coverage 1.0.

### 4 · ALL — The Allstate Corporation · $247.88 · score 76.89

Property and casualty insurance, around 53,000 employees. New to the record, from 25th, on the best week of the ten: the price rose 8.04%.

Quarterly EPS +61.07% on a $7.86 base scores 81.07, and the annual series is 123.9%, 500.0% and 77.0% — the middle figure is at the model's clamp. Institutional ownership 86.12% scores 91.35. Three of the ten saturate that factor at 100.00, so this is the highest reading in the list that is not sitting on the ceiling. Return on invested capital 36.31%, computed on trailing net income rather than EBIT because the EBIT denominator is not interpretable for a balance-sheet business, and return on equity 46.11%, which carries 0.08 of the weight here against 0.02 elsewhere for the same reason.

It closed 10.21% below its 52-week high. Relative strength is the 72.1st percentile on a 29.12% year, 2.1 points above the line below which the model subtracts 15. Free-cash-flow margin a 17.91% median with accruals at +0.67% of assets. Revenue growth 10.82% scores 45.20. No gross profit line, so coverage is 0.9706.

### 5 · NVDA — NVIDIA · $214.13 · score 76.72

Semiconductors, around 42,000 employees. Return on invested capital 87.75%, the highest magnitude in the list, with return on equity 117.21% and a 45.01% median free-cash-flow margin. Gross profit equals 70.64% of assets, which scores 78.49, the highest gross-profitability reading of the ten.

Relative strength is the 62.5th percentile, and below the 70th the model subtracts 15 points, so the sub-score is 47.50 — the second lowest here. The twelve-month gain behind it is 17.93%.

Accruals are +18.27% of assets, by far the largest of the two positive readings in the list — Allstate is the other, at +0.67% — and the only large one: reported profit running ahead of operating cash flow, scaled by the balance sheet. Quarterly EPS +128.70% from the quarter ending 31 July, on a $1.08 base, and the annual series 66.0%, 145.5% and 500.0%. It closed 12.01% below its high. Coverage 1.0.

### 6 · EXPE — Expedia Group · $288.95 · score 76.50

Travel services, around 16,000 employees. New to the record, from 14th, with the price up 5.37% on the week.

Quarterly EPS +179.69% on a $2.61 base, the annual series 9.9%, 70.7% and 145.5%, return on invested capital 32.24%. It closed 15.39% below its 52-week high and relative strength is the 78th percentile on a 36.10% year.

Debt safety scores 99.32 on a combination worth stating in full: debt to equity of 4.70, which is high, and net debt at −0.95× EBITDA, which is a net cash position. The two are not in conflict — the equity base is small enough that the ratio is large while the cash still exceeds the debt — and it is the same small equity base that removes the return on equity, set out above.

Free-cash-flow margin a 16.50% median with accruals at −10.94% of assets. Gross profitability 54.28, on gross profit equal to 48.86% of assets against a margin on sales of 90.66%. Institutional ownership reads 108.60%, above 100%, an artefact of share lending and double counting in the provider's data rather than a fact about ownership; the factor saturates at 100.00, which that artefact inflates. Coverage 0.98.

### 7 · DAVE — Dave Inc. · $367.40 · score 76.15

Consumer finance software, which the data classes as Technology and application software and which is why the sector count above reads six, around 280 employees and a $4.69bn market capitalisation — by far the smallest headcount in the record so far. New this week, from 11th, and the only one of the four new entries whose price did not rise: it fell 0.28%.

It is the first name in the record to appear in the top ten with a quarterly-earnings score of zero. Quarterly EPS is −22.06% on a $0.68 base, which scores 0.00 on the criterion that carries 0.07 of the weight. The annual series behind it is 217.1%, 213.5% and 62.7%, which scores 92.00. The two criteria disagree as loudly as anywhere in the record, and they are separate criteria for exactly this reason.

What puts it in the list is the rest. Gross profit equals 98.30% of assets, which saturates gross profitability at 100.00 and is the highest such reading the record has carried. Free-cash-flow margin a 52.43% median with accruals at −18.27% of assets, the most conservative reading of the ten. Return on invested capital 44.51%, return on equity 104.78%. Relative strength the 92.1st percentile on a 73.68% year.

Its weakest balance-sheet reading is debt safety at 70.23, on debt to equity of 1.29 and net debt at 1.08× EBITDA. Institutional ownership reads 110.10%, above 100% and the same artefact as Expedia's; the factor saturates at 100.00. Coverage 1.0.

### 8 · STX — Seagate · $639.01 · score 75.65

Hard drives and storage, based in Singapore, around 30,000 employees. The worst week of the ten: the price fell 18.39%, and it closed 44.11% below its 52-week high, which scores 26.49 and is the lowest new-highs reading of the list by a wide margin.

Relative strength is still the 98.8th percentile on a 184.15% year, and quarterly EPS +150% on a $2.30 base with an annual series of 109.8%, 333.1% and 162.5%. Return on invested capital 67.01%, free-cash-flow margin a 26.06% median, accruals −4.91% of assets.

The return on equity is excluded for the fourth week running, under the conditions set out above. Debt safety 66.87 on debt to equity of 1.78 and net debt at 1.32× EBITDA. Institutional ownership 84.56%, down 3.69% on the quarter, the largest decline of the ten. Coverage 0.98.

### 9 · TRV — The Travelers Companies · $389.54 · score 75.22

Property and casualty insurance, around 34,000 employees. New to the record from 44th, the largest single-week climb the record has carried, on a price up 5.64%. The model types it as cyclical, the second after Qualys last week.

It closed 1.96% below its 52-week high, which scores 100.00 — the only saturated new-highs reading of the ten. Supply and demand is 74.99 on 3.2m shares against a 1.3m average, also the highest here and the only reading of that factor above 50 in the list. Those two are the whole case on the price side, with relative strength at the 85th percentile on a 50.68% year.

The quality block is where the cyclical label comes from. Revenue growth is a 0.31% four-quarter median, which scores 15.16 and is the lowest single quality reading in the list. Return on invested capital 20.82% on trailing net income, return on equity 26.51% scoring 53.78 on the weight of 0.08 that financials carry. Quarterly EPS +57.01% on a $6.63 base, the annual series 27.9%, 68.3% and 8.6%. Institutional ownership 91.20% saturates that factor at 100.00. No gross profit line, so coverage is 0.9706.

### 10 · PLTR — Palantir · $186.03 · score 75.14

Data and analytics software, around 4,401 employees. Second last week, tenth now, after a price fall of 11.01%.

Relative strength is the weakest of the ten and the weakest the record has carried in a top ten: the 46th percentile on a 4.44% twelve-month gain. Below the 70th the model subtracts 15 points, so the factor carrying the heaviest weight in the model scores 31.00. A week ago the same factor scored 43.00 on the 58th percentile.

What keeps it in the list is the rest. Quarterly EPS +213.83% on a $0.14 base, the annual series 228.1%, 110.0% and 155.6%, revenue growth a 92.83% median, free-cash-flow margin 54.47% — the highest of the ten — return on invested capital 32.19%, return on equity 38.42%, net cash at −1.98× EBITDA on debt to equity of 0.02, and debt safety 100. Accruals −3.28% of assets. It closed 12.64% below its 52-week high.

The small base under the quarterly figure is worth stating plainly: a move from $0.14 produces a large percentage without needing to be a large amount. Coverage 1.0.

## How this snapshot was produced

This entry was produced on Monday 19 October, three days after the close it describes, and it is a point-in-time reconstruction rather than a live read. The rule added in specification v1.1 reads inputs live when the run date is the most recent trading day and today is not a trading day; Monday is a trading day, so that window was closed and the fundamentals went through the 75-day reporting lag. The cut-off is therefore 2 August: a quarter ending on or before that date is treated as public and one ending after it is not. Three companies in the universe have a quarter ending after it — Adobe, General Mills and Oracle, all on 31 August — and that is the whole reach of the lag on this snapshot. Of the ten below, eight were scored on the quarter ending 30 June, NVIDIA on the one ending 31 July, and Micron on the one ending 31 May, which is the most recent quarter the database holds for it. The effect on coverage: 87.8% of the universe carries a quarterly-earnings score against 88.2% a week earlier, a difference of three companies.

No market reading existed for 16 October, because no run took place that day. A run executed later cannot produce one: the live fetch belongs to the run of the date itself. The reading was computed afterwards from the index and volatility closes on or before 16 October, by the same formula the live path uses, giving 64.19 and regime Caution against the 90.84 and Bull of Thursday the 15th. The first attempt at this snapshot was scored with Thursday's figure and the gate passed it, because market health is identical for every company and no check on ordering or reproducibility can see an error in it. The published figures are the second attempt. Between the two, the top ten is identical name for name and in the same order, every score is 2.66 to 2.69 points lower, and the count of companies above the ranking floor falls from 157 to 116.

Writing that reading required reopening a date the gate had already closed, because a closed date's raw data is read-only by design and the guard that enforces it behaved correctly. The record of the closure stored only its current state, so the reopening left no trace and the date now reads as closed once, cleanly. Three checks were added to the gate for this, taking it from twelve to fifteen: the market reading must be dated the run date, the stored market factor must reproduce from it, and a date's raw data must still match what was closed unless a reopening is on record with a stated reason. The reopening is now an operation that requires that reason rather than a manual deletion. Specification v1.2 and the addendum to the fidelity-controls paper set out both defects in full.

One field in this file is not point-in-time. Prices, fundamentals, relative strength and ownership are all read as of 16 October, but the descriptive block on each company — headcount, market capitalisation, business description — comes from the current profile record, which this run refreshed. Micron's headcount reads 61,000 here and 53,000 in the 9 October file for that reason, and not because anything happened at the company.

The gate passed with zero failures. It carries one warning: the dates already closed have no history in the new log, because the log did not exist when they were closed. Universe price freshness is 97.04%, relative strength reproduces from stored prices on all 772 rows, and both reconciliation layers show 0.00% discrepancy. The 2 October entry now fails the new market-reading check, because it was scored with the reading of 1 October carried forward a day, which that file's own notes state.

## What is not here

No target prices, no ratings, no position sizing, and no view on whether any of these should be bought or held.

The screener ranks companies against criteria written down in full and reproducible from the CSV and the papers in this repository. It does not forecast prices, it has not been shown to anticipate returns, and the record that would let anyone judge that is four files long.

Not investment advice. Independent researcher, not a regulated adviser. No positions in any company named.
