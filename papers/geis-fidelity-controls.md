# Fidelity Controls for a Quantitative Equity Screener, and What They Do Not Prove

Marc Romero, independent researcher  
Working paper, version 1.2, 19 October 2026

*Scope note, and it matters for reading anything below. Sections 1 to 8 describe an earlier build of the screener, the one the controls were run against and the one the results date from. That build carried a fourteenth factor scoring valuation at 0.18 of the weight. The published specification does not, and the addendum at the end sets out what changed and which findings here read differently against it. No result in the body has been revised.*

---

## Abstract

Public quantitative equity work tends to run together two properties that are not the same thing. One is whether a system's output faithfully reflects its inputs. The other is whether that output predicts returns. The first can be established by construction. The second is an empirical claim and needs evidence.

This paper describes a reconciliation control built to establish the first property for a 14-factor equity screener covering roughly 805 listings. The control rebuilds every stored ratio, sub-score, composite and cross-sectional percentile from raw data and compares them against what the system wrote, currently with zero discrepancy across 5,437 company-quarters. I then document three defects the control surfaced. Each produced output that was plausible and wrong, and none of them raised an exception.

The last part of the paper reports a first exploratory measurement of predictive content: a one-month rank information coefficient of approximately zero for the composite, with strongly negative coefficients on both momentum factors. I argue that this measurement does not justify revising the model, and I spend some time on why, because the temptation to act on it is the interesting part. The sample is 14 scoring dates inside one month, with overlapping return windows and a single market regime. The negative momentum coefficients are also what the short-term reversal literature predicts at a one-month horizon, which makes them close to uninformative about the factor itself.

The contribution is the order of operations: make the system auditable first, measure second, and then leave the first measurement alone instead of fitting to it.

**Keywords:** equity screening, data fidelity, reconciliation, information coefficient, short-term reversal, backtest overfitting, reproducibility

---

## 1. Introduction

There are two different ways a quantitative equity system can be wrong, and they have almost nothing to do with each other.

The first is a fidelity problem. The output does not follow from the inputs, because of a unit error, a currency mismatch, a stale read, or a definition that differs between two code paths. That is an engineering defect and you can detect it by reconstruction: recompute everything from the raw data and see whether the numbers match.

The second is not a defect at all. The system says exactly what it means, faithfully and reproducibly, and what it means turns out to have no predictive content. That is the normal condition of most factor models, and the only way to find out is to measure against realised returns.

You can have either without the other. A system can be perfectly faithful and completely uninformative, which is what Sections 6 and 7 describe. It can also be informative and quietly unfaithful, in which case whatever performance it shows is an artifact of a bug that happens to correlate with something, and the model you think you have is not the model you are running.

There is a large literature on the second problem. On the first, as it applies to a system that actually runs and not to an idealised specification, there is much less, and the gap is worth filling: reconciliation against raw data is where the defects that survive a test suite are actually caught. This paper documents that work on one system, and shows that getting fidelity right licenses no conclusion at all about skill.

The system under study is GEIS, a daily batch screener over approximately 805 listings, scoring each on 14 criteria drawn from O'Neil (2009), a fundamental quality block after Sloan (1996) and Novy-Marx (2013), and a valuation block in the spirit of Greenblatt (2006). Its full specification is documented separately (Romero, 2026); this paper assumes only the outline given in Section 2.

Section 3 describes the reconciliation control. Section 4 reports its results. Section 5 presents three defects it surfaced, each as a short case. Section 6 describes the information-coefficient measurement and Section 7 its results. Section 8 argues why those results should not be acted on, and is the section I would keep if I had to cut the rest. Section 9 sets out the scope of the evidence and Section 10 what follows it.

---

## 2. The system under study

GEIS scores ~805 listings daily on 14 sub-scores in three blocks: seven CAN SLIM criteria (52% of weight), six fundamental quality measures (30%), and one valuation measure (18%). Sub-scores are bounded to [0, 100] and combined as a weighted mean. The target horizon is a swing holding period of 2–12 weeks.

Two properties of the design matter for everything that follows.

Missing inputs are excluded, never imputed. Each sub-score returns no value when its input is absent; the composite averages only present factors and renormalises their weights. Because base weights sum to exactly 1.0, the renormalisation denominator *is* the fraction of model weight backed by data. A minimum coverage floor prevents companies with very sparse data from receiving a rescaled single-factor number that resembles a full score.

