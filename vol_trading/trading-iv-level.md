---
type: concept
tags: [volatility-trading, relative-value, vega]
---

# Trading the Level of Implied Volatility

A distinct strategy from the standard VRP trade ([[implied-vs-realised-volatility]]). Rather than betting that IV exceeds RV (theta-gang / short vol), this strategy takes a **directional view on where IV itself will go** — buying or selling the level of implied volatility using far-dated, vega-dominant options. Per [[monetizing-iv-level-source]], this is one of the richest sources of edge in single-stock vol markets, particularly after dislocating events.

## Why Far-Dated Options

![[assets/iv-level-greeks-near-vs-far.png]]

Options sensitivity to IV (vega) grows with time, while gamma and theta shrink. For far-dated options (~1-2 years):

- **Vega is enormous** — a 1-point move in IV causes a large P&L swing
- **Gamma ≈ 0** — day-to-day stock moves have little impact
- **Theta ≈ 0** — time decay is slow, so there's no urgency to close

The result is a **near-linear position in IV level** — effectively a futures contract on implied volatility. A short far-dated straddle profits if IV falls toward fair value; a long profits if IV rises. Compared to near-dated options where gamma and theta dominate, far-dated options let you isolate the IV-level view cleanly.

> "Just like the person with 80 years left to live, it's the outlook on the future that matters — not what happens today." — [[alphagineth]]

## Where the Opportunity Comes From

### Post-Event Term Structure Elevation

![[assets/iv-level-post-event-persistence.png]]

When a near-term event causes a realized vol spike — a fund blowup, sector shock, meme squeeze — the entire term structure lifts, including far-dated options. But RV typically normalises within days of the event ending. IV, however, can stay elevated for weeks or months.

The window between "RV has normalized" and "IV has reverted" is the opportunity:
- Event is over → no new information justifying elevated back-month IV
- RV already back to baseline → confirms the shock was transient
- Far-dated IV still pricing a crisis that isn't happening → **sell it**

**Documented examples (per [[monetizing-iv-level-source]]):**
- Archegos blowup → DISCA and other holdings stayed elevated post-event
- ARKX IPO → illiquid options mispriced at far too high IV for the underlying composition
- TSLA → long-dated options at historically extreme levels relative to company size and peers
- KWEB → pricing higher than COVID vol despite the Chinese market issue being specific
- RIVN → options initiated at 150% IV on a new listing with illiquid back-months

### Structural Mispricing in Illiquid Far-Dated Options

Far-dated options have fewer participants and less liquidity. Market makers may mis-price them or leave them wide. Post-event, retail and institutional flow is concentrated on near-dated options; the back-month is often an afterthought. This creates persistent, exploitable mispricings.

## Two Pricing Methods

### 1. Absolute Value Pricing

Compare current IV to the stock's own pre-event baseline, confirmed by RV:

1. **Identify pre-event IV** — what was IV trading at before the shock? (e.g. DISCA ~55% before Archegos)
2. **Confirm event is over** — has RV returned to normal? If yes, there's no fundamental reason for elevated IV
3. **Set fair value** = pre-event IV (or a small premium if tail risk remains)
4. **Trade the gap** — if current IV >> fair value and the thesis holds, sell

### 2. Relative Value Pricing

Compare to a correlated peer's IV using a ratio:

1. **Find a correlated stock** (e.g. DISCA → FOXA, KO → PEP)
2. **Plot the IV ratio** over time — identify the historical average and range
3. **At the time of dislocation**, one stock's IV spikes while the peer's stays normal → ratio at extreme
4. **Trade the alpha leg** — sell the dislocated stock's IV (or trade the pair)

The two methods should converge on similar fair value. When both absolute and relative methods point to the same number, conviction is high enough to size up.

```
Example — DISCA post-Archegos:
  Absolute: pre-event IV = 55%, event over, RV normal → fair value ~55-60%
  Relative: DISCA/FOXA ratio avg ~1.1-1.2×, FOXA at 45-50% → DISCA fair ~55-60%
  Both methods agree → sold July straddles → IV reverted to ~55% → closed for profit
```

## Critical Warning

> **This is NOT "sell high IV."** IV is often high for a reason. The edge is in *pricing* IV — determining where it *should* be — and only trading when it is genuinely above (or below) fair value.

Selling vol into a genuine regime shift (e.g. a company that has permanently become more uncertain) when IV is elevated for good reason is how traders get blown up. The research burden is high:
- Is the event truly over?
- Has RV confirmed normalization?
- Does the correlated peer confirm the dislocation is stock-specific?
- Are there potential chain reactions that could keep vol elevated?

If IV moves against the position, revisit the thesis immediately. Don't hold through an IV spike without a clear answer for *why* it's moving against you.

## Related Pages

- [[implied-vs-realised-volatility]] — the complementary VRP strategy (IV vs RV, not IV level)
- [[term-structure-trading]] — term structure elevation after events is the setup
- [[greeks-for-vol-trading]] — vega mechanics underlying the trade
- [[low-vol-environment-source]] — cross-sectional IV/RV benchmarking (related pricing tool)
- [[monetizing-iv-level-source]] — primary source with DISCA, ARKX, RIVN case studies
