# Weekly notes — 13 November 2026

Eighth file of the forward record. The ranking below is what the screener produced at Friday's US close, and the CSV that goes with it sits in `track-record/`. This file explains what the system measured. It is commentary, not the record, and no return is ever computed from it.

780 companies scored out of 807 active. 99 cleared the ranking floor of 60, down from 102, and 12 rows carry a low-coverage flag. Average coverage across the universe is 0.9788. Market health read 63.10 and the regime is classified Caution, with SPY 1.27% below its 50-day average and 3.44% above its 200-day, VIX at 19.30.

The index recovered almost everything it lost the week before: SPY from 735.29 to 754.37, up 2.60%, and VIX from 25.64 back to 19.30. **Nine of the ten below rose with it, four of them by more than 12%, and six of the ten scores fell anyway.** Four names changed. The sections that follow are mostly about why a week like that moves the scores the way it does, because the answer is not about the companies.

## What the model is, in one paragraph

Thirteen criteria, each scored 0 to 100. Seven are O'Neil's CAN SLIM criteria and carry 0.70 of the weight; six are fundamental quality measures and carry 0.30. Twelve of the thirteen score a magnitude against a band that is a fixed number, so the same accounts produce the same score in any week. The thirteenth is relative strength, a cross-sectional percentile of the universe by construction, because that is what O'Neil's criterion is; at 0.13 it is also the heaviest single weight. The Investment Score is the weighted mean of the criteria that have data, with missing ones excluded and the remaining weights renormalised. Nine sectors carry weight overrides, so the exact weight on a factor depends on the company's sector. Nothing is imputed: a factor with no input produces no number, and the coverage figure on every row says how much of the model stood behind that score.

## How to read the numbers

Everything called a score below is a sub-score on that 0 to 100 scale. It says where a company sits on one criterion, and nothing about what the company is worth.

Every figure quoted as a magnitude is the one the sub-score was computed from.

Every comparison is checked against all ten rows, and every week-on-week change is measured against the 6 November CSV in `track-record/`, not against the previous-score field the system stores. That field compares with the last scoring run, and this week the difference is extreme: Arista's stored field shows its score down 1.43, because a run happened on the Thursday. Against last Friday it is up 5.71.

## The market rose and the market factor fell

Market health went from 64.15 to 63.10. The decomposition is exact:

| | 6 Nov | 13 Nov | contribution |
|---|---|---|---|
| SPY above its 200-day | +1.05% | +3.44% | 0.00 — both above, both score +25 |
| SPY above its 50-day, step | −3.90% | −1.27% | 0.00 — both below, both score −10 |
| SPY above its 50-day, linear | −3.90% | −1.27% | **+3.95** |
| VIX | 25.64 | 19.30 | **−5.00** |

Those add to −1.06, which is the whole move. The trend terms improved by 3.95 as the index recovered. The volatility term, which is contrarian above 25, switched off as VIX fell back below the threshold, and removing it cost more than the recovery gained.

Last week's file set out the same arithmetic running the other way: the market fell hard, the trend terms lost 3.69 and the VIX term added 5.00, and health rose. **Two consecutive weeks in which market health moved opposite to the market, both times because of the same step.** One week is an anomaly. Two in opposite directions is a demonstration that a 0.01 move in VIX across 25.00 is the dominant term in that factor, and that the factor is not monotonic in the thing it is supposed to summarise.

The effect on the ranking stays small — the factor is identical for all 780 rows and carries 0.10 of the weight, so −1.06 of health is −0.106 on every score — but a reader told only that health fell would reasonably conclude the market got worse, and it did not.

## Supply and demand: the lowest readings the record has carried

The last three files described a defect in this factor: it scores one day's volume against the 30-day average with no reference to which way the price went. This week it produced its most extreme output yet, in the opposite direction from last week's.