Every score is persisted with its date. A run writes a dated snapshot and never overwrites state. This is what makes reconstruction possible at all, and it is the precondition for everything in Section 3.

Full specification, including factor definitions, weights, sector overrides and coverage floors, is in the companion technical note (Romero, 2026).

---

## 3. Method: reconciliation as a gate

The control is a reconciliation that fails the run on breach, returning a non-zero exit status so that a scheduler marks the run as failed instead of silently succeeding. It runs in two configurations, and the difference between them matters enough to state before the layers.

Every execution of the pipeline reconciles a sample: the first 150 companies by internal id, with a tolerance of 0.5% of ratios and 1.0% of sub-scores allowed to disagree. That is a smoke test sized to run inside the nightly window. Separately, and on a weekly cadence, the same three layers run over the entire universe at zero tolerance; the figures reported in Section 4 come from that full pass, not from the nightly sample. A reader should not take a passing nightly gate as the claim this paper makes about fidelity. The claim rests on the full pass.

The control operates in three layers, each recomputing from the most raw available representation:

**Layer 0, the cross-sectional percentile.** The stored 12-month relative-strength percentile is recomputed from the price history and compared on three quantities: both anchor points, the derived return, and the resulting percentile. Tolerance is zero. A date with no persisted percentile fails the run rather than raising a warning, because a factor whose input cannot be audited is not auditable even when its value happens to be right.

**Layer 1, the ratios.** Every fundamental ratio is recomputed from the stored statement lines and the stored price, and compared against what the scorer used.

**Layer 2, the sub-scores and the composite.** All 14 sub-scores and the composite are recomputed from the layer-1 ratios and compared against the persisted row.

Alongside the three layers, the gate enforces structural invariants: universe coverage above a floor, per-factor null rates below a ceiling, uniqueness of the market-health reading per date, no duplicate company-date rows, no stale prices among the top-ranked names, and no orphaned forward-return rows.

Two design choices here are worth stating, because neither is obvious until the control is actually run against real history.

No exemption list. An earlier version maintained a set of sub-scores excused from the reproducibility requirement, which in practice meant the two factors that did not reproduce. That set is now empty, and deliberately retained as an empty structure rather than deleted, so that any future exemption must appear in a diff rather than as an absence.

Reconciling the past means reconciling under the past's assumptions. Historical rows were written under a 60-day reporting lag: the assumption about which quarterly filings were public as of a given date. Auditing those rows under a different lag produces discrepancies of around 9% on the composite that are **not** infidelity, they are a different question about what was knowable. The distinction is now a documented operating rule: the audit adopts the parameters under which the data was written.

A second-order version of the same error: if a live re-score is executed *before* the historical re-score rather than after, the most recent date is written with the historical lag and then reconciled against live accessors, producing the same spurious ~9% discrepancy. Order of operations is part of the method.

---

## 4. Results: fidelity

As of 13 September 2026:

| Check | Result |
|---|---|
| Layer 0, relative strength reproducibility | 0 discrepancies |
| Layer 1, ratios | 0.00% |
| Layer 2, sub-scores and composite | 0.00% |
| Company-quarters reconciled | 5,437 |
| Companies scored | 774 / 805 (96.1%) |
| Cross-sectional percentile stability, adjacent dates | max 4.9 points (threshold 10) |
| Full gate | **PASS, 0 warnings** |
| Test suite | 261 passing |

The stability check in the penultimate row deserves a note, because it tests something the reproducibility check cannot. A percentile can be perfectly reproducible from stored data and still move erratically if the *definition* is unstable. The check asserts that a company whose own 12-month return did not move (by less than one point) cannot shift more than 10 percentile points between adjacent dates. Measured maximum after the rebuild described in Section 5.4: 4.9 points.

Before that rebuild the same measurement produced a median discrepancy of 3.5 points, a 90th percentile near 17, and a worst case of 71. One company moved from the 74th to the 16th percentile in a single week without any corresponding change in its own return.

What this establishes, for the full pass and at zero tolerance: every number in the reconciled set is a faithful function of the data the system stored, and a third party holding the same database and the same code recomputes it to the last decimal. What it does not establish is that the data itself is right. Layer 1 checks a stored ratio against the statement lines stored beside it; if the provider delivered a wrong revenue figure, both agree and the control passes. Internal fidelity and external accuracy are different properties, and only the first one is demonstrated here.

What it does not establish is whether the ranking predicts anything. Fidelity is a precondition for doing research, not evidence of skill, and the rest of the paper is about that second question.

