---
type: concept
tags: [volatility-trading, correlation, dispersion]
---

# Correlation Trading

Correlation trading exploits the relationship between index volatility and single-stock volatility. Because institutional and structured product flow systematically overprices implied correlation, strategies that are short correlation (like [[dispersion-trading]]) can be profitable. Per [[trading-volatility-source]], implied correlation is one of the most persistently overpriced quantities in equity derivatives.

![[assets/correlation-index-vol.png]]

## Index Vol vs Single-Stock Vol

Index volatility is bounded:
```
0 ≤ σ²_Index ≤ (Σ wᵢ σᵢ)²
```
- **Upper bound** (= weighted avg single-stock vol): when correlation = 100%
- **Lower bound** (= 0): when correlation = -100% (impossible for large baskets, but floor is near zero for very low correlation)

In practice, diversification means index vol trades significantly below its constituents' average vol.

## Implied Correlation

Implied correlation can be estimated from variance:
```
ρ_implied ≈ σ²_Index / (Σ wᵢ σᵢ)²
```
This approximation is ~2 points too high due to Jensen's inequality.

**Example**: Index variance 20%, average single-stock variance 25% → implied correlation ≈ 64%.

## ETF IV vs Component IV: A Direct Mispricing Signal

Because σ_ETF ≤ Σ wᵢ σᵢ always holds (equality only at 100% correlation), ETF implied vol cannot exceed the weighted average of its components without implying correlation > 100% — which is impossible.

**Signal**: If ETF IV > weighted average component IV, the ETF vol is unambiguously overpriced. No further modelling required — sell the ETF vol.

In the [[kweb-dispersion-trade-source|KWEB trade (Aug 2021)]]: KWEB 1-year IV was ~45% while major components (BIDU, BABA, JD, TCOM) were trading at 42-43%. This alone confirmed the trade direction before computing exact implied correlation.

## Practical Implied Correlation Workflow

To quantify the edge and set a price target, compute the ETF's implied correlation from its components:

```mermaid
flowchart TD
    A["List all ETF components\n+ weights"] --> B["Collect IV for each component\n(same maturity as target)"]
    B --> C{"US listed?"}
    C -- Yes --> D["Pull from options chain"]
    C -- No --> E["Bloomberg / home exchange\nfor unlisted components"]
    D --> F["Compute weighted vol\nΣ wᵢ σᵢ"]
    E --> F
    F --> G["Solve for implied correlation\nρ = σ²_ETF / (Σ wᵢ σᵢ)²"]
    G --> H["Benchmark against peer ETF\nimplied correlations\n+ historical realized corr"]
    H --> I["Estimate fair ρ → back out fair ETF IV\nσ_fair = √ρ_fair × Σ wᵢ σᵢ"]
    I --> J["Edge = Current IV − Fair IV"]

    style J fill:#c8e6c9
```

