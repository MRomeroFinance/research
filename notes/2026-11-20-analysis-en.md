# Weekly notes — 20 November 2026

Ninth file of the forward record. The ranking below is what the screener produced at Friday's US close, and the CSV that goes with it sits in `track-record/`. This file explains what the system measured. It is commentary, not the record, and no return is ever computed from it.

780 companies scored out of 807 active. **51 cleared the ranking floor of 60, down from 99**, and 11 rows carry a low-coverage flag. Average coverage across the universe is 0.9787. Market health read **16.14** and the regime is classified **Bear**, with SPY 9.24% below its 50-day average and 5.54% below its 200-day, VIX at 35.89.

SPY fell from 754.37 to 689.81, down 8.56% on the week. VIX went from 19.30 to 35.89. **709 of the 766 companies with a price on both Fridays fell, 92.6% of them, and all ten below fell**, five by more than 15%. The ranking lost almost half its rows. This is the first Bear reading in the sixty-nine market readings this system has stored: forty-four Bull, twenty-four Caution, one Bear.

Six of the ten below are labelled Moderate rather than Strong. In the eight previous files every top-ten row was Strong or Elite.

## What the model is, in one paragraph

Thirteen criteria, each scored 0 to 100. Seven are O'Neil's CAN SLIM criteria and carry 0.70 of the weight; six are fundamental quality measures and carry 0.30. Twelve of the thirteen score a magnitude against a band that is a fixed number, so the same accounts produce the same score in any week. The thirteenth is relative strength, a cross-sectional percentile of the universe by construction, because that is what O'Neil's criterion is; at 0.13 it is also the heaviest single weight. The Investment Score is the weighted mean of the criteria that have data, with missing ones excluded and the remaining weights renormalised. Nine sectors carry weight overrides, so the exact weight on a factor depends on the company's sector. Nothing is imputed: a factor with no input produces no number, and the coverage figure on every row says how much of the model stood behind that score.

## How to read the numbers

Everything called a score below is a sub-score on that 0 to 100 scale. It says where a company sits on one criterion, and nothing about what the company is worth.

Every figure quoted as a magnitude is the one the sub-score was computed from, and every week-on-week change is measured against the 13 November CSV in `track-record/` rather than against the previous-score field the system stores.

A screen that ranks on momentum and quality will produce a list that falls when the market falls. The list below is what the system produced, published unchanged, and the week it describes is the one in which that matters.

## The cliff, published before it was crossed

Market health went from 63.10 to **16.14**, a fall of 46.95 points. The decomposition is exact:

| | 13 Nov | 20 Nov | contribution |
|---|---|---|---|
| SPY vs its 200-day | +3.44% | −5.54% | **−45.00** — the term flips from +25 to −20 |
| SPY vs its 50-day, step | −1.27% | −9.24% | 0.00 — below on both dates |
| SPY vs its 50-day, linear | −1.27% | −9.24% | **−11.96** |
| VIX | 19.30 | 35.89 | **+10.00** |

Those add to −46.96, which is the whole move. Because the factor is identical for every row and carries 0.10 of the weight, it took **4.70 points off all 780 scores** before anything about any company was considered.

The 6 November file in this folder set the number out in advance. It said that SPY sat 1.05% above its 200-day average, that the term was a step of +25 against −20, that a further 1.05% fall would take 45 points off market health and 4.5 points off every score in the universe, and that the count above the ranking floor would fall from 102 to 62. The index fell 8.56% rather than 1.05%, the term flipped, health fell 46.95, every score lost 4.70, and the count fell to 51.

That is not a forecast of the market and nothing here claims it was. It is a statement about what the model would do if a threshold were crossed, published and timestamped two weeks before it was crossed, and the mechanism behaved as described. A model whose discontinuities are documented in advance can be checked when they fire; one whose are not can only be explained afterwards.

## The volatility term paid its maximum in the worst week of the record

VIX closed at 35.89. The band treats anything above 35 as extreme fear and therefore contrarian bullish, so the term contributed **+10.00**, its highest setting, for the first time in the stored series. Without it, market health would have read 6.14.

This is the third consecutive file in which this term has moved against the market. On 6 November the market fell hard and the term added 5.00, lifting health. On 13 November the market recovered and the term switched off, lowering health. This week the market fell 8.56% and the term paid 10.00.

