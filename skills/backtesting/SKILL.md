---
name: backtesting
description: Use when building, backtesting, validating, or tuning a trading strategy, signal, or predictive model on historical market data; when a backtest looks too good, in-sample results beat out-of-sample, or an equity curve is suspiciously smooth; when choosing among many candidate strategies or indicators, reporting Sharpe/profit factor/win rate/drawdown, or setting up walkforward, cross-validation, permutation, or bootstrap tests.
---

# Backtesting Trading Systems

## Overview

Most strategies that backtest well fail live, and the cause is almost always statistical, not market-related. Four failure modes cover nearly all of it: **future leak**, **overfitting**, **data snooping / selection bias**, and **nonstationarity**. Every rule below exists to detect or prevent one of them.

**Core principle:** performance measured on data that influenced the system's design, parameters, or selection is biased upward. Only genuinely out-of-sample (OOS) results count, and every layer of optimization or selection needs its own OOS layer.

Source: Timothy Masters, *Testing and Tuning Market Trading Systems* and *Data Mining Algorithms in C++* (2018), via the user's `personal_wiki/backtesting` notes.

## Rules (apply before reporting any result)

| Area | Rule |
|---|---|
| Returns | Use **log returns** (`log(p_exit) - log(p_entry)`), never percent returns, for statistics. |
| Unit of analysis | Use **bar-by-bar returns** internally. Completed-trade metrics hide within-trade risk, shrink the sample, and can make profit factor infinite on a breakeven system. |
| Win rate | Never quote win rate alone. 90% wins with a 9-pt stop and 1-pt target is zero edge. |
| Lookahead | Prefer **1-bar-ahead targets**. Convert open/close-rule systems to per-bar `position × next-bar change`. |
| Multi-bar lookahead | `OMIT = min(LOOKAHEAD, LOOKBACK) - 1`, `NTEST = 1`, `EXTRA = LOOKAHEAD - 1`. Off by one still leaks. |
| Evaluation | Walkforward OOS. Never judge or select on IS performance. |
| Selection | Picking the best of N candidates is itself an optimization: validate with **nested walkforward**, or with a selection-bias-corrected permutation test. |
| Overfitting check | **Permutation test the whole training process.** p > 0.05 means distrust the spec and optimizer. |
| Future performance | Bound it: BCa-bootstrap **lower bound on mean return** and **upper bound on drawdown**. Do not report historical max drawdown as the expectation. |
| Optimization criterion | Prefer **profit factor** (smallest training bias); mean return has the largest. |
| Indicators | Check stationarity (gap analysis); prefer oscillated or rolling-normalized inputs over raw levels. |
| Regimes | Label regimes using only data available at each time. Full-sample HMM labels are future leak. |

## Workflow

1. **Design inputs:** check indicator stationarity, then fix lookahead to 1 bar if possible. → `references/stationarity-and-features.md`
2. **Select/optimize:** regularize or limit parameters, record IS vs OOS gap, inspect parameter sensitivity. → `references/metrics-and-optimization.md`
3. **Evaluate OOS:** walkforward with correct OMIT/EXTRA; nested if any selection step. → `references/walkforward-and-leak.md`
4. **Test significance:** permutation test of the training process (corrected for multiple candidates); CSCV for PBO. → `references/statistical-tests.md`
5. **Bound outcomes:** bootstrap lower bound on return, upper bound on drawdown. Both must be acceptable before live capital. → `references/statistical-tests.md`

Items 1 and 3 catch bias; 4 asks "is there skill at all"; 5 asks "how good, how bad".

## Red Flags: stop and recheck

- IS far better than OOS, or a smooth, consistent IS equity curve.
- Choosing a strategy because it had the best backtest among several tried (explicit snooping), or after repeated "tweak and rerun" cycles (implicit snooping).
- Target looks ahead more than 1 bar and walkforward has no OMIT or EXTRA.
- Retraining every bar with no omit buffer (worst case: t-score ~75 on a pure random walk).
- Cross-validation with a guard buffer on only one side of the OOS block.
- Statistics computed on overlapping multi-bar returns (p-values too small).
- Sharp, narrow performance peak in parameter sensitivity plots.
- Permutation p-value near 0.5 (system performs as well on shuffled data: it learned noise).
- OOS decay: distinguish overfitting (never had power) from nonstationarity (power lapsed); vary the walkforward OOS length to see which.

## Common Mistakes

| Mistake | Fix |
|---|---|
| Solo p-value after screening many candidates | Use max-criterion-across-candidates permutation p-value. |
| Permuting the first training fold or warm-up bars | Permute only OOS price changes. |
| Shuffling the dependent variable in transfer-entropy screening | Shuffle each candidate X independently. |
| Bootstrapping Sharpe or profit factor directly | Bootstrap mean return; ratios have skewed, unstable distributions. |
| Using cross-validation for final performance | Only for hyperparameter choice (e.g. lambda); evaluate on a separate holdout or walkforward. |
| Reusing the one holdout set repeatedly | Each look contaminates it; add a nested layer instead. |
| Pure LASSO with perfectly correlated predictors | Use elastic net alpha ≈ 0.95. |

## Reference Files

- `references/walkforward-and-leak.md`: walkforward algorithm, parameters, future-leak experiments, cross-validation, nested walkforward, 1-bar conversion
- `references/statistical-tests.md`: permutation tests, selection-bias correction, CSCV/PBO, BCa bootstrap, drawdown bounding, data snooping
- `references/metrics-and-optimization.md`: log returns, profit factor vs Sharpe, elastic net, differential evolution, StocBias, sensitivity curves
- `references/stationarity-and-features.md`: gap analysis, oscillation, rolling normalization, feature selection (RMR, FREL), mutual information, transfer entropy, regime detection / coherence
