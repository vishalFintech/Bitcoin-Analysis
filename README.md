# Exploring the Bitcoin Cryptocurrency Market

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)

An Exploratory Data Analysis (EDA) project in Python examining historical Bitcoin market trends, price volatility, trading volume dynamics, and moving averages.

---

## 1. Project Overview

Bitcoin (BTC) is the pioneer and largest cryptocurrency by market capitalization. Operating on a decentralized blockchain network, Bitcoin experiences significant price cycles, periods of sharp volatility, and dynamic liquidity shifts.

This project delivers a beginner-to-intermediate, reproducible Exploratory Data Analysis (EDA) of Bitcoin historical market performance. It is designed to be clean, simple, and directly suitable for college submissions, coursework, or GitHub data science portfolios.

---

## 2. Project Objectives

- **Historical Price Trend Analysis**: Track closing price movements and overall asset trajectory.
- **Liquidity & Volume Exploration**: Examine 24-hour trading volume fluctuations over time.
- **Trend Smoothing (Moving Averages)**: Calculate and visualize 7-day and 30-day Simple Moving Averages (SMAs) to separate long-term trends from short-term market noise.
- **Risk & Volatility Analysis**: Measure daily percentage returns, examine distribution skewness/kurtosis, and calculate daily and annualized volatility.
- **Market Fundamentals Correlation**: Analyze pairwise relationships between Price, Market Capitalization, Trading Volume, and Daily Returns using a correlation heatmap.
- **Market Extremes Identification**: Identify the all-time period high, low, biggest single-day gain, and biggest single-day loss.

---

## 3. Technologies Used

- **Python 3.10+**: Core programming language.
- **Pandas**: Data ingestion, cleaning, deduplication, time-series sorting, and feature engineering.
- **NumPy**: Vectorized math and statistical calculations (annualized volatility).
- **Matplotlib**: Foundational time-series plotting and chart formatting.
- **Seaborn**: Statistical distributions (histograms with KDE) and correlation heatmaps.
- **Jupyter Notebook**: Interactive execution and structured Markdown documentation.

---

## 4. Project Structure

```text
bitcoin-market-analysis/
├── data/
│   └── bitcoin.csv                 # Raw historical Bitcoin dataset
├── notebooks/
│   └── bitcoin_analysis.ipynb      # Main end-to-end EDA Jupyter Notebook
├── outputs/
│   ├── bitcoin_cleaned.csv         # Cleaned and sorted dataset
│   ├── summary_metrics.csv         # Calculated empirical metrics summary
│   ├── summary_metrics.png         # Visual summary metrics scorecard / table
│   ├── bitcoin_price_trend.png     # Bitcoin closing price over time
│   ├── bitcoin_volume_trend.png    # 24-hour trading volume over time
│   ├── bitcoin_moving_averages.png # Price with 7-day and 30-day SMAs
│   ├── bitcoin_return_distribution.png # Distribution of daily % returns
│   └── bitcoin_correlation_heatmap.png # Correlation matrix heatmap
├── requirements.txt                # Minimal Python package dependencies
└── README.md                       # Project documentation and guide
```

---

## 5. Dataset Information & Download Instructions

The default dataset included in `data/bitcoin.csv` contains daily historical Bitcoin market data sourced directly from [CoinGecko](https://www.coingecko.com/):

| Column | Description |
| :--- | :--- |
| **Date** | Observation date (`YYYY-MM-DD`) |
| **Price** | Daily closing price in USD ($) |
| **Volume** | 24-hour aggregate trading volume in USD ($) |
| **Market Cap** | Circulating market capitalization in USD ($) |

### How to Download or Update the Dataset

If you ever wish to refresh or use a custom dataset:

#### Option A: Download from CoinGecko (Recommended)
1. Visit the [CoinGecko Bitcoin Historical Data page](https://www.coingecko.com/en/coins/bitcoin/historical_data).
2. Select your desired date range.
3. Click **Export as CSV**.
4. Save the downloaded file as `data/bitcoin.csv`.

#### Option B: Download via Yahoo Finance
1. Visit [Yahoo Finance BTC-USD](https://finance.yahoo.com/quote/BTC-USD/history/).
2. Select time period (e.g., 1 Year or Max) and click **Apply**.
3. Click **Download** to obtain the CSV.
4. Save the file as `data/bitcoin.csv`.

> **Note on Column Compatibility**: The notebook automatically handles variations in column naming (such as `Date` vs. `snapped_at`, `Price` vs. `Close`, or `Volume` vs. `total_volume`).

---

## 6. Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/bitcoin-market-analysis.git
   cd bitcoin-market-analysis
   ```

2. **(Optional) Create and activate a virtual environment:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. **Install the required dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

---

## 7. How to Run the Notebook

You can run the analysis either interactively through Jupyter or directly from the terminal.

### Interactive Mode (Jupyter Notebook / JupyterLab)
Launch the Jupyter server:
```bash
jupyter notebook notebooks/bitcoin_analysis.ipynb
```
Select **Kernel -> Restart & Run All** to execute all cells sequentially from top to bottom.

### Headless / Command-Line Mode
To execute the entire notebook and update all figures in-place via the command line:
```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/bitcoin_analysis.ipynb
```

---

## 8. Main Analyses & Generated Outputs

Upon running the notebook, the following deliverables are automatically generated in the `outputs/` folder:

1. **`bitcoin_cleaned.csv`**: Cleaned, date-standardized, deduplicated, and chronologically sorted market data.
2. **`summary_metrics.csv`**: Tabular export of all key calculated statistics.
3. **`summary_metrics.png`**: High-resolution visual summary metrics matrix/scorecard table.
4. **`bitcoin_price_trend.png`**: High-resolution chart tracing historical price fluctuations.
5. **`bitcoin_volume_trend.png`**: Bar chart showing 24-hour trading volume.
6. **`bitcoin_moving_averages.png`**: Multi-line visualization comparing daily prices against 7-day and 30-day moving averages.
7. **`bitcoin_return_distribution.png`**: Histogram and Kernel Density Estimate (KDE) curve evaluating daily return symmetry and fat-tail risk.
8. **`bitcoin_correlation_heatmap.png`**: Annotated heatmap evaluating interdependencies between price, volume, market cap, and returns.

---

## 9. Summary of Key Analytical Findings

Below is a summary of the actual empirical findings calculated from the historical dataset:

- **High-Low Range**: Bitcoin recorded a period high of **$115,226.58** and a period low of **$58,566.09**.
- **Moving Average Behavior**: The 7-day SMA dampens day-to-day noise while closely hugging price direction. Crossovers with the 30-day SMA clearly delineate shifts between upward momentum and consolidation phases.
- **Annualized Volatility**: Annualized volatility measured approximately **43.91%**, illustrating the high-volatility nature of cryptocurrency compared to traditional equity indexes.
- **Return Distribution**: The distribution of daily returns is leptokurtic (featuring fat tails), showing that large tail events (such as the largest single-day gain of **+11.94%** and largest single-day drop of **-14.07%**) occur more frequently than in a standard normal distribution.
- **Correlation**: Market Capitalization correlates near-perfectly with Price ($r \approx 1.0$), while Trading Volume spikes during high-volatility sessions and major price moves.

---

## 10. License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
