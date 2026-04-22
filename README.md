# Hyperliquid Sentiment Analysis

Analyse how Bitcoin Fear/Greed market sentiment relates to trader behaviour and performance on Hyperliquid.

---

## Setup

```bash
pip install -r requirements.txt
```

## How to Run

Place both CSV files inside the `data/` directory:
- `data/fear_greed_index.csv`
- `data/historical_data.csv`

Then run the notebook:

```bash
jupyter notebook analysis.ipynb
```

Or execute non-interactively:

```bash
jupyter nbconvert --to notebook --execute analysis.ipynb --output analysis_executed.ipynb
```

All output charts are saved to `outputs/charts/`.

---

## Project Structure

```
├── analysis.ipynb          # Main analysis notebook
├── README.md
├── requirements.txt
├── writeup.md              # 1-page methodology + insights + strategy
├── data/
│   ├── fear_greed_index.csv
│   └── historical_data.csv
└── outputs/
    └── charts/             # All generated figures (PNG)
```

---

## Datasets

| Dataset | Rows | Date Range | Key Columns |
|---------|------|-----------|-------------|
| Fear/Greed Index | 2,645 | Feb 2018 – May 2025 | date, value, classification |
| Hyperliquid Trader Data | 211,224 | May 2023 – May 2025 | Account, Direction, Closed PnL, Size USD, Timestamp IST |

---

## Key Design Decisions

- **Timestamp alignment:** Trader timestamps are IST (UTC+5:30). Subtracting 5h30m yields UTC dates for correct join with the daily Fear/Greed index.
- **Sentiment collapse:** {Extreme Fear, Fear} → Fear; {Greed, Extreme Greed} → Greed; Neutral excluded from binary analyses (retained for ordinal charts).
- **Closed PnL = 0 on open events:** Structurally expected — not a data quality issue. All PnL metrics are computed on closing events only.
- **No leverage column:** `Size USD` is used as the position-aggressiveness proxy throughout, documented explicitly wherever used.
