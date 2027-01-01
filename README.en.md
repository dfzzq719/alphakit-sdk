# AlphaKitCN · Chinese A-share and ETF data for Python

[简体中文](README.md) · [日本語](README.ja.md) · **English**

Use AlphaKitCN with pandas to compare company accounts, investigate trading volume or follow a Shanghai or Shenzhen stock as each trading minute ends. Tabular queries return pandas DataFrames.

## Install and connect

Python 3.8 or later is required.

```bash
python -m pip install --upgrade alphakitcn
```

To verify the installation without requesting market data, run the following in Python.

```python
from alphakitcn import AlphaKit
```

Register by email on [AlphaKit](https://alphakit.cn/#register), save your Token and open **数据服务 → Python SDK** for examples available to your account. The [free sample](https://alphakit.cn/help/sdk/free-data.html) covers two fixed A-shares and two exchange-traded funds. Keep your Token out of source files and shared logs.

**Upgrading from alphakit-sdk**. To use both import paths, run `python -m pip install --upgrade alphakit-sdk alphakitcn` in the same environment. Starting with 0.2.50, the compatibility package loads AlphaKitCN. Existing scripts using `from alphakit import AlphaKit` keep working. Your Token and permissions stay the same. Projects pinned to an older version can migrate separately.

## How far back do Chinese A-share daily prices go?

Daily prices for **some Chinese A-shares go back to 1995**. Each stock’s history depends on its listing date and available trading records. ETFs, intraday bars and financial statements have their own coverage periods.

**Why do I see only a year of data?** If you supply only a stock code, the SDK starts 365 days before today. Specify both dates to request an earlier period.

**For a 20-year backtest**, select stocks that were listed on each historical date to reduce survivorship bias. Download daily bars and adjustment factors by year, then join them in pandas on stock code and trading date. Use a consistent price adjustment method when comparing annual returns and maximum drawdowns.

## Data and uses

| Data | Research task |
|---|---|
| Historical and intraday bars | Compare activity in the same trading window across days. Shanghai and Shenzhen stocks and ETFs support 1, 5, 15, 30 and 60 minutes. |
| Quotes | Check the quote time and real-time flag before treating a price as live. |
| Daily, weekly and monthly bars | Study price, volume and turnover. Use adjustment factors for a consistent price basis. |
| Valuations and technical indicators | Align P/E, P/B and market capitalisation with price by security and date. |
| Income statements, balance sheets and cash flow | Compare growth, margins, debt and cash generation across companies. |
| Industries, constituents and indices | Compare a portfolio with its sector and market benchmarks. |
| ETFs and options | Compare ETF prices with net asset values, track fund units and review option prices. |
| Market activity | Investigate fund flows, margin trading, price limits and trading suspensions. |

Coverage, fields, history and limits depend on your account and the data returned. For personal study and research only.

## Working with minute bars

**A historical comparison.** Is this morning's ETF volume unusual? Sum the six five-minute bars ending at 09:35 through 10:00 Beijing time. Compare the total with the median of the previous 20 complete sessions. Flag any missing bars rather than treating them as zero. Historical queries return up to 2,400 bars per page.

**During trading.** For a Shanghai or Shenzhen A-share, request the most recently completed one-minute bar. At 09:35:00 the target is the bar ending at 09:35. If it is not ready, the client waits up to 15 seconds by default. Data may be delayed. Check the end time, handle timeouts and deduplicate by symbol and minute. Prices are unadjusted in CNY, volume is in shares, and highs and lows are indicative.

**Level-2 research.** Why can the best ask still show 200,000 shares after a purchase of 120,000? The [simulated order book](https://alphakit.cn/help/research/tick-data.html) separates executions, cancellations and new orders. Ordinary accounts do not include tick downloads, live ten-level depth or order-book replay. For historical tick enquiries, specify the security, dates, purpose and order IDs needed in your [access request](https://alphakit.cn/help/sdk/access.html).

## Research examples

- [Supplier earnings and cash flow](https://alphakit.jp/en/auto/suppliers/). Compare revenue, profit and operating cash flow for the same reporting period. Report samples and industry statistics may differ from data available through the SDK.
- [Moving averages versus buy and hold](https://alphakit.cn/quant/backtesting/#demo). Compare trades, execution prices and fees on the same timeline.
- [AI-assisted weekly review](https://alphakit.cn/help/ai-stock/contents.html). Include the previous Friday's close to check Monday's return.

## Downloads and troubleshooting

Keep a separate directory per data set and interval. Preserve progress files and use the same account and settings to resume CSV downloads. Refresh completed periods separately for revisions. For backtests, select securities listed on the historical date to avoid survivorship bias.

Check dates, permissions and quotas before retrying an empty or failed query. Python SDK and MCP permissions are separate. Accounts with row quotas share the allowance across both. Use AlphaView to check charts in the browser.

[Python examples](EXAMPLES.md) · [Setup guide in Chinese](https://alphakit.cn/help/sdk/quick-start.html) · [Support](SUPPORT.md)
