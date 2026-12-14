# Data sources

Public example datasets of real daily prices. The notebook reads these files from this folder if present, otherwise downloads them from the URLs below.

| File | Content | Period | Source |
|---|---|---|---|
| goog_2004_2018.csv | GOOG daily OHLCV + Adj Close (Yahoo Finance export) | 2004-08-19 to 2018-01-19 | github.com/matplotlib/mplfinance, examples/data |
| intc_1995_2004.csv | INTC daily OHLCV + Adj Close (Yahoo Finance export) | 1995-01-03 to 2004-04-08 | github.com/matplotlib/mplfinance, examples/data |
| sbux_2013_2018.csv | SBUX daily OHLCV | 2013-02-08 to 2018-02-07 | github.com/lazyprogrammer/machine_learning_examples, tf2.0/sbux.csv |
| stockdata_2007_2016.csv | Adjusted closes for MSFT, IBM, SBUX, AAPL, GSPC (S&P 500) | 2007-01-03 to 2016-03-01 | github.com/plotly/datasets, stockdata.csv |

Before you republish these files in your own repository, check the license of each source repository. If unsure, do not commit the CSVs: keep this README and let the notebook download them.
