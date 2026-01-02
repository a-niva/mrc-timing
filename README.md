# MRC-Timing

**Tactical allocation system for S&P 500 using Multi-Timeframe Mean Reversion Channels and Pattern Matching.**

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-3.0-green.svg)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Overview

MRC-Timing is a systematic market timing tool designed for tactical allocation on S&P 500 ETFs. It combines **Mean Reversion Channel (MRC) analysis** across 8 timeframes with **pattern matching** to identify favorable entry and exit points.

The system is built for investors managing portfolios through tax-advantaged accounts (like French PEA) who want to make **1-3 strategic trades per month** rather than frequent trading.

<img width="1243" height="754" alt="image" src="https://github.com/user-attachments/assets/a0ec6b9b-a7b8-42fa-924e-bbc8afd7c4c2" />

<img width="1098" height="796" alt="image" src="https://github.com/user-attachments/assets/07e6aaf9-85bc-460a-87f5-a6325b4a2a4a" />


### Key Features

- **Multi-Timeframe MRC Analysis**: Tracks price position within regression channels across 8 timeframes (20 to 1200 days)
- **Pattern Matching**: Finds historically similar market conditions using Euclidean distance
- **Probability Estimation**: Calculates upside probability at 5, 10, and 20-day horizons
- **Walk-Forward Calibration**: Optimizes parameters with out-of-sample validation
- **Interactive Dashboard**: Real-time signals, charts, heatmaps, and backtesting
- **Preset Strategies**: Conservative, Balanced, and Aggressive configurations

---

## Installation

### Prerequisites

- Python 3.10 or higher
- pip package manager

### Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/mrc-timing.git
cd mrc-timing

# Create virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows

# Install dependencies
pip install -r requirements.txt
```

### Dependencies

```
flask>=3.0.0
flask-cors>=4.0.0
pandas>=2.0.0
numpy>=1.24.0
scipy>=1.10.0
yfinance>=0.2.30
pyarrow>=14.0.0
numba>=0.58.0
```

---

## Usage

### Quick Start

```bash
# Windows
run.bat

# Linux/Mac
python app.py
```

Then open your browser at **http://localhost:5000**

### Dashboard Sections

| Tab | Description |
|-----|-------------|
| **Graphique** | Price chart with MRC ribbon overlay and heatmap |
| **Patterns Similaires** | Top 10 historically similar situations |
| **Backtest** | Strategy performance vs Buy & Hold |
| **Calibration** | Parameter optimization with walk-forward validation |

---

## How It Works

### 1. Mean Reversion Channels (MRC)

For each of 8 timeframes (20, 50, 100, 200, 250, 365, 600, 1200 days), the system:

1. Computes a linear regression channel (±2 standard deviations)
2. Calculates the current price position within the channel (0-100%)
3. Determines the trend direction (bullish/bearish/neutral)

A position below 30% indicates **oversold** conditions; above 70% indicates **overbought**.

### 2. Pattern Matching

The system converts the current MRC profile into a 16-dimensional vector (8 positions + 8 slopes) and finds the most similar historical profiles using Euclidean distance.

For each match, it records:
- Forward returns at 5, 10, 20 days
- Maximum gain and drawdown over 20 days

### 3. Signal Generation

Signals are generated based on:

| Condition | Signal |
|-----------|--------|
| Oversold + Bullish consensus + High probability | **STRONG BUY** |
| Favorable conditions | **BUY** |
| Neutral conditions | **HOLD** |
| Overbought or unfavorable | **WAIT** |

### 4. Calibration

Walk-forward optimization tests parameter combinations:

```
[2015-2019] Train → [2020] Test
[2015-2020] Train → [2021] Test
[2015-2021] Train → [2022] Test
...
```

The scoring function balances multiple objectives:

```
Score = 0.35×Sharpe + 0.30×(1-MaxDD/50) + 0.20×WinRate + 0.15×ExcessReturn
```

---

## Configuration

### Trading Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `mrc_oversold` | 30 | MRC position threshold for oversold |
| `mrc_overbought` | 70 | MRC position threshold for overbought |
| `min_bullish_buy` | 4 | Minimum bullish timeframes to buy |
| `prob_threshold` | 0.65 | Minimum probability to enter |
| `tactical_alloc` | 0.50 | Tactical allocation portion (0-1) |
| `transaction_cost` | 0.001 | Transaction cost (0.1%) |

### Presets

| Preset | Style | Risk Level |
|--------|-------|------------|
| **Conservative** | Fewer trades, stricter entry | Low |
| **Balanced** | Default parameters | Medium |
| **Aggressive** | More trades, looser entry | High |

---

## Project Structure

```
mrc-timing/
├── app.py              # Flask server and API routes
├── config.py           # Configuration and presets
├── data_fetcher.py     # Market data download and caching
├── mrc_analyzer.py     # Mean Reversion Channel calculations
├── pattern_matcher.py  # Pattern matching with Numba optimization
├── signals.py          # Signal generation logic
├── backtester.py       # Backtesting engine
├── calibration.py      # Walk-forward optimization
├── templates/
│   └── dashboard.html  # Web dashboard
├── data/
│   ├── cache/          # Cached market data (parquet)
│   └── calibrations.json
├── requirements.txt
├── run.bat
└── README.md
```

---

## API Reference

### Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/signal` | Current signal and market data |
| GET | `/api/mrc` | MRC profile details |
| GET | `/api/chart/indicators?days=N` | Chart data for N days |
| GET | `/api/matches` | Similar historical patterns |
| GET | `/api/backtest` | Backtest results |
| POST | `/api/calibration/start` | Start calibration |
| GET | `/api/calibration/state` | Calibration progress |
| GET | `/api/calibration/history` | Past calibrations |
| POST | `/api/calibration/apply/{id}` | Apply a calibration |
| POST | `/api/calibration/apply-preset/{name}` | Apply a preset |

---

## Performance Considerations

- **Numba JIT**: Pattern matching uses Numba for ~10x speedup
- **Data Caching**: Market data is cached locally in Parquet format
- **Parallel Calibration**: Grid search runs on all CPU cores
- **Incremental Updates**: Only fetches new data since last update

Typical calibration times (full grid, 5 folds, without DTW):
- ~3-5 minutes on modern hardware

---

## Disclaimer

This software is provided for **educational and research purposes only**. It is not financial advice.

- Past performance does not guarantee future results
- Always do your own research before making investment decisions
- The authors are not responsible for any financial losses

---

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

- Market data provided by [Yahoo Finance](https://finance.yahoo.com/) via `yfinance`
- Charts powered by [Chart.js](https://www.chartjs.org/)
- Numerical optimization with [Numba](https://numba.pydata.org/)
