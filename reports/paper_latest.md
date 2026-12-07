# Paper trading status

Run #238 at 2026-12-07 07:54 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, XRPUSDT, DOGEUSDT, PEPEUSDT, SOXLUSDT, NEARUSDT, LTCUSDT.

| metric | value |
|---|---|
| equity | 9,830.52 USDT |
| return since start | -1.69% (90.6 days) |
| annualised | -6.83% |
| realized (closed pairs) | -168.73 USDT |
| funding received this run | 0.0000 USDT |
| open pairs | 1 / 10 |
| free cash | 8,831.27 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| SOXLUSDT | yes | OPEN | 0.0103% | 35.9400 | 35.9300 | 0.0000 | 0.0000 | 0.50% | 71.5224 | 99.0% |
| BTCUSDT | no |  | 0.0032% | 47,850.0000 | 47,873.7000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0012% | 0.0501 | 0.0501 | - | - | - | - | - |
| ETHUSDT | no |  | -0.0035% | 1,488.6500 | 1,489.4000 | - | - | - | - | - |
| LTCUSDT | no |  | -0.0019% | 35.1700 | 35.1900 | - | - | - | - | - |
| NEARUSDT | no |  | 0.0046% | 2.8670 | 2.8690 | - | - | - | - | - |
| PEPEUSDT | no |  | -0.0692% | 0.0000 | 0.0000 | - | - | - | - | - |
| SOLUSDT | no |  | -0.0024% | 61.6400 | 61.6900 | - | - | - | - | - |
| XRPUSDT | no |  | -0.0006% | 0.7921 | 0.7924 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0060% | 795.1700 | 795.8900 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
