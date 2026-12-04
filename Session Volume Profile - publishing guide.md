# Session Volume Profile + Naked POCs: publishing guide

This file has two parts:

1. **Publishing checklist.** What to set in TradingView's "Publish script" dialog.
2. **Description.** Ready to paste into the description box. It is plain text written in TradingView's own
   formatting (`[b]`, `[list]`, `[*]`), so it shows up formatted once published.

---

## 1. Publishing checklist

**Name.** TradingView already has a built-in indicator called "Session Volume Profile". Publishing under the same
name makes yours hard to find and can be flagged as confusing. Suggested title:
**Session Volume Profile + Naked POC Stats**. To match it, change the first argument of `indicator(...)` before
publishing:

```
indicator("Session Volume Profile + Naked POC Stats", shorttitle="Sess VP + nPOC", ...)
```

**Visibility.**
- *Public* puts it in the community library and moderators review it.
- *Private* (unlisted) gives you a link to share and has no review.
- Start with private if you want to check it on a few charts first.

**Source code.** Open-source is the simplest route through moderation. The script already carries the MPL 2.0
licence line at the top. Protected and invite-only scripts have extra requirements.

**Category.** Volume (also Statistics, if offered).

**Before you publish, tidy the header comment.** Lines 7-8 and 15 of the script mention `research/naked_poc` and
`research/delta` in "nq-futures-stats-research". That repo is private, so readers can't follow those references.
Replace them with something like "from my own research on NQ 1-minute data, 2020-2026", or delete them.

**Chart screenshot.** Moderators reject publications whose chart doesn't show what the description says. Set it up
like this:
- NQ1! or MNQ1! on 5 minutes, about 3-5 days in view.
- Only this indicator on the chart: remove the MACDs and anything else.
- At least one naked POC line and the table visible.
- Use the default settings, or say in the description which ones you changed.

**House rules to keep in mind.**
- English description.
- No links to outside websites, Discord or other channels.
- No promises of profit.
- Don't present the statistics as predictions. The description below is written that way already: it reports what
  happened historically and says plainly where there is *no* edge.

**After publishing.** Code updates go out through "Update" on the published script page, not by publishing again.
Each update needs a short release note.

---

## 2. Description (paste from here)

