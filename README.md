# Do Options Price Earnings Moves Correctly?

DS 3000 final project by Aru Mehta, Josh Lin, Calvin Liang and Chenjia Xiu.

When a company reports earnings, the price of an at-the-money (ATM) straddle tells you how big a move the options market expects. This is called the implied move. We looked at the 25 largest US tech stocks and asked whether we could tell ahead of time if that straddle was **overpriced** (the stock moved less than implied) or **underpriced** (it moved more).

We built two models to make that call:

1. **A linear regression written out by hand.** It solves the normal equations with NumPy, and we checked the result against scikit-learn.
2. **An ARIMA model** from `statsmodels`. It forecasts each stock's next actual/implied ratio from that stock's own history.

## Results

We tested both models walk-forward on 293 earnings reports from 2024 to 2026. Before each report, the models were refit using only the reports that came before it.

| | Correct calls | AUC | Avg P&L per $1M straddle |
|---|---|---|---|
| Linear regression (by hand) | **62.5%** (183/293) | 0.63 | **+$14,516** |
| ARIMA | 45.4% (133/293) | 0.51 | +$1,142 |
| Always guess "overpriced" | 53.2% | 0.50 | −$5,475 |
| Always guess "underpriced" | 46.8% | 0.50 | +$5,475 |

![Cumulative P&L](output/cumulative_pnl.png)

- **The regression beats the baseline.** Its result is significantly better than always guessing the majority (binomial test, p ≈ 0.001). It beats ARIMA on 18 of the 25 stocks.
- **ARIMA does no better than a coin flip.** For 10 of the 25 stocks, the best ARIMA order was (0,0,0), which means each stock's ratio from quarter to quarter looks mostly like noise.
- **The December trades went the regression's way.** In an out-of-sample test on December 2026 earnings (AVGO, ADBE, ORCL at $1M each), the regression got all 3 calls right (+$148,897). ARIMA got 1 of 3 (−$99,757).

**Big caveat: the implied moves are estimates.** Historical option chains aren't free: Alpha Vantage's `HISTORICAL_OPTIONS` endpoint is premium-only. So we estimated each past implied move from the stock's past earnings moves and its volatility going into the report. The notebook explains how in section 6.2. The P&L numbers also ignore bid/ask spreads and commissions. See section 8 of the notebook for the full conclusions and limitations.

## Folder layout

```
Options_Project_DS3000.ipynb   the whole project (run top to bottom)
data/                          everything we downloaded, saved on Dec 17, 2026
  earnings_<TICKER>.json         earnings history from Alpha Vantage (25 stocks)
  prices_<TICKER>.csv            daily closes scraped from Yahoo Finance (25 stocks)
  earnings_calendar.csv          upcoming report dates from Alpha Vantage
  options_snapshot.csv           option chains scraped from Yahoo Finance
  next_week/                     data for the December AVGO / ADBE / ORCL trades
output/                        tables and charts the notebook writes
requirements.txt
```

## How to run it

```bash
pip install -r requirements.txt
```

```bash
jupyter notebook Options_Project_DS3000.ipynb
```

Then click Run All. By default (`REFRESH = False`), the notebook rebuilds everything from the saved files in `data/`. It doesn't need internet access or API keys, and it should reproduce the numbers above exactly. A full run takes about a minute; most of that time is the ARIMA fits.

### Getting fresh data

To pull fresh data, set `REFRESH = True` in the first code cell. The Alpha Vantage parts need free API keys from https://www.alphavantage.co/support/#api-key. Set them as an environment variable before starting Jupyter. Separate multiple keys with commas, since each free key only allows 25 calls a day.

macOS / Linux:

```bash
export ALPHAVANTAGE_API_KEYS="FIRSTKEY,SECONDKEY"
```

Windows (PowerShell):

```powershell
$env:ALPHAVANTAGE_API_KEYS="FIRSTKEY,SECONDKEY"
```

Fresh data will change the results a little, because new reports come in and Yahoo revises its prices. Yahoo Finance is scraped, not an official API, so that part could break if Yahoo changes its site.

## Data sources

- [Alpha Vantage](https://www.alphavantage.co/documentation/): `EARNINGS` (past reports, EPS surprises, before/after market) and `EARNINGS_CALENDAR` (next report dates).
- Yahoo Finance: option chains and daily price history, scraped from the JSON that finance.yahoo.com loads.

## Tested with

- Python 3.13
- pandas 3.0 and pandas 2.2
- numpy 2.x
- scikit-learn 1.5+
- statsmodels 0.14+
- matplotlib 3.9+
