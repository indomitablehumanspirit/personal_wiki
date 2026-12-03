---
type: source
title: "Data Mining Algorithms in C++"
author: "Timothy Masters"
date_published: 2018-01-01
date_ingested: 2026-04-11
source_path: "raw/Data Mining Algorithms.pdf"
tags: [data-mining, statistics, feature-selection, information-theory, machine-learning]
---

# Data Mining Algorithms in C++

296-page book by [[timothy-masters]] (Apress, 2018). A companion to [[testing-and-tuning-market-trading-systems]], sharing the same author and publication year but focused upstream: not on validating trading systems, but on finding the variables worth putting into them. The book provides C++ implementations of Masters' most-used techniques for discovering, screening, and characterizing relationships among variables. A GUI program (DATAMINE) implementing most of the book's techniques is available as a free download from the author's website.

## Framing

Masters defines data mining as the discovery of relationships among measured variables — either targeted (finding predictors for a specific outcome) or exploratory (uncovering unexpected structure in data). The book explicitly does not attempt to be comprehensive; it documents the techniques Masters has found most useful over a career spanning remote sensing, medical imaging, and financial markets.

## Chapter 1: Information and Entropy

Foundational treatment of information theory as the basis for non-linear relationship detection. Key results:

- **Shannon entropy** H(X) = −Σ p(x) log p(x) measures the expected information content of a random variable. A uniform distribution over K outcomes achieves maximum entropy of log(K).
- **Mutual information** I(X;Y) measures the reduction in uncertainty about Y gained by knowing X. Unlike correlation, it captures any statistical dependence, not just linear relationships.
- **Fano's bound** places an upper limit on classification accuracy given the mutual information between predictors and class label. Useful for knowing in advance whether a predictor is even theoretically capable of achieving a target accuracy.
- **Uncertainty reduction** — asymmetric variant of mutual information: what fraction of uncertainty about Y is removed by knowing X? Different from I(X;Y) in that it is directional and normalized.
- **Transfer entropy** — Schreiber's (2000) measure of directional causality between time series. Measures the information that the history of X adds to predicting future Y, beyond what Y's own history provides. Full treatment in [[transfer-entropy]].

## Chapter 2: Screening for Relationships

The largest chapter. Covers the full pipeline from naive screening to sophisticated combinatorial OOS validation.

**Relationship criteria** from fastest to richest: Pearson r (linear only, outlier-sensitive), Spearman rho (rank-based, outlier-robust), Chi-square/Cramer's V (categorical), [[mutual-information]] (model-free, captures any dependence). Simple nonlinearity can be detected with otherwise linear measures by binning or ranking transformations.

**[[Feature selection]]** algorithms — univariate, bivariate, forward/backward stepwise — with their trade-offs. The Relevance Minus Redundancy (RMR) algorithm and FREL for small-sample/high-dimension settings. Full treatment in [[feature-selection]].

**[[Permutation tests]]** — selection-bias-corrected permutation test: when testing many candidate variables, the standard p-value is invalid. The corrected algorithm tracks the *best* permuted criterion across all candidates and compares each original score to that maximum, providing conservative unbiased p-values that remain valid under multiple comparisons.

**CSCV (Combinatorially Symmetric Cross-Validation)** — a method for estimating the probability that the best in-sample performer will underperform the median out-of-sample. Based on "The Probability of Backtest Overfitting" (Bailey, Borwein, Lopez de Prado, Zhu). Full treatment in [[overfitting]].

## Chapter 3: Displaying Relationship Anomalies

Visualization methods beyond scatterplots. For a pair of variables, computes the discrepancy between their actual joint density and the product of their marginal densities (marginal inconsistency) — showing *where* in the variable space the interesting interaction is concentrated. Also plots the mutual information contribution per region of variable space.

## Chapter 4: Fun with Eigenvectors

Eigenstructure of the correlation matrix as a data mining tool. Masters downplays principal components analysis for dimensionality reduction (risks discarding important dimensions) and instead emphasizes:

- **Factor structure matrix** (loading matrix): correlations between each original variable and each principal component. Reveals how variables cluster and what the dominant axes of variation represent.
- **Maximum likelihood factor analysis**: the unique variances per variable indicate whether a variable provides independent information (high unique variance) or is redundant with others (near-zero unique variance). Useful for pruning redundant predictors.
- **Horn's algorithm**: determines the true dimensionality of a dataset, distinguishing eigenvalues that reflect genuine structure from those that are noise artifacts.
- **Coherence**: tracks whether a set of time-series variables are moving together or independently across a rolling window. Full treatment in [[regime-detection]].

## Key Claims

- Granger causality is a special case of transfer entropy — it assumes the underlying model is linear autoregressive with Gaussian noise. Transfer entropy makes no such assumption. (Ch. 1)
- Standard permutation test p-values are invalid when screening many candidates simultaneously. The selection-bias-corrected algorithm provides conservative but valid unbiased p-values. (Ch. 2)
- CSCV requires an even number of subsets and tests all C(S, S/2) IS/OOS partitions. A probability near 0 indicates the best performer generalizes; near 0.5 indicates probable overfitting or no genuine relationship. (Ch. 2)
- Transfer entropy is severely limited by dimensionality: the number of histogram cells grows as `nbins_x^xhist × nbins_y^(yhist+1)`. In practice, most applications are limited to xhist=yhist=1 with 2–3 bins. (Ch. 1)
- Factor analysis unique variances, not loadings, are the most useful output for data mining: variables with near-zero unique variance are redundant and can be collapsed. (Ch. 4)

## See Also

- [[testing-and-tuning-market-trading-systems]] — companion book on trading system validation
- [[transfer-entropy]] — Schreiber's causality measure (Ch. 1)
- [[mutual-information]] — information-theoretic relationship measures (Ch. 1–2)
- [[feature-selection]] — screening and variable ranking algorithms (Ch. 2)
- [[overfitting]] — CSCV as an overfitting detection technique (Ch. 2)
- [[permutation-tests]] — selection-bias-corrected test (Ch. 2)
- [[regime-detection]] — coherence as a regime change indicator (Ch. 4)
