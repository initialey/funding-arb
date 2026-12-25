# Paper trading status

Run #276 at 2026-12-25 15:39 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, XRPUSDT, NEARUSDT, DOGEUSDT, SOXLUSDT, BNBUSDT, SUIUSDT.

| metric | value |
|---|---|
| equity | 9,822.38 USDT |
| return since start | -1.78% (108.9 days) |
| annualised | -5.95% |
| realized (closed pairs) | -177.07 USDT |
| funding received this run | 0.0492 USDT |
| open pairs | 1 / 10 |
| free cash | 8,822.93 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| ZECUSDT | yes |  | 0.0100% | 798.0600 | 798.2800 | 0.0492 | 0.1537 | 0.48% | 1,614.9254 | 102.4% |
| BNBUSDT | no |  | -0.0043% | 464.3500 | 464.5000 | - | - | - | - | - |
| BTCUSDT | no |  | 0.0025% | 49,290.6300 | 49,321.1000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0080% | 0.0499 | 0.0500 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0015% | 1,568.6100 | 1,569.7100 | - | - | - | - | - |
| NEARUSDT | no |  | 0.0025% | 2.2156 | 2.2170 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0077% | 60.9200 | 60.9500 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 37.8500 | 37.8400 | - | - | - | - | - |
| SUIUSDT | no |  | 0.0027% | 0.5815 | 0.5816 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0079% | 0.8096 | 0.8100 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
