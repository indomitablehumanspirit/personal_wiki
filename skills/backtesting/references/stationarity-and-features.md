# Stationarity, Feature Selection, Information Theory, Regimes

## Stationarity of Indicators

Markets are always nonstationary, so formal tests are pointless (the answer is always yes). The question is whether it is severe enough to wreck the model. A smooth overall equity curve may come entirely from one favorable regime; recent deterioration after strong history suggests the regime ended.

### Gap analysis (STATN)

1. Compute the indicator over the full history; find its median.
2. At each bar, note above/below median; count consecutive bars on the same side (a "gap").
3. Tally gap lengths. Well-behaved: short gaps. Hundreds of bars on one side = dangerous slow wandering.

Masters' S&P 100 example (100-bar lookback): raw trend had 3 gaps > 256 bars; raw volatility had 6 gaps > 512 bars (over 4 years). Nearly unusable as model inputs.

### Remedies

- **Oscillate (strongest):** `indicator(t) − indicator(t − lookback)`. Strong stationarity, loses absolute level. (OEX trend: 3 gaps > 256 → 1.)
- **Oscillate against a longer version (compromise):** `short(t) − long(t)`; longer long-term lookback keeps more level information and less stationarity gain.
- **Extreme stationarity, rolling normalization:** `(x − rolling median of W) / rolling IQR of W`. Use median/IQR when outliers occur. Short W = very stationary, level information lost; relative value usually carries more predictive information anyway.
- **Tail-only cleaning:** transform only the rare tail values (where target distributions are unreliable) to keep the bulk of the indicator intact.
- Plot indicators before training; slow wandering is often visible by eye. Rerun STATN on recent data to see if properties have shifted.

## Feature Selection

Irrelevant predictors raise spurious-fit risk, complexity, and compute; they also mislead regularization.

| Architecture | Trade-off |
|---|---|
| Univariate screening | Fast, mandatory for thousands of candidates; misses synergistic pairs |
| Bivariate screening | Catches pairs; O(n²), only up to a few hundred candidates |
| Forward stepwise | Greedy; can miss synergistic pairs |
| Forward, preserving K subsets | Keep K best at each step; Masters' recommendation |
| Backward stepwise | Near-optimal but only when the full set can be evaluated jointly |

**Criteria:** Pearson r (linear, outlier-sensitive) → Spearman rho (monotonic, robust) → chi-square / Cramér's V (categorical) → mutual information (any dependence; needs binning).

**Significance:** use the selection-bias-corrected permutation test (see statistical-tests.md) whenever more than one candidate is screened.

**Relevance Minus Redundancy (RMR):** pick the candidate maximizing `I(Xk;Y) − λ · mean_{Xj∈S} I(Xk;Xj)` to get a diverse set rather than near-duplicates.

**FREL:** weighted city-block nearest-neighbor with learned per-predictor weights and L1-style regularization; for high-dimension / small-sample **classification** only. Predictors must be on comparable scales. Includes an MCPT for "all predictors equal" and "all worthless."

| Situation | Approach |
|---|---|
| Many candidates, many observations | RMR / forward stepwise with MI |
| Many candidates, few observations | FREL |
| Continuous target | Correlation or MI screening |

## Mutual Information and Entropy

`H(X) = −Σ p log p`; `I(X;Y) = H(X) + H(Y) − H(X,Y)`; zero iff independent; symmetric; unsigned.

- **Uncertainty reduction** `UR(Y|X) = I(X;Y) / H(Y)`: directional, 0–1.
- **Fano's bound:** `P(error) ≥ [H(Y|X) − 1] / log(K−1)`. If MI between predictors and class is low, accuracy is capped regardless of classifier. A pre-modeling feasibility check.
- Continuous estimation needs partitioning (Parzen window, or adaptive partitioning). Results depend on bin choice; sparse high-dimensional bins are unreliable.
- MI from a confusion matrix gives a class-imbalance-aware classifier quality score.

## Transfer Entropy

Schreiber (2000). Directional, model-free: does X's history help predict Y's future beyond Y's own history? Granger causality is the linear-Gaussian special case.

`TE(X→Y)` = KL divergence between `p(y_{t+1} | y history, x history)` and `p(y_{t+1} | y history)`.

Curse of dimensionality: cells = `nbins_x^xhist × nbins_y^(yhist+1)`. In practice xhist = yhist = 1 with 2–3 bins. Use for lead-lag questions (futures vs spot, sector leadership, implied vs realized vol). Significance: shuffle each candidate X independently, never Y.

## Regime Detection

A regime has stable return distribution, autocorrelation, cross-asset correlation, and predictability. One model spanning regimes fits none well.

**Coherence:** rolling correlation matrix eigenvalues λ₁ ≥ … ≥ λp with balance-beam weights `w_i = 1 − 2(i−1)/(p−1)`; `Coherence = (1/p) Σ w_i λ_i`. 0 = independent, 1 = one dominant factor. Upward-biased in finite samples, so watch *changes*. For multiple clusters use the sum of the K largest eigenvalues over the total (needs a prior on K). Uses: risk-off detection (sector correlations spike), factor-structure monitoring, regime-conditional models, process anomaly detection.

**Others:** CUSUM, Markov regime-switching (Hamilton 1989), HMMs, realized vol / VIX regimes, correlation breakdowns (e.g. equity/bond sign flip).

**Pitfalls**
- **Look-ahead:** regime labels must use only data available at each time; a full-sample HMM is future leak.
- **Lag:** rolling measures lag by ≥ half the window.
- **Data cost:** K regimes need ~K× data for equal precision per model.
- **Unknown K:** choose via BIC or CV.
- Validate regime-conditional models separately per regime (overfitting), permutation-test the performance difference, and use regime-aware walkforward.
