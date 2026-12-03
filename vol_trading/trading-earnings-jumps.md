---
type: concept
tags: [volatility-trading, relative-value]
---

# Trading Earnings Announcements / Implied Jumps

From near-dated option implied volatilities, it is possible to extract the market's implied jump for key dates (earnings, conferences, investor days). Trading these implied jumps is a common relative value strategy. Per [[trading-volatility-source]], this is one of the primary ways equity vol traders express single-stock views.

## Decomposing Implied Volatility

Total implied volatility around a key date has two components:

```
σ²_total = σ²_diffusive + σ²_jump
```

- **Diffusive volatility**: Normal day-to-day volatility in absence of material information
- **Jump volatility**: Additional volatility due to the anticipated event

## Calculating the Implied Jump

### Day-Count Convention

All formulas below use **calendar days** for T (so 1 year = 365 days). This is internally consistent: the 1/365 factors cancel in the variance decomposition, so using T in calendar days is equivalent to using T in years. If you prefer **trading days** (252/year), substitute T in trading days and replace √365 with √252 in Step 3. Pick one convention and apply it throughout.

### Step 1: Estimate Diffusive Volatility

Two methods depending on available expiries:
- **If an expiry exists before the key date**: Use its implied vol as σ_diffusive
- **If not**: Use forward volatility after the key date, calculated from two expiries:
  ```
  σ_diffuse = sqrt[ (σ²_far × T_far − σ²_near × T_near) / (T_far − T_near) ]
  ```
  where T is in calendar days and σ is annualized.

### Step 2: Extract Jump Volatility

Back-solve for event vol from the near-expiry option spanning the event:
```
σ_event = sqrt[ σ²_near × T_near − σ²_diffuse × (T_near − 1) ]
```

This subtracts (T_near − 1) days of diffuse vol from the total T_near days, leaving 1 event day. σ_event is an annualized vol figure for that single day.

**Note**: This assumes constant diffusive vol, whereas in reality vol just after reporting is typically ~75% of vol just before reporting (uncertainty has been resolved).

### Step 3: Convert to Implied Move

```
Implied move ≈ σ_event / √365        (calendar-day convention)
Implied move ≈ σ_event / √252        (trading-day convention)
```

For an exact expected-move formula:
```
Expected daily return = e^(σ²_jump/2) × N(√(σ²_jump × 2)) - 1
```

(Full derivation in appendix of [[trading-volatility-source]])

## Practical Considerations

### Use Near-Dated Options
Implied jumps are normally only calculated for near-dated events. The jump effect is too diluted for far-dated expiries and would be untradeable given bid-offer spreads.

### Trading as Relative Value
- **Long the jump**: Buy expiry just after key date, sell expiry just before
- **Short the jump**: Reverse — sell expiry after, buy expiry before
- This isolates the jump component from diffusive volatility

### Index Term Structure Distortion
The standard calculation assumes flat term structure, which is approximately true for single stocks but not for indices. Index term structure lifts far-dated implieds independently of jump effects, causing the naive jump calculation to **overstate** the implied jump.

**Solution**: Adjust for index term structure by stripping out the macro component before calculating the single-stock jump.

## The IV Ramp Misconception

Per [[earnings-iv-ramp-source]], the popular "buy options before earnings to ride the IV ramp" strategy is based on a misunderstanding. The displayed IV rise going into earnings is a mechanical artifact:

- Each calendar day is a unit of variance. The earnings day carries far higher variance than ambient days.
- As ambient days expire, the **average** implied vol rises — not because the event is repricing, but because the small days are rolling off.
- Extracted event vol is typically **flat** through the run-up. The ramp is an illusion.

The correct framing: three volatility types exist around earnings — **ambient** (pre-event), **event** (earnings day), **diffuse** (post-event). The displayed IV blends all three. Only the event vol component matters for trading.

**Practical implication**: scan for stocks where current *extracted* event vol is below its historical average — those are the genuine long-the-jump opportunities.

## Academic Grounding

The practitioner formula above is the simplified version of a formally developed academic framework. The assumptions it makes — constant diffuse vol, event concentrated in exactly 1 day, no jump-diffusion interaction — are well-understood approximations that are sufficient for relative-value trading but relaxed in more rigorous treatments.

### Foundational Paper

**Dubinsky & Johannes (2006), ["Earnings Announcements and Equity Options"](https://business.columbia.edu/sites/default/files-efs/pubfiles/6051/DJ_2006.pdf)** is the closest academic treatment. They develop no-arbitrage option pricing models with discrete earnings jump events, derive formal estimators for earnings jump volatility, and find strong evidence that earnings uncertainty is a primary driver of short-dated option prices. The additive variance decomposition used here is the practitioner shorthand of their framework.

### Supporting and Extending Research

- **[Lipkin, Tatevossian & M (SSRN, 2024)](https://papers.ssrn.com/sol3/Delivery.cfm/SSRN_ID4701633_code353763.pdf?abstractid=4701633&mirid=1)** — models pre-earnings IV explicitly as a blend of ambient and event components; confirms the conveyor-belt mechanics
- **[Pricing Event Risk (Review of Finance, 2025)](https://academic.oup.com/rof/article/29/4/963/8079062)** — shows IV curves become concave before earnings (bimodal distribution), consistent with the diffuse + jump decomposition
- **[Anticipating Uncertainty: Straddles Around Earnings (JFQA)](https://www.cambridge.org/core/journals/journal-of-financial-and-quantitative-analysis/article/abs/anticipating-uncertainty-straddles-around-earnings-announcements/7B34877AD5E06304BA3C55FBA3219FDD)** — validates extracted event vol as a signal; options market prices earnings magnitude well on average with significant outliers

### Limitations vs. More Rigorous Approaches

| Assumption | This formula | Academic refinement |
|---|---|---|
| Diffuse vol constant pre/post event | Yes | SVJ models allow vol to drop discretely after the announcement |
| Event = exactly 1 day of variance | Yes | Can use exact intraday announcement timing |
| No jump-diffusion interaction | Ignored | SVJ models (Bates 1996; Duffie/Pan/Singleton 2000) include cross terms |
| ATM IV only | Yes | Full smile used to extract a jump *distribution*, not just a single vol |

For practical trading (is event vol cheap or rich vs. history?), the simple formula is sufficient. For pricing or research purposes, SVJ models are the appropriate tool.

## Related

- [[earnings-iv-ramp-source]] — practitioner debunking of the IV ramp; conveyor belt model; event vol extraction workflow
- [[correlation-trading]] — earnings jumps can be traded as part of a relative value framework
- [[term-structure-trading]] — term structure affects jump calculation for indices
- [[implied-vs-realised-volatility]] — jump trading is a form of implied vs realised view
