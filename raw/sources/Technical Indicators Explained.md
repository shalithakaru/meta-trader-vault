# Technical Indicators Explained

How does a computer "read" a price chart and decide to buy or sell? It uses
**indicators** — formulas that turn raw price numbers into easier-to-read
signals. Back to [[MetaTrader Tool — Start Here]] · vocabulary in
[[Trading Concepts (Glossary)]].

## What is an indicator?

An **indicator** is just a calculation applied to recent prices. Instead of
staring at a jagged price line, you compute something smoother or more
meaningful from it. Our tool uses four, all defined in the file
`src/indicators.py`.

Think of indicators like the gauges on a car dashboard: the engine is complex,
but the speedometer and fuel gauge summarise what you need to know at a glance.

## 1. Moving Average (the "trend" gauge)

A **moving average** is the average price over the last N candles, recalculated
on every new candle. It smooths out the noise so you can see the underlying
direction.

- **SMA (Simple Moving Average)** — a plain average of the last N closes. E.g. a
  20-period SMA = the average of the last 20 closing prices.
- **EMA (Exponential Moving Average)** — same idea, but it weights *recent*
  prices more heavily, so it reacts faster to new moves. Our tool uses EMAs.

**Why two of them?** The tool tracks a **fast** EMA (short period, e.g. 20
candles — reacts quickly) and a **slow** EMA (longer period, e.g. 50 candles —
reacts slowly).

### The crossover (the core buy/sell trigger)

A **crossover** is when the fast line crosses the slow line:

- Fast EMA crosses **above** slow EMA → momentum is turning **up** → a **buy**
  hint.
- Fast EMA crosses **below** slow EMA → momentum is turning **down** → a
  **sell** hint.

```
   price ↑
         |        fast EMA
         |        /
         |   ____/____  ← crossover point = signal
         |  /     slow EMA
         | /
         +---------------------→ time
```

This is the tool's main trigger. But a crossover alone can be a false alarm, so
we add a filter ↓

## 2. RSI — Relative Strength Index (the "too far, too fast" gauge)

**RSI** measures how strong and stretched a recent move is, on a scale of **0 to
100**:

- **Above 70** = "overbought" — price has risen a lot, fast; it may be due for a
  pullback.
- **Below 30** = "oversold" — price has fallen a lot, fast; it may bounce.
- **Around 50** = neutral.

**How the tool uses it as a filter:** it won't *buy* when RSI is already
overbought (don't jump in after the move is exhausted), and won't *sell* when
RSI is already oversold. So RSI stops the tool from chasing.

> Combined rule: "Buy when the fast EMA crosses above the slow EMA **and** RSI
> isn't overbought." This is the logic in `src/strategy.py`. See
> [[The Components (Code Walkthrough)]].

## 3. ATR — Average True Range (the "how jumpy is it right now" gauge)

**ATR** measures **volatility** — how much price typically moves up and down in
each candle recently. A big ATR = wild, jumpy market; small ATR = calm market.

ATR doesn't say buy or sell. Instead it's used for **risk** — it tells the tool
how far away to place a safety net (the stop loss) so a normal wiggle doesn't
knock you out, and how big a trade is safe. More on that in
[[Risk Management Explained]].

## Why these and not others?

These four are classic, well-understood, and — importantly — **deterministic**:
given the same prices, they always produce the same number. That makes the
strategy **testable** and **repeatable**, which is exactly what you want before
trusting it. (The AI part, Claude, is the *non*-deterministic second opinion —
see [[How the Tool Works (Architecture)]].)

## In summary

| Indicator | Question it answers | Used for |
|-----------|--------------------|----------|
| EMA (fast & slow) | Which way is the trend turning? | The buy/sell trigger (crossover) |
| RSI | Has the move already gone too far? | A filter to avoid chasing |
| ATR | How jumpy is the market right now? | Sizing the trade & placing the stop |

Next: [[Risk Management Explained]].
