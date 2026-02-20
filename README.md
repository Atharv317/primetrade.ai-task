# Trader Performance vs Market Sentiment Analysis  
Primetrade.ai – Round 0 Assignment  

## 📌 Objective

To analyze how Bitcoin market sentiment (Fear/Greed) influences trader behavior and performance on Hyperliquid.

The goal is to uncover sentiment-driven behavioral patterns and propose actionable, regime-aware trading strategies.

---

## 📂 Dataset Description

Two datasets were used:

### 1️⃣ Bitcoin Market Sentiment
- Date
- Classification (Extreme Fear, Fear, Neutral, Greed, Extreme Greed)

### 2️⃣ Hyperliquid Trader Data
Includes:
- Account
- Execution Price
- Size (USD / Tokens)
- Side (BUY / SELL)
- Closed PnL
- Fee
- Timestamp
- Trade ID

---

## 🛠 Methodology

### 1️⃣ Data Preparation
- Checked for missing values and duplicates
- Converted timestamps to datetime format
- Aligned both datasets at daily level
- Merged trader activity with daily sentiment classification

### 2️⃣ Feature Engineering

Created daily metrics per trader:
- Daily PnL
- Trade count
- Average trade size
- Win rate
- Long/Short ratio
- Total fees

Additional metrics:
- Volatility (PnL standard deviation)
- Risk-adjusted return (mean / std)
- Drawdown proxy (minimum daily PnL)

### 3️⃣ Segmentation

Traders were segmented into:
- High vs Low activity traders (based on trade frequency quantiles)
- Top 30% vs Others (based on cumulative PnL)

This enabled regime-based performance comparison.

---

## 📊 Key Findings

### 1️⃣ Fear Regimes Drive Higher Activity
- Trade frequency increases significantly during Fear regimes.
- Position sizes are larger during Fear periods.
- Traders exhibit greater aggression during stress conditions.

### 2️⃣ Fear Produces Higher Returns but Lower Consistency
- Average daily PnL is highest during Fear.
- However, win rate is lower compared to Extreme Greed.
- Risk-adjusted returns show greater dispersion during Fear.

### 3️⃣ Extreme Greed Favors Stability
- Highest win rate observed during Extreme Greed.
- Lower volatility dispersion relative to Fear regimes.

### 4️⃣ Contrarian Long Bias During Fear
- Long exposure increases during Fear regimes (~52%).
- Indicates dip-buying or volatility-capture behavior.

---

## 📈 Strategy Recommendations

### 1️⃣ Regime-Based Risk Adjustment
During Fear regimes:
- Allow higher activity
- Apply tighter risk controls
- Avoid excessive leverage concentration

### 2️⃣ Momentum Optimization During Extreme Greed
- Allocate capital toward high win-rate traders
- Favor trend-following strategies
- Reduce unnecessary over-trading

### 3️⃣ Sentiment-Driven Exposure Scaling
- Use sentiment classification as regime signal
- Apply volatility-adjusted position sizing
- Adapt long/short bias dynamically

---

## 🔁 Reproducibility

Environment:
- Python 3.12
- pandas
- numpy
- matplotlib
- seaborn

To run:
1. Place datasets in project directory
2. Open notebook
3. Run all cells sequentially

---

## 📌 Conclusion

Market sentiment significantly influences trader behavior, risk dispersion, and performance consistency.

Fear regimes amplify volatility and activity, while Extreme Greed improves trade consistency.

These findings highlight the importance of regime-aware trading frameworks instead of static rule-based systems.