---

## 5. Three defects, and how they were found

Each of the following produced output that was plausible and wrong. None raised an exception. All three were found and corrected during the audit described above, before the public record began. I found them by looking at the distribution of a sub-score across the universe rather than by reading code, and that is the methodological finding of this section: a defect that survives a test suite is usually visible in a histogram.

### 5.1 Two currencies in one subtraction

Enterprise value is computed as market capitalisation plus total debt minus cash. Market capitalisation derives from price and is denominated in the **trading** currency. Debt and cash derive from financial statements and are denominated in the **reporting** currency.

For a domestic US issuer these coincide and the expression is correct. For an ADR or foreign issuer they do not: a company reporting in Taiwan dollars and trading in US dollars, or reporting in Swedish kronor, Danish kroner, or Chinese renminbi while trading in US dollars. The subtraction then mixes units.

Nothing raises an exception. What you get is a plausible number.

What I noticed was four foreign issuers sitting at exactly 100 on the valuation factor, all looking like extraordinary bargains. The obvious explanation is saturation: a linear scoring band topping out at genuinely cheap valuations. That happens in this model and it is not a bug. So my first instinct was to widen the band.

What did not fit that explanation was a fifth name, which produced a negative enterprise value, returned no score for the factor, and dropped out of it with no signal that anything had happened. Saturation does not do that. Something was wrong with the denominator itself, and once you look at the denominator with the currencies in mind it is obvious.

This was the heaviest-weighted factor in the model, at 18%.

The fix converts the financial leg through a retrieved exchange rate, keying on the reporting currency recorded for the issuer, and where no rate is available it returns no value instead of estimating one. Returning nothing is the half I would defend hardest, because an estimated rate here would have been indistinguishable from a real one. Afterwards the same four names score 81.3, 80.3, 61.0 and 18.8 against a prior uniform 100, and the factor resolves into 619 distinct values across 753 companies, which makes it one of the most discriminating things in the model.

### 5.2 A flow measured against a stock

Return on invested capital and return on equity were computed from a single quarter's earnings against a balance-sheet stock. The correct construction is a trailing-twelve-month flow against the same stock.

The error understated returns on capital by roughly a factor of four. One large-capitalisation technology company read 9.8% where its trailing-twelve-month figure is 30.2%; another read 47.7% against 119.9%; a consumer-staples name read 7.1% against 39.6%.

This is harder to catch than the currency defect, because uniformly low numbers always have an innocent explanation available: strict thresholds. The quality ranking sat compressed toward the bottom of its range, which is equally consistent with a demanding model and with a broken one.

The downstream effect was larger than the direct one. A secondary classifier assigns each company a profile, and its compounder rule tests return on capital against a threshold of 20%. Reading the quarterly figure meant that rule was, in practice, testing for roughly 80% annualised. Correcting the read raised the count of companies classified as compounders from 9 to 54. A sixfold change in a categorical output, all of it from a unit error upstream.

What generalises here is the second-order damage. A wrong unit shifts a number, which is obvious enough once you see it. It also moves every threshold defined against that number, silently, and thresholds do not announce that they have moved.

### 5.3 Renormalisation concealing an inert rebalance

The weight on quarterly earnings growth was reduced from 0.15 to 0.05 in a deliberate rebalance away from trailing growth. Sector-level overrides, written earlier and not revisited, continued to pin that weight at 0.18 for the largest sector in the universe.

Because overrides are renormalised back to a unit sum, the effective weight came out at 0.1488, roughly three times the new base, and everything still summed to 1.0. No assertion fired. No total looked wrong, because no total was wrong.

Reading the configuration does not help here either. The base weight says 0.05 and the override says 0.18, and both are doing exactly what they say. The failure only becomes visible if you compute the effective weight per sector after renormalisation, which is not an obvious thing to check, because the arithmetic is correct at every step.

For 52% of the scored universe, the rebalance had not happened at all. In the affected sector, the combined weight on the two growth factors stood at 0.2645, almost exactly the concentration the rebalance had been designed to remove.

This is the most consequential defect of the three and the hardest to see, because renormalisation is a *correct* mechanism whose correctness is precisely what hides the failure. A quantity that always sums to one offers no signal that one of its components never changed.

The control now in place is an assertion that fails when an override equals a base weight that has been superseded. It checks intent, not arithmetic, which is unusual for an assertion but is what the failure required.

### 5.4 A fourth case: one concept, two definitions

