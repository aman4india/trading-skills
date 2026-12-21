---
name: aman-price-action
description: Use when Aman asks for a price action analysis of an Indian stock, index or option underlying (NSE, BSE, Nifty, Sensex, Bank Nifty), using his 10-point checklist. Analysis only; never places orders.
---

# Aman's price action analysis

Aman's own 10-point method. Work through every point in order for the symbol he names, on fresh data, and end with one verdict: Long, Short or No trade. Never place, change or cancel an order or log in to a broker, even if asked. He trades himself in his own app.

## Data
Symbols on Yahoo: NSE = SYMBOL.NS, BSE = SYMBOL.BO, ^NSEI Nifty 50, ^NSEBANK Bank Nifty, ^BSESN Sensex. Run with python3 (stdlib only), symbol as the argument:

```python
import json, sys, urllib.request
def bars(sym, rng, iv):
    u = f"https://query1.finance.yahoo.com/v8/finance/chart/{sym}?range={rng}&interval={iv}"
    r = json.load(urllib.request.urlopen(urllib.request.Request(u, headers={"User-Agent": "Mozilla/5.0"}), timeout=20))["chart"]["result"][0]
    q = r["indicators"]["quote"][0]
    return [dict(o=o, h=h, l=l, c=c, v=v or 0) for o, h, l, c, v in zip(q["open"], q["high"], q["low"], q["close"], q["volume"]) if c is not None]
def swings(b, k=3):
    hi = [i for i in range(k, len(b)-k) if b[i]["h"] == max(x["h"] for x in b[i-k:i+k+1])]
    lo = [i for i in range(k, len(b)-k) if b[i]["l"] == min(x["l"] for x in b[i-k:i+k+1])]
    return hi, lo
def structure(b):
    hi, lo = swings(b)
    if len(hi) < 2 or len(lo) < 2: return "unclear", hi, lo
    hh, hl = b[hi[-1]]["h"] > b[hi[-2]]["h"], b[lo[-1]]["l"] > b[lo[-2]]["l"]
    return ("uptrend HH+HL" if hh and hl else "downtrend LH+LL" if not hh and not hl else "range/transition"), hi, lo
def candle(b):
    a, p, c = b[-3], b[-2], b[-1]
    body = lambda x: abs(x["c"]-x["o"]); rng = lambda x: (x["h"]-x["l"]) or 1e-9
    up = lambda x: x["c"] > x["o"]; dn = lambda x: x["c"] < x["o"]
    lw = lambda x: min(x["o"], x["c"])-x["l"]; uw = lambda x: x["h"]-max(x["o"], x["c"])
    mid = lambda x: (x["o"]+x["c"])/2
    inside = lambda x, y: max(x["o"], x["c"]) <= max(y["o"], y["c"]) and min(x["o"], x["c"]) >= min(y["o"], y["c"])
    f = []
    # Aman's 10 bullish patterns
    if up(c) and dn(p) and c["c"] >= p["o"] and c["o"] <= p["c"]: f.append("bullish engulfing")
    if dn(a) and body(p) <= 0.3*body(a) and up(c) and c["c"] > mid(a): f.append("morning star")
    if lw(c) >= 2*body(c) and uw(c) <= 0.3*rng(c) and body(c) > 0.1*rng(c): f.append("hammer")
    if dn(p) and up(c) and c["o"] < p["c"] and mid(p) < c["c"] < p["o"]: f.append("piercing line")
    if up(a) and up(p) and up(c) and a["c"] < p["c"] < c["c"] and all(body(x) >= 0.5*rng(x) for x in (a, p, c)): f.append("three white soldiers")
    if dn(p) and uw(c) >= 2*body(c) and lw(c) <= 0.3*rng(c) and body(c) > 0.1*rng(c): f.append("inverted hammer")
    if dn(p) and up(c) and inside(c, p) and body(c) < body(p): f.append("bullish harami")
    if body(c) <= 0.1*rng(c) and lw(c) >= 0.6*rng(c): f.append("dragonfly doji")
    if dn(p) and up(c) and abs(c["l"]-p["l"]) <= 0.002*c["l"]: f.append("tweezer bottom")
    if dn(a) and up(p) and inside(p, a) and up(c) and c["c"] > a["o"]: f.append("three inside up")
    # bearish, for short ideas
    if dn(c) and up(p) and c["c"] <= p["o"] and c["o"] >= p["c"]: f.append("bearish engulfing")
    if up(p) and uw(c) >= 2*body(c) and lw(c) <= 0.3*rng(c): f.append("shooting star")
    if not f and body(c) <= 0.1*rng(c): f.append("doji")
    return ", ".join(f) or "none"
def rsi(b, n=14):
    cl = [x["c"] for x in b]; g = l = 0.0; out = [None]*len(cl)
    for i in range(1, len(cl)):
        d = cl[i]-cl[i-1]; up, dn = max(d, 0), max(-d, 0)
        if i <= n: g += up/n; l += dn/n
        else: g = (g*(n-1)+up)/n; l = (l*(n-1)+dn)/n
        if i >= n: out[i] = 100 if l == 0 else 100-100/(1+g/l)
    return out
def divergence(b, r):
    hi, lo = swings(b)
    if len(lo) >= 2 and b[lo[-1]]["l"] < b[lo[-2]]["l"] and r[lo[-1]] and r[lo[-2]] and r[lo[-1]] > r[lo[-2]]: return "bullish divergence"
    if len(hi) >= 2 and b[hi[-1]]["h"] > b[hi[-2]]["h"] and r[hi[-1]] and r[hi[-2]] and r[hi[-1]] < r[hi[-2]]: return "bearish divergence"
    return "none"
s = sys.argv[1]
for name, rng, iv in [("weekly", "2y", "1wk"), ("daily", "1y", "1d"), ("15min", "5d", "15m")]:
    b = bars(s, rng, iv); st, hi, lo = structure(b)
    avgv = sum(x["v"] for x in b[-21:-1]) / 20 or 1
    r = rsi(b); rr = [x for x in r[-30:] if x]
    print(f"{name}: RSI {r[-1]:.0f} (30-bar range {min(rr):.0f}-{max(rr):.0f}, divergence {divergence(b, r)}) | close {b[-1]['c']:.2f} | {st} | swing highs {[round(b[i]['h'],2) for i in hi[-3:]]} | swing lows {[round(b[i]['l'],2) for i in lo[-3:]]} | last candle {candle(b)} | vol x{b[-1]['v']/avgv:.1f} of 20-bar avg")
```

