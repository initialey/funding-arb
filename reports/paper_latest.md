# Paper trading status

Run #226 at 2026-11-29 16:54 UTC. Threshold 0.010% per funding interval, signal = mean of last 3 settled rates. Universe: BTCUSDT, ETHUSDT, SOLUSDT, EVAAUSDT, SOXLUSDT, DOGEUSDT, ZECUSDT, QQQUSDT, SOXSUSDT, XRPUSDT.

| metric | value |
|---|---|
| equity | 9,885.58 USDT |
| return since start | -1.14% (83.0 days) |
| annualised | -5.03% |
| realized (closed pairs) | -114.58 USDT |
| funding received this run | 0.2761 USDT |
| open pairs | 1 / 10 |
| free cash | 8,885.42 USDT |
| skipped symbols | 0 |

## Positions & risk

| symbol | held | action | signal | mark | spot | funding accrued | basis MTM | margin ratio | liq. price | liq. distance |
|---|---|---|---|---|---|---|---|---|---|---|
| PIEVERSEUSDT | yes |  | 0.0238% | 3.8014 | 3.7999 | 1.7106 | -0.8007 | 0.54% | 7.2794 | 91.5% |
| BTCUSDT | no |  | 0.0049% | 60,086.1900 | 60,112.2000 | - | - | - | - | - |
| DOGEUSDT | no |  | 0.0043% | 0.0581 | 0.0581 | - | - | - | - | - |
| ETHUSDT | no |  | 0.0019% | 1,664.6700 | 1,665.4400 | - | - | - | - | - |
| EVAAUSDT | no | CLOSE | 0.0032% | 5.2826 | 5.2557 | - | - | - | - | - |
| QQQUSDT | no |  | 0.0000% | 657.1300 | 657.1900 | - | - | - | - | - |
| SOLUSDT | no |  | 0.0019% | 72.1700 | 72.2100 | - | - | - | - | - |
| SOXLUSDT | no |  | 0.0000% | 38.5500 | 38.5700 | - | - | - | - | - |
| SOXSUSDT | no |  | -0.0100% | 50.4200 | 50.3900 | - | - | - | - | - |
| XRPUSDT | no |  | 0.0038% | 0.9477 | 0.9482 | - | - | - | - | - |
| ZECUSDT | no |  | 0.0074% | 737.6800 | 738.0200 | - | - | - | - | - |

![equity](paper_equity.png)

_Margin ratio = maintenance margin / (margin + unrealized) on the isolated perp short; ≥100% means liquidation. Liq. distance = how far mark must rise before liquidation._
