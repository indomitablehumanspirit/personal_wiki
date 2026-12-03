---
description: Chronological record of wiki operations
---

# Wiki Log

## [2026-04-14] analysis | Power-law fit calendar signal
- Pages created: [[power-law-term-structure-signal]]
- Pages updated: [[index]]
- Notes: Methodology developed from first principles in conversation. Core idea: fit log|ΔIV(T)| = log(C) − p̂·log(T) across tenors to extract the power of surface movement. Key refinements vs. prior wiki content — (1) fit changes not levels to remove level/cycle bias; (2) calibrate benchmark to per-underlying empirical p̂_median rather than using 0.5; (3) R² as signal quality gate; (4) per-tenor residuals refine tenor selection beyond generic near/far; (5) low-R² residual analysis detects event vol contamination; (6) combine with forward vol level for higher-conviction trades. Explicitly cross-referenced against three existing qualitative methods in term-structure-trading as their quantitative unification.

## [2026-04-10] query | Academic grounding of event vol extraction
- Pages updated: [[trading-earnings-jumps]] (added Academic Grounding section: Dubinsky & Johannes 2006, three supporting papers, limitations table vs. SVJ models)

## [2026-04-10] lint | Day-count convention clarification
- Pages updated: [[trading-earnings-jumps]] (clarified T in calendar days, explained why days ≡ years, added √252 trading-day alternative), [[earnings-iv-ramp-source]] (same clarification added to extraction math section)

## [2026-04-08] ingest | Professional Trade Example: KWEB Implied Correlation Trade — AlphaGiveth
- Summary: [[kweb-dispersion-trade-source]]
- Pages created: [[kweb-dispersion-trade-source]]
- Pages updated: [[correlation-trading]] (added ETF IV > component IV signal + practical implied correlation workflow with mermaid), [[term-structure-trading]] (added term structure shape as dislocation fingerprint with mermaid), [[alphagineth]] (added Part 16 entry), [[index]]
- Notes: Core new methods — (1) if ETF IV > weighted avg component IV, implied correlation is mathematically impossible and the ETF vol is unambiguously rich; (2) spreadsheet workflow to compute implied correlation from components (Bloomberg fills HK-listed gaps); (3) overlaying two term structures from two spike events reveals whether back-end is being artificially bid by illiquid accumulation vs. proportional repricing. KWEB Aug 2021: 76% implied correlation vs 45-50% fair → ~8 vol point edge. Trade: outright short vega (Jan 2023 straddles) rather than full dispersion. Exit trigger: capital reallocation, not price target alone.

## [2026-04-08] ingest | The Key to Trading Illiquid Options — AlphaGiveth
- Summary: [[illiquid-options-execution-source]]
- Pages created: [[illiquid-options-execution]] (new concept page)
- Pages updated: [[implied-vs-realised-volatility]] (added peer-based benchmark sub-section), [[index]]
- Notes: Mid price is meaningless in illiquid markets. Core workflow: estimate fair IV via peer cross-sectional comparison → BS translation to dollar price → edge-based fill floor → post-fill IV verification. Peer-based IV estimation (sector comparables × their IV/RV ratio) added to wiki as a technique distinct from the existing SPY cross-sectional benchmark — it anchors to sector-specific risk premium rather than the macro VRP.

## [2026-04-08] ingest | Monetizing the Level of Implied Volatility — AlphaGiveth
- Summary: [[monetizing-iv-level-source]]
- Pages created: [[trading-iv-level]] (new concept page)
- Pages updated: [[implied-vs-realised-volatility]] (added pointer to trading-iv-level), [[index]]
- Charts created: `assets/iv-level-greeks-near-vs-far.png`, `assets/iv-level-post-event-persistence.png`
- Notes: Strategy is distinct from VRP — targets directional moves in IV level itself. Far-dated straddles as near-linear vega vehicles. Post-event term structure elevation (RV normalises, IV stays) is the primary setup. Both absolute and relative value pricing methods should converge before sizing up.

## [2026-04-08] ingest | Trading in a Low Volatility Environment — AlphaGiveth
- Summary: [[low-vol-environment-source]]
- Pages created: none
- Pages updated: [[implied-vs-realised-volatility]] (added cross-sectional IV/RV benchmarking section, SPY as efficient anchor, fair value formula, beta-adjusted method, VRP easier in low vol), [[index]]
- Charts created: `assets/iv-rv-cross-sectional-benchmark.png`
- Notes: User correction — historical IV benchmarking is not inferior to SPY cross-sectional benchmarking; both are valid, complementary methods. Key new concept: fair IV = stock RV × SPY ratio. VRP more reliably collected in low-vol regimes.

## [2026-04-08] ingest | Understanding and Trading Skew — AlphaGiveth
- Summary: [[understanding-trading-skew-source]]
- Pages created: none
- Pages updated: [[volatility-skew]] (added skew direction flip, per-expiry skew section), [[skew-trading]] (added time series scanning workflow and 1-3-2 fly trade structure), [[index]]
- Charts created: `assets/skew-132-fly-payoff.png`
- Notes: Key additions vs existing wiki — skew can flip to call side (meme stocks); per-expiry skew reflects time-window-specific risk; practical scan workflow for mean-reversion trades; 1-3-2 unbalanced fly as high-R:R structure into steep call skew

## [2026-04-08] ingest | Earnings IV Ramp Trading — AlphaGiveth
- Summary: [[earnings-iv-ramp-source]]
- Pages created: none
- Pages updated: [[trading-earnings-jumps]] (added IV ramp misconception section, ambient/event/diffuse framing, practical scan implication), [[index]]
- Charts created: `assets/earnings-iv-ramp-illusion.png`, `assets/earnings-event-vol-stability.png`
- Notes: Core new insight vs. existing wiki — the IV ramp is a mechanical artifact of ambient vol rolling off, not event vol repricing. Extracted event vol is typically flat into earnings. Correct trade is long/short event vol vs. its historical average, not the raw IV level.

## [2026-04-08] ingest | Calendar Spreads (Expert Level Lesson) — AlphaGiveth
- Summary: [[calendar-spreads-source]]
- Pages created: [[alphagineth]]
- Pages updated: [[term-structure-trading]] (added forward vol framing, root-time-flat proof, non-root alpha section), [[index]]
- Charts created: `assets/calendar-forward-vol.png`, `assets/calendar-term-structure-shock.png`, `assets/calendar-root-time-flat.png`
- Notes: Key additions vs. existing wiki — forward vol as the explicit price locked in by a calendar; numerical proof that calendars are root-time-flat (vega-neutral to √T shocks); non-root expiry movements as the sole source of calendar alpha

## [2026-04-07] ingest | Trading Volatility — Colin Bennett
- Summary: [[trading-volatility-source]]
- Pages created: [[volatility-regimes]], [[volatility-skew]], [[skew-trading]], [[term-structure-trading]], [[correlation-trading]], [[dispersion-trading]], [[trading-earnings-jumps]], [[greeks-for-vol-trading]], [[implied-vs-realised-volatility]], [[variance-swaps]], [[volatility-indices-and-futures]], [[local-volatility]], [[options-fundamentals]]
- Pages updated: [[index]]
- Coverage: Full on Ch 2 (vol trading), Ch 6 (correlation/dispersion), Ch 7 (skew/term structure). Partial on Ch 1, 3, 4. Skipped Ch 5 (light exotics)
- Notes: 317-page PDF, first source in wiki. Emphasis on practical skew/term structure trading and correlation/dispersion per user direction
