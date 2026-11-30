# China Multi-Asset Rebalancing Research

## Overview

Drawing on overseas pension funds' rebalancing practices, this study compares returns, volatility, drawdowns, and turnover across rebalancing approaches for Chinese equities, bonds, commodities, and gold. It includes full-sample backtests, parameter sensitivity, alternative start dates, equity-index substitution, and rolling holding-period tests.

## Backtest Results

In this sample, rebalancing contributes primarily to risk control rather than a substantial increase in returns. The six rebalancing approaches deliver annualized returns of approximately 7.93%–8.18%, versus 7.44% for buy and hold, with annualized volatility of approximately 10.32%–10.58%, versus 11.79%.

The trend-based comparator does not outperform: its maximum drawdown is approximately 46.70%, with annualized one-way turnover of approximately 262.49%.

## Comparison of Approaches

All approaches use the same equity, bond, commodity, and gold universe and backtest period. Periodic approaches A–D represent different rebalancing frequencies.

| Approach | Annualized return | Annualized volatility | Sharpe ratio | Maximum drawdown | Annualized one-way turnover |
|---|---|---|---|---|---|
| Buy and hold | 7.44% | 11.79% | 0.608 | -24.00% | 0.00% |
| Periodic rebalancing A | 7.94% | 10.34% | 0.725 | -19.20% | 16.82% |
| Periodic rebalancing B | 7.98% | 10.40% | 0.725 | -19.05% | 10.03% |
| Periodic rebalancing C | 8.05% | 10.44% | 0.729 | -19.37% | 7.49% |
| Periodic rebalancing D | 8.02% | 10.52% | 0.722 | -19.30% | 5.43% |
| Deviation-triggered rebalancing | 8.18% | 10.32% | 0.748 | -19.94% | 6.88% |
| Hybrid rebalancing | 7.93% | 10.58% | 0.711 | -21.24% | 4.44% |
| Trend-based comparator | 7.00% | 20.02% | 0.403 | -46.70% | 262.49% |

![Risk and return comparison](assets/risk-return.png)
![Cumulative portfolio value](assets/results.png)

## Robustness Tests

| Test | Description |
|---|---|
| Parameter sensitivity | Compare return and risk metrics across six hybrid configurations |
| Sample start date | Start in 2009, 2013, and 2017 respectively |
| Equity-index substitution | Replace the equity proxy with the CSI 800 |
| Rolling holding periods | Examine return distributions for the equity–bond subportfolio |

![Robustness results](assets/robustness.png)

Across the six parameter configurations, Sharpe ratios range from 0.709 to 0.739 and annualized returns from 7.90% to 8.10%. Parameter tests use the full sample.

### Return Distributions Across Entry Dates

For a 50/50 equity–bond portfolio rebalanced annually, entry dates are shifted monthly to compare annualized returns over 1-, 3-, and 5-year holding periods. Each point represents the result for one entry date.

![Annualized return distributions across entry dates](assets/rolling-return-distribution.png)

One-year returns are widely dispersed, including numerous losses. The distribution narrows over 3- and 5-year holding periods, with all sampled 5-year returns positive. This test examines sensitivity to entry timing and holding period.

The chart comes from the original equity–bond subportfolio analysis. Entry dates are the last common trading day of each month; one-way transaction costs are 10 basis points.

[Performance tables and robustness details](docs/results.md)

## Data and Conventions

The main backtest runs from 2009-01-19 to 2026-06-22. Metrics and cost assumptions follow the original research; maximum drawdown is reported as a negative value. Rolling holding-period tests use the 50/50 equity–bond subportfolio; the main backtests use the four-asset equity, bond, commodity, and gold portfolio.

## Public Materials

This repository presents research topics, historical results charts, and summary statistics. Source code, signal formulas, strategy parameters, rebalancing rules, and raw data files are not published here.
