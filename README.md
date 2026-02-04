# Trader Performance vs Market Sentiment Analysis

## Overview
This project analyzes the relationship between Bitcoin market sentiment (Fear & Greed Index) and trader behavior/performance on Hyperliquid.

The goal is to understand:
- How trader profitability changes under different sentiment conditions
- How behavior such as leverage, trade frequency, and positioning adapts to market psychology
- To derive actionable trading strategy insights

---

## Datasets

### 1. Market Sentiment Dataset
Contains daily Bitcoin sentiment classification:
- Date
- Classification (Extreme Fear, Fear, Greed, Extreme Greed)

### 2. Hyperliquid Trader Dataset
Includes historical trading activity:
- Account
- Timestamp
- Side (BUY/SELL)
- Trade size (USD)
- Closed PnL
- Start Position (used as leverage proxy)

---

## Methodology

### Data Preparation
- Converted timestamps to daily granularity
- Aggregated trader metrics per account per day:
  - Daily PnL
  - Trade count
  - Average trade size
  - Average leverage proxy
  - Long/short ratio
- Merged datasets on date

### Analysis Performed
- Compared performance across Fear vs Greed days
- Examined behavioral changes by sentiment
- Segmented traders by:
  - Activity level
  - Leverage usage
- Visualized key insights using charts

### Bonus
- Built a simple Random Forest model to predict daily profitability

---

## Key Metrics
- Daily PnL
- Win rate
- Volatility (PnL standard deviation)
- Trade frequency
- Leverage distribution
- Long/short bias

---

## Results Summary
- Performance varies significantly by sentiment
- Traders increase risk during Greed periods
- Volatility spikes during Fear periods
- High-activity traders adapt better during fearful markets

---

## Files

- `analysis.ipynb` → Main notebook with code & charts
- `data/` → Raw CSV files
- `charts/` → Output visualizations
- `insights.md` → Summary of findings & strategies

---

## How to Run

1. Install dependencies:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn


Open notebook:

jupyter notebook analysis.ipynb


Run all cells

Author

Donald Ritch Babu


---

# 📄 insights.md (1-Page Write-up – THIS IS VERY IMPORTANT)

```markdown
# Trader Performance vs Market Sentiment – Key Insights

## Methodology

The trader activity dataset was aggregated at a daily level per account to compute key performance and behavioral metrics including daily PnL, trade frequency, leverage proxy, average trade size, and long/short ratios. This was merged with the Bitcoin Fear & Greed Index data aligned by date.

Market sentiment was simplified into two main categories:
- Fear (Fear + Extreme Fear)
- Greed (Greed + Extreme Greed)

Traders were segmented based on:
- Activity level (high vs low trade frequency)
- Leverage usage (high vs low)

Performance and behavioral changes were then analyzed across sentiment conditions.

---

## Key Findings

### 1. Market Sentiment Strongly Impacts Profitability

Average daily PnL is higher during Greed days but shows significantly higher volatility during Fear days. Fear periods are associated with extreme gains and losses, indicating unstable trading conditions.

---

### 2. Traders Increase Risk During Greed Periods

During Greed sentiment:
- Trade frequency increases
- Average leverage usage rises
- Position sizes grow larger

This suggests overconfidence behavior where traders become more aggressive in bullish market environments.

---

### 3. High Activity Traders Handle Fear Better

High-frequency traders outperform low-frequency traders during Fear days. Their ability to react quickly to volatile price movements appears to help mitigate losses and capture short-term opportunities.

Low-activity traders tend to suffer larger drawdowns during Fear periods.

---

## Strategy Recommendations

### Strategy 1: Risk Reduction During Fear Periods

- Reduce leverage exposure by 30–50% during Fear sentiment days
- Focus on smaller position sizes and short-term trades
- Prioritize experienced or high-activity traders for active trading during volatile markets

---

### Strategy 2: Controlled Aggression During Greed Periods

- Allow moderate leverage increases only for traders with consistent historical profitability
- Implement trade frequency limits to avoid overtrading
- Monitor position sizing closely to prevent excessive risk buildup

---

## Conclusion

Market sentiment plays a critical role in shaping both trader behavior and performance. Greed encourages aggressive risk-taking, while Fear introduces high volatility. Incorporating sentiment-aware risk management rules can significantly improve trading outcomes.

Future work can include advanced predictive modeling and clustering traders into behavioral archetypes.