Three weeks is enough to state the structure rather than the anecdote. The term is a contrarian overlay added to a trend score, it fires hardest exactly when the trend terms are worst, and it is a step function, so the factor is not monotonic in the thing it claims to summarise. The earlier files recorded that the put/call term of the same formula has been null in every one of the sixty-nine stored rows and has never once fired. The factor declares four inputs, uses three, and the third works against the other two.

## Supply and demand, at the ceiling for a 23% fall

Aya Gold & Silver fell 23.27% on the week, on 3,974,500 shares against an average of 897,470 — **4.43 times normal volume** — and the supply-and-demand criterion scores it **100.00 out of 100**.

That is the cleanest statement of the defect the last three files have described. The criterion exists to detect accumulation: heavy volume confirming an advance. It reads one day's volume against the thirty-day average and never asks which way the price went, so the heaviest selling of the year scores identically to the heaviest buying.

Ross Stores scores 84.62 on 2.62 times its average volume, having fallen 7.86%. The cross-sectional correlation between the week's return and this sub-score is **−0.2236**, the most negative of the nine files; the series now reads −0.065, −0.004, −0.084, −0.078, −0.067, −0.184, +0.031, −0.224.

The contrast with the other price criterion is at its widest this week. Run through the same calculation, new highs scores **+0.7209**, its highest reading. Two criteria that both read price, in the same week, one at +0.72 and the other at −0.22.

## Eight of the ten are more than 15% below their high

The 13 November file set out the band behind the new-highs criterion: 100 minus the distance below the 52-week high divided by 0.6, floored at zero, so 75 corresponds to 15% below the high, which is close to the outer edge of an O'Neil buy point.

This week eight of the ten sit below that line, the most of any file, and **Seagate reads 0.00**, 60.03% below its high — the first time the criterion has bottomed out in a published top ten. Lam Research reads 3.07 at 58.16% below, Micron 12.31 at 52.61% below.

Across the record the count is now **49 of 90 rows, 54.4%**. Those rows reach the top ten because the model takes a weighted mean of criteria that CAN SLIM applies as filters, so a strong relative-strength reading pays for a disqualifying new-highs one. Seagate is fourth this week with 96.60 on one and 0.00 on the other.

The 13 November file measured what that costs: within strong relative strength, the further-away group gains more in up weeks and loses more in down weeks, on 1.46 times the dispersion. This was a down week, and the ten fell an average of 12.89%.

## Apple arrives with a criterion missing

Apple is seventh, the first time it has appeared in a top ten of this record, on a price down 3.85% in a week the index fell 8.56%. It is in the list because it fell less, not because it rose.

It arrives with **no quarterly earnings figure at all**. The criterion has no input, is excluded from the composite, and the remaining weights are renormalised, which is why its coverage reads 0.93 — the lowest any top-ten row has carried since NVIDIA's 0.88 in the first file, and the only other instance below 0.95 in nine files. The heaviest of the two CAN SLIM earnings criteria is simply absent from the score that put it seventh, and the row says so rather than imputing a number.

Its other readings: 5.06% below its 52-week high scoring 91.56, relative strength the 74th percentile on a 28.90% year, return on invested capital 71.97%, return on equity 142.26%, net debt at 1.12× EBITDA. Annual EPS growth of 20.3%, 22.6% and −0.8% scores 68.45.

## The ten

### 1 · ANET — Arista Networks · $167.62 · score 76.22

Data-centre and cloud networking. First for the second week, on a price down 15.04% and a score down 5.36.

Quarterly EPS +82.35% on a $0.68 base and the annual series 22.9%, 34.5% and 53.1%, both at 100.00. Revenue growth a 58.45% median, free-cash-flow margin a 41.97% median, return on invested capital 29.97%. It closed 22.90% below its 52-week high, scoring 61.83, against 84.58 last week. Relative strength the 84.7th percentile on a 40.16% year. Supply and demand 46.60 on 1.66 times average volume. Its net-debt figure is still the 2022 annual statement. Coverage 1.0.

### 2 · MU — Micron · $594.51 · score 74.31

Memory and storage semiconductors. The price fell 23.62% and the score 3.62.

