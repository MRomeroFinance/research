# Weekly notes — 2 October 2026

Second file of the forward record. The ranking below is what the screener produced at Friday's US close, and the CSV that goes with it sits in `track-record/`. This file explains what the system measured. It is commentary, not the record, and no return is ever computed from it.

778 companies scored out of 805 active. 146 cleared the ranking floor of 60, up from 123 last week, and 16 rows carry a low-coverage flag. Average coverage across the universe is 0.9773. Market health read 90.48 and the regime is classified Bull, with SPY 0.32% above its 50-day average and 6.62% above its 200-day, VIX at 16.39. That reading comes from the 1 October row of the indicator table, the most recent one on or before the scoring date; it is identical for every company in the universe, so it lifts the level of every score and cannot touch the order.

## What the model is, in one paragraph

Thirteen criteria, each scored 0 to 100. Seven are O'Neil's CAN SLIM criteria and carry 0.70 of the weight; six are fundamental quality measures and carry 0.30. Twelve of the thirteen score a magnitude against a band that is a fixed number, so the same accounts produce the same score in any week. The thirteenth is relative strength, a cross-sectional percentile of the universe by construction, because that is what O'Neil's criterion is; at 0.13 it is also the heaviest single weight. The Investment Score is the weighted mean of the criteria that have data, with missing ones excluded and the remaining weights renormalised. Nine sectors carry weight overrides, so the exact weight on a factor depends on the company's sector. Nothing is imputed: a factor with no input produces no number, and the coverage figure on every row says how much of the model stood behind that score.

## How to read the numbers

Everything called a score below is a sub-score on that 0 to 100 scale. It says where a company sits on one criterion, and nothing about what the company is worth.

Every figure quoted as a magnitude is the one the sub-score was computed from, not a similar figure from the same report. Return on equity is the annualised trailing-twelve-month figure over average equity, not the per-quarter number stored beside it. The free-cash-flow margin is the median of up to four quarters, not the latest one. Growth figures are shown after the model's own clamps, so a quarterly earnings jump the provider reports above 500% appears here as the 500% the model actually scored.

Every comparison in this file — highest, lowest, nearest, widest — was checked against all ten rows before it was written, and every week-on-week change is measured against the 25 September CSV in `track-record/`.

## Three things about the list as a whole

**Nobody fell.** All ten rose week on week, from Arista at +0.65 to Seagate at +7.47. Last week's file described a list that collectively failed one of the seven criteria the model is named after; this week the same list went up across the board. Neither fact is evidence of anything about returns.

**The supply-and-demand criterion split in two.** Last week nine of the ten failed it. This week Seagate and Western Digital both score 100 on it — Seagate traded 13.6m shares against a 3.9m average, Western Digital 24.7m against 7.0m, roughly three and a half times normal in both cases — and they are also the two largest weekly gainers. NetApp is at 59.13. The other seven are still where they were: Fortinet 12.54, Comfort Systems 13.16, Arista 13.90, TSMC 21.35, Micron 22.72, NVIDIA 23.11, Teradyne 36.47.

A single day's volume against a 30-day average is noisy. This describes Friday. It is not evidence about any trend, and the model does not know why the volume was there.

**Nine of the top ten are Technology, against 29.6% of the universe.** Comfort Systems is the only one that is not, and it is Industrials. Widening to the top twenty-five gives sixteen Technology, three Industrials, three Basic Materials and one each in Healthcare, Consumer Cyclical and Communication Services. The concentration in the top ten is roughly three times the concentration of what it was drawn from. Nothing in the model penalises correlation and it is not equipped to: it scores companies one at a time and sorts.

## What changed from last week

Two names in, two out, and they got there differently.

NetApp went from 21st to 9th on a +5.76 move, and Teradyne from 18th to 10th on +5.08. Both rose into the list on their own scores.

MeiraGTx fell, from 76.09 to 72.99, and from 9th to 21st. Aya Gold & Silver did not: it went from 77.01 to 76.88, essentially flat, and dropped from 7th to 13th because six other companies passed it. One of the two exits is a company whose score deteriorated and the other is a company that stood still in a week when the rest moved. The CSV records both as "no longer in the top ten".

