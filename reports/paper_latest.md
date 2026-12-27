# Paper trading status

Run #282 at 2026-12-27 15:16 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, XRPUSDT, NEARUSDT, DOGEUSDT, UNIUSDT, PIEVERSEUSDT, SUIUSDT.

| metric | value |
|---|---|
| equity | 9,821.60 USDT |
| return since start | -1.78% (110.9 days) |
| annualised | -5.87% |
| realized (closed pairs) | -178.28 USDT |
| funding received this run | 0.0514 USDT |
| open pairs | 1 / 10 |
| free cash | 8,821.72 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| PIEVERSEUSDT | yes |  | 0.0100% | 4.6768 | 4.6811 | 0.0514 | 0.5748 | 0.53% | 9.0486 | 93.5% |
| BTCUSDT | no |  | 0.0037% | 49,827.1500 | 49,850.4000 | - | - | - | - | - |
| DOGEUSDT | no |  | -0.0042% | 0.0485 | 0.0486 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0005% | 1,593.5900 | 1,594.3600 | - | - | - | - | - |
| NEARUSDT | no |  | -0.0047% | 2.1955 | 2.1970 | - | - | - | - | - |
| SOLUSDT | no |  | -0.0010% | 60.4900 | 60.5300 | - | - | - | - | - |
| SUIUSDT | no |  | -0.0014% | 0.5739 | 0.5740 | - | - | - | - | - |
| UNIUSDT | no |  | -0.0055% | 4.5890 | 4.5930 | - | - | - | - | - |
| XRPUSDT | no |  | -0.0022% | 0.8026 | 0.8032 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0036% | 810.0000 | 810.0200 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