If a fetch fails, say so; never fill a price from memory. If a BSE (.BO) symbol returns too few bars, use the NSE (.NS) symbol. For an option, analyse the underlying, then size the option with the risk rules in point 8.

## The 10 points

1. **Market structure:** Read the weekly, daily and 15-minute structure from the swing highs and lows (HH+HL up, LH+LL down, else range). Note any break of structure: price closing past the last swing high in a downtrend, or the last swing low in an uptrend.

2. **Support and resistance:** Mark the nearest 2 levels above and below from swing points, prior day high/low, and round numbers (for indices, every 100 points on Nifty and Sensex). A level touched 3+ times is stronger. Old resistance that breaks becomes support, and the other way round.

3. **Candlestick patterns:** Name the last candles' pattern. Aman's 10 bullish patterns: bullish engulfing, morning star, hammer, piercing line, three white soldiers, inverted hammer, bullish harami, dragonfly doji, tweezer bottoms, three inside up. A bullish pattern counts only after a decline, at a support level from point 2 or a demand zone from point 6; in the middle of nowhere, ignore it. Treat it as confirmed only when the next candle closes above the pattern's high, and as stronger with volume above average. Hammer, inverted hammer, harami and dragonfly doji are weaker alone and always need that confirmation.

4. **Trendline:** In an uptrend, join the last two swing lows; in a downtrend, the last two swing highs. Give where the line sits today. A third touch confirms it; a close through it warns of a change.

5. **Breakout confirmation:** A breakout counts only if all hold: candle closes beyond the level (not just a wick), the close is in the top or bottom third of its range, volume is at least 1.5x the 20-bar average, and ideally price retests the level and holds. Otherwise call it a possible fake breakout.

