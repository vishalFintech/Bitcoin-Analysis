# INDUSTRIAL TRAINING REPORT
## on
# “Exploring the Bitcoin Cryptocurrency Market: Exploratory Data Analysis & Financial Time-Series Modeling”
## at
# “Codec Technologies Pvt. Ltd.”

**Submitted in partial fulfillment of the requirements for the award of degree of**  
**Bachelor of Technology**  
**In**  
**“Computer Science and Engineering (Data Science)”**  
*(NBA Accredited 2023–2027)*

**Submitted By:**  
**Vishal Kushwaha**  
**Roll No: 2305251540065**

**BUDDHA INSTITUTE OF TECHNOLOGY**  
*(Affiliated to Dr. A.P.J. Abdul Kalam Technical University, Lucknow)*  
**CL-1, Sector-7, GIDA, GORAKHPUR**

---

\newpage

## DECLARATION

I, **Vishal Kushwaha**, Student of B. Tech final year CSE branch (Data Science), declare that I have completed my Industrial Training from **20 August 2026 to 20 September 2026** which is a part of the curriculum at **“Codec Technologies Pvt. Ltd.”** on **“Data Science”** which is submitted by me to the Department of Computer Science and Engineering, **BUDDHA INSTITUTE OF TECHNOLOGY**, Gorakhpur affiliated to Dr. A.P.J. Abdul Kalam Technical University, Lucknow.

\
**Date:** ..............................  
**Name:** Vishal Kushwaha  
**Roll No:** 2305251540065  

---

\newpage

## ACKNOWLEDGEMENT

It gives me a great sense of pleasure to present the report of Industrial Training undertaken during B. Tech Third/Final Year. I owe a special debt of gratitude to **Dr. Anurag Shrivastava**, Program Manager, **Codec Technologies Pvt. Ltd.** for his constant support and guidance throughout the course of my work. His sincerity, thoroughness, and perseverance have been a constant source of inspiration for me. It is only through his cognizant efforts that my endeavors have seen the light of day.

I also take this opportunity to acknowledge the contribution of **Mr. Krishna Jaiswal**, Department of Computer Science and Engineering (Data Science), **Buddha Institute of Technology** for his full support, academic mentorship, and assistance during the training.

\
**Signature:** ..............................  
**Date:** ..............................  
**Name:** Vishal Kushwaha  
**Roll No:** 2305251540065  

---

\newpage

## CERTIFICATE

*(Internship Certificate issued by Codec Technologies Pvt. Ltd. for Data Science Intern role)*

<div align="center">
  <img src="outputs/certificate.png" alt="Internship Certificate issued by Codec Technologies Pvt. Ltd." width="95%" />
  <p><em>Figure: Internship certificate issued by Codec Technologies Pvt. Ltd. (20 August 2026 to 20 September 2026)</em></p>
</div>

---

\newpage

## ABSTRACT

This report describes the one-month industrial training in **Data Science & Exploratory Data Analysis (EDA)** completed at **Codec Technologies Pvt. Ltd.** from 20 August 2026 to 20 September 2026 as a **Data Science Intern** under an AICTE & ICAC approved internship programme. The primary objective of the training was to design and implement an end-to-end, reproducible data science pipeline to analyze the cryptocurrency market through historical Bitcoin (BTC) transaction and pricing records. 

The training was structured into eight progressive technical tasks organized across four tiers of increasing analytical depth. At the **Beginner Level (Tasks 1 & 2)**, the programming environment was established with dynamic filesystem resolution, raw financial datasets were ingested via Pandas, and structural schema audits and descriptive statistical profiles were generated. At the **Intermediate Level (Tasks 3 & 4)**, a defensive data cleaning pipeline was constructed to standardize disparate vendor schemas, enforce ISO-8601 datetime parsing, resolve intraday duplicate timestamps, guarantee chronological monotonicity, and render high-resolution time-series visualizations of daily closing prices and 24-hour trading volumes. At the **Advanced Level (Tasks 5 & 6)**, quantitative financial feature engineering was performed: day-over-day percentage returns were calculated, statistical risk distributions were evaluated via Kernel Density Estimation (KDE) demonstrating heavy leptokurtic fat tails (excess kurtosis of 5.99), and annualized volatility was modeled at 43.91% utilizing the cryptocurrency-specific $\sqrt{365}$ scaling rule; additionally, 7-day and 30-day Simple Moving Averages (SMAs) were constructed to smooth high-frequency price noise and identify momentum regime crossovers. At the **Expert Level (Tasks 7 & 8)**, a multivariate Pearson correlation matrix and annotated heatmap were generated (revealing a 0.9999 correlation between price and market cap), historical market extremes were extracted dynamically (identifying a period high of \$115,226.58, a low of \$58,566.09, a single-day surge of +11.94%, and a single-day crash of -14.07%), and an automated executive reporting engine was implemented to generate publication-grade summary scorecards and machine-readable data exports.

The training significantly strengthened my technical proficiency in Python, Pandas, NumPy, Matplotlib, and Seaborn, while imparting foundational best practices in financial time-series engineering, risk modeling, data immutability, and reproducible research workflows.

---

\newpage

## CONTENTS

| Section | Title | Page No. |
| :--- | :--- | :--- |
| **1.** | **INTRODUCTION** | **7** |
| | 1.1 About the Organization | 7 |
| | 1.2 Introduction of the Training | 7 |
| | 1.3 Objectives of the Training | 8 |
| | 1.4 Methodology and Work Approach | 8 |
| | 1.5 Tools and Software Used | 8 |
| **2.** | **DETAILS OF TRAINING** | **9** |
| | 2.1 Training Overview and Tools | 9 |
| | 2.2 Task 1 – Environment Setup & Dataset Ingestion | 10 |
| | 2.3 Task 2 – Data Schema Audit & Descriptive Profiling | 11 |
| | 2.4 Task 3 – Data Cleaning, Schema Harmonization & Deduplication | 13 |
| | 2.5 Task 4 – Time-Series Price Trend & Trading Volume Analysis | 14 |
| | 2.6 Task 5 – Daily Return Distribution & Annualized Volatility Modeling | 16 |
| | 2.7 Task 6 – Trend Smoothing with 7-Day & 30-Day Moving Averages | 18 |
| | 2.8 Task 7 – Multidimensional Correlation Matrix & Heatmap Analysis | 20 |
| | 2.9 Task 8 – Market Extremes Extraction & Automated Visual Scorecard | 21 |
| | 2.10 Skills and Learning Outcomes | 23 |
| | 2.11 Testing, Empirical Metrics & Verification Summary | 24 |
| | 2.12 Source Code of Key Pipeline Modules | 25 |
| **3.** | **CONCLUSION** | **29** |
| | 3.1 Key Empirical Findings & Learnings | 29 |
| | 3.2 Limitations and Future Scope | 29 |
| **4.** | **REFERENCES** | **30** |

---

\newpage

# 1. INTRODUCTION

### 1.1 About the Organization

**Codec Technologies Pvt. Ltd.** (Codec Technologies) is a premier global technology platform and IT solutions provider dedicated to empowering technical learners and connecting emerging talent with industry-driven engineering practices worldwide. The organisation delivers specialized information technology, business consultancy, and software engineering services across more than 27 countries, driving digital transformation and strategic innovation for enterprise clients.

