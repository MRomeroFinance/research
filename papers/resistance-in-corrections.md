# What resistance in a correction measures

Measured on the correction of October and November 2026. A results note, not a
test of CAN SLIM: the scope limit is stated in its own section below, and it is
the reason this note does not claim to have tested O'Neil's method.

## The question

A common reading of O'Neil's method treats a market decline as a positive
selection criterion: the companies that fall least are under accumulation, and
that identifies candidates for the next advance. The claim is widely repeated
and rarely measured. This note measures what the ranking produced by that
criterion actually consists of.

## The episode

SPY peaked at 779.09 on 6 October 2026 and bottomed at 689.81 on 20 November,
a decline of 11.46%. By 27 November it had recovered to 728.32, 5.58% off the
low. The correction is still open: the regime reading is Bear and the index is
0.36% below its 200-day average.

Universe of 759 US large and mid caps with a price on all three dates and
enough history to estimate beta. Prices from the GEIS database described in
this repository. Beta estimated over 218 daily observations ending 6 October,
that is entirely before the decline, against an equal-weighted index of the
same universe. Three return observations spanning collection gaps were
excluded; including them moves the headline rank correlation from -0.6726 to
-0.6872 and changes no conclusion.

## Resistance is mostly beta

Regressing the decline on beta across the universe:

    decline = +8.85 - 18.38 x beta        R-squared 46.3%

Among the 69 companies that passed the fundamental criteria before the decline
began, defined below:

    decline = +12.15 - 23.62 x beta       R-squared 54.8%

So about half the cross-sectional variation in how far a company fell is
exposure rather than information. The rank correlation between beta and the
decline is -0.6726 over the universe and -0.7343 among the qualified group: the
relationship is stronger, not weaker, among companies with strong fundamentals.

Sector accounts for 14.8% of the variance of the decline. Technology, 224 of
the 759 names, has a median return of -21.61% over the correction; Consumer
Defensive, 27 names, has a median of +11.92%. Removing each company's sector
median takes the beta correlation from -0.6726 to -0.5137, so roughly a quarter
of the relationship is sector and three quarters is not.

## The part beta does not explain

Define the residual as the decline minus the decline beta predicts. A positive
residual means a company fell less, or rose more, than its exposure accounts
for. By construction the residual is near-orthogonal to beta: rank correlation
-0.0915 over the universe and -0.0315 among the qualified group.

Rank correlations of the residual against the model's sub-scores as they stood
on 6 October, before the decline:

| residual against | universe, n=759 | qualified, n=69 |
|---|---|---|
| institutional sponsorship | +0.1515 | +0.4241 |
| relative strength | -0.2867 | -0.3562 |
| quarterly earnings growth | -0.1755 | -0.1737 |
| annual earnings growth | -0.0463 | -0.1539 |
| new highs | -0.0559 | -0.0468 |

Institutional sponsorship is the only criterion that moves with the residual,
and among the qualified group it does so at +0.4241. O'Neil's stated reason for
a company holding up in a decline is institutional accumulation. Removing beta
leaves something that lines up with the criterion measuring exactly that.

The residual terciles among the qualified group have median betas of 1.38, 1.16
and 1.43, which are close to each other, and median returns over the correction
of +3.09%, -13.74% and -41.96%. A 45-point spread in outcome with the same
exposure is the demonstration that the residual is not beta under another name.

## What the residual does not do

It does not predict the rebound. Raw resistance correlates -0.3509 with the
five-session recovery over the universe and -0.4634 among the qualified group;
the residual correlates -0.0562 and -0.0931. The rebound relationship was beta,
and stripping beta removes it.

Five sessions is a weak test of a claim about the next advance, so this does not
settle whether the residual carries information at six or twelve months. That
measurement is possible and is not made here. Because the residual is
continuous rather than a quintile intersection, such a test would use the whole
sample rather than a handful of names.

## Scope: this is not a test of CAN SLIM

The criterion examined here belongs inside O'Neil's market-direction and
leadership rules. It applies to companies that already pass the fundamental
screens, not to a whole market. Measuring it universe-wide tests the popular
version of the claim, not the method.

