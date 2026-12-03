---
type: source
title: "Ultimate Guide to Selling Options Profitably PART 11 — Trading in a Low Volatility Environment (VIX Under 20)"
author: "AlphaGiveth"
date_published: 2021-11-03
date_ingested: 2026-04-08
source_path: "raw/Trading in a low volatility environment (VIX under 20).md"
tags: [volatility-trading, options, relative-value, implied-vs-realised]
---

# Trading in a Low Volatility Environment — AlphaGiveth

Reddit post by [[alphagineth]]. Addresses the common mistake of conflating low absolute IV with cheap IV, and presents relative value methods for pricing options when historical benchmarks are unreliable. Part 11 of the same series.

## The Core Mistake: Absolute Level ≠ Value

VIX at 16 *feels* low after a period of VIX 25+, but this is a perceptual bias — like stepping off a highway onto a normal road and feeling slow. The relevant question is never "is IV low?" but always "**is IV cheap or expensive relative to fair value?**"

High volatility is not necessarily expensive volatility. The level alone tells you nothing without a benchmark.

## Why Historical IV Benchmarks Can Break Down

Comparing today's IV to a stock's own IV history (IV rank, IV percentile) is a valid and widely used approach. However, it can become unreliable when the macro regime has shifted significantly — e.g., coming off a COVID spike means your "historical" sample includes an extreme outlier that inflates the baseline. In those regimes, a cross-sectional benchmark can be a useful complementary tool.

Both methods are valid; they answer slightly different questions:
- **Historical benchmark**: is this stock's vol cheap/expensive vs. its own past?
- **Cross-sectional benchmark**: is this stock's vol cheap/expensive vs. the current market equilibrium?

## Method 1: SPY IV/RV Ratio as Cross-Sectional Benchmark

![[assets/iv-rv-cross-sectional-benchmark.png]]

SPY is the most competitively traded, efficiently priced volatility in the equity space. Its IV/RV ratio reflects the market's current "equilibrium" risk premium — the baseline rate at which IV exceeds RV in a well-functioning market.

**Workflow:**
1. Compute `SPY_ratio = SPY IV30 / SPY RV30` (e.g. 1.14×)
2. Compute `Stock_ratio = Stock IV30 / Stock RV30` (e.g. 1.33×)
3. If `Stock_ratio >> SPY_ratio`, the stock's vol is likely rich relative to the current market environment

**Fair value estimate:**
```
Fair IV = Stock RV × SPY_ratio
```

Example (AXTA):
- AXTA RV30 = 23.81%, SPY ratio = 1.14×
- Fair IV = 23.81 × 1.14 = **27.14%**
- Actual AXTA IV30 = 31.34% → ~4pts expensive → short vol candidate

The SPY ratio and individual stock ratios tend to co-move. Large, persistent divergences suggest the stock's vol is mispriced and likely to revert.

## Method 2: Stock's Own IV/RV Ratio (Time Series)

Look at the stock's own IV/RV ratio over its history. This ratio is mean-reverting because IV and RV are correlated and tend to chase each other.

- Ratio elevated vs. history → IV likely to fall or RV to rise → sell vol
- Ratio depressed vs. history → IV likely to rise or RV to fall → buy vol

Weaker signal than Method 1 in regime-shifted environments but still a valid confirmation tool. Best used in conjunction with Method 1.

## Method 3: Beta-Adjusted Benchmark

For stocks with high correlation to SPY, use beta to estimate fair IV:

```
Fair IV ≈ Beta × SPY IV
```

Example: beta = 2, SPY IV = 16% → fair IV ≈ 32%.

Only valid for high-correlation stocks. Low-correlation names require the IV/RV approach instead.

## VRP Is Easier to Collect in Low Vol Environments

A counterintuitive insight: **the volatility risk premium (VRP) is actually more reliably collected when vol is low**, not high. Stable market conditions allow risk premiums to be priced more precisely; IV/RV spreads are more consistent and mean-reverting. In high-vol regimes, the VRP is larger in absolute terms but noisier and harder to capture.

Practical implication: favour **shorter-dated options** when VIX is low — the VRP is clearer and theta decay is more predictable.

## Related Pages

- [[implied-vs-realised-volatility]] — VRP, IV/RV dynamics, mean reversion
- [[volatility-indices-and-futures]] — VIX context and futures pricing
- [[alphagineth]] — author entity
