# Market Health Dashboard: publishing guide

Script: `Market Health Dashboard.txt`.

## Before you publish

- Title: **Market Health Dashboard**, which matches the `indicator()` title. Don't add "PRO", "Ultimate", emojis or
  capitals. Publish as **open source**.
- Category: **Breadth indicators**. Suggested tags: market breadth, advance decline, TICK, VOLD, McClellan,
  put call ratio, NQ, ES, gold, crude oil.
- Preview chart: NQ1! (or MNQ1!) on 5 minutes, **during cash hours** (09:30-16:00 New York), so the intraday section
  shows live values. Use the **Full** layout and the White theme. Only this indicator on the chart: remove other
  indicators, empty panes and drawings. The symbol, timeframe and script name should be visible.
- Check before pressing Publish: load it fresh on NQ, ES, GC and CL and confirm every row shows a value (no "—").
  Some breadth symbols may need a data plan that includes them. The description says so.
- Data: all requests are daily (`"D"`) or the chart's own timeframe, with the default `lookahead_off`. The table is
  drawn on the last bar only, so nothing on the chart repaints. During the day the daily values are the developing
  session's, so the 1D column and the ranks move until the close. The description says this.
- No links, website names, social handles or mentions of other scripts or authors. The idea and the code are your own,
  so no credits are needed.
- For later changes use **Update** on the same publication, with release notes.

## Description (paste as plain text)

