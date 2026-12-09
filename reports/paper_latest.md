# Paper trading status

Run #241 at 2026-12-09 01:48 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, XRPUSDT, SOXLUSDT, DOGEUSDT, NEARUSDT, PEPEUSDT, BNBUSDT.

| metric | value |
|---|---|
| equity | 9,829.49 USDT |
| return since start | -1.71% (92.3 days) |
| annualised | -6.74% |
| realized (closed pairs) | -169.76 USDT |
| funding received this run | 0.0000 USDT |
| open pairs | 1 / 10 |
| free cash | 8,830.24 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| BNBUSDT | yes | OPEN | 0.0100% | 446.1000 | 446.2000 | 0.0000 | 0.0000 | 0.50% | 887.7612 | 99.0% |
| BTCUSDT | no |  | 0.0012% | 47,538.8600 | 47,562.4000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0037% | 0.0485 | 0.0485 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0032% | 1,429.9500 | 1,430.5400 | - | - | - | - | - |
| NEARUSDT | no |  | 0.0063% | 2.9086 | 2.9110 | - | - | - | - | - |
| PEPEUSDT | no |  | -0.0048% | 0.0000 | 0.0000 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0003% | 59.8700 | 59.9000 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 31.8800 | 31.9000 | - | - | - | - | - |
| XRPUSDT | no |  | -0.0005% | 0.7896 | 0.7900 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0042% | 763.1900 | 763.6600 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
