---
type: concept
tags: [volatility-trading]
---

# Implied vs Realised Volatility

The relationship between implied and realised volatility is the foundation of all volatility trading. Per [[trading-volatility-source]], implied vol is on average overpriced — this is the volatility risk premium.

## The Volatility Risk Premium

- **Implied volatility is usually greater than realised volatility**
- This is visible in the volatility cone: average implied sits above average realised at all maturities
- Implies that **selling volatility has positive expected returns on average**
- However, the distribution of payoffs is negatively skewed — small frequent gains, occasional large losses

## Implied vs Realised: Key Differences

- **Implied vol is less volatile** than realised vol for near-dated maturities (implieds are forward-looking averages of possible outcomes)
- This effect fades for longer maturities due to supply-demand imbalances
- Inverted implied term structure is less steep than realised vol term structure

## Realised Volatility Mean Reversion

- After a vol spike, 3-month realised vol takes **~8 months** to normalize
- Normalization takes longer for negative-return-driven spikes than positive
- This mean reversion justifies the [[term-structure-trading|square root of time rule]] for modelling vol surface dynamics

## Delta Hedging P&L

The profit from delta hedging an option is based on the difference between implied and realised:
- Profit = difference between price paid and theoretical price (at realised vol)
- **With continuous hedging**, buying a cheap option is **always** profitable (path independent)
- **With discrete hedging**, cheap options **can** lose money due to hedging error
- Hedging error is halved if hedging frequency is increased by a factor of four
- Hedging error is independent of average profitability

### Hedging with Implied vs Expected Volatility
- Investors should use **expected vol, not implied vol**, to calculate Greeks for hedging
- Hedging with delta using implied volatility is particularly bad for long vol strategies (systematically underhedges)

## Structured Products and the Vicious Circle

Structured products create a feedback loop in implied vol:
- Market decline → short skew position becomes short vega → forced buying of implieds → implieds overshoot
- Market rally → the reverse → implieds undershoot
- **Vega convexity** (volga) causes short vol positions to increase as vol moves away from inception level
- This effect is highest for low-to-medium implieds and far-dated maturities

## Variable Annuity Hedging

- Variable annuity products embed a put option (guarantee of minimum return)
- Hedging these products lifts long-term index [[term-structure-trading|term structure]] and [[volatility-skew|skew]]
- Post-2008: VA providers suffered losses, and regulatory changes increased hedging costs

## Pricing Vol in Shifted Regimes: Cross-Sectional Benchmarking

Per [[low-vol-environment-source]], comparing a stock's IV to its own history (IV rank/percentile) is valid but can be unreliable when the macro vol regime has shifted significantly — a post-COVID sample inflated by extreme readings distorts the baseline. In those cases, a **cross-sectional benchmark** is a complementary tool.

Both methods are valid and answer different questions:
- **Historical (own IV):** is this stock cheap/expensive vs. its own past?
- **Cross-sectional (vs. SPY):** is this stock cheap/expensive vs. the current market equilibrium?

### SPY IV/RV Ratio as Efficient Anchor

![[assets/iv-rv-cross-sectional-benchmark.png]]

SPY is the most efficiently priced equity vol. Its `IV30/RV30` ratio reflects the current market equilibrium risk premium. Steps:

1. Compute `SPY_ratio = SPY IV30 / SPY RV30` (historically ~1.14×)
2. Compute `Stock_ratio = Stock IV30 / Stock RV30`
3. Large persistent divergence → stock vol is likely mispriced

**Fair value formula:**
```
Fair IV = Stock RV × SPY_ratio
```

Example: stock RV = 23.81%, SPY ratio = 1.14× → fair IV = 27.14%. If actual IV = 31.34% → ~4pts expensive.

### Beta-Adjusted Benchmark

For high-correlation stocks, a simpler approximation:
```
Fair IV ≈ Beta × SPY IV
```
Not valid for low-correlation names.

### Peer-Based Benchmark (for Illiquid Names)

When a stock's own options market is illiquid and brokerage-quoted IV is unreliable, a **peer-based cross-sectional estimate** is more robust than the SPY anchor alone. Find 3–5 liquid comparables (same sector, similar market cap/beta), compute their average IV/RV ratio, and apply it to the illiquid stock's realized vol. See [[illiquid-options-execution]] for the full workflow.

## VRP Is Easier to Collect in Low Vol Environments

A non-obvious implication of the IV/RV relationship: **the VRP is more reliably collected when vol is low**. Stable regimes price risk premiums more precisely — IV/RV spreads are tighter, more consistent, and more mean-reverting. In high-vol regimes the absolute VRP is larger but noisier.

Practical implication: favour shorter-dated options when VIX is low — the VRP signal is cleaner and theta more predictable.

## Related

- [[variance-swaps]] — directly trades implied vs realised
- [[volatility-regimes]] — realised vol dynamics determine which regime applies
- [[term-structure-trading]] — mean reversion drives term structure shape
- [[low-vol-environment-source]] — cross-sectional benchmarking methods and fair value formula
- [[trading-iv-level]] — distinct strategy: taking a directional view on IV level itself using far-dated vega-dominant options
