# Weekly notes — 27 November 2026

Tenth file of the forward record, and the mirror of the ninth. The ranking below is what the screener produced at Friday's US close, and the CSV that goes with it sits in `track-record/`. This file explains what the system measured. It is commentary, not the record, and no return is ever computed from it.

780 companies scored out of 807 active. **39 cleared the ranking floor of 60, down from 51**, and 10 rows carry a low-coverage flag. Average coverage across the universe is 0.9792. Market health read **14.29** and the regime is still **Bear**, with SPY 3.81% below its 50-day average and 0.36% below its 200-day, VIX at 23.81.

SPY rose from 689.81 to 728.32, up 5.58% on the week. **733 of the 765 companies with a price on both Fridays rose, 95.8% of them**, against 92.6% falling the week before. The index recovered more than half of what the correction took, and the ranking lost twelve more rows anyway. Two things in this file explain why, and neither of them is the market.

Friday 27 November was a shortened session, closing at 13:00 New York time after the Thanksgiving holiday on the 26th. That fact is responsible for most of what follows.

## What the model is, in one paragraph

Thirteen criteria, each scored 0 to 100. Seven are O'Neil's CAN SLIM criteria and carry 0.70 of the weight; six are fundamental quality measures and carry 0.30. Twelve of the thirteen score a magnitude against a band that is a fixed number, so the same accounts produce the same score in any week. The thirteenth is relative strength, a cross-sectional percentile of the universe by construction, because that is what O'Neil's criterion is; at 0.13 it is also the heaviest single weight. The Investment Score is the weighted mean of the criteria that have data, with missing ones excluded and the remaining weights renormalised. Nine sectors carry weight overrides, so the exact weight on a factor depends on the company's sector. Nothing is imputed: a factor with no input produces no number, and the coverage figure on every row says how much of the model stood behind that score.

## How to read the numbers

Everything called a score below is a sub-score on that 0 to 100 scale. It says where a company sits on one criterion, and nothing about what the company is worth.

Every figure quoted as a magnitude is the one the sub-score was computed from, and every week-on-week change is measured against the 20 November CSV in `track-record/` rather than against the previous-score field the system stores. That rule was written into the 20 November file. This week is the first in which it would have changed a published number, and the section below gives the figure.

## Market health fell while every input improved

| | 26 Nov | 27 Nov | contribution |
|---|---|---|---|
| SPY | 716.70 | 728.32 | |
| SPY vs its 200-day | −1.93% | −0.36% | 0.00 — below on both dates, term stays at −20 |
| SPY vs its 50-day, step | −5.43% | −3.81% | 0.00 — below on both dates |
| SPY vs its 50-day, linear | −5.43% | −3.81% | **+2.43** |
| VIX | 26.80 | 23.81 | **−5.00** — the term switches off below 25 |
| **Health** | **16.86** | **14.29** | **−2.57** |

The index rose 1.62%, moved closer to both of its moving averages, and volatility fell. Every input improved and the output fell 2.57 points.

The cause is the volatility term. It is contrarian and it pays +5.00 above a VIX of 25; VIX fell through that line and the term switched off, costing more than the price improvement gained. The arithmetic reproduces to the stored value exactly on all three dates checked.

This is the fourth consecutive file in which this term moves against the market, and the first in which **every** price input improved while health fell. The three previous cases were +5.00 while the market fell on 6 November, off while it recovered on 13 November, and +10.00 while it fell 8.56% on 20 November. The factor is a step function on a contrarian reading inside a trend score, so it is not monotonic in what it claims to summarise. The put/call term of the same formula remains null in all seventy-four stored rows and has never fired.

Six Bear readings now in seventy-four: forty-four Bull, twenty-four Caution, six Bear.

## Supply and demand read exactly zero for two thirds of the universe

A shortened session trades roughly half a normal day's volume. The criterion compares one day's volume against a 30-session average of full days, so on 27 November it compared half a day against thirty whole ones.

| | 20 Nov | 25 Nov | 27 Nov |
|---|---|---|---|
| mean | 30.29 | 18.27 | **3.47** |
| median | 27.62 | 15.80 | **0.00** |
| standard deviation | 17.44 | 14.56 | 10.31 |
| rows at 80 or above | 16 | 9 | 5 |

