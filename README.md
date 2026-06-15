# Mean Reversion Trading Bot

> **Author:** [alwaysprince05](https://github.com/alwaysprince05)  
> **License:** MIT  
> **Language:** Python

---

## Overview

A Python-based backtesting system for a **mean reversion trading strategy**. It fetches historical price data (stocks or crypto), applies mean reversion logic using z-score, simulates trades with transaction costs, and visualizes results with key performance metrics.

---

## Features

- 📈 Fetches historical market data using `yfinance`
- 📊 Implements mean reversion strategy with rolling mean & z-score
- 💰 Simulates realistic trading with position tracking and transaction costs
- 📉 Plots price, moving average, buy/sell/exit signals, and equity curve
- 📐 Calculates **Total Return**, **Sharpe Ratio**, and **Max Drawdown**

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.x | Core language |
| yfinance | Historical data fetching |
| pandas | Data manipulation |
| matplotlib | Visualization |
| numpy | Numerical computing |

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/alwaysprince05/mean-reversion-bot.git
cd mean-reversion-bot
```

### 2. Install dependencies

```bash
pip install yfinance pandas matplotlib numpy
```

### 3. Run the bot

```bash
python main.py
```

---

## How It Works

1. **Data Fetching** — Downloads historical OHLCV data for a given ticker (e.g., `AAPL`, `BTC-USD`)
2. **Signal Generation** — Computes rolling mean and z-score; generates buy/sell signals when price deviates from the mean
3. **Backtesting** — Simulates trades with transaction cost handling and position tracking
4. **Performance Metrics** — Outputs Total Return, Sharpe Ratio, and Max Drawdown
5. **Visualization** — Plots price action with signals and equity curve

---

## Strategy Logic

```
Buy  signal → when z-score < -entry_threshold  (price below mean)
Sell signal → when z-score >  exit_threshold   (price reverts to mean)
```

The z-score is defined as:

$$z = \frac{P - \mu}{\sigma}$$

Where $P$ is the current price, $\mu$ is the rolling mean, and $\sigma$ is the rolling standard deviation.

---

## Configuration

You can customize the strategy by modifying the parameters in `main.py`:

| Parameter | Description | Default |
|-----------|-------------|---------|
| `ticker` | Asset to trade | `AAPL` |
| `window` | Rolling window size | `20` |
| `entry_threshold` | Z-score to trigger buy | `1.5` |
| `exit_threshold` | Z-score to trigger sell | `0.0` |
| `transaction_cost` | Cost per trade (%) | `0.001` |

---

## Output Example

```
Total Return   :  18.42%
Sharpe Ratio   :  1.37
Max Drawdown   : -9.21%
```

---

## License

This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.

---

## Connect

- GitHub: [@alwaysprince05](https://github.com/alwaysprince05)
