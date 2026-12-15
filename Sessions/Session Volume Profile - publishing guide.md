# Session Volume Profile + Naked POC Stats: publishing guide

## Before you publish

- **Title.** Use "Session Volume Profile + Naked POC Stats". TradingView already has a built-in indicator called
  "Session Volume Profile".
- **Header comments.** Lines 7-8 and 15 of the script mention folders in a private repo. Reword or delete them.
- **Chart screenshot.**
  - NQ1! or MNQ1! on 5 minutes, with only this indicator on the chart.
  - At least one naked POC line and the table should be visible.
- **Description.** Paste the plain text below into the description box. It uses no links and makes no claims of
  profit.

## Description (plain text)

```
SESSION VOLUME PROFILE + NAKED POC STATS

Volume profiles for each trading session (Asia, London, NY AM, NY PM), split into aggressive buyers and sellers, with every session's point of control (POC) tracked until price trades back through it. A statistics table shows how often naked POCs actually get revisited, measured live on your own chart.

Built for NQ / MNQ futures, but the profiles, POC tracking and chart statistics work on any instrument with volume data.


WHAT IS A NAKED POC?

The point of control (POC) is the price where the most volume traded during a session: the widest row of the volume profile.

Once the session is over, price either trades at that level again or it doesn't. Until it does, the POC is called "naked" (also known as a virgin or untested POC). Many traders watch naked POCs as levels price is likely to come back to.

This indicator draws every naked POC as a line that runs to the right until price touches it. It also keeps score of how often, and how quickly, that really happens.


QUICK START

1. Open an NQ or MNQ chart on 1 to 5 minutes.
2. Add the indicator. The last 5 days of session profiles appear, with naked POC lines running to the right edge.
3. Read the table in the top right. Nearest naked POCs are listed first, then how often POCs have been revisited on this chart.
4. Optional: change the number of days, the colours, or switch the profile between "Buy / Sell" and "Total" in the settings.


WHAT THE INDICATOR DOES

- Draws a volume profile for each session of the last N days (default 5). Sessions are in New York time: Asia 19:00-02:00, London 02:00-08:00, NY AM 08:00-12:00 and NY PM 12:00-17:00. The session in progress is redrawn on every tick.
- Splits each price row into aggressive buy volume (teal) and aggressive sell volume (red). The full length of a row is its total volume. Alternatively, shows a single-colour "Total" profile with the value area highlighted.
- Marks each session's POC and its 70% value area (VAH and VAL).
- Tracks every session POC once its session ends:
  - while untouched, a dashed line runs to the right edge with a "naked" label;
  - when price trades through it, the line stops at that bar, turns dotted and is labelled "hit".
- Counts, for every POC, whether it was revisited within the next session, the next trading day and 5 trading days. Results are broken down by session and by distance.


READING THE CHART

- Box: the session's high-low range, in the session's colour.
- Profile: drawn from the start of the session. In Buy / Sell mode, teal = aggressive buyers and red = aggressive sellers at that price.
- Label above each profile: session name, total volume, buy share of volume, and the POC price.
  - "(live)" = the session in progress.
  - "est." = some bars had no footprint data (see Volume data below).
- Solid line across the profile: POC. Dotted lines: value area high and low.
- Dashed line to the right edge, e.g. "NY AM POC 12/02 · naked": a POC not yet revisited.
- Dotted line ending mid-chart, e.g. "London POC 12/03 · hit": a POC that was revisited, ending at the bar that touched it. These are only kept for the days on screen.


READING THE TABLE

The table has three blocks.

1) NAKED POCs: the untouched POCs nearest to the current price.
- POC: the session it came from and the date.
- Price: the POC level.
- Away: distance from the current price in points and %. Teal = the POC is above price, red = below.
- Age: how long it has been naked, in sessions (under one day) or trading days.
- Odds: the share of POCs at that distance that were revisited during the next session · by the end of the next trading day, in NQ research covering 2020-2025.
  Example: "67% · 85%" means about two in three POCs that far away were hit in the next session, and about 85% by the end of the next day.
  The odds are for a fresh POC. A POC that has already survived a full day is less likely to be hit (see What the statistics measure).

2) FILL RATE · THIS CHART: one row per session (where the POC came from).
- Next sess / Next day / 5 days: the share of that session's POCs revisited within each window, counted on the bars loaded on your chart.
- n: how many POCs were counted.
  Example: London 81% / 87% / 93%, n 75 means 61 of 75 London POCs were hit before the next session ended.

3) BY DISTANCE · THIS CHART: the same windows, with POCs grouped by how far they were from price when their session ended: under 0.1%, 0.1-0.25%, 0.25-0.5%, 0.5-1%, over 1%.
- This is usually the most useful block. Distance matters far more than which session a POC came from.
- Hover over it to see the NQ research figures for comparison.
- Rows with a small n (often the over-1% row) jump around. Treat them as rough.


WHAT THE STATISTICS MEASURE

- Touch: any bar whose high-low range includes the POC price. A wick through it counts.
- Windows are counted in sessions, so weekends and holidays don't count:
  - Next session: from the end of the POC's session until the end of the following session. This includes the 17:00-19:00 gap after NY PM.
  - Next day: within the next 4 sessions.
  - 5 days: within the next 20 sessions.
- A POC only counts towards a window once that window is settled: either it was hit, or the window passed without a hit. Recent POCs therefore don't drag the rates down.
- Distance: from the POC to the first price after its session ended, as a % of price.
  - When sessions run back to back (Asia > London > NY AM > NY PM), that price is the next session's open.
  - After NY PM, it is the 18:00 reopen.
- POCs are tracked for every session, including ones you hide. Hidden sessions just aren't drawn.
- All counts are made on closed bars only.

The research behind the Odds column: NQ 1-minute data, adjusted for contract rolls, January 2020 to July 2025 (5,484 session POCs). It was checked on a separate later period, July 2025 to November 2026 (1,383 POCs), which matched within a few percentage points. Two findings matter for how to use naked POCs:
- They are not magnets. Revisit rates are the same as a random walk gives for a level at the same distance. POCs get revisited because they tend to sit close to price, not because they pull it.
- There is no bounce edge on the first touch. Price moved 0.1% back the way it came before moving 0.1% through the POC about 56% of the time. The midpoint of the session's range, a level with no volume meaning, does exactly the same.
- Also, a POC that survives its first full day untouched is hit on day 2 about 24% of the time, on day 3 about 20%, and after that roughly 5-12% a day.

So read naked POCs as a map of where price is likely to travel, and how likely that is given distance and age. On their own they are not a reason to fade or enter.


INPUTS AND HOW TO CONFIGURE THEM

Trading Sessions
- Show / name / colour for Asia, London, NY AM and NY PM. Untick a session to hide its profiles, lines and table rows. Its POCs are still counted in the statistics. Renaming changes the labels and the table.
- Session boxes: show or hide the high-low box. Box transparency: higher = fainter.

Profile
- Days to show (1-10, default 5): how many trading days of profiles to keep. A day starts with Asia at 19:00.
- Profile: "Buy / Sell" (default) shows aggressive buyers and sellers. "Total" shows one profile in the session colour with the value area brighter. Use Total if you don't have footprint data (see below).
- Buy / Sell colours.
- Rows per session (10-150, default 40): more rows = finer profile. This only changes the drawing, not the POC or statistics.
- Profile width (% of session, default 35): how far the widest row extends across the session.
- Row size for POC / VA in ticks (default 4 = 1 point on NQ): the resolution the POC and value area are calculated at. Leave it at 4 on NQ to match the research. Raise it for instruments with very small ticks.
- Value area % (default 70).
- Value area / outside value area transparency: Total mode only.

Levels
- POC and VAH / VAL: show the lines across each profile, and their colours.
- Session volume label: the text above each profile. Label size applies to all labels.

Naked POCs
- Naked POC lines: show or hide the tracking lines. The statistics are counted either way.
- Session colour: lines and labels take the colour of the session the POC came from. Untick it to use the single colour next to it.
- Line width (1-4).
- Track for (days) (5-20, default 10): how long an untouched POC stays on the chart and in the table before it is dropped. It needs at least 5 so the 5-day statistics can be settled.
- Labels: the "naked" labels at the right edge and the "hit" labels where POCs were touched.
- Keep revisited POC lines + labels: keep the dotted "hit" lines for the days on screen. Untick for a cleaner chart showing only naked POCs.

Statistics Table
- Show table, position, text size.
- Naked POCs listed (1-15, default 6): how many of the nearest naked POCs to list.
- Fill rates on this chart: the per-session block.
- Fill rates by distance on this chart: the distance block.


VOLUME DATA: PREMIUM AND OTHER PLANS

- The buy / sell volume at each price comes from TradingView's footprint data (request.footprint). Footprint data is a Premium / Ultimate plan feature.
- Where footprint data isn't available, the indicator estimates. This happens on plans without footprint access, and on bars older than TradingView keeps footprint history for.
  - Each bar's volume is spread evenly across its high-low range.
  - In Buy / Sell mode, the whole bar is given to buyers if it closed up, or to sellers if it closed down.
  - Sessions built this way are marked "est." on their label.
- What still works on the estimate: the total-volume profile, POC, value area, naked POC tracking and all the statistics. The research behind the Odds column was built with this same estimate.
- What doesn't: the buy / sell split becomes a guess from candle colour. Switch the Profile input to "Total" if you don't have footprint data.
- Even with footprint data, treat the buy / sell split as a rough lean. Checked against a second NQ data feed, TradingView's total volume agreed within about 2%, but its daily buy-minus-sell difference only correlated about 0.6.


LIMITS

- Drawing limits: TradingView allows each script 100 polylines, 100 boxes, 500 lines and 500 labels. Each session profile uses 2 polylines, 1 box, 3 lines and 1 label. That is why Days to show stops at 10: 40 sessions use 80 polylines, plus the live one. Naked POC lines are limited by Track for (days). Revisited lines are removed once their day scrolls out of the shown days.
- Chart history: profiles are only drawn for the last N days, but the statistics use every bar loaded on the chart. How much that is depends on the timeframe and your plan's bar limit. On a 5-minute chart that is typically a couple of months, around 75 sessions per session type. For a bigger sample, use a 15-minute or 1-hour chart. The profiles are coarser there, but the statistics cover far more history.
- Footprint history: TradingView keeps footprint data for a limited time. At the time of writing that was about 4 weeks on 1-minute charts, about 6 weeks on 5-minute charts, and years on 1-hour charts. Older bars use the estimate.
- Timeframe: intraday charts of 1 hour or less. On higher timeframes the table shows a message instead.
- Bar close: new profiles, POC hits and the statistics are processed when a bar closes. A touch inside the current bar is counted when that bar closes. The live session's profile updates on every tick.
- Contract rolls: continuous futures charts (NQ1!) jump at each quarterly roll. POCs from before a roll are off by the size of that jump unless back-adjustment is turned on in the chart settings.
- Sessions are fixed to the New York times above and assume a futures trading day. 17:00-19:00 belongs to no session.
- The Odds column comes from NQ research. On other markets, rely on the "this chart" blocks instead.


DISCLAIMER

For education and research. The statistics describe what happened historically and are not a forecast or a recommendation to trade. Past behaviour does not guarantee future results.
```