Alongside its corporate consultancy operations, Codec Technologies conducts AICTE and ICAC approved industrial training and internship programmes tailored for university engineering students. These programmes immerse trainees in industry-level workflows across domains such as Data Science, Artificial Intelligence, Machine Learning, and Web Technologies. Interns complete rigorously scoped, production-grade projects evaluated through iterative code reviews, architectural benchmarks, and weekly performance assessments overseen by dedicated industry supervisors. The organisation's Mumbai corporate office is situated at the Chandivali IT Hub.

I was placed in the **Data Science Intern** role for the duration of the industrial training under the direct supervision and guidance of **Dr. Anurag Shrivastava**, Program Manager.

---

### 1.2 Introduction of the Training

Data Science is the interdisciplinary field that leverages scientific algorithms, mathematical modeling, high-performance computing, and domain expertise to extract actionable knowledge and empirical insights from noisy, unstructured, or time-dependent data. Within quantitative finance and financial engineering, **Exploratory Data Analysis (EDA)** represents the indispensable first phase of any analytics pipeline. Raw asset prices collected from exchanges are inherently noisy, non-stationary, and vulnerable to irregularities such as missing candles, duplicate snapshots, and vendor schema shifts. Thorough data auditing, cleaning, transformation, and empirical visualization are essential precursors before building predictive forecasting systems or quantitative risk engines.

Bitcoin (BTC), launched in 2008 by Satoshi Nakamoto as a peer-to-peer electronic cash system, operates on a continuous, decentralized blockchain ledger. Because cryptocurrency markets trade 24 hours a day, 7 days a week, 365 days a year without market halts or circuit breakers, they exhibit unique statistical properties: high annualized volatility, non-Gaussian return distributions featuring pronounced leptokurtosis ("fat tails"), and cyclical momentum shifts.

The industrial training was organized as an end-to-end, reproducible Data Science project titled **“Exploring the Bitcoin Cryptocurrency Market: Exploratory Data Analysis & Financial Time-Series Modeling”**. The training comprised eight technical tasks structured systematically into four levels of increasing analytical complexity:

- **Level 1 – Beginner:**
  - **Task 1: Environment Setup & Dataset Ingestion** (Dynamic path resolution, workspace configuration, and tabular loading of raw CSV time-series records via Pandas).
  - **Task 2: Data Schema Audit & Descriptive Profiling** (Structural auditing, missing-value evaluation, dimensionality verification, and five-number statistical summaries).
- **Level 2 – Intermediate:**
  - **Task 3: Data Cleaning, Schema Harmonization & Deduplication** (Vendor-agnostic column mapping, ISO-8601 datetime coercion, chronological sorting, intraday duplicate resolution, and serialized output export).
  - **Task 4: Time-Series Price Trend & Trading Volume Analysis** (High-resolution time-series plotting of closing price trajectories and daily dollar trading volume liquidity dynamics).
- **Level 3 – Advanced:**
  - **Task 5: Daily Return Distribution & Annualized Volatility Modeling** (Vectorized daily percentage returns, Kernel Density Estimation [KDE], tail-risk analysis, skewness, excess kurtosis, and annualizing volatility via the $\sqrt{365}$ crypto scaling law).
  - **Task 6: Trend Smoothing with 7-Day & 30-Day Moving Averages** (Rolling arithmetic means for signal noise reduction, momentum regime identification, and crossover evaluation).
- **Level 4 – Expert:**
  - **Task 7: Multidimensional Correlation Matrix & Heatmap Analysis** (Pairwise Pearson correlation analysis across Price, Market Cap, Volume, and Daily Return with Seaborn heatmaps).
  - **Task 8: Market Extremes Extraction & Automated Visual Scorecard** (Dynamic identification of all-time highs/lows, record daily gains/losses, automated CSV export, and rendering an executive graphical metrics scorecard table).

---

### 1.3 Objectives of the Training

The core technical objectives of the industrial training were:

1. **Reproducible Pipeline Architecture:** To construct an automated, idempotent Python data science pipeline that executes reliably across differing runtime environments without hardcoded paths.
2. **Defensive Data Cleaning & Harmonization:** To cleanse raw cryptocurrency market data by mapping varying column schemas (`Date`/`snapped_at`, `Price`/`Close`), parsing timestamps, eliminating duplicate daily timestamps, and enforcing chronological ordering.
3. **Macroeconomic Trajectory & Liquidity Profiling:** To analyze Bitcoin’s historical closing price movements across market cycles and evaluate 24-hour trading volume fluctuations as an indicator of market depth and liquidity.
4. **Noise Filtering via Moving Averages:** To calculate and visualize 7-day and 30-day Simple Moving Averages (SMAs) to isolate underlying macro trends from high-frequency market fluctuations.
5. **Statistical Risk & Return Quantification:** To compute daily percentage returns, evaluate parametric and non-parametric distribution metrics (mean, variance, skewness, excess kurtosis), and apply the institutional $\sqrt{365}$ volatility annualization scaling formula.
6. **Cross-Feature Correlation Evaluation:** To quantify pairwise interdependencies between asset valuation, network capitalization, trade volume, and returns using Pearson correlation heatmaps.
7. **Empirical Extremes Extraction:** To algorithmically identify period extremes including cycle peaks, cyclical troughs, maximum single-session profits, and maximum drawdowns.
8. **Automated Executive Deliverables:** To export clean datasets (`bitcoin_cleaned.csv`), tabular statistical findings (`summary_metrics.csv`), and publication-quality figures at 300 DPI for stakeholder review.

---

### 1.4 Methodology and Work Approach

The training adhered to an iterative, test-driven data science workflow. Each stage of the pipeline built directly upon the validated outputs of preceding steps:

```
[Raw CSV Dataset in data/]
        │
        ▼ (Task 1: Dynamic Path Resolution & Pandas Loading)
[DataFrame Ingestion & Runtime Memory Verification]
        │
        ▼ (Task 2: Schema Audit, Dtypes, Missing Value Detection)
[Structural Integrity & Parametric Profiling]
        │
        ▼ (Task 3: Rename Mapping, Datetime Coercion, Deduplication, Chronological Sort)
[Cleaned Time-Series Dataset (outputs/bitcoin_cleaned.csv)]
        │
        ▼ (Task 4: Matplotlib Time-Series & Volume Visualizations)
[Price Trend & 24h Trading Volume Charts]
        │
        ▼ (Task 5 & 6: Returns, Annualized Volatility, KDE, 7d/30d Rolling SMAs)
[Statistical Risk Distribution & Moving Average Overlays]
        │
        ▼ (Task 7 & 8: Pearson Correlation Heatmap, Extremes Extraction & Visual Table)
[Automated Executive Summary Scorecard (outputs/summary_metrics.png & .csv)]
```

The day-to-day execution cycle followed rigorous standard operating procedures:
1. **Requirement Formulation:** Reviewing the quantitative brief, mathematical formulations, and expected visual outputs.
2. **Algorithmic Development:** Writing vectorized Python implementations using Pandas and NumPy in VS Code and Jupyter Notebook.
3. **Execution & Validation:** Executing notebooks both interactively and headlessly via `jupyter nbconvert`, checking console logs, shape assertions, and descriptive bounds.
4. **Visualization Refinement:** Customizing axes, labels, legends, color palettes, and DPI settings to achieve publication-grade graphics.
5. **Artifact Export & Documentation:** Persisting clean data, metric CSVs, and PNG plots into structured directory locations.

---

### 1.5 Tools and Software Used

