---
type: concept
tags: [backtesting, overfitting, model-development, statistical-testing]
---

# Overfitting

Overfitting occurs when a trading system or predictive model has learned random noise patterns in historical data in addition to (or instead of) genuine market patterns. Because noise does not repeat by definition, the "patterns" learned from noise will be useless or destructive when the system trades live.

Overfitting is the central failure mode in quantitative trading system development. Systems that overfit show spectacular in-sample performance and consistently disappointing live performance.

## Why It Happens

Every historical price series contains two components:
1. **Genuine patterns** — repeatable structures that reflect actual market behavior (momentum, mean reversion, volatility clustering, etc.)
2. **Noise** — random variation that will never recur in exactly the same form

A model complex enough to learn both components will. The optimization process cannot distinguish the two; it simply minimizes in-sample error. With enough parameters, any set of training data can be fit perfectly — and the model will be worthless out-of-sample.

Specific causes include:
- Too many optimizable parameters relative to available data
- Trying many indicator combinations and keeping the best (see [[data-snooping]])
- Long lookback periods relative to the amount of historical data
- Re-running optimization until results look satisfactory

## Detection

**In-sample vs. out-of-sample gap (training bias):** The difference between IS and OOS performance. A large gap is the signature of overfitting. According to [[testing-and-tuning-market-trading-systems]], profit factor shows the smallest training bias; mean return shows the largest.

**[[Permutation tests]]:** The most powerful diagnostic. Train the system on many randomly shuffled versions of the market history. An overfitted system will perform nearly as well on shuffled data as on real data — because it is learning noise, which is equally available in shuffled form. A legitimate system will show clearly superior performance on the real data.

**CSCV (Combinatorially Symmetric Cross-Validation):** A more context-sensitive OOS test that estimates the probability that the best in-sample performer will underperform the median out-of-sample. Originally developed by Bailey, Borwein, Lopez de Prado, and Zhu ("The Probability of Backtest Overfitting"), and described with full implementation in [[data-mining-algorithms-in-cpp]].

The algorithm:
1. Split the dataset into S subsets (S must be even)
2. For each of the C(S, S/2) possible ways to partition subsets into IS and OOS halves:
   - Find the best-performing competitor in-sample
   - Check whether its OOS performance exceeds the median OOS performance across all competitors
3. Count the fraction of partitions in which the best IS performer falls at or below the OOS median

This fraction is an estimate of the **probability of backtest overfitting (PBO)**. A PBO near 0 means the best in-sample performer consistently generalizes; a PBO near 0.5 means IS and OOS performance are effectively uncorrelated — a clear signal of overfitting or no genuine predictive relationship.

CSCV is more demanding than a single IS/OOS split and more balanced than standard cross-validation (each partition has equal IS and OOS size). For S=8 subsets, it evaluates C(8,4)=70 partitions. For S=16, it evaluates 12,870 partitions.

**Two conditions for CSCV to work:** (1) the relationship criterion must genuinely capture predictive ability; (2) the set of competitors should be reasonably representative of the application — deliberately including useless competitors inflates the median and makes the test anti-conservative.

**Visual equity curve inspection:** Extended periods of excellent IS performance followed by flat or declining OOS performance. Any IS equity curve that is suspiciously smooth or consistent should trigger skepticism.

## Relationship to Model Complexity

The more parameters a model has, the more capable it is of fitting noise. This creates a fundamental tension:
- A model with too few parameters underfits — it cannot capture genuine patterns
- A model with too many parameters overfits — it captures noise as if it were patterns

Regularization (see [[regularization-and-optimization]]) is the principled way to manage this trade-off: it penalizes model complexity, forcing the optimizer to choose parameters that fit genuine patterns only.

## The Spaghetti-on-the-Wall Approach

Trying many different trading system ideas and keeping the best is often scorned but is actually legitimate — provided the selection is made on OOS performance, not IS performance. Choosing the best of N systems based on IS results is pure [[data-snooping]]. Choosing based on OOS results from [[walkforward-analysis]] is valid.

The correct approach:
1. Generate many candidate systems
2. Run each through walkforward to get OOS performance
3. Select based on OOS performance
4. Validate the *selection process itself* with nested walkforward (see [[walkforward-analysis]])

## The Training Bias Comparison

Masters ran experiments across different optimization criteria. With identical training data and a genuinely profitable system, the IS-to-OOS performance ratio (training bias) differs by criterion:

| Criterion | Training Bias | Notes |
|---|---|---|
| Mean return per bar | Highest | Doesn't penalize inconsistency |
| Sharpe ratio | Medium | Penalizes volatility, more resistant |
| Profit factor | Lowest | Masters' preferred criterion |

Profit factor (sum of winning bar returns / sum of losing bar returns) favors consistent, reliable returns. This makes it harder for noise to inflate IS performance.

## Overfitting vs. Nonstationarity

Overfitting and [[stationarity]] problems can look identical in OOS performance degradation. The distinction:
- **Overfitting:** the system learned noise, so it *never* had predictive power even on fresh data from the same regime
- **Nonstationarity:** the system had genuine predictive power for a past regime that no longer exists

In practice both operate simultaneously. Walkforward with short test periods (frequent retraining) reduces nonstationarity exposure but doesn't fix overfitting. Regularization and permutation testing address overfitting directly.

## See Also

- [[data-snooping]] — selection bias as a specific overfitting pathway
- [[regularization-and-optimization]] — controlling model complexity
- [[permutation-tests]] — detecting overfitting statistically
- [[walkforward-analysis]] — measuring the IS/OOS gap
- [[stationarity]] — the nonstationarity failure mode
