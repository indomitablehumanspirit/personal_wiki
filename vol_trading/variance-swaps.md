---
type: concept
tags: [volatility-trading, derivatives]
---

# Variance Swaps

Variance swaps are forward contracts on realised variance. They are a key instrument for [[volatility-regimes|volatility trading]], [[term-structure-trading]], and [[dispersion-trading]]. Per [[trading-volatility-source]], variance swaps give "pure" volatility exposure without the path dependency and strike selection issues of options.

## Mechanics

- Payout: `(σ²_realised - σ²_strike) × Notional`
- Notional is in "variance units" — often quoted as vega notional (variance notional = vega / (2 × strike))
- Variance notional = vega / 2σ_strike (proof in appendix of source)
- Can be replicated by a portfolio of options weighted by 1/K² (a log contract)

## Key Properties

### Variance Is Additive
Time-weighted variance is additive: `σ²₁₂ = (σ²₁T₁ + σ²₂T₂) / (T₁ + T₂)`

This is why:
- Forward variance can be calculated from two variance swap levels
- [[term-structure-trading|Term structure]] trades using variance swaps are equivalent to forward starting variance swaps

### P&L Characteristics
- **Convex in volatility**: Long variance profits more from vol increases than it loses from equivalent decreases (because variance = vol²)
- This convexity means variance swaps trade above ATM implied vol
- The gap (convexity adjustment) increases with vol of vol

### Variance vs Volatility Swaps
- Variance swaps: payout on σ², convex, more liquid (especially pre-2008)
- Volatility swaps: payout on σ, linear, less liquid
- Gamma swaps: variance swap with daily payout weighted by closing price — "fire and forget" for [[dispersion-trading]]

## Variance Swaps for Term Structure Trading

A long T₂ variance swap + short T₁ variance swap = forward starting variance swap (if weights are correct). This allows:
- Trading term structure without current vol exposure (zero theta and gamma)
- Still has vega exposure (sensitive to future expectations)
- Forward starting var swaps have fewer supply-demand imbalances than other forward products

## Single-Stock Variance Market

- Pre-2008: liquid, used extensively for [[dispersion-trading]]
- Post-2008: essentially dead for single stocks due to massive losses from short single-stock variance positions
- Index variance swaps remain liquid
- Alternative: volatility swaps and straddle dispersion

## Related

- [[dispersion-trading]] — variance swaps as one instrument for dispersion
- [[term-structure-trading]] — forward starting variance for term structure views
- [[implied-vs-realised-volatility]] — variance swaps directly express this view
- [[volatility-indices-and-futures]] — VIX is based on variance swap methodology
