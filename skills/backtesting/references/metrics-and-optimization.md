# Performance Metrics and Optimization

## Returns

- **Log returns only:** `return = log(p_exit) - log(p_entry)`. Percent returns are asymmetric (+10% then -10% ends at 99), making even a worthless system look profitable over many trades. Log returns are symmetric; small values ≈ percent returns.
- **Percent wins fallacy:** `E[return] = Win_size·P(win) − Loss_size·P(loss)`. On a random walk, 1-pt target/9-pt stop wins 90% and 9-pt target/1-pt stop wins 10%, both with zero edge.

## Unit of Analysis (best to worst, for internal research)

1. Bar-by-bar returns while in position
2. All bars including flat periods (also shows time in market)
3. Fixed-block pooled returns (weekly/monthly): dilutes extremes, less data
4. Completed-trade returns: least information; external presentation only

Completed trades lose within-trade path, cut sample size (avg 50-bar trade → 50× fewer points), and distort ratios. Example: two trades, each 101 bar-level wins vs 100 losses: trade-level profit factor = ∞, bar-level = 1.01. Sharpe on trades is similarly inflated.

## Criteria

| Metric | Formula | Notes |
|---|---|---|
| Profit factor | Σ winning bar returns / Σ |losing bar returns| | Preferred. Smallest training bias, favors consistency, no risk-free rate. |
| Sharpe | mean / std | Medium bias. Penalizes upside vol too; assumes normality; inflated on trade returns. |
| Mean return | average per bar | Largest training bias; ignores risk. |
| Max drawdown | peak-to-trough | Historical value is a biased underestimate of future; bound it (see statistical-tests.md). |

Training bias = IS/OOS performance ratio. It is always positive and grows with model complexity.

## Regularized Linear Models (Elastic Net)

```
Regularized error = MSE + 2λ · Pα(β)
Pα(β) = (1-α)/2 · Σβ²  +  α · Σ|β|
```

- λ: strength (0 = OLS; ∞ = predict the mean).
- α: 0 = ridge, 1 = LASSO. Sparsity rises monotonically with α.
- Ridge spreads weight across correlated predictors; LASSO keeps one per correlated group and zeros the rest (automatic selection). Elastic net is usually best.
- Pure LASSO is unstable with perfectly correlated predictors; use α ≈ 0.95.
- **Lambda path:** compute from λ_max (all zero) down to small λ. Predictors that enter first are most robust; those appearing only at low λ likely fit noise.
- **Choosing λ:** k-fold CV is appropriate here (hyperparameter choice), provided final performance is judged on separate holdout or walkforward.
- **Nonlinearity:** add polynomial/interaction terms and use high-α LASSO so only useful nonlinear terms survive.

## Differential Evolution (nonlinear / rule-based systems)

Population-based, gradient-free: initialize random parameter vectors → mutate (combine three random members with a scale factor) → crossover at a mixing rate → keep trial if better → repeat. Handles discrete parameters, discontinuities, and many local optima. Grid search costs N^K evaluations (20^10 ≈ 10^13); DE needs far fewer.

No analytic regularization exists for nonlinear systems. Substitutes: few parameters, coarse wide grids, require minimum performance across multiple OOS folds, and permutation-test the optimizer.

## Post-Optimization Diagnostics

- **StocBias:** during the search, record IS performance for every parameter set tried alongside its OOS performance; the gap between the distributions estimates training bias.
- **Parameter sensitivity curves:** vary one parameter at a time around the optimum. Broad flat peak = robust. Sharp narrow peak = tuned to noise. Steep curves mark influential parameters; flat ones are irrelevant.

## Overfitting vs Nonstationarity

Both degrade OOS results. Overfit: never had power (learned noise). Nonstationary: had power in a regime that ended. Walkforward with short test blocks reduces nonstationarity exposure but not overfitting; regularization and permutation tests address overfitting.

Model complexity tension: too few parameters underfits, too many fits noise. Causes of overfit: too many parameters for the data, trying many indicator combinations and keeping the best, long lookbacks relative to history, re-running optimization until results look good.
