# Goldman Sachs (GS) | A–Z Equity Research: G

**By Olalekan Akinola** · Research cutoff: **20 November 2026**

This project looks at why Goldman Sachs can report stronger operating results while its shares lag the broad market and trade at a discount to Morgan Stanley. The Python notebook covers historical and year-to-date performance, downside risk, technicals, operating results, capital and relative valuation.

## What stood out

- **Market performance reversed.** Goldman compounded at 27.67% annually versus 14.82% for SPY over 2020–2025. Through 20 November 2026, Goldman was down 8.73%, while SPY was up 1.95%.
- **Downside and benchmark risk increased.** Annualized tracking error rose from 22.06% to 26.22%, while the information ratio fell from 0.63 to −0.29. In the 2026 YTD sample, one-day historical 95% VaR was a 3.73% loss, and losses in that tail averaged 5.00%.
- **Operating results improved, but the capital buffer narrowed.** In the first nine months of 2026, net revenues rose 25.5% and earnings available to common shareholders rose 42.0% year over year. Goldman’s annualized return on tangible equity rose from 15.6% to 22.4%; its standardized CET1 buffer fell from 3.4 percentage points at December 2025 to 1.0 point at September 2026.
- **Goldman traded below Morgan Stanley on all three multiples.** Applying the peer’s multiples to Goldman’s own per-share fundamentals gives a range of $900.06 to $1,048.27, versus the notebook’s $790.69 cutoff price. That range illustrates what matching the peer’s multiples would imply; it does not establish fair value.

| Multiple | Goldman Sachs | Morgan Stanley | Implied GS price | Implied upside |
|---|---:|---:|---:|---:|
| P/E | 11.37× | 13.14× | $913.75 | +15.56% |
| P/B | 2.12× | 2.42× | $900.06 | +13.83% |
| P/TBV | 2.32× | 3.07× | $1,048.27 | +32.58% |

## Files

| File | Purpose |
|---|---|
| [GoldmanSachs.ipynb](GoldmanSachs.ipynb) | Original notebook, calculations and saved charts |
| [index.html](index.html) | Standalone dashboard with original notebook charts, performance period switching, peer valuation scenarios and implied ROTE sensitivity |

Open `index.html` in a browser to explore the dashboard offline. To share it publicly, put the files at the root of your GitHub repository and enable GitHub Pages for that branch and folder.

## Methodology and sources

- **Market data:** Yahoo Finance via `yfinance` (GS and SPY for performance; GS OHLCV for technicals). SPY is the market benchmark; Morgan Stanley is the valuation peer.
- **Risk-free rate:** [FRED 3-month U.S. Treasury constant maturity series](https://fred.stlouisfed.org/series/DGS3MO). The notebook uses 2.86% for the historical window and 3.86% for the YTD window.
- **Risk:** Daily returns are annualized using 252 trading days where indicated. Tracking error is annualized volatility of daily GS minus SPY returns; the information ratio divides annualized active return by tracking error. VaR and CVaR are historical estimates from 2026 YTD GS returns.
- **Goldman financials:** [FY2020 results](https://www.sec.gov/Archives/edgar/data/886982/000119312521010808/d40648dex991.htm), [FY2021 results](https://www.sec.gov/Archives/edgar/data/886982/000119312522010560/d284129dex991.htm), [FY2022 results](https://www.sec.gov/Archives/edgar/data/886982/000119312523008906/d387409dex991.htm), [FY2025 10-K](https://www.sec.gov/Archives/edgar/data/886982/000088698226000091/gs-20251231.htm), [September 2026 10-Q](https://www.sec.gov/Archives/edgar/data/886982/000088698226000532/gs-20260930.htm) and [9M2026 results](https://www.sec.gov/Archives/edgar/data/886982/000088698226000529/a3q26gsearningsresults.htm).
- **Morgan Stanley:** [FY2025 results](https://www.sec.gov/Archives/edgar/data/895421/000089542126000007/a4q25msearningsrelease.htm), [September 2026 10-Q](https://www.sec.gov/Archives/edgar/data/895421/000089542126000293/ms-20260930.htm) and [historical share price](https://stockanalysis.com/stocks/ms/history/).
- **Valuation:** TTM diluted EPS is estimated as FY2025 EPS plus 9M2026 EPS minus 9M2025 EPS. Book values are from September 2026. Goldman’s market cap uses the disclosed 16 October 2026 common share count as a proxy for the cutoff date. The dashboard uses the notebook’s saved values and does not refresh live.

To rerun: install `jupyter pandas numpy yfinance matplotlib seaborn mplfinance`, then open `GoldmanSachs.ipynb` in Jupyter and run the cells in order. The market-data cells require an internet connection. Saved outputs preserve the original snapshot; vendor price adjustments may change when data are downloaded again.

This project is an educational research exercise.
