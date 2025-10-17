# Exploratory Data Analysis of Indonesian Stock Market (2019–2024)

## 🎯 Objective
To explore trends, volatility, and correlations among selected major Indonesian stocks (BBCA, BBRI, BMRI, TLKM, ASII) and derive actionable insights for investors and analysts.

## 🧰 Tools & Libraries
- Python (pandas, numpy)
- yfinance (for data retrieval)
- matplotlib, seaborn (visualization)
- Jupyter Notebook

## 📂 Repository Structure
```
Indonesian_Stock_EDA/
 ┣ data/                         ← will contain stock_data.csv after running the notebook
 ┣ notebooks/Indonesian_Stock_EDA.ipynb
 ┣ images/                       ← generated charts after running the notebook
 ┣ reports/summary_insights.pdf  ← short PDF summary
 ┣ README.md
```

## ▶️ How to run
1. Ensure Python 3.8+ and packages installed: `pip install pandas numpy matplotlib seaborn yfinance jupyterlab`
2. Open `notebooks/Indonesian_Stock_EDA.ipynb` and run all cells.
3. The notebook fetches data via yfinance and saves `data/stock_data.csv` for reproducibility.

## 📈 Key Deliverables
- Trend plot of adjusted close prices
- Correlation heatmap of daily returns
- Volatility comparison bar chart
- `data/ticker_stats.csv` with mean returns and volatility per ticker

## 📌 Notes
- The notebook is designed to be educational and portfolio-ready. Replace tickers or date ranges as needed.
- For GitHub display, run the notebook once locally to populate `images/` and `data/` so the repository preview shows visuals.
