
# Machine Learning-Based Bollinger Bands Strategy

A graduate research project at Georgia Tech (OMSA) investigating whether machine learning can improve the out-of-sample performance of a rule-based Bollinger Bands trading strategy.

## Methodology

- Historical SPY market data (1999–2025)
- Feature engineering using eight technical indicators
- Logistic Regression and Random Forest
- Chronological train, validation, and test splits
- Transaction-cost-adjusted backtesting

## Key Findings

| Metric | Buy-and-Hold | Basic BB | BB + Random Forest |
|---|---:|---:|---:|
| Cumulative Return | 122.51% | 39.19% | 64.29% |
| Sharpe Ratio | 0.762 | 0.439 | 0.635 |
| Maximum Drawdown | -33.69% | -28.66% | -28.29% |

The ML-based filter improved cumulative return by 25.10 percentage points and the Sharpe ratio by 0.196 relative to Basic BB, although it did not outperform Buy-and-Hold.

## Interactive Dashboard

Developed an interactive research dashboard featuring:
- Strategy Performance Overview
- Signal Explorer
- Model Evaluation
- Risk and Transaction Cost Analysis

## Technologies

Python, Pandas, NumPy, Scikit-learn, Streamlit, Plotly

## Author

Yunjae Hwang  
M.S. in Analytics, Georgia Institute of Technology
