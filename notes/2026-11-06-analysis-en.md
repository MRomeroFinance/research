# Weekly notes — 6 November 2026

Seventh file of the forward record. The ranking below is what the screener produced at Friday's US close, and the CSV that goes with it sits in `track-record/`. This file explains what the system measured. It is commentary, not the record, and no return is ever computed from it.

781 companies scored out of 808 active. 102 cleared the ranking floor of 60, down from 118, and 12 rows carry a low-coverage flag. Average coverage across the universe is 0.9777. Market health read 64.15 and the regime is classified Caution, with SPY 3.90% below its 50-day average and 1.05% above its 200-day, VIX at 25.64.

This is the first file written after a week in which the market fell hard. SPY went from 755.72 to 735.29, down 2.70%, nearly twice the largest weekly fall this record had previously carried. VIX went from 19.42 to 25.64, the highest Friday reading of the record and the second highest of any day in it. **Seven of the ten names below fell on the week, three of them by more than 12%, and the two largest falls belong to the first and the tenth.** Micron is still first after losing 22.01%, and Seagate is tenth after losing 28.48%.

## What the model is, in one paragraph

Thirteen criteria, each scored 0 to 100. Seven are O'Neil's CAN SLIM criteria and carry 0.70 of the weight; six are fundamental quality measures and carry 0.30. Twelve of the thirteen score a magnitude against a band that is a fixed number, so the same accounts produce the same score in any week. The thirteenth is relative strength, a cross-sectional percentile of the universe by construction, because that is what O'Neil's criterion is; at 0.13 it is also the heaviest single weight. The Investment Score is the weighted mean of the criteria that have data, with missing ones excluded and the remaining weights renormalised. Nine sectors carry weight overrides, so the exact weight on a factor depends on the company's sector. Nothing is imputed: a factor with no input produces no number, and the coverage figure on every row says how much of the model stood behind that score.

## How to read the numbers

Everything called a score below is a sub-score on that 0 to 100 scale. It says where a company sits on one criterion, and nothing about what the company is worth.

Every figure quoted as a magnitude is the one the sub-score was computed from.

Every comparison in this file was checked against all ten rows, and every week-on-week change is measured against the 30 October CSV in `track-record/`, not against the previous-score field the system stores, which compares with the last scoring run rather than with the last published snapshot. The difference is visible this week: Fortinet's stored field shows its score up 2.00, because the last run before this one was Thursday's. Against last Friday it is down 3.30.

## The market fell and the market factor rose

Market health went from 62.84 to 64.15. The decomposition is exact and has four terms:

| | 30 Oct | 6 Nov | contribution to the change |
|---|---|---|---|
| SPY above its 200-day | +4.10% | +1.05% | 0.00 — both above, both score +25 |
| SPY above its 50-day, step | −1.44% | −3.90% | 0.00 — both below, both score −10 |
| SPY above its 50-day, linear | −1.44% | −3.90% | **−3.69** |
| VIX | 19.42 | 25.64 | **+5.00** |

Those add to +1.31, which is the whole move. The trend terms say the market deteriorated. The volatility term is contrarian by design — above 25 it adds 5 points, below 15 it subtracts 5 — and this is the first time in the sixty days of stored readings that its upper branch has fired. The lower branch has fired on ten days, the 25 September file among them, where a VIX of 14.87 took 5 points off. This week the term fired upward, and it outweighed the trend.

The effect on the ranking is small: the market factor is identical for all 781 rows and carries 0.10 of the weight, so +1.31 of health is +0.131 on every score. The effect on the description is not small, and that is why it is set out here rather than left as a number in the header.

Three further properties of that factor, each verified against the stored series:

The put/call term is dead. It is written to add or subtract up to 10 points and the field is null in all sixty rows of the record, so it has never once fired. The formula declares four inputs and uses three.

The volatility term is a step function, so it has cliffs. VIX closed 0.64 above the 25 threshold. At 24.99 the health score would have been 59.15 and every score in the universe would be half a point lower.

