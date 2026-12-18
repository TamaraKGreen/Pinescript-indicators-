# Ceilings & Floors: publishing guide

Script: `Ceilings and Floors - Volume Profile and Options Levels.txt` (previously "Key Levels: Daily Profile + Options").

## Before you publish

**Title and settings**
- Publish dialog title: **Ceilings & Floors: Volume Profile + Options Levels**. It matches the `indicator()` title and
  is plain ASCII, English, not in capitals, with no promotional words.
- Publish as **open source**. The description explains every calculation, and the House Rules expect that.
- Category: **Volume** (second choice: Volatility). Suggested tags: volume profile, POC, value area, naked POC,
  options, gamma, call wall, put wall, expected move, NQ, ES, gold.

**Chart screenshot (the preview image comes from your chart)**
- NQ1! (or MNQ1!) on 5 minutes, with this script only. Remove every other indicator.
- Delete your own drawings first. The sloped black trend line on your last screenshot must go: the rules allow
  drawings only if they help explain the script.
- Keep the status line visible: symbol, timeframe and the script's name must show. Don't hide it.
- Load the script fresh, then check that the table footer shows the contract count (for example
  "QQQ 261218 · prices of 12-17 · 34 contracts") with no reload warning.
- Zoom out so the drawn profiles, a few levels on each side of price and the table are all visible.

**Description**
- Paste the text in the block below, as it is. It is English first, explains what the script does, how each part is
  calculated, how to use it, what is original, and its limitations.
- No links, handles, website or service names, Discord or Telegram invitations, and no requests for follows or
  payment. Don't name other indicators or vendors.
- No claims that levels "work", hold or predict. The text describes what is drawn and how; keep that if you edit it.
- No credits needed: the code is your own. The Black-Scholes model and the normal-distribution approximation are
  standard public formulas.

**Rules this version already meets**
- No lookahead: the daily `request.security()` calls no longer use `barmerge.lookahead_on`. Sessions are chosen by
  date and a session still trading is never used. (The rules hide scripts that fetch higher-timeframe values with
  lookahead on.)
- Pine Script v6, the current version.
- Nothing is drawn on historical bars, so there is no repainting to disclose. The description does say that today's
  profile and the composite levels change while the day trades, by design.

**After publishing**
- For later changes use **Update** on the same publication, with release notes that describe the change. Don't publish
  a second copy.

## Description (paste as plain text)

