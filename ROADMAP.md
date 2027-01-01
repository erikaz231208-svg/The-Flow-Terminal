# The Flow Terminal Roadmap

This page lists what the **v1.2.2 Beta 2** can do, what is coming next and what is not planned. There are no dates: priorities change with your feedback, so tell us what you need most by opening an issue.

- **[x]** Available in the beta.
- **[ ]** Not in the beta yet.

## Available in the beta

### Charts and scales
- [x] Candles, Heikin-Ashi, Renko, Kagi, Line Break, Point and Figure, Market Profile (TPO) and footprint charts.
- [x] Scale options: logarithmic, percent, index to 100, invert, scale lines and margins; compare and overlay other symbols.
- [x] Legend and data window, canvas and theme settings, go to date, quick symbol search, time zone and session choices.

### Drawing tools
- [x] Trend lines, channels, Fibonacci and Gann tools, pitchforks, Elliott waves, XABCD, ABCD and Head and Shoulders patterns.
- [x] Measure tools: price range, date range, anchored VWAP, callouts and price labels. Long and Short Position tools with risk and reward.
- [x] Drawing groups, templates and "Use as Default", an object tree, lock and hide, visibility per timeframe, images and notes.
- [x] Fixed Range and Anchored Volume Profile with their own settings, a small bar and edges to drag.

### Indicators
- [x] More than 100 built-in studies that need no script: moving averages, Bollinger Bands, Keltner, Ichimoku, Supertrend, MACD, RSI, Stochastic, pivots, Zig Zag and many more.
- [x] 40 candlestick patterns and chart patterns marked on the chart.
- [x] Volume studies: 24-hour Volume, Cumulative Delta (with rolling reset), Ease of Movement, Percentage Volume Oscillator, Chaikin Oscillator, VWAP with anchors and bands, Session and Visible Range Volume Profile.

### Order flow
- [x] Deep Print, Big Trades, footprint and delta studies, naked point of control, speed of tape, spread, book thickness and balance.
- [x] Volume profiles made of ticks: Visible Range, Daily, Weekly, Composite, Anchored to High / Low and Each Swing, several at once.
- [x] Time and Sales with grouped prints and marked large trades; lines of the real bid and ask on the chart.
- [x] Order flow detectors: absorption, stop run, unfinished auction and imbalance zones, with alerts. Iceberg and liquidity pull detection works on live data only.
- [x] Liquidity heatmap from recorded Level 2 data, with a large-order highlight.

### Replay
- [x] Bar replay from a chosen date with play, pause, step and speed, on a practice account. Live order buttons are locked while replaying.

### Alerts
- [x] Price, study and drawing alerts with conditions, frequency, expiry, schedule, sounds, popups and a saved log.

### Strategy tester and Portfolio Hub
- [x] Performance report, optimization, risk lab and forward testing for portfolios of strategies; the report exports to Excel with its graphs.
- [x] Buy and hold comparison, commission and slippage as a percent, and built-in sample strategies (Bollinger Bands, Parabolic SAR, Supertrend, Price Channel, Pivot Reversal, gap, inside bar, outside bar and more).

### PowerLanguage
- [x] Editor with errors while typing, a dictionary, History, Go To Definition, Find in Studies, Import and Export, and built-in samples; studies and signals run on the chart.

### QuoteManager
- [x] Download, back up, export, import and edit symbols.

### Workspace
- [x] Rebindable keyboard shortcuts, toolbar and chart templates, layouts, favorites, synced charts (off by default), crash recovery and export of chart data.

## Next

Already written and being reviewed before they ship:

- [ ] More drawing tools: arrows, rays, parallel channels, Fibonacci time zones and speed arcs, Gann box, signposts and the eraser.
- [ ] More indicators and ready-made chart patterns.
- [ ] Replay trading: orders on the practice account during replay and an end-of-session results report.
- [ ] Multi-chart sync options and custom study improvements.
- [ ] Watchlists and screeners built on the data the app already has.

## Planned

- [ ] Studies that use another study as their source, input validation and fills between plots.
- [ ] Several price scales on one side of a chart.
- [ ] Undo and redo for study, series and layout changes.
- [ ] Time axis, drawings and studies on Renko, Kagi, Line Break and Point and Figure charts.
- [ ] Chart tabs and detachable chart groups.
- [ ] Replay of several symbols on one clock.

## Needs a data source or extra care

These are not in the beta on purpose.

- [ ] News, an economic calendar, options, gamma exposure and expected move: they need an outside data provider.
- [ ] An order ticket with typed prices, bracket buttons on working orders and the ladder, and keyboard shortcuts that trade: they send real orders, so they will only be added with explicit safeguards.
- [ ] Alerts for symbols that are not open on a chart, and margin and leverage in backtests.

## Not planned for now

- [ ] Order-by-order (market by order) replay, historical depth, millisecond trade timestamps and sequence-gap recovery: the data feed does not provide them.
- [ ] SVG export of the whole chart (PNG save and copy work today).

The shape of this page was inspired by the roadmap of [egui-charts](https://github.com/userFRM/egui-charts/blob/main/ROADMAP.md).