| Tool / Software | Category | Specific Role in Training |
| :--- | :--- | :--- |
| **Python 3.10+ / 3.13** | Programming Language | Core execution engine for mathematical and analytical scripts |
| **Pandas** | Data Wrangling Library | Ingestion, column standardization, time-series indexing, rolling windows, and CSV serialization |
| **NumPy** | Numerical Computing | Vectorized array math, statistical variance calculations, and square-root annualization |
| **Matplotlib** | Data Visualization | Rendering time-series line plots, volume bar charts, and programmatic table figures |
| **Seaborn** | Statistical Plotting | Constructing Kernel Density Estimation (KDE) return distributions and correlation heatmaps |
| **Jupyter Notebook / VS Code** | IDE & Interactive Notebook | Interactive code prototyping, cell-by-cell validation, and reproducible reporting |
| **CoinGecko / Yahoo Finance** | Data Provider | Sourcing verifiable 365-day historical Bitcoin market pricing and volume records |

---

\newpage

# 2. DETAILS OF TRAINING

### 2.1 Training Overview and Tools

| Parameter | Specification |
| :--- | :--- |
| **Organisation** | Codec Technologies Pvt. Ltd. |
| **Programme** | AICTE & ICAC Approved Industrial Training and Internship |
| **Role** | Data Science Intern |
| **Duration** | 1 Month (20 August 2026 to 20 September 2026) |
| **Domain** | Data Science (Exploratory Data Analysis & Financial Time-Series) |
| **Core Languages** | Python 3.10+ / 3.13 |
| **Libraries & Frameworks** | Pandas, NumPy, Matplotlib, Seaborn, OS, Sys |
| **Development Environments**| Jupyter Notebook, Visual Studio Code, Terminal (Zsh/Bash) |
| **External Data Source** | CoinGecko Historical Market API / Yahoo Finance BTC-USD |

#### Project Directory Structure
The codebase was organized strictly according to reproducible data science engineering standards:

```text
Bitcoin/
├── data/
│   └── bitcoin.csv                     # Raw, immutable historical market dataset
├── notebooks/
│   └── bitcoin_analysis.ipynb          # End-to-end reproducible EDA Jupyter Notebook
├── outputs/
│   ├── bitcoin_cleaned.csv             # Cleaned, standardized, chronologically sorted dataset
│   ├── summary_metrics.csv             # Tabular summary of all calculated empirical findings
│   ├── summary_metrics.png             # Executive graphical summary metrics scorecard
│   ├── bitcoin_price_trend.png         # High-resolution closing price time-series chart
│   ├── bitcoin_volume_trend.png        # Daily 24-hour trading volume liquidity bar chart
│   ├── bitcoin_moving_averages.png     # Price with 7-day and 30-day Simple Moving Averages
│   ├── bitcoin_return_distribution.png # Daily return histogram with KDE curve and volatility stats
│   └── bitcoin_correlation_heatmap.png # Annotated Pearson correlation matrix heatmap
├── requirements.txt                    # Minimal environment dependencies
├── README.md                           # Comprehensive documentation and reproduction guide
└── PRESENTATION_NOTES.md               # Technical defense notes, methodology, and viva Q&A
```

#### Separation of Concerns & Pipeline Architecture
The pipeline enforces strict separation between:
1. **Raw Storage Layer (`data/`):** Treated as read-only and immutable. Raw files are never modified in-place.
2. **Transformation & Engineering Layer (`notebooks/`):** Encapsulates data validation, cleansing algorithms, rolling calculations, and statistical operations.
3. **Presentation & Serialization Layer (`outputs/`):** All derived artifacts, high-resolution figures, and statistical tables are written here, enabling complete recalculation from scratch without side effects.

---

### 2.2 Task 1 – Environment Setup & Dataset Ingestion

**Objective:** To establish an execution-invariant Python data science workspace, verify runtime dependencies, implement dynamic directory path resolution, and ingest raw historical Bitcoin time-series records into a Pandas DataFrame.

#### Implementation
A significant hurdle in data science workflows is broken relative file paths when scripts are executed from different subdirectories. To solve this, dynamic path virtualization was implemented: the script inspects the current working directory, checks both `./data/bitcoin.csv` and `../data/bitcoin.csv`, and automatically resolves output directories.

```python
import os
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Dynamic path resolution to support execution from project root or notebooks folder
if os.path.exists('data/bitcoin.csv'):
    data_path = 'data/bitcoin.csv'
    output_dir = 'outputs'
elif os.path.exists('../data/bitcoin.csv'):
    data_path = '../data/bitcoin.csv'
    output_dir = '../outputs'
else:
    raise FileNotFoundError("Could not find 'bitcoin.csv' in 'data/' directory.")

os.makedirs(output_dir, exist_ok=True)

# Load raw dataset into a Pandas DataFrame
df_raw = pd.read_csv(data_path)
print(f"Dataset successfully loaded from: {data_path}")
print(f"Total Rows: {df_raw.shape[0]} | Total Columns: {df_raw.shape[1]}")
```

<div align="center">
  <img src="outputs/task1_data_ingestion.png" alt="Figure 1: Output of Task 1 – Environment initialization and raw dataset ingestion" width="95%" />
  <p><em>Figure 1: Output of Task 1 – Environment initialization and raw dataset ingestion</em></p>
</div>

#### Concepts Used
- **Dynamic Path Virtualization:** Prevents `FileNotFoundError` across different runtime working directories (VS Code vs. command line vs. Jupyter kernel).
- **Pandas DataFrame Structure:** In-memory two-dimensional labeled data structures with heterogeneous columns, optimizing memory alignment for fast vectorized columnar operations.
- **CSV Ingestion Mechanics:** Buffered I/O parsing of comma-separated text into structured contiguous memory blocks.

#### Testing
- **Test Performed:** Executed script from both root directory and `notebooks/` directory. Inspected row and column counts.
- **Expected Result:** Dataset loads without path errors; confirms 366 raw records across 4 columns (`Date`, `Price`, `Volume`, `Market Cap`).

---

### 2.3 Task 2 – Data Schema Audit & Descriptive Profiling

**Objective:** To perform structural auditing of raw financial features, inspect column data types, verify non-null counts, and compute baseline five-number parametric summaries.

#### Implementation
Before transforming financial records, structural properties were audited using `.head()`, `.tail()`, `.shape`, `.info()`, and `.describe()`:

```python
# Audit schema, data types, and null records
print("--- Dataset Information & Schema ---")
print(f"Shape: {df_raw.shape[0]} rows x {df_raw.shape[1]} columns\n")
df_raw.info()

# Generate descriptive parametric summary
print("\n--- Summary Statistics of Raw Numerical Features ---")
print(df_raw.describe().round(2))
```

<div align="center">
  <img src="outputs/task2_schema_audit.png" alt="Figure 2: Output of Task 2 – Schema inspection and baseline statistical profiling" width="95%" />
  <p><em>Figure 2: Output of Task 2 – Schema inspection and baseline statistical profiling</em></p>
</div>

#### Concepts Used
- **Data Type Auditing:** Detecting strings erroneously representing numbers or dates (e.g., date strings stored as generic `object` types).
- **Parametric vs. Non-Parametric Metrics:** Evaluating central tendency (mean, median) against dispersion (standard deviation, interquartile range) to assess preliminary market scale.
- **Missing Value Auditing:** Ensuring no missing rows compromise rolling window computations downstream.

