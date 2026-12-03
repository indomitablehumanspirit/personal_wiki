---
type: concept
tags: [information-theory, statistics, feature-selection, data-mining]
---

# Mutual Information

Mutual information (MI) is an information-theoretic measure of the statistical dependence between two random variables. Unlike Pearson correlation, MI captures *any* form of dependence — linear, nonlinear, non-monotonic — making it a more general relationship criterion for data mining.

## Foundation: Entropy

Mutual information is built on Shannon entropy, which measures the expected information content of a random variable:

```
H(X) = −Σ p(x) · log p(x)
```

Entropy is maximized when all outcomes are equally likely (uniform distribution) and is zero when the outcome is certain. A variable's entropy measures how much uncertainty it carries.

For a continuous variable, entropy requires discretization (binning or partitioning). The choice of partition affects sensitivity; too fine a partition introduces noise, too coarse loses resolution. Adaptive partitioning methods exist to optimize this trade-off.

## Mutual Information

Mutual information between X and Y measures how much knowing X reduces uncertainty about Y (and vice versa, since it is symmetric):

```
I(X;Y) = H(X) + H(Y) − H(X,Y)
         = H(X) − H(X|Y)
         = H(Y) − H(Y|X)
```

Where H(X,Y) is the joint entropy and H(X|Y) is the conditional entropy. MI is always non-negative; it is zero if and only if X and Y are statistically independent.

## Asymmetric Variants

Two asymmetric extensions of MI are more interpretable for directed relationships:

**Uncertainty reduction** — the fraction of Y's entropy that is removed by knowing X:

```
UR(Y|X) = [H(Y) − H(Y|X)] / H(Y) = I(X;Y) / H(Y)
```

This normalizes MI by the total uncertainty in Y, giving a 0–1 measure of how much knowing X shrinks uncertainty about Y. It is not symmetric: UR(Y|X) ≠ UR(X|Y) in general. According to [[data-mining-algorithms-in-cpp]], this is among the most useful practical variants.

**[[Transfer entropy]]** — extends the asymmetric idea to time series, measuring how much X's *history* helps predict Y's *future* beyond what Y's own history provides. This is the full causality-sensitive version.

## Fano's Bound

For a classification problem, given a predictor X and class label Y with K classes, Fano's inequality establishes an upper bound on classification accuracy:

```
Probability of error ≥ [H(Y|X) − 1] / log(K−1)    (when H(Y|X) > 1)
```

This is valuable before building a model: if the mutual information between your candidate predictors and the class label is low, the upper bound on accuracy is low regardless of which classifier is used. Fano's bound screens out situations that are mathematically hopeless.

Masters also uses an extended version of Fano's bound to set upper limits on predictor performance, providing a theoretical ceiling to compare candidate screening scores against.

## MI as a Screening Criterion

MI is used in [[feature-selection]] as a relationship criterion because it detects nonlinear relationships that correlation would miss. The trade-off relative to correlation:

| Property | Pearson r | Spearman rho | Mutual Information |
|---|---|---|---|
| Linear relationships | Excellent | Good | Good |
| Monotonic nonlinear | Misses | Good | Good |
| Non-monotonic | Misses | Misses | Good |
| Outlier robustness | Poor | Excellent | Moderate |
| Speed | Fast | Fast | Moderate |
| Continuous data | Direct | Rank transform | Requires binning |

For continuous variables, MI estimation requires partitioning the joint space. Two methods from [[data-mining-algorithms-in-cpp]]:
- **Parzen window (kernel density)**: smooths the joint density; more accurate for smooth distributions
- **Adaptive partitioning**: adjusts bin boundaries to equalize occupancy; more robust for irregular distributions

## Confusion Matrices and MI

MI can be computed directly from a confusion matrix (predicted vs. actual class) as a summary of classifier quality. This gives a single scalar that captures the full structure of classification performance, unlike accuracy alone, which ignores class imbalance and off-diagonal patterns.

## Limitations

- **Discretization sensitivity**: continuous MI estimates depend on binning choices. Different partitions can give materially different scores.
- **Sample size requirements**: reliable MI estimation requires enough data to populate joint probability bins. Sparse high-dimensional spaces produce unreliable estimates — this is part of why transfer entropy is limited to short histories.
- **No sign**: MI cannot distinguish positive from negative relationships. A perfectly anti-correlated pair has the same MI as a perfectly correlated pair.

## See Also

- [[transfer-entropy]] — directional, causality-sensitive extension for time series
- [[feature-selection]] — MI used as a screening criterion; Relevance Minus Redundancy algorithm
- [[data-mining-algorithms-in-cpp]] — source; Chapter 1 covers theory and estimation algorithms
