# Strat Toolkit for TradingView

Two free Pine Script v6 indicators that mark **The Strat** setups on a TradingView chart. They number each candle, label combos, draw an entry, stop and targets, and show which way the higher timeframes point.

> **Credit:** The Strat was created by **Rob Smith**. The candle numbering (1, 2, 3), the combos and timeframe continuity are his ideas. This is an independent project. It is not affiliated with or endorsed by Rob Smith, The Strat or TradingView.

> **Risk warning:** For education only. This is not financial advice. Trading can lose money, including your entire investment. These indicators have not been shown to be profitable, and nothing here promises a result.

## Which file to use

| File | Made for | Extra features |
|---|---|---|
| `strat_toolkit_v2.1.pine` | SPY, QQQ, IWM | Dashboard for the three index funds |
| `strat_toolkit_tech_v2.1.pine` | AMD, PLTR, NVDA and other stocks | QQQ market check, earnings warning, automatic timeframes |

Both can be added to other symbols too.

## Install

1. Open the `.pine` file here and copy all of it.
2. In TradingView, open a chart, then open the **Pine Editor**.
3. Create a new indicator, select everything in the editor and paste over it.
4. Click **Save**, then **Add to chart**.

## The basics of The Strat

Each candle is compared with the one before it:

| Number | Name | Meaning |
|---|---|---|
| `1` | Inside | Stayed within the previous candle's high and low |
| `2U` | Two up | Broke only the previous high |
| `2D` | Two down | Broke only the previous low |
| `3` | Outside | Broke both the previous high and low |

A **combo** is a short sequence of these numbers. In a 2-1-2, for example, a directional candle is followed by an inside candle, and then price breaks out of the inside candle.

**Timeframe continuity** means the higher timeframes point the same way as the trade. This script calls a timeframe "up" when price is above that candle's open, and "down" when it is below.

## Reading the chart

| Mark | Meaning |
|---|---|
| `2U✕` / `2D✕` | A failed 2: price broke out, then came back inside |
| ▲ / ▼ label | A long or short combo has triggered |
| ✓ | The checked higher timeframes agree |
| ✓✓ | The higher timeframes and QQQ agree (tech version) |
| ⚠ on a combo | The timeframe above is an inside bar, or QQQ points the other way (tech version) |
| Blue line | Entry |
| Red zone | Risk, from the entry to the stop |
| Green zone | Reward, from the entry to target 1 |
| Dashed lines | The next prices that would trigger a combo |
| Shaded boxes | Fair value gaps |
| Faded or see-through marks | The candle is still forming, so the mark can still change |

The charts also show 8, 21 and 200 moving averages. On charts of 1 hour and above, they mark pin bars, engulfing candles and inside-bar false breakouts. Each of these can be switched off in the settings.

## Alerts

1. Create an alert and set the condition to this indicator.
2. Choose **Any alert() function call**.
3. In the indicator's settings, group 6, pick what should trigger it.

Combo alerts fire when price breaks the trigger, before the candle closes. A setup can still fail after the alert.

For Discord, turn on **Format alerts for a Discord webhook** and enter your webhook address in the TradingView alert. **Never put a webhook address in the script or in this repository.** Anyone who has it can post to your channel.

## Settings worth knowing

- **Skip targets closer than (x risk):** the default of `0` uses the nearest earlier high or low, which can be only cents from the entry. Try `0.5` or `1` to skip those.
- **Check timeframes:** the index version checks 1 hour and daily by default. Change these if your chart is 1 hour or higher. The tech version picks them for you.
- **Draw combos and gaps on the last N candles:** lower this if the script loads slowly. You can also lower `calc_bars_count` in the `indicator(` line.

## Known limits

- Version 2.1 has been run in a separate Pine Script runner, but it has not yet been confirmed on TradingView.
- There is no backtest or strategy version. These are indicators and they do not place orders.
- Past candles do not record which side broke first. A past 1-3 combo is therefore read from the candle's color, so it may be wrong.
- If one candle touches both the stop and target 1, the plan is marked as stopped.
- Entries, stops and targets are drawn from chart prices. They do not include fees, spread or slippage.

Found a bug? Open an issue with the symbol, the timeframe and a screenshot. If the Pine Editor shows an error, include the line number and message.

## Credits

- **The Strat:** created by Rob Smith.
- **Strat rules used here:** *The Strat* e-book by Move With Market.
- **Candle patterns and moving averages:** *The Candlestick Trading Bible*.
- **Code:** written with help from Claude, an AI assistant by Anthropic.

No books, PDFs or course material are included in this repository. All names and trademarks belong to their owners.

## License

The code is released under the [Apache License 2.0](LICENSE). It is provided "as is", without warranty of any kind. The license covers this code only. It gives no rights to The Strat name, to Rob Smith's material or to any other source credited above.
