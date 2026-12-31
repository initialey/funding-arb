# Paper trading status

Run #291 at 2026-12-31 06:03 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, SOXLUSDT, XRPUSDT, NEARUSDT, MUUSDT, DOGEUSDT, ANTUSDT.

| metric | value |
|---|---|
| equity | 9,815.29 USDT |
| return since start | -1.85% (114.5 days) |
| annualised | -5.89% |
| realized (closed pairs) | -183.53 USDT |
| funding received this run | 0.1973 USDT |
| open pairs | 3 / 10 |
| free cash | 6,816.47 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| MUUSDT | yes |  | 0.0150% | 699.0100 | 699.0100 | 0.1521 | 0.0141 | 0.49% | 1,401.8109 | 100.5% |
| PIEVERSEUSDT | yes |  | 0.0506% | 4.2242 | 4.2174 | 1.5640 | -0.6559 | 0.43% | 9.0486 | 114.2% |
| ZECUSDT | yes | OPEN | 0.0100% | 1,043.1400 | 1,043.8000 | 0.0000 | 0.0000 | 0.50% | 2,075.9005 | 99.0% |
| ANTUSDT | no |  | 0.0000% | 155.2700 | 155.2700 | - | - | - | - | - |
| BTCUSDT | no |  | 0.0006% | 51,359.0800 | 51,382.5000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0022% | 0.0482 | 0.0483 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0020% | 1,652.6800 | 1,653.3800 | - | - | - | - | - |
| NEARUSDT | no | CLOSE | 0.0062% | 2.6170 | 2.6180 | - | - | - | - | - |
| SOLUSDT | no | CLOSE | 0.0079% | 61.3500 | 61.3800 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0014% | 35.3600 | 35.3600 | - | - | - | - | - |
| XRPUSDT | no | CLOSE | 0.0075% | 0.7687 | 0.7690 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