The larger cliff is close. SPY sits 1.05% above its 200-day average, and that term is a step of +25 against −20. A further fall of 1.05% in the index flips it, taking 45 points off market health and **4.5 points off every score in the universe**. On this week's distribution that moves the count above the ranking floor from 102 to 62, because 40 rows sit between 60.00 and 64.50.

## Supply and demand, measured

The last two files described a defect in the supply-and-demand factor from single cases: Comfort Systems first on the list with its price down 19.33%, then Fortinet second with its price down 24.40%. The factor scores one day's volume against the 30-day average with no reference to which way the price went, so a collapse on heavy volume and a breakout on heavy volume are indistinguishable to it.

This week it is measured rather than illustrated. For each published Friday, every company scored on that date with a close on it and on the previous Friday gives a weekly return; the correlation below is cross-sectional between that return and the supply-and-demand sub-score, over the whole scored universe.

| Friday | n | Pearson | Spearman |
|---|---|---|---|
| 2 Oct | 762 | −0.065 | −0.065 |
| 9 Oct | 758 | +0.049 | −0.004 |
| 16 Oct | 755 | −0.137 | −0.084 |
| 23 Oct | 755 | −0.092 | −0.078 |
| 30 Oct | 759 | −0.119 | −0.067 |
| **6 Nov** | **762** | **−0.200** | **−0.184** |

Negative in five of the six, and most negative this week. For contrast, the new-highs factor run through the same calculation gives Spearman correlations of +0.252, +0.313, +0.558, +0.390, +0.220 and +0.417 on those same dates: that factor moves with the week's return, as a price-based criterion should.

The top ten shows the same thing without statistics. Expedia fell 9.33% on 4.2m shares against a 1.9m average and scores 68.64, the highest supply-and-demand reading of the ten. GE Vernova fell 9.76% on 2.20 times its average volume and scores 67.99, the second highest. Newmont rose 13.41% and scores 30.76.

Expedia's week is this week's arithmetic case, and it is cleaner than Fortinet's:

| | 30 Oct | 6 Nov | change | × weight | contribution |
|---|---|---|---|---|---|
| Supply and demand | 18.32 | 68.64 | +50.31 | 0.0882 | **+4.44** |
| Relative strength | 72.90 | 45.60 | −27.30 | 0.1275 | **−3.48** |
| New highs | 72.88 | 59.85 | −13.03 | 0.0980 | −1.28 |
| Market | 62.84 | 64.15 | +1.31 | 0.0980 | +0.13 |
| Institutional | 100.00 | 99.33 | −0.67 | 0.0784 | −0.05 |

Those five add to −0.25, which is the whole move. The price fell 9.33%; the two factors that read price direction took 4.76 points off, and the factor that reads volume alone handed 4.44 of them back. Expedia moved from eleventh to eighth in a week its share price lost almost a tenth.

Three consecutive files have now described this. The measurement above is what a specification change will be argued from, and it belongs in a version of the model rather than in a note.

## A company that had stopped trading reached eleventh

LiveRamp Holdings was acquired by Publicis for $38.50 a share in cash. Its last close in this database is $38.50 on 30 October, on 5,004,500 shares against a 30-day average near 1.2m, and every close in the second half of October sits between $38.20 and $38.24. A price welded to the offer, volume fading, one final session at four times the average, and then nothing.

With the price frozen, the model kept scoring it and kept promoting it:

| date | score | rank | age of the price it was scored on |
|---|---|---|---|
| 26 Oct | 65.61 | 47 | same day |
| 30 Oct | 73.77 | 17 | same day |
| 3 Nov | 73.64 | 11 | 2 business days |
| 4 Nov | 76.30 | 13 | 3 business days |
| 5 Nov | 74.19 | **11** | 4 business days |
| 6 Nov | — | inside the top 25 | 5 business days |

Forty-seventh to eleventh in seven sessions, and not because the company did anything. The index fell 2.70% over that stretch and this price could not move. In a falling market a frozen price is relative strength, and the volume factor read that last 5m-share session against a 1.2m average as accumulation. It stopped one place short of the publishable ten, twice.

