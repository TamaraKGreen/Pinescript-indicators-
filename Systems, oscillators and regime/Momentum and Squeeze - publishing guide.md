# Momentum & Squeeze: publishing guide

Script: `Momentum and Squeeze.txt`.

## Before you publish

- Title: **Momentum & Squeeze**, which matches the `indicator()` title. Publish as **open source**.
- Preview chart: only this indicator, no drawings, with the symbol, timeframe and script name visible.
- Check the credits at the end of the description. They were written from memory. If the script this idea started from
  has a known author, thank them too.
- Lookahead: `request.security()` uses `lookahead_on` only for momentum and squeeze, and always with `[1]`, so only
  closed higher timeframe bars are read. Candle opens come from the chart's own bars.
- For later changes use **Update** on the same publication, with release notes.

## Description (paste as plain text)

```
Momentum & Squeeze

SUMMARY

Momentum & Squeeze shows four things in one place: which way momentum is pointing, whether it is building or fading, how compressed volatility is, and whether the higher timeframes agree.

It is a descriptive tool. It gives no buy or sell signals and has no alerts. It is there to add context to your own analysis.

It works on any market and timeframe. Relative volume and VWAP need a market with volume data.


WHAT MAKES IT DIFFERENT

- Squeeze momentum is measured in ATRs (average bar ranges), so its height can be compared across markets and timeframes.
- The squeeze has three levels instead of on or off, and it counts how many bars it has lasted.
- On intraday charts, relative volume compares each bar with the same time of day on previous days. Quiet overnight hours are not judged against the busy open.
- Higher timeframe momentum and squeeze readings use closed bars only, so they do not repaint.


WHAT YOU SEE

1. Ribbon
The True Momentum Oscillator (TMO) and its signal line, on a scale of -100 to 100. It counts how many of the previous opens the current close is above, minus how many it is below, and then smooths the result.
- Green: the TMO is above its signal line.
- Red: the TMO is below its signal line.
- Bright: the gap between the two lines is widening, so momentum is building.
- Dull: the gap is narrowing, so momentum is fading.
The dotted lines at 70 and -70 show where momentum is stretched. Stretched does not mean it is about to reverse.

2. Histogram
Squeeze momentum: a linear regression of how far price is from the middle of its recent range, divided by ATR. Above zero is green and below zero is red. Stronger colour means the bars are growing, paler colour means they are shrinking.

3. Squeeze dots
These show when the Bollinger Bands are inside the Keltner Channels, which means volatility is compressed.
- Grey: no squeeze
- Yellow: wide squeeze
- Orange: normal squeeze
- Dark red: tight squeeze

4. Grey diamond with a number
Marks the bar where a squeeze ended. The number is how many bars it lasted. By default it only appears after a squeeze of at least 5 bars that reached the normal level. It does not suggest a direction.

5. Extra measure strip
The upper of the two lines below the ribbon. Choose one of these:
- Relative volume: darker blue means heavier volume than usual.
- Rate of change: green if price is higher than it was 10 bars ago, red if lower.
- Range filter: the trend after smaller moves are ignored.
- VWAP: green if price is above VWAP, red if below.

6. Higher timeframe strip
The lower line. It shows momentum direction on a higher timeframe, using that timeframe's last closed bar. By default the timeframe is chosen to suit your chart.

7. VWAP
Drawn on the main chart. By default it restarts each day on intraday charts, each month on daily charts and each year on higher timeframes.

8. Range filter line
Optional, and off by default. Turn it on under "Extra measure" in the settings to draw it on the main chart. The line follows price only when price moves further than the filter's range, and stays flat the rest of the time. The range is a smoothed average of the change from one bar to the next, multiplied by 3 by default.


THE TABLES

Status table
- Momentum: up or down, and building or fading.
- Squeeze: the current level and how many bars it has lasted, or how many bars since the last one ended.
- Rel. volume: 1.00x is normal. 1.50x means 50% more volume than usual.
- Rate of change: the percentage move over the last 10 bars.
- Range filter: up or down.
- VWAP: how far price is above or below VWAP.
- Higher timeframe direction: up or down.

Timeframe continuity table
The first row is always your chart's own timeframe. The rows below are higher timeframes: 15m, 1h, 4h, daily and weekly by default. Monthly is available in the settings. Timeframes below your chart's are left out.
- Candle: whether price is above or below the open of that timeframe's current candle.
- Momentum: the ribbon direction on that timeframe.
- Squeeze: the squeeze level on that timeframe.
- All: how many timeframes are up and how many are down.


HOW TO USE IT

1. Start with the continuity table to see whether the timeframes agree or are mixed.
2. Look at the ribbon for the direction of momentum on your chart, and whether it is building or fading.
3. Check the squeeze dots. A long or tight squeeze means price has been unusually quiet. It does not tell you when it will move, or which way.
4. Use the extra measures for context, such as whether a move has more volume than usual.
5. Combine this with your own levels, plan and risk management.

When the readings disagree, that is useful information too. Mixed readings often mean there is no clear momentum.


SETTINGS

- Ribbon: length, smoothing, signal length, and the position of the dotted lines.
- Squeeze: length, Bollinger and Keltner multipliers, release markers, and histogram height.
- Extra measure: which one the strip shows, whether the status table lists all four, their lengths, the VWAP restart period, and the colour and width of the VWAP and range filter lines.
- Higher timeframe direction: automatic or your own choice.
- Timeframe continuity: up to six timeframes.
- Display: colours, strip labels, table positions, table text size, light or dark tables, and whether the tables sit on the main chart or in the indicator pane.

On a dark chart, change the strip label colour, as it is black by default.


REPAINTING

- On the current bar, the ribbon, histogram, squeeze dots, VWAP, range filter and most table values move with price until the bar closes.
- Relative volume updates only when a bar closes, and squeeze release markers appear only on closed bars.
- Higher timeframe momentum and squeeze come from the last closed bar of that timeframe. They do not repaint, but they do lag.
- The Candle column compares the live price with the current candle's open, so it changes as price moves.


LIMITATIONS

- Most of these readings come from price, so they will often agree with each other. Agreement is not independent confirmation.
- Momentum indicators lag price and can change direction often in a sideways market.
- Relative volume needs at least 5 days of history for its time of day comparison. Until then, and on daily charts and above, it compares with the previous 20 bars.
- On markets without volume data, relative volume and VWAP show "No volume data".
- On very low timeframes, the Candle column shows "-" for a higher timeframe if the chart has not loaded back to the start of that candle.


CREDITS

The True Momentum Oscillator concept is credited to Mobius. The volatility squeeze was popularised by John Carter. The range filter is based on the concept published by DonovanWall. The three squeeze levels, ATR scaling, time of day volume comparison and timeframe continuity table have been built around these ideas.


DISCLAIMER

This indicator is for information and education only. It is not financial advice and does not predict future prices. Past behaviour does not guarantee future results. Always do your own research and manage your own risk.
```
