---
type: source
title: "Ultimate Guide to Selling Options Profitably PART 9 — Understanding and Trading Skew"
author: "AlphaGiveth"
date_published: 2021-10-19
date_ingested: 2026-04-08
source_path: "raw/Understanding and Trading Skew.md"
tags: [volatility-trading, options, skew-trading]
---

# Understanding and Trading Skew — AlphaGiveth

Reddit post by [[alphagineth]]. Practitioner introduction to skew: what it is, why it exists, how it changes, and two concrete trade structures. Part 9 of the same series as [[calendar-spreads-source]] and [[earnings-iv-ramp-source]].

For deeper institutional mechanics, see [[volatility-skew]] and [[skew-trading]].

## What Skew Is

Skew = the difference in implied volatility between OTM puts and OTM calls at the same maturity. It reflects supply/demand across the strike chain and tells you two things:

1. **What direction the market thinks the most likely move is**
2. **Where the market thinks the tail risk lies**

## Why Equities Have Put Skew: The Return Distribution

Stock returns are not normally distributed. The "escalator up, elevator down" pattern produces a **negatively skewed** return distribution:

- Most frequent daily return: small positive move
- Tail risk: large sudden moves *down*

Because options price the future distribution of returns, put options are more expensive than calls — they protect against the heavier left tail. The world is broadly long equity, so institutional demand for downside puts (pension funds, etc.) vs. call overwriting supply creates persistent structural put skew.

## Skew Can Flip Direction

Skew always reflects *perceived* risk direction — it is not always to the put side.

**AMC example (meme stock squeeze):**
- Nov 2020: normal put skew — risk was the stock going to zero
- Mar 2021 (post-squeeze): heavy **call skew** — risk was the stock continuing to moon

The option market repriced to reflect where the actual tail risk had moved. OTM calls went from cheaper than puts to more expensive.

**Rule:** ask "what direction is the risk?" and the skew will answer.

## Skew Is Per-Expiry

Each expiration has its own skew because each expiry reflects the market's view of the return distribution *for that specific time window*. Near-dated expirations may have steep call skew around a short-term catalyst; far-dated expirations may show normal put skew for the same stock.

## Trade 1: Mean-Reversion on Skew Time Series

When skew reaches a historical extreme, fade it — the market is likely overreacting.

**Workflow:**
1. **Scan** for stocks with elevated skew rank (like IV rank, but for skew)
2. **Plot** the skew time series to gauge the move vs. historical range
3. **Compare across expiries** — find where skew is most out of line
4. **Ask why** — is the skew elevated for a rational reason, or is the market overreacting?
5. **Trade** if you believe the skew will revert

**Vehicle:** risk reversal (long OTM put + short OTM call, or reverse). The risk reversal profits from both skew reversion AND from being positioned in the direction of the expected move. Per [[skew-trading]], this is the standard long/short skew structure.

**Example:** TSLA 30-DTE put skew reached a 2-year high. A risk reversal betting on reversion would profit as skew normalised and also benefit from positive delta if TSLA rallied.

## Trade 2: Unbalanced Butterfly (1-3-2) into Steep Call Skew

When call skew is at an extreme, the OTM calls are expensive. This can be monetised to construct a high-R:R bullish structure.

![[assets/skew-132-fly-payoff.png]]

**Structure:** Buy 1× ATM call, Sell 3× OTM call, Buy 2× further OTM call (hedge)

- **Why sell 3 OTM calls?** Because call skew is steep, the OTM calls are expensive — you receive elevated premium financing the ATM purchase
- **Why buy 2 further OTM?** Caps the loss if the stock blows through the short strikes
- **Result:** Net debit of ~$65, max payout ~$935 (~14:1 R:R)

**When to use:** steep call skew + bullish directional view. Particularly effective around earnings when near-dated call skew is at its highest. See [[trading-earnings-jumps]] for the earnings context.

**Key insight:** the skew is doing the work — you are being paid to take on the upside position *because* OTM calls are mispriced to the expensive side.

## Conclusion

Skew is a window into market-implied risk perception. Knowing it is not itself an edge — understanding *why* it is where it is, and identifying when the market is wrong, is where the edge comes from.

## Related Pages

- [[volatility-skew]] — measuring skew, why it exists, √T decay, smirk decomposition
- [[skew-trading]] — regime-based P&L mechanics, risk reversals, skew theta
- [[trading-earnings-jumps]] — 1-3-2 fly is particularly effective around earnings
- [[alphagineth]] — author entity
