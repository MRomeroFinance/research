# Weekly notes — 9 October 2026

Third file of the forward record. The ranking below is what the screener produced at Friday's US close, and the CSV that goes with it sits in `track-record/`. This file explains what the system measured. It is commentary, not the record, and no return is ever computed from it.

778 companies scored out of 805 active. 145 cleared the ranking floor of 60 and 16 rows carry a low-coverage flag. Average coverage across the universe is 0.9772. Market health read 91.65 and the regime is classified Bull, with SPY 1.10% above its 50-day average and 7.62% above its 200-day, VIX at 15.41. That reading is identical for every company in the universe, so it lifts the level of every score and cannot touch the order.

## What the model is, in one paragraph

Thirteen criteria, each scored 0 to 100. Seven are O'Neil's CAN SLIM criteria and carry 0.70 of the weight; six are fundamental quality measures and carry 0.30. Twelve of the thirteen score a magnitude against a band that is a fixed number, so the same accounts produce the same score in any week. The thirteenth is relative strength, a cross-sectional percentile of the universe by construction, because that is what O'Neil's criterion is; at 0.13 it is also the heaviest single weight. The Investment Score is the weighted mean of the criteria that have data, with missing ones excluded and the remaining weights renormalised. Nine sectors carry weight overrides, so the exact weight on a factor depends on the company's sector. Nothing is imputed: a factor with no input produces no number, and the coverage figure on every row says how much of the model stood behind that score.

## How to read the numbers

Everything called a score below is a sub-score on that 0 to 100 scale. It says where a company sits on one criterion, and nothing about what the company is worth.

Every figure quoted as a magnitude is the one the sub-score was computed from, not a similar figure from the same report. Return on equity is the annualised trailing-twelve-month figure over average equity, not the per-quarter number stored beside it. The free-cash-flow margin is the median of up to four quarters, not the latest one. Growth figures are shown after the model's own clamps, so a quarterly earnings jump the provider reports above 500% appears here as the 500% the model actually scored.

Every comparison in this file — highest, lowest, nearest, widest — was checked against all ten rows, and every week-on-week change is measured against the 2 October CSV in `track-record/`.

## Three things about the list as a whole

**The list went down.** Six of the ten fell week on week and four rose, after a week in which all ten rose. Seagate lost 8.47, NVIDIA 2.69, TSMC 1.73, Micron 1.60, Fortinet 0.83 and Comfort Systems 0.66. Palantir gained 6.42, Qualys 1.99, Dell 1.10 and Arista 0.38. There is no Elite tier this week: Seagate held the only one last Friday at 87.83 and is now at 79.36.

**The supply-and-demand criterion collapsed again, and further than before.** Every one of the ten scores below 50 on it. Palantir is highest at 40.26, then Dell at 2.64 — the gap between first and second on that factor is almost the whole range — and Fortinet is at 0.23 on 2.1m shares against a 4.1m average. Last Friday Seagate and Western Digital both scored 100 on this factor, on volume around three and a half times their own averages. Both are lower this week and Western Digital has left the list.

A single day's volume against a 30-day average is noisy, which is why the figure can swing from 100 to 17 in a week. It describes Friday. The model does not know why the volume was or was not there.

**Nine of the top ten are Technology, against 29.6% of the universe.** Comfort Systems is the exception and it is Industrials. The top twenty-five holds fourteen Technology, three Industrials, three Basic Materials, two Consumer Cyclical, and one each in Healthcare, Financial Services and Communication Services. Nothing in the model penalises correlation and it is not equipped to: it scores companies one at a time and sorts.

## What changed from last week

Three in, three out, the largest turnover so far, and this week the two sides are symmetrical.

Palantir went from 15th to 2nd on a 6.42 move, Qualys from 17th to 9th on 1.99, and Dell from 16th to 10th on 1.10. All three rose into the list.

Western Digital fell 7.73 and went from 4th to 15th, NetApp fell 4.22 from 9th to 17th, and Teradyne fell 4.07 from 10th to 18th. All three fell out of it. Last week one of the two exits had been a company that stood still while others passed it; this week every entry earned its place and every exit lost it.

