---
type: concept
tags: [volatility-trading, skew-trading]
---

# Volatility Regimes

Four idealised regimes describe how a volatility surface moves when spot changes. The regime determines whether [[skew-trading|skew trades]] are profitable. According to [[trading-volatility-source]], markets tend to trade between sticky strike and sticky local vol in normal conditions.

![[assets/vol-regimes-surface-movement.png]]

## The Four Regimes

### 1. Sticky Delta (Sticky Moneyness)
- **What it means**: Constant implied volatility for strikes as a percentage of spot (e.g., ATM vol stays constant as spot moves)
- **Spot-vol correlation**: Positive (fixed strike implieds fall when markets decline)
- **When it occurs**: Long time horizons (months/years), calmly trending markets
- **Skew trade P&L**: Very unprofitable for long skew — both the surface remark and skew theta work against you
- **Intuition**: Over the long term, implied vol mean-reverts regardless of spot level. ATM vol is range-bound

### 2. Sticky Strike
- **What it means**: Constant implied volatility for options with the same fixed currency strike
- **Spot-vol correlation**: Zero (no surface movement)
- **When it occurs**: Calm/normal markets, medium time horizons
- **Skew trade P&L**: Unprofitable for long skew — no remark profit, but still pay skew theta
- **Intuition**: This is what "the surface doesn't move" looks like. Note: trader systems can give an illusion of sticky strike for very short time horizons because they don't re-mark until asked for a firm quote

### 3. Sticky Local Volatility
- **What it means**: Local (instantaneous) volatility stays constant. Since Black-Scholes vol is the average of local vols along the path, ATM implied moves when spot moves
- **Spot-vol correlation**: Negative (ATM implied rises when markets fall)
- **When it occurs**: Normal to slightly stressed markets, medium time horizons
- **Skew trade P&L**: Break-even — the profit from surface remark exactly compensates skew theta
- **Key insight**: This is the *fair value* regime for skew. Skew is fairly priced if and only if ATM vol moves by twice the skew for a given move in spot
- **Realised skew** = 1 in this regime

### 4. Jumpy Volatility
- **What it means**: Excessive jump in implied volatility for a given move in spot
- **Spot-vol correlation**: Very negative
- **When it occurs**: Short time horizons (days/weeks), panicked markets, immediately after a crash or during a sharp bounce
- **Skew trade P&L**: **Profitable for long skew** — surface remark exceeds skew theta
- **Realised skew** > 1

## Summary Table

| Characteristic | Sticky Delta | Sticky Strike | Sticky Local Vol | Jumpy Vol |
|---|---|---|---|---|
| Sentiment | Calm/trending | Normal | Normal | Panicked |
| Time horizon | Long term | Medium term | Medium term | Short term |
| Spot-vol correlation | Positive | Zero | Negative | Very negative |
| Long skew P&L | Very negative | Negative | Zero | Positive |
| Realised skew | -1 | 0 | 1 | >1 |

## Regime Identification Flowchart

```mermaid
flowchart TD
    A[Observe spot-vol correlation] --> B{Time horizon?}
    B -->|Long term / months+| C{Market trending calmly?}
    C -->|Yes| D["Sticky Delta\n(realised skew = -1)\nShort skew"]
    C -->|No| E{Vol spiking?}
    B -->|Medium term| F{Surface moving with spot?}
    F -->|No movement| G["Sticky Strike\n(realised skew = 0)\nShort skew"]
    F -->|Moderate negative correlation| H["Sticky Local Vol\n(realised skew = 1)\nSkew fairly priced"]
    B -->|Short term / days| I{Market panicked?}
    I -->|Yes - crash/bounce| J["Jumpy Vol\n(realised skew > 1)\nLONG skew"]
    I -->|No| F
    E -->|Yes| F

    style D fill:#ffcdd2
    style G fill:#ffe0b2
    style H fill:#c8e6c9
    style J fill:#bbdefb
```

## Practical Implications

- **To determine whether to go long or short skew**, you need to estimate which regime the market is in
- **The realised skew metric** (surface movement / skew) quantifies the regime: skew profit is proportional to (realised skew - 1)
- **Example**: If 1Y 90%-100% skew is 25bp per 1% spot move, the surface must rise by 25bp per 1% decline for skew to be fairly priced. More than 25bp = jumpy vol = long skew profitable

## Related

- [[skew-trading]] — how to trade based on regime identification
- [[volatility-skew]] — what skew is and how to measure it
- [[local-volatility]] — the model underlying the fair-value regime
