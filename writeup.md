# Write-up: Hyperliquid Sentiment & Trader Behaviour Analysis

## Methodology

Two datasets were joined at daily granularity: the Bitcoin Fear/Greed Index (2,645 days, Feb 2018–May 2025) and Hyperliquid historical trader data (211,224 rows, 32 accounts, May 2023–May 2025). Trader timestamps were converted from IST to UTC before date-level alignment. The five-level sentiment index was collapsed into a binary Fear/Greed label for hypothesis testing, with Neutral days excluded from binary comparisons (retained for ordinal charts). All PnL analysis was restricted to closing-event rows (`Close Long`, `Close Short`, `Sell`, and similar directions); opening trades carry zero realised PnL by design. Since no leverage column was present, `Size USD` served as the position-aggressiveness proxy. Per-trader-per-day features were engineered: daily PnL, win rate, drawdown proxy (worst single trade), trade count, average position size, and long ratio. Statistical significance was assessed with the non-parametric Mann-Whitney U test, appropriate for fat-tailed PnL distributions.

---

## Insights

**Insight 1 — Greed days produce meaningfully higher and more consistent profits (p < 0.05).**  
Median daily PnL is positive on Greed days and near-zero or negative on Fear days. The relationship is monotone across all five sentiment levels — not a binary regime switch — confirming the Fear/Greed score carries ordinal information worth exploiting. A scatter plot with regression lines (Fig 6) shows a positive slope within both Fear and Greed regimes, meaning higher FGI values predict better outcomes even within a single regime label.

**Insight 2 — Traders go more long on Greed days, but position-size discipline on Fear days is largely absent.**  
Per-account analysis shows the majority shift their long ratio upward on Greed days (Fig 7). However, most traders do not materially reduce position size on Fear days — despite lower win rates and deeper worst-trade drawdowns during those periods. High-Size traders capture the Greed-day tailwind more efficiently; Low-Size traders exhibit comparable Fear-day downside without the offsetting Greed-day upside. This size-sentiment interaction effect is stronger than either factor in isolation.

**Insight 3 — Consistent Winners are behaviourally distinct: they scale frequency on Greed days and actively compress drawdowns on Fear days.**  
Traders meeting a Consistent Winner definition (rolling win rate ≥ 55 %, positive total PnL) increase trade count on Greed days while maintaining win rate — evidence of genuine edge that scales with opportunity. On Fear days, their worst-trade drawdown is shallower than the Rest, consistent with tighter stop discipline. Non-winners show no win-rate improvement when they increase frequency on Greed days, meaning extra trades generate fees rather than alpha.

---

## Strategy Recommendations

**Rule 1 — Sentiment-Gated Position Sizing (applicable to all traders):**  
Reduce average position size by ≥ 30 % when FGI < 40; restore or mildly increase (×1.1) when FGI > 60; hold baseline otherwise. Evidence: Low-Size and non-winner traders demonstrate clear Fear-day drawdown exposure without corresponding return compensation. Reducing size on Fear days caps downside without requiring edge; scaling up on Greed days allows compounding when conditions are structurally favourable.

**Rule 2 — Frequency Scaling for Verified Winners Only; Patience for Everyone Else:**  
Traders with a rolling 30-day win rate ≥ 55 % and positive cumulative PnL should actively increase trade count on Greed days. All other traders should reduce frequency by ≥ 40 % on Fear days and maintain baseline (not increase) on Greed days. Evidence: non-winners generating extra trades on Greed days do not improve win rate — they improve fee revenue for the exchange, not themselves. Fear-day over-trading by non-winners is the single largest identifiable driver of realised loss in this dataset.
