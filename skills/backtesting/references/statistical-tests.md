# Statistical Tests: Permutation, CSCV, Bootstrap, Snooping

## Data Snooping / Selection Bias

Using the same data to discover and validate a system makes the result biased. Best of N worthless systems always looks good.

`P(at least one false positive) = 1 - (1 - α)^N`: at α=0.05, N=20 → ~64%; N=100 → ~99.4%.

Forms: explicit selection (try many, keep best); implicit selection (iterative tweak-and-rerun); lookback contamination (starting parameters chosen from prior knowledge of this history); historical awareness (unavoidable, acknowledge it).

Remedy: each layer of optimization/selection gets its own OOS layer (see nested walkforward). You only get one pure holdout; once used it is contaminated.

## Permutation Tests

Shuffling price changes destroys temporal predictive structure, so a system with no real edge has expected zero performance on shuffled data. Repeating the process on many shuffles builds a null distribution.

```
p = (k + 1) / (m + 1)    k = permuted runs >= original, m = number of permutations
```

Use m ≥ 100, preferably 1000+. For p = 0.05 with m = 999, at most 49 permuted results may match or beat the original.

### Three uses

1. **Fully specified system (no optimization):** permute only the OOS price changes. Exclude the pre-OOS warm-up bars; their returns are not in the performance measure, and unusual early bars would contaminate permuted runs but not the original.
2. **Testing the training process (most important):** repeat the *entire* training/optimization on permuted data. Legitimate system: good on real, poor on shuffled → small p. Overfit system: noise is equally available in shuffled data → p near 0.5. The only test that directly diagnoses overfitting this way.
3. **Walkforward model factory:** run the full walkforward on original data; for each permutation shuffle only OOS price changes across folds (never the first training fold), rerun the walkforward, record OOS performance, compute p.

If p > 0.05, be suspicious of the specification and optimizer. It does not automatically disqualify (data may be thin), but check for excess parameters.

### Selection-bias correction (multiple candidates)

A solo p-value is valid only for one pre-specified candidate. For many candidates:

```
for each permutation:
    shuffle target
    compute criterion for ALL candidates
    record the BEST criterion across candidates
for each candidate:
    unbiased p = fraction of permutations where
                 (best criterion across all) >= (candidate's original criterion)
```

Exact for the best candidate; conservative (upper bound) for the rest. Small value = strong evidence; large value for a lower-ranked candidate is not evidence against it.

### Permutation variants

- **Simple shuffle:** destroys all temporal structure; fine for direction prediction.
- **Block / offset permutation:** preserves short-term autocorrelation; use for systems sensitive to it or multiple correlated markets.
- **Transfer-entropy screening:** never shuffle the dependent variable Y (destroys Y's own history); shuffle each candidate X independently.

### Return partitioning

Decompose total return into a luck component (market drift while the system happened to be exposed) and a timing-skill component. Reveals whether a profitable system is merely long in a bull market.

## CSCV and Probability of Backtest Overfitting (PBO)

Bailey, Borwein, López de Prado, Zhu. Estimates how often the best IS competitor underperforms the OOS median.

1. Split data into S subsets (S even).
2. For each of C(S, S/2) partitions into IS/OOS halves: find the best IS competitor; check whether its OOS performance beats the median OOS across competitors.
3. PBO = fraction of partitions where the best IS performer is at or below the OOS median.

PBO ≈ 0: best IS generalizes. PBO ≈ 0.5: IS and OOS uncorrelated, overfit or no real relationship. S=8 → 70 partitions; S=16 → 12,870.

Conditions: the criterion must truly capture predictive ability, and the competitor set must be representative (deliberately adding useless competitors inflates the median and makes the test anti-conservative).

## Bootstrap Confidence Intervals

Resample the n OOS returns with replacement (size n), compute the statistic, repeat thousands of times. Methods: percentile (naive, biased for asymmetric stats), pivot, **BCa** (bias-corrected and accelerated, jackknife acceleration constant). **Default to BCa.**

### Lower bound on mean future return

1. Collect n OOS bar returns from walkforward.
2. Bootstrap many size-n samples; compute the mean of each.
3. BCa-adjust to get the lower bound at the chosen confidence.
4. Report "with 95% confidence, expected mean return ≥ X."

Positive bound = confidence in profitability. Near zero or negative = not ready regardless of the point estimate.

**Ratios (Sharpe, profit factor):** bootstrap distribution is skewed and unstable when the denominator can approach zero. Bootstrap numerator and denominator separately, or use a very large sample.

### Upper bound on drawdown

Historical max drawdown underestimates future drawdown (finite sample; future may start at an unlucky point; future is longer than the sample).

1. Choose the horizon (e.g. 252 trades).
2. Bootstrap samples of that many returns with replacement.
3. Compute max drawdown for each simulated sequence.
4. Take the upper quantile at the chosen confidence.

The naive method underestimated catastrophic-drawdown probability by up to 13.65× in Masters' small-sample experiments. Moving from 50% to 80% confidence raises the bound only modestly, so conservatism is cheap.

### Readiness check

| Test | Answers |
|---|---|
| Permutation | Is there any genuine skill? |
| Bootstrap lower bound on mean | What is the minimum expected profit? |
| Bootstrap upper bound on drawdown | What is the worst expected loss? |
| Parametric test | Is mean significantly > 0? (assumes normality; heavy tails break it) |

A system can pass permutation but fail the CI test (edge too small for the risk). Require both.
