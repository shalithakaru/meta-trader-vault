# MetaTrader Tool — Start Here

This is your home page for understanding the trading tool we built. You don't
need any prior knowledge — every term is explained from scratch.

## What is this tool, in one sentence?

It's a small program that **watches the price of something (like the EUR/USD
currency pair), decides whether to buy or sell using a fixed set of rules,
asks an AI (Claude) to double-check the decision, and then places the trade on a
practice trading account** — automatically, on a schedule.

## What is it *not*?

- It is **not** a money machine. Trading can lose money. (See [[Why This Is Safe (and the Risks)]].)
- It is **not** connected to real money right now. It only uses a **demo
  account** — a fake-money practice account. (Explained in [[Trading Concepts (Glossary)]].)

## Read in this order

1. [[Trading Concepts (Glossary)]] — the basic vocabulary of trading (currency
   pairs, pips, lots, candles, buy/sell, demo accounts). **Start here if any
   word confuses you.**
2. [[Technical Indicators Explained]] — how the tool reads charts to make
   decisions (moving averages, RSI, ATR).
3. [[Risk Management Explained]] — how it decides *how much* to trade and how it
   protects the account (stop loss, take profit, position sizing).
4. [[How the Tool Works (Architecture)]] — the big picture of how the pieces fit
   together, and why it's split across two computers.
5. [[The Components (Code Walkthrough)]] — what each file in the project does, in
   plain English.
6. [[How to Use It (Workflow)]] — the actual steps to run it.
7. [[Why This Is Safe (and the Risks)]] — the guardrails and the honest risks.

## The 30-second mental model

```
Price data  →  Rules decide "buy/sell/do nothing"  →  Claude double-checks
            →  Risk module decides how much  →  Trade is placed on demo account
```

Think of it like a careful assistant: it only acts when its checklist says so,
it asks a second opinion before acting, it never bets too much, and right now
it's only "playing with fake money" to learn.