**496 of the 778 scored rows, 63.8%, read exactly 0.00.** Four of the ten below do: Manhattan Associates, Seagate, Fortinet and Apple. Arista reads 1.00 and Visa 1.20.

This was written down before the run. The holiday calendar was checked on 25 November and the prediction recorded was that the criterion would read artificially low across the whole universe on the 27th because of the shortened session. It did.

The consequence is in the ranking, not only in one factor. With the criterion near zero for most rows and carrying 0.09 of the weight, scores fell across the board: the count above the floor went from 51 to 39 and the highest score in the universe from 76.22 to 71.99. **A good part of this week's apparent deterioration is a half-day of volume, not a change in any company.**

It is also a second demonstration of what the 6 November file measured about this factor. The criterion scores volume without looking at the direction of the price, so a week in which 95.8% of the universe rose produced its lowest readings on record.

## The ranking agreed with the week at the top and disagreed across the universe

The ten below returned **+10.56% on average and +7.86% at the median**, against a universe median of +5.87%. The median name in the list beat the median name in the universe by two points.

Across the whole universe the rank correlation between Friday's score and the week's return is **−0.1347**.

Both are true and they are not in conflict: the top of the distribution did well and the ordering of the other 753 rows did not. A ranking can be right about its head and wrong about its body, and only the second is what the information coefficient measures.

The series of these correlations, on v1.1 and later: +0.0402, −0.0595, −0.0229, −0.0996, −0.1357, +0.2178, +0.0885, −0.1347. Mean **−0.0132**, standard deviation 0.1231, t = −0.30 on eight observations. The mean changed sign again on one week, from +0.0041 to −0.0132. That is the third time this record has shown the same thing: a single observation moves the mean by more than the effect anyone would be trying to detect.

## Three names in, and the first with relative strength below the market median

Palantir in from 21st, VeriSign from 38th, Visa from 25th; Lam Research, ASML and Ross Stores out. Lam Research fell to 38th, ASML to 16th, and Ross Stores left the ranking altogether on a score of 55.56.

**Palantir is the first top-ten row this record has carried with relative strength below the median of the market.** Its sub-score is 27.90, which is the 42.9th percentile of the universe by twelve-month return less the 15-point penalty the criterion applies below the 70th percentile. The twelve-month return behind it is +3.86%. It is seventh on quarterly earnings at 100.00, annual earnings at 92.00, institutional sponsorship at 79.20 and ROIC at 100.00.

That is the aggregation described in the 13 November file, in a single row: the criteria are conjunctive in CAN SLIM and this model takes a weighted mean, so four criteria at or near the top bought a relative-strength reading in the bottom half of the market. It then returned 19.99% on the week, the second best of the ten and the second largest weekly gain any top-ten row has carried in this record, behind Aya in the same week. That is a fact about the week and not a defence of the arithmetic.

VeriSign arrives with new highs at 100.00, 1.3% below its 52-week high, and institutional sponsorship at 100.00, the maximum of both criteria, on quarterly earnings of 23.50. Visa arrives at 2.7% below its high with new highs at 95.52.

Eight of the ten are Technology. Three are labelled Strong and seven Moderate; no row has been Elite since the correction began.

## The stored previous-rank field compares against a day with no market

The system stores a previous-rank field alongside each ranking. On this week's file it reads 2 for Arista, 1 for Micron, 11 for Aya and 18 for VeriSign. Those are not last Friday's positions. They are the positions on **26 November, Thanksgiving**, a day on which no US market traded and on which the system nonetheless scored the full universe using Wednesday's closes, producing a ranking that put Dell fourth and Remitly twelfth.

Checked across all nine previously published snapshots, the field matches the previous stored day in 10 cases of 10 every time, and the previous published Friday in at most 5 of 10. It has always been day-over-day. **The published notes have never used it**: the figures in the 6 November file, Newmont from 16th, Arista from 36th and Expedia from 11th, are the previous Friday's positions, where the stored field said 4, 22 and 2. The same holds for the four changes listed in the 13 November file.

So the record is unaffected, and not by luck. The export script that produces the weekly CSV computes entries and exits against the last published CSV rather than against the previous date in the database, and its own header says so: what defines the record is what was published, not what happened to run. The rule is enforced in code, and the 20 November file wrote it down. What is new is the figure behind it, and that this week the stored field would have compared against a day with no trading. The real changes this week are Palantir +14, VeriSign +30 and Visa +16, against the +6, +10 and +1 the field reports.

