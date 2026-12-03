---
type: concept
tags: [regimes, market-regimes, statistics, time-series, model-development]
---

# Regime Detection

A market regime is a period during which the statistical properties of returns — their distribution, autocorrelation structure, cross-asset correlations, and predictability — remain approximately stable. Regime detection is the problem of identifying when these properties shift, so that models can be adapted accordingly.

The central practical motivation: a trading system or predictive model optimized on one regime may perform poorly or destructively in another. A single model fitted across multiple regimes is in effect a mixture that fits none of them well. Separate models for separate regimes, if regimes can be reliably identified, should outperform.

## Coherence as a Regime Signal

One well-defined, computable regime signal is **coherence**: the degree to which a set of time-series variables are moving together versus independently. According to [[data-mining-algorithms-in-cpp]], coherence is measured using the eigenvalue structure of the rolling correlation matrix.

**Intuition:** If a set of variables (say, equity sector indices) are all being driven by a single underlying factor (a market-wide shock), their returns will be highly correlated and their correlation matrix will have one dominant eigenvalue accounting for most of the variance. If they are moving independently, eigenvalues will be roughly equal.

**Measurement:** For a rolling lookback window, compute the correlation matrix of the variable set, find its eigenvalues λ₁ ≥ λ₂ ≥ ... ≥ λ_p (sorted descending), and apply a weighted sum using "balance beam" weights:

```
Weights: w_i = 1 − 2(i−1)/(p−1)    so w_1 = +1, w_p = −1
Coherence = (1/p) · Σ_i w_i · λ_i
```

**Interpretation:**
- **Coherence = 0:** All eigenvalues are equal — variables are uncorrelated, each moving independently
- **Coherence = 1:** One dominant eigenvalue — all variables are perfectly correlated with a single underlying factor
- **Coherence in practice:** Has an upward bias because finite samples always produce some correlation structure even from independent series. What matters is *change over time*, not absolute level.

**Dimensionality choice:** The single-eigenvalue measure above is appropriate when coherence is expected to be one-dimensional (one dominant driver). When multiple independent clusters of correlated variables exist (e.g., grains and meats moving together within their group but not across groups), using the sum of the K largest eigenvalues divided by the total captures multi-dimensional coherence — but requires a prior assumption about K.

### Trading Applications of Coherence

1. **Risk-off detection:** Equity sector correlations spike during market stress. A sudden rise in coherence signals a risk-off regime where cross-asset diversification breaks down.

2. **Factor stability monitoring:** Systematic factor models assume stable factor structures. A drop in coherence of the model's risk factors indicates the factor structure has fragmented.

3. **Regime-conditional modeling:** Train separate models on high-coherence vs. low-coherence regimes. Predict regime in real time using rolling coherence; deploy the appropriate model.

4. **Anomaly detection in non-financial systems:** Manufacturing process monitoring, sensor arrays, assembly line quality control — coherence spike or drop can signal equipment malfunction or process change.

## Other Regime Detection Approaches

### Statistical Change-Point Detection

Methods that identify moments when the distributional properties of a series shift, without specifying what is changing:

- **CUSUM (Cumulative Sum):** Tracks cumulative deviations of a statistic from a baseline; signals when the cumulation exceeds a threshold.
- **Markov Regime-Switching Models:** Explicitly model two or more latent states with their own return distributions and transition probabilities (Hamilton, 1989). Popular for volatility regimes (low-vol / high-vol).
- **Hidden Markov Models (HMMs):** Generalization of regime-switching; can have more than two states and model multivariate observations.

### Volatility-Based Regimes

Realized volatility and implied volatility (VIX) are the most widely used regime signals in practice:
- High VIX / high realized vol → risk-off regime; mean-reversion strategies often outperform
- Low VIX / low realized vol → risk-on or trending regime; momentum strategies often outperform

### Correlation Breakdown

Beyond coherence, regime shifts often manifest as specific pairwise correlation breaks:
- Equity/bond correlation switches sign in some macro regimes
- Intra-sector correlations rise in stress while inter-sector correlations also rise (coherence rising)
- Commodity/equity correlations shift with inflation regime

## Practical Challenges

**Look-ahead bias:** Regime assignment must be done using only information available at each point in time. Labeling historical regimes using full-sample statistics (e.g., HMM trained on all data) and then backtesting regime-conditional strategies constitutes [[future-leak]].

**Regime lag:** Any rolling-window coherence or statistical measure lags the true regime by at least half the window length. Shorter windows reduce lag but increase noise.

**Model count:** With K regimes, you need K times as much data to fit K separate models with the same precision as one model. Regime-conditional modeling only makes sense if the gain from regime specialization exceeds the cost of reduced training data per model.

**Unknown number of regimes:** In practice, the number of distinct regimes is unknown. Methods like HMMs require this to be specified in advance, or use model selection criteria (BIC, cross-validation) to choose.

## See Also

- [[data-mining-algorithms-in-cpp]] — source; Chapter 4 covers coherence measurement in detail, with C++ implementation
- [[overfitting]] — regime-conditional models need separate validation per regime to avoid overfitting
- [[stationarity]] — regime changes are a primary source of nonstationarity
- [[permutation-tests]] — needed to establish that regime-conditional performance differences are genuine, not artifacts
- [[walkforward-analysis]] — regime-aware walkforward (training on detected regime, testing on subsequent period) is the correct validation approach
