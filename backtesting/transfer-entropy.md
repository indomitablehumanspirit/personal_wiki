---
type: concept
tags: [information-theory, causality, time-series, statistics]
---

# Transfer Entropy

Transfer entropy is a model-free measure of directional causality between two time series, introduced by Thomas Schreiber in 2000 ("Measuring Information Transfer," *Physical Review Letters* 85:2). It answers the question: does knowing the history of X help predict future values of Y, beyond what Y's own history already provides?

Unlike correlation or even [[mutual-information]], transfer entropy is:
- **Asymmetric** — transfer entropy from X→Y is not the same as Y→X
- **Model-free** — makes no assumption about the functional form of the dependence
- **Causality-sensitive** — specifically designed to detect temporal precedence, not just co-movement

## Relation to Granger Causality

Granger causality (1969) is the classical approach to this problem and is widely used in econometrics. According to [[data-mining-algorithms-in-cpp]], **Granger causality is a special case of transfer entropy** in which one assumes the underlying model is linear and autoregressive with Gaussian noise. Transfer entropy is the general, nonparametric version of the same idea.

This hierarchy matters: Granger causality can miss nonlinear causality entirely, while transfer entropy will detect it.

Both share the same conceptual definition from Granger:
1. The cause precedes the effect.
2. The cause contains unique information not available from any other variable.

## Definition

Let `y_t^(n)` denote the n most recent values of Y up to time t. Transfer entropy from X to Y is defined as:

```
TE(X→Y) = Σ p(y_{t+1}, y_t^(n), x_t^(m)) · log[ p(y_{t+1} | y_t^(n), x_t^(m)) / p(y_{t+1} | y_t^(n)) ]
```

This is the Kullback-Leibler divergence between:
- The conditional distribution of future Y given both Y history and X history
- The conditional distribution of future Y given only Y history

If X has no causative effect on Y, these two distributions are identical and transfer entropy is zero. The more X helps predict Y beyond Y's own history, the larger the value.

## Practical Constraints

**The curse of dimensionality** is the dominant practical limitation. The probability table requires `nbins_x^xhist × nbins_y^(yhist+1)` cells. This grows explosively with history length and bin count. In practice, most applications are forced to use:
- `xhist = yhist = 1` (only one lag of each series)
- 2–3 bins per variable

This means transfer entropy as described here is best suited to detecting very simple causal relationships. For richer causal structures with limited data, specialized algorithms (see Vicente et al. 2011) are needed.

**Serial correlation** is not an issue in the same way as in naive permutation tests, but the discretization step (binning the continuous series) requires care. Bin boundaries affect sensitivity.

## Permutation Testing Transfer Entropy

When using transfer entropy to screen many candidate X variables for causation to a target Y, permutation testing is needed to assess significance. An important subtlety: **the dependent variable (Y) cannot be shuffled** — doing so would destroy Y's own historical predictive power, not just X's contribution. Instead, each candidate X must be independently shuffled. This is computationally more expensive but necessary for a valid null distribution.

## Comparison with Mutual Information

| Property | Mutual Information | Transfer Entropy |
|---|---|---|
| Directionality | Symmetric | Asymmetric |
| Temporal structure | Ignores it | Requires it |
| Causality | Cannot detect | Designed for |
| Computational cost | Moderate | High (curse of dim.) |
| Primary use | Variable screening | Cause-effect detection |

## Applications in Trading

Transfer entropy can detect when one market series causally leads another — for example:
- Does futures price lead spot price?
- Does one sector index causally precede another?
- Does options implied volatility lead or lag realized volatility?

The directionality is the key advantage over mutual information for constructing lead-lag models. A high transfer entropy X→Y but low Y→X is evidence that X is a genuine leading indicator of Y.

## See Also

- [[mutual-information]] — non-directional information-theoretic relationship measure
- [[data-mining-algorithms-in-cpp]] — source; Chapter 1 covers derivation and C++ implementation
- [[feature-selection]] — transfer entropy can serve as a relationship criterion in screening
- [[permutation-tests]] — needed to assess significance of transfer entropy values
