# Paper trading status

Run #228 at 2026-11-30 21:18 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, SOXLUSDT, EVAAUSDT, DOGEUSDT, ZECUSDT, QQQUSDT, SKHYUSDT, SOXSUSDT.

| metric | value |
|---|---|
| equity | 9,881.68 USDT |
| return since start | -1.18% (84.1 days) |
| annualised | -5.13% |
| realized (closed pairs) | -115.58 USDT |
| funding received this run | 0.6908 USDT |
| open pairs | 3 / 10 |
| free cash | 6,884.42 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| EVAAUSDT | yes |  | 0.0824% | 17.4550 | 17.3341 | 0.2439 | -3.0262 | 3.03% | 20.2360 | 15.9% |
| PIEVERSEUSDT | yes |  | 0.0762% | 3.6774 | 3.6756 | 2.9962 | -0.8223 | 0.51% | 7.2794 | 97.9% |
| SKHYUSDT | yes |  | 0.0382% | 127.8600 | 127.8800 | 0.0000 | 0.1188 | 0.51% | 252.1393 | 97.2% |
| BTCUSDT | no |  | 0.0066% | 58,686.0800 | 58,716.7000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0033% | 0.0580 | 0.0580 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0064% | 1,637.8200 | 1,638.7000 | - | - | - | - | - |
| QQQUSDT | no |  | 0.0000% | 659.1100 | 659.1800 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0027% | 70.9900 | 71.0300 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 39.5200 | 39.5400 | - | - | - | - | - |
| SOXSUSDT | no |  | -0.0031% | 49.0700 | 49.0500 | - | - | - | - | - |
| ZECUSDT | no | CLOSE | 0.0091% | 777.6900 | 778.5200 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
