# Paper trading status

Run #259 at 2026-12-19 14:02 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, XRPUSDT, DOGEUSDT, ANTUSDT, MUUSDT, SOXLUSDT, NEARUSDT.

| metric | value |
|---|---|
| equity | 9,825.38 USDT |
| return since start | -1.75% (102.8 days) |
| annualised | -6.20% |
| realized (closed pairs) | -172.85 USDT |
| funding received this run | 0.0493 USDT |
| open pairs | 2 / 10 |
| free cash | 7,827.15 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| NEARUSDT | yes | OPEN | 0.0100% | 2.3858 | 2.3860 | 0.0000 | 0.0000 | 0.50% | 4.7479 | 99.0% |
| ZECUSDT | yes |  | 0.0100% | 670.0600 | 669.9500 | 0.0493 | -0.3127 | 0.49% | 1,352.9154 | 101.9% |
| ANTUSDT | no |  | 0.0000% | 153.4600 | 153.4600 | - | - | - | - | - |
| BTCUSDT | no |  | 0.0078% | 47,305.4200 | 47,326.2000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0071% | 0.0501 | 0.0501 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0073% | 1,566.5400 | 1,567.0500 | - | - | - | - | - |
| MUUSDT | no |  | 0.0002% | 808.9300 | 808.9600 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0075% | 60.3900 | 60.4200 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 44.9900 | 45.0000 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0088% | 0.7946 | 0.7950 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
