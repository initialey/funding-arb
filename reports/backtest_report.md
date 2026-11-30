# Funding carry backtest

Generated 2026-11-30 09:41 UTC. Data: 10 symbols, 6,391 funding events, 2026-03-12 → 2026-11-30.

Capital 10,000 USDT, 10 slots × 1,000 USDT, leg notional 500 USDT, leverage 1x. Cost per fill 0.075% (taker 0.055% + spread 0.020%), round trip 0.30% of leg notional. Signal: mean of last 3 settled rates.

## Threshold comparison (full sample, in-sample)

| threshold / interval | APR | max DD | exposure days | slot util. | trades | funding PnL | costs | net PnL |
|---|---|---|---|---|---|---|---|---|
| 0.005% | **-4.57%** | -3.30% | 94.3% | 8.7% | 292 | 107.96 | 438.00 | -330.04 |
| 0.010% | **-1.15%** | -0.83% | 78.4% | 4.5% | 109 | 80.31 | 163.50 | -83.19 |
| 0.020% | **-0.30%** | -0.30% | 19.3% | 0.5% | 31 | 24.90 | 46.50 | -21.60 |

![equity](backtest_equity.png)

## Per-symbol breakdown (threshold 0.020%)

| symbol | events | trades | held ratio | mean rate | funding PnL | costs | net PnL | APR on slot |
|---|---|---|---|---|---|---|---|---|
| BTCUSDT | 791 | 0 | 0.0% | 0.0024% | 0.00 | 0.00 | 0.00 | 0.00% |
| DOGEUSDT | 791 | 0 | 0.0% | 0.0028% | 0.00 | 0.00 | 0.00 | 0.00% |
| ETHUSDT | 791 | 0 | 0.0% | 0.0020% | 0.00 | 0.00 | 0.00 | 0.00% |
| SOLUSDT | 791 | 0 | 0.0% | 0.0005% | 0.00 | 0.00 | 0.00 | 0.00% |
| ZECUSDT | 791 | 1 | 0.9% | -0.0000% | 1.31 | 1.50 | -0.19 | -0.03% |
| SOXSUSDT | 499 | 1 | 0.6% | -0.0015% | 0.00 | 1.50 | -1.50 | -0.33% |
| SKHYUSDT | 487 | 2 | 0.8% | -0.0002% | 0.70 | 3.00 | -2.30 | -0.56% |
| QQQUSDT | 267 | 4 | 4.5% | 0.0022% | 0.72 | 6.00 | -5.28 | -2.17% |
| SOXLUSDT | 600 | 14 | 9.2% | 0.0127% | 15.16 | 21.00 | -5.84 | -1.07% |
| EVAAUSDT | 583 | 9 | 8.6% | 0.0127% | 7.01 | 13.50 | -6.49 | -1.22% |

## Walk-forward (out-of-sample)

Train 60d → test 30d, step 30d. Stitched OOS: **APR -1.11%**, max DD -0.70%, exposure days 50.0%, trades 71, net PnL -61.90 USDT over 203 days.

| train start | train end | test end | chosen threshold | train APR | test APR | test max DD | test trades |
|---|---|---|---|---|---|---|---|
| 2026-03-12 | 2026-05-11 | 2026-06-10 | 0.020% | 0.00% | 0.49% | -0.05% | 5 |
| 2026-04-11 | 2026-06-10 | 2026-07-10 | 0.020% | 0.24% | -0.75% | -0.07% | 8 |
| 2026-05-11 | 2026-07-10 | 2026-08-09 | 0.010% | 0.19% | -1.90% | -0.15% | 18 |
| 2026-06-10 | 2026-08-09 | 2026-09-08 | 0.010% | -0.70% | -3.55% | -0.29% | 26 |
| 2026-07-10 | 2026-09-08 | 2026-10-08 | 0.020% | -0.47% | 0.00% | 0.00% | 0 |
| 2026-08-09 | 2026-10-08 | 2026-11-07 | 0.020% | 0.00% | -0.84% | -0.07% | 5 |
| 2026-09-08 | 2026-11-07 | 2026-11-30 | 0.020% | -0.42% | -1.35% | -0.08% | 9 |

## Assumptions

- Spot long and perp short are equal notional; basis / mark-to-market between legs is assumed to net to zero.
- Funding PnL = leg notional × funding rate for every settlement while in position (short receives positive rates).
- Notional is fixed per slot (no compounding); APR = net PnL / capital × 365 / days.
- Signal uses only settled rates (no look-ahead). A position open at the end of the sample is closed and charged exit costs.