Not a defect in output so much as in construction, and the reason Layer 0 of the gate exists.

Relative strength never reproduced. The cause was two definitions of "12-month return" living in two code paths: the live daily run anchored on a fixed number of **rows** of price history; the historical re-score anchored on 365 **calendar days**. Both are defensible. Holding both is not.

The row-anchored definition had a further property that made it irreproducible in principle and not merely in practice: the window shifted whenever the price history gained or repaired a row, so the same company on the same date could yield different answers depending on when the question was asked. A tie-breaking rule dependent on row arrival order compounded it.

The rebuild put the definition in a single module used by all three call sites: the live run, the historical re-score and the backfill. The far anchor is the close nearest to D − 365 calendar days, ties resolving to the earlier close: a fixed rule, deliberately not one contingent on data arrival. Tolerance is 21 calendar days at each end; outside it there is no relative strength and the factor is excluded under the standard missing-data policy. Each percentile is persisted with both anchors, price and date at each end, so the figure is auditable rather than merely assertable.

A definition existing in two places is not one definition. Reproducibility failures are frequently definitional and not arithmetic, and this one is a clear instance.

---

## 6. Method: information coefficient

Once fidelity is established, the second question can be asked.

The information coefficient is the Spearman rank correlation between a score observed at date D and the realised return over a subsequent window. It is computed per date and then averaged with weights proportional to sample size, which is to say walk-forward, rather than pooling all observations into a single correlation. Pooling would allow a few dates with large cross-sections to dominate, and would obscure regime dependence.

Rank correlation is used, not linear correlation, because the sub-scores are bounded with clamps and bonuses: their scale is neither linear nor comparable across factors, while their ordering is. Where a date yields fewer than a minimum number of paired observations, the coefficient returns no value rather than a number, the same policy the scoring layer applies to missing inputs.

Forward returns are computed from the same price history that fed the scores, at horizons of one, three and six months with proportionate tolerances. Using the same price source is deliberate: the return is measured with the prices that produced the score. The cost is that operational gaps in the price history are also gaps in the measurement.

### 6.1 Reconstructed history, and why it is not a record

The historical scores used here were produced by re-scoring the past with current code under a 60-day reporting lag, chosen to cover the statutory filing deadline without discarding data that was in fact public.

This removes coarse look-ahead. It does not remove three residual biases, and I regard the distinction as decisive:

1. **Restatement look-ahead, irreducible.** The fundamentals store retains only the current version of each quarter. Where a company has restated, the reconstruction uses corrected figures that nobody held at the time. Eliminating this requires a point-in-time archive of financial statements, which does not exist here.
2. **Current exchange rates applied to past dates.** The valuation factor requests live rates; re-scoring an earlier date applies a later rate. This affects only the 61 dual-currency listings, and the magnitude over two months is small, but it is look-ahead.
3. **Stale market-health readings on six dates**, where no contemporaneous reading existed and the most recent prior one was carried forward, in one case by 29 days. Since that factor is uniform across the universe, it shifts the level without affecting the cross-section, but it should be known when reading those dates.

So the reconstructed history is a research artifact and not a track record. It is not labelled as picks, not presented as realised performance, and not published as a historical result. The public record is forward-only, beginning at first publication, with zero look-ahead by construction because there is nothing to reconstruct.

---

## 7. Results: first measurement

**Sample: 14 scoring dates, 9 July – 8 August 2026, approximately 730 paired observations per date, one-month horizon.**

| Factor | IC (1m) | Dates | Median n |
|---|---:|---:|---:|
| Relative strength (L) | **−0.2293** | 14 | 741 |
| Price momentum (N) | **−0.1809** | 14 | 742 |
| Revenue growth | −0.0546 | 6 | 48 |
| ROIC | −0.0500 | 14 | 741 |
| ROE | −0.0338 | 14 | 725 |
| Supply/demand (S) | +0.0059 | 14 | 742 |
| Quarterly EPS (C) | +0.0070 | 14 | 79 |
| Institutional (I) | +0.0179 | 14 | 741 |
| Annual EPS (A) | +0.0378 | 14 | 740 |
| Gross profitability | +0.0541 | 14 | 677 |
| Valuation | +0.0684 | 9 | 745 |
| FCF margin | +0.0783 | 14 | 698 |
| Debt safety | **+0.1154** | 14 | 734 |
| **Composite** | **−0.0234** | 14 | 742 |

Market direction is uniform across the universe on any given date, so it has no cross-sectional ordering and no coefficient.

