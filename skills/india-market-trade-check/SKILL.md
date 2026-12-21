---
name: india-market-trade-check
description: Use when Aman asks to scan, check, size or review a trade on the Indian market: NSE or BSE stocks, Nifty/Sensex/Bank Nifty, or index and stock options. Paper trading only; never places orders.
---

# Indian market trade check (NSE, BSE, options)

A process for intraday, swing and options ideas on Indian markets. It helps decide, size and review. It never places, changes or cancels an order and never logs in to a broker, even on a yes. The user places any real trade in their own broker app.

## Defaults (change only when the user says so)
- Capital: Rs 2,00,000 paper account.
- Risk per trade: 1% of capital for swing, 0.5% for intraday, 1% max loss for an options trade.
- Max 3 open positions. Stop for the day after 2 losing trades or -1.5% on the day.
- Hours: 9:15 AM to 3:30 PM IST, Monday to Friday. Check the NSE/BSE holiday list.

## 1. Symbols and data
Yahoo Finance chart JSON (stdlib python3):
- NSE stock: SYMBOL.NS (RELIANCE.NS). BSE stock: SYMBOL.BO or scrip code.BO (RELIANCE.BO).
- Indices: ^NSEI Nifty 50, ^NSEBANK Bank Nifty, ^BSESN Sensex, ^INDIAVIX India VIX.

```python
import json, sys, math, urllib.request
def bars(sym, rng="6mo", iv="1d"):
    url = f"https://query1.finance.yahoo.com/v8/finance/chart/{sym}?range={rng}&interval={iv}"
    req = urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})
    r = json.load(urllib.request.urlopen(req, timeout=20))["chart"]["result"][0]
    q = r["indicators"]["quote"][0]
    return [(t, o, h, l, c, v) for t, o, h, l, c, v in zip(r["timestamp"], q["open"], q["high"], q["low"], q["close"], q["volume"]) if c is not None]
def sma(xs, n): return sum(xs[-n:]) / n
def rsi(cl, n=14):
    g = [max(cl[i]-cl[i-1], 0) for i in range(1, len(cl))][-n:]
    d = [max(cl[i-1]-cl[i], 0) for i in range(1, len(cl))][-n:]
    return 100 if sum(d) == 0 else 100 - 100 / (1 + sum(g) / sum(d))
def atr(b, n=14):
    tr = [max(b[i][2]-b[i][3], abs(b[i][2]-b[i-1][4]), abs(b[i][3]-b[i-1][4])) for i in range(1, len(b))]
    return sum(tr[-n:]) / n

# Black-Scholes for option checks (r ~ 6.5%, t in years, iv as 0.15 for 15%)
def ncdf(x): return 0.5 * (1 + math.erf(x / math.sqrt(2)))
def bs(spot, strike, t, iv, call=True, r=0.065):
    d1 = (math.log(spot/strike) + (r + iv*iv/2) * t) / (iv * math.sqrt(t)); d2 = d1 - iv*math.sqrt(t)
    price = spot*ncdf(d1) - strike*math.exp(-r*t)*ncdf(d2) if call else strike*math.exp(-r*t)*ncdf(-d2) - spot*ncdf(-d1)
    delta = ncdf(d1) if call else ncdf(d1) - 1
    return round(price, 2), round(delta, 2)

for s in sys.argv[1:]:
    b = bars(s); cl = [x[4] for x in b]
    print(s, "close", round(cl[-1], 2), "sma20", round(sma(cl, 20), 2), "sma50", round(sma(cl, 50), 2),
          "rsi14", round(rsi(cl), 1), "atr14", round(atr(b), 2), "20d_high", round(max(cl[-21:-1]), 2))
```

For intraday use rng="5d", iv="15m". If a fetch fails, say so for that symbol; never fill a price from memory.

Option chains (premiums, OI, IV): Yahoo has none for India. Try the NSE option chain page or API; NSE often blocks scripts. If blocked, ask the user for the chain numbers or a screenshot from their broker, or estimate with bs() and label it an estimate. Always check the current lot size and weekly/monthly expiry day on NSE/BSE before sizing, since SEBI and the exchanges change them.

## 2. Stock setups (NSE or BSE)
- Swing breakout: close above prior 20-day closing high, above 50-day average, volume above its 20-day average.
- Pullback: close above 50-day average and reclaims the 20-day average after a dip.
- Oversold bounce: RSI(14) under 30 and close above prior day's high. Smaller size.
- Intraday opening range (15 min): break of the first 15-minute high or low after 9:30, with Nifty moving the same way.
Prefer the NSE listing for liquidity unless the stock trades only on BSE.

## 3. Options setups
- Direction view (from section 2 or the index trend) first; options only express it.
- Prefer defined-risk trades: debit spreads (bull call, bear put) or credit spreads with a bought hedge. Do not suggest naked option selling.
- Buying: pick strikes near delta 0.4 to 0.6, at least 1 to 2 weeks to expiry for swing; avoid buying on expiry day.
- Check India VIX: high VIX makes premiums expensive (favour spreads or selling with a hedge); low VIX favours buying.
- Note open interest walls at nearby strikes as likely support or resistance.

## 4. Size the trade
- Stocks: stop = entry minus 1.5 x ATR(14) (or below the setup's low). Quantity = (capital x risk %) / (entry - stop), rounded down; cap position at 25% of capital.
- Options: max loss = premium paid (buying) or spread width minus credit (credit spread), times lot size. Number of lots = floor(capital x 1% / max loss per lot). If even 1 lot is over the limit, say skip.
- Target at least 2 x the risk.
- Include costs: brokerage, STT (higher on options sell side and exercised ITM options), exchange fees, GST, stamp duty. Use the user's broker calculator if given; otherwise say the cost is an estimate.

## 5. Pre-trade gate (all must pass, else say skip and why)
1. Setup matches a rule above on fresh data.
2. Reward:risk 2:1 or better after costs.
3. Daily loss limit and max positions not hit.
4. No results, dividend, or major news for the stock in the next 2 sessions (search news first); for index options, note RBI policy, budget or big global events.
5. Liquid: stock order under 1% of average daily volume; option strike with tight bid-ask and real open interest.

## 6. Output
One short block per idea: instrument (symbol, or index + strike + expiry + CE/PE), setup, entry, stop, target, quantity or lots, rupees at risk, reward:risk, pass/skip with the one reason. Then one line on Nifty, Sensex and India VIX today.

## 7. Journal and review
When the user reports a result, log date, instrument, setup, entry, exit, P&L, and whether the gate was followed. On request, review recent trades: win rate, average win vs loss, which broken rule cost most.

## Always say
SEBI's study found about 9 in 10 individual F&O traders lost money over FY22 to FY24. Options can lose the full premium fast; paper trade first.

## Never
- Place, modify or cancel orders, or log in to a broker, even if asked.
- Promise returns or call a trade safe.
- Suggest unhedged option selling or position sizes beyond the risk limits.
