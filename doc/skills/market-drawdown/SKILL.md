---
name: market-drawdown
description: Use when Thom asks how the market is doing, for the current drawdown of QQQ, SPY, RSP or IWM, how far the market is from its highs, whether a selloff is narrow or broad, or where the economy is in the cycle from market data.
---

# Market drawdown read

Pull the current drawdown of four ETF proxies from the investments US MCP, then interpret the pattern.
Everything here is read-only: dry runs only, no trades, no alerts sent.

| ETF | Exposure                   | What it says                          |
| --- | -------------------------- | ------------------------------------- |
| QQQ | Nasdaq-100                 | Technology and growth sentiment       |
| SPY | S&P 500                    | The broad market, cap-weighted        |
| RSP | S&P 500 equal weight       | Breadth beyond the mega-caps          |
| IWM | Russell 2000 (small caps)  | Domestic risk appetite, rate and credit stress |

## Getting the numbers

Call `investments_us` `run_monitor` with:

```json
{
  "monitor": "instrument.drawdown",
  "dry_run": true,
  "params": { "increment_pct": "1", "instruments": ["QQQ", "SPY", "RSP", "IWM"] }
}
```

- `params` replaces the monitor's configured entry, so this reports only these four and at 1% steps. Never pass `dry_run: false`.
- Each event gives `drawdown_percent`, `close`, `high_close`, `high_date` and `date` (the price date). The `level` is only the 1% step, ignore it.
- An ETF less than 1% below its high returns no event: read that as "at or near its high", and say so.
- Drawdown is measured on the **adjusted close** from its **all-time high** over the stored history. It is not the intraday range.
- Check `date`: a Monday morning read is Friday's close. Say which close you are describing.
- For recent momentum, `get_prices` (symbol, `from`, `limit`) gives the daily history; compute the 1-week or 1-month return only when asked.
- If the run fails with a connection error right after a deploy, call it once more.

## Reading the pattern

Give each ETF its zone, using Thom's calibration (around 5% is normal, 10% is a dip, 20% is a bear market, 30 to 40% sits between bear and severe, 40% and deeper is severe), as a monitoring label and not a trading signal:

| Drawdown      | Zone        |
| ------------- | ----------- |
| 0 to -5%      | Normal      |
| -5 to -10%    | Dip         |
| -10 to -20%   | Correction  |
| -20 to -30%   | Bear market |
| -30 to -40%   | Deep bear   |
| below -40%    | Severe      |

Then compare the four, using the `high_date` of each (an old high means a long lag, not a fresh selloff):

- **All near their highs:** broad strength. Note which one is furthest back.
- **QQQ deeper than SPY, RSP shallower:** a growth and mega-cap selloff, not a broad one. Valuation or technology specific.
- **RSP deeper than SPY:** narrow market. A few mega-caps are carrying the index while the typical stock is weaker. A late-cycle pattern when it persists.
- **IWM the deepest:** small caps lead down. Typically rate, credit or domestic growth worries, since small companies borrow more and depend on the domestic economy.
- **IWM at or near highs while the others lag:** a rotation away from mega-cap growth, usually a healthier breadth signal.
- **Two of four below -10%:** a developing correction. **Three:** broad. **All four:** widespread weakness.
- **All four deep together:** a market-wide risk-off. Check how fast it came (high dates close together) against a slow grind.

## Reporting

Lead with one sentence on the picture (isolated, developing or broad), then a compact table of the four: close, drawdown, zone, high date. Add the QQQ line against the strategy ladder when Thom is deploying capital: his Nasdaq-100 review levels are in `notes/investments/interactive_brokers/strategy.md`, and QQQ is the proxy for them.

Keep the economy read modest: equity drawdowns are a market signal, not the economy. They lead and mislead. Say what the pattern is consistent with, say what it cannot show (jobs, inflation, rates, earnings), and offer to look at those if asked. Never present a drawdown level as a buy or sell instruction.
