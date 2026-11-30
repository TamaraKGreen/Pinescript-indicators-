# VIX and Volatility study: Pine Script indicators

Pine v6 indicators built from the VIX and volatility study (nq-futures-stats-research repo, folder
`Vix and Volatility study`). All statistics are computed live in TradingView from daily data pulled with
`request.security()`; nothing is hard-coded.

| Script | What it does |
|---|---|
| `Volatility Dashboard (Fear Gauge).txt` | Live fear-gauge table (VIX/VIX3M, VIX9D/VIX, VIX1D/VIX, VIX3M/VIX6M, VIX/VX1, VX1/VX2, contango, SkewDex/VIX, SkewDex/VOLI, TailDex/SkewDex, VXN/VIX, S5FD, VolDex IV rank/percentile, VIX z-score, stress-flag count), a selectable pane series with signal markers, and forward-return stats per signal from the chart symbol's full daily history. |
| `Expected Volatility (VIX-VIX3M regime-adjusted).txt` | Updated version of `Expected Volatility .txt` (root folder, left unchanged): VXN automatically on NQ, zones scaled by VIX/VIX3M (fitted live; classic and "both" modes available), live zone hit rates by regime, New York session time. |
| `IB Volatility Regime with live stats.txt` | Initial balance sized against the implied move, regime from stress flags, odds and extension hit rates (0.5x-2x IB) from matching past sessions rebuilt from 30-min (or 15-min) bars. |

Paste a script into TradingView's Pine Editor and add it to the chart. The VIX futures rows need `CBOE:VX1!` /
`CBOE:VX2!` data on your account.