#### Testing
- **Test Performed:** Inspected `df_raw.isnull().sum()` and verified column types.
- **Expected Result:** Zero missing values detected; confirms closing prices span from \$58,566.09 to \$115,226.58.

---

### 2.4 Task 3 – Data Cleaning, Schema Harmonization & Deduplication

**Objective:** To construct a defensive, vendor-agnostic cleaning pipeline that standardizes column schemas, converts timestamps to ISO-8601 datetime objects, resolves intraday duplicates, enforces chronological sorting, and exports a cleansed dataset.

#### Implementation
Data feeds from different vendors employ inconsistent column identifiers (e.g., CoinGecko uses `snapped_at`, Yahoo Finance uses `Date` or `Close`). Furthermore, real-time pulls often include duplicate entries for the current date. A modular transformation engine was created:

```python
df = df_raw.copy()

# Step 3.1: Vendor-agnostic column normalization
col_rename = {}
for col in df.columns:
    clean_name = col.strip().lower()
    if clean_name in ['date', 'snapped_at', 'timestamp']:
        col_rename[col] = 'Date'
    elif clean_name in ['price', 'close', 'adj close']:
        col_rename[col] = 'Price'
    elif clean_name in ['volume', 'total_volume']:
        col_rename[col] = 'Volume'
    elif clean_name in ['market cap', 'market_cap', 'marketcap']:
        col_rename[col] = 'Market Cap'

df.rename(columns=col_rename, inplace=True)

# Step 3.2: Enforce ISO-8601 Datetime formatting
df['Date'] = pd.to_datetime(df['Date'], errors='coerce')
df.dropna(subset=['Date', 'Price'], inplace=True)

# Step 3.3: Resolve intraday duplicates (retain latest closing snapshot)
df = df.drop_duplicates(subset=['Date'], keep='last')

# Step 3.4: Guarantee chronological ascending order
df = df.sort_values(by='Date', ascending=True).reset_index(drop=True)

# Step 3.5: Export validated cleaned dataset
cleaned_path = os.path.join(output_dir, 'bitcoin_cleaned.csv')
df.to_csv(cleaned_path, index=False)
print(f"Cleaned dataset saved: {df.shape[0]} rows -> {cleaned_path}")
```

<div align="center">
  <img src="outputs/task3_data_cleaning.png" alt="Figure 3: Output of Task 3 – Sanitized, deduplicated, chronologically sorted dataset" width="95%" />
  <p><em>Figure 3: Output of Task 3 – Sanitized, deduplicated, chronologically sorted dataset</em></p>
</div>

#### Concepts Used
- **Schema Harmonization:** Decouples the analytical pipeline from specific vendor formats.
- **Chronological Monotonicity:** Critical requirement for time-series operations; unsorted data completely invalidates lag and rolling window math.
- **Idempotent Data Sanitization:** Preserves raw data while guaranteeing clean inputs for downstream stages.

#### Testing
- **Test Performed:** Validated `df['Date'].is_monotonic_increasing`, verified row count decreased by 1 due to duplicate removal, and confirmed output was created at `outputs/bitcoin_cleaned.csv`.
- **Expected Result:** Exactly 365 strictly consecutive daily trading records sorted in ascending order.

---

### 2.5 Task 4 – Time-Series Price Trend & Trading Volume Analysis

**Objective:** To visualize historical closing price fluctuations across market cycles and evaluate 24-hour trading volume distributions as an indicator of liquidity depth.

#### Implementation
Using Matplotlib, two dedicated high-resolution visual charts were generated and saved at 300 DPI:
1. `bitcoin_price_trend.png`: Visualizes price trajectory in USD.
2. `bitcoin_volume_trend.png`: Illustrates 24-hour trading volume scaled in billions of dollars ($B).

```python
# Chart 4.1: Bitcoin Closing Price Trend Over Time
plt.figure(figsize=(14, 6))
plt.plot(df['Date'], df['Price'], color='#f7931a', linewidth=2, label='Bitcoin Price (USD)')
plt.title('Bitcoin (BTC) Price Trend Over Time', fontsize=15, fontweight='bold', pad=15)
plt.xlabel('Date', fontsize=12)
plt.ylabel('Price in USD ($)', fontsize=12)
plt.gca().yaxis.set_major_formatter('${x:,.0f}')
plt.grid(True, linestyle='--', alpha=0.5)
plt.legend(loc='upper right')
plt.tight_layout()
plt.savefig(os.path.join(output_dir, 'bitcoin_price_trend.png'), dpi=300)
plt.close()

# Chart 4.2: 24-Hour Daily Trading Volume
plt.figure(figsize=(14, 6))
plt.bar(df['Date'], df['Volume'] / 1e9, color='#2a9d8f', width=1.0, alpha=0.75, label='Daily Volume ($B)')
plt.title('Bitcoin Daily Trading Volume Over Time', fontsize=15, fontweight='bold', pad=15)
plt.xlabel('Date', fontsize=12)
plt.ylabel('Trading Volume (Billions USD)', fontsize=12)
plt.grid(True, linestyle='--', alpha=0.5)
plt.legend(loc='upper right')
plt.tight_layout()
plt.savefig(os.path.join(output_dir, 'bitcoin_volume_trend.png'), dpi=300)
plt.close()
```

<div align="center">
  <img src="outputs/bitcoin_price_trend.png" alt="Figure 4a: Historical Bitcoin closing price trend over the 365-day period" width="95%" />
  <p><em>Figure 4a: Output of Task 4 – Historical Bitcoin closing price trend over the 365-day period</em></p>
</div>

<div align="center">
  <img src="outputs/bitcoin_volume_trend.png" alt="Figure 4b: 24-hour daily trading volume in Billions USD" width="95%" />
  <p><em>Figure 4b: Output of Task 4 – 24-hour daily trading volume in Billions USD</em></p>
</div>

#### Concepts Used
- **Time-Series Charting:** Mapping temporal indices on the horizontal axis with customized currency formatting on the vertical axis.
- **Liquidity & Volume Clustering:** In financial markets, volume represents market participation. Volume surges during sharp breakouts or panic sell-offs (e.g., February 2026 spikes exceeding \$130 Billion) demonstrate that market volatility stimulates liquidity.

#### Testing
- **Test Performed:** Inspected generated PNG files in `outputs/` for proper axis scaling, currency tickers, and visual readability.
- **Expected Result:** High-resolution charts successfully saved at 300 DPI without clipped labels.

---

### 2.6 Task 5 – Daily Return Distribution & Annualized Volatility Modeling

**Objective:** To calculate day-over-day percentage returns, model their empirical probability distribution using Kernel Density Estimation (KDE), evaluate skewness and excess kurtosis (fat tails), and compute annualized volatility utilizing the 24/7/365 cryptocurrency rule.

#### Implementation
Daily percentage return quantifies the relative price change from trading session $t-1$ to $t$:

$$\text{Daily Return}_t = \left( \frac{\text{Price}_t - \text{Price}_{t-1}}{\text{Price}_{t-1}} \right) \times 100$$

Standard equity markets annualize volatility using $\sqrt{252}$ (accounting for weekends and market holidays). Because Bitcoin trades 24/7/365 on a decentralized network, the square-root of time scaling law requires $\sqrt{365}$:

$$\sigma_{\text{annualized}} = \sigma_{\text{daily}} \times \sqrt{365}$$