## Two returns on equity, thrown out for different reasons

Two of the ten have no return-on-equity score, and the guard excluded them under different conditions. It is worth setting out together because the two cases are what the guard is shaped around.

The ratio is trailing twelve-month net income over *average* equity, the mean of the opening and closing balance over that window. Seagate's average equity is $857m against $9.97bn of assets, 8.59%, because the window opens at negative $453m and closes at $2.17bn. The ratio computes to 371.53%. The guard requires both conditions — equity below 10% of assets and a ratio above 100% — and both hold, so the factor returns nothing.

Dell does not need the second condition. Its average equity is negative outright, −$2.0965bn against $127.39bn of assets, and the ratio computes to −542.71%. Negative equity is excluded on its own: a return on a negative base is not a low return or a high one, it is not a return.

Neither exclusion is imputed or replaced. The remaining twelve factors renormalise and both rows carry coverage 0.98, the only two below 1.0 in the list. Dell also carries the consequence elsewhere: its debt-to-equity cannot be computed either, so its debt-safety score of 33.18, the lowest of the ten, rests on net debt at 3.68× EBITDA alone.

## The ten

### 1 · FTNT — Fortinet · $194.75 · score 82.49

Network security software, around 15,472 employees. Top of the list on a week its own score fell 0.83. It closed 0.10% below its 52-week high, the nearest of the ten, and relative strength is the 94.2nd percentile on a 125.95% year.

The deepest net cash position here at −3.34× EBITDA, with debt safety scoring 100. Free-cash-flow margin a 40.03% median, return on invested capital 77.36%, return on equity 117.44% annualised. Accruals −11.74% of assets, the second most conservative reading of the ten.

Supply and demand 0.23, the lowest here and close to the floor of the factor, on 2.1m shares against a 4.1m average. Quarterly EPS +45.61% on a $0.57 base; the annual series 7.5%, 55.1% and 36.1%. Coverage 1.0.

### 2 · PLTR — Palantir · $209.05 · score 82.18

Data and analytics software, around 4,401 employees. Second on score with the weakest relative strength of the ten: the 58th percentile, on a 12.71% twelve-month gain that is also the lowest here. The model subtracts 15 points below the 70th percentile, so the factor carrying the heaviest weight in the model scores 43.00 on the company sitting second overall.

What puts it there is the rest. Quarterly EPS +213.83% on a $0.14 base, the annual series 228.1%, 110.0% and 155.6%, revenue growth a 92.83% median, free-cash-flow margin 54.47% — the highest of the ten — return on invested capital 32.19%, net cash at −1.98× EBITDA and debt safety 100. It closed 0.12% below its 52-week high.

The small base under the quarterly figure is worth stating plainly: a move from $0.14 produces a large percentage without needing to be a large amount. Coverage 1.0.

### 3 · FIX — Comfort Systems USA · $1,715.69 · score 81.30

Mechanical and electrical contracting, around 22,700 employees, and the only name in the ten that is not Technology. Quarterly EPS +91.74% on a $6.54 base, the annual series 97.6%, 62.1% and 32.0%, revenue growth a 50.26% median, return on invested capital 49.73%, net cash at −2.54× EBITDA and debt safety 100.

Accruals are at −13.14% of assets, the most conservative reading of the ten: more cash than the income statement shows. Institutional ownership 95.65%.

Its weakest quality reading is gross profitability at 37.72, on gross profit equal to 33.95% of assets against a margin on sales of 25.85%. It closed 17.20% below its 52-week high, and supply and demand is 5.22 on 204,055 shares against a 323,692 average. Coverage 1.0.

### 4 · MU — Micron · $1,029.00 · score 81.24

Memory and storage semiconductors, around 53,000 employees. The strongest relative strength of the ten at the 99.6th percentile, on a 435.54% twelve-month gain that is also the highest here by a wide margin — the next is Dell at 279.96%.