A cash merger target is the pathological case for a relative-strength model: the price stops responding to the market by construction, so the worse the market goes the stronger the company looks. This is the model measuring what it measures, not a data error.

It was caught by the fidelity gate's top-25 price-freshness check, which fails on a single stale row in the top 25 and which is one of the twelve original checks rather than one of the three added on 19 October. The ticker is now marked as delisted and the company is inactive, which is why the universe is 808 active rather than 809 and the scored count 781 rather than 782.

Two weaknesses stay open and are recorded here rather than patched into a week that is already closed. The freshness guard only looks at the top 25, and the universe passed at 0.9808 with fifteen stale rows, so a dead ticker goes on scoring and climbing until it reaches 25th: it is caught at the last moment rather than at the source. And deactivating a company leaves no trace — the active flag changed and nothing recorded when or why. The seal log closed that gap for dates; the universe has no equivalent.

## Three in, three out

Newmont came in from 16th, Arista from 36th and Expedia from 11th. Eli Lilly goes to 12th, ASML to 13th and Lam Research to 24th. The three that left fell 4.48%, 9.01% and 16.17% on the week.

Arista's climb is the largest in the ten and almost all of it is one factor. Its score rose 6.22 points, of which relative strength contributed 5.25: its 12-month percentile went from 46.3 to 71.7, crossing back above the 70th, where the model stops subtracting 15 points, so the sub-score went from 31.30 to 71.70. Supply and demand added 0.72, new highs 0.16 and the market factor 0.13, and institutional sponsorship took 0.04 off. Those five are the whole move. The company reported nothing in between.

Newmont is the second Basic Materials name this record has carried in a top ten, after Aya Gold & Silver in the first file, and the first large one at a $125.6bn market value. It is also the clearest case of the sector weight overrides doing visible work: in Basic Materials the quarterly-earnings criterion carries 0.0297 against 0.07 elsewhere and balance-sheet strength carries 0.0792 against 0.03, so a miner's quarter counts for less and its balance sheet for more.

## Institutional readings that are not about the companies

TSMC scores 28.13 on institutional sponsorship, on 15.52% ownership. It is a foreign issuer trading in New York and the figure the feed reports is for the US listing rather than for the company's total shares. It is the lowest reading in the list and it has been noted in every file in which TSMC appears.

Manhattan Associates reads 114.69% and Expedia 108.22%, both above 100%, the artefact of share lending and double counting that has appeared in this record most weeks. Both figures are given and neither is ranked on.

## The ten

### 1 · MU — Micron · $690.00 · score 78.74

Memory and storage semiconductors, around 61,000 employees. First for the second week running, with the price down 22.01% and the score down 1.43. A 22% fall cost it 1.43 points and no places.

Relative strength is the 99.5th percentile on a 189.80% year — the percentile slipped a tenth from 99.6 while the twelve-month figure fell from 295.34%, because the window rolled off a stronger base. At the same time it closed 45.00% below its own 52-week high, scoring 25.00. Those two criteria have disagreed about this company in every file of the record, and the gap is now at its widest.

The August quarter still stands: quarterly EPS growth past the model's 500% clamp on a $2.86 base, revenue growth a 379.27% four-quarter median, return on invested capital 79.73%, return on equity 88.26%, free-cash-flow margin a 32.74% median, accruals −2.40% of assets, debt to equity 0.04 with net cash at −0.72× EBITDA. Supply and demand 41.20 on 44.8m shares against a 29.3m average. Institutional ownership 80.07%, down 0.93% on the quarter. Coverage 1.0.

### 2 · NEM — Newmont · $120.91 · score 77.06

Gold mining, around 17,500 employees, the only name here that rose double digits: the price gained 13.41% and the score 2.93.

It closed 10.44% below its 52-week high, scoring 82.60, and relative strength is the 87th percentile on a 47.57% year. Institutional ownership 83.01%, up 0.96% on the quarter, scoring 90.61, the third highest here. The September quarter brings quarterly EPS +41.32% on a $1.67 base and an annual series of 119.5% and 199.3%.

