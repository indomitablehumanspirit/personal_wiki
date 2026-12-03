---
type: source
title: "Trading Volatility"
author: "Colin Bennett"
date_published: ~2012
date_ingested: 2026-04-07
source_path: "raw/Trading-Volatility.pdf"
tags: [volatility-trading, options, derivatives, quantitative-finance]
---

# Trading Volatility — Colin Bennett

A practitioner-oriented book (317 pages) bridging the gap between introductory derivatives texts and quant-heavy academic publications. Written by a former head of quantitative and derivative strategy at a major investment bank.

## Structure

| Chapter | Topic | Wiki Coverage |
|---------|-------|---------------|
| 1 | Options basics, call overwriting, protection strategies | Light — [[options-fundamentals]] |
| 2 | Volatility trading: delta hedging, gamma scalping, variance swaps | Full — [[volatility-trading]], [[variance-swaps]] |
| 3 | Volatility as an asset class, structured products impact | Partial — [[implied-vs-realised-volatility]] |
| 4 | Forward starting products, VIX futures, vol ETNs/ETFs | Partial — [[volatility-indices-and-futures]] |
| 5 | Light exotics (barriers, worst-of, quantos) | Skipped |
| 6 | Relative value, correlation, dispersion trading | Full — [[correlation-trading]], [[dispersion-trading]], [[trading-earnings-jumps]] |
| 7 | Skew and term structure trading | Full — [[volatility-skew]], [[term-structure-trading]], [[volatility-regimes]], [[skew-trading]] |
| Appendix | Local vol, measuring hist vol, Greeks, capital structure arb | Partial — [[local-volatility]], [[greeks-for-vol-trading]] |

## Key Claims

- Implied volatility is on average overpriced relative to realised (the volatility risk premium)
- Skew is usually overpriced due to hedging demand — long skew only profits in jumpy vol regimes
- Skew and term structure are fundamentally linked: both rise when ATM implied falls because low-strike and long-maturity implieds are "sticky"
- The square root of time rule normalises both skew and term structure across maturities
- Volatility surfaces tend to move between sticky strike and sticky local vol regimes in normal markets
- Implied correlation is systematically overpriced due to structured product flow, making dispersion trading viable
- Theta-weighted dispersion gives the purest correlation exposure