Applying the fundamental criteria as they stood on 6 October:

| filter | companies |
|---|---|
| no filter | 759 |
| C >= 50, A >= 50, I >= 50 | 149 |
| C >= 70, A >= 70, I >= 50 | 69 |
| C >= 70, A >= 70, I >= 50, L >= 80 | 23 |
| C >= 80, A >= 80, I >= 60, L >= 80 | 19 |

With the relative-strength requirement O'Neil specifies, 23 companies in the
whole universe qualify. A universe of 807 names cannot pose that question, so
this note does not pose it. The 70/70/50 thresholds used throughout are a
declared choice, fixed before the measurements were run and not tuned to them.
They are a proxy for the fundamental criteria, not a reproduction of O'Neil's
numeric rules.

## The model's own relative strength points the wrong way

The relative-strength sub-score correlates -0.3562 with the residual among the
qualified group. It is the percentile of the trailing twelve-month return, so it
ranks a company by what it did over a year and not by what it did in the
decline.

The twelve largest residuals among the qualified group, with the sub-scores they
carried into the decline:

| ticker | beta | correction | residual | rebound | rel. strength | new highs |
|---|---|---|---|---|---|---|
| APP | 1.52 | +24.93% | +48.74 | +14.62% | 0.0 | 0.0 |
| SWK | 1.46 | +18.48% | +40.73 | +4.03% | 54.7 | 77.9 |
| CVNA | 1.97 | -0.05% | +34.44 | +9.76% | 14.7 | 42.7 |
| NCLH | 1.72 | +3.09% | +31.58 | +6.13% | 0.0 | 36.2 |
| TDC | 1.00 | +19.68% | +31.12 | +6.18% | 72.4 | 51.5 |
| DLTR | 0.83 | +18.74% | +26.13 | +7.66% | 74.7 | 69.3 |
| BOX | 0.48 | +24.44% | +23.64 | +6.58% | 36.6 | 95.1 |
| TOST | 1.27 | +3.87% | +21.68 | +10.34% | 10.1 | 60.2 |
| MGNI | 1.39 | -0.24% | +20.50 | +9.28% | 72.5 | 87.6 |
| UPST | 2.69 | -34.37% | +17.02 | +12.26% | 0.0 | 5.3 |
| CBOE | -0.18 | +28.58% | +12.21 | -1.84% | 48.3 | 58.9 |
| AYA (TSX) | 2.49 | -35.98% | +10.69 | +28.92% | 94.7 | 84.3 |

The largest residual in the sample carries 0.0 on relative strength and 0.0 on
new highs. This is a methods record and not a recommendation to buy or sell any
of them. The factor change this implies is recorded against v1.3 and is not
part of this note.

## Limitations

One correction, of 11.46%, with 14.8% of its variance attributable to sector and
its losses concentrated in one of them. It does not resemble 2020, 2022, or a
decline driven by trade policy, and no claim here extends to those.

The price history in this repository begins on 9 June 2025, so no earlier
correction can be measured with it. That is a hard limit and not a choice.

The qualified group is 69 companies and the result for it rests on a single
cross-sectional correlation in a single episode. It is an observation. The
defensible statement is that in this correction, among the companies passing the
fundamental criteria, beta-adjusted resistance correlated +0.42 with
institutional sponsorship and with nothing else measured. Anything stronger than
that is not supported by what is here.

Collection gaps exist in the price history: 17 days in July 2026 and two
part-weeks in August 2026.

## References

Daniel, K. and Moskowitz, T. J. (2016), Momentum crashes, Journal of Financial
Economics 122(2), 221-247.

Frazzini, A. and Pedersen, L. H. (2014), Betting against beta, Journal of
Financial Economics 111(1), 1-25.

Novy-Marx, R. (2014), Understanding defensive equity, NBER working paper 20591.

Moskowitz, T. J. and Grinblatt, M. (1999), Do industries explain momentum?, The
Journal of Finance 54(4).
