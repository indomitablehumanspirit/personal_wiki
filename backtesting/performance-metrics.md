---
type: concept
tags: [performance-metrics, backtesting, trading-systems]
---

# Performance Metrics for Trading Systems

How you measure performance shapes everything: what gets optimized, what gets selected, and ultimately whether your system is genuinely profitable or an illusion. According to [[testing-and-tuning-market-trading-systems]], most industry-standard performance reporting practices are statistically flawed, and several are actively misleading.

## Log Returns: The Correct Unit

**Never use percent returns for statistical analysis.** Percent returns are asymmetric in a way that compounds into large errors over many trades.

The problem: a gain of 10% followed by a loss of 10% does not return to the starting point. You end at 99 (100 → 110 → 99). Over a sequence of trades, this asymmetry causes even a worthless system to appear to generate positive net return.

**The correct approach:** Convert all prices to their natural logarithm, then compute returns as differences of log prices.

```
return = log(price_exit) - log(price_entry)
```

Log returns are symmetric: a gain of 0.095 (log units) followed by a loss of 0.095 returns exactly to the starting point. Log returns also have the nice property that smallish values are approximately equal to percent returns (a 1% move maps to 0.00995 log units ≈ 0.995%).

All performance metrics discussed below should be computed on log returns.

## The Percent Wins Fallacy

Win rate (fraction of trades that are profitable) is one of the most commonly cited statistics in trading and one of the most meaningless in isolation. The expected return per trade is:

```
E[return] = Win_size × P(win) - Loss_size × P(loss)
```

Win rate and expected return are inextricably linked to win/loss sizes. For a random-walk market:
- 1-point profit target, 9-point stop: wins 90% of the time, net expected return = 0
- 9-point profit target, 1-point stop: wins 10% of the time, net expected return = 0

A system with 90% win rate is not necessarily better than one with 10% win rate. You must know both sides of the equation. Separately quoting win rate or win/loss ratio without the other is not informative.

## Bar-by-Bar vs. Completed Trade Returns

**Completed trade returns are problematic for statistical analysis.** Using the net return of each complete trade (open to close) as your unit of analysis introduces serious distortions:

1. **Information loss:** Internal market movement during a trade is discarded. Two trades with identical net outcomes but completely different internal paths are treated as the same observation.

2. **Data reduction:** If average trade duration is 50 bars, your dataset shrinks by a factor of 50. The difference between 10 data points and 500 data points is enormous for statistical analysis.

3. **Metric inflation:** Profit factor computed on completed trades can be *infinite* for a system that is essentially breakeven at the bar level. Example: two trades, each with 101 bar-level wins and 100 bar-level losses. Net profit per trade = +1. Zero completed losing trades → profit factor = ∞. Bar-level profit factor = 1.01 (essentially worthless). The trade-level figure is completely misleading.

4. **Sharpe ratio inflation:** Similarly, computing Sharpe on trade returns discards the within-trade volatility, making the system appear more consistent than it is.

**Recommendation:** For all internal research and statistical testing, use bar-by-bar returns. Use completed-trade figures only for external presentation where conventional reporting is required.

## Profit Factor

Masters' preferred optimization criterion and performance measure.

```
Profit Factor = Sum of winning bar returns / Sum of losing bar returns (absolute values)
```

Values > 1 mean the system makes more than it loses. A profit factor of 1.5 means for every $1 lost, $1.50 is won.

**Why Masters prefers it over mean return and Sharpe ratio:**
- Favors consistent, reliable performance over high-variance performance
- Shows the smallest training bias (IS-to-OOS degradation) in experiments — mean return shows the largest
- Does not require knowing or estimating a risk-free rate
- Naturally accounts for the magnitude of both wins and losses

## Mean Return

The average return per bar (or per trade). Simple and intuitive, but:
- Doesn't account for risk (variance/drawdown)
- Shows the highest training bias of the three main criteria
- A system that is occasionally right with huge wins and frequently wrong with small losses can have an attractive mean return but extreme variance

## Sharpe Ratio

```
Sharpe = Mean return / Standard deviation of returns
```

Better than mean return because it penalizes variance. Intermediate training bias between mean return and profit factor. However:
- The denominator includes both "bad" and "good" volatility (large wins inflate the denominator just as losses do)
- The distribution of trading returns is often not normal, which is an assumption behind classical Sharpe ratio interpretation
- When computed on completed-trade returns, the Sharpe ratio is inflated because within-trade volatility is hidden

## Maximum Drawdown

The peak-to-trough equity loss over any period. Widely used but has a significant statistical property that is poorly understood: maximum drawdown computed on a historical sample is a biased underestimate of the drawdown likely to occur in the future. A system's actual future drawdown will almost certainly exceed any historical drawdown, for the simple reason that the future is longer than the sample period used to compute it.

Proper treatment requires bounding future drawdown, not just reporting historical drawdown. See [[bootstrap-confidence-intervals]].

## The Information Hierarchy

From most to least informative for internal research:

1. **Bar-by-bar returns during open positions** — finest granularity, enables most statistical tests
2. **All bars including flat periods** — same as above plus information about how often the system is in the market
3. **Fixed-block pooled returns** — e.g., weekly or monthly sums; dilutes extreme individual bars, reduces data quantity
4. **Completed trade returns** — least information, most commonly reported publicly; not recommended for internal research

## See Also

- [[overfitting]] — how training bias depends on the optimization criterion
- [[bootstrap-confidence-intervals]] — bounding future returns and drawdown
- [[walkforward-analysis]] — the framework for obtaining OOS performance estimates
- [[data-snooping]] — why IS performance cannot be used for system comparison
