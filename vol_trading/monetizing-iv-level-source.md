---
type: source
title: "Ultimate Guide to Selling Options Profitably PART 12 — Monetizing the Level of Implied Volatility (Big Brain Trading Strategy)"
author: "AlphaGiveth"
date_published: 2021-11-17
date_ingested: 2026-04-08
source_path: "raw/Monetizing the Level of Implied Volatility (Big Brain Trading Strategy).md"
tags: [volatility-trading, options, vega, relative-value]
---

# Monetizing the Level of Implied Volatility — AlphaGiveth

Reddit post by [[alphagineth]]. Introduces the strategy of trading the *level* of IV as a directional view, distinct from standard VRP / theta-gang approaches. Uses far-dated options as near-linear vega vehicles. Part 12 of the series.

For the full concept treatment, see [[trading-iv-level]].

## Core Distinction

Most retail options traders focus on selling IV that exceeds RV (collecting the VRP). This post describes a separate strategy: taking a view on *where IV itself will go* and expressing it via far-dated options where vega dominates.

**The trade**: sell a far-dated straddle when IV is above your estimated fair value. As IV reverts to fair value, the position profits almost purely from vega — very little gamma or theta noise.

## Far-Dated Greeks: The Mechanics

Long-dated straddle (~2 years) vs. near-dated (~1 week):

| Greek | Near-dated | Far-dated |
|---|---|---|
| Delta (net) | ~flat | ~flat |
| Gamma | Very high | Near zero |
| Theta | Very high | Near zero |
| Vega | Low | **Very high** |

Far-dated options are essentially a linear bet on the direction of implied volatility. A 21-vega move in one day (RIVN example in the source) illustrates the leverage available.

## Idea Generation: When to Look

Post-event elevation of the back-month term structure is the primary setup:

- A near-term event (fund blowup, sector shock, IPO, geopolitical) spikes the whole term structure
- RV normalises within days once the event ends
- Far-dated IV stays elevated for weeks — this is the window
- Illiquid far-dated options on new listings (RIVN, ARKX) are particularly susceptible to mispricing

**Documented trades:**
- **RIVN** — options launched at ~150% IV; sold January straddles; IV fell to 129% in one day (21 vegas)
- **DISCA** — Archegos blowup lifted IV from ~55% to 75-80%; sold July straddles post-event; IV reverted to ~55%
- **ARKX** — new ETF with illiquid options; 1Y options at 40% IV, estimated fair value 25%; IV crushed
- **TSLA** — long-dated options at historically extreme levels vs. company size and correlated assets
- **KWEB** — priced above COVID vol for a China-specific event

## Absolute Value Pricing

Steps:
1. Find pre-event IV baseline for the stock
2. Confirm RV has normalised (if yes, no structural reason for elevated IV)
3. Fair value ≈ pre-event IV (add a small premium only if tail risk persists)
4. Trade the gap between current IV and fair value

DISCA example: pre-event 55%, event over, RV back to normal → fair value 55-60%. Actual IV at 70% → ~15pts rich.

## Relative Value Pricing

Steps:
1. Find a correlated peer stock
2. Plot both IVs and the ratio over time — establish the historical average ratio
3. If the ratio is at an extreme, the dislocated stock's vol is mispriced
4. Trade just the alpha leg, or the pair (long lower-IV peer, short higher-IV dislocated stock)

DISCA example: DISCA/FOXA ratio averaged ~1.1-1.2×. Post-Archegos, FOXA at 45-50% IV, DISCA at 70% → ratio ~1.5×, far above average → DISCA should trade ~55-60%. Both methods agreed.

## Key Warning

> **Not about selling high IV. About selling IV that is genuinely above fair value after doing the work.**

IV is frequently elevated for good reason. The research burden is high — confirm the event is over, confirm RV has normalised, confirm the peer analysis corroborates, check for chain reactions.

Sizing up is only justified when the thesis is well-developed and both pricing methods converge.

## Related Pages

- [[trading-iv-level]] — full concept page with trade framework
- [[implied-vs-realised-volatility]] — complementary VRP strategy
- [[term-structure-trading]] — post-event term structure elevation is the setup
- [[alphagineth]] — author entity
