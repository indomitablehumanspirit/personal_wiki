# Walkforward Analysis and Future Leak

## Parameters

| Parameter | Meaning |
|---|---|
| LOOKBACK | Bars used to compute the indicator |
| LOOKAHEAD | Future bars used to compute the target |
| NTRAIN | Cases in each training set |
| NTEST | Cases in each OOS block |
| OMIT | Cases dropped from the trailing edge of the training set |
| EXTRA | Additional cases skipped between folds |

## Algorithm

1. `OOS_START = NTRAIN` (to use the full history).
2. Train on cases `[OOS_START - NTRAIN, OOS_START - OMIT - 1]`.
3. Test on `[OOS_START, OOS_START + NTEST - 1]`; save OOS results.
4. `OOS_START += NTEST + EXTRA`.
5. Repeat until data is exhausted; pool all OOS returns.

## Future Leak

**Obvious form:** using a price not yet known at decision time (today's close for a trade at today's open).

**Unobvious form (multi-bar lookahead):** at the end of the training set, the target looks LOOKAHEAD bars into the OOS period. The last `min(LOOKAHEAD, LOOKBACK) - 1` training cases share price bars with OOS data.

Two separate problems, two fixes:

| Problem | Effect | Fix |
|---|---|---|
| IS/OOS overlap | Bias (inflated OOS) | `OMIT = min(LOOKAHEAD, LOOKBACK) - 1` |
| Adjacent OOS returns share future prices | Serial correlation: variance inflation, p-values too small | `NTEST = 1`, `EXTRA = LOOKAHEAD - 1` |

Masters' random-walk experiment (LOOKAHEAD=10; correct answer is median t ≈ 0 and fraction p<0.1 ≈ 0.1):

| Setup | Median t | Frac p<0.1 |
|---|---|---|
| ntest=50, omit=0, extra=0 | 5.35 | 0.920 |
| ntest=1, omit=0, extra=0 | 74.64 | 1.000 |
| ntest=1, omit=8, extra=0 | 1.88 | 0.588 |
| ntest=1, omit=9, extra=0 | -0.023 | 0.314 |
| ntest=1, omit=9, extra=9 | -0.012 | 0.101 |

Lessons: omit fixes bias but not variance; a one-case shortfall still leaks; retraining every bar with no omit is the worst case. A useful self-test: run the walkforward on a random walk and confirm t ≈ 0.

**Strong recommendation:** avoid multi-bar lookahead. With 1-bar lookahead: `OMIT = 0`, `EXTRA = 0`, any NTEST.

## Converting Indeterminate-Lookahead Systems to 1-Bar

For systems that enter on one rule and exit on another, record each bar's contribution: `position (+1 long, -1 short, 0 flat) × next-bar price change`. Result: no omit buffers, finest statistical granularity, and a seamless handoff to live trading (last fold's final position carries over).

## Date-Dependent Walkforward

Train through year N, test year N+1, advance. Requires LOOKAHEAD = 1. If LOOKAHEAD > 1 is unavoidable, split each test year into NTEST = 1 sub-folds and pool.

## Robustness to Nonstationarity

Re-run walkforward with increasing OOS block lengths (1 bar, 2, 4, month, quarter, year) and plot OOS performance vs length. A steep early decline means the market's patterns decay quickly and the model needs frequent retraining.

## Cross-Validation vs Walkforward

CV trains on data before *and* after the OOS block, using all history. Guard buffers are needed on **both sides** when LOOKAHEAD > 1: omit `min(LOOKAHEAD, LOOKBACK) - 1` cases from the end of the pre-OOS segment and the start of the post-OOS segment. Best for model-based systems with 1-bar lookahead; with multi-bar lookahead the buffer waste cancels the benefit. Computationally symmetric CV gives equal weight to all points.

## Nested Walkforward

Required whenever there are **two layers of optimization**, e.g. train several systems then pick the best by recent performance; choose which equities to trade; choose which metric to rank by.

- **Level 1 (inner):** each candidate is trained and tested OOS on the next bar, producing an OOS return stream per candidate.
- **Level 2 (outer):** use the Level-1 **OOS** returns over the last `OOS1_n` bars to select the current best candidate. Its next-bar return is the final OOS result.

The outer optimization must always use inner-layer OOS returns, never IS returns.

## Spaghetti-on-the-Wall, Done Correctly

Trying many ideas is legitimate if selection uses OOS results:
1. Generate many candidates.
2. Single-layer walkforward each.
3. Select on OOS performance.
4. Validate the selection step itself with nested walkforward.

Selecting on OOS results from a single walkforward run still has mild selection bias; selecting on IS results is pure data snooping.
