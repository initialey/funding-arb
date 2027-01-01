# Paper trading status

Run #293 at 2027-01-01 06:39 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, SOXLUSDT, XRPUSDT, NEARUSDT, MUUSDT, DOGEUSDT, ANTUSDT.

| metric | value |
|---|---|
| equity | 9,814.53 USDT |
| return since start | -1.85% (115.5 days) |
| annualised | -5.86% |
| realized (closed pairs) | -185.43 USDT |
| funding received this run | 0.2624 USDT |
| open pairs | 3 / 10 |
| free cash | 6,814.57 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| MUUSDT | yes |  | 0.0208% | 683.4200 | 683.5400 | 0.4552 | 0.0990 | 0.47% | 1,401.8109 | 105.1% |
| PIEVERSEUSDT | yes |  | 0.0294% | 4.2221 | 4.2184 | 1.9653 | -0.3150 | 0.43% | 9.0486 | 114.3% |
| SOXLUSDT | yes | OPEN | 0.0102% | 34.1000 | 34.1000 | 0.0000 | 0.0000 | 0.50% | 67.8607 | 99.0% |
| ANTUSDT | no |  | 0.0000% | 143.2400 | 143.2400 | - | - | - | - | - |
| BTCUSDT | no |  | 0.0058% | 49,374.2000 | 49,397.9000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0077% | 0.0464 | 0.0464 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0066% | 1,602.1500 | 1,602.9000 | - | - | - | - | - |
| NEARUSDT | no |  | -0.0013% | 2.6099 | 2.6110 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0048% | 60.1100 | 60.1400 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0042% | 0.7432 | 0.7435 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0098% | 1,019.0700 | 1,019.4800 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
