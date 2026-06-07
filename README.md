# Fama-French 3-Factor Model — 80 S&P 500 Stocks (2018–2024)

Time-series and cross-sectional factor regressions on 80 S&P 500 stocks across 8 sectors,
using Ken French's free factor data. Identifies factor exposures, sector-level risk profiles,
and stock-specific alpha after controlling for market, size, and value risk.

**Part of a three-project quant portfolio:**
1. [earnings-nlp-signal](https://github.com/bulbulbalabol/earnings-nlp-signal) — FinBERT sentiment signal on earnings transcripts
2. [earnings-event-study](https://github.com/bulbulbalabol/earnings-event-study) — Post-earnings announcement drift (PEAD) event study
3. **This repo** — Fama-French factor model (the framework that properly isolates alpha from the above)

---

## What this project shows

### Time-series regressions
For each of 80 stocks, regress daily excess returns on three factors:

```
Stock Return - RF = α + β₁(Mkt-RF) + β₂(SMB) + β₃(HML) + ε
```

- **Mkt-RF** — market excess return (same as CAPM beta)
- **SMB** — Small Minus Big (size factor)
- **HML** — High Minus Low (value factor)
- **α** — stock-specific return not explained by any factor (pure alpha)

### Cross-sectional analysis
Tests whether factor loadings (betas) predict average returns across stocks —
the core of Fama-MacBeth methodology used by quant equity teams.

---

## Key findings

### Factor loadings by sector

| Sector | Mkt Beta | SMB Beta | HML Beta | Alpha (ann.) |
|--------|----------|----------|----------|--------------|
| Technology | 1.29 | -0.14 | -0.42 | +10.5% |
| Energy | 1.14 | +0.19 | +1.18 | +2.0% |
| Financials | 1.20 | +0.01 | +0.85 | +0.8% |
| Healthcare | 0.69 | -0.31 | -0.02 | +4.2% |
| Industrials | 0.95 | +0.05 | +0.46 | +1.3% |
| Real Estate | 0.81 | -0.03 | +0.16 | -0.6% |
| Utilities | 0.64 | -0.33 | +0.24 | +0.7% |
| Consumer | 1.04 | +0.12 | -0.02 | +6.1% |

**Notable patterns:**
- Technology is the most aggressive (β=1.29) and most growth-oriented (HML=-0.42)
- Energy is the most value-loaded sector (HML=+1.18) — classic cyclical value
- Healthcare and Utilities are defensive (β<0.70) — low market sensitivity
- Technology generated the highest sector alpha (+10.5% annualized) driven by AI/cloud

### Top 5 alpha stocks (statistically significant)

| Stock | Sector | Alpha (ann.) | t-stat | R² |
|-------|--------|-------------|--------|-----|
| TSLA | Consumer | +41.3% | 2.04 | 0.30 |
| NVDA | Technology | +33.8% | 2.66 | 0.58 |
| LLY | Healthcare | +25.5% | 2.55 | 0.22 |
| AMD | Technology | +24.8% | 1.60 | 0.43 |
| AVGO | Technology | +22.7% | 2.10 | 0.48 |

### Bottom 5 alpha stocks

| Stock | Sector | Alpha (ann.) | t-stat | R² |
|-------|--------|-------------|--------|-----|
| INTC | Technology | -20.0% | -1.69 | 0.40 |
| MMM | Industrials | -9.7% | -1.15 | 0.38 |
| D | Utilities | -7.9% | -0.93 | 0.24 |
| SLB | Energy | -7.5% | -0.64 | 0.52 |
| CCI | Real Estate | -6.8% | -0.77 | 0.28 |

### Cross-sectional findings
- **Market beta (slope=+23%)** — higher beta stocks were rewarded over 2018–2024
- **SMB beta (slope=+6%)** — weak size premium in this period
- **HML beta (slope=-9%)** — value factor was *negatively* rewarded — growth stocks
  dominated. This reflects the well-documented **value premium collapse** of 2018–2024,
  an active debate in academic finance

### Average R² = 0.44
Three factors explain ~44% of individual stock return variance on average.
Financials are best explained (R²≈0.65–0.75); Real Estate and Utilities
have more idiosyncratic variation.

---

## Connection to the earnings NLP projects

The [earnings-nlp-signal](https://github.com/bulbulbalabol/earnings-nlp-signal) project
tested whether FinBERT sentiment predicts returns — but only controlled for market beta (SPY).

The Fama-French framework completes the picture: a rigorous alpha test would regress
the sentiment signal's returns on **all three factors**, ensuring any predictive power
reflects genuine stock-specific information and not a disguised size or value tilt.

This three-project arc mirrors how real quant equity research works:
1. Identify a candidate signal (NLP sentiment)
2. Study its return dynamics (event study / PEAD)
3. Decompose returns into factor exposures vs true alpha (Fama-French)

---

## Quickstart

```bash
pip install -r requirements.txt
jupyter notebook fama_french.ipynb
```

### Requirements
```
pandas
numpy
matplotlib
statsmodels
yfinance
pandas-datareader
scipy
```

---

## Data sources

- **Factor data:** [Ken French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html)
  via `pandas-datareader` — completely free, updated monthly
- **Stock prices:** Yahoo Finance via `yfinance`
- **Universe:** 80 S&P 500 stocks, 10 per sector, 2018–2024 (1,759 trading days)

---

## Limitations

- 2018–2024 is a single market regime dominated by tech/growth — value premium findings
  may not generalize to other periods
- Equal weighting across sectors; a market-cap weighted approach would be more realistic
- No transaction costs, liquidity constraints, or turnover analysis
- Alpha estimates are in-sample — out-of-sample validation needed before trading

## Next steps

1. Extend to Fama-French **5-factor** model (add profitability RMW and investment CMA)
2. **Rolling betas** — test whether factor loadings are stable over time
3. **Fama-MacBeth** two-pass regression for proper cross-sectional standard errors
4. Connect sentiment alpha from earnings NLP project as a candidate 4th factor

---

## Resume bullet

> "Implemented Fama-French 3-factor time-series and cross-sectional regressions on
> 80 S&P 500 stocks across 8 sectors (2018–2024); identified sector-level factor exposures,
> documented value premium collapse in growth-dominated regime, and isolated statistically
> significant stock-specific alpha for NVDA (+34%), LLY (+26%), and TSLA (+41%)."
