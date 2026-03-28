# Commodity Trading Games: Rice Sector (G16)

**ESILV -- Commodity Markets & Models (J. Chevallier, Spring 2026)**

Quantitative pair trading strategies applied to the global rice commodity sector. Two approaches are implemented and backtested on daily data from May 2019 to December 2024:

- **Game 1** -- Multivariate market-neutral basket (Yang & Malik 2024), using Gurobi optimization to construct a zero-beta portfolio of cointegrated rice-related equities.
- **Game 2** -- Optimized 1-vs-1 pairs trading (Palazzi 2025), with dynamic lookback calibration, volatility filtering, and adaptive trailing stop-loss.

## Key Finding

Neither strategy outperformed buy-and-hold on its default configuration. However, the all-pairs ranking analysis reveals that **ZR=F (rice futures) vs ANDE returns +47.8% with a Sharpe of +1.16** when used as the anchor, while the statistically "best" pair (DBA vs ANDE, p = 0.0001) loses -13.5%. Pair selection dominates parameter optimization.

The out-of-sample period (2023-2024) coincides with India's ban on non-basmati rice exports (July 2023), which removed ~40% of global trade volume and created structural breaks in the cointegration relationships calibrated on pre-ban data.

## Repository Structure

```
.
├── data/
│   └── Rice_G16_Dataset.xlsx      # 16 assets, daily OHLCV, 2019-2024
├── notebooks/
│   ├── Data_Collection_Rice_G16.ipynb   # Data download and assembly
│   ├── Game1_OTT_Rice_G16.ipynb         # Multivariate pair trading (Python)
│   └── Game2_PairsTrading_Rice_G16.ipynb # Optimized pairs trading (Python)
├── report/
│   └── Rice_G16_Report.pdf        # Final project report (16 pages)
└── README.md
```

## Dataset

16 assets covering the rice and agricultural value chain:

| Tier | Assets | Description |
|------|--------|-------------|
| Anchor | ZR=F | CBOT Rough Rice futures |
| ETFs | WEAT, DBA, MOO | Grain, agriculture, agribusiness |
| Indian Rice | KRBL.NS | Largest Indian Basmati exporter |
| Grain Trading | ADM, BG, ANDE, INGR | Major processors and handlers |
| AgChem | NTR, CF, CTVA | Fertilizers and crop protection |
| Equipment | AGCO, DE | Farm machinery |
| Other | VFF, DAR | Specialty agriculture |

Daily close prices, 1,343 trading days after alignment. Source: Yahoo Finance (yfinance).

## How to Run

Both notebooks are designed to run on **Google Colab** with minimal setup:

1. Upload `Rice_G16_Dataset.xlsx` when prompted (or place it in the working directory)
2. Run all cells sequentially
3. Game 1 requires `gurobipy` (free academic license, installed automatically)
4. Game 2 requires `statsmodels` and `scipy` (standard packages)

## Results Summary

| Strategy | OOS Return | Sharpe | Max Drawdown |
|----------|-----------|--------|-------------|
| Game 1: OTT (multivariate) | -13.52% | -0.82 | -19.78% |
| Game 2: Optimized Pairs (DBA/ANDE) | -13.46% | -1.11 | -19.83% |
| Game 2: ZR=F/ANDE (best pair) | **+47.8%** | **+1.16** | -7.1% |
| Buy & Hold (basket) | -2.43% | -0.30 | -12.49% |
| Buy & Hold DBA | +33.87% | +1.18 | -12.36% |

## References

- Yang, H. & Malik, A. (2024). *Optimal Market-Neutral Multivariate Pair Trading on the Cryptocurrency Platform.* IJFS, 12(77).
- Palazzi, R.B. (2025). *Trading Games: Beating Passive Strategies in the Bullish Crypto Market.* J. Futures Markets, 45, 1911-1933.
- Geman, H. (2015). *Agricultural Finance: From Crops to Land, Water and Infrastructure.* Wiley.
- Geman, H. (2005). *Commodities and Commodity Derivatives.* Wiley.

## Author

Alexis HANNA GERGUIS -- A4 IF2, ESILV Paris-La Defense