**The highest supply-and-demand reading among the ten is 24.53.** That is the lowest maximum in the eight files of this record; the previous lowest was 40.26 on 9 October, and last week's was 68.64. The ten read, in order: Arista 24.53, Aya 20.78, Micron 17.71, Lam Research 16.83, GE Vernova 13.17, ASML 12.45, TSMC 11.32, Cboe 10.61, Seagate 9.92, **Manhattan Associates 0.00** — the first zero any top-ten row has carried.

Manhattan traded 324,900 shares against an 810,187 average, two fifths of normal, in a week its price rose 1.73%. GE Vernova's reading fell 54.8 points while its price rose 3.75%.

Expedia is the clearest single case, because it is the same company two weeks running. On 6 November its price had fallen 9.33% and the factor scored it **68.64**, the highest of that week's ten. On 13 November its price moved −0.49% and the factor scores it **3.25**. A 65-point swing on a flat price, driven entirely by volume returning to normal after the panic.

Set against the week's other price criterion, the pattern is complete. New highs rose for nine of the ten, as a price-based criterion should when prices rise; supply and demand fell for eight of them. The two factors that read price moved in opposite directions for nearly the whole list.

The arithmetic is now in three consecutive files. The question is a specification question and it is answered in a version of the model, not in a note.

## The two price criteria disagree, and the aggregation is why

Seagate is third with relative strength at the 96.8th percentile on a 102% year, and a new-highs reading of 10.35, because it closed 53.79% below its 52-week high. The same company, the same day, two criteria about price: 96.80 and 10.35.

The band behind the second is a straight line. Reading it off the ten rows, the new-highs score is 100 minus the distance below the high divided by 0.6, floored at zero: 100 at the high, **75 at 15% below**, 50 at 30% below, zero at 60% below. That 15% is close to the distance O'Neil treats as the outer edge of a buy point.

In CAN SLIM the criteria are conjunctive. A stock 54% below its high is not bought whatever its relative strength, because failing one criterion is disqualifying rather than expensive. This model takes a weighted mean instead, so a 96.80 on one criterion pays for a 10.35 on another. Both factors are calculated correctly; what changes the method is adding them.

Measured against the published record: **41 of the 80 rows this record has published, 51.2%, closed more than 15% below their 52-week high**, and the proportion has risen through the eight files — four, three, three, five, five, seven, seven, seven. Seagate has carried the widest gap between the two criteria in six of the eight weeks: 51 points in October, 93 on 6 November, 86 now.

Whether that costs anything is a separate question from whether it departs from the method, and the honest answer on this sample is that it mostly buys volatility rather than losing return. Among companies with relative strength at or above the 80th percentile, those within 15% of their high returned −1.00% a week against −3.08% for those further away, which looks decisive until the weeks are split by direction: in weeks the index rose, the further-away group gained 6.16% against 2.01%, and in weeks it fell, it lost 7.04% against 2.65%. Nearly symmetric, on 1.46 times the dispersion. Distance from the high, conditional on strong relative strength, is a beta characteristic in this sample and not a return one.

Seven weekly observations with overlapping cross-sections settle nothing statistically, and the figures above are set down as a measurement rather than a finding. What does not depend on the sample is the structural point: the aggregation lets one criterion buy another, and it does so in half the published rows.

## A second company scored for six weeks on a price that no longer existed

Qorvo completed its merger with Skyworks and left the Nasdaq. Its last close in this database is $114.17 on 2 October, on 8,341,400 shares against a 30-day average between 1.1m and 4.5m.

Unlike LiveRamp a fortnight ago, Qorvo's price was not frozen before it disappeared — the last closes move, because the consideration was cash plus stock and the price tracked the acquirer. So this is the simpler case and the less defensible one: a price that stopped existing and went on being used.

For six weeks the model scored it on the 2 October close, with the row flagged stale throughout and the price ageing from 22 business days to 29, sitting between 21st and 37th in the ranking. On 13 November it entered the top 25 and the gate's price-freshness check stopped it.

That check is the last line, not the first. The universe passed at 98.21% freshness carrying this row inside it. The rule that would have caught it on 5 October rather than 13 November is the one recorded a fortnight ago and still outstanding: a company whose most recent close predates the run date is not scored at all. The second gap is also unchanged — the active flag went to zero and nothing recorded when or why.

