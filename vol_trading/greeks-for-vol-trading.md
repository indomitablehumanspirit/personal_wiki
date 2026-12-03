---
type: concept
tags: [volatility-trading, greeks]
---

# Greeks for Volatility Surface Trading

Beyond the standard Greeks (delta, gamma, theta), volatility surface traders rely on higher-order Greeks that map directly to the moments of the probability distribution. Per [[trading-volatility-source]], vanna and volga are essential for [[skew-trading]] and understanding [[dispersion-trading]].

## Greeks ↔ Moments ↔ Surface Features

| Moment | Name | Greek | Position | P&L Driver | Dominant Maturity |
|---|---|---|---|---|---|
| 1st | Forward | Delta | Stock/futures | Price | N/A |
| 2nd | Variance | Vega | ATM options | Implied vol | Far-dated / all |
| 3rd | Skew | Vanna | Risk reversal (long put) | Skew (90-110%) | Medium-dated |
| 4th | Kurtosis | Volga | Butterfly (long wings) | Vol of vol | Near-dated |

![[assets/greeks-vega-vanna-volga.png]]

## Vega — Size of Volatility Position

- `dPrice/dVol` — change in option price per 1% move in implied vol
- Highest for ATM options
- Far-dated implieds are relatively flat → vega mainly matters for near-dated surface changes

### Power Vega
Since surfaces move in √T manner, **power vega = vega / √T** normalises for the fact that near-dated implieds are more volatile. Used in risk management systems to give comparable vol exposure across maturities.

## Vanna — Size of Skew Position

- `dVega/dSpot = dDelta/dVol`
- Measures how vega changes as spot moves (or equivalently, how delta changes as vol moves)
- **Positive for low spot** (if spot rises towards strike, vega increases) and **negative for high spot**
- Peaks for ~10-15 delta options
- The slope of vega plotted against spot

### Why Vanna Matters for Skew Trading

Vanna directly links skew to gamma through spot-vol correlation:
```
Vanna = dDelta/dVol
Since Vol ∝ Spot:
Vanna ∝ dDelta/dSpot = Gamma
```

This is why [[skew-trading]] is equivalent to second-order gamma trading. **Power vanna** (vanna × √T) should be compared to [[skew-trading|skew theta]] to identify skew trading opportunities.

## Volga — Size of Vol-of-Vol Position

- `dVega/dVol` — also called VOLatility GAmma or vega convexity
- Always positive (like gamma is always positive)
- Peaks for ~10-15 delta options (similar to vanna)
- **Options with high volga benefit from volatility of volatility** — just as high gamma benefits from high stock price volatility

### Volga and Smile

Volga creates the "smile" (4th moment) component of the volatility surface:
- High vol-of-vol → greater chance of implied vol moving enough for OTM options to become ITM
- This lifts OTM implieds on both sides → smile
- Kurtosis (smile) decays by 1/T, so it dominates **near-dated** surfaces

### Volga and Dispersion

[[dispersion-trading|Dispersion]] is **short volga**: when vol changes a lot, dispersion P&L worsens (losses magnified, profits reduced). This is why dispersion implied correlation trades ~10pts above correlation swap levels.

## The Smirk = Skew + Smile

The observed implied volatility curve for a given maturity is a combination:
- **Skew (vanna)**: Lifts low-strike puts, lowers high-strike calls. Dominates medium to far-dated maturities
- **Smile (volga)**: Lifts all OTM options symmetrically. Dominates near-dated maturities
- Near-dated: smirk = skew + smile (upside calls can have higher vol than ATM)
- Far-dated: both effects fade → implieds converge to flat

## Practical (Shadow) Greeks

### Vol Slide Theta
- As time passes, a fixed-strike option moves along the skew surface even if nothing else changes
- This creates a "vol slide theta" — the change in implied due to the constant smile rule
- Most important for near-dated expiries

### Anchor Delta
- When traders refresh their surface by changing key parameters, OTM options get a second-order delta adjustment
- This "anchor delta" exists because changing the surface reference point shifts all implieds

## Related

- [[skew-trading]] — where vanna and skew theta drive P&L
- [[dispersion-trading]] — where volga exposure is the key risk
- [[volatility-skew]] — what these Greeks are measuring on the surface
- [[local-volatility]] — the model where skew is fairly priced