Free-cash-flow margin is a 38.65% median with accruals at −6.63% of assets, debt to equity 0.16 and net cash at −0.85× EBITDA. The weaker readings are the returns and the top line: return on invested capital 23.08%, return on equity 26.82% scoring 54.55, revenue growth a 15.19% median scoring 57.68, and gross profit at 27.29% of assets scoring 30.32.

Supply and demand is 30.76 on 7.9m shares against a 6.2m average: the largest price move in the list earns a below-average reading on the factor meant to confirm price moves, while the two highest readings in the list belong to names that fell about 10%. Coverage 1.0.

### 3 · GEV — GE Vernova · $774.11 · score 76.88

Power generation equipment, around 78,000 employees, and the only name in the ten the model types as growth rather than compounder. The price fell 9.76% and the score 0.09.

Quarterly EPS +192.77% on a $1.66 base and the annual series 217.8%, 453.6% and 84.1%, both at 100.00. Free-cash-flow margin a 44.39% median with accruals at −10.26% of assets, net cash at −7.62× EBITDA on debt to equity of 0.25, return on equity 103.54%, revenue growth a 26.81% median.

Against that, gross profit equals 11.10% of assets, scoring 12.33, the lowest quality reading in the list for the second consecutive week, and return on invested capital is 19.10%, scoring 61.38, the lowest of the ten on that criterion. It closed 35.23% below its 52-week high. Supply and demand 67.99 on 7.2m shares against a 3.3m average, discussed above. Coverage 1.0.

### 4 · ALL — The Allstate Corporation · $254.81 · score 76.03

Property and casualty insurance, around 53,000 employees. The price fell 1.95% — the smallest fall of the seven that fell — and the score rose 0.59.

It is scored on the June quarter: insurers report later and nothing newer has arrived. Quarterly EPS +61.07% on a $7.86 base scores 81.07, and the annual series is 123.9%, 500.0% and 77.0% with the middle figure at the clamp.

It closed 9.36% below its 52-week high, scoring 84.41. Institutional ownership 86.54%, up 0.83% on the quarter, scoring 91.88 — the highest of the ten once the two readings drawn from ownership figures above 100% are set aside. Supply and demand 24.34 on 2.2m shares against a 2.0m average, the lowest of the ten.

Return on invested capital 36.31% on trailing net income rather than EBIT, because that denominator is not interpretable for a balance-sheet business, and return on equity 46.11%, which carries 0.0784 of the weight here against 0.02 elsewhere for the same reason. Accruals +0.67% of assets, the only positive reading in the list. No gross profit line — an insurer has no cost of goods sold — so that factor has no input and coverage is 0.9706, the lowest in the ten.

### 5 · MANH — Manhattan Associates · $252.78 · score 75.88

Supply-chain software, around 3,980 employees, and at a $14.7bn market value the smallest company in the list for the second week running. The price rose 1.77% and the score fell 0.64.

It closed 4.06% below its 52-week high, scoring 93.24, the highest new-highs reading of the ten. Gross profit equals 89.96% of assets, scoring 99.96, against a list in which the next highest is 74.76 and the lowest 12.33. Return on invested capital 77.74%, return on equity 96.38%, net cash at −1.74× EBITDA.

Accruals are −29.29% of assets, again the most conservative reading this record has carried: operating cash flow running far ahead of reported profit, scaled by a balance sheet that is small relative to the business.

The earnings block is the weakest part. Quarterly EPS +8.25% on a $0.97 base scores 28.25, the lowest of the ten; the annual series of 2.2%, 24.5% and 39.5% scores 85.99; revenue growth of 9.31% scores 40.90. Its debt-safety reading falls back to the June quarter, because the September statement carries no debt line. Institutional reads 114.69%, discussed above. Coverage 1.0.

### 6 · ANET — Arista Networks · $170.80 · score 75.87

Data-centre and cloud networking, around 5,115 employees. In from 36th on a price up 1.15% and a score up 6.22, the largest rise in the ten and the subject of the section above.

