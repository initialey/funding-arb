# Paper trading status

Run #225 at 2026-11-29 07:11 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, DOGEUSDT, SOXLUSDT, EVAAUSDT, QQQUSDT, LTCUSDT, XRPUSDT.

| metric | value |
|---|---|
| equity | 9,895.78 USDT |
| return since start | -1.04% (82.6 days) |
| annualised | -4.61% |
| realized (closed pairs) | -104.18 USDT |
| funding received this run | 0.1334 USDT |
| open pairs | 2 / 10 |
| free cash | 7,895.82 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| EVAAUSDT | yes |  | 0.0110% | 1.7811 | 1.7872 | 0.0418 | 0.9206 | 0.36% | 4.2370 | 137.9% |
| PIEVERSEUSDT | yes |  | 0.0123% | 3.9520 | 3.9497 | 1.4278 | -0.9336 | 0.59% | 7.2794 | 84.2% |
| BTCUSDT | no |  | 0.0046% | 59,484.2900 | 59,515.2000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0027% | 0.0564 | 0.0564 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0023% | 1,649.3100 | 1,650.1100 | - | - | - | - | - |
| LTCUSDT | no |  | -0.0006% | 43.5300 | 43.5500 | - | - | - | - | - |
| QQQUSDT | no |  | 0.0000% | 652.1400 | 652.1400 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0020% | 70.7500 | 70.7900 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 36.9900 | 36.9900 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0038% | 0.9317 | 0.9323 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0052% | 720.1100 | 720.3400 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
