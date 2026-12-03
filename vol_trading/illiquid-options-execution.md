---
type: concept
tags: [options, execution, liquidity, volatility-trading]
---

# Illiquid Options Execution

Trading illiquid options is not primarily a valuation problem — it is an **execution problem**. Once you have a view on fair IV, poor execution can eliminate all edge before the trade even begins. Per [[illiquid-options-execution-source]], execution is often the difference between a +EV and −EV strategy.

## The Mid Price Problem

In liquid markets (SPY, QQQ, AAPL), the bid-ask mid is a reliable estimate of fair value because many sophisticated participants compete aggressively on both sides. In illiquid markets:

- A single participant can shift the mid by posting a new bid or ask anywhere in the wide spread
- The mid has no informational content — it is just the arithmetic average of two arbitrary numbers
- "Getting filled at the mid" in an illiquid market can mean paying well above or below fair value

```
Example: bid $0.50 / ask $5.00 → mid $2.75
New participant joins at ask $3.50 → mid shifts to $2.00
Which is fair value? Neither.
```

## The Execution Workflow

```mermaid
flowchart TD
    A[Identify vol edge:\nIV >> RV estimate] --> B[Estimate fair IV\nfor illiquid name]
    B --> C[Use BS calculator:\nfair IV → target dollar price]
    C --> D[Set execution floor:\ntarget price − edge buffer]
    D --> E{Fill obtained?}
    E -->|Yes| F[Reverse-check:\ndollar price → actual IV]
    F --> G{Actual IV ≥ floor?}
    G -->|Yes| H[Trade on]
    G -->|No| I[Exit / reconsider]
    E -->|No fill above floor| J[Walk away]
```

## Pricing Fair IV for Illiquid Names

Black-Scholes is used here purely as a **quoting convention** — a lossless translation between dollar price and implied volatility. The hard problem is estimating fair IV in the first place. BS is silent on this: it prices an option given an IV input, not the IV itself.

### Limitation of Raw Historical IV

For illiquid names, own-history IV benchmarking (IV rank/percentile) can be unreliable:
- Sparse price history → noisy vol estimates
- Thin options market → IV from brokerage may be a stale or interpolated number
- Cannot distinguish whether a high IV reading reflects genuine richness or a data artifact

### Peer-Based Cross-Sectional IV Estimation

The most practical method for retail traders is to **anchor fair IV using liquid comparable names**:

1. Find 3–5 liquid stocks with similar characteristics: sector, market cap, beta, earnings cadence
2. For each peer, compute `IV/RV ratio` (e.g., IV30 / RV30)
3. Average the ratios to get a sector-representative risk premium multiple
4. Apply to the illiquid name's own realized vol:

```
Fair IV ≈ Illiquid_RV × Peer_IV/RV_ratio
```

**Example:** Illiquid stock RV = 35%. Comparable liquid peers trade at ~1.25× their RV on average. Fair IV ≈ 44%. If the market is showing 60% IV → 16 pts rich.

This differs from the [[implied-vs-realised-volatility|SPY cross-sectional benchmark]], which anchors to the macro risk premium. Peer-based estimation anchors to the *sector-specific* risk premium and is more appropriate when the illiquid name has idiosyncratic characteristics that diverge from the broad market.

Both methods can be combined: SPY ratio gives the macro floor, peer ratio adds sector-specific context.

### Replication Cost Adjustment

BS assumes costless continuous delta hedging. For illiquid underlyings, rehedging costs are real (wide stock spreads, low liquidity). A small premium should be added to any BS-derived theoretical price to account for the higher hedging cost. This is a further reason not to sell below your edge-based floor.

## Setting the Execution Floor

Edge = market IV − fair IV estimate. The minimum acceptable fill should leave:
- Enough buffer for model/estimation error
- Enough residual profit to justify the risk of an adverse move
- A margin reflecting hedging costs if delta-hedging

```
Example (from [[illiquid-options-execution-source]]):
Market IV: 50%
Estimated fair IV: ~35%
Gross edge: ~15 pts
Minimum acceptable fill: ~47% IV (leaves 12 pts edge after 3pt error buffer)
Walk away if unable to fill above 47% IV
```

## The Retail Opportunity

Illiquid names receive less analytical coverage → vol is priced less efficiently → larger and more persistent mispricings vs. liquid names. Retail traders with small capital have a structural advantage: they can operate in these low-capacity spaces that institutional flow cannot absorb.

The obstacle is not finding the opportunity — it is executing without leaking the edge. Knowing the vol line you are trading at, and refusing to move below your floor, is the core discipline.

## Related

- [[implied-vs-realised-volatility]] — the VRP that this execution framework is designed to capture; SPY-based cross-sectional benchmarking
- [[options-fundamentals]] — practical options mechanics
- [[illiquid-options-execution-source]] — source summary (AlphaGiveth Part 15)