The date count and sample size are in the table because three rows are not comparable with the rest. Revenue growth has a coefficient on six of the fourteen dates and a median of 48 paired observations, quarterly earnings a median of 79, and valuation is absent from five dates entirely. Reading those three as measurements of anything would be a mistake, and printing them without their denominators, as an earlier version of this table did, invites exactly that.

Two things about this measurement before reading anything into it. It sits at a one-month horizon, where the documented effect on relative strength is reversal rather than momentum, and it rests on 14 dates inside a single month. Section 8 takes both apart.

Read at face value: over this window the two momentum factors, which are the core of the CAN SLIM half of the model, ordered companies in the wrong direction, and on large cross-sections. Among the factors with a usable sample, debt safety, free cash flow and gross profitability ordered them correctly and modestly; return on invested capital and return on equity ordered them backwards, which is worth saying plainly because those two are the quality block's own core and one of them carries its heaviest weight. Every coefficient except the two momentum ones sits inside a band that a month of overlapping windows cannot resolve from zero. The composite came out at approximately zero.

Market health across the window averaged 85.3 on a 0–100 scale, with a median of 90.6. It is not one uniform regime: eleven of the fourteen dates are classified Bull and three, on 28, 29 and 31 July, are classified Caution at a reading of 64.0. That is still a narrow range at the favourable end, and it is nothing like the spread a real test of regime dependence would need, but "one uniformly favourable regime" overstated it and the figure quoted was not the mean, the median or any reading in the window. Three- and six-month horizons have no sample worth reporting. The first score is dated 9 July 2026, so three-month returns begin to exist in the second week of October 2026 — one scoring date qualifies on 8 October, four by the 15th — and a sample of fifteen dates, which is what the one-month figures above rest on, arrives in mid-November. Six-month returns begin in January 2027. That is arithmetic, not a deficiency, and the measurement belongs in separate work rather than in a revision of this paper: a horizon this one does not cover, on a specification this one does not describe, is a different question from the one asked here.

---

## 8. Why these results do not support revising the model

The conclusion of this section is negative, which is the point of including it.

Not a single weight has been changed in response to the results above. There are five reasons and any one of them would be enough.

### 8.1 The sample is approximately one observation

The 14 dates span 9 July to 8 August, which is one month. The return windows are 30 days and therefore overlap almost entirely. Adjacent dates share nearly all of their return period, so these are not 14 independent observations; in terms of effective sample size they approximate one. López de Prado (2018) treats this directly as the problem of sample uniqueness under overlapping outcomes, and the standard correction, weighting observations by uniqueness, would here reduce the effective sample to near unity.

A single month of mean reversion produces a momentum coefficient of −0.23 without carrying any information about whether momentum works.

### 8.2 The negative momentum result is what the literature predicts

This is the part that most changes how the numbers should be read, and it cuts against over-interpreting my own result.

The momentum literature (Jegadeesh & Titman, 1993) documents positive returns to relative strength at horizons of three to twelve months. At one month the documented effect has the opposite sign: short-term reversal, established independently by Jegadeesh (1990) and Lehmann (1990).

The measurement here is at one month. A negative one-month coefficient on relative strength is therefore the expected result under the standard literature, not evidence against the factor. Had the coefficient come out strongly positive at this horizon, that would have been the anomalous finding requiring explanation.

The system targets a 2–12 week horizon. One month sits at the bottom edge of that band, in precisely the region where the reversal effect dominates and the momentum effect has not yet asserted itself. The measurement sits at the wrong horizon for the question, and fixing that means waiting for data rather than changing the model.

### 8.3 A single regime

Eleven of the fourteen dates are classified Bull and three Caution, all of them at the favourable end of the scale. Whatever the coefficients describe, it is not behaviour in a drawdown, which is the regime in which a momentum-weighted model would be expected to fail differently and in which any conclusion would matter most.

### 8.4 Survivorship

The universe is the present universe. Companies delisted or removed are absent from the historical scores, inflating every backward-looking statistic above by an unmeasured amount.

### 8.5 Fitting to this would be textbook overfitting

Revising weights against a single month of a single regime, at the wrong horizon, on an effectively unitary sample, is data-snooping in the sense Harvey, Liu and Zhu (2016) and Bailey, Borwein, López de Prado and Zhu (2014) describe, and it would be self-inflicted, since the same data would then serve as both the basis for the revision and the evidence for it.

### 8.6 The defensible conclusion