## The ten

### 1 · STX — Seagate · $848.99 · score 87.83

Hard drives and storage, based in Singapore, around 30,000 employees. The only Elite tier in the list, and the largest weekly gain at +7.47. Up 234.97% over twelve months, the 97.8th percentile. Quarterly EPS +150% on a $2.30 base, annual EPS growth of 109.8%, 333.1% and 162.5% across the series, revenue growth at a 48.49% four-quarter median, return on invested capital 67.01%.

For the second week running a factor was thrown out by a guard rather than by absent data. The annualised return on equity computes to 371.53%. The model divides trailing net income by *average* equity, and Seagate's equity at the start of that window was negative $453m against $2.17bn at the end, so the denominator is an $857m average on a $9.97bn balance sheet — 8.59% of assets. The guard requires both conditions: equity below 10% of assets and a ratio above 100%. Both hold, the factor returns nothing, and the remaining twelve renormalise. Coverage 0.98, the only row of the ten below 1.0.

What the balance sheet does say is scored separately: debt to equity 1.78 and net debt at 1.32× EBITDA give 66.87 on debt safety, the second lowest of the ten. Gross profitability 61.93 on gross profit equal to 55.74% of assets. Free-cash-flow margin a 26.06% median with accruals at −4.91% of assets. Supply and demand 100.00 on Friday's volume.

### 2 · FTNT — Fortinet · $180.95 · score 83.32

Network security software, around 15,472 employees. The deepest net cash position of the ten at −3.34× EBITDA, on a free-cash-flow margin of 40.03% and return on invested capital of 77.36%. Return on equity 117.44% annualised. Debt safety scores 100.00.

It closed 1.17% below its 52-week high, the second nearest here after TSMC. Relative strength the 93rd percentile on a 109.70% year. Quarterly EPS +45.61% on a $0.57 base, the annual series 7.5%, 55.1% and 36.1%.

Accruals are at −11.74% of assets, the second most conservative reading of the ten: operating cash flow running well ahead of reported profit. Supply and demand 12.54, the lowest in the list, on 3.4m shares against a 4.2m average. Coverage 1.0.

### 3 · MU — Micron · $1,074.89 · score 82.84

Memory and storage semiconductors, around 53,000 employees. The strongest relative strength of the ten at the 99.5th percentile, on a 485.91% twelve-month gain — more than twice the next name on that measure. Quarterly EPS growth runs past the model's 500% clamp and is scored at 500%; revenue growth is a 345.72% four-quarter median, the highest here. Return on invested capital 58.21%, return on equity 66.64%, net cash at −0.52× EBITDA.

Its weakest quality reading is gross profitability at 54.28, on gross profit equal to 48.85% of assets against a margin on sales of 84.56%. The gap between those two figures is the size of the asset base, which is what the factor is built to notice: a high margin on a very large balance sheet is a different thing from a high margin on a small one.

Accruals −0.72% of assets, the closest to neutral in the list. Supply and demand 22.72. Closed 14.34% below its 52-week high. Coverage 1.0.

### 4 · WDC — Western Digital · $415.29 · score 82.77

Hard drives and flash storage, around 40,000 employees. Fourth on score and 48.06% below its 52-week high, which is the worst new-highs reading of the ten by a wide margin — the next worst is Seagate at −25.74% — and scores 19.89 on that criterion. It is in the list anyway because relative strength is the 97.4th percentile on a 216.88% year, quarterly EPS runs past the 500% clamp, the annual series reads 407.0%, 303.4% and 51.4%, and return on invested capital is 43.39%.

The reading that deserves attention is accruals: +38.73% of assets, by far the largest positive in the list. Positive means reported profit is running ahead of operating cash flow, scaled by the balance sheet. The free-cash-flow factor carries that overlay and scores 57.79 despite a 25.48% median margin. This is one of the few places the model looks at the quality of reported earnings rather than their size, and on this name it is pointing somewhere.

