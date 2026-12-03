---
type: concept
tags: [volatility-trading, skew-trading]
---

# Volatility Skew

Skew is the difference in implied volatility for options with different strikes and the same maturity. For equities, skew is normally "inverted" — low strike implieds are higher than high strike implieds. Skew and [[term-structure-trading|term structure]] are fundamentally linked: they are two different cross-sections of the same volatility surface.

## Why Equities Have Negative Skew

Three reasons per [[trading-volatility-source]]:

1. **Big jumps in spot tend to be downward.** Unexpectedly bad events (bankruptcy, crisis) are more common than unexpectedly good ones. Positive drivers are normally anticipated.

2. **Leverage effect.** As stock price declines, leverage (debt/equity) increases, so risk and volatility increase. Volatility is correlated with leverage.

3. **Supply-demand.** Institutional demand for protective puts lifts low-strike implieds. Call overwriting by investors weighs on high-strike implieds.

## Skew and Term Structure Are Correlated

Both rise when ATM implied falls. Three reasons:

1. **Credit/bankruptcy risk** lifts both low-strike implieds (→ higher skew) and long-maturity implieds (→ higher term structure)
2. **Implied vol is "sticky" for low strikes and long maturities** — near-dated ATM implieds are more volatile, so when they fall, the gap to sticky low-strike and sticky far-dated implieds widens
3. **Implied correlation is sticky for low strikes and long maturities** (index only) — this adds an additional layer of skew/term structure correlation for indices

**Important**: Skew is *not* a reliable risk indicator because it is inversely correlated to ATM volatility. When vol is low, skew is high — this doesn't mean risk is high.

## Index Skew vs Single-Stock Skew

Index skew is always higher than average single-stock skew because:
- Implied correlation tends to 100% for low strikes (crisis = everything falls together)
- ATM correlation < 100% due to diversification
- So low-strike index vol ≈ single-stock vol, but ATM index vol < single-stock vol → larger gap = higher skew

**Diverse indices have higher skew** because they have lower ATM correlation (more diversification benefit) while low-strike correlation still tends to 100%.

## How to Measure Skew

Three methods, all roughly equivalent:

### 1. Third Moment (CBOE Skew Index)
- Mathematical definition: `SKEW = 100 - 10 × 3rd moment`
- Strike-independent but less intuitive

### 2. Strike Skew (Most Common)
- Fixed strike difference: 90%-100% or 90%-110%
- **Do NOT divide by volatility** — this is a common mistake. The correct measure is just the absolute difference. Dividing by vol creates a spurious negative correlation with vol level
- Empirically confirmed: R² ≈ 0 between 90%-110% skew and ATM vol level

### 3. Delta Skew
- `(25 delta put - 25 delta call) / 50 delta`
- Theoretically purest measure (widens strikes for high vol stocks)
- In practice R² = 93% with strike skew — virtually identical

## Skew Decay by Square Root of Time

![[assets/skew-sqrt-time-decay.png]]

Near-dated skew is higher than far-dated skew. Skew multiplied by √T is approximately constant across maturities (R² = 83% empirically on SX5E). This means:
- 3M skew ≈ 2× 1Y skew
- Skew across maturities can be compared by multiplying by √T
- Deviations from this relationship signal potential trading opportunities

## The Smirk: Skew + Smile

![[assets/smirk-decomposition.png]]

The actual implied vol curve is a combination of:
- **Skew (3rd moment)**: Lifts low-strike puts, lowers high-strike calls. Decays by √T. Dominates medium-dated maturities. Measured by [[greeks-for-vol-trading|vanna]]
- **Smile/kurtosis (4th moment)**: Lifts all OTM options (both puts and calls). Decays by T (faster than skew). Dominates near-dated maturities. Measured by [[greeks-for-vol-trading|volga]]

For far-dated maturities, both effects fade and implieds converge to a flat line.

## Skew Direction Can Flip

Skew is not always to the put side. Per [[understanding-trading-skew-source]], it reflects *perceived* risk direction for the current regime:

- **Normal equity:** put skew — tail risk is a crash
- **Post-squeeze meme stock (e.g. AMC Mar 2021):** call skew — tail risk is further short squeeze upside
- **Pharma awaiting drug approval:** call skew near the catalyst date

Each expiration carries its own skew, reflecting the market's view of the return distribution *for that specific window*. Near-dated and far-dated skew can point in different directions for the same stock if there is a known near-term catalyst.

## Related

- [[skew-trading]] — trading strategies based on skew
- [[volatility-regimes]] — determines whether skew trades are profitable
- [[term-structure-trading]] — the other dimension of the volatility surface
- [[greeks-for-vol-trading]] — vanna and volga as skew/smile measures
- [[understanding-trading-skew-source]] — practitioner framing with meme stock examples and trade structures
