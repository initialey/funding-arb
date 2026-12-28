# Paper trading status

Run #285 at 2026-12-28 18:55 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, XRPUSDT, NEARUSDT, ANTUSDT, DOGEUSDT, MUUSDT, SUIUSDT.

| metric | value |
|---|---|
| equity | 9,820.26 USDT |
| return since start | -1.80% (112.0 days) |
| annualised | -5.86% |
| realized (closed pairs) | -178.28 USDT |
| funding received this run | 0.2510 USDT |
| open pairs | 2 / 10 |
| free cash | 7,821.72 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| BNBUSDT | yes |  | 0.0100% | 458.3500 | 458.4000 | 0.1459 | 0.0015 | 0.47% | 938.4080 | 104.7% |
| PIEVERSEUSDT | yes |  | 0.0133% | 4.6584 | 4.6537 | 0.3050 | -0.4155 | 0.53% | 9.0486 | 94.2% |
| ANTUSDT | no |  | 0.0000% | 154.6000 | 154.6000 | - | - | - | - | - |
| BTCUSDT | no |  | 0.0033% | 48,402.7800 | 48,420.0000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0063% | 0.0470 | 0.0471 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0029% | 1,539.3200 | 1,540.0300 | - | - | - | - | - |
| MUUSDT | no |  | 0.0000% | 745.0500 | 745.0700 | - | - | - | - | - |
| NEARUSDT | no |  | 0.0050% | 2.1306 | 2.1310 | - | - | - | - | - |
| SOLUSDT | no |  | -0.0010% | 58.9600 | 59.0000 | - | - | - | - | - |
| SUIUSDT | no |  | -0.0085% | 0.5479 | 0.5485 | - | - | - | - | - |
| XRPUSDT | no |  | -0.0017% | 0.7617 | 0.7624 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0060% | 794.1700 | 794.5800 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
