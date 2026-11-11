# GVZ Rule of 16: Daily IV Walls for Gold Futures

## 1. Research question and conclusion

Can daily price boundaries derived from GVZ help identify mean-reversion opportunities in COMEX gold futures (GC)?

This project tests how often GC stays inside these boundaries, closes back inside after a breach, and behaves differently across volatility regimes.

**The tested specifications did not establish a convincing trading edge.** Lower-wall breaches had a modestly higher-than-50% inside-close rate, but deeper excursions were associated with lower inside-close probabilities. Two volatility classifiers did not reveal a consistent low-volatility advantage. The project ends at this exploratory stage, without a strategy backtest or further parameter searches.

This is a negative research finding, not proof that all IV-based strategies are unprofitable.

## 2. Data and preparation

### 2.1. Sources and coverage

| Dataset | Source | Use |
| --- | --- | --- |
| GC continuous daily OHLC | User-supplied historical CSV, starting in 1975 | Session prices and previous-close reference |
| GVZ daily close | [FRED: GVZCLS](https://fred.stlouisfed.org/series/GVZCLS), sourced from Cboe | Last available implied-volatility reading |

The working GC sample covers **2008-06-03 to 2025-10-14**, with **4,375 rows**. The first row provides a previous-close reference; **4,374 sessions** have the inputs required for IV-wall analysis.

GVZ is a 30-day implied-volatility measure based on GLD options, not GC options. Applying it to next-session GC movements is a proxy assumption.

### 2.2. Cleaning and alignment

- Remove GC `symbol` and `volume`; standardize column names and use a datetime index named `date`.
- Check missing values, duplicate records and dates, and inconsistent OHLC prices.
- Retain the equal-OHLC record on **2013-08-30**, with a visible quality flag.
- Preserve missing source GVZ values. For matching, exclude empty GVZ observations and use `merge_asof` with `direction="backward"` and `allow_exact_matches=False`.
- Keep `gvz_date` so the date of each selected reading remains visible.

For GC on date T, the match is the latest non-missing GVZ with a date strictly before T. Calendars need not match exactly. The date-based rule avoids using the same day's GVZ close, conditional on the GC dates representing the intended trading sessions. Session timestamp conventions still need independent confirmation.

## 3. IV-wall construction

### 3.1. Rule of 16

The divisor 16 approximates sqrt(252), converting annual volatility to a one-session scale.

```python
daily_iv_pct = gvz / 16
expected_move = previous_gc_close * daily_iv_pct / 100
iv_high = previous_gc_close + expected_move
iv_low = previous_gc_close - expected_move
```

The center is the preceding available GC close. This includes overnight and weekend gaps in movements measured from that center. Both walls stay fixed throughout the session.

### 3.2. Session categories

| Category | Definition |
| --- | --- |
| Inside all day | Low >= lower wall and High <= upper wall |
| Breached, closed inside | At least one strict breach, followed by a Close inside the full range |
| Closed outside | Close above the upper wall or below the lower wall |

The categories are mutually exclusive and cover all eligible sessions. A touch alone is not a breach. Opening outside is recorded separately rather than treated as another outcome category.

## 4. Full-sample results

### 4.1. Containment and closing outcomes

| Outcome | Sessions | Share |
| --- | ---: | ---: |
| Inside all day | 2,269 | 51.87% |
| Breached, closed inside | 1,111 | 25.40% |
| Closed outside | 994 | 22.73% |
| **Total** | **4,374** | **100.00%** |

**98.38%** of sessions opened inside the walls. Among sessions breaching at least one wall, **52.78%** closed inside the range.

### 4.2. Excursion depth

Excursion is the maximum distance beyond a wall, divided by `expected_move`:

```python
lower_excursion = (iv_low - low) / expected_move
upper_excursion = (high - iv_high) / expected_move
```

Only positive excursions count as breaches. An excursion of 0.20 means an additional 20% of the expected one-sided daily move beyond the wall.

| Breached wall | Final outcome | Observations | Median excursion |
| --- | --- | ---: | ---: |
| Lower | Close inside | 578 | 0.197 |
| Lower | Close below lower wall | 459 | 0.812 |
| Upper | Close inside | 563 | 0.195 |
| Upper | Close above upper wall | 535 | 0.729 |

Opposite-wall closes are reported separately in the notebook. Double-breach days can contribute to both directional samples.

Smaller excursions are common among inside-close days. This describes excursion size **given the closing outcome**; it is not the probability of returning after reaching that excursion.

### 4.3. Probability of closing inside after reaching a threshold

For each side and threshold x, include every session whose maximum excursion reached at least x. Include outside closes on either side in the denominator.

| Minimum excursion | Lower-wall breach | Upper-wall breach |
| --- | ---: | ---: |
| Any strict breach | 55.52% | 51.04% |
| 0.20 | 38.57% | 34.67% |
| 0.40 | 22.78% | 24.61% |
| 0.50 | 16.71% | 20.46% |

Inside-close probabilities generally fall as the reached excursion becomes deeper. Threshold zero includes all strict breaches, not touches or tiny excursions only.

## 5. Statistical checks

Use **10,000 circular moving-block bootstrap samples**, with blocks of **20 consecutive observed sessions** and a fixed random seed. Resampling blocks preserves some dependence between nearby sessions. Recalculate conditional rates or rate differences in each sample.

Report pointwise 95% percentile intervals and approximate two-sided centered-bootstrap p-values. Apply **Holm correction within each stated test family**. Do not report tests or intervals for groups with fewer than 30 qualifying observations.

For full-sample threshold tests, the null is a **50% inside-close probability**. Lower-wall breaches overall were significantly above this benchmark; upper-wall breaches overall were not. At threshold 0.20, both directional rates were significantly below 50% under the chosen method.

The 50% benchmark is a chosen reference, not a validated random-market model. Block length and bootstrap assumptions affect inference. These exploratory tests do not establish profitability.

## 6. Volatility-regime analysis

### 6.1. Development split

| Sample | Sessions | Period |
| --- | ---: | --- |
| Development, first 70% | 3,061 | 2008-06-04 to 2020-07-24 |
| Reserved holdout, last 30% | 1,313 | 2020-07-27 to 2025-10-14 |

Regime analysis uses **3,041 development sessions** after a 20-session warm-up. The holdout was not classified or evaluated by regime. Earlier aggregate analysis had already used the full history, so it was not an entirely unseen sample for the project as a whole. No out-of-sample regime claim is made.

### 6.2. Classifiers

1. **20-session return volatility:** standard deviation of close-to-close returns, shifted to use information through T-1. Annualization changes units, not percentile-based labels.
2. **EWMA relative True Range:** True Range divided by previous Close, smoothed with a 5-session half-life and shifted one session.

Both use development-only terciles for low, medium, and high volatility and are compared on identical dates. Cutoffs are fitted across the development period, so development labels are retrospective. The second classifier changes both the input measure and weighting; it does not isolate update speed alone. Low volatility does not necessarily mean a ranging market.

### 6.3. Results

Share of breached sessions closing inside, combining both breach directions:

| Regime | 20-session return volatility | EWMA relative range |
| --- | ---: | ---: |
| Low | 54.93% | 53.28% |
| Medium | 54.45% | 55.91% |
| High | 54.23% | 54.47% |

EWMA changed regimes 261 times versus 210 for the original classifier. More frequent switching did not reveal a consistent low-volatility advantage.

Direct low-minus-high comparisons for the EWMA classifier:

| Breach group | Difference, percentage points | Pointwise 95% interval | Holm-adjusted p-value |
| --- | ---: | --- | ---: |
| Any wall | -1.19 | -6.97 to 4.32 | 0.9843 |
| Lower wall | -6.11 | -14.72 to 2.12 | 0.4731 |
| Upper wall | 2.82 | -5.25 to 10.77 | 0.9843 |

None was significant at 5% under the selected method. This does not prove that regimes are equivalent; the data did not establish these differences.

## 7. Interpretation and limitations

- **Close inside is not an intraday return event.** Daily OHLC cannot show the first return, repeated crossings, or the order of high and low.
- **Conditional closing rates are not strategy win rates.** Entries, stops, targets, execution costs, and trade payoffs were not backtested. Gap openings may skip a proposed entry price.
- **GVZ is a proxy.** A GLD-based 30-day measure is being scaled to next-session GC movements.
- **Data conventions remain a limitation.** GC session dates, Close versus settlement, roll rules, and continuous-contract adjustments were not independently verified.
- **No alternative-wall benchmark was tested.** The study does not establish that GVZ boundaries are better than boundaries based on historical volatility or another width rule.
- **Regime results are exploratory.** Fixed-cutoff bootstrap comparisons do not include cutoff-estimation uncertainty or adjust for every research decision made across the project.
- **The regime hypothesis was about volatility.** Ranging versus trending conditions and gamma-level filters were not tested.

The evidence does not justify presenting the tested setup as a validated mean-reversion strategy. Research is concluded without further tuning or holdout evaluation.

**Tools:** Python, pandas, NumPy, SciPy, Matplotlib, and Seaborn.

From the project folder:

