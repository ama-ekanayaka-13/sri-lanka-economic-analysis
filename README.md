# 🇱🇰 Sri Lanka Economic Data Analysis

Exploratory analysis and forecasting of Sri Lanka's key economic indicators, with a focus on how the economy changed **before and after the 2022 crisis**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/sri-lanka-economic-analysis/blob/main/sri_lanka_economic_analysis.ipynb)

## What this project does

1. **Downloads data** directly from the World Bank Open Data API (no manual download needed).
2. **Visualises trends** over time, with the 2022 crisis marked.
3. **Compares periods:** 2010–2021 vs 2022 onwards.
4. **Forecasts** the next 5 years using ARIMA models (order chosen by lowest AIC).

## Indicators

| Indicator | World Bank code |
|---|---|
| Inflation, consumer prices (annual %) | `FP.CPI.TOTL.ZG` |
| Official exchange rate (LKR per US$) | `PA.NUS.FCRF` |
| International tourist arrivals | `ST.INT.ARVL` |
| GDP growth (annual %) | `NY.GDP.MKTP.KD.ZG` |
| GDP (current US$) | `NY.GDP.MKTP.CD` |

## How to run

**Option 1 (easiest):** click the **Open in Colab** badge above, then *Runtime → Run all*.

**Option 2 (local):**
```bash
git clone https://github.com/YOUR_USERNAME/sri-lanka-economic-analysis.git
cd sri-lanka-economic-analysis
pip install pandas numpy matplotlib seaborn statsmodels requests jupyter
jupyter notebook sri_lanka_economic_analysis.ipynb
```

## Key findings

> Fill these in after running the notebook, using your own outputs.

- **Inflation:** ...
- **Exchange rate:** ...
- **GDP growth:** ...
- **Tourism:** ...
- **Forecast:** ...

## Limitations

- World Bank data is **annual**, so there are few data points for ARIMA.
- The 2022 crisis is a **structural break**; ARIMA assumes patterns stay stable, so forecasts carry wide uncertainty.
- Correlation between indicators does not imply causation.
- Recent years may be missing for some indicators (e.g. tourist arrivals).

## Possible extensions

- Use monthly data from the [Central Bank of Sri Lanka](https://www.cbsl.gov.lk) and try seasonal models (SARIMAX).
- Add more indicators (unemployment, foreign reserves, public debt).
- Test the structural break formally (e.g. Chow test).

## Data sources

- [World Bank Open Data](https://data.worldbank.org/country/sri-lanka)
- [Central Bank of Sri Lanka](https://www.cbsl.gov.lk) (optional monthly data)

## Tools

Python, pandas, matplotlib, seaborn, statsmodels
