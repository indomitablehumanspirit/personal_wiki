---
type: concept
tags: [statistical-testing, bootstrap, confidence-intervals, drawdown]
---

# Bootstrap Confidence Intervals

Bootstrap confidence intervals provide statistically rigorous bounds on future trading system performance — answering not just "did this system make money?" but "how much can we expect it to make, and with what confidence?" This is essential because an OOS performance figure, even an unbiased one, is just one realization of a random process. A system with a positive mean return might still have a 30% chance of losing money over the next year.

According to [[testing-and-tuning-market-trading-systems]], most traders who report performance statistics focus entirely on point estimates (mean return, Sharpe ratio). Confidence intervals and bounds are far more useful because they communicate what we *don't* know as well as what we do.

## The Bootstrap Principle

Given a sample of n OOS returns, we cannot know the true underlying return distribution. The bootstrap treats the sample itself as a proxy for the population and generates many synthetic datasets by sampling from the observed returns *with replacement*. Each bootstrap sample is the same size as the original sample. By repeating this thousands of times and computing a statistic on each replicate, we get a distribution of that statistic — from which we can extract confidence intervals.

Key insight: we are sampling from the OOS observations, *not* from a parametric distribution. Bootstrap tests make far fewer assumptions than parametric tests and handle heavy-tailed, skewed trading return distributions well.

## Methods: Pivot, Percentile, and BCa

**Percentile method (naive):** Sort the bootstrap statistics; use the α/2 and 1-α/2 quantiles as the CI endpoints. Simple but biased when the statistic is asymmetric.

**Pivot method:** Adjusts for the bias between the bootstrap distribution and the true sampling distribution. Better than percentile in many cases.

**BCa (Bias-Corrected and Accelerated) bootstrap:** The preferred method. Corrects for both bias and skewness in the bootstrap distribution. Produces intervals with the most accurate coverage probability. Requires computing an acceleration constant from the data (via jackknife) in addition to the bias correction. More computationally intensive but substantially more reliable, especially with small samples or skewed distributions.

Masters recommends BCa as the default for trading system evaluation.

## Lower Bound on Mean Future Returns

The most practically important application: compute a lower confidence bound on the system's expected mean return. This answers: "What is the worst mean return we should realistically expect?"

If the lower bound is positive, there is high confidence the system will be profitable. If it is negative or near zero, the system may not be ready to trade regardless of how good the point estimate looks.

The procedure:
1. Collect n OOS bar returns from walkforward
2. Bootstrap many samples of size n (with replacement)
3. Compute mean return on each sample
4. Apply BCa adjustment to find the lower bound at the desired confidence level
5. Report: "With 95% confidence, the expected mean return is at least X%"

**Bootstrapping ratios requires special care.** Statistics like Sharpe ratio and profit factor are ratios. The bootstrap distribution of a ratio is often highly skewed and poorly behaved when the denominator can approach zero. Masters warns that bootstrapping ratios directly can give seriously misleading results. Prefer working with the numerator and denominator separately or use a large enough sample to ensure the denominator is reliably nonzero.

## Upper Bound on Drawdown

This is the inverse problem: compute an upper confidence bound on future maximum drawdown.

The naive method — reporting the observed maximum drawdown from OOS returns as the expected future drawdown — is deeply flawed. Historical maximum drawdown almost certainly *underestimates* future drawdown. Several reasons:

1. Observed maximum drawdown is the worst outcome in a finite sample; the future will contain more samples
2. The future period of interest (e.g., the next year) may start at an unlucky time in the return sequence
3. Returns sampled without replacement in a bootstrap don't represent future sequential realization correctly

**The correct approach:**
1. Specify the future time period of interest (e.g., n_trades = 252 trading days)
2. Bootstrap many samples of size n from the OOS returns (with replacement)
3. For each bootstrap sample, simulate the maximum drawdown over n_trades randomly drawn trades
4. Apply a confidence level to get the upper bound

At confidence level 0.8, the computed bound will overestimate the true drawdown probability slightly — but this conservatism is appropriate when managing downside risk.

**The difference between methods is dramatic:** In experiments with small OOS samples and rare event probabilities, the naive method underestimates catastrophic drawdown probability by up to 13.65× compared to the correct bootstrap method.

## Confidence Level Interpretation

A 90% upper bound on drawdown means: "With 90% confidence, the maximum drawdown over the next year will not exceed X%." There is a 10% chance it will be worse. The choice of confidence level involves a trade-off:

- Higher confidence → more conservative (larger) bound → may appear discouraging but is safer
- Lower confidence → tighter bound → may cause false comfort

Masters shows empirically that moving from 50% to 80% confidence has surprisingly low cost — the bound doesn't increase dramatically, but the confidence in its validity increases substantially.

## What This Tells You About System Readiness

A complete picture requires:
1. A positive (ideally well-positive) lower bound on mean return → evidence of genuine positive expectation
2. An acceptable upper bound on drawdown → risk is within tolerances

A system can pass the permutation test (genuine ability exists) but fail the confidence interval test (expected return is too small relative to risk). Both conditions must be met before trading live capital.

## Relationship to Other Tests

| Test | Question Answered |
|---|---|
| [[Permutation tests]] | Is there any genuine skill at all? |
| Bootstrap lower bound on return | What is the minimum expected profit? |
| Bootstrap upper bound on drawdown | What is the worst expected loss? |
| Parametric hypothesis test | Is mean return significantly positive? (assumes normality) |

Bootstrap and permutation tests are complementary. [[Permutation tests]] answer whether the system is real; bootstrap CI answers how good (or bad) it is likely to be in practice.

## See Also

- [[permutation-tests]] — establishing whether the system has genuine ability
- [[performance-metrics]] — the statistics being bounded
- [[walkforward-analysis]] — the OOS framework that produces the returns used here
