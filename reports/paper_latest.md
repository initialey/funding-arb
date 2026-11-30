# Paper trading status

Run #227 at 2026-11-30 08:00 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, EVAAUSDT, SOXLUSDT, DOGEUSDT, ZECUSDT, QQQUSDT, SKHYUSDT, SOXSUSDT.

| metric | value |
|---|---|
| equity | 9,883.08 USDT |
| return since start | -1.17% (83.6 days) |
| annualised | -5.11% |
| realized (closed pairs) | -114.58 USDT |
| funding received this run | 0.8767 USDT |
| open pairs | 4 / 10 |
| free cash | 5,885.42 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| EVAAUSDT | yes | OPEN | 0.0763% | 10.1686 | 10.1339 | 0.0000 | 0.0000 | 0.50% | 20.2360 | 99.0% |
| PIEVERSEUSDT | yes |  | 0.0594% | 4.3552 | 4.3461 | 2.5873 | -1.9252 | 0.74% | 7.2794 | 67.1% |
| SKHYUSDT | yes | OPEN | 0.0818% | 126.7000 | 126.6900 | 0.0000 | 0.0000 | 0.50% | 252.1393 | 99.0% |
| ZECUSDT | yes | OPEN | 0.0100% | 758.2000 | 758.3000 | 0.0000 | 0.0000 | 0.50% | 1,508.8557 | 99.0% |
| BTCUSDT | no |  | 0.0072% | 59,703.6300 | 59,725.3000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0051% | 0.0579 | 0.0580 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0049% | 1,664.3200 | 1,665.2500 | - | - | - | - | - |
| QQQUSDT | no |  | 0.0000% | 659.6200 | 659.6100 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0016% | 71.7600 | 71.8000 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 39.6500 | 39.6400 | - | - | - | - | - |
| SOXSUSDT | no |  | -0.0100% | 49.0100 | 49.0300 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
