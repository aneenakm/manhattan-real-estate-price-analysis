# 🏙️ Manhattan Real Estate Price Analysis

**Neighbourhood price trends, property-type insights and value drivers (Nov 2025 – Oct 2026)**

An exploratory data analysis (EDA) project that turns raw NYC Department of Finance sales records into clear, decision-ready insights about the Manhattan property market.

---

## 📌 Project Overview

| Item | Detail |
|---|---|
| Domain | Real estate / public-sector analytics |
| Project type | Exploratory Data Analysis and business insights |
| Data source | NYC Department of Finance – Rolling Sales Data |
| Period | November 2025 – October 2026 (rolling 12 months) |
| Records | 19,484 raw → **14,005 clean market sales** |
| Tools | Python, Pandas, NumPy, Matplotlib, Seaborn, Plotly, Jupyter |

## 🎯 Objectives

1. Clean and standardise the raw sales data (missing values, duplicates, non-market sales, outliers).
2. Measure market activity by neighbourhood and month.
3. Compare median prices and price per sq ft across neighbourhoods, property types and building age.
4. Identify which property attributes are most associated with price.
5. Detect high-value and lower-priced neighbourhoods.
6. Present findings with clear visuals and practical recommendations.

## 🔄 Workflow

Data loading → Data understanding → Data cleaning → Feature engineering → EDA (univariate, bivariate, multivariate) → Insights and recommendations

## 🧹 Data Cleaning Summary

| Step | Rule | Rows left |
|---|---|---|
| Raw file | Loaded 21 variables, standardised names and data types | 19,484 |
| Non-market sales | Kept sale price ≥ \$10,000 (23.3% were mostly zero-dollar transfers) | 14,951 |
| Outliers | IQR rule on log10(price), keeping \$83,192 – \$25.8M (574 sales, 3.8%) | 14,377 |
| Bulk deals | Same price, date and neighbourhood on 3+ rows counted once | 14,005 |

Impossible sizes and future years were set to missing and **not** imputed. Price per sq ft is calculated only for whole-building types (houses, rental buildings, commercial), because condo and co-op rows carry the whole building's size.

## 🔍 Key Findings

- **Typical price:** median ≈ **\$1.3M** vs mean \$2.36M – prices are right-skewed, so medians are used.
- **Market structure:** condos (47.8%) and co-ops (42.0%) make up almost 90% of sales; two thirds of sales are under \$2M.
- **Property type is the strongest price driver:** co-ops ≈ \$0.86M, condos ≈ \$1.58M, rental buildings ≈ \$4.7M, houses ≈ \$5.3M. Co-ops sell below condos in all 10 busiest neighbourhoods.
- **Busy ≠ expensive:** the Upper East Side (59-79) has the most sales (1,606) but a median of only \$1.46M. For condos, SoHo is about 5.7× Harlem-East.
- **Affordability:** Midtown East and Murray Hill are the only busy areas where entry-level sales (under \$1M) are the largest group.
- **Seasonality:** volume peaks in June and July, but the median price stays within \$1.2M–\$1.4M all year.
- **Building age:** no straight-line link with price (-0.08), but condo prices follow a **U-shape** (new and 100+ year buildings cost most).
- **Building size:** no visible link with price, though size is recorded for only ~9% of sales.

## ⚠️ Limitations

- Outliers were **removed, not flagged**, so results describe the *typical* market and understate the luxury end, whole-building sales and total sales value.
- Only 12 months of data; the last quarter covers only October.
- Building size is missing for most sales; some groups have very few sales.
- The analysis is descriptive – it shows patterns, not causes.

## 🛠️ Tech Stack

`Python` · `Pandas` · `NumPy` · `Matplotlib` · `Seaborn` · `Plotly` · `Jupyter Notebook`

## 📂 Repository Structure

```
manhattan-real-estate-price-analysis/
├── rollingsales_manhattan.xlsx      # download from NYC DOF (see below)
├── Manhattan_Real_Estate_Price_Analysis.ipynb
├── SRS_Manhattan_Property_Sales_Analysis.pdf
└── README.md
```

## ▶️ How to Run

1. Clone the repository
   ```bash
   git clone https://github.com/aneenakm/manhattan-real-estate-price-analysis.git
   cd manhattan-real-estate-price-analysis
   ```
2. Install the dependencies
   ```bash
   pip install -r requirements.txt
   ```
3. Download the Manhattan rolling sales file from the [NYC DOF Rolling Sales page](https://www.nyc.gov/site/finance/property/property-rolling-sales-data.page) and save it in `data/` as `rollingsales_manhattan.xlsx`.
4. Open the notebook and run all cells from top to bottom
   ```bash
   jupyter notebook notebooks/Manhattan_Real_Estate_Price_Analysis.ipynb
   ```

> The notebook reads the file with `skiprows=4`. Update the file path in the loading cell if your folder layout differs.

**requirements.txt**
```
pandas
numpy
matplotlib
seaborn
plotly
openpyxl
jupyter
```

## 🚀 Future Work

- Flag outliers instead of deleting them, and compare results with and without them.
- Build a regression or gradient-boosting price model.
- Add more years of data to test seasonality and trends.
- Build an interactive dashboard (Tableau, Power BI or Streamlit).

## 👤 Author

**Aneena KM**
[LinkedIn](https://www.linkedin.com/in/aneena-km-27a48932b/) · [GitHub](https://github.com/aneenakm)

## 📄 Data License

The data is public government data published by the NYC Department of Finance and is free to use.
