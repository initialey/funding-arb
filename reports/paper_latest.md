# Paper trading status

Run #252 at 2026-12-17 05:40 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, SOXLUSDT, XRPUSDT, DOGEUSDT, MUUSDT, NEARUSDT, ANTUSDT.

| metric | value |
|---|---|
| equity | 9,828.12 USDT |
| return since start | -1.72% (100.5 days) |
| annualised | -6.24% |
| realized (closed pairs) | -171.13 USDT |
| funding received this run | 0.0000 USDT |
| open pairs | 1 / 10 |
| free cash | 8,828.87 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| ZECUSDT | yes | OPEN | 0.0100% | 658.3100 | 658.6600 | 0.0000 | 0.0000 | 0.50% | 1,310.0697 | 99.0% |
| ANTUSDT | no |  | 0.0000% | 134.4000 | 134.3800 | - | - | - | - | - |
| BTCUSDT | no |  | 0.0058% | 45,089.9000 | 45,109.6000 | - | - | - | - | - |
| DOGEUSDT | no |  | -0.0043% | 0.0452 | 0.0452 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0034% | 1,404.2400 | 1,404.7900 | - | - | - | - | - |
| MUUSDT | no |  | 0.0000% | 815.5500 | 815.6100 | - | - | - | - | - |
| NEARUSDT | no |  | -0.0024% | 2.3088 | 2.3100 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0062% | 55.7200 | 55.7400 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 38.2700 | 38.2600 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0041% | 0.7463 | 0.7468 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
