---
type: concept
tags: [volatility-trading, correlation, dispersion]
---

# Dispersion Trading

Dispersion trading is the most popular method of trading [[correlation-trading|correlation]]. The trade is **short index implied volatility, long single-stock implied volatility** — effectively selling the overpriced implied correlation embedded in index options. Per [[trading-volatility-source]], dispersion is the dominant way to express a correlation view, despite being short vol of vol.

![[assets/dispersion-weighting-greeks.png]]

## The Basic Trade

- **Short** index volatility (via straddles, variance swaps, or vol swaps)
- **Long** basket of single-stock volatility
- Net position: **short implied correlation**
- Profits when realised correlation is lower than implied correlation

## Instruments for Dispersion

### Straddle (or Call) Dispersion
- Most liquid and transparent method
- Most competitive pricing (uses vanilla options)
- Labour-intensive: requires delta hedging (some firms offer for 5-10bp)
- Must monitor changing vega — risk of being right on correlation but losing from vega mismanagement
- **Tip from source**: OTM strangles may be better than straddles because they have a flatter vega profile (less sensitivity to spot moving away from strike), though less practical
- Using 90% strike rather than ATM allows selling higher levels of implied correlation
- **Returns are path dependent** — if half the stocks move up and half down, single stocks are away from strike while index straddle may still be ATM

### Variance Swap Dispersion
- Easier to see P&L from correlation trading
- Pre-2008: preferred method for many hedge funds
- **Post-2008: single-stock variance market essentially dead** due to severe losses from being short single-stock variance
- Now rare

### Volatility Swap Dispersion
- Alternative after single-stock variance market disappeared
- Outside of dispersion, vol swaps rarely trade

### Gamma Swap Dispersion
- Only "fire and forget" method — no rebalancing needed
- Gamma swap weights daily variance payout by closing price
- As a stock declines, its impact on index vol declines, and gamma swap payout similarly declines
- Never gained significant popularity despite theoretical elegance

## Weighting Schemes

The ratio of single-stock to index leg determines the Greeks:

### Theta-Weighted (Correlation-Weighted)
- Single-stock vega × vol = Index vega × vol (i.e., equal variance-weighted)
- Ratio of single-stock to index vega: `σ_Index / σ_SingleStock` (less than 1)
- **Greeks**: Theta = 0, Vega = Short, Gamma = Very short
- **Break-even**: Both legs move by the same **percentage** amount
- **Purest correlation exposure** — profits depend solely on difference between realised and implied correlation
- **P&L formula**: `P&L ∝ (ρ_implied - ρ_realised) × Σwᵢσ²ᵢ`
- Best for timing entry points, look at implied correlation levels

### Vega-Weighted
- Single-stock vega = Index vega
- **Greeks**: Theta = Short, Vega = 0, Gamma = Short
- **Break-even**: Both legs move by the same **absolute** amount (vol points)
- Can be thought of as theta-weighted dispersion + long single-stock vol position
- The vol position is a natural hedge (vol and correlation are correlated)
- **Gives hedged exposure to mispricing of correlation**
- For timing, look at difference between avg single-stock vol and index vol
- Empirically, this spread is not correlated to vol level — supporting vega-weighted as practical choice
- **Note**: Single-stock leg may be ~2-5% too large, but this slight over-hedge can be advantageous

### Gamma-Weighted (Not Recommended)
- Single-stock vega / vol = Index vega / vol
- Ratio: `σ_SingleStock / σ_Index` (greater than 1 — more single-stock than index)
- **Greeks**: Theta = Very short, Vega = Long, Gamma = 0
- Difficult to justify buying more single-stock vega than index when single stocks have higher implieds

## Summary Table

| | Theta-Weighted | Vega-Weighted | Gamma-Weighted |
|---|---|---|---|
| Theta | 0 | Short | Very short |
| Vega | Short | 0 | Long |
| Gamma | Very short | Short | 0 |
| SS vega vs Index | Less | Equal | More |
| Break-even move | Same % | Same pts | Same pts/vol |
| Correlation purity | Highest | Hedged | Lowest |

## Dispersion Is Short Vol of Vol (Volga)

```mermaid
flowchart LR
    A["Market Stress"] --> B["Correlation rises"]
    A --> C["Volatility rises"]
    B --> D["Short corr loses"]
    C --> E["Loss magnified\n(P&L x variance)"]
    D --> F["Short Volga:\nasymmetric P&L"]
    E --> F
    
    style F fill:#ffcdd2
```

The P&L of theta-weighted dispersion:
```
P&L = (ρ_implied - ρ_realised) × Σwᵢσ²ᵢ
```

Because correlation and volatility are correlated:
- When correlation spikes (you lose on correlation), volatility is also high → losses are magnified
- When correlation is low (you profit), volatility is also low → profits are reduced
- This asymmetry = **short volga**

Consequence: implied correlation of dispersion trades ~10 correlation points above correlation swap levels to compensate for this volga exposure. This doesn't necessarily mean dispersion is "free money" — the fair price of implied correlation for dispersion IS above average realised correlation.

## Breakeven Example

Starting: Index vol 20%, single-stock vol 25%, implied correlation 64%

If index vol rises 10pts to 30%:
- **Theta-weighted**: SS vol rises 50% to 37.5%. Correlation unchanged at 64%
- **Vega-weighted**: SS vol rises 10pts to 35%. Correlation rises to 73.5%
- **Gamma-weighted**: SS vol rises 8pts to 33%. Correlation rises to 82.6%

## Related

- [[correlation-trading]] — broader context and why correlation is overpriced
- [[variance-swaps]] — one instrument for dispersion legs
- [[volatility-skew]] — 90% strike dispersion can sell higher correlation
- [[greeks-for-vol-trading]] — volga exposure of dispersion