And it closed 18.00% below its own 52-week high, which is the second worst new-highs reading in the list. A company can be the universe's strongest performer over a year and well off its own peak at the same time; the two criteria measure different things and here they disagree.

Quarterly EPS growth runs past the model's 500% clamp and is scored at 500%; revenue growth is a 345.72% four-quarter median, the highest here. Return on invested capital 58.21%, return on equity 66.64%, net cash at −0.52× EBITDA. Accruals −0.72% of assets, the closest to neutral in the list. Coverage 1.0.

### 5 · ANET — Arista Networks · $216.74 · score 80.33

Data-centre and AI networking, around 5,115 employees, the smallest headcount here. One of the four that rose this week, by 0.38, and it closed 0.31% below its 52-week high.

Free-cash-flow margin a 51.44% median, revenue growth 37.69%, return on invested capital 28.68%, return on equity 31.48%. Relative strength the 76.8th percentile on a 36.98% year, the third lowest in the list.

Two readings carry the same footnote as the previous two weeks. Gross profitability is 31.11, the second lowest quality score here, on gross profit equal to 28.00% of assets against a margin on sales of 62.93%. And the debt-safety score of 91.36 rests on the FY-2022 annual statement, the last one carrying a debt line; no quarter since has reported one. The model falls back to the most recent statement that carries the ratio, and that statement is now nearly four years old. An absent field is not the same as an absent liability. Quarterly EPS +35.21%, the second lowest of the ten. Coverage 1.0.

### 6 · NVDA — NVIDIA · $229.28 · score 79.53

Semiconductors, around 42,000 employees. Return on invested capital 87.75%, the highest magnitude in the list, with return on equity 117.21% and a 45.01% median free-cash-flow margin. Gross profit equals 70.64% of assets, which scores 78.49, the highest gross-profitability reading of the ten.

Relative strength is the 64.8th percentile, the second lowest here after Palantir, and below the 70th the model subtracts 15 points, so the sub-score is 49.80. The twelve-month gain behind it is 19.22%.

Accruals are +18.27% of assets, the only positive reading in the list: reported profit running ahead of operating cash flow, scaled by the balance sheet. Every other name here has cash running ahead of profit. Quarterly EPS +128.70% from the July quarter, on a $1.08 base. It closed 5.79% below its high. Coverage 1.0.

### 7 · STX — Seagate · $783.00 · score 79.36

Hard drives and storage, based in Singapore, around 30,000 employees. Last Friday it held the only Elite tier in the list, first at 87.83. This week it is seventh at 79.36, a fall of 8.47 and the largest of the ten.

Relative strength is still the 98.6th percentile on a 254.98% year, and quarterly EPS +150% on a $2.30 base with an annual series of 109.8%, 333.1% and 162.5%. Return on invested capital 67.01%.

What moved is the price side. It closed 31.51% below its 52-week high, the worst new-highs reading of the ten, scoring 47.48 on that criterion. Supply and demand went from 100.00 last Friday to 17.19 this one, on 3.9m shares against a 4.2m average, after a week when it traded at more than three times its average.

The return on equity is excluded for the third week running, under the conditions set out above. Debt safety 66.87 on debt to equity of 1.78 and net debt at 1.32× EBITDA. Coverage 0.98.

### 8 · TSM — TSMC · $453.31 · score 77.54

Semiconductor foundry, Taiwan, around 76,907 employees, trading in dollars on the NYSE and reporting in Taiwan dollars. Quarterly EPS +77.41% on a TWD 76.80 base, revenue growth a 36.05% median, return on invested capital 31.63%, return on equity 40.26%, net cash at −2.14× EBITDA and debt safety 100.

Institutional sponsorship scores 27.29 on 15.47% ownership, the lowest reading in the list by a long way. That figure is what the data feed reports for the NYSE-listed ADR, not for TSMC's total shares. Other ADRs in the universe read near zero on the same field — Nintendo 0.13%, Tencent 0.17%, Fanuc 0.23% — which cannot be a statement about those companies. The database does not record what the percentage covers, so the model scores the number it has. No adjustment is made, because an adjustment would be a figure nobody could reproduce.

