# Paper trading status

Run #284 at 2026-12-28 06:05 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, XRPUSDT, NEARUSDT, DOGEUSDT, UNIUSDT, MUUSDT, PIEVERSEUSDT.

| metric | value |
|---|---|
| equity | 9,820.34 USDT |
| return since start | -1.80% (111.5 days) |
| annualised | -5.88% |
| realized (closed pairs) | -178.28 USDT |
| funding received this run | 0.0982 USDT |
| open pairs | 2 / 10 |
| free cash | 7,821.72 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| BNBUSDT | yes |  | 0.0100% | 459.2500 | 459.3000 | 0.0487 | 0.0014 | 0.47% | 938.4080 | 104.3% |
| PIEVERSEUSDT | yes |  | 0.0100% | 4.5035 | 4.5018 | 0.1512 | -0.0889 | 0.49% | 9.0486 | 100.9% |
| BTCUSDT | no |  | -0.0004% | 48,393.7000 | 48,414.5000 | - | - | - | - | - |
| DOGEUSDT | no |  | -0.0019% | 0.0476 | 0.0477 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0002% | 1,556.5900 | 1,557.2500 | - | - | - | - | - |
| MUUSDT | no |  | 0.0000% | 743.8700 | 743.8700 | - | - | - | - | - |
| NEARUSDT | no |  | -0.0048% | 2.1409 | 2.1410 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0009% | 59.1200 | 59.1500 | - | - | - | - | - |
| UNIUSDT | no |  | -0.0094% | 4.4970 | 4.4990 | - | - | - | - | - |
| XRPUSDT | no |  | -0.0031% | 0.7794 | 0.7796 | - | - | - | - | - |
| ZECUSDT | no |  | -0.0012% | 783.5600 | 783.8800 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
