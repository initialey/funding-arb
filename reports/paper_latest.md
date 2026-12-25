# Paper trading status

Run #275 at 2026-12-25 05:48 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, XRPUSDT, SOXLUSDT, ANTUSDT, DOGEUSDT, NEARUSDT, SUIUSDT.

| metric | value |
|---|---|
| equity | 9,822.18 USDT |
| return since start | -1.78% (108.5 days) |
| annualised | -5.98% |
| realized (closed pairs) | -177.07 USDT |
| funding received this run | 0.0165 USDT |
| open pairs | 1 / 10 |
| free cash | 8,822.93 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| ZECUSDT | yes | OPEN | 0.0100% | 811.5000 | 811.4700 | 0.0000 | 0.0000 | 0.50% | 1,614.9254 | 99.0% |
| ANTUSDT | no |  | -0.0023% | 157.3100 | 157.3100 | - | - | - | - | - |
| BTCUSDT | no |  | 0.0064% | 49,718.9000 | 49,741.9000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0091% | 0.0505 | 0.0505 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0048% | 1,574.5900 | 1,575.3700 | - | - | - | - | - |
| NEARUSDT | no |  | 0.0010% | 2.2751 | 2.2760 | - | - | - | - | - |
| SOLUSDT | no | CLOSE | 0.0077% | 61.6700 | 61.6800 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 38.4700 | 38.4800 | - | - | - | - | - |
| SUIUSDT | no |  | 0.0039% | 0.5894 | 0.5896 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0082% | 0.8168 | 0.8173 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
