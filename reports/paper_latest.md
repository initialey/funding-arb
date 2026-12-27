# Paper trading status

Run #283 at 2026-12-27 20:35 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, XRPUSDT, NEARUSDT, DOGEUSDT, UNIUSDT, PIEVERSEUSDT, BNBUSDT.

| metric | value |
|---|---|
| equity | 9,820.38 USDT |
| return since start | -1.80% (111.1 days) |
| annualised | -5.90% |
| realized (closed pairs) | -178.28 USDT |
| funding received this run | 0.0503 USDT |
| open pairs | 2 / 10 |
| free cash | 7,821.72 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| BNBUSDT | yes | OPEN | 0.0100% | 471.5500 | 471.6000 | 0.0000 | 0.0000 | 0.50% | 938.4080 | 99.0% |
| PIEVERSEUSDT | yes |  | 0.0100% | 4.5697 | 4.5693 | 0.1017 | 0.0555 | 0.51% | 9.0486 | 98.0% |
| BTCUSDT | no |  | 0.0013% | 50,254.1600 | 50,278.1000 | - | - | - | - | - |
| DOGEUSDT | no |  | -0.0049% | 0.0490 | 0.0491 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0001% | 1,608.4100 | 1,609.2300 | - | - | - | - | - |
| NEARUSDT | no |  | -0.0079% | 2.2395 | 2.2410 | - | - | - | - | - |
| SOLUSDT | no |  | -0.0010% | 61.0700 | 61.0900 | - | - | - | - | - |
| UNIUSDT | no |  | -0.0080% | 4.6470 | 4.6520 | - | - | - | - | - |
| XRPUSDT | no |  | -0.0026% | 0.8070 | 0.8076 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0005% | 818.0500 | 818.5800 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