```
[b]Session Volume Profile + Naked POC Stats[/b]

Volume profiles for each trading session (Asia, London, NY AM, NY PM), split into aggressive buyers and sellers, with every session POC tracked until price trades back through it, plus statistics on how often and how fast those naked POCs actually get revisited.

Built for NQ / MNQ futures (the statistics come from NQ data) but the profiles and POC tracking work on any instrument with volume.


[b]WHAT IT DOES[/b]

[list]
[*][b]Session profiles[/b] — a volume profile for each session of the last N days (default 5): Asia 19:00–02:00, London 02:00–08:00, NY AM 08:00–12:00 and NY PM 12:00–17:00, all New York time. The live session updates in real time.
[*][b]Buy / sell split[/b] — each price row shows aggressive buy volume (teal) followed by aggressive sell volume (red); the total length is the row's total volume. Switch to "Total" for a single-colour profile with the value area highlighted.
[*][b]POC, VAH, VAL[/b] — point of control and a 70% value area for every session.
[*][b]Naked POC tracking[/b] — when a session ends its POC starts a dashed line to the right. The line keeps running until price trades through the POC ("naked" until then). Once touched, the line stops at the touching bar, turns dotted and gets a "hit" label.
[*][b]Statistics table[/b] — the naked POCs nearest to price with their historical fill odds, and the fill rates measured on your own chart.
[/list]


[b]READING THE CHART[/b]

[list]
[*]Each session has a light box (its high-low range) in its own colour, with the profile drawn from the session start.
[*]Label above each profile: session name, total volume, share of volume from aggressive buyers, and the POC price. "(live)" marks the session in progress; "est." means some bars had no footprint data (see Data notes).
[*]Solid line across the profile = POC. Dotted lines = value area high and low.
[*]Dashed line extending to the right edge, labelled e.g. "NY AM POC 12/02 · naked" = a POC that has not been revisited since its session ended.
[*]Dotted line ending mid-chart, labelled "… · hit" = a POC that was revisited; the line ends at the bar that touched it. These are kept for the days on screen only.
[/list]


[b]THE TABLE[/b]

[b]Naked POCs[/b] — the naked POCs closest to the current price (default 6):
[list]
[*]POC — the session it came from and its date.
[*]Price — the POC level.
[*]Away — distance from the current price in points and %; teal = above price, red = below.
[*]Age — how long it has been naked, in sessions (under a day) or trading days.
[*]Odds — historical share of POCs at that distance that were hit [i]during the next session[/i] · [i]by the end of the next trading day[/i]. Hover for details.
[/list]

[b]Fill rate · this chart[/b] — for POCs from each session, the share revisited within the next session, the next trading day (4 sessions) and 5 trading days, counted on the bars loaded on your chart. n = the number of POCs counted. This is a live sanity check on the published odds for whatever symbol and history you are looking at.


[b]THE RESEARCH BEHIND THE ODDS[/b]

NQ 1-minute data, back-adjusted for contract rolls, January 2020 to July 2025 (5,484 session POCs), checked on a separate later period July 2025 to November 2026 (1,383 POCs). Profiles were built the same way as the indicator builds them without footprint data, with 1-point rows.

Share of POCs revisited, by distance from the next session's open:
[list]
[*]Under 0.1% away — 92% next session, 97% by end of next day, 99% within 5 days
[*]0.1–0.25% — 67% / 85% / 93%
[*]0.25–0.5% — 46% / 74% / 89%
[*]0.5–1% — 25% / 59% / 81%
[*]Over 1% — 11% / 47% / 72%
[/list]
The later period matched within a few percentage points.

By age: a POC that survives its first full day untouched is hit on day 2 about 24% of the time, on day 3 about 20%, and after that roughly 5–12% a day.

[b]Two honest findings[/b] — and the reason the table shows odds rather than signals:
[list]
[*][b]POCs are not magnets.[/b] The revisit rates are the same as a random walk would give for a level at the same distance. POCs get revisited because they tend to sit close to price, not because they pull price toward them.
[*][b]No bounce edge on the first touch.[/b] When price first comes back to a naked POC it moves 0.1% back the way it came before moving 0.1% through it about 56% of the time — exactly the same as for the midpoint of the session's range, a level with no volume meaning at all.
[/list]
In short: naked POCs are a useful map of where price is likely to travel and how likely that is, given distance and age. They are not, on their own, a reason to fade or enter.


[b]HOW TO USE IT[/b]

[list]
[*]Use a 1–5 minute chart for the most detailed buy/sell data; anything up to 1 hour works.
[*]Use the naked POC list as a map of likely nearby destinations: a POC 0.1–0.25% away is more likely than not to be reached next session; one more than 1% away usually is not.
[*]Discount older POCs: after a full day untouched, the chance of a revisit drops sharply.
[*]Compare the "this chart" fill rates with the research odds to see whether the market you are looking at behaves like NQ did.
[*]Read the buy % and the buy/sell shape as a rough lean, not a precise delta reading (see Data notes).
[/list]


[b]SETTINGS[/b]

[b]Trading Sessions[/b]
[list]
[*]Show / name / colour for each of the four sessions. Hiding a session removes its profiles and naked POC lines from the chart (its POCs are still counted in the stats).
[*]Session boxes and their transparency.
[/list]

[b]Profile[/b]
[list]
[*]Days to show (1–10, default 5).
[*]Profile: "Buy / Sell" (default) or "Total"; buy and sell colours.
[*]Rows per session (default 40) and profile width as % of the session.
[*]Row size for POC / VA in ticks (default 4 = 1 point on NQ, as in the research). The POC and value area are calculated at this resolution; the drawing is then grouped into the rows above.
[*]Value area % (default 70) and the transparency inside / outside the value area (Total mode).
[/list]

[b]Levels[/b]
[list]
[*]POC and VAH / VAL lines on/off and colours.
[*]Session volume label and label size.
[/list]

[b]Naked POCs[/b]
[list]
[*]Naked POC lines on/off; session colour or a single colour of your choice; line width.
[*]Track for (days): how long an untouched POC stays on the chart (5–20, default 10).
[*]Labels on/off.
[*]Keep revisited POC lines + labels (for the days on screen).
[/list]

[b]Statistics Table[/b]
[list]
[*]Show table, position, text size.
[*]Naked POCs listed (1–15).
[*]Fill rates on this chart on/off.
[/list]


[b]DATA NOTES & LIMITATIONS[/b]

[list]
[*][b]Footprint data.[/b] Buy/sell volume per price comes from TradingView's footprint data (request.footprint), which requires a Premium or Ultimate plan. Without it — or on bars older than TradingView keeps footprint history for (a few weeks on 1–5 minute charts, longer on higher timeframes) — each bar's volume is spread evenly over its range and given to buyers if the bar closed up, sellers if down. Sessions built that way are marked "est." The POC and value area are still sound in that case; the buy/sell split is not.
[*][b]Buy/sell split accuracy.[/b] Checked against a second NQ data feed: TradingView's total volume agreed within about 2%, but its daily buy-minus-sell difference only correlated about 0.6. Treat the split as a rough lean.
[*][b]Contract rolls.[/b] Continuous futures charts (NQ1!) jump at each quarterly roll. POCs from before a roll are off by the size of that jump unless you turn on back-adjustment in the chart settings.
[*][b]Sessions are fixed[/b] to the New York times above and assume a futures trading day. 17:00–19:00 belongs to no session.
[*][b]Intraday only[/b] — charts of 1 hour or less.
[*]The research odds are specific to NQ. On other markets, rely on the "this chart" fill rates instead.
[/list]


[b]DISCLAIMER[/b]

For education and research. The statistics describe what happened historically on NQ and are not a forecast or a recommendation to trade. Past behaviour does not guarantee future results.
```
