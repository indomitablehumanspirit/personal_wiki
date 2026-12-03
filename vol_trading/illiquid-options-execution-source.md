---
type: source
title: "Ultimate Guide to Selling Options Profitably PART 15 - The Key to Trading Illiquid Options"
author: "[[AlphaGiveth]]"
date_published: 2021-12-07
date_ingested: 2026-04-08
source_path: "raw/The Key to Trading Illiquid Options.md"
tags: [options, execution, liquidity]
---

# The Key to Trading Illiquid Options — AlphaGiveth

Part 15 of AlphaGiveth's Reddit series. Core argument: **execution is the difference between a profitable and unprofitable strategy** in illiquid options markets, because edge is small and leakage is large.

## Key Claims

1. **The mid price is meaningless in illiquid markets.** A single participant posting a new ask can shift the mid dramatically — the mid has no informational content when markets are thin. In liquid names (SPY, QQQ, AAPL), the mid is reliable because many sophisticated participants compete on both sides.

2. **Price options yourself.** Use Black-Scholes as a quoting convention: decide what IV you want to sell at, compute the corresponding dollar price, and only accept fills at or above that price. BS is used here purely as a translation tool (IV ↔ price), not as a true valuation model.

3. **Verify the IV you actually transacted at.** After a fill, reverse the calculation (input price → output IV) to confirm you got the vol level you intended. In the VOD example: targeting 50% IV, filling at $0.95 instead of $1.12 → actually sold at 40% IV, nearly erasing all edge (fair value ~35% IV).

4. **Edge determines your execution floor.** Set a minimum acceptable IV based on your fair value estimate plus margin for error. If fair value = 35% IV and market shows 50%, a reasonable floor might be 47% IV. Below that, the trade is no longer worth taking.

5. **Illiquid names are a retail opportunity.** Fewer participants → less efficient vol pricing → more room for a well-prepared retail trader to find edge. The obstacle is execution discipline, not market access.

## Connection to Existing Wiki

- [[illiquid-options-execution]] — concept page expanding on the mechanics and incorporating peer-based IV estimation
- [[implied-vs-realised-volatility]] — the edge (IV > RV) that this execution framework is designed to capture
- [[alphagineth]] — author entity page
