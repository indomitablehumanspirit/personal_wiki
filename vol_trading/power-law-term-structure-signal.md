---
type: concept
tags: [volatility-trading, term-structure, calendar-spreads]
date_created: 2026-04-14
---

# Power-Law Fit: Estimating p̂ from Term Structure Changes

## The Core Idea

The [[term-structure-trading#The Square Root of Time Rule|√T rule]] says that when the vol surface moves, each tenor's change should follow:

```
ΔIV(T) = C × T^(−p)
```

where **p = 0.5** is the theoretical fair value and T is in years. Taking logs converts this to a linear regression:

```
log|ΔIV(T)| = log(C) − p̂ × log(T)
```

By fitting this across observed tenors, we extract **p̂** — the actual power of the current surface move. Deviations of p̂ from its empirical baseline are the calendar trade signal.

---

## Why Fit Changes, Not Levels

An obvious approach would be to fit the raw term structure (IV levels across tenors) to a power law and read off the shape. This is unreliable because the level shape is contaminated by:

- **Where you are in the vol cycle**: an inverted term structure means current vol is above long-run mean — it says nothing directly about p̂
- **Structural supply/demand by tenor**: persistent call overwriting near-dated or pension protection far-dated creates a level bias independent of p̂
- **Cross-underlying comparisons**: different underlyings have different long-run shapes, so levels aren't comparable

The *change* in IV cancels the level bias. What remains is the shape of the move itself — which is exactly what p̂ measures.

---

## Step-by-Step Procedure

### 1. Collect ATM IVs Across Tenors

Use constant-maturity ATM implied vols (e.g., from interpolated surface marks). Suitable tenors: **1M, 2M, 3M, 6M, 1Y, 2Y**. More tenors → better-determined fit.

Use **variance swap marks** if available — they remove strike-selection ambiguity and are consistent with the variance term structure ≈ ATM term structure identity noted in [[term-structure-trading#Using Variance Term Structure|term-structure-trading]].

### 2. Choose a Reference Surface

The choice of reference materially affects what p̂ you are measuring:

| Reference | What p̂ measures | Best use case |
|---|---|---|
| N days ago (rolling) | Drift in surface shape over recent window | Baseline monitoring; slow-building dislocations |
| Last local vol extremum | Shape of the move *since the spike/collapse* | Post-spike calendar signal; reversion to √T |
| Cross-sectional (peer sector avg) | Whether this name's surface shape is dislocated vs. peers | Relative value; idiosyncratic vol events |

For most calendar trades, **the last local vol extremum** is the clearest reference: you are asking "how did the surface move during this vol event, and did it move the way it should?"

### 3. Compute Changes and Fit

```python
import numpy as np

# Tenors in years
T = np.array([1/12, 2/12, 3/12, 6/12, 1.0, 2.0])

# ATM IV changes (today minus reference), in vol points
dIV = np.array([...])

# Exclude near-zero changes to avoid log(≈0) instability
mask = np.abs(dIV) > 0.2  # e.g., 0.2 vol point threshold

log_T   = np.log(T[mask])
log_dIV = np.log(np.abs(dIV[mask]))

# OLS: log|ΔIV| = a - p̂ × log(T)
coeffs = np.polyfit(log_T, log_dIV, deg=1)
p_hat  = -coeffs[0]   # slope is −p̂
R2     = np.corrcoef(log_T, log_dIV)[0,1]**2
```

Output: **p̂** and **R²**.

### 4. Compare to Calibrated Benchmark

Do not use p = 0.5 as the benchmark. The empirical average across equity indices is p ≈ 0.44, and individual underlyings vary. Calibrate per underlying:

1. Over a 1-year rolling history, identify all significant vol moves (e.g., days where 1Y ATM IV moved > 0.5 vol points)
2. Fit p̂ for each event using the procedure above
3. Compute **p̂_median** and **p̂_IQR** from this distribution
4. Signal = z-score: `z = (p̂_current − p̂_median) / p̂_IQR`

Trade when |z| exceeds a threshold (empirically set, e.g., 1.5).

---

## Reading the Signal

| p̂ vs benchmark | Interpretation | Trade |
|---|---|---|
| p̂ >> benchmark (e.g., z > 1.5) | Near-dated overshot; far-dated anchored | **Long calendar**: sell near, buy far |
| p̂ << benchmark (e.g., z < −1.5) | Surface moved too parallel; far-dated moved too much | **Short calendar**: buy near, sell far |
| p̂ ≈ benchmark, low R² | Move was not a clean power law; some tenors dislocated idiosyncratically | Use residuals (see below); single-point p̂ is not enough |

This maps directly to the identification table in [[term-structure-trading#Identifying Term Structure Trades|term-structure-trading]] but with a calibrated, quantitative threshold instead of a qualitative judgment.

---

## Using Residuals for Tenor Selection

After fitting, each tenor has a residual:

```
residual(T) = log|ΔIV(T)| − fitted_log|ΔIV(T)|
```

A positive residual means that tenor moved **more than the fitted power law predicts** — it is *rich* relative to the shape of the move. A negative residual means it moved *less* — it is *cheap*.

**Application**: rather than trading a generic near/far calendar, trade the **most dislocated pair**:
- Sell the tenor with the largest positive residual (richest)
- Buy the tenor with the largest negative residual (cheapest)

This refines the trade from "near vs. far" to the specific expiry pair with the maximum relative mispricing.

### Residuals as Event Vol Fingerprint

A tenor with an anomalously large residual (high R² overall, but one outlier) signals an **event vol distortion** — a specific expiry has been repriced for a dateable catalyst (earnings, FOMC, macro event) independently of the surface-wide move. 

In this case, the power-law fit is picking up what the smooth surface *should* look like, and the residual is the event vol premium baked into that specific expiry. This is a different trade (event vol richness/cheapness, per [[trading-earnings-jumps]]) rather than a term structure calendar.

---

## R² as Signal Quality Gate

R² measures how cleanly the move followed a power law across all tenors. It is as important as p̂:

| R² | Interpretation | Action |
|---|---|---|
| > 0.90 | Clean power-law move; p̂ is reliable | Trade on p̂ z-score |
| 0.70–0.90 | Mostly clean; one or two tenors off | Check residuals; trade on best-residual pair |
| < 0.70 | Messy move; idiosyncratic distortions dominate | Don't use p̂; use residuals to find specific mispricings |

Low R² with p̂ near benchmark does **not** mean nothing is there — it may mean one or two specific tenors are dislocated, which the residual analysis catches.

---

## Combining with Forward Vol

The p̂ signal identifies *shape* dislocation. The **forward vol framing** (from [[term-structure-trading#Forward Volatility: What the Calendar Actually Prices|term-structure-trading]]) identifies *level* dislocation. Combine both for highest-conviction trades:

1. p̂ signal says: near-dated has overshot → put on long calendar
2. Forward vol check: compute the forward vol locked in by the specific calendar being considered; compare to historical distribution of that forward
3. If forward vol is also historically cheap → both shape and level favour the same trade → size up

Relying on p̂ alone means you are trading a shape reversion. Adding forward vol richness/cheapness means you have two independent reasons for the trade.

---

## Limitations

- **Degrees of freedom**: with 5–6 tenors, the OLS fit has 4–5 degrees of freedom. The estimate is noisy. Prefer more tenors where available, and interpret |z| < 1 as noise.
- **Short-dated noise**: near-dated IV (< 1M) can be dominated by event vol or gamma squeeze dynamics unrelated to the surface-wide move. Consider excluding the 1M tenor from the fit and using it only in the residual analysis.
- **Sign of ΔIV consistency**: ideally all tenors move in the same direction. If some tenors rose and others fell during the measurement window, |ΔIV| loses meaning and the fit is unreliable. Check sign consistency before fitting.
- **Benchmark staleness**: p̂_median should be recomputed periodically (quarterly). The empirical distribution of p̂ can shift over time as market structure changes (e.g., the growth of 0DTE options has altered near-dated vol dynamics since 2022).

---

## Relationship to Existing Wiki Tools

| Tool                                                                                                     | What it measures                                       | Relationship                                                                |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ | --------------------------------------------------------------------------- |
| [[term-structure-trading#Normalising Term Structure for Comparison\|Normalised TS spread]]               | Two-point estimate of surface shape vs. √T expectation | Special case of this fit with only two tenors                               |
| [[term-structure-trading#Term Structure Shape as a Dislocation Fingerprint\|TS dislocation fingerprint]] | Which tenors made new highs in a vol spike             | Qualitative version; this method quantifies the same observation            |
| [[term-structure-trading#Using the Power of Surface Movement\|Power of surface movement table]]          | Directional signal from p vs. 0.5                      | This method extends that table with calibrated z-scores and R² quality gate |

The power-law fit is a **quantitative unification** of the qualitative methods already described in [[term-structure-trading]].