Supply and demand 100.00 on 24.7m shares against a 7.0m average. Institutional ownership 91.92%, down 9.35% over the quarter, the largest ownership decline of the ten. Coverage 1.0.

### 5 · NVDA — NVIDIA · $233.95 · score 82.22

Semiconductors, around 42,000 employees. The best quality block in the list — return on invested capital 87.75%, return on equity 117.21%, a 45.01% median free-cash-flow margin, gross profit equal to 70.64% of assets for the highest gross-profitability score of the ten at 78.49 — and the worst reading on the heaviest factor in the model.

Relative strength is the 68.8th percentile. The model subtracts 15 points below the 70th, so the sub-score is 53.80, and it is the only name here below that line. The twelve-month gain behind it is 24.01%, against 485.91% for Micron. The largest company in the list is, on O'Neil's own leadership criterion, the laggard of the ten.

Quarterly EPS +128.70% on a $1.08 base, from the July quarter. Accruals +18.27% of assets, the second largest positive. Closed 1.65% below its high. Coverage 1.0.

### 6 · FIX — Comfort Systems USA · $1,728.01 · score 81.96

Mechanical and electrical contracting, around 22,700 employees, and the only name in the ten that is not Technology. Quarterly EPS +91.74% on a $6.54 base, the annual series 97.6%, 62.1% and 32.0%, revenue growth a 50.26% median, return on invested capital 49.73%, net cash at −2.54× EBITDA and debt safety 100.00.

Accruals are at −13.14% of assets, the most conservative reading of the ten: more cash than the income statement shows. Institutional ownership 95.54%. Two companies in the list carry a higher figure, NetApp at 101.96% and Teradyne at 100.92%, and both of those are above 100%: an artefact of share lending and double counting in the provider's data rather than a fact about ownership, so the figure is given and not ranked on.

Its weakest quality reading is gross profitability at 37.72, on gross profit equal to 33.95% of assets. Supply and demand 13.16. Coverage 1.0.

### 7 · ANET — Arista Networks · $207.35 · score 79.95

Data-centre and AI networking, around 5,115 employees, the smallest headcount in the list. The highest free-cash-flow margin of the ten at a 51.44% median, revenue growth 37.69%, return on invested capital 28.68%, return on equity 31.48%. It closed 3.51% below its 52-week high.

Two readings need the same footnote as last week, and both are still true. Gross profitability is 31.11, the lowest quality score in the ten, on gross profit equal to 28.00% of assets against a margin on sales of 62.93%. And the debt-safety score of 91.36 rests on the FY-2022 annual statement, which is the last one carrying a debt line; the provider has reported no debt figure on any quarter since. The model falls back to the most recent statement that carries the ratio, and here that statement is nearly four years old. An absent field is not the same as an absent liability.

Relative strength the 81.7th percentile on a 43.53% year, the second lowest here after NVIDIA. Quarterly EPS +35.21%, the lowest quarterly growth of the ten. Coverage 1.0.

### 8 · TSM — TSMC · $472.78 · score 79.27

Semiconductor foundry, Taiwan, around 76,907 employees, trading in dollars on the NYSE and reporting in Taiwan dollars. It closed 1.03% below its 52-week high, the nearest of the ten. Quarterly EPS +77.41% on a TWD 76.80 base, revenue growth a 36.05% median, return on invested capital 31.63%, return on equity 40.26%, net cash at −2.14× EBITDA and debt safety 100.00.

Institutional sponsorship scores 27.27 on 15.47% ownership, the lowest reading in the list by a long way. That figure is what the data feed reports for the NYSE-listed ADR, not for TSMC's total shares. Other ADRs in the universe read near zero on the same field — Nintendo 0.13%, Tencent 0.17%, Fanuc 0.23% — which cannot be a statement about those companies. The database does not record what the percentage covers, so the model scores the number it has. No adjustment is made, because an adjustment would be a figure nobody could reproduce.

Gross profitability 33.80, the second lowest here, on gross profit equal to 30.42% of assets against a 67.72% margin on sales. Coverage 1.0.

### 9 · NTAP — NetApp · $226.27 · score 78.99

