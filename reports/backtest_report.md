# Funding carry backtest

Generated 2026-12-21 07:03 UTC. Data: 10 symbols, 8,006 funding events, 2026-03-12 → 2026-12-21.

Capital 10,000 USDT, 10 slots × 1,000 USDT, leg notional 500 USDT, leverage 1x. Cost per fill 0.075% (taker 0.055% + spread 0.020%), round trip 0.30% of leg notional. Signal: mean of last 3 settled rates.

## Threshold comparison (full sample, in-sample)

| threshold / interval | APR | max DD | exposure days | slot util. | trades | funding PnL | costs | net PnL |
|---|---|---|---|---|---|---|---|---|
| 0.005% | **-8.08%** | -6.29% | 96.5% | 9.8% | 485 | 98.87 | 727.50 | -628.63 |
| 0.010% | **-2.18%** | -1.70% | 62.8% | 2.9% | 149 | 53.71 | 223.50 | -169.79 |
| 0.020% | **-0.17%** | -0.22% | 11.6% | 0.3% | 22 | 19.98 | 33.00 | -13.02 |

![equity](backtest_equity.png)

## Per-symbol breakdown (threshold 0.020%)

| symbol | events | trades | held ratio | mean rate | funding PnL | costs | net PnL | APR on slot |
|---|---|---|---|---|---|---|---|---|
| BTCUSDT | 853 | 0 | 0.0% | 0.0025% | 0.00 | 0.00 | 0.00 | 0.00% |
| DOGEUSDT | 853 | 0 | 0.0% | 0.0027% | 0.00 | 0.00 | 0.00 | 0.00% |
| ETHUSDT | 853 | 0 | 0.0% | 0.0019% | 0.00 | 0.00 | 0.00 | 0.00% |
| NEARUSDT | 813 | 0 | 0.0% | 0.0034% | 0.00 | 0.00 | 0.00 | 0.00% |
| SOLUSDT | 853 | 0 | 0.0% | 0.0006% | 0.00 | 0.00 | 0.00 | 0.00% |
| SUIUSDT | 853 | 0 | 0.0% | 0.0021% | 0.00 | 0.00 | 0.00 | 0.00% |
| XRPUSDT | 853 | 0 | 0.0% | 0.0026% | 0.00 | 0.00 | 0.00 | 0.00% |
| ZECUSDT | 853 | 1 | 0.8% | 0.0003% | 1.31 | 1.50 | -0.19 | -0.02% |
| SOXLUSDT | 662 | 14 | 8.3% | 0.0116% | 15.16 | 21.00 | -5.84 | -0.97% |
| MUUSDT | 560 | 7 | 4.8% | 0.0053% | 3.52 | 10.50 | -6.98 | -1.37% |

## Walk-forward (out-of-sample)

Train 60d → test 30d, step 30d. Stitched OOS: **APR -1.18%**, max DD -0.81%, exposure days 37.3%, trades 70, net PnL -72.33 USDT over 224 days.

| train start | train end | test end | chosen threshold | train APR | test APR | test max DD | test trades |
|---|---|---|---|---|---|---|---|
| 2026-03-12 | 2026-05-11 | 2026-06-10 | 0.020% | 0.00% | 0.49% | -0.05% | 5 |
| 2026-04-11 | 2026-06-10 | 2026-07-10 | 0.020% | 0.24% | -1.21% | -0.10% | 11 |
| 2026-05-11 | 2026-07-10 | 2026-08-09 | 0.010% | -0.23% | -1.64% | -0.13% | 14 |
| 2026-06-10 | 2026-08-09 | 2026-09-08 | 0.010% | -0.54% | -6.14% | -0.50% | 37 |
| 2026-07-10 | 2026-09-08 | 2026-10-08 | 0.020% | -0.24% | 0.00% | 0.00% | 0 |
| 2026-08-09 | 2026-10-08 | 2026-11-07 | 0.020% | 0.00% | -0.37% | -0.03% | 2 |
| 2026-09-08 | 2026-11-07 | 2026-12-07 | 0.020% | -0.18% | -0.02% | -0.01% | 1 |
| 2026-10-08 | 2026-12-07 | 2026-12-21 | 0.020% | -0.19% | 0.00% | 0.00% | 0 |

## Assumptions

- Spot long and perp short are equal notional; basis / mark-to-market between legs is assumed to net to zero.
- Funding PnL = leg notional × funding rate for every settlement while in position (short receives positive rates).
- Notional is fixed per slot (no compounding); APR = net PnL / capital × 365 / days.
- Signal uses only settled rates (no look-ahead). A position open at the end of the sample is closed and charged exit costs.
