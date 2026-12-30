# Paper trading status

Run #290 at 2026-12-30 21:59 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, SOXLUSDT, XRPUSDT, MUUSDT, NEARUSDT, ANTUSDT, DOGEUSDT.

| metric | value |
|---|---|
| equity | 9,820.05 USDT |
| return since start | -1.80% (114.2 days) |
| annualised | -5.75% |
| realized (closed pairs) | -179.37 USDT |
| funding received this run | 0.4887 USDT |
| open pairs | 5 / 10 |
| free cash | 4,820.63 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| MUUSDT | yes |  | 0.0168% | 697.7600 | 697.8300 | 0.0712 | 0.0638 | 0.49% | 1,401.8109 | 100.9% |
| NEARUSDT | yes |  | 0.0100% | 2.5304 | 2.5320 | 0.1613 | 0.4287 | 0.64% | 4.4941 | 77.6% |
| PIEVERSEUSDT | yes |  | 0.0585% | 4.2425 | 4.2500 | 1.4708 | 0.9173 | 0.44% | 9.0486 | 113.3% |
| SOLUSDT | yes | OPEN | 0.0100% | 59.1000 | 59.1400 | 0.0000 | 0.0000 | 0.50% | 117.6119 | 99.0% |
| XRPUSDT | yes |  | 0.0100% | 0.7470 | 0.7472 | 0.0498 | 0.0004 | 0.50% | 1.4913 | 99.6% |
| ANTUSDT | no |  | 0.0000% | 153.6600 | 153.6600 | - | - | - | - | - |
| BTCUSDT | no |  | -0.0009% | 48,844.6000 | 48,876.0000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0039% | 0.0459 | 0.0460 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0016% | 1,568.7600 | 1,568.5900 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 35.3400 | 35.3400 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0045% | 966.0400 | 966.0000 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
