# Publishing checklist (TradingView House Rules)

The three `.txt` files in this folder are paste-ready descriptions, one per script. Each one stands on its own,
because each publication must explain itself without the others.

## Before you press Publish

**Script and title**
- The title in the publish dialog should match the `indicator()` title:
  - "Volatility Dashboard (Fear Gauge)"
  - "Expected Volatility (Log-Transformed)". Consider renaming it in the code to "Expected Volatility (Regime-Adjusted)".
  - "IB Volatility Regime (live stats)"
- No ALL CAPS titles, emojis or promotional words ("best", "100% accurate", "holy grail").
- If "Expected Volatility" is already published from your account, publish this as an **update** to that script
  rather than a new publication. Near-duplicate publications get removed.
- Open source is the simplest route: the descriptions already explain how the calculations work, which the
  House Rules expect.

**Chart screenshot (the publication's preview image comes from your chart)**
- Clean chart: only the script being published, with no other indicators, drawings or unrelated objects.
- Use a symbol and timeframe that suit it:
  - Fear Gauge: NQ1! or ES1!, daily or intraday.
  - Expected Volatility: NQ1!, 5 min.
  - IB Volatility Regime: NQ1!, 5 min after 10:30 New York.
- Make the tables readable. The Light theme on a white chart works well.

**Description**
- Paste the matching `.txt` file. It is English, explains what the script does, how it works, how to use it,
  and what is original about it.
- No links, social handles, website names, Telegram/Discord invitations or requests for payment. The files
  contain none, so keep it that way if you edit them.
- No performance promises. The files describe historical statistics as context, with sample-size caveats and
  a "not financial advice" line. Keep that framing if you add numbers.
- Don't mention other scripts or authors unless you reuse their code. These scripts are your own work,
  so no credits are needed.

**Category and tags**
- Suggested category: Volatility. Suggested tags: VIX, volatility, VXN, expected move, initial balance, futures, NQ, ES.

## Notes on data

- VIX futures rows (`CBOE:VX1!`, `CBOE:VX2!`) may need Cboe futures data on the viewer's plan. The descriptions
  explain that "—" means a symbol is unavailable.
- SDEX, TDEX and VOLI have shorter histories than VIX. The descriptions say so.
