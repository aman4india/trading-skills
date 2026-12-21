# Trading skills for Claude

Claude skills for analysing the Indian stock market (NSE, BSE, Nifty, Sensex, Bank Nifty and options).
They are for analysis and paper trading only. They never place, change or cancel an order and never log in to a broker.

## Skills

- **[aman-price-action](skills/aman-price-action/SKILL.md):** a 10-point price action checklist (market structure, support and resistance, candlesticks, trendlines, breakout confirmation, supply and demand, volume, risk management, multi-timeframe, psychology) that ends in a Long, Short or No trade verdict.
- **[india-market-trade-check](skills/india-market-trade-check/SKILL.md):** scans, checks, sizes and reviews intraday, swing and options trade ideas on NSE and BSE, with fixed risk rules and a trade journal.
- **[aman-fundamentals](skills/aman-fundamentals/SKILL.md):** a 10-step checklist for strong fundamental stocks on NSE and BSE (margins, debt, valuation, cash flow, growth, holdings, business model, efficiency, ROE and ROCE, screener) that ends in a Strong, Average or Weak verdict.

The price skills fetch prices from Yahoo Finance with plain Python 3 (no extra packages).

## Add a skill to Claude

- **Claude app or claude.ai:** zip a skill's folder (for example `skills/aman-price-action/`) and upload it under Settings > Capabilities > Skills.
- **Claude Code:** copy the folder to `~/.claude/skills/<name>/`, so the file sits at `~/.claude/skills/<name>/SKILL.md`.

## Disclaimer

This is not investment advice. Trading carries risk; do your own research before any real trade.
