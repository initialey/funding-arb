# Paper trading status

Run #281 at 2026-12-27 05:32 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, XRPUSDT, NEARUSDT, PIEVERSEUSDT, DOGEUSDT, SUIUSDT, BNBUSDT.

| metric | value |
|---|---|
| equity | 9,820.97 USDT |
| return since start | -1.79% (110.5 days) |
| annualised | -5.91% |
| realized (closed pairs) | -178.28 USDT |
| funding received this run | 0.0000 USDT |
| open pairs | 1 / 10 |
| free cash | 8,821.72 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| PIEVERSEUSDT | yes | OPEN | 0.0100% | 4.5469 | 4.5460 | 0.0000 | 0.0000 | 0.50% | 9.0486 | 99.0% |
| BNBUSDT | no |  | 0.0060% | 468.1000 | 468.2000 | - | - | - | - | - |
| BTCUSDT | no |  | 0.0007% | 49,235.8600 | 49,257.0000 | - | - | - | - | - |
| DOGEUSDT | no |  | -0.0037% | 0.0485 | 0.0485 | - | - | - | - | - |
| ETHUSDT | no |  | -0.0011% | 1,578.8400 | 1,579.4400 | - | - | - | - | - |
| NEARUSDT | no |  | -0.0038% | 2.2304 | 2.2320 | - | - | - | - | - |
| SOLUSDT | no |  | -0.0016% | 59.9500 | 59.9700 | - | - | - | - | - |
| SUIUSDT | no |  | -0.0029% | 0.5669 | 0.5671 | - | - | - | - | - |
| XRPUSDT | no |  | -0.0022% | 0.8026 | 0.8028 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0060% | 809.7000 | 810.6000 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
