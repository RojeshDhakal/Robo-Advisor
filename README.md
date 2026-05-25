
# AI-Driven Robo-Advisor  
### Backtesting & Optimizing Trading Strategies for US Financial Sector Stocks

An AI-powered robo-advisor developed using machine learning and portfolio optimization techniques to evaluate and automate trading strategies for US financial sector stocks. This project compares traditional technical-indicator strategies with AI-driven models such as Random Forest and LSTM to improve portfolio performance and risk-adjusted returns.

---

## Project Overview

This project focuses on developing a robo-advisor capable of:

- Predicting stock movement using machine learning
- Generating automated trading signals
- Optimizing portfolio allocation
- Backtesting trading strategies
- Comparing AI-driven strategies against traditional technical-analysis methods

The study uses historical stock market data from major US financial institutions over a 10-year period (2015–2025).

---

## Models & Strategies Used

### Traditional Technical Indicator Strategy
- RSI (Relative Strength Index)
- SMA (Simple Moving Average)
- MACD (Moving Average Convergence Divergence)
- Bollinger Bands

### Machine Learning Models
- Random Forest Classifier
- LSTM (Long Short-Term Memory Neural Network)

### Portfolio Optimization
- Mean-Variance Optimization (MVO)
- Efficient Frontier Optimization
- Sharpe Ratio Maximization using PyPortfolioOpt

---

## Dataset

Data was collected using Yahoo Finance (`yfinance`) for the following US financial sector stocks:

- JPM
- BAC
- GS
- C
- WFC
- MS
- BLK
- AXP
- TROW
- SCHW

### Features
- 25+ Technical Indicators
- Historical price trends
- Momentum indicators
- Volatility indicators

### Target Variable
Binary classification:
- `1` → Next-day stock return positive (Buy)
- `0` → Next-day stock return negative (Sell)


### Languages
- Python

### Libraries & Frameworks
- pandas
- numpy
- matplotlib
- scikit-learn
- TensorFlow / Keras
- yfinance
- pandas-ta
- PyPortfolioOpt

---

## Methodology

1. Collect historical stock data
2. Generate technical indicators
3. Preprocess & scale features
4. Train ML models
5. Generate buy/sell signals
6. Optimize portfolio weights
7. Backtest strategies
8. Evaluate performance metrics

---

## Performance Results

| Strategy | Total Return | Annualized Return | Sharpe Ratio | Max Drawdown |
|---|---|---|---|---|
| Traditional | 26.30% | 2.37% | 0.09 | -59% |
| Random Forest | 95.14% | 7.21% | 0.46 | -37.33% |
| LSTM | 71.37% | 5.50% | 0.29 | -43.06% |

### Key Findings
- Random Forest achieved the best overall performance
- AI-driven strategies outperformed traditional methods
- Optimized portfolios generated significantly higher cumulative returns
- LSTM showed strong recall but higher sensitivity to market noise

---

## Portfolio Optimization Results

| Portfolio | Annualized Return | Volatility | Cumulative Return |
|---|---|---|---|
| Optimized Portfolio | 18.83% | 25.69% | 371.30% |
| Equal Weight Portfolio | 15.45% | 26.28% | 231.18% |


## 📌 Future Improvements

- Add Transformer-based models
- Include macroeconomic indicators
- Real-time trading integration
- Sentiment analysis using news/social media
- Transaction cost & slippage modeling
- Streamlit dashboard deployment

---

## Research Motivation

Traditional portfolio optimization methods often struggle with volatile and non-linear financial markets. This project explores whether AI-driven approaches can improve predictive accuracy, automate trading decisions, and optimize portfolio performance more effectively than rule-based systems.

---

## Author

Rojesh Dhakal  
Master’s Research Project 
Lincoln University, New Zealand

---

## 📄 Research Paper

This project was developed as part of a research study titled:

**“Developing an AI-Driven Robo-Advisor: Backtesting and Optimizing Trading Strategies for Financial Sector Stocks in the US Market”**

---

## Acknowledgements

- Yahoo Finance
- Scikit-learn
- TensorFlow
- PyPortfolioOpt
- Lincoln University

---

## License

This project is for educational and research purposes only. It does not provide financial advice or guarantee investment performance.
````

