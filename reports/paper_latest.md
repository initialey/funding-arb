# Paper trading status

Run #287 at 2026-12-29 16:28 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, ZECUSDT, SOXLUSDT, XRPUSDT, UNIUSDT, NEARUSDT, MUUSDT, DOGEUSDT.

| metric | value |
|---|---|
| equity | 9,819.01 USDT |
| return since start | -1.81% (112.9 days) |
| annualised | -5.85% |
| realized (closed pairs) | -178.28 USDT |
| funding received this run | 0.3406 USDT |
| open pairs | 3 / 10 |
| free cash | 6,821.72 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| BNBUSDT | yes |  | 0.0100% | 458.3000 | 458.4000 | 0.2922 | 0.0545 | 0.47% | 938.4080 | 104.8% |
| NEARUSDT | yes | OPEN | 0.0100% | 2.2583 | 2.2580 | 0.0000 | 0.0000 | 0.50% | 4.4941 | 99.0% |
| PIEVERSEUSDT | yes |  | 0.0181% | 4.9869 | 4.9731 | 0.5983 | -1.4093 | 0.61% | 9.0486 | 81.4% |
| BTCUSDT | no |  | 0.0011% | 48,131.7500 | 48,154.1000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0042% | 0.0460 | 0.0461 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0031% | 1,542.5100 | 1,543.1500 | - | - | - | - | - |
| MUUSDT | no |  | 0.0027% | 729.5600 | 729.7800 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0068% | 59.5800 | 59.6000 | - | - | - | - | - |
| SOXLUSDT | no |  | -0.0110% | 37.9100 | 37.9100 | - | - | - | - | - |
| UNIUSDT | no |  | 0.0052% | 4.6270 | 4.6290 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0017% | 0.7496 | 0.7498 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0075% | 870.1000 | 870.2800 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