**Practical notes**:
- Components with no listed options can be skipped if they represent < ~5% of the fund
- For ETFs with foreign-listed components, Bloomberg OTC vol surfaces provide missing IVs (e.g., Tencent on HKEX)
- Typical peer ETF implied correlations run 34-50%; anything significantly above 50% warrants investigation
- Both cross-sectional benchmarking (peer ETF realized correlations) and historical benchmarking (this ETF's own realized correlation) should point to the same fair value range before sizing up

**KWEB example**: Implied correlation calculated at 76% (2-year). Peers at 34-50%. Historical KWEB realized correlation: ~45-50% → fair ETF IV ≈ 37%. Observed IV ≈ 45%. Edge: ~8 vol points.

## Why Implied Correlation Is Overpriced

### Structured Product Flow
- Products like Altiplano, Everest, Himalayas leave vendors **short correlation**
- Hedging this requires buying correlation → lifts implied correlation
- Estimated total correlation exposure of investment banks: ~€200mn per correlation point
- 2 correlation points ≈ 0.3-0.5 single-stock volatility points

### Institutional Flow
- Institutions buy protection on the index (lifts index vol)
- Institutions call-overwrite on single stocks (weighs on single-stock vol)
- Both effects increase the implied correlation gap

## Correlation Surface

Like volatility, correlation has a surface across strikes and maturities:
- **Low strikes**: Correlation tends to 100% (crisis = everything falls together)
- **High strikes**: Correlation is lower (diversification works in calm markets)
- **Long maturities**: Correlation is "sticky" (macro trends dominate)
- **Short maturities**: Correlation is more volatile

This correlation surface is what causes [[volatility-skew|index skew]] to be higher than single-stock skew.

## Methods of Trading Correlation

```mermaid
flowchart TD
    A["Short Correlation View"] --> B["Dispersion Trading"]
    A --> C["Sell Correlation Swap"]
    A --> D["Sell Covariance Swap"]
    
    B --> B1["Straddle Dispersion\n(most liquid, labour-intensive)"]
    B --> B2["Var Swap Dispersion\n(pre-2008, now dead for SS)"]
    B --> B3["Vol Swap Dispersion\n(post-2008 alternative)"]
    B --> B4["Gamma Swap Dispersion\n(fire-and-forget, rare)"]
    
    B1 --> W["Weighting?"]
    W --> W1["Theta-weighted\n= pure correlation"]
    W --> W2["Vega-weighted\n= hedged correlation"]
    W --> W3["Gamma-weighted\n(not recommended)"]
    
    style B fill:#bbdefb
    style C fill:#ffe0b2
    style W1 fill:#c8e6c9
    style W2 fill:#c8e6c9
```

| Product | Correlation Level | Liquidity | Vol of Vol Exposure |
|---|---|---|---|
| [[dispersion-trading\|Dispersion]] | Implied corr (~15pts above realised) | Best | Short volga |
| Correlation swaps | ~5pts above realised | Poor | None |
| Covariance swaps | Depends on vol | Very poor | Mixed |
| Basket options | Based on covariance | Good (for 2-index) | Mixed |

### Correlation Swaps
- Payout: `(ρ_K - ρ_realised) × Notional`
- Usually equal-weighted pairwise correlation
- Equal-weighted correlation is ~5pts below market-value-weighted
- Typical maturity: 1-3 years, size €250k-€1,000k
- Rule of thumb for fair level: `ρ + α(1 - ρ)` where α ≈ 0.1
- Suffer from lack of liquidity — market shrank dramatically post-2008

### Basket Options
- Most liquid correlation product
- Most popular: basket of two equal-weighted indices
- Payout is based on **covariance** (correlation × volatilities), not pure correlation
- For hedging structured product risk, covariance swaps are theoretically better than correlation swaps (closer match to actual risk)

## Correlation and Volatility Are Correlated

This is critical for understanding [[dispersion-trading]]:
- In a downturn, both volatility and correlation increase
- This means when a short correlation position loses money (correlation spikes), the loss is magnified by higher volatility
- This is why dispersion is **short vol of vol (volga)**
- And why implied correlation of dispersion trades ~10pts above correlation swap levels

## CBOE Implied Correlation Indices

Three tickers (ICJ, JCJ, KCJ) track implied correlation of the S&P500 (top 50 stocks):
- Two calculated at any time: one with maturity up to 1Y, another 1Y-2Y
- Based on December S&P500 expiry and January single-stock expiry
- Useful for tracking implied correlation levels over time

## Post-2008 Market Changes

- Selling correlation led to severe losses when implied correlation spiked to ~90%
- Crossed vega reduced from ~€100mn to €5-20mn at major firms
- Trade sizes declined from ~€2.5mn to ~€0.5mn vega
- Single-stock variance market essentially disappeared
- Shift from variance swap dispersion to straddle and volatility swap dispersion

## Related

- [[dispersion-trading]] — the most popular method of trading correlation
- [[trading-earnings-jumps]] — another relative value strategy
- [[volatility-skew]] — correlation surface drives index skew
- [[variance-swaps]] — one instrument for dispersion
