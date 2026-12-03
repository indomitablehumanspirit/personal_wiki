---
type: concept
tags: [volatility-trading, derivatives]
---

# Volatility Indices and Futures

Volatility indices (VIX, vStoxx) and their listed futures/ETNs provide accessible instruments for volatility trading. Per [[trading-volatility-source]], these products have important structural features that make them behave differently from direct vol exposure.

## Volatility Index Calculation

Two methods:
1. **ATM implied based**: Average of ~8 ATM options. Older method
2. **Variance-based** (now standard): Uses the [[variance-swaps|variance swap]] replication formula (1/K² weighting of all strikes). Most indices now use this

### Differences Between Vol Indices and Variance Swaps
- Excluding very high/low strikes **lowers** the index value
- Discrete strike sampling **lowers** the index value
- Rolling noise depends on calculation method
- Interpolation between expiries usually **lowers** the value

## VIX Futures

### Pricing
- Price sits between forward variance and forward volatility
- Futures on vol indices are **short vol of vol** — as vol of vol is typically underpriced, futures tend to be overpriced
- Vol of vol can be backed out from the VIX future price

### Key Properties
- **Mean reversion** implies VIX futures delta < 1 (futures move less than the index)
- Delta is both time and volatility dependent
- R² of VIX futures vs VIX index declines as maturity increases
- VIX and S&P500 term structures are roughly parallel

## Volatility ETN/ETF Products

### Roll-Down Cost
- Open-ended vol products (like VXX) must roll futures monthly
- Positive term structure (normal condition) means buying expensive far-dated, selling cheap near-dated = **persistent drag**
- Longer-dated maturity products (like VXZ) have less roll cost but lower beta to VIX
- Front month or 4th month futures tend to offer the best risk/reward

### Structural Implications
- VIX product flow **steepens** term structure (constant rolling demand)
- VIX futures market is now similar in size to net S&P500 options market
- **Shorting VIX ETNs** can be profitable due to the roll-down drag, but carries tail risk

### ETN vs ETF
- ETN has **counterparty risk** (it's a bank's note), ETF does not
- Excess return products are superior to total return products

## Options on Volatility Futures

- Options are on the **future**, not the vol index itself
- Volatility term structure of vol options is **very negative** (near-dated vol of VIX >> far-dated)
- Comparing implied and realised vol is tricky: realised of VIX futures < implied of option on VIX future < realised of VIX index
- Options on vol futures have **positive skew** (upside calls more expensive), opposite to equity options
- Need to model with high vol of vol and mean reversion

## Related

- [[variance-swaps]] — the methodology underlying modern vol indices
- [[term-structure-trading]] — VIX term structure as a trading signal
- [[implied-vs-realised-volatility]] — VIX futures structurally overstate future vol