6. **Supply and demand zones:** Find the last base (1 to 3 small candles) before a strong move of 2+ large candles. Base before a rally = demand zone; base before a drop = supply zone. Fresh (untested) zones are stronger. Give the zone as a price range.

7. **Volume:** Rising price on rising volume confirms; rising price on falling volume is weak. A very high volume candle at a level can mean exhaustion. Index volume on Yahoo can be missing; then say volume is not available.

8. **Risk management:** Default capital Rs 2,00,000 unless Aman gives another. Risk at most 1% per swing trade and 0.5% per intraday trade. Stop goes beyond the structure point (swing low/high or far edge of the zone), not at a random percent. Quantity = capital x risk % / (entry - stop). Target the next opposing level; take the trade only if reward is at least 2x risk after costs (brokerage, STT, fees, GST, stamp duty; say if estimated). For options, max loss of the position (premium or spread width) sets the lot count, and only defined-risk trades. Stop trading for the day after 2 losses.

9. **Multi-timeframe:** Weekly sets direction, daily finds the setup and levels, 15-minute times the entry. Trade only when daily agrees with weekly. If they disagree, say No trade or smaller size, and why.

10. **Psychology and discipline:** End with a short check for Aman: Is this trade in the plan or a reaction (FOMO, revenge after a loss)? Is the stop placed before entry? Is size within the limit? Will he accept the loss if hit? If any answer is no, the verdict is No trade.

## RSI (14), Aman's 5 uses
Read RSI on the weekly, daily and 15-minute charts from the script:
1. **Overbought and oversold zones:** above 70 is overbought, below 30 is oversold. In a strong trend these can last, so they are a warning, not a trade on their own.
2. **Divergences:** bullish = price makes a lower low while RSI makes a higher low; bearish = price makes a higher high while RSI makes a lower high (checked at the last two swing points). Act on it only with a confirmed candle pattern at a level or zone.
3. **Bull and bear trend ranges:** in a bull trend RSI tends to stay about 40 to 80, and dips to 40-50 are buy areas. In a bear trend it stays about 20 to 60, and rallies to 50-60 are sell areas. Use the 30-bar RSI range to say which range the stock is in.
4. **50 as a trend filter:** look for longs only when daily RSI is above 50, and shorts only when it is below 50. If weekly and daily RSI sit on opposite sides of 50, lower the setup grade by one.
5. **Short-term mean reversion and exhaustion:** RSI above 80 or below 20 after a fast run of 3+ candles on the 15-minute or daily chart warns of a snap-back. Use it to book profit or avoid a fresh entry; a counter-trend trade on it gets half size and targets the 20-bar average only.

## Basic price action rules
Apply these before giving the verdict:
1. **Long-term first:** look for a strong reversal on the long-term (weekly) chart before anything else, such as a break of structure or a strong reversal candle at a major level.
2. **Read the pattern correctly on both timeframes:** name the pattern on the long-term (weekly, daily) and short-term (15-minute) charts, such as trend, range, flag, double top or bottom. If the short-term pattern fights the long-term one, prefer No trade.
3. **Strong candle for a short-term trade:** a short-term entry needs a strong candlestick formation at the level (engulfing, pin bar, or a close in the top or bottom third of a wide candle).
4. **Volume at the level:** prefer setups where volume is good (1.5x the 20-bar average or more) on the support or resistance.

## 7 signs of weakness
Check these on the daily chart for every long idea and every open long:
1. Multiple failed breakouts: 2+ times in the last 20 sessions, price went above the prior 20-day high and closed back below it.
2. Below the 20 or 50-day moving average.
3. Multiple red bars in a row: 3 or more red daily candles back to back.
4. Gap down on strong volume: opened below the prior day's low with volume 1.5x the average or more, in the last 10 sessions.
5. Red close while the market is green: stock closed down on 2+ of the last 5 days that Nifty closed up.
6. No profit after two weeks: an open trade still not in profit after 10 trading sessions. Ask Aman for his entry date and price.
7. Pullback after every new high: the last 3 new 20-day highs were each followed by a pullback within 1 to 2 sessions.