## Four in, four out

Aya Gold & Silver comes in from 11th, ASML from 13th, Lam Research from 24th and Cboe from 20th. Newmont goes to 17th, Allstate to 57th, Fortinet to 11th, and Expedia leaves the ranking altogether, its score falling from 74.99 to 58.88, below the floor of 60, on a price that moved −0.49%. Its relative strength sub-score fell from 45.60 to 15.90 and its supply-and-demand reading from 68.64 to 3.25.

Two of the four that left rose on the week — Fortinet 7.05% and Allstate 5.04% — and one of the four that came in fell.

## The ten

### 1 · ANET — Arista Networks · $197.29 · score 81.58

Data-centre and cloud networking, around 5,115 employees. First, in from sixth, on a price up 15.51% and a score up 5.71.

It reported. Quarterly EPS growth of 82.35% on a $0.68 base takes that criterion from 55.21 to 100.00, and the September quarter replaces the June one that qualified this row last week. Revenue growth is a 58.45% four-quarter median, free-cash-flow margin a 41.97% median with accruals at −1.93% of assets, return on invested capital 29.97%, return on equity 33.52%.

It closed 9.25% below its 52-week high, scoring 84.58, and relative strength is the 86.6th percentile on a 51.41% year. Supply and demand 24.53 on 8.6m shares against a 7.7m average — the highest reading of the ten, and still below a quarter of the scale.

Its net-debt-to-EBITDA figure of −0.39 is still drawn from the 2022 annual statement, the most recent one in the data carrying that line. Debt to equity, 0.01, is current. Coverage 1.0.

### 2 · MU — Micron · $778.31 · score 77.93

Memory and storage semiconductors, around 61,000 employees. The price rose 12.80% and the score fell 0.81.

Relative strength is the 99.7th percentile on a 228.79% year, the strongest of the ten and the strongest in the list every week of this record. It closed 37.96% below its own 52-week high, scoring 36.73. The two criteria have disagreed about this company in every file.

Quarterly EPS growth is past the model's 500% clamp on a $2.86 base, revenue growth a 379.27% median, return on invested capital 79.73%, return on equity 88.26%, free-cash-flow margin a 32.74% median, debt to equity 0.04 with net cash at −0.72× EBITDA.

Supply and demand 17.71, on 27.8m shares against a 29.5m average: volume came in below normal in a week the price rose almost 13%. Coverage 1.0.

### 3 · STX — Seagate · $528.29 · score 75.18

Hard drives and storage, based in Singapore, around 30,000 employees. The price rose 14.60% and the score 0.45.

It closed 53.79% below its 52-week high, scoring 10.35, the lowest new-highs reading of the ten, against relative strength at the 96.8th percentile on a 102.23% year. The section above is about this row.

The September quarter gives quarterly EPS +199.21% on a $2.58 base, revenue growth a 61.01% median, return on invested capital 87.84%, return on equity 259.35% clamped to 100.00, a 30.72% median free-cash-flow margin with accruals at −4.22% of assets. The thin-equity guard still does not fire: equity closes at 33.44% of assets, so only one of its two conditions holds.

Institutional ownership 85.15%, up 1.59% on the quarter. Debt safety 76.29 on debt to equity of 0.77 and net debt at +0.66× EBITDA, the only positive net-debt figure in the list. Supply and demand 9.92. Coverage 1.0.

### 4 · AYA.TO — Aya Gold & Silver · C$32.58 · score 72.99

Silver mining in Morocco, around 810 employees, listed in Toronto. It trades in Canadian dollars and reports in US dollars, and it is the only row in the list not priced in dollars. In from 11th, and the only one of the ten that fell this week, down 8.94%.

Relative strength is the 97.3rd percentile on a 111.28% year. Quarterly EPS +299.79% on a $0.06 base and an annual series of 294.1% and 400.0%, both at or near the ceiling, on the June quarter. Revenue growth a 150.66% median. Institutional ownership 56.73%, up 5.20% on the quarter, the largest increase of the ten.

