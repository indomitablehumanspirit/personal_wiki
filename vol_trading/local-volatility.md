---
type: concept
tags: [volatility-trading, models]
---

# Local Volatility

Local volatility is the instantaneous volatility of a stock at a specific price and time. It is the foundation for understanding why [[volatility-skew|skew]] exists and when skew is fairly priced. Per [[trading-volatility-source]], the sticky local volatility regime is arguably the most realistic volatility model and the one where skew trades break even.

![[assets/local-vol-vs-bs-skew.png]]

## Key Relationships

### Black-Scholes Vol = Average of Local Vols
The Black-Scholes implied volatility of an option with strike K is approximately the average of the local volatilities along all possible paths from spot to strike K. This simplifies to:

```
σ_BS(K) ≈ average(σ_local(spot), σ_local(K))
```

Two critical consequences:

1. **ATM Black-Scholes vol = ATM local vol** (trivially, since both endpoints are the same)
2. **Black-Scholes skew = ½ × local volatility skew** (because BS vol is the average of local vol at spot and at strike)

### Example
- Local vol at 90% strike: 22%
- ATM local vol: 20%
- Local vol skew (90-100%): 2%
- BS implied at 90% strike: (22% + 20%) / 2 = 21%
- BS skew (90-100%): 1% = half of local vol skew

## Why This Matters for Skew Trading

When local volatility is static ([[volatility-regimes|sticky local vol regime]]):
- If spot falls 10%, ATM implied must reset to the (previously OTM) local vol at the new spot level
- This means ATM implied rises by the **local vol skew** = **twice the BS skew**
- This remark profit exactly compensates for [[skew-trading|skew theta]]
- Therefore: **skew is fairly priced if and only if local volatility is static**

## Local Volatility as a Model

- Local vol is the **only complete consistent volatility model** — it produces a unique volatility surface from any set of option prices
- It implies negative spot-vol correlation (unlike sticky delta)
- It is arguably the most realistic single model for medium time horizons

## Limitations

- In practice, local volatility is not constant — it shifts as market conditions change
- The model cannot capture jumpy vol regimes (where surfaces move more than local vol predicts)
- It is a useful benchmark for "fair" skew pricing, not a claim about actual dynamics

## Related

- [[volatility-regimes]] — local vol defines the break-even regime for skew
- [[skew-trading]] — skew theta equals remark profit under static local vol
- [[volatility-skew]] — BS skew = ½ local vol skew
