
# 📊 Trader Performance vs Market Sentiment Analysis (Hyperliquid)

## 🧠 Overview

This project analyzes the relationship between Bitcoin market sentiment (Fear/Greed Index) and trader performance on Hyperliquid.

The goal is to understand whether market sentiment influences trading behavior and profitability, and to derive actionable trading insights from behavioral patterns.

---

## 📁 Datasets Used

### 1. Bitcoin Market Sentiment Dataset
- Columns: Date, Classification (Fear / Greed)
- Source: Provided by Primetrade.ai assignment

### 2. Historical Trader Dataset (Hyperliquid)
- Includes:
  account, symbol, execution price, size, side, time,
  leverage, closedPnL, position details, and trade metadata

---

## 🎯 Objective

To analyze how trader performance and behavior change under different market sentiment conditions (Fear vs Greed) and identify actionable trading strategies.

---

## 🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Jupyter Notebook / Google Colab

---

## ⚙️ Workflow

### 1. Data Loading & Inspection
- Loaded both datasets
- Checked shape, missing values, and duplicates
- Converted timestamp fields to datetime format

### 2. Data Cleaning
- Handled missing values
- Standardized date formats
- Removed duplicates (if any)

### 3. Feature Engineering
Key metrics created:
- Daily PnL per account
- Win rate per trader
- Trade frequency per day
- Average trade size
- Leverage distribution
- Long/Short ratio
- Drawdown proxy (based on PnL changes)

### 4. Data Alignment
- Merged sentiment dataset with trader dataset on daily level
- Created unified analysis dataset

---

## 📊 Analysis Performed

### 1. Sentiment vs Performance
- Compared trader PnL during Fear vs Greed days
- Analyzed differences in win rate and profitability

### 2. Behavioral Changes
- Studied changes in:
  - trade frequency
  - leverage usage
  - position sizing
  - long/short bias

### 3. Trader Segmentation
Traders were grouped into:
- High leverage vs low leverage traders
- Frequent vs infrequent traders
- Consistent winners vs inconsistent traders

---

## 🔍 Key Insights

- Trader performance varies significantly between Fear and Greed market conditions.
- High leverage traders tend to show higher volatility in returns.
- During Fear periods, trading frequency often decreases but risk-taking behavior increases for some segments.
- Consistent winners maintain stable behavior across sentiment conditions, unlike inconsistent traders.

---

## 💡 Actionable Strategy Recommendations

1. Reduce leverage exposure during Fear-driven markets for high-risk trader segments.
2. Encourage higher trade frequency strategies during Greed phases where liquidity and momentum are stronger.
3. Identify consistent traders and prioritize strategies based on their behavioral stability rather than short-term profit spikes.

---

## 📈 Visualizations Included

- PnL comparison: Fear vs Greed days
- Trade frequency distribution
- Leverage distribution by segment
- Profitability heatmaps
- Trader segmentation charts

---

## 🚀 How to Run

1. Clone the repository
```bash
git clone https://github.com/yourusername/prime-trade-analysis.git
