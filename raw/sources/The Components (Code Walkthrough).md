# The Components (Code Walkthrough)

A plain-English tour of every file in the project, so you know what each piece
does. The code lives at `/Users/shalitha/repo/metatrader`. Back to
[[MetaTrader Tool — Start Here]] · big picture in
[[How the Tool Works (Architecture)]].

## The folder layout

```
metatrader/
├── README.md              ← quick reference for running it
├── requirements.txt       ← list of software the Mac side needs
├── .env.example           ← template for your settings (copy to ".env")
├── src/                   ← THE BRAIN (runs on your Mac)
│   ├── config.py
│   ├── indicators.py
│   ├── strategy.py
│   ├── agent.py
│   ├── risk.py
│   ├── mt5_client.py
│   ├── backtest.py
│   └── runner.py
├── bridge/                ← THE HANDS (runs on a Windows VPS)
│   ├── mt5_bridge.py
│   └── requirements.txt
├── scripts/
│   └── make_sample_data.py
└── tests/                 ← automated checks that the code is correct
```

## The brain (`src/`)

### `config.py` — the settings reader
Reads all your settings (which symbol, timeframe, how much to risk, your secret
keys) from a file called `.env`. Nothing else has to worry about where settings
come from. Think of it as the tool's control panel.

### `indicators.py` — the math gauges
The pure formulas: moving averages, RSI, ATR. Given a list of prices, it returns
the indicator values. No internet, no side effects — just math. Explained in
[[Technical Indicators Explained]].

### `strategy.py` — the rule book
Takes the recent candles, runs the indicators, and outputs one of three
decisions: **buy**, **sell**, or **hold** (do nothing). This is the EMA-crossover
+ RSI-filter logic. It's deliberately simple and **deterministic** (same prices
→ same answer), which is what makes it testable. It also bundles up a snapshot of
the indicator values so Claude can see *why* it's proposing the trade.

### `agent.py` — the AI second opinion
Sends the proposed trade and its indicator snapshot to **Claude** and asks: "Does
this look reasonable — approve or reject?" Claude replies with a yes/no, a
confidence number, and a one-line reason. Key safety detail: **if anything goes
wrong, it returns "reject"** — it fails safe. Claude can only veto, never create
a trade. (The "hybrid" idea, from [[How the Tool Works (Architecture)]].)

### `risk.py` — the money manager
Decides **how many lots** to trade and **where to put the stop loss and take
profit**, so that a losing trade only costs about 1% of the account. Also holds
the **daily loss circuit breaker**. Fully explained in
[[Risk Management Explained]].

### `mt5_client.py` — the phone line to the bridge
The brain doesn't talk to MetaTrader directly (it can't, on a Mac). Instead this
file makes internet (HTTP) requests to the Windows bridge: "get prices", "get my
account balance", "place this order", "close this trade". It's the Mac's
telephone to the Windows hands.

### `runner.py` — the conductor
The main program you actually start. It runs the loop forever: get data → run
rules → ask Claude → size the trade → place it → wait → repeat. It also enforces
the top-level safety checks (refuses to run on a real account, respects the daily
loss limit and max-open-positions). This is step-by-step the loop from
[[How the Tool Works (Architecture)]].

### `backtest.py` — the time machine
Replays *historical* price data through the rule book to estimate how the
strategy would have performed — number of trades, win rate, total return, worst
drawdown. It runs entirely on your Mac with no broker and no AI, so it's a safe,
repeatable way to evaluate the strategy before risking anything.

## The hands (`bridge/`)

### `mt5_bridge.py` — the Windows server
A small web server that runs **on the Windows VPS** next to MetaTrader 5. It
receives the HTTP requests from your Mac and translates them into actual
MetaTrader actions (fetch prices, read the account, send orders). It has a
built-in **safety lock**: it refuses to start if it's connected to a real-money
account while the demo-only switch is on.

> ⚠️ This file is the only part that **must** run on Windows, because the
> MetaTrader automation library is Windows-only. Everything in `src/` runs on
> your Mac.

## Helpers

### `scripts/make_sample_data.py` — fake data generator
Creates a realistic-looking *synthetic* price file so you can try the backtester
immediately, without needing to download real market history first.

### `tests/` — the automated checks
Small programs that verify the math and logic are correct (e.g. "does RSI go high
when prices rise?", "does the position sizer refuse a zero-volatility input?").
Running them gives confidence the code does what it claims. There are 10 checks
and they all pass.

## How they connect (one trade, end to end)

```
runner.py  asks  mt5_client.py → (HTTP) → bridge → MetaTrader → prices come back
runner.py  →  strategy.py (uses indicators.py)  →  "buy"
runner.py  →  agent.py  →  Claude says "approve"
runner.py  →  risk.py  →  "0.05 lots, stop here, target there"
runner.py  →  mt5_client.py → (HTTP) → bridge → MetaTrader places the order
```

Now see how to actually run it: [[How to Use It (Workflow)]].
