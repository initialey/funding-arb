# Funding carry backtest

Generated 2026-12-28 07:55 UTC. Data: 10 symbols, 8,241 funding events, 2026-03-12 → 2026-12-28.

Capital 10,000 USDT, 10 slots × 1,000 USDT, leg notional 500 USDT, leverage 1x. Cost per fill 0.075% (taker 0.055% + spread 0.020%), round trip 0.30% of leg notional. Signal: mean of last 3 settled rates.

## Threshold comparison (full sample, in-sample)

| threshold / interval | APR | max DD | exposure days | slot util. | trades | funding PnL | costs | net PnL |
|---|---|---|---|---|---|---|---|---|
| 0.005% | **-9.15%** | -7.30% | 96.2% | 9.6% | 539 | 78.65 | 808.50 | -729.85 |
| 0.010% | **-2.34%** | -1.86% | 54.5% | 2.3% | 145 | 31.28 | 217.50 | -186.22 |
| 0.020% | **-0.09%** | -0.08% | 5.1% | 0.1% | 8 | 4.82 | 12.00 | -7.18 |

![equity](backtest_equity.png)

## Per-symbol breakdown (threshold 0.020%)

| symbol | events | trades | held ratio | mean rate | funding PnL | costs | net PnL | APR on slot |
|---|---|---|---|---|---|---|---|---|
| BTCUSDT | 874 | 0 | 0.0% | 0.0025% | 0.00 | 0.00 | 0.00 | 0.00% |
| DOGEUSDT | 874 | 0 | 0.0% | 0.0027% | 0.00 | 0.00 | 0.00 | 0.00% |
| ETHUSDT | 874 | 0 | 0.0% | 0.0019% | 0.00 | 0.00 | 0.00 | 0.00% |
| NEARUSDT | 834 | 0 | 0.0% | 0.0033% | 0.00 | 0.00 | 0.00 | 0.00% |
| SOLUSDT | 874 | 0 | 0.0% | 0.0006% | 0.00 | 0.00 | 0.00 | 0.00% |
| SUIUSDT | 874 | 0 | 0.0% | 0.0021% | 0.00 | 0.00 | 0.00 | 0.00% |
| XRPUSDT | 874 | 0 | 0.0% | 0.0026% | 0.00 | 0.00 | 0.00 | 0.00% |
| UNIUSDT | 708 | 0 | 0.0% | 0.0028% | 0.00 | 0.00 | 0.00 | 0.00% |
| ZECUSDT | 874 | 1 | 0.8% | 0.0004% | 1.31 | 1.50 | -0.19 | -0.02% |
| MUUSDT | 581 | 7 | 4.6% | 0.0052% | 3.52 | 10.50 | -6.98 | -1.32% |

## Walk-forward (out-of-sample)

Train 60d → test 30d, step 30d. Stitched OOS: **APR -0.11%**, max DD -0.08%, exposure days 6.5%, trades 8, net PnL -7.18 USDT over 231 days.

| train start | train end | test end | chosen threshold | train APR | test APR | test max DD | test trades |
|---|---|---|---|---|---|---|---|
| 2026-03-12 | 2026-05-11 | 2026-06-10 | 0.020% | 0.00% | 0.00% | 0.00% | 0 |
| 2026-04-11 | 2026-06-10 | 2026-07-10 | 0.020% | 0.00% | -0.51% | -0.05% | 5 |
| 2026-05-11 | 2026-07-10 | 2026-08-09 | 0.020% | -0.26% | -0.16% | -0.01% | 1 |
| 2026-06-10 | 2026-08-09 | 2026-09-08 | 0.020% | -0.34% | 0.00% | 0.00% | 0 |
| 2026-07-10 | 2026-09-08 | 2026-10-08 | 0.020% | -0.08% | 0.00% | 0.00% | 0 |
| 2026-08-09 | 2026-10-08 | 2026-11-07 | 0.020% | 0.00% | -0.18% | -0.01% | 1 |
| 2026-09-08 | 2026-11-07 | 2026-12-07 | 0.020% | -0.09% | -0.02% | -0.01% | 1 |
| 2026-10-08 | 2026-12-07 | 2026-12-28 | 0.020% | -0.10% | 0.00% | 0.00% | 0 |

## Assumptions

- Spot long and perp short are equal notional; basis / mark-to-market between legs is assumed to net to zero.
- Funding PnL = leg notional × funding rate for every settlement while in position (short receives positive rates).
- Notional is fixed per slot (no compounding); APR = net PnL / capital × 365 / days.
- Signal uses only settled rates (no look-ahead). A position open at the end of the sample is closed and charged exit costs.
