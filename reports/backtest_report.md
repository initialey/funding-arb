# Funding carry backtest

Generated 2026-12-07 09:40 UTC. Data: 10 symbols, 7,472 funding events, 2026-03-12 → 2026-12-07.

Capital 10,000 USDT, 10 slots × 1,000 USDT, leg notional 500 USDT, leverage 1x. Cost per fill 0.075% (taker 0.055% + spread 0.020%), round trip 0.30% of leg notional. Signal: mean of last 3 settled rates.

## Threshold comparison (full sample, in-sample)

| threshold / interval | APR | max DD | exposure days | slot util. | trades | funding PnL | costs | net PnL |
|---|---|---|---|---|---|---|---|---|
| 0.005% | **-8.48%** | -6.28% | 95.2% | 10.0% | 478 | 89.20 | 717.00 | -627.80 |
| 0.010% | **-2.42%** | -1.79% | 66.1% | 2.6% | 149 | 44.42 | 223.50 | -179.08 |
| 0.020% | **-0.08%** | -0.15% | 11.1% | 0.2% | 15 | 16.47 | 22.50 | -6.03 |

![equity](backtest_equity.png)

## Per-symbol breakdown (threshold 0.020%)

| symbol | events | trades | held ratio | mean rate | funding PnL | costs | net PnL | APR on slot |
|---|---|---|---|---|---|---|---|---|
| BTCUSDT | 812 | 0 | 0.0% | 0.0024% | 0.00 | 0.00 | 0.00 | 0.00% |
| DOGEUSDT | 812 | 0 | 0.0% | 0.0028% | 0.00 | 0.00 | 0.00 | 0.00% |
| ETHUSDT | 812 | 0 | 0.0% | 0.0020% | 0.00 | 0.00 | 0.00 | 0.00% |
| LTCUSDT | 667 | 0 | 0.0% | 0.0026% | 0.00 | 0.00 | 0.00 | 0.00% |
| NEARUSDT | 772 | 0 | 0.0% | 0.0036% | 0.00 | 0.00 | 0.00 | 0.00% |
| PEPEUSDT | 540 | 0 | 0.0% | 0.0011% | 0.00 | 0.00 | 0.00 | 0.00% |
| SOLUSDT | 812 | 0 | 0.0% | 0.0005% | 0.00 | 0.00 | 0.00 | 0.00% |
| XRPUSDT | 812 | 0 | 0.0% | 0.0026% | 0.00 | 0.00 | 0.00 | 0.00% |
| ZECUSDT | 812 | 1 | 0.9% | 0.0001% | 1.31 | 1.50 | -0.19 | -0.03% |
| SOXLUSDT | 621 | 14 | 8.9% | 0.0124% | 15.16 | 21.00 | -5.84 | -1.03% |

## Walk-forward (out-of-sample)

Train 60d → test 30d, step 30d. Stitched OOS: **APR -0.10%**, max DD -0.15%, exposure days 14.2%, trades 15, net PnL -6.03 USDT over 210 days.

| train start | train end | test end | chosen threshold | train APR | test APR | test max DD | test trades |
|---|---|---|---|---|---|---|---|
| 2026-03-12 | 2026-05-11 | 2026-06-10 | 0.020% | 0.00% | 0.49% | -0.05% | 5 |
| 2026-04-11 | 2026-06-10 | 2026-07-10 | 0.020% | 0.24% | -0.70% | -0.06% | 6 |
| 2026-05-11 | 2026-07-10 | 2026-08-09 | 0.020% | -0.11% | -0.32% | -0.03% | 2 |
| 2026-06-10 | 2026-08-09 | 2026-09-08 | 0.020% | -0.51% | 0.00% | 0.00% | 0 |
| 2026-07-10 | 2026-09-08 | 2026-10-08 | 0.020% | -0.16% | 0.00% | 0.00% | 0 |
| 2026-08-09 | 2026-10-08 | 2026-11-07 | 0.020% | 0.00% | -0.18% | -0.01% | 1 |
| 2026-09-08 | 2026-11-07 | 2026-12-07 | 0.020% | -0.09% | -0.02% | -0.01% | 1 |
| 2026-10-08 | 2026-12-07 | 2026-12-07 | 0.020% | -0.10% | 0.00% | 0.00% | 0 |

## Assumptions

- Spot long and perp short are equal notional; basis / mark-to-market between legs is assumed to net to zero.
- Funding PnL = leg notional × funding rate for every settlement while in position (short receives positive rates).
- Notional is fixed per slot (no compounding); APR = net PnL / capital × 365 / days.
- Signal uses only settled rates (no look-ahead). A position open at the end of the sample is closed and charged exit costs.
