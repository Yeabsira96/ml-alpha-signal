````markdown id="5q9k6k"
# ML Alpha Signal Generator

> A machine learning pipeline for predicting stock price direction using engineered financial features and walk-forward backtesting.

## Overview

This project implements a time-series aware ML pipeline to predict whether a stock's price will go **UP** or **DOWN** the next day.

It uses:

- **25+ engineered features**: returns, momentum, moving averages, volatility, volume indicators, RSI, MACD, and **Bollinger Bands**
- **Walk-forward validation**: time-series cross-validation to avoid look-ahead bias
- **Multiple models**: Logistic Regression, Random Forest, and Gradient Boosting
- **Model persistence**: save/load trained models for production use

---

## Quick Start

### 1. Clone & Install

```bash
git clone https://github.com/Yeabsira96/ml-alpha-signal-generator.git
cd ml-alpha-signal-generator
pip install -r requirements.txt
````

```
```
