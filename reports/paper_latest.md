# Paper trading status

Run #258 at 2026-12-19 04:58 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, SOXLUSDT, XRPUSDT, MUUSDT, DOGEUSDT, ANTUSDT, NEARUSDT.

| metric | value |
|---|---|
| equity | 9,826.40 USDT |
| return since start | -1.74% (102.5 days) |
| annualised | -6.18% |
| realized (closed pairs) | -172.85 USDT |
| funding received this run | 0.0000 USDT |
| open pairs | 1 / 10 |
| free cash | 8,827.15 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| ZECUSDT | yes | OPEN | 0.0100% | 679.8400 | 680.1600 | 0.0000 | 0.0000 | 0.50% | 1,352.9154 | 99.0% |
| ANTUSDT | no |  | 0.0000% | 154.7600 | 154.8000 | - | - | - | - | - |
| BTCUSDT | no |  | 0.0062% | 46,925.7600 | 46,944.4000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0071% | 0.0493 | 0.0493 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0036% | 1,557.5700 | 1,558.2100 | - | - | - | - | - |
| MUUSDT | no |  | 0.0012% | 806.6100 | 806.6100 | - | - | - | - | - |
| NEARUSDT | no |  | 0.0046% | 2.4374 | 2.4380 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0051% | 59.7400 | 59.7600 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 44.9100 | 44.9100 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0067% | 0.7910 | 0.7914 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