Scored on the June quarter: quarterly EPS +35.21% on a $0.71 base scores 55.21, and the annual series 22.9%, 34.5% and 53.1% scores 100.00. Free-cash-flow margin is a 51.44% median, the highest of the ten, with accruals at −5.32% of assets. Revenue growth a 37.69% median, return on invested capital 28.68%, return on equity 31.48%. Debt to equity 0.01, the lowest leverage in the list.

Two things qualify it. Relative strength is the 71.7th percentile, the second lowest of the ten above only Expedia's 60.6, and it sits 1.7 points above the band where the penalty applies — the position that produced the whole of this week's rise is also the least settled in the list. And its net-debt-to-EBITDA figure of −0.39 is drawn from the 2022 annual statement, the most recent one in the data that carries the line; debt to equity is current. An absent field is not an absent liability, and four years is a long fallback. Coverage 1.0.

### 7 · FTNT — Fortinet · $118.84 · score 75.17

Network security software, around 15,540 employees. The price fell 12.67% and the score 3.30 against last Friday.

It closed 39.71% below its 52-week high, scoring 33.81, against 48.38 last week. Relative strength is the 86.9th percentile on a 47.55% year. Supply and demand 42.60 on 8.0m shares against a 5.1m average.

The September quarter gives quarterly EPS +38.10% on a $0.63 base, revenue growth a 25.64% median, return on invested capital 77.36%, return on equity 117.44%, free-cash-flow margin a 47.15% median, accruals −11.74% of assets. Its debt-safety reading of 100.00 still rests on the June quarter, with debt to equity 0.32 and net cash at −3.34× EBITDA, the same footnote this file carried last week. Coverage 1.0.

### 8 · EXPE — Expedia Group · $259.24 · score 74.99

Online travel, around 16,000 employees. In from 11th on a price down 9.33% and a score down 0.25, decomposed above.

Quarterly EPS +179.69% on a $2.61 base scores 100.00, and the annual series 9.9%, 70.7% and 145.5% also scores 100.00. Return on invested capital 32.24%. Institutional ownership 108.22%, up 2.82% on the quarter.

Relative strength is the 60.6th percentile, and the model subtracts 15 points for sitting below the 70th, giving 45.60 — the lowest relative-strength reading of the ten, on a company that entered the top ten this week.

Return on equity is excluded. The ratio is 199.12%, but average equity is $1,022.5m against $29,061m of assets, 3.52%, so both conditions of the thin-equity guard hold and the factor produces no number rather than a flattering one. Coverage 0.9804. Free-cash-flow margin a 16.50% median scoring 52.14, revenue growth 13.97% scoring 54.21. Debt to equity is 4.70, the highest in the list, though net cash at −0.95× EBITDA carries the factor to 99.32.

### 9 · TSM — TSMC · $375.44 · score 74.91

Semiconductor foundry, Taiwan, trading in dollars in New York and reporting in Taiwan dollars. The price fell 7.56% and the score 1.66.

Quarterly EPS +68.71% on a TWD 87.21 base, revenue growth a 50.95% median, return on invested capital 33.89%, return on equity 42.14%, a 31.26% median free-cash-flow margin with accruals at −5.97% of assets, net cash at −2.41× EBITDA. It closed 22.98% below its high and relative strength is the 76.1st percentile on a 30.83% year.

Gross profitability 35.99, on gross profit equal to 32.39% of assets against a margin on sales of 66.41% — the gap between those two figures is the size of the balance sheet, which is what the factor is built to see. Institutional sponsorship 28.13, discussed above. Coverage 1.0.

### 10 · STX — Seagate · $460.99 · score 74.73

Hard drives and storage, based in Singapore, around 30,000 employees. The price fell 28.48%, the largest fall in the list and the largest this record has carried in a top-ten name, and the score fell 1.93.

**It closed 59.68% below its 52-week high, which scores 0.54.** That is the lowest new-highs reading any name in any top ten of this record has carried; the previous low was Western Digital's 19.89 in the 2 October file. The 52-week high is $1,143.27 and the low is $227.27.

