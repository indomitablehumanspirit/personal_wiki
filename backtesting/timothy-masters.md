---
type: entity
entity_type: person
tags: [trading-systems, statistics, machine-learning]
---

# Timothy Masters

Timothy Masters is an independent consultant and author specializing in statistical methods for evaluating automated financial market trading systems. He holds a PhD in mathematical statistics with a specialization in numerical computing.

## Career

Masters' work has spanned unusually diverse domains, all centered on computational pattern recognition and statistical modeling:

- **Remote sensing and military applications:** Automated feature detection in high-altitude photographs; prediction of floods and droughts; detection of hidden missile silos; identification of threatening military vehicles
- **Medical imaging:** Computer algorithms for distinguishing benign from malignant cells in needle biopsy samples
- **Financial trading systems:** For the last 20+ years (as of 2018), focused primarily on methods for evaluating automated financial market trading systems

## Books

Masters has authored an extensive series on applied machine learning and trading system development, all published by Apress or Wiley:

- *Testing and Tuning Market Trading Systems: Algorithms in C++* (Apress, 2018)
- *Data Mining Algorithms in C++* (Apress, 2018)
- *Assessing and Improving Prediction and Classification* (Apress, 2018)
- *Deep Belief Nets in C++ and CUDA C: Volumes 1–3* (Apress, 2018)
- *Neural, Novel, and Hybrid Algorithms for Time Series Prediction* (Wiley, 1995)
- *Advanced Algorithms for Neural Networks* (Wiley, 1995)
- *Signal and Image Processing with Neural Networks* (Wiley, 1994)
- *Practical Neural Network Recipes in C++* (Academic Press, 1993)

## Key Views

Based on [[testing-and-tuning-market-trading-systems]] and [[data-mining-algorithms-in-cpp]], Masters holds several strong positions:

- **[[Future-leak|Future leak]] is catastrophically underestimated** by most developers, including intelligent and educated ones who believe their minor compromises are harmless
- **[[Permutation-tests|Permutation testing]] of the training process** is the single most valuable validation tool available
- **Profit factor** is the superior optimization criterion compared to mean return or Sharpe ratio, because it has the smallest training bias
- **Bar-by-bar returns** should be used for all internal analysis; completed-trade metrics are misleading
- **[[Walkforward-analysis|Nested walkforward]]** is often the only truly correct way to validate trading systems involving any form of selection
- **[[Mutual-information|Mutual information]] outperforms correlation** as a relationship criterion because it captures nonlinear dependence that correlation misses entirely
- **Selection-bias-corrected permutation tests** are required whenever more than one candidate variable is being screened; solo p-values under multiple comparisons are invalid
- **Factor analysis unique variances** are more useful than factor loadings for data mining: variables with near-zero unique variance are redundant and can be collapsed into a few principal components
- **[[Regime-detection|Coherence]]** — the degree to which variables move together — is the appropriate measure for detecting when a set of time-series variables shifts from independent to correlated behavior (or vice versa)

He is based in Ithaca, NY, USA.
