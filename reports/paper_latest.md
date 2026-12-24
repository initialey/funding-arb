# Paper trading status

Run #274 at 2026-12-24 21:15 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, XRPUSDT, SOXLUSDT, ANTUSDT, DOGEUSDT, SUIUSDT, WLDUSDT.

| metric | value |
|---|---|
| equity | 9,823.76 USDT |
| return since start | -1.76% (108.1 days) |
| annualised | -5.95% |
| realized (closed pairs) | -175.49 USDT |
| funding received this run | 0.0000 USDT |
| open pairs | 1 / 10 |
| free cash | 8,824.51 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| SOLUSDT | yes | OPEN | 0.0100% | 60.2200 | 60.2400 | 0.0000 | 0.0000 | 0.50% | 119.8408 | 99.0% |
| ANTUSDT | no |  | -0.0023% | 157.1900 | 157.1900 | - | - | - | - | - |
| BTCUSDT | no |  | 0.0059% | 48,521.2400 | 48,547.0000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0069% | 0.0495 | 0.0496 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0072% | 1,546.9700 | 1,547.7500 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 38.2900 | 38.3000 | - | - | - | - | - |
| SUIUSDT | no |  | 0.0066% | 0.5747 | 0.5749 | - | - | - | - | - |
| WLDUSDT | no |  | -0.0224% | 0.2574 | 0.2577 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0082% | 0.7985 | 0.7987 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0092% | 759.4100 | 759.5600 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