What this exercise establishes is that the measuring instrument now exists. It does not establish that momentum fails, that the model is miscalibrated, or that the composite is worthless.

If the weights are ever revised, three conditions apply: the revision is walk-forward, on data the model has not seen; it is published before the period over which it is to be assessed; and the pre-revision specification stays on the public record. Those conditions are stated here so that departing from them later is visible.

One more thing, since it is the part I found hardest in practice. Generating a result is not the difficult step. Not acting on the first result that arrives is, especially when it is your own system and the result is interesting. Section 7 is the most interesting output this project has produced so far, and the right response to it is to change nothing and wait until October.

---

## 9. Scope of the evidence

**What the system does.** GEIS evaluates companies against a fixed set of criteria that are published in full and reproducible from the stored data, and reports where each company falls in that ranking. It is not a return predictor. Section 4 establishes the first property; nothing in this paper establishes the second, and Section 8 sets out why the measurement in Section 7 does not speak to it in either direction. That distinction is the limitation to carry away from this paper. The notes below bound the Section 7 measurement, not the system.

**Horizon.** The target horizon is 2–12 weeks. The only horizon computable so far is one month, which sits at the bottom edge of that band and inside the region where short-term reversal dominates. Per Section 8.2, this is a property of when the series began rather than of the model, and it resolves with elapsed time rather than with any change to the system.

**Continuity of the sample.** The scheduled run fires when the machine is powered, and a score for a date that was not run cannot be rebuilt afterwards, since it depends on the fundamentals as they stood. This bounds the number of dates available to Section 7. The published record is weekly for exactly this reason and is unaffected by it.

**The portfolio question.** An information coefficient describes whether an ordering carries information, not whether a top-N selection outperforms a benchmark. Those are different questions with different designs, and the second is set out as item 4 of Section 10.

**What the universe is.** The universe is constructed around one economic theme and not sampled from the market, so a result inside it is a result about that theme. This is a statement of what the ranking ranks, not a defect in the ranking.

---

## 10. Further work

1. **Measure at three months** (available from approximately October 2026) and six months (approximately January 2027). This is the horizon the system targets and the only one at which Section 7 becomes interpretable.
2. **Accumulate dates across regimes.** Any conclusion drawn within a single favourable regime is a conclusion about that regime.
3. **Move the forward-return computation into the daily pipeline**, so the measurement series is maintained by the same process that generates the scores.
4. **Portfolio-level test** against a broad and a technology-weighted benchmark, to address the question the information coefficient cannot.
5. **Turnover and rank-persistence statistics**, to characterise how the ordering behaves across the horizon the system targets.
6. **Sensitivity analysis on the thresholds.** Measuring how far the ranking moves as the coverage floors, the ranking floor and the valuation saturation bands are varied, to put numbers under parameters currently set by reasoning.
7. **Point-in-time fundamentals archive**, the condition for removing the restatement look-ahead described in Section 6.1.

Publication of the forward record began in September 2026 and is weekly, benchmarked, and without post-hoc selection, under the protocol set out in the companion note (Romero, 2026).

---

## Disclosures

- **Author and capacity.** Marc Romero. Independent individual researcher. Not an investment firm, an investment adviser, an analyst at a regulated entity, or a fund manager; holding no licence to provide investment advice.
- **Nature of the content.** This is methodological research. It is not investment advice, not a personal recommendation, and not a solicitation.
- **No performance claims.** No claim, express or implied, regarding past or future returns. The system ranks companies against disclosed criteria and does not forecast prices; no edge has been demonstrated or is claimed.
- **Conflicts of interest.** None relating to any security named. Any position held is disclosed at the point of publication, as is any net position exceeding 5% of a company's capital.
- **Compensation.** No sponsorship or compensation from any issuer.
- **Risk.** Equity investment carries risk of total loss. Nothing here accounts for any individual's circumstances, objectives or risk tolerance.
- **Data.** All figures derive from a commercial market data provider accessed through a public library.

---

## Addendum: what changed after this paper was written

The specification changed after this paper was finalised, and three of the findings above read differently against the published one.

**What changed.** The valuation factor is out of the composite. The reason is not empirical and nothing in this paper produced it: no CAN SLIM criterion prices the company, O'Neil argues directly against selecting on a multiple, and a model naming that framework cannot carry such a criterion as its heaviest weight. Its 0.18 went to the seven CAN SLIM criteria, which take the block from 0.52 to 0.70. Three saturated quality bands were widened at the same time, a guard was added to the return on equity, and the coverage floor gained a second condition on the shape of what is missing. Section 3 of the system description has all of it.

