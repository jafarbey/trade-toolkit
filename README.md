# Trade Toolkit

A TradingView Pine Script indicator built around the setups in *Trade: Death Cross to Golden Cross — How a Stock Is Born Again* by J.B. Bey.

## What it draws

- Silver 50-day and gold 200-day moving averages.
- Band shading that follows the lines: green between price and silver (BUY/add territory), amber between silver and gold (repair), red below gold (SELL/take profit territory).
- Liquidity Zones from swing highs and lows.
- A setup panel counting confirmed setups, with the rating, wrong price, silver and gold values, buffer, and territory.
- A buffer band around silver and gold; a close inside the buffer is unconfirmed, beyond it confirmed.
- A dashed Wrong-Price Line starting at the bar the rating is earned, one full buffer beyond the boundary.
- Named Setup Stamps pinned to confirming bars: Breakout From a Base, Test of the Line, Trend Intact, Golden Cross, Death Cross, Capitulation and Turn, Breakdown, and Rectangle.
- A purple x-cross on bars running at 3x normal daily volume or more.

## Use

Paste `Trade-Toolkit.pine` into the TradingView Pine Editor, save it, and add it to a daily chart. Every feature is toggleable in the indicator settings.

## License

MIT. See `LICENSE`.

Not financial advice. Do your own research.
