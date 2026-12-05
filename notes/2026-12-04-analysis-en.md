# Weekly notes — 4 December 2026

Eleventh file of the forward record. The ranking below is what the screener produced at Friday's US close, and the CSV that goes with it sits in `track-record/`. This file explains what the system measured. It is commentary, not the record, and no return is ever computed from it.

780 companies scored out of 807 active. **48 cleared the ranking floor of 60, up from 39**, and 10 rows carry a low-coverage flag. Average coverage across the universe is 0.9789. Market health read **14.87** and the regime is **Bear**, with SPY 3.42% below its 50-day average and 0.59% below its 200-day, VIX at 21.67.

SPY went from 728.32 to 728.08, down 0.03% on the week. 490 of the 765 companies with a price on both Fridays rose, 64.1% of them, with a mean move of +2.10% and a median of +1.44%. The highest score in the universe went from 71.99 to 76.31.

The flat week hides the market criterion moving 46 points on Monday and 47 on Friday, in opposite directions.

## What the model is, in one paragraph

Thirteen criteria, each scored 0 to 100. Seven are O'Neil's CAN SLIM criteria and carry 0.70 of the weight; six are fundamental quality measures and carry 0.30. Twelve of the thirteen score a magnitude against a band that is a fixed number, so the same accounts produce the same score in any week. The thirteenth is relative strength, a cross-sectional percentile of the universe by construction, because that is what O'Neil's criterion is; at 0.13 it is also the heaviest single weight. The Investment Score is the weighted mean of the criteria that have data, with missing ones excluded and the remaining weights renormalised. Nine sectors carry weight overrides, so the exact weight on a factor depends on the company's sector. Nothing is imputed: a factor with no input produces no number, and the coverage figure on every row says how much of the model stood behind that score.

## How to read the numbers

Everything called a score below is a sub-score on that 0 to 100 scale. It says where a company sits on one criterion, and nothing about what the company is worth.

Every figure quoted as a magnitude is the one the sub-score was computed from, and every week-on-week change is measured against the 27 November CSV in `track-record/`, not against the previous-score field the system stores.

## Market health went to 60 on Monday and back to 15 on Friday

| | 27 Nov | 30 Nov | 4 Dec |
|---|---|---|---|
| SPY | 728.32 | 732.92 | 728.08 |
| SPY vs its 200-day | −0.36% | +0.23% | −0.59% |
| 200-day term | −20 | **+25** | **−20** |
| SPY vs its 50-day, step | −10 | −10 | −10 |
| SPY vs its 50-day, linear | −5.72 | −4.70 | −5.13 |
| VIX | 23.81 | 21.96 | 21.67 |
| VIX term | 0 | 0 | 0 |
| **Health** | **14.29** | **60.30** | **14.87** |

The formula starts at 50. The 200-day term is +25 above the average and −20 below it, so crossing the line is worth 45 points on its own. SPY crossed it upwards on Monday by 0.23% and downwards on Friday by 0.59%, and health followed: 60.30 on Monday, between 61.74 and 61.92 from Tuesday to Thursday, and 14.87 on Friday. The arithmetic reproduces the stored value exactly on all three dates in the table.

Market health is identical for every row, and at a weight of 0.10 in Technology, between 0.096 and 0.099 in the sectors with overrides, a 45-point move shifts every score in the universe by 4.3 to 4.5 points. It moves the level of the ranking and not the order. On the Friday-to-Friday comparison it changed very little, 14.29 to 14.87, so nothing in the week-on-week changes below comes from it.

What it does show is how much of the market criterion is one sign. A move of under 1% in SPY across a single line accounts for 45 of the 46 points between Friday and Monday. The VIX term stayed off all week, below 25 on every date.

Seven Bear readings now in seventy-nine: forty-four Bull, twenty-eight Caution, seven Bear.

## Supply and demand is reading again

| | 27 Nov | 4 Dec |
|---|---|---|
| mean | 3.47 | 15.95 |
| median | 0.00 | 11.91 |
| standard deviation | 10.31 | 16.44 |
| rows at 80 or above | 5 | 17 |
| rows at exactly 0.00 | 496 | 42 |

Last week the criterion compared half a session of volume, after Thanksgiving, against an average of thirty full ones, and 63.8% of the universe read zero. This Friday was a full session and the rows at zero fell from 496 to 42.

That accounts for most of the recovery in the count above the floor, from 39 to 48, and in the highest score. It was the prediction written down last week: a good part of that deterioration was a half day of volume, and it came back with a full one.

## The ranking agreed with the week again, this time across the universe too

The ten below returned **+10.19% on average and +8.23% at the median**, against a universe median of +1.44%.

Across the whole universe the rank correlation between last Friday's score and the week's return is **+0.1315**, on 762 rows. Last week it was −0.1347.

The series of these correlations, on v1.1 and later: +0.0402, −0.0595, −0.0229, −0.0996, −0.1357, +0.2178, +0.0885, −0.1347, +0.1315. Mean **+0.0028**, standard deviation 0.1248, t = 0.07 on nine observations. The mean changed sign again, from −0.0132 to +0.0028. A single observation moved it by more than the effect anyone would be trying to detect.

## Four names in

Qualys in from 11th, Newmont from 23rd, DocuSign from outside the ranking and Paycom from 13th. Palantir, VeriSign, Visa and Apple out, to 15th, 17th, 14th and 34th.

