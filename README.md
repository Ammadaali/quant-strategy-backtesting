# Quantitative Strategy Backtesting



Author: Ammad Ali



This is a small Python/Jupyter Notebook project for testing simple quantitative trading strategies on structured price data.



## What it does

* Creates sample price data
* Loads and validates structured CSV data
* Implements two strategies:

  * Simple moving average crossover
  * Momentum strategy
* Runs a basic backtest
* Calculates performance metrics:

  * Total return
  * Annual return
  * Annual volatility
  * Sharpe ratio
  * Maximum drawdown
  * Number of trades
  * Win rate
* Creates an equity curve chart
* Saves report files in the `reports` folder



## How to run

1. Open `quant\_strategy\_backtesting.ipynb` in Jupyter Notebook.
2. Run all cells from top to bottom.
3. The notebook will generate the following files:

```text
data/sample\_prices.csv
reports/metrics.csv
reports/equity\_curve.png
reports/report.md
```

## Requirements

```bash
pip install pandas numpy matplotlib
```

## Notes

The sample dataset is synthetic and used for demonstration. The code can be extended to use real historical market data.