**Section 6.1, second look-ahead item.** Current exchange rates applied to past dates no longer reaches the composite. Valuation was the only consumer of live exchange rates, so re-scoring an earlier date introduces no rate-dependent look-ahead at all now. The 61 dual-currency listings are affected only in a stored diagnostic that nothing reads. The item is closed, and it closed as a side effect of a change made for an unrelated reason.

**Section 7, the factor table.** Valuation appears there at +0.0684, and it is gone, with its weight moved onto the seven CAN SLIM criteria, two of which carry the most negative coefficients in the same table: relative strength at −0.2293 and price momentum at −0.1809. On the only measurement that exists, then, the change shifts weight away from a factor that ordered companies correctly and towards two that ordered them backwards. That deserves saying in exactly those terms, with the qualification that the valuation coefficient rests on nine of the fourteen dates rather than all of them.

It is still not a reason to keep the factor, and the reason is the argument Section 8 already makes about momentum. At a one-month horizon the documented effect on relative strength is reversal. The sample is fourteen overlapping dates. A measurement too weak to justify revising the model against momentum is too weak to justify preserving a factor, and the argument has to run the same way in both directions or it is not an argument. What settles it is that the removed factor contradicted the framework the model claims to implement. The table read in full does not support a simple story either way: return on invested capital, which kept the quality block's heaviest weight, ordered companies backwards in this window too.

**Specification v1.1, and the rule behind Section 6.1.** The specification moved to v1.1 on 3 October, and the change is about exactly the subject of 6.1: which inputs a re-score is allowed to see. The rule deciding it used "is the run date today?" as a proxy for "has anything moved since?". Over a weekend that proxy is false. Between Friday's close and Monday's open the market has not reopened, so the newest stored close is Friday's and the newest ownership reading predates it; the only input the reporting lag would change is the fundamentals, and there it discards results that are genuinely public. On the 2 October snapshot, scoring that way cost 69 companies their quarterly-earnings factor. The rule now reads live when the run date is the most recent trading day and today is not one, and reconstructs in every other case. Nothing in this paper's results changes: every date they rest on is a past date read as of itself.

Implementing that surfaced a second defect, and it is the one worth recording here because of how it was found. The date written on each stored row was being derived from the same variable that decides how the inputs are read. Those had always been the same thing; the change made them different, so a Friday run reading live would have filed its rows under Saturday. A structural guard added to the scoring pass after a routing bug in September rejected it on the first test execution, before a row was written. The three defects in Section 5 were all found afterwards, by reconstruction. This one was stopped before the write, by one of the structural invariants Section 3 lists alongside the three reconciliation layers. The distinction is worth drawing because the two do different work: reconstruction tells you that something was wrong, and an invariant stops it from being recorded. A control built only on the first kind can only ever report.

**A fourth and a fifth defect, and the second one is about a control of this paper's own kind.** Both were found on 19 October, before publication, by reviewing a run rather than by reconstructing it.

The fourth is the market-health factor. It is the only sub-score identical for every company on a date, and the run of that date is what fetches and stores it; a run executed later reads the most recent stored reading on or before its date. The 16 October snapshot was produced on Monday the 19th, and no run had taken place on the 16th, so it was scored with the reading of Thursday the 15th — 90.84, regime Bull — on a Friday whose own reading, computed afterwards from that day's index and volatility closes, was 64.19 and regime Caution. The gate passed it. Nothing in the twelve checks could have done otherwise: the factor is uniform, so a wrong value shifts every score by the same amount and moves none past any other, and "market factor unique" verifies that one value was used, not that it is the right one. The measured effect is instructive precisely because it is invisible to ordering. Between the two runs the top ten is identical, name for name and in the same order, and every score falls by 2.66 to 2.69 points: Fortinet from 83.46 to 80.80, Allstate by 2.69 rather than 2.67 because one missing factor renormalises its weights upward. What does change is the count the entry reports as its headline, the companies above the ranking floor, which goes from 157 to 116. A defect that cannot move a single rank can still move the figure a reader is most likely to quote.

