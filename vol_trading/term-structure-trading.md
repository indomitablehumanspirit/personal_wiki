---
type: concept
tags: [volatility-trading, term-structure]
---

# Term Structure Trading

Term structure is the difference in implied volatility for options with different maturities and the same strike. Trading term structure exploits supply-demand imbalances across the maturity spectrum. Per [[trading-volatility-source]], the square root of time rule is central to identifying these opportunities.

![[assets/term-structure-shapes.png]]

## Normal Term Structure Shape

Term structure is **normally upward sloping** (far-dated implieds > near-dated implieds) because:
- Realised vol mean-reverts over ~8 months on average
- Near-dated implieds spike with realised vol but are expected to normalize
- Far-dated implieds stay relatively stable (they span complete economic cycles)
- Risk aversion and supply-demand imbalances for long maturities

**When equity markets decline**, term structure **inverts** (near-dated implieds spike above far-dated). The slope of inverted term structure is steeper than the slope of normal upward-sloping term structure.

## Implied vs Realised Volatility Cone

Key observations from the volatility cone:
- **Implied vol > realised vol** on average (the [[implied-vs-realised-volatility|volatility risk premium]])
- **Implied vol is less volatile** than realised vol for near-dated maturities (because implieds are forward-looking averages of possible outcomes)
- This effect fades for longer maturities, potentially due to supply-demand imbalances

## The Square Root of Time Rule

The fundamental model for how vol surfaces move:

```
Implied vol move for maturity T = (1-year implied move) / T^p
```

Where **p = 0.5** is the square root of time rule. In practice, p ≈ 0.44 (surfaces move mostly in √T manner but sometimes in parallel).

- **p = 0**: Parallel move (all maturities move the same amount)
- **p = 0.5**: Square root of time (standard model)
- **p = 1**: Only near-dated moves

### Implications
- 1Y implied moves half the amount of 3M implied
- 4Y implied moves half the amount of 1Y implied
- **Power vega** = vega / √T accounts for this in risk management

## Normalising Term Structure for Comparison

Different (T₂ - T₁) term structures can be compared by multiplying by:

```
√(T₂ × T₁) / (√T₂ - √T₁)
```

This normalises any term structure against the 1Y-3M term structure (normalisation factor = 1 for 1Y-3M). Empirically R² = 80% on SX5E between normalised 6M-3M and 1Y-6M term structures.

## Identifying Term Structure Trades

![[assets/calendar-trade-identification.png]]

### Using the Power of Surface Movement
Compare the observed power of vol surface movement to the expected 0.5:

| Scenario | Power | Action |
|---|---|---|
| Vol rises, power < 0.5 (too parallel) | Near-dated hasn't risen enough | **Short calendar** (long near, short far) |
| Vol rises, power > 0.5 | Near-dated has risen too much | **Long calendar** (short near, long far) |
| Vol falls, power < 0.5 | Near-dated hasn't fallen enough | **Long calendar** |
| Vol falls, power > 0.5 | Near-dated has fallen too much | **Short calendar** |

### Calendar Trades
- 1×1 calendars (long one far-dated, short one near-dated option) remain approximately constant if surfaces move in √T manner
- Therefore calendars profit from *deviations* from √T movement
- Calendars are indifferent to the level of volatility — only sensitive to the relative movement across maturities

### Forward Volatility: What the Calendar Actually Prices

Per [[calendar-spreads-source]], a calendar locks in a **forward volatility** — the implied vol of the back expiry *after* the front expiry has passed. This is the cleanest framing of what you are buying or selling:

> Sell Jul (40 IV), Buy Sep (35 IV) → locked in 30/90 forward vol at ~32%.
> If Sep IV > 32% when Jul expires → profit. If Sep IV < 32% → loss.

The calendar is therefore a **relative value trade between gamma and vega**, not a directional vol bet. Because RVOL and IVOL are highly correlated, you rarely lose on both legs or profit on both — the contest is always gamma richness vs. vega richness.

### Root-Time-Flat: Calendars Are Not Long Vega

![[assets/calendar-root-time-flat.png]]