The sector overrides are visible here: in Basic Materials the quarterly-earnings criterion carries 0.0297 against 0.07 elsewhere, and balance-sheet strength 0.0792 against 0.03, so a miner's quarter counts for less and its balance sheet for more. Return on invested capital 21.58%, return on equity 25.80%, free-cash-flow margin a 20.51% median. It closed 24.44% below its high. Coverage 1.0.

### 5 · MANH — Manhattan Associates · $257.15 · score 72.96

Supply-chain software, around 3,980 employees, and at $14.9bn the smallest company in the list for the third week running. The price rose 1.73% and the score fell 2.92.

It closed 2.40% below its 52-week high, scoring 96.00, the second nearest of the ten. Gross profit equals 86.15% of assets, scoring 95.73. Return on invested capital 69.79%, return on equity 83.51%, net cash at −1.79× EBITDA. Accruals −23.63% of assets.

Supply and demand 0.00, discussed above. Quarterly EPS +8.25% on a $0.97 base scores 28.25, the lowest of the ten, and revenue growth of 11.02% scores 45.77. Institutional reads 113.75%, above 100% again, the share-lending artefact this record has carried most weeks; it is given and not ranked on. Coverage 1.0.

### 6 · ASML — ASML Holding · $1,495.16 · score 72.48

Semiconductor lithography, Netherlands, trading in dollars in New York and reporting in euros. In from 13th on a price up 4.94%.

The highest free-cash-flow margin of the ten, a 55.72% median, with accruals at −15.68% of assets. Quarterly EPS +135.88% on a EUR 5.49 base, revenue growth a 55.16% median, return on invested capital 55.24%, return on equity 65.64%, net cash at −1.12× EBITDA on debt to equity of 0.09.

The annual EPS series is 28.5%, −6.6% and 28.2%, scoring 83.78: the negative year in the middle is what keeps that criterion off the ceiling. It closed 25.05% below its high. Institutional sponsorship 34.47 on 20.36% ownership — the figure is for the US listing rather than the company, the same note this record carries for TSMC. Coverage 1.0.

### 7 · TSM — TSMC · $398.73 · score 72.43

Semiconductor foundry, Taiwan, trading in dollars in New York and reporting in Taiwan dollars. The price rose 6.20% and the score fell 0.45.

Quarterly EPS +68.71% on a TWD 87.21 base, revenue growth a 50.95% median, return on invested capital 33.89%, return on equity 42.14%, a 31.26% median free-cash-flow margin, net cash at −2.41× EBITDA. It closed 18.20% below its high and relative strength is the 80.5th percentile on a 42.41% year, the lowest relative-strength reading of the ten.

Institutional sponsorship 27.86 on 15.45% ownership, the lowest reading in the list, for the reason given under ASML. Gross profitability 35.99, on gross profit equal to 32.39% of assets against a margin on sales of 66.41%. Coverage 1.0.

### 8 · GEV — GE Vernova · $803.13 · score 72.23

Power generation equipment, around 78,000 employees, and the only name the model types as growth rather than compounder. The price rose 3.75% and the score fell 4.65, the largest score fall of the ten.

Quarterly EPS +192.77% on a $1.66 base and the annual series 217.2%, 453.6% and 84.1%, both at 100.00. Free-cash-flow margin a 44.39% median with accruals at −10.26% of assets, net cash at −7.62× EBITDA, return on equity 103.54%, revenue growth a 26.81% median.

Gross profit equals 11.10% of assets, scoring 12.33, the lowest quality reading in the list for the third consecutive week, and return on invested capital 19.10% scores 61.38. Supply and demand 13.17, down 54.8 points on the week. It closed 32.81% below its high. Coverage 1.0.

### 9 · LRCX — Lam Research · $225.92 · score 72.19

Semiconductor equipment, around 24,300 employees. In from 24th on a price up 12.71% and a score up 2.97.