Relative strength is nevertheless the 93.2nd percentile on a 66.39% year, down from the 98.4th on 141.43% last week. The two criteria are measuring different things over different windows, and this row is the widest illustration of it in the record: 0.54 and 93.20 on the same company on the same day.

The September quarter gives quarterly EPS +199.22% on a $2.58 base, revenue growth a 61.01% median, return on invested capital 87.84%, return on equity 259.35% clamped to 100.00, a 30.72% median free-cash-flow margin with accruals at −4.22% of assets. The thin-equity guard still does not fire: equity closes at 33.44% of assets, so only one of its two conditions holds.

Debt safety 76.29 on debt to equity of 0.77 and net debt at +0.66× EBITDA — the only positive net-debt figure in the list and the lowest balance-sheet reading of the ten. Institutional ownership 84.44%, down 3.23% on the quarter, the largest decline here. Supply and demand 37.50 on 8.3m shares against a 5.8m average: a 28% fall on 1.44 times normal volume, scored slightly below the middle of the band.

## How this snapshot was produced

The run was produced on Saturday 7 November, because no run executed on Friday 6 November. It failed the gate twice before passing, and both failures are worth recording.

The first attempt was launched with Saturday's own date and the freeze policy aborted it: 7 November is not a trading day. Relaunched against 6 November, it fetched Friday's closes, wrote 772 prices and failed the gate on two checks.

The first was the market-reading check added on 19 October, which requires the reading used by the market factor to be dated the run date. No run had executed on Friday, so no reading for 6 November existed, and the scoring pass read the most recent row at or before that date — Thursday's — and carried it forward one day. The gate named it: the market factor for every one of the 782 rows came from 5 November. This is the first time that check has fired on a live run, and it fired on exactly the case it was written for. The reading was computed for 6 November with the backfill tool, giving SPY 735.29, VIX 25.64, Caution and a health score of 64.15, and the run was repeated.

The second was the top-25 price-freshness check, which failed on LiveRamp, set out above.

Running the same market-reading logic backwards over the stored series finds two dates with scores but no reading of their own. One of them, **2 October, is a published file**: its market factor of 90.48 is the 1 October row carried forward a day, the same defect, in a snapshot that went out before the check existed. The size of the error is unmeasured — health read 90.48 on 1 October and 93.00 on 6 October, so the carried value comes from a stable Bull stretch — and measuring it needs the backfill run for that date, which is the tool's original purpose and does not require the override added last week. The other date, 7 October, was never published.

The sequence that removed LiveRamp from the universe also forced a third run. Taking a company out while a date is open invalidates the stored relative-strength percentiles for that date, because the cross-section it was computed over has changed size: the run immediately after the removal failed the gate with 323 percentile mismatches, and the one after that passed with none. The percentiles for 6 November are computed over 781 companies where 5 November's are over 782.

The third run passed all fifteen checks with zero failures and zero warnings. Universe price freshness 98.08%, relative strength reproducing from stored prices on all 771 stored rows, 0.00% discrepancy on both reconciliation layers. The seal log for 6 November holds a single close with no reopening before it.

One note on provenance. The run that sealed this date recorded its code version as `e3f3a2a-dirty`: the one-line change that marked LiveRamp as delisted was made during the session and committed afterwards, in `c038c93`. The tree that produced these numbers is `e3f3a2a` plus that one line. The date was deliberately not re-scored to obtain a clean hash, because the seal protects the raw daily data and not the scores, so a re-run two days later could have moved a published ranking with no market event behind it. A dirty hash with the diff on the record is the more accurate statement of what happened.

## What is not here

No target prices, no ratings, no position sizing, and no view on whether any of these should be bought or held.

The screener ranks companies against criteria written down in full and reproducible from the CSV and the papers in this repository. It does not forecast prices, it has not been shown to anticipate returns, and the record that would let anyone judge that is seven files long.

Not investment advice. Independent researcher, not a regulated adviser. No positions in any company named.
