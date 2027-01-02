# Paper trading status

Run #295 at 2027-01-02 05:55 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, NEARUSDT, XRPUSDT, DOGEUSDT, SUIUSDT, LINKUSDT, UNIUSDT.

| metric | value |
|---|---|
| equity | 9,812.75 USDT |
| return since start | -1.87% (116.5 days) |
| annualised | -5.87% |
| realized (closed pairs) | -189.67 USDT |
| funding received this run | 0.1003 USDT |
| open pairs | 1 / 10 |
| free cash | 8,810.33 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| PIEVERSEUSDT | yes |  | 0.0199% | 4.3169 | 4.3244 | 2.2426 | 0.9189 | 0.45% | 9.0486 | 109.6% |
| BTCUSDT | no |  | -0.0016% | 46,962.4900 | 46,979.1000 | - | - | - | - | - |
| DOGEUSDT | no |  | -0.0007% | 0.0438 | 0.0439 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0010% | 1,527.6700 | 1,528.8700 | - | - | - | - | - |
| LINKUSDT | no |  | -0.0025% | 7.1040 | 7.1100 | - | - | - | - | - |
| MUUSDT | no | CLOSE | 0.0034% | 663.4700 | 663.3000 | - | - | - | - | - |
| NEARUSDT | no |  | -0.0014% | 2.4642 | 2.4640 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0008% | 57.5200 | 57.5200 | - | - | - | - | - |
| SUIUSDT | no |  | 0.0002% | 0.5228 | 0.5231 | - | - | - | - | - |
| UNIUSDT | no |  | -0.0002% | 4.5210 | 4.5220 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0013% | 0.7197 | 0.7203 | - | - | - | - | - |
| ZECUSDT | no | CLOSE | 0.0092% | 908.4100 | 908.4000 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