```python
# Compute daily returns
df['Daily_Return_Pct'] = df['Price'].pct_change() * 100
clean_returns = df['Daily_Return_Pct'].dropna()

# Calculate empirical moments and volatility
mean_return = clean_returns.mean()
daily_vol = clean_returns.std()
annualized_vol = daily_vol * np.sqrt(365)
skew = clean_returns.skew()
kurt = clean_returns.kurtosis()

# Visualize return distribution with KDE
plt.figure(figsize=(12, 6))
sns.histplot(clean_returns, bins=50, kde=True, color='#457b9d', stat='density', alpha=0.6)
plt.axvline(0, color='black', linestyle='--', linewidth=1)
plt.axvline(mean_return, color='red', linestyle='-', linewidth=1.5, 
            label=f'Mean Return: {mean_return:.2f}%')
plt.title('Distribution of Bitcoin Daily Percentage Returns', fontsize=15, fontweight='bold', pad=15)
plt.xlabel('Daily Return (%)', fontsize=12)
plt.ylabel('Density', fontsize=12)

# Annotate statistical metrics
stats_text = (f'Mean: {mean_return:.2f}%\n'
              f'Daily Volatility (σ): {daily_vol:.2f}%\n'
              f'Annualized Volatility (365d): {annualized_vol:.2f}%\n'
              f'Skewness: {skew:.2f}\n'
              f'Excess Kurtosis: {kurt:.2f}')
plt.gca().text(0.03, 0.95, stats_text, transform=plt.gca().transAxes,
               fontsize=10, verticalalignment='top',
               bbox=dict(boxstyle='round,pad=0.5', facecolor='white', edgecolor='#cccccc', alpha=0.9))
plt.legend(loc='upper right')
plt.tight_layout()
plt.savefig(os.path.join(output_dir, 'bitcoin_return_distribution.png'), dpi=300)
plt.close()
```

<div align="center">
  <img src="outputs/bitcoin_return_distribution.png" alt="Figure 5: Daily return distribution showing Kernel Density Estimate (KDE) and fat tails" width="95%" />
  <p><em>Figure 5: Output of Task 5 – Daily return distribution showing Kernel Density Estimate (KDE) and fat tails</em></p>
</div>

#### Concepts Used
- **The $\sqrt{365}$ Square-Root of Time Rule:** Adjusts daily risk parameters to annual terms for continuous 24/7/365 digital asset networks.
- **Leptokurtosis ("Fat-Tail" Risk):** An excess kurtosis of **5.99** demonstrates that extreme tail events (+11.94% single-day surge, -14.07% crash) occur far more frequently than a Gaussian bell curve assumes, invalidating standard normal distribution assumptions in crypto portfolio risk models.
- **Kernel Density Estimation (KDE):** Non-parametric estimation of the continuous probability density function.

#### Testing
- **Test Performed:** Computed mean, standard deviation, skewness, and excess kurtosis across the 364 valid return records.
- **Expected Result:** Mean daily return = -0.06%; Daily volatility = 2.30%; Annualized volatility = 43.91%; Excess kurtosis = 5.99.

---

### 2.7 Task 6 – Trend Smoothing with 7-Day & 30-Day Moving Averages

**Objective:** To compute rolling Simple Moving Averages (7-day and 30-day SMAs) to filter high-frequency market noise and analyze momentum crossover signals.

#### Implementation
A Simple Moving Average (SMA) calculates the arithmetic mean over a sliding retrospective window:

$$\text{SMA}_{k, t} = \frac{1}{k} \sum_{i=0}^{k-1} \text{Price}_{t-i}$$

The 7-day SMA captures short-term weekly momentum, while the 30-day SMA establishes the intermediate monthly baseline:

```python
# Calculate rolling moving averages
df['SMA_7'] = df['Price'].rolling(window=7).mean()
df['SMA_30'] = df['Price'].rolling(window=30).mean()

# Multi-line moving average visualization
plt.figure(figsize=(14, 7))
plt.plot(df['Date'], df['Price'], color='#cccccc', linewidth=1.5, alpha=0.7, label='Daily Price')
plt.plot(df['Date'], df['SMA_7'], color='#e76f51', linewidth=2, label='7-Day SMA (Short-Term)')
plt.plot(df['Date'], df['SMA_30'], color='#1d3557', linewidth=2.5, label='30-Day SMA (Medium-Term)')

plt.title('Bitcoin Price with 7-Day & 30-Day Simple Moving Averages', fontsize=15, fontweight='bold', pad=15)
plt.xlabel('Date', fontsize=12)
plt.ylabel('Price in USD ($)', fontsize=12)
plt.gca().yaxis.set_major_formatter('${x:,.0f}')
plt.grid(True, linestyle='--', alpha=0.5)
plt.legend(loc='upper right')
plt.tight_layout()
plt.savefig(os.path.join(output_dir, 'bitcoin_moving_averages.png'), dpi=300)
plt.close()
```

<div align="center">
  <img src="outputs/bitcoin_moving_averages.png" alt="Figure 6: Price smoothing with 7-day and 30-day Simple Moving Averages" width="95%" />
  <p><em>Figure 6: Output of Task 6 – Price smoothing with 7-day and 30-day Simple Moving Averages</em></p>
</div>

#### Concepts Used
- **Signal-to-Noise Ratio Enhancement:** Moving averages act as low-pass filters that eliminate intraday volatility spikes while preserving underlying structural direction.
- **Momentum Crossovers:** When the responsive 7-day SMA crosses below the 30-day SMA, it signals bearish momentum transition; upward crossovers indicate bullish regime shifts.
- **Lookahead Bias Prevention:** Calculating moving averages using purely retrospective historical windows $[t-k+1, t]$ guarantees that future information does not leak into earlier data points.

#### Testing
- **Test Performed:** Inspected first 6 rows of `SMA_7` and 29 rows of `SMA_30` for appropriate `NaN` initialization due to window warm-up.
- **Expected Result:** Moving averages compute correctly; plot cleanly depicts crossover regimes across the 365-day timeline.

---

### 2.8 Task 7 – Multidimensional Correlation Matrix & Heatmap Analysis

**Objective:** To quantify pairwise linear relationships between closing price, trading volume, circulating market capitalization, and daily returns using Pearson correlation coefficients and an annotated heatmap.

#### Implementation
The Pearson correlation coefficient $r_{x,y}$ quantifies linear dependency:

$$r_{x, y} = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum (x_i - \bar{x})^2 \sum (y_i - \bar{y})^2}}$$

```python
# Compute pairwise correlation matrix
numeric_cols = [c for c in ['Price', 'Volume', 'Market Cap', 'Daily_Return_Pct'] if c in df.columns]
corr_matrix = df[numeric_cols].corr()

# Render annotated Seaborn heatmap
plt.figure(figsize=(8, 6))
sns.heatmap(
    corr_matrix,
    annot=True,
    fmt='.3f',
    cmap='coolwarm',
    vmin=-1,
    vmax=1,
    linewidths=0.5,
    cbar_kws={'label': 'Pearson Correlation Coefficient'}
)
plt.title('Correlation Heatmap: Bitcoin Market Features', fontsize=14, fontweight='bold', pad=15)
plt.tight_layout()
plt.savefig(os.path.join(output_dir, 'bitcoin_correlation_heatmap.png'), dpi=300)
plt.close()
```

<div align="center">
  <img src="outputs/bitcoin_correlation_heatmap.png" alt="Figure 7: Pearson correlation matrix heatmap across market features" width="80%" />
  <p><em>Figure 7: Output of Task 7 – Pearson correlation matrix heatmap across market features</em></p>