```
CEILINGS & FLOORS: VOLUME PROFILE + OPTIONS LEVELS

One clean map of the reference levels around price, from two independent sources: the daily volume profile (where volume actually traded) and the options market (where option positions are concentrated). Every level is drawn as a labelled line, nearby levels are merged so the chart stays readable, and a table lists the nearest levels above price (ceilings) and below it (floors), with the distance to each in points.

Built for NQ / MNQ, ES / MES and GC / MGC futures. It also works on QQQ, SPY, GLD, SPX and NDX charts, and the volume profile part works on any symbol with volume.

The script draws levels and describes where price is relative to them. It does not generate buy or sell signals, and it makes no claim about how price will react at any level.


QUICK START

1. Open an intraday chart, 1 to 15 minutes, of NQ1!, ES1! or GC1! (or the micros). 5 minutes is a good default.
2. Add the indicator and leave the settings at their defaults.
3. Wait a few seconds while it loads about 34 option contracts. The bottom line of the table shows what loaded, for example "QQQ 261218 · prices of 12-17 · 34 contracts".
4. Read the table: the CEILINGS column lists levels above price with the nearest at the bottom (highlighted); the FLOORS column lists levels below price with the nearest at the top (highlighted). The NOW row says whether price is above, inside or below the prior day's value area, and above or below the prior day's POC.
5. Read the rest of this description once, so you know where each level comes from and what it cannot tell you.

Options levels need OPRA options data on your TradingView account. Without it the volume profile part still works and the table shows "options: no prices found".


WHAT YOU SEE ON THE CHART

Colours (all can be changed in the settings):
- Grey lines: volume profile levels (value area highs and lows) and the prior day's high, low, open and close.
- Red lines: every point of control (POC): the prior day's, this week's, this month's, and naked POCs.
- Blue lines: every options level: call walls, put walls, gamma flip, expected move and the heaviest strikes.

Line style shows importance: thick solid lines for the main levels (prior day POC and value area, call and put walls, gamma flip), thin solid lines for the prior day's high and low and the week and month POCs, dashed lines for the rest.

The labels at the right end of each line name the level and give its price. When levels from different sources sit close together they become one line, and the label lists all of them, for example "Put wall 1 (660.0, $940M) + Heavy strike 660.0 (90,441)".

Drawn profiles: the last two completed days and today are drawn as filled volume profiles anchored at each day's first bar. The value area is a lighter grey than the tails, and each day's POC is a red line across that day. Today's profile builds as the day trades.


HOW IT WORKS: THE DAILY VOLUME PROFILE

1. The day. A day is the futures trading day, from the 18:00 New York open to the 17:00 close (on stocks and ETFs, the chart's daily session). Session profiles (Asia, London, New York) are not used.

2. Building the profile. The script reads 1-minute bars inside each chart bar. Each 1-minute bar's volume is spread evenly across the price bins between its high and low. On 1-minute and lower charts the chart's own bars are used. This is an approximation: it does not use tick data, so the profile can differ slightly from tick-based profiles.

3. Bin size. NQ 2.5 points, ES 0.5, GC 0.5; other symbols 10 ticks. You can set your own.

4. POC and value area. The POC is the bin with the most volume. The value area starts at the POC and grows one bin at a time towards whichever neighbouring bin has more volume, until it holds 70% of the day's volume (adjustable). VAH and VAL are the top and bottom of that range.

5. Week and month. The completed days of the current week and month are merged into composite profiles, each with its own POC, VAH and VAL. The previous week (and, if you turn it on, the previous month) is kept as well. The current day joins the composites when it closes.

6. Naked POCs. Each completed day's POC is kept until a later bar trades through it, or until it is older than 20 days (adjustable). The prior day's POC is shown as "PD POC" rather than as a naked POC.


HOW IT WORKS: THE OPTIONS LEVELS

1. Which options. Futures have no liquid daily options on TradingView, so the script reads the options of the matching ETF: QQQ for NQ / MNQ, SPY for ES / MES, GLD for GC / MGC. On QQQ, SPY and GLD charts it uses their own options; on SPX and NDX it uses SPXW and NDXP.

2. Which session. Prices are taken from the underlying's most recent completed regular session. Before 16:15 New York on a trading day that is the previous session, so the levels stay the same for the whole day. After 16:15, at the 18:00 futures open and at weekends, it is the session that just closed.

3. Which expiry. By default, the expiry on the trading day after that session (QQQ and SPY list options for every weekday). GLD uses that week's Friday. You can choose this week's Friday, the monthly (third Friday) or a custom date instead. The script does not know market holidays: if the chosen date is a holiday there are no contracts, so pick a custom date.

4. Which strikes. 16 strikes each side of the underlying's close, 1 point apart (5 for SPX and NDX): out-of-the-money calls above, out-of-the-money puts below, and both at the money. That is about 34 contract requests.

5. Positions. TradingView does not provide open interest for options. Each contract's traded volume over its last 5 sessions (adjustable) stands in for its open positions. This is an estimate: volume does not say how many positions are still open, or who bought and who sold.

6. Implied volatility and gamma. Each contract's implied volatility is solved from its closing price with the Black-Scholes model (interest rate taken as zero, no dividends), with time measured from the session's 16:00 close to 16:00 New York on expiry day. Gamma comes from the same model.

7. Gamma exposure per strike = gamma x volume x 100 x spot² x 1%, in dollars per 1% move. Calls count as positive and puts as negative. This follows the usual assumption that dealers are long the calls and short the puts, which is not always true.

8. The levels:
   - Call walls 1 and 2: the strikes with the largest call gamma exposure.
   - Put walls 1 and 2: the strikes with the largest put gamma exposure.
   - Heaviest strikes: the 3 strikes with the most call plus put volume.
   - Gamma flip: net gamma (calls minus puts) is recalculated at 61 prices across the strike range; the flip is the price where it changes sign, taking the crossing nearest to spot.
   - Expected move: the at-the-money call plus put price, added to and subtracted from the underlying's close.
   Labels show the ETF strike and, for walls, the dollar exposure.

9. Futures conversion. On futures charts every options level is converted from the ETF price to the futures price with the futures / ETF ratio, smoothed over 30 bars where both traded. While the ETF is closed (overnight) the ratio stays at its last value, so the levels do not move with the overnight session.

10. Fixed at chart load. TradingView only lets a script request, on live bars, the contracts it requested when the chart loaded. The session, expiry and strikes are therefore fixed when the chart loads. If you leave the chart open past 16:15, it keeps showing the loaded day's levels (still priced from the same session), and the bottom line of the table turns red: "a newer session has closed: reload the chart for its levels". Reload the chart (or change any setting) to update.


HOW IT WORKS: LINES, MERGING AND THE TABLE

- Lines start at the 18:00 futures open of the current day (or N bars back, if you prefer) and extend 20 bars to the right.
- Only levels within 5% of price are shown (adjustable).
- Levels closer together than 20 points on NQ, 5 on ES or 4 on GC (adjustable) are merged into one line. The merged line takes the price and colour of its most important level, and its label lists all of them.
- The table lists up to 8 ceilings and 8 floors, with the distance from the current price in points. The nearest ceiling and floor are highlighted.
- Everything is drawn on the last bar and updates as it trades. Nothing is plotted on historical bars.


HOW TO USE IT

- As a map: see at a glance which reference levels are above and below price, how far away they are, and where levels from different sources line up (merged labels).
- As context: the NOW row tells you where price sits relative to the prior day's value area and POC.
- Today's drawn profile shows how today's volume is building against the last two days.
- It does not tell you what price will do at a level. Treat every line as a reference point to watch, not as a prediction.


WHAT IS ORIGINAL

- Volume profile levels (prior day, week, month, naked POCs) and options levels in one place, converted to the futures price, merged where they coincide, and ranked as ceilings and floors in a single table.
- Options levels for NQ, ES and gold futures, calculated live from OPRA option prices on TradingView, with a recent-volume estimate of positions because open interest is not available.
- A clear session rule: options levels come from the last completed session and stay fixed for the day, and the table warns when a reload is needed.
- Daily profiles built from 1-minute data and drawn as filled shapes with the value area shaded, including today's profile as it builds.


LIMITATIONS: PLEASE READ

- No open interest: positions are estimated from recent volume. Services with open-interest data can show different levels.
- Sign assumption: dealers are assumed long calls and short puts. When that is wrong, the walls and the gamma flip can be wrong too.
- One expiry: only the chosen expiry is used, not every expiry.
- ETF to futures: the levels are converted with a ratio that drifts slowly (interest and dividends), so a converted level can be a few points away from the exact futures equivalent.
- Request limit: one request per contract. If TradingView reports too many requests, lower "Strikes each side of spot".
- Holidays and half days are not modelled.
- History: week, month and naked POC levels use only the history loaded on your chart. If the chart does not reach back to the start of the month, the month profile is partial.
- Approximate profile: volume is spread evenly across each 1-minute bar's range, so profiles can differ slightly from tick-based ones.
- Model: Black-Scholes with zero interest rate and no dividends; fine for short-dated options, less precise for distant expiries.
- Intraday charts only.
- Changing levels: today's drawn profile changes as the day trades, by design. The prior day, prior week and naked POC levels do not change once their period has closed. The week-so-far and month-so-far levels change once a day, when each day closes.


SETTINGS

Daily volume profile: bin size, value area %, draw today's profile, how many completed days to draw, rows and width of the drawn profiles, profile colours, optional dotted VAH / VAL lines.
Profile levels: switch on or off the prior day POC / VAH / VAL, the prior day high / low / open / close, this week, previous week, this month, previous month and naked POCs; naked POC look-back.
Options levels: on or off, underlying (auto or custom), expiry, strikes each side, strike spacing, volume look-back for positions, number of walls, number of heaviest strikes, gamma flip and expected move on or off.
Lines, labels and table: distance filter, merge distance, where lines start, how far they extend, label size, table on or off, rows, position and text size, and the three level colours.


This script is for information and education. It is not financial advice and does not recommend any trade.
```
