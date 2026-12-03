---
description: Master index of all wiki pages, organized by category
updated: 2026-04-08
---

# Wiki Index

## Topics

### Volatility Trading
- [[volatility-regimes]] — Four regimes (sticky delta/strike/local vol/jumpy) that determine skew trade profitability
- [[volatility-skew]] — What skew is, why it exists, how to measure it, how it decays by √T
- [[skew-trading]] — When and how to trade skew: P&L mechanics, skew theta, equivalence to 2nd-order gamma
- [[term-structure-trading]] — Trading the maturity dimension: √T rule, calendar trades, identifying imbalances
- [[correlation-trading]] — Why implied correlation is overpriced, methods of trading it
- [[dispersion-trading]] — Short index vol + long single-stock vol: weighting schemes, Greeks, volga exposure
- [[trading-earnings-jumps]] — Extracting and trading implied jumps around key dates
- [[implied-vs-realised-volatility]] — The volatility risk premium, mean reversion, structured product feedback loops
- [[variance-swaps]] — Mechanics, additive variance, forward starting products, single-stock market death
- [[volatility-indices-and-futures]] — VIX calculation, futures pricing, ETN/ETF roll drag, options on vol futures
- [[local-volatility]] — Instantaneous vol model: BS skew = ½ local vol skew, fair pricing benchmark
- [[greeks-for-vol-trading]] — Vanna, volga, power vega: higher-order Greeks for surface trading
- [[options-fundamentals]] — Practical option usage: strike/expiry selection, call overwriting, protection strategies
- [[trading-iv-level]] — Trading the level of IV via far-dated vega-dominant options: post-event elevation, absolute and relative value pricing
- [[illiquid-options-execution]] — Execution discipline for illiquid options: mid fallacy, BS as quoting tool, peer-based fair IV estimation, edge-based fill floor

## Source Summaries
- [[trading-volatility-source]] — Colin Bennett's "Trading Volatility" (317p practitioner guide to equity derivatives and vol trading)
- [[calendar-spreads-source]] — AlphaGiveth's Reddit post on calendar spread mechanics: forward vol, root-time-flat vega, non-root alpha
- [[earnings-iv-ramp-source]] — AlphaGiveth's Reddit post debunking the IV ramp: it's an illusion; trade extracted event vol richness/cheapness instead
- [[understanding-trading-skew-source]] — AlphaGiveth's Reddit post on skew: direction flips, per-expiry skew, time series scanning, 1-3-2 fly into call skew
- [[low-vol-environment-source]] — AlphaGiveth's Reddit post on low-vol trading: absolute IV ≠ value, SPY IV/RV cross-sectional benchmark, fair value formula, three pricing methods
- [[monetizing-iv-level-source]] — AlphaGiveth's Reddit post on trading IV level: far-dated vega vehicles, post-event elevation, absolute/relative value pricing, DISCA/ARKX/RIVN case studies
- [[illiquid-options-execution-source]] — AlphaGiveth's Reddit post on illiquid options execution: mid fallacy, BS as quoting tool, edge-based execution floor (VOD example)
- [[kweb-dispersion-trade-source]] — AlphaGiveth's walkthrough of a real short-vol trade: ETF implied correlation from components, term structure fingerprinting, KWEB Aug 2021

## Entity Pages
- [[alphagineth]] — Reddit options educator, author of the "Ultimate Guide to Selling Options Profitably" series

## Analyses & Comparisons
- [[power-law-term-structure-signal]] — Log-log regression of IV changes across tenors to estimate p̂; calibrated z-score and R² gate for calendar trade signals
