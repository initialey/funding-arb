# Paper trading status

Run #260 at 2026-12-19 19:46 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, XRPUSDT, DOGEUSDT, ANTUSDT, NEARUSDT, PEPEUSDT, WLDUSDT.

| metric | value |
|---|---|
| equity | 9,825.49 USDT |
| return since start | -1.75% (103.1 days) |
| annualised | -6.18% |
| realized (closed pairs) | -173.97 USDT |
| funding received this run | 0.0973 USDT |
| open pairs | 1 / 10 |
| free cash | 8,826.03 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| ZECUSDT | yes |  | 0.0100% | 675.1700 | 675.6400 | 0.0989 | 0.1119 | 0.49% | 1,352.9154 | 100.4% |
| ANTUSDT | no |  | 0.0061% | 153.9800 | 153.9800 | - | - | - | - | - |
| BTCUSDT | no |  | 0.0083% | 47,016.9600 | 47,035.0000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0097% | 0.0498 | 0.0498 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0080% | 1,548.1200 | 1,548.9500 | - | - | - | - | - |
| NEARUSDT | no | CLOSE | 0.0098% | 2.3912 | 2.3930 | - | - | - | - | - |
| PEPEUSDT | no |  | 0.0093% | 0.0000 | 0.0000 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0075% | 59.8800 | 59.9200 | - | - | - | - | - |
| WLDUSDT | no |  | 0.0087% | 0.2600 | 0.2601 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0096% | 0.7919 | 0.7923 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
