# Trading Concepts (Glossary)

The basic vocabulary. Read this once and the rest will make sense. Back to
[[MetaTrader Tool — Start Here]].

## The marketplace

**Trading** = buying something hoping to sell it later for more (or selling
first and buying back cheaper). The "something" here is **currencies**.

**Forex (FX)** = "foreign exchange", the global market for trading one currency
for another. It's the biggest financial market in the world and runs 24 hours a
day on weekdays.

**Currency pair** = you always trade *one currency against another*. For example
**EUR/USD** means "Euro versus US Dollar". The price (e.g. `1.1000`) tells you
how many dollars one euro costs. If EUR/USD goes from 1.1000 to 1.1050, the euro
got more expensive in dollars.

- The **first** currency (EUR) is the *base*.
- The **second** (USD) is the *quote*.
- Buying EUR/USD = "I think the euro will rise against the dollar."

**Symbol** = the short code for the thing you're trading, e.g. `EURUSD`. Our
tool trades whatever symbol you set in the config.

## Buying and selling

**Long / "buy"** = you profit if the price goes **up**.

**Short / "sell"** = you profit if the price goes **down**. (In forex you can
sell first without owning anything — the broker allows it.)

**Position** = a trade you currently have open. "I have a long position on
EURUSD" = "I've bought EURUSD and haven't closed it yet."

**Bid and Ask** = there are always two prices: the **bid** (what buyers will
pay) and the **ask** (what sellers want). You buy at the ask and sell at the
bid.

**Spread** = the small gap between bid and ask. It's effectively a fee — the
price has to move a little in your favour just to break even.

## How much you trade

**Lot** = the standard unit of trade size in forex. 1 standard lot of EUR/USD =
100,000 units of the base currency. You rarely trade whole lots; you trade
fractions like **0.01 lots** (called a "micro lot"). Bigger lot = bigger profit
*and* bigger loss per price move.

**Pip** = the smallest standard price move in a currency pair, usually the 4th
decimal place. EUR/USD moving from 1.1000 to 1.1001 = "1 pip". Pips are how
traders measure how far price moved.

**Leverage** = borrowing from the broker so you can control a big position with a
small deposit. It magnifies *both* gains and losses. (Our tool's risk module is
designed to keep the actual money risked small regardless of leverage — see
[[Risk Management Explained]].)

## The chart

Price is usually drawn as **candles** (a "candlestick chart"). Each candle
summarises one slice of time and has four numbers, abbreviated **OHLC**:

- **Open** — the price at the start of that time slice.
- **High** — the highest price during it.
- **Low** — the lowest price during it.
- **Close** — the price at the end of it.

**Timeframe** = how much time each candle represents. `M15` = 15-minute candles
(each candle = 15 minutes). `H1` = 1-hour candles, `D1` = daily candles. Our
tool defaults to **M15**. Smaller timeframe = more, faster signals; larger
timeframe = fewer, slower, often steadier signals.

These OHLC numbers are the raw material the tool reads to make decisions — see
[[Technical Indicators Explained]].

## The accounts and software

**Broker** = the company that gives you access to the market and holds your
account (e.g. IC Markets, Pepperstone, etc.).

**MetaTrader 5 (MT5)** = a very popular piece of trading software, made by a
company called MetaQuotes. Most brokers let you connect to them through MT5. Our
tool controls MT5 to place trades. (MT5's automation only works on **Windows** —
that's why the tool is split across two computers; see
[[How the Tool Works (Architecture)]].)

**Demo account** = a practice account with *fake* money but *real* live prices.
Perfect for testing without risk. **Our tool only uses demo accounts** and has
safety checks that refuse to run on a real-money account.

**Real / live account** = real money. We are deliberately **not** using this.

## Putting it together

> "The tool watches **M15 candles** of the **EURUSD symbol**. When its rules say
> so, it opens a **long (buy) position** of, say, **0.05 lots**, on a **demo
> account** through **MetaTrader 5**."

If that sentence now makes sense, you're ready for [[Technical Indicators Explained]].