</div>

#### Concepts Used
- **Collinearity Between Price & Market Cap ($r = 0.9999$):** Validates that market capitalization is overwhelmingly driven by price fluctuation rather than changes in token supply issuance.
- **Volume Correlation ($r = 0.457$):** Moderate positive relationship between price and volume indicates that high-value market regimes attract larger aggregate capital flow.
- **Return Independence ($r \approx 0.005$ with Price):** Demonstrates that large percentage gains or losses occur across both low and high absolute price regimes.

#### Testing
- **Test Performed:** Validated mathematical bounds $-1 \le r \le 1$ and verified diagonal elements equal $1.000$.
- **Expected Result:** Heatmap displays values matching the empirical correlation matrix precisely.

---

### 2.9 Task 8 – Market Extremes Extraction & Automated Visual Scorecard

**Objective:** To algorithmically identify period extremes (all-time highs, lows, record gains, and record losses), export findings to machine-readable CSV, and render an executive graphical metrics scorecard table.

#### Implementation
Using Pandas `idxmax()` and `idxmin()`, key market inflection points were isolated. A summary DataFrame was assembled, exported to `summary_metrics.csv`, and rendered as a publication-ready scorecard image (`summary_metrics.png`) using the Matplotlib Table API with conditional formatting:

```python
# Extract historical extremes
max_price_row = df.loc[df['Price'].idxmax()]
min_price_row = df.loc[df['Price'].idxmin()]
df_valid_ret = df.dropna(subset=['Daily_Return_Pct'])
max_gain_row = df_valid_ret.loc[df_valid_ret['Daily_Return_Pct'].idxmax()]
max_loss_row = df_valid_ret.loc[df_valid_ret['Daily_Return_Pct'].idxmin()]

start_price = df.iloc[0]['Price']
end_price = df.iloc[-1]['Price']
total_return = ((end_price - start_price) / start_price) * 100

summary_data = [
    {"Metric": "Analysis Period Start", "Value": df['Date'].min().strftime('%Y-%m-%d')},
    {"Metric": "Analysis Period End", "Value": df['Date'].max().strftime('%Y-%m-%d')},
    {"Metric": "Total Analyzed Days", "Value": f"{len(df)} days"},
    {"Metric": "Period Starting Price", "Value": f"${start_price:,.2f}"},
    {"Metric": "Period Ending Price", "Value": f"${end_price:,.2f}"},
    {"Metric": "Total Period Price Return", "Value": f"{total_return:+.2f}%"},
    {"Metric": "All-Time High in Period", "Value": f"${max_price_row['Price']:,.2f} ({max_price_row['Date'].strftime('%Y-%m-%d')})"},
    {"Metric": "All-Time Low in Period", "Value": f"${min_price_row['Price']:,.2f} ({min_price_row['Date'].strftime('%Y-%m-%d')})"},
    {"Metric": "Mean Daily Return", "Value": f"{mean_return:+.2f}%"},
    {"Metric": "Daily Volatility (Std Dev)", "Value": f"{daily_vol:.2f}%"},
    {"Metric": "Annualized Volatility (365d)", "Value": f"{annualized_vol:.2f}%"},
    {"Metric": "Largest Single-Day Gain", "Value": f"+{max_gain_row['Daily_Return_Pct']:.2f}% ({max_gain_row['Date'].strftime('%Y-%m-%d')})"},
    {"Metric": "Largest Single-Day Loss", "Value": f"{max_loss_row['Daily_Return_Pct']:.2f}% ({max_loss_row['Date'].strftime('%Y-%m-%d')})"}
]

summary_df = pd.DataFrame(summary_data)
summary_df.to_csv(os.path.join(output_dir, 'summary_metrics.csv'), index=False)

# Render executive scorecard table image
fig, ax = plt.subplots(figsize=(11, 7.2), dpi=300)
ax.axis('off')
table = ax.table(
    cellText=[[r['Metric'], str(r['Value'])] for _, r in summary_df.iterrows()],
    colLabels=['Performance & Risk Metric', 'Calculated Empirical Value'],
    cellLoc='left', loc='center', bbox=[0.04, 0.08, 0.92, 0.78]
)
table.auto_set_font_size(False)
table.set_fontsize(11)
# Apply styling, header background, and zebra striping
for (r_idx, c_idx), cell in table.get_celld().items():
    if r_idx == 0:
        cell.set_facecolor('#1d3557')
        cell.set_text_props(color='white', fontweight='bold')
    else:
        cell.set_facecolor('#f8f9fa' if r_idx % 2 == 1 else '#ffffff')
plt.savefig(os.path.join(output_dir, 'summary_metrics.png'), dpi=300, bbox_inches='tight')
plt.close()
```

<div align="center">
  <img src="outputs/summary_metrics.png" alt="Figure 8a: Executive Summary Metrics Scorecard Table" width="95%" />
  <p><em>Figure 8a: Output of Task 8 – Executive Summary Metrics Scorecard Table</em></p>
</div>

<div align="center">
  <img src="outputs/Bitcoin Market Analysis Dashboard.png" alt="Figure 8b: End-to-End Bitcoin Market Analysis Graphical Dashboard" width="98%" />
  <p><em>Figure 8b: Output of Task 8 – End-to-End Bitcoin Market Analysis Graphical Dashboard</em></p>
</div>

#### Concepts Used
- **Dynamic Extrema Querying:** Extracts key risk-reward thresholds directly from empirical data without hardcoded assertions.
- **Automated Scorecard Serialization:** Programmatically converts numerical pipeline states into presentation-ready visual tables.

#### Testing
- **Test Performed:** Verified contents of `summary_metrics.csv` and confirmed generation of `summary_metrics.png`.
- **Expected Result:** Period High = \$115,226.58; Period Low = \$58,566.09; Largest Gain = +11.94%; Largest Loss = -14.07%.

---

### 2.10 Skills and Learning Outcomes

The industrial training provided rigorous experiential learning across several computer science, data engineering, and quantitative financial disciplines:

1. **Python Data Science Toolchain:** Mastered industry-standard libraries including Pandas for tabular manipulation, NumPy for vectorized computations, and Matplotlib/Seaborn for statistical data visualization.
2. **Financial Time-Series Engineering:** Learned key mechanics of non-stationary financial data, including timestamp parsing, chronological sorting, rolling window computations, and lookahead bias prevention.
3. **Quantitative Volatility & Risk Modeling:** Understood parametric versus empirical risk, the mathematics of leptokurtosis ("fat tails"), and the theoretical distinction between equities annualization ($\sqrt{252}$) and 24/7/365 crypto asset annualization ($\sqrt{365}$).
4. **Defensive Software Engineering:** Designed resilient ingestion pipelines capable of handling vendor schema shifts (`Price` vs. `Close`), missing rows, and duplicate daily records.
5. **Reproducible Research Standards:** Established structured repository design (`data/`, `notebooks/`, `outputs/`), ensuring any analyst can clone the workspace and reproduce identical findings with a single execution command.

---

### 2.11 Testing, Empirical Metrics & Verification Summary

Every task was systematically verified against empirical criteria. The table below outlines each task's verification method and calculated result:

| Task # | Task Description | Verification Method / Test Performed | Empirical Expected Result | Status |
| :---: | :--- | :--- | :--- | :---: |
| **1** | Environment Setup & Ingestion | Loaded CSV with dynamic path resolution; checked shape and memory | Loaded 366 raw records across 4 columns without path errors | **PASSED** |
| **2** | Schema Audit & Profiling | Inspected `.info()`, `.describe()`, and audited missing null counts | Verified 0 null values; closing prices range \$58,566.09 – \$115,226.58 | **PASSED** |
| **3** | Cleaning & Deduplication | Standardized columns, parsed datetimes, dropped duplicates, sorted dates | Exactly 365 daily rows; saved to `outputs/bitcoin_cleaned.csv` | **PASSED** |
| **4** | Price & Volume Visuals | Generated line and bar charts with custom currency formatting at 300 DPI | Saved `bitcoin_price_trend.png` and `bitcoin_volume_trend.png` | **PASSED** |
| **5** | Return Distribution & Risk | Computed returns, KDE curve, $\sigma_{\text{daily}}$, and annualized volatility | Mean = -0.06%, Vol = 43.91%, Kurtosis = 5.99; saved to PNG | **PASSED** |
| **6** | 7d & 30d Moving Averages | Verified rolling window calculation, warm-up NaNs, and crossover lines | Saved `bitcoin_moving_averages.png`; smoothed trend clearly visible | **PASSED** |
| **7** | Correlation Heatmap | Validated Pearson matrix values and rendered Seaborn heatmap | Price & Cap $r=0.9999$; Return vs Price $r=0.005$; saved to PNG | **PASSED** |
| **8** | Extremes & Scorecard | Identified cycle extremes, exported summary CSV, rendered visual table | High=\$115,226.58, Low=\$58,566.09; saved `summary_metrics.png` | **PASSED** |

---

### 2.12 Source Code of Key Pipeline Modules

The core automated pipeline modules are documented below for comprehensive evaluation:

#### Module 1: Ingestion, Path Virtualization & Defensive Cleaning (`bitcoin_analysis.ipynb`)
```python
import os
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Dynamic path resolution
if os.path.exists('data/bitcoin.csv'):
    data_path, output_dir = 'data/bitcoin.csv', 'outputs'
elif os.path.exists('../data/bitcoin.csv'):
    data_path, output_dir = '../data/bitcoin.csv', '../outputs'
else:
    raise FileNotFoundError("Could not find 'bitcoin.csv' in 'data/' directory.")

os.makedirs(output_dir, exist_ok=True)
df_raw = pd.read_csv(data_path)

# Normalize column schemas
col_rename = {}
for col in df_raw.columns:
    clean_name = col.strip().lower()
    if clean_name in ['date', 'snapped_at', 'timestamp']: col_rename[col] = 'Date'
    elif clean_name in ['price', 'close', 'adj close']: col_rename[col] = 'Price'
    elif clean_name in ['volume', 'total_volume']: col_rename[col] = 'Volume'
    elif clean_name in ['market cap', 'market_cap']: col_rename[col] = 'Market Cap'

df = df_raw.rename(columns=col_rename).copy()
df['Date'] = pd.to_datetime(df['Date'], errors='coerce')
df.dropna(subset=['Date', 'Price'], inplace=True)
df = df.drop_duplicates(subset=['Date'], keep='last')
df = df.sort_values(by='Date', ascending=True).reset_index(drop=True)
df.to_csv(os.path.join(output_dir, 'bitcoin_cleaned.csv'), index=False)
```

#### Module 2: Quantitative Feature Engineering & Volatility Modeling
```python
# Compute daily returns and moving averages
df['Daily_Return_Pct'] = df['Price'].pct_change() * 100
df['SMA_7'] = df['Price'].rolling(window=7).mean()
df['SMA_30'] = df['Price'].rolling(window=30).mean()

clean_returns = df['Daily_Return_Pct'].dropna()
mean_daily_return = clean_returns.mean()
daily_volatility = clean_returns.std()
annualized_volatility = daily_volatility * np.sqrt(365)  # 24/7/365 crypto market rule
return_skewness = clean_returns.skew()
excess_kurtosis = clean_returns.kurtosis()

print(f"Annualized Volatility (365d): {annualized_volatility:.2f}%")
print(f"Excess Kurtosis (Fat Tails) : {excess_kurtosis:.2f}")
```

#### Module 3: Statistical Visualizations (KDE Distribution & Dual Moving Averages)
```python
# 1. Return Distribution with KDE
plt.figure(figsize=(12, 6))
sns.histplot(clean_returns, bins=50, kde=True, color='#457b9d', stat='density', alpha=0.6)
plt.axvline(0, color='black', linestyle='--', linewidth=1)
plt.axvline(mean_daily_return, color='red', linestyle='-', linewidth=1.5,
            label=f'Mean Return: {mean_daily_return:.2f}%')
plt.title('Distribution of Bitcoin Daily Percentage Returns', fontsize=15, fontweight='bold', pad=15)
plt.xlabel('Daily Return (%)', fontsize=12)
plt.ylabel('Density', fontsize=12)
plt.legend(loc='upper right')
plt.tight_layout()
plt.savefig(os.path.join(output_dir, 'bitcoin_return_distribution.png'), dpi=300)
plt.close()

# 2. Moving Average Smoothing
plt.figure(figsize=(14, 7))
plt.plot(df['Date'], df['Price'], color='#cccccc', linewidth=1.5, alpha=0.7, label='Daily Price')
plt.plot(df['Date'], df['SMA_7'], color='#e76f51', linewidth=2, label='7-Day SMA')
plt.plot(df['Date'], df['SMA_30'], color='#1d3557', linewidth=2.5, label='30-Day SMA')
plt.title('Bitcoin Price with 7-Day & 30-Day Moving Averages', fontsize=15, fontweight='bold', pad=15)
plt.xlabel('Date', fontsize=12)
plt.ylabel('Price in USD ($)', fontsize=12)
plt.gca().yaxis.set_major_formatter('${x:,.0f}')
plt.grid(True, linestyle='--', alpha=0.5)
plt.legend(loc='upper right')
plt.tight_layout()
plt.savefig(os.path.join(output_dir, 'bitcoin_moving_averages.png'), dpi=300)
plt.close()
```

