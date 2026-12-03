---
type: source
title: "Ultimate Guide to Selling Options Profitably PART 8 — Earnings IV Ramp Trading"
author: "AlphaGiveth"
date_published: 2021-10-18
date_ingested: 2026-04-08
source_path: "raw/Earnings IV Ramp Trading.md"
tags: [volatility-trading, options, earnings, term-structure]
---

# Earnings IV Ramp Trading — AlphaGiveth

Reddit post by [[alphagineth]]. Debunks the popular retail "IV ramp" strategy and reframes it as a bet on event vol richness/cheapness. Part 8 of the same series as [[calendar-spreads-source]].

## The IV Ramp: Popular Misconception

Retail traders observe that implied volatility rises steadily into an earnings announcement and falls sharply after. The naive strategy: buy options a few days/weeks before earnings and ride the IV rise.

**This is wrong.** The ramp is an illusion.

## Three Types of Volatility Around Earnings

Any option spanning an earnings date contains three distinct volatility components:

| Component | Description |
|---|---|
| **Ambient vol** | Normal day-to-day vol in the pre-event window |
| **Event vol** | Volatility associated with the earnings day itself (the jump) |
| **Diffuse vol** | Normal vol in the post-event window (from earnings to expiry) |

The displayed IV on your broker screen is a blended average of all three. **Event vol is what you are actually trading.**

## Why the Ramp Is an Illusion: The Conveyor Belt

![[assets/earnings-iv-ramp-illusion.png]]

Think of each calendar day as a box on a conveyor belt. The event day is a very large box; ambient days are small boxes. Displayed IV is the **average weight of all remaining boxes**.

**Example** (earnings in 5 days, ambient = 25%, event = 100%):

| Days remaining | Formula | Displayed IV |
|---|---|---|
| 5 | (25+25+25+25+100)/5 | **40.0%** |
| 4 | (25+25+25+100)/4 | **43.8%** |
| 3 | (25+25+100)/3 | **50.0%** |
| 2 | (25+100)/2 | **62.5%** |
| 1 | (100)/1 | **100.0%** |

The displayed IV rose from 40% to 100% — **but event vol never changed**. Small ambient boxes rolled off the belt, raising the average. There is no new information, no repricing. The ramp is purely mechanical.

> "Volatility is synthetic time" — an increase in IV is equivalent to adding time to expiration. The ramp *looks* like the option is getting more valuable, but you are simply watching ambient vol expire away.

## Event Vol Is Usually Stable

![[assets/earnings-event-vol-stability.png]]

When you strip out diffuse/ambient vol and isolate the event vol, it typically remains flat throughout the run-up. The displayed IV ramps every cycle; the underlying event vol does not. The rare exceptions — when event vol genuinely rises into the event — are the only situations where the naive "buy the ramp" trade actually works.

## Extracting Event Vol: The Math

**Day-count note**: formulas use T in calendar days (1 year = 365 days). The 1/365 factors cancel in the variance decomposition, so this is equivalent to using T in years. For trading-day convention, substitute T in trading days and use √252 in the final step.

**Step 1 — Compute diffuse vol** using the term structure (two expiries):

```
σ_diffuse = sqrt[ (σ²_far × T_far − σ²_near × T_near) / (T_far − T_near) ]
```

Example: 30d IV = 40%, 60d IV = 35%:
```
σ_diffuse = sqrt[(35² × 60 − 40² × 30) / 30] = 29.15%
```

**Step 2 — Back-solve for event vol** from the near-term option:

```
σ_event = sqrt[ σ²_near × T_near − σ²_diffuse × (T_near − 1) ]
```

Example (29 ambient days at 29.15%, 1 event day):
```
σ_event = sqrt[40² × 30 − 29.15² × 29] ≈ 152%
```

This links directly to the implied move framework in [[trading-earnings-jumps]]. Event vol can be converted to an implied % move for the stock:

```
Implied move ≈ σ_event / √365    (calendar days)
Implied move ≈ σ_event / √252    (trading days)
```

## The Correct Trade: Event Vol Richness / Cheapness

Once you have the event vol time series across historical earnings, you can compare current event vol to its historical average:

- **Current event vol < historical average** → event vol is cheap → buy a straddle/strangle (long the jump)
- **Current event vol > historical average** → event vol is rich → sell the jump

This is what traders should mean when they say "trading the IV ramp." The raw IV level is irrelevant; the signal is the relative cheapness of extracted event vol.

**Practical note:** delta hedge the position to offset theta drag while waiting for event vol to reprice.

A scanner approach: scan across single stocks for those whose current implied move is below their historical implied move distribution. These are the candidates.

## Key Takeaway

> The IV Ramp is not an IV ramp. It is an **implied move ramp** — and only worth trading when the implied move is cheap relative to history.

## Related Pages

- [[trading-earnings-jumps]] — institutional framing of the same jump extraction math; relative value trade structure
- [[term-structure-trading]] — diffuse vol extraction relies on the term structure
- [[calendar-spreads-source]] — same author; forward vol and root-time-flat concepts
- [[alphagineth]] — author entity
