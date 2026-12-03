---
type: concept
tags: [backtesting, lookahead-bias, walkforward, statistical-testing]
---

# Future Leak (Lookahead Bias)

Future leak is the illegal leakage of future knowledge into a backtesting or performance evaluation procedure. It is the single most dangerous pitfall in trading system development, because it produces systems that appear highly profitable in simulation but fail completely in live trading. According to [[testing-and-tuning-market-trading-systems]], even a 1% edge from future leak on an otherwise random system produces a visually compelling equity curve.

## The Obvious Form

The obvious form is using a price that wasn't yet known at decision time — e.g., computing an indicator using today's close to make a trade decision that is supposed to execute at today's open. Most developers are aware of this and avoid it.

## The Unobvious Form: IS/OOS Overlap with Multi-Bar Lookahead

This is far more dangerous precisely because it is non-obvious and easy to introduce while believing your walkforward is correct.

**The setup:** In model-based trading, your *target variable* looks ahead L bars (e.g., "what is the price change over the next 10 bars?"). Your *indicator* looks back B bars to compute a signal. During walkforward, the training set ends just before the OOS test block begins.

**The problem:** At the last case in the training set, your target variable looks ahead L bars into the OOS period. Your indicator also looks back B bars. The price bars that are shared between the indicator computation and the target computation are the source of the leak.

Specifically, the most recent `min(L, B) - 1` training cases have their target variable computed using OOS price bars. This means the model is partially trained on future data it will never actually have when trading live.

**The fix:** Omit exactly `min(LOOKAHEAD, LOOKBACK) - 1` cases from the trailing end of each training set.

### Quantitative Experiments (from Masters)

These experiments used a random walk (truly unpredictable market) with LOOKAHEAD=10. Expected median t-score ≈ 0.0 if the walkforward is correct.

| Setup | Median t-score | Fraction with p < 0.1 |
|---|---|---|
| ntest=50, omit=0, extra=0 | 5.35 | 0.920 |
| ntest=1, omit=0, extra=0 | **74.64** | 1.000 |
| ntest=1, omit=8, extra=0 | 1.88 | 0.588 |
| ntest=1, omit=9, extra=0 | -0.023 | 0.314 |
| ntest=1, omit=9, extra=9 | **-0.012** | **0.101** |

The correct result is a t-score near zero and a fraction near 0.1. Key findings:

- Missing omit entirely with a 1-bar test set (retraining every bar) is the *worst* case — t-score of 74.64 — because the test case immediately after the training set has the maximum possible IS/OOS overlap.
- Missing omit by just *one* case (omit=8 vs required 9) still produces t=1.88 on a random walk. Partial fixes are not safe.
- Omitting correctly eliminates bias (t≈0) but does not fix variance inflation (fraction still 0.314).

## Variance Inflation: The Second Problem

Even after omitting the correct number of cases, if LOOKAHEAD > 1, adjacent OOS trade returns are not independent — they share overlapping future price history. This serial correlation does not introduce bias, but it:

1. Inflates the error variance of your OOS performance estimate
2. Invalidates almost all standard statistical tests (p-values become anti-conservative — they are too small, making your system look better than it is)

**The fix:** After each OOS test case, advance the fold by LOOKAHEAD bars instead of 1 bar. Set `EXTRA = LOOKAHEAD - 1`. This guarantees no shared price history between adjacent OOS cases.

## The Correct Walkforward Parameters (Multi-Bar Lookahead)

```
OMIT  = min(LOOKAHEAD, LOOKBACK) - 1   ← eliminates IS/OOS bias
NTEST = 1                               ← one test case per fold
EXTRA = LOOKAHEAD - 1                  ← eliminates serial correlation
```

With these settings, the above experiments show t≈0 and fraction≈0.1 — statistically correct behavior on a random walk.

## The Strong Recommendation

Masters' strong recommendation is to avoid multi-bar lookahead entirely wherever possible. A system with a 1-bar lookahead needs no omission buffers and no extra advancement — vastly simpler and safer. See [[walkforward-analysis]] for the technique of converting indeterminate-lookahead systems to 1-bar-ahead systems.

## Future Leak in Cross-Validation

Cross-validation uses training data on *both* sides of the OOS block. This means guard buffers are needed on both sides of the OOS test block. You must omit `min(LOOKAHEAD, LOOKBACK) - 1` cases from the *end* of the pre-OOS training segment AND the *beginning* of the post-OOS training segment. See [[walkforward-analysis]].

## See Also

- [[walkforward-analysis]] — full algorithm and nested walkforward
- [[overfitting]] — related failure mode
- [[permutation-tests]] — detecting whether leak is inflating apparent performance
