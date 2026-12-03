---
type: concept
tags: [indicators, stationarity, backtesting, pre-optimization]
---

# Stationarity of Indicators and Markets

Stationarity, loosely defined, is the degree to which the statistical properties of a time series remain constant over time. When we build a trading system from historical data, we are implicitly assuming the patterns we found will persist into the near future. Stationarity is what makes this assumption defensible.

According to [[testing-and-tuning-market-trading-systems]], markets are always nonstationary. The question is not whether nonstationarity exists but whether it is severe enough to destroy the predictive power of our system.

## Why Nonstationarity Is Dangerous

A trading system developed under one market condition will tend to perform well only while that condition persists. If an indicator spends extended periods at extreme values — far from its "normal" range — models trained on more typical conditions will shut down, make wrong predictions, or produce losses during those periods.

The trap: a backtest equity curve that looks smooth overall may be entirely driven by performance during one favorable regime. If recent performance has deteriorated but historical performance was strong, this is a warning sign that the favorable regime has ended.

## The Gap Analysis Test (STATN)

Rather than formal statistical tests for nonstationarity (which will always find significant results in financial data — we already know they're nonstationary), Masters uses a practical gap analysis. The principle:

1. Compute the indicator across the full history
2. Find the median value
3. At each bar, note whether the indicator is above or below the median
4. Count how long it stays on the same side (a "gap") before flipping
5. Tally the distribution of gap lengths

For an indicator that is well-behaved, gaps should be short and roughly random. Extended gaps (hundreds of bars on the same side of the median) indicate dangerous slow wandering that will impair model performance for extended periods.

**Example from Masters (S&P 100 index, 100-bar lookback):**

Raw trend indicator: 3 gaps longer than 256 consecutive bars (over 2 years above or below median). Raw volatility: 6 gaps longer than 512 consecutive bars (over 4 years!). Indicators this nonstationary are nearly unusable in predictive models.

## Remedies: Oscillating an Indicator

The most common and effective fix is to subtract a lagged value of the indicator:

**Method 1 (strongest):** Subtract the indicator's own value from N bars ago (where N = the indicator's lookback):
```
oscillated = indicator(t) - indicator(t - lookback)
```
This converts a slow-wandering level indicator into a fast-oscillating difference. It induces strong stationarity but discards information about the absolute level.

**Method 2 (compromise):** Subtract a longer-term version of the same indicator:
```
oscillated = indicator_short(t) - indicator_long(t)
```
By adjusting the long lookback, you control the stationarity–information tradeoff. Longer long-term lookback → more of the absolute level preserved → less stationarity improvement.

After oscillation, the OEX trend example above drops from 3 gaps >256 bars to just 1.

## Extreme Stationarity Induction

For the strongest possible stationarity, compute the indicator relative to a rolling window of recent values:

**For central tendency:**
```
z_scored = (indicator(t) - median of recent W values) / IQR of recent W values
```
Use median and interquartile range rather than mean and standard deviation when the indicator has occasional extreme values. A short window W produces very strong stationarity at the cost of losing all information about absolute level.

**For variance:** Divide by a rolling standard deviation or IQR. This normalizes not just the level but the scale of the indicator's fluctuations.

The trade-off with a short window is that the resulting indicator tells you very little about whether the market is "actually high" or "actually volatile" — it only tells you whether it is high or volatile *relative to recent history*. In Masters' experience, this relative value usually carries more predictive information than the absolute value, and it nearly always has better stationarity.

## Entropy as an Information Measure

Beyond stationarity, Masters introduces relative entropy (Kullback-Leibler divergence) as a measure of how much information an indicator actually carries for predicting the target. An indicator with high entropy — where each value maps to roughly the same range of target outcomes — carries little predictive information. An indicator with low relative entropy has sharper, more concentrated target distributions conditioned on each of its values.

The entropy framework motivates the "tail-only cleaning" approach: rather than transforming all values of an indicator, focus transformations on the tails where indicator values are rare and the resulting target distributions are unreliable. This preserves more of the indicator's natural character in the bulk of its range while preventing tail outliers from degrading model quality.

## Nonstationarity vs. Overfitting

These are often confused because both cause OOS performance degradation:

- **Overfitting:** System never had genuine power — it learned noise that doesn't repeat
- **Nonstationarity:** System had genuine power in one regime but the regime changed

The STATN gap analysis addresses nonstationarity before optimization begins — it tells you whether your indicators are stable enough to build models on. Detecting overfitting after optimization requires [[permutation-tests]] and [[walkforward-analysis]].

## Practical Implications for System Design

- Always visually inspect plots of your candidate indicators before training any model. Slow wandering is often obvious by eye.
- Prefer oscillated (differenced) indicators over raw level indicators as model inputs
- Consider rolling z-scoring if you need maximum stationarity and can tolerate losing absolute level information
- When interpreting OOS deterioration, ask whether the indicator's properties have shifted — run STATN on recent data and compare to the full-history result
- Multiple trading systems with complementary behavior under different regimes can be combined via nested walkforward to reduce regime-change risk

## See Also

- [[walkforward-analysis]] — testing robustness against nonstationarity by varying OOS period length
- [[overfitting]] — the other cause of OOS degradation
- [[performance-metrics]] — how nonstationarity affects which metrics to trust