Relative strength the 99.7th percentile on a 195.52% year, the strongest of the ten in every file of this record. It closed 52.61% below its own 52-week high, scoring 12.31, against 36.73 last week. The two criteria have disagreed about this company in all nine files and the gap is now 87.39 points.

Quarterly EPS past the 500% clamp on a $2.86 base, revenue growth a 379.27% median, return on invested capital 79.73%, return on equity 88.26%, net cash at −0.72× EBITDA. Supply and demand 54.92 on 59.1m shares against a 31.6m average. Coverage 1.0.

### 3 · MANH — Manhattan Associates · $243.00 · score 70.94

Supply-chain software, and at $14.1bn the smallest company in the list for the fourth week running. The price fell 5.50% and the score 2.02.

It closed 7.77% below its 52-week high, scoring 87.05. Gross profit equals 86.15% of assets, return on invested capital 69.79%, return on equity 83.51%, net cash at −1.79× EBITDA, accruals −23.63% of assets. Quarterly EPS +8.25% scores 28.25, the lowest of the ten for the third week.

Institutional sponsorship reads 100.00 on an ownership figure of 116.34%, above 100% again and up 3.23% on the quarter. The figure is the share-lending artefact this record has carried most weeks; it is given, and the saturated sub-score it produces is the reason this file does not rank on it. Supply and demand 17.17 on volume below average. Coverage 1.0.

### 4 · STX — Seagate · $457.01 · score 70.74

Hard drives and storage, based in Singapore. The price fell 13.49% and the score 4.15.

**It closed 60.03% below its 52-week high, which scores 0.00** — the band reaches zero at 60% and this is the first row in a published top ten to reach it. Relative strength is the 96.6th percentile on a 90.99% year. Fourth place on 96.60 and 0.00 in the two criteria that read price.

Quarterly EPS +199.21% on a $2.58 base, revenue growth a 61.01% median, return on invested capital 87.84%, return on equity 259.35% clamped to 100.00. Institutional ownership 87.27%, up 2.78% on the quarter. Debt safety 76.29 on net debt at +0.66× EBITDA, the only positive net-debt figure in the list. Coverage 1.0.

### 5 · AYA.TO — Aya Gold & Silver · C$25.00 · score 69.46

Silver mining in Morocco, listed in Toronto, priced in Canadian dollars and reporting in US dollars. The price fell 23.27% and the score 1.68 — the smallest score fall of the five names that lost more than 15%.

Supply and demand 100.00, discussed above. Relative strength the 96.4th percentile on an 89.11% year. Quarterly EPS +299.79% on a $0.06 base and revenue growth a 150.66% median, both on the June quarter. It closed 42.02% below its high, scoring 29.96, against 59.26 last week.

Institutional ownership 53.02%, **down 6.55% on the quarter**, the largest decline of the ten and the largest in any top-ten row since Western Digital's 9.35% in the 16 October file, which takes that sub-score from 75.26 to 42.02. In Basic Materials the quarterly-earnings criterion carries 0.0297 and balance-sheet strength 0.0792, against 0.07 and 0.03 elsewhere. Coverage 1.0.

### 6 · FTNT — Fortinet · $124.56 · score 69.23

Network security software. Back in from 11th on a price down 2.09%, the smallest fall of the ten, and a score down 3.98.

Return on invested capital 95.24%, return on equity 153.08%, free-cash-flow margin a 44.79% median with accruals at −11.76% of assets, net cash at −4.37× EBITDA. Quarterly EPS +38.10% on a $0.63 base scores 58.10, and relative strength is the 91.5th percentile on a 59.61% year.

It closed 36.81% below its 52-week high, scoring 38.64. Supply and demand 26.23. Its debt reading now comes from the September quarter rather than the June fallback carried in earlier files. Coverage 1.0.

### 7 · AAPL — Apple · $342.56 · score 68.80

Consumer electronics, around 167,000 employees, and at $4.98tn the largest company in this week's list, though not the largest this record has ranked: NVIDIA passed $5.5tn in October. First appearance, discussed above. The price fell 3.85% and the score 1.12, the second smallest score fall of the ten. Coverage 0.93.

### 8 · LRCX — Lam Research · $183.27 · score 67.90

Semiconductor equipment. The price fell 18.88% and the score 4.29.

Quarterly EPS +77.42% on a $1.24 base scores 97.42, revenue growth a 54.38% median, return on invested capital 51.96%, return on equity 70.12%. Institutional ownership 88.65%, up 1.30% on the quarter, scoring 93.62.

It closed 58.16% below its 52-week high, scoring 3.07, the second lowest here, while relative strength is the 77.4th percentile. Accruals are +3.31% of assets, the only positive reading in the list, and the free-cash-flow margin is a 20.84% median scoring 59.54, the second lowest of the ten. Coverage 1.0.

### 9 · ASML — ASML Holding · $1,266.22 · score 67.88

Semiconductor lithography, Netherlands, trading in dollars in New York and reporting in euros. The price fell 15.31% and the score 1.75.

The highest free-cash-flow margin of the ten, a 55.72% median, with accruals at −15.68% of assets. Quarterly EPS +135.88% on a EUR 5.49 base, revenue growth a 55.16% median, net cash at −1.12× EBITDA on debt to equity of 0.09. The annual series carries a −6.6% year in the middle, scoring 83.78.

It closed 36.52% below its high, scoring 39.13, and relative strength is the 74.9th percentile, the second lowest here. Institutional sponsorship 29.83 on 19.87% ownership — the figure is for the US listing rather than the company, the note this record carries for both ASML and TSMC. Coverage 1.0.

### 10 · ROST — Ross Stores · $213.46 · score 67.18

Off-price apparel and home retail, around 111,000 employees. First appearance in a top ten, in from 32nd, on a price down 7.86% and a score down 1.03.

It closed 16.78% below its 52-week high, scoring 72.03, and relative strength is the 79.7th percentile on a 33.85% year. Quarterly EPS +70.70% on a $1.57 base scores 90.70, on a quarter ending 31 July. Institutional ownership 95.16%, the highest ownership figure in the list that is not above 100%.

Supply and demand 84.62 on 2.62 times average volume, the second highest reading of the ten and earned on a fall, as with Aya. Return on invested capital 22.96%, return on equity 42.63%, and a free-cash-flow margin of 10.73% scoring 35.66, the lowest free-cash-flow reading of the ten; the lowest quality reading anywhere in the list is Arista's gross profitability at 32.88. In Consumer Cyclical the revenue-growth criterion carries 0.0784 against 0.05 elsewhere. Coverage 1.0.

## How this snapshot was produced

No run executed on Friday 20 November. This snapshot was produced on Saturday 21 November after a weekend of computer problems, and failed the gate once before passing.

The first run against 20 November fetched Friday's closes, wrote 772 prices, and failed the market-reading check: no reading for 20 November existed, so the scoring pass carried the 19 November row forward a day and every row's market factor came from the wrong date. The carried reading put health at 58.69. Computed for 20 November with the backfill tool it reads 16.14, a difference of 42.55 points on a factor identical for all 780 rows, and a change of regime from Caution to Bear.

**This is the third consecutive week that check has fired for the same reason**, and the size of the error this week is the argument for fixing the cause rather than the symptom. A run carried out after the Friday it is dated reads the stored row for that date instead of fetching, so a Friday with no run of its own has no reading at all. Running on the Friday after the close writes the reading as part of the run and the check never fires. The repair is a backfill and a re-run; the avoidance is a run on the day.

The second run passed all fifteen checks with zero failures and zero warnings. Universe price freshness 98.21%, relative strength reproducing from stored prices on every stored row, 0.00% discrepancy on both reconciliation layers. The seal log for 20 November holds a single close with no reopening before it, and the run recorded its code version as `0f1d22e` with no modifications outstanding — the first sealing run in three weeks to carry a clean hash, because the working rule adopted after the previous two is to commit before re-running rather than after.

## What is not here

No target prices, no ratings, no position sizing, and no view on whether any of these should be bought or held. In particular, nothing here says that a list which fell less than the market is a list that should be owned, and nothing here says the opposite.

The correlations quoted above measure whether individual factors behave as their definitions say. They are not a measurement of whether the ranking anticipates returns. That measurement belongs to the CSVs in `track-record/` and to a separate study.

The screener ranks companies against criteria written down in full and reproducible from the CSV and the papers in this repository. It does not forecast prices, it has not been shown to anticipate returns, and the record that would let anyone judge that is nine files long and now contains one bad week.

Not investment advice. Independent researcher, not a regulated adviser. No positions in any company named.
