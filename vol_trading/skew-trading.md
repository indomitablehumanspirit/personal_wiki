---
type: concept
tags: [volatility-trading, skew-trading]
---

# Skew Trading

Skew trading involves taking a view on whether the [[volatility-skew|skew]] of a volatility surface is cheap or expensive. According to [[trading-volatility-source]], skew is usually overpriced — long skew trades typically lose money. Understanding [[volatility-regimes]] is essential to determining when long skew can be profitable.

![[assets/skew-pnl-by-regime.png]]

## Core Mechanics

### Long Skew Position
The standard long skew trade is a **risk reversal**: long an OTM put + short an OTM call, delta hedged. This position:
- **Pays skew theta** — the put has higher implied vol than the call, so you pay more per unit of gamma on the put leg
- **Profits from negative spot-vol correlation** — when markets fall, the put becomes more ATM (dominant driver of value) and the vol surface remark lifts its value. Vice versa when markets rise

### The P&L Equation

**Skew profit ∝ (realised skew - 1)**

Where realised skew = (movement of surface) / (skew between strikes):
- Realised skew = -1 → sticky delta regime → long skew very unprofitable
- Realised skew = 0 → sticky strike regime → long skew unprofitable (pay skew theta, no remark)
- Realised skew = 1 → sticky local vol regime → long skew breaks even
- Realised skew > 1 → jumpy vol regime → **long skew profitable**

### Skew Is Fairly Priced When ATM Moves by Twice the Skew

For a move in spot from S₀ to S₁:
```
ATM(time 1) = ATM(time 0) + skew × (1 + realised skew)
```
Under sticky local vol (fair pricing), realised skew = 1, so ATM moves by `2 × skew`. If it moves by more, you're in jumpy vol territory and long skew profits.

**Example**: If 1Y 90%-100% skew is 25bp per 1%, the surface must rise by 25bp for each 1% decline for skew to be fairly priced. More than 25bp = profitable for long skew.

## Why Skew Is Usually Overpriced

1. **Hedging demand** — excessive demand for downside puts (protection) relative to supply
2. **Short vol + long skew combination** — traders who are short vol often hedge with long skew (OTM puts), and the vol profits more than compensate for overpaying on skew
3. Markets typically trade between sticky strike and sticky local vol, both of which are ≤ break-even for long skew

## Skew Trading ≈ Second-Order Gamma Trading

The mathematical equivalence:
```
Vanna = dVega/dSpot = dDelta/dVol
Since Vol ∝ Spot (negative correlation):
Vanna ∝ dDelta/dSpot = Gamma
```

**Intuitively**: When you're long skew and the market falls:
1. The put becomes more ATM (primary driver of value)
2. Rising vol increases the put's delta (it gets more negative)
3. You have to **buy more stock** to stay delta hedged
4. When the market rises, you **sell stock**
5. This buy-low/sell-high pattern is identical to gamma scalping

### Identifying Opportunities
Compare **power vanna** (vanna × √T) to skew theta across strikes to find where skew is cheap or expensive. This is equivalent to comparing gamma to gamma theta.

## Skew Theta

Skew theta is the cost of being long skew — the difference in cost-of-gamma between an OTM option and an ATM option.

```
Total theta = gamma theta + skew theta
```

- **Gamma theta** pays for gamma exposure — identical per unit of dollar gamma for all strikes if implieds are flat
- **Skew theta** is the additional cost from skew — strikes below ATM pay more per unit of gamma because their implied is higher
- If skew is flat, skew theta = 0 and all strikes have the same cost of gamma

## Skew Trading Decision Framework

```mermaid
flowchart LR
    A[Measure realised skew] --> B{Realised skew value?}
    B -->|"> 1"| C["Long skew\n(buy risk reversal)"]
    B -->|"= 1"| D["Skew fairly priced\n(no edge)"]
    B -->|"< 1"| E["Short skew\n(sell risk reversal)"]
    
    C --> F["Monitor: jumpy vol\nregimes are short-lived"]
    E --> G["Most common outcome:\nskew is usually overpriced"]
```

## Delta Considerations

The delta of an option depends on the vol regime:
- **Sticky strike**: delta = Black-Scholes delta (no adjustment needed)
- **Sticky delta**: delta > BS delta for calls (vol rises with spot → more upside)
- **Sticky local vol**: delta < BS delta for calls (vol falls with spot → less upside)

Traders who don't adjust their delta for the regime are implicitly taking a skew view.

## Time Series Scanning Workflow

Per [[understanding-trading-skew-source]], a practical process for finding skew mean-reversion trades:

1. **Scan** for stocks with elevated skew rank (analogous to IV rank)
2. **Plot** the skew time series — gauge the move vs. its 1-2 year historical range
3. **Compare across expiries** — identify which maturity is most out of line
4. **Ask why** — is there a rational catalyst, or is the market overreacting?
5. **Trade the reversion** via risk reversal if the move seems irrational

The risk reversal profits on both skew reversion and directional delta, making it the optimal vehicle.

## Unbalanced Butterfly (1-3-2) into Steep Call Skew

When call skew is at a historical extreme, OTM calls are expensive. This can be exploited to build a high-R:R bullish structure:

![[assets/skew-132-fly-payoff.png]]

**Structure:** Buy 1× ATM call · Sell 3× OTM call · Buy 2× further OTM call (hedge)

- The elevated call skew means the 3 short OTM calls generate outsized premium, financing the ATM purchase cheaply
- The 2 far OTM calls cap loss if the stock gaps through the short strikes
- Typical R:R: ~14:1 (e.g. $65 debit, $935 max payout)

**Best conditions:** steep call skew + bullish directional view. Particularly effective around earnings when near-dated call skew spikes. Complement with [[trading-earnings-jumps]] analysis to confirm the implied move is cheap.

## Related

- [[volatility-skew]] — measuring and understanding skew; skew direction can flip
- [[volatility-regimes]] — which regime determines skew trade profitability
- [[term-structure-trading]] — the other axis of surface trading
- [[greeks-for-vol-trading]] — vanna and volga mechanics
- [[understanding-trading-skew-source]] — practitioner source with scanning workflow and 1-3-2 fly example