#### Module 4: Correlation Matrix Heatmap & Automated Executive Scorecard Generation
```python
# Correlation Heatmap
numeric_cols = [c for c in ['Price', 'Volume', 'Market Cap', 'Daily_Return_Pct'] if c in df.columns]
corr_matrix = df[numeric_cols].corr()

plt.figure(figsize=(8, 6))
sns.heatmap(corr_matrix, annot=True, fmt='.3f', cmap='coolwarm', vmin=-1, vmax=1, linewidths=0.5)
plt.title('Correlation Heatmap: Bitcoin Market Features', fontsize=14, fontweight='bold', pad=15)
plt.tight_layout()
plt.savefig(os.path.join(output_dir, 'bitcoin_correlation_heatmap.png'), dpi=300)
plt.close()

# Market Extremes Extraction & Visual Table
max_p = df.loc[df['Price'].idxmax()]
min_p = df.loc[df['Price'].idxmin()]
valid_r = df.dropna(subset=['Daily_Return_Pct'])
max_g = valid_r.loc[valid_r['Daily_Return_Pct'].idxmax()]
max_l = valid_r.loc[valid_r['Daily_Return_Pct'].idxmin()]

start_p = df.iloc[0]['Price']
end_p = df.iloc[-1]['Price']
total_ret = ((end_p - start_p) / start_p) * 100

summary_records = [
    {"Metric": "Analysis Period Start", "Value": df['Date'].min().strftime('%Y-%m-%d')},
    {"Metric": "Analysis Period End", "Value": df['Date'].max().strftime('%Y-%m-%d')},
    {"Metric": "Total Analyzed Days", "Value": f"{len(df)} days"},
    {"Metric": "Period Starting Price", "Value": f"${start_p:,.2f}"},
    {"Metric": "Period Ending Price", "Value": f"${end_p:,.2f}"},
    {"Metric": "Total Period Price Return", "Value": f"{total_ret:+.2f}%"},
    {"Metric": "All-Time High in Period", "Value": f"${max_p['Price']:,.2f} ({max_p['Date'].strftime('%Y-%m-%d')})"},
    {"Metric": "All-Time Low in Period", "Value": f"${min_p['Price']:,.2f} ({min_p['Date'].strftime('%Y-%m-%d')})"},
    {"Metric": "Mean Daily Return", "Value": f"{mean_daily_return:+.2f}%"},
    {"Metric": "Daily Volatility (Std Dev)", "Value": f"{daily_volatility:.2f}%"},
    {"Metric": "Annualized Volatility (365d)", "Value": f"{annualized_volatility:.2f}%"},
    {"Metric": "Largest Single-Day Gain", "Value": f"+{max_g['Daily_Return_Pct']:.2f}% ({max_g['Date'].strftime('%Y-%m-%d')})"},
    {"Metric": "Largest Single-Day Loss", "Value": f"{max_l['Daily_Return_Pct']:.2f}% ({max_l['Date'].strftime('%Y-%m-%d')})"}
]

summary_df = pd.DataFrame(summary_records)
summary_df.to_csv(os.path.join(output_dir, 'summary_metrics.csv'), index=False)

fig, ax = plt.subplots(figsize=(11, 7.2), dpi=300)
ax.axis('off')
table = ax.table(
    cellText=[[r['Metric'], str(r['Value'])] for _, r in summary_df.iterrows()],
    colLabels=['Performance & Risk Metric', 'Calculated Empirical Value'],
    cellLoc='left', loc='center', bbox=[0.04, 0.08, 0.92, 0.78]
)
table.auto_set_font_size(False)
table.set_fontsize(11)
for (r, c), cell in table.get_celld().items():
    if r == 0:
        cell.set_facecolor('#1d3557')
        cell.set_text_props(color='white', fontweight='bold')
    else:
        cell.set_facecolor('#f8f9fa' if r % 2 == 1 else '#ffffff')
plt.savefig(os.path.join(output_dir, 'summary_metrics.png'), dpi=300, bbox_inches='tight')
plt.close()
```

---

\newpage

# 3. CONCLUSION

### 3.1 Key Empirical Findings & Learnings

The one-month industrial training at **Codec Technologies Pvt. Ltd.** (conducted from 20 August 2026 to 20 September 2026) provided comprehensive, hands-on experience across the entire Data Science lifecycle, specifically tailored to financial time-series analysis and cryptocurrency market dynamics. Starting from a raw multi-column CSV dataset, an end-to-end reproducible analytical pipeline was developed to ingest, audit, standardize, smooth, and statistically evaluate Bitcoin's market performance across a 365-day historical timeline.

Completing the eight progressive tasks yielded several critical empirical conclusions:
1. **Macro Trend & Cyclical Regimes:** Over the 365-day observation window (2025-10-14 to 2026-10-13), Bitcoin recorded a cycle peak of **\$115,226.58** and an intermediate low of **\$58,566.09**, settling at **\$83,150.78** (a net period price return of **-27.84%**).
2. **Noise Filtering via Moving Averages:** The 7-day Simple Moving Average effectively dampens short-term daily noise while maintaining responsiveness to weekly momentum shifts. Crossovers with the 30-day baseline SMA clearly delineated transitions between market rallies and prolonged consolidation phases.
3. **Elevated Volatility Profile:** Bitcoin’s daily standard deviation of **2.30%** translates into an annualized volatility of **43.91%** under the $\sqrt{365}$ scaling rule. This confirms Bitcoin's position as a high risk-reward asset class compared to traditional equity benchmarks (such as the S&P 500, which typically exhibits ~15% annualized volatility).
4. **Leptokurtic Return Distribution ("Fat Tails"):** Daily percentage returns exhibited an excess kurtosis of **5.99**. This heavy-tailed distribution confirms that large, sudden shocks—such as the maximum single-day gain of **+11.94%** and maximum single-day crash of **-14.07%**—occur with significantly higher probability than Gaussian normal distribution models predict.
5. **Volume-Volatility Liquidity Dynamics:** Daily trading volume spiked sharply during major market capitulation sessions (exceeding \$130 Billion in February 2026), proving that heightened price volatility stimulates market liquidity and liquidation cascades.

### 3.2 Limitations and Future Scope

While the project established a robust, reproducible Exploratory Data Analysis workflow, several natural extensions represent promising avenues for future research:
- **Multi-Asset Comparative Benchmarking:** Expanding the pipeline to ingest and compare Bitcoin against Ethereum (ETH), Solana (SOL), and macro benchmarks such as Gold (XAU) and the S&P 500.
- **Parametric & Non-Parametric Value at Risk (VaR):** Implementing Historical Simulation and Monte Carlo methods to model portfolio Value at Risk and Expected Shortfall (CVaR).
- **Predictive Time-Series Modeling:** Integrating supervised machine learning and deep learning architectures (such as ARIMA, Prophet, and Long Short-Term Memory [LSTM] networks) to model directional regime probabilities.
- **Intraday Order Book & On-Chain Analytics:** Incorporating high-frequency order book depth, bid-ask spreads, and on-chain blockchain metrics (e.g., active wallet addresses and miner hash rates) to assess network health alongside market pricing.

I express my deepest gratitude to **Codec Technologies Pvt. Ltd.** and my mentor **Dr. Anurag Shrivastava** for their continuous support and technical mentorship throughout this internship.

---

\newpage

# 4. REFERENCES

1. McKinney, W. (2022). *Python for Data Analysis: Data Wrangling with Pandas, NumPy, and Jupyter* (3rd ed.). O’Reilly Media.
2. Pandas Development Team. (2026). *Pandas Documentation: Time Series / Date Functionality*. https://pandas.pydata.org/docs/user_guide/timeseries.html
3. Harris, C. R., Millman, K. J., van der Walt, S. J., et al. (2020). *Array programming with NumPy*. Nature, 585(7825), 357–362. https://doi.org/10.1038/s41586-020-2649-2
4. Hunter, J. D. (2007). *Matplotlib: A 2D Graphics Environment*. Computing in Science & Engineering, 9(3), 90–95. https://doi.org/10.1109/MCSE.2007.55
5. Waskom, M. L. (2021). *Seaborn: statistical data visualization*. Journal of Open Source Software, 6(60), 3021. https://doi.org/10.21105/joss.03021
6. Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System*. https://bitcoin.org/bitcoin.pdf
7. Hull, J. C. (2021). *Options, Futures, and Other Derivatives* (11th ed.). Pearson Education.
8. CoinGecko API & Historical Cryptocurrency Data Documentation. https://www.coingecko.com/en/api
9. Yahoo Finance BTC-USD Historical Market Data. https://finance.yahoo.com/quote/BTC-USD/history/
10. Codec Technologies Pvt. Ltd. https://www.codectechnologies.in
