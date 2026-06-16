# Simple Moving Average (SMA) Calculator

**Course:** HCDE 310: Interactive Systems Design and Technology  
**Institution:** University of Washington  
**Term:** Autumn 2020

---

## What It Does

A command-line tool that pulls live stock data from Yahoo Finance, computes a Simple Moving Average over a configurable rolling window, and visualizes it as an interactive candlestick chart with the SMA overlay — or exports it as a CSV for downstream use by trading algorithms.

```
python sma.py --symbol AAPL --period 1y --window 20 --consumer human
```

The SMA is one of the most widely used technical indicators in quantitative finance: by smoothing out short-term price noise, it helps traders identify whether a stock is trending up or down and spot potential reversal points. This tool makes it trivially easy to generate one for any publicly traded ticker.

---

## Usage

| Flag | Short | Values | Default | Description |
|---|---|---|---|---|
| `--symbol` | `-s` | any ticker | *(required)* | Stock ticker to analyze (e.g. `AAPL`, `TSLA`, `SPY`) |
| `--period` | `-p` | `1d` `5d` `1mo` `3mo` `6mo` `1y` `2y` `5y` `10y` `ytd` `max` | `1y` | Historical data range |
| `--window` | `-w` | integer | `20` | Number of periods in the rolling average |
| `--consumer` | `-c` | `human` `machine` | `human` | Output format |

**Human mode** (`--consumer human`) opens an interactive Plotly chart in the browser: a candlestick trace showing open/high/low/close for each period, with the SMA rendered as a blue line overlay. The chart is zoomable and pannable.

**Machine mode** (`--consumer machine`) writes a CSV file (`<symbol>–<N> period SMA.csv`) containing the raw OHLCV data plus the computed SMA column — ready to be consumed by a trading algorithm or further analysis pipeline.

### Examples

```bash
# 20-day SMA for Apple over the past year — opens in browser
python sma.py -s AAPL -p 1y -w 20

# 50-day SMA for the S&P 500 since inception — outputs CSV
python sma.py -s SPY -p max -w 50 -c machine

# 5-day SMA for Tesla over the past month
python sma.py -s TSLA -p 1mo -w 5
```

---

## Setup

```bash
# Create and activate a virtual environment (recommended)
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

---

## How It Works

`sma.py` is ~40 lines. The core logic:

1. **`yf.download(symbol, period=period)`** — fetches OHLCV data as a pandas DataFrame
2. **`data['Close'].rolling(window=window).mean()`** — computes the SMA in a single pandas call
3. **Chart mode** — wraps the data in Plotly `Candlestick` and `Scatter` traces, assembles a `Figure`, and calls `fig.show()` to open it in the browser
4. **CSV mode** — calls `data.to_csv(...)` to write the full DataFrame (including the SMA column) to disk

---

## Project Pre-Work

The `P3/` subdirectory contains the final implementation. The surrounding files document the exploration that led there:

| File | Contents |
|---|---|
| `P0.docx` | API survey: iOS Core Location API |
| `P1.docx` | Early project concept: a machine-learning music recommender for cooking (Kitchen Music), using AWS/Azure ML |
| `P2.docx` | Final project proposal: pivoted to the SMA calculator; rationale for CLI design and the human/machine consumer pattern |
| `Resource Writeup.docx` | Research into Yahoo Finance data access — compared RapidAPI + `yahoo_fin` vs. `yfinance`; ultimately chose `yfinance` for its cleaner interface |

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3 | Runtime |
| `yfinance` | Live and historical stock data from Yahoo Finance |
| `pandas` | DataFrame manipulation and rolling SMA computation |
| `plotly` | Interactive candlestick + SMA chart |
| `argparse` | CLI argument parsing and validation |