Data storage and management software, around 11,700 employees. New to the record this week, from 21st, and the first name in it the model types as growth rather than compounder — the ten on 25 September were all compounders.

The classifier is reading a real split in the numbers. Return on invested capital 38.52% and return on equity 114.82% are strong, but annual EPS scores 43.72 on a series that reads 10.3%, 22.6% and −19.3%: a loss-making year sits inside the window the annual criterion looks at. Quarterly EPS is +64.66% from the July quarter. Debt safety is the lowest of the ten at 61.76, on debt to equity of 1.69 and net debt at 1.68× EBITDA.

Relative strength the 91.1st percentile on a 91.75% year. Closed 2.43% below its high. Free-cash-flow margin a 17.81% median with accruals at −4.37% of assets. Supply and demand 59.13, the third highest here. Institutional ownership reads 101.96%, which is above 100% and discussed under Comfort Systems above. Coverage 1.0.

### 10 · TER — Teradyne · $449.04 · score 78.63

Automated test equipment for semiconductors, and industrial robotics, around 6,600 employees. Also new, from 18th, and also typed growth.

Quarterly EPS is +387.76%, but the base is $0.49 and the annual series behind it reads 2.1%, 17.2% and −35.6%, which scores 23.63 — the lowest annual-earnings score of the ten by a distance. A very large quarterly number sitting on top of a weak multi-year series is exactly the shape the two criteria are there to separate, and here they disagree loudly.

Relative strength the 97.2nd percentile on a 211.17% year. Return on invested capital 36.96%, return on equity 36.66%, revenue growth a 103.90% median, net cash at −0.53× EBITDA. Institutional sponsorship is the only saturated reading of that factor in the list, scoring 100.00 on an ownership figure of 100.92% — again above 100%, again a data artefact rather than a finding. Closed 7.93% below its high. Coverage 1.0.

## How this snapshot was produced

Last week's file said that from 2 October every entry would come straight out of the live Friday run with no re-scoring. This is that entry, and getting there took a correction to the system rather than just running it.

The scoring code decides how to read its inputs from one rule: if the run date is today, read everything live; if it is a past date, read it point-in-time, with fundamentals treated as public only 75 days after the quarter closes. That reporting lag exists to approximate what was knowable on a past date when the database stores the end of each period and not the date it was reported.

The rule was using "is the run date today?" as a proxy for "has anything moved since?", and over a weekend that proxy is wrong. Between Friday's close and Monday's open the market has not reopened: the newest stored close is Friday's and the newest ownership reading predates it. The only input the lag would change is the fundamentals, and there it would discard results that are genuinely public — NVIDIA's July quarter, for one, which the lag treats as unpublished until 14 October. Scored that way, 69 companies lose their quarterly-earnings factor and NVIDIA's coverage falls from 1.00 to 0.88.

So the rule now reads live in one more case: when the run date is the most recent trading day and today is not a trading day. It is narrow on purpose. Once the market reopens on Monday, Friday is the past again and reads as a reconstruction. The specification records the change as version 1.1 with the reasoning, and no figure published before it changes, because 25 September is a reconstruction of a past date either way.

Writing that fix surfaced a second defect, which is the more interesting one. The row's date was being derived from the same variable that decides how inputs are read. Those had always been the same thing, and the change made them different: a Friday run reading live would have written its rows under Saturday's date. A guard added after a routing bug in September caught it on the first test run, before anything was written. The three defects documented in the fidelity paper were all found after the fact by reconstruction; this one was stopped at the point of writing, which is what the paper argues the control should become.

The full gate passed on this date with zero failures and zero warnings, 0.00% discrepancy on both reconciliation layers, universe price freshness at 98.46%, and relative strength reproducing from stored prices on all 773 rows.

## What is not here

No target prices, no ratings, no position sizing, and no view on whether any of these should be bought or held.

The screener ranks companies against criteria written down in full and reproducible from the CSV and the papers in this repository. It does not forecast prices, it has not been shown to anticipate returns, and the record that would let anyone judge that is two files long.

Not investment advice. Independent researcher, not a regulated adviser. No positions in any company named.
