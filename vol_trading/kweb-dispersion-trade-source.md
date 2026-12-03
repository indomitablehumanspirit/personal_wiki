---
type: source
title: "Professional Trade Example: KWEB Implied Correlation Trade"
author: "AlphaGiveth"
date_published: 2021-12-22
date_ingested: 2026-04-08
source_path: "raw/Professional Trade Example (detailed walkthrough).md"
tags: [volatility-trading, correlation, dispersion, etf, trade-example]
---

# Professional Trade Example: KWEB Implied Correlation Trade

A detailed walkthrough of a real short-volatility trade in late 2021, targeting KWEB (China Internet ETF) during the Evergrande/regulatory selloff. The trade combined [[correlation-trading|implied correlation analysis]] with [[term-structure-trading|term structure observation]] to identify overpriced ETF volatility. Between the trader and associates, combined vega exposure reached -30,000 vega.

## Context

In July–August 2021, Chinese stocks fell ~35% amid the Evergrande crisis and mounting regulatory pressure on Chinese internet companies. KWEB IV spiked sharply. The critical question was not "is this high volatility?" but "is the implied volatility *too high* relative to what the situation actually warrants?"

This is the core distinction: **high volatility and expensive volatility are not the same thing**.

## The Distressed Market Framework

Market efficiency breaks down during crises. Under normal conditions, smart well-capitalised players have already arbitraged away most edges. But a major dislocating event temporarily disrupts these participants — some are forced to hedge, others are risk-limited, and flow imbalances open gaps in pricing that didn't exist before.

The analogy used: an Amazon warehouse fire. A junior ops manager would struggle to improve efficiency on a normal day. On the day of the fire, bottlenecks become obvious. The chaos creates opportunity for the observer who is not running from the fire.

## The Anomaly: ETF IV > Component IVs

Examining the 1-year IVs of KWEB's major holdings:

| Stock | 1Y IV |
|---|---|
| BIDU | ~42-43% |
| BABA | ~42-43% |
| JD | ~42-43% |
| TCOM | ~42-43% |
| **KWEB ETF** | **~45%** |

This directly violates the fundamental rule: [[correlation-trading|ETF implied vol should always be less than the weighted average of its components]] due to diversification. KWEB's IV was *higher* than its components — implying an impossible correlation above 100%.

## Implied Correlation Calculation

Using a spreadsheet of all KWEB components (weights + IVs), with Bloomberg supplementing for HK-listed stocks like Tencent (34% IV for Dec 2022), the team solved for KWEB's 2-year implied correlation:

**Result: 76% implied correlation**

Reference — typical implied correlations for major ETFs at the time:
- SPY, QQQ, EEM-type ETFs: 34-50%
- KWEB: **76%** ← extreme outlier

Fair value estimate (from historical KWEB realized correlation + cross-sectional comparison to peer ETFs): **45-50%** implied correlation, implying fair ETF IV of **~37%** vs the observed ~45%.

Edge: approximately **8 vol points**.

## Term Structure Fingerprint

Comparing the July 2021 (first spike) and August 2021 (second spike) term structures revealed a key asymmetry:

- **Near-dated (30-60 DTE)**: August spike roughly matched July peak — no new highs
- **Long-dated (1Y+)**: August spike *exceeded* July peak, making new highs at ~45% IV

Under the [[term-structure-trading#The Square Root of Time Rule|√T rule]], both spikes should have moved the curve proportionally. The back end being bid disproportionately higher pointed to a large participant **accumulating long vega in illiquid far-dated options** — bidding them up beyond what the fundamental situation justified. Low liquidity in far-dated KWEB options meant there were no efficient counterparties to absorb this flow.

This term structure asymmetry corroborated the implied correlation finding from a different angle.

## Trade Structure

Two approaches were considered:

| Approach | Description | Suitability |
|---|---|---|
| Full [[dispersion-trading\|dispersion]] | Buy component vol + sell KWEB vol | Hedged; capital-intensive; institutional |
| Outright short vega | Sell KWEB straddles | Simple; levered to the edge; retail-appropriate |

With high conviction in the edge, the author chose outright: **sold January 2023 $58 straddles** at ~$23 each.

Greeks at entry:
- Slight positive delta
- Minimal theta/gamma
- Dominant vega — near-linear bet on IV declining

**Predefined risk rules**: cut loss at 50% IV; take profit target at ~36% IV.

## Trade Management

KWEB price chopped between ~$47-$53 over the holding period, repeatedly returning to ~$50 (near the $58 straddle strike, given KWEB was near $50).

**Delta hedging decision**: Author chose *not* to hedge. Because price kept reverting to the entry level, gamma costs from hedging would have been unnecessary. Others who delta-hedged frequently locked in realized vol losses and captured less of the vega gain. The right delta hedging decision depended on the directional outlook — for a mean-reverting underlying, embracing variance (not hedging) was superior.

After ~2 months, KWEB IV fell to 38-39%. Author exited slightly above target (was aiming for 36%) because better trades had appeared — **capital opportunity cost became the exit trigger**, not the price target.

## Result

- Sold straddles at ~$23, bought back at ~$19
- **$4 ($400) per straddle** profit
- Position was sized up given high conviction in the edge

## Key Methods Demonstrated

- [[correlation-trading#ETF IV vs Component IV: A Direct Mispricing Signal|ETF IV > component IV as a mispricing signal]]
- [[correlation-trading#Practical Implied Correlation Workflow|Computing ETF implied correlation from a component spreadsheet]]
- [[term-structure-trading#Term Structure Shape as a Dislocation Fingerprint|Term structure comparison to fingerprint illiquid demand accumulation]]
- Outright short vega vs. full dispersion: retail pragmatism when edge is large
- Delta hedging as a discretionary choice driven by directional outlook
- Capital opportunity cost as an exit trigger

## Related Pages

- [[correlation-trading]] — theory and mechanics of implied correlation, practical calculation workflow
- [[dispersion-trading]] — the institutionally-preferred version of this trade
- [[term-structure-trading]] — term structure analysis and dislocation fingerprinting
- [[trading-iv-level]] — complementary framework for directional IV trades
- [[alphagineth]] — author's other posts in this wiki
