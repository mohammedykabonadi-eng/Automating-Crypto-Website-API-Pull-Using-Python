# Automating Crypto Website API Pull Using Python

## Overview

A Python automation project that continuously pulls live cryptocurrency data from the CoinMarketCap public API, appends it to a local dataset, and tracks price changes over time — with no manual intervention required. This project demonstrates real-world API integration, data collection automation, and time-series analysis.

## Tools & Technologies

- **Python 3**
- **Requests** — HTTP API calls
- **Pandas** — data storage and manipulation
- **Matplotlib / Seaborn** — trend visualization
- **Jupyter Notebook** — development and presentation
- **CoinMarketCap API** — live cryptocurrency data source

## How It Works

The script runs in a loop, calling the CoinMarketCap API at set intervals and appending the results to a growing DataFrame — simulating a live data pipeline.

```python
import requests
import pandas as pd
import time

def api_runner():
    url = 'https://pro-api.coinmarketcap.com/v1/cryptocurrency/listings/latest'
    headers = {'X-CMC_PRO_API_KEY': 'YOUR_API_KEY'}
    params = {'start': '1', 'limit': '15', 'convert': 'USD'}

    response = requests.get(url, headers=headers, params=params)
    data = response.json()
    df = pd.json_normalize(data['data'])
    df['timestamp'] = pd.to_datetime('now')
    return df

# Automate — run every minute for 333 cycles
all_data = pd.DataFrame()
for i in range(333):
    df = api_runner()
    all_data = pd.concat([all_data, df], ignore_index=True)
    time.sleep(60)
```

## Features

- **Automated looping** — pulls data at set time intervals
- **Timestamped records** — each pull is tagged with the exact time
- **Cumulative storage** — data is appended, not overwritten
- **Trend visualization** — plots price changes for top cryptocurrencies over time
- **Percentage change tracking** — monitors gains/losses across 1h, 24h, 7d, 30d, 60d, 90d windows

## Key Fields Captured

| Field | Description |
|---|---|
| `name` | Cryptocurrency name |
| `symbol` | Ticker symbol (BTC, ETH, etc.) |
| `price` | Current price in USD |
| `market_cap` | Total market capitalization |
| `percent_change_1h` | % price change in last 1 hour |
| `percent_change_24h` | % price change in last 24 hours |
| `percent_change_7d` | % price change in last 7 days |
| `timestamp` | Time of data pull |

## Sample Visualization

After running the automation loop, the notebook produces line charts showing how the price of each cryptocurrency (Bitcoin, Ethereum, etc.) changed over the collection period — making it easy to spot trends and volatility patterns.

## Use Cases

- Portfolio tracking and alerts
- Building a personal crypto price history database
- Practice for real-world data engineering pipelines
- Foundation for predictive modeling on time-series financial data

---

**Author:** Mohammed Abo Nadi  
**GitHub:** [mohammedykabonadi-eng](https://github.com/mohammedykabonadi-eng)  
**LinkedIn:** [mohammed-abonadi](https://www.linkedin.com/in/mohammed-abonadi-096b093b5/)