Quarterly EPS +77.42% on a $1.24 base scores 97.42, revenue growth a 54.38% median, return on invested capital 51.96%, return on equity 70.12%, net cash at −1.09× EBITDA. Institutional ownership 88.88%, up 1.69% on the quarter, which scores 95.09, the highest institutional sub-score of the ten; Cboe holds more stock, 90.73%, but on a quarter that went the other way.

It closed 48.42% below its 52-week high, scoring 19.29, the second lowest here, while relative strength is the 84.3rd percentile. Accruals are +3.31% of assets, the only positive reading in the list, and the free-cash-flow margin is a 20.84% median scoring 59.54, the lowest of the ten. Coverage 1.0.

### 10 · CBOE — Cboe Global Markets · $375.42 · score 72.10

Derivatives and securities exchanges, around 1,661 employees, and the only name here the model types as cyclical. In from 20th on a price up 6.27%.

It closed 0.77% below its 52-week high, which scores 100.00 — the only row in the list within one per cent of its high, and the first reading at the ceiling on that criterion since 23 October. Free-cash-flow margin a 42.97% median with accruals at −10.20% of assets, net cash at −2.26× EBITDA.

Against that, return on invested capital 19.72% scores 58.89, the lowest of the ten, and gross profit equals 20.50% of assets, scoring 22.77. Quarterly EPS +42.66% on a $2.86 base, and the annual series 44.5%, 1.1% and 225.5%. In Financial Services the return-on-equity criterion carries 0.0784 against 0.02 elsewhere, which is why a 27.39% return on equity scoring 55.97 matters more here than the same reading would in a technology name. Coverage 1.0.

## How this snapshot was produced

No run executed on Friday 13 November. This snapshot was produced on Sunday 15 November and failed the gate twice before passing.

An attempt on Saturday was aborted by the freeze policy: 14 November is not a trading day. Relaunched on the Sunday against 13 November, the run fetched Friday's closes, wrote 772 prices and failed two checks — the market-reading check, because no reading for 13 November existed and the scoring pass carried Thursday's forward a day, and the top-25 price-freshness check, on Qorvo. The reading was computed for 13 November with the backfill tool, the ticker was marked as delisted, and the third run passed all fifteen checks with zero failures and zero warnings. Universe price freshness 98.21%, relative strength reproducing from stored prices on every stored row, 0.00% discrepancy on both reconciliation layers. The seal log for 13 November holds a single close with no reopening before it.

This is the second consecutive week in which the market-reading check has fired for the same reason. When the run happens after the Friday it is dated, the scoring pass reads the stored row for that date rather than fetching, so a date with no run of its own has no reading, and the check catches it. The repair is the backfill; the avoidance is running on the Friday itself.

On provenance: the run that sealed this date recorded `c038c93-dirty`, because the one-line change marking Qorvo as delisted was made between the failing run and the sealing one. It was committed afterwards as `0f1d22e`, and the tree that produced these numbers is `c038c93` plus that line. The date was not re-scored to obtain a clean hash, for the reason given in the 6 November file: the seal protects the raw daily data and not the scores. Having now happened twice, the working rule is to commit the change before re-running rather than after.

This file and the CSV went up on 20 November, five days after the thread describing them. The record's rule is that a file is dated by the close it describes and not by the day it goes up, but a published summary pointing at a repository that does not yet hold the file is a gap in practice, and the order is being corrected rather than the rule.

## What is not here

No target prices, no ratings, no position sizing, and no view on whether any of these should be bought or held.

The correlations quoted above measure whether individual factors behave as their definitions say. They are not a measurement of whether the ranking anticipates returns. That measurement belongs to the CSVs in `track-record/` and to a separate study, and publishing it inside a weekly note would collapse the separation this repository is built on.

The screener ranks companies against criteria written down in full and reproducible from the CSV and the papers in this repository. It does not forecast prices, it has not been shown to anticipate returns, and the record that would let anyone judge that is eight files long.

Not investment advice. Independent researcher, not a regulated adviser. No positions in any company named.
