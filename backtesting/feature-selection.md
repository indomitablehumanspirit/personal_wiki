---
type: concept
tags: [feature-selection, data-mining, statistics, model-development, machine-learning]
---

# Feature Selection

Feature selection is the process of identifying which candidate predictor variables are worth including in a model. In quantitative trading, this is the problem of determining which market signals, indicators, or derived series actually have a relationship with future returns. Getting this right is a prerequisite for building models that generalize rather than [[overfitting|overfit]].

## Why Not Use Everything?

Including irrelevant predictors harms most models:
- Increases the risk of spurious in-sample fits
- Increases model complexity, worsening overfitting
- Can mislead regularization penalties (which assume all included variables matter)
- Inflates compute time for training and inference

The goal of feature selection is to reduce a large candidate set to a smaller set of variables with genuine predictive information, before the expensive model-training step begins.

## Screening Architectures

**Univariate screening** — evaluate each candidate individually against the target. Fastest; misses synergistic pairs (variables that are useless alone but valuable together). Mandatory when candidates number in the thousands.

**Bivariate screening** — evaluate all pairs of candidates jointly against the target. Captures pairwise synergy. Scales as O(n²) in the number of candidates; impractical beyond a few hundred.

**Forward stepwise selection** — greedily add variables one at a time, each time choosing the candidate that most improves the relationship criterion given what's already selected. Risks missing synergistic pairs: if X1 and X2 are only useful together, neither will be selected first, so neither will ever be added.

**Forward selection preserving subsets** — extension: keep the K best candidates at each step (not just the single best) and expand all K at the next step. Reduces the risk of missing synergistic combinations at linear cost growth. Masters recommends this approach.

**Backward stepwise selection** — start with all candidates and iteratively remove the least useful one. Optimal or near-optimal but only practical when the full candidate set is small enough to evaluate jointly.

## Relationship Criteria

What counts as a "relationship" depends on the chosen criterion. From weakest to most general:

**Pearson r** — linear correlation. Fast. Misses all nonlinearity. Sensitive to outliers.

**Spearman rho** — rank correlation. Captures monotonic relationships. Robust to outliers. Misses non-monotonic relationships.

**Nonlinearity accommodation** — binning or ranking transformations applied before correlation allow otherwise linear measures to detect some nonlinear relationships at modest cost.

**Chi-square / Cramer's V** — for categorical variables or discretized continuous variables. Standard measure of association in contingency tables.

**[[Mutual information]]** — captures any statistical dependence. Model-free. Requires binning for continuous variables; sensitive to bin choice. Catches nonlinear, non-monotonic relationships that all correlation measures miss.

## Significance Testing for Screening

A screening criterion score is meaningless without knowing whether it could arise by chance. Two approaches from [[data-mining-algorithms-in-cpp]]:

**Solo permutation test** — standard p-value for a single candidate. Shuffle the target variable, recompute the criterion, repeat. The fraction of shuffled results that meet or exceed the original score is the p-value.

**Selection-bias-corrected (unbiased) permutation test** — when testing many candidates simultaneously, the solo p-value is invalid: some worthless candidate will achieve a small solo p-value by luck alone. The corrected algorithm tracks the *maximum criterion across all candidates* on each shuffled run. For each candidate, the unbiased p-value is the fraction of shuffled runs in which *any* candidate (not just that one) achieved a criterion at least as high. This provides a conservative but valid p-value that accounts for multiple comparisons. See [[permutation-tests]].

## Relevance Minus Redundancy (RMR)

A mutual-information-based stepwise algorithm that addresses the weakness of naive forward selection: it not only maximizes relevance (MI between candidate and target) but also penalizes redundancy (MI between candidate and already-selected variables).

At each step, select the candidate that maximizes:

```
Score(X_k) = I(X_k ; Y) − λ · (1/|S|) Σ_{X_j ∈ S} I(X_k ; X_j)
```

Where S is the set of already-selected variables and λ controls the redundancy penalty. This tends to select a diverse, complementary set of predictors rather than a cluster of near-duplicates.

A specialized version for binary variables achieves higher accuracy by leveraging the exact analytical properties of binary MI.

## FREL (Feature Weighting as Regularized Energy-Based Learning)

FREL (Yun Li et al., IEEE TNNLS 2015) is designed for the specific regime of **high dimensionality and small sample size** — the opposite of the regime where standard statistical methods work well. It is appropriate when you have many candidate predictors but few observations.

**Core model:** weighted city-block nearest-neighbor classification, where each predictor dimension has its own weight:

```
Distance(x, t) = Σ_k w_k · |x_k − t_k|
```

The weights are learned by finding values that minimize a regularized energy-based loss — correct configurations (predictor + label) should have low energy; incorrect configurations high energy. The L1-style regularization drives uninformative predictor weights toward zero.

**Key properties:**
- Outputs a weight per predictor, interpretable as importance scores (assuming predictors are on commensurate scales)
- Bootstrapping the procedure produces stable weight estimates by averaging over many resampled datasets
- Includes a Monte Carlo permutation test (MCPT) of two null hypotheses: (1) all predictors are equally valuable, and (2) all predictors taken together are worthless
- More accurate and stable than the original FREL algorithm (Masters' implementation) at the cost of higher compute time

**Limitations:** Classification only; predictors must be on comparable scales; not designed for continuous regression targets.

**When to use FREL vs. alternatives:**

| Situation | Recommended approach |
|---|---|
| Many candidates, many observations | Relevance Minus Redundancy or RMR |
| Many candidates, few observations | FREL |
| Continuous target | Correlation/MI screening |
| Classification, standard regime | RMR or forward stepwise with MI |

## Target Selection

An extension noted in [[data-mining-algorithms-in-cpp]]: when you have multiple possible target variables (any of which would solve your problem), embedding target selection within the feature search algorithm adds a useful dimension. You search for predictor-target combinations jointly rather than fixing the target in advance.

## See Also

- [[mutual-information]] — the relationship criterion used by RMR and FREL
- [[permutation-tests]] — significance testing for screening results; selection-bias correction
- [[overfitting]] — the failure mode feature selection prevents; CSCV for OOS validation
- [[regularization-and-optimization]] — an alternative approach to managing predictor complexity via penalization
- [[data-mining-algorithms-in-cpp]] — source; Chapter 2 covers all algorithms above in detail
