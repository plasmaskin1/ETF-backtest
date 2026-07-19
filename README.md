# ETF Backtest

A single-page, dependency-free web app that backtests a lump-sum ETF investment
— with optional monthly contributions — against historical annual total returns.

**Inputs:** ETF, starting lump sum, start year, number of years, optional monthly contribution.
**Outputs:** final value, total invested, total gain, annualized return, an interactive
growth chart (hover for month-by-month values), and a year-by-year table.

## ETFs included

| Ticker | Index | Data from |
|--------|-------|-----------|
| SPY / VOO | S&P 500 | 1980 |
| QQQ | Nasdaq-100 | 1999 |
| EFA | MSCI EAFE (international developed) | 2002 |
| AGG / BND | US Aggregate Bonds | 2004 |
| GLD | Gold | 2005 |

Returns are approximate annual **total** returns (dividends reinvested), through 2024.
Monthly contributions are compounded at each year's equivalent monthly rate.

## Deploy on GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to *Deploy from a branch*.
3. Pick the branch (e.g. `main`) and the `/ (root)` folder, then **Save**.
4. After a minute the site is live at `https://<username>.github.io/<repo-name>/`.

Everything is in `index.html` — no build step, no external dependencies.

## Disclaimer

Educational tool only. Figures ignore fees, taxes and inflation; past performance
does not predict future results. Not investment advice.
