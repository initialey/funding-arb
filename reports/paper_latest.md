# Paper trading status

Run #294 at 2027-01-01 16:35 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, NEARUSDT, XRPUSDT, SOXLUSDT, MUUSDT, DOGEUSDT, WLDUSDT.

| metric | value |
|---|---|
| equity | 9,813.61 USDT |
| return since start | -1.86% (115.9 days) |
| annualised | -5.87% |
| realized (closed pairs) | -186.92 USDT |
| funding received this run | 0.2592 USDT |
| open pairs | 3 / 10 |
| free cash | 6,813.08 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| MUUSDT | yes |  | 0.0117% | 681.1800 | 681.1400 | 0.5045 | -0.0147 | 0.47% | 1,401.8109 | 105.8% |
| PIEVERSEUSDT | yes |  | 0.0253% | 4.2021 | 4.2023 | 2.1751 | 0.1135 | 0.43% | 9.0486 | 115.3% |
| ZECUSDT | yes | OPEN | 0.0100% | 1,033.7800 | 1,034.5100 | 0.0000 | 0.0000 | 0.50% | 2,057.2736 | 99.0% |
| BTCUSDT | no |  | -0.0022% | 49,079.2400 | 49,106.9000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0014% | 0.0463 | 0.0463 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0015% | 1,613.4900 | 1,614.3700 | - | - | - | - | - |
| NEARUSDT | no |  | -0.0004% | 2.6786 | 2.6800 | - | - | - | - | - |
| SOLUSDT | no |  | -0.0003% | 60.7300 | 60.7400 | - | - | - | - | - |
| SOXLUSDT | no | CLOSE | 0.0028% | 33.5900 | 33.5900 | - | - | - | - | - |
| WLDUSDT | no |  | -0.0473% | 0.2308 | 0.2310 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0002% | 0.7489 | 0.7494 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
