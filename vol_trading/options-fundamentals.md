---
type: concept
tags: [options, volatility-trading]
---

# Options Fundamentals

A light summary of practical option usage from [[trading-volatility-source]]. This page covers the non-obvious practical aspects — not textbook definitions.

## Key Practical Points

### Delta Is NOT Probability of Expiring ITM
- Delta accounts for the *amount* an option can be ITM, not just whether it will be
- Delta is always greater than or equal to the probability of expiring ITM (for calls)

### Choosing Expiry > Choosing Strike
- Expiry is the most difficult decision — timing is harder than direction
- Long vol strategies should have expiry just after the key date
- Expiry forces discipline: position expires, forcing a decision

### Strike Selection
- **ITM options**: Highest return for normal market moves (more delta per dollar of premium)
- **OTM options**: Highest return for abnormal/large moves (leverage)
- **Forwards are better** than options for pure directional plays (no vol exposure)

### Call Overwriting
- Implied vol is usually overpriced → selling options has positive expected return
- Best done on an **index** (more diversified, better liquidity)
- Near-dated options are best (fastest theta decay)
- ~25% delta calls are optimal (slightly OTM)
- Reduces portfolio volatility but also reduces equity risk premium exposure
- Enhanced (selective) call overwriting returns are likely to be arbitraged away

### Protection Strategies
- Cheapened by selling OTM put + OTM call (collar)
- Implied vol level is far more important than skew for put-spread pricing
- Collars are more sensitive to skew than to implied vol level
- Short vol against long put (e.g., calendar collar) performs well historically
- Median maturity of protection bought is ~4 months

### Volatility Trading via Options
- Delta hedging an option removes equity risk, leaving pure vol exposure
- Vol trading via calls and puts is identical (put-call parity)
- Gamma scalping: constant delta re-hedging locks in profit as underlying moves
- Long gamma: can sit on the bid and offer. Short gamma: must cross the spread
- Rule of thumb: **annualised vol = 16 × daily percentage move**

## Related

- [[implied-vs-realised-volatility]] — why selling options has positive expected return
- [[volatility-skew]] — why protection is expensive
- [[greeks-for-vol-trading]] — beyond basic delta/gamma
