# Paper trading status

Run #288 at 2026-12-30 06:04 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, SOXLUSDT, XRPUSDT, MUUSDT, NEARUSDT, DOGEUSDT, ANTUSDT.

| metric | value |
|---|---|
| equity | 9,819.91 USDT |
| return since start | -1.80% (113.5 days) |
| annualised | -5.79% |
| realized (closed pairs) | -178.28 USDT |
| funding received this run | 0.3237 USDT |
| open pairs | 3 / 10 |
| free cash | 6,821.72 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| BNBUSDT | yes |  | 0.0100% | 460.8000 | 461.0000 | 0.3410 | 0.1602 | 0.48% | 938.4080 | 103.6% |
| NEARUSDT | yes |  | 0.0100% | 2.3165 | 2.3160 | 0.0513 | -0.0426 | 0.53% | 4.4941 | 94.0% |
| PIEVERSEUSDT | yes |  | 0.0294% | 4.6491 | 4.6400 | 0.8219 | -0.8997 | 0.52% | 9.0486 | 94.6% |
| ANTUSDT | no |  | 0.0000% | 152.7200 | 152.7100 | - | - | - | - | - |
| BTCUSDT | no |  | -0.0003% | 48,726.2000 | 48,752.2000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0027% | 0.0468 | 0.0468 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0026% | 1,576.5600 | 1,577.0000 | - | - | - | - | - |
| MUUSDT | no |  | 0.0096% | 718.8200 | 718.8500 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0095% | 60.2300 | 60.2500 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 38.2800 | 38.3100 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0061% | 0.7573 | 0.7576 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0023% | 940.4000 | 940.7500 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