The underlying issue is that the system scores a full universe on any day it runs, including days the market is closed, and nothing in the schema marks such a row as non-trading.

## The ten

### 1 · ANET — Arista Networks · $174.73 · score 71.99 · Strong
Quarterly and annual earnings both 100.00. Relative strength 83.10, new highs 67.28 at 19.6% below its high. Supply and demand 1.00. Up 4.24% on the week, the second smallest gain of the ten.

### 2 · MU — Micron · $646.95 · score 70.73 · Strong
Relative strength 99.50, the highest in the universe, on a twelve-month return that remains the largest in the record. New highs 19.28 at 48.4% below its 52-week high. Up 8.82%.

### 3 · AYA.TO — Aya Gold & Silver · C$32.23 · score 70.38 · Strong
Up 28.92%, the largest weekly gain any top-ten row has carried, a week after falling 23.27%, which was the second largest fall. Both records belong to the same company, one week apart. Institutional sponsorship 41.30, the lowest of the ten. Supply and demand 32.60, the second highest in the list on a day when the median was zero.

### 4 · MANH — Manhattan Associates · $253.36 · score 69.23 · Moderate
New highs 93.60 at 3.8% below its high, the second closest of the ten. Quarterly earnings 28.20. Supply and demand 0.00. Up 4.26%.

### 5 · STX — Seagate · $509.66 · score 68.95 · Moderate
Quarterly and annual earnings both 100.00 and relative strength 96.40, against new highs of 7.63 at **55.4% below its 52-week high**. A gap of 88.77 between the two price criteria, the third widest in the record behind its own 96.60 on 20 November and 92.66 on 6 November. Four of the five widest belong to Seagate. Up 11.52%.

### 6 · FTNT — Fortinet · $139.48 · score 68.46 · Moderate
Annual earnings 100.00, relative strength 94.70, new highs 51.26 at 29.2% below its high. Supply and demand 0.00. Up 11.98%.

### 7 · PLTR — Palantir · $172.17 · score 65.87 · Moderate
Relative strength 27.90, below the market median, on a twelve-month return of +3.86%. Quarterly earnings 100.00, annual 92.00, institutional sponsorship 79.20. Up 19.99%. Discussed above.

### 8 · VRSN — VeriSign · $320.20 · score 65.55 · Moderate
New highs 100.00 and institutional sponsorship 100.00, both at the maximum, on quarterly earnings of 23.50 and annual of 56.10. Coverage 0.98. Up 4.34%.

### 9 · V — Visa · $429.56 · score 65.18 · Moderate
New highs 95.52 at 2.7% below its high. Quarterly earnings 41.80. Supply and demand 1.20. Up 6.89%.

### 10 · AAPL — Apple · $358.54 · score 65.17 · Moderate
New highs 100.00, 0.6% below its 52-week high, the closest of the ten. Still arrives with **no quarterly earnings figure at all**: the criterion is excluded, the weights renormalised, and coverage reads 0.93, the lowest in the list for the second consecutive week. Up 4.66%.

## How this snapshot was produced

The run executed at 23:30 on Friday 27 November, three and a half hours after the shortened session closed at 13:00 New York time, and recorded git hash `0f1d22e` with nothing outstanding. Universe price freshness 97.82%, above the 0.97 threshold, with 15 rows flagged stale.

The market reading for 27 November exists and is dated to the run date, and the market-health score on every row reproduces from it exactly.

## What is not here

The 26 November row remains in the database. It is a full scored universe on a day with no US market, built on Wednesday's closes, and it is not published and not used for any comparison in this file.

The moving-average terms in the market reading are computed at run time from an external source and the inputs are not stored, so they cannot be re-derived from this database. The stored series holds 74 daily rows beginning 23 June 2026, fewer than the 200 a 200-day average requires. The health arithmetic above checks the terms against each other and against the stored score; it does not verify the averages themselves.

Collection gaps exist in the price history: 17 days in July 2026 and two part-weeks in August 2026.

No return in this file is a claim about what the model earns. The information coefficient above is the only forward measurement this record makes, and on eight observations it is indistinguishable from zero.
