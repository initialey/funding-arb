# Paper trading status

Run #289 at 2026-12-30 15:59 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, SOXLUSDT, XRPUSDT, MUUSDT, NEARUSDT, ANTUSDT, DOGEUSDT.

| metric | value |
|---|---|
| equity | 9,819.46 USDT |
| return since start | -1.81% (113.9 days) |
| annualised | -5.78% |
| realized (closed pairs) | -179.37 USDT |
| funding received this run | 0.4401 USDT |
| open pairs | 4 / 10 |
| free cash | 5,820.63 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| MUUSDT | yes | OPEN | 0.0144% | 704.4100 | 704.3900 | 0.0000 | 0.0000 | 0.50% | 1,401.8109 | 99.0% |
| NEARUSDT | yes |  | 0.0100% | 2.4388 | 2.4380 | 0.1053 | -0.1054 | 0.59% | 4.4941 | 84.3% |
| PIEVERSEUSDT | yes |  | 0.0585% | 4.7202 | 4.7253 | 1.1592 | 0.6637 | 0.54% | 9.0486 | 91.7% |
| XRPUSDT | yes | OPEN | 0.0100% | 0.7494 | 0.7496 | 0.0000 | 0.0000 | 0.50% | 1.4913 | 99.0% |
| ANTUSDT | no |  | 0.0000% | 149.7600 | 149.7600 | - | - | - | - | - |
| BNBUSDT | no | CLOSE | 0.0093% | 459.4500 | 459.5000 | - | - | - | - | - |
| BTCUSDT | no |  | -0.0017% | 48,862.7500 | 48,887.8000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0039% | 0.0465 | 0.0465 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0015% | 1,576.9800 | 1,577.5900 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0099% | 59.9500 | 59.9800 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 36.2500 | 36.2500 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0030% | 945.3300 | 945.4700 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