Gross profitability 33.80, on gross profit equal to 30.42% of assets against a 67.72% margin on sales. It closed 7.01% below its high. Coverage 1.0.

### 9 · QLYS — Qualys · $202.42 · score 77.32

Cloud security and compliance software, around 2,718 employees. New to the record this week, from 17th, and the first name in it the model types as cyclical rather than compounder or growth.

The classifier is reading a split. The quality block is strong: free-cash-flow margin a 47.71% median, return on invested capital 32.33%, return on equity 38.59%, net cash at −3.03× EBITDA and debt safety 100, with accruals at −10.65% of assets. The earnings block is the weakest of the ten on all three criteria: quarterly EPS +15.38% scores 35.38, the annual series 16.3%, 14.8% and 46.3% scores 68.16, and revenue growth of 11.04% scores 45.83. A company earning high returns on a slow-growing base is what that label is for.

It closed 0.97% below its 52-week high and relative strength is the 85.6th percentile on a 55.97% year. Institutional ownership reads 110.25%, which is above 100%: an artefact of share lending and double counting in the provider's data rather than a fact about ownership, so the figure is given and not ranked on. It is also the highest institutional sub-score here at 93.58, which that artefact inflates. Coverage 1.0.

### 10 · DELL — Dell Technologies · $586.06 · score 76.81

Servers, storage and PCs, around 97,000 employees and by far the largest headcount in the list. New this week, from 16th.

It is here on price and earnings. Relative strength is the 99th percentile, second only to Micron, on a 279.96% twelve-month gain. Quarterly EPS +272.67% from the July quarter on a $1.72 base, the annual series 35.0%, 43.2% and 36.5%, revenue growth a 57.75% median, return on invested capital 40.63%. It closed 1.59% below its 52-week high.

It also holds the three weakest quality readings of the ten. Gross profit equals 23.50% of assets against a margin on sales of 20.93%, scoring 26.11. The free-cash-flow margin is a 4.61% median, scoring 13.16 — the next lowest in the list is Comfort Systems at 56.92, so this is not a close call. And debt safety is 33.18 on net debt at 3.68× EBITDA, with no debt-to-equity figure available because equity is negative.

The return on equity is excluded for that reason, as set out above. Supply and demand 2.64 on 5.3m shares against a 9.3m average. Coverage 0.98.

## How this snapshot was produced

This is the first entry where the rule added in specification v1.1 fired on its own rather than being tested.

The Friday run executed after midnight local time, which put the system's clock on Saturday while the run date stayed on Friday. Under the previous rule that combination read every input point-in-time, with fundamentals treated as public only 75 days after the quarter closed — which would have cost 69 companies their quarterly-earnings factor for no reason, since the market had not reopened and nothing had moved. Under v1.1 the run read live, because the run date was the most recent trading day and the day it executed was not a trading day. The signature is visible in the coverage: 686 of 778 companies carry a quarterly-earnings score, 88.2%, against the 79% a point-in-time read produces on the same data.

Two runs carry Friday's date, one before the US close and one after. The second is the one that counts, and the check that matters is that it was not blocked: a date the gate has closed cannot have its prices rewritten, and had the earlier run closed Friday, the later one would have been left holding Thursday's prices under Friday's date. It did not. The date was sealed by the second run, all ten closes differ from Thursday's, and 758 of 778 rows carry a price dated 9 October.

The full gate passed with zero failures and zero warnings, 0.00% discrepancy on both reconciliation layers, universe price freshness at 97.43%, and relative strength reproducing from stored prices on all 773 rows.

## What is not here

No target prices, no ratings, no position sizing, and no view on whether any of these should be bought or held.

The screener ranks companies against criteria written down in full and reproducible from the CSV and the papers in this repository. It does not forecast prices, it has not been shown to anticipate returns, and the record that would let anyone judge that is three files long.

Not investment advice. Independent researcher, not a regulated adviser. No positions in any company named.