```
Market Health Dashboard

SUMMARY

Market Health Dashboard sums up, in one table, how healthy the backdrop is for the market on your chart: Nasdaq-100 (NQ), S&P 500 (ES), gold or crude oil.

For stock index futures it reads market breadth: how many stocks are taking part in a move, and how volume and new highs are spreading across the market. For gold and oil it reads the main drivers around them: the dollar, real yields, related markets and the futures curve.

Every metric is ranked against its own last year, so the table adapts to each market's regime instead of using fixed thresholds. The ranks are combined into one health score with a trend and a divergence check. For NQ and ES a second section shows the intraday internals (TICK, up-down volume, advance-decline and TRIN) for the cash session.

Everything is pulled live with request.security(). Nothing is hard-coded.

It is a descriptive tool. It gives no buy or sell signals and has no alerts. Use it as context for your own analysis.


WHAT MAKES IT DIFFERENT

- One table for four markets. It picks the right data set from the chart symbol (NQ / MNQ / QQQ, ES / MES / SPY, GC / MGC / GLD, CL / MCL / USO), or you choose one.
- Percentile ranks instead of fixed levels. "40% of stocks above their 50-day average" means something different in a bull market and after a sell-off. Each value is compared with the last 252 sessions of the same metric.
- Breadth is ranked by its level. Drivers are ranked by their 20-day change, because for the dollar, yields and ratios the direction matters more than the level.
- A single health score with its trend and a price-versus-health divergence check, so the higher-timeframe backdrop can be read at a glance.
- Intraday internals are summarised for the session: highs, lows, averages, a 30-minute trend and TICK extremes.
- Three layouts, from a full table to a two-line badge.


QUICK START

1. Open NQ1!, ES1!, GC1! or CL1! (or the micro contracts) on any timeframe. Intraday charts of 1-15 minutes also show the intraday section for NQ and ES.
2. Add the indicator. It detects the market by itself.
3. Read the HEALTH SCORE line first, then the rows underneath to see what drives it.


THE HIGHER-TIMEFRAME SECTION (DAILY DATA)

Each row shows:
- VALUE: the latest daily value (during the session, today's developing value).
- 1D / 5D / 20D: the change over the last 1, 5 and 20 sessions. Green = a change that is healthy for the market, red = unhealthy. For the dollar and real yields, a fall is green for gold and oil.
- 1Y RANK: where the value sits among the last 252 sessions (100 = highest, 0 = lowest). A * means the row is ranked by its 20-session change instead of its level.
- READ: the rank turned so that higher = healthier. Strong (80 or more), Firm (60-80), Neutral (40-60), Soft (20-40), Weak (below 20).

NQ and ES rows (Nasdaq-100 and Nasdaq data for NQ, S&P 500 and NYSE data for ES)
- % of stocks above their 5, 20, 50 and 200-day average. Short averages show the last days, the 200-day shows the long-term trend of the average stock.
- Advance-decline, 5-day average: rising stocks minus falling stocks each day.
- McClellan oscillator: the 19-day minus the 39-day exponential average of advance-decline. Above zero, breadth momentum is positive.
- Up-down volume, 5-day average: volume in rising stocks minus volume in falling stocks.
- New highs minus new lows, 10-day average.
- Equity put/call ratio, 5-day average. Context only, not scored. A high ratio means a lot of protection is being bought (shown as "Fear high"), a low ratio means little is ("Complacent"). Both extremes are often read as contrarian.

Gold rows
- US dollar index (DXY), ranked by its 20-day change. A falling dollar is healthy for gold.
- US 10-year real yield (inflation-protected Treasury yield), ranked by its 20-day change. Falling real yields are healthy for gold. This series is published once a day with a one-day delay.
- Gold miners / gold ratio (GDX / GC). Miners outperforming gold shows confirmation from equities.
- Silver / gold ratio. Silver outperforming gold often goes with broad precious-metals strength.
- Gold volatility index (GVZ). Context only.

Oil rows
- Curve: front month minus second month (CL1 - CL2). Above zero (backwardation) means prompt oil is in demand. Below zero (contango) means supply is plentiful.
- Gasoline crack: gasoline futures x 42 minus crude, in dollars per barrel. A wide margin means refiners are keen to buy crude.
- Energy stocks (XLE), ranked by its 20-day change.
- US dollar index (DXY), ranked by its 20-day change.
- Oil volatility index (OVX). Context only.


THE HEALTH SCORE

HEALTH SCORE = the average of the scored rows' READ ranks, from 0 to 100.
- HEALTHY: 60 or more. MIXED: 40-60. WEAK: 40 or less.
- Improving / deteriorating / steady: the change in the score over the last 5 sessions (at least 5 points either way).
- Higher-timeframe backdrop: supportive, neutral or a headwind. Intraday traders can use it as the bias behind their own setups.
- ⚠ Divergence: shown when price rose over the last 5 sessions while the score fell by 5 or more, or the other way round. A rally that fewer and fewer stocks take part in is a common example.

Put/call and the volatility indices are not part of the score.


THE INTRADAY SECTION (NQ AND ES, CASH SESSION)

Shown on intraday charts. It resets at 09:30 New York and keeps the last session's values after 16:00, marked "(last session)".
- TICK (Nasdaq TICK for NQ, NYSE TICK for ES): stocks ticking up minus stocks ticking down. NOW, session HIGH and LOW, the average of the last 30 minutes, the session average, and how many bars reached an extreme (▲ at or above +1000 NYSE / +600 Nasdaq, ▼ at or below the negative). READ: Buyers when the session average is +100 or more, Sellers at -100 or less, otherwise Balanced.
- Up-down volume and advance-decline: NOW, session HIGH and LOW, and the change over the last 30 minutes. READ: "Buying, rising", "Buying, fading", "Selling, rising" or "Selling, fading".
- TRIN (Arms index): below 1 means volume favours rising stocks. READ: Buyers below 0.9, Sellers above 1.1, otherwise Balanced.


LAYOUTS (SETTINGS > 3 · TABLE)

- Full: every column and section.
- Compact: metric, value, the 5-day change and the read, with the score in the header. The intraday section shows now, session detail and the read.
- Score only: the score, the backdrop and any divergence warning. Small enough for an execution chart.


SETTINGS

1 · Market
- Market: Auto, NQ, ES, Gold or Oil.
- Change lookbacks: 1, 5 and 20 sessions. The middle one also sets the score trend and the divergence check.
- Rank lookback: 252 sessions.
- Averages: 5 sessions for advance-decline, up-down volume and put/call. 10 for new highs minus new lows.

2 · Intraday internals
- Show / hide, TICK extreme levels (NYSE 1000, Nasdaq 600), the TICK average for a buyer or seller lean (100), and the trend window (30 minutes).

3 · Table
- Layout, position, text size, White or Dark theme, and each section on or off.


GOOD TO KNOW

- During the session the daily values are today's developing values, so the 1D column, ranks and score move until the close. The score and trend use the same daily data on every timeframe.
- If a cell shows "—", that symbol is not available on your data plan or has too little history.
- The McClellan oscillator here is calculated from net advances (not the ratio-adjusted version).
- Breadth and drivers describe conditions. Markets can rise on weak breadth and fall on strong breadth for long stretches. Past behaviour does not guarantee future results.

This script is for education and research. It is not financial advice.
```
