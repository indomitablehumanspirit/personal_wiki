---
type: source
title: "Ultimate Guide to Selling Options Profitably PART 7 — Calendar Spreads (Expert Level Lesson)"
author: "AlphaGiveth (u/bananaflows contributing)"
date_published: 2021-10-15
date_ingested: 2026-04-08
source_path: "raw/Calendar Spreads (Expert Level Lesson).md"
tags: [volatility-trading, options, calendar-spreads, term-structure]
---

# Calendar Spreads — AlphaGiveth

Reddit post by [[alphagineth]] (with material from u/bananaflows). Practitioner-level breakdown of calendar spread mechanics aimed at retail traders who already know the basics.

## Definition

A **long calendar spread**: sell the near-dated expiry, buy the far-dated expiry at the same strike. Max loss = debit paid.

A **short calendar**: the reverse — buy front, sell back.

## Surface-Level Greeks (ATM Calendar)

| Greek | Exposure | Implication |
|---|---|---|
| Delta | Neutral | Indifferent to direction at initiation |
| Gamma | Short | Fast price moves hurt |
| Theta | Long | Time decay is your friend |
| Vega | Apparently long* | Vol expansion appears beneficial |

*This is a common misconception — see Root-Time-Flat below.

## The Core Insight: Calendars Are a Forward Vol Trade

![[assets/calendar-forward-vol.png]]

A calendar doesn't express a view on the *level* of volatility. It locks in a **forward volatility price** — the implied vol of the back expiry *after* the front expiry has passed.

**Example:**
- Jun 1st, Jul IV = 40%, Sep IV = 35%
- The 30/90 forward vol implied by this structure ≈ **32%**
- Entering a Jul/Sep long calendar = buying forward vol at 32%

If Sep is trading above 32% when Jul expires → profit. Below 32% → loss.

The calendar is therefore a **relative value trade between gamma and vega**:
- You are short gamma (Jul leg) and hedging with vega (Sep leg)
- P&L comes from the relative richness of each leg vs. what was realized

## Gamma vs. Vega: The Relative Value Dynamic

Since realized vol (RVOL) and implied vol (IVOL) are highly correlated:
- When RVOL is high → IVOL is high → the vega leg (back month) holds value
- When RVOL is low → IVOL collapses → the vega leg loses, but the gamma leg (front month) profits

You rarely lose on both legs simultaneously or win on both. The trade is always a contest between the richness of gamma vs. the richness of vega.

## The Root-Time-Flat Vega Property

This is the key non-obvious insight: **calendars are not actually long vega in the conventional sense.**

Because both implied vol moves AND vega scale with √T, a parallel vol shock leaves calendar P&L roughly flat:

![[assets/calendar-root-time-flat.png]]

**Numerical proof** (from source, using AAPL ATM vegas):

| Tenor | Vega | √T Multiplier | IV Move | Dollar P&L |
|---|---|---|---|---|
| 30d | 17 | 3.48× | +35pts | **$595** |
| 60d | 24 | 2.46× | +25pts | **$600** |
| 90d | 29 | 2.01× | +20pts | **$580** |
| 120d | 34 | 1.74× | +17.5pts | **$595** |
| 1Y | 59 | 1.00× | +10pts | **$590** |

Every tenor made ~$590. A long Jul/Sep calendar sitting across any two of these legs would have made almost nothing — vega gains on the back cancel the gamma loss on the front.

This property is called **"root time flat"**: a calendar is vega-neutral to normal (√T) vol surface movements. See also [[term-structure-trading]] for the institutional framing of this.

## Where Alpha Actually Comes From: Non-Root Movements

Because calendars are root-time-flat, you only make money when the vol surface moves in a *non-√T* fashion — i.e., when one specific expiry moves disproportionately.

**Example — known catalyst not yet priced:**
- All expirations flat at 30%, but a pharma drug release is expected on Sep 1st
- Sep vol should be elevated vs. Jul/Aug, but isn't yet
- Trade: sell Aug, buy Sep → when Sep reprices to 40%, you profit
- Forward vol went from 30% to ~40%+ — that's your P&L

This is the only scenario where the calendar generates alpha on its vega leg.

## Term Structure Shock: The √T Mechanic

![[assets/calendar-term-structure-shock.png]]

If 1Y implied vol rises by 10pts, each shorter expiry rises by more — inversely proportional to √T:

```
New IV(T) = Old IV(T) + √(365/T) × 1Y_vol_move
```

| Tenor | Multiplier | New IV (from 30% base) |
|---|---|---|
| 30d | 3.48× | 65% (+35pts) |
| 60d | 2.46× | 55% (+25pts) |
| 90d | 2.01× | 50% (+20pts) |
| 120d | 1.74× | 47.5% (+17.5pts) |
| 1Y | 1.00× | 40% (+10pts) |

Traders can **fade non-root movements**: if 90d IV only moves to 45% when it "should" be at 50%, buy 90d and sell the surrounding expirations.

## Vol Cone for Richness / Cheapness

A **volatility cone** plots current IV for each tenor against its historical range. Use it to identify which maturities are currently rich or cheap relative to history.

**Reverse calendar signal**: flat term structure at high absolute levels (e.g., IV30 = IV120 = 80%) with high RVOL suggests back-month vol is expensive — consider a short calendar (sell back, buy front), expressing that gamma is cheap relative to vega.

## Related Pages

- [[term-structure-trading]] — Institutional framing of the same √T mechanics; calendar identification via power of surface movement
- [[implied-vs-realised-volatility]] — The RVOL/IVOL relationship that drives the gamma/vega dynamic
- [[alphagineth]] — Author entity
