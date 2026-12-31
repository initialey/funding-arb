# Paper trading status

Run #292 at 2026-12-31 16:19 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, SOXLUSDT, XRPUSDT, NEARUSDT, DOGEUSDT, MUUSDT, SUIUSDT.

| metric | value |
|---|---|
| equity | 9,815.58 USDT |
| return since start | -1.84% (114.9 days) |
| annualised | -5.86% |
| realized (closed pairs) | -185.43 USDT |
| funding received this run | 0.5351 USDT |
| open pairs | 2 / 10 |
| free cash | 7,814.57 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| MUUSDT | yes |  | 0.0179% | 684.4200 | 684.7000 | 0.3340 | 0.2125 | 0.47% | 1,401.8109 | 104.8% |
| PIEVERSEUSDT | yes |  | 0.0259% | 4.0966 | 4.0970 | 1.8241 | 0.1332 | 0.41% | 9.0486 | 120.9% |
| BTCUSDT | no |  | 0.0077% | 49,431.1600 | 49,447.5000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0054% | 0.0463 | 0.0463 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0062% | 1,599.1600 | 1,599.4800 | - | - | - | - | - |
| NEARUSDT | no |  | -0.0035% | 2.5490 | 2.5490 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0079% | 59.4800 | 59.5100 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0087% | 33.7000 | 33.7100 | - | - | - | - | - |
| SUIUSDT | no |  | -0.0008% | 0.5457 | 0.5461 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0060% | 0.7415 | 0.7417 | - | - | - | - | - |
| ZECUSDT | no | CLOSE | 0.0098% | 1,008.2300 | 1,007.8000 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
