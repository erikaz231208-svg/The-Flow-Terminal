# The Flow Terminal

A Windows trading terminal for futures: charts, order flow, a PowerLanguage editor and a portfolio backtesting hub, in one app.

## BETA

**v1.2.1 Beta 2** is out. If you use the first beta, update: it stored buy and sell the wrong way round in downloaded trades. It is a test build: it can still have bugs, so try it carefully before you rely on it with real money.

- Download `the-flow-launcher.exe` from the [latest release](../../releases/latest) and start it.
- A beta key is required. Keys are issued by the author and last 30 days.
- Windows 10 or 11, 64-bit.
- See the [roadmap](ROADMAP.md) for what the beta can do and what is coming next.

## Inside the beta

<table>
  <tr>
    <td width="50%" valign="top">
      <b>Liquidity heatmap</b><br>
      <img src="docs/images/terminal-liquidity-heatmap.png" alt="Liquidity heatmap behind the bars"><br>
      Resting order size per price level over time, painted behind the candles, with the book beside the chart (synthetic book).
    </td>
    <td width="50%" valign="top">
      <b>Volume profiles</b><br>
      <img src="docs/images/terminal-volume-profiles.png" alt="Daily and weekly volume profiles"><br>
      Daily and weekly profiles on one chart, one tick a row, with named POC, VAH, VAL and VWAP (sample data).
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Replay the session</b><br>
      <img src="docs/images/terminal-replay.png" alt="Bar replay"><br>
      Pick a date and play the chart bar by bar, with play, pause, step and speed controls.
    </td>
    <td width="50%" valign="top">
      <b>PowerLanguage editor</b><br>
      <img src="docs/images/powerlanguage-editor.png" alt="PowerLanguage editor"><br>
      Write and compile studies and strategies, with built-in samples to start from.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <b>Portfolio Hub: performance report</b><br>
      <img src="docs/images/hub-performance-ratios.png" alt="Portfolio Hub performance ratios"><br>
      Net profit, drawdown, Sharpe, Sortino and other ratios for a portfolio of strategies.
    </td>
    <td width="50%" valign="top">
      <b>Portfolio Hub: equity vs buy and hold</b><br>
      <img src="docs/images/hub-equity-vs-buy-hold.png" alt="Strategy equity against buy and hold"><br>
      The strategy's equity curve next to a buy and hold line.
    </td>
  </tr>
</table>

## Feedback

Found a bug or have an idea? Open an issue on this repository.