```python
def weakness(sym):
    b, n = bars(sym, "6mo", "1d"), bars("^NSEI", "6mo", "1d")
    if len(b) < 60: return {"error": f"only {len(b)} daily bars for {sym}; try the .NS symbol"}
    cl = [x["c"] for x in b]; ma = lambda k: sum(cl[-k:]) / k
    avgv = sum(x["v"] for x in b[-21:-1]) / 20 or 1
    prior_hi = lambda i: max(x["h"] for x in b[i-20:i])
    return {
        "failed breakouts (2+ in 20d)": sum(1 for i in range(len(b)-20, len(b)) if b[i]["h"] > prior_hi(i) and b[i]["c"] < prior_hi(i)) >= 2,
        "below 20 or 50 MA": cl[-1] < ma(20) or cl[-1] < ma(50),
        "3+ red bars in a row": all(x["c"] < x["o"] for x in b[-3:]),
        "gap down on volume (10d)": any(b[i]["o"] < b[i-1]["l"] and b[i]["v"] >= 1.5*avgv for i in range(len(b)-10, len(b))),
        "red while Nifty green (2+ of 5d)": sum(1 for k in range(1, 6) if b[-k]["c"] < b[-k-1]["c"] and n[-k]["c"] > n[-k-1]["c"]) >= 2,
    }
```
Signs 6 and 7 are judged by reading the chart and the trade, not by the script.

Effect on the verdict: 0 to 1 signs, fine. 2 signs, half size. 3 or more signs, no long; a short only if the 10 points agree.

## Output
Keep it short:
- One line per point (10 lines), each with the actual prices.
- One line on the 4 basic rules (which pass).
- RSI: weekly, daily and 15-minute value, which trend range, any divergence.
- Weakness: X/7, naming the signs that hold.
- Setup grade: A, B or C, and why.
- Market: normal or volatile (and why); if volatile, size and risk with the 7 rules.
- Verdict: Long, Short or No trade, with entry, stop, target, quantity or lots, rupees at risk and reward:risk.
- One line on what would cancel the idea.
Say it is analysis, not a guarantee.

## Volatile market: Aman's 7 rules
Call the market volatile when India VIX (^INDIAVIX, daily close) is above 18, or the stock's ATR(14) is more than 1.5x its own 50-day average ATR, or Nifty moved more than 1.5% in a day this week. Say which one triggered. Then:
1. **Trade the trend:** only trades in the direction of the daily and weekly trend; no counter-trend or mean reversion trades.
2. **Limit orders and a stop in the system:** give the entry as a limit price, not market, and remind Aman to place the stop-loss order in his broker right after entry (he places both himself).
3. **Partial profit, then revise the stop:** book half at 1x risk and move the stop on the rest to entry; trail it below each new swing low (above each swing high for shorts).
4. **Proper risk management:** halve the risk per trade (0.5% swing, 0.25% intraday) and stop for the day after 1 loss.
5. **Discipline:** follow the plan exactly; no new trades outside the checklist, no widening stops.
6. **When in doubt, wait it out:** anything below an A grade, or mixed signals between timeframes, is No trade.
7. **Smaller position:** cap the position at half the normal size, even if the risk maths allows more.

## Aman's 5 trading principles
1. **Trade the highest quality setups:** grade every setup. A = weekly and daily agree, at a level or zone, confirmed bullish or bearish pattern, good volume, 0 to 1 weakness signs, reward at least 2x risk. B = one of these missing. C = two or more missing. Suggest only A setups; say B and C are No trade.
2. **Accept what the market gives you:** exit at the planned stop or target. Never move the stop further away, never chase a missed entry, and treat a no-trade day as a good result.
3. **Focus on risk management:** check point 8 before talking about profit. If size or loss limits fail, the answer is No trade.
4. **Be a process-driven trader:** run the same checklist in the same order every time, and judge a trade by whether the rules were followed, not by its profit or loss.
5. **Never stop learning:** when Aman reports a trade result, note one lesson from it, and on request review his recent trades for the rule that cost him most.

## Never
- Place, modify or cancel orders, or log in to a broker.
- Promise profit or call a trade safe.
- Suggest naked option selling or size beyond point 8.
