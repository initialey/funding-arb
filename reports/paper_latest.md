# Paper trading status

Run #229 at 2026-12-01 15:55 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, SOXLUSDT, EVAAUSDT, DOGEUSDT, ZECUSDT, QQQUSDT, SOXSUSDT, SKHYUSDT.

| metric | value |
|---|---|
| equity | 9,878.09 USDT |
| return since start | -1.22% (84.9 days) |
| annualised | -5.24% |
| realized (closed pairs) | -117.08 USDT |
| funding received this run | 0.9708 USDT |
| open pairs | 2 / 10 |
| free cash | 7,882.92 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| EVAAUSDT | yes |  | 0.0490% | 15.1257 | 14.9265 | 1.1247 | -7.2817 | 1.45% | 20.2360 | 33.8% |
| PIEVERSEUSDT | yes |  | 0.0343% | 3.0502 | 3.0518 | 3.0862 | -0.2597 | 0.36% | 7.2794 | 138.7% |
| BTCUSDT | no |  | 0.0042% | 61,018.6000 | 61,028.5000 | - | - | - | - | - |
| DOGEUSDT | no |  | -0.0030% | 0.0593 | 0.0594 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0022% | 1,701.0500 | 1,701.0000 | - | - | - | - | - |
| QQQUSDT | no |  | 0.0000% | 667.6500 | 667.9800 | - | - | - | - | - |
| SKHYUSDT | no | CLOSE | 0.0000% | 132.9900 | 132.9900 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0052% | 73.5700 | 73.5900 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 43.8400 | 44.0400 | - | - | - | - | - |
| SOXSUSDT | no |  | -0.0031% | 43.5300 | 43.5300 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0059% | 847.6700 | 848.8900 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