The fifth is the record of a closed date, and it is the more uncomfortable of the two. Section 3's invariant freezes a date's raw prices and market reading once the gate closes it, and the function that writes market readings consults that record and refuses. Writing the 16 October reading therefore required removing the record first, after which the guard consulted it, found nothing, and permitted the write — the control behaved exactly as specified. The date was then closed a second time. Because the closure was stored as current state rather than as history, and because the statement that writes it does nothing when a row already exists, the result was indistinguishable from a single clean closure: the only evidence that the date had been closed over different data was an incidental copy of the database. The fix is a log of closures and reopenings carrying a fingerprint of the date's raw data, and reopening as an operation that requires a stated reason. The part worth recording for anyone building the same thing is why the obvious check does not work. Comparing the current fingerprint against the last closure's detects nothing, because the second closure recomputes it and the two always agree. What identifies the sequence is two closures with different fingerprints and no reopening between them, which is a property of the history and not of the state. A control that stores only its latest verdict cannot be audited, however correct each verdict was.

**Section 10, item 6.** The sensitivity analysis proposed there includes the valuation saturation bands, which no longer exist. What remains of the item is the coverage floors, the ranking floor, and the three quality bands that were widened when the factor was removed.

**Sections 3 and 4.** The reconciliation control is specified over whatever sub-scores exist and now covers thirteen instead of fourteen, which is mechanical. Section 3's description of the control's scope was corrected in the text itself rather than here, because it was wrong rather than out of date: the per-execution gate reconciles a sample of 150 companies with a non-zero tolerance, and the zero-discrepancy figures in Section 4 come from the weekly full pass. Anyone reading the original would have taken the nightly run for the full control. Five structural invariants have been added to the gate since — universe-wide price freshness, the sealing of a date's raw data once it closes, and the three described above on the market reading and on the record of the seal — so the enumeration in Section 3 is no longer complete, and the gate runs fifteen checks rather than twelve.

## References

Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2014). Pseudo-mathematics and financial charlatanism: The effects of backtest overfitting on out-of-sample performance. *Notices of the American Mathematical Society*, 61(5), 458–471.

Cooper, M. J., Gulen, H., & Schill, M. J. (2008). Asset growth and the cross-section of stock returns. *Journal of Finance*, 63(4), 1609–1651.

Greenblatt, J. (2006). *The little book that beats the market*. Wiley.

Grinold, R. C., & Kahn, R. N. (2000). *Active portfolio management* (2nd ed.). McGraw-Hill.

Harvey, C. R., Liu, Y., & Zhu, H. (2016). …and the cross-section of expected returns. *Review of Financial Studies*, 29(1), 5–68.

Jegadeesh, N. (1990). Evidence of predictable behavior of security returns. *Journal of Finance*, 45(3), 881–898.

Jegadeesh, N., & Titman, S. (1993). Returns to buying winners and selling losers: Implications for stock market efficiency. *Journal of Finance*, 48(1), 65–91.

Lehmann, B. N. (1990). Fads, martingales, and market efficiency. *Quarterly Journal of Economics*, 105(1), 1–28.

López de Prado, M. (2018). *Advances in financial machine learning*. Wiley.

Novy-Marx, R. (2013). The other side of value: The gross profitability premium. *Journal of Financial Economics*, 108(1), 1–28.

O'Neil, W. J. (2009). *How to make money in stocks* (4th ed.). McGraw-Hill.

Romero, M. (2026). *GEIS: System description. A technical note on the design of a quantitative equity screener*. Version 1.2.

Sloan, R. G. (1996). Do stock prices fully reflect information in accruals and cash flows about future earnings? *The Accounting Review*, 71(3), 289–315.

---

v1.2, 19 October 2026. The addendum gains a fourth and a fifth defect, both found before publication by reviewing a run: a snapshot scored with the previous day's market reading, which no check on ordering could have caught and which moved the published count of companies above the ranking floor from 157 to 116 without moving a single rank; and a closure record that stored its current state rather than its history, so a seal that had been lifted and reset over different data left no evidence of it. Three checks were added to the gate for them and the specification moved to v1.2. Section 10's item 6 is corrected: it proposed sensitivity analysis on parameters the published specification no longer has. No result in the body changes.

v1.1, 7 October 2026. The addendum gains the specification's move to v1.1 and a defect that a structural invariant rejected before it was written, which is the first of the four recorded here that reconstruction did not have to find. Section 7's note on horizon arithmetic is restated: the date three-month returns begin to exist has passed, a sample comparable to the one-month figures arrives in mid-November, and that measurement is left to separate work rather than folded in here. No result in the body changes.

v1.0, 27 September 2026. First published version. Results as of 13 September 2026.
