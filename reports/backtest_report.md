# Funding carry backtest

Generated 2026-12-14 15:27 UTC. Data: 10 symbols, 7,513 funding events, 2026-03-12 → 2026-12-14.

Capital 10,000 USDT, 10 slots × 1,000 USDT, leg notional 500 USDT, leverage 1x. Cost per fill 0.075% (taker 0.055% + spread 0.020%), round trip 0.30% of leg notional. Signal: mean of last 3 settled rates.

## Threshold comparison (full sample, in-sample)

| threshold / interval | APR | max DD | exposure days | slot util. | trades | funding PnL | costs | net PnL |
|---|---|---|---|---|---|---|---|---|
| 0.005% | **-7.20%** | -5.47% | 95.3% | 10.2% | 435 | 105.45 | 652.50 | -547.05 |
| 0.010% | **-2.22%** | -1.69% | 65.8% | 3.7% | 155 | 63.63 | 232.50 | -168.87 |
| 0.020% | **-0.31%** | -0.32% | 14.7% | 0.4% | 30 | 21.68 | 45.00 | -23.32 |

![equity](backtest_equity.png)

## Per-symbol breakdown (threshold 0.020%)

| symbol | events | trades | held ratio | mean rate | funding PnL | costs | net PnL | APR on slot |
|---|---|---|---|---|---|---|---|---|
| BTCUSDT | 833 | 0 | 0.0% | 0.0024% | 0.00 | 0.00 | 0.00 | 0.00% |
| DOGEUSDT | 833 | 0 | 0.0% | 0.0027% | 0.00 | 0.00 | 0.00 | 0.00% |
| ETHUSDT | 833 | 0 | 0.0% | 0.0019% | 0.00 | 0.00 | 0.00 | 0.00% |
| NEARUSDT | 793 | 0 | 0.0% | 0.0035% | 0.00 | 0.00 | 0.00 | 0.00% |
| XRPUSDT | 833 | 0 | 0.0% | 0.0026% | 0.00 | 0.00 | 0.00 | 0.00% |
| SOLUSDT | 833 | 0 | 0.0% | 0.0005% | 0.00 | 0.00 | 0.00 | 0.00% |
| ZECUSDT | 833 | 1 | 0.8% | 0.0001% | 1.31 | 1.50 | -0.19 | -0.03% |
| SOXLUSDT | 642 | 14 | 8.6% | 0.0120% | 15.16 | 21.00 | -5.84 | -1.00% |
| MUUSDT | 540 | 7 | 5.0% | 0.0055% | 3.52 | 10.50 | -6.98 | -1.42% |
| EWYUSDT | 540 | 8 | 3.9% | 0.0054% | 1.70 | 12.00 | -10.30 | -2.09% |

## Walk-forward (out-of-sample)

Train 60d → test 30d, step 30d. Stitched OOS: **APR -1.25%**, max DD -0.83%, exposure days 40.4%, trades 76, net PnL -74.70 USDT over 217 days.

| train start | train end | test end | chosen threshold | train APR | test APR | test max DD | test trades |
|---|---|---|---|---|---|---|---|
| 2026-03-12 | 2026-05-11 | 2026-06-10 | 0.020% | 0.00% | 0.49% | -0.05% | 5 |
| 2026-04-11 | 2026-06-10 | 2026-07-10 | 0.020% | 0.24% | -1.50% | -0.12% | 13 |
| 2026-05-11 | 2026-07-10 | 2026-08-09 | 0.010% | -0.02% | -1.17% | -0.09% | 15 |
| 2026-06-10 | 2026-08-09 | 2026-09-08 | 0.010% | -0.10% | -6.10% | -0.49% | 37 |
| 2026-07-10 | 2026-09-08 | 2026-10-08 | 0.020% | -0.47% | -0.17% | -0.01% | 1 |
| 2026-08-09 | 2026-10-08 | 2026-11-07 | 0.020% | -0.08% | -0.54% | -0.04% | 3 |
| 2026-09-08 | 2026-11-07 | 2026-12-07 | 0.020% | -0.36% | -0.19% | -0.02% | 2 |
| 2026-10-08 | 2026-12-07 | 2026-12-14 | 0.020% | -0.37% | 0.00% | 0.00% | 0 |

## Assumptions

- Spot long and perp short are equal notional; basis / mark-to-market between legs is assumed to net to zero.
- Funding PnL = leg notional × funding rate for every settlement while in position (short receives positive rates).
- Notional is fixed per slot (no compounding); APR = net PnL / capital × 365 / days.
- Signal uses only settled rates (no look-ahead). A position open at the end of the sample is closed and charged exit costs.