Newmont's move is the relative-strength penalty working in reverse. Its percentile went from 61.5 to 71.4. Below the 70th percentile the criterion subtracts 15 points, so the sub-score went from 46.50 to 71.40: 24.9 points of relative strength from 9.9 points of percentile. The same line cuts the other way for Apple, whose percentile fell to 67.2 and whose sub-score went from 75.20 to 52.20. Apple still has no quarterly earnings figure, for the fourth week, and coverage reads 0.93.

DocuSign was not in the ranking last week, on a score of 57.78. It closed at 88.28 on Friday, up 15.07% on the day on 10.1 million shares against a 30-day average of 2.7 million, and supply and demand reads 100.00. Its score went to 68.10. The latest quarter the model has for it ends 31 July, so nothing in the fundamentals has changed. Its relative strength sits at the 68.3rd percentile, just under the line, and the sub-score reads 53.30 after the penalty.

Qualys arrives 1.6% below its 52-week high, the closest of the ten, with new highs at 100.00. Paycom arrives with the highest leverage in the list.

Palantir leaves on relative strength of 23.80. VeriSign and Visa leave with almost the same scores they had, 65.47 and 66.31, overtaken rather than falling.

Eight of the ten are Technology and two Basic Materials. Five are labelled Strong and five Moderate; no row is Elite. All ten have full coverage.

## The ten

### 1 · FTNT — Fortinet · $178.25 · score 76.31 · Strong
Up 27.80%, the second largest weekly gain any top-ten row has carried in this record, behind Aya's 28.92% last week. Most of it came on Thursday and Friday, +11.3% and +8.3%. New highs went from 51.26 to 84.04 at 9.6% below its high, and supply and demand from 0.00 to 41.91. Relative strength 97.80, annual earnings 100.00, quarterly earnings 58.10 on EPS of +38.1%. ROIC 95.24%. First at the top since 16 October.

### 2 · ANET — Arista Networks · $196.05 · score 75.40 · Strong
First in the three previous files. Quarterly and annual earnings both 100.00, relative strength 89.10, new highs 83.63 at 9.8% below its high. Supply and demand 8.35, on volume 29% below its 30-day average. Up 12.20%.

### 3 · MU — Micron · $727.08 · score 70.69 · Strong
Relative strength 99.60 on a twelve-month return of +221.1%. New highs 29.92 at 42.0% below its 52-week high. Quarterly EPS growth is stored at +1,066%; the scorer caps growth at +500% before scoring it, and the criterion reads 100.00 either way. Up 12.39%.

### 4 · STX — Seagate · $543.12 · score 70.58 · Strong
Quarterly and annual earnings both 100.00 and relative strength 97.00, against new highs of 12.51 at **52.5% below its 52-week high**, the furthest of the ten. A gap of 84.49 between the two price criteria. Up 6.57%.

### 5 · AYA (TSX) — Aya Gold & Silver · C$32.97 · score 70.23 · Strong
Basic Materials, where the sector weights put 0.03 on quarterly earnings instead of 0.07 and 0.08 on balance sheet strength instead of 0.03. Relative strength 94.80. Institutional sponsorship 41.39 on 52.3% ownership, the lowest of the ten. Up 2.30%, a week after the 28.92%.

### 6 · QLYS — Qualys · $243.81 · score 69.62 · Moderate
New highs 100.00 at 1.6% below its high, the closest of the ten. Quarterly earnings 37.14 on EPS of +17.1%. Institutional ownership reads **108.0%**, which is not a possible number; it is the provider's figure and it is scored as it stands, 82.26. Up 18.17%.

### 7 · MANH — Manhattan Associates · $257.15 · score 69.57 · Moderate
New highs 95.78 at 2.5% below its high, the second closest of the ten. Quarterly earnings 28.25. Supply and demand 2.21. Institutional ownership reads 113.6%, the same provider artifact as last week. Up 1.50%, the smallest gain of the ten.

### 8 · NEM — Newmont · $114.43 · score 68.15 · Moderate
Relative strength 71.40, up from 46.50 as its percentile crossed 70. Annual earnings 100.00, new highs 74.96 at 15.0% below its high. Up 7.07%. Discussed above.

### 9 · DOCU — DocuSign · $88.28 · score 68.10 · Moderate
Supply and demand 100.00 on 3.7 times its 30-day volume. Relative strength 53.30, the 68.3rd percentile less the penalty. Latest quarter in the data ends 31 July. Up 9.38% on the week. Discussed above.

### 10 · PAYC — Paycom · $256.66 · score 66.90 · Moderate
Quarterly earnings 72.79 on EPS of +52.8%, relative strength 90.00. Net debt 2.55 times EBITDA, the highest leverage of the ten, and balance sheet strength 49.23. Up 4.52%.

## How this snapshot was produced

Universe price freshness 98.08%, above the 0.97 threshold, with 15 rows priced before the run date. The fidelity gate passed with no failures and no warnings.

The market reading for 4 December exists and is dated to the run date, and the market-health score on every row reproduces from it exactly.

## What is not here

The moving-average terms in the market reading are computed at run time from an external source and the inputs are not stored, so they cannot be re-derived from this database. The stored series holds 79 daily rows beginning 23 June 2026, fewer than the 200 a 200-day average requires. The health arithmetic above checks the terms against each other and against the stored score; it does not verify the averages themselves.

Collection gaps exist in the price history: ten weekdays with no prices in July 2026, from 13 to 24 July, and two with partial collection; in August, nine weekdays with almost none and three partial.

No return in this file is a claim about what the model earns. The information coefficient above is the only forward measurement this record makes, and on nine observations it is indistinguishable from zero.