A calendar *appears* long vega but is actually **root-time-flat**: because both ivol moves AND vega scale with √T, a normal parallel vol shock produces approximately equal dollar P&L across all maturities, leaving the calendar's net P&L near zero.

| Tenor | Vega | IV Move (1Y +10pts shock) | Dollar P&L |
|---|---|---|---|
| 30d | 17 | +35pts | $595 |
| 60d | 24 | +25pts | $600 |
| 90d | 29 | +20pts | $580 |
| 120d | 34 | +17.5pts | $595 |
| 1Y | 59 | +10pts | $590 |

Every tenor makes ~$590 — the two legs of any calendar across these tenors roughly cancel. Alpha therefore comes exclusively from **non-root movements**: one expiry moving disproportionately relative to the √T expectation (e.g., a catalyst priced into Sep but not Aug).

### Using Variance Term Structure
- Variance term structure eliminates the need to choose a strike (ATM moves with spot)
- Variance term structure ≈ ATM term structure despite variance being long skew
- This works because the increased skew of near-dated options is offset by the time value effect of OTM options

## Supply-Demand Imbalances by Maturity

The following flow patterns create trading opportunities:

| Maturity | Flow | Effect |
|---|---|---|
| Near-dated (< 6M) | Call overwriting (single stock) | Weighs on implieds |
| Medium (6M-2Y) | Protection buying (index) | Lifts implieds |
| Long-dated (2Y+) | Structured products, convertible bonds | Lifts implieds |

Index term structure is typically steeper than single-stock term structure because structured product and protection flow is concentrated on indices.

## Term Structure Shape as a Dislocation Fingerprint

When the same underlying experiences two separate volatility spikes, overlaying both term structures reveals *where* supply-demand is most distorted — and whether the distortion has a structural cause worth trading.

```mermaid
flowchart TD
    A["Vol Spike 1\n(baseline reference)"] --> C["Overlay both\nterm structures"]
    B["Vol Spike 2\n(current)"] --> C
    C --> D{"Do long-dated expirations\nmake new highs in Spike 2?"}
    D -- "Yes — back end bid\nmore than front" --> E["Large player accumulating\nlong vega in illiquid far-dates\n→ Far-dated vol artificially rich"]
    D -- "No — proportional\nor front-led" --> F["Standard crisis repricing\nNo structural edge in the curve"]
    E --> G["Action: sell far-dated vol\nor long calendar\n(short far, long near)"]

    style E fill:#ffcdd2
    style G fill:#c8e6c9
```

The key insight: long-dated options are significantly more illiquid than near-dated. A large buyer accumulating long-vega exposure at the back of the curve bids those contracts up disproportionately — because there are no efficient counterparties to absorb the flow. Under the [[#The Square Root of Time Rule|√T rule]], both spikes should move the curve proportionally. Back-end excess reveals structural demand, not fundamental repricing.

**KWEB example** (from [[kweb-dispersion-trade-source]]): In July 2021, all expirations spiked. In August 2021, near-dated options stayed *below* July highs, but 1Y+ options made *new highs* at ~45% IV. This fingerprint corroborated the [[correlation-trading#Practical Implied Correlation Workflow|implied correlation analysis]] that showed KWEB far-dated vol was mispriced by ~8 vol points. The likely cause: an institution accumulating long vega in illiquid KWEB LEAPS.

**Practical check**: Plot the term structure at two recent vol peaks on the same chart. Which expirations exceeded the prior peak? Those are the candidates for mean reversion.

## Forward Starting Products for Term Structure

Trading via long + short variance swap = forward starting variance swap. Benefits:
- Zero theta and gamma (no exposure to current realised vol)
- Still has vega exposure (sensitive to future expectations)
- Forward starting var swaps have fewer imbalances than other forward products

## Related

- [[volatility-skew]] — the other dimension of the vol surface (linked to term structure)
- [[volatility-regimes]] — determines surface dynamics
- [[variance-swaps]] — instrument for term structure trading
- [[volatility-indices-and-futures]] — listed products for term structure views
- [[calendar-spreads-source]] — retail-facing practitioner breakdown of forward vol and root-time-flat mechanics